---
title: "Özet"
source: content/N11-elliptic-equations/02-sobolev-embeddings/summary.md
source_hash: "a26967df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Ölçekleme, $\mathbb{R}^n$ üzerinde $\lVert u \rVert_{L^q} \le C \lVert \nabla u \rVert_{L^p}$'ye yalnızca $p < n$ ve $\frac1q = \frac1p - \frac1n$ için izin verir (@prop:esm-scaling). Bu $q$ sayısı $p^* = \frac{np}{n-p}$ Sobolev üssüdür. Uzayda $2^* = 6$'dır.
- Gölgeleri küçük olan bir cismin hacmi küçüktür: $|E|^{n-1} \le \prod_i |E_i|$ (@lem:esm-loomis-whitney).
- $1 \le p < n$ için $L^p$'deki gradyan, $u$'yu $L^{p^*}(\mathbb{R}^n)$'de sınırlar (@thm:esm-sobolev). $p = 1$ durumu doğrular boyunca integralleri kullanır, $p > 1$ durumu ise onu $|u|$'nun bir kuvveti için kullanır.
- Bir fonksiyon eksi onun dışbükey bir küme üzerindeki ortalaması, en çok bir sabit çarpı $|\nabla u|$'nun Riesz potansiyelidir (@lem:esm-riesz-potential). $p > n$ için bu, $1 - \frac np$ üssüyle Hölder sürekliliği verir (@thm:esm-morrey).
- Bir Lipschitz bölgesi üzerinde $k - \frac np$ belirleyicidir: $0$'ın altında $\frac1q \ge \frac1p - \frac kn$ için $L^q$, $0$'da her sonlu $q$, $0$'ın üstünde bir $C^{m,\gamma}(\bar U)$ uzayı elde ederiz (@thm:esm-embedding).
- $L^q(U)$'ya gömme $q < p^*$ için kompakttır (@thm:esm-rellich-kondrachov). Yoğunlaşma, sonsuza öteleme ve salınım kompaktlığı yitirmenin yollarıdır (@ex:esm-lost).
- Bağlantılı bir Lipschitz bölgesi üzerinde $\lVert u - u_U \rVert_{L^p} \le C \lVert \nabla u \rVert_{L^p}$'dir (@thm:esm-poincare-wirtinger). Yuvarlar üzerinde sabit $C r$'dir (@cor:esm-sobolev-poincare). İnce bir koridor onu büyütür (@ex:esm-dumbbell). Büyük bir küme üzerinde $0$ olan bir fonksiyon ortalama gerektirmez (@prop:esm-zero-set).
- $p = n$ için $\exp(c |u|^{n/(n-1)})$ fonksiyonu integrallenebilirdir (@thm:esm-trudinger).
- $n = 3$ ve $p = 2$ için en iyi sabit, $(1 + |x|^2)^{-1/2}$ ekstremal fonksiyonuyla, $0.42726$'dır (@ex:esm-extremal). $p = 1$ için Sobolev eşitsizliği bir izoperimetrik eşitsizliktir (@prop:esm-isoperimetric).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $p^*$ | $p < n$'nin $np/(n - p)$ Sobolev üssü | @sec:esm-opening |
| $K_{n,p}$ | bu bölümün Sobolev eşitsizliğindeki sabit | @sec:esm-sobolev |
| $I_1 f$ | $f$'nin 1 mertebeli Riesz potansiyeli | @sec:esm-morrey |
| $[u]_\gamma$ | $u$'nun $\gamma$ üslü Hölder yarı normu | @sec:esm-morrey |
| $C^{m,\gamma}(\bar U)$ | $m$ türevi olan ve $m$ mertebeli türevleri Hölder sürekli olan fonksiyonlar | @sec:esm-morrey |
| $u_E$ | $u$'nun $E$ kümesi üzerindeki ortalaması | @sec:esm-morrey |
| $S_n$ | $p = 2$ için Sobolev eşitsizliğindeki en iyi sabit | @sec:esm-best-constant |
