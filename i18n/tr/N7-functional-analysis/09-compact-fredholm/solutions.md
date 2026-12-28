---
title: "Çözümler"
source: content/N7-functional-analysis/09-compact-fredholm/solutions.md
source_hash: "841edb44"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fred-examples
1. Burada $\int_0^1 y \cdot y \, dy = \frac13$'tür, dolayısıyla $(1 - \frac{\lambda}{3}) c = \frac13$ ve $c = \frac{1}{3 - \lambda}$ olur. Çözüm $f = x + \frac{\lambda x}{3 - \lambda} = \frac{3 x}{3 - \lambda}$'dır.
2. Evet, çünkü $\int_0^1 y (y^2 - \frac12) \, dy = \frac14 - \frac14 = 0$'dır. Çözümler $t \in \mathbb{K}$ için $f = x^2 - \frac12 + t x$'tir.
3. $B_{11} = \int_0^1 1 = 1$, $B_{12} = B_{21} = \int_0^1 x \, dx = \frac12$ ve $B_{22} = \int_0^1 x^2 \, dx = \frac13$'tür.
:::

::: answer chk:fred-compact
1. Evet, rankı $1$'dir: operatör, $f_1(x) = x_1$ ve $y_1 = e_1 + e_2$ ile $x \mapsto f_1(x) \, y_1$'dir.
2. Evet. $Q^{-1}$ ve $Q$ sınırlıdır, dolayısıyla $Q^{-1} T Q$, @prop:fred-ideal gereğince kompakttır.
3. $S^* S = I$'dır ve $\ell^2$'nin kapalı birim yuvarı kompakt olmadığından (@cor:nsp-compact-ball) kompakt değildir. $S S^* x = (0, x_2, x_3, \ldots)$'dir, dolayısıyla $(I - S S^*) x = x_1 e_1$ olur. Bu operatörün rankı $1$'dir ve operatör kompakttır.
:::

::: answer chk:fred-schauder
1. $y \in \ell^1$ ve $x \in c_0$ için $(D' y)(x) = y(D x) = \sum_n y_n x_n / n$ olur. Demek ki $D'$, $\ell^1$ üzerinde, elemanları $1/n$ olan köşegen operatördür. @thm:fred-schauder gereğince ya da @exr:fred-diagonal gereğince kompakttır.
2. $c = \int_0^1 x \, d\delta_{1/2}(x) = \frac12$'dir, dolayısıyla $A' \delta_{1/2}$, yoğunluğu $\frac{y}{2}$ olan ölçüdür.
3. $S'$, @thm:fred-schauder teoreminin karşıt yarısı gereğince kompakt değildir. İspattan sonraki açıklama gereğince, sola kaydırma olan $S^*$ da kompakt değildir. Doğrudan bakılırsa, $S^* e_{n+1} = e_n$'dir ve $(e_n)$'nin yakınsak bir alt dizisi yoktur.
:::

::: answer chk:fred-riesz
1. $z - T = 0$'dır, dolayısıyla çekirdeği sonsuz boyutlu uzayın tamamıdır. Çelişki yoktur, çünkü $\frac12 I$ sonsuz boyutlu bir uzay üzerinde kompakt değildir (@cor:nsp-compact-ball).
2. $e_2$: $(I - T) e_2 = -e_1 \ne 0$ ve $(I - T)^2 e_2 = -(I - T) e_1 = 0$'dır.
3. $(z - T)^2 = z^2 - 2 z T + T^2 = z^2 (I - \frac{2}{z} T)$'dir. Demek ki $T_2 = \frac{2}{z} T$'dir ve $z = 1$ için $T_2 = 2 T$ olur.
:::

::: answer chk:fred-alternative
1. Evet. @thm:fred-schauder gereğince $T'$, $X^*$ Banach uzayı üzerinde kompakttır. @thm:fred-alternative teoreminin 2. maddesi gereğince $\dim \ker(z - T') = \dim \ker(z - T) = 0$'dır. Demek ki $z - T'$ birebirdir ve $T'$'ye uygulanan 1. madde gereğince örtendir.
2. Koşul $\int_0^1 y (a + y) \, dy = \frac{a}{2} + \frac13 = 0$'dır, dolayısıyla $a = -\frac23$ olur.
3. Sistem, $u_i = x_i$ ve $v_j = w_j x_j$ ile $(I - \lambda u v^{\mathsf{T}}) f = g$'dir ve determinantı $1 - \lambda \sum_j w_j x_j^2 = 1 - 2 (\frac13 + \frac{h^2}{6}) = \frac{1 - h^2}{3}$'tür. Bu, yalnızca $h = 1$ için, yani $n = 2$ düğüm için $0$'dır.
:::

::: answer chk:fred-spectrum
1. Evet. $\ell^2$ üzerinde, elemanları $1/n$ olan köşegen operatör kompakttır. Özdeğerleri $1/n$ sayılarıdır ve @thm:fred-spectrum teoreminin 3. maddesi gereğince $0$ spektrumdadır. 1\. madde gereğince başka nokta yoktur. $[0, 1]$ aralığı sayılabilir değildir, dolayısıyla 2. madde gereğince kompakt bir operatörün spektrumu değildir.
2. $x \ne 0$ ile $T x = z x$ ise $z x = T^2 x = z^2 x$ olur, dolayısıyla $z = 0$ ya da $z = 1$'dir. @thm:fred-spectrum teoreminin 1. maddesi gereğince $\sigma(T) \subseteq \{0, 1\}$ olur. Sonsuz boyutlu bir uzay üzerinde $\sigma(T)$, $\{0\}$ ya da $\{0, 1\}$'dir; sıfırdan farklı sonlu boyutlu bir uzay üzerinde, $T = I$ için, $\{1\}$ de olabilir. Bir $y$ vektörü, ancak ve ancak $T y = y$ ise $T$'nin görüntü kümesindedir, dolayısıyla görüntü kümesi $\ker(I - T)$'dir ve @thm:fred-riesz gereğince sonlu boyutludur.
3. Yalnızca $\lambda = \pi^2$ için. $\lambda \ne n^2 \pi^2$ için çözüm tektir ve $\frac{\sin(\pi x)}{1 - \lambda / \pi^2}$'dir. $K$'nin çekirdeği simetrik ve gerçektir, dolayısıyla $K^* = K$ olur. $\lambda = n^2 \pi^2$ için denklem, @prop:fred-solvability gereğince, ancak ve ancak $\sin(\pi x)$, $\sin(n \pi x)$'e ortogonal ise çözülebilir. Bu yalnızca $n = 1$ için sağlanmaz.
:::

::: answer chk:fred-index
1. $P$ bir Fredholm operatörü değildir, çünkü $x_1 = 0$ olan $x$'lerin kümesi olan çekirdeği sonsuz boyutludur. $I - P$'nin çekirdeği $e_1$ ile gerilir ve görüntü kümesinin koboyutu $1$'dir, dolayısıyla $I - P$, indeksi $0$ olan bir Fredholm operatörüdür.
2. Evet. İndeks $0$ ve çekirdek $\{0\}$ olduğundan koçekirdek $\{0\}$'dır ve $F$ örtendir. Tersi @thm:omap-bounded-inverse gereğince sınırlıdır.
3. Evet. Kısıtlama $F \iota$'dır; burada $\iota$, $X_1$'in, indeksi $-c$ olan içerme dönüşümüdür. @prop:fred-index-product gereğince indeks $\operatorname{ind} F - c$'dir.
:::

::: answer chk:fred-fixed-point
1. Norm, karekök ve kaydırma süreklidir, dolayısıyla $f$ süreklidir. Ayrıca $\lVert f(x) \rVert^2 = 1 - \lVert x \rVert^2 + \lVert x \rVert^2 = 1$'dir. $f(x) = x$ ise $\lVert x \rVert = 1$'dir, dolayısıyla $x_1 = 0$, sonra $x_2 = x_1 = 0$, $x_3 = x_2 = 0$ olur ve bu böyle sürer. Demek ki $x = 0$'dır; bu, $\lVert x \rVert = 1$ ile çelişir. Yuvar kapalı, sınırlı ve dışbükeydir, ama kompakt değildir ve $f(D)$ göreli kompakt değildir: $f(e_n) = e_{n+1}$'dir.
2. $a > 0$ için, $[0, a]$ üzerinde $u = 0$ ve $t \ge a$ için $u = (t - a)^2$. Bu fonksiyon sürekli türevlenebilirdir ve $t \ge a$ için $u' = 2 (t - a) = 2 \sqrt{u}$ olur.
3. Sağ yan bir $c$ sabitidir, dolayısıyla $c = \sin c$ ile $u = c$ olur. $c \ne 0$ için $|\sin c| < |c|$ olduğundan tek çözüm $u = 0$'dır.
:::

## Alıştırmalar

::: solution exr:fred-degenerate-rank
1. $T f = \sum_i \big( \int_0^1 b_i f \big) a_i$, $a_i$'lerin germesindedir. $b_i$'ler doğrusal bağımsız olsun. $\mathbb{K}^m$'ye giden $f \mapsto (\int_0^1 b_1 f, \dots, \int_0^1 b_m f)$ dönüşümü örtendir. Aksi hâlde sıfırdan farklı bir $c \in \mathbb{K}^m$ için, her $f$ ile $\int_0^1 \big( \sum_i c_i b_i \big) f = 0$ olur ve $f = \overline{\sum_i c_i b_i}$, $\sum_i c_i b_i = 0$ verir. Demek ki her $\sum_i \gamma_i a_i$ görüntü kümesindedir.
2. $a = (x^2, x, 1)$ ve $b = (1, 2 y, y^2)$ ile $(x + y)^2 = x^2 \cdot 1 + x \cdot 2 y + 1 \cdot y^2$'dir. İki üçlü de doğrusal bağımsızdır, dolayısıyla görüntü kümesi $1, x, x^2$'nin germesidir ve rank $3$'tür.
3. Kısım 9.6 gereğince $K \sin(n \pi x) = \frac{\sin(n \pi x)}{n^2 \pi^2}$'dir. Demek ki görüntü kümesi, $n \ge 1$ için, doğrusal bağımsız olan $\sin(n \pi x)$ fonksiyonlarını içerir.
:::

::: solution exr:fred-diagonal
$d_n \to 0$ olsun ve $d^{(N)}$, $d$'nin ilk $N$ elemanını tutup ötekilerin yerine $0$ koysun. O zaman $T_{d^{(N)}}$ sonlu ranklıdır ve $\lVert T_d - T_{d^{(N)}} \rVert = \sup_{n > N} |d_n| \to 0$ olur. Demek ki $T_d$, @prop:asc-compact-limit gereğince kompakttır. Tersine, $d_n \not\to 0$ olsun. $|d_{n_k}| \ge \varepsilon$ olan bir $\varepsilon > 0$ ve $n_1 < n_2 < \cdots$ vardır. O zaman $T_d e_{n_k} = d_{n_k} e_{n_k}$ ve uzayların her birinde, $k \ne j$ için $\lVert d_{n_k} e_{n_k} - d_{n_j} e_{n_j} \rVert \ge \varepsilon$ olur. Demek ki sınırlı $(e_{n_k})$ dizisinin görüntüsünün yakınsak bir alt dizisi yoktur ve $T_d$ kompakt değildir.
:::

::: solution exr:fred-distance-compact
1. @prop:wtop-orthonormal gereğince $e_n \rightharpoonup 0$, dolayısıyla @prop:fred-weak-to-norm gereğince $T e_n \to 0$ olur. O zaman $\lVert S - T \rVert \ge \lVert S e_n - T e_n \rVert \ge 1 - \lVert T e_n \rVert \to 1$ olur.
2. $\lVert u_n \rVert^2 = n \cdot \frac1n = 1$'dir. $g \in L^2[0, 1]$ için Cauchy-Schwarz eşitsizliği $|\langle g, u_n \rangle| \le \sqrt{n} \cdot \frac{1}{\sqrt n} \big( \int_{1 - 1/n}^1 |g|^2 \big)^{1/2}$ verir; bu, baskın yakınsaklıkla $0$'a yakınsar. @thm:hilb-riesz-frechet gereğince bütün fonksiyoneller bunlardır, dolayısıyla $u_n \rightharpoonup 0$ olur. Sonra $(1 - \frac1n)^2 \le \lVert M u_n \rVert^2 = n \int_{1 - 1/n}^1 x^2 \, dx \le 1$, dolayısıyla $\lVert M u_n \rVert \to 1$ olur. Madde 1'deki gibi $\lVert M - T \rVert \ge \lVert M u_n \rVert - \lVert T u_n \rVert \to 1$ olur.
:::

::: solution exr:fred-sum-kernel
1. $a_1 = x$, $b_1 = 1$, $a_2 = 1$ ve $b_2 = y$ ile $x + y = x \cdot 1 + 1 \cdot y$ yazın. O zaman şunlar geçerlidir:
$$ B = \begin{pmatrix} \frac12 & 1 \\ \frac13 & \frac12 \end{pmatrix} , \qquad \det(I - \lambda B) = 1 - \lambda - \frac{\lambda^2}{12} , \qquad r = \Big( 1, \frac12 \Big) . $$
$\Delta$ determinantı $0$ değilse Cramer kuralı $c_1 = \frac{1}{\Delta}$ ve $c_2 = \frac{1}{\Delta} \big( \frac12 + \frac{\lambda}{12} \big)$ verir, dolayısıyla çözüm şudur:
$$ f = 1 + \lambda \, \frac{x + \frac12 + \frac{\lambda}{12}}{1 - \lambda - \frac{\lambda^2}{12}} . $$
$\lambda = -6 \pm 4 \sqrt3$ için $\Delta = 0$'dır. O zaman matrisin rankı $1$'dir ve $(-\lambda, 1 - \frac{\lambda}{2})$ ikinci sütunu $0$ değildir. $r$ ile bu sütunun determinantı $1 - \frac{\lambda}{2} + \frac{\lambda}{2} = 1 \ne 0$'dır, dolayısıyla $r$ görüntü kümesinde değildir ve çözüm yoktur. Hiçbir zaman birden çok çözüm yoktur.
2. $1 - \frac{\lambda_0}{2} = 4 - 2 \sqrt3$ ve $\lambda_0 = 2 \sqrt3 (2 - \sqrt3)$ olduğundan, $(I - \lambda_0 B) c = 0$'ın bir çözümü için $c_1 = \frac{3 (1 - \lambda_0 / 2)}{\lambda_0} c_2 = \sqrt3 \, c_2$ olur. Demek ki $I - \lambda_0 T$'nin çekirdeği $h = x + \frac{1}{\sqrt3}$ ile gerilir. $x + y$ çekirdeği simetriktir, dolayısıyla Kısım 9.5 gereğince denklem, ancak ve ancak $\int_0^1 (a + b x) \, h(x) \, dx = 0$, yani $a \big( \frac12 + \frac{1}{\sqrt3} \big) + b \big( \frac13 + \frac{1}{2 \sqrt3} \big) = 0$ ise çözülebilir. İkinci ayraç birincinin $\frac{1}{\sqrt3}$ katıdır, dolayısıyla koşul $a + \frac{b}{\sqrt3} = 0$'dır.
:::

::: solution exr:fred-shift-powers
1. @prop:fred-shift-index ve @prop:fred-index-product gereğince $\operatorname{ind} S^k = k \operatorname{ind} S = -k$ ve $\operatorname{ind} (S^*)^k = k$ olur.
2. @prop:fred-index-product gereğince $S^j (S^*)^k$, indeksi $k - j$ olan bir Fredholm operatörüdür. $j = k$ için $S^k$ birebirdir, dolayısıyla çekirdek $\ker (S^*)^k = \operatorname{span}(e_1, \dots, e_k)$'dir.
3. @thm:fred-index-stable gereğince $S^k + T$, indeksi $-k \ne 0$ olan bir Fredholm operatörüdür. Tersinir bir operatörün indeksi $0$'dır.
:::

::: solution exr:fred-ideal-hilbert
1. $T$ kompakt ise @prop:fred-ideal gereğince $T^* T$ de kompakttır. Tersine, $T^* T$ kompakt ve $\lVert x_n \rVert \le 1$ olsun. Bir alt dizi için $T^* T x_{n_k}$ yakınsaktır. O zaman şu geçerlidir:
$$ \lVert T (x_{n_k} - x_{n_j}) \rVert^2 = \langle x_{n_k} - x_{n_j}, T^* T (x_{n_k} - x_{n_j}) \rangle \le 2 \lVert T^* T x_{n_k} - T^* T x_{n_j} \rVert \to 0 , $$
dolayısıyla $(T x_{n_k})$ bir Cauchy dizisidir ve yakınsar.
2. $A \in \mathcal{J}$ ve $y_0 = A x_0 \ne 0$ olan bir $x_0$ alın. $P x = \langle u, x \rangle x_0$ ve $Q y = \langle y_0, y \rangle v / \lVert y_0 \rVert^2$ koyun; ikisi de sınırlıdır. O zaman $Q A P x = \langle u, x \rangle Q y_0 = \langle u, x \rangle v$ ve $Q A P \in \mathcal{J}$ olur. Sonlu ranklı bir operatör, @thm:hilb-riesz-frechet gereğince $f_i = \langle u_i, \cdot \rangle$ olmak üzere $x \mapsto \sum_i f_i(x) y_i$'dir, yani böyle operatörlerin sonlu bir toplamıdır.
3. @prop:fred-finite-rank-limit gereğince $\ell^2$ üzerindeki her kompakt operatör, sonlu ranklı operatörlerin normda bir limitidir. Bunlar 2. madde gereğince $\mathcal{J}$ içindedir ve $\mathcal{J}$ kapalıdır.
:::

::: solution exr:fred-rank-two-spectrum
1. $c_i(f) = \int_0^1 b_i f$ ile $T f = \sum_i c_i(f) \, a_i$'dir. $f \ne 0$ ile $T f = z f$ olsun. O zaman $f = z^{-1} \sum_j c_j(f) a_j$ ve $c_i(f) = z^{-1} \sum_j B_{ij} c_j(f)$ olur. Demek ki $B c(f) = z \, c(f)$'dir ve $f \ne 0$ olduğundan $c(f) \ne 0$'dır. Tersine, $B c = z c$ olsun. O zaman $f = \sum_j c_j a_j$ için $c(f) = B c$ ve $T f = \sum_i (B c)_i a_i = z f$ olur. $a_i$'ler doğrusal bağımsız olduğundan $c \mapsto \sum_j c_j a_j$, $\ker(z - B)$'den $\ker(z - T)$'ye birebir bir doğrusal dönüşümdür; $f \mapsto c(f)$ ise öteki yönde birebir bir doğrusal dönüşümdür. Demek ki boyutlar aynıdır.
2. $\cos(x - y) = \cos x \cos y + \sin x \sin y$'dir ve integraller $[0, 2\pi]$ üzerinden alınınca $B = \pi I$ olur. Demek ki sıfırdan farklı tek özdeğer $\pi$'dir ve özuzayı $\cos x$ ile $\sin x$'in germesidir. Ayrıca @thm:fred-spectrum teoreminin 3. maddesi gereğince $0 \in \sigma(T)$'dir ve özuzayı, $\cos x$ ile $\sin x$'e ortogonal olan $f$'lerden oluşur. Demek ki $\sigma(T) = \{0, \pi\}$'dir.
:::

::: solution exr:fred-power-compact
1. $Q = \sum_{j=0}^{m-1} z^{m-1-j} T^j$. $(z - T) Q$ toplamı teleskopiktir ve $z^m - T^m$'yi verir; $Q$, $T$ ile değişmelidir.
2. $0 \le t \le 1$ için $Q_t = \sum_{j=0}^{m-1} z^{m-1-j} t^j T^j$ olsun. O zaman $(z - t T) Q_t = Q_t (z - t T) = z^m - t^m T^m$ olur. $t = 0$ için bu $z^m$'dir. $t > 0$ için $t^m \big( (z/t)^m - T^m \big)$'dir ve Kısım 9.7'nin 2. örneği gereğince bir Fredholm operatörüdür. Demek ki $\ker(z - t T)$ sonlu boyutlu bir uzayın içindedir ve $\operatorname{ran}(z - t T)$ koboyutu sonlu bir uzayı içerir. Böylece her $z - t T$ bir Fredholm operatörüdür. @thm:fred-index-stable teoreminin ispatındaki gibi, @prop:fred-open indeksi $[0, 1]$ üzerinde yerel sabit, dolayısıyla sabit yapar. $t = 0$'da indeks $0$'dır.
3. İndeks $0$ olduğundan $\dim \ker(z - T) = \dim \operatorname{coker}(z - T)$'dir, dolayısıyla $z - T$, ancak ve ancak örten ise birebirdir. Demek ki $\sigma(T)$ içindeki her $z \ne 0$ bir özdeğerdir. $T x = z x$ ise $T^m x = z^m x$ olur. @thm:fred-spectrum gereğince $T^m$'nin, $|w| \ge \varepsilon^m$ olan yalnızca sonlu sayıda $w$ özdeğeri vardır ve her birinin $m$ tane $m$-inci kökü vardır. Demek ki $T$'nin $|z| \ge \varepsilon$ olan yalnızca sonlu sayıda özdeğeri vardır.
4. $T(0, e_n) = (e_n, 0)$'dır ve bunun yakınsak bir alt dizisi yoktur, dolayısıyla $T$ kompakt değildir. $T^2(x, y) = T(y, 0) = (0, 0)$'dır. $z \ne 0$ için $(z - T)(z^{-1} + z^{-2} T) = I - z^{-2} T^2 = I$'dır ve çarpanlar birbiriyle değişmelidir. $T$ birebir değildir, dolayısıyla $\sigma(T) = \{0\}$'dır.
:::

::: solution exr:fred-alternative-index
1. $I - T$'nin $R$ görüntü kümesi @thm:fred-riesz gereğince kapalıdır. @prop:fred-solvability önermesinin 2. maddesinin ispatının birinci yarısı, $R$'nin koboyutunun en çok $\dim R^0 = \dim \ker(I - T')$ olduğunu gösterir. @thm:fred-schauder gereğince $T'$ kompakttır, dolayısıyla bu boyut @thm:fred-riesz gereğince sonludur.
2. 1\. madde ve @thm:fred-riesz ile $I - t T$ her $t$ için bir Fredholm operatörüdür. İndeksi @prop:fred-open gereğince $t$'ye göre yerel sabittir, dolayısıyla $[0, 1]$ üzerinde sabittir. $t = 0$'da indeks $\operatorname{ind} I = 0$'dır.
3. $\dim \ker(I - T) = \dim \operatorname{coker}(I - T)$ olduğundan $I - T$, ancak ve ancak örten ise birebirdir ve @thm:omap-bounded-inverse tersi sınırlar. $z \ne 0$ için bunu $T / z$'ye uygulayın.
4. $k$, $R$'nin koboyutu olsun ve $X = R \oplus \operatorname{span}(x_1, \dots, x_k)$ olsun. Her $f \in R^0$, $f(x_1), \dots, f(x_k)$ ile belirlenir, dolayısıyla $\dim R^0 \le k$ olur. $R^0 = \ker(I - T')$ olduğundan, 1. madde ile $k = \dim R^0 = \dim \ker(I - T')$ olur. 2\. madde gereğince $\dim \ker(I - T) = k$'dir. $\ker(z - T') = \ker(I - (T/z)')$ olduğundan, $z \ne 0$ için bunu $T / z$'ye uygulayın. @prop:fred-open ve @prop:fred-index-product önermelerinin ispatları yalnızca doğrusal cebiri, sınırlı ters teoremini, Neumann serisini ve @prop:hahn-finite-complemented önermesini kullanır, dolayısıyla hiçbir adım @thm:fred-alternative teoremini kullanmaz.
:::

::: solution exr:fred-schauder-weak-star
1. $T(X)$, $T(n \overline{B}_X)$ kümelerinin birleşimidir. Her biri göreli kompakttır, dolayısıyla tümüyle sınırlıdır ve sonlu $\frac1k$-ağlarından kurulan sayılabilir yoğun bir alt kümesi vardır. Demek ki $T(X)$ ayrılabilirdir, kapanışı da öyledir.
2. $g_n$'lerin $Y_0$'a kısıtlamaları $Y_0^*$ içinde sınırlı bir dizi oluşturur. @prop:wtop-sequential gereğince bir alt dizi $Y_0^*$ içinde zayıf-yıldız, yani $Y_0$'ın her noktasında yakınsar.
3. $L$, $T(\overline{B}_X)$'in kapanışı olsun; $L$ kompakttır ve $Y_0$'ın içindedir. $c > 0$ ile $\lVert g_n \rVert \le c$ olsun. Verilen bir $\varepsilon > 0$ için $L$'nin sonlu bir $y_1, \dots, y_r$ $\frac{\varepsilon}{3 c}$-ağını ve $k, j \ge k_0$ ve her $i$ için $|g_{n_k}(y_i) - g_{n_j}(y_i)| < \frac{\varepsilon}{3}$ olan bir $k_0$ alın. $y \in L$ için $\lVert y - y_i \rVert < \frac{\varepsilon}{3 c}$ olan bir $y_i$ alın. O zaman $|g_{n_k}(y) - g_{n_j}(y)| < \varepsilon$ olur. Demek ki $\lVert T' g_{n_k} - T' g_{n_j} \rVert = \sup_{\lVert x \rVert \le 1} |(g_{n_k} - g_{n_j})(T x)| \le \varepsilon$ olur ve $(T' g_{n_k})$, $X^*$ Banach uzayında yakınsar.
4. $S' \in B(Y^*, X^*)$ için 1, 2 ve 3. maddeler $S''$'nün kompakt olduğunu gösterir. @thm:fred-schauder teoreminin ispatındaki gibi, kanonik gömmeler için $J_Y S = S'' J_X$'tir, dolayısıyla $J_Y(S(B_X))$, $X^{**}$'ın birim yuvarının $S''$ altındaki görüntüsünün içindedir ve tümüyle sınırlıdır. $J_Y$ bir izometri olduğundan (@prop:hahn-bidual-isometry) $S(B_X)$ tümüyle sınırlıdır ve $Y$ tam uzayındaki kapanışı kompakttır (@cor:cpt-closed-totally-bounded).
:::

::: solution exr:fred-coordinate-projections
1. $\lVert y - P_n y \rVert$, $y$'nin $0$'a yakınsayan kuyruğunun normudur ve $\lVert I - P_n \rVert \le 2$'dir. Verilen bir $\varepsilon > 0$ için $L$'nin sonlu bir $y_1, \dots, y_r$ $\varepsilon$-ağını ve $n \ge N$ ve her $i$ için $\lVert y_i - P_n y_i \rVert < \varepsilon$ olan bir $N$ alın. $y \in L$ ve $\lVert y - y_i \rVert < \varepsilon$ için $\lVert y - P_n y \rVert \le \lVert (I - P_n)(y - y_i) \rVert + \lVert y_i - P_n y_i \rVert < 3 \varepsilon$ olur.
2. $L$, $T(\overline{B}_Z)$'nin kapanışı olsun; $X$ tam olduğundan $L$ kompakttır. O zaman $\lVert T - P_n T \rVert = \sup_{\lVert z \rVert \le 1} \lVert (I - P_n) T z \rVert \le \sup_{y \in L} \lVert y - P_n y \rVert \to 0$ olur ve $P_n T$'nin rankı en çok $n$'dir.
3. $(T - T P_n) x = \big( \sum_{k > n} x_k \big) e_1$'dir; bunun normu en çok $\lVert x \rVert_1$'dir ve $x = e_{n+1}$ için $1$'dir. Demek ki, $T$'nin rankı $1$ olduğu hâlde, $\lVert T - T P_n \rVert = 1$'dir.
:::

::: solution exr:fred-fredholm1903
1. $k(x_i, x_j) = \sum_l a_l(x_i) b_l(x_j)$'dir, dolayısıyla $(k(x_i, x_j))$ matrisi $n \times m$ boyutlu $(a_l(x_i))$ matrisi ile $m \times n$ boyutlu $(b_l(x_j))$ matrisinin çarpımıdır. Cauchy-Binet formülü gereğince determinantı, $n$ elemanlı $S \subseteq \{1, \dots, m\}$ kümeleri üzerinden $\sum_S \det(a_s(x_i))_{i, s \in S} \det(b_s(x_j))_{s \in S, j}$'dir. İki determinantı da $\{1, \dots, n\}$'den $S$ üzerine $\sigma, \tau$ birebir örten dönüşümleri üzerinden açın ve integral alın. $\sigma$ ile $\tau$'nun terimi $\operatorname{sgn} \sigma \operatorname{sgn} \tau \prod_i B_{\tau(i) \sigma(i)}$ verir. Sabit bir $\sigma$ için $\tau$ üzerinden toplam $\det(B_{s t})_{s, t \in S}$ esas minörüdür. $n!$ tane $\sigma$ birebir örten dönüşümü vardır. Demek ki $c_n = n! \, e_n(B)$'dir; burada $e_n(B)$, $n$ boyutlu esas minörlerin toplamıdır ve $n > m$ için $e_n(B) = 0$'dır. $\det(I + t B) = \sum_n t^n e_n(B)$ olduğundan $d(\lambda) = \det(I - \lambda B)$ olur.
2. @chk:fred-examples gereğince $B = \begin{pmatrix} 1 & \frac12 \\ \frac12 & \frac13 \end{pmatrix}$'tür, dolayısıyla $d(\lambda) = (1 - \lambda)(1 - \frac{\lambda}{3}) - \frac{\lambda^2}{4} = 1 - \frac{4 \lambda}{3} + \frac{\lambda^2}{12}$ olur. Doğrudan hesapla $c_1 = \int_0^1 (1 + x^2) \, dx = \frac43$ ve şu elde edilir:
$$ c_2 = \int_0^1 \!\! \int_0^1 \big( (1 + x^2)(1 + y^2) - (1 + x y)^2 \big) \, dx \, dy = \int_0^1 \!\! \int_0^1 (x - y)^2 \, dx \, dy = \frac16 . $$
$(k(x_i, x_j))$ matrislerinin rankı en çok $2$'dir, dolayısıyla $n \ge 3$ için $c_n = 0$ olur ve yine $d(\lambda) = 1 - \frac43 \lambda + \frac{1}{12} \lambda^2$ bulunur.
3. $(k(x_i, x_j))$'nin sütunlarının uzunluğu en çok $\sqrt{n} \, \beta$'dır, dolayısıyla $|\det| \le n^{n/2} \beta^n$ ve $|c_n| \le n^{n/2} \beta^n$ olur. $e^n \ge n^n / n!$ olduğundan $n! \ge (n/e)^n$'dir. Demek ki $d(\lambda)$'nın $n$-inci mertebeden teriminin mutlak değeri en çok $(e \, \beta \, |\lambda| / \sqrt{n})^n$'dir. Bunun $n$-inci kökü $0$'a yakınsar, dolayısıyla seri her $\lambda$ için yakınsar ve $d$ bir tam fonksiyondur.
:::

::: solution exr:fred-riesz1918
$U = I - T$ koyun.

1. $q$ verildiği gibi olsun. $U$, $R_q$'yu $R_{q+1} = R_q$ üzerine gönderir. Bir $y \ne 0$'ın $R_q \cap N_1$ içinde olduğunu varsayın. @thm:fred-alternative teoreminin 1. maddesinin ispatındaki gibi, $U^{k-1} y_k = y$ olan $y_k \in R_q$ vektörleri vardır; o zaman $y_k \in N_k$ ve $y_k \notin N_{k-1}$ olur ve bu, @prop:fred-chains ile çelişir. Demek ki $R_q \cap N_1 = \{0\}$'dır. $x \in N_{q+1}$ ise $U^q x \in R_q \cap N_1$, dolayısıyla $x \in N_q$ olur. Böylece $N_{q+1} = N_q$ ve $p \le q$'dur. Sonra, $x \in X$ için $U^q x \in R_q = R_{2 q}$'dur; $U^q x = U^{2 q} y$ olsun. O zaman $x - U^q y \in N_q$, dolayısıyla $X = N_q + R_q$ olur. $N_q = N_p$ olduğundan, $n \in N_p$ ve $r \in R_q$ olmak üzere her $x = n + r$ için $U^p x = U^p r \in R_{p + q} \subseteq R_{p+1}$ olur. Demek ki $R_p = R_{p+1}$ ve $q \le p$'dir.
2. 1\. madde gereğince $X = N_p + R_p$'dir. $x \in N_p \cap R_p$ ise $R_p \cap N_1 = \{0\}$ ile $k$ üzerinde tümevarım $N_k \cap R_p = \{0\}$ verir, dolayısıyla $x = 0$ olur. $U$, $U^p$ ile değişmelidir, dolayısıyla $N_p$'yi $N_p$'nin içine, $R_p$'yi $R_{p+1} = R_p$'nin içine gönderir. Aynısı $T = I - U$ için de geçerlidir.
3. $U$, $R_p$'yi $R_{p+1} = R_p$ üzerine gönderir ve $R_p \cap N_1 = \{0\}$ olduğundan orada birebirdir. $R_p$, @thm:fred-riesz gereğince kapalıdır, dolayısıyla ters @thm:omap-bounded-inverse gereğince sınırlıdır. Tanım gereğince $N_p$ üzerinde $U^p = 0$'dır.
4. $p = 3$, $N_3 = \operatorname{span}(e_1, e_2, e_3)$'tür ve $R_3$, $x_1 = x_2 = x_3 = 0$ olan $x$'lerin kümesidir.
:::

::: solution exr:fred-nystrom-compute
1. `Nystrom(func(x, y float64) float64 { return x * y }, func(float64) float64 { return 1 }, lambda, Trapezoid(n))` çağrısını yapın ve $1$'deki değeri $1 + \frac{3 \lambda}{2 (3 - \lambda)}$ ile karşılaştırın. Program şu hataları verir.

| $\lambda$ | $n = 10$ | $n = 100$ | $n = 1000$ |
| --- | --- | --- | --- |
| $1$ | $2.322 \cdot 10^{-3}$ | $1.913 \cdot 10^{-5}$ | $1.879 \cdot 10^{-7}$ |
| $2$ | $3.750 \cdot 10^{-2}$ | $3.061 \cdot 10^{-4}$ | $3.006 \cdot 10^{-6}$ |
| $2.9$ | $9.485$ | $6.445 \cdot 10^{-2}$ | $6.320 \cdot 10^{-4}$ |

Her adım $h$'yi yaklaşık $10$'a, hatayı yaklaşık $100$'e böler. Kısım 9.5 gereğince $1$'deki Nyström değeri, $\Delta = 1 - \frac{\lambda}{3}$ ile $1 + \frac{\lambda}{2} / (\Delta - \frac{\lambda h^2}{6})$'dır. Demek ki hata şudur:
$$ \frac{\lambda}{2} \cdot \frac{\lambda h^2 / 6}{\Delta \, (\Delta - \lambda h^2 / 6)} \approx \frac{\lambda^2 h^2}{12 \Delta^2} = C h^2 , \qquad C = \frac{3 \lambda^2}{4 (3 - \lambda)^2} . $$
$C$, $\lambda$'nın üç değeri için $0.1875$, $3$ ve $630.75$'tir. $\lambda = 1$ ve $n = 10$ için $C h^2 = 2.315 \cdot 10^{-3}$'tür.

2. $\lambda = 2.9$, $I - \lambda A$'nın tersinir olmadığı istisna değer olan $3$'e yakındır ve $\Delta = \frac{1}{30}$ küçüktür. $1$'deki değer kuadratüre $1 / (\Delta - \frac{\lambda h^2}{6})$ üzerinden bağlıdır ve $1 / \Delta$'nın $\Delta$'ya göre türevinin büyüklüğü $1 / \Delta^2 = 900$'dür. Demek ki $\frac{\lambda h^2}{6}$ kuadratür hatası yaklaşık $900 \cdot \frac{\lambda}{2}$ ile çarpılır; $\lambda = 1$ için ise $\frac94 \cdot \frac{\lambda}{2}$ ile çarpılır. $n = 10$ için $\frac{\lambda h^2}{6} \approx 0.006$ değişimi $\Delta$'nın yanında küçük bile değildir, dolayısıyla $C h^2 \approx 7.8$ hatayı olduğundan küçük kestirir.
:::

::: solution exr:fred-lean
```lean
import Mathlib.Analysis.Normed.Operator.Compact.FredholmAlternative
import Mathlib.Analysis.Complex.Basic

open Module End

example {X : Type*} [NormedAddCommGroup X] [NormedSpace ℂ X] [CompleteSpace X]
    {T : X →L[ℂ] X} (hT : IsCompactOperator T) {c : ℂ} (hc : c ≠ 0) :
    HasEigenvalue (T : End ℂ X) c ∨ c ∈ resolventSet ℂ T :=
  hT.hasEigenvalue_or_mem_resolventSet hc
```

`HasEigenvalue`, `T`'nin altında yatan ve `(T : End ℂ X)` zorlamasının ürettiği doğrusal dönüşüm için ifade edilmiştir. Rezolvent kümesinin bir noktası spektrumun dışındaki bir noktadır, dolayısıyla bu, @thm:fred-spectrum teoreminin 1. maddesidir.
:::

::: solution exr:fred-completely-continuous
1. $(x_n)$ sınırlı olsun. @thm:wtop-reflexive-ball gereğince bir alt dizi bir $x$'e zayıf yakınsar ve o zaman normda $T x_{n_k} \to T x$ olur. Demek ki $T$ kompakttır.
2. Schur teoremi gereğince $\ell^1$'de $x_n \rightharpoonup x$ olması normda $x_n \to x$ verir, dolayısıyla özdeşlik tümüyle süreklidir. $\ell^1$'in kapalı birim yuvarı kompakt olmadığından (@cor:nsp-compact-ball) özdeşlik kompakt değildir. Demek ki 1. madde refleksifliği gerektirir.
:::

::: solution exr:fred-diagonal-fredholm
1. $Z$, $d_n = 0$ olan $n$'lerin kümesi olsun. $Z$ sonlu ve $\liminf |d_n| > 0$ olsun. O zaman $n \notin Z$ için $|d_n| \ge \delta > 0$ olur. $T_d$'nin çekirdeği $n \in Z$ olan $e_n$'lerle gerilir. $T_d$, $n \in Z$ için $x_n = 0$ olan $x$'lerin alt uzayını, elemanları $1/d_n$ olan tersle, kendi üzerine gönderdiğinden görüntü kümesi bu alt uzaydır. Demek ki $T_d$, indeksi $|Z| - |Z| = 0$ olan bir Fredholm operatörüdür. $Z$ sonsuz ise çekirdek sonsuz boyutludur. $Z$ sonlu ve $\liminf |d_n| = 0$ ise $Z$'nin dışında, $|d_{n_k}| \le 1/k^2$ olan $n_1 < n_2 < \cdots$ ve $y = \sum_k \frac1k e_{n_k}$ alın. $\frac1k e_{n_k} = T_d \big( \frac{1}{k d_{n_k}} e_{n_k} \big)$ olduğundan $y$'nin kısmi toplamları görüntü kümesindedir. Ama $y = T_d x$, $|x_{n_k}| = \frac{1}{k |d_{n_k}|} \ge k$ olmasını gerektirirdi. Demek ki görüntü kümesi kapalı değildir ve @lem:fred-closed-range gereğince $T_d$ bir Fredholm operatörü değildir.
2. $f_n = \mathbf{1}_{[1/n, 1]} / x$ olsun. O zaman $L^2[0, 1]$ içinde $M f_n = \mathbf{1}_{[1/n, 1]} \to 1$ olur. Ama $M f = 1$, hemen her yerde $f = 1/x$ olmasını gerektirir ve bu fonksiyon $L^2[0, 1]$ içinde değildir. Demek ki $M$'nin görüntü kümesi kapalı değildir ve @lem:fred-closed-range gereğince $M$ bir Fredholm operatörü değildir.
:::

::: solution exr:fred-bifurcation
1. Sağ yan, $c = \int_0^1 y \sin u(y) \, dy$ ile $\lambda c x$'tir. Demek ki $a = \lambda c$ ile $u = a x$'tir ve o zaman $c = \varphi(a)$ olur. Tersine, $a = \lambda \varphi(a)$ olan her $a$, $a x$ çözümünü verir.
2. Yalnızca $s = 0$ için eşitlik olmak üzere $|\sin s| \le |s|$ olduğundan, $a \ne 0$ için $|\varphi(a)| < \int_0^1 y^2 |a| \, dy = \frac{|a|}{3}$ olur. O zaman $|\lambda| \le 3$ için $|a| = |\lambda| |\varphi(a)| < \frac{|\lambda| |a|}{3} \le |a|$ olur; bu olanaksızdır. Demek ki $a = 0$'dır.
3. Kısmi integrasyon, $a \ne 0$ için, $\psi(a) = \sin a - a \cos a$ ile $\varphi(a) = \psi(a) / a^2$ verir. $\psi(0) = 0$ ve $\psi'(a) = a \sin a$ olduğundan $(0, \pi]$ üzerinde $\psi > 0$'dır. Ayrıca $\psi(\frac{3 \pi}{2}) = -1$'dir, dolayısıyla $\psi$'nin bir ilk $a^* \in (\pi, \frac{3 \pi}{2})$ sıfırı vardır. $(0, a^*)$ üzerinde $g(a) = a / \varphi(a) = a^3 / \psi(a)$ fonksiyonu süreklidir. $\varphi(a) = \frac{a}{3} - \frac{a^3}{30} + \cdots$ olduğundan $a \to 0$ iken $3$'e, $a \to a^*$ iken $\infty$'a gider. Ara değer teoremi gereğince her $\lambda > 3$ için, bir $a \in (0, a^*)$ ile $g(a) = \lambda$ olur. O zaman $u = a x \ne 0$ bir çözümdür.
:::
