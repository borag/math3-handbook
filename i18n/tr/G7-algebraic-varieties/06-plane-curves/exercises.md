---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/06-plane-curves/exercises.md
source_hash: "ac5123f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta her zaman olduğu gibi, $k$ cebirsel kapalı bir cisimdir.

::: exercise exr:pcrv-folium {level=1}
$x^3 + y^3 = 3xy$'nin orijindeki katlılığını ve teğet doğrularını bulun. Bu eğri karakteristik $3$'te nedir?
:::

::: exercise exr:pcrv-singular-points {level=1}
$y^2 = x^2(x - 1)$ ile verilen projektif eğrinin bütün tekil noktalarını her karakteristikte bulun. Bunların her birinde kaç teğet doğru vardır?
:::

::: exercise exr:pcrv-quartics {level=1}
Bütün kuartiklerin projektif uzayının boyutunu bulun. Verilen bir $L$ doğrusunu bir bileşen olarak içeren kuartiklerin doğrusal sisteminin boyutu nedir?
:::

::: exercise exr:pcrv-infinity {level=1}
$y^2 = x^5$'in sonsuzdaki noktalarını, katlılıkları ve teğet doğrularıyla birlikte bulun.
:::

::: exercise exr:pcrv-one-tangent {level=2}
$\operatorname{char} k \ne 2$ olsun ve $p$, $F$'nin yalnızca bir $L$ teğet doğrusu olan çift katlı bir noktası olsun.

1. $p$'nin ancak ve ancak $F|_L \ne 0$'ın $p$'de mertebesi tam $3$ olan bir sıfırı varsa bir sivri nokta olduğunu gösterin.
2. Yalnızca bir teğet doğrusu olan ve sivri nokta olmayan çift katlı bir noktası bulunan indirgenemez bir kuartik bulun.
:::

::: exercise exr:pcrv-product {level=2}
1. $F$ ve $G$ sıfırdan farklı formlar olsun. $m_p(FG) = m_p(F) + m_p(G)$ olduğunu ispatlayın ve $FG$'nin $p$'deki teğet doğrularını bulun.
2. Her pürüzsüz eğrinin indirgenemez olduğunu ispatlayın.
:::

::: exercise exr:pcrv-invariant {level=2}
@prop:pcrv-invariant önermesinin üçüncü maddesini ispatlayın.
:::

::: exercise exr:pcrv-hyperflex {level=2}
$\operatorname{char} k = 0$ ve $F$, $y = x^4$'ün eğrisi olsun. Bütün büküm noktalarını bulun. $h_F$'nin ve teğet doğrunun orijindeki mertebelerini karşılaştırın.
:::

::: exercise exr:pcrv-node-parameter {level=2}
$\operatorname{char} k \ne 2$ olsun. $\mathbb{P}^1$'den $y^2z = x^3 + x^2z$ eğrisine giden örten bir morfizma bulmak için bu eğrinin düğümünden geçen doğruları kullanın. Hangi noktalara birden çok kez gidilir? $q$ tek sayıysa eğrinin $a, b, c \in \mathbb{F}_q$ olan kaç $[a : b : c]$ noktası vardır?
:::

::: exercise exr:pcrv-parabola {level=3}
$\operatorname{char} k \ne 2$ olsun.

1. $(y - x^2)^2 = x^5$ ve $(y - x^2)^2 = x^6$ üzerindeki orijinin tipini bulun.
2. $A_6$ tipinde bir noktası olan bir kuartik bulun.
:::

::: exercise exr:pcrv-several {level=3}
$p_1, \dots, p_r$ farklı noktalar ve $m_1, \dots, m_r \ge 1$ olsun. $d \ge m_1 + \cdots + m_r - 1$ ise @prop:pcrv-conditions içindeki koboyutun $\sum_i \frac{1}{2}m_i(m_i + 1)$'e eşit olduğunu ispatlayın. $d$ için bu sınırın genel olarak küçültülemeyeceğini bir örnekle gösterin.
:::

::: exercise exr:pcrv-hesse {level=3}
$\operatorname{char} k \ne 3$ olsun. $x^3 + y^3 + z^3 + 3\lambda xyz$'nin ancak ve ancak $\lambda^3 \ne -1$ ise pürüzsüz olduğunu gösterin. $x^3 + y^3 + z^3$ ve $xyz$'nin gerdiği eğri demetinin tekil eğrileri hangileridir?
:::

::: exercise exr:pcrv-hermitian {level=3}
$\operatorname{char} k = p > 0$ ve $F = x^{p + 1} + y^{p + 1} + z^{p + 1}$ olsun. $F$'nin pürüzsüz ve $h_F = 0$ olduğunu gösterin. Sonra $p \ge 3$ için $F$'nin her noktasının bir büküm noktası olduğunu gösterin.
:::

::: exercise exr:pcrv-fourfold {level=3}
$\lambda \in k \setminus \{0, 1\}$ için $f_\lambda = xy(x - y)(x - \lambda y)$ olsun. Verilen bir $\lambda$ için, $f_\lambda$ ve $f_\mu$ üzerindeki orijinlerin formal denk olduğu en çok $24$ tane $\mu$ değeri bulunduğunu ispatlayın. Demek ki adi dört katlı noktaların sonsuz sayıda tipi vardır. Bu akıl yürütme üç katlı noktalar için neden işlemez?
:::

::: exercise exr:pcrv-bitangents {level=4 source=plucker1839}
Pürüzsüz bir $F$ kuartiğinin *çift teğeti*, $F|_L$'nin bir kuadratik formun karesi olduğu bir $L$ doğrusudur. Demek ki $L$ iki noktada teğettir ya da tek bir noktada değme mertebesi $4$'tür. Karakteristik $0$'da her pürüzsüz kuartiğin tam $28$ çift teğeti vardır. Bunu $\operatorname{char} k \ne 2, 3$ ise $x^4 + y^4 + z^4$ için ispatlayın. Bunların kaçının yalnızca bir değme noktası vardır?
:::

::: exercise exr:pcrv-harnack {level=4 source=harnack1876}
$F$, derecesi $d \ge 3$ olan, katsayıları gerçek ve $\mathbb{C}$ üzerinde pürüzsüz bir eğri tanımlayan bir form olsun. $\mathbb{P}^2(\mathbb{R})$'deki gerçek noktalarının kümesinin en çok $\frac{1}{2}(d - 1)(d - 2) + 1$ bağlantılı bileşeni olduğunu ispatlayın.

Topolojiden iki olguyu kullanabilirsiniz. Her bileşen, bir çemberin birebir ve sürekli bir dönüşüm altındaki görüntüsüdür. $\mathbb{P}^2(\mathbb{R})$'deki iki kapalı eğri, hiçbiri $S^2$ küresi üzerindeki kapalı bir eğriye yükselmiyorsa, her zaman kesişir. *İpucu:* önce, derecesi $e$ olan ve $F$'nin bölmediği bir $G$ formu için $\sum_p \operatorname{ord}_p(G) \le de$ olduğunu ispatlayın. Sonra birçok gerçek noktadan geçen, derecesi $d - 2$ olan bir $G$ seçin.
:::

::: exercise exr:pcrv-compute {level=2 compute=true}
$\mathbb{F}_7$ üzerinde derecesi $6$ olan bütün monik $f$ polinomlarını alın. Her $n$ için, böyle bir $f$ ile $y^2 = f(x)$ üzerinde, koordinatları $\mathbb{F}_7$'de olan $A_n$ tipinde bir çift katlı noktadan oluşan çiftleri sayın. @alg:pcrv-double-type algoritmasını kullanın. Sonra bu sayılar için bir formül bulun ve onu ispatlayın.
:::

::: exercise exr:pcrv-lean {level=2 lean=true}
$y^2 - x^3$'ün her cisim üzerinde indirgenemez olduğunu Lean'de ispatlayın. Burada bu, katsayıları $k[x]$'te olan, $y$'nin bir polinomudur.

```lean
import Mathlib.Algebra.Polynomial.SpecificDegree

open Polynomial

example {k : Type*} [Field k] :
    Irreducible (X ^ 2 - C (X ^ 3) : k[X][X]) := by
  sorry
```
:::

## Konuşalım

- Bir denklemin en düşük dereceli terimlerinin neden orijindeki teğet doğruları verdiğini ve neden limit gerekmediğini bir arkadaşınıza açıklayın.
- Grubunuzla tartışın: gerçek bir resmin hangi özelliklerine güvenebilirsiniz, hangileri karmaşık noktaları gerektirir?
- Ana fikri kendi sözcüklerinizle öğretin: kuvvet serileriyle tam kareye tamamlama, bütün çift katlı noktaları nasıl tek bir listeye yerleştirir?
- Proje: birçok $(a, b)$ çifti için gerçek $y^2 = x^3 + ax + b$ eğrilerini çizin, $(a, b)$ düzleminde $4a^3 + 27b^2 = 0$ eğrisini işaretleyin ve onu geçtiğinizde şeklin nasıl değiştiğini betimleyin. Bu eğrinin kendisinin ne tür bir tekil noktası vardır?
