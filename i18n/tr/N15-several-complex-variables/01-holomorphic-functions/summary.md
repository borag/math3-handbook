---
title: "Özet"
source: content/N15-several-complex-variables/01-holomorphic-functions/summary.md
source_hash: "5ffb7101"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Holomorf bir fonksiyonun her noktada $\mathbb{C}$ üzerinde bir türevi vardır. Aynı fonksiyonlar, her değişkene göre holomorf olan sürekli fonksiyonlardır, kuvvet serilerinin toplamlarıdır ve $\bar\partial f = 0$ olan $C^1$ fonksiyonlarıdır (@thm:hsev-equivalent).
- Simit üzerindeki değerler polidiskin içindeki değerleri verir (@thm:hsev-cauchy).
- Her değişkene göre holomorf olan yerel sınırlı bir fonksiyon holomorftur (@prop:hsev-osgood).
- Taylor serisi, açık kümenin içine sığan her polidiskte yakınsar (@thm:hsev-taylor); Cauchy kestirimleri (@prop:hsev-estimates) ve ortalama değerler (@prop:hsev-mean) geçerlidir.
- Özdeşlik, maksimum, limitler ve normal aileler üzerine teoremler doğru kalır (@thm:hsev-identity, @thm:hsev-maximum, @thm:hsev-weierstrass, @thm:hsev-montel). $n \ge 2$ için sıfırlar hiçbir zaman yalıtılmış değildir.
- Holomorf bir dönüşümün gerçek determinantı $\lvert \det F' \rvert^2$'dir (@prop:hsev-jacobian). $\det F' \ne 0$ olan yerde dönüşümün, noktanın yakınında holomorf bir tersi vardır (@thm:hsev-inverse).
- Formlar üzerinde $d = \partial + \bar\partial$'dir ve $\bar\partial$, holomorf geri çekmelerle değişmelidir (@prop:hsev-dbar).
- Sınırlı bir bölgenin kendi içine, $F(a) = a$ ve $F'(a) = I$ olan holomorf bir dönüşümü birim dönüşümdür (@thm:hsev-cartan).
- $n \ge 2$ için yuvar ve polidisk biholomorf değildir (@thm:hsev-poincare).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\langle z, w \rangle$ | $\sum_j z_j \bar w_j$ iç çarpımı | @sec:hsev-space |
| $B_n$ | $\mathbb{C}^n$'nin birim yuvarı | @sec:hsev-space |
| $P(a, r)$ | merkezi $a$ ve yarıçapları $r$ olan polidisk | @sec:hsev-space |
| $\mathbb{T}(a, r)$ | bu polidiskin ayrıcalıklı sınırı, bir simit | @sec:hsev-space |
| $\Delta$, $\Delta^n$ | birim disk ve birim polidisk | @sec:hsev-space |
| $\partial_j$, $\bar\partial_j$ | $z_j$'ye göre Wirtinger türevleri | @sec:hsev-space |
| $\mathcal{O}(\Omega)$ | $\Omega$ üzerindeki holomorf fonksiyonlar | @sec:hsev-cauchy |
| $K_\delta$ | $\lvert \cdot \rvert_\infty$ normunda $K$'ye uzaklığı en çok $\delta$ olan noktalar | @sec:hsev-series |
| $F'$, $J_F$ | $F$'nin karmaşık matrisi ve gerçek determinantı | @sec:hsev-maps |
| $\partial$, $\bar\partial$ | $d$'nin formlar üzerindeki iki kısmı | @sec:hsev-forms |
| $\varphi_a$ | yuvarın, $a$ ile 0'ın yerini değiştiren otomorfizması | @sec:hsev-ball |
