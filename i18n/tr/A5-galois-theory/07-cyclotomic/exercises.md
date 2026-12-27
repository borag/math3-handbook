---
title: Alıştırmalar
source: content/A5-galois-theory/07-cyclotomic/exercises.md
source_hash: "dffd08d8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cycl-small-phi {level=1}
@prop:cycl-product önermesindeki çarpım formülünden $\Phi_6$, $\Phi_8$ ve $\Phi_{12}$ polinomlarını hesaplayın. Sonra bir $p$ asalı ve $k \geq 1$ için $\Phi_{p^k}(x) = \Phi_p(x^{p^{k-1}})$ olduğunu ve $m > 1$ tek sayısı için $\Phi_{2m}(x) = \Phi_m(-x)$ olduğunu gösterin. (İki tarafın köklerini karşılaştırın.)
:::

::: exercise exr:cycl-degree-15 {level=1}
$[\mathbb{Q}(\zeta_{15}) : \mathbb{Q}]$ değerini bulun ve $(\mathbb{Z}/15\mathbb{Z})^\times$ grubunu devirli grupların çarpımı olarak yazın. $\mathbb{Q}(\zeta_{15})$ cisminin kaç tane kuadratik alt cismi vardır? $\mathbb{Q}(\zeta_3)$ ve $\mathbb{Q}(\zeta_5)$ cisimlerini kullanarak bunların hangileri olduğunu belirtin.
:::

::: exercise exr:cycl-sqrt5 {level=1}
$\zeta = \zeta_5$ olsun. $(1 + 2\zeta + 2\zeta^4)^2 = 5$ olduğunu gösterin. Buradan $\mathbb{Q}(\sqrt 5)$ cisminin $\mathbb{Q}(\zeta_5)$ cisminin kuadratik alt cismi olduğunu çıkarın ve onu sabit bırakan $(\mathbb{Z}/5\mathbb{Z})^\times$ alt grubunu bulun.
:::

::: exercise exr:cycl-roots-fq {level=1}
$\mathbb{F}_q$ cisminin $n$. dereceden birim köklerinden tam olarak $\gcd(n, q - 1)$ tanesini içerdiğini gösterin. $\mathbb{F}_7$, $\mathbb{F}_{11}$ ve $\mathbb{F}_{25}$ cisimlerinde kaç tane 6. dereceden birim kök vardır?
:::

::: exercise exr:cycl-value-at-one {level=2}
$n \geq 2$ olsun. $n$ bir $p$ asalının kuvveti olduğunda $\Phi_n(1) = p$ olduğunu, aksi hâlde $\Phi_n(1) = 1$ olduğunu gösterin. (Çarpım formülünü $x - 1$ ile bölün ve $x = 1$ koyun.)
:::

::: exercise exr:cycl-subfields-13 {level=2}
$\mathbb{Q}(\zeta_{13})$ cisminin alt cisimlerinin kafesini derecelerle birlikte çizin. Her alt cisim için onu üreten bir Gauss periyodu belirtin. Kuadratik alt cismin $\mathbb{Q}(\sqrt{13})$ olduğunu gösterin.
:::

::: exercise exr:cycl-roots-in-field {level=2}
$\mathbb{Q}(\zeta_n)$ cismindeki birim köklerin, $n$ tek sayı olduğunda $2n$. dereceden birim kökler, $n$ çift olduğunda $n$. dereceden birim kökler olduğunu gösterin. ($\zeta_m \in \mathbb{Q}(\zeta_n)$ ise $\varphi(n)$ ile $\varphi(\operatorname{lcm}(m, n))$ değerlerini karşılaştırın.)
:::

::: exercise exr:cycl-cubic-7 {level=2}
$\mathbb{Q}(\cos(2\pi/7))$ cisminin $\mathbb{Q}(\zeta_7)$ cisminin tek üçüncü dereceden alt cismi olduğunu ve bu cismin $\mathbb{Q}$ üzerinde mertebesi 3 olan devirli bir grupla Galois olduğunu gösterin. $\lambda = 2\cos(2\pi/7)$ olsun. $x^3 + x^2 - 2x - 1$ polinomunun diğer iki kökünü $\lambda$ cinsinden polinomlar olarak yazın.
:::

::: exercise exr:cycl-phi8-mod-q {level=2}
@thm:cycl-mod-q teoremini kullanarak $x^4 + 1$ polinomunun $q \equiv 1 \pmod 8$ olan bir $q$ asalı modülünde dört doğrusal çarpana, tek sayı olan diğer her asal modülünde iki ikinci dereceden çarpana ayrıldığını gösterin. @exr:ffld-x4-plus-1 ile karşılaştırın.
:::

::: exercise exr:cycl-periods-17-compute {level=2 compute=true}
`examples/A5/cyclotomic` paketinin `Periods` ve `PeriodPolynomial` fonksiyonlarını kullanarak $p = 17$ için uzunluğu 8, 4 ve 2 olan Gauss periyotlarını ve sağladıkları polinomları hesaplayın. @prop:cycl-periods-17 önermesindeki dört ikinci dereceden polinomu sayısal olarak kontrol edin ve @ex:cycl-gauss-formula örneğindeki iç içe kökü hesaplayın. Aynısını $p = 257$ ve uzunluğu 128 ile 64 olan periyotlar için yapın.
:::

::: exercise exr:cycl-lean-phi12 {level=2 lean=true}
Lean'de $\Phi_{12}$ polinomunun derecesinin $\varphi(12) = 4$ olduğunu ispatlayın. `Polynomial.natDegree_cyclotomic` lemması dereceyi `Nat.totient 12` olarak verir ve `decide` ya da `rfl` bunu hesaplar.

```lean
example : (Polynomial.cyclotomic 12 ℚ).natDegree = 4 := by
  sorry
```
:::

::: lean exr:cycl-lean-phi12
:::

::: exercise exr:cycl-integer-galois {level=3}
@thm:cycl-integer-coeffs teoreminin ikinci bir ispatını verin. Önce @thm:cycl-irreducible teoremini kullanmadan, $\mathbb{Q}(\zeta_n)$ cisminin her otomorfizmasının ilkel $n$. dereceden kökleri permüte ettiğini gösterin. Buradan $\Phi_n$ polinomunun katsayılarının rasyonel olduğunu çıkarın. Sonra bu katsayıların tam sayı olduğunu göstermek için @prop:pring-irreducible-over-fraction-field önermesini kullanın.
:::

::: exercise exr:cycl-phi12-direct {level=3}
$\Phi_{12} = x^4 - x^2 + 1$ polinomunun $\mathbb{Q}$ üzerinde indirgenemez olduğunu @thm:cycl-irreducible teoremini kullanmadan ispatlayın: rasyonel kökü olmadığını ve $\mathbb{Z}[x]$ içinde iki monik ikinci dereceden polinomun çarpımı olarak yazılamayacağını gösterin. Sonra @thm:cycl-irreducible teoreminin ispatının 2. adımında $n = 12$ ve $p = 2$ alın ve argümanın bozulduğu iki yeri bulun.
:::

::: exercise exr:cycl-wantzel-tower {level=3}
@thm:cycl-gauss-wantzel teoreminin “eğer” kısmını @thm:ftgt-constructible-2group teoremini kullanmadan ispatlayın. $\varphi(n) = 2^k$ olsun. $(\mathbb{Z}/n\mathbb{Z})^\times$ grubunun, her biri bir öncekinde indeksi 2 olan alt gruplardan oluşan bir zincirini alın (@prop:jh-p-group-series). Bunların sabit cisimlerinin $\mathbb{Q}$ cisminden $\mathbb{Q}(\zeta_n)$ cismine ikinci dereceden adımlardan oluşan bir kule oluşturduğunu gösterin ve @thm:rcc-tower teoremini uygulayın.
:::

::: exercise exr:cycl-fermat-factors {level=3}
$F_m = 2^{2^m} + 1$ olsun. $F_m = \Phi_{2^{m+1}}(2)$ olduğunu gösterin. @prop:cycl-primes-1-mod-n önermesinden $F_m$ sayısının her asal çarpanının $\equiv 1 \pmod{2^{m+1}}$ olduğunu çıkarın. Bunu $F_5$ sayısının Euler çarpanı olan $641$ için kontrol edin ve her $k$ için $\equiv 1 \pmod{2^k}$ olan sonsuz çoklukta asal bulunduğunu çıkarın.
:::

::: exercise exr:cycl-real-subfield {level=3}
$n \geq 3$ olsun. $\mathbb{Q}(\zeta_n) \cap \mathbb{R} = \mathbb{Q}(\cos(2\pi/n))$ olduğunu, bu cismin $\mathbb{Q}$ üzerinde derecesinin $\varphi(n)/2$ olduğunu ve Galois grubunun $(\mathbb{Z}/n\mathbb{Z})^\times/\{\pm 1\}$ olduğunu gösterin. $\cos(2\pi/n)$ sayısının derecesinin 3 olduğu bütün $n$ değerlerini bulun.
:::

::: exercise exr:cycl-gauss-17 {level=4 source=gauss1801}
Gauss'un Disquisitiones Arithmeticae [@gauss1801] kitabının çemberi bölmeyi ve 17 kenarlı çokgeni ele aldığı VII. kısmını okuyun. Gauss periyotları $(f, \lambda)$ gösterimiyle yazar: $\zeta^\lambda$ terimini içeren $f$ terimli periyot. Onun adımlarını @prop:cycl-periods-17 önermesine çevirin. Sonra onun yöntemini $p = 257$ için uzunluğu 64 olan periyotlara kadar uygulayın. Uzunluğu 128 olan iki periyodun sağladığı ikinci dereceden denklemi bulun. Sonra uzunluğu 64 olan dört periyot için bunların üzerindeki ikinci dereceden denklemleri bulun.
:::

::: exercise exr:cycl-kummer {level=4 source=kummer1847}
Kummer [@kummer1847], siklotomik tam sayıların $\mathbb{Z}[\zeta_p]$ halkasını inceledi. $\prod_{a=1}^{p-1}(1 - \zeta_p^a) = p$ olduğunu ve $p \nmid a$ için $(1 - \zeta_p^a)/(1 - \zeta_p)$ elemanının $\mathbb{Z}[\zeta_p]$ halkasının bir tersinir elemanı olduğunu gösterin. Buradan, $u$ bir tersinir eleman olmak üzere $p = u(1 - \zeta_p)^{p-1}$ olduğunu çıkarın. Sonra Kummer'in ideal sayılar hakkındaki anlatımını okuyun ve $\mathbb{Z}[\zeta_{23}]$ halkasında tek türlü çarpanlamanın nerede bozulduğunu açıklayın.
:::
