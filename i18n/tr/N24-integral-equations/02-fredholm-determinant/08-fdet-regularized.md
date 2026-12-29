---
title: Düzenlileştirilmiş determinant
source: content/N24-integral-equations/02-fredholm-determinant/08-fdet-regularized.md
source_hash: "0ea5607b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\log |x - y|$ çekirdeğinin köşegen üzerinde değerleri yoktur, dolayısıyla $c_1 = \int k(x, x) \, dx$ integralinin anlamı yoktur. Ama çekirdek $L^2$'dedir ve yalnızca iz sorun çıkarır. Hilbert 1904'te izi determinanttan çıkardı; T. Carleman da 1921'de, geri kalanın $L^2$'deki her çekirdek için var olduğunu gösterdi.

Özdeğerleri $\mu_1, \dots, \mu_n$ olan bir $A$ matrisi için $\det(I - A) = \prod_j (1 - \mu_j)$ ve $\operatorname{tr} A = \sum_j \mu_j$'dir. Demek ki
$$ \det(I - A) \, e^{\operatorname{tr} A} = \prod_{j=1}^n (1 - \mu_j) \, e^{\mu_j} . $$ {#eq:fdet-det2-matrix}
$(1 - z)e^z = 1 - \frac{z^2}{2} - \cdots$ çarpanında $z$'li terim yoktur. Demek ki çarpımın yalnızca $\sum |\mu_j|^2 < \infty$ koşuluna ihtiyaç duyduğunu umabiliriz. Nedeni sonraki eşitsizliktir.

::: lemma lem:fdet-factor (Çarpımın çarpanı) {lean="none: a short estimate that the library does not have in this form"}
Her $z \in \mathbb{C}$ için $|(1 - z) e^z| \le e^{|z|^2/2}$'dir.
:::

::: proof
$z = x + iy$ olsun. O zaman $|(1 - z)e^z|^2 = (1 - 2x + |z|^2) \, e^{2x}$'tir ve $t = |z|^2 - 2x$ ile $1 + t \le e^t$, $|(1 - z)e^z|^2 \le e^{|z|^2}$ verir.
:::

Eşitlik ancak ve ancak $|z|^2 = 2 \operatorname{Re} z$ ise geçerlidir; bu bir çemberdir (@fig:fdet-circle).

::: figure fig:fdet-circle {fig=n24-fdet-circle width=0.86}
$r = 0.5$, $1$ ve $2$ için $|z| = r$ çemberleri üzerinde, $z = re^{i\theta}$'nın $\theta$ açısının fonksiyonu olarak $|(1 - z)e^z| \, e^{-|z|^2/2}$ sayısı (soldaki resim). Bu sayı ancak ve ancak merkezi 1 ve yarıçapı 1 olan çember üzerinde 1'dir (sağdaki resim) ve $z = 1$'de 0'dır.
:::

## Sonlu ranklı operatörler

$H$ ayrılabilir bir karmaşık Hilbert uzayı olsun. Bir Hilbert-Schmidt operatörünün (@def:cst-hilbert-schmidt) normu $\lVert A \rVert_{\mathrm{HS}}$'dir ve $\lVert A \rVert \le \lVert A \rVert_{\mathrm{HS}}$'dir. $A$'nın rankı sonlu olsun ve $V$, $A$'nın görüntü kümesini içeren sonlu boyutlu bir alt uzay olsun. $\det(I - A)$ ve $\operatorname{tr} A$'yı, $V$'ye kısıtlanmaların determinantı ve izi olarak tanımlarız. Daha büyük bir $V$ aynı sayıları verir: küçük uzayın bir tabanıyla başlayan bir tabanda $A$'nın yeni satırları 0'dır. Sonlu sayıda operatör için hepsine ortak bir $V$ alabiliriz. O zaman matrisler için kurallar geçerlidir. Şöyle koyun:
$$ \det\nolimits_2(I - A) = \det(I - A) \, e^{\operatorname{tr} A} = \prod_j (1 - \mu_j) \, e^{\mu_j} . $$

::: theorem thm:fdet-regularized (Düzenlileştirilmiş determinant) {lean="none: the library has no determinant for Hilbert-Schmidt operators"}
$H$ üzerindeki Hilbert-Schmidt operatörlerinin uzayında, sonlu ranklı operatörler için yukarıdaki değerleri alan tam olarak bir sürekli $A \mapsto \det_2(I - A)$ fonksiyonu vardır. Bu fonksiyon, bütün $A$ ve $B$ Hilbert-Schmidt operatörleri için şu özellikleri taşır.

1. $|\det_2(I - A)| \le \exp \big( \tfrac12 \lVert A \rVert_{\mathrm{HS}}^2 \big)$.
2. $|\det_2(I - A) - \det_2(I - B)| \le \lVert A - B \rVert_{\mathrm{HS}} \, \exp \big( \tfrac12 ( \lVert A \rVert_{\mathrm{HS}} + \lVert B \rVert_{\mathrm{HS}} + 1 )^2 \big)$.
3. Ancak ve ancak $I - A$ tersinir değilse $\det_2(I - A) = 0$'dır.
4. $\lambda \mapsto \det_2(I - \lambda A)$, mertebesi en çok 2 olan bir tam fonksiyondur.
:::

İspat planının dört adımı vardır:

1. Sonlu rank için Schur'un üçgensel biçimi ve @lem:fdet-factor 1. sınırı verir.
2. Tek değişkenli bir holomorf fonksiyon için Cauchy kestirimi, 1. sınırı 2. sınıra dönüştürür.
3. 2\. sınır, fonksiyonu yoğun olan sonlu ranklı operatörlerden bütün uzaya genişletir.
4. 3\. madde için $u = Au$'nun bir çözümüne ya da $I - A$'nın tersine yaklaşırız.

::: proof
Bu ispatta $\lVert \cdot \rVert_{\mathrm{HS}}$ yerine $\lVert \cdot \rVert$ yazarız.

*Adım 1.* $A$'nın rankı sonlu olsun ve $V$, $A$'nın görüntü kümesini içersin. @thm:spec-schur gereğince $V$'nin, $A|_V$'nin köşegeninde $\mu_i = \langle v_i, A v_i \rangle$ özdeğerleri olan bir üst üçgensel matrise dönüştüğü bir $v_1, \dots, v_n$ ortonormal tabanı vardır. Demek ki $\sum_i |\mu_i|^2 \le \sum_i |A v_i|^2 \le \lVert A \rVert^2$'dir ve @lem:fdet-factor $|\det_2(I - A)| \le e^{\sum_i |\mu_i|^2/2} \le e^{\lVert A \rVert^2/2}$ verir.

*Adım 2.* $A$ ve $B$'nin rankları sonlu olsun ve $\delta = \lVert A - B \rVert > 0$ olsun. Şu fonksiyon
$$ f(z) = \det\nolimits_2 \big( I - \tfrac12(A + B) - z(A - B) \big) $$
$z$'nin bir polinomu ile doğrusal bir fonksiyonun üstelinin çarpımıdır, dolayısıyla bir tam fonksiyondur. $f(\frac12) = \det_2(I - A)$ ve $f(-\frac12) = \det_2(I - B)$'dir. Buradan, maksimum $-\frac12 \le t \le \frac12$ üzerinden alınmak üzere, $|f(\frac12) - f(-\frac12)| \le \max |f'(t)|$'dir. Merkezi $t$ ve yarıçapı $\frac1\delta$ olan çember üzerinde Cauchy kestirimi (@thm:cif-estimates) ve 1. adım gereğince
$$ |f'(t)| \le \delta \max_{|z| \le \frac12 + \frac1\delta} |f(z)| \le \delta \, \exp \Big( \tfrac12 \big( \tfrac12 \lVert A + B \rVert + \tfrac\delta2 + 1 \big)^2 \Big) . $$
$\lVert A + B \rVert$ ve $\delta$ en çok $\lVert A \rVert + \lVert B \rVert$ olduğundan bu, 2. sınırdır.

*Adım 3.* $A$ bir Hilbert-Schmidt operatörü ve $\Pi_n$, bir $(e_j)$ ortonormal tabanının ilk $n$ vektörünün gerdiği uzay üzerine ortogonal izdüşüm olsun. O zaman $\lVert A - A\Pi_n \rVert^2 = \sum_{j > n} |Ae_j|^2 \to 0$'dır. Demek ki sonlu ranklı operatörler yoğundur. Sonlu ranklı $A_n$'ler için $A_n \to A$ ise 2. sınır gereğince $\det_2(I - A_n)$ sayıları bir Cauchy dizisi oluşturur. Limitleri $A_n$'lerin seçimine bağlı değildir, çünkü iki dizi karıştırılıp tek bir dizi yapılabilir. Bu, tek sürekli genişlemeyi tanımlar. 1\. ve 2. sınırlar limite geçer. 4\. madde için, $\det_2(I - \lambda A_n)$ tam fonksiyonları 2. sınır gereğince sınırlı $\lambda$'lar için düzgün yakınsar. Demek ki limit bir tam fonksiyondur (@thm:cif-weierstrass) ve 1. sınır gereğince en çok $\exp(\frac12 |\lambda|^2 \lVert A \rVert^2)$'dir, dolayısıyla mertebesi en çok 2'dir.

*Adım 4, bir sıfır.* $I - A$ tersinir olmasın. @thm:fred-spectrum gereğince $|u| = 1$ ve $u = Au$ olan bir $u$ vektörü vardır. $A_n \to A$ olan sonlu ranklı $A_n$'ler alın ve $A_n' x = A_n x + \langle u, x \rangle (u - A_n u)$ koyun. Bu operatörün rankı sonludur, $A_n' u = u$'dur ve $\lVert A_n' - A_n \rVert = |u - A_n u| = |(A - A_n)u| \to 0$'dır. Demek ki $A_n' \to A$'dır ve 1 bir özdeğer olduğundan $\det_2(I - A_n') = 0$'dır. Buradan $\det_2(I - A) = 0$'dır.

*Adım 4, sıfır yok.* $I - A$ tersinir olsun. $B = -A(I - A)^{-1}$ koyun. O zaman $B$ bir Hilbert-Schmidt operatörüdür, $(I - A)^{-1} = I - B$'dir ve $(I - A)(I - B) = I$, $A + B - AB = 0$ verir. Sonlu ranklı $A_n, B_n$ operatörleri için $C_n = A_n + B_n - A_n B_n$ olsun. Determinantlar için çarpım kuralı ve $\operatorname{tr} C_n = \operatorname{tr} A_n + \operatorname{tr} B_n - \operatorname{tr} A_nB_n$ şunu verir:
$$ \det\nolimits_2(I - C_n) = \det\nolimits_2(I - A_n) \, \det\nolimits_2(I - B_n) \, e^{- \operatorname{tr} A_n B_n} . $$ {#eq:fdet-det2-product}
$A_n \to A$ ve $B_n \to B$ olsun. O zaman $C_n \to 0$'dır, dolayısıyla sol taraf $\det_2(I) = 1$'e yakınsar. Görüntü kümelerini içeren bir $V$ uzayının bir $(v_i)$ ortonormal tabanı için $|\operatorname{tr} A_nB_n| = |\sum_i \langle A_n^* v_i, B_n v_i \rangle| \le \lVert A_n \rVert \lVert B_n \rVert$'dir ve bu sınırlıdır. Demek ki $|\det_2(I - A_n) \det_2(I - B_n)|$ pozitif bir sayının üstünde kalır ve $\det_2(I - A) \det_2(I - B)$ limiti 0 değildir.
:::

Bu limite, $I - A$ için **düzenlileştirilmiş determinant** (regularized determinant) denir. $\det_2(I - A) = \prod_j (1 - \mu_j) e^{\mu_j}$ formülü, 0'dan farklı özdeğerler katlılıkları kadar yinelenerek, bütün Hilbert-Schmidt operatörleri için doğru kalır [@simon2005, Bölüm 9]. Onu kullanmıyoruz.

## Fredholm determinantıyla bağlantı

$K$, $L^2[a, b]$ üzerinde bir $k$ çekirdekli operatör olsun. @thm:cst-hilbert-schmidt-kernel gereğince, $k \in L^2([a, b]^2)$ ise bir Hilbert-Schmidt operatörüdür ve $\lVert K \rVert_{\mathrm{HS}}^2 = \iint |k|^2$'dir. N7'deki teorem $[0, 1]$ içindir. İspatı yalnızca, $(e_n)$ $L^2(X)$'in bir ortonormal tabanıysa $e_m(x) \, \overline{e_n(y)}$ fonksiyonlarının $L^2(X \times X)$'in bir ortonormal tabanı olmasını kullanır. Demek ki teorem, sonlu bir Borel ölçüsü olan her kompakt $X$ metrik uzayı için doğrudur.

Sürekli bir çekirdek için iki determinant açık bir çarpanla ayrılır:
$$ \det\nolimits_2(I - \lambda K) = D(\lambda) \, \exp \Big( \lambda \int_a^b k(x, x) \, dx \Big) . $$ {#eq:fdet-det2-series}
Bunu ispatlamak için önce $k(x, y) = \sum_{i \le N} a_i(x) b_i(y)$ dejenere olsun ve $A_{ij} = \int b_i a_j$ olsun. $a_j$'leri doğrusal bağımsız alabiliriz. $V$ onların gerdiği uzay olsun. O zaman $K a_j = \sum_i A_{ij} a_i$'dir, dolayısıyla $A$, $K$'nin $V$ üzerindeki matrisidir. Buradan @eq:fdet-degenerate-determinant gereğince $\det(I - \lambda K) = \det(I - \lambda A) = D(\lambda)$'dır ve $\operatorname{tr} K = \sum_i A_{ii} = \int k(x, x) \, dx$'tir.

Sürekli bir $k$, $k_n$ polinomlarının düzgün bir limitidir (@cor:sw-several-variables) ve bunlar dejeneredir. O zaman @thm:fdet-limit gereğince $D_{k_n}(\lambda) \to D_k(\lambda)$'dır ve köşegen üzerindeki integraller yakınsar. $\iint |k_n - k|^2 \to 0$ olduğundan operatörler Hilbert-Schmidt normunda yakınsar. Demek ki @eq:fdet-det2-series, @thm:fdet-regularized teoreminden çıkar.

@eq:fdet-det2-series eşitliğinin sağ tarafı, her matrisin köşegeninde $k(x, x)$ yerine 0 konmuş Fredholm serisidir; Hilbert'in düşüncesi de buydu [@hilbert1904]. Bunu görmek için $c_n$, $\det(k(x_i, x_j))$'nin integrali, $c_n^\circ$ köşegende 0 olan integral ve $t = \int_a^b k(x, x) \, dx$ olsun. Bir determinant her satırın doğrusal bir fonksiyonudur. Demek ki $\det(k(x_i, x_j))$, satırların bütün $J$ kümeleri üzerinden bir toplamdır. $J$'nin teriminde her $i \in J$ satırı yalnızca $k(x_i, x_i)$ köşegen elemanını korur, öteki satırların köşegeninde ise 0 vardır. $J$'de $j$ elemanı olan bir terimin integrali $t^j c^\circ_{n-j}$'dir. Buradan, iki kuvvet serisinin çarpımı gereğince,
$$ c_n = \sum_{j=0}^n \binom nj t^j c^\circ_{n-j} , \qquad D(\lambda) = \sum_{n \ge 0} \frac{(-\lambda)^n}{n!} c_n = e^{-\lambda t} \sum_{n \ge 0} \frac{(-\lambda)^n}{n!} c^\circ_n , $$
$e^{-\lambda t}$ çarpanı öteki tarafa geçer ve bu, iddiadır.

$n = 2$ için, integrali $c_2^\circ$ olan fonksiyon $-k(x, y) k(y, x)$'tir ve köşegen üzerindeki hiçbir değer ortaya çıkmaz.

::: example ex:fdet-det2-min (Bir çekirdek için iki determinant)
$[0, 1]$ üzerinde $k(x, y) = \min(x, y)$ için $D(\lambda) = \cos \sqrt\lambda$ ve $\int_0^1 x \, dx = \frac12$'dir. Demek ki $\det_2(I - \lambda K) = e^{\lambda/2} \cos \sqrt\lambda$'dır. $\lambda = 1$ için bu $.8908$'dir. İki fonksiyonun sıfırları aynıdır. Serileri şunlardır:
$$ \cos \sqrt\lambda = 1 - \frac\lambda2 + \frac{\lambda^2}{24} - \cdots , \qquad e^{\lambda/2} \cos \sqrt\lambda = 1 - \frac{\lambda^2}{12} - \cdots , $$
ve $\frac{1}{12} = \frac12 \iint \min(x, y)^2 \, dx \, dy$'dir.
:::

::: example ex:fdet-det2-log (Köşegeni olmayan bir çekirdek)
$0 < \alpha < \frac12$ ile $[0, 1]$ üzerinde $k(x, y) = |x - y|^{-\alpha}$ olsun. O zaman $k \in L^2$'dir (@exr:fdet-weak-hs) ve $\det_2(I - \lambda K)$, sıfırları tam olarak $k$'nin karakteristik değerleri olan bir tam fonksiyondur. $D$ fonksiyonu yoktur, çünkü köşegen sonsuzdur. $\frac12 \le \alpha < 1$ için $K$ operatörü kompakttır, ama bir Hilbert-Schmidt operatörü değildir ve $\det_2$ de tanımlı değildir.
:::

::: check chk:fdet-regularized
1. $A$, $\begin{bmatrix} \frac12 & 1 \\ 0 & -\frac12 \end{bmatrix}$ matrisi olsun. $\det(I - A)$'yı, $\det_2(I - A)$'yı ve @thm:fdet-regularized teoreminin 1. maddesindeki sınırı hesaplayın.
2. $A$, belki 0 dışında özdeğeri olmayan bir Hilbert-Schmidt operatörü olsun. Sabit bir $\beta$ ile $\det_2(I - \lambda A) = e^{\beta\lambda^2}$ olduğunu gösterin. @thm:ent-hadamard teoremini ve $\lambda = 0$'daki türevi kullanın.
3. $\det_2(I - A) \det_2(I - B)$ neden genel olarak $\det_2((I - A)(I - B))$'ye eşit değildir? Örnek olarak iki $A, B$ sayısı verin.
:::
