---
title: "Alıştırmalar"
source: content/A9-lie-algebras/08-weyl-group/exercises.md
source_hash: "89757bdc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir alıştırma aksini söylemedikçe $\Phi$, $E$'de tabanı $\alpha_1, \dots, \alpha_\ell$ ve Weyl grubu $W$ olan bir kök sistemidir.

::: exercise exr:wgrp-a2-elements {level=1}
Altı $w \in W(A_2)$ permütasyonunun her biri için $w(1)w(2)w(3)$ listesini, $w\alpha_1$ ve $w\alpha_2$ köklerini ve inversiyonları sayarak $\ell(w)$ uzunluğunu yazın. @fig:wgrp-cayley-a2 ile karşılaştırın.
:::

::: exercise exr:wgrp-b2-lengths {level=1}
$W(B_2)$'nin sekiz elemanını $(v_1, v_2) \mapsto \dots$ işaretli permütasyonları olarak ve en kısa kelimeler olarak yazın. Her birinin uzunluğunu, $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$ köklerinden negatif yaptıklarının sayısı olarak bulun.
:::

::: exercise exr:wgrp-minus-one {level=1}
1. $W(B_2)$'de $s_1s_2s_1s_2 = -1$ olduğunu koordinatlarla gösterin.
2. $-1 \notin W(A_2)$ olduğunu permütasyonlarla gösterin.
3. $-1 \in W$ ise her $w \in W$ için $\ell(-w) = N - \ell(w)$ olduğunu gösterin.
:::

::: exercise exr:wgrp-reading {level=1}
$\Phi = A_2$ olsun. $(1, 2)$ kelimesinin galerisi hangi aynalardan, hangi sırayla geçer? $(2, 1)$'in galerisi hangi aynalardan geçer? Her iki galerinin ucunu @fig:wgrp-opening içindeki resimde bulun.
:::

::: exercise exr:wgrp-finite {level=2}
Bu, @prop:wgrp-finite için ikinci bir ispattır. $w \in W$ olsun.

1. $w$'nin $\Delta$ tabanındaki matrisinin elemanlarının tam sayı olduğunu ve her sütunun bir köke ait olduğunu gösterin. $\lvert W\rvert \leq \lvert\Phi\rvert^\ell$ sonucunu çıkarın.
2. 3\. maddeyi $s_\alpha$ formülü olmadan ispatlayın: $ws_\alpha w^{-1}$'in sabit bıraktığı vektörleri ve $w\alpha$'nın görüntüsünü bulun.
:::

::: exercise exr:wgrp-simple-permutes {level=2}
@lem:wgrp-simple-permutes lemmasını odalarla ispatlayın. $(\gamma, \beta) > \langle\gamma, \alpha_i\rangle\,\lvert(\alpha_i, \beta)\rvert$ eşitsizliğini her $\beta \neq \alpha_i$ pozitif kökü için sağlayan bir $\gamma \in C$ olduğunu gösterin. $\beta \in \Phi^+$ için $(s_i\gamma, \beta)$'nın işaretlerini bulun.
:::

::: exercise exr:wgrp-length-inversions {level=2}
Bu, $\ell(w) = n(w)$'nin, @lem:wgrp-deletion olmadan bir ispatıdır. $(i_1, \dots, i_k)$, $w$'nin en kısa bir kelimesi ve $\gamma_a = s_{i_k}\cdots s_{i_{a+1}}(\alpha_{i_a})$ olsun.

1. $ws_{\gamma_a}$'nın, kelimenin $i_a$ harfi olmayan hâlinin çarpımı olduğunu gösterin.
2. $a \neq b$ için $\gamma_a \neq \pm\gamma_b$ olduğunu gösterin.
3. $\beta \in \Phi^+$ olsun. $\beta$'yı kelime boyunca izleyin. İşaretin $a$ numaralı adımda ancak ve ancak $\beta = \pm\gamma_a$ ise değiştiğini gösterin. $n(w) = k$ sonucunu çıkarın.
:::

::: exercise exr:wgrp-longest {level=2}
@prop:wgrp-longest önermesini @thm:wgrp-regular olmadan ispatlayın. Uzunluğu en büyük olan bir elemandan başlayın ve @prop:wgrp-length-inversions önermesinin 2. maddesini kullanın.
:::

::: exercise exr:wgrp-dn {level=2}
@prop:wgrp-classical önermesinin 3. maddesini ispatlayın. $n \geq 2$ olmak üzere $H$, $\mathbb{R}^n$'nin, işaret değişikliklerinin sayısı çift olan işaretli permütasyonlarının kümesi olsun.

1. $H$'nin, $W(B_n)$'nin $2^{n-1}n!$ elemanlı bir alt grubu olduğunu gösterin.
2. $W(D_n) \subseteq H$ olduğunu gösterin.
3. $H \subseteq W(D_n)$ olduğunu gösterin.
:::

::: exercise exr:wgrp-b3-orbits {level=2}
$v = (1, 0, 0)$, $(1, 1, 0)$, $(1, 1, 1)$, $(2, 1, 0)$ ve $(3, 2, 1)$ için $B_3$'ün $v$'yi sabit bırakan basit yansımalarını, sabitleyenin mertebesini ve yörüngenin büyüklüğünü bulun. İlk üç yörüngeyi bir küple betimleyin.
:::

::: exercise exr:wgrp-compute {level=2 compute=true}
1. $W(E_7)$'nin mertebesini @alg:wgrp-order ile hesaplayın.
2. $W(E_8)$'in kökler üzerinde $240$ noktalı tek bir yörüngesi olduğunu ve bu köklerden birinin, $\langle v, \alpha_8\rangle = 1$ ve $j < 8$ için $\langle v, \alpha_j\rangle = 0$ olan vektör olduğunu programla gösterin.
3. $\lvert W(E_8)\rvert = 240 \cdot 2903040$ sonucunu çıkarın ve bu sayıyı hesaplayın.
:::

::: exercise exr:wgrp-lean {level=2 lean=true}
Bir köke göre yansımanın, bir kök eşlemesinin Weyl grubunda olduğunu Lean'de ispatlayın. `RootPairing.reflection_mem_weylGroup`'u kullanın.

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    RootPairing.Equiv.reflection P i ∈ P.weylGroup := by
  sorry
```
:::

::: exercise exr:wgrp-generated {level=3}
Bu, @thm:wgrp-generated teoreminin, @prop:rsys-add-simple olmadan bir ispatıdır. $W'$, $s_1, \dots, s_\ell$'nin ürettiği grup ve $\beta \in \Phi$ olsun.

1. Her düzenli $\gamma'$ için $w\gamma' \in C$ olan bir $w \in W'$ olduğunu gösterin.
2. $0 < (\gamma', \beta) < \lvert(\gamma', \delta)\rvert$ eşitsizliğini bütün $\delta \neq \pm\beta$ kökleri için sağlayan düzenli bir $\gamma'$ olduğunu gösterin.
3. $w\gamma' \in C$ olan $w \in W'$ alın ve $w\beta \in \Delta$ olduğunu gösterin. $W' = W$ sonucunu çıkarın.
:::

::: exercise exr:wgrp-regular {level=3}
Bu, @thm:wgrp-regular için ikinci bir ispattır.

1. $\gamma \in C$ olsun ve $C'$ bir oda olsun. $\gamma$'dan $\gamma'$'ye giden doğru parçasının hiçbir noktası iki farklı aynanın üzerinde olmayacak biçimde bir $\gamma' \in C'$ olduğunu gösterin.
2. Doğru parçasını izleyin ve yansımaların bir $w$ çarpımı için $C' = wC$ olduğunu gösterin.
3. $wC = C$ eşitliğinin yalnızca $w = e$ için geçerli olduğunu, $n(w)$ sayıları olmadan, değişim özelliğiyle ispatlayın.
:::

::: exercise exr:wgrp-presentation {level=3}
Bu, @thm:wgrp-presentation teoreminin 1. adımı için ikinci bir ispattır. $a$ ve $b$, $w$'nin, son harfleri $i \neq j$ olan en kısa kelimeleri olsun. $m = m_{ij}$ olsun, $W_{ij}$, $s_i$ ile $s_j$'nin ürettiği alt grup olsun ve $u$, $w = uv$ olmak üzere, $wW_{ij}$'nin uzunluğu en küçük olan bir elemanı olsun.

1. $u$'nun, $\alpha_i$ ile $\alpha_j$'nin germesindeki her pozitif kökü bir pozitif köke gönderdiğini gösterin. $v$'nin bütün bu kökleri negatif köklere gönderdiğini gösterin.
2. $\ell(w) = \ell(u) + m$ olduğunu gösterin ve $w$'nin, $i$ ile ve $j$ ile biten, $X$'i aynı olan iki en kısa kelimesini bulun.
3. 1\. adımı $\ell(w)$ üzerinden tümevarımla tamamlayın.
:::

::: exercise exr:wgrp-a3-counts {level=3}
$\sum_{w \in W(A_n)} t^{\ell(w)} = \prod_{k=1}^n (1 + t + \dots + t^k)$ olduğunu gösterin. $n = 3$ için katsayıları bulun. $n$ sayılık bir listeden, en büyüğünü araya sokarak $n + 1$ sayılık bir liste kurun.
:::

::: exercise exr:wgrp-reflection-groups {level=4 source=coxeter1934}
$G \neq \{e\}$, $E$'nin ortogonal dönüşümlerinden oluşan ve $0$'dan geçen hiperdüzlemlere göre yansımaların ürettiği sonlu bir grup olsun. $u_1, \dots, u_\ell$, $E$ vektör uzayının bir tabanı olsun ve $G$'nin $L = \mathbb{Z}u_1 + \dots + \mathbb{Z}u_\ell$'yi kendisine götürdüğünü varsayın.

1. Her $s \in G$ yansıması için $L$'nin, $s$'nin aynasına ortogonal, sıfırdan farklı bir vektör içerdiğini gösterin. $\pm\alpha_s$ bunların en kısaları olsun.
2. $\pm\alpha_s$ vektörlerinin, germelerinde bir kök sistemi oluşturduğunu ve $G$'nin, germeye ortogonal vektörler üzerinde birim dönüşümle genişletilmiş olarak, bunun Weyl grubu olduğunu gösterin. Her Weyl grubunun böyle bir $L$ kümesini kendisine götürdüğünü de gösterin.
3. Düzgün yirmiyüzlünün simetri grubu sonludur, onu yansımalar üretir ve $72^\circ$ açılı bir dönme içerir. Bunun, $\mathbb{R}^3$'teki bir kök sisteminin Weyl grubu olmadığını gösterin.
:::

::: exercise exr:wgrp-e8-eigenvalues {level=4 source=humphreys1990}
$E_8$'in basit köklerini Kısım 8.8'deki gibi numaralayın. O zaman $(\alpha_i, \alpha_i) = 2$'dir ve $(\alpha_i, \alpha_j)$; $13$, $34$, $45$, $56$, $67$, $78$ ve $24$ çiftleri için $-1$, öteki çiftler için $0$'dır. $c = s_1s_2\cdots s_8$ olsun.

1. $U$, köşegeninde $1$ ve $i < j$ için $(i, j)$ yerinde $(\alpha_i, \alpha_j)$ olan üst üçgen matris olsun. $c$'nin $\Delta$ tabanındaki matrisinin $-U^{-1}U^{\mathsf{T}}$ olduğunu gösterin. Demek ki karakteristik polinomu $p(x) = \det(xU + U^{\mathsf{T}})$'dir.
2. $p(x) = x^8 + x^7 - x^5 - x^4 - x^3 + x + 1$ olduğunu gösterin.
3. $p(x)(x^5 + 1)(x^3 + 1) = (x^{15} + 1)(x + 1)$ olduğunu gösterin. $c$'nin özdeğerlerini ve mertebesini bulun.
:::
