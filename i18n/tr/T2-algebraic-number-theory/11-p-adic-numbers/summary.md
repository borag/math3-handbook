---
title: "Özet"
source: content/T2-algebraic-number-theory/11-p-adic-numbers/summary.md
source_hash: "f25c9192"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Yakınsak dizileri aynı olan mutlak değerler birbirinin kuvvetidir (@prop:padl-equivalent) ve bunların sınıfları yerlerdir. $\mathbb{Q}$'nun yerleri $\infty$ ve asallardır (@thm:padl-ostrowski).
- Sıfırdan farklı bir rasyonel sayı için bütün yerler üzerinden çarpım $1$'dir (@prop:padl-product).
- $\mathbb{Z}_p$, yerel üreteci $p$ olan kompakt bir ayrık değerleme halkasıdır (@prop:padl-ring, @prop:padl-compact). Elemanları basamak dizileridir (@thm:padl-expansion) ve periyodik olanları rasyoneldir (@prop:padl-periodic).
- $f(a)$, $f'(a)$'nın karesinden küçükse $a$'nın yakınında bir kök vardır ve Newton yöntemi basamakları iki katına çıkarır (@thm:padl-hensel). Bir birim, $p$ modülünde ya da $p = 2$ için $8$ modülünde bir kareyse bir karedir (@prop:padl-squares).
- Bir kuvvet serisinin $\mathbb{Z}_p$'de en çok $N$ sıfırı vardır; burada $N$, en büyük katsayının bulunduğu son indistir (@thm:padl-strassmann). Demek ki $x^2 + 7 = 2^n$'nin yalnızca $n = 3, 4, 5, 7, 15$ olan çözümleri vardır (@thm:padl-nagell).
- $\mathbb{Q}$ üzerindeki bir koniğin ancak ve ancak her yerde bir noktası varsa bir rasyonel noktası vardır (@thm:padl-ternary). Aynısı bütün kuadratik formlar için doğrudur (@thm:padl-hasse-minkowski, ifade edildi), ama kübik eğriler için doğru değildir.
- $K$'nin bir asaldaki tamlamasının $\mathbb{Q}_p$ üzerindeki derecesi $ef$'dir (@thm:padl-local-degree). $p$'nin üstündeki asallar, bir minimal polinomun $\mathbb{Q}_p$ üzerindeki çarpanlarıdır (@thm:padl-factors).
- $K$'nin yerleri, asalları ve eşlenik olma farkıyla gömmeleridir ve çarpım formülü geçerlidir (@thm:padl-places).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\lvert x \rvert_\infty$ | $\mathbb{Q}$ üzerindeki alışılmış mutlak değer | @sec:padl-absolute-values |
| $\mathbb{Q}_p$ | $p$-adik sayılar cismi | @sec:padl-field |
| $\mathbb{Z}_p$ | $p$-adik tam sayılar halkası | @sec:padl-field |
| $\lvert x \rvert_{\mathfrak{p}}$ | $\mathfrak{p}$ asalının mutlak değeri; $\lvert p \rvert_{\mathfrak{p}} = p^{-ef}$ | @sec:padl-places |
| $K_{\mathfrak{p}}$ | $K$'nin $\mathfrak{p}$'deki tamlaması | @sec:padl-places |
| $\mathcal{O}_{\mathfrak{p}}$ | $K_{\mathfrak{p}}$'nin kapalı birim yuvarı | @sec:padl-places |
