---
title: "Özet"
source: content/T5-local-fields/08-different-discriminant/summary.md
source_hash: "9f9dced5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathfrak{D}_{L/K}$ diferenti, $\mathcal{O}_L$'nin iz formuna göre dualinin tersidir. $d = d(L/K)$ ile $\Pi^d\mathcal{O}_L$'dir ve $\mathfrak{d}_{L/K}$ diskriminantını $\pi^{fd}$ üretir (@def:ldif-different, @prop:ldif-rules).
- Bir $K \subseteq L \subseteq M$ kulesinde üsler $d(M/K) = d(M/L) + e(M/L)\,d(L/K)$ eşitliğini sağlar (@prop:ldif-rules).
- $\mathcal{O}_L = \mathcal{O}_K[x]$ ise $x$'in minimal polinomunun $x$'teki türevi diferenti üretir (@prop:ldif-derivative). Genişleme ancak ve ancak $d(L/K) = 0$ ise dallanmamıştır (@thm:ldif-unramified).
- Kalan sınıfı cismi genişlemesi ayrılabilir olan bir Galois genişlemesi için $d(L/K)$, $i \geq 0$ için $\lvert G_i \rvert - 1$ sayılarının toplamıdır. Bu, Hilbert formülüdür (@thm:ldif-hilbert). Üst numaralamada bir integral olur (@cor:ldif-upper).
- Uysal bir genişleme için üs $e - 1$'dir. Vahşi bir genişleme için $e$ ile $e - 1 + v_L(e)$ arasındadır (@thm:ldif-exponent). Bir Eisenstein polinomunun katsayıları onu hemen verir (@prop:ldif-eisenstein).
- Sayı cisimlerinin bir genişlemesinin diferentinin her asaldaki üssü, yerel genişlemenin üssüdür. Demek ki $\lvert d_E \rvert$, $E$'nin yerleri üzerinden bir çarpımdır (@thm:ldif-local-global).
- 2'den farklı bir $p$ asalı için $\mathbb{Q}(\sqrt[p]m)$'nin diskriminantı yalnızca $m$'deki asallara ve $p^2$ modülünde $m$'ye bağlıdır (@thm:ldif-pure).
- Derecesi $n$ olan ve verilen sonlu bir asallar kümesinin dışında dallanmayan sonlu sayıda sayı cismi vardır (@thm:ldif-finite). $\{2, 3\}$ için $7$ kuadratik ve $9$ kübik cisim vardır (@ex:ldif-two-three).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{O}_L^\vee$ | $\mathcal{O}_L$'nin iz formuna göre duali | @sec:ldif-different |
| $\mathfrak{D}_{L/K}$ | bir $L/K$ genişlemesinin diferenti | @sec:ldif-different |
| $\mathfrak{d}_{L/K}$ | bir $L/K$ genişlemesinin diskriminantı, $\mathcal{O}_K$'nin bir ideali | @sec:ldif-different |
| $d(L/K)$ | diferentin üssü | @sec:ldif-different |
| $s_p$ | $p$'nin $d_E$'deki üssü | @sec:ldif-local-global |

## Ana örnekler

| Genişleme | $e$ | $f$ | $d(L/K)$ |
| --- | --- | --- | --- |
| $\mathbb{Q}_2$ üzerinde $\mathbb{Q}_2(\sqrt5)$ cismi | $1$ | $2$ | $0$ |
| $\mathbb{Q}_2$ üzerinde $\mathbb{Q}_2(\sqrt3)$ cismi | $2$ | $1$ | $2$ |
| $\mathbb{Q}_2$ üzerinde $\mathbb{Q}_2(\sqrt2)$ cismi | $2$ | $1$ | $3$ |
| $\mathbb{Q}_p$ üzerinde $\mathbb{Q}_p(\zeta_p)$ cismi | $p - 1$ | $1$ | $p - 2$ |
| $\mathbb{Q}_2$ üzerinde $\mathbb{Q}_2(\zeta_8)$ cismi | $4$ | $1$ | $8$ |
| $\mathbb{Q}_3$ üzerinde $\mathbb{Q}_3(\zeta_9)$ cismi | $6$ | $1$ | $9$ |
| $\mathbb{Q}_3$ üzerinde $\mathbb{Q}_3(\sqrt[3]2)$ cismi | $3$ | $1$ | $3$ |
| $\mathbb{Q}_3$ üzerinde $\mathbb{Q}_3(\sqrt[3]3)$ cismi | $3$ | $1$ | $5$ |
