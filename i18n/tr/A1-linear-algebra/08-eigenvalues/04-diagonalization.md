---
title: Köşegenleştirme
source: content/A1-linear-algebra/08-eigenvalues/04-diagonalization.md
source_hash: "f36cd3fd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ matrisine ve onun $\mathbf{v}_1 = (1, 1)$ ile $\mathbf{v}_2 = (1, -2)$ özvektörlerine dönün. Bir $\mathbf{x}$ vektörünü bu tabanda yazın: $\mathbf{x} = c_1\mathbf{v}_1 + c_2\mathbf{v}_2$. O zaman $A\mathbf{x} = 5c_1\mathbf{v}_1 + 2c_2\mathbf{v}_2$ olur. $(c_1, c_2)$ koordinatlarında matris yalnızca birinci koordinatı 5 ile, ikinci koordinatı 2 ile çarpar. Bu, $\begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix}$ köşegen matrisinin etkisidir. @fig:eigenbasis-grid, bu koordinatların ızgarasını $A$'dan önce ve sonra çiziyor.

::: figure fig:eigenbasis-grid {fig=a1-eigenbasis-grid}
(a) $A$'nın özvektör koordinatlarının ızgarası; $\mathbf{v}_1 = (1, 1)$ ve $\mathbf{v}_2 = (1, -2)$ üzerine kurulmuştur ve yarı boyutta çizilmiştir. (b) Izgaranın $A$ altındaki görüntüsü. Her hücre $\mathbf{v}_1$ boyunca 5 katına, $\mathbf{v}_2$ boyunca 2 katına uzar ve ızgaranın çizgileri yönlerini korur. Bu koordinatlarda $A$ bir köşegen matris gibi etki eder.
:::

## Ayrışım

Özvektörleri bir matrisin sütunlarına koyun: $P = [\mathbf{v}_1 \; \mathbf{v}_2]$. Çarpımların sütun kuralına göre $AP = [A\mathbf{v}_1 \; A\mathbf{v}_2] = [5\mathbf{v}_1 \; 2\mathbf{v}_2]$ olur. $P$'nin sütunlarını 5 ve 2 ile çarpmak, $P$'yi sağdan $D = \begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix}$ köşegen matrisiyle çarpmakla aynıdır. Yani $AP = PD$. $P$'nin sütunları bağımsızdır, bu yüzden $P$ tersinirdir ve
$$ A = PDP^{-1} , \qquad \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix} = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix} \begin{bmatrix} 5 & 0 \\ 0 & 2 \end{bmatrix} \frac{1}{3}\begin{bmatrix} 2 & 1 \\ 1 & -1 \end{bmatrix} . $$ {#eq:eig-factor-a}

::: definition def:diagonalizable (Köşegenleştirilebilir matris)
$n \times n$ boyutlu bir $A$ matrisi için şu eşitliği sağlayan $n \times n$ boyutlu tersinir bir $P$ matrisi ve bir $D$ köşegen matrisi varsa $A$ matrisine **köşegenleştirilebilir** (diagonalizable) denir:
$$ A = PDP^{-1} . $$ {#eq:eig-diagonalization}
$A$'yı [köşegenleştirmek]{.idx}, böyle $P$ ve $D$ bulmaktır.
:::

::: lean def:diagonalizable
:::

@eq:eig-diagonalization eşitliğini sağdan sola, bir $\mathbf{x}$ vektörüne uygulanan üç adım olarak okuyun. Önce $P^{-1}\mathbf{x}$, $\mathbf{x}$'in $P$'nin sütunlarının oluşturduğu tabandaki koordinatlarını verir. Sonra $D$ her koordinatı ölçekler. Sonra $P$ koordinatları yeniden bir vektöre çevirir. Bölüm 6'nın diliyle, $D$ aynı dönüşümün başka bir tabandaki matrisidir.

::: theorem thm:diagonalizable-criterion (Bir matris ne zaman köşegenleştirilebilir)
$A$, $n \times n$ boyutlu bir matris olsun. Aşağıdakiler denktir.

1. $A$ köşegenleştirilebilir.
2. $\mathbb{R}^n$'nin $A$'nın özvektörlerinden oluşan bir tabanı vardır.
3. $A$'nın özuzaylarının boyutları toplamı $n$'dir.

Bunlar sağlandığında $A = PDP^{-1}$ olur. Burada $P$'nin sütunları özvektörlerden oluşan bir tabandır ve $D$'nin köşegen elemanları, bu sütunlara karşılık gelen özdeğerlerdir; sıra aynıdır.
:::

::: proof
(1'den 2 çıkar.) $A = PDP^{-1}$ olsun; $P$'nin sütunları $\mathbf{p}_1, \dots, \mathbf{p}_n$, $D$'nin köşegen elemanları $d_1, \dots, d_n$ olsun. O zaman $AP = PD$. $AP$'nin $j$. sütunu $A\mathbf{p}_j$, $PD$'nin $j$. sütunu $d_j\mathbf{p}_j$'dir. Yani $A\mathbf{p}_j = d_j\mathbf{p}_j$. $P$ tersinir olduğundan sütunları bağımsızdır ve @thm:invertible-elementary gereğince sıfırdan farklıdır. Böylece her $\mathbf{p}_j$, $d_j$ için bir özvektördür ve $n$ sütun $\mathbb{R}^n$'nin bir tabanını oluşturur.

(2'den 1 çıkar.) $\mathbf{p}_1, \dots, \mathbf{p}_n$, $A\mathbf{p}_j = d_j\mathbf{p}_j$ olan özvektörlerden oluşan bir taban olsun. $P$'nin sütunları bunlar, $D$'nin köşegeni $d_1, \dots, d_n$ olsun. Aynı sütun hesabı $AP = PD$ verir. $P$'nin sütunları bağımsızdır, bu yüzden $P$ tersinirdir ve $A = PDP^{-1}$ olur.

(2'den 3 çıkar.) Taban vektörlerini özdeğerlerine, $\lambda_1, \dots, \lambda_k$'ye göre gruplayın. $\lambda_i$ için olan $m_i$ vektör $E_{\lambda_i}$ içinde bağımsız vektörlerdir, dolayısıyla $m_i \le \dim E_{\lambda_i}$. O zaman $n = m_1 + \dots + m_k \le \sum \dim E_{\lambda_i}$ olur ve @prop:eig-union-independent gereğince $\sum \dim E_{\lambda_i} \le n$ olur. Yani toplam $n$'dir.

(3'ten 2 çıkar.) Bütün özuzayların tabanlarını birleştirin. @prop:eig-union-independent gereğince liste bağımsızdır ve $n$ vektörü vardır. Dolayısıyla özvektörlerden oluşan, $\mathbb{R}^n$'nin bir tabanıdır.
:::

::: lean thm:diagonalizable-criterion
:::

En sık karşılaşacağınız özel durum şudur.

::: corollary cor:distinct-eigenvalues (Farklı özdeğerler)
$n$ tane farklı gerçek özdeğeri olan $n \times n$ boyutlu bir matris köşegenleştirilebilirdir.
:::

::: proof
$n$ özdeğerin her biri için bir özvektör seçin. @thm:eigenvectors-independent gereğince bunlar $\mathbb{R}^n$ içinde $n$ bağımsız vektördür, yani bir taban oluştururlar. @thm:diagonalizable-criterion teoremini uygulayın.
:::

::: lean cor:distinct-eigenvalues
:::

Bunun karşıtı yanlıştır. $I$ birim matrisinin yalnızca 1 özdeğeri vardır ve zaten köşegendir. @ex:eig-eigenspaces-b içindeki $B$ matrisinin 1 özdeğeri katlıdır ve özuzaylarının boyutları 2 ile 1'dir, toplam 3 eder. Yani $B$ köşegenleştirilebilirdir; $P$, $(-1, 1, 0)$, $(-1, 0, 1)$, $(1, 1, 1)$ vektörlerinden kurulur ve $D = \operatorname{diag}(1, 1, 4)$ olur.

::: example ex:eig-not-diagonalizable (Bir karşı örnek)
$S = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kayması köşegenleştirilebilir değildir. @ex:eig-eigenspaces-shear gereğince tek özuzayı $x$ eksenidir, boyutu 1'dir ve $1 < 2$. $Q = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ dönmesi de gerçek matrislerle köşegenleştirilebilir değildir, çünkü hiç gerçek özvektörü yoktur. @sec:complex-eigenvalues, karmaşık sayılara izin verildiğinde $Q$'nun köşegenleştirilebilir olduğunu ama $S$'nin olmadığını gösterir.
:::

## Kuvvetler

Ayrışım, matris kuvvetlerini sayı kuvvetlerine çevirir. $A^2 = PDP^{-1}PDP^{-1}$ ifadesinde ortadaki çarpanlar sadeleşip $I$ olur, yani $A^2 = PD^2P^{-1}$. Aynı biçimde, $k$ üzerinden tümevarımla,
$$ A^k = PD^kP^{-1} , \qquad D^k = \operatorname{diag}(d_1^k, \dots, d_n^k) . $$ {#eq:eig-powers}
$A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ ve @eq:eig-factor-a için,
$$ A^k = \begin{bmatrix} 1 & 1 \\ 1 & -2 \end{bmatrix} \begin{bmatrix} 5^k & 0 \\ 0 & 2^k \end{bmatrix} \frac{1}{3}\begin{bmatrix} 2 & 1 \\ 1 & -1 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} 2 \cdot 5^k + 2^k & 5^k - 2^k \\ 2 \cdot 5^k - 2 \cdot 2^k & 5^k + 2 \cdot 2^k \end{bmatrix} . $$ {#eq:eig-powers-a}
$k = 1$ için bu, olması gerektiği gibi $\frac{1}{3}\begin{bmatrix} 12 & 3 \\ 6 & 9 \end{bmatrix} = A$ verir. $k = 10$ için $A^{10}$'un elemanlarını dört kuvvetle ve hiç matris çarpımı yapmadan verir.

Formül, büyük $k$ için $A^k\mathbf{x}$'in biçimini de gösterir. $\mathbf{x} = c_1\mathbf{v}_1 + c_2\mathbf{v}_2$ yazın. O zaman
$$ A^k\mathbf{x} = c_1 5^k\mathbf{v}_1 + c_2 2^k\mathbf{v}_2 = 5^k\Big(c_1\mathbf{v}_1 + c_2 (2/5)^k\mathbf{v}_2\Big) . $$
$(2/5)^k \to 0$ olduğundan, $c_1 \neq 0$ iken $A^k\mathbf{x}$'in yönü $\mathbf{v}_1$'in yönüne yaklaşır. Büyüklüğü en fazla olan özdeğer kazanır. @fig:diagonal-powers bunu, noktalar sayfada kalsın diye, özdeğerleri $5/4$ ve $1/2$ olan $A/4$ matrisi için gösteriyor.

::: figure fig:diagonal-powers {fig=a1-diagonal-powers width=0.85}
$\mathbf{x}_0 = (0, 1.5) = 0.5\,\mathbf{v}_1 - 0.5\,\mathbf{v}_2$ ve $k = 0, \dots, 8$ için $\mathbf{x}_k = (A/4)^k\mathbf{x}_0$ noktaları. (a) Olağan koordinatlarda yol, $\mathbf{v}_1$'in özdoğrusuna doğru bükülür. (b) $(c_1, c_2)$ özvektör koordinatlarında birinci koordinat her adımda $5/4$ katına çıkar, ikinci koordinat $1/2$ katına iner ve hiçbir karışma olmaz.
:::

::: example ex:eig-diagonalize-three ($3 \times 3$ boyutlu bir matrisi köşegenleştirmek)
@ex:eig-method içindeki $C = \begin{bmatrix} 3 & 0 & 0 \\ 1 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix}$ matrisinin boyutu 1 olan $E_3$ ve boyutu 2 olan $E_2$ özuzayları vardır. Toplam 3'tür, bu yüzden
$$ C = PDP^{-1} , \qquad P = \begin{bmatrix} 1 & 0 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix} , \quad D = \begin{bmatrix} 3 & 0 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 2 \end{bmatrix} . $$
$CP = PD$ eşitliğini sütun sütun kontrol edebilirsiniz: $C(1, 1, 0) = (3, 3, 0)$, $C(0, 1, 0) = (0, 2, 0)$ ve $C(0, 0, 1) = (0, 0, 2)$. Sonra $P^{-1} = \begin{bmatrix} 1 & 0 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ ile $C^k = PD^kP^{-1}$ şunu verir:
$$ C^k = \begin{bmatrix} 3^k & 0 & 0 \\ 3^k - 2^k & 2^k & 0 \\ 0 & 0 & 2^k \end{bmatrix} . $$
:::

## Yöntem

$n \times n$ boyutlu bir $A$ matrisini köşegenleştirmek için:

1. @sec:eigenspaces kısmındaki gibi özdeğerleri ve her özuzayın bir tabanını bulun.
2. Boyutları toplayın. Toplam $n$'den küçükse durun: $A$ köşegenleştirilebilir değildir.
3. Taban vektörlerini $P$'nin sütunlarına koyun ve her sütunun özdeğerini $D$'nin köşegeninde aynı yere yazın.
4. $AP = PD$ eşitliğini kontrol edin. Bu kontrol için ters gerekmez.

::: pitfall pit:eig-order
$P$'nin sütunlarının sırası ile $D$'nin köşegeninin sırası uyuşmalıdır. $P = [\mathbf{v}_2 \; \mathbf{v}_1]$ ise $D = \operatorname{diag}(2, 5)$ almalısınız. $P = [\mathbf{v}_1 \; \mathbf{v}_2]$ ve $D = \operatorname{diag}(2, 5)$ ise $PDP^{-1}$ çarpımı $A$ değil, başka bir matristir.
:::

::: pitfall pit:eig-diag-invertible
Köşegenleştirilebilir olmak ile tersinir olmak farklı özelliklerdir. @ex:eig-gallery içindeki $\frac{1}{5}\begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}$ izdüşümü köşegenleştirilebilirdir, $D = \operatorname{diag}(1, 0)$ olur, ama tersinir değildir. $S$ kayması tersinirdir, $\det S = 1$, ama köşegenleştirilebilir değildir. Tersinirliği sıfır özdeğeri belirler (@prop:eig-zero-singular). Köşegenleştirilebilirliği ise özuzayların boyutları belirler.
:::

::: pitfall pit:eig-a-not-d
$A$ ile $D$ matrisleri eşit değildir ve $A^k$, $D^k$ değildir. $D$'nin kuvvetleri kolaydır ama $A^k$'ye geri dönmek için $P$ ve $P^{-1}$ ile çarpmanız gerekir.
:::

::: check chk:eig-diagonalization
1. $\begin{bmatrix} 1 & 2 \\ 0 & 3 \end{bmatrix}$ matrisini köşegenleştirin.
2. $3 \times 3$ boyutlu bir matrisin özdeğerleri 1, 2 ve 3'tür. Köşegenleştirilebilir mi? Nedenini yazın.
3. $D = \operatorname{diag}(1, -1)$ olmak üzere $A = PDP^{-1}$ olsun. $A^{2}$'yi $P$ kullanmadan bulun.
:::
