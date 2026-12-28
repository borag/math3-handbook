---
title: Kayan noktada Gram-Schmidt
source: content/C3-numerical-linear-algebra/04-qr-least-squares/05-qrl-gram-schmidt.md
source_hash: "96de6691"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1, Gram-Schmidt yöntemini verdi (@alg:gram-schmidt). Bu kısım yöntemin biçimlerini algoritma olarak yazar, değiştirilmiş Gram-Schmidt'in ortogonallik kaybının neden yalnızca $\kappa$ ile orantılı olduğunu açıklar ve her biçim hakkında bilinenleri belirtir.

## Üç algoritma

Üçünde de $A = [a_1 \cdots a_n]$ matrisinin sütunları bağımsızdır ve çıktı, $Q = [q_1 \cdots q_n]$ ile üst üçgen $R$'dir.

::: algorithm alg:qrl-cgs (Klasik Gram-Schmidt)
1. $j = 1, \dots, n$ için:
2. | $w \leftarrow a_j$
3. | $i = 1, \dots, j - 1$ için: $r_{ij} \leftarrow q_i^{\mathsf T} a_j$, $w \leftarrow w - r_{ij} q_i$
4. | $r_{jj} \leftarrow \lVert w \rVert_2$, $q_j \leftarrow w / r_{jj}$
:::

::: algorithm alg:qrl-mgs (Değiştirilmiş Gram-Schmidt)
1. $j = 1, \dots, n$ için:
2. | $w \leftarrow a_j$
3. | $i = 1, \dots, j - 1$ için: $r_{ij} \leftarrow q_i^{\mathsf T} w$, $w \leftarrow w - r_{ij} q_i$
4. | $r_{jj} \leftarrow \lVert w \rVert_2$, $q_j \leftarrow w / r_{jj}$
:::

Tek fark 3. satırdadır: $q_i^{\mathsf T} a_j$ ile $q_i^{\mathsf T} w$. `CGS` ve `MGS` fonksiyonları iki algoritmayı satır satır izler. İkisinin de maliyeti $2 m n^{2}$ flop'tur. Bu, $m \gg n$ olduğunda Householder QR'nin maliyetidir. İki kez çalıştırılan klasik Gram-Schmidt, 3. satırdaki döngüyü kendi ürettiği vektör üzerinde yeniden yapar ve iki katsayı kümesini toplar:

::: algorithm alg:qrl-cgs2 (İki kez çalıştırılan klasik Gram-Schmidt)
1. $j = 1, \dots, n$ için:
2. | $w \leftarrow a_j$, $i < j$ için $r_{ij} \leftarrow 0$
3. | iki kez tekrarlayın:
4. | | $z \leftarrow w$
5. | | $i = 1, \dots, j - 1$ için: $s \leftarrow q_i^{\mathsf T} z$, $r_{ij} \leftarrow r_{ij} + s$, $w \leftarrow w - s q_i$
6. | $r_{jj} \leftarrow \lVert w \rVert_2$, $q_j \leftarrow w / r_{jj}$
:::

Maliyeti $4 m n^{2}$ flop'tur. Kesin aritmetikte ikinci geçiş $s = 0$ bulur ve hiçbir şeyi değiştirmez. Kayan noktada ise birinci geçişin geride bıraktığı, $q_1, \dots, q_{j - 1}$ boyunca olan bileşenleri yok eder.

## Değiştirilmiş Gram-Schmidt, kılık değiştirmiş Householder QR'dir

Değiştirilmiş Gram-Schmidt'in analizi, Björck ve Paige'in bir gözlemine dayanır [@bjorckpaige1992]. $A$'nın üstüne $n \times n$ boyutunda bir sıfır bloğu koyun ve sonuca Householder QR uygulayın.

::: theorem thm:qrl-mgs-householder (Householder QR olarak değiştirilmiş Gram-Schmidt) {lean="none: the statement compares the runs of two algorithms in pseudocode step by step, and Mathlib has neither of them"}
$A \in \mathbb{R}^{m \times n}$ matrisinin sütunları bağımsız olsun ve @alg:qrl-mgs, $Q = [q_1 \cdots q_n]$ ile $R$'yi versin. $x_1 = 0$ olduğunda $\alpha = -\lVert x \rVert_2$ alınarak @alg:qrl-householder-qr algoritmasını şu matrise uygulayın:
$$ \tilde{A} = \begin{bmatrix} 0_{n \times n} \\ A \end{bmatrix} \in \mathbb{R}^{(n + m) \times n} . $$ {#eq:qrl-padded}
O zaman kesin aritmetikte $k$. adım $\beta_k = 1$ değerini ve uzunluğu $n + m$ olan $v_k = \begin{bmatrix} e_k \\ q_k \end{bmatrix}$ vektörünü kullanır ve üçgen çarpan $-R$'dir.
:::

::: proof
$k$ üzerinden tümevarımla gösteririz: Householder QR'nin $k$. adımından önce, çalışma matrisinin $j \ge k$ olan $j$. sütunu şudur:
$$ \begin{bmatrix} -r_{1j} , \dots , -r_{k - 1, j} , 0 , \dots , 0 \\ w_j^{(k)} \end{bmatrix} , $$
Burada üst kısım $n$ elemanlıdır ve $w_j^{(k)}$, $j$. sütun için değiştirilmiş Gram-Schmidt'in $w$ vektörünün, $q_1, \dots, q_{k - 1}$ için $k - 1$ çıkarmadan sonraki hâlidir. $k = 1$ için bu, @eq:qrl-padded ile aynıdır, çünkü $w_j^{(1)} = a_j$.

$k$. adım, $k$. sütunun $k$. satırdan aşağıya doğru elemanları üzerinde çalışır. Bunlar $x = (0, \dots, 0, w_k^{(k)})$ elemanlarıdır ve üstte $n - k + 1$ sıfır vardır. $w_k^{(k)}$ vektörü, $k$. sütun için değiştirilmiş Gram-Schmidt'in son $w$ vektörüdür. Bu yüzden $\lVert x \rVert_2 = r_{kk}$ ve $\alpha = -r_{kk}$ olur. Normal vektör $x - \alpha e_1 = (r_{kk}, 0, \dots, 0, w_k^{(k)})$ ve ilk elemanı 1 olacak şekilde ölçeklenince $(1, 0, \dots, 0, q_k)$ olur. Bütün matrisin koordinatlarında bu, $v_k = (e_k, q_k)$ demektir. Normunun karesi $1 + 1 = 2$ olduğundan $\beta_k = 2/(v_k^{\mathsf T} v_k) = 1$ olur. Adım, köşegen eleman olarak $\alpha = -r_{kk}$ değerini saklar.

$j > k$ olan bir sütun için $I - v_k v_k^{\mathsf T}$ yansıması önce $v_k^{\mathsf T} c$ değerini hesaplar. Burada $c$ güncel sütundur. $c$'nin üst kısmının $k$. elemanı 0'dır, bu yüzden $v_k^{\mathsf T} c = q_k^{\mathsf T} w_j^{(k)}$ olur. Bu, @alg:qrl-mgs algoritmasının $r_{kj}$ katsayısıdır. Sonra $c - r_{kj} v_k$ vektörünün üst kısmının $k$. elemanı $-r_{kj}$ olur, üstün öbür elemanları değişmez ve alt kısmı $w_j^{(k)} - r_{kj} q_k = w_j^{(k + 1)}$ olur. Bu, $k + 1$ için iddiadır. $n$ adımdan sonra $j$. sütunun üst kısmında $-r_{1j}, \dots, -r_{j - 1, j}$ ve köşegen eleman $-r_{jj}$ bulunur, yani üçgen çarpan $-R$'dir.
:::

İki program aynı sayılar üzerinde aynı işlemleri yapar. Householder QR'nin fazladan işlemleri sıfır toplamaları ile 0 ve 1 çarpımlarıdır ve bunlar kesindir. Bu yüzden özdeşlik kayan noktada da geçerlidir. `TestMGSPadded` testi, $\kappa = 10^{2}$, $10^{8}$ ve $10^{14}$ için `MGS`'yi $A$ üzerinde, `HouseholderQR`'yi @eq:qrl-padded üzerinde çalıştırır. $\hat{R}_H = -\hat{R}$, $\hat{\beta}_k = 1$ ve $\hat{v}_k$'nın alt kısımlarının $\hat{q}_k$'ya eşit olduğunu bulur, hepsi son bite kadar.

Bu nedenle değiştirilmiş Gram-Schmidt'in $\hat{R}$ matrisi, @thm:qrl-householder-stable teoreminin @eq:qrl-padded matrisine uygulanmasıyla geriye doğru kararlıdır. $\hat{q}_k$ vektörleri yalnızca yansıma vektörlerinin alt kısımlarıdır ve hiçbir şey onların ortogonal olmasını zorlamaz (@exr:qrl-padded-q). Björck ve Paige onları @thm:qrl-householder-stable teoremindeki ortogonal çarpanla karşılaştırır ve ortogonallik kayıplarını $u \kappa$'nın bir katıyla sınırlar [@bjorckpaige1992].

## Bilinenler

::: theorem thm:qrl-mgs-orthogonality (Gram-Schmidt'in ortogonallik kaybı) {lean="none: the rounding model is an assumption about the hardware, as in A2, and the constants are only quoted from the literature"}
$A \in \mathbb{R}^{m \times n}$ tam sütun rankına sahip olsun, $\kappa = \kappa_2(A)$ olsun ve $c_1$ ile $c_2$, yalnızca $m$ ve $n$'ye bağlı sabitleri göstersin. @eq:bks-model altında:

1. $c_1 u \kappa < 1$ ise değiştirilmiş Gram-Schmidt, $\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2 \le c_2 u \kappa / (1 - c_1 u \kappa)$ olan bir $\hat{Q}$ hesaplar [@bjorck1967; @bjorckpaige1992].
2. $c_1 u \kappa^{2} < 1$ ise klasik Gram-Schmidt, $\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2 \le c_2 u \kappa^{2}$ olan bir $\hat{Q}$ hesaplar [@giraud2005].
3. $c_1 u \kappa < 1$ ise iki kez çalıştırılan klasik Gram-Schmidt, $\lVert I - \hat{Q}^{\mathsf T} \hat{Q} \rVert_2 \le c_2 u$ olan bir $\hat{Q}$ hesaplar [@giraud2005b].

Üç durumda da $\hat{Q} \hat{R} = A + \Delta A$ ve $\lVert \Delta A \rVert_2 \le c_2 u \lVert A \rVert_2$ olur.
:::

Teoremi ispatlamıyoruz. 1. madde @thm:qrl-mgs-householder teoreminden başlar, 2. ve 3. maddeler sütunlar üzerinden bir tümevarım kullanır. @fig:qrl-orthogonality, $60 \times 12$ matrislerde $\kappa = 10$ ile $10^{14}$ arasında `TestOrthogonality` sayılarıyla üç eğimi gösterir. Klasik Gram-Schmidt, $u \kappa^{2} \approx 10^{-2}$ olan $\kappa = 10^{7}$'ye kadar $u \kappa^{2}$'yi izler. $\kappa = 10^{9}$'dan itibaren kaybı 1 mertebesindedir ve hesaplanan sütunlar ortonormal olmaktan çok uzaktır. Değiştirilmiş Gram-Schmidt, aralığın sonuna kadar $u \kappa$'yı izler: kaybı $\kappa = 10^{2}$'de $1.7 \cdot 10^{-14}$, $\kappa = 10^{8}$'de $5.6 \cdot 10^{-9}$'dur. İki kez çalıştırılan klasik biçim ve Householder QR, aralığın her $\kappa$ değeri için $9.5 \cdot 10^{-16}$'nın altında kalır.

::: check chk:qrl-gram-schmidt
1. @alg:qrl-cgs ile @alg:qrl-mgs nerede ayrılır ve hangisi döngünün sonuna kadar $a_j$'nin tamamına ihtiyaç duyar?
2. @thm:qrl-mgs-householder teoreminin ispatında $\beta_k$ neden 1'dir?
3. $\kappa$, $10^{2}$'den $10^{8}$'e çıktığında değiştirilmiş Gram-Schmidt'in kaybı kaç katına çıkar?
:::
