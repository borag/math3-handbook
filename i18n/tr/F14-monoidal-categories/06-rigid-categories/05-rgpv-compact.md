---
title: Kompakt kapalı kategoriler
source: content/F14-monoidal-categories/06-rigid-categories/05-rgpv-compact.md
source_hash: "9c0af8a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Vektör uzayları için iki çarpanın takası bir sol duali bir sağ duale götürür. Bir örgü genel olarak ne yapar?

## Dualler ve bir örgü

::: proposition prop:rgpv-braided-duals (Örgülü bir kategoride bir dual yeterlidir)
$X$'in, bir örgülü monoidal kategoride bir $X^*$ sol duali olsun. O zaman $X^*$, şu morfizmalarla aynı zamanda $X$'in bir sağ dualidir:
$$ \operatorname{ev}'_X = \operatorname{ev}_X \circ \sigma_{X, X^*} \colon X \otimes X^* \to I , \qquad \operatorname{coev}'_X = \sigma_{X^*, X}^{-1} \circ \operatorname{coev}_X \colon I \to X^* \otimes X . $$ {#eq:rgpv-braided-duals}
:::

::: proof
$c = \operatorname{coev}'_X$ yazın. $(\operatorname{ev}'_X \otimes 1_X) \circ (1_X \otimes c) = 1_X$ olduğunu göstermeliyiz. $\sigma$'nın doğallığı ve @prop:brcr-unit gereğince bir ip $c$ dönüşünün ötesine ve $\operatorname{ev}_X$ dönüşünün ötesine geçebilir. Altıgenlerle bu şunu söyler:
$$ (1_{X^*} \otimes \sigma_{X, X}) \circ (\sigma_{X, X^*} \otimes 1_X) \circ (1_X \otimes c) = c \otimes 1_X , $$
$$ (1_X \otimes \operatorname{ev}_X) \circ (\sigma_{X^*, X} \otimes 1_X) \circ (1_{X^*} \otimes \sigma_{X, X}) = \operatorname{ev}_X \otimes 1_X . $$
Birinci eşitliği $(\sigma_{X, X^*} \otimes 1_X)(1_X \otimes c)$ için çözer ve sonra ikincisini kullanırız:
$$ (\operatorname{ev}'_X \otimes 1_X) (1_X \otimes c) = (\operatorname{ev}_X \otimes 1_X) (1_{X^*} \otimes \sigma_{X, X}^{-1}) (c \otimes 1_X) = (1_X \otimes \operatorname{ev}_X) (\sigma_{X^*, X} c \otimes 1_X) . $$
$\sigma_{X^*, X} \circ c = \operatorname{coev}_X$ olduğundan bu, @eq:rgpv-zigzag gereğince $1_X$'tir. Öbür eşitlik için $X^*$'ın bir ipini iki dönüşün ötesine geçiririz. Aynı şekilde
$$ (1_{X^*} \otimes \operatorname{ev}'_X) (c \otimes 1_{X^*}) = (1_{X^*} \otimes \operatorname{ev}_X) (\sigma_{X^*, X^*}^{-1} \otimes 1_X) (1_{X^*} \otimes c) = (\operatorname{ev}_X \otimes 1_{X^*}) (1_{X^*} \otimes \sigma_{X^*, X} c) = 1_{X^*} . $$
:::

Demek ki her nesnesinin bir sol duali olan örgülü bir kategori rijittir. $\operatorname{ev}'_X$ ve $\operatorname{coev}'_X$ morfizmaları örgüye bağlıdır. @exr:brcr-inverse-braiding içindeki $\bar\sigma_{A, B} = \sigma_{B, A}^{-1}$ örgüsü genel olarak başkalarını verir. Bir simetri için iki seçim aynıdır.

::: definition def:rgpv-compact (Kompakt kapalı kategori)
Bir **kompakt kapalı kategori** (compact closed category), her nesnesinin bir sol duali olan bir simetrik monoidal kategoridir.
:::

Önerme gereğince bir kompakt kapalı kategori rijittir ve $\operatorname{ev}'_X = \operatorname{ev}_X \circ \sigma_{X, X^*}$ ile $\operatorname{coev}'_X = \sigma_{X, X^*} \circ \operatorname{coev}_X$ olur. Örnekler, $\mathsf{Vect}_K$'nin ve $\mathsf{sVect}_K$'nin sonlu boyutlu nesneleri, değişmeli bir halka üzerindeki sonlu üreteçli projektif modüller, $\operatorname{Rep}_K(G)$ ve $\mathsf{Rel}$'dir.

## Işınlama

Bir kuantum biti, $H = \mathbb{C}^2$ içinde bir birim vektördür. Alice'in, kendisinin bilmediği bir $v$ kuantum biti var. Bob'a yalnızca iki sıradan bit gönderebiliyorsa onu Bob'a verebilir mi? $\frac{1}{\sqrt{2}} (e_1 \otimes e_1 + e_2 \otimes e_2)$ durumundaki bir parçacık çiftini paylaşıyorlarsa verebilir. Bu vektör, bir çarpan farkıyla, bir kodeğerlendirmedir.

Kuantum mekaniğinin bir kuralına ihtiyacımız var. $b_1, \dots, b_m$ bir $E$ uzayının bir ortonormal tabanı ve $s = \sum_k b_k \otimes s_k \in E \otimes H$ birim vektörü iki sistemin durumu olsun. Birinci sistemin bu tabanda bir ölçümü, $\lVert s_k \rVert^2$ olasılıkla $k$ sonucunu verir ve o zaman ikinci sistemin durumu $s_k / \lVert s_k \rVert$ olur. İç çarpımlar ikinci değişkende doğrusaldır ve $U^\dagger$, $U$'nun eşleniğidir.

::: proposition prop:rgpv-teleportation (Işınlama)
$H$, iç çarpımı ve bir $e_1, \dots, e_d$ ortonormal tabanı olan, boyutu $d$ olan karmaşık bir uzay ve $\Omega = \sum_j e_j \otimes e_j \in H \otimes H$ olsun.

1. Bir $U \colon H \to H$ doğrusal dönüşümü için $\varepsilon_U \colon H \otimes H \to \mathbb{C}$, $\varepsilon_U(x) = \langle (U \otimes 1) \Omega, x \rangle$ olsun. O zaman
$$ (\varepsilon_U \otimes 1_H)(v \otimes \Omega) = U^\dagger v \qquad (v \in H) . $$ {#eq:rgpv-teleportation}
2. $U_1, \dots, U_{d^2}$, $k \neq l$ için $\operatorname{Tr}(U_k^\dagger U_l) = 0$ olan üniter dönüşümler olsun. O zaman $b_k = \frac{1}{\sqrt{d}} (U_k \otimes 1) \Omega$ vektörleri $H \otimes H$'nin bir ortonormal tabanını oluşturur. $\lVert v \rVert = 1$ olsun ve $v \otimes \frac{1}{\sqrt{d}} \Omega$ durumunun ilk iki çarpanını $b_k$ tabanında ölçün. Her $k$ sonucunun olasılığı $\frac{1}{d^2}$'dir. Sonuç $k$ ise ve üçüncü çarpana $U_k$'yi uygularsak o çarpanın durumu $v$ olur.
:::

::: proof
*Madde 1.* Her $j$ için $\varepsilon_U(v \otimes e_j) = \sum_i \langle U e_i, v \rangle \langle e_i, e_j \rangle = \langle U e_j, v \rangle = \langle e_j, U^\dagger v \rangle$ olur. Demek ki sol taraf $\sum_j \langle e_j, U^\dagger v \rangle \, e_j = U^\dagger v$'dir.

*Madde 2.* $\langle b_k, b_l \rangle = \frac{1}{d} \sum_i \langle U_k e_i, U_l e_i \rangle = \frac{1}{d} \operatorname{Tr}(U_k^\dagger U_l)$ olur. Bu, $k \neq l$ için $0$, $k = l$ için $1$'dir. Demek ki $d^2$ tane $b_k$ vektörü bir ortonormal taban oluşturur. Madde 1 gereğince
$$ v \otimes \tfrac{1}{\sqrt{d}} \Omega = \sum_k b_k \otimes s_k , \qquad s_k = \tfrac{1}{\sqrt{d}} \cdot \tfrac{1}{\sqrt{d}} \, (\varepsilon_{U_k} \otimes 1)(v \otimes \Omega) = \tfrac{1}{d} \, U_k^\dagger v . $$
$U_k^\dagger$ üniter olduğundan $\lVert s_k \rVert^2 = \frac{1}{d^2}$ olur. $k$ sonucundan sonraki durum $U_k^\dagger v$'dir ve $U_k U_k^\dagger v = v$ olur.
:::

$U = 1$ için @eq:rgpv-teleportation eşitliği bir zikzak denklemidir: $H$, $\varepsilon_1$ ve $1 \mapsto \Omega$ ile kendisinin sağ dualidir. İpi çekip düzleştirdiğimizde bükülmüş ip üzerindeki $U$ kutusu $U^\dagger$ olur ve Bob'un $U$ kutusu ile birbirini götürür (@fig:rgpv-teleportation).

::: figure fig:rgpv-teleportation {fig=f14-rgpv-teleportation width=0.95}
Bir tek ip olarak ışınlama. Alice'in $v$ durumu solda yukarıdan gelir. Üstteki dönüş paylaşılan çifttir, alttaki dönüş ise Alice'in, sonucu $k$ olan ölçümüdür. Bu ölçüm $U_k^\dagger$ kutusunu katar. Bob sağda $U_k$ kutusunu uygular. İp çekilip düzleştirilir ve iki kutu birbirini götürür.
:::

::: example ex:rgpv-qubit (Bir kuantum biti)
$d = 2$ için Pauli'nin dört matrisini alın:
$$ U_1 = \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} , \quad U_2 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} , \quad U_3 = \begin{pmatrix} 0 & -i \\ i & 0 \end{pmatrix} , \quad U_4 = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix} . $$
Bunlar üniterdir ve $k \neq l$ için $\operatorname{Tr}(U_k^\dagger U_l) = 0$ olur. $v = \frac{3}{5} e_1 + \frac{4}{5} e_2$ olsun. Dört $s_k$ vektörü şunlardır:
$$ \tfrac{1}{2} (\tfrac{3}{5} e_1 + \tfrac{4}{5} e_2) , \quad \tfrac{1}{2} (\tfrac{4}{5} e_1 + \tfrac{3}{5} e_2) , \quad \tfrac{i}{2} (- \tfrac{4}{5} e_1 + \tfrac{3}{5} e_2) , \quad \tfrac{1}{2} (\tfrac{3}{5} e_1 - \tfrac{4}{5} e_2) . $$
Her birinin uzunluğunun karesi $\frac{1}{4}$'tür. Demek ki $k$ sonucu $v$ hakkında hiçbir şey söylemez ve Bob'un kutusunu seçmek için $k$'nin iki bitine ihtiyacı vardır.
:::

## Serbest kompakt kapalı kategori

Bükülen ve çaprazlanan ipler her kompakt kapalı kategorinin morfizmalarını verir. Hangi resimler eşittir? Kelly ve Laplaza, bir $\mathcal{A}$ kategorisinin serbestçe ürettiği kompakt kapalı kategoriyi betimledi [@kellylaplaza1980]. Denklik farkıyla, nesneleri $\mathcal{A}$'nın nesneleri ve onların formel dualleri üzerindeki sözcüklerdir. Bir morfizma iki şeyle verilir: her ip üzerinde $\mathcal{A}$'nın bir morfizması olmak üzere, iki sözcüğün uçlarını ikişer ikişer birleştirmenin bir yolu ve kapalı ilmeklerin sonlu bir ailesi. Bir ilmek $\mathcal{A}$'nın bir endomorfizmasını taşır ve $g f$ ile $f g$ aynı ilmeği verir. Demek ki iki resmin değerleri bütün kompakt kapalı kategorilerde ancak ve ancak aynı uçları aynı etiketlerle birleştiriyorlarsa ve ilmekleri aynıysa eşittir. İspat makalededir.

::: check chk:rgpv-compact
1. @prop:rgpv-teleportation ispatının hangi adımı sonsuz boyutlu bir $H$ uzayı için bozulur?
2. $K$ bir cisim olsun. $\mathsf{sVect}_K$'nin her nesnesi duallenebilir midir? Paritesi tek olan bir doğrunun duali hangi nesnedir?
3. Yalnızca birim morfizması olan bir tek nesne üzerindeki serbest kompakt kapalı kategoride $I \to I$ morfizmaları nelerdir?
:::
