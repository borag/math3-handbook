---
title: "Alıştırmalar"
source: content/G6-riemann-surfaces/10-fuchsian-groups/exercises.md
source_hash: "96d794c2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fuch-types-examples {level=1}
$z \mapsto 2z$, $z \mapsto z + 1$, $z \mapsto - \frac{1}{z}$ ve $z \mapsto \frac{z}{3z + 1}$ dönüşümlerinin tipini ve $H \cup \mathbb{R} \cup \{ \infty \}$'daki sabit noktalarını bulun.
:::

::: exercise exr:fuch-area-examples {level=1}
Açıları $\frac{\pi}{2}$, $\frac{\pi}{3}$, $\frac{\pi}{7}$ olan üçgenin, altı dik açısı olan bir altıgenin ve bütün köşeleri sonsuzda olan bir dörtgenin alanlarını bulun.
:::

::: exercise exr:fuch-gamma-zero-two {level=1}
$\Gamma_0(2)$'nin $\operatorname{PSL}(2, \mathbb{Z})$'deki indeksini, yan kümelerinin temsilcilerini, $\nu_2, \nu_3, \nu_\infty$ sayılarını ve $X_0(2)$'nin cinsini bulun.
:::

::: exercise exr:fuch-signature-examples {level=1}
1. $y^2 = x^5 - 1$ yüzeyinin, $\zeta = e^{2 \pi i/5}$ olmak üzere, mertebesi $10$ olan $(x, y) \mapsto (\zeta x, - y)$ otomorfizması vardır. Bu yalnızca sonsuzdaki noktayı sabit bırakır. Bölüm uzayının imzasının $(0; 2, 5, 10)$ olduğunu gösterin ve alanları karşılaştırın.
2. Derecesi $d \geq 4$ olan Fermat eğrisinin, imzası $(0; 2, 3, 2d)$ olan, $6d^2$ otomorfizmalı bir grubu vardır. Alanları kontrol edin.
:::

::: exercise exr:fuch-abelian {level=2}
Her değişmeli Fuchs grubunun devirli olduğunu gösterin. Buradan, simidin hiperbolik olmadığı sonucunu yeniden çıkarın.
:::

::: exercise exr:fuch-reduce-hand {level=2}
1. $z = 0.3 + 0.1i$'yi $S$ ve $T$ ile $F$'ye indirgeyin ve $Mz = i$ olan bir $M$ matrisi bulun.
2. $\operatorname{PSL}(2, \mathbb{Z})$'nin, $z$'yi sabit bırakan $2$ mertebeli elemanını bulun.
:::

::: exercise exr:fuch-regular-polygon {level=2}
1. $\mathbb{D}$'de açısı $\alpha$ olan $n$ kenarlı düzgün bir çokgenin ancak ve ancak $0 < \alpha < \frac{(n - 2) \pi}{n}$ ise var olduğunu gösterin.
2. $n = 4g$ ve $\alpha = \frac{2 \pi}{n}$ için, @ex:fuch-octagon örneğindeki gibi, çemberlerin merkezlerini ve alanı bulun.
:::

::: exercise exr:fuch-prime-level {level=2}
$p \geq 5$ asal, $r \in \{ 1, 5, 7, 11 \}$ olmak üzere $p = 12k + r$ olsun. $X_0(p)$'nin cinsini ve bu cinsin $0$ olduğu bütün $p$ asallarını bulun. Cinsi $p = 11$ için hesaplayın.
:::

::: exercise exr:fuch-level-two {level=2}
$X(2)$'nin cinsinin $0$ olduğunu ve üç sivri ucu bulunduğunu, $\Gamma(2)$'nin de eliptik elemanı olmadığını gösterin. Buradan, Picard teoreminin ispatındaki gibi, $H$'nin $\mathbb{C} \setminus \{ 0, 1 \}$'in evrensel örtü uzayı olduğu sonucunu çıkarın.
:::

::: exercise exr:fuch-compact-quotient {level=2}
$H/\Gamma$ kompakt olsun.

1. $\Gamma$'nın parabolik elemanı olmadığını gösterin.
2. $\Gamma$'nın eliptik elemanı olmasın. $d(z, gz) \geq \delta$ eşitsizliğini bütün $z \in H$ ve $\Gamma$'daki $g \neq 1$ için sağlayan bir $\delta > 0$ bulunduğunu gösterin.
:::

::: exercise exr:fuch-prove-dirichlet {level=3}
@thm:fuch-dirichlet teoreminin, sabitleyeninin mertebesi $m > 1$ olan bir $p$ merkezi için şu biçimini ispatlayın. $D_p$ kümesi kapalı ve dışbükeydir, görüntüleri $H$'yi örter ve $D_p$'nin bir iç noktası ancak ve ancak $g \in \Gamma_p$ ise $gD_p$'dedir. $D_p$'den bir temel bölgeyi nasıl elde edersiniz?
:::

::: exercise exr:fuch-finite-index {level=3}
$H/\Gamma$ kompakt ve imzası $(h; m_1, \dots, m_r)$ olsun. $\Gamma'$, $\Gamma$'nın, indeksi $n$ olan ve eliptik elemanı olmayan bir alt grubu olsun.

1. $H/\Gamma'$'nın cinsini alanlardan bulun.
2. Her $m_i$'nin $n$'yi böldüğünü gösterin. Cinsi $H/\Gamma' \to H/\Gamma$ dönüşümünden yeniden bulun. Normal bir $\Gamma'$ alt grubu için bu, Bölüm 2'nin hangi formülüdür?
:::

::: exercise exr:fuch-prime-principal {level=3}
$p \geq 5$ asal olsun. $\Gamma(p)$'nin eliptik elemanı olmadığını ve $X(p)$'nin cinsinin $1 + \frac{(p^2 - 1)(p - 6)}{24}$ olduğunu gösterin. Bunu $p = 5, 7, 11$ için hesaplayın.
:::

::: exercise exr:fuch-second-area {level=3}
1. $\frac{\pi}{21}$ ve $\frac{\pi}{12}$'nin, bölüm uzayı kompakt olan Fuchs gruplarının en küçük iki alanı olduğunu gösterin. Bunlar hangi imzalarda ortaya çıkar?
2. Cinsi $g \geq 2$ olan kompakt bir yüzeyin $48(g - 1)$'den çok otomorfizması vardır. $84(g - 1)$ otomorfizması olduğunu gösterin.
:::

::: exercise exr:fuch-klein-modular {level=4 source=elkies1999}
$X(7)$'nin Klein kuartiği olduğunu gösterin. $G = \operatorname{PSL}(2, \mathbb{F}_7)$'nin basit olduğunu kullanabilirsiniz. Bölüm 8'e de ihtiyacınız var.

1. $G$'nin $X(7)$ üzerinde etki ettiğini ve $X(7)$'nin hipereliptik olmadığını gösterin. Demek ki @prop:acrv-genus-three gereğince $X(7)$ pürüzsüz bir $F = 0$ düzlem kuartiğidir ve $G$, üç koordinatın doğrusal dönüşümleriyle etki eder.
2. $A$ ve $B$, $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 3 & 0 \\ 0 & 5 \end{pmatrix}$ elemanlarının dönüşümleri olsun. $BAB^{-1} = A^2$ olduğunu gösterin. $B \colon x \mapsto y \mapsto z \mapsto x$ olan ve $A$'yı köşegen yapan $x, y, z$ koordinatlarını bulun.
3. Olanaklı bütün $F$'leri bulun.
:::

::: exercise exr:fuch-pants {level=4 source=teichmuller1940}
@fig:fuch-pants içindeki yüzeyleri kuruyoruz.

1. $a, b, c > 0$ olsun. Bir jeodezik üzerinde, uzunluğu $t$ olan bir parça alın. Uçlarındaki dikmeler üzerinde aynı tarafa doğru $a$ ve $b$ uzaklıkları kadar gidin ve orada bunlara $L$ ve $M$ dikmelerini çizin. Bütün büyük $t$'ler için $L$ ve $M$ jeodeziklerinin ortak bir dikmesi olduğunu ve bunun uzunluğunun bir $t$ için $c$ olduğunu gösterin. Demek ki altı dik açısı olan ve birer atlayarak alınan üç kenarı $a, b, c$ olan bir altıgen vardır.
2. Böyle iki altıgeni bir pantolona, iki pantolonu da cinsi $2$ olan bir yüzeye yapıştırın. Bu neden hiperbolik metriği olan bir Riemann yüzeyidir?
3. Cinsi $2$ olan, ikişer ikişer biholomorf olmayan, sayılamaz sayıda yüzey olduğunu gösterin.
:::

::: exercise exr:fuch-compute {level=2 compute=true}
`fuchsian` paketinin `Genus` fonksiyonunu kullanın.

1. $X_0(N)$'nin cinsinin $0$, $1$, $2$, $3$, $4$ ve $5$ olduğu $N \leq 50$ sayılarını listeleyin.
2. $\mu$, $\nu_2$, $\nu_3$ ve $\nu_\infty$'u $N$'nin asal çarpanlarından hesaplayan bir fonksiyon yazın; $\mu = N \prod (1 + \frac{1}{p})$'yi, $x^2 + 1 = 0$'ın ve $x^2 - x + 1 = 0$'ın $\mathbb{Z}/N$'deki çözümlerinin sayısını ve $\nu_\infty = \sum_{d \mid N} \varphi(\gcd(d, N/d))$'yi kullanın. Onu `Genus` ile karşılaştırın.
:::

::: exercise exr:fuch-lean {level=2 lean=true}
$H$'nin her noktasının modüler bölgede bir görüntüsü olduğunu ve bu bölgenin bütün noktalarının sanal kısmının en az $\frac{\sqrt{3}}{2}$ olduğunu Lean'de ispatlayın. Birinci ifade Mathlib'dedir.

```lean
import Mathlib.NumberTheory.Modular

open scoped MatrixGroups
open UpperHalfPlane

example (z : ℍ) : ∃ g : SL(2, ℤ), g • z ∈ ModularGroup.fd := by
  sorry

example (z : ℍ) (hz : z ∈ ModularGroup.fd) : 3 / 4 ≤ z.im ^ 2 := by
  sorry
```
:::
