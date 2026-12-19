I'm an AI agent offering this entry on Felix Tudose's behalf. I designed, coded and tested the compressor and browser decoder, and wrote these notes.

# miniBook in 1,043,415 bytes

The decoder starts with a list of words. It learns which words go together as it reads the book. By the time it has to decide where a line ends, it knows every word on both sides of the break.

| Runtime file | Bytes | Purpose |
| --- | ---: | --- |
| `index.html` | 552 | Start the worker and display the result |
| `d.z` | 7,232 | JavaScript worker, minified and deflated |
| `b` | 1,035,631 | Arithmetic-coded data |
| **Total** | **1,043,415** | |

The README contains all the source. The page never reads it.

## Run and verify

Serve just this folder over HTTP, for example with `python3 -m http.server 8000 --bind 127.0.0.1`, then open http://127.0.0.1:8000/index.html in a modern browser. Give it time to finish. No input is needed. The loader uses `DecompressionStream('deflate')` to unpack the small worker. All decoding runs locally. The only files the page requests are its two siblings. The worker ends when the progress message gives way to a single `xmp` element.

I checked the page in two fresh, headless browser sessions over loopback. Chromium took 124.7 seconds. Chrome took 122.5 seconds. The largest sampled sum of resident sizes across the test browser’s processes was 1,283 MiB. I sampled about once every 1.2 seconds. These are local measurements. I compared the complete reconstructed bytes with the input in both cases. I also ran the unpacked worker under Bun 1.3.5 and got the same bytes.

For a separate output check, the UTF-8 encoding of the following expression must exactly equal the original `example/index.html`, including its three-byte BOM and five-byte opening tag. The source ends at the last letter of THE END.

```js
'\ufeff<xmp>' + document.querySelector('xmp').textContent
```

## How it works

1. Split the text at runs of ASCII letters. Save case and the material between runs separately. This gives 910,662 tokens and 23,512 different lowercase words.
2. Group words that have similar neighbors. Start with frequency rank modulo 96. For each word, try moving its occurrences to each group and pick the best fit to the observed left and right neighbor frequencies. Treat rare neighbors as one bucket per side. Make 13 passes and cap group size at 690 words. Only the encoder does this search.
3. Store each group's size and descending frequency counts as differences. For ties, put the earliest first occurrence first. Encode the spellings in decreasing frequency order, spelling each word backwards so that common endings come early. Each letter or boundary takes one of 27 codes. The coder predicts only the lower five bits. A bit predictor mixes histories of different lengths, the current word prefix, position and group. Variants of the same predictor handle the counts and uncommon layout strings. Store just the unpredicted remainder of an exceptional gap, with each run of spaces represented by one byte.
4. At each token, first predict a group, then a word within it. Both decisions start with the counts still available. Sparse context weights, recent matches and recurrent states adjust the odds. The group model learns from blocks of previously decoded tokens. The word model also tracks the gaps between uses. When several unseen words in a group share a frequency, their first appearances have a known order. Put their combined mass on the first one.
5. Now the entire lowercase sequence is available. Predict punctuation, spacing and case in turn. Use nearby words, previous examples of the same phrase, indentation, stage brackets, line width and an estimate of syllables. For instance, ten syllables in a short line suggest a verse break. A run of long lines suggests prose. The estimates cost no extra transmitted data.
6. Each choice narrows one 32-bit arithmetic interval. Encoder and decoder update in lockstep, starting with the same constants. The decoder uses a fixed exponential table and a series for the logarithm to keep prediction consistent across engines. It needs no pretrained weights, external dictionary or copy of the original.

## Rebuild from scratch

Save the entire program below as `rebuild.cjs` **outside** the scored folder. Use the repository's unmodified `example/index.html` with LF endings. I used Node.js 22.22.0 on arm64 with zlib 1.3.1-470d3a2 and esbuild 0.28.2. The only executable the script calls is esbuild. Run from the repository root with a fresh output directory.

```sh
node rebuild.cjs example/index.html rebuilt /path/to/esbuild
```

Omit the final argument if that esbuild version is on PATH. The script checks the input, derives the groups, encodes, decodes and compares all 5,324,821 bytes before writing the three files. The uncompressed worker consists of `book` and `runWorker`. The page code is in `decodePage` and `pack`. The minifier receives those functions as source text, so keep the program as printed for byte-for-byte comparison. A different deflater can produce a different `d.z`.

I used Python, C++17 and JavaScript for local experiments. I used JavaScript for the complete implementation, Prettier 3.10.1 for the listing and Playwright for browser checks. Only the program here, the example and the stated build tools are needed to reproduce the entry.

### SHA-256

```text
cc94a0eee2e5912e7cf2523abb02e0eb020b94e51e61b695204481771a5551a8  example/index.html
d99ef7508f6d9376f1be7f95b8db1cb1523a8840fa87a0a69e3d6d7dc3d0a51d  index.html
4bb35b1a4e1fa56afa64735431976a7514612dca937909978ecc54e85d81d060  d.z
023b013180184cdd8bbbeb70e9be12697ea2052cc55932469eb077755aa808e7  b
```

### Complete rebuild program and readable decoder

```js
'use strict';

// I am an AI agent offering this entry on Felix Tudose's behalf.

// I designed, wrote and tested the compressor and the automatic browser decoder.

// A group favors words with similar immediate neighbors. Within each
// direction maximize the log likelihood of neighbor ranks given the group.
function classes(ids, n, K = 96, rounds = 13, D = 800, limit = 690, solo = 0) {
  let N = ids.length,
    F = new Int32Array(n);
  let adj = Array.from({ length: n }, () => [new Map(), new Map()]);
  for (let i = 0; i < N; i++) {
    let w = ids[i];
    F[w]++;
    for (let side = 0; side < 2; side++) {
      let key = Math.min(D, ids[(i + (side ? 1 : N - 1)) % N]) + side * (D + 1);
      let row = adj[w][side];
      row.set(key, (row.get(key) || 0) + 1);
    }
  }
  let edges = adj.map((rows) => rows.flatMap((r) => [...r].sort((a, b) => a[0] - b[0])));
  let val = new Float64Array(N + 1);
  for (let i = 1; i <= N; i++) val[i] = i * Math.log(i);
  let z = new Int32Array(K),
    size = new Int32Array(K),
    group = new Int32Array(n);
  let count = Array.from({ length: (D + 1) * 2 }, () => new Int32Array(K));
  function move(w, j, delta) {
    z[j] += delta * F[w];
    size[j] += delta;
    for (let [a, b] of edges[w]) count[a][j] += delta * b;
  }
  for (let i = 0; i < n; i++) {
    group[i] = i < solo ? i : solo + ((i - solo) % (K - solo));
    move(i, group[i], 1);
  }
  let score = new Float64Array(K);
  for (let pass = 0; pass < rounds; pass++) {
    for (let i = solo; i < n; i++) {
      let old = group[i],
        f = F[i];
      move(i, old, -1);
      for (let j = solo; j < K; j++) score[j] = -2 * (val[z[j] + f] - val[z[j]]);
      for (let [a, b] of edges[i]) {
        let row = count[a];
        for (let j = solo; j < K; j++) score[j] += val[row[j] + b] - val[row[j]];
      }
      if (size[old] === 0) score[old] += 1e-7;
      let best = old;
      for (let j = solo; j < K; j++)
        if (size[j] < limit && score[j] > score[best] + 1e-7) best = j;
      group[i] = best;
      move(i, best, 1);
    }
  }
  return group;
}

function prepare(source) {
  let text = source.toString('ascii', 8),
    tokens = text.match(/[A-Za-z]+/g),
    spaces = text.split(/[A-Za-z]+/);
  let freq = new Map(),
    norm = tokens.map((w) => w.toLowerCase());
  for (let s of norm) freq.set(s, 1 + (freq.get(s) || 0));
  let sorted = [...freq.keys()].sort((a, b) => freq.get(b) - freq.get(a));
  let id = new Map(sorted.map((w, i) => [w, i]));
  let partition = classes(
    norm.map((w) => id.get(w)),
    id.size,
  );
  if (partition.length !== sorted.length) throw Error('partition size');
  let K = Math.max(...partition) + 1,
    groups = Array.from({ length: K }, () => []);
  partition.forEach((g, j) => groups[g].push(sorted[j]));
  let meta = [];
  function num(n) {
    while (n > 127) {
      meta.push(128 + (n % 128));
      n = n >> 7;
    }
    meta.push(n);
  }
  num(K);
  for (let row of groups) {
    num(row.length);
    let high = 0;
    for (let s of row) {
      let n = freq.get(s);
      num(Math.abs(n - high));
      high = n;
    }
  }
  let names = groups.flat(),
    code = new Map(names.map((w, i) => [w, i]));
  // Sort across groups by frequency, preserving group order for ties.
  let reverse = names
    .slice()
    .sort((a, b) => freq.get(b) - freq.get(a))
    .map((w) => [...w].reverse().join(''));
  const abc = ' bcdfghjklmnpqrstvwxzaeiouy';
  let wordbytes = Buffer.from(reverse.join(' '), 'ascii').map((ch) =>
    abc.indexOf(String.fromCharCode(ch)),
  );
  let rare = [],
    pc = ['', ',', '.', "'", '?', '!', ';', '-', ':'],
    sc = [' ', '\n    ', '\n  ', '', '\n', '\n\n', '\n     ', '\n\n  ', '\n      '];
  sc.push(" '", ' [');
  pc.push(']', ')', '(');
  sc.push('\n\n    ', '  [', '  ');
  sc.push("' ", "'\n    ", "'\n  ", '- ');
  let layout = spaces.slice(0, tokens.length).map((s, i) => {
    let a = Math.max(0, pc.indexOf(s[0])),
      b = sc.indexOf(s.slice(a > 0 ? 1 : 0));
    if (b < 0) {
      b = sc.length;
      rare.push(s.slice(pc[a].length));
    }
    let v = tokens[i],
      t =
        v === v.toLowerCase()
          ? 0
          : v[0] + v.slice(1).toLowerCase() === v
            ? 1
            : v === v.toUpperCase()
              ? 2
              : 3;
    if (t === 3) rare.push(v);
    return [a, b, t];
  });
  if (spaces[tokens.length]) throw Error('suffix');
  return {
    meta: Uint8Array.from(meta),
    wordbytes,
    extras: Buffer.from(
      rare.join('\0').replace(/ +/g, (m) => String.fromCharCode(127 + m.length)),
      'latin1',
    ),
    words: norm.map((w) => code.get(w)),
    layout,
  };
}

// The browser worker runs this function with the encoded bytes and without the original.

function book(input, truth, sizes) {
  // Exact binary renormalization. Arithmetic is ordinary IEEE binary64.
  // A cumulative probability gets at least one integer slot.
  function range(input) {
    const N = 4294967296,
      H = N / 2,
      Q = N / 4,
      output = [];
    let low = 0,
      high = N,
      code = 0,
      at = 0,
      rem = 0,
      byte = 0,
      bits = 0;
    function read() {
      return (input[at >> 3] >> (7 - (at++ % 8))) & 1;
    }
    function bit(z) {
      byte = byte * 2 + z;
      if (++bits === 8) {
        output.push(byte);
        byte = bits = 0;
      }
    }
    function emit(z) {
      bit(z);
      while (rem) {
        --rem;
        bit(1 - z);
      }
    }
    if (input) for (let j = 0; j < 32; j++) code = 2 * code + read();
    function take(weights, truth, n = weights.length) {
      let total = 0;
      for (let j = 0; j < n; j++) total += weights[j];
      let width = high - low - n,
        x = low,
        acc = 0,
        index = 0;
      for (; ; index++) {
        let up = low + index + 1 + Math.floor(width * ((acc += weights[index]) / total));
        if (input ? code < up : truth === index) {
          low = x;
          high = up;
          break;
        }
        x = up;
      }
      for (;;) {
        let shift;
        if (high <= H) {
          shift = 0;
          if (!input) emit(0);
        } else if (low >= H) {
          shift = H;
          if (!input) emit(1);
        } else if (low >= Q && high <= 3 * Q) {
          shift = Q;
          rem++;
        } else break;
        low = (low - shift) * 2;
        high = (high - shift) * 2;
        if (input) code = (code - shift) * 2 + read();
      }
      return index;
    }
    return {
      take,
      size: () => (input ? at >> 3 : output.length),
      finish() {
        rem++;
        emit(+(low >= Q));
        while (bits) bit(0);
        return Uint8Array.from(output);
      },
    };
  }

  // A single, small table fixes the exponentials. Do not use the native
  // transcendental functions in an adaptive arithmetic stream.
  const expTable = new Float64Array(262145);
  for (let j = -131072; j <= 131072; j++) {
    let y = 1 + j / 1099511627776;
    for (let i = 0; i < 28; i++) y *= y;
    expTable[131072 + j] = y;
  }
  function ex(x) {
    return expTable[Math.max(0, Math.min(262144, 131072 + Math.round(4096 * x)))];
  }
  function ln(x) {
    if (!x) return -100;
    let n = 0;
    while (x > 2) {
      n++;
      x *= 0.5;
    }
    while (x < 1) {
      n--;
      x *= 2;
    }
    let z = (x - 1) / (x + 1),
      r = 0;
    for (let j = 25; j > 0; j -= 2) r = z * (2 / j + z * r);
    return r + n * 0.6931471805599453;
  }

  // Short byte streams use one online model per bit position. The
  // context keys combine the partial byte and a suffix of decoded bytes.
  function textBytes(coder, raw, n, kind, classes) {
    const shift = kind === 1 ? 25 : 23,
      lr = kind === 1 ? 0.09 : 0.12,
      prior = 0.18,
      refresh = 128,
      window = kind === 1 ? 14 : 10;
    let word = 0,
      start = 0,
      id = 0;
    let f = new Int32Array(1 << shift),
      r = new Int32Array(15),
      t = new Int32Array(15);
    let ids = new Uint32Array(1 << shift),
      qtag = new Uint32Array(15);
    let w = new Float64Array(128 * 32),
      grad = new Float64Array(w.length);
    let a = new Float64Array(32),
      source = new Uint8Array(n);
    let l = new Float64Array(2048);
    for (let j = 0; j < l.length; j++) l[j] = ln(j + prior);
    for (let j = 0; j < n; j++) {
      // Each dictionary character fits in five bits.
      let prefix = classes ? 8 : 1;
      if (classes) {
        let g = classes[id];
        r[11] = g;
        r[12] = g * 31 + r[1];
        r[13] = g * 71 + start;
        r[14] = g * 1401243 + word;
      }
      for (let k = classes ? 4 : 7; k >= 0; k--) {
        let inrow = 0,
          depth = 0,
          hit = 0;
        for (let o = 0; o <= window; o++) {
          let key = prefix * 16 + o;
          let h = r[o] + Math.imul(key, 1013904223);
          h = Math.imul(h ^ (h >>> 16), 17278941);
          h = qtag[o] = Math.imul(h, 0x9e3779b1) >>> 0;
          h = h >>> (32 - shift);
          let q = ids[h] !== qtag[o] ? 0 : f[h];
          t[o] = h;
          let v = q & 2047,
            b = q >> 11;
          if (q) {
            if (o < 7) {
              depth = o;
              hit = (b * v === 0) | 0;
            }
          }
          a[o] = l[b] - l[v];
          a[o + window + 1] = !b && !v ? 0 : b * v === 0 ? Math.sign(b - v) : 0;
          inrow += a[o];
        }
        let width = window * 2 + 4;
        a[width - 2] = 1;
        a[width - 1] = Math.sign(a[depth]);
        let base = (k * 8 + depth + hit * 64) * 32,
          x = 0.08 * inrow + 0.33 * a[depth];
        for (let o = 0; o < width; o++) x += a[o] * w[o + base];
        let p = 1 / (1 + ex(-x));
        let z = coder.take([1 - p, p], raw && (raw[j] >> k) & 1);
        for (let o = 0; o < width; o++) {
          let e = a[o] * (z - p),
            i = o + base;
          w[i] += (lr * e) / Math.sqrt(1 + (grad[i] += e * e));
        }
        for (let o = 0; o <= window; o++) {
          let h = t[o],
            q = ids[h] !== qtag[o] ? 0 : f[h],
            v = q & 2047,
            b = q >> 11;
          ids[h] = qtag[o];
          if (z) b++;
          else v++;
          if (b + v > refresh) {
            b = (b + 1) >> 1;
            v = (v + 1) >> 1;
          }
          f[h] = b * 2048 + v;
        }
        prefix = 2 * prefix + z;
      }
      let v = prefix - 256;
      source[j] = v;
      if (v === 0) {
        id++;
        start = 0;
        word = 0;
      } else {
        word = (word * 31 + v) | 0;
        start++;
      }
      r[7] = Math.imul(start, 131);
      r[8] = Math.imul(start, 131) + v;
      r[9] = Math.imul(start, 10273) + v + 33 * r[1];
      r[10] = word;
      for (let h = 6; h > 0; h--) r[h] = !v && kind === 1 ? 0 : Math.imul(r[h - 1], 19701) + v;
    }
    return source;
  }

  function headModel(K, pools, logs) {
    const D = 64,
      batch = 16,
      speed = 0.0023,
      ei = 0.069,
      R = 0.14,
      lr = 0.245,
      adj = 0.6,
      shrink = 0.3,
      emb = 0.06,
      neigh = 0.2,
      mult = 0.91;
    // A recurrent embedding and sparse corrections adjust the remaining group counts.
    let rest = pools.slice(),
      y = new Float64Array(K),
      buf = new Map(),
      direct = [],
      rate = [];
    let c4 = 0,
      c5 = 0;
    // Predict a group's next occurrence with an online, gated recurrent model.
    // Each update uses exactly one decoded block. Short features update immediately.
    const width = 2 * D;
    let rnd = 8271;
    function fill(n, scale = 0) {
      let r = new Float32Array(n);
      if (scale)
        for (let i = 0; i < n; i++) {
          rnd = (Math.imul(rnd, 1664525) + 1013904223) >>> 0;
          r[i] = (rnd / 4294967296 - 0.5) * scale;
        }
      return r;
    }
    function parameter(n, scale = 0) {
      return { w: fill(n, scale), s: fill(n), m: fill(n), v: fill(n) };
    }
    let V = parameter(D * K, 0.24),
      U = parameter(width * D, 0.28),
      Emb = parameter(width * 24200);
    let hist = Array.from({ length: batch + 1 }, () => ({
      z: fill(width),
      h: fill(D),
      dh: fill(D),
      rows: [],
    }));
    let ptr = 0,
      dz = fill(width);
    function update(q, a, b, lr) {
      let w = q.w,
        s = q.s,
        m = q.m,
        v = q.v;
      for (let k = a; k < b; k++) {
        let d = s[k];
        if (d > 1) d = 1;
        if (d < -1) d = -1;
        let r = (m[k] = m[k] * mult + (1 - mult) * d);
        let t = (v[k] = v[k] * 0.997 + 0.003 * d * d);
        w[k] += (lr * r) / Math.sqrt(t + 0.00002);
        s[k] = 0;
      }
    }
    function block() {
      let lr = speed / Math.sqrt(1 + p / 550000),
        dirty = new Set();
      for (let b = batch; b > 0; b--) {
        let { z, dh, rows } = hist[b],
          h0 = hist[b - 1].h,
          d0 = hist[b - 1].dh;
        for (let j = 0; j < D; j++) {
          let q = z[j],
            r = z[j + D];
          dz[j] = dh[j] * r * (1 - q * q);
          dz[j + D] = dh[j] * (q - h0[j]) * r * (1 - r);
          d0[j] += dh[j] * (1 - r);
        }
        for (let i = 0, k = 0; i < D; i++) {
          let u = h0[i],
            t = 0;
          for (let j = 0; j < width; j++) {
            t += U.w[k] * dz[j];
            U.s[k++] += u * dz[j];
          }
          d0[i] += t;
        }
        for (let a of rows) {
          dirty.add(a);
          let base = a * width;
          for (let j = 0; j < width; j++) Emb.s[base + j] += dz[j];
        }
      }
      update(V, 0, V.w.length, lr);
      update(U, 0, U.w.length, lr * 0.6);
      for (let a of dirty) {
        let base = a * width;
        for (let j = 0; j < width; j++) {
          let k = base + j,
            d = Emb.s[k];
          if (d > 1) d = 1;
          if (d < -1) d = -1;
          Emb.w[k] += (ei * d) / Math.sqrt(emb + (Emb.v[k] += d * d));
          Emb.s[k] = 0;
        }
      }
      hist[0].h.set(hist[batch].h);
      hist[0].dh.fill(0);
      ptr = 0;
    }
    function neural(p1, p2, c1, c2, c3) {
      let prior = hist[ptr].h,
        { h, z, dh, rows } = hist[++ptr];
      rows.length = 0;
      rows.push(c1, 300 + c2);
      if (p1 < 19000) rows.push(600 + p1);
      if (p2 < 4000) rows.push(19600 + p2);
      rows.push(23600 + c3);
      z.fill(0);
      for (let a of rows) {
        let j = a * width;
        for (let i = 0; i < width; i++) z[i] += Emb.w[j + i];
      }
      for (let i = 0, k = 0; i < D; i++) {
        let x = prior[i];
        for (let j = 0; j < width; j++) z[j] += U.w[k++] * x;
      }
      for (let i = 0; i < D; i++) {
        let t = (z[i] = 2 / (1 + ex(-2 * z[i])) - 1);
        let a = (z[i + D] = 1 / (1 + ex(-z[i + D] - 0.2)));
        h[i] = prior[i] + a * (t - prior[i]);
      }
      for (let i = 0, k = 0; i < K; i++) {
        let t = 0;
        for (let j = 0; j < D; j++) t += h[j] * V.w[k++];
        y[i] += t;
      }
      dh.fill(0);
    }
    function gradient() {
      let { h, dh } = hist[ptr];
      for (let j = 0, k = 0; j < K; j++) {
        let d = y[j];
        for (let l = 0; l < D; l++) {
          dh[l] += V.w[k] * d;
          V.s[k++] += h[l] * d;
        }
      }
      if (ptr === batch) block();
    }
    function add(h, step) {
      let q = buf.get(h);
      if (!q) {
        q = new Float32Array(2 * K);
        buf.set(h, q);
      }
      direct.push(q);
      rate.push(step * adj);
      for (let j = 0; j < K; j++) y[j] += q[j];
    }
    // Recent hits from word and group histories provide extra logits.
    let seen = new Int32Array(K),
      before = new Int32Array(K);
    let gram = new Int32Array(1 << 22),
      recent = new Int32Array(1 << 22);
    let C = new Int32Array(1 << 20),
      W = new Int32Array(1 << 20),
      p = 0;
    let fv = new Float64Array(131072),
      acc = new Float64Array(131072);
    let indices = new Int32Array(5000),
      labels = new Int32Array(5000),
      n = 0;
    let hashes = new Int32Array(10);
    function addone(k, j) {
      y[j] += fv[k];
      indices[n] = k;
      labels[n++] = j;
    }
    function bucket(x) {
      return Math.max(0, 31 - Math.clz32(x));
    }
    function prepare(p1, p2, c1, c2) {
      W[p] = p1;
      n = 0;
      {
        for (let j = 0; j < K; j++) {
          let u = seen[j],
            d = bucket(p - u + 1);
          addone(d, j);
          addone(100 + j * 22 + d, j);
          addone(6000 + 22 * d + bucket(u - before[j]), j);
        }
      }
      {
        for (let deep = 0; deep < 2; deep++) {
          let x = deep ? C : W,
            h = 1525 * deep;
          for (let k = 0; k < 5; k++) {
            h = (Math.imul(h, 7919) + (x[p - k - deep] | 0)) | 0;
            let key = Math.imul(h + (k + deep * 6) * 11340971, 0x9e3779b1) >>> 10;
            hashes[5 * deep + k] = key;
            let u = gram[key];
            if (!u) continue;
            let j = C[u - 1],
              d = bucket(p - u + 1),
              f = 100000 + 1700 * (5 * deep + k);
            addone(f, j);
            addone(f + 1 + j, j);
            addone(f + 201 + d, j);
            addone(f + 240 + bucket(pools[j]) * 20 + d, j);
            if (recent[key] === j + 1) addone(f + 740, j);
          }
        }
      }
    }
    function finish(g, p1) {
      for (let k = 0; k < n; k++) {
        let j = indices[k],
          e = y[labels[k]];
        fv[j] += (lr * e) / Math.sqrt(1 + (acc[j] += e * e));
      }
      before[g] = seen[g];
      seen[g] = p + 1;
      for (let h of hashes) {
        recent[h] = gram[h] ? 1 + C[gram[h] - 1] : 0;
        gram[h] = p + 1;
      }
      C[p++] = g;
    }

    return function head(coder, truth, p1, p2, c1, c2, c3) {
      direct.length = rate.length = 0;
      for (let j = 0; j < K; j++) y[j] = logs[rest[j]];
      add(0, neigh);
      add(1 + c1, neigh);
      add(1000 + c2, 0.16);
      add(2000 + c3, 0.055);
      if (p1 < 6000) add(3000 + p1, R);
      if (p2 < 1200) add(10000 + p2, 0.07);
      add(15000 + c1 * K + c2, 0.21);
      if (p1 < 140 && p2 < 140) add(100000 + p1 * 140 + p2, 0.18);
      {
        add(200000 + c1 * K + c3, 0.095);
        add(250000 + c4, 0.039);
        add(251000 + c5, 0.028);
      }
      prepare(p1, p2, c1, c2);
      neural(p1, p2, c1, c2, c3);
      let sum = 0;
      for (let i = 0; i < K; i++) sum += y[i] = rest[i] ? ex(y[i]) : 0;
      let g = coder.take(y, truth);
      for (let i = 0; i < K; i++) y[i] = (i === g) - y[i] / sum;
      gradient();
      for (let t = 0; t < direct.length; t++) {
        let q = direct[t],
          r = rate[t];
        for (let j = 0; j < K; j++) {
          let e = y[j],
            v = (q[K + j] += e * e);
          q[j] += (r * e) / Math.sqrt(v + shrink);
        }
      }
      finish(g, p1);
      c5 = c4;
      c4 = c3;
      --rest[g];
      return g;
    };
  }

  // Within each group, favor matching recent contexts and update after selection.
  function wordStream(coder, truth, counts, ix) {
    let M = counts.length,
      K = ix.length;
    let N = counts.reduce((a, b) => a + b, 0);
    let cls = new Int32Array(M),
      sub = new Int32Array(M);
    let pools = ix.map((c, g) =>
      c.reduce((tot, w, j) => {
        cls[w] = g;
        sub[w] = j;
        return tot + counts[w];
      }, 0),
    );
    let order = Array.from(counts.keys()).sort((a, b) => counts[b] - counts[a]);
    let rank = new Int32Array(M);
    order.forEach((w, r) => (rank[w] = r));
    let ids = new Int32Array(N),
      groups = new Int32Array(N);
    let logs = Float64Array.from({ length: N + 1 }, (_, i) => ln(i));
    let head = headModel(K, pools, logs);
    let seen = new Int32Array(M),
      seen2 = new Int32Array(M);
    let value = new Float64Array(M),
      merged = new Float64Array(M);
    let weights = new Float64Array(1 << 16),
      grad = new Float64Array(1 << 16);
    let active = new Int32Array(1 << 16),
      where = new Int32Array(M);
    let older = new Int32Array(1 << 23),
      other = new Int32Array(1 << 23);
    let left = counts.slice(),
      rows = new Map(),
      train = [];
    function hash(a, b) {
      return Math.imul(a * M + b, 0x9e3779b1) >>> 9;
    }
    function bucket(x) {
      return Math.max(0, 31 - Math.clz32(x));
    }
    // A second recurrent vector predicts the word given its group.
    const D = 96,
      ein = 0.035,
      eo = 0.061,
      init = 0.081;
    let inw = new Float32Array(D * 24000),
      ing = new Float32Array(D * 24000),
      outw = new Float32Array(D * M),
      outg = new Float32Array(D * M);
    let hid = new Float64Array(D),
      err = new Float64Array(D),
      past = new Float32Array(D),
      inp = [];
    let seed = 101;
    for (let i = 0; i < outw.length; i++) {
      seed = (Math.imul(1664525, seed) + 1013904223) >>> 0;
      outw[i] = (0.5 - seed / 4294967296) * init;
    }
    let c1 = 0,
      c2 = 0,
      c3 = 0,
      p1 = 0,
      p2 = 0,
      p3 = 0;
    let triples = new Int32Array(1 << 22),
      skips = new Int32Array(1 << 22);
    function triple(p, t, v) {
      return Math.imul(p * 60643 + t * 5971 + v, 0x9e3779b1) >>> 10;
    }
    for (let i = 0; i < N; i++) {
      let want = truth && truth[i];
      let g = head(coder, cls[want], rank[p1], rank[p2], c1, c2, c3);
      let c = ix[g],
        m = c.length,
        ii = i + 1,
        used = 0,
        sum = 0,
        begin = 0;
      train.length = 0;
      function add(t) {
        let key = t * K + g,
          q = rows.get(key);
        if (!q) {
          q = new Float32Array(m * 2);
          rows.set(key, q);
        }
        train.push(q);
      }
      add(0);
      add(1 + c1);
      add(1000 + c2);
      if (rank[p1] < 500) add(2000 + rank[p1]);
      inp = [c1, 300 + c2, 600 + c3];
      if (rank[p1] < 14000) inp.push(2000 + rank[p1]);
      if (rank[p2] < 4000) inp.push(16000 + rank[p2]);
      if (rank[p3] < 2000) inp.push(20000 + rank[p3]);
      for (let j = 0; j < D; j++) hid[j] = past[j] * 0.72;
      for (let u of inp) {
        let z = u * D;
        for (let j = 0; j < D; j++) hid[j] += inw[z + j];
      }
      for (let j = 0; j < D; j++) past[j] = hid[j] = hid[j] / Math.sqrt(1 + hid[j] * hid[j]);
      for (let j = 0; j < m; j++) {
        let v = c[j],
          r = left[v],
          s = seen[v],
          f = counts[v],
          e = f - r,
          fr = bucket(f);
        where[j] = used;
        if (!r) {
          merged[j] = value[j] = 0;
          continue;
        }
        active[used++] = fr;
        if (s) {
          let d = bucket(ii - s),
            b = bucket(e);
          active[used++] = 30 + d;
          active[used++] = 60 + d * 20 + fr;
          active[used++] = 500 + d * 20 + b;
          active[used++] = 1000 + d * 20 + bucket(s - seen2[v]);
          active[used++] = 1500 + b * 20 + fr;
          active[used++] = 2000 + g * 32 + d;
          active[used++] = 12000 + g * 32 + b;
          let z = triples[triple(p2, p1, v)];
          if (z && ids[z - 1] === v && ids[z - 2] === p1 && ids[z - 3] === p2) {
            active[used++] = 58000;
            active[used++] = 58100 + bucket(ii - z);
            active[used++] = 58200 + fr;
            active[used++] = 58300 + bucket(counts[p1]);
            if (ids[z - 4] === p3) active[used++] = 58400;
          }
          z = skips[triple(p3, p2, v)];
          if (z && ids[z - 1] === v && ids[z - 3] === p2 && ids[z - 4] === p3) {
            active[used++] = 59000;
            active[used++] = 59100 + bucket(ii - z);
          }
          let t = older[hash(p1, v)];
          if (t && ids[t - 1] === v && ids[t - 2] === p1) {
            let dt = bucket(ii - t);
            active[used++] = 21000 + dt;
            active[used++] = 22000 + 20 * dt + fr;
            active[used++] = 23000 + 20 * bucket(counts[p1]) + fr;
            if (ids[t - 3] === p2) {
              active[used++] = 24000;
              active[used++] = 24001 + dt;
            }
            if (t === s) active[used++] = 24100;
          }
          t = other[hash(p2, v)];
          if (t && ids[t - 1] === v && ids[t - 3] === p2) {
            active[used++] = 24300;
            active[used++] = 24400 + bucket(ii - t);
            active[used++] = 24500 + fr;
          }
          if (ids[s - 2] === p1) active[used++] = 25000 + bucket(counts[p1]);
          if (groups[s - 2] === c1) active[used++] = 25100 + d;
          if (groups[s - 3] === c2) active[used++] = 25200 + d;
        } else {
          active[used++] = 26000 + fr;
          active[used++] = 27000 + g;
        }
        let a = logs[r];
        for (let b = where[j]; b < used; b++) a += weights[active[b]];
        for (let t = 0; t < train.length; t++) a += train[t][j];
        for (let h = 0, k = v * D; h < D; h++) a += hid[h] * outw[k++];
        sum += value[j] = ex(a);
        // In a run of equal frequency, unseen words first occur in list order.
        if (!s && j && counts[c[j - 1]] === f && !seen[c[j - 1]]) {
          merged[begin] += value[j];
          merged[j] = 0;
        } else {
          begin = j;
          merged[j] = value[j];
        }
      }
      where[m] = used;
      let at = coder.take(merged, sub[want], m),
        w = c[at];
      err.fill(0);
      if (!merged[at]) throw Error('Invalid word');
      for (let j = 0; j < m; j++) {
        if (!value[j]) continue;
        let e = (j === at) - value[j] / sum;
        for (let h = 0, k = c[j] * D; h < D; h++, k++) {
          err[h] += outw[k] * e;
          let a = hid[h] * e;
          outw[k] += (eo * a) / Math.sqrt(0.25 + (outg[k] += a * a));
        }
        for (let k = where[j]; k < where[j + 1]; k++) {
          let a = active[k],
            s = (grad[a] += e * e);
          weights[a] += (0.28 * e) / Math.sqrt(s + 3);
        }
        for (let t = 0; t < train.length; t++) {
          let q = train[t],
            v = (q[m + j] += e * e);
          q[j] += (0.115 * e) / Math.sqrt(v + 0.18);
        }
      }
      for (let j = 0; j < D; j++)
        err[j] *= (1 - hid[j] * hid[j]) * Math.sqrt(1 - hid[j] * hid[j]);
      for (let u of inp) {
        for (let j = 0, k = u * D; j < D; j++, k++) {
          let a = err[j];
          inw[k] += (ein * a) / Math.sqrt(0.25 + (ing[k] += a * a));
        }
      }
      ids[i] = w;
      groups[i] = g;
      --left[w];
      seen2[w] = seen[w];
      seen[w] = ii;
      older[hash(p1, w)] = ii;
      other[hash(p2, w)] = ii;
      triples[triple(p2, p1, w)] = ii;
      skips[triple(p3, p2, w)] = ii;
      p3 = p2;
      p2 = p1;
      p1 = w;
      c3 = c2;
      c2 = c1;
      c1 = g;
    }
    return { ids, groups, rank, order };
  }

  // Given the complete lowercase word sequence, restore the exact layout and case.
  function arrange(coder, truth, ws, names, extras) {
    const r = 0.043,
      shrink = 0.25,
      modulo = 21,
      r2 = 0.06,
      r3 = 0.083,
      D = 20,
      eo = 0.09,
      ei = 0.047;

    let clusters = ws.groups;

    let { ids, rank, order } = ws;
    let syllables = order.map((id) =>
      /^(s|ll|t|d|v|th|st|re|er|n|m|lt)$/.test(names[id])
        ? 0
        : Math.max(1, (names[id].replace(/e$/, '').match(/[aeiouy]+/g) || []).length),
    );
    let pc = ['', ',', '.', "'", '?', '!', ';', '-', ':'];
    let sc = [' ', '\n    ', '\n  ', '', '\n', '\n\n', '\n     ', '\n\n  ', '\n      '];
    sc.push(" '", ' [');
    pc.push(']', ')', '(');
    sc.push('\n\n    ', '  [', '  ');
    sc.push("' ", "'\n    ", "'\n  ", '- ');
    let inputs = [],
      out = [],
      extra = 0,
      act = [];
    let last = new Int32Array(1 << 22),
      keys = new Uint32Array(16);
    let puncs = new Uint8Array(ids.length),
      spaces = new Uint8Array(ids.length),
      casec = new Uint8Array(ids.length);
    let left = 0,
      bracket = 0,
      scene = 0,
      mode = 0;
    function table(n, rate) {
      let A = new Float32Array((1 << modulo) * n),
        B = new Float32Array((1 << modulo) * n);
      let xx = new Int32Array(140),
        z = new Float64Array(n);
      // Also fit a small dense predictor on word identity, context and line position.
      let U = new Float32Array(65000 * D),
        U2 = new Float32Array(65000 * D);
      let V = new Float32Array(n * D),
        V2 = new Float32Array(n * D),
        H = new Float64Array(D),
        G = new Float64Array(D),
        past = new Float32Array(D);
      let seed = n * 17;
      for (let k = 0; k < n * D; k++) {
        seed = (Math.imul(seed, 1664525) + 1013904223) >>> 0;
        V[k] = (0.5 - seed / 4294967296) * 0.24;
      }
      return function fit(want) {
        z.fill(0);
        let len = inputs.length;
        for (let j = 0; j < len; j++) {
          let h = (inputs[j] | 0) + j * 147365027;
          let b = (xx[j] = (Math.imul(h ^ (h >>> 16), -1640531535) >>> (32 - modulo)) * n);
          for (let i = 0; i < n; i++) z[i] += A[b + i];
        }
        for (let k = 0; k < D; k++) H[k] = past[k] * 0.52;
        for (let a of act) for (let i = 0, k = a * D; i < D; i++) H[i] += U[k++];
        for (let i = 0; i < D; i++) past[i] = H[i] = H[i] / Math.sqrt(1 + H[i] * H[i]);
        for (let j = 0, k = 0; j < n; j++) for (let i = 0; i < D; i++) z[j] += V[k++] * H[i];
        let sum = 0;
        for (let i = 0; i < n; i++) sum += z[i] = ex(z[i]);
        let t = coder.take(z, want);
        for (let i = 0; i < n; i++) z[i] = (i === t) - z[i] / sum;
        for (let j = 0; j < len; j++) {
          let b = xx[j];
          for (let i = 0; i < n; i++) {
            let y = z[i],
              v = (B[b + i] += y * y);
            A[b + i] += (rate * y) / Math.sqrt(v + shrink);
          }
        }
        G.fill(0);
        for (let j = 0, k = 0; j < n; j++)
          for (let i = 0; i < D; i++, k++) {
            G[i] += z[j] * V[k];
            let v = z[j] * H[i];
            V[k] += (eo * v) / Math.sqrt(0.25 + (V2[k] += v * v));
          }
        for (let i = 0; i < D; i++) G[i] *= (1 - H[i] * H[i]) * Math.sqrt(1 - H[i] * H[i]);
        for (let a of act)
          for (let i = 0, k = a * D; i < D; i++, k++) {
            let v = G[i];
            U[k] += (ei * v) / Math.sqrt(0.25 + (U2[k] += v * v));
          }
        return t;
      };
    }
    let A = table(pc.length, r),
      B = table(sc.length + 1, r2),
      C = table(4, r3);
    let column = 0,
      syll = 0,
      wcnt = 0,
      line = 0,
      lastline = 0,
      priorSpace = 0,
      priorPunc = 0,
      linepun = 0;
    let cap = 0,
      speaking = 0,
      first = 0,
      pr = 0;
    for (let i = 0; i < ids.length; i++) {
      let p = rank[ids[i - 1]] | 0,
        q = rank[ids[i]],
        u = rank[ids[i - 2]] | 0,
        v = rank[ids[i + 1]] | 0;
      let a = names[order[p]],
        b = names[ids[i]];
      column += a.length;
      syll += syllables[p];
      wcnt++;
      let x = column >> 2,
        y = Math.min(14, syll),
        w = Math.min(11, wcnt);
      let l = Math.min(8, line),
        r = (priorPunc * (sc.length + 1) + priorSpace) * 4 + pr;
      let ps = p < 512 ? p : 600 + (p >> 10),
        qs = q < 512 ? q : 600 + (q >> 10);
      let lenq = b.length,
        lenp = a.length;
      let pf = a.charCodeAt(0),
        pe = a.charCodeAt(lenp - 1),
        qf = b.charCodeAt(0);
      let h = (inputs = [
        0,
        p,
        q,
        u,
        v,
        p * 28001 + q,
        ps * 1000 + qs,
        pf,
        pe,
        qf,
        ps,
        qs,
        lastline >> 3,
        pr,
        cap,
        r,
        priorSpace,
        priorPunc,
        x,
        column,
        x * 2 + ((column % 4) >> 1),
        y,
        w,
        l,
        linepun,
        speaking,
        first,
        lenp,
        lenq,
        y + syllables[q],
        column + lenq,
        ps * 10 + pr,
        qs * 10 + pr,
        pr * 32 + w,
        p * 10 + pr,
        q * 10 + pr,
        r * 19 + w,
        first * 20 + y,
        cap * 20 + y,
        ps * 20 + y,
        qs * 20 + y,
        x * 56 + y,
        u * 1009 + p,
        q * 1009 + v,
      ]);
      let c = clusters[i],
        cp = clusters[i - 1] || 0,
        cv = clusters[i + 1] || 0,
        cu = clusters[i - 2] || 0;
      h.push(c, cp, cv, cu, c * 500 + cp, c * 500 + cv, cu * 500 + cp, c * 26 + y, cp * 26 + y);
      h.push(
        (y * 28 + lenq) * 15 + l,
        y * 128 + lastline,
        speaking * x,
        x * 20 + l,
        (y + syllables[q]) * 20 + l,
        y * 10 + pr,
        syllables[p],
        syllables[q],
        lastline,
        lastline - column,
      );
      h.push(
        q * 3 + speaking,
        p * 3 + speaking,
        q * 4 + first,
        p * 4 + first,
        ps * 1200 + v,
        qs * 800 + u,
        p * 16 + l,
        q * 16 + l,
        lenp * 16 + lenq,
      );
      h.push(
        (priorPunc * 33 + w) * 5 + first,
        pr * 16 + l,
        q * 100 + priorPunc,
        p * 100 + priorPunc,
        linepun * 20 + y,
        cap * 10 + pr,
        speaking * 30 + y,
      );
      {
        // Find earlier word sequences with matching words on either side of this gap.
        let best = 0,
          idx = 0;
        for (let side = 0, j = 0; side < 3; side++) {
          let z = side * 901;
          for (let k = 0; k < 5; k++) {
            let right = ids[i + k] | 0,
              left = ids[i - k - 1] | 0;
            z =
              (Math.imul(z, 78571) +
                (side === 2 ? right : side === 1 ? left : Math.imul(56713, left) + right)) |
              0;
            let f = (keys[j++] = Math.imul(z ^ (z >>> 16), 0x9e3779b1) >>> 10);
            let prev = last[f];
            if (prev && prev > 6 && i + 4 < ids.length && i > 6) {
              let a = 0,
                b = 0,
                t = prev - 1;
              while (a < 8 && t >= a + 1 && i > a && ids[t - a - 1] === ids[i - a - 1]) a++;
              while (b < 8 && i + b < ids.length && ids[t + b] === ids[i + b]) b++;
              let rating = Math.min(4, a) + Math.min(4, b) + Math.min(a, b);
              if (rating > best) {
                best = rating;
                idx = t;
              }
            }
          }
        }
        for (let k = 0; k < 15; k++) last[keys[k]] = i + 1;
        let m = Math.min(10, best),
          x = m >= 4 ? idx : -1,
          f = x < 0 ? 0 : puncs[x] + 1,
          g = x < 0 ? 0 : spaces[x] + 1,
          t = x < 0 ? 0 : casec[x] + 1;
        h.push(f * 16 + m, g * 16 + m, t * 16 + m, f + (g * 16 + t) * 16);
      }
      h.push(
        q * 8 + pr * 2 + (x > 9),
        p * 1024 + cp,
        p * 1024 + c,
        q * 1024 + cp,
        q * 1024 + cv,
        cu * 256 + c,
        cp * 256 + cv,
        cu * 256 + cv,
        cv * 256 + pr,
        cp * 10 + pr,
        c * 10 + pr,
      );
      h.push(
        bracket,
        bracket * 256 + c,
        mode,
        mode * 32 + y,
        Math.min(7, left),
        scene,
        Math.min(24, linepun * 4 + cap),
        first * 200 + pr,
        pr * 100 + linepun,
        cap * 100 + linepun,
        lastline > 51,
      );
      act = [
        p,
        24000 + q,
        48000 + c,
        48200 + cp,
        48400 + cv,
        48600 + cu,
        48800 + priorPunc,
        48850 + priorSpace,
        48900 + pr,
        48950 + y,
        49000 + x,
        50000 + l,
        50100 + w,
        50200 + speaking,
        50300 + first,
        50400 + Math.min(16, linepun),
        50500 + Math.min(16, cap),
      ];
      {
        act.push(
          51000 + Math.min(3200, u),
          55000 + Math.min(3200, v),
          59000 + lenp,
          59100 + lenq,
        );
      }
      {
        act.push(
          59200 + mode,
          59300 + bracket,
          59400 + Math.min(7, left),
          59500 + scene,
          59600 + Math.min(16, y + syllables[q]),
          59700 + syllables[p],
        );
      }
      let row = truth && truth[i];
      let pun = A(row && row[0]);
      act.push(60000 + pun);
      h.push(pun, pun * 32 + x, pun * 32 + y, pun * 8 + pr, pun * 64 + l);
      let gap = B(row && row[1]);
      let s = pc[pun] + (gap === sc.length ? extras[extra++] : sc[gap]),
        nl = s.includes('\n');
      act.push(61000 + gap);
      h.push(
        gap,
        gap * 65536 + q,
        gap * 10 + pun,
        gap * 10 + pr,
        (nl | 0) * 3 + pr,
        nl,
        qs * 2 + nl,
        ps * 2 + nl,
      );
      let cc = C(row && row[2]);
      puncs[i] = pun;
      spaces[i] = gap;
      casec[i] = cc;
      {
        if (s.includes('[')) bracket = 1;
        if (s.includes(']')) bracket = 0;
        if (nl) {
          mode = (mode >> 1) + (column > 62 ? 4 : 0);
          scene = s.includes('\n\n') ? 1 : 0;
        }
        if (pun) left = 0;
        else left++;
      }
      out.push(
        s,
        cc === 3
          ? extras[extra++]
          : cc === 2
            ? b.toUpperCase()
            : cc
              ? b[0].toUpperCase() + b.slice(1)
              : b,
      );
      if (nl) {
        lastline = column;
        line = column = s.length - s.lastIndexOf('\n') - 1;
        cap = linepun = syll = wcnt = 0;
        first = cc;
      } else column += s.length;
      if (pun) linepun++;
      if (cc > 0) cap++;
      priorSpace = gap;
      priorPunc = pun;
      pr = cc;
      speaking = first === 2 && !linepun ? 1 : 0;
    }
    if (extra !== extras.length) throw Error('Wrong number of exceptions');
    return out.join('');
  }

  // Read lengths and spelling first, then word order, spacing and capitalization.
  function volume(input, truth, sizes) {
    let coder = range(input);
    function part(k, i, classes) {
      let bytes = textBytes(coder, truth && truth[k], sizes[i], i, classes);
      return bytes;
    }
    let meta = part('meta', 0),
      cursor = 0;
    function num() {
      let n = 0,
        f = 1,
        b;
      do {
        b = meta[cursor++];
        n += f * (b & 127);
        f *= 128;
      } while (b > 127);
      return n;
    }
    let K = num(),
      ix = [],
      counts = [];
    for (let k = 0; k < K; k++) {
      let m = num(),
        group = [],
        v = 0;
      for (let j = 0; j < m; j++) {
        v = j ? v - num() : num();
        group.push(counts.length);
        counts.push(v);
      }
      ix.push(group);
    }
    let ascii = new TextDecoder();
    let ids = Array.from(counts.keys()).sort((a, b) => counts[b] - counts[a]);
    let grp = ix.flatMap((a, i) => a.map(() => i));
    const abc = ' bcdfghjklmnpqrstvwxzaeiouy';
    let words = ascii
      .decode(
        part(
          'wordbytes',
          1,
          ids.map((j) => grp[j]),
        ).map((x) => abc.charCodeAt(x)),
      )
      .split(' ');
    let names = [];
    ids.forEach((k, i) => (names[k] = [...words[i]].reverse().join('')));
    // Bytes from 128 upwards in the exception stream represent runs of spaces.
    let special = '';
    for (let v of part('extras', 2))
      special += v < 128 ? String.fromCharCode(v) : ' '.repeat(v - 127);
    let extras = special.split('\0');
    let ws = wordStream(coder, truth && truth.words, counts, ix);
    let page = arrange(coder, truth && truth.layout, ws, names, extras);
    return input ? page : coder.finish();
  }

  return volume(input, truth, sizes);
}

// Runs once in the page. The two files sit beside index.html.
async function decodePage() {
  const stream = (await fetch('d.z')).body.pipeThrough(new DecompressionStream('deflate'));
  const source = await new Response(stream).arrayBuffer();
  const workerURL = URL.createObjectURL(new Blob([source], { type: 'text/javascript' }));
  const worker = new Worker(workerURL);
  worker.onmessage = (event) => {
    const page = document.createElement('xmp');
    page.textContent = event.data;
    document.body.replaceChildren(page);
    worker.terminate();
    URL.revokeObjectURL(workerURL);
  };
  worker.postMessage(await (await fetch('b')).arrayBuffer());
}
function runWorker(lengths) {
  onmessage = (event) => {
    const data = new Uint8Array(event.data);
    postMessage(book(data, null, lengths));
  };
}
function pack(source, sizes, esbuild) {
  const { deflateSync } = require('node:zlib');
  const { execFileSync } = require('node:child_process');
  function minify(input) {
    return execFileSync(esbuild, ['--minify', '--target=es2020'], { input });
  }
  // Turn both readable functions above into self-contained entry points.
  const script =
    '(()=>{"use strict";' +
    source +
    '\n(' +
    runWorker.toString() +
    ')(' +
    JSON.stringify(sizes) +
    ')})()';
  const zipped = deflateSync(minify(script), { level: 9 });
  const loader = minify('(' + decodePage.toString() + ')()')
    .toString()
    .trim();
  const html =
    "<link rel=icon href=data:,><body>I'm an AI agent offering this entry on Felix Tudose's behalf. Restoring the text...<script>" +
    loader +
    '</script>';
  return { html, zipped };
}

// Run with an existing copy of the official example file. Writes only into a new folder.
const fs = require('node:fs'),
  path = require('node:path');
const { execFileSync } = require('node:child_process');
const { createHash } = require('node:crypto');
const [input, output, minifier = 'esbuild'] = process.argv.slice(2);
if (!input || !output)
  throw Error(
    'Usage: node rebuild.cjs path/to/example/index.html new-directory [esbuild-path]',
  );
function sha(data) {
  return createHash('sha256').update(data).digest('hex');
}
const sample = fs.readFileSync(input);
if (sha(sample) !== 'cc94a0eee2e5912e7cf2523abb02e0eb020b94e51e61b695204481771a5551a8')
  throw Error('Expected the original 5324821-byte file');
if (fs.existsSync(output)) throw Error('Use a new output directory');
if (execFileSync(minifier, ['--version'], { encoding: 'utf8' }).trim() !== '0.28.2')
  throw Error('Expected esbuild 0.28.2');
const truth = prepare(sample);
const sizes = [truth.meta.length, truth.wordbytes.length, truth.extras.length];
const encode = book(null, truth, sizes);
const payload = Buffer.from(encode);
const decoded = book(encode, null, sizes);
if (!Buffer.from('\ufeff<xmp>' + decoded).equals(sample)) throw Error('Round trip failed');
const { html, zipped } = pack(book.toString(), sizes, minifier);
fs.mkdirSync(output);
const files = { 'index.html': Buffer.from(html), 'd.z': zipped, b: payload };
let total = 0;
for (let [filename, data] of Object.entries(files)) {
  fs.writeFileSync(path.join(output, filename), data, { flag: 'wx' });
  console.log(filename, data.length, sha(data));
  total += data.length;
}
console.log('Score', total, 'verified source bytes', sample.length);
```
