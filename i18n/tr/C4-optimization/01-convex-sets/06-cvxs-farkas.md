---
title: Farkas lemması ve alternatif teoremleri
source: content/C4-optimization/01-convex-sets/06-cvxs-farkas.md
source_hash: "f06331b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$Ax = b$ doğrusal denklem sisteminin ya bir çözümü vardır ya da $A^{\mathsf T} y = 0$ ve $b^{\mathsf T} y \ne 0$ koşullarını sağlayan bir $y$ vektörü vardır: denklemlerin, $c \ne 0$ olmak üzere $0 = c$ biçiminde okunan bir bileşimi. Bu, A1'deki şu önermedir: $b$ ancak ve ancak $A^{\mathsf T}$'nin sıfır uzayına ortogonalse sütun uzayındadır. Farkas lemması, aynı önermenin $x \ge 0$ koşullu denklemler için olan hâlidir. İspat, @thm:cvxs-separation ile verilen ayırmanın sütunların konisine uygulanmasıdır.

## Farkas lemması

::: theorem thm:cvxs-farkas (Farkas lemması) {lean="none: Mathlib has no matrix form of the Farkas lemma and no proof that a finitely generated cone is closed"}
$A$, $m \times k$ boyutlu bir matris ve $b \in \mathbb{R}^m$ olsun. Aşağıdaki iki sistemden tek birinin çözümü vardır.

1. $x \in \mathbb{R}^k$ olmak üzere $Ax = b$ ve $x \ge 0$.
2. $y \in \mathbb{R}^m$ olmak üzere $A^{\mathsf T} y \ge 0$ ve $b^{\mathsf T} y < 0$.
:::

::: proof
İkisinin birden çözümü olamaz: $x$ birinci sistemi, $y$ ikinci sistemi çözerse şu çelişki çıkar:
$$ 0 \le (A^{\mathsf T} y)^{\mathsf T} x = y^{\mathsf T} A x = y^{\mathsf T} b < 0 , $$
çünkü $A^{\mathsf T} y \ge 0$ ve $x \ge 0$. Şimdi birinci sistemin çözümü olmasın. O zaman $b$, $A$'nın sütunlarının oluşturduğu $K = \{ Ax : x \ge 0 \}$ konisinde değildir. Bu koni dışbükeydir ve @prop:cvxs-cone-closed gereğince kapalıdır. $p = P_K(b)$ ve $y = p - b \ne 0$ olsun. @lem:cvxs-cone-projection gereğince her $z \in K$ için $\langle y, z \rangle \ge 0$ ve $\langle y, p \rangle = 0$ olur. $z = a_i$, yani $A$'nın sütunları alınırsa $A^{\mathsf T} y \ge 0$ elde edilir. Ayrıca $b^{\mathsf T} y = \langle p - y, y \rangle = 0 - \lVert y \rVert^2 < 0$.
:::

Bu, **Farkas lemması** (Farkas's lemma) olarak bilinir [@farkas1902]. İki sistemden tek birinin çözümü olduğunu söyleyen bu türden bir önermeye **alternatif teoremi** (theorem of the alternative) denir. Değeri, sertifikadadır. $Ax = b$, $x \ge 0$ sisteminin çözümü olduğunu göstermek için bir $x$ çözümü gösterilir. Çözümü olmadığını göstermek için ikinci sistemin bir $y$ vektörü gösterilir ve herkes $A^{\mathsf T} y \ge 0$ ile $b^{\mathsf T} y < 0$ koşullarını birkaç çarpmayla kontrol edebilir. Bütün $x$'ler üzerinde arama yapmak hiçbir zaman gerekmez.

Koni dilinde, @eq:cvxs-dual-finite, $A^{\mathsf T} y \ge 0$ koşulunun $y \in K^*$ demek olduğunu söyler. Yani lemma şunu söyler: ya $b \in K$ ya da $\langle y, b \rangle < 0$ olan bir $y \in K^*$ vardır. 0'dan geçen $\{ z : \langle y, z \rangle = 0 \}$ hiperdüzleminin bir yanında koni, öbür yanında $b$ kesin olarak yer alır. @fig:cvxs-farkas içindeki resim iki durumu da gösterir.

::: figure fig:cvxs-farkas {fig=c4-cvxs-farkas width=0.95}
Konisi birinci bölge olan $a_1 = (1, 0)$, $a_2 = (1, 1)$ ve $a_3 = (0, 1)$ sütunları için @thm:cvxs-farkas teoreminin iki durumu. (a) $b = (2, 3)$ konidedir ve $Ax = b$ sisteminin $x = (0, 2, 1) \ge 0$ çözümü vardır. (b) $b = (1, -1)$ koninin dışındadır. Koniye izdüşümü $p = (1, 0)$'dır ve $y = p - b = (0, 1)$ bir sertifikadır: $A^{\mathsf T} y = (0, 1, 1) \ge 0$ ve $\langle b, y \rangle = -1 < 0$. $\langle y, z \rangle = 0$ doğrusu $b$'yi koniden ayırır.
:::

Örnek: $A$'nın sütunları $(1, 0)$, $(1, 1)$ ve $(0, 1)$ olsun. Bunlar $\mathbb{R}^2_+$ birinci bölgesini üretir. $b = (2, 3)$ için birinci sistemin $x = (0, 2, 1)$ çözümü ve daha pek çok çözümü vardır. $b = (1, -1)$ için hiç çözümü yoktur, çünkü koninin her noktasının ikinci koordinatı negatif değildir. Sertifika $y = (0, 1)$'dir: $A^{\mathsf T} y = (0, 1, 1) \ge 0$ ve $b^{\mathsf T} y = -1 < 0$.

İspat, sertifikayı $b$'yi sütunların konisine izdüşürerek bulur. İzdüşüm, $x \ge 0$ koşullu bir en küçük kareler problemidir:
$$ \text{minimize edin: } \lVert Ax - b \rVert \quad \text{kısıtlar: } x \ge 0 . $$ {#eq:cvxs-nnls}
@lem:cvxs-cone-projection gereğince, $w \ge 0$ için $z = Aw$ alınırsa, bir $x \ge 0$ noktası ancak ve ancak $r = b - Ax$ artığı $A^{\mathsf T} r \le 0$ ve $x^{\mathsf T} A^{\mathsf T} r = 0$ koşullarını sağlıyorsa @eq:cvxs-nnls problemini çözer. Son toplamın her $x_j (A^{\mathsf T} r)_j$ terimi $\le 0$'dır, bu yüzden her biri 0'dır: $x_j > 0$ olan bir sütun için $(A^{\mathsf T} r)_j = 0$ olur. C. Lawson ve R. Hanson'ın yöntemi, kullanımdaki sütunların bir $P$ kümesini tutar. $\lVert Ax - b \rVert$'nin en hızlı azaldığı yön olan, $(A^{\mathsf T} r)_j > 0$ değeri en büyük $j$ sütununu ekler [@lawson1974]. Sonra $P$'deki sütunlar üzerinde bir en küçük kareler problemi çözer ve bir ağırlık negatif olacaksa $x \ge 0$ sınırına geri adım atar.

::: algorithm alg:cvxs-nnls-cone (Sonlu üreteçli bir koniye negatif olmayan en küçük karelerle izdüşüm) {lean="none: the routine is an iterative method on floating point numbers, and Mathlib has no specification for its output"}
1. $x \leftarrow 0$, $P \leftarrow \emptyset$
2. yineleyin:
3. | $r \leftarrow b - Ax$, $w \leftarrow A^{\mathsf T} r$
4. | her $j \notin P$ için $w_j \le \text{tol}$ ise: durun
5. | $j \notin P$ indisleri arasından $w_j$ değeri en büyük olanı $P$'ye ekleyin
6. | yineleyin:
7. | | $z \leftarrow$ $P$'nin sütunları üzerindeki en küçük kareler çözümü, $j \notin P$ için $z_j = 0$
8. | | her $j \in P$ için $z_j > \text{tol}$ ise: $x \leftarrow z$ alın ve bu döngüden çıkın
9. | | $\alpha \leftarrow \min \{ x_j / (x_j - z_j) : j \in P , \ z_j \le \text{tol} \}$, $x \leftarrow x + \alpha (z - x)$
10. | | $x_j \le \text{tol}$ olan her $j$'yi $P$'den çıkarın ve $x_j \leftarrow 0$ yapın
11. $x$ ve $r = b - Ax$ döndürün; $r \ne 0$ ise $y = -r$, @thm:cvxs-farkas için bir sertifikadır
:::

`convex` paketinin `NNLS` fonksiyonu algoritmayı çalıştırır, `Farkas` fonksiyonu ise ya bir $x$ çözümü ya da $y = -r = p - b$ sertifikasını döndürür. En küçük kareler adımı normal denklemleri kullanır. Bu, bu bölümün küçük örnekleri için güvenlidir; C3, Bölüm 4, QR ayrışımıyla kararlı yöntemleri verir. `TestNNLSConditions` testi, 200 rastgele problemde $x \ge 0$, $A^{\mathsf T} r \le 0$ ve $x_j (A^{\mathsf T} r)_j = 0$ koşullarını kontrol eder. `TestFarkasCertificate` testi de yukarıdaki örneğin $y = (0, 1)$ sertifikasını bulur.

## Eşitsizlikler

Bu ciltteki sistemlerin çoğu, $x$'in serbest olduğu $Ax \le b$ eşitsizlikleridir. Bunlar lemmaya indirgenir.

::: corollary cor:cvxs-farkas-inequalities (Eşitsizlikler için Farkas lemması) {lean="none: the proof needs the Farkas lemma, which Mathlib does not have in this form"}
$A$, $m \times n$ boyutlu bir matris ve $b \in \mathbb{R}^m$ olsun. Aşağıdaki iki sistemden tek birinin çözümü vardır.

1. $x \in \mathbb{R}^n$ olmak üzere $Ax \le b$.
2. $u \in \mathbb{R}^m$ olmak üzere $u \ge 0$, $A^{\mathsf T} u = 0$ ve $b^{\mathsf T} u < 0$.
:::

::: proof
$x^+, x^- \ge 0$ olmak üzere $x = x^+ - x^-$ yazın ve bir $s = b - Ax \ge 0$ aylak değişkeni ekleyin. O zaman birinci sistem ancak ve ancak $A x^+ - A x^- + s = b$ denkleminin $x^+, x^-, s \ge 0$ olan bir çözümü varsa çözülebilir. Bu, $[A, \ -A, \ I]$ matrisi için @thm:cvxs-farkas teoreminin birinci sistemidir. İkinci sistemi $A^{\mathsf T} u \ge 0$, $-A^{\mathsf T} u \ge 0$, $u \ge 0$ ve $b^{\mathsf T} u < 0$ koşullarını sağlayan bir $u$ ister ve bu, buradaki ikinci sistemdir.
:::

$u$ vektörü eşitsizliklerin nasıl toplanacağını söyler: $u \ge 0$ olduğu için her $x$ çözümü $u^{\mathsf T} A x \le u^{\mathsf T} b$ eşitsizliğini sağlar. $A^{\mathsf T} u = 0$ ve $b^{\mathsf T} u < 0$ ile bu eşitsizlik “$0 \le$ negatif bir sayı” biçimini alır. Demek ki çözüm yoktur. Sonuç şunu söyler: çözümü olmayan her sistem bu tek yolla çürütülebilir.

Örnek: @eq:cvxs-diet diyet problemine bir bütçe ekleyin. Çiftlik günde en çok 6 harcayabilir, yani $3x + 2y \le 6$. $Ax \le b$ biçiminde altı satır şunlardır:
$$ -2x - y \le -4 , \quad -x - y \le -3 , \quad -x - 3y \le -6 , \quad 3x + 2y \le 6 , \quad -x \le 0 , \quad -y \le 0 . $$
$u = (1, 1, 0, 1, 0, 0)$ vektörü $\ge 0$'dır ve $A^{\mathsf T} u = (-2 - 1 + 3, \ -1 - 1 + 2) = (0, 0)$ ile $b^{\mathsf T} u = -4 - 3 + 6 = -1 < 0$ olur. Sözle: ilk iki talep toplanınca $3x + 2y \ge 7$ çıkar, bütçe ise $3x + 2y \le 6$ der. Bu, bölümün açılışındaki sınırın ters yönden okunuşudur. `TestDietBudgetCertificate` testi $u$'yu kontrol eder ve `Farkas` ile $A^{\mathsf T} u = 0$, $b^{\mathsf T} u = -1$, $u \ge 0$ sisteminden bir sertifika bulur.

## Gordan teoremi

Kesin eşitsizlikler bir adım daha ister: $Ax < 0$ sistemi ancak ve ancak $Ax \le -\mathbf{1}$ sistemi çözülebilirse çözülebilir; burada $\mathbf{1}$ birlerden oluşan vektördür. Gerçekten, $Ax < 0$ ise yeterince büyük bir $t > 0$ için $tx$, $A(tx) \le -\mathbf{1}$ koşulunu sağlar.

::: corollary cor:cvxs-gordan (Gordan teoremi) {lean="none: the proof needs the Farkas lemma, which Mathlib does not have in this form"}
$A$, $m \times n$ boyutlu bir matris olsun. Aşağıdaki iki sistemden tek birinin çözümü vardır.

1. $x \in \mathbb{R}^n$ olmak üzere $Ax < 0$.
2. $y \in \mathbb{R}^m$ olmak üzere $y \ge 0$, $y \ne 0$ ve $A^{\mathsf T} y = 0$.
:::

::: proof
Birinci sistem ancak ve ancak $Ax \le -\mathbf{1}$ sistemi çözülebilirse çözülebilir. $b = -\mathbf{1}$ ile @cor:cvxs-farkas-inequalities gereğince bu son sistem ancak ve ancak $A^{\mathsf T} y = 0$ ve $-\mathbf{1}^{\mathsf T} y < 0$ koşullarını sağlayan bir $y \ge 0$ varsa çözülemez. $y \ge 0$ için son koşul $y \ne 0$ demektir.
:::

P. Gordan bunu 1873'te, Farkas'tan önce ispatladı [@gordan1873]. Bölüm 3'te bu teorem Fritz John koşulunu verir. Eşitsizlik kısıtlı bir yerel minimumda, amaç fonksiyonunun ve aktif kısıtların gradyanlarının, ağırlıklarının hepsi birden 0 olmayan, negatif olmayan bir bileşimi sıfırdır. T. Motzkin kesin ve zayıf eşitsizlikleri aynı türden tek bir teoremde birleştirdi [@motzkin1936].

::: check chk:cvxs-farkas
1. $x_1 + 2x_2 = -1$, $x \ge 0$ sisteminin çözümü olmadığını gösterin ve bir $y$ sertifikası verin.
2. $x \le 1$ ve $-x \le -2$ eşitsizliklerinin ortak bir çözümü olmadığına dair bir sertifika bulun ve bunu sözle açıklayın.
3. $x_1 - x_2 < 0$, $x_2 - x_1 < 0$ sisteminin çözümü olup olmadığına karar vermek için Gordan teoremini kullanın.
:::
