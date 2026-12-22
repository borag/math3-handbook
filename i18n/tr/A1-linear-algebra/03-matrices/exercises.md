---
title: Alıştırmalar
source: content/A1-linear-algebra/03-matrices/exercises.md
source_hash: "768d66ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:products-small {level=1}
$A = \begin{bmatrix} 1 & 2 \\ 0 & -1 \end{bmatrix}$, $B = \begin{bmatrix} 3 & 1 \\ 2 & 0 \end{bmatrix}$ ve $C = \begin{bmatrix} 1 & 0 & 2 \\ -1 & 1 & 0 \end{bmatrix}$ olsun.

1. $AB$, $BA$ ve $A^2$ matrislerini hesaplayın.
2. $AC$ ve $CA$ çarpımlarından hangisi tanımlıdır? Onu hesaplayın ve boyutunu söyleyin.
3. $\mathbf{x} = (2, -1)$ için $A\mathbf{x}$ çarpımını, $A$'nın sütunlarının bir bileşimi olarak hesaplayın.
:::

::: exercise exr:inverses-small {level=1}
Her matrisin tersini bulun ya da tersi olmadığını gösterin. Bulduğunuz her tersi bir çarpımla kontrol edin.

1. $\begin{bmatrix} 3 & 1 \\ 5 & 2 \end{bmatrix}$
2. $\begin{bmatrix} 2 & 4 \\ 1 & 2 \end{bmatrix}$
3. $\begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 0 \\ 0 & 0 & 3 \end{bmatrix}$
4. $\begin{bmatrix} 1 & 1 & 1 \\ 0 & 1 & 1 \\ 0 & 0 & 1 \end{bmatrix}$
:::

::: exercise exr:lu-three {level=1}
1. $A = \begin{bmatrix} 2 & 1 & 1 \\ 4 & 3 & 3 \\ 8 & 7 & 9 \end{bmatrix}$ matrisinin LU ayrışımını bulun.
2. Çarpanları kullanarak $A\mathbf{x} = (4, 10, 24)$ sistemini iki üçgen sistemle çözün.
3. $\begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$ matrisinin LU ayrışımı olmadığını gösterin ve $PA$ matrisinin bir LU ayrışımı olacak şekilde bir $P$ permütasyon matrisi bulun.
:::

::: exercise exr:transpose-practice {level=1}
$A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \\ 5 & 6 \end{bmatrix}$ ve $B = \begin{bmatrix} 1 & 0 & -1 \\ 2 & 1 & 0 \end{bmatrix}$ olsun.

1. $(AB)^{\mathsf T}$ ve $B^{\mathsf T}A^{\mathsf T}$ matrislerini hesaplayın ve eşit olduklarını kontrol edin.
2. $A^{\mathsf T}A$ matrisini hesaplayın ve simetrik olduğunu kontrol edin.
3. $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$ ve $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ simetrik matrislerinin çarpımını hesaplayın. Çarpım simetrik midir?
:::

::: exercise exr:powers {level=1}
1. $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ için $A^2$ ve $A^3$ matrislerini hesaplayın. $A^n$ için bir tahmin yapın ve tahmininizi tümevarımla ispatlayın.
2. $D = \begin{bmatrix} 2 & 0 \\ 0 & -1 \end{bmatrix}$ için $D^n$ matrisini hesaplayın.
3. @sec:matrices-as-maps kısmındaki $R = R_{90}$ dönmesi için $R^2$ ve $R^4$ matrislerini hesaplayın ve bunların düzleme ne yaptığını söyleyin.
4. $N \neq 0$ ve $N^2 = 0$ olan bir $2 \times 2$ $N$ matrisi bulun.
:::

::: exercise exr:geometric-maps {level=2}
Düzlemin her dönüşümünün matrisini, $\mathbf{e}_1$ ve $\mathbf{e}_2$ vektörlerinin görüntülerinden bulun.

1. $y$ eksenine göre yansıma.
2. $45^\circ$ dönme.
3. Her noktayı doğrunun en yakın noktasına gönderen, $y = x$ doğrusu üzerine izdüşüm.
4. $y = x$ doğrusuna göre yansıma, ardından $90^\circ$ dönme. Matrisi bir çarpım olarak hesaplayın ve bunun hangi dönüşüm olduğunu söyleyin.
5. $P$, 3. maddedeki matris olsun. $P^2 = P$ olduğunu gösterin ve bunu bir resimle açıklayın.
:::

::: exercise exr:commuting {level=2}
1. $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ için $AB = BA$ olan bütün $2 \times 2$ $B$ matrislerini bulun.
2. $D = \begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$ için $DB = BD$ olan bütün $2 \times 2$ $B$ matrislerini bulun.
3. Her $2 \times 2$ matrisle değişmeli olan bir $2 \times 2$ matrisin, birim matrisin bir $cI$ katı olduğunu gösterin.
:::

::: exercise exr:block-triangular-inverse {level=2}
1. $A$ ve $D$ tersinir kare matrisler olsun. @prop:block-product sonucunu kullanarak @eq:block-triangular-inverse bağıntısını kontrol edin: blok matrisi önerilen tersle iki sırayla da çarpın.
2. Formülü kullanarak şu matrisin tersini bulun:
$$ M = \begin{bmatrix} 1 & 1 & 1 & 0 \\ 0 & 1 & 2 & 1 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \end{bmatrix} . $$
3. $A$ ve $D$ tersinir olmak üzere, $\begin{bmatrix} A & 0 \\ C & D \end{bmatrix}$ blok alt üçgen matrisinin tersini bulun.
:::

::: exercise exr:counting-walks {level=2}
Dört köşesi ve $1$-$2$, $2$-$3$, $3$-$4$ ayrıtları olan yolu alın.

1. Bu yolun $A$ komşuluk matrisini yazın ve $A^2$ ile $A^3$ matrislerini hesaplayın.
2. 1 köşesinden 2 köşesine uzunluğu 3 olan yürüyüşleri sıralayın ve $A^3$ ile karşılaştırın.
3. Her çizge için $(A^2)_{ii}$ değerinin $i$ köşesinin derecesi olduğunu gösterin.
4. Bu yol için $k + i + j$ tek olduğunda $(A^k)_{ij} = 0$ olmasının nedenini açıklayın.
:::

::: exercise exr:translation-trick {level=2}
Düzlemin $(x, y)$ noktasını $\mathbb{R}^3$ içindeki $(x, y, 1)$ vektörü olarak yazın. $a$ ve $b$ sayıları için $T(a, b)$ şu matris olsun:
$$ T(a, b) = \begin{bmatrix} 1 & 0 & a \\ 0 & 1 & b \\ 0 & 0 & 1 \end{bmatrix} . $$

1. $T(a, b)$ matrisinin $(x, y, 1)$ vektörünü $(x + a, y + b, 1)$ vektörüne gönderdiğini, yani düzlemi $(a, b)$ vektörü kadar kaydırdığını gösterin.
2. $T(a, b)T(c, d) = T(a + c, b + d)$ olduğunu gösterin ve $T(a, b)$ matrisinin tersini bulun.
3. Bir $2 \times 2$ $M$ matrisi için $\hat M$, $\begin{bmatrix} M & \mathbf{0} \\ \mathbf{0}^{\mathsf T} & 1 \end{bmatrix}$ biçimindeki $3 \times 3$ blok matris olsun. $\hat M$ matrisinin $(x, y)$ üzerinde $M$ gibi etki ettiğini ve son elemanı 1 olarak koruduğunu gösterin.
4. $(1, 0)$ noktası etrafında $90^\circ$ dönme, “$(1, 0)$ noktasını orijine taşı, döndür, geri taşı” işlemidir. Matrisini üç matrisin çarpımı olarak yazın, hesaplayın ve $(1, 0)$ noktasını yerinde bıraktığını kontrol edin.
:::

::: exercise exr:symmetric-split {level=2}
1. $A$ bir kare matris olsun. $S = \tfrac12 (A + A^{\mathsf T})$ matrisinin simetrik, $K = \tfrac12 (A - A^{\mathsf T})$ matrisinin çarpık simetrik olduğunu ve $A = S + K$ olduğunu gösterin.
2. Bu ayırmanın tek olduğunu gösterin: $S'$ simetrik ve $K'$ çarpık simetrik olmak üzere $A = S' + K'$ ise $S' = S$ ve $K' = K$ olur.
3. $\begin{bmatrix} 1 & 2 \\ 4 & 3 \end{bmatrix}$ matrisini bu biçimde ayırın.
4. Her çarpık simetrik $K$ ve her $\mathbf{x}$ vektörü için $\mathbf{x}^{\mathsf T}K\mathbf{x} = 0$ olduğunu gösterin. Buradan $\mathbf{x}^{\mathsf T}A\mathbf{x} = \mathbf{x}^{\mathsf T}S\mathbf{x}$ olduğunu çıkarın.
:::

::: exercise exr:one-sided-inverse-proof {level=3 lean=true}
@thm:one-sided-inverse teoremini, indirgenmiş basamak biçimini kullanmadan @cor:more-unknowns sonucundan ispatlayın. $A$ ve $B$, $AB = I$ olan $n \times n$ matrisler olsun.

1. $B\mathbf{x} = \mathbf{0}$ eşitliğinin yalnızca $\mathbf{x} = \mathbf{0}$ için sağlandığını gösterin.
2. $\mathbf{y}$, $\mathbb{R}^n$ içinde bir vektör olsun. @cor:more-unknowns sonucunu $n \times (n + 1)$ boyutlu $[\,B \;\, \mathbf{y}\,]$ matrisine uygulayın ve bir $\mathbf{z}$ için $\mathbf{y} = B\mathbf{z}$ olduğunu gösterin.
3. Her $\mathbf{y}$ için $BA\mathbf{y} = \mathbf{y}$ olduğunu, dolayısıyla $BA = I$ olduğunu çıkarın.
:::

::: exercise exr:nilpotent {level=3}
Bir kare $N$ matrisi, bir $k \geq 1$ için $N^k = 0$ olduğunda nilpotenttir.

1. $N^k = 0$ iken $(I - N)(I + N + N^2 + \dots + N^{k-1}) = I$ olduğunu gösterin. Demek ki $I - N$ tersinirdir.
2. $N = \begin{bmatrix} 0 & 1 & 2 \\ 0 & 0 & 3 \\ 0 & 0 & 0 \end{bmatrix}$ için $(I - N)^{-1}$ matrisini bulun.
3. Köşegeni sıfır olan her $n \times n$ üst üçgen matrisin $N^n = 0$ koşulunu sağladığını gösterin.
4. Nilpotent bir matrisin hiçbir zaman tersinir olmadığını gösterin.
:::

::: exercise exr:second-difference-lu {level=3}
$K_n$, @sec:lu kısmındaki, köşegeninde 2 ve yanında $-1$ bulunan $n \times n$ ikinci fark matrisi olsun.

1. $k$ üzerinden tümevarımla, $K_n$ üzerindeki yok etme işleminin satır değişimi gerektirmediğini, $k$. pivotun $\tfrac{k+1}{k}$ olduğunu ve $k + 1$. satırdaki çarpanın $-\tfrac{k}{k+1}$ olduğunu ispatlayın.
2. $L$ ve $U$ matrislerinin @fig:lu-pattern içindeki örüntüye sahip olduğunu ve pivotların çarpımının $n + 1$ olduğunu çıkarın.
3. $K_3$ matrisinin tersinin $\tfrac14 \begin{bmatrix} 3 & 2 & 1 \\ 2 & 4 & 2 \\ 1 & 2 & 3 \end{bmatrix}$ olduğunu ve hiçbir elemanının sıfır olmadığını kontrol edin.
:::

::: exercise exr:triangular-products {level=3}
1. İki alt üçgen $n \times n$ matrisin çarpımının alt üçgen olduğunu ve iki birim alt üçgen matrisin çarpımının birim alt üçgen olduğunu gösterin.
2. Birim alt üçgen bir matrisin tersinir olduğunu ve tersinin birim alt üçgen olduğunu gösterin.
3. Aynı olguları köşegen elemanları sıfırdan farklı üst üçgen matrisler için gösterin.
4. Hem birim alt üçgen hem üst üçgen olan matrisin $I$ olduğunu gösterin. 1 ile 3 arasındaki maddelerle birlikte bu, @thm:lu içindeki teklik ispatını tamamlar.
:::

::: exercise exr:trace-ab {level=3}
Bir kare $A$ matrisinin $\operatorname{tr} A$ izi, köşegen elemanlarının toplamıdır.

1. $m \times n$ boyutlu $A$ ve $n \times m$ boyutlu $B$ matrisleri için, $AB$ ve $BA$ farklı boyutlarda olduğunda da $\operatorname{tr}(AB) = \operatorname{tr}(BA)$ olduğunu gösterin.
2. Hiçbir iki $n \times n$ matrisin $AB - BA = I$ koşulunu sağlamadığını gösterin.
3. $\operatorname{tr}(ABC) \neq \operatorname{tr}(ACB)$ olan $2 \times 2$ $A$, $B$, $C$ matrisleri bulun. Demek ki iz, sıranın her değişimine izin vermez.
:::

::: exercise exr:strassen {level=4 compute=true source=strassen1969}
1969'da Volker Strassen, iki $2 \times 2$ matrisin 8 yerine 7 çarpmayla çarpılabileceğini buldu [@strassen1969]. $A$ ve $B$ matrisleri $2 \times 2$ olsun ve
$$ \begin{aligned} M_1 &= (a_{11} + a_{22})(b_{11} + b_{22}), & M_2 &= (a_{21} + a_{22})\,b_{11}, & M_3 &= a_{11}(b_{12} - b_{22}), \\ M_4 &= a_{22}(b_{21} - b_{11}), & M_5 &= (a_{11} + a_{12})\,b_{22}, & M_6 &= (a_{21} - a_{11})(b_{11} + b_{12}), \\ M_7 &= (a_{12} - a_{22})(b_{21} + b_{22}) . \end{aligned} $$
olsun.

1. $AB = \begin{bmatrix} M_1 + M_4 - M_5 + M_7 & M_3 + M_5 \\ M_2 + M_4 & M_1 - M_2 + M_3 + M_6 \end{bmatrix}$ olduğunu gösterin. İspatın hiçbir yerde $xy = yx$ eşitliğini kullanmadığını kontrol edin. Bu yüzden elemanlar aynı boyutta kare bloklar olduğunda da formüller geçerlidir.
2. $n = 2^k$ için formülleri $n/2$ boyutlu bloklara, sonra her blok çarpımının içinde yeniden uygulayın. O zaman iki $n \times n$ matrisin çarpımının $7^k = n^{\log_2 7}$ sayı çarpması gerektirdiğini gösterin. Burada $\log_2 7 \approx 2.807$'dir.
3. Her adım ayrıca 18 blok toplaması yapar. Toplam işlem sayısının en çok $n^{\log_2 7}$ ile bir sabitin çarpımı kadar olduğunu gösterin.
4. Büyük bloklar için formülleri, $s$ boyutunun altında ise @alg:matrix-product algoritmasını kullanan bir program yazın. Bilgisayarınızda en iyi $s$ değerini ve programın @alg:matrix-product algoritmasından daha hızlı olmaya başladığı $n$ değerini deneyle bulun. Rastgele elemanlar için sade çarpıma göre en büyük hatayı da ölçün.
:::

::: exercise exr:band-lu-count {level=4 source=golubvanloan2013}
Bir $n \times n$ $A$ matrisinde $|i - j| > w$ için $a_{ij} = 0$ ise $A$ matrisinin bant genişliği $w$'dir. $A$ üzerindeki yok etme işleminin satır değişimi gerektirmediğini varsayın.

1. $L$ ve $U$ matrislerinin bandı koruduğunu gösterin: $i - j > w$ için $l_{ij} = 0$ ve $j - i > w$ için $u_{ij} = 0$.
2. @alg:lu içindeki yok etme işleminin, bant dışındaki elemanları atladığında işlem sayısını hesaplayın. $w$, $n$'ye göre küçükken sayının yaklaşık $2nw^2$ olduğunu gösterin. $w = 1$ olan üç köşegenli durumda ayrışımın ve iki üçgen sistemin çözümünün birlikte yaklaşık $8n$ işlem gerektirdiğini gösterin.
3. Şimdi kısmi pivotlama için satır değişimlerine izin verin. $w = 1$ olan bir örnekle $U$ matrisinin ana köşegeninin üstünde sıfırdan farklı iki köşegeni olabileceğini gösterin. Neden hiçbir zaman $2w$'den fazlasının olmadığını açıklayın.

Golub ve Van Loan bant matrisleri ve bu sayımları [@golubvanloan2013, Kısım 4.3] içinde ele alır.
:::

## Konuşalım

- Düzlemin iki dönüşümüyle, bir dönme ve bir kaymayla, $AB$ ve $BA$ matrislerinin neden çoğu zaman farklı olduğunu bir arkadaşınıza açıklayın. Kareli kâğıda çizilmiş bir ev resmi üzerinde iki sırayı da uygulayın.
- Bir çarpımın tersinin neden sırayı tersine çevirdiğini, $(AB)^{-1} = B^{-1}A^{-1}$, bir arkadaşınızla tartışın. Önce çorap, sonra ayakkabı giyiyorsunuz; çıkarırken hangi sırayla çıkarırsınız?
- Bir matrisin düzlemin her noktasını hareket ettirdiği fikrini birine öğretin. Bir ızgara ve küçük bir resim çizin, ona bir $2 \times 2$ matris seçtirin ve dönüşümden sonraki resmi birlikte çizin.
- Küçük bir proje: bir arkadaş grubu alın ve kimin kimi tanıdığını bir komşuluk matrisi olarak yazın. Bir programla $A^2$ ve $A^3$ matrislerini hesaplayın ve en çok ortak arkadaşı olan iki kişiyi bulun. Sonuçları gruba gösterin, isterlerse adları yazmadan.
