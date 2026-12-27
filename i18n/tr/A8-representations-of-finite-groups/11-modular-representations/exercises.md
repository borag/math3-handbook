---
title: "Alıştırmalar"
source: content/A8-representations-of-finite-groups/11-modular-representations/exercises.md
source_hash: "ef807b55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:modr-s3-simples {level=1}
Aşikâr modülün ve $V_0$'ın yegâne basit $\mathbb{F}_2[S_3]$-modülleri olduğunu gösterin. @sec:modr-indecomposable kısmındaki $\dim J = 1$ eşitliğini kullanın.
:::

::: exercise exr:modr-a4-regular {level=1}
$A_4$'ün $2$-düzenli elemanlarının $3$ sınıfı ve $3$-düzenli elemanlarının $2$ sınıfı olduğunu gösterin. Kaç basit $\overline{\mathbb{F}}_3[A_4]$-modülü vardır?
:::

::: exercise exr:modr-c3-radical {level=1}
$G = \langle g \rangle \cong C_3$ olsun. $J(\mathbb{F}_3[G])$'nin tabanının $g - 1$, $(g - 1)^2$ olduğunu gösterin.
:::

::: exercise exr:modr-c7 {level=1}
$F$, @sec:modr-brauer kısmındaki gibi olmak üzere, üç basit $\mathbb{F}_2[C_7]$-modülünün Brauer karakterlerinin $g$'deki değerlerini bulun.
:::

::: exercise exr:modr-cyclic-snf {level=2}
@prop:modr-cyclic-p önermesinin 2. maddesini Jordan biçimini kullanmadan ispatlayın. $k[x]$ üzerindeki modül için @thm:snf-elementary teoremini kullanın.
:::

::: exercise exr:modr-p-group-count {level=2}
@prop:modr-p-group önermesinin 1. maddesini sayarak ispatlayın. $G$, sonlu bir $V \ne 0$ $\mathbb{F}_p$-uzayı üzerinde etki eden bir $p$-grubu olsun. Sabit vektörlerin sayısının $p$ ile bölündüğünü gösterin. Sonra karakteristiği $p$ olan herhangi bir $k$'yi ele alın.
:::

::: exercise exr:modr-s3-reduction {level=2}
$\rho$, $S_3$'ün, $\mathbb{Z}^3$'te koordinatlarının toplamı $0$ olan vektörlerin $L$ kafesi üzerindeki temsili olsun. $L/3L$'nin $\mathbb{F}_3$ üzerinde bir bileşim serisini bulun ve böylece $D_{S_3, 3}$'ün $\chi_2$ satırını kontrol edin. Aynısını $\mathbb{F}_2$ üzerinde $L/2L$ için yapın.
:::

::: exercise exr:modr-coprime-brauer {level=2}
$p \nmid |G|$ olsun. @cor:modr-coprime sonucunu kullanarak her $\varphi_j$ Brauer karakterinin bir indirgenemez karakter olduğunu ve $\varphi_V$'nin, $V$ $k[G]$-modülünü izomorfizma farkıyla belirlediğini gösterin.
:::

::: exercise exr:modr-cyclic-cartan {level=2}
$p \nmid m$ olmak üzere $G = C_p \times C_m$ olsun ve $k \supseteq F$ cebirsel kapalı olsun. $l$'yi, basit modülleri, $D$'yi ve $C$'yi bulun.
:::

::: exercise exr:modr-klein {level=2}
$k = \mathbb{F}_2$, $G = \langle a, b \rangle \cong C_2 \times C_2$ ve $n \ge 1$ olsun. $V = k^n \oplus k^n$ üzerinde $a$, $(u, w) \mapsto (u, w + u)$ ile, $b$ ise $N = J_n(0)$ olmak üzere $(u, w) \mapsto (u, w + Nu)$ ile etki etsin. Bunun bir modül olduğunu ve her endomorfizmanın, $T$ $N$'nin bir polinomu olmak üzere, $(u, w) \mapsto (Tu, Tw + Su)$ biçiminde olduğunu gösterin. Buradan $V$'nin ayrışmaz olduğunu çıkarın.
:::

::: exercise exr:modr-abelian-count {level=3}
Değişmeli $G$ için @thm:modr-number-simples teoremini doğrudan ispatlayın. $P$ bir $p$-grubu ve $p \nmid |H|$ olmak üzere $G = P \times H$ yazın ve @prop:modr-p-group önermesini kullanın.
:::

::: exercise exr:modr-defect-column {level=3}
@thm:modr-defect-zero teoreminde $S = \bar\chi$ olsun. $D$'nin $S$ sütununda sıfırdan farklı tek bir eleman, $\chi$ satırında bir $1$ olduğunu ve $P_S = S$ olduğunu gösterin. Bunun @thm:modr-cdc ile uyumlu olduğunu kontrol edin. Sonra $S_3$'ün $\chi_2$'sinin, mertebesi çift sayı olan elemanlarda sıfır olduğunu kontrol edin.
:::

::: exercise exr:modr-a4-cartan {level=3}
$p = 2$'de $A_4$ için, $k \supseteq \mathbb{F}_4$ üzerinde $D$ ve $C$'yi bulun. Esas ayrışmaz modülleri bulun.
:::

::: exercise exr:modr-cauchy-binet {level=3}
Cauchy-Binet formülünü kullanarak $\det D^{\mathsf T}D$'yi $D$'nin minörlerinin karelerinin bir toplamı olarak yazın. Bu yolla $p = 2$'de $S_4$ için $\det C = 8$ ve $p = 3$'te $S_3$ için $\det C = 3$ olduğunu bulun.
:::

::: exercise exr:modr-reciprocity {level=4 source=serre1977}
@thm:modr-cdc teoremini üç adımda ispatlayın.

1. $\dim_k \operatorname{Hom}_{k[G]}(P_j, M)$'nin, $S_j$'nin $M$'nin bileşim çarpanı olarak kaç kez geçtiğine eşit olduğunu gösterin.
2. Şunu bilinen kabul edin [@serre1977, Kesim III]: $P_j$, karakteri $\Phi_j$ olan bir temsile yükseltilir ve her $\chi$ için $\langle \Phi_j, \chi \rangle = \dim_k \operatorname{Hom}_{k[G]}(P_j, \bar\chi)$'dir. $\Phi_j = \sum_\chi d_{\chi j}\chi$ olduğunu gösterin.
3. $p$-düzenli sınıflar üzerinde Brauer karakterlerini karşılaştırın.
:::

::: exercise exr:modr-brauer-nesbitt {level=4 source=brauernesbitt1941}
@thm:modr-brauer-nesbitt teoremini üç adımda ispatlayın.

1. Her $g$ ve her $S$ modülü için $\operatorname{tr}_S(g) = \operatorname{tr}_S(g_{p'})$ olduğunu gösterin.
2. $\sum_j c_j\varphi_j = 0$ olan $c_j \in R$'ler alın. Her $j$ için $\theta(c_j) = 0$ olduğunu gösterin.
3. $R$ bir ayrık değerleme halkası (discrete valuation ring) olduğundan [@serre1977, Kesim III], $R$'nin sıfırdan farklı her elemanı, $u$ tersinir bir eleman ve $\pi$ sabit bir eleman olmak üzere $u\pi^e$'dir. İspatı bitirmek için bunu kullanın.
:::

::: exercise exr:modr-specht {level=3 compute=true}
`examples/A8/modular` paketiyle $S_4$ ve $S_5$'in Specht modüllerini $2$ ve $3$ modülünde indirgeyin. Paket bu modülleri kurar; bu kitabın Bölüm 9'u ise onları elle kurar. Bileşim çarpanlarını, $D$'yi, $C$'yi ve $\det C$'yi bulun.
:::

::: exercise exr:modr-frobenius-lean {level=2 lean=true}
Mathlib, karakteristik $p$'de $(x + y)^p = x^p + y^p$ olduğunu `add_pow_char` olarak, $\mathbb{Z}/p$'de $p = 0$ olduğunu `ZMod.natCast_self` olarak ispatlar. İspatları doldurun.

```lean
import Mathlib.Algebra.CharP.Lemmas
import Mathlib.Data.ZMod.Basic

example {R : Type*} [CommRing R] (p : ℕ) [Fact p.Prime] [CharP R p] (x y : R) :
    (x + y) ^ p = x ^ p + y ^ p := by
  sorry

example (p : ℕ) [Fact p.Prime] (x y : ZMod p) : (x + y) ^ p = x ^ p + y ^ p := by
  sorry

example (p : ℕ) : (p : ZMod p) = 0 := by
  sorry
```
:::

::: lean exr:modr-frobenius-lean
:::
