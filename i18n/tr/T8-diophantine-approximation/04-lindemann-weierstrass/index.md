---
title: Lindemann-Weierstrass teoremi
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/index.md
source_hash: "89c38546"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cebirsel üslü ve cebirsel katsayılı sonlu sayıda üstel ifadenin toplamı sıfır olabilir mi? Euler formülü $e^{i\pi} + 1 = 0$ verir, ama $i\pi$ üssü cebirsel değildir. @fig:dlwt-conjugates içinde üsler cebirseldir. Bu bölümün ispatı, bunların bütün eşlenikleriyle aynı anda çalışır.

::: figure fig:dlwt-conjugates {fig=t8-dlwt-conjugates width=0.75}
Bir $\beta_1 + \beta_2e^{\sqrt[3]{2}} + \beta_3e^{1+i}$ toplamının $0$, $\sqrt[3]{2}$ ve $1 + i$ üsleri içi dolu noktalardır. İçi boş noktalar bunların $\mathbb{Q}$ üzerindeki diğer eşlenikleridir; burada $\omega = e^{2\pi i/3}$.
:::

Bölüm 3, $e$ ve $\pi$ sayılarının aşkın olduğunu ispatladı. Bu bölüm, her iki sonucu da içeren ve $\exp$, $\sin$, $\cos$, $\tan$ ve $\log$ fonksiyonlarının cebirsel noktalardaki değerlerinden hangilerinin aşkın olduğunu tek adımda belirleyen bir teoremi ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Lindemann-Weierstrass teoreminin iki biçimi arasında geçiş yapmak;
- üstel ifadeler arasındaki bir bağıntıyı, tam eşlenik kümeleri içeren tam sayı katsayılı bir bağıntıya dönüştürmek;
- teoremi Hermite integraliyle ispatlamak ve ispatı küçük bir örnek için izlemek;
- $\exp$, $\sin$ ve $\log$ ile kurulan birçok sayının aşkın olduğuna karar vermek;
- $E$-fonksiyonunun ne olduğunu ve Siegel ile Shidlovskii'nin teoreminin ne eklediğini söylemek;
- Schanuel sanısının sonuçlarını türetmek ve bunlardan hangilerinin bilindiğini söylemek.

## Ön koşullar

Bölüm 3'ten Hermite özdeşliğine (@lem:dliu-hermite-identity) ve @sec:dliu-hermite kısmındaki dört adıma ihtiyacınız var. A5'ten Galois gruplarına (@def:ftgt-galois-group), bir yörünge üzerinden çarpım olarak minimal polinoma (@prop:ftgt-orbit-minpoly) ve [[algebraically-independent|cebirsel bağımsızlığa]] (@def:aclo-independent) ihtiyacınız var. T2'den bir [[number-field|sayı cisminin]] cebirsel tam sayılarına (@def:nfld-ring-of-integers) ihtiyacınız var. Doğru parçaları boyunca integraller N5'ten gelir. [[algebraic-number|Cebirsel sayılar]], cebirsel kapalı olan $\overline{\mathbb{Q}} \subset \mathbb{C}$ cismini oluşturur (@prop:aclo-qbar-closed).
