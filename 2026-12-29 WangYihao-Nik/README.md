# miniBook | Yihao WANG

Runtime size **1,041,459 bytes** for the original 5,324,821 bytes. The table counts all files loaded by the page.

| File | Bytes | Role |
|---|---:|---|
| index.html | 362 | Start the worker and display the result |
| d | 7,004 | Minified JavaScript worker in a zlib stream |
| p | 1,034,093 | Encoded text |
| **Total** | **1,041,459** | **19.5586% of the input** |

## Running the entry

Serve this folder over HTTP with both sibling files accessible. For example, from the entry directory run

```sh
python -m http.server 8030 --bind 127.0.0.1
```

Open http://127.0.0.1:8030/ in a recent browser with Web Workers and DecompressionStream. The page works without input, fetches only d and p, and places a single XMP element in the body when decoding finishes. The worker learns during decoding. Allow about 18 minutes on a comparable machine. The page does not load this README.

## Method

The broad decomposition into word groups, words and formatting draws on [Felix Tudose’s entry #15](https://github.com/xem/miniBook/pull/15). This entry has its own grouping procedure, predictors, encoder and decoder. Only the challenge example supplies text to the encoder.

The encoder splits the [challenge input](https://github.com/xem/miniBook/blob/gh-pages/example/index.html) into 910,662 alphabetic runs and their intervening text. Each multi-letter word appearing entirely in capitals has its own lexical identity. A separate stream restores exact case, including mixed-case spellings.

1. **Category sequence.** The encoder partitions the vocabulary into 128 categories by repeatedly moving word types between groups to concentrate transition counts. A hierarchical ordering puts categories with similar neighbours near one another. The decoder receives the resulting group sequence in the compressed data. It predicts each binary choice using short and long contexts and an ensemble of two online recurrent networks trained from the previously restored groups. Both networks have 160 units and update after blocks of 32 categories. One uses a fixed learning rate, and one gradually reduces its rate.
2. **Words inside a category.** The decoder assigns identifiers as each category gains new words. With the whole group sequence known, predictors can look to both sides. The model tracks time since last use, decaying counts, play boundaries, and how often a particular word fit comparable contexts. Online embeddings predict which word in the group to use. The encoder includes the play boundaries and a flag for groups dominated by all-capital tokens. The latter tracks the two most recent possible speakers.
3. **Spelling.** Word labels can now be ordered by how often they occurred. The decoder learns letter contexts from restored spellings in reverse character order. It also scores common variations of earlier words by adding or removing short endings. This prediction may be wrong at any time. The coded bits determine the exact letters.
4. **Formatting.** With all lower-case words known, the decoder learns likely gaps from adjacent words, line length, approximate syllable counts, and recent punctuation. A growing table represents recurring gaps. The encoder normalizes runs of six or more spaces to a reserved symbol absent from the input. After finishing the layout, the decoder uses visible line lengths to predict right-aligned stage directions. If neither usual width applies, the stream gives the exact run length. Letter case is restored here.

The same binary arithmetic coder receives the predictors in each pass. It starts a fresh interval between streams. All neural weights start from fixed initial values and adapt from the decoded prefix. The model uses no external vocabulary or trained weights.

## Build and verification

Chrome for Testing 145.0.7632.6 on Windows completed a local run in 1,102.22 seconds. The observed peak summed resident memory for the browser process tree was 1,451,941,888 bytes. The final body held a single XMP element containing 5,324,813 characters. Reattaching the original prefix produced the reference digest below. Runtime and memory depend on the machine. The adaptive models use floating-point arithmetic. This run tested Chromium with V8. Other JavaScript engines remain unverified.

The encoder uses a C++17 lexical grouping pass compiled with MSVC, Python with NumPy and SciPy for preparation and hierarchical ordering, and Node.js 24 for the arithmetic and neural coding passes. Terser 5.44.1 folds encoder-only branches out of the worker before Zopfli 0.4.3 compresses the source in zlib format. The browser reads one zlib stream containing JavaScript, then runs that code in a dedicated worker to restore the text.

To check the output, prefix the XMP text with a UTF-8 BOM and the five ASCII bytes of the XMP opening tag in lower case, then compare it byte for byte with the repository example. A browser console check follows.

```js
const text = document.querySelector("xmp").textContent
const bytes = new TextEncoder().encode("\ufeff<xmp>" + text)
const hash = new Uint8Array(await crypto.subtle.digest("SHA-256", bytes))
console.log(bytes.length, Array.from(hash, v => v.toString(16).padStart(2,"0")).join(""))
```

Expected byte count and SHA-256 values

```
5324821  cc94a0eee2e5912e7cf2523abb02e0eb020b94e51e61b695204481771a5551a8  example/index.html
362  68d6c12fd1502fd0b4807fe0d3dcb761a03089e0eb076c5046583d8b9b13b9d2  index.html
7004  669a57976b361f60d10de9e8100635a013e3987bfc70c2fa0fe1e1f34dd319c5  d
1034093  d45bf8d54c71d25321e7f2d06e15ec74bb778caebceee64b16bcb541aa5d4690  p
```

## Uncompressed page source

```html
<!doctype html><script type=module>let w=new Worker(URL.createObjectURL(new Blob([await new Response((await fetch("d")).body.pipeThrough(new DecompressionStream("deflate"))).blob()],{type:"text/javascript"})));w.onmessage=e=>document.body.appendChild(document.createElement("xmp")).textContent=e.data;w.postMessage(await(await fetch("p")).arrayBuffer())</script>
```

## Uncompressed worker source

This is the readable implementation with the decoder settings fixed. The conditional encoder branches help describe the pairing between each source symbol and its decoding step. Terser removes those branches when preparing the worker.

```js
const ENC=false, stage=0, K=128, L=7, n=910662
onmessage=e=>postMessage(restore(new Uint8Array(e.data)))
'use strict';
// The restoring entry point accepts the byte array from the p file.
function restore(data){
 let low=0,high=0xffffffff,head=0,ptr=0,out=[];
 if(!ENC)for(let j=0;j<4;j++)head=(head*256+data[ptr++])>>>0;
 function code(p,y){
  let mid=low+Math.floor((high-low)*p/32768);
  if(!ENC)y=head<=mid?1:0;
  if(y)high=mid;else low=mid+1;
  while((low^high)>>>24===0){
   if(ENC)out.push(high>>>24);
   else head=(head*256+(data[ptr++]||0))>>>0;
   low=(low<<8)>>>0;high=((high<<8)|255)>>>0
  }
  return y
 }
 function reset(){
  if(ENC)for(let j=3;j>=0;j--)out.push(low>>>(j*8)&255);
  else{head=0;for(let j=0;j<4;j++)head=(head*256+data[ptr++])>>>0}
  low=0;high=0xffffffff
 }
 const I=Int32Array,U=Uint32Array,F=Float32Array,im=Math.imul;
 const hash=x=>im(x^(x>>>16),-1640531527);
 const bits=x=>32-Math.clz32(x);
 let phase=0;
 const log=new F(4096),sq=new U(8193);
 for(let j=0;j<4096;j++)log[j]=Math.log(j+.18);
 for(let j=-4096;j<=4096;j++)sq[j+4096]=Math.max(1,Math.min(32767,Math.round(32768/(1+Math.exp(-j/256)))));
 const N=null||25,M=128,cache=new U(1<<N),ix=new I(M),state=new U(M),vec=new F(M),weights=new F(32768*M),models=new I(M),keys=new I(M);
const H=128||48,nnin=new F(H*270000),gn=new F(nnin.length),hid=new F(H),dh=new F(H),oh=new F(H),base=new I(104),rank=new I(1<<21),pn=new I(4<<15);
 let extra=[],ns=0,nf=0,rows=0,rootword=0,seed=7;
 function put(i){base[nf++]=i*H}
 function start(i,g,a,b,c,d,x,y,z){
   nf=0;
   put(a);put(K+b);put(2*K+c);put(3*K+d);put(4*K+(cls[i+3]|0));put(5*K+(cls[i-3]|0));
   put(8*K+rank[x]);put(8*K+26000+rank[y]);put(8*K+52000+rank[z]);
   put(6*K+g);
   put(8*K+78000+rank[word[i]]);
   put(8*K+104000+rank[word[i+1]]);
   put(8*K+130000+rank[word[i+2]]);
   put(8*K+156000+rank[word[i+3]]);
   for(let j=0;j<extra.length;j++)put(188000+512*j+(extra[j]&511));
   rootword=g*32768;
   hid.fill(0);dh.fill(0);
   for(let j=0;j<nf;j++){
    let ix=base[j];for(let t=0;t<H;t++)hid[t]+=nnin[ix+t]
   }
   for(let t=0;t<H;t++)hid[t]/=Math.sqrt(1+hid[t]*hid[t])
 }
 function finish(w){

   for(let t=0;t<H;t++)dh[t]*=Math.pow(1-hid[t]*hid[t],1.5);
   for(let j=0;j<nf;j++){
    let ix=base[j];for(let t=0;t<H;t++){
      let r=ix+t,delta=dh[t];
      gn[r]=(null||.9995)*gn[r]+delta*delta;
      nnin[r]+=(0.022||.024)*delta/Math.sqrt(gn[r]+.01)
    }
   }
 }
 let row=0,unk=0,p0=0;
 function forecast(h){
   let key=rootword+h;
   if(!pn[key]){
    let r=(240000+ ++rows)*H;
    if(r>=nnin.length)throw Error("overflow "+rows);
    pn[key]=r;
    for(let t=0;t<H;t++){
      seed^=seed<<13;seed^=seed>>>17;seed^=seed<<5;
      nnin[r+t]=seed*5e-11
    }
   }
   row=pn[key];let s=0;
   for(let t=0;t<H;t++)s+=nnin[row+t]*hid[t];
   return s
 }
 function learn(y,p){
   let e=y-p;
   for(let t=0;t<H;t++){
    let r=row+t;
    dh[t]+=nnin[r]*e;
    let delta=e*hid[t];
    gn[r]=(null||.9995)*gn[r]+delta*delta;
    nnin[r]+=(0.073||.067)*delta/Math.sqrt(gn[r]+.04)
   }
 }
function sequence(h,B,eta,beta,q0,a0){
 const A=h*4,U=K*A,O=U+h*A,bias=O+K*h,Z=bias+K;
 let W=new F(Z),G=new F(Z),M=new F(Z),V=new F(Z),x=new F((B+1)*h),r=new F(x.length),q=new F(A*B),p=new F(B*K),ex=new F(h),er=new F(h),d=new F(A),tree=new F(2*K);
 let random=781;
 for(let j=0;j<Z;j++){
  random^=random<<13;random^=random>>>17;random^=random<<5;
  W[j]=random/2147483648*(j<U?.3:.085)
 }
 for(let j=0;j<K;j++)for(let z=h;z<h*2;z++)W[j*A+z]++;
 const exp=new F(8193),sig=new F(16385);
 for(let j=0;j<exp.length;j++)exp[j]=Math.exp(-j/512);
 for(let j=-8192;j<=8192;j++)sig[j+8192]=1/(1+Math.exp(-j/512));
 function gate(x){return sig[Math.max(0,Math.min(16384,8192+Math.round(x*512)))]}
 function tan(x){return gate(2*x)*2-1}
 function predict(i){
  let b=i%B,j=cls[i-1]|0,a=b*h,s=b*A,l=b*K;
  for(let z=0;z<A;z++)q[s+z]=W[j*A+z];
  for(let t=0;t<h;t++){
   let ix=U+t*A,xt=x[a+t];
   for(let z=0;z<A;z++)q[s+z]+=W[ix+z]*xt
  }
  for(let z=0;z<h;z++){
   let I=q[s+z]=gate(q[s+z]),f=q[s+h+z]=gate(q[s+h+z]),o=q[s+2*h+z]=gate(q[s+2*h+z]),m=q[s+3*h+z]=tan(q[s+3*h+z]);
   r[a+h+z]=I*m+f*r[a+z];x[a+h+z]=o*tan(r[a+h+z])
  }
  for(let z=0;z<K;z++)p[l+z]=W[bias+z];
  for(let t=0;t<h;t++){
   let ix=O+t*K,xt=x[a+h+t];for(let z=0;z<K;z++)p[l+z]+=xt*W[ix+z]
  }
  let max=-1e9,sum=0;
  for(let z=0;z<K;z++)max=Math.max(max,p[l+z]);
  for(let z=0;z<K;z++)sum+=p[l+z]=exp[Math.min(8192,Math.round(512*(max-p[l+z])))];
  for(let z=0;z<K;z++)tree[K+z]=p[l+z]/=sum;
  for(let z=K-1;z;z--)tree[z]=tree[z*2]+tree[z*2+1]
 }
 let r1=1,r2=1;
 function fit(i){
  if(i%B!==B-1)return;
  er.fill(0);ex.fill(0);
  for(let b=B-1;b>=0;b--){
   let t=i+b-B+1,j=cls[t-1]|0,a=b*h,s=b*A,l=b*K;
   p[l+cls[t]]--;
   for(let z=0;z<K;z++)G[bias+z]+=p[l+z];
   for(let v=0;v<h;v++){
    let ix=O+v*K,dx=ex[v],xt=x[a+h+v];
    for(let z=0;z<K;z++){dx+=p[l+z]*W[ix+z];G[ix+z]+=p[l+z]*xt}
    let I=q[s+v],f=q[s+h+v],o=q[s+2*h+v],m=q[s+3*h+v],u=tan(r[a+h+v]),dr=er[v]+dx*(1-u*u)*o;
    d[v]=dr*m*I*(1-I);d[h+v]=dr*r[a+v]*f*(1-f);d[2*h+v]=dx*u*o*(1-o);d[3*h+v]=dr*I*(1-m*m);
    er[v]=dr*f
   }
   for(let z=0;z<A;z++)G[j*A+z]+=d[z];
   for(let v=0;v<h;v++){
    let ix=U+v*A,dx=0,xt=x[a+v];
    for(let z=0;z<A;z++){dx+=d[z]*W[ix+z];G[ix+z]+=d[z]*xt}
    ex[v]=dx
   }
  }
  r.copyWithin(0,B*h);x.copyWithin(0,B*h);
  let rate=eta*(q0?Math.pow(1+(i-B+1)/q0,-a0):1)*Math.sqrt(1-(r2*=beta))/(1-(r1*=.9));
  for(let z=0;z<Z;z++){
   let u=Math.max(-1,Math.min(1,G[z]));
   M[z]=M[z]*.9+.1*u;V[z]=V[z]*beta+(1-beta)*u*u;
   W[z]-=rate*M[z]/(Math.sqrt(V[z])+1e-6);
   G[z]=0
  }
 }
 return {fit,predict,tree}
}
 const seq=sequence(160||96,32||32,0.0045||.005,0.999||.998,null,null);
 const aux=160?sequence(160,32,0.007,0.999,130000,0.57):null;

 // Category-conditioned word distributions and their online updates.
 const wd=(()=>{const H=56||40,V=25000,off=V*7+K*12+4096,Q=24,R=5,D=52;
 const W=new F((V+off)*H),G=new F(W.length),ctx=new F(H),der=new F(H),idx=new I(20),rank=new I(1<<21),ids=new I(n);
 const first=new I(1<<22),next=new I(n*Q),heads=new I(Q),last=new I(V),freqs=new I(V),occ=new I(K),rates=new F(V*R);
 const coef=new F((K+1)*D),acc=new F(coef.length),X=new F(2048*D),scores=new F(2048),sums=new Float64Array(2050),features=new F(D),grad=new F(D),touch=new I(2048);
 const h32=x=>{x=im(x^(x>>>16),569420461);x=im(x^(x>>>15),1935289751);return x^(x>>>15)};
 let ns=0,seed=7,cap=0,rootword=0,now=0;
 const sect=new I(n),beginning=new I(128),lastPlay=new I(V),counts=new I(V),featuresG=new I(K),born=new I(V),documents=new I(V);
 let book=0,bound=0,speaker=0,other=0;
 const hero=new I(K),lastSp=new I(V);
 function plays(){
  let marks=[];
  if(ENC)for(let i=1;i<n;i++)if(/\n\n\d{4}\n/.test(data.gaps[2*i]))marks.push(i);
  let get=(x,b)=>{let t=0;while(b--)t=2*t+code(16384,x>>>b&1);return t};
  if(ENC){
   let tall=new I(K),num=new I(K);
   for(let j=0;j<n;j++){
    let w=data.gaps[j*2+1];num[cls[j]]++;
    if(w.length>1&&w===w.toUpperCase())tall[cls[j]]++
   }
   for(let j=0;j<K;j++)hero[j]=+(tall[j]>.47*num[j])
  }
  for(let j=0;j<K;j++)hero[j]=get(hero[j],1);
  let z=get(marks.length,8);for(let j=0;j<z;j++)beginning[j+1]=get(marks[j]|0,20);
  beginning[z+1]=n;
 }
 const dec=[];
 for(let j=0;j<R;j++){let t=dec[j]=new F(n+1);for(let i=0;i<=n;i++)t[i]=Math.exp(-i/(8<<(3*j)))}
 function start(i,g,u,m,v,a,x,y,z,lim){
   if(!i)plays();
   if(i===beginning[book+1]){bound=i;book++;counts.fill(0);featuresG.fill(0);speaker=other=0}
   let t=ids[i-1]|0,b=ids[i-2]|0;
   const keys=[u,v,m,a,cls[i-3]|0,cls[i+3]|0,u+v*K,u+m*K,v+a*K,t,b,ids[i-3]|0,ids[i-4]|0,t+v*53001,b+u*53001,u+a*K,m+v*K,b+t*58001,cls[i-4]|0,cls[i+4]|0,speaker,other,speaker*257+u,speaker*257+v];
   for(let j=0;j<Q;j++){
    let k=h32(h32(keys[j])+g+K*j)>>>10;
    heads[j]=next[i*Q+j]=first[k]===i+1?0:first[k];first[k]=i+1
   }
   now=i;rootword=g;cap=lim;
   if(lim<=1)return;
   for(let j=0;j<10;j++)idx[j]=(j*K+(j===6?g:j<6?keys[j]:j<9?keys[j+11]:cls[i-5]|0))*H;
   for(let j=0;j<6;j++)idx[10+j]=(12*K+V*j+(ids[i-j-1]|0))*H;
   idx[16]=(off-4096+book)*H;
   idx[17]=(off-3800+(i>>13))*H;
   idx[18]=(off-3500+(i>>9))*H;
   idx[19]=(12*K+6*V+speaker)*H;
   ctx.fill(0);der.fill(0);X.fill(0,0,lim*D);
   for(let j=0;j<20;j++){
    let r=idx[j];for(let k=0;k<H;k++)ctx[k]+=W[r+k]
   }
   for(let j=0;j<H;j++)ctx[j]/=Math.sqrt(1+ctx[j]*ctx[j]);
   for(let j=0;j<lim;j++){
    let w=rank[j*K+g+1],dt=i-last[w],ct=freqs[w],r=j*D;
    let occs=counts[w],zone=featuresG[g];
    X[r+48]=+(w===speaker);
    X[r+49]=+(w===other);
    X[r+50]=+(speaker===lastSp[w]);
    X[r+51]=Math.log(1+dt/10);
    X[r+38]=Math.log((occs+.1)/(ct+.1));
    X[r+39]=Math.log(occs+1);
    X[r+40]=Math.log(documents[w]+1);
    X[r+41]=Math.log(1+book-born[w]);
    X[r+42]=+(book===born[w]);
    X[r+43]=+(occs>0);
    X[r+44]=Math.log(1+occs*occ[g]/(zone+3)/ct);
    X[r+45]=Math.log(1+book-lastPlay[w]);
    X[r+46]=Math.log((occs+.5)/(ct-occs+.5));
    X[r+47]=Math.min(10,zone)* +(occs>0);
    X[r]=Math.log(ct);X[r+1]=Math.log(dt);X[r+2]=+(dt<=3);
    for(let k=0;k<R;k++){
     let q=rates[w*R+k]*dec[k][dt];
     X[r+3+k]=Math.log1p(Math.min(i+1,1e5)/(8<<(3*k))*q/ct)
    }
   }
   for(let j=0;j<Q;j++){
    let pos=heads[j],len=0,nz=0;
    while(pos&&len<72){
     let k=pos-1;
     if(cls[k]===g){
      let jj=((word[k]-1)/K)|0;
      if(!X[jj*D+R+3+j]++)touch[nz++]=jj;
      len++
     }
     pos=next[k*Q+j]
    }
    let scale=occ[g]/(len+3);
    for(let k=0;k<nz;k++){
     let a=touch[k],r=a*D+R+3+j,val=X[r];
     if(j<6)X[r+Q]=Math.log1p(val);
     X[r]=Math.log1p(val*scale/freqs[rank[a*K+g+1]])
    }
   }
   let max=-1e9;
   for(let j=0;j<D;j++)features[j]=coef[j]+coef[(g+1)*D+j];
   for(let j=0;j<lim;j++){
    let r=(off+rank[j*K+g+1])*H,s=j*D,p=X[s];
    for(let t=0;t<D;t++)p+=X[s+t]*features[t];
    for(let t=0;t<H;t++)p+=W[r+t]*ctx[t];
    max=Math.max(max,p);scores[j]=p
   }
   for(let j=0;j<lim;j++)sums[j+1]=sums[j]+(scores[j]=Math.exp(scores[j]-max))
 }
 function finish(id){
   let w=rank[id],i=now,g=rootword;
   if(!w){
    rank[id]=w=++ns;
    let r=(off+w)*H;
    for(let t=0;t<H;t++){
     seed^=seed<<13;seed^=seed>>>17;seed^=seed<<5;W[r+t]=seed*5e-11
    }
   }else if(cap>1){
    grad.fill(0);
    for(let j=0;j<cap;j++){
     let v=rank[j*K+g+1],r=(off+v)*H,e=+(v===w)-scores[j]/sums[cap];
     for(let k=0;k<D;k++)grad[k]+=e*X[j*D+k];
     if(Math.abs(e)<1e-5)continue;
     for(let t=0;t<H;t++){
      let q=r+t;der[t]+=W[q]*e;let d=e*ctx[t];
      G[q]=(0.99965||.9999)*G[q]+d*d;W[q]+=(0.095||.129)*d/Math.sqrt(G[q]+.01)
     }
    }
    for(let k=0;k<D;k++)for(let a=0;a<2;a++){
     let z=k+a*(g+1)*D,e=grad[k];acc[z]=(a?.9999:.99995)*acc[z]+e*e;
     coef[z]+=(0.028||.045)*e/Math.sqrt(acc[z]+.05)
    }
    for(let j=0;j<H;j++){let q=1-ctx[j]*ctx[j];der[j]*=q*Math.sqrt(q)}
    for(let j=0;j<20;j++){
     let ix=idx[j];for(let t=0;t<H;t++){
      let r=ix+t,d=der[t];
      G[r]=(0.99965||.9999)*G[r]+d*d;W[r]+=(0.05||.065)*d/Math.sqrt(G[r]+.01)
     }
    }
   }
   for(let k=0;k<R;k++){let j=w*R+k;rates[j]=1+rates[j]*dec[k][i-last[w]]}
   if(!freqs[w])born[w]=book;
   lastSp[w]=speaker;
   if(hero[g]&&speaker!==w){other=speaker;speaker=w}
   if(!counts[w]++)documents[w]++;
   lastPlay[w]=book;featuresG[g]++;
   ids[i]=w;last[w]=i;freqs[w]++;occ[g]++
 }
 function forecast(h){
   if(h===30000)return 0;
   let a,b,c;
   if(h<32)a=(1<<h)-1,b=(2<<h)-1,c=cap;
   else{
    let xx=h&1023,r=(h>>10)-1-bits(xx);
    a=(xx<<(r+1))-1;b=((2*xx+1)<<r)-1;c=Math.min(cap,((xx+1)<<(r+1))-1);
   }
   return Math.log((sums[c]-sums[b]+1e-10)/(sums[b]-sums[a]+1e-10))
 }

 return {start,finish,forecast}})();
 const count=new F(1<<23),when=new I(1<<20),lastBit=[new I(1<<20),new I(1<<20)];
 const half=[32,256,2304,32768];
 let fg=0,ctime=0,root=0;
 const alpha=null||" abcdefghijklmnopqrstuvwxyz'-";
 let prefix=0;
 const fake=new U(1<<26),yes=new U(1<<24);
 function tease(str,weight,tbl){
  let m=0;
  if(1)str=[...str].reverse().join('');
  for(let j=0;j<=str.length;j++){
   let a=alpha.indexOf(str[j]||' '),ix=hash(m)&(tbl.length-32);
   let h=1;
   for(let k=4;k>=0;k--){
    let y=a>>>k&1,v=tbl[ix+h];
    if(((v>>>(16*y))&65535)<62000)tbl[ix+h]+=weight<<(16*y);
    h=h*2+y
   }
   m=im(m,37)+a
  }
 }
 let dim=0,u=0,bank=0,step=0;
 function init(g){phase=g;cache.fill(0);weights.fill(0)}
 function begin(){dim=0;u=0}
 function add(v){keys[dim]=hash(v+im(734737,dim));dim++}
 function model(v){models[u]=((u*4096+(v&4095))*M)|0;u++}
 // Mix context evidence, code a bit, then update the active counters.
 function bit(h,y){
  let salt=hash(h),p=0,sz=0,certain=0,seen=0;
  for(let j=0;j<dim;j++){
   let v=hash(keys[j]^salt),a=ix[j]=v>>>32-N,flag=(v&255)<<24;
   let t=cache[a];if((t&0xff000000)!==flag)t=flag;
   state[j]=t;
   let b=t&4095,w=(t>>>12)&4095;
   let d=log[w]-log[b];
   vec[p++]=d;vec[p++]=b&&w?0:d;
   if(b+w)seen++;if(b&&w)certain++;
  }
  let bin=(root+hash(h))>>>12;
  if(phase===1){
   let dt=ctime-when[bin];when[bin]=ctime;
   for(let j=0;j<4;j++){
    let ix=bin*8+2*j,r=Math.exp(-dt/half[j]),
       u=count[ix]*=r,v=count[ix+1]*=r;
    vec[p++]=Math.log((.1+v)/(.1+u))
   }
   let a=lastBit[0][bin],b=lastBit[1][bin];
   vec[p++]=a&&b?Math.max(-6,Math.min(6,Math.log((ctime-a+1)/(ctime-b+1)))):0;
   vec[p++]=a<b?1:a>b?-1:0
  }
  if(phase===0){
   let v=Math.log(seq.tree[h*2+1]/seq.tree[h*2]);
   if(aux){let u=Math.log(aux.tree[h*2+1]/aux.tree[h*2]);vec[p++]=(v+u)*.5;vec[p++]=v-u}
   else vec[p++]=v;
  }
  if(phase===1)vec[p++]=wd.forecast(h);
  if(phase===3&&fg){
    let sco=forecast(h);vec[p++]=sco;p0=1/(1+Math.exp(-sco-vec[0]))
  }
  if(phase===2){
    let q=(hash(prefix)&0x3ffffe0)+h;
    for(let j=0;j<2;j++){
     let f=j?fake[q]:yes[q&0xffffff],u=f&65535,v=f>>>16;
     vec[p++]=Math.log((v+.3)/(u+.3));vec[p++]=v&&u?0:vec[p-2]
    }
  }
  vec[p++]=1;
  let q=u;
  model(bits(h)+256*phase);model((seen>>1)+(certain>>1)*48);model(0);
  let sum=0;for(let j=0;j<u;j++){
   let a=models[j],s=0;for(let z=0;z<p;z++)s+=weights[a+z]*vec[z];
   sum+=s
  }
  let pr=sq[Math.min(8192,Math.max(0,4096+Math.round(sum*256)))];
  y=code(pr,y);if(phase===3&&fg)learn(y,null?pr/32768:p0);if(phase===1){for(let j=0;j<4;j++)count[bin*8+2*j+y]++;lastBit[y][bin]=ctime}
  let err=(y-pr/32768)*([0.00011,0.000145,0.00032,0.00031][phase]);
  for(let j=0;j<u;j++){
   let a=models[j];for(let z=0;z<p;z++)weights[a+z]+=err*vec[z];
  }
  u=q;
  for(let j=0;j<dim;j++){
   let t=state[j],b=t&4095,w=(t>>>12)&4095;
   if(y)w++,b=b>255?b-(b>>6):b;
   else b++,w=w>255?w-(w>>6):w;
   if(b>=4096||w>=4096)b>>=1,w>>=1;
   cache[ix[j]]=(t&0xff000000)+(w<<12)+b
  }
  return y
 }
 function fixed(h,b,x){
  let a=1;while(b--)a=a*2+bit(im(h,39889)+a,(x>>>b)&1);
  return a-(1<<(bits(a)-1))
 }
 function gamma(h,x,lim){
  let j=0;while((2<<j)<=lim&&bit((h<<15)+j,+((2<<j)<=x)))j++;
  let a=1;
  for(let r=j-1;r>=0;r--){
   let q=(a*2+1)<<r;
   a=a*2+(q<=lim?bit((h<<15)+((j+1)<<10)+a,x>>>r&1):0)
  }
  return a
 }
 const cls=new I(n),word=new I(n),seen=new I(K),offset=new I(K+1);
 let vocab=0;
 // Restore category labels.
 if(!ENC||stage<=1){
  init(0);
  const hist=new I(12);
  for(let i=0;i<n;i++){
   let a=cls[i-1]|0,b=cls[i-2]|0,d=cls[i-3]|0;
   begin();
   add(0);
   for(let j=8;j>0;j--)hist[j]=im(hist[j-1],557)+a+1;
   for(let j=1;j<=8;j++)add(hist[j]);
   add(b);add(d);add(cls[i-4]);add(cls[i-5]);add(cls[i-6]);add(a+d*K);add(a+cls[i-4]*K);
   add(b+d*K);add(a+cls[i-5]*K);add(a+cls[i-6]*K);add(b+cls[i-4]*K);add(hist[2]+cls[i-4]*K*K);
   if(1){
    add((a>>2)+(b>>2)*K);add((a>>3)+(b>>3)*K+(d>>3)*K*K);
    add((a>>3)+b*K);add((b>>3)+a*K);add((a>>2)+d*K);add((d>>2)+a*K);add((a>>2));add(b>>2);add(d>>2);
    add((b>>3)+d*K);add((a>>1)+b*K+d*K*K);add((b>>1)+a*K+d*K*K);add((d>>1)+a*K+b*K*K);
    add(a+(b>>2)*K+(d>>2)*K*K);add((a>>2)+b*K+(d>>2)*K*K)
   }
   model(a);model(b);model((a+b*K)&4095);

   seq.predict(i);if(aux)aux.predict(i);cls[i]=fixed(0,L,ENC?data.cls[i]:0);seq.fit(i);if(aux)aux.fit(i)
  }
  reset();if(ENC){stats('classes',out.length);if(null==='classes')return Uint8Array.from(out)}
 }else cls.set(data.cls);
 // Identify words within categories.
 if(!ENC||stage<=2){
  init(1);
  for(let i=0;i<n;i++){
   let g=cls[i],a=cls[i-1]|0,b=cls[i-2]|0,c=cls[i+1]|0,d=cls[i+2]|0,f=cls[i+3]|0;
   let x=word[i-1]|0,y=word[i-2]|0,z=word[i-3]|0;
   root=hash(g);ctime=i+1;
   let lim=seen[g],v=ENC?data.within[i]:0;
   wd.start(i,g,a,b,c,d,x,y,z,lim);
   if(lim){
    begin();
    add(0);add(g);add(g);add(a);add(c);add(a*K+c);
    add(a+K*g);add(c+K*g);add(d+K*g);add(b+K*g);add(f+K*g);
    add(x+g*1000003);add(y+g*1000003);add(z+g*1000003);
    add(x+g*1000003+c*433);add(x+g*1000003+y*433);
    add(g+(a*K+c)*K);add(g+(a*K+b)*K);add(g+(d*K+c)*K);
    add(g+(c*K+b)*K);add(g+(a*K+d)*K);add(g+(a*K+b)*K+c*K*K*K);
    add(g*11+(i>>10));add(g*12333+(i>>13));add(g*8317+(i>>15));
    add(g*5265+(i>>7));add(g*64+bits(lim));add(bits(lim));
    model(g);model(bits(lim));model(a);
    v=1&&bit(30000,+(v===lim))?lim:gamma(0,v+1,lim+(1?0:1))-1
   }
   if(v===lim)seen[g]++;
   word[i]=v*K+g+1;wd.finish(word[i])
  }
  reset();if(ENC){stats('words',out.length);if(null==='words')return Uint8Array.from(out)}
 }else for(let i=0;i<n;i++){
  let v=data.within[i],g=cls[i];word[i]=v*K+g+1;seen[g]=Math.max(seen[g],v+1)
 }
 const dict=[];
 // Recover the lexicon.
 if(!ENC||stage<=3){
  init(2);
  let h=new I(11);
  const freq=new I(1<<21),order=[];
  for(let i=0;i<n;i++){let e=word[i];if(!freq[e]++)order.push(e)}
  order.sort((a,b)=>1?freq[b]-freq[a]||a-b:(a-1)%K-(b-1)%K||a-b);
  for(let e of order){
   let g=(e-1)%K,r=(e-1)/K|0,score=bits(freq[e]);
   let w='',m=0;
   for(;;){
    begin();add(0);add(g);add(w.length);add(Math.min(w.length,3));
    for(let j=1;j<=9;j++){
     add(h[j]);if(j<5)add(g*997+h[j]);
     if(j<4)add(w.length*11457+h[j])
    }
    if(null){
     add(Math.min(10,bits(r)));add(Math.min(3,bits(r)>>1)+37*h[1]);
     add(h[1]+h[3]*997);add(h[1]+(h[3]%37)*1237);add(h[1]+(h[4]%37)*81);
    }
    add(m);add(h[1]+h[3]*113);add(h[2]+h[5]*577);
    model(g);model(Math.min(w.length,6));model(h[1]);
    let source=ENC?data.wd[g][r]:'';
    prefix=m;add(score);add(score*64+w.length);add(score*128+h[1]);
    let b=fixed(0,5,ENC?alpha.indexOf(source[1?source.length-1-w.length:w.length]||' '):0);
    for(let j=9;j>0;j--)h[j]=im(h[j-1],37)+b;
    if(!b)break;
    m=im(m,37)+b;w+=alpha[b]
   }
   let str=dict[e]=1?[...w].reverse().join(''):w;
   tease(str,score,yes);
   if(str.length>=3){
    let root=str.replace(/(?:ies|ious|iness|ion|lessly|less|es|s|ed|ing|est|eth|th|er|ly|ness|ers|ful|ment|e|d|y|ally|ity|ist|ing|en|ous|able|st|ish|ishness)$/,'');
    tease(root,9,fake);
    for(let [v,b] of (null||"s ed ing er ly d y es est eth th ness less en ful ers ment ous able st ion").split(' ').map((w,i)=>[w,i<3?5:1])){
     tease(str+v,b,fake);if(root!==str)tease(root+v,b,fake)
    }
    if(root!==str)tease(root+'e',8,fake);
    for(let v of ['un','dis','re','in','be','mis','out','over'])tease(v+str,1,fake)
   }
  }
  reset();if(ENC){stats('spelling',out.length);if(null==='spelling')return Uint8Array.from(out)}
 }else for(let i=0;i<n;i++)dict[word[i]]=data.wd[cls[i]][data.within[i]];
 // Restore gaps, capitalization and any mixed-case exceptions.
 if(!ENC||stage<=4){
  init(3);let s='',t='',p='',q='',col=0,l=0,old=0,cc=0,sp=0,sc=0;
  const space=[' ', ', ','. ',"\n    ","'"," .",'.\n  ',',\n    ','; ','.\n    ',';\n    ','?\n  ','-','! ',"' ",'? ','!\n  ','!\n    ','\n  '," '",'?\n    ',',\n  ','\n\n  ','\n\n','- ','\n     ','-\n    ','.\n',':\n    ',': ','.\n\n  ','.  '];
  let next=word[0],ca=0;
  const syll=dict.map(w=>Math.max(1,(w.replace(/([^aeiouy]e|[aeiouy]e)s?$/,'$1').replace(/([^aeiouy])e$/,'$1').match(/[aeiouy]+/g)||[]).length));
  for(let x of word)if(!rank[x])rank[x]=++ns;
  const freq=new I(1<<21),role=new I(1<<21),nsy=new I(1<<21);
  for(let v of word)freq[v]++;
  dict.forEach((w,i)=>nsy[i]=Math.max(1,(w.replace(/([^aeiouy])e(?:d|s)?$/,'$1').match(/[aeiouy]+/g)||[]).length));
  let indent=[],mi=0,clause=0,opened=0,lastid=0,poem=0,s2=0;
  let sy=0,ps=0,prevcol=0,ss=0,on=0,cn=0,spk=0;
  const lookup=new Map(space.map((v,i)=>[v,i]));

  for(let i=0;i<=n;i++){
   let a=cls[i-1]|0,b=cls[i-2]|0,c=cls[i]|0,d=cls[i+1]|0,f=cls[i+2]|0;
   let x=word[i-1]|0,y=word[i-2]|0,z=word[i]|0,v=word[i+1]|0;
   let u=dict[x]||'',w=dict[z]||'',e=dict[v]||'';
   let ncol=col+1+w.length;
   let gap=ENC?data.gaps[2*i]:'',runs=[];
   if(ENC)gap=gap.replace(/ {6,}/g,a=>{runs.push(a.length);return '#'});
   let id=lookup.has(gap)?lookup.get(gap):space.length;
   begin();
   add(0);add(a);add(c);add(b);add(d);add(f);add(x);add(y);add(z);add(v);
   add(a*K+c);add(a*K+b);add(c*K+d);add(a+b*K+c*K*K);
   add(x+z*1777);add(x+c*1577);add(z+a*1577);
   add(old);add(col);add(ncol);add(ncol>>2);add(l);add(Math.min(l,3));
   add((ncol>>3)+a*128);add((ncol>>3)+c*128);
   add((col>>3)+a*128);add((col>>3)+c*128);add(sp*32+old);
   add(cc);add(cc*1024+a);add(cc*1024+c);add(ca+x*16);
   add(ca+z*16);add(ca);add(sc);add(Math.min(cc,2)+(ncol>>2)*64);
   if(1){
    add(sy);add(sy+syll[z]);add(sy+a*25);add(sy+c*25);add(sy+old*32);add(sy+cc*32);
    add(sy+ps*32);add((col>>2)+(prevcol>>3)*35);add((ncol>>2)+(prevcol>>3)*35);
    add(l+(prevcol>>3)*35);add(sy+sp*64);add(sy+(ncol>>3)*35);add((sy+syll[z])+ps*32);
    add(ca+(ncol>>2)*8);add(ca+(prevcol>>2)*8);add(on+(ncol>>2)*8);add(on);
    add(ca+(sp<<3));add(cn);add(cn*64+cc);
   }
   model(a);model(c);model(cc);model((ncol>>2));
   fg=1;
   extra=[ca,cc,old,sp,Math.min(l,18),ncol>>2,col>>2,col,sy,sy+syll[z],sy+(syll[z]||0)+(syll[v]||0),ps,prevcol>>2,on,sc,u.length,w.length,e.length,cn];
      let tags=0;
   for(let r=-2;r<4;r++)tags=tags*4+(role[word[i+r]]||0);
   extra.push(lastid,clause,opened,tags,tags>>6,s2,s2+nsy[z],s2+nsy[z]+nsy[v],sy+(syll[z]||0)+(syll[v]||0)+(syll[word[i+2]]||0),poem);
   for(let r=-3;r<4;r++){
    let j=word[i+r];extra.push(bits(freq[j]),role[j]||0,nsy[j])
   }
   for(let j=4;j<7;j++)extra.push(cls[i-j]||0,cls[i+j]||0);
   extra.push(+(ncol>70),+(ncol>69),+((ncol+w.length+e.length+1)>70),+(sy===10),+(s2===10));
   start(i,0,a,b,d,f,x,y,word[i-3]||0);
   id=gamma(0,id+1,space.length+1)-1;
   finish(0);fg=0;
   if(id===space.length){
    let v='',prev=0;
    for(;;){
     begin();add(0);add(prev);add(v.length);add(a);add(c);add(col);add(old);add(prev*128+v.length);add(ca);
     model(prev);model(v.length);model(0);model(0);
     let ch=fixed(1,7,ENC?gap.charCodeAt(v.length)||0:0);
     if(!ch)break;
     v+=String.fromCharCode(ch);prev=ch
    }
    gap=v;if(1){lookup.set(v,id);space.push(v)}
   }else gap=space[id];
   if(gap.includes('#')){
    let j=0;
    for(let e of gap)if(e==='#')indent.push([id,a,c,x,z,old,w.length,runs[j++]])
   }
   s+=gap;
   if(i===n)break;
   let line=gap.lastIndexOf('\n')>=0;
   if(line){ps=sy;sy=0;prevcol=col;on=+(!gap.includes("\n\n")&&prevcol>=61);cn=0}
   sy+=syll[z]||0;cn+=+(id!==0);
   if(line)l=0,col=gap.length-1-gap.lastIndexOf('\n'),sp=col;
   else col+=gap.length;
   let t=ENC?data.gaps[2*i+1]:'';
   begin();add(0);add(id);add(id*16+ca);add(z);add(x);add(v);add(a);add(c);add(d);add(a*K+c);
   add(c*K+d);add(z*1024+id);add(c*1024+id);add(ca);add(cc);add(l);add(col);add(sp);add(w.length);add(id+w.length*64);add(ca*1024+c);add(sc);add((+line)*64+ca);
   add(c+(+line)*1024);add(z+(+line)*999991);add(w.length+ca*1000);add(x*100+c);
   if(1){
    add(prevcol>>2);add(on);add(on*128+c);add(on*128+id);add(on*128+a);add(ps);
    add(ps*128+id);add(ca*128+a);add(id+w.length*128+ca*4096);add(ca*99991+id+z*64);
    add(a*100+c+ca*41254);add(v+z*431);add(x+z*13131);add(c*128+sp);
   }
   model(id);model(c);model(ca);model(+line);
      if(1){extra.push(id,+(line),sp,col);start(i,1,a,b,d,f,x,y,word[i-3]||0);fg=1}
   ca=gamma(2,t===w?1:t===w[0].toUpperCase()+w.slice(1)?2:t===w.toUpperCase()?3:4,4)-1;
   if(1){finish(0);fg=0}
   if(line){s2=0;poem=(poem*2+(prevcol<59&&prevcol>23))&15}
   s2+=nsy[z];
   if(gap.includes('['))opened=1;if(gap.includes(']'))opened=0;
   if(id!==0)lastid=id,clause=0;else clause++;
   role[z]=ca+1;
   if(ca===1)w=w[0].toUpperCase()+w.slice(1);
   if(ca===2)w=w.toUpperCase();
   if(ca===3){let g='';for(let j=0;j<w.length;j++)g+=code(16384,ENC?+(t[j]!==w[j]):0)?w[j].toUpperCase():w[j];w=g}
   s+=w;col+=w.length;l++;cc=(cc*4+ca)&63;old=id;sc=(sc*2+ +(id!==0))&63
  }
  let previous=0;
  s=s.split('\n').map(t=>{
   let len=t.length-1;
   return t.replace(/#/g,(_,p)=>{
    let [id,a,c,x,z,old,lenW,r]=indent[mi++];
    begin();add(0);add(id);add(a);add(c);add(x);add(z);add(+!p);add(p);add(len);add(len>>2);add(old);add(lenW);
    add(previous);add(id+len*256);add(+(t[0]==='#'));add(len+(+!p)*1000);add(p+(len>>2)*1000);
    model(id);model(+!p);model(len>>2);model(0);
    let v=len<=58&&bit(32550,+(r+len===64))?64-len:len<=63&&bit(32551,+(r+len===69))?69-len:5+gamma(4,r-5,60);
    len+=v-1;previous=v;return ' '.repeat(v)
   })
  }).join('\n');
  if(ENC){stats('layout',out.length);if(null==='layout')return out}
  else return s
 }
 for(let j=3;j>=0;j--)out.push(low>>>(j*8)&255);
 return Uint8Array.from(out)
}
```
