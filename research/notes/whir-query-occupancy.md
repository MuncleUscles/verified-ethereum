# Expected cost of WHIR query occupancy in leanVM

## Scope

This is a non-formal mathematical cost model for the Rust verifier at leanEthereum/leanVM commit d3228718029c792de015f75f469624ba2ac8f080. The implementation sources are `crates/verifier/src/whir.rs`, `wire.rs`, `merkle.rs`, and `transcript.rs`. The model assumes each query position within a phase is independent and uniformly distributed, and that Keccak-256 incurs `floor(bytes/136)+1` permutations. It does not establish that the real Fiat-Shamir transcript, particularly after grinding, has that distribution. It does not claim a security flaw or measured runtime.

`sample_queries` samples with replacement: the ordered vector preserves duplicates. `read_phase` sorts and deduplicates positions, reads one row per distinct position, reconstructs the tree's shared nodes, and clones the resulting path back to every occurrence. This analysis counts the expected work under the stated probability model, not work avoided by an actual implementation change.

## Formula

Let `M=2^h`, `q` be the query count and `D=M^q`. At level `l`, `G=M/2^l` nodes represent disjoint subtrees. The exact expected distinct leaves, computed parent hashes and carried sibling digests are respectively:

    U = M * (D - (M-1)^q) / D
    P = sum(l=0..h-1) (G/2) * (D - (M-2^(l+1))^q) / D
    S = sum(l=0..h-1) G * ((M-2^l)^q - (M-2^(l+1))^q) / D

The parent formula counts a node if its subtree is occupied. The sibling formula counts an occupied child whose sibling subtree is empty. Both follow from linearity of expectation; node-occupancy indicators need not be independent. Distinct phases also need not be independent to add their expectations, provided each phase has the stated iid uniform marginal distribution.

For leaf width `w` K-words and row width `r`, the encoded phase length is `16 + 4q + 8r*U + 32S` in expectation when `r` is fixed. The actual encoder chooses a shared zero prefix from the sampled rows, so `r` is generally random: replacing it by `w` provides an upper bound, and is exact if all candidate rows have nonzero first word. Outer framing and scalar stream are excluded. The decoder hashes `U` padded full-width leaves and `P` parents; its expected permutation count is `(floor(8w/136)+1)*U+P`.

## Concrete profile and comparison

For `(log_n, log_inv_rate) = (16,1)`, the pinned table has 230 first-level queries, six initial folds, height 11 and 64 leaf words. The exact rational calculation gives `U = 217.60536231`, `P = 775.64377693`, and `S = 559.03841462` (decimals truncated). The upper expected phase body length is 130,239.175 bytes and expected decoder work is 1,646.065 Keccak permutations. The checked transcript visits each of 230 paths again, costing 230*(11+4)=3,450 permutations after decoding. A duplicate-only cache would save about 185.92 visits on average, but the existing PR 224 proposal removes the entire checked visit under its byte-decoder simulation assumptions. This note does not propose a competing optimization.

The same calculation was enumerated over all 60 admitted table entries and their 264 levels. The largest summed expected duplicate count in the model is about 15.729637 at (16,1), while the largest summed upper expected phase-byte count is about 340,608.548 at (30,1), also the largest expected decoder count at about 7,476.902. These are finite numerical comparisons of expectations, not live workload observations or a formal optimization proof. No cross-phase independence is assumed.

## Reproduction

With Node.js, save the following as a file and run it. The integer calculations are exact until the final decimal truncation. The separate exhaustive example checks all ordered triples on four leaves and checks that all tree levels, including the root, are counted.

```js
const fixed=(n,d)=>{let x=(n*100000000n/d).toString().padStart(9,'0');return x.slice(0,-8)+'.'+x.slice(-8)};
function exact(M,q,h){let D=BigInt(M)**BigInt(q), avoid=s=>BigInt(M-s)**BigInt(q);
 let U=BigInt(M)*(D-avoid(1)), P=0n, S=0n;
 for(let l=0;l<h;l++){let s=2**l,G=M/s;P+=BigInt(G/2)*(D-avoid(2*s));S+=BigInt(G)*(avoid(s)-avoid(2*s));}
 return [fixed(U,D),fixed(P,D),fixed(S,D)];}
console.log(exact(2048,230,11)); // [217.60536231, 775.64377693, 559.03841462]
let U=0,P=0,S=0;
for(let a=0;a<4;a++)for(let b=0;b<4;b++)for(let c=0;c<4;c++){
 let nodes=new Set([a,b,c]);U+=nodes.size;
 for(let l=0;l<2;l++){let parents=new Set();for(const x of nodes){if(!nodes.has(x^1))S++;parents.add(x>>>1)}P+=parents.size;nodes=parents;}}
if(U!==148||P!==176||S!==92)throw Error('exhaustive check failed');
console.log(U/64,P/64,S/64); // 2.3125 2.75 1.4375
```

The following separate block reproduces the entire sweep. Pass the absolute path of the pinned `crates/verifier/src/whir.rs` as its argument. For each level it independently compares floating-point occupancy, parent and sibling calculations with BigInt rational calculations to within 0.000001. Finite maxima are compared numerically, not proved in a kernel.

```js
const fs=require('fs');
const src=fs.readFileSync(process.argv[2],'utf8');
const table=src.split('const WHIR_QUERIES:')[1].split('];\n\n')[0];
const rows=[...table.matchAll(/&\[([\d,]+)\]/g)].map(x=>x[1].split(',').map(Number));
if(rows.length!==60)throw Error('unexpected query table');
const profiles=[];let levels=0;
for(let r=1;r<=4;r++)for(let n=16;n<=30;n++){
 let rem=n-6,rate=r,fold=6,dups=0,bytes=0,dec=0,visit=0;
 const qs=rows[(r-1)*15+n-16];
 for(let l=0;l<qs.length;l++){
  const h=rem+rate,m=2**h,q=qs[l],w=l===0?2**fold:2*2**fold;
  const u=-m*Math.expm1(q*Math.log1p(-1/m));let p=0,s=0;
  const D=BigInt(m)**BigInt(q),avoid=x=>BigInt(m-x)**BigInt(q);
  const U=BigInt(m)*(D-avoid(1));let P=0n,S=0n;
  for(let k=0;k<h;k++){const t=2**k,g=m/t;
   const a=q*Math.log1p(-1/g),b=q*Math.log1p(-2/g);
   p+=(g/2)*(-Math.expm1(b));s+=g*Math.exp(a)*(-Math.expm1(b-a));
   P+=BigInt(g/2)*(D-avoid(2*t));S+=BigInt(g)*(avoid(t)-avoid(2*t));}
  const rat=x=>Number(x*100000000n/D)/1e8;
  for(const [x,y] of [[u,U],[p,P],[s,S]])if(Math.abs(x-rat(y))>1e-6)throw Error('exact check');
  const leaf=Math.floor(8*w/136)+1;
  dups+=q-u;bytes+=16+4*q+8*w*u+32*s;dec+=leaf*u+p;visit+=q*(leaf+h);levels++;
  rate+=fold-(l===0?3:1);fold=Math.min(4,rem);rem-=fold;
 }
 profiles.push({n,r,dups,bytes,dec,visit});
}
for(const k of ['dups','bytes','dec','visit'])console.log(k,profiles.reduce((a,b)=>a[k]>b[k]?a:b));
console.log('profiles',profiles.length,'levels',levels);
```

No Rust execution or Lean proof was performed for this note.

## Prior art and limitations

PR 102 formally characterizes the query sampler, including duplicates; PR 112 covers Merkle path correctness; PR 182 analyzes duplicate-path memory; PR 60 gives exact worst-case decoder work; and open PR 224 proposes decoded-root reuse with exact worst-case checked-visit savings. Their contributions are distinct from this distribution-dependent expected-cost model and are not claimed as new here. Prior-art search covered the track's public PRs and pinned implementation but is not a complete literature search. Nothing here demonstrates that a live proof meets the independence assumptions or that an optimization has been implemented.

References: https://github.com/leanEthereum/leanVM/tree/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src ; https://github.com/MuncleUscles/verified-ethereum/pull/102 ; https://github.com/MuncleUscles/verified-ethereum/pull/112 ; https://github.com/MuncleUscles/verified-ethereum/pull/182 ; https://github.com/MuncleUscles/verified-ethereum/pull/60 ; https://github.com/MuncleUscles/verified-ethereum/pull/224
