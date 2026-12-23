---
title: "Reed-Solomon kodları"
source: content/D5-coding-theory/07-reed-solomon-bch/02-rsb-rs.md
source_hash: "42b0ef03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:rsb-rs (Reed-Solomon kodu)
$1 \le k \le n \le q$ olsun ve $\alpha_1, \dots, \alpha_n$, $\mathbb{F}_q$'nun birbirinden farklı elemanları olsun. Bu noktalarla $\operatorname{RS}_q[n, k]$ **Reed-Solomon kodu** (Reed-Solomon code), derecesi $k$'den küçük polinomların değerlendirme kodudur.
:::

::: lean def:rsb-rs
:::

Gösterim noktaları belirtmez. Noktalar kelimeler için önemlidir, ama parametreler için önemli değildir.

::: theorem thm:rsb-rs-mds (Reed-Solomon kodları MDS kodlarıdır)
$1 \le k \le n \le q$ olsun. Noktaların her seçimi için $\operatorname{RS}_q[n, k]$ bir $[n, k, n - k + 1]_q$ kodudur. Demek ki bir MDS kodudur.
:::

::: proof
$f \ne 0$'ın derecesi $k$'den küçük olsun. @thm:pring-roots gereğince en çok $k - 1$ kökü vardır, dolayısıyla kod kelimesinin en az $n - k + 1 \ge 1$ harfi sıfırdan farklıdır. Demek ki hiçbir $f \ne 0$ sıfır kelimesini vermez. Değerlendirme dönüşümü doğrusaldır, dolayısıyla birebirdir ve boyut $k$'dir. En küçük uzaklık, sıfırdan farklı en küçük ağırlıktır (@thm:lcod-min-weight), dolayısıyla $d \ge n - k + 1$'dir. Singleton sınırı (@thm:cbd-singleton) $d \le n - k + 1$ verir.
:::

::: lean thm:rsb-rs-mds
:::

@fig:rsb-mds içinde iki kod kelimesi birbirine olabildiğince yakındır.

::: figure fig:rsb-mds {fig=d5-rsb-mds width=0.62}
$\mathbb{F}_{13}$ üzerinde derecesi 4'ten küçük iki polinom. İşaretli üç noktada uyuşurlar ve başka hiçbir yerde uyuşmazlar, dolayısıyla kod kelimelerinin uzaklığı $12 - 3 = 9$'dur.
:::

Bu uzaklığın bedeli alfabenin büyüklüğüdür, çünkü $q \ge n$'dir. @thm:chan-correct-detect gereğince bir Reed-Solomon kodu $\lfloor (n - k)/2 \rfloor$ hatayı düzeltir. $n - k$ silintiyi de düzeltir, çünkü herhangi $k$ harf interpolasyonla iletiyi belirler.

::: example ex:rsb-rs256 (Baytlar)
$\operatorname{RS}_{256}[255, 223]$ kodu için $d = 33$'tür. Harfleri bayttır. 255 bayt içinde 223 bayt taşır ve her birinde 1 ile 8 arasında yanlış bit bulunan 16 yanlış baytı düzeltir. Aynı $n$, $k$ ve $q$ için @thm:cbd-varshamov içindeki sayma argümanı $d \ge 21$ olan bir kod güvencesi verir, daha fazlasını vermez.
:::

## Üreteç matrisi

$1, x, \dots, x^{k-1}$ iletileri $\operatorname{RS}_q[n, k]$'nin bir üreteç matrisini verir:
$$ G = \begin{bmatrix} 1 & 1 & \cdots & 1 \\ \alpha_1 & \alpha_2 & \cdots & \alpha_n \\ \vdots & \vdots & & \vdots \\ \alpha_1^{k-1} & \alpha_2^{k-1} & \cdots & \alpha_n^{k-1} \end{bmatrix} . $$ {#eq:rsb-generator}
Bu biçimdeki bir matris bir Vandermonde matrisidir (@fig:rsb-vandermonde).

::: proposition prop:rsb-vandermonde (Vandermonde determinantı)
$F$ bir cisim, $k \ge 1$ ve $\alpha_1, \dots, \alpha_k \in F$ olsun. $i$. sütun ile $j = 0, \dots, k - 1$ satırındaki elemanı $\alpha_i^j$ olan $V$ matrisinin determinantı şudur:
$$ \det V = \prod_{1 \le i < j \le k} (\alpha_j - \alpha_i) . $$ {#eq:rsb-vandermonde}
Demek ki $V$, ancak ve ancak $\alpha_i$'ler birbirinden farklıysa tersinirdir.
:::

::: proof
$j = 0, \dots, k - 1$ için $w_j(x) = (x - \alpha_1) \cdots (x - \alpha_j)$ ve $w_0 = 1$ olsun. Bu polinom, $x^j$ ile $1, \dots, x^{j-1}$'in bir bileşiminin toplamıdır. Demek ki $j$ satırına, üstündeki satırların katlarını ekleyerek $w_j(\alpha_1), \dots, w_j(\alpha_k)$ satırını elde edebiliriz. Bunu son satırdan başlayıp yukarı doğru yapın. Determinant değişmez. Yeni matriste $i \le j$ için $w_j(\alpha_i) = 0$'dır, dolayısıyla matris üst üçgenseldir. Köşegen elemanları $w_{i-1}(\alpha_i) = \prod_{l < i} (\alpha_i - \alpha_l)$'dir ve çarpımları iddiayı verir. Çarpım ancak ve ancak hiçbir çarpan sıfır değilse sıfırdan farklıdır.
:::

::: lean prop:rsb-vandermonde
:::

Demek ki $G$'nin herhangi $k$ sütunu bağımsızdır. @prop:cbd-mds-columns gereğince bu, @thm:rsb-rs-mds teoremini ikinci kez ispatlar. $\operatorname{RS}_{16}[15, 5]$ için program ayrıca beş sütunun 1000 rastgele seçimini yapar ve her seferinde rankı 5 bulur.

::: figure fig:rsb-vandermonde {fig=d5-rsb-vandermonde width=0.95}
$\alpha^4 = \alpha + 1$ olmak üzere, $\alpha^0, \dots, \alpha^{14}$ noktaları için $\operatorname{RS}_{16}[15, 5]$'in üreteç matrisi. $e$ sayısının yazılı olduğu hücre $\alpha^e$ elemanıdır. $j$ satırı ile $i$ sütunundaki eleman $\alpha^{ij}$'dir.
:::

## Çarpanlar ve dual kod

Bir Reed-Solomon kodunun duali bir serbestlik daha, her konum için bir çarpan gerektirir.

::: definition def:rsb-grs (Genelleştirilmiş Reed-Solomon kodu)
$1 \le k \le n \le q$ olsun, $\alpha_1, \dots, \alpha_n \in \mathbb{F}_q$ birbirinden farklı, $v_1, \dots, v_n \in \mathbb{F}_q$ de sıfırdan farklı olsun. Bu noktalarla ve çarpanlarla, boyutu $k$ olan **genelleştirilmiş Reed-Solomon kodu** (generalized Reed-Solomon code), kısaca GRS kodu, şudur:
$$ \{ (v_1 f(\alpha_1), \dots, v_n f(\alpha_n)) : f \in \mathbb{F}_q[x], \ \deg f < k \} . $$
:::

::: lean def:rsb-grs
:::

Bu kod, @def:lcod-equivalent anlamında $\operatorname{RS}_q[n, k]$'ye denktir. Demek ki o da bir $[n, k, n - k + 1]_q$ kodudur.

::: theorem thm:rsb-grs-dual (Bir GRS kodunun duali) {lean="none: needs the sum of the values of a polynomial over the nodes with the Lagrange weights and a count of dimensions; the proof is long"}
$1 \le k < n$ olsun. Noktaları $\alpha_i$, çarpanları $v_i$ ve boyutu $k$ olan GRS kodunun duali, noktaları aynı, boyutu $n - k$ ve çarpanları aşağıdaki sayılar olan GRS kodudur:
$$ u_i = \Bigl( v_i \prod_{j \ne i} (\alpha_i - \alpha_j) \Bigr)^{-1} \qquad (1 \le i \le n) . $$ {#eq:rsb-dual-multipliers}
:::

::: proof
$\deg f < k$ ve $\deg g < n - k$ olsun. $p = fg$ çarpımının derecesi en çok $n - 2$'dir. $n$ noktaya uygulanan @prop:dual-lagrange gereğince
$$ p(x) = \sum_{i=1}^{n} p(\alpha_i) \prod_{j \ne i} \frac{x - \alpha_j}{\alpha_i - \alpha_j} . $$
$x^{n-1}$'in katsayılarını karşılaştırın. Solda 0'dır. Sağda $\sum_i p(\alpha_i) \prod_{j \ne i} (\alpha_i - \alpha_j)^{-1}$'dir ve bu $\sum_i v_i f(\alpha_i) \cdot u_i g(\alpha_i)$'ye eşittir. Demek ki ikinci kodun her kelimesi birincinin her kelimesine ortogonaldir. Hem ikinci kodun hem dualin boyutu $n - k$'dir (@thm:lcod-dual-dimension), dolayısıyla eşittirler.
:::

Demek ki $0 \le j < n - k$ için elemanları $u_i \alpha_i^j$ olan matris, GRS kodunun bir parite denetim matrisidir. Bölüm 8 sendromları ondan hesaplar.

::: example ex:rsb-dual (Beş elemanlı cisim üzerinde dört nokta)
$\mathbb{F}_5$'te $0, 1, 2, 4$ noktalarını ve $v_i = 1$ alın. 0 noktası için çarpım $(-1)(-2)(-4) = -8 = 2$'dir, dolayısıyla $u_1 = 3$'tür. Öteki çarpanlar $2, 1, 4$'tür. $k = 2$ için üreteç matrisi ve parite denetim matrisi şunlardır:
$$ G = \begin{bmatrix} 1 & 1 & 1 & 1 \\ 0 & 1 & 2 & 4 \end{bmatrix}, \qquad H = \begin{bmatrix} 3 & 2 & 1 & 4 \\ 0 & 2 & 2 & 1 \end{bmatrix} . $$
$G$'nin birinci satırının $H$'nin satırlarıyla çarpımları $10 = 0$ ve $5 = 0$'dır. İkinci satırınkiler $20 = 0$ ve $10 = 0$'dır.
:::

::: check chk:rsb-rs
1. $\operatorname{RS}_{16}[15, 7]$ kaç hatayı ve kaç silintiyi düzeltir?
2. $\operatorname{RS}_q[n, n]$ hangi koddur, en küçük uzaklığı ve duali nedir?
3. $n = q$ olsun, yani $\mathbb{F}_q$'nun bütün elemanları nokta olsun, ve $v_i = 1$ olsun. $\prod_{a \ne 0} a = -1$ eşitliğini kullanarak bütün $u_i$'leri bulun. $1 \le k < q$ için $\operatorname{RS}_q[q, k]$'nin duali hangi koddur?
:::
