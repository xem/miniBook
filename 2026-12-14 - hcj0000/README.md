# miniBook in 1,129,871 bytes

The entry needs one HTML file and one binary file. It rebuilds the full text in a single `xmp` element without user input. The HTML includes a readable codec. The only fetch is for the [sibling file](https://github.com/xem/miniBook/issues/3#issuecomment-317208682) named `payload`.

| Runtime file | Bytes | SHA-256 |
| --- | ---: | --- |
| `index.html` | 8,454 | `26de236e49148cd43665db4c121835af565ff0fb948fd4b66b1f8640da74686d` |
| `payload` | 1,121,417 | `56f12095d89a4a62162860e59f063e11b2e8aec3a84a0dd2a94c0481093aa084` |
| **Total** | **1,129,871** | **40,129 bytes below 1,170,000** |

## Run the page

Serve the two files from the same folder over HTTP. For example, from the entry directory run `python -m http.server 8000 --bind 127.0.0.1` and visit [the local page](http://127.0.0.1:8000/index.html). No package installation or online model is required. Opening it directly as a local file can block the sibling fetch. Allow enough memory for a 512 MiB context table and other decoder state. The decoder yields to the page every 8,192 characters to keep progress visible.

## How the codec works

1. The source has an eight-byte constant header, the UTF-8 BOM and `<xmp>`. That leaves 5,324,813 input bytes to encode. A binary tree separates letters from layout and punctuation. Its shape is stored in the program. To build it I counted the lowercased symbols of the example, combined the two lowest-frequency nodes in each group repeatedly, breaking ties by their preorder strings, then joined the two roots. Case gets a separate decision after the letter. This lets substrings match across capitalization changes.
2. For each bit, predict from suffixes of the normalized text, partially typed words, earlier words, character classes, whitespace, line position and a recent matching substring. A two-way table keeps pairs of short discounted counts with the latest bit. The decoder learns the probability of each state online, separately for each context family.
3. Nine online logistic models mix those estimates and a few match signals. They specialize by tree node, word length, previous character, recent case pattern and other short contexts. A second layer combines their scores for each node. Both sides learn from the bit only after it is known. A fixed lookup table approximates the sigmoid using repeated squaring.
4. A 32-bit arithmetic interval emits or consumes the common high bytes. There are no saved neural weights or external dictionaries. The decoder creates an `xmp` node directly and sets its text content, preserving newlines, leading spaces and all literal punctuation.

## Verification

Original source: the exact bytes of [example/index.html](https://xem.github.io/miniBook/example/index.html), Git blob `c168fc0c7b4c9618ad16f22e1e43b91ff5debab2`. The source and the reconstructed UTF-8 file both have 5,324,821 bytes with SHA-256 `cc94a0eee2e5912e7cf2523abb02e0eb020b94e51e61b695204481771a5551a8`.

In a local Microsoft Edge test, a separate harness loaded the two unmodified files in a frame, verified that the only remaining body element was an `xmp`, restored the eight-byte header and checked the SHA-256 of the UTF-8 result. The check took 216.2 seconds on this run. Timing will vary by machine. A separate Node.js round trip also matched the input byte for byte.

## Reproduce from the original

Save the complete block below as `rebuild.mjs` in an empty working directory. Use LF line endings for the HTML and an unmodified copy of the challenge input, including its BOM. Run `node rebuild.mjs /path/to/miniBook/example/index.html`. Node.js 24.22.3 was used. The script checks the input, writes both scored files under `rebuilt/`, then decompresses and compares every byte. It uses only built-in Node modules and no network access.

I used OpenAI Codex for the design, implementation, experiments and verification. The script includes the entire model. Python was used for local file inspection and symbol counts. There is no compilation or minification step.

```js
import fs from "node:fs"
import {createHash} from "node:crypto"
import assert from "node:assert/strict"
const sha=b=>createHash("sha256").update(b).digest("hex")
const original=fs.readFileSync(process.argv[2])
assert.equal(sha(original),"cc94a0eee2e5912e7cf2523abb02e0eb020b94e51e61b695204481771a5551a8")
const source=original.subarray(8)
// One adaptive model is used in both directions. No offline model weights.
async function book(data, writing=false, N=5324813, report) {
  const U8=Uint8Array, I32=Int32Array, F=Float32Array, mul=Math.imul
  const text=new U8(N), src=new U8(N), result=writing?new U8(N+20000):null
  let a=0,b=4294967295,k=0,x=0
  if(!writing) for(let j=0;j<4;j++)x=(x*256+data[k++])>>>0
  // The tree groups normalised letters, and groups layout and punctuation.
  const spec="^^^^t^^c^v^^^zq^jxk^wy^e^^m^pbr^^^hn^si^^^uda^o^^gfl^^^.,^^^^^^^^^(^^704^^3^^^}&<91^\"^^2^6^8|^^_5):^][-;^^!?'\n "
  const tree=new I32(256), paths=new I32(128)
  let cp=0,tn=0
  function node(path,step){
    const c=spec.charCodeAt(cp++)
    if(c!==94){paths[c]=path;return -c}
    const u=++tn
    tree[u*2]=node(path,step+step)
    tree[u*2+1]=node(path+step,step+step)
    return u
  }
  node(0,1)
  // Fixed, deterministic maps between the probability and log-odds scales.
  const sigmoid=new F(8193), stretch=new F(65537)
  for(let t=0;t<=8192;t++){
    let z=1+(4096-t)/33554432
    for(let i=0;i<17;i++)z*=z
    sigmoid[t]=1/(1+z)
  }
  for(let i=0,l=1;i<=65536;i++){
    while(l<8192 && (sigmoid[l]+sigmoid[l-1])*32768<i) l++
    stretch[i]=(l-4097)/256
  }
  // A compact state counts recent 0 and 1 events with recency discount.
  const S=2048, nx0=new I32(S),nx1=new I32(S),pri=new F(S),aux=new F(S)
  const M=64, rp=new F(M*S), seen=new U8(M*S)
  for(let s=0;s<S;s++){
    const u=s>>6,v=(s>>1)&31
    const weaken=h=>h<4?h:h<7?h-1:5+(h>>3)
    nx0[s]=(Math.min(31,u+1)<<6)+(weaken(v)<<1)
    nx1[s]=(weaken(u)<<6)+(Math.min(31,v+1)<<1)+1
    const p=(v+.19)/(u+v+.38)
    pri[s]=stretch[(p*65536)|0]
    aux[s]=(!u || !v)?pri[s]:0
    for(let m=0;m<M;m++)rp[m*S+s]=p
  }
  const B=27, slots=1<<B, store=new I32(slots), keys=new I32(M)
  const tags=new I32(M),address=new I32(M), state=new I32(M), sm=new I32(M)
  const K=9,D=2*M+6
  const features=new F(D), w=new F(D*33536), pos=new I32(K)
  const scores=new F(K), feedback=new F(K), second=new F(256*K)
  second.fill(1/K)
  const letters=new I32(22),match=new I32(1<<22)
  let hit=-1,len=0
  let word=0,w1=0,w2=0,w3=0,w4=0,wl=0,wlen=0
  let kinds=0,sounds=0,lettersOnly=0,shape=0,layout=0,digit=0,previous=0,last=0
  let indent=0,col=0,active=0,above=0,since=0
  let m=0
  function add(code){
    keys[m]=(code^mul(m+1,0x6d2b79f5))
    m++
  }
  for(let i=0;i<N;i++){
    const last2=text[i-2]|0,last3=text[i-3]|0,last4=text[i-4]|0
    const mh=(mul(letters[5],0x9e3779b1)>>>10)
    if(len===0 && (hit=match[mh])>0 && text[hit-1]===last)len=5
    match[mh]=i
    const guess=len?text[hit]:0
    let guesspath=paths[guess],matching=len>0
    const typ=(kinds&63)*16+Math.min(wl,15)
    const format=Math.min(col,24)*16+Math.min(indent,15)
    m=0
    add(0)
    for(let j=1;j<=6;j++)add(letters[j])
    add(letters[8]);add(letters[11]);add(letters[16]);add(letters[21])
    add(word)
    add(mul(w1,31)+word)
    add(mul(w2,43)+word)
    add(mul(w3,37)+word)
    add(mul(w4,41)+word)
    add(mul(w2,10007)+mul(w1,31)+word)
    add(mul(w3,31337)+mul(w2,10007)+mul(w1,31)+word)
    add(mul(w1,83)+last)
    add(mul(w1,133)+letters[2])
    add(lettersOnly)
    add(last2)
    add(last3*131+last)
    add(last4*65537+letters[2])
    add(sounds&65535)
    add(kinds&262143)
    add(mul(kinds&32767,131)+last)
    add(mul(kinds&2097151,331)+letters[2])
    add(mul(sounds&65535,883)+letters[3])
    add((shape&65535)*256+last)
    add(mul(word,17)+(kinds&4095))
    add(mul(w1,737)+mul(word,31)+(kinds&63))
    add((wlen&127)*65537+word)
    add(mul(format,673)+letters[2])
    add(mul(indent,131071)+word)
    add(mul(layout&65535,311)+letters[3])
    add((previous*256+last)*32+(shape&31))
    add(col*64+(kinds&63))
    add((shape&4095)*32+(kinds&31))
    add((last2*128+last)*128+Math.min(since,127))
    const ref=writing?data[i]:0, lower=ref>=65 && ref<=90 ? ref+32:ref
    let path=paths[lower], n=1, normal,rawSymbol
    for(;;) {
      const casebit=n>63
      let dim=0,order=0
      const salt=mul(n,0x41c64e6d)
      features[dim++]=1
      for(let j=0;j<m;j++){
        let hash=keys[j]+salt|0
        hash=mul(hash^(hash>>>16),0x45d9f3b)
        hash=mul(hash^(hash>>>16),0x45d9f3b)
        let ix=(hash>>>(33-B))*2
        const tag=(hash&0xffff)<<11
        let v=store[ix]
        if((v&~2047)!==tag) {
          const z=store[ix+1]
          if((z&~2047)===tag || ((v>>>6&31)+(v>>>1&31)>=(z>>>6&31)+(z>>>1&31) && z)){
            v=z;ix++
          }else if(!z){v=z;ix++}
        }
        const st=(v&~2047)===tag?(v&2047):0
        address[j]=ix
        state[j]=st
        sm[j]=j*S+st
        if(j<=9 && st)order=j
        const q=rp[j*S+st]
        features[dim++]=stretch[q*65536|0]
        features[dim++]=aux[st]
        tags[j]=tag
      }
      const sign=matching?((casebit?src[hit]<97:guesspath&1)?1:-1):0
      const ml=matching?Math.min(15,len):0
      features[dim++]=sign*3
      features[dim++]=sign*Math.min(len/3,8)
      pos[0]=n
      pos[1]=128+last*16+(casebit?0:Math.min(15,n))
      pos[2]=2176+(typ&1023)
      pos[3]=3200+(kinds&4095)
      pos[4]=7296+(shape&255)*16+Math.min(n,15)
      pos[5]=11392+order*128+n
      pos[6]=12672+ml*128+n
      pos[7]=14720+Math.min(7,wl)*128+n
      pos[8]=15744+last*128+n
      let norm=120
      for(let j=0;j<dim;j++) norm+=features[j]*features[j]
      const st2=n*K
      let logit=0
      for(let j=0;j<K;j++){
        let sum=0,off=pos[j]*D
        for(let h=0;h<dim;h++)sum+=features[h]*w[off+h]
        const value=Math.min(14,Math.max(-14,sum))
        scores[j]=value
        feedback[j]=sigmoid[(4096.5+value*256)|0]
        logit+=value*second[st2+j]
      }
      const p=sigmoid[Math.min(8192,Math.max(0,4096.5+logit*256))|0]
      const threshold=(p*65534+1)|0
      const mid=a+Math.floor((b-a)*threshold/65536)
      const bit=writing?(casebit?+(ref<97):path&1):+(x<=mid)
      if(bit)b=mid
      else a=mid+1
      while((a>>>24)===(b>>>24)){
        if(writing)result[k++]=a>>>24
        else x=((x<<8)|data[k++])>>>0
        a=(a<<8)>>>0
        b=((b<<8)|255)>>>0
      }
      const ng=bit?nx1:nx0
      for(let j=0;j<m;j++){
        store[address[j]]=tags[j]|ng[state[j]]
        const idx=sm[j],u=seen[idx]
        if(u<190)seen[idx]=u+1
        rp[idx]+=(bit-rp[idx])/(u+4)
      }
      const learn=1.5/norm
      for(let j=0;j<K;j++){
        second[st2+j]+=(bit-p)*scores[j]*.00035
        const off=pos[j]*D, delta=learn*(bit-feedback[j])
        for(let h=0;h<dim;h++) w[off+h]+=features[h]*delta
      }
      if(casebit){rawSymbol=normal-32*bit;break}
      if((guesspath&1)!==bit)matching=false
      path>>>=1; guesspath>>>=1
      n=tree[n*2+bit]
      if(n<0){
        normal=-n
        if(normal<97){rawSymbol=normal;break}
        n=64+normal-97
      }
    }
    text[i]=normal
    src[i]=rawSymbol
    if(guess && guess===normal){hit++;len++}else len=0
    for(let j=21;j>=1;j--) letters[j]=mul(letters[j-1],131)+normal
    let ch=normal,kind=0
    if(ch>=97){
      wl++
      word=mul(word,33)+ch
      lettersOnly=mul(lettersOnly,32)+ch-96
      kind=rawSymbol===normal?1:2
    }else{
      if(wl){
        w4=w3;w3=w2;w2=w1;w1=word;word=0
        wlen=wlen*8+Math.min(wl,7)
        wl=0
      }
      kind=ch===32?0:ch===10?3:ch===39?4:ch===44?5:ch===46?6:7
    }
    const sound=ch>=97?((0x104111>>((ch-97)&31))&1?1:2):ch===32?0:3
    sounds=sounds*4+sound|0
    shape=shape*2+(rawSymbol!==normal)|0
    kinds=kinds*8+kind|0
    layout=layout*2+(ch<97)|0
    if(ch===10){col=0;indent=0}
    else{if(!wl && ch===32 && col===indent)indent++;col++}
    since=kind>=5?0:since+1
    previous=last;last=ch
    if(!writing && i%8192===8191){ report(i+1); await new Promise(done=>setTimeout(done,0)) }
  }
  if(!writing)return src
  for(let j=3;j>=0;j--)result[k++]=a>>>(j*8)
  return result.slice(0,k)
}
const page=core=>'<meta charset=utf-8><title>miniBook</title><p>Loading text...</p><script>\n'+
core.trim()+'\n'+
String.raw`(async()=>{
  const r=await fetch("payload")
  if(!r.ok) throw Error("payload "+r.status)
  const bytes=await book(new Uint8Array(await r.arrayBuffer()),false,5324813,n=>{
    document.querySelector("p").textContent="Reading Shakespeare... "+Math.floor(n*100/5324813)+"%"
  })
  const x=document.createElement("xmp")
  x.textContent=new TextDecoder().decode(bytes)
  document.body.replaceChildren(x)
})().catch(e=>document.querySelector("p").textContent="Could not open the book. Serve this folder over HTTP. "+e.message)
</script>
`

const html=Buffer.from(page("// One adaptive model is used in both directions. No offline model weights.\n"+book.toString().replace(/\r\n/g,"\n")))
assert.equal(sha(html),"26de236e49148cd43665db4c121835af565ff0fb948fd4b66b1f8640da74686d")
const payload=await book(source,true)
assert.equal(sha(payload),"56f12095d89a4a62162860e59f063e11b2e8aec3a84a0dd2a94c0481093aa084")
assert.equal(html.length+payload.length,1129871)
fs.mkdirSync("rebuilt",{recursive:true})
fs.writeFileSync("rebuilt/index.html",html)
fs.writeFileSync("rebuilt/payload",payload)
console.log("Wrote both files",html.length,payload.length,html.length+payload.length)
const text=Buffer.from(await book(payload,false,source.length,()=>{}))
const recovered=Buffer.concat([Buffer.from("\ufeff<xmp>"),text])
assert.deepEqual(recovered,original)
console.log("Round trip OK",recovered.length,sha(recovered))
```
