# leanVM wire compression versus returned owned-path payload

## Result and boundaries

For leanEthereum/leanVM commit
`d3228718029c792de015f75f469624ba2ac8f080`, the Rust wire reader returns an
independently owned MerklePath for EVERY original query, including duplicates.
For each successfully decoded phase with q queries, full leaf width w u64
words and height h, its returned logical Merkle payload is exactly

    R_phase = q*(8*w + 32*h).
    R_merkle = sum R_phase <= 8*256*(8*64+32*32) = 3,145,728 bytes.

The ceiling is attained. It concerns vector ELEMENT contents in returned
Merkle paths, NOT peak heap, allocation traffic, process RSS, execution time,
or total proof memory. The scalar stream contributes another 16*L bytes.
For accepted wire input length B, a conservative logical-content bound is
`R_total <= B-8+3,145,728`. This is not a small constant total-memory bound.

These are syntactically decodable synthetic objects, NOT valid execution
proofs. No live node was tested and no security vulnerability, cryptographic
failure, or production performance regression is claimed. The evidence is
native Rust execution and a written derivation, not a kernel-checked proof.

## Source derivation

All source links use the commit above:
[wire.rs](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/wire.rs#L103-L154),
[merkle.rs](https://github.com/leanEthereum/leanVM/blob/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src/merkle.rs#L17-L25).

The reader retains the original query list but sorts/deduplicates positions
for wire rows. Each transmitted row is padded to w words, including a
zero-width row. It reconstructs h sibling digests per distinct position.
Finally it maps every ORIGINAL query to `distinct[...].clone()`. MerklePath
derives Clone over two Vec fields, so clones own their buffers rather than
share reference-counted paths. Consequently each query contributes 8*w leaf
bytes and 32*h sibling bytes. Reader checks q<=256, w<=64, h<=32, phases<=8
give the ceiling. Deduplicating wire positions does not bound returned path
ownership by the DISTINCT query count.

The stream length L is a separate u32 count. The parser reads 2*L u64 words
and constructs L two-limb E values. Their logical payload is 16*L. The input
also includes at least two four-byte counts, hence 16*L<=B-8. This reasoning
excludes the temporary word vector and all other intermediate allocations.

## Attaining witnesses and interpretation

Use eight phases, height32, full leaf64 words, transmitted row0, and q copies
of position0. Each phase contains q four-byte positions and 32 supplied
digests, so whole wire size is 8328+32*q. Returned path payload is 12288*q.

| q per phase | Wire bytes | Logical path bytes | Returned vector capacity bytes* |
| ---: | ---: | ---: | ---: |
| 1 | 8360 | 12288 | 12928 |
| 2 | 8392 | 24576 | 25664 |
| 16 | 8840 | 196608 | 203968 |
| 64 | 10376 | 786432 | 815296 |
| 256 | 16520 | 3145728 | 3260608 |

Less than twice the input yields 256 times the logical path payload. Eight
phases of 256 DISTINCT contiguous positions also attain 3145728 path bytes,
in 14472 wire bytes. Neither is claimed to minimize encoded length or to
maximize an attack amplification ratio. The capacity column (*) sums only
returned Vec buffer requests, including element/header storage in enclosing
vectors. It excludes allocator metadata/rounding, the inline Proof, input,
temporary maps, and other concurrently live buffers. Values were measured
with rustc1.97.0 on Windows x86-64; capacities/layout are platform observations,
not a portable allocator theorem. Logical contents are distinct from them.

An input-size or hash-work budget is therefore not interchangeable with a
returned-object budget. A consumer evaluating hostile decoding should account
for stream and path storage separately. Changing consensus rejection rules,
borrowing paths, or deduplicating returned paths would need protocol/API
review; this note offers no drop-in fix.

## Self-contained native reproduction

Copy the first block to `owned.rs` and the second to `repro.mjs` in an EMPTY
working directory, then run `node repro.mjs`. Requires Git, Node and a Rust
compiler supporting edition2024. The script fetches the exact commit and
compiles its std-only verifier directly, without Cargo/npm dependencies.
It does NOT patch the decoder or replace it with a model. The fixture encoder
only constructs test inputs. Assertions inspect actual returned Rust Vecs.
Nonempty output buffers must all have distinct live addresses. Tests cover
duplicate/distinct maxima, stream growth, invalid caps, truncation and all
nonempty position subsets at heights0..3 and six widths. Success ends with
`PASS 3343 cases`; the CSV capacity column may vary by compiler/architecture.

```rust
extern crate verifier as v;
use std::{collections::BTreeSet as Set,mem::size_of as sz};
fn put(b:&mut Vec<u8>,n:u32){b.extend(n.to_le_bytes());}
fn encode(q:&[u32],h:u32,w:u32,ph:u32,l:u32)->Vec<u8>{
 let mut b=vec![];put(&mut b,l);b.resize(4+16*l as usize,0);put(&mut b,ph);
 for _ in 0..ph {
  put(&mut b,q.len() as u32);for &n in q{put(&mut b,n);}
  for n in [h,w,0]{put(&mut b,n);}
  let mut nodes:Set<u32>=q.iter().copied().collect();
  for _ in 0..h {
   for &n in &nodes{if !nodes.contains(&(n^1)){b.extend([0u8;32]);}}
   nodes=nodes.into_iter().map(|n|n>>1).collect();
  }
 }b
}
fn check(b:&[u8],want:bool,payload:usize)->usize{
 let p=v::Proof::from_bytes(b);assert_eq!(p.is_some(),want);
 if let Some(p)=p{
  assert_eq!(p.to_bytes(),b);
  let mut seen=Set::new();let mut r=16*p.stream.len();let mut m=0;
  let mut cap=sz::<v::E>()*p.stream.capacity()
   +sz::<Vec<v::MerklePath>>()*p.merkle_openings.capacity();
  for phase in &p.merkle_openings{
   cap+=sz::<v::MerklePath>()*phase.capacity();
   for path in phase{
    if !path.leaf.is_empty(){assert!(seen.insert(path.leaf.as_ptr() as usize));}
    if !path.siblings.is_empty(){assert!(seen.insert(path.siblings.as_ptr() as usize));}
    m+=8*path.leaf.len()+32*path.siblings.len();
    cap+=sz::<v::K>()*path.leaf.capacity()+32*path.siblings.capacity();
   }
  }r+=m;assert!(m<=3145728);assert_eq!(r,payload);assert!(cap>=r);cap
 }else{0}
}
fn main(){
 assert_eq!((v::MAX_PHASES,v::MAX_QUERIES,v::MAX_HEIGHT,v::MAX_LEAF_WORDS),(8,256,32,64));
 let mut count=0;
 println!("kind,q,stream,wire,logical,capacity");
 for distinct in [false,true]{for q in [1u32,2,16,64,256]{
  let qs:Vec<u32>=(0..q).map(|i|if distinct{i}else{0}).collect();
  for l in [0u32,1,1024,4096]{
   let b=encode(&qs,32,64,8,l);let r=12288*q as usize+16*l as usize;
   let cap=check(&b,true,r);count+=1;
   if !distinct{assert_eq!(b.len(),8328+32*q as usize+16*l as usize);}
   if distinct&&q==256&&l==0{assert_eq!(b.len(),14472);}
   println!("{distinct},{q},{l},{},{r},{cap}",b.len());
  }
 }}
 for h in 0..=3{for mask in 1u32..(1<<(1<<h)){
  let qs:Vec<u32>=(0..(1<<h)).filter(|i|mask&(1<<i)!=0).collect();
  for w in [0u32,1,16,17,33,64]{
   let b=encode(&qs,h,w,1,0);let r=qs.len()*(8*w as usize+32*h as usize);
   check(&b,true,r);count+=1;
   let mut tail=b.clone();tail.push(1);check(&tail,false,0);count+=1;
  }
 }}
 for l in [0,1,1024,4096]{check(&encode(&[],0,0,0,l),true,16*l as usize);count+=1;}
 for (q,h,w,ph) in [(vec![0;257],0,0,1),(vec![0],33,0,1),
  (vec![0],0,65,1),(vec![0],0,0,9),(vec![2],1,0,1)]{
  check(&encode(&q,h,w,ph,0),false,0);count+=1;
 }
 let b=encode(&[0;256],32,64,8,0);
 for cut in [0,3,7,8,12,b.len()-1]{check(&b[..cut],false,0);count+=1;}
 println!("PASS {count} cases");
}
```

```javascript
import fs from 'node:fs';
import path from 'node:path';
import {spawnSync} from 'node:child_process';
const pin='d3228718029c792de015f75f469624ba2ac8f080';
function run(c,a){
 const r=spawnSync(c,a,{encoding:'utf8',maxBuffer:8*1024*1024});
 if(r.error||r.status!==0)throw Error(r.stderr||String(r.error));
 return r.stdout;
}
// A caller may provide an existing clone; only pinned Git objects are read.
const repo=process.env.LEANVM_REPO||'leanvm';
if(!fs.existsSync(repo)){
 run('git',['init',repo]);
 run('git',['-C',repo,'fetch','--depth=1','https://github.com/leanEthereum/leanVM.git',pin]);
}
run('git',['-C',repo,'cat-file','-e',pin+'^{commit}']);
for(const f of run('git',['-C',repo,'ls-tree','-r','--name-only',pin,'crates/verifier/src']).trim().split(/\r?\n/)){
 const dest=path.join('src',path.relative('crates/verifier/src',f));
 fs.mkdirSync(path.dirname(dest),{recursive:true});
 fs.writeFileSync(dest,run('git',['-C',repo,'show',pin+':'+f]));
}
console.log(run('rustc',['--version']));
run('rustc',['--edition','2024','--crate-type','rlib','--crate-name','verifier','-C','opt-level=2','src/lib.rs','-o','libverifier.rlib']);
const exe=process.platform==='win32'?'owned.exe':'owned';
run('rustc',['--edition','2024','-C','opt-level=2','owned.rs','--extern','verifier=libverifier.rlib','-o',exe]);
console.log(run(path.resolve(exe),[]));
```

## Prior art and limitations

[PR27](https://github.com/MuncleUscles/verified-ethereum/pull/27) establishes
wire-byte bounds/prefix-freeness; [PR34](https://github.com/MuncleUscles/verified-ethereum/pull/34)
counts accepting-verifier work; [PR36](https://github.com/MuncleUscles/verified-ethereum/pull/36)
and [PR68](https://github.com/MuncleUscles/verified-ethereum/pull/68) address
wire canonicality. None is claimed anew.
[PR60](https://github.com/MuncleUscles/verified-ethereum/pull/60) already gives
exact decoder hash budgets. An earlier unpublished hash-budget draft was
abandoned after that overlap was discovered. This note makes NO new hash
budget claim and does not propose splitting that result for another award.
Its distinct question is the returned owned-object boundary, exact logical
payload ceiling and native deep-ownership witnesses, not parser injectivity
or hash counts. Upstream code/algorithm belongs to leanEthereum contributors.

The research branch and current open PR titles were checked on 2026-12-06;
this is a scoped novelty check, not proof of global priority. A reviewer may
still judge the accounting too elementary or overlapping for credit. The
finite experiment supports source reasoning but does not prove all accepted
inputs, total memory safety, verifier correctness, or bounded rejection cost.
Only the focused reproduction above is part of this note's reproducible claim.
