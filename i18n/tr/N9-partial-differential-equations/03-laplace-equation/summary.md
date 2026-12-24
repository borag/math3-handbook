---
title: "Özet"
source: content/N9-partial-differential-equations/03-laplace-equation/summary.md
source_hash: "e6735815"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $C^2$ sınıfından bir fonksiyon, ancak ve ancak her noktadaki değeri, o nokta çevresindeki, kapalı yuvarı küme içinde kalan her küre üzerindeki ortalamasıysa harmoniktir (@thm:plp-mean-value). Bu özelliği taşıyan sürekli bir fonksiyon harmoniktir ve her mertebeden türevi vardır (@thm:plp-converse).
- Radyal harmonik fonksiyonlar $n = 2$ için $A \log r + B$, $n \ge 3$ için $A r^{2-n} + B$'dir (@prop:plp-radial). Katı hareketler ve ölçekleme, harmonik fonksiyonların harmonikliğini korur (@prop:plp-rotation).
- Bağlantılı bir açık küme üzerinde, içeride maksimumu olan bir harmonik fonksiyon sabittir. Her sınırlı açık küme için kapanış üzerindeki maksimum sınırdadır (@thm:plp-strong-maximum).
- Sınırlı bir küme üzerinde Dirichlet probleminin en çok bir çözümü vardır ve sınır değerlerindeki bir hata büyümez (@cor:plp-uniqueness). $-\Delta u = f$'nin çözümlerini ikinci dereceden fonksiyonlar sınırlar (@prop:plp-bound).
- $u$ harmonik olsun ve bir sınır noktasında, içinde $u$'nun o noktadakinden küçük olduğu bir iç yuvar bulunsun. O zaman oradaki dışa doğru türev, varsa, pozitiftir (@thm:plp-hopf). Demek ki bağlantılı bir küme üzerinde Neumann probleminin çözümü bir sabit farkıyla biriciktir (@cor:plp-neumann).
- Bir $u$ harmonik fonksiyonunun $x$'teki $k$ mertebeli türevleri en çok $(nk/r)^k \max |u|$'dur (@prop:plp-gradient). Demek ki harmonik fonksiyonlar analitiktir (@prop:plp-analytic), $\mathbb{R}^n$ üzerinde sınırlı olanlar sabittir (@cor:plp-liouville) ve düzgün limitler harmoniktir (@prop:plp-limits).
- Harmonik $u \ge 0$ için, bağlantılı bir kümenin kompakt bir alt kümesi üzerindeki maksimum, en çok bir sabit çarpı minimumdur (@thm:plp-harnack). Artan bir dizi ya her yerde yakınsar ya da hiçbir yerde yakınsamaz (@cor:plp-harnack-principle).
- Bütün test fonksiyonları için $\int u \, \Delta\varphi \, dx = 0$ olan yerel integrallenebilir bir fonksiyon, sıfır ölçülü bir küme üzerinde değiştirildikten sonra harmoniktir (@thm:plp-weyl).
- Alt harmonik fonksiyonlar ortalamalarının altında kalır (@def:plp-subharmonic). İki alt harmonik fonksiyonun maksimumu ve bir yuvar üzerindeki yükseltme yine alt harmoniktir (@prop:plp-subharmonic-rules, @prop:plp-lift).
- Beş noktalı denklemlerin ayrık bir maksimum ilkesi vardır ve $|u_{xxxx}| \le M$ ve $|u_{yyyy}| \le M$ ise hataları en çok $M h^2/48$'dir (@prop:plp-five-point). Gevşetme $0 < \omega < 2$ için yakınsar (@prop:plp-relax).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $M_u(x, r)$ | $u$'nun, merkezi $x$ ve yarıçapı $r$ olan küre üzerindeki ortalaması | @sec:plp-mean-values |
| $\omega_n$ | birim yuvarın hacmi; birim kürenin alanı bu sayının $n$ katıdır | @sec:plp-mean-values |
| $dS$ | bir sınırın yüzey ölçüsü | @sec:plp-mean-values |
| $\partial_\nu u$ | dışa doğru birim normal yönündeki türev | @sec:plp-hopf |
| $C_c^\infty(U)$ | $U$'nun kompakt bir alt kümesinin dışında sıfır olan pürüzsüz fonksiyonlar | @sec:plp-weyl |
| $r_x$ | öyle bir yarıçap ki, ona kadar olan yarıçaplarda $v(x)$ en çok $v$'nin ortalamasıdır | @sec:plp-subharmonic |
| $V$ | $v$'nin bir yuvar üzerindeki harmonik yükseltmesi | @sec:plp-subharmonic |
| $\Delta_h$ | adımı $h$ olan bir ızgara üzerindeki beş noktalı Laplace operatörü | @sec:plp-discrete |
| $\omega$ | gevşetme çarpanı | @sec:plp-discrete |
