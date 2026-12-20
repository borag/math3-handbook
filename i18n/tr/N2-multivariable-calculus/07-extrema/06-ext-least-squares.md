---
title: En küçük kareler
source: content/N2-multivariable-calculus/07-extrema/06-ext-least-squares.md
source_hash: "1866b0ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, denklem sayısı bilinmeyen sayısından fazla olan $A\mathbf{x} = \mathbf{b}$ sistemini en küçük kareler anlamında çözdü (@def:least-squares-solution). Bir en küçük kareler çözümü $\lVert A\mathbf{x} - \mathbf{b} \rVert$ hatasını olabildiğince küçük yapar. A1 bunu ortogonal izdüşümlerle buldu ve $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$ normal denklemlerine ulaştı (@thm:normal-equations). Burada aynı denklemleri kalkülüsle buluruz: $n$ değişkenli bir fonksiyonun kritik noktaları olarak.

## Fonksiyon olarak hata

$A$, $m \times n$ boyutlu bir matris ve $\mathbf{b} \in \mathbb{R}^m$ olsun. Hatanın karesi şudur:
$$ E(\mathbf{x}) = \lVert A\mathbf{x} - \mathbf{b} \rVert^2 = \sum_{i=1}^{m} \big( (A\mathbf{x})_i - b_i \big)^2 , \qquad \mathbf{x} \in \mathbb{R}^n . $$
Bu, $\mathbf{x}$'in koordinatlarında ikinci dereceden bir polinomdur. Her $\mathbf{x}$ ve $\mathbf{h}$ için $A(\mathbf{x} + \mathbf{h}) - \mathbf{b}$ vektörü, $A\mathbf{x} - \mathbf{b}$ ile $A\mathbf{h}$ vektörlerinin toplamıdır, dolayısıyla şu olur:
$$ E(\mathbf{x} + \mathbf{h}) = E(\mathbf{x}) + 2 \, \mathbf{h}^{\mathsf T} A^{\mathsf T} (A\mathbf{x} - \mathbf{b}) + \lVert A\mathbf{h} \rVert^2 . $$ {#eq:ext-lsq-expansion}
Ortadaki terim $\mathbf{h}$'de doğrusaldır. Sondaki terim ise @eq:rn-frobenius-bound gereğince en çok $\lVert A \rVert_F^2 \lVert \mathbf{h} \rVert^2$ kadardır. Yani ortadaki terim türevdir, son terim de ikinci mertebeden terimdir:
$$ \nabla E(\mathbf{x}) = 2 A^{\mathsf T} (A\mathbf{x} - \mathbf{b}), \qquad H_E(\mathbf{x}) = 2 A^{\mathsf T} A . $$ {#eq:ext-lsq-gradient}
$E$'nin kritik noktaları, $A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}\mathbf{b}$ denkleminin, yani normal denklemlerin çözümleridir.

::: proposition prop:least-squares-minimum (En küçük kareler bir minimum olarak)
$A$, $m \times n$ boyutlu bir matris olsun, $\mathbf{b} \in \mathbb{R}^m$ olsun ve $E(\mathbf{x}) = \lVert A\mathbf{x} - \mathbf{b} \rVert^2$ olsun.

1. Bir $\hat{\mathbf{x}}$ noktası, ancak ve ancak $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$ ise $E$'nin bir global minimum noktasıdır.
2. $A$'nın sütunları bağımsızsa $A^{\mathsf T}A$ pozitif tanımlıdır ve $\hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1} A^{\mathsf T}\mathbf{b}$, $E$'nin tek minimum noktasıdır.
:::

::: proof
1. $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$ olsun. O zaman @eq:ext-lsq-expansion içindeki ortadaki terim $\hat{\mathbf{x}}$ noktasında sıfırdır ve şu olur:
$$ E(\hat{\mathbf{x}} + \mathbf{h}) = E(\hat{\mathbf{x}}) + \lVert A\mathbf{h} \rVert^2 \ge E(\hat{\mathbf{x}}) \qquad \text{şu değerlerin her biri için: } \mathbf{h} . $$
Yani $\hat{\mathbf{x}}$ bir global minimum noktasıdır. Tersine, $E$'nin $\mathbb{R}^n$ üzerindeki bir global minimum noktası @thm:fermat-rn gereğince kritik noktadır. Dolayısıyla $\nabla E(\hat{\mathbf{x}}) = \mathbf{0}$ olur ve bu, @eq:ext-lsq-gradient gereğince normal denklemlerdir.
2. $A$'nın sütunları bağımsızsa $\mathbf{h} \ne \mathbf{0}$ için $A\mathbf{h} \ne \mathbf{0}$ olur. Bu yüzden $\mathbf{h}^{\mathsf T}A^{\mathsf T}A\mathbf{h} = \lVert A\mathbf{h} \rVert^2 > 0$ ve $A^{\mathsf T}A$ pozitif tanımlıdır. O zaman tersinirdir (@thm:ata-invertible) ve normal denklemlerin tek bir çözümü vardır. 1. maddedeki eşitlik gereğince $\mathbf{h} \ne \mathbf{0}$ için $E(\hat{\mathbf{x}} + \mathbf{h}) > E(\hat{\mathbf{x}})$ olur, yani en küçük değeri başka hiçbir nokta vermez.
:::

::: lean prop:least-squares-minimum
:::

İspat ikinci türev testini kullanmaz. İkinci dereceden bir polinom için Taylor formülü kesindir ve @eq:ext-lsq-expansion bütün fonksiyonu bir kerede gösterir. $2A^{\mathsf T}A$ Hesse matrisi her $A$ için pozitif yarı tanımlıdır. @sec:ext-convex kısmının diliyle bu, $E$'nin dışbükey olduğu anlamına gelir ve her kritik noktanın neden bir global minimum olduğunu açıklar.

## Bir düzlem uydurmak

::: example ex:ext-lsq-plane (Dokuz noktadan geçen en iyi düzlem)
$\{0, 1, 2\}^2$ ızgarasının $(x_i, y_i)$ noktalarında dokuz $z_i$ ölçümü alınmıştır:

| $(x, y)$ | $(0,0)$ | $(1,0)$ | $(2,0)$ | $(0,1)$ | $(1,1)$ | $(2,1)$ | $(0,2)$ | $(1,2)$ | $(2,2)$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $z$ | 1 | 2 | 4 | 2 | 3 | 5 | 4 | 5 | 7 |

Düşey hataların kareleri toplamı şudur:
$$ E(c_0, c_1, c_2) = \sum_{i=1}^{9} (c_0 + c_1 x_i + c_2 y_i - z_i)^2 $$
Bu toplamı en küçük yapan $z = c_0 + c_1 x + c_2 y$ düzlemini arıyoruz. $A$ matrisinin satırları $(1, x_i, y_i)$ biçimindedir. Izgara üzerinde $x$ de $y$ de $0, 1, 2$ değerlerini üçer kez alır, bu yüzden $\sum x_i = \sum y_i = 9$, $\sum x_i^2 = \sum y_i^2 = 15$ ve $\sum x_i y_i = 3 \cdot 3 = 9$ olur. Veriler $\sum z_i = 33$ ve $\sum x_i z_i = \sum y_i z_i = 42$ verir. Normal denklemler şunlardır:
$$ \begin{bmatrix} 9 & 9 & 9 \\ 9 & 15 & 9 \\ 9 & 9 & 15 \end{bmatrix} \begin{bmatrix} c_0 \\ c_1 \\ c_2 \end{bmatrix} = \begin{bmatrix} 33 \\ 42 \\ 42 \end{bmatrix} . $$
Birinci satırı ikinci ve üçüncü satırdan çıkarın: $6c_1 = 9$ ve $6c_2 = 9$, yani $c_1 = c_2 = \tfrac32$. Sonra $9c_0 = 33 - 27$ eşitliğinden $c_0 = \tfrac23$ bulunur. En iyi düzlem şudur:
$$ z = \tfrac23 + \tfrac32 x + \tfrac32 y . $$
$z_i - (\tfrac23 + \tfrac32 x_i + \tfrac32 y_i)$ hataları dört köşede $\tfrac13$, kenarların dört orta noktasında $-\tfrac16$ ve merkezde $-\tfrac23$'tür. Toplamları 0'dır ve en küçük değer $E = 4 \cdot \tfrac19 + 4 \cdot \tfrac{1}{36} + \tfrac49 = 1$ olur. $A^{\mathsf T}A$ matrisinin öncü minörleri $9$, $54$ ve $324$'tür, yani matris pozitif tanımlıdır ve en iyi düzlem tektir. @fig:ext-least-squares-plane içindeki resim noktaları ve düzlemi gösterir.
:::

::: figure fig:ext-least-squares-plane {fig=n2-least-squares-plane width=0.7}
Dokuz veri noktası ve $z = \tfrac23 + \tfrac32 x + \tfrac32 y$ en iyi düzlemi. Düşey doğru parçaları hatalardır. Dört köşe düzlemin $\tfrac13$ üstünde, diğer beş nokta düzlemin altındadır ve içi boş noktalarla gösterilmiştir. Hataların kareleri toplamı 1'dir ve bu, bir düzlem için mümkün olan en küçük değerdir.
:::

A1 bir doğruyu $(t_i, y_i)$ noktalarına aynı biçimde uydurur (@prop:regression-line). @exr:ext-least-squares-line alıştırmasında bu doğruyu kalkülüsle bulmanız istenir.

::: check chk:ext-least-squares
$y_1, \dots, y_m$ sayılar olsun. Hangi $c$ sayısı $E(c) = \sum_{i=1}^{m} (c - y_i)^2$ ifadesini en küçük yapar? Bu problemin $A$ matrisi ve $\mathbf{b}$ vektörü nedir?
:::
