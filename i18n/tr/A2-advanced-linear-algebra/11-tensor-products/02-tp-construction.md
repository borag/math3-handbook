---
title: Tensör çarpımı
source: content/A2-advanced-linear-algebra/11-tensor-products/02-tp-construction.md
source_hash: "2375812c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımdaki dış çarpım, $F^m$ ve $F^n$ için problemi çözer ama koordinatları kullanır. Şimdi istediğimiz özelliği taban kullanmadan ifade ediyor, sonra bu özelliği taşıyan bir uzay kuruyoruz.

::: definition def:tp-tensor-product (Tensör çarpımı)
$V$ ve $W$, $F$ üzerinde vektör uzayları olsun. Bir $V \otimes W$ vektör uzayı, $(v, w) \mapsto v \otimes w$ ile yazılan bir $V \times W \to V \otimes W$ çift doğrusal dönüşümüyle birlikte şu koşulu sağlıyorsa bu uzaya $V$ ile $W$'nin bir **tensör çarpımı** (tensor product) denir: her $U$ vektör uzayı ve her $\beta : V \times W \to U$ çift doğrusal dönüşümü için şu eşitliği sağlayan tek bir $\tilde\beta : V \otimes W \to U$ doğrusal dönüşümü vardır:
$$ \tilde\beta(v \otimes w) = \beta(v, w) \quad \text{şu değerlerin her biri için: } v \in V, \ w \in W. $$ {#eq:tp-universal}
$V \otimes W$ uzayının elemanlarına tensör denir.
:::

::: lean def:tp-tensor-product
:::

Bu, Bölüm 2'deki bölüm uzayında olduğu gibi evrensel bir özelliktir: uzay, kendisinden çıkan dönüşümlerle betimlenir. $\otimes$ çift doğrusal dönüşümü, $V \times W$ üzerindeki en genel çift doğrusal dönüşümdür; yani diğer her çift doğrusal dönüşüm onun üzerinden çarpanlara ayrılır.

::: theorem thm:tp-universal (Tensör çarpımı vardır ve tektir)
$V$ ve $W$, $F$ üzerinde vektör uzayları olsun.

1. $V$ ile $W$'nin bir tensör çarpımı vardır.
2. $(T, \otimes)$ ve $(T', \otimes')$, $V$ ile $W$'nin iki tensör çarpımı ise, her $v$ ve $w$ için $\varphi(v \otimes w) = v \otimes' w$ koşulunu sağlayan tek bir $\varphi : T \to T'$ doğrusal dönüşümü vardır ve $\varphi$ bir izomorfizmadır.
:::

::: proof
*Teklik.* $T$'nin evrensel özelliği, $\otimes'$ çift doğrusal dönüşümüne uygulanınca $\varphi(v \otimes w) = v \otimes' w$ koşulunu sağlayan doğrusal bir $\varphi : T \to T'$ verir. $T'$'nin özelliği de ters yönde doğrusal bir $\psi$ verir. $\psi \circ \varphi$ bileşkesi ile $T$'nin birim dönüşümü, ikisi de $v \otimes w$'yi $v \otimes w$'ye gönderir. Bu yüzden $T$'nin evrensel özelliğindeki teklik gereğince ikisi eşittir. @exr:tp-unique alıştırmasında bu argümanı tamamlamanız isteniyor.

*Varlık.* $E$, her $(v, w) \in V \times W$ ikilisi için bir taban vektörü $\delta_{(v, w)}$ olan vektör uzayı olsun: elemanları $\sum_k c_k \delta_{(v_k, w_k)}$ biçimindeki sonlu toplamlardır ve iki toplam yalnızca her ikilideki katsayıları aynıysa eşittir. $R$, $E$'nin şu dört biçimdeki bütün vektörler tarafından gerilen alt uzayı olsun:
$$ \delta_{(v + v', w)} - \delta_{(v, w)} - \delta_{(v', w)}, \quad \delta_{(cv, w)} - c\,\delta_{(v, w)}, \quad \delta_{(v, w + w')} - \delta_{(v, w)} - \delta_{(v, w')}, \quad \delta_{(v, cw)} - c\,\delta_{(v, w)}. $$
$T = E / R$ olsun (@def:quo-quotient-space) ve $v \otimes w$, $\delta_{(v, w)}$'nin sınıfı olsun. $R$ bu dört farkı içerdiği için $\otimes$ çift doğrusaldır: örneğin $(v + v') \otimes w - v \otimes w - v' \otimes w$, $R$'nin bir elemanının sınıfıdır ve bu sınıf sıfırdır.

$\beta : V \times W \to U$ çift doğrusal olsun. @thm:fld-free-on-basis gereğince $L(\delta_{(v, w)}) = \beta(v, w)$ koşulunu sağlayan tek bir $L : E \to U$ doğrusal dönüşümü vardır. $\beta$ çift doğrusal olduğundan $L$, $R$'nin dört tür üretecinin her birini sıfıra gönderir; yani $L$, $R$ üzerinde sıfırdır. Bölüm uzayının evrensel özelliği (@thm:quo-universal) gereğince $\tilde\beta(v \otimes w) = L(\delta_{(v, w)}) = \beta(v, w)$ koşulunu sağlayan bir $\tilde\beta : T \to U$ doğrusal dönüşümü vardır. Böyle tek bir dönüşüm vardır: $\delta_{(v, w)}$ vektörleri $E$'yi gerer, dolayısıyla onların sınıfları olan $v \otimes w$ elemanları $T$'yi gerer ve doğrusal bir dönüşüm, bir germe kümesi üzerindeki değerleriyle belirlenir.
:::

::: lean thm:tp-universal
:::

Teklik kısmı sayesinde *tensör çarpımından* söz edebiliriz ve bu özelliğe sahip her uzay için $V \otimes W$ yazarız. İspattaki $E$ uzayı çok büyüktür: $V = W = \mathbb{R}^2$ için düzlemin her nokta çifti başına bir taban vektörü vardır. Bu yapı yalnızca bir kez, uzayın var olduğunu bilmek için kullanılır. Bundan sonra yalnızca evrensel özelliği ve @thm:tp-basis ile verilen tabanı kullanırız.

Cisim önemli olduğunda $V \otimes_F W$ yazarız. Bu durum @sec:tp-extension kısmında ortaya çıkar. Orada $\mathbb{C}$, hem $\mathbb{R}$ hem de $\mathbb{C}$ üzerinde bir vektör uzayıdır ve iki tensör çarpımı birbirinden farklıdır.

## Saf tensörler

::: definition def:tp-pure-tensor (Saf tensör)
$v \in V$ ve $w \in W$ olmak üzere $v \otimes w$ biçimindeki bir tensöre **saf tensör** (pure tensor) denir. Başka kitaplar buna basit ya da ayrışabilir tensör der.
:::

::: lean def:tp-pure-tensor
:::

$\otimes$ çift doğrusal olduğundan saf tensörler şu kurallara uyar:
$$ (v + v') \otimes w = v \otimes w + v' \otimes w, \qquad v \otimes (w + w') = v \otimes w + v \otimes w', \qquad (cv) \otimes w = c\,(v \otimes w) = v \otimes (cw), $$
ve özellikle $0 \otimes w = v \otimes 0 = 0$ olur. Yukarıdaki ispatın son kısmı, saf tensörlerin $V \otimes W$'yi gerdiğini gösterir. Bir saf tensörün katı da saf olduğundan bu şu anlama gelir:

::: proposition prop:tp-sum-of-pure (Her tensör saf tensörlerin toplamıdır)
$V \otimes W$'nin her elemanı, saf tensörlerin $v_1 \otimes w_1 + \dots + v_r \otimes w_r$ biçiminde sonlu bir toplamıdır.
:::

::: proof
Saf tensörler $V \otimes W$'yi gerer, bu yüzden her tensör $\sum_k c_k (v_k \otimes w_k)$ biçiminde bir bileşimdir ve $c_k(v_k \otimes w_k) = (c_k v_k) \otimes w_k$ saftır.
:::

::: lean prop:tp-sum-of-pure
:::

::: pitfall pit:tp-not-pure (Her tensör saf değildir)
Saf tensörlerin toplamı genelde saf değildir. $F^2 \otimes F^2$ içinde $e_1 \otimes e_1 + e_2 \otimes e_2$ tensörü $v \otimes w$ biçiminde değildir; @sec:tp-bases bunu bir matrisin rankıyla ispatlar. Bazı toplamlar sadeleşir: $e_1 \otimes e_1 + e_1 \otimes e_2 = e_1 \otimes (e_1 + e_2)$. Ayrıca bir tensör, saf tensörlerin toplamı olarak birçok biçimde yazılabilir ve bunlardan hiçbiri tercih edilen biçim değildir.
:::

::: pitfall pit:tp-well-defined (Dönüşümleri çift doğrusal dönüşümler üzerinden tanımlayın)
$W \ne 0$ iken $V \otimes W \to V$ için “$v \otimes w \mapsto v$ olan doğrusal dönüşüm” yoktur: $w \ne 0$ alın. O zaman $(2v) \otimes w = v \otimes (2w)$ olur, ama formül sol taraf için $2v$, sağ taraf için $v$ verir. Güvenli yol her zaman aynıdır. $(v, w)$ ikilileri üzerinde bir $\beta$ dönüşümü yazın, $\beta$'nın çift doğrusal olduğunu kontrol edin ve $\tilde\beta(v \otimes w) = \beta(v, w)$ koşulunu sağlayan $\tilde\beta$ doğrusal dönüşümünü evrensel özellik versin.
:::

Güvenli yolu en basit örnekte iş başında görelim.

::: example ex:tp-f-tensor-v (Cisimle tensör çarpımı)
$F \otimes V$ uzayı, $c \otimes v \mapsto cv$ ile $V$'ye izomorftur. $F \times V$'den $V$'ye giden $(c, v) \mapsto cv$ dönüşümü çift doğrusaldır, bu yüzden $\mu(c \otimes v) = cv$ koşulunu sağlayan bir $\mu : F \otimes V \to V$ doğrusal dönüşümü vardır. Ters yönde $\nu(v) = 1 \otimes v$ doğrusaldır, çünkü $\otimes$ ikinci yuvasında doğrusaldır. Sonra $\mu(\nu(v)) = \mu(1 \otimes v) = v$ ve $\nu(\mu(c \otimes v)) = 1 \otimes cv = c \otimes v$ olur. Saf tensörler $F \otimes V$'yi gerdiği için $\nu \circ \mu$ birim dönüşümdür ve $\mu$, tersi $\nu$ olan bir izomorfizmadır.
:::

::: check chk:tp-construction
1. $F^2 \otimes F^2$ içinde $(2e_1 + e_2) \otimes (e_1 - e_2)$ tensörünü dört $e_i \otimes e_j$ tensörünün doğrusal bileşimi olarak yazın.
2. $3e_1 \otimes e_2 + 6 e_2 \otimes e_2$ bir saf tensör müdür? Öyleyse $v \otimes w$ biçiminde yazın.
3. Bunlardan hangileri $V \otimes V$ üzerinde bir doğrusal dönüşüm tanımlar: “$v \otimes w \mapsto v + w$”, “$v \otimes w \mapsto w \otimes v$”?
:::
