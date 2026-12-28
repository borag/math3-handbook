---
title: "Alıştırmalar"
source: content/A7-commutative-algebra/02-localization/exercises.md
source_hash: "21f16c34"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lclz-z6 {level=1}
$\mathbb{Z}/6$ içinde $S = \{1, 2, 4\}$ olsun. @thm:lclz-universal teoreminin verdiği $S^{-1}(\mathbb{Z}/6) \to \mathbb{Z}/3$ dönüşümünün bir izomorfizma olduğunu gösterin. $1/2$ ve $5/4$'ü $\mathbb{Z}/3$'ün elemanları olarak bulun.
:::

::: exercise exr:lclz-odd {level=1}
$S$, tek tam sayıların kümesi olsun. $S^{-1}\mathbb{Z} = \mathbb{Z}_{(2)}$ olduğunu gösterin ve asal ideallerini @thm:lclz-prime-correspondence ile bulun.
:::

::: exercise exr:lclz-nilpotent {level=1}
Ancak ve ancak $f$ nilpotent ise $A_f = 0$ olduğunu gösterin.
:::

::: exercise exr:lclz-residue {level=1}
$\mathbb{Z}[x]$'in $(0)$, $(3)$, $(x)$ ve $(3, x)$ asallarının kalan sınıfı cisimlerini bulun.
:::

::: exercise exr:lclz-away-quotient {level=2}
@prop:lclz-away-quotient önermesini ispatlayın. Ters dönüşümü, $x$'i $1/f$'ye götüren $A[x] \to A_f$ dönüşümünden kurun.
:::

::: exercise exr:lclz-z12 {level=2}
Bir $p \mid n$ asalı için, $p^e$, $p$'nin $n$'yi bölen en büyük kuvveti olmak üzere, $(\mathbb{Z}/n)_{(p)} \cong \mathbb{Z}/p^e$ olduğunu gösterin. $\mathbb{Z}/12$'nin bütün asallarındaki yerelleştirmelerini listeleyin.
:::

::: exercise exr:lclz-radical {level=2}
@prop:lclz-operations önermesinin 4. maddesini ispatlayın: $S^{-1}\operatorname{rad}(I) = \operatorname{rad}(S^{-1}I)$.
:::

::: exercise exr:lclz-support-qz {level=2}
$\operatorname{Supp}_{\mathbb{Z}}(\mathbb{Q}/\mathbb{Z})$'nin sıfırdan farklı asalların kümesi olduğunu ve bu kümenin $\operatorname{Spec}\mathbb{Z}$ içinde kapalı olmadığını gösterin. $\operatorname{Ann}(\mathbb{Q}/\mathbb{Z})$'yi bulun.
:::

::: exercise exr:lclz-ann-local {level=2}
$M$ sonlu üreteçli bir $A$-modül olsun. $S^{-1}\operatorname{Ann}(M) = \operatorname{Ann}(S^{-1}M)$ olduğunu gösterin. Bunun $M = \mathbb{Q}/\mathbb{Z}$ ve $S = \mathbb{Z} \setminus \{0\}$ için geçersiz olduğunu gösterin.
:::

::: exercise exr:lclz-domain-not-local {level=2}
$k$ bir cisim olsun. $k \times k$'nin bir asaldaki her yerelleştirmesinin bir cisim olduğunu ve $k \times k$'nin bir tamlık bölgesi olmadığını gösterin. Dolayısıyla tamlık bölgesi olmak bir yerel özellik değildir.
:::

::: exercise exr:lclz-prime-correspondence {level=3}
@thm:lclz-prime-correspondence teoremini ispatlayın. $S$ ile kesişmeyen bir $\mathfrak{p}$ asalı için $a/s \in S^{-1}\mathfrak{p}$ olmasının $a \in \mathfrak{p}$ olmasını gerektirdiğini ve $S^{-1}\mathfrak{p}$'nin asal olduğunu gösterin.
:::

::: exercise exr:lclz-fitting-generators {level=3}
@prop:lclz-fitting-generators önermesini, ondan sonra verilen iki adımda ispatlayın.
:::

::: exercise exr:lclz-product-fields {level=3}
$A = \prod_{n \ge 1} \mathbb{F}_2$ olsun.

1. $A$'nın her elemanının idempotent olduğunu ve $A$'nın Noether halkası olmadığını gösterin.
2. $A$'nın her asalının maksimal olduğunu ve her $\mathfrak{p}$ asalı için $A_{\mathfrak{p}} \cong A/\mathfrak{p} \cong \mathbb{F}_2$ olduğunu gösterin.
:::

::: exercise exr:lclz-sqrt-5 {level=3}
$\mathbb{Z} \to \mathbb{Z}[\sqrt{-5}]$'in $2$, $3$ ve $5$ üzerindeki liflerini lif halkalarıyla birlikte bulun. Hangi lifler sıfırdan farklı bir nilpotent içerir? $2$ üzerindeki noktanın $(2, 1 + \sqrt{-5})$ ideali olduğunu gösterin.
:::

::: exercise exr:lclz-krull {level=4 source=krull1938}
Krull, yalnız bir maksimal ideali olan bir Noether halkasına Stellenring, yani bir yerin halkası dedi ve boyut teorisini bu halkalar üzerine kurdu.

1. $A$'nın $\mathfrak{m}$ maksimal idealleri üzerinden $\dim A = \sup_{\mathfrak{m}} \dim A_{\mathfrak{m}}$ olduğunu gösterin.
2. $A = k[x_1, \dots, x_n]$ ve bir $a \in k^n$ noktasının $\mathfrak{m}$ maksimal ideali için $A_{\mathfrak{m}}$'nin elemanlarını $a$'nın yakınındaki fonksiyonlar olarak betimleyin. Adın neden uyduğunu açıklayın.
:::

::: exercise exr:lclz-chevalley {level=4 source=chevalley1943}
$V$, cebirsel kapalı bir $k$ cismi üzerinde, koordinat halkası $A$ olan bir afin varyete, $P$ de maksimal ideali $\mathfrak{m}$ olan bir nokta olsun. $A$'nın, kesirler cismi $K$ olan bir tamlık bölgesi olduğunu varsayın. $g, h \in A$ ve $h(P) \neq 0$ olmak üzere $f = g/h$ olduğunda bir $f \in K$ rasyonel fonksiyonu $P$'de tanımlıdır.

1. $A_{\mathfrak{m}}$'nin, $P$'de tanımlı rasyonel fonksiyonların halkası olduğunu gösterin. Bu, $V$'nin $P$'deki yerel halkasıdır ve Chevalley böyle halkalara yerel halka adını verdi.
2. $K$ içinde $\bigcap_{\mathfrak{m}} A_{\mathfrak{m}} = A$ olduğunu gösterin: her noktada tanımlı bir fonksiyon $A$'nın içindedir.
:::

::: exercise exr:lclz-compute-360 {level=2 compute=true}
$\mathbb{Z}/360$'ın asallarındaki yerelleştirmelerini bulmak için @alg:lclz-zn-local ve @alg:lclz-fraction algoritmalarını kullanın. $\mathbb{Z}/360 \to \prod_p (\mathbb{Z}/360)_{(p)}$ dönüşümünün bir birebir eşleme olduğunu kontrol edin ve $100$'ün görüntüsünü bulun.
:::

::: exercise exr:lclz-lean {level=2 lean=true}
Mathlib'de `R`'nin bir `P` asalındaki yerelleştirmesi `Localization.AtPrime P`'dir. @prop:lclz-local önermesini, bu halkanın yerel olduğu biçiminde ispatlayın.

```lean
import Mathlib

example (R : Type*) [CommRing R] (P : Ideal R) [P.IsPrime] :
    IsLocalRing (Localization.AtPrime P) := by
  sorry
```
:::

::: lean exr:lclz-lean
:::
