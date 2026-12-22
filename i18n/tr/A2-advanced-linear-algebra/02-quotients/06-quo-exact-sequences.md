---
title: Tam diziler
source: content/A2-advanced-linear-algebra/02-quotients/06-quo-exact-sequences.md
source_hash: "7a1709fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün teoremleri, dönüşüm zincirleri boyunca çekirdekleri ve görüntüleri karşılaştırır. Tam diziler bu tür zincirleri yazmanın kısa bir yoludur ve boyut formüllerini tek bir kurala dönüştürür.

::: definition def:quo-exact-sequence (Tam dizi)
Doğrusal dönüşümlerin
$$ V_0 \xrightarrow{f_1} V_1 \xrightarrow{f_2} V_2 \to \cdots \xrightarrow{f_n} V_n $$
dizisi için, 1'den $n - 1$'e kadar her $i$ için $\operatorname{im} f_i = \ker f_{i+1}$ ise bu diziye **tam dizi** (exact sequence) denir. $0 \to U \xrightarrow{f} V \xrightarrow{g} W \to 0$ biçimindeki bir tam diziye **kısa tam dizi** (short exact sequence) denir.
:::

::: lean def:quo-exact-sequence
:::

Kısa bir tam dizide etiketsiz dönüşümler sıfır dönüşümüdür. $U$ noktasındaki tamlık $\ker f = 0$ olduğunu söyler, yani $f$ birebirdir. $W$ noktasındaki tamlık $\operatorname{im} g = W$ olduğunu söyler, yani $g$ örtendir. $V$ noktasındaki tamlık $\operatorname{im} f = \ker g$ olduğunu söyler. Böylece $V$, $U$'nun bir kopyası olan $f(U)$'yu içerir ve @thm:quo-first-isomorphism gereğince $V/f(U)$ bölüm uzayı $W$'nin bir kopyasıdır.

::: example ex:quo-ses-quotient (Bölüm dizisi)
$V$'nin her $W$ alt uzayı için, $W$'nin $i$ içerme dönüşümü ve $q$ bölüm dönüşümü şu kısa tam diziyi verir:
$$ 0 \to W \xrightarrow{i} V \xrightarrow{q} V/W \to 0 . $$
Her kısa tam dizi, $U \cong f(U)$ ve $W \cong V/f(U)$ izomorfizmaları farkıyla bu diziye benzer.
:::

::: example ex:quo-ses-derivative (Türev alma)
$P_n$, derecesi en çok $n$ olan gerçek polinomların uzayı olsun. $c \mapsto c$ (sabit bir polinom) ve $p \mapsto p'$ ile verilen $0 \to \mathbb{R} \to P_n \to P_{n-1} \to 0$ dizisi tamdır. Türev almanın çekirdeği sabitlerdir ve derecesi en çok $n - 1$ olan her polinomun $P_n$ içinde bir ters türevi vardır.
:::

## Kısa tam diziler parçalanır

::: proposition prop:quo-split (Vektör uzaylarının kısa tam dizileri parçalanır)
$0 \to U \xrightarrow{f} V \xrightarrow{g} W \to 0$ tam olsun. O zaman $g \circ s = \mathrm{id}_W$ olacak şekilde doğrusal bir $s \colon W \to V$ dönüşümü vardır ve $V = f(U) \oplus s(W)$ olur. Özel olarak $V \cong U \times W$ olur.
:::

::: proof
$W$'nin bir $(w_k)$ tabanını seçin (@thm:fld-basis-exists). $g$ örten olduğundan $g(v_k) = w_k$ olacak şekilde $v_k$ vektörlerini seçin ve $s$, $s(w_k) = v_k$ olan doğrusal dönüşüm olsun (@thm:fld-free-on-basis). O zaman $g \circ s$ ile $\mathrm{id}_W$ bir tabanda aynıdır, dolayısıyla ikisi eşittir. Her $v$ için $v = (v - s(g(v))) + s(g(v))$ yazılır. İlk terim $\ker g = f(U)$ içinde yer alır, bu yüzden $V = f(U) + s(W)$ olur. $v$ ikisinde de yer alıyorsa $v = s(w)$ ve $0 = g(v) = w$ olur, yani $v = 0$ ve toplam direkttir (@def:direct-sum-two).
:::

::: lean prop:quo-split
:::

$s$ dönüşümü bir [kesit]{.idx}tir. Tek değildir: $v_k$'lerin her seçimi bir kesit verir ve ortaya çıkan $s(W)$ tümleyenleri, $f(U)$'nun bütün tümleyenleridir. Bölüm uzayının kaçındığı seçim budur.

::: corollary cor:quo-alternating-sum (Bir tam dizide boyutlar)
$0 \to U \to V \to W \to 0$ tam ve $V$ sonlu boyutlu ise $\dim V = \dim U + \dim W$ olur.
:::

::: proof
@prop:quo-split gereğince $V = f(U) \oplus s(W)$ olur. $f$ ve $s$ birebir olduğundan boyutlar toplanır (@thm:dimension-of-sum).
:::

::: lean cor:quo-alternating-sum
:::

@fig:quo-exact-bars içindeki resim, sonucu 2, 5 ve 3 uzunluğunda çubuklarla gösterir. Sonlu boyutlu uzaylardan oluşan daha uzun bir $0 \to V_1 \to \cdots \to V_n \to 0$ tam dizisi için kural $\sum_i (-1)^i \dim V_i = 0$ olur (@exr:quo-alternating-proof). Rank-sıfırlık teoremi, $0 \to \ker T \to V \to \operatorname{im} T \to 0$ durumudur.

::: figure fig:quo-exact-bars {fig=a2-quo-exact-bars width=0.85}
$U = \mathbb{Q}^2$, $V = \mathbb{Q}^5$ ve $W = \mathbb{Q}^3$ olan $0 \to U \to V \to W \to 0$ kısa tam dizisi. $V$'nin çubuğu, $U$'nun bir kopyası olan $\operatorname{im} f = \ker g$ ve $g$'nin $W$ üzerine taşıdığı bir parçaya ayrılır. Yani $5 = 2 + 3$.
:::

::: pitfall pit:quo-groups-do-not-split (Grupların tam dizileri parçalanmak zorunda değildir)
@prop:quo-split tabanları kullanır ve genel olarak yalnızca vektör uzaylarının tabanı vardır. Değişmeli gruplar için, $x \mapsto 2x$ ve 2 modülüne indirgeme ile verilen $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ dizisi tamdır ama parçalanmaz. $\mathbb{Z}/4$ grubunda mertebesi 4 olan bir eleman vardır, $\mathbb{Z}/2 \times \mathbb{Z}/2$ grubunda ise böyle bir eleman yoktur. Cebir ciltleri bu konuya geri döner.
:::

::: check chk:quo-exact-sequences
1. $x \mapsto (x, x)$ ve $(x, y) \mapsto x - y$ ile verilen $0 \to \mathbb{R} \to \mathbb{R}^2 \to \mathbb{R} \to 0$ dizisi tam mıdır?
2. Soru 1'deki $g(x, y) = x - y$ dönüşümü için iki farklı $s$ kesiti verin.
:::
