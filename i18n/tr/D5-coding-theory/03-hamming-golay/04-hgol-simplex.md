---
title: "Simpleks kodları"
source: content/D5-coding-theory/03-hamming-golay/04-hgol-simplex.md
source_hash: "8be9c99f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hamming kodunun çok kelimesi ve küçük bir uzaklığı vardır. Dualinin az kelimesi ve büyük bir uzaklığı vardır.

::: definition def:hgol-simplex (Simpleks kodu)
$r \ge 2$ olsun. $\operatorname{Ham}(r, q)$ kodunun dual koduna, $\mathbb{F}_q$ üzerinde boyutu $r$ olan **simpleks kodu** (simplex code) denir.
:::

::: lean def:hgol-simplex
:::

@thm:lcod-dual-dimension gereğince Hamming kodunun $H$ denetim matrisi, simpleks kodunun bir üreteç matrisidir. Demek ki kod kelimeleri, $a \in \mathbb{F}_q^r$ olmak üzere $aH = (a \cdot h_1, \dots, a \cdot h_n)$ kelimeleridir. Orantılı vektörlerin her sınıfı için bir harf vardır.

::: theorem thm:hgol-simplex-weights (Bütün ağırlıklar eşittir) {lean="none: needs a count of the projective points outside a hyperplane for the row space; the proof is long"}
$r \ge 2$ için, $\mathbb{F}_q$ üzerinde boyutu $r$ olan simpleks kodu, $n = (q^r - 1)/(q - 1)$ olmak üzere, bir $[n, r, q^{r-1}]_q$ kodudur. Sıfırdan farklı her kod kelimesinin ağırlığı $q^{r-1}$'dir ve farklı herhangi iki kod kelimesinin uzaklığı $q^{r-1}$'dir.
:::

::: proof
$a \ne 0$ olsun. $aH$'nin ağırlığı, $a \cdot h_j \ne 0$ olan $h_j$ sütunlarının sayısıdır. $a \cdot v = 0$ olan $v \in \mathbb{F}_q^r$ vektörleri, boyutu $r - 1$ olan bir alt uzay oluşturur. Demek ki $a \cdot v \ne 0$ olan $q^r - q^{r-1} = q^{r-1}(q - 1)$ tane $v$ vektörü vardır. Bunların hiçbiri sıfır değildir ve $v$ ile birlikte $v$'nin sıfırdan farklı her katı da bu özelliği taşır. Demek ki bunlar, her birinde $q - 1$ vektör olan $q^{r-1}$ tam sınıf oluşturur. Her sınıfın $H$'de tek bir sütunu vardır, dolayısıyla ağırlık $q^{r-1}$'dir.

$H$'nin rankı $r$'dir, dolayısıyla boyut $r$'dir. İki kod kelimesinin uzaklığı, sıfırdan farklı bir kod kelimesi olan farklarının ağırlığıdır.
:::

Farklı herhangi iki kelimesi arasındaki uzaklık hep aynı olan bir koda eş uzaklıklı denir.

::: example ex:hgol-simplex-seven ([7,3,4] simpleks kodu)
$q = 2$ ve $r = 3$ için @eq:hamming-matrix matrisinin satırları, @fig:hgol-simplex içindeki sekiz kelimeyi üretir. @ex:lcod-dual-pairs örneğinin bulduğu gibi, bunların yedisinin ağırlığı 4'tür. Sıfırdan farklı her kelimenin üç 0'ı, @fig:hgol-lines içindeki bir üçlünün konumlarındadır, çünkü $a \cdot v = 0$ olan $v \ne 0$ vektörleri, toplamı 0 olan üç vektördür.
:::

::: figure fig:hgol-simplex {fig=d5-hgol-simplex width=0.9}
$[7, 3, 4]$ simpleks kodunun sekiz kelimesi. Koyu bir hücre 1'dir. Sağda uzaklıklarının tablosu: köşegende 0, farklı kelimelerin her ikilisi için 4.
:::

Ad geometriden gelir. $q = 2$ için her kod kelimesini, $\mathbb{R}^n$'nin koordinatları 0 ve 1 olan bir noktası olarak okuyun. $2^{r-1}$ konumda farklı olan iki kelime, aralarındaki Öklid uzaklığı $\sqrt{2^{r-1}}$ olan noktalardır. Demek ki $2^r = n + 1$ kod kelimesi, $\mathbb{R}^n$'de aralarındaki bütün uzaklıklar eşit olan noktalardır. Bunlar düzgün bir simpleksin köşeleridir. $n = 3$ için $000$, $110$, $101$, $011$ kelimeleri bir küpün dört köşesidir ve düzgün bir dörtyüzlü oluşturur.

## Birbirinden uzak az kelime

Simpleks kodunun göreli uzaklığı $q^{r-1}(q - 1)/(q^r - 1)$'dir; bu, $1 - 1/q$'dan biraz büyüktür. İkili kodlar için bu, $1/2$'den biraz büyüktür. @exr:lcod-half-weights gereğince bir ikili $[n, k, d]$ kodu için $d \le n 2^{k-1}/(2^k - 1)$ olur. İkili simpleks kodlarında eşitlik vardır.

Bunun bedeli, 0'a yakınsayan $r/n$ oranıdır. $r = 7$ için simpleks kodu bir $[127, 7, 64]$ kodudur. 31 hatayı düzeltir ve 127 bitte 7 bit gönderir. Duali $[127, 120, 3]$ Hamming kodudur. Bölüm 10, bir kodun ağırlıklarının dualinin ağırlıklarını nasıl belirlediğini gösterir ve böylece Hamming kodlarının ağırlıklarını bulur.

::: check chk:hgol-simplex
1. $\mathbb{F}_3$ üzerinde boyutu 3 olan simpleks kodunun parametrelerini verin. Kaç hatayı düzeltir?
2. $\mathbb{F}_3$ üzerinde $a = 11$ ve $10$, $01$, $11$, $21$ sütunları için $aH$ kelimesinin ağırlığını bulun ve teoremle karşılaştırın.
3. $[7, 3, 4]$ simpleks kodunun bir konumunu silin. Yeni kodun parametreleri nedir ve bu kod eş uzaklıklı mıdır?
:::
