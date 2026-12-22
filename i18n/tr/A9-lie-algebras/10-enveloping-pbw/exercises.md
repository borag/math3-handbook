---
title: "Alıştırmalar"
source: content/A9-lie-algebras/10-enveloping-pbw/exercises.md
source_hash: "ccd68f00"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pbw-ef2 {level=1}
Öteki $e < h < f$ sırası için $U(\mathfrak{sl}_2)$'nin PBW tabanını kullanın. $f^2e$'yi onda yazın. Sonucunuzu @eq:pbw-eff ile kontrol edin.
:::

::: exercise exr:pbw-dims {level=1}
$\dim U_p(\mathfrak{sl}_2)$'nin $p = 0, \dots, 5$ için $1, 4, 10, 20, 35, 56$ olduğunu gösterin. $56$ tek terimliden kaçı hiç $h$ içermez?
:::

::: exercise exr:pbw-abelian {level=1}
$L$ değişmeli olsun. $U(L) = S(L)$ olduğunu tanımlardan gösterin. Tersine, $U(L)$ değişmeli ise $L$'nin değişmeli olduğunu gösterin.
:::

::: exercise exr:pbw-affine {level=2}
$k$'nin karakteristiği $0$ olsun ve $L$'nin, $[x, y] = y$ olan bir $x, y$ tabanı olsun. $U(L)$'nin merkezinin $k$ olduğunu gösterin.
:::

::: exercise exr:pbw-weyl-quotient {level=2}
$H$, tabanı $p, q, z$ olan, $[p, q] = z$ ve $z$'nin merkezî olduğu Heisenberg cebiri olsun. Karakteristik $0$'da, $p \mapsto \partial$ ve $q \mapsto x$ olmak üzere $U(H)/(z - 1) \cong A_1(k)$ olduğunu gösterin. Buradan, $k = \mathbb{C}$ için, $z$'nin $H$'nin her sonlu boyutlu modülü üzerinde nilpotent bir dönüşümle etki ettiği sonucunu çıkarın.
:::

::: exercise exr:pbw-modules {level=2}
1. @prop:pbw-modules önermesini evrensel özellik olmadan ispatlayın: $T(L)$'yi $V$ üzerinde etki ettirin ve $J$'nin $0$ ile etki ettiğini gösterin.
2. $V$ bir $L$-modülü ve $v \in V$ olsun. $v$'yi içeren en küçük alt modülün $U(L)v$ olduğunu ve bunun, bir $I$ sol ideali için $U(L)/I$'ya izomorf olduğunu gösterin. $L = \mathfrak{sl}_2(\mathbb{C})$ için, $V(1)$'in $v_0$ [[primitive-vector|ilkel vektörü]] için $I$'nın üreteçlerini bulun.
:::

::: exercise exr:pbw-surjection {level=2}
Bir $A$ cebirini, bütün $v, w \in V$ için $vw - wv \in k + V$ olan bir $V$ alt uzayı üretsin. $A$'yı, $V$'nin elemanlarının çarpımlarının uzunluğuyla filtreleyin. $\operatorname{gr} A$'nın $S(V)$'nin bir bölüm cebiri olduğunu gösterin. Karakteristik $2$'den farklıyken, $V = \mathfrak{sl}_2(k)$ ile $A = M_2(k)$ için $\operatorname{gr} A$'yı bulun.
:::

::: exercise exr:pbw-efk {level=2}
$U(\mathfrak{sl}_2)$'de $[e, f^k] = kf^{k-1}(h - k + 1)$'i tümevarımsız ispatlayın: önce her $g$ polinomu için $g(h)f = fg(h - 2)$ olduğunu gösterin, sonra $[e, f^k] = \sum_{i=0}^{k-1} f^i[e, f]f^{k-1-i}$'yi kullanın.
:::

::: exercise exr:pbw-e2f {level=2}
1. $U(\mathfrak{sl}_2)$'nin, $\tau(e) = f$, $\tau(f) = e$ ve $\tau(h) = h$ olan bir $\tau$ ters otomorfizması olduğunu gösterin.
2. @exr:pbw-efk alıştırmasından $e^kf - fe^k$ için bir kural çıkarın ve @eq:pbw-eef ile karşılaştırın.
:::

::: exercise exr:pbw-products {level=2}
$\Delta \colon U(L) \to U(L) \otimes U(L)$, $x \in L$ için $\Delta(x) = x \otimes 1 + 1 \otimes x$ olan homomorfizma olsun.

1. $\Delta$'nın var olduğunu ve $u \in U(L)$'nin $V \otimes W$ üzerinde $\Delta(u)$ ile etki ettiğini ispatlayın.
2. $\Delta(x^m)$'yi bulun. Karakteristik $0$'da $x_1, \dots, x_n$, $L$'nin bir tabanı olsun ve $\Delta'(u) = \Delta(u) - u \otimes 1 - 1 \otimes u$ koyun. Ancak ve ancak $u \in L$ ise $\Delta'(u) = 0$ olduğunu gösterin.
:::

::: exercise exr:pbw-compute-sl3 {level=2 compute=true}
`Count` ve `Rewrite` Go fonksiyonlarını kullanın. $m = 0, \dots, 4$ için $U(\mathfrak{sl}_3)$'ün derecesi en çok $m$ olan sıralı tek terimlilerinin sayılarını bulun ve $\binom{m+8}{8}$ ile karşılaştırın. Sonra $x_ix_jx_l$'yi yeniden yazmanın iki yolunun, önce sol çift ya da önce sağ çift, taban elemanlarının $8^3$ üçlüsünün hepsi için uyuştuğunu kontrol edin.
:::

::: exercise exr:pbw-lean {level=2 lean=true}
Mathlib'de birleşmeli bir halkanın parantezi, aşağıdaki `attribute [local instance]` satırıyla kullanılabilir olur. @eq:pbw-iota eşitliğini `LieHom.map_lie` ve `Ring.lie_def` ile ispatlayın.

```lean
import Mathlib

attribute [local instance 100] LieRing.ofAssociativeRing

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] (x y : L) :
    UniversalEnvelopingAlgebra.ι K ⁅x, y⁆ =
      UniversalEnvelopingAlgebra.ι K x * UniversalEnvelopingAlgebra.ι K y -
        UniversalEnvelopingAlgebra.ι K y * UniversalEnvelopingAlgebra.ι K x := by
  sorry
```
:::

::: exercise exr:pbw-module-on-s {level=3}
1. $f < h < e$ sırasıyla $\mathfrak{sl}_2$ için, @lem:pbw-module-on-s lemmasının modülünde $e \cdot z_f$, $e \cdot z_f^2$ ve $h \cdot z_f$'yi hesaplayın.
2. $L$, çift doğrusal, alterne bir parantezi olan bir vektör uzayı olsun. Çift doğrusal bir $L \times S(L) \to S(L)$ dönüşümünün $x \cdot 1 = x$ ve $x \cdot (y \cdot s) - y \cdot (x \cdot s) = [x, y] \cdot s$ eşitliklerini sağladığını varsayın. $L$'nin bir Lie cebiri olduğunu gösterin.
:::

::: exercise exr:pbw-center-sl2 {level=3}
Bu, @prop:pbw-center-sl2 önermesinin, karakteristiği $0$ olan herhangi bir cisim üzerinde ikinci bir ispatıdır. $x \in \mathfrak{sl}_2$ için $D_x$, $S = k[f, h, e]$'nin, $y \in \mathfrak{sl}_2$ için $D_x(y) = [x, y]$ olan türetmesi olsun.

1. $U(\mathfrak{sl}_2)$'nin merkezî bir elemanının baş terimini $D_e$ ve $D_h$'nin sıfırladığını gösterin.
2. $D_e$ ve $D_h$'nin sıfırladığı bir polinomun $w = 2fe + \tfrac12h^2$'nin bir polinomu olduğunu gösterin.
3. Merkezin $k[c]$ olduğu sonucunu çıkarın.
:::

::: exercise exr:pbw-witt {level=3}
$X$'in $n$ elemanı olsun.

1. Bir kelime, $r \ge 2$ olmak üzere daha kısa bir kelimenin bir $v^r$ kuvveti değilse ona ilkel denir. $m\ell_m$'nin, uzunluğu $m$ olan ilkel kelimelerin sayısı olduğunu gösterin. Demek ki $\ell_m$ bunları döndürme farkıyla sayar.
2. $n = 2$ ve $m \le 4$ için böyle sınıfları listeleyin ve $2, 1, 2, 3$'ü kontrol edin. $n \ge 2$ için $\ell_m > 0$ olduğu ve bir $q$ asalı için $q$ modülünde $n^q \equiv n$ olduğu sonucunu çıkarın.
:::

::: exercise exr:pbw-no-zero-divisors {level=3}
$L \neq 0$ olsun.

1. $U(L)$'nin iki yanlı tersi olan elemanlarının yalnızca sıfırdan farklı skalerler olduğunu gösterin.
2. $\dim L = n$ sonlu iken $U(L)$'nin sıfır böleni olmadığını ikinci bir yolla gösterin: PBW tabanının $(a_1, \dots, a_n)$ üs vektörlerini önce toplama, sonra sözlük sırasına göre sıralayın ve en büyük terimleri çarpın.
:::

::: exercise exr:pbw-poincare {level=4 source=poincare1900a}
$k$'nin karakteristiği $0$ olsun. $T^m(L)$'nin bir elemanını çarpanların bütün permütasyonları sabit bırakıyorsa eleman simetriktir. $\Sigma \subseteq T(L)$, bütün derecelerdeki simetrik elemanların gerdiği uzay olsun.

1. $\Sigma$'yı, $x \in L$ olan $x^m$ kuvvetlerinin gerdiğini gösterin.
2. Her $t \in T(L)$'nin, $J$ modülünde $\Sigma$'nın bir elemanına denk olduğunu gösterin. Bu bölümün hiçbir teoremini kullanmayın.
3. PBW teoremiyle bu elemanın biricik olduğunu gösterin. Onu $T(\mathfrak{sl}_2)$'deki $t = ef$ için bulun.
:::

::: exercise exr:pbw-witt-construction {level=4 source=witt1937a}
$L$'nin, indis kümesi tam sıralı olan bir tabanı olsun ve $A$, tabanı, $p \ge 0$ olmak üzere indislerin $i_1 \le i_2 \le \dots \le i_p$ dizilerinden oluşan vektör uzayı olsun. Bunlara artan deriz. Bu alıştırma PBW teoreminin ikinci bir ispatını verir: her artan kelimeyi kendi dizisine gönderen ve aşağıdaki eşitliği sağlayan bir $\sigma \colon T(L) \to A$ doğrusal dönüşümü vardır:
$$ \sigma(u \otimes x \otimes y \otimes v) - \sigma(u \otimes y \otimes x \otimes v) = \sigma(u \otimes [x, y] \otimes v) . $$

1. Böyle bir $\sigma$ dönüşümünün teoremi gerektirdiğini gösterin.
2. $\sigma$'yı derece üzerinde tümevarımla kurun. $S_m$'yi, $s_i^2 = 1$, $|i - j| \ge 2$ için $s_is_j = s_js_i$ ve $s_is_{i+1}s_i = s_{i+1}s_is_{i+1}$ bağıntılarıyla $s_i = (i\ i{+}1)$ transpozisyonlarının ürettiğini kullanın.
:::
