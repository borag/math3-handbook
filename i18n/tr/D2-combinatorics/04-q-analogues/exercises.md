---
title: Alıştırmalar
source: content/D2-combinatorics/04-q-analogues/exercises.md
source_hash: "2f4919dc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:qan-small-factorials {level=1}
1. $n \le 5$ için $[n]_q!$ çarpımını açın. Derecenin $\binom{n}{2}$ olduğunu, katsayıların toplamının $n!$ ettiğini ve katsayıların iki yönde de aynı okunduğunu kontrol edin.
2. $m, n \ge 1$ için $[mn]_q = [m]_q \, [n]_{q^m}$ eşitliğini ispatlayın.
:::

::: exercise exr:qan-recurrence-rows {level=1 compute=true}
1. @fig:qan-q-pascal içindeki 7. satırı, $k \le 3$ için @eq:qan-pascal-1 ile hesaplayın.
2. $\binom{7}{3}_q$ değerini @eq:qan-pascal-2 ile ve `examples/D2/qbinom` içindeki `Gaussian` ile kontrol edin.
:::

::: exercise exr:qan-box-count {level=1}
4'ün $3 \times 3$ kutusuna sığan bölüntülerini listeleyin ve @fig:qan-q-pascal içindeki $\binom{6}{3}_q$ polinomunda $q^4$'ün katsayısını bulun. Aynısını 3'ün bölüntüleri için yapın.
:::

::: exercise exr:qan-small-subspaces {level=1 compute=true}
1. $\mathbb{F}_3^2$ uzayının 1 ve 2 boyutlu alt uzaylarını listeleyin ve sayılarını @thm:qan-subspace-count ile kontrol edin.
2. $\mathbb{F}_2^3$ uzayının 7 düzlemini vektör kümeleri olarak listeleyin. Her birini bir $a_1 x_1 + a_2 x_2 + a_3 x_3 = 0$ denklemiyle verin.
3. `examples/D2/qbinom` içindeki `CountSubspaces` programını $p = 2$ ve $n = 5$ için çalıştırın ve sonucu $\binom{5}{k}_2$ ile karşılaştırın.
:::

::: exercise exr:qan-pascal-rules {level=2 lean=true}
1. @thm:qan-pascal içindeki iki kuralı da @eq:qan-gaussian tanımından, @eq:qan-q-add ile ispatlayın.
2. İki kuralı birbirinden çıkarın ve $1 \le k \le n - 1$ için $[k]_q \binom{n-1}{k}_q = [n - k]_q \binom{n-1}{k-1}_q$ eşitliğini elde edin.
:::

::: exercise exr:qan-vandermonde-proof {level=2}
1. Kelimeyi ilk $n$ harfinden sonra keserek $\binom{m + n}{k}_q = \sum_j q^{(m - j)(k - j)} \binom{m}{j}_q \binom{n}{k - j}_q$ eşitliğini ispatlayın.
2. Buradan $\sum_{j=0}^{n} q^{j^2} \binom{n}{j}_q^2 = \binom{2n}{n}_q$ eşitliğini çıkarın. Bu eşitlik $q = 1$ için ne söylüyor?
:::

::: exercise exr:qan-gl2 {level=2 compute=true}
1. $p = 2, 3, 5$ için $|\mathrm{GL}_2(\mathbb{F}_p)|$ değerini @eq:qan-gl-order ile hesaplayın ve değerleri `examples/D2/qbinom` içindeki `CountGL` ile kontrol edin.
2. $\mathrm{SL}_2(\mathbb{F}_p)$, determinantı 1 olan $2 \times 2$ matrislerin kümesi olsun. Her $d \ne 0$ için $A \mapsto \begin{bmatrix} d & 0 \\ 0 & 1 \end{bmatrix} A$ dönüşümünün, determinantı 1 olan matrislerden determinantı $d$ olan matrislere bir eşleme olduğunu gösterin. Buradan $|\mathrm{SL}_2(\mathbb{F}_p)| = p (p^2 - 1)$ eşitliğini çıkarın.
:::

::: exercise exr:qan-containing-line {level=2}
1. $W$, $\mathbb{F}_p^n$ uzayının $i$ boyutlu bir alt uzayı olsun. $W$'yi içeren $k \ge i$ boyutlu alt uzayların sayısının $\binom{n - i}{k - i}_p$ olduğunu gösterin. @thm:qan-subspace-count teoreminin ispatındaki gibi, $W$'nin sıralı bir tabanının bağımsız $\mathbf{v}_1, \dots, \mathbf{v}_k$ vektörlerine genişletilmesiyle oluşan ikilileri sayın.
2. $U$ alt uzayının boyutu $k$ olsun. $U \cap W = \{\mathbf{0}\}$ koşulunu sağlayan $n - k$ boyutlu $W$ alt uzaylarının sayısının $p^{k(n - k)}$ olduğunu gösterin. Hem $U$'dan hem de birbirinden bağımsız $n - k$ vektörden oluşan dizileri sayın.
:::

::: exercise exr:qan-minus-one {level=2}
$n$ çift ve $k$ tek olduğunda $\binom{n}{k}_{-1} = 0$ olduğunu, diğer durumlarda ise $\binom{n}{k}_{-1} = \binom{\lfloor n/2 \rfloor}{\lfloor k/2 \rfloor}$ olduğunu gösterin. @eq:qan-pascal-1 eşitliğini $q = -1$ için kullanın ve $n$ üzerinden tümevarım yapın.
:::

::: exercise exr:qan-rref-proof {level=3}
1. $\mathbb{F}_p$ üzerinde, $k$ pivotlu, indirgenmiş basamak biçimindeki $k \times n$ matrisleri, $n$. sütunda pivot bulunup bulunmamasına göre ayırın. İki sınıfın eleman sayılarının $\binom{n-1}{k-1}_p$ ve $p^k \binom{n-1}{k}_p$ olduğunu gösterin. Bu, @eq:qan-pascal-1 eşitliğini $q = p$ için alt uzaylarla ispatlar.
2. $\mathbb{F}_p^n$ uzayının bir $U$ alt uzayı için $U^{\perp}$, her $\mathbf{u} \in U$ için $\mathbf{u} \cdot \mathbf{x} = 0$ koşulunu sağlayan $\mathbf{x}$ vektörlerinin kümesi olsun. $\dim U^{\perp} = n - \dim U$ ve $(U^{\perp})^{\perp} = U$ olduğunu gösterin ve buradan @eq:qan-symmetry içindeki ilk eşitliği $q = p$ için çıkarın.
:::

::: exercise exr:qan-cauchy-induction {level=3 lean=true}
$P_n(x) = \prod_{i=0}^{n-1} (1 + q^i x)$ olsun. $P_n(x) = (1 + x) \, P_{n-1}(qx)$ eşitliğini gösterin ve bunu ilk kural olan @eq:qan-pascal-1 ile birlikte kullanarak @thm:qan-q-binomial-theorem için tümevarımla ikinci bir ispat verin.
:::

::: exercise exr:qan-alternating-sum {level=3 lean=true}
1. $n \ge 1$ için $\sum_{k=0}^{n} (-1)^k q^{\binom{k}{2}} \binom{n}{k}_q = 0$ olduğunu gösterin.
2. $n$ tek sayı olduğunda $\sum_{k=0}^{n} (-1)^k \binom{n}{k}_q = 0$ olduğunu gösterin. Toplamı $n = 2$ ve $n = 4$ için hesaplayın.
:::

::: lean exr:qan-alternating-sum
:::

::: exercise exr:qan-euler-products {level=3}
1. $F(x) = \prod_{i \ge 0} (1 + q^i x) = \sum_k a_k x^k$ olsun. $F(x) = (1 + x) F(qx)$ olduğunu gösterin, buradan $(1 - q^k) a_k = q^{k-1} a_{k-1}$ eşitliğini çıkarın ve @eq:qan-euler-distinct eşitliğini yeniden ispatlayın.
2. @eq:qan-euler-all eşitliğini $G(x) = \prod_{i \ge 0} (1 - q^i x)^{-1}$ ifadesinden aynı yolla ispatlayın.
3. @eq:qan-euler-distinct eşitliğini $x$ yerine $-x$ alarak @eq:qan-euler-all ile çarpın ve $m \ge 1$ için $\sum_{j + k = m} (-1)^j q^{\binom{j}{2}} / ((q)_j \, (q)_k) = 0$ olduğunu çıkarın.
:::

::: exercise exr:qan-galois-numbers {level=3 compute=true}
$G_n(q) = \sum_{k=0}^{n} \binom{n}{k}_q$ olsun. Böylece $G_n(p)$, $\mathbb{F}_p^n$ uzayının bütün alt uzaylarının sayısıdır.

1. $(q^k - 1) \binom{n}{k}_q = (q^n - 1) \binom{n-1}{k-1}_q$ eşitliğini gösterin.
2. @eq:qan-pascal-1 eşitliğinden $G_{n+1}(q) = 2 G_n(q) + (q^n - 1) G_{n-1}(q)$ eşitliğini çıkarın.
3. $n \le 6$ için $G_n(2)$ değerini hesaplayın ve $G_4(2)$ değerini `CountSubspaces` ile kontrol edin.
:::

::: exercise exr:qan-unimodal {level=4 source=sylvester1878b}
$a_d \ne 0$ olan ve katsayıları negatif olmayan $a_0 + a_1 q + \dots + a_d q^d$ polinomuna, her $i$ için $a_i = a_{d-i}$ ise ve katsayılar tek tepeli ise simetrik tek tepeli polinom deyin.

1. Simetrik tek tepeli bir polinomun, $0 \le 2i \le d$ için $q^i (1 + q + \dots + q^{d - 2i})$ polinomlarının negatif olmayan katsayılı bir toplamı olduğunu gösterin.
2. İki simetrik tek tepeli polinomun çarpımının simetrik tek tepeli olduğunu gösterin. Buradan $[n]_q!$ polinomunun simetrik tek tepeli olduğunu çıkarın.
3. @eq:qan-gaussian oranı bu türden bir çarpım değildir. @thm:qan-unimodal ve @eq:qan-multinomial-product eşitliğini kullanarak her $q$-multinom katsayısının simetrik tek tepeli olduğunu gösterin.
:::

::: exercise exr:qan-symmetric-matrices {level=4 compute=true source=macwilliams1969}
$N_n$, $\mathbb{F}_2$ üzerinde tersinir simetrik $n \times n$ matrislerin sayısı, $M_n$ ise rankı $n - 1$ olan simetrik matrislerin sayısı olsun.

1. Simetrik bir matrisi $A = \begin{bmatrix} B & \mathbf{b} \\ \mathbf{b}^{\mathsf T} & c \end{bmatrix}$ biçiminde yazın; burada $B$ matrisinin boyutu $n - 1$'dir. $N_n = 2^{n-1} (N_{n-1} + M_{n-1})$ olduğunu gösterin.
2. $n \le 5$ için $N_n = 2^{n(n+1)/2} \prod_{i=1}^{\lceil n/2 \rceil} (1 - 2^{1 - 2i})$ eşitliğini bilgisayarla sayarak kontrol edin ve eşitliği ispatlayın.
:::

::: exercise exr:qan-q-lucas {level=4}
$\omega$, $\omega^d = 1$ ve $0 < j < d$ için $\omega^j \ne 1$ koşullarını sağlayan bir karmaşık sayı olsun. $0 \le b, e < d$ olmak üzere $n = ad + b$ ve $k = cd + e$ yazın. $q$-Lucas teoremini ispatlayın:
$$ \binom{n}{k}_{\omega} = \binom{a}{c} \binom{b}{e}_{\omega} . $$
$\prod_{i=0}^{d-1} (1 + \omega^i x) = 1 - (-x)^d$ eşitliğinden ve $q = \omega$ için @eq:qan-q-binomial eşitliğinden başlayın. Teorem $d = 2$ için ne veriyor?
:::
