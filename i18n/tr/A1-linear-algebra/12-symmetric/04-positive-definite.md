---
title: Pozitif tanımlı matrisler
source: content/A1-linear-algebra/12-symmetric/04-positive-definite.md
source_hash: "81d3221a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:quadratic-surfaces içindeki kâse, en alçak noktası olan $\mathbf{0}$'dan her yönde yükselir. Enerjisi, $\mathbf{0}$ dışındaki her noktada pozitiftir. Bu tür matrisler, bir problem minimum istediğinde ortaya çıkar.

::: definition def:positive-definite (Pozitif tanımlı matris)
Her $\mathbf{x} \neq \mathbf{0}$ vektörü için $\mathbf{x}^{\mathsf T}A\mathbf{x} > 0$ ise $A$ simetrik matrisine **pozitif tanımlı** (positive definite) denir.
:::

::: lean def:positive-definite
:::

::: definition def:positive-semidefinite (Pozitif yarı tanımlı matris)
Her $\mathbf{x}$ vektörü için $\mathbf{x}^{\mathsf T}A\mathbf{x} \ge 0$ ise $A$ simetrik matrisine **pozitif yarı tanımlı** (positive semidefinite) denir.
:::

::: lean def:positive-semidefinite
:::

Negatif tanımlı ve negatif yarı tanımlı sözcükleri, eşitsizlikler ters çevrilmiş hâlde aynı şeyi anlatır; yani $-A$ pozitif tanımlı ya da yarı tanımlıdır. Enerjisi iki işareti de alan simetrik matrise [belirsiz]{.idx} denir. Örneğin $\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$ pozitif tanımlıdır: $2x^2 + 2xy + 2y^2 = x^2 + y^2 + (x + y)^2$ ifadesi, $x = y = 0$ olmadıkça pozitiftir. $\begin{bmatrix} 1 & 1 \\ 1 & 1 \end{bmatrix}$ matrisi pozitif yarı tanımlıdır ama tanımlı değildir, çünkü $(x + y)^2$ ifadesi $(1, -1)$ noktasında 0'dır. $\begin{bmatrix} 1 & 2 \\ 2 & 1 \end{bmatrix}$ matrisi belirsizdir: enerjisi $(1, 1)$ noktasında 6, $(1, -1)$ noktasında $-2$'dir. Elemanların pozitif olması, matrisi pozitif tanımlı yapmaz.

## Beş test

Tanım, sonsuz sayıda $\mathbf{x}$ vektörü hakkında soru sorar. Sonraki teorem, onun yerine sonlu miktarda işlemle yapılan testler koyar. $n$ boyutlu bir $A$ matrisi için $A_k$, sol üst $k \times k$ köşesi, yani ilk $k$ satır ve sütunun matrisi olsun. $\det A_1, \dots, \det A_n$ determinantları $A$'nın [öncü esas minör]{.idx}leridir.

::: theorem thm:positive-definite-tests (Pozitif tanımlı matris için testler)
$n \times n$ boyutlu gerçek simetrik bir $A$ matrisi için aşağıdakiler denktir.

1. Enerji: her $\mathbf{x} \neq \mathbf{0}$ için $\mathbf{x}^{\mathsf T}A\mathbf{x} > 0$.
2. Özdeğerler: $A$'nın bütün özdeğerleri pozitiftir.
3. Çarpanlar: sütunları bağımsız, belki dikdörtgen bir $R$ matrisiyle $A = R^{\mathsf T}R$.
4. Minörler: $k = 1, \dots, n$ için $\det A_k > 0$.
5. Pivotlar: satır değiştirmeden yok etme $n$ pivota ulaşır ve hepsi pozitiftir.
:::

::: proof
$1 \Rightarrow 2 \Rightarrow 3 \Rightarrow 1$ ve sonra $1 \Rightarrow 4 \Rightarrow 5 \Rightarrow 1$ olduğunu ispatlarız.

$1 \Rightarrow 2$. Gerçek bir birim $\mathbf{q}$ vektörü için $A\mathbf{q} = \lambda\mathbf{q}$ olsun (@thm:symmetric-real-eigenvalues). O zaman $0 < \mathbf{q}^{\mathsf T}A\mathbf{q} = \lambda\, \mathbf{q}^{\mathsf T}\mathbf{q} = \lambda$.

$2 \Rightarrow 3$. $A = Q\Lambda Q^{\mathsf T}$ olsun ve $\sqrt\Lambda$, elemanları $\sqrt{\lambda_k}$ olan köşegen matris olsun. $\lambda_k > 0$ olduğu için bu karekökler vardır. $R = \sqrt\Lambda\, Q^{\mathsf T}$ alın. O zaman $R^{\mathsf T}R = Q\sqrt\Lambda\sqrt\Lambda Q^{\mathsf T} = A$. $R$ matrisi iki tersinir matrisin çarpımıdır, bu yüzden sütunları bağımsızdır.

$3 \Rightarrow 1$. @eq:transpose-dot gereğince $\mathbf{x}^{\mathsf T}R^{\mathsf T}R\mathbf{x} = (R\mathbf{x}) \cdot (R\mathbf{x}) = \|R\mathbf{x}\|^2$. $\mathbf{x} \neq \mathbf{0}$ için $R\mathbf{x}$ vektörü, $R$'nin bağımsız sütunlarının, katsayılarının en az biri sıfırdan farklı olan bir doğrusal bileşimidir. Bu yüzden $R\mathbf{x} \neq \mathbf{0}$ ve $\|R\mathbf{x}\|^2 > 0$.

$1 \Rightarrow 4$. $\mathbf{z} \in \mathbb{R}^k$ sıfırdan farklı olsun ve $\mathbf{x} \in \mathbb{R}^n$, $\mathbf{z}$ ile onu izleyen $n - k$ sıfırdan oluşsun. O zaman $\mathbf{z}^{\mathsf T}A_k\mathbf{z} = \mathbf{x}^{\mathsf T}A\mathbf{x} > 0$. Demek ki $A_k$ matrisi 1. testi, dolayısıyla 2. testi sağlar: özdeğerleri pozitiftir. Kendi spektral ayrışımı $A_k = Q\Lambda Q^{\mathsf T}$ ile çarpım kuralı $\det A_k = \det\Lambda$ verir. Bu, $A_k$'nin özdeğerlerinin çarpımıdır ve pozitiftir.

$4 \Rightarrow 5$. Satır değiştirmeden yok etmenin, hepsi sıfırdan farklı $d_1, \dots, d_{k-1}$ pivotlarını bulduğunu varsayın. Bu adımlar yalnızca $1, \dots, k - 1$. satırların katlarını alttaki satırlara eklemiştir. Bu yüzden mevcut matrisin ilk $k$ satır ve sütunu, aynı adımların $A_k$'den ürettiği şeydir. Bu $k \times k$ köşe, köşegeni $d_1, \dots, d_k$ olan bir üst üçgen matristir ve satır katları eklemek determinantları değiştirmez (@thm:det-elimination). Böylece $\det A_k = d_1d_2\cdots d_k$ ve
$$ d_k = \frac{\det A_k}{\det A_{k-1}} , $$ {#eq:pivot-minors}
burada $\det A_0 = 1$. Bütün $k$ için $\det A_k > 0$ ise her $d_k$ pozitiftir ve $k$ üzerinden tümevarımla yok etme hiçbir zaman satır değiştirmeye ihtiyaç duymaz.

$5 \Rightarrow 1$. Satır değiştirmeden yok etme, köşegeni birlerden oluşan alt üçgen $L$ ve köşegeninde $d_k$ pivotları olan üst üçgen $U$ ile $A = LU$ verir (@thm:lu). $D$ pivotların köşegen matrisi olsun ve $U = DM$ yazın; burada $M$, köşegeni birlerden oluşan üst üçgen matristir. O zaman $A = LDM$ ve $A = A^{\mathsf T}$ olduğundan $A = M^{\mathsf T}DL^{\mathsf T}$ de olur. $LDM = M^{\mathsf T}DL^{\mathsf T}$ eşitliğinden $(M^{\mathsf T})^{-1}LD = DL^{\mathsf T}M^{-1}$ bulunur. Sol taraf alt üçgen, sağ taraf üst üçgendir, bu yüzden ikisi de köşegendir. Sol tarafın köşegeni $D$'dir, yani $(M^{\mathsf T})^{-1}LD = D$. $D$ tersinir olduğundan bu, $L = M^{\mathsf T}$ verir. Böylece
$$ A = LDL^{\mathsf T} , \qquad \mathbf{x}^{\mathsf T}A\mathbf{x} = (L^{\mathsf T}\mathbf{x})^{\mathsf T}D(L^{\mathsf T}\mathbf{x}) = \sum_{k=1}^n d_k\, (L^{\mathsf T}\mathbf{x})_k^2 . $$ {#eq:ldlt}
$\mathbf{x} \neq \mathbf{0}$ için $L^{\mathsf T}\mathbf{x}$ vektörü sıfır değildir, çünkü $L^{\mathsf T}$ tersinirdir ve her $d_k > 0$'dır. Bu yüzden toplam pozitiftir.
:::

::: lean thm:positive-definite-tests
:::

@eq:ldlt ayrışımı akılda tutmaya değer. Satır değiştirme gerektirmeyen bir simetrik matris için yok etmenin çarpanları üst çarpanı zaten verir: $U = DL^{\mathsf T}$. @eq:ldlt formülü ayrıca enerjiyi, pivotların katsayı olduğu bir kareler toplamı olarak yazar. Elle [tam kareye tamamlama]{.idx} işleminin yaptığı da budur. Örneğin $2x^2 + 2xy + 2y^2 = 2(x + \tfrac12 y)^2 + \tfrac32 y^2$ ifadesinin pivotları 2 ve $\tfrac32$, çarpanı $\tfrac12$'dir.

::: example ex:sym-second-difference (İkinci fark matrisi)
@eq:det-second-difference içindeki $K = \begin{bmatrix} 2 & -1 & 0 \\ -1 & 2 & -1 \\ 0 & -1 & 2 \end{bmatrix}$ matrisi beş testin hepsini geçer.

1. Enerji: $\mathbf{x}^{\mathsf T}K\mathbf{x} = 2x_1^2 + 2x_2^2 + 2x_3^2 - 2x_1x_2 - 2x_2x_3 = x_1^2 + (x_2 - x_1)^2 + (x_3 - x_2)^2 + x_3^2$. Bu ifade yalnızca $x_1 = 0$, $x_2 = x_1$, $x_3 = x_2$ olduğunda, yani $\mathbf{x} = \mathbf{0}$ için 0'dır.
2. Özdeğerler: $2 - \sqrt2$, $2$ ve $2 + \sqrt2$; özvektörleri $(1, \sqrt2, 1)$, $(1, 0, -1)$ ve $(1, -\sqrt2, 1)$.
3. Çarpanlar: 1. testteki kareler toplamı, satırları $(1, 0, 0)$, $(-1, 1, 0)$, $(0, -1, 1)$ ve $(0, 0, -1)$ olan $4 \times 3$ fark matrisi $R$ için $\|R\mathbf{x}\|^2$'dir. Sütunları bağımsızdır ve $R^{\mathsf T}R = K$.
4. Minörler: $\det K_1 = 2$, $\det K_2 = 3$, $\det K_3 = 4$.
5. Pivotlar: $2$, $\tfrac32$, $\tfrac43$; bunlar @eq:pivot-minors içindeki $\tfrac21$, $\tfrac32$, $\tfrac43$ oranlarıdır.
:::

Hangi testi kullanmalısınız? $\begin{bmatrix} a & b \\ b & c \end{bmatrix}$ biçimindeki bir $2 \times 2$ matris için en hızlısı minörlerdir: $a > 0$ ve $ac - b^2 > 0$. Büyük bir matris için, @sec:cholesky kısmındaki Cholesky ayrışımı biçiminde 5. test, programların kullandığı yöntemdir ve maliyeti yaklaşık $n^3/3$ işlemdir. 3. test ispatlar içindir: @ex:gram içindeki $A^{\mathsf T}A$ matrisi gibi $R^{\mathsf T}R$ biçimindeki bir matris pozitif yarı tanımlıdır ve $R$'nin sütunları bağımsızsa pozitif tanımlıdır (@exr:sym-ata). 1. test tanımın kendisidir ve pozitif tanımlı matrislerin toplamının pozitif tanımlı olduğunu göstermek için yararlıdır (@exr:sym-sum-pd).

Yarı tanımlı bir matris için 1, 2 ve 3. testler, aynı ispatlarla “$> 0$” yerine “$\ge 0$” ile ve 3. testte herhangi bir $R$ ile geçerlidir. 4. test yarı tanımlı matrislere taşınmaz: $\begin{bmatrix} 0 & 0 \\ 0 & -1 \end{bmatrix}$ matrisinin öncü minörleri 0 ve 0'dır, enerjisi $-y^2$ ise negatiftir. Doğru testi @exr:sym-sylvester-semidefinite verir.

::: pitfall pit:sym-minors-negative
Negatif tanımlı bir matrisin öncü minörlerinin hepsinin negatif olduğu doğru değildir. İşaretleri dönüşümlü olur: $\det A_k$ ifadesi $(-1)^k$ işaretini taşır, çünkü pozitif tanımlı $B = -A$ için $\det(-B_k) = (-1)^k\det B_k$. Örneğin 2 boyutlu $-I$ matrisinin minörleri $-1$ ve $1$'dir.
:::

## Kâse

Pozitif tanımlı bir matris, tek bir çözümü olan bir minimum problemi verir. $A$ pozitif tanımlı olsun ve $f$ fonksiyonunu şöyle tanımlayın:
$$ f(\mathbf{x}) = \tfrac12\mathbf{x}^{\mathsf T}A\mathbf{x} - \mathbf{b}^{\mathsf T}\mathbf{x} . $$
O zaman $A$ tersinirdir (özdeğerleri sıfır değildir) ve $\mathbf{x}^* = A^{-1}\mathbf{b}$ ile $A^{\mathsf T} = A$ kullanan kısa bir hesap şunu verir:
$$ f(\mathbf{x}) - f(\mathbf{x}^*) = \tfrac12(\mathbf{x} - \mathbf{x}^*)^{\mathsf T}A(\mathbf{x} - \mathbf{x}^*) . $$
Sağ taraf, $\mathbf{x} = \mathbf{x}^*$ olmadıkça pozitiftir. Demek ki $A\mathbf{x} = \mathbf{b}$ denkleminin çözümü bir kâsenin en alçak noktasıdır ve $f$'nin seviye eğrileri, merkezi $\mathbf{x}^*$ noktasına taşınmış @cor:principal-axes içindeki elipslerdir. Çok değişkenli bir fonksiyonda, birinci türevlerin sıfır olduğu bir noktadaki ikinci türevler matrisi $A$'nın rolünü oynar. Bu matris pozitif tanımlıysa nokta bir yerel minimumdur. Bu, çok değişkenli analizdeki ikinci türev testidir.

Bir program en alçak noktayı adım adım ararken kâsenin biçimi önem taşır. [En dik iniş]{.idx} yöntemi $\mathbf{x}$ noktasından, $f$'nin en hızlı düştüğü yönde, yani $\mathbf{b} - A\mathbf{x}$ yönünde, $f$ düşmeye devam ettiği sürece ilerler. Her adım, doğrunun bir seviye eğrisine değdiği yerde biter, bu yüzden sonraki adım ona dik olur. @fig:energy-bowl sonucu gösteriyor. $\lambda_{\max}/\lambda_{\min}$ oranı 1'e yakınsa seviye eğrileri hemen hemen çemberdir ve birkaç adım dibe ulaşır. Oran büyükse kâse uzun bir vadidir ve adımlar vadiyi zikzaklarla geçer. Bölüm 13 bu orana bir ad verir: koşul sayısı.

::: figure fig:energy-bowl {fig=a1-energy-bowl width=0.95}
$f(\mathbf{x}) = \tfrac12\mathbf{x}^{\mathsf T}A\mathbf{x}$ üzerinde $(10, 1)$ noktasından en dik iniş ve ilk noktalardan geçen seviye eğrileri. (a) $A = \operatorname{diag}(1, 2)$: $f$, ilk değerinin $10^{-6}$ katının altına 4 adımda düşer. (b) $A = \operatorname{diag}(1, 10)$: adımlar uzun bir vadide zikzak çizerek iner ve 35 adım gerekir.
:::

::: check chk:sym-tests
1. $\begin{bmatrix} 4 & b \\ b & 9 \end{bmatrix}$ matrisi hangi $b$ sayıları için pozitif tanımlıdır?
2. $\begin{bmatrix} 1 & 2 & 0 \\ 2 & 5 & 3 \\ 0 & 3 & 10 \end{bmatrix}$ matrisinin pivotlarını bulun ve pozitif tanımlı olup olmadığına karar verin. Enerjisini bir kareler toplamı olarak yazın.
3. $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ matrisi pozitif tanımlı mı, yarı tanımlı mı, belirsiz mi? Enerjisi 0 olan bir vektör verin.
:::
