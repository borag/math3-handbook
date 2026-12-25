---
title: "Alıştırmalar"
source: content/A10-homological-algebra/08-spectral-sequences/exercises.md
source_hash: "ba027361"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:spsq-target {level=1}
1. $(2, 5)$ konumundan çıkan $d_3$ nerede biter?
2. Hangi diferansiyel $(0, 4)$'ten $(4, 1)$'e gider?
3. Homolojide, $(5, 3)$ konumundan çıkan $d^3$ nerede biter?
:::

::: exercise exr:spsq-one-row {level=1}
$E_2^{p,q} \Rightarrow H^{p+q}$ olsun ve her $q \neq b$ için $E_2^{p,q} = 0$ olsun. Her $n$ için $H^n \cong E_2^{n-b,b}$ olduğunu gösterin.
:::

::: exercise exr:spsq-last-page {level=1}
$E$, $a = 2$'de başlayan bir birinci bölge spektral dizisi olsun. $(3, 0)$'a varabilen son diferansiyel hangi sayfadadır ve nerede başlar? Hangi sayfadan itibaren $(3, 0)$'daki nesne $E_\infty^{3,0}$'a eşittir?
:::

::: exercise exr:spsq-checkerboard {level=1}
$E_2^{p,q} \Rightarrow H^{p+q}$, $p$ ya da $q$ tek sayı olduğunda $E_2^{p,q} = 0$ olan bir birinci bölge spektral dizisi olsun. $2$. sayfada çöktüğünü gösterin. Vektör uzayları için $\dim H^n$'yi $2$. sayfayla ifade edin.
:::

::: exercise exr:spsq-edge {level=2}
@prop:spsq-edge önermesini ispatlayın.
:::

::: exercise exr:spsq-two-columns {level=2}
@prop:spsq-two-columns önermesini ispatlayın. İki sütun $0$ ve $2$ olduğunda dizi neden bu biçimde değildir?
:::

::: exercise exr:spsq-euler {level=2}
1. @eq:spsq-euler eşitliğini ispatlayın.
2. $A^p$ ve $B^q$, hepsi sonlu boyutlu ve hemen hemen bütün indisler için $0$ olan vektör uzayları olsun ve $E_2^{p,q} = A^p \otimes B^q$ olsun. Limitin Euler karakteristiğinin $A$ ile $B$'ninkilerin çarpımı olduğunu gösterin.
:::

::: exercise exr:spsq-homology-five {level=2}
$E^2_{p,q} \Rightarrow H_{p+q}$, homolojide bir birinci bölge spektral dizisi olsun. Burada $H_n$'nin, $E^\infty_{p,q} \cong F_pH_{p+q}/F_{p-1}H_{p+q}$ olan artan bir $0 = F_{-1}H_n \subseteq F_0H_n \subseteq \cdots \subseteq F_nH_n = H_n$ filtrasyonu vardır.
$$ H_2 \to E^2_{2,0} \xrightarrow{\ d^2\ } E^2_{0,1} \to H_1 \to E^2_{1,0} \to 0 $$
dizisinin tam olduğunu gösterin.
:::

::: exercise exr:spsq-injective-couple {level=2}
1. Bir tam çiftte $i$ birebir olsun. Bütün $d_r$'lerin $0$ olduğunu ve her $r$ için $E_r = E \cong D/iD$ olduğunu gösterin.
2. $i$, $t^2$ ile çarpma olmak üzere $D = K[t]$ için bütün sayfaları bulun.
3. $i$ örten olduğunda ne geçerlidir?
:::

::: exercise exr:spsq-order {level=2}
$E_2^{p,q} \Rightarrow H^{p+q}$, sonlu değişmeli grupların bir birinci bölge spektral dizisi olsun.

1. $\lvert H^n \rvert$'nin, $p + q = n$ olan $E_2^{p,q}$'ların mertebelerinin çarpımını böldüğünü gösterin.
2. $E_2^{0,1} = \mathbb{Z}/4$, $E_2^{1,0} = \mathbb{Z}/3$, $E_2^{2,0} = \mathbb{Z}/2$ olsun ve öteki bütün konumlar $0$ olsun. Olanaklı bütün $H^1$ ve $H^2$'leri bulun.
:::

::: exercise exr:spsq-one-step {level=3}
@prop:spsq-explicit önermesini $r$ üzerinden tümevarımla ispatlayın. $j_r(i^{r-1}x) = [jx]$ ve $k_r[e] = ke$ olduğunu da gösterin.
:::

::: exercise exr:spsq-limit-iso {level=3}
$E$ ve $E'$ yakınsak olmak üzere $f\colon E \to E'$ ve $h\colon H \to H'$ uyumlu olsun.

1. Bir cisim üzerinde, bütün $h^n$'lerin izomorfizma olduğu, ama hiçbir $f_r$'nin izomorfizma olmadığı bir örnek verin. (İpucu: $E = 0$ alın.)
2. $h$'nin bir izomorfizma olduğu, $f_\infty$'un ise olmadığı bir örnek verin.
3. Bütün $h^n$'lerin izomorfizma olduğunu ve $f_\infty$'un bütün konumlarda epi olduğunu varsayın. $f_\infty$'un bir izomorfizma olduğunu gösterin.
:::

::: exercise exr:spsq-seven-term {level=3}
$E_2^{p,q} \Rightarrow H^{p+q}$ birinci bölgede olsun ve $N$, $H^2 \to E_2^{0,2}$ kenar morfizmasının çekirdeği olsun.
$$ 0 \to E_2^{1,0} \to H^1 \to E_2^{0,1} \xrightarrow{d_2} E_2^{2,0} \to N \to E_2^{1,1} \xrightarrow{d_2} E_2^{3,0} $$
dizisinin tam olduğunu gösterin.
:::

::: exercise exr:spsq-bockstein-torsion {level=3}
@ex:spsq-bockstein örneğinin çiftinde bütün $H^n(C)$'ler sonlu üretilmiş olsun. $s \geq 1$ için $c_s^n$, $H^n(C)$'nin, mertebesi bir asal sayının kuvveti ya da sonsuz olan devirli gruplara ayrışımındaki $\mathbb{Z}/\ell^s$ toplam terimlerinin sayısı olsun.

1. $n$ derecesinde $E_r$'nin $\mathbb{F}_\ell$ üzerindeki boyutunun $\operatorname{rank} H^n(C) + \sum_{s \geq r} (c_s^n + c_s^{n+1})$ olduğunu gösterin. (İpucu: @eq:spsq-explicit formülünü önce $\operatorname{im} j$, sonra $\operatorname{im} k$ üzerinde kullanın.)
2. $n$ derecesinden $n + 1$ derecesine giden $d_r$'nin rankını bulun.
3. Bütün sayfalar birlikte $H(C)$ hakkında hangi bilgiyi içerir?
:::

::: exercise exr:spsq-realize {level=4 source=weibel1994}
Proje. Birinci bölgedeki hangi $e_2(p, q)$ ve $e_\infty(p, q)$ boyut aileleri için, $2$ ve $\infty$ sayfaları bunlar olan, sonlu boyutlu vektör uzaylarının yakınsak bir spektral dizisi vardır?

1. Bunun ancak ve ancak $e_2 - e_\infty$ çiftlerin bir toplamı ise geçerli olduğunu gösterin. Bir çiftin değeri, bir $(p, q)$ konumunda ve bir $r \geq 2$ için $(p + r, q - r + 1)$'de $1$, başka yerlerde $0$'dır.
2. $e_\infty = 0$ olan, $e_2$'nin Euler karakteristiği $0$ olduğu hâlde böyle bir spektral dizinin bulunmadığı bir örnek verin.
3. Şimdi sonlu üretilmiş değişmeli gruplar alın. Yalnızca $E_2^{0,1}$ ve $E_2^{2,0}$ sıfırdan farklı olsun. Hangi $(H^1, H^2)$ ikilileri ortaya çıkar? Sonra $E_2^{1,0}$'ı ekleyin.
:::

::: exercise exr:spsq-conditional {level=4 source=boardman1999}
$C = F^0C \supseteq F^1C \supseteq \cdots$, sonsuz sayıda adımı olan filtrelenmiş bir kompleks olsun. Boardman, her $n$ için $\lim_p H^n(F^pC) = 0$ ve $R^1\lim_p H^n(F^pC) = 0$ ise kompleksin spektral dizisinin $H(C)$'ye *koşullu yakınsadığını* söyler.

1. $C$, bir $\ell$ asal sayısı için $F^p = \ell^p\mathbb{Z}$ ile, $0$ derecesinde $\mathbb{Z}$ olsun. Bütün sayfaları bulun. Birinci koşulun sağlandığını, ikincinin sağlanmadığını gösterin.
2. $F^p = \ell^p\mathbb{Z}_\ell$ ile $C' = \mathbb{Z}_\ell$ olsun. İki koşulun da sağlandığını ve $C \to C'$'nün $1$. sayfada bir izomorfizma olduğunu, ama kohomoloji üzerinde olmadığını gösterin. @thm:spsq-mapping teoreminin hangi varsayımı bozulur?
3. Proje. Boardman'ın makalesinin Kısım 5-7'sini okuyun. $H(C)$'nin filtrasyonunun katmanları limit sayfası olsun ve sonsuzda bir kayıp bulunmasın diye koşullu yakınsamaya sayfalar üzerine hangi koşul eklenmelidir? Bütün $E_1^{p,q}$ grupları sonlu olduğunda bunun sağlandığını kontrol edin.
:::

::: exercise exr:spsq-compute-random {level=2 compute=true}
$\mathbb{F}_2$ üzerinde, $6$ katmanda ve $0$, $1$ ve $2$ derecelerinde $60$ taban elemanı olan rastgele bir filtrelenmiş kompleks yapan bir program yazın. Her sayfanın toplam boyutunu @alg:spsq-pages ile bulun. Son sayfanın boyutunun, ranklardan hesapladığınız kohomolojinin boyutu olduğunu kontrol edin.
:::

::: exercise exr:spsq-lean-row {level=2 lean=true}
Bir spektral dizinin ikinci sayfası $q = 0$ satırının dışında $0$ olsun. Diferansiyelinin $0$ olduğunu ispatlayın.

```lean
import Mathlib

open CategoryTheory Limits

example {C : Type*} [Category C] [Abelian C]
    (E : E₂CohomologicalSpectralSequence C)
    (h : ∀ pq : ℤ × ℤ, pq.2 ≠ 0 → IsZero ((E.page 2).X pq))
    (pq pq' : ℤ × ℤ) : (E.page 2).d pq pq' = 0 := by
  sorry
```
:::

::: lean exr:spsq-lean-row
:::
