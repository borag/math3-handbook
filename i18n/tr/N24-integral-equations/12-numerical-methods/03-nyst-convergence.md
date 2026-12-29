---
title: Yöntem neden yakınsar
source: content/N24-integral-equations/12-numerical-methods/03-nyst-convergence.md
source_hash: "b22948d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:fdet-series kısmındaki gibi, $[a, b]$ üzerinde yakınsak bir kural dizisi verilmiş olsun. $n$ numaralı kuralın düğümleri $x_{n,j}$, ağırlıkları $w_{n,j}$'dir; $\sum_j |w_{n,j}|$ toplamlarının ortak bir $W$ sınırı vardır ve kurallar her sürekli fonksiyon için integrale yakınsar. Gauss kuralları, yamuk kuralları ve Simpson kuralları bu türdendir. Orada ağırlıklar pozitiftir, dolayısıyla $\sum_j |w_{n,j}| = b - a$'dır. Keyfî ağırlıklar için sınır, Banach-Steinhaus teoremi gereğince yakınsaklıktan çıkar (@prop:omap-quadrature).

$K_n$, bu kuralların @eq:nyst-operator operatörleri olsun. $K$'ye normda yakınsamazlar. Daha zayıf iki özellikleri vardır ve bunlar birlikte yeterlidir.

::: definition def:nyst-collectively-compact (Topluca kompakt)
$X$ bir Banach uzayı olsun. $K_n \in B(X)$ operatörlerinden oluşan bir dizi, eğer
$$ \mathcal{S} = \{ K_n u : n \ge 1 , \; u \in X , \; \lVert u \rVert \le 1 \} $$
kümesinin kapanışı kompaktsa **topluca kompakt**tır (collectively compact).
:::

Böyle bir dizinin her bir operatörü kompakttır. *Topluca* sözcüğü, birim yuvarın bütün operatörler altındaki görüntülerini tek bir kompakt kümenin içerdiğini söyler.

::: proposition prop:nyst-collective (Nyström operatörleri) {lean="none: the library has no quadrature rules for integral equations"}
$k$, $[a, b]^2$ üzerinde sürekli olsun ve $K_n$ operatörleri yakınsak bir kural dizisine ait olsun. O zaman her $u \in C[a, b]$ için maksimum normunda $K_n u \to Ku$'dur ve $K_n$ dizisi topluca kompakttır.
:::

::: proof
$M = \max |k|$ ve $\omega(\delta) = \sup \{ |k(x, y) - k(x', y)| : |x - x'| \le \delta \}$ olsun. $k$'nin düzgün sürekliliği gereğince $\delta \to 0$ iken $\omega(\delta) \to 0$'dır. $\lVert u \rVert \le 1$ için
$$ \lVert K_n u \rVert \le WM , \qquad |(K_n u)(x) - (K_n u)(x')| \le W \, \omega(|x - x'|) . $$
Demek ki $\mathcal{S}$ sınırlı ve eş süreklidir. @thm:asc-arzela-ascoli gereğince kapanışı kompakttır.

$u$ sabit olsun. Her $x$ için $k(x, \cdot) u$ fonksiyonu süreklidir, dolayısıyla $(K_n u)(x) \to (Ku)(x)$'tir. Bu, her noktada yakınsaklıktır. Maksimum normu için $\varepsilon > 0$ olsun ve $(W + b - a) \, \omega(\delta) \lVert u \rVert \le \varepsilon$ olmak üzere, her $x$'in en az birine uzaklığı en çok $\delta$ olacak biçimde $p_1, \dots, p_r$ noktalarını seçin. Büyük $n$ için $K_n u - Ku$ farkı $p_i$ noktalarında en çok $\varepsilon$'dur, dolayısıyla her yerde en çok $2\varepsilon$'dur.
:::

@fig:nyst-compact iki küme arasındaki farkı gösterir. Birim yuvardaki $u$ fonksiyonları keyfîdir. Bütün $K_n$ operatörleri altındaki görüntüleri dar tek bir eğri ailesinin içindedir.

::: figure fig:nyst-compact {fig=n24-nyst-compact width=0.95}
Solda: $\lVert u \rVert \le 1$ olan 12 sürekli $u$ fonksiyonu. Sağda: $\frac12 e^{xy}$ çekirdeği ve $n = 4$, $8$ ve $16$ adımlı yamuk kuralları için $K_n u$ görüntüleri. 36 eğrinin hepsinin eğimi en çok $.52$'dir; dolayısıyla birkaçı bütün ötekilere yakındır.
:::

::: lemma lem:nyst-product (Çarpımlar normda yakınsar) {lean="none: the library has no collectively compact sequences"}
$K_n \in B(X)$ topluca kompakt olsun ve her $u \in X$ için $K_n u \to Ku$ olsun. O zaman $K$ kompakttır, $\sup_n \lVert K_n \rVert < \infty$'dur ve
$$ \lVert (K_n - K) K_n \rVert \to 0 , \qquad \lVert (K_n - K) K \rVert \to 0 . $$
:::

::: proof
$\overline{\mathcal{S}}$ kapanışı kompakttır, dolayısıyla sınırlıdır ve $\sup_n \lVert K_n \rVert < \infty$'dur. $\lVert u \rVert \le 1$ için $K_n u$'nun limiti $Ku$, $\overline{\mathcal{S}}$'dedir. Demek ki $K$ sınırlıdır ve kompakttır.

$T_n = K_n - K$ ve $c = \sup_n \lVert T_n \rVert < \infty$ olsun. $\varepsilon > 0$ olsun. $\overline{\mathcal{S}}$ kompakt olduğundan, her $s \in \overline{\mathcal{S}}$'nin en az birine uzaklığı en çok $\varepsilon$ olan sonlu sayıda $s_1, \dots, s_r \in \overline{\mathcal{S}}$ vardır. O zaman
$$ \lVert T_n s \rVert \le \lVert T_n (s - s_i) \rVert + \lVert T_n s_i \rVert \le c \, \varepsilon + \max_{i \le r} \lVert T_n s_i \rVert . $$
Son terim 0'a yakınsar, çünkü sonlu sayıda $s_i$ vardır ve her biri için $T_n s_i \to 0$'dır. Demek ki $\sup_{s \in \overline{\mathcal{S}}} \lVert T_n s \rVert \to 0$'dır. $\lVert u \rVert \le 1$ için hem $K_n u$ hem $Ku$, $\overline{\mathcal{S}}$'dedir. Bu, iki limiti verir.
:::

Lemma, $\lVert (K_n - K) K_n \rVert$'nin neden küçük olduğunu, $\lVert K_n - K \rVert$'nin ise neden olmadığını söyler. @prop:nyst-no-norm önermesindeki kötü fonksiyonların dar vadileri vardır. $K_n u$ fonksiyonlarının ortak bir süreklilik modülü vardır ve hiçbirinin böyle vadileri olamaz. Kompakt bir küme üzerinde her elemandaki yakınsaklık düzgün yakınsaklıktır.

## Anselone teoremi

$\lVert K_n - K \rVert \to 0$ olsaydı $I - K_n$'nin tersi, $(I - K)^{-1}$ çevresindeki Neumann serisinden gelirdi. Elimizde yalnızca çarpımlar vardır. Demek ki $K_n - K$'nin her zaman $K_n$'nin önünde durduğu bir formüle ihtiyacımız var.

::: theorem thm:nyst-anselone (Anselone) {lean="none: the library has no collectively compact sequences"}
$X$ bir Banach uzayı, $K_n \in B(X)$ topluca kompakt olsun ve her $u \in X$ için $K_n u \to Ku$ olsun. $u - Ku = 0$'ın tek çözümünün $u = 0$ olduğunu varsayın. O zaman $L = (I - K)^{-1}$, $B(X)$'te vardır ve
$$ \delta_n = \lVert L \rVert \, \lVert (K_n - K) K_n \rVert \to 0 . $$

1. $\delta_n < 1$ olan her $n$ için $I - K_n$ operatörü $X$'in bir birebir örten dönüşümüdür ve
$$ \lVert (I - K_n)^{-1} \rVert \le \frac{1 + \lVert L \rVert \, \lVert K_n \rVert}{1 - \delta_n} . $$ {#eq:nyst-anselone-inverse}
2. $g \in X$, $u = Lg$ ve $u_n = (I - K_n)^{-1} g$ olsun. O zaman
$$ \frac{\lVert K_n u - Ku \rVert}{1 + \lVert K_n \rVert} \le \lVert u_n - u \rVert \le \lVert (I - K_n)^{-1} \rVert \, \lVert K_n u - Ku \rVert . $$ {#eq:nyst-anselone-error}

Özel olarak $u_n \to u$'dur ve $g$'ye bağlı olmayan öyle $n_0$ ve $C$ sayıları vardır ki her $n \ge n_0$ için $\lVert u_n - u \rVert \le C \lVert K_n u - Ku \rVert$'dir.
:::

::: proof
Planın dört adımı vardır.

1. $I - K_n$'nin tersi için bir tahmin, $(I - K)^{-1} = I + (I - K)^{-1} K$ özdeşliğinden gelir.
2. Tahmin, yalnızca $(K_n - K) K_n$'yi içeren bir hata dışında, bir sol terstir.
3. Demek ki $I - K_n$ birebirdir. $K_n$ kompakt olduğundan, Fredholm alternatifi gereğince örtendir.
4. $u_n - u$ için denklemin sağ tarafı $K_n u - Ku$'dur.

*Adım 1.* @lem:nyst-product gereğince $K$ kompakttır. @thm:fred-alternative gereğince $I - K$ birebir örtendir, $L$ tersi sınırlıdır ve $L = I + LK$'dir. Lemma ayrıca $\delta_n \to 0$ verir. $B_n = I + LK_n$ olsun.

*Adım 2.* Şunu hesaplarız:
$$ B_n (I - K_n) = I - K_n + L K_n - L K_n K_n = I - L \big( (I - K) K_n - K_n + K_n K_n \big) = I - L (K_n - K) K_n . $$ {#eq:nyst-left-inverse}
İkinci eşitlikte $K_n$, $L (I - K) K_n$ olarak yazılmıştır.

*Adım 3.* $v \in X$ ve $h = v - K_n v$ olsun. @eq:nyst-left-inverse gereğince $v = B_n h + L (K_n - K) K_n v$'dir, dolayısıyla $\lVert v \rVert \le \lVert B_n \rVert \lVert h \rVert + \delta_n \lVert v \rVert$'dir. $\delta_n < 1$ ise
$$ \lVert v \rVert \le \frac{\lVert B_n \rVert}{1 - \delta_n} \, \lVert v - K_n v \rVert \qquad (v \in X) . $$
Demek ki $I - K_n$ birebirdir. $K_n$ kompakt olduğundan @thm:fred-alternative onun örten olduğunu söyler. O zaman eşitsizlik @eq:nyst-anselone-inverse sınırıdır, çünkü $\lVert B_n \rVert \le 1 + \lVert L \rVert \lVert K_n \rVert$'dir.

*Adım 4.* $u_n - K_n u_n = g = u - Ku$'dan şunu elde ederiz:
$$ (I - K_n)(u_n - u) = g - u + K_n u = K_n u - Ku . $$ {#eq:nyst-error-equation}
Bu, @eq:nyst-anselone-error içindeki iki eşitsizliği de verir; birincisini $\lVert I - K_n \rVert \le 1 + \lVert K_n \rVert$ ile. @lem:nyst-product gereğince $\lVert K_n \rVert$ sayılarının bir $\kappa$ sınırı vardır. $n \ge n_0$ için $\delta_n \le \frac12$ olan bir $n_0$ ve $C = 2 (1 + \lVert L \rVert \kappa)$ alın.
:::

Adım 3, $K_n$'nin kompaktlığını ikinci kez kullandı. Bir sol ters yalnızca bir operatörün birebir olduğunu gösterir. $\ell^2$ üzerindeki sağa kaydırmanın bir sol tersi vardır, ama örten değildir.

Teorem, denklem üzerine soruyu tek bir integral üzerine bir soruya indirger. $\lVert K_n u - Ku \rVert$ sayısı, $u$ kesin çözüm olmak üzere, kuralın $y \mapsto k(x, y) u(y)$ fonksiyonları için en büyük hatasıdır. Yöntem kural kadar iyidir ve @eq:nyst-anselone-error içindeki birinci eşitsizlik gereğince ondan daha iyi değildir. $K$ operatörünün küçük olması gerekmez. Teorem yalnızca $I - K$'nin birebir olmasını gerektirir.

## Bir programın kontrol edebileceği bir sınır

Teoremdeki sayılar hesaplanabilir. $e_n(x, s)$, kuralın $y \mapsto k(x, y) k(y, s)$ fonksiyonu için hatası, yani $\sum_i w_i k(x, x_i) k(x_i, s) - \int_a^b k(x, y) k(y, s) \, dy$ olsun. O zaman $((K_n - K) K_n u)(x) = \sum_j w_j e_n(x, x_j) u(x_j)$'dir. @eq:nyst-operator-norm eşitliğindeki gibi bu şunu verir:
$$ \lVert (K_n - K) K_n \rVert = \max_{a \le x \le b} \, \sum_{j} |w_j| \, |e_n(x, x_j)| . $$ {#eq:nyst-defect}

::: example ex:nyst-bound (Kısım 1'in çekirdeği için sınır)
$[0, 1]$ üzerinde $k(x, y) = \frac12 e^{xy}$ için $\lVert K \rVert = \frac12 (e - 1) = .8591$'dir. Demek ki $\lVert L \rVert \le \frac{1}{1 - .8591} = 7.10$'dur. Teoremde $\lVert L \rVert$ için bu sayıyı alırız. Bir program, yamuk kuralı için @eq:nyst-defect değerini, 201 nokta üzerinden maksimumlarla hesaplar.

| adım | $\lVert K_n - K \rVert$ | $\lVert (K_n - K) K_n \rVert$ | $\delta_n$ | $\lVert K_n u - Ku \rVert$ | $\lVert u_n - u \rVert$ için sınır | $\lVert u_n - u \rVert$ |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | 1.79 | .1426 | 1.012 | .500 | yok | 2.21 |
| 2 | 1.74 | .0321 | .228 | .131 | 1.23 | .355 |
| 4 | 1.72 | .0078 | .055 | .0331 | .250 | .0814 |
| 8 | 1.72 | .0019 | .014 | .0083 | .0599 | .0199 |
| 16 | 1.72 | .0005 | .0034 | .0021 | .0148 | .0050 |

İkinci sütun 0'a yakınsamaz. Üçüncüsü kuralın hatası gibi azalır. Teorem 2 adımdan başlayarak uygulanabilir ve sınırı gerçek hatanın yaklaşık üç katıdır.
:::

Burada $\lVert K \rVert < 1$'dir ve bir Neumann serisi de yeterdi. Genel olarak $\lVert L \rVert$ bilinmez. O zaman bir program belli bir $n$ için $(I - A)^{-1}$ matrisini hesaplayabilir ve onun normunu $\lVert L \rVert$ için bir tahmin olarak alabilir. Bu tahmin büyükse, örneğin $K$'nin bir özdeğeri 1'e yakın olduğu için, daha çok düğüme ihtiyacımız vardır.

::: pitfall pit:nyst-small-n (Sınır $n_0$'da başlar)
$n < n_0$ için, denklemin her $g$ için bir çözümü olduğu hâlde, $I - A$ matrisi tekil olabilir. $[-1, 1]$ üzerinde $k(x, y) = \frac12 \cdot \frac{1}{1 + (x - y)^2}$ çekirdeğini, ki orada $\lVert K \rVert = \arctan 1 = .785$'tir, ve tek düğümü 0, ağırlığı 2 olan kuralı alın. Bu, tek düğümlü Gauss kuralıdır ve doğrusal fonksiyonlar için kesindir. Ama $I - A$ matrisi $1 - 2 \cdot \frac12 = 0$ sayısıdır. İki düğümle yöntem çalışır; hataları @ex:nyst-gauss-rate örneğindedir. Tek bir $n$ için bir sonuç hiçbir şey ispatlamaz. $n$ ve $2n$ düğümle hesaplayın ve karşılaştırın.
:::

::: check chk:nyst-convergence
1. Lemma neden $\lVert K_n - K \rVert$ hakkında hiçbir şey söylemez? Hangi kümenin kompakt olması gerekirdi?
2. $X$ sonlu boyutlu olsun. Her sınırlı operatör dizisinin topluca kompakt olduğunu ve her $u$ için $K_n u \to Ku$'nun $\lVert K_n - K \rVert \to 0$ verdiğini gösterin.
3. $\lVert (K_n - K) K_n \rVert \to 0$ olan, sınırlı ama kompakt olmayan $K_n$ operatörleri için @thm:nyst-anselone teoreminin ispatının hangi adımı geçerli olmaz?
:::
