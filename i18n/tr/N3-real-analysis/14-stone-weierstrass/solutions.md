---
title: Çözümler
source: content/N3-real-analysis/14-stone-weierstrass/solutions.md
source_hash: "52bb1a59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sw-weierstrass
1. $\int_{-1}^{1} (1 - t^2) \, dt = \frac43$, bu yüzden $c_1 = \frac34$. $\int_0^1 u(1 - u) \, du = \frac16$ ve $\int_0^1 u(1 - u)(u - x)^2 \, du = \frac1{20} - \frac x6 + \frac{x^2}6$ olduğundan,
$$ P_1(x) = \frac34 \Big( \frac16 - \frac1{20} + \frac x6 - \frac{x^2}6 \Big) = \frac7{80} + \frac x8 - \frac{x^2}8 . $$
2. Bu, $f(x) = \int_{-1}^{1} f(x) Q_n(t) \, dt$ verir, böylece $P_n(x) - f(x)$, $\big( f(x + t) - f(x) \big) Q_n(t)$ ifadesinin integralidir. Bu, @thm:sw-weierstrass ispatındaki tahminin ilk adımıdır.
3. $|k/n - x| \ge \delta$ olan $k/n$ noktalarının $b_{n,k}(x)$ ağırlıkları, @eq:fs-moments içindeki üçüncü toplam gereğince toplamda en çok $x(1 - x)/(n\delta^2)$ olur. Bu sınır $x$'e göre düzgün biçimde $0$'a yakınsar.
:::

::: answer chk:sw-algebras
1. $x^3$ fonksiyonu bire bir olduğundan $x^3$ cinsinden polinomlar noktaları ayırır. Sabitler olmadan hepsi $0$'da sıfır olur.
2. Evet, toplamlar, katlar ve çarpımlar $f(0) = f(1)$ koşulunu korur. Bu cebir $0$ ile $1$'i ayırmaz. Diğer bütün nokta çiftlerini ayırır.
3. $g = h = k = x$, $x_1 = 1$ ve $x_2 = 2$ için: $u = x^2 - x$ ve $u(2) = 2$, ayrıca $v = x^2 - 2x$. $c_1 = 0$ ve $c_2 = 1$ ile $f = \frac12 (x^2 - x)$ buluruz ve $f(1) = 0$, $f(2) = 1$ olur.
:::

::: answer chk:sw-lattices
1. $p_2(t) = t - \frac{t^2}8$ ifadesinden $p_3(t) = \frac32 t - \frac58 t^2 + \frac18 t^3 - \frac1{128} t^4$ buluruz. $t = \frac14$ için: $p_3(\frac14) = 0.33786$ ve hata $0.5 - 0.33786 = 0.16214$ olur.
2. $\max(f, g, h) = \max\big( \max(f, g), h \big)$. Her noktada $-\max(-a, -b)$, $-a$ ile $-b$'nin büyüğünün negatifidir, bu da $a$ ile $b$'nin küçüğüdür.
3. İki artan fonksiyonun maksimumu ve minimumu artandır, bu yüzden küme bir kafestir. Koşulu sağlamaz: $x < y$ için $h(x) = 1$ ve $h(y) = 0$ olan hiçbir artan $h$ yoktur. Küme yoğun değildir, çünkü kapalıdır ve $1 - x$'i içermez.
:::

::: answer chk:sw-theorem
1. $e^x$ fonksiyonu bire bir ve pozitiftir. Bu yüzden onun ürettiği cebir noktaları ayırır, hiçbir noktada sıfır olmaz ve $C[0, 1]$ içinde yoğundur. $[0, \pi]$ üzerinde $\sin \frac\pi4 = \sin \frac{3\pi}4$ olduğundan $\sin x$'in ürettiği cebir bu noktaları ayırmaz ve yoğun değildir.
2. Çember $\mathbb{R}^2$ içinde kapalı ve sınırlıdır, dolayısıyla kompakttır (@thm:cpt-heine-borel). $x$ ve $y$ cinsinden polinomlar $1$'i içerir ve koordinatlar noktaları ayırır.
3. Bütün elemanları $0$'da sıfır olur. Kapanışı, @exr:sw-vanishing-point gereğince $\{ f \in C[0, 1] : f(0) = 0 \}$ kümesidir.
:::

::: answer chk:sw-complex
1. $\cos^3 \theta = \frac18 (e^{i\theta} + e^{-i\theta})^3 = \frac34 \cos\theta + \frac14 \cos 3\theta$.
2. Evet, çünkü $\cos j\theta \cos k\theta = \frac12 \big( \cos (j + k)\theta + \cos (j - k)\theta \big)$. $[0, \pi]$ üzerinde $\cos\theta$ bire bir olduğundan cebir orada noktaları ayırır. $[0, 2\pi]$ üzerinde her eleman $\theta$ ve $2\pi - \theta$ noktalarında aynı değeri alır.
3. $P_n \to f$ düzgün ise $f(\theta + 2\pi) - f(\theta) = \lim_n \big( P_n(\theta + 2\pi) - P_n(\theta) \big) = 0$.
:::

::: answer chk:sw-applications
1. Disk $\mathbb{R}^2$ içinde kapalı ve sınırlıdır, dolayısıyla @thm:cpt-heine-borel gereğince kompakttır. $x$ ve $y$ cinsinden polinomlar @cor:sw-several-variables gereğince yoğundur.
2. O zaman her çift polinom $p$ için $\int_0^1 g p = 0$ olur. Çift polinomlar $C[0, 1]$ içinde yoğundur (@ex:sw-weierstrass-again) ve @prop:sw-moments ispatı, $p_n \to g$ olan çift polinomlarla çalışır.
3. $t^2 = e^{-2x}$.
:::

::: answer chk:sw-chebyshev
1. $[-1, 2]$ üzerinde $x^2$'nin maksimumu $4$, minimumu $0$'dır. En iyi sabit $2$'dir ve hata $2$'dir. $x^2 - 2$ hatası $0$'da $-2$, $2$'de $2$ değerini alır.
2. $T_4 = 2x T_3 - T_2 = 8x^4 - 8x^2 + 1$. $x = \cos \frac\pi4$ için $x^2 = \frac12$ olur, bu yüzden $T_4 = 2 - 4 + 1 = -1 = \cos \pi$.
3. @prop:sw-chebyshev-minimal gereğince en küçük değer $2^{-2} = \frac14$'tür ve bu değer $x^3 - \frac34 x = \frac14 T_3$ için elde edilir.
:::

## Alıştırmalar

::: solution exr:sw-separate
1. $1$'i içeren bir cebir, dolayısıyla hiçbir noktada sıfır olmaz. $-\frac12$ ile $\frac12$'yi ayırmaz.
2. $[0, \pi]$ üzerinde cebir $\frac\pi4$ ile $\frac{3\pi}4$'ü ayırmaz. $[-\frac\pi2, \frac\pi2]$ üzerinde $\sin x$ bire bir olduğundan cebir noktaları ayırır. Her iki cebir de $1$'i içerir.
3. Bir cebir. $x - \frac12$ fonksiyonu bire bir olduğundan noktaları ayırır. Bütün elemanları $\frac12$'de sıfır olur.
4. $1$'i içeren bir cebir. $(x, 0)$ ile $(x, 1)$'i ayırmaz.
:::

::: solution exr:sw-chebyshev-small
1. $T_4 = 8x^4 - 8x^2 + 1$ ve $T_5 = 2x T_4 - T_3 = 16x^5 - 20x^3 + 5x$. $T_4$'ün sıfırları $\cos\frac{(2k - 1)\pi}8$ değerleridir, yani $\pm 0.9239$ ve $\pm 0.3827$. Ekstremum noktaları $\cos\frac{k\pi}4$ değerleridir: $1$, $0.7071$, $0$, $-0.7071$, $-1$; bu noktalardaki değerler $1, -1, 1, -1, 1$'dir.
2. $T_n(\cos\theta) = \cos n\theta$ özdeşliği bütün gerçek $\theta$ için geçerlidir, çünkü özyineleme bütün $\theta$ için geçerli bir formülden gelir. Bu yüzden $T_m(T_n(\cos\theta)) = T_m(\cos n\theta) = \cos mn\theta = T_{mn}(\cos\theta)$ olur ve her $x \in [-1, 1]$ bir $\cos\theta$'dır.
3. $T_n(1) = T_n(\cos 0) = 1$. $-\cos\theta = \cos(\pi - \theta)$ olduğundan $T_n(-\cos\theta) = \cos(n\pi - n\theta) = (-1)^n \cos n\theta$.
:::

::: solution exr:sw-square-root-line
1. Maksimum $1$, minimum $0$'dır, bu yüzden en iyi sabit $\frac12$'dir ve hata $\frac12$'dir.
2. $e(x) = \sqrt x - x - \frac18$ olsun. Fonksiyon içbükeydir ve $e'(x) = \frac1{2\sqrt x} - 1$ ifadesi $x = \frac14$'te sıfır olur. Böylece maksimumu $e(\frac14) = \frac18$, minimumu $e(0) = e(1) = -\frac18$'dir. $0$, $\frac14$, $1$ noktalarındaki $-\frac18$, $\frac18$, $-\frac18$ değerleri sırayla işaret değiştirir ve $n + 2 = 3$ olur. @thm:sw-equioscillation gereğince $x + \frac18$ en iyi yaklaşımdır.
:::

::: solution exr:sw-even
1. $[0, 1]$ üzerinde @ex:sw-weierstrass-again kullanın. $[-1, 1]$ üzerinde bir çift $p$ için $\lVert x - p \rVert < 1$ olduğunu varsayın. O zaman $p(1) > 0$ ve $p(-1) < 0$ olur, ama $p(1) = p(-1)$.
2. Çift fonksiyonların düzgün limitleri çifttir, bu yüzden kapanış çift fonksiyonların içindedir. Tersine, $f$ çift olsun ve $\varepsilon > 0$ verilsin. $[0, 1]$ üzerinde $|f - p| < \varepsilon$ olan bir çift polinom $p$ seçin. $x \in [-1, 0]$ için $|f(x) - p(x)| = |f(-x) - p(-x)| < \varepsilon$.
3. $x^3$ cinsinden sabit terimsiz polinomlar noktaları ayırır ve hepsi $0$'da sıfır olur. @exr:sw-vanishing-point gereğince kapanışları $\{ f : f(0) = 0 \}$ kümesidir. $1$ eklenince cebir $C[-1, 1]$ içinde yoğun olur.
:::

::: solution exr:sw-landau-constants
1. $1 \cdot (1 - t^2)^n$ ifadesine kısmi integrasyon uygulayın:
$$ I_n = \big[ t(1 - t^2)^n \big]_{-1}^{1} + 2n \int_{-1}^{1} t^2 (1 - t^2)^{n-1} \, dt = 2n (I_{n-1} - I_n) , $$
çünkü $t^2 = 1 - (1 - t^2)$. Böylece $(2n + 1) I_n = 2n I_{n-1}$. $I_0 = 2$ olduğundan şunu buluruz:
$$ I_n = 2 \prod_{k=1}^{n} \frac{2k}{2k + 1} = \frac{2 \, (2^n n!)^2}{(2n + 1)!} , $$
çünkü $\prod_{k=1}^{n} (2k + 1) = (2n + 1)!/(2^n n!)$.
2. $I_1 = \frac43$, $I_2 = \frac{16}{15}$ ve $I_3 = \frac{32}{35}$, dolayısıyla $c_1 = 0.75 < 1$, $c_2 = 0.9375 < \sqrt2$ ve $c_3 = 1.09375 < \sqrt3$.
3. $\int_0^1 \sin \pi u \, du = \frac2\pi$, $\int_0^1 u \sin \pi u \, du = \frac1\pi$ ve $\int_0^1 u^2 \sin \pi u \, du = \frac1\pi - \frac4{\pi^3}$ olduğundan şunu buluruz:
$$ P_1(x) = \frac34 \int_0^1 \sin(\pi u) \big( 1 - (u - x)^2 \big) \, du = \frac3{4\pi} + \frac3{\pi^3} + \frac3{2\pi} (x - x^2) . $$
$\frac12$'deki değeri $0.455$'tir ve $1$'den çok uzaktır: $Q_1$ çekirdeği geniştir.
:::

::: solution exr:sw-exponentials
1. Değişken değiştirmesinde $f(\infty) = 0$, $g(0) = 0$ demektir ve $\sum_{k \ge 1} c_k e^{-kx}$ toplamları, $t$ cinsinden sabit terimsiz polinomlardır. Bunlar @exr:sw-vanishing-point gereğince $\{ g \in C[0, 1] : g(0) = 0 \}$ içinde yoğundur ve değişken değiştirmesi normu korur.
2. $R > 0$ için, $t = e^{-x}$ ile @thm:substitution şunu verir: $\int_0^R f(x) e^{-kx} \, dx = \int_{e^{-R}}^{1} g(t) t^{k-1} \, dt$. $R \to \infty$ alınırsa bütün $k \ge 1$ için $\int_0^1 g(t) t^{k-1} \, dt = 0$ olur. @prop:sw-moments gereğince $g = 0$, dolayısıyla $f = 0$.
3. Hayır. $\infty$'da limiti $c$ olan böyle bir $s$ toplamı için, bütün $x \ge 0$ üzerinde $|\sin x - s(x)| < \frac12$ olduğunu varsayın. Büyük $x$ için $|s(x) - c| < \frac14$, bu yüzden $|\sin x - c| < \frac34$. $\sin x = 1$ ve $\sin x = -1$ olan büyük noktalarda bu, $|1 - c| < \frac34$ ve $|1 + c| < \frac34$ verir, dolayısıyla $2 < \frac32$ olur.
:::

::: solution exr:sw-vanishing-point
1. $A + \mathbb{R}$ doğrusal bir alt uzaydır ve $(f + c)(g + d) = fg + dg + cf + cd$ ifadesi onun içindedir. $1$'i içerir ve $A$ noktaları ayırdığı için o da ayırır.
2. $\{ f : f(x_0) = 0 \}$ kümesi kapalıdır ve $A$'yı içerir, bu yüzden $\overline A$'yı içerir. Tersine, $f(x_0) = 0$ ve $\varepsilon > 0$ olsun. Birinci madde ve @thm:sw-stone-weierstrass gereğince, $g \in A$ olmak üzere $\lVert f - g - c \rVert_\infty < \varepsilon$ olan bir $g + c$ vardır. $x_0$'da bu, $|c| < \varepsilon$ verir, dolayısıyla $\lVert f - g \rVert_\infty < 2\varepsilon$ olur.
3. Sabit terimsiz polinomlar yalnızca $0$'da sıfır olur ve $x$ noktaları ayırır. Kapanışları $\{ f \in C[0, 1] : f(0) = 0 \}$ kümesidir.
:::

::: solution exr:sw-cosines
1. Bu, $0 \le \theta \le \pi$ için @def:sw-chebyshev-polynomial tanımıdır.
2. Birinci yol: toplamlar, @chk:sw-complex içindeki 2. madde gereğince bir cebir oluşturur, $1$'i içerir ve $\cos\theta$, $[0, \pi]$ üzerinde bire birdir. İkinci yol: $[-1, 1]$ üzerinde sürekli olan $F(x) = f(\arccos x)$ olsun. $\lVert F - p \rVert < \varepsilon$ olan bir $p$ polinomu seçin ve onu $p = \sum a_k T_k$ biçiminde yazın; $T_k$'nin derecesi $k$ olduğu için bu mümkündür. O zaman $\sum a_k \cos k\theta = p(\cos\theta)$ olur ve $|f(\theta) - p(\cos\theta)| = |F(\cos\theta) - p(\cos\theta)| < \varepsilon$.
3. Hayır. Bu toplamların hepsi $0$'da ve $\pi$'de sıfır olur.
:::

::: solution exr:sw-abs-best
1. $e(x) = |x| - x^2 - \frac18$ olsun. Fonksiyon çifttir ve $[0, 1]$ üzerinde $x - x^2 - \frac18$'dir; maksimumu $\frac12$'de $\frac18$, minimumu $0$ ve $1$'de $-\frac18$'dir. $-1$, $-\frac12$, $0$, $\frac12$, $1$ noktalarında $-\frac18$, $\frac18$, $-\frac18$, $\frac18$, $-\frac18$ değerlerini alır. Bunlar, işaretleri sırayla değişen $5 \ge 2 + 2$ ekstremum noktasıdır.
2. Aynı $5 = 3 + 2$ nokta $n = 3$ için de işe yarar.
3. $p$, çift $f$ için en iyi olsun ve $q(x) = p(-x)$ olsun. O zaman $|f(x) - q(x)| = |f(-x) - p(-x)|$, dolayısıyla $\lVert f - q \rVert = \lVert f - p \rVert$ ve $q$ da en iyidir. @exr:sw-unique gereğince $q = p$.
:::

::: solution exr:sw-abs-weierstrass
$q_n(0)$ sayıları $|0| = 0$'a yakınsar. Bu yüzden $r_n = q_n - q_n(0)$ hâlâ $|t|$'ye düzgün yakınsar ve sabit terimi yoktur. $M = \lVert f \rVert_\infty > 0$ olan $f \in A$ için $M r_n(f/M)$ fonksiyonu $f$ cinsinden sabit terimsiz bir polinomdur, dolayısıyla $A$ içindedir ve $\lVert |f| - M r_n(f/M) \rVert_\infty \le M \lVert |t| - r_n \rVert_{[-1, 1]} \to 0$. Bu adım gereklidir, çünkü $A$'nın sabitleri içermesi gerekmez.
:::

::: solution exr:sw-injective
1. $g_1, \dots, g_n$ cinsinden polinomlar $1$'i içeren bir cebir oluşturur. $x \ne y$ ise $g(x) \ne g(y)$ olur, bu yüzden bir $g_j$, $x$'i $y$'den ayırır. @thm:sw-stone-weierstrass teoremini uygulayın.
2. $g(K)$, @thm:mcont-compact-image gereğince kompakttır. $K$ içindeki kapalı bir $C$ kümesi için $g(C)$ kompakttır, dolayısıyla kapalıdır. Böylece $g^{-1} \colon g(K) \to K$ süreklidir ve $F = f \circ g^{-1}$ süreklidir. $g(K)$ üzerinde $|F - P| < \varepsilon$ olan bir $P$ polinomu, $K$ üzerinde $|f - P \circ g| < \varepsilon$ verir.
3. İlk iddia, $n = 1$ için 1. maddedir. $S$ çemberi üzerinde sürekli ve bire bir bir $h \colon S \to \mathbb{R}$ yoktur. Çember, $[0, 2\pi]$'nin görüntüsü olarak bağlantılıdır, dolayısıyla @thm:mcon-image ve @thm:mcon-intervals gereğince $h(S)$, $m < M$ olan kompakt bir $[m, M]$ aralığıdır. $m < c < M$ olacak şekilde $c = h(s)$ alın. $S \setminus \{s\}$ kümesi, açık bir aralığın görüntüsü olarak bağlantılıdır, ama görüntüsü $[m, M] \setminus \{c\}$ bağlantılı değildir.
:::

::: solution exr:sw-products
1. Bu tür iki toplamın çarpımı, $f_j f'_k(x) \, g_j g'_l(y)$ terimlerinin toplamıdır, bu yüzden toplamlar bir cebir oluşturur. Cebir $1$'i içerir ve @sec:sw-applications kısmında gösterildiği gibi noktaları ayırır. $K \times L$ uzayı @prop:cpt-product-two gereğince kompakttır. @thm:sw-stone-weierstrass teoremini uygulayın.
2. $F = f(x) g(y)$ için iki taraf da $\int_a^b f \cdot \int_c^d g$ değerine eşittir ve doğrusallıktan formül 1. maddedeki toplamlar için geçerlidir. $F$ fonksiyonu kompakt dikdörtgen üzerinde düzgün sürekli olduğundan $\varphi(x) = \int_c^d F(x, y) \, dy$ için $|\varphi(x) - \varphi(x')| \le (d - c) \max_y |F(x, y) - F(x', y)|$ olur ve $\varphi$ süreklidir. Diğer iç integral için de aynısı geçerlidir. $\lVert F - G \rVert_\infty < \varepsilon$ olan bir $G$ toplamı seçin. $F$ yerine $G$ konunca her taraf en çok $(b - a)(d - c)\varepsilon$ değişir. Böylece $F$ için formülün iki tarafı arasındaki fark, her $\varepsilon > 0$ için en çok $2(b - a)(d - c)\varepsilon$ olur.
:::

::: solution exr:sw-unique
1. $p$ ve $q$ hatası $E$ olan en iyi yaklaşımlar ve $0 \le s \le 1$ ise $\lVert f - sp - (1 - s)q \rVert \le s \lVert f - p \rVert + (1 - s) \lVert f - q \rVert = E$.
2. Birinci madde gereğince $r$ en iyidir, bu yüzden @thm:sw-equioscillation, $f(x_i) - r(x_i) = \sigma(-1)^i E$ olan $x_i$ noktalarını verir. Bu, mutlak değerleri en çok $E$ olan $(f - p)(x_i)$ ve $(f - q)(x_i)$'nin ortalamasıdır. Dolayısıyla ikisi de $\sigma(-1)^i E$'ye eşittir ve $n + 2$ nokta için $p(x_i) = q(x_i)$ olur. $p - q \in P_n$ polinomunun $n + 2$ sıfırı vardır, bu yüzden $p = q$.
3. $[-1, 1]$ üzerinde $n = 0$ ile $f$ için en iyi sabit $(\max f + \min f)/2$'dir. $|x|$ için $\frac12$, $x$ için $0$'dır; maksimumu $2$, minimumu $0$ olan $|x| + x$ için $1 \ne \frac12 + 0$'dır.
:::

::: solution exr:sw-muntz
1. $\lambda, m \ge 0$ için $|\lambda - m| < \lambda + m + 1$ olduğundan $D_n$'nin her çarpanı $1$'den küçüktür. $\lambda_k > m$ için çarpan $1 - \frac{2m + 1}{\lambda_k + m + 1}$'dir ve büyük $k$ için $\lambda_k + m + 1 \le 2\lambda_k$. Böylece çarpanın logaritması en çok $-\frac{2m + 1}{2\lambda_k}$ olur. Bu logaritmaların toplamı $-\infty$'dur, dolayısıyla $D_n \to 0$.
2. $m \ge 1$ ve $\lambda_k > 1$ olduğundan $h$ fonksiyonunun $[0, 1]$ üzerinde sürekli bir türevi vardır ve $h(0) = 0$. Bu yüzden $|h(x)| = \big| \int_0^x h' \big| \le \int_0^1 |h'|$. $c = \int_0^1 |u|$ ile $0 \le \int_0^1 (|u| - c)^2 = \int_0^1 u^2 - c^2$.
3. Sonlu sayıda $\lambda_k$ en çok $1$'dir. Bunları atın: $\sum 1/\lambda_k$ toplamı yine ıraksar ve gerilen alt uzay küçülür. Bir $k$ için $m = \lambda_k$ ise ispatlanacak bir şey yoktur. Aksi hâlde 1. maddeyi, $\sum 1/\mu_k = \infty$ olan $\mu_k = \lambda_k - 1 > 0$ ve $m - 1$ için uygulayın. Bu, $\int_0^1 \big( x^{m-1} - \sum b_k x^{\mu_k} \big)^2 < (\varepsilon/m)^2$ olan $b_1, \dots, b_n$ değerlerini verir. $a_k = m b_k / \lambda_k$ ve $h = x^m - \sum a_k x^{\lambda_k}$ olsun. O zaman $h' = m \big( x^{m-1} - \sum b_k x^{\mu_k} \big)$ ve 2. madde $\lVert h \rVert_\infty < \varepsilon$ verir. Böylece gerilen alt uzayın kapanışı $1$'i ve bütün $x^m$'leri, dolayısıyla bütün polinomları içerir ve Weierstrass teoremi gereğince $C[0, 1]$'dir.
:::

::: solution exr:sw-c0
1. $p(x) e^{-jx^2} \cdot q(x) e^{-kx^2} = p(x) q(x) e^{-(j + k)x^2}$ ve her polinom $p$ ile $k \ge 1$ için $x \to \pm\infty$ iken $p(x) e^{-kx^2} \to 0$.
2. $-\pi < \theta < \pi$ için $x = \tan(\theta/2)$ ile $\phi(x) = (\cos\theta, \sin\theta)$. $\{ (\cos\theta, \sin\theta) : |\theta| \le \pi - \delta \}$ yayında, sürekli ve bire bir örten $\theta \mapsto (\cos\theta, \sin\theta)$ dönüşümünün tersi, @sec:sw-complex içindeki akıl yürütmeyle süreklidir. Böylece $F(\cos\theta, \sin\theta) = f(\tan(\theta/2))$ orada süreklidir. $s_0$ yakınında $\theta$ açısı $\pm\pi$'ye yakındır, bu yüzden $|\tan(\theta/2)|$ büyüktür ve $|F|$ küçüktür. Böylece $F$, $s_0$'da $F(s_0) = 0$ ile süreklidir.
3. $f \in A$ için $F$ fonksiyonları $C(S)$ içinde bir $B$ cebiri oluşturur ve hepsi $s_0$'da sıfır olur. $e^{-x^2}$ fonksiyonu pozitiftir, bu yüzden $B$ başka hiçbir noktada sıfır olmaz ve $s_0$'ı diğer noktalardan ayırır. $|x| \ne |y|$ olan $\phi(x) \ne \phi(y)$ noktaları $e^{-x^2}$ ile, $x$ ile $-x$ ise $x e^{-x^2}$ ile ayrılır. @exr:sw-vanishing-point gereğince $B$'nin kapanışı $\{ F : F(s_0) = 0 \}$ kümesidir. $f \in C_0(\mathbb{R})$ ve $G \in B$ için $\sup_{\mathbb{R}} |f - G \circ \phi| \le \lVert F - G \rVert_\infty$.
:::

::: solution exr:sw-heat
1. $u = (t - x)/\sqrt s$ değişken değiştirmesi, $\frac1{\sqrt{\pi s}} \int e^{-(x - t)^2/s} \, dt = 1$ olduğunu gösterir. Böylece $W_s f(x) - f(x)$, $\big( f(t) - f(x) \big)$ ifadesinin bu çekirdekle integralidir. $f$ fonksiyonu $\mathbb{R}$ üzerinde düzgün süreklidir ve $|f| \le M$. $|t - x| < \delta$ için $|f(t) - f(x)| < \varepsilon/2$ olacak şekilde $\delta$ seçin. $|t - x| < \delta$ olan kısım en çok $\varepsilon/2$'dir. $|t - x| \ge \delta$ olan kısım en çok $\frac{2M}{\sqrt\pi} \int_{|u| \ge \delta/\sqrt s} e^{-u^2} \, du$ olur ve bu sınır, $x$'ten bağımsız olarak $s \to 0$ iken $0$'a yakınsar.
2. $x, t \in [0, 1]$ için $u = (x - t)^2/s \le 1/s$. $S_N$, $e^{-u}$ serisinin $N$. dereceden kısmi toplamı olsun ve $0 \le u \le 1/s$ için $|e^{-u} - S_N(u)| \le \eta_N$, $\eta_N \to 0$ olsun. O zaman $\frac1{\sqrt{\pi s}} \int_0^1 f(t) S_N\big( (x - t)^2/s \big) \, dt$, $x$'in bir polinomudur ve $x \in [0, 1]$ için $W_s f(x)$'ten en çok $M \eta_N / \sqrt{\pi s}$ kadar farklıdır.
3. $\lVert W_s f - f \rVert < \varepsilon/2$ olacak şekilde $s$, sonra $M \eta_N / \sqrt{\pi s} < \varepsilon/2$ olacak şekilde $N$ seçin. Genel durum, @thm:sw-weierstrass ispatındaki gibi gelir.
:::

::: solution exr:sw-remez-compute
1. $n = 1, \dots, 6$ için $E_n(e^x)$'in $1/\big(2^n (n + 1)!\big)$'e oranları $1.1152$, $1.0804$, $1.0614$, $1.0496$, $1.0415$ ve $1.0357$'dir. Bunlar $1$'e yakınsar. $x^{n+1}/(n + 1)!$ terimi $e^x$ serisinin geri kalanına baskındır ve @prop:sw-chebyshev-minimal gereğince onun en iyi yaklaşımı $2^{-n}/(n + 1)!$ hatasını bırakır.
2. $n = 2$ için program, $-1$, $-0.5$, $0$, $0.5$ referansıyla $0.125000$ hatasını verir; $n = 3$ için $-1$, $-0.5$, $0$, $0.5$, $1$ referansıyla yine $0.125000$ hatasını verir. İkisi de $x^2 + \frac18$ ile uyuşur.
3. Başlangıç referansı simetriktir ve $x_{5-i} = -x_i$. $(p, E)$ çift $f = |x|$ için dengeli denklemleri çözerse, $(-1)^{5-i} = -(-1)^i$ olduğundan $(p(-x), -E)$ de çözer. Çözüm, @prop:sw-vallee-poussin içindeki akıl yürütmeyle tektir, bu yüzden $E = 0$ olur ve $p$, $|x|$'i altı noktada interpole eder. O zaman 4. adımdaki ekstremumlar, işaretleri sırayla değişen $n + 2$'den az nokta verir ve program bir turdan sonra $0 \le E_4(|x|) \le 0.2$ sınırlarıyla durur. $n = 5$ için program, $0$, $\pm 0.28443$, $\pm 0.77708$, $\pm 1$ referansıyla $E_5(|x|) = 0.067621$ verir. 5. dereceden en iyi yaklaşım @exr:sw-abs-best gereğince çifttir, bu yüzden derecesi $4$'tür ve $E_4(|x|) = 0.067621$.
:::

::: solution exr:sw-lean
Birinci madde, Mathlib'deki Weierstrass teoreminin sürekli $|x|$ fonksiyonuna uygulanmasıdır. 2. madde, polinomların noktaları ayırdığı bilgisiyle birlikte Stone-Weierstrass teoremidir.

```lean
import Mathlib

open Set

theorem abs_near : ∃ p : Polynomial ℝ, ∀ x ∈ Icc (-1 : ℝ) 1, |p.eval x - abs x| < 1 / 100 :=
  exists_polynomial_near_of_continuousOn (-1) 1 (fun x => |x|) continuous_abs.continuousOn
    (1 / 100) (by norm_num)

theorem poly_dense :
    (polynomialFunctions (Icc (0 : ℝ) 1)).topologicalClosure = ⊤ :=
  ContinuousMap.subalgebra_topologicalClosure_eq_top_of_separatesPoints _
    (polynomialFunctions_separatesPoints _)
```
:::
