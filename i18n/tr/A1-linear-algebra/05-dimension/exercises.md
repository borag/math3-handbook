---
title: Alıştırmalar
source: content/A1-linear-algebra/05-dimension/exercises.md
source_hash: "f2847226"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:independent-test {level=1}
Her listenin doğrusal bağımsız olup olmadığına karar verin. Doğrusal bağımlı bir liste için bir bağımlılık verin.

1. $\mathbb{R}^3$ içinde $(1, 1, 0)$, $(1, 0, 1)$, $(0, 1, 1)$.
2. $\mathbb{R}^4$ içinde $(1, 2, 3, 4)$, $(2, 3, 4, 5)$, $(3, 4, 5, 6)$.
3. $\mathcal{P}_2$ içinde $1 + x$, $1 - x$, $x^2$.
4. $\mathbb{R}^{2 \times 2}$ içinde $\begin{bmatrix} 1 & 1 \\ 0 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$, $\begin{bmatrix} 1 & 0 \\ -1 & 0 \end{bmatrix}$.
:::

::: exercise exr:bases-of-subspaces {level=1}
Her alt uzayın bir tabanını ve boyutunu bulun.

1. $\mathbb{R}^3$ içinde $x - y + 2z = 0$ düzlemi.
2. $\mathbb{R}^4$ içinde $x_1 + x_2 = 0$ ve $x_3 - x_4 = 0$ koşullarını sağlayan vektörler.
3. $\mathcal{P}_3$ içinde $p(1) = 0$ koşulunu sağlayan $p$ polinomları.
4. $\mathbb{R}^3$ içinde $(1, 2, 1)$, $(2, 4, 2)$, $(1, 0, 1)$ ve $(0, 2, 0)$ vektörlerinin germesi.
:::

::: exercise exr:dimension-count {level=1}
Doğru mu, yanlış mı? Bir gerekçe ya da bir örnek verin.

1. $\mathbb{R}^3$ içindeki dört vektör doğrusal bağımsız olabilir.
2. Üç vektör $\mathbb{R}^4$ uzayını gerebilir.
3. Dört vektör boyutu 4 olan bir uzayı geriyorsa, bu vektörler o uzayın bir tabanıdır.
4. $\mathbb{R}^5$ içinde boyutu 5 olan bir alt uzay $\mathbb{R}^5$'tir.
5. $\mathbb{R}^2$ içindeki sıfırdan farklı herhangi iki vektör $\mathbb{R}^2$'nin bir tabanıdır.
:::

::: exercise exr:coordinates-r2 {level=1}
1. $(1, 0)$, $(0, 1)$ ve $(5, 1)$ vektörlerinin koordinatlarını $\mathbb{R}^2$'nin $(1, 1)$, $(1, -1)$ tabanında bulun.
2. Aynı üç vektörün koordinatlarını @fig:basis-grid içindeki $(2, 1)$, $(1, 2)$ tabanında bulun.
3. $\mathbf{x}$ vektörünün $(2, 1)$, $(1, 2)$ tabanındaki koordinatları $(3, -1)$'dir. $\mathbf{x}$ nedir?
:::

::: exercise exr:four-small {level=1}
$A = \begin{bmatrix} 1 & 2 & 3 \\ 2 & 4 & 6 \end{bmatrix}$ matrisinin dört alt uzayından her birinin bir tabanını ve boyutunu bulun. Her temel çözümün $R$'nin satırına ortogonal olduğunu ve $N(A^{\mathsf T})$ tabanının $A$'nın sütunlarına ortogonal olduğunu kontrol edin.
:::

::: exercise exr:extend-small {level=1}
@alg:extend-basis yöntemini kullanarak $(1, 2, 0, 0)$ ve $(0, 1, 1, 0)$ vektörlerini $\mathbb{R}^4$'ün bir tabanına tamamlayın.
:::

::: exercise exr:matrices-conditions {level=2}
$n \times n$ matrislerden oluşan her uzayın boyutunu bulun ve $n = 3$ için bir taban verin.

1. Simetrik matrisler, $A^{\mathsf T} = A$.
2. Çarpık simetrik matrisler, $A^{\mathsf T} = -A$.
3. Üst üçgen matrisler.
4. İzi 0 olan matrisler.
5. Yalnızca $n = 2$ için: $J = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ olmak üzere $AJ = JA$ koşulunu sağlayan $A$ matrisleri.
:::

::: exercise exr:polynomials-conditions {level=2}
$\mathcal{P}_4$ içindeki her alt uzayın boyutunu bulun ve bir taban verin.

1. $p(0) = 0$ koşulunu sağlayan polinomlar.
2. $p(1) = p(-1)$ koşulunu sağlayan polinomlar.
3. Çift polinomlar, $p(-x) = p(x)$.
4. $p(0) = 0$ ve $p'(0) = 0$ koşullarını sağlayan polinomlar.
5. $\int_{-1}^{1} p(x) \, dx = 0$ koşulunu sağlayan polinomlar.
:::

::: exercise exr:coordinates-lagrange {level=2}
1. $-1$, $0$, $1$ noktaları için $\mathcal{P}_2$'nin $L_{-1}$, $L_0$, $L_1$ Lagrange tabanını yazın.
2. $1$, $x$ ve $x^2$ polinomlarının bu tabandaki koordinatlarını bulun.
3. $3 \times 3$ boyutlu $M$ matrisinin sütunları, $L_{-1}$, $L_0$, $L_1$ polinomlarının tek terimli tabandaki koordinatları olsun. $V$ matrisinin sütunları da $1$, $x$, $x^2$ polinomlarının Lagrange tabanındaki koordinatları olsun. $MV = I$ olduğunu gösterin.
:::

::: exercise exr:four-subspaces-3x4 {level=2}
$A = \begin{bmatrix} 1 & 2 & 0 & 1 \\ 0 & 1 & 1 & 0 \\ 1 & 3 & 1 & 1 \end{bmatrix}$ olsun.

1. $[\,A \mid I\,]$ matrisini indirgeyin ve rankı bulun.
2. Dört alt uzayın her birinin bir tabanını bulun ve dört boyutu @sec:four-subspaces kısmındaki tabloyla kontrol edin.
3. $A\mathbf{x} = \mathbf{b}$ sisteminin çözümü olması için $\mathbf{b}$ üzerindeki koşulu bulun ve bunu $N(A^{\mathsf T})$ ile ilişkilendirin.
:::

::: exercise exr:sum-dimension-r4 {level=2}
$\mathbb{R}^4$ içinde $U$ alt uzayı $(1, 1, 0, 0)$ ve $(0, 1, 1, 0)$ ile, $W$ alt uzayı $(1, 2, 1, 0)$ ve $(0, 0, 0, 1)$ ile gerilsin. $\dim (U + W)$ değerini ve $U \cap W$ için bir taban bulun, sonra @thm:dimension-of-sum sonucunu kontrol edin.
:::

::: exercise exr:independent-functions {level=2}
$\mathcal{F}(\mathbb{R})$ içinde hangi listeler bağımsızdır?

1. $e^x$, $e^{2x}$, $e^{3x}$.
2. $1$, $x$, $\lvert x \rvert$.
3. $\sin x$, $\sin (x + 1)$, $\sin (x + 2)$.
4. $1$, $\cos 2x$, $\cos^2 x$.
:::

::: exercise exr:three-lines {level=2}
Üç sonlu küme için $|S \cup T \cup X| = |S| + |T| + |X| - |S \cap T| - |S \cap X| - |T \cap X| + |S \cap T \cap X|$ eşitliği geçerlidir. Aynı formülün $\dim$, alt uzayların toplamları ve kesişimleriyle yazılmış hâlinin yanlış olduğunu gösterin: $\mathbb{R}^2$ içinde $\mathbf{0}$'dan geçen üç farklı doğru alın.
:::

::: exercise exr:dimension-of-sum-proof {level=3 lean=true}
@thm:dimension-of-sum teoreminin, $\mathbb{R}^m$ içindeki alt uzaylar için ikinci bir ispatını verin. $m \times p$ boyutlu $A$ matrisinin sütunları $U$'nun bir tabanı, $m \times q$ boyutlu $B$ matrisinin sütunları $W$'nin bir tabanı olsun.

1. $U + W = C([\,A \ B\,])$ olduğunu gösterin.
2. $(\mathbf{x}, \mathbf{z}) \mapsto A\mathbf{x}$ dönüşümünün $N([\,A \ B\,])$ kümesini $U \cap W$ üzerine gönderdiğini ve sıfır uzayının farklı vektörlerinin farklı vektörlere gittiğini gösterin.
3. $N([\,A \ B\,])$'nin bir tabanının $U \cap W$'nin bir tabanına gittiğini gösterin ve ispatı @eq:dim-column-null ile bitirin.
:::

::: exercise exr:rank-of-sum {level=3 lean=true}
$A$ ve $B$, $m \times n$ boyutlu matrisler olsun.

1. $C(A + B) \subseteq C(A) + C(B)$ olduğunu gösterin.
2. $\operatorname{rank}(A + B) \le \operatorname{rank} A + \operatorname{rank} B$ olduğunu ispatlayın.
3. Eşitliğin geçerli olduğu $2 \times 2$ matrisler bulun, ayrıca $\operatorname{rank}(A + B) < \operatorname{rank} A$ olan başka matrisler bulun.
:::

::: exercise exr:sines-independent {level=3}
$\sin x, \sin 2x, \dots, \sin nx$ fonksiyonlarının her $n$ için $\mathcal{F}(\mathbb{R})$ içinde doğrusal bağımsız olduğunu ispatlayın.
:::

::: exercise exr:hyperplanes {level=3}
$\mathbb{R}^n$'nin bir hiperdüzlemi, boyutu $n - 1$ olan bir alt uzaydır.

1. Sıfırdan farklı bir $1 \times n$ matrisin sıfır uzayının bir hiperdüzlem olduğunu ve her hiperdüzlemin bu biçimde olduğunu gösterin.
2. $\mathbb{R}^n$'nin $k$ hiperdüzleminin, boyutu en az $n - k$ olan bir alt uzayda kesiştiğini ispatlayın.
3. 2\. maddeden @cor:more-unknowns sonucunu yeniden çıkarın.
:::

::: exercise exr:oddtown {level=4 lean=true source=babai1992}
Bir kasabada $n$ kişi var ve bu kişiler $m$ kulüp kuruyor. Kasabanın kurallarına göre her kulübün üye sayısı tek sayı, farklı herhangi iki kulübün ortak üye sayısı çift sayıdır. $m \le n$ olduğunu ispatlayın. $\mathbb{F}_2^n$ içinde, kulüp $i$'nin her üyesinin yerinde 1 bulunan $\mathbf{v}_i$ vektörünü kullanın ve $\mathbf{v}_1, \dots, \mathbf{v}_m$ vektörlerinin $\mathbb{F}_2$ üzerinde bağımsız olduğunu gösterin. Sonra her $n$ için $n$ kulüplü bir kasaba bulun ve sınırın çift büyüklükteki kulüpler için geçerli olmadığını gösterin.

Babai ve Frankl bunu doğrusal cebir yönteminin ilk örneği olarak verir [@babai1992, Bölüm 1].
:::

::: exercise exr:equal-sum-squares {level=4 compute=true source=hefferon2020}
Üç satırının, üç sütununun ve iki köşegeninin toplamlarının hepsi aynı olan $3 \times 3$ matrise eşit toplamlı kare, bu ortak toplama da ortak toplam deyin. Elemanlar herhangi gerçek sayılar olabilir. Eski bilmeceler bu tür karelerin $1, 2, \dots, 9$ elemanlarıyla kurulmasını ister.

1. Eşit toplamlı karelerin $\mathbb{R}^{3 \times 3}$ içinde bir $\mathcal{M}$ alt uzayı oluşturduğunu gösterin.
2. Koşulları 9 eleman ve ortak toplam cinsinden bir homojen sistem olarak yazın ve `RREF` Go fonksiyonunu kullanan bir programla $\dim \mathcal{M}$ değerini bulun.
3. $\mathcal{M}$'nin bir tabanını bulun. Satırları $(4, 9, 2)$, $(3, 5, 7)$, $(8, 1, 6)$ olan Lo Shu karesinin $\mathcal{M}$ içinde olduğunu kontrol edin ve bu karenin sizin tabanınızdaki koordinatlarını bulun.
4. Eşit toplamlı bir karenin merkez elemanının her zaman ortak toplamın üçte biri olduğunu gösterin.
5. Yalnızca satırların ve sütunların toplamının aynı olması gereken karelerin oluşturduğu uzayın boyutunu bulun.

Hefferon bu kareleri kitabındaki bir konuda ele alır [@hefferon2020].
:::

## Konuşalım

- Bir arkadaşınızla, doğrusal bağımsızlık tanımının neden “hiçbir vektör ötekilerin doğrusal bileşimi değildir” biçimini değil de bütün vektörleri aynı anda kullanan biçimi seçtiğini konuşun. Hangi biçimi yok etme ile kontrol etmek daha kolaydır?
- $\mathbb{R}^3$ içinde orijinden geçen bir düzlemin neden birçok tabanı olduğunu ama boyutunun her zaman 2 olduğunu bir arkadaşınıza açıklayın. Aynı düzlemin iki tabanını çizin.
- Bir vektörün koordinatlarının neden tabanın sırasına bağlı olduğunu, boyutun ise neden tabana hiç bağlı olmadığını konuşun.
- @fig:row-column-rank içindeki $\begin{bmatrix} 1 & 2 \\ 3 & 6 \end{bmatrix}$ matrisiyle birine dört alt uzayı öğretin. Dört doğruyu bulmasını ve dik açıları kontrol etmesini sağlayın.
- Küçük bir proje: bir rengin üç ana rengin tabanında koordinatlar olarak nasıl saklandığını ve bir ekran farklı bir renk tabanı kullandığında neyin değiştiğini araştırın.
