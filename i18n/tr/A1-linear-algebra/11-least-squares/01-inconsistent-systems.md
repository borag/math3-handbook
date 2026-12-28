---
title: Ax = b'nin çözümü olmadığında
source: content/A1-linear-algebra/11-least-squares/01-inconsistent-systems.md
source_hash: "da358941"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir öğrenci bir masanın uzunluğunu üç kez ölçüyor ve 5.1, 4.9 ve 5.3 desimetre okuyor. Bilinmeyen uzunluk $x$ üç denklemi sağlamalıdır: $x = 5.1$, $x = 4.9$ ve $x = 5.3$. Hiçbir sayı üçünü birden sağlamaz. Yine de öğrencinin aklında iyi bir cevap vardır: ortalama $5.1$. Bu kısım, ortalamanın hangi anlamda en iyi cevap olduğunu söyler ve aynı fikri her $A\mathbf{x} = \mathbf{b}$ sistemi için işletir.

## Çok fazla denklem

Düzlemdeki $(0, 1)$, $(1, 2)$, $(2, 2)$ ve $(3, 4)$ noktaları hemen hemen bir doğru üzerindedir. Hepsinden geçen bir $y = c + dt$ doğrusu, $c$ ve $d$ bilinmeyenleri için dört denklemi sağlardı:
$$ \begin{aligned} c &= 1 \\ c + d &= 2 \\ c + 2d &= 2 \\ c + 3d &= 4 \end{aligned} \qquad\text{ya da}\qquad \begin{bmatrix} 1 & 0 \\ 1 & 1 \\ 1 & 2 \\ 1 & 3 \end{bmatrix} \begin{bmatrix} c \\ d \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \\ 2 \\ 4 \end{bmatrix} . $$ {#eq:lsq-four-points}
İlk iki denklem $c = 1$ ve $d = 1$ verir, sonra üçüncü denklem $1 + 2 = 2$ der ve bu yanlıştır. Demek ki sistemin çözümü yoktur: $\mathbf{b} = (1, 2, 2, 4)$ vektörü, $4 \times 2$ matrisin sütun uzayında değildir. Bu olağan durumdur. Satır sayısı sütun sayısından fazla olan bir matrisin sütun uzayı, $m > n$ iken $\mathbb{R}^m$ içinde en çok $n$ boyutludur. Ölçülmüş verilerden oluşan bir $\mathbf{b}$ vektörü, küçük hatalarıyla birlikte, bu uzayda neredeyse hiçbir zaman bulunmaz.

Çözüm olmadığında da $A\mathbf{x}$'i $\mathbf{b}$'ye olabildiğince yaklaştıran bir $\mathbf{x}$ arayabiliriz. “Yakın” demek için aradaki farkı ölçecek bir yol gerekir. Bunun için Bölüm 1'deki uzunluğu alırız.

::: definition def:residual (Artık)
$A$, $m \times n$ bir matris, $\mathbf{b}$, $\mathbb{R}^m$ içinde bir vektör ve $\mathbf{x}$, $\mathbb{R}^n$ içinde bir vektör olsun. $\mathbf{x}$ vektörünün **artık** (residual) vektörü, $\mathbb{R}^m$ içindeki $\mathbf{r} = \mathbf{b} - A\mathbf{x}$ vektörüdür.
:::

::: lean def:residual
:::

::: definition def:least-squares-solution (En küçük kareler çözümü)
$\mathbb{R}^n$ içindeki bir $\hat{\mathbf{x}}$ vektörünün artığı olabildiğince kısaysa, bu vektöre $A\mathbf{x} = \mathbf{b}$'nin **en küçük kareler çözümü** (least squares solution) denir:
$$ \lVert \mathbf{b} - A\hat{\mathbf{x}} \rVert \le \lVert \mathbf{b} - A\mathbf{x} \rVert \qquad\text{her } \mathbf{x} \text{ için, uzay: } \mathbb{R}^n . $$
:::

::: lean def:least-squares-solution
:::

Ad, uzunluğun karesinden gelir. Artığın $i$. elemanı, $i$. denklemin $r_i = b_i - (A\mathbf{x})_i$ hatasıdır ve $\lVert \mathbf{r} \rVert^2 = r_1^2 + \dots + r_m^2$. Yani en küçük kareler çözümü, hataların karelerinin toplamını en küçük yapar. Uzunluk ve karesi aynı $\mathbf{x}$ için en küçüktür.

::: example ex:lsq-mean (Üç ölçüm)
Masa için $A$, $(1, 1, 1)$ sütunudur ve $\mathbf{b} = (5.1, 4.9, 5.3)$'tür. Hataların karelerinin toplamı şudur:
$$ (5.1 - x)^2 + (4.9 - x)^2 + (5.3 - x)^2 = 3(x - 5.1)^2 + 0.08 . $$
Bunu kontrol etmek için her terimi $((b_i - 5.1) - (x - 5.1))^2$ olarak yazın ve açın. Çarpım terimleri $-2(x - 5.1)$ çarpı $(0 + (-0.2) + 0.2) = 0$ olur ve geriye $0^2 + 0.2^2 + 0.2^2 = 0.08$ kareleri kalır. Toplam, ortalama olan $x = 5.1$ için en küçüktür. En küçük toplam $0.08$'dir ve artık $(0, -0.2, 0.2)$'dir.
:::

Aynı hesap, herhangi $m$ tane $b_1, \dots, b_m$ sayısı için de işler: $x = b_1, \dots, x = b_m$ sisteminin en küçük kareler çözümü bu sayıların ortalamasıdır. @exr:lsq-mean-minimizes bunu ispatlamanızı ister.

::: example ex:lsq-not-unique (Tek olmayan bir çözüm)
$A$'nın iki eşit sütunu $(1, 1)$ ve $(1, 1)$ olsun ve $\mathbf{b} = (1, 3)$ olsun. O zaman $A\mathbf{x} = (x_1 + x_2)(1, 1)$ olur ve $s = x_1 + x_2$ ile hata karelerinin toplamı $(1 - s)^2 + (3 - s)^2$, $s = 2$ için en küçüktür. $x_1 + x_2 = 2$ olan her $\mathbf{x}$ bir en küçük kareler çözümüdür, örneğin $(2, 0)$, $(1, 1)$ ve $(0, 2)$. Hepsinin artığı aynıdır: $(-1, 1)$.
:::

::: example ex:lsq-other-measures (Farkı ölçmenin başka yolları)
En küçük kareler, birkaç seçenekten yalnızca biridir.

1. Mutlak değerlerin toplamı $|r_1| + \dots + |r_m|$, en küçük mutlak sapmalar yöntemini verir. $1$, $2$ ve $9$ sayıları için ortanca olan $2$'yi seçer, en küçük kareler ise ortalama olan $4$'ü seçer. Büyük değer $9$, ortalamayı ortancadan çok daha fazla çeker.
2. En büyük hata $\max |r_i|$, minimaks uydurmayı verir. $1$, $2$ ve $9$ için aralığın ortası olan $5$'i seçer.
3. Bunların hiçbiri bir iç çarpımın uzunluğu değildir, bu yüzden Bölüm 10'un geometrisi uygulanmaz ve en iyi $\mathbf{x}$ doğrusal denklemlerden çıkmaz.
:::

Bilimin çoğunda en küçük kareler, üçüncü maddedeki nedenle üstün gelir. Uzunluğun karesi iç çarpımdan gelir, bu yüzden en iyi $\mathbf{x}$ bir izdüşümle verilir ve bir izdüşüm doğrusal denklemlerin çözümüdür.

## Resim

$\mathbf{x}$, $\mathbb{R}^n$ boyunca dolaşırken $A\mathbf{x}$ vektörü $C(A)$ sütun uzayı boyunca dolaşır. Dolayısıyla bir en küçük kareler çözümü, $A\hat{\mathbf{x}}$'i $C(A)$'nın $\mathbf{b}$'ye en yakın noktası yapar. Bu noktayı Bölüm 10'da bulduk.

::: proposition prop:lsq-projection (En küçük kareler ve izdüşüm)
$\mathbf{p}$, $\mathbf{b}$'nin $C(A)$ üzerindeki ortogonal izdüşümü olsun. Bir $\hat{\mathbf{x}}$ vektörü ancak ve ancak $A\hat{\mathbf{x}} = \mathbf{p}$ ise $A\mathbf{x} = \mathbf{b}$'nin bir en küçük kareler çözümüdür. En küçük kareler çözümleri vardır ve hepsinin artığı aynı $\mathbf{b} - \mathbf{p}$ vektörüdür. Bu vektör $C(A)^{\perp}$ içindedir.
:::

::: proof
Sütun uzayı $\mathbb{R}^m$'nin sonlu boyutlu bir alt uzayıdır, dolayısıyla @cor:orth-basis-exists gereğince bir ortonormal tabanı vardır ve @prop:orth-projection-formula gereğince $\mathbf{p}$ izdüşümü vardır. $\mathbf{p}$, $C(A)$ içinde olduğundan $A\hat{\mathbf{x}} = \mathbf{p}$ olan bir $\hat{\mathbf{x}}$ vardır. @thm:best-approximation gereğince, $C(A)$ içinde $\mathbf{p}$'den farklı her $\mathbf{w}$ için $\lVert \mathbf{b} - \mathbf{w} \rVert > \lVert \mathbf{b} - \mathbf{p} \rVert$ olur. $\mathbf{w} = A\mathbf{x}$ alınca bu eşitsizlik iki şey söyler. $A\hat{\mathbf{x}} = \mathbf{p}$ ise $\hat{\mathbf{x}}$ bir en küçük kareler çözümüdür. $A\hat{\mathbf{x}} \neq \mathbf{p}$ ise $\hat{\mathbf{x}}$'in artığı, $A\mathbf{x} = \mathbf{p}$ olan bir $\mathbf{x}$ vektörünün artığından uzundur, bu yüzden $\hat{\mathbf{x}}$ bir en küçük kareler çözümü değildir. $\mathbf{b} - \mathbf{p}$ artığı, @def:orthogonal-projection gereğince $C(A)^{\perp}$ içindedir.
:::

::: lean prop:lsq-projection
:::

$\mathbf{b}$, $C(A)$ içindeyse $\mathbf{p} = \mathbf{b}$ olur ve en küçük kareler çözümleri olağan çözümlerdir, artık da $\mathbf{0}$'dır. Yani en küçük kareler, bir çözüm varken cevabı değiştirmez. Yalnızca çözüm olmadığında bir cevap verir.

::: example ex:lsq-opening (Açılış örneği)
@fig:least-squares-opening içindeki $\mathbf{a}_1 = (1, 1, 0)$ ve $\mathbf{a}_2 = (0, 1, 1)$ sütunları ve $\mathbf{b} = (1, 0, 0)$ için $C(A)$ düzleminin normal vektörü $\mathbf{n} = (1, -1, 1)$'dir, çünkü $\mathbf{n} \cdot \mathbf{a}_1 = \mathbf{n} \cdot \mathbf{a}_2 = 0$. Yani $C(A)^{\perp}$, $\mathbf{n}$'den geçen doğrudur ve artık, $\mathbf{b}$'nin bu doğru üzerindeki izdüşümüdür:
$$ \mathbf{b} - \mathbf{p} = \frac{\mathbf{b} \cdot \mathbf{n}}{\mathbf{n} \cdot \mathbf{n}}\,\mathbf{n} = \tfrac13(1, -1, 1), \qquad \mathbf{p} = (1, 0, 0) - \tfrac13(1, -1, 1) = (\tfrac23, \tfrac13, -\tfrac13) . $$
O zaman $\hat x_1\mathbf{a}_1 + \hat x_2\mathbf{a}_2 = (\hat x_1, \hat x_1 + \hat x_2, \hat x_2) = \mathbf{p}$ eşitliği $\hat x_1 = \tfrac23$ ve $\hat x_2 = -\tfrac13$ verir. Hata karelerinin en küçük toplamı $\lVert \mathbf{b} - \mathbf{p} \rVert^2 = \tfrac13$'tür.
:::

Normal vektör üzerinden giden bu yol, yalnızca $C(A)^{\perp}$ bildiğimiz bir doğru olduğunda işler. @sec:normal-equations her zaman işleyen bir yol verir.

::: pitfall pit:lsq-scaling
Bir denklemi bir sayıyla çarpmak, çözümü olan bir sistemin çözümlerini değiştirmez ama en küçük kareler çözümünü değiştirir. $x = 1$, $x = 3$ sisteminin en küçük kareler çözümü $2$'dir. İkinci denklemi $2x = 6$ diye yazın: $(1 - x)^2 + (6 - 2x)^2$ toplamı $x = 2.6$ iken en küçüktür, çünkü türevi $-2(1 - x) - 4(6 - 2x) = 10x - 26$ orada 0'dır. İkinci denklem artık dört kat ağır basar. Her denklemin ölçeğini bilerek seçin; @exr:lsq-weighted bunu yapar.
:::

::: pitfall pit:lsq-vertical
$y = c + dt$ doğrusu için $r_i = y_i - (c + dt_i)$ hataları, noktalardan doğruya olan uzaklıklar değil, noktalarla doğru arasındaki dikey farklardır. $t$'yi $y$'nin fonksiyonu olarak uydurmak yatay farkları kullanır ve bütün noktalar aynı doğru üzerinde olmadıkça başka bir doğru verir.
:::

::: check chk:inconsistent-systems
1. $x = 1$, $x = 2$, $x = 6$ sisteminin en küçük kareler çözümünü ve hataların karelerinin toplamının en küçük değerini bulun.
2. $(0, 0)$, $(1, 1)$ ve $(2, 1)$ noktaları için $c + dt_i = y_i$ sisteminin çözümü olmadığını gösterin.
3. $\mathbf{b}$, $A$'nın her sütununa ortogonalse $A\mathbf{x} = \mathbf{b}$'nin en küçük kareler çözümleri nelerdir?
:::
