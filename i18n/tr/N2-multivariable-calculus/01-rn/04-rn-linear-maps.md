---
title: Doğrusal dönüşümler ve normları
source: content/N2-multivariable-calculus/01-rn/04-rn-linear-maps.md
source_hash: "3fdc3065"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de $f$ fonksiyonunun $a$ noktasındaki türevi bir $f'(a)$ sayısıdır ve $x$ değeri $h$ kadar değişince teğet doğru $f'(a) h$ kadar değişir. Bölüm 4, $\mathbb{R}^n$'den $\mathbb{R}^m$'ye giden bir fonksiyon için türevin bir doğrusal dönüşüm olduğunu gösterir. Hataları sınırlamak için o zaman bir doğrusal dönüşümün büyüklüğüne ihtiyaç duyarız: dönüşüm bir vektörü ne kadar uzatabilir? Bu kısım bu büyüklüğü verir ve onu matrisin elemanlarıyla sınırlar.

A1'e göre her $T \colon \mathbb{R}^n \to \mathbb{R}^m$ doğrusal dönüşümü, $j$. sütunu $T(\mathbf{e}_j)$ olan $m \times n$ boyutlu bir $A$ matrisiyle çarpmadır (@thm:matrix-of-map). Dönüşüm ve matrisi için çoğu zaman aynı harfi kullanırız ve $T(\mathbf{x})$ yerine $A\mathbf{x}$ yazarız.

$S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kaymasına bakın. Bu dönüşüm $\mathbf{e}_1$ vektörünü uzunluğu 1 olan $(1, 0)$ vektörüne, $\mathbf{e}_2$ vektörünü uzunluğu $\sqrt 2 \approx 1.414$ olan $(1, 1)$ vektörüne götürür. $(1, 1)/\sqrt 2$ birim vektörü, uzunluğu $\sqrt{5/2} \approx 1.581$ olan $(2, 1)/\sqrt 2$ vektörüne gider. Bazı birim vektörler öbürlerinden daha çok uzar ve en büyük çarpan, aradığımız büyüklüktür. Önce çarpanların sınırlı olduğunu gösterelim.

::: proposition prop:operator-norm-bound (Elemanlardan gelen sınırlar)
$A = (a_{ij})$ bir $m \times n$ matris olsun. $\mathbb{R}^n$'deki her $\mathbf{x}$ için
$$ \lVert A\mathbf{x} \rVert \le \Big( \sum_{i=1}^{m} \sum_{j=1}^{n} a_{ij}^2 \Big)^{1/2} \lVert \mathbf{x} \rVert , $$ {#eq:rn-frobenius-bound}
olur ve her $i$ ve $j$ için $\lVert A\mathbf{x} \rVert \ge |a_{ij}|$ koşulunu sağlayan bir $\mathbf{x}$ birim vektörü vardır.
:::

::: proof
$\mathbf{r}_i$, $A$'nın $i$. satırı olsun. $A\mathbf{x}$ vektörünün $i$. koordinatı $\mathbf{r}_i \cdot \mathbf{x}$'tir ve Cauchy-Schwarz eşitsizliği gereğince $(\mathbf{r}_i \cdot \mathbf{x})^2 \le \lVert \mathbf{r}_i \rVert^2 \lVert \mathbf{x} \rVert^2$ olur. $i$ üzerinden toplamak şunu verir:
$$ \lVert A\mathbf{x} \rVert^2 \le \big( \lVert \mathbf{r}_1 \rVert^2 + \dots + \lVert \mathbf{r}_m \rVert^2 \big) \lVert \mathbf{x} \rVert^2 , $$
ve parantez içindeki toplam, bütün $a_{ij}^2$ sayılarının toplamıdır. İkinci iddia için $\mathbf{x} = \mathbf{e}_j$ alın. O zaman $A\mathbf{e}_j$, $A$'nın $j$. sütunudur ve @eq:rn-coordinate-bound gereğince normu en az, $i$. koordinatının büyüklüğü olan $|a_{ij}|$ kadardır.
:::

::: lean prop:operator-norm-bound
:::

@eq:rn-frobenius-bound içindeki parantezdeki sayı, A1'deki $\lVert A \rVert_F$ Frobenius normudur (@def:frobenius-norm). Yani $\lVert \mathbf{x} \rVert \le 1$ olan $\lVert A\mathbf{x} \rVert$ sayılarının kümesi $\lVert A \rVert_F$ ile üstten sınırlıdır ve $\mathbb{R}$'nin tamlığı gereğince bu kümenin bir supremumu vardır.

::: definition def:operator-norm (Operatör normu)
Bir $T \colon \mathbb{R}^n \to \mathbb{R}^m$ doğrusal dönüşümünün **operatör normu** (operator norm) şu sayıdır:
$$ \lVert T \rVert = \sup \{ \lVert T\mathbf{x} \rVert : \mathbf{x} \in \mathbb{R}^n, \ \lVert \mathbf{x} \rVert \le 1 \} . $$
Bir matrisin operatör normu, onun dönüşümünün operatör normudur.
:::

::: lean def:operator-norm
:::

Her $\mathbf{x} \ne \mathbf{0}$ için $\mathbf{x} / \lVert \mathbf{x} \rVert$ vektörünün normu 1'dir, bu yüzden $\lVert T\mathbf{x} \rVert / \lVert \mathbf{x} \rVert \le \lVert T \rVert$ olur. Bu, en çok kullandığımız eşitsizliği verir:
$$ \lVert T\mathbf{x} \rVert \le \lVert T \rVert \, \lVert \mathbf{x} \rVert \quad \text{her } \mathbf{x} \text{ için, uzay: } \mathbb{R}^n . $$ {#eq:rn-operator-inequality}
Tersine, her $\mathbf{x}$ için $\lVert T\mathbf{x} \rVert \le M \lVert \mathbf{x} \rVert$ ise tanımdaki kümenin her sayısı en çok $M$ olur ve $\lVert T \rVert \le M$ bulunur. Yani $\lVert T \rVert$, @eq:rn-operator-inequality eşitsizliğini doğru kılan en küçük $M$ sayısıdır. @prop:operator-norm-bound gereğince şu sınırlar geçerlidir:
$$ \max_{i, j} |a_{ij}| \le \lVert A \rVert \le \lVert A \rVert_F . $$ {#eq:rn-entry-bounds}

A1 aynı sayıyı supremum yerine bir maksimumla tanımlamıştı: bu sayı spektral normdur (@def:spectral-norm) ve @thm:norm-sigma gereğince $A$'nın en büyük tekil değeri $\sigma_1$'dir. İki tanım aynı sayıyı verir, çünkü A1, en büyük çarpan olan $\sigma_1$'e bir birim vektörde ulaşıldığını gösterir. Bizim ihtiyaçlarımız için @eq:rn-entry-bounds sınırları çoğu zaman yeterlidir ve bu sınırlar tekil değerlere gerek duymaz.

::: example ex:rn-shear-norm (Kaymanın normu)
Yukarıdaki $S$ kayması için $S^{\mathsf T} S = \begin{bmatrix} 1 & 1 \\ 1 & 2 \end{bmatrix}$ matrisinin özdeğerleri $(3 \pm \sqrt 5)/2$'dir. Yani $\lVert S \rVert = \sigma_1 = \sqrt{(3 + \sqrt 5)/2} = (1 + \sqrt 5)/2 \approx 1.618$ olur; bu, altın orandır. $\big((1 + \sqrt 5)/2\big)^2 = (3 + \sqrt 5)/2$ olduğunu kontrol edebilirsiniz. @eq:rn-entry-bounds sınırları $1 \le \lVert S \rVert \le \sqrt 3 \approx 1.732$ verir. @fig:rn-operator-norm içindeki resim, birim çemberin görüntüsünü gösterir: en uzun yarıçapı $\lVert S \rVert$ olan bir elips.
:::

::: figure fig:rn-operator-norm {fig=n2-operator-norm width=0.8}
$S$ kayması birim çemberi (a) bir elipse (b) götürür. $\mathbf{u}$ birim vektörü, elipsin en uzun yarıçapı olan $S\mathbf{u}$ vektörüne gider ve bu yarıçapın uzunluğu $\lVert S \rVert = (1 + \sqrt 5)/2 \approx 1.618$ operatör normudur. $\det S = 1$ olduğu için en kısa yarıçapın uzunluğu $1/\lVert S \rVert \approx 0.618$'dir.
:::

::: proposition prop:rn-operator-norm-rules (Operatör normunun kuralları)
$S$ ve $T$, $\mathbb{R}^n$'den $\mathbb{R}^m$'ye giden doğrusal dönüşümler, $R$, $\mathbb{R}^m$'den $\mathbb{R}^p$'ye giden bir doğrusal dönüşüm ve $c$ bir sayı olsun. O zaman:

1. $\lVert T \rVert \ge 0$ olur ve $\lVert T \rVert = 0$ yalnızca $T = 0$ olduğunda geçerlidir;
2. $\lVert cT \rVert = |c| \, \lVert T \rVert$;
3. $\lVert S + T \rVert \le \lVert S \rVert + \lVert T \rVert$;
4. $\lVert R \circ T \rVert \le \lVert R \rVert \, \lVert T \rVert$.
:::

::: proof
$\lVert T \rVert = 0$ ise @eq:rn-operator-inequality gereğince her $\mathbf{x}$ için $T\mathbf{x} = \mathbf{0}$ olur, yani $T = 0$. Madde 2 geçerlidir, çünkü her $\mathbf{x}$ için $\lVert cT\mathbf{x} \rVert = |c| \, \lVert T\mathbf{x} \rVert$ olur. Madde 3 için $\lVert (S + T)\mathbf{x} \rVert \le \lVert S\mathbf{x} \rVert + \lVert T\mathbf{x} \rVert \le (\lVert S \rVert + \lVert T \rVert) \lVert \mathbf{x} \rVert$ olur ve @eq:rn-operator-inequality eşitsizliğinden sonraki ters yön notu iddiayı verir. Madde 4 için @eq:rn-operator-inequality eşitsizliğini iki kez uygulayın: $\lVert R(T\mathbf{x}) \rVert \le \lVert R \rVert \, \lVert T\mathbf{x} \rVert \le \lVert R \rVert \, \lVert T \rVert \, \lVert \mathbf{x} \rVert$.
:::

::: lean prop:rn-operator-norm-rules
:::

Madde 1, 2 ve 3, operatör normunun $\mathbb{R}^{mn}$ uzayını oluşturan $m \times n$ matrisler üzerinde bir norm olduğunu söyler. @thm:norms-equivalent gereğince bu norm oradaki her norma denktir ve @eq:rn-entry-bounds, elemanların maksimum normu ve Frobenius normu için sabitleri verir. Madde 4'ün $\mathbb{R}^{mn}$ uzayının çoğu normunda bir benzeri yoktur ve operatör normunu tercih etmenin nedeni budur: Bölüm 5, bir bileşkenin türevini sınırlamak için onu kullanır.

## Doğrusal dönüşümler süreklidir

::: proposition prop:linear-maps-continuous (Doğrusal dönüşümler süreklidir)
$T \colon \mathbb{R}^n \to \mathbb{R}^m$ doğrusal olsun. O zaman
$$ \lVert T\mathbf{x} - T\mathbf{y} \rVert \le \lVert T \rVert \, \lVert \mathbf{x} - \mathbf{y} \rVert \quad \text{her } \mathbf{x}, \mathbf{y} \text{ için, uzay: } \mathbb{R}^n . $$
Özellikle $\lVert \mathbf{x}_k - \mathbf{a} \rVert \to 0$ ise $\lVert T\mathbf{x}_k - T\mathbf{a} \rVert \to 0$ olur.
:::

::: proof
Doğrusallık gereğince $T\mathbf{x} - T\mathbf{y} = T(\mathbf{x} - \mathbf{y})$ olur ve @eq:rn-operator-inequality bunun normunu sınırlar. İkinci iddia sıkıştırma teoremiyle (@thm:squeeze) çıkar.
:::

::: lean prop:linear-maps-continuous
:::

Sabit bir $L$ için $\lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ koşulunu sağlayan bir fonksiyona $L$ sabitiyle [Lipschitz]{.idx} denir. Yani her doğrusal dönüşüm $\lVert T \rVert$ sabitiyle Lipschitz'tir. Bölüm 2'nin diliyle bu dönüşüm süreklidir, hatta düzgün süreklidir: $T \ne 0$ olduğunda her $\varepsilon > 0$ için $\delta = \varepsilon / \lVert T \rVert$ sayısı bütün noktalarda aynı anda işe yarar. Sonsuz boyutlu uzaylarda bir doğrusal dönüşüm sürekli olmayabilir ve bu, $\mathbb{R}^n$'nin sonlu boyutunun işimize yaradığı bir yer daha olur.

::: pitfall
En büyük eleman operatör normu değildir. Bütün elemanları 1 olan $n \times n$ boyutlu $J$ matrisinin en büyük elemanı 1'dir, ama $J(1, \dots, 1) = (n, \dots, n)$ olduğundan $\lVert J \rVert \ge \lVert (n, \dots, n) \rVert / \lVert (1, \dots, 1) \rVert = n$ olur. Burada Frobenius normu da $n$'dir, bu yüzden $\lVert J \rVert = n$ bulunur. Elemanları küçük bir matris, çok sayıda elemanı varsa bir vektörü büyük bir çarpanla uzatabilir.
:::

::: check chk:rn-linear-maps
1. $A = \begin{bmatrix} 3 & 0 \\ 0 & -5 \end{bmatrix}$ için ve düzlemin bir dönmesi için $\lVert A \rVert$ değerini hesaplayın.
2. $A = \begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ için @eq:rn-entry-bounds ile $\lVert A \rVert$ değerini alttan ve üstten sınırlayın ve $\lVert A \rVert = 3$ ile karşılaştırın.
3. $\lVert T \rVert = 2$ olsun. $\lVert \mathbf{x} - \mathbf{y} \rVert \le 0.01$ olduğunda $\lVert T\mathbf{x} - T\mathbf{y} \rVert$ değerini sınırlayın.
:::
