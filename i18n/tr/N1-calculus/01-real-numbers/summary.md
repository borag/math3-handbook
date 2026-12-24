---
title: Özet
source: content/N1-calculus/01-real-numbers/summary.md
source_hash: "d89c1a04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Rasyonel sayıların boşlukları vardır: karesi 2'den küçük olan pozitif rasyonel sayıların kümesinin $\mathbb{Q}$ içinde en küçük üst sınırı yoktur (@prop:reals-rationals-gap).
- Sıralı cisim, $+$, $\cdot$ ve $<$ için on bir aksiyoma uyar. Eşitsizliklerin bütün kuralları bunlardan çıkar. Mutlak değer $\lvert x \rvert$, $\lvert x - y \rvert$ uzaklığını verir ve $\lvert x - c \rvert < r$ ifadesi $c - r < x < c + r$ demektir.
- Üçgen eşitsizliği $\lvert x + y \rvert \le \lvert x \rvert + \lvert y \rvert$ her sıralı cisimde geçerlidir (@thm:reals-triangle).
- Supremum, en küçük üst sınırdır. $\mathbb{R}$ tam ve sıralı cisimdir: üstten sınırlı ve boş olmayan her kümenin bir supremumu vardır. Bir $s$ sayısı, bir üst sınır olduğunda ve her $\varepsilon > 0$ için $A$'nın bir elemanı $s - \varepsilon$'u geçtiğinde $\sup A$ olur (@prop:reals-sup-approx).
- Doğal sayılar üstten sınırlı değildir, bu yüzden büyük $n$ için $1/n < \varepsilon$ olur (@thm:reals-archimedean). Her gerçek $x$ sayısının bir tam kısmı $\lfloor x \rfloor$ vardır ve iki gerçek sayının arasında bir rasyonel sayı bulunur (@thm:reals-rationals-dense).
- Her $x > 0$ sayısının tek bir pozitif $n$. dereceden kökü vardır (@thm:reals-nth-root). Kesin rasyonel aritmetikle ikiye bölme yöntemi $\sqrt{2}$ değerini istenen sayıda basamağa kadar hesaplar.
- İç içe, kapalı ve sınırlı aralıkların bir ortak noktası vardır; uzunlukları 0'a küçüldüğünde ise tek bir ortak noktası vardır (@prop:reals-nested-intervals). Ondalık gösterimler, uzunluğu $10^{-k}$ olan iç içe aralıklardır.
- $\mathbb{R}$ sayılamazdır (@thm:reals-uncountable), bu yüzden gerçek sayıların çoğu irrasyoneldir.
- Dedekind kesimleri ya da Cauchy dizileri $\mathbb{R}$'yi $\mathbb{Q}$'dan kurar ve herhangi iki tam ve sıralı cisim, tek bir yeniden adlandırma farkıyla aynıdır (@prop:reals-unique-field).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{R}$ | gerçek sayılar cismi | @sec:completeness-axiom |
| $\lvert x \rvert$ | bir gerçek sayının mutlak değeri | @sec:ordered-field |
| $\sup A$ | bir kümenin supremumu, yani en küçük üst sınırı | @sec:completeness-axiom |
| $\inf A$ | bir kümenin infimumu, yani en büyük alt sınırı | @sec:completeness-axiom |
| $\lfloor x \rfloor$ | bir gerçek sayının tam kısmı, yani $x$'ten büyük olmayan en büyük tam sayı | @sec:archimedean |
| $\sqrt[n]{x}$ | pozitif bir gerçek sayının pozitif $n$. dereceden kökü | @sec:real-roots |
| $[a, b]$ | $a$'dan $b$'ye kapalı aralık | @sec:nested-intervals |
| $(a, b)$ | $a$'dan $b$'ye açık aralık | @sec:nested-intervals |
