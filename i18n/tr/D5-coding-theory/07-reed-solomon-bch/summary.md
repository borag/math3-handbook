---
title: "Özet"
source: content/D5-coding-theory/07-reed-solomon-bch/summary.md
source_hash: "79de2907"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir Reed-Solomon kodu, derecesi $k$'den küçük polinomların, $n \le q$ olmak üzere birbirinden farklı $n$ noktadaki değerlerinden oluşur. Bir $[n, k, n - k + 1]_q$ kodudur, dolayısıyla bir MDS kodudur.
- Genelleştirilmiş bir Reed-Solomon kodunun duali, noktaları aynı, çarpanları başka olan genelleştirilmiş bir Reed-Solomon kodudur.
- $1, \alpha, \dots, \alpha^{q-2}$ noktaları için bir Reed-Solomon kodu, sıfırları $\alpha, \dots, \alpha^{n-k}$ olan devirli bir koddur.
- BCH sınırı: tanımlayıcı kümesinde ardışık $\delta - 1$ üs bulunan ve $\{0\}$ olmayan devirli bir kodun en küçük uzaklığı en az $\delta$'dır. Gerçek uzaklık daha büyük olabilir.
- Uzunluğu $q^m - 1$ olan BCH kodu, bir Reed-Solomon kodunun alt cisim alt kodudur. Bir alt cisim alt kodunun duali, dual kodun izidir.
- Zincirleme, boyutları ve uzunlukları çarpar ve uzaklığı en az $dD$ çarpımıdır. Serpiştirme bir patlamayı birkaç kod kelimesine dağıtır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{RS}_q[n, k]$ | $\mathbb{F}_q$ üzerinde $n$ noktalı ve boyutu $k$ olan Reed-Solomon kodu | @sec:rsb-rs |
| $\alpha_i$, $v_i$, $u_i$ | noktalar, çarpanlar ve dualin çarpanları | @sec:rsb-rs |
| $\alpha$, $g$ | mertebesi $n$ olan bir eleman ve üreteç polinomu | @sec:rsb-cyclic |
| $\delta$, $b$ | bir BCH kodunun tasarlanan uzaklığı ve ilk üssü | @sec:rsb-bch |
| $C\vert_{\mathbb{F}_q}$ | $C$'nin alt cisim alt kodu, yani bütün harfleri $\mathbb{F}_q$'da olan kod kelimeleri | @sec:rsb-subfield |
| $\operatorname{Tr}(D)$ | $y \in D$ olan $(\operatorname{Tr}(y_1), \dots, \operatorname{Tr}(y_n))$ kelimeleri | @sec:rsb-subfield |
| $I$ | serpiştirme derinliği | @sec:rsb-practice |
