# When leanVM can discard every decoded Merkle path

A verifier accepting bytes can authenticate an entire phase with the final digest that the Rust decoder already computed. This substitution preserves the errors, rows, consumption and ordered first permutation queries even on adversarial openings. The restriction to decoded bytes is essential. I give a tight bound of **576/113 redundant Keccak-f calls per phase byte** and a differential test at the implementation boundary.

## Contract and construction

Fix [leanVM d3228718](https://github.com/leanEthereum/leanVM/tree/d3228718029c792de015f75f469624ba2ac8f080/crates/verifier/src), a 64-bit host, sufficient memory and a fixed deterministic permutation. In that directory take wire.rs (Proof::from_bytes, read_phase), merkle.rs (root), hash.rs (keccak_hash), transcript.rs (merkle, finish) and the two WHIR call sites in whir.rs. The protocol document, §Merkle pruning in doc/leanvm/body/08-end-to-end-protocol.tex, explicitly chooses full paths for simplicity. This is an alternative internal representation for verification from bytes. Leave the public structured proof API alone.

Keep the entire outer parser including stream checks, phase cap and rejection of trailing bytes. In each phase keep every guard, read and node hash, in the same order. Drop recording sibling lists and cloning paths. Instead retain the original ordered query vector Q, height h, full word width w, sorted distinct padded rows keyed by position, and the last map's digest at key 0. Keep that record immutable and private. A successful parse alone authenticates nothing.

## Simulation argument

Deleting those writes never changes a read. In particular the parser still checks row minimality across all distinct leaves and hashes their full zero-prefixed images. A missing sibling consumes 32 bytes in ascending occupied-child order within its level. Both parsers have identical failure prefixes and hash calls on malformed input. Finish decoding **before** any transcript checks. Interleaving them could report a root mismatch on a prefix whose suffix fails parsing.

Let N_j be the decoder's node map after j levels. Its keys are exactly the distinct x shifted right by j for x in Q. Initially this follows from deduplication. Each step inserts exactly their parents, once per parent. The guards force nonempty Q and x below 2^h, hence N_h has sole key zero, even for h=0.

The upstream Lean Wire/OneEncoding.lean climb invariant already explains reconstruction from consistent paths. Here the paths in the invariant are outputs of decoding, so consistency requires no premise on a prover.

For every occurrence x, folding the first j siblings of the *ordinary decoded path* yields N_j[x >> j]. At zero both hash the same padded row. At a unary parent both use the very bytes read for its absent child, oriented by bit j of x. At a binary parent both children take the other child's map value. The orientation produces the same ordered pair whichever child is visited first, exactly the pair hashed on first insertion. Induction proves the assertion for both branches. Copying paths back to repeated positions preserves it. This argument requires neither an honest tree behind carried digests nor injectivity.

For each transcript call perform log2_strict first. On its failure or a missing phase leave the offset alone. Once present, consume the phase even on subsequent error. Compare (height,width) first, then Q with the supplied sequence including order and multiplicity. Nonemptiness makes the single shape comparison equivalent to the universal one. In checked mode the ordinary all-roots test now equals one comparison with N_h[0]. Replay omits that comparison. On success look up each requested row in order, returning slices equal by value. These steps preserve each specific error. A sorted set comparison would wrongly admit reversed distinct queries or lost duplicates.

Neither visit updates the sponge or scalar cursor. With the same other operations and phase count, induction therefore covers adaptive calls, including finish and continuations after errors. Aliasing, addresses, allocation, timing and access to the public sibling vectors are outside this observation. In particular, for arbitrary in-memory paths take two height-zero openings at zero with different leaf digests. Checking just the first would accept its root where the ordinary check rejects. Never accept a caller-supplied cached root.

## Which oracle observations survive?

During a removed fold each entire hash message already occurred during parsing by the invariant, including orientation. Keccak starts from zero and applies identical blocking and padding, so even the full 25-lane input to **each** permutation already occurred. Delete all but the first occurrence of each input in execution order. The two projected traces coincide, including intervening unchanged sponge calls. Equivalently a classical lazily sampled permutation with persistent forward/inverse table can use the same fresh draws and ends with the same table, since every omitted forward call is a hit. This gives a simulation boundary for a later mechanization. Full logs, query counters, budget-triggered aborts, quantum access and extraction from explicit witnesses need separate arguments. A consumer needing the paths can retain the bytes and rerun ordinary decoding under the same permutation.

## Sharp work saved

Write q for query count, d for distinct count, r for stored row words, S for missing siblings. The existing wire size and unprune work analyses ([#27](https://github.com/MuncleUscles/verified-ethereum/pull/27), [#60](https://github.com/MuncleUscles/verified-ethereum/pull/60)) concern the shared decoder. Here its hash work stays fixed. The removed **additional** calls on a successful checked visit are

    D = q (h + 1 + floor(w/17))
    B = 16 + 4q + 8rd + 32S    phase bytes excluding outer framing

The 136-byte rate charges one padded block even at an exact multiple. Each parent takes one block. On a wrong root after shape and position pass, only the first path was folded, so save D/q. On other visit failures or replay save zero. Thus D is at most 9,216 under q ≤ 256, h ≤ 32, w ≤ 64. Eight independent visits can save 73,728 at this interface.

For the density bound, descend from the root through occupied children. Whenever both exist choose the one with fewer distinct leaves (break ties arbitrarily). Each such step at least halves the positive count, so at most floor(log2 d) ≤ 8 steps branch. Every other step witnesses a different carried sibling. Hence S ≥ max(0,h−8). Dropping row bytes and maximizing the increasing function of q gives

    D/B ≤ 256(h+4) / (1040 + 32 max(0,h−8)).

This increases through h=8 and then still increases since 1040−32·12 > 0. At h=32 choose Q=0,…,255, w=64 and all-zero leaves (r=0). They fill an aligned subtree with exactly 24 carried siblings above it. Supply arbitrary digest bytes there and call with the decoded root and matching parameters. This realizes 9,216/1,808 = 576/113, also attaining the absolute maximum. These are sharp syntactic interface bounds. WHIR fixes its own parameters and challenges, so no claim of an accepting execution at the extremum or a measured speedup follows.

## Reproduce

Run this block with Bash and GNU sed at the root of a clean pinned leanVM checkout (tested with rustc 1.100.1). It copies the actual Rust modules, derives the compact reader by deleting path bookkeeping, instruments Keccak-f and compares the original transcript against a one-phase implementation. Expect `ok`. The finite checks cover every ordered vector of one to three queries through height three at four widths, both modes, repeated visits, two cap cases and truncations, bit flips and trailing data on one phase. The general argument above is manual. No Lean proof or upstream change is claimed.

```bash
set -eu
test "$(git rev-parse HEAD)" = d3228718029c792de015f75f469624ba2ac8f080
t=$(mktemp -d)
trap 'rm -rf "$t"' EXIT
cp -R crates/verifier/src "$t/src"
cd "$t/src"
echo 'fn main(){wire::run()}' >> lib.rs
echo "impl Transcript<'_>{pub fn off(&self)->usize{self.opening_offset}}" >> transcript.rs
sed -i '/^pub fn keccak_f(/a\    crate::wire::LOG.lock().unwrap().push(*a);' hash.rs
# COMPACT
sed -n '/^fn read_phase(/,/^}/{
 s/read_phase/small/
 s/Option<Vec<MerklePath>>/Option<C>/
 s/for level in/for _ in/
 /let mut siblings =/d
 /siblings.insert/d
 /for path in &mut distinct {/,/^        }/d
 /let path = |query/d
 s/Some(queries.iter().map(path).collect())/Some((queries,height,leaf_words,distinct,Digest(nodes[\&0])))/
 p
}' wire.rs > small
cat small >> wire.rs
cat >> wire.rs <<'RS'
type C=(Vec<u64>,usize,usize,Vec<MerklePath>,Digest);
fn visit<'a>(c:&'a C,o:&mut usize,check:bool,root:Digest,n:u64,q:&[u64],w:usize)
 -> Result<Vec<&'a [K]>,Err>{
 let h=crate::multilinear::log2_strict(n)?;
 if *o!=0{return Err(Err::MerkleOpeningMissing)}
 *o+=1;
 if h!=c.1 || w!=c.2{return Err(Err::MerkleOpeningShape)}
 if q!=c.0{return Err(Err::MerkleOpeningPosition)}
 if check && root!=c.4{return Err(Err::MerkleRootMismatch)}
 Ok(q.iter().map(|i|{
  let j=c.3.binary_search_by_key(i,|p|p.leaf_index).unwrap();
  &c.3[j].leaf[..]
 }).collect())
}
RS
cat >> wire.rs <<'RS'
use crate::{Digest,Transcript,VerifierError as Err};
pub static LOG:std::sync::Mutex<Vec<[u64;25]>>=std::sync::Mutex::new(Vec::new());
fn take()->Vec<[u64;25]>{std::mem::take(&mut *LOG.lock().unwrap())}
fn unique(v:Vec<[u64;25]>)->Vec<[u64;25]>{
 let mut seen=std::collections::HashSet::new();
 v.into_iter().filter(|x|seen.insert(*x)).collect()
}
fn parse(b:&[u8])->Option<C>{
 let mut r=Reader(b);
 let c=small(&mut r)?;
 r.0.is_empty().then_some(c)
}
fn trial(q:Vec<u64>,h:usize,w:usize,zero:bool){
 let paths=q.iter().map(|&i|{
  let mut leaf=vec![K(0);w];
  if !zero && w>0 {leaf[w-1]=K(i+1)}
  MerklePath{leaf_index:i,leaf,siblings:(0..h).map(|l|[(i as u8)^l as u8;32]).collect()}
 }).collect::<Vec<_>>();
 let mut b=vec![];
 write_phase(&mut b,&paths);
 if zero && q[0]==0 {assert_eq!(b.len(),1808)}
 take();
 let c=parse(&b).unwrap();
 let first=take();
 let bytes=[&[0u8,0,0,0,1,0,0,0][..],&b].concat();
 let p=Proof::from_bytes(&bytes).unwrap();
 assert_eq!(take(),first);
 for check in [false,true] {
  for mode in 0..8 {
   let mut root=c.4;
   if mode==1 {root.0[0]^=1}
   let mut pos=q.clone();
   if mode==2 {pos.pop();}
   if mode==3 {pos.reverse()}
   let n=match mode {4=>3,6=>2u64<<h,7=>0,_=>1u64<<h};
   let width=w+usize::from(mode==5);
   let mut t=Transcript::new(&p,root,root,check);
   take();
   let mut off=0;
   for _ in 0..2 {
    let got=t.merkle(root,n,&pos,width);
    let more=take();
    let want=visit(&c,&mut off,check,root,n,&pos,width);
    assert!(take().is_empty());
    assert_eq!((&got,t.off()),(&want,off));
    let k=match got {
     Ok(_) if check=>q.len(), Err(Err::MerkleRootMismatch)=>1, _=>0
    };
    assert_eq!(more.len(),k*(h+1+w/17));
    assert_eq!(unique([first.clone(),more].concat()),unique(first.clone()));
   }
  }
 }
}
pub fn run(){
 for h in 0..=3 {
  for n in 1..=3 {
   for s in 0u64..1<<(h*n) {
    let q:Vec<_>=(0..n).map(|j|(s>>(h*j))% (1<<h)).collect();
    for w in [0,1,17,34] {trial(q.clone(),h,w,false)}
   }
  }
 }
 trial(vec![u32::MAX as u64;256],32,64,true);
 trial((0..256).collect(),32,64,true);
 let mut b=vec![];
 write_phase(&mut b,&[MerklePath{leaf_index:1,leaf:vec![K(7)],siblings:vec![[9;32];2]}]);
 let old=|v:&[u8]|{
  let mut r=Reader(v);
  read_phase(&mut r).is_some() && r.0.is_empty()
 };
 let compare=|v:&[u8]|{
  take();
  let a=old(v);
  let calls=take();
  assert_eq!(a,parse(v).is_some());
  assert_eq!(calls,take())
 };
 for i in 0..b.len(){
  compare(&b[..i]);
  for bit in 0..8 {let mut v=b.clone();v[i]^=1<<bit;compare(&v)}
 }
 b.push(0);compare(&b);
 println!("ok");
}
RS
rustc --edition=2024 -O lib.rs -o "$t/test"
"$t/test"
```
