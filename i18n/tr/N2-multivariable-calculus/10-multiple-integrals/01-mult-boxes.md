---
title: Bir kutu üzerinde integral
source: content/N2-multivariable-calculus/10-multiple-integrals/01-mult-boxes.md
source_hash: "7af52aa9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N1'de $[a, b]$ kapalı aralığı üzerinde integral aldık. $\mathbb{R}^n$ içinde aynı rolü oynayan en basit kümeler kutulardır: kapalı aralıkların çarpımları. $\mathbb{R}^2$ içindeki bir kutu, kenarları eksenlere paralel olan bir dikdörtgendir. $\mathbb{R}^3$ içindeki bir kutu ise tuğla gibi bir dikdörtgenler prizmasıdır.

::: definition def:box (Kutu)
$\mathbb{R}^n$ içinde bir **kutu** (box), şu kümedir:
$$ Q = [a_1, b_1] \times [a_2, b_2] \times \dots \times [a_n, b_n] = \{ \mathbf{x} \in \mathbb{R}^n : a_i \le x_i \le b_i \text{ şu değerler için: } i = 1, \dots, n \} , $$
Burada her $i$ için $a_i < b_i$'dir. Kutunun hacmi, kenar uzunluklarının çarpımıdır:
$$ v(Q) = (b_1 - a_1)(b_2 - a_2) \cdots (b_n - a_n) . $$
:::

::: lean def:box
:::

$\mathbb{R}^2$ içinde hacim alandır. $\mathbb{R}^1$ içinde bir kutu kapalı bir aralıktır ve hacmi onun uzunluğudur. Bir kutu kapalı ve sınırlıdır, bu yüzden @thm:heine-borel gereğince kompakttır.

## Bir kutunun bölüntüleri

Bir kutuyu daha küçük kutulara ayırmak için, @def:ri-partition tanımındaki gibi her kenarı aralıklara ayırın.

::: definition def:box-partition (Kutu bölüntüsü) {lean="none: this library uses the Lebesgue integral of Mathlib and has no partitions of a box"}
$Q = [a_1, b_1] \times \dots \times [a_n, b_n]$ bir kutu olsun. $Q$ kutusunun bir bölüntüsü, yani bir **kutu bölüntüsü** (partition of a box), her $P_i$ bileşeni $[a_i, b_i]$ aralığının bir bölüntüsü olan bir $P = (P_1, \dots, P_n)$ listesidir. $P_i$, $[a_i, b_i]$ aralığını $I_{i,1}, \dots, I_{i,k_i}$ aralıklarına ayırıyorsa, $P$ bölüntüsünün alt kutuları
$$ R = I_{1,j_1} \times I_{2,j_2} \times \dots \times I_{n,j_n} , $$
kutularıdır. Her $j_1, \dots, j_n$ indis seçimi için bir alt kutu vardır. Her $P'_i$, $P_i$ bölüntüsünün bütün noktalarını içeriyorsa, $Q$ kutusunun bir $P'$ bölüntüsü $P$ bölüntüsünün bir inceltmesidir.
:::

Bir bölüntünün $k_1 k_2 \cdots k_n$ alt kutusu vardır. @fig:mult-box-partition, bir kenarında 4, öbür kenarında 3 aralık bulunan, yani 12 alt kutusu olan bir dikdörtgen bölüntüsünü gösteriyor. İki alt kutu en çok bir yüz boyunca kesişir ve birlikte $Q$ kutusunu doldurur.

::: figure fig:mult-box-partition {fig=n2-box-partition width=0.55}
$Q = [0, 3] \times [0, 2]$ kutusunun bir bölüntüsü. $[0, 3]$ kenarı $0.8$, $1.5$ ve $2.3$ noktalarından, $[0, 2]$ kenarı $0.7$ ve $1.2$ noktalarından kesilmiştir. $4 \cdot 3 = 12$ alt kutu vardır ve $[0.8, 1.5] \times [1.2, 2]$ alt kutusu boyalıdır.
:::

::: lemma lem:mult-volume-sum (Hacimler toplanır) {lean="none: the statement uses partitions of a box, which this library has not defined yet"}
$P$, $Q$ kutusunun bir bölüntüsü olsun. O zaman $P$ bölüntüsünün alt kutularının hacimleri toplamı $v(Q)$ eder.
:::

::: proof
$P_i$, $[a_i, b_i]$ aralığını $k_i$ aralığa ayırsın ve bunların $j$-inci olanının uzunluğunu $h_{i,j}$ ile gösterin. Bu uzunlukların toplamı $b_i - a_i$ eder. Bu $n$ toplamın çarpımını açın:
$$ v(Q) = \prod_{i=1}^n (b_i - a_i) = \prod_{i=1}^n \sum_{j=1}^{k_i} h_{i,j} = \sum_{j_1, \dots, j_n} h_{1,j_1} \cdots h_{n,j_n} . $$
Son toplamın her terimi bir alt kutunun hacmidir ve her alt kutu bir kez görünür.
:::

$Q$ kutusunun iki bölüntüsü $P$ ve $P'$ için bir ortak inceltme vardır: her kenarda $P_i$ ve $P'_i$ bölüntülerinin bütün noktalarını birlikte alırız.

## Alt ve üst toplamlar

$f \colon Q \to \mathbb{R}$ sınırlı olsun. $P$ bölüntüsünün her $R$ alt kutusu için şunlar olsun:
$$ m_R(f) = \inf \{ f(\mathbf{x}) : \mathbf{x} \in R \} , \qquad M_R(f) = \sup \{ f(\mathbf{x}) : \mathbf{x} \in R \} . $$
$f$ fonksiyonunun $P$ için alt toplamı ve üst toplamı şunlardır:
$$ L(f, P) = \sum_R m_R(f) \, v(R) , \qquad U(f, P) = \sum_R M_R(f) \, v(R) , $$ {#eq:mult-sums}
Toplamlarda $P$ bölüntüsünün her $R$ alt kutusu için bir terim vardır. $f \ge 0$ ve $n = 2$ olduğunda $m_R(f) \, v(R)$ terimi, bu bölümün başındaki @fig:mult-riemann-boxes içindeki gibi, tabanı $R$ olan ve $f$'nin grafiğinin altında kalan bir sütunun hacmidir. Yani alt toplam, grafiğin altındaki sütunlardan oluşan bir cismin hacmidir. Üst toplam ise grafiğin altındaki bölgeyi içeren, sütunlardan oluşan bir cismin hacmidir.

::: lemma lem:mult-refinement (İnceltme) {lean="none: the statement uses lower and upper sums over partitions of a box, which this library has not defined yet"}
$f \colon Q \to \mathbb{R}$ sınırlı olsun.

1. $P'$, $P$ bölüntüsünün bir inceltmesiyse $L(f, P) \le L(f, P')$ ve $U(f, P') \le U(f, P)$ olur.
2. $Q$ kutusunun herhangi iki bölüntüsü $P$ ve $P'$ için $L(f, P) \le U(f, P')$ olur.
:::

::: proof
1. $P$ bölüntüsünün her $R$ alt kutusu $P'$ ile $R'$ alt kutularına ayrılır ve bunlar $R$ kutusunun bir bölüntüsünü oluşturur. @lem:mult-volume-sum gereğince hacimleri toplamı $v(R)$ eder. Her $R'$ üzerinde $f$ fonksiyonunun infimumu, daha büyük $R$ kümesi üzerindeki infimumdan küçük değildir, bu yüzden
$$ m_R(f) \, v(R) = \sum_{R' \subseteq R} m_R(f) \, v(R') \le \sum_{R' \subseteq R} m_{R'}(f) \, v(R') . $$
Bütün $R$ kutuları üzerinden toplarsak $L(f, P) \le L(f, P')$ buluruz. Üst toplamlar için ispat aynıdır, yalnızca eşitsizlik ters yöndedir.
2. $P''$, $P$ ve $P'$ bölüntülerinin bir ortak inceltmesi olsun. Her alt kutuda $m_R(f) \le M_R(f)$ olduğundan, tek bir bölüntü için $L(f, P'') \le U(f, P'')$ olur. 1. madde ile birlikte şu elde edilir:
$$ L(f, P) \le L(f, P'') \le U(f, P'') \le U(f, P') . $$
:::

## İntegral

Demek ki hiçbir alt toplam hiçbir üst toplamdan büyük değildir. İntegralin tanımı şimdi N1'deki gibi ilerler.

::: definition def:riemann-integral-box (Bir kutu üzerinde integral) {lean="none: this library uses the Lebesgue integral of Mathlib and has no lower and upper integrals"}
$Q$, $\mathbb{R}^n$ içinde bir kutu ve $f \colon Q \to \mathbb{R}$ sınırlı olsun. $f$ fonksiyonunun alt integrali, $Q$ kutusunun bütün $P$ bölüntüleri üzerinden $L(f, P)$ değerlerinin supremumudur. Üst integrali ise $U(f, P)$ değerlerinin infimumudur. Bunlar eşitse $f$, $Q$ üzerinde integrallenebilirdir ve ortak değerleri $f$ fonksiyonunun $Q$ üzerindeki integralidir:
$$ \int_Q f = \int_Q f(\mathbf{x}) \, d\mathbf{x} . $$
$n = 2$ için $\iint_Q f(x, y) \, dA$ da yazarız ve buna **çift katlı integral** (double integral) deriz. $n = 3$ için $\iiint_Q f(x, y, z) \, dV$ yazarız ve buna **üç katlı integral** (triple integral) deriz. Bunların hepsine **katlı integral** (multiple integral) denir.
:::

@lem:mult-refinement gereğince alt integral, üst integralden büyük değildir. N1'deki ölçüt (@thm:riemann-criterion) aynı ispatla buraya taşınır.

::: proposition prop:mult-riemann-criterion (Bir kutuda Riemann ölçütü) {lean="none: the statement uses lower and upper sums over partitions of a box, which this library has not defined yet"}
Sınırlı bir $f \colon Q \to \mathbb{R}$ fonksiyonu, ancak ve ancak her $\varepsilon > 0$ için $Q$ kutusunun $U(f, P) - L(f, P) < \varepsilon$ olan bir $P$ bölüntüsü varsa integrallenebilirdir. O zaman her $P$ bölüntüsü için $L(f, P) \le \int_Q f \le U(f, P)$ olur.
:::

::: proof
$f$ integrallenebilir ve integrali $I$ ise $L(f, P') > I - \varepsilon/2$ olan bir $P'$ ve $U(f, P'') < I + \varepsilon/2$ olan bir $P''$ seçin. Bunların ortak inceltmesi $P$ için @lem:mult-refinement gereğince $U(f, P) - L(f, P) < \varepsilon$ olur. Tersine, her $P$ bölüntüsü için alt ve üst integraller $L(f, P)$ ile $U(f, P)$ arasındadır, bu yüzden aralarındaki fark her $\varepsilon > 0$ değerinden küçüktür ve integraller eşittir.
:::

::: example ex:mult-xy (Birim karede $xy$ fonksiyonu)
$Q = [0, 1] \times [0, 1]$ üzerinde $f(x, y) = xy$ olsun ve $P$ iki kenarı da $n$ eşit parçaya ayırsın. $R_{ij} = [\frac{i-1}{n}, \frac{i}{n}] \times [\frac{j-1}{n}, \frac{j}{n}]$ alt kutusunun hacmi $1/n^2$'dir. $f$ fonksiyonu $x$ ve $y$ yönünde arttığından, $R_{ij}$ üzerindeki en küçük değeri $(i - 1)(j - 1)/n^2$, en büyük değeri $ij/n^2$'dir. Çift toplam bir çarpıma ayrılır:
$$ L(f, P) = \frac{1}{n^4} \sum_{i=1}^n \sum_{j=1}^n (i - 1)(j - 1) = \frac{1}{n^4} \Big( \sum_{i=1}^n (i - 1) \Big)^2 = \Big( \frac{n - 1}{2n} \Big)^2 . $$
Aynı şekilde $U(f, P) = \big(\frac{n + 1}{2n}\big)^2$ olur. Fark $U - L = \frac{(n+1)^2 - (n-1)^2}{4n^2} = \frac1n$ eder, bu yüzden @prop:mult-riemann-criterion gereğince $f$ integrallenebilirdir. İki toplam da $\frac14$'e yakınsar, dolayısıyla $\iint_Q xy \, dA = \frac14$.
:::

N1'deki gibi (@def:riemann-sum), bir Riemann toplamı her alt kutuda bir $\mathbf{t}_R$ noktası seçer ve $\sum_R f(\mathbf{t}_R) \, v(R)$ toplamını oluşturur. Bu toplam $L(f, P)$ ile $U(f, P)$ arasındadır, bu yüzden integrallenebilir bir fonksiyon için $U(f, P) - L(f, P)$ küçük olduğunda toplam integrale yakındır.

::: check chk:mult-boxes
1. $Q = [0, 1] \times [0, 2]$ üzerinde $f(x, y) = x + y$ olsun ve her kenarı iki eşit aralığa ayırın. $L(f, P)$ ve $U(f, P)$ değerlerini hesaplayın.
2. Sabit bir $c$ fonksiyonunun her $Q$ kutusu üzerinde integrallenebilir olduğunu ve $\int_Q c = c \, v(Q)$ olduğunu gösterin.
:::
