---
title: "Çözümler"
source: content/N7-functional-analysis/11-banach-algebras/solutions.md
source_hash: "b308c70c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gelf-examples
1. $\cos^2 t = \frac12 + \frac14 e^{2 i t} + \frac14 e^{-2 i t}$'dir, dolayısıyla $c_0 = \frac12$, $c_{\pm 2} = \frac14$ olur, öteki katsayılar $0$'dır ve norm $1$'dir.
2. $f(t) = 1 - e^{i t} + e^{-i t} = 1 - 2 i \sin t$ alın. O zaman $\lVert f \rVert_W = 3$ olur ve $|f(t)| = \sqrt{1 + 4 \sin^2 t} \le \sqrt5$'tir, dolayısıyla $\lVert f \rVert_\infty = \sqrt5 \approx 2.236$ olur.
3. Ortalama, $1/(2 + \cos t)$'nin $c_0$ katsayısıdır; bu da $\frac{1}{\sqrt3}$'tür.
:::

::: answer chk:gelf-algebras
1. $(1 - a)^{-1} - 1 = \sum_{n \ge 1} a^n$ ve $\lVert \sum_{n \ge 1} a^n \rVert \le \sum_{n \ge 1} \lVert a \rVert^n = \lVert a \rVert / (1 - \lVert a \rVert)$ olur.
2. $z - f$, ancak ve ancak sıfırı yoksa $C[-1, 2]$ içinde tersinirdir, dolayısıyla $\sigma(f) = f([-1, 2]) = [0, 4]$ ve $r(f) = 4$ olur. Ayrıca $\lVert f^n \rVert^{1/n} = (4^n)^{1/n} = 4$'tür.
3. $N^2 = 0$'dır. $z \ne 0$ için $(z - N)^{-1} = (z + N) / z^2$'dir ve $N$ tersinir değildir. Demek ki $\sigma(N) = \{0\}$ ve $r(N) = 0$ olur, oysa $\lVert N \rVert = 1$'dir.
:::

::: answer chk:gelf-characters
1. $\varphi$ bir karakter olsun. O zaman $\varphi(1) = 1$'dir, dolayısıyla $\ker \varphi$, koboyutu $1$ olan ve $1$'i içermeyen bir alt uzaydır. Kapanışı, $\ker \varphi$'yi içeren bir alt uzaydır. $1$'i içermez, çünkü $\lVert 1 - a \rVert < 1$ olan her $a$ tersinirdir, dolayısıyla $\varphi(a) \ne 0$ olur. Demek ki kapanış $\ker \varphi$'dir.
2. $\{ f : f(\frac12) = 0 \}$ ideali, yani $\delta_{1/2}$'nin çekirdeği.
3. Hayır. Bu bir has idealdir ve $\{ f : f(0) = 0 \}$ idealinin içindedir. Ondan küçüktür, çünkü $f(s) = s$ ikinci idealdedir, birincide değildir.
:::

::: answer chk:gelf-transform
1. $\hat{x}(e^{i t}) = e^{i t} + e^{-i t} = 2 \cos t$'dir, dolayısıyla $\sigma(x) = [-2, 2]$ olur.
2. Hayır. $1 + w + w^2$ dönüşümü $w = e^{2 \pi i / 3} \in \mathbb{T}$'de sıfırdır.
3. @prop:gelf-disc ve @thm:gelf-transform teoreminin 3. maddesi gereğince, $w = 1$ ile, $r(x) = \max_{|w| \le 1} |\sum_n x_n w^n| \ge \sum_n x_n = \lVert x \rVert_1$ olur. Ayrıca $r(x) \le \lVert x \rVert_1$'dir.
:::

::: answer chk:gelf-c-star
1. $\lVert u \rVert^2 = \lVert u^* u \rVert = \lVert 1 \rVert = 1$'dir ve aynı biçimde $\lVert u^* \rVert = 1$ olur. $z \in \sigma(u)$ olsun. O zaman $|z| \le 1$'dir ve $u$ tersinir olduğundan $z \ne 0$'dır. $z^{-1} - u^{-1} = z^{-1} u^{-1} (u - z)$ eşitliğinden $z^{-1} \in \sigma(u^{-1})$ çıkar, dolayısıyla $|z^{-1}| \le \lVert u^* \rVert = 1$ olur. Buradan $|z| = 1$ olur.
2. $\lVert a \rVert^2 = \lVert a^* a \rVert \le \lVert a^* \rVert \lVert a \rVert$'dır, dolayısıyla $\lVert a \rVert \le \lVert a^* \rVert$ olur. Bunu, $(a^*)^* = a$ ile, $a^*$'a uygulayın.
3. $h^2 = I$'dır ve $h$'nin özdeğerleri $1$ ve $-1$'dir, dolayısıyla $\sigma(h) = \{1, -1\}$ ve $r(h) = 1$ olur. $h$ koordinatların yerini değiştirdiğinden $\lVert h \rVert = 1 = r(h)$ olur.
:::

::: answer chk:gelf-functional-calculus
1. $f(T) = \frac16 P_1 + P_2 = \frac{1}{30} \begin{pmatrix} 10 & -10 \\ -10 & 25 \end{pmatrix}$'dir ve satırları $(\frac13, -\frac13)$ ve $(-\frac13, \frac56)$'dır. $\det T = 6$ olduğundan $T^{-1} = \frac16 \begin{pmatrix} 2 & -2 \\ -2 & 5 \end{pmatrix}$, yani aynı matristir.
2. $\sigma(T) \subseteq \mathbb{R}$ üzerinde $\overline{u} = u$'dur. Demek ki $T^* = \overline{u}(T) = u(T) = T$ olur.
3. $\ell^2$'yi Bölüm 3'teki gibi 1'den başlayarak indisleyin. O zaman $(S^*)^* S^* = S S^* = P$, $\{ x : x_1 = 0 \}$ üzerine ortogonal izdüşümdür (@prop:bop-shift-isometry). $P$ pozitiftir ve $P^2 = P$'dir, dolayısıyla $|S^*| = P$ olur. $P$'nin görüntü kümesi kapalıdır, orada $U (P x) = S^* x$ ve $U e_1 = 0$ olur. $S^* e_1 = 0$ olduğundan $U = S^*$'dır; bu, üniter değildir.
:::

::: answer chk:gelf-applications
1. $\sigma(T_g) = g([0, 1]) = [0, \frac14]$ olur.
2. $M_g^* M_g = M_{|g|^2} = I$ ve $M_g M_g^* = I$'dır, dolayısıyla $M_g$ üniterdir. @cor:gelf-multiplication gereğince $\sigma(M_g) = \{ e^{i \theta} : 0 \le \theta \le \pi \}$, yani çemberin üst yarısıdır.
3. $(f * f)(x)$, $[0, 1] \cap [x - 1, x]$'in uzunluğudur: $[0, 1]$ üzerinde $x$, $[1, 2]$ üzerinde $2 - x$, başka yerlerde $0$'dır. Ayrıca $\varphi_\xi(f) = (1 - e^{-i \xi}) / (i \xi)$'dir. Kısmi integrasyon $\varphi_\xi(f * f) = (2 e^{-i \xi} - 1 - e^{-2 i \xi}) / \xi^2 = - (1 - e^{-i \xi})^2 / \xi^2$ verir; bu, $\varphi_\xi(f)^2$'dir.
:::

## Alıştırmalar

::: solution exr:gelf-inverse-l1
1. $\lVert \frac12 e_1 \rVert_1 = \frac12 < 1$ ve $e_1^n = e_n$'dir. @prop:gelf-units-open gereğince ters $\sum_{n \ge 0} 2^{-n} e_n$'dir. Gerçekten $(e_0 - \frac12 e_1) * \sum_n 2^{-n} e_n = \sum_n 2^{-n} e_n - \sum_n 2^{-n-1} e_{n+1} = e_0$ olur.
2. $\ell^1(\mathbb{Z})$ içinde $e_1 - \frac12 e_0 = e_1 * (e_0 - \frac12 e_{-1})$'dir. Burada $e_1$'in tersi $e_{-1}$'dir ve $e_0 - \frac12 e_{-1}$'in tersi, 1. maddedeki gibi, $\sum_{n \ge 0} 2^{-n} e_{-n}$'dir. Demek ki ters $\sum_{n \ge 0} 2^{-n} e_{-n-1}$'dir. $\ell^1(\mathbb{N})$ içinde @prop:gelf-disc önermesindeki $\varphi_{1/2}$ karakteri $\varphi_{1/2}(e_1 - \frac12 e_0) = 0$ verir. Tersinir bir $a$ için her karakterde $\varphi(a) \varphi(a^{-1}) = 1$'dir, dolayısıyla $e_1 - \frac12 e_0$ orada tersinir değildir.
:::

::: solution exr:gelf-c2
1. $\epsilon_1 = (1, 0)$ ve $\epsilon_2 = (0, 1)$ olsun. Bir $\varphi$ karakteri için $\varphi(\epsilon_j)^2 = \varphi(\epsilon_j)$, $\varphi(\epsilon_1) \varphi(\epsilon_2) = \varphi(0) = 0$ ve $\varphi(\epsilon_1) + \varphi(\epsilon_2) = \varphi(1) = 1$ olur. Demek ki değerlerden biri $1$, öteki $0$'dır ve $\varphi(a) = a_1$ ya da $\varphi(a) = a_2$ olur. İki dönüşüm de karakterdir, dolayısıyla $\Delta(\mathbb{C}^2)$'nin iki noktası vardır ve @thm:gelf-transform teoreminin 2. maddesi gereğince $\sigma(a) = \{a_1, a_2\}$ olur.
2. $E_{j k}$ matris birimleri ve $\varphi$ bir karakter olsun. $E_{1 2}^2 = 0$ olduğundan $\varphi(E_{1 2}) = 0$ ve aynı biçimde $\varphi(E_{2 1}) = 0$ olur. O zaman $\varphi(E_{1 1}) = \varphi(E_{1 2}) \varphi(E_{2 1}) = 0$, $\varphi(E_{2 2}) = \varphi(E_{2 1}) \varphi(E_{1 2}) = 0$ ve $\varphi(I) = \varphi(E_{1 1} + E_{2 2}) = 0$ olur. Ama bir karakter için $\varphi(I) = 1$'dir.
:::

::: solution exr:gelf-c-star-ck
1. $f \mapsto \overline{f}$ eşlenik doğrusaldır, $\overline{\overline{f}} = f$ ve $\overline{f g} = \overline{g} \, \overline{f}$'dir. Ayrıca $\lVert \overline{f} f \rVert_\infty = \max |f|^2 = \lVert f \rVert_\infty^2$ olur.
2. Dönüşüm eşlenik doğrusaldır ve $(x^*)^* = x$'tir. Çarpım için $((x * y)^*)_n = \sum_k \overline{x_k} \, \overline{y_{-n-k}} = \sum_k (x^*)_{-k} (y^*)_{n+k} = (y^* * x^*)_n$ olur. $x^*$'ın modülleri $x$'inkilerle aynı olduğundan norm korunur. $x = e_0 + e_1 - e_2$ için $x^* = e_0 + e_{-1} - e_{-2}$'dir. $1 + w - w^2$ ile $1 + w^{-1} - w^{-2}$'nin çarpımı $3 - w^2 - w^{-2}$'dir, dolayısıyla $x^* x = 3 e_0 - e_2 - e_{-2}$ olur. O zaman $\lVert x^* x \rVert_1 = 5$ ve $\lVert x \rVert_1^2 = 9$'dur. Demek ki $\ell^1(\mathbb{Z})$ bu involüsyonla bir C*-cebiri değildir.
:::

::: solution exr:gelf-weighted
1. $x \mapsto (2^{|n|} x_n)$ dönüşümü $\ell^1_\omega(\mathbb{Z})$'den $\ell^1(\mathbb{Z})$ üzerine bir izometridir, dolayısıyla uzay tamdır. $2^{|n|} \le 2^{|k|} \, 2^{|n - k|}$ olduğundan Kısım 11.1'deki hesap $\lVert x * y \rVert_\omega \le \lVert x \rVert_\omega \lVert y \rVert_\omega$ verir. Birim, normu $1$ olan $e_0$'dır.
2. $\varphi$ bir karakter ve $w = \varphi(e_1)$ olsun. $e_1$'in $e_{-1}$ tersi olduğundan $w \ne 0$'dır. @lem:gelf-character-norm gereğince her $n \in \mathbb{Z}$ için $|w|^n = |\varphi(e_n)| \le \lVert e_n \rVert_\omega = 2^{|n|}$ olur. Bu, $n \to \infty$ ile $|w| \le 2$, $n \to -\infty$ ile $|w| \ge \frac12$ verir. Sonlu diziler yoğundur ve $\varphi$ süreklidir, dolayısıyla $\varphi(x) = \sum_n x_n w^n$ olur. Tersine, $\frac12 \le |w| \le 2$ için $|w^n| \le 2^{|n|}$'dir, dolayısıyla seri mutlak yakınsar ve Kısım 11.1'deki gruplama gereğince çarpımsaldır. @thm:gelf-transform teoreminin 2. maddesi gereğince $\sigma(e_1) = \{ w : \frac12 \le |w| \le 2 \}$ olur.
3. $2 - w$ dönüşümü $w = 2$'de sıfırdır, dolayısıyla $2 e_0 - e_1$, $\ell^1_\omega(\mathbb{Z})$ içinde tersinir değildir. $\mathbb{T}$ üzerinde $2 - w$'nin sıfırı yoktur, dolayısıyla $\ell^1(\mathbb{Z})$ içinde tersinirdir ve tersi $\sum_{n \ge 0} 2^{-n-1} e_n$'dir. Bu ters için $\lVert \cdot \rVert_\omega = \sum_n \frac12 = \infty$ olur.
:::

::: solution exr:gelf-bidisc
1. $\ell^1(\mathbb{N})$ için olan ispat indis çiftleriyle de işler: çift toplamlar mutlak yakınsar ve yeniden gruplanabilir. Birim $e_{0 0}$'dır.
2. $\varphi$ bir karakter, $w_1 = \varphi(e_{1 0})$ ve $w_2 = \varphi(e_{0 1})$ olsun. $e_{1 0}^n = e_{n 0}$'ın normu $1$ olduğundan $|w_1|^n \le 1$ ve $|w_1| \le 1$ olur, aynı biçimde $|w_2| \le 1$ olur. $e_{j k} = e_{1 0}^j e_{0 1}^k$ olduğundan $\varphi(e_{j k}) = w_1^j w_2^k$'dir ve süreklilik formülü verir. Tersine, kapalı bidiskin her noktası, mutlak yakınsaklık ve yeniden gruplama ile, bir karakter verir. Bidiskten $\Delta$'ya dönüşüm birebirdir, çünkü $\varphi(e_{1 0})$ ve $\varphi(e_{0 1})$ noktayı geri verir. Zayıf-yıldız topolojisine göre süreklidir, çünkü her $\varphi(x)$, $w_1$ ve $w_2$'nin polinomlarının düzgün limitidir. @thm:tcpt-homeomorphism gereğince bir homeomorfizmadır.
3. Hayır. $1 - \frac12 w_1 - \frac12 w_2$ dönüşümü $(1, 1)$'de sıfırdır.
:::

::: solution exr:gelf-cos-squared
1. $(2 + \cos t)^2$, $W$'dedir ve sıfırı yoktur, dolayısıyla @thm:gelf-wiener gereğince $f \in W$ olur. Ayrıca $f$, @eq:gelf-two-plus-cos gereğince $W$'de olan $1/(2 + \cos t)$'nin kendisiyle çarpımıdır ve $W$, @eq:gelf-product gereğince çarpma altında kapalıdır.
2. @eq:gelf-product gereğince $c_n = \frac13 \sum_k (-r)^{|k| + |n - k|}$'dir. $n \ge 0$ olsun. $0 \le k \le n$ için üs $n$'dir ve böyle $n + 1$ tane $k$ vardır. $j \ge 1$ olmak üzere $k = -j$ ve $k = n + j$ için üs $n + 2 j$'dir. Demek ki şu geçerlidir:
$$ c_n = \frac13 (-r)^n \Big( n + 1 + \frac{2 r^2}{1 - r^2} \Big) = \frac13 (-r)^n \Big( n + \frac{1 + r^2}{1 - r^2} \Big) . $$
Burada $1 + r^2 = 8 - 4 \sqrt3 = 4 r$ ve $1 - r^2 = 4 \sqrt3 - 6 = 2 \sqrt3 \, r$'dir, dolayısıyla kesir $\frac{2}{\sqrt3}$'tür. Bu, $n \ge 0$ için formülü verir ve $f$ çift olduğundan $c_{-n} = c_n$'dir. Sayısal olarak $c_0 = 0.384900$, $c_1 = -0.192450$ ve $c_2 = 0.075499$'dur.
3. $(-1)^n c_n = |c_n|$'dir, dolayısıyla $\lVert f \rVert_W = \sum_n (-1)^n c_n = f(\pi) = 1$ olur.
:::

::: solution exr:gelf-not-dense
1. $\hat{x}(e^{i t}) = \sum_n x_n e^{i n t}$ düzgün yakınsar ve $n \ge 1$ için $\frac{1}{2 \pi} \int_0^{2 \pi} e^{i n t} \, dt = 0$'dır. Demek ki ortalama $x_0 = \hat{x}(0)$'dır.
2. $\lVert \hat{x} - g \rVert_\infty < \frac12$ olduğunu varsayalım. $g(0) = 0$ olduğundan $|\hat{x}(0)| < \frac12$ olur. Çember üzerinde $g = 1$'dir, dolayısıyla $\operatorname{Re} \hat{x}(e^{i t}) > \frac12$ olur ve 1. maddedeki ortalamanın gerçek kısmı $> \frac12$ olur. Bu, $|\hat{x}(0)| < \frac12$ ile çelişir. Demek ki $g \in C(\overline{\mathbb{D}})$'nin görüntü kümesine uzaklığı en az $\frac12$'dir.
:::

::: solution exr:gelf-c1
1. $(f g)' = f' g + f g'$'dür, dolayısıyla $\lVert f g \rVert \le \lVert f \rVert_\infty \lVert g \rVert_\infty + \lVert f' \rVert_\infty \lVert g \rVert_\infty + \lVert f \rVert_\infty \lVert g' \rVert_\infty \le \lVert f \rVert \lVert g \rVert$ olur. $(f_n)$ bir Cauchy dizisi ise düzgün olarak $f_n \to f$ ve $f_n' \to h$ olur ve $f_n(x) = f_n(0) + \int_0^x f_n'$ eşitliği $f(x) = f(0) + \int_0^x h$ verir. Demek ki $f \in A$, $f' = h$ ve $A$ içinde $f_n \to f$ olur. Birim, normu $1$ olan $1$'dir.
2. Her $\delta_s$ bir karakterdir. $\varphi$ bir karakter ve $s = \varphi(u)$ olsun. $z \notin [0, 1]$ için $z - u$'nun $A$ içinde $1/(z - x)$ tersi vardır, dolayısıyla $\varphi(u) \ne z$ ve $s \in [0, 1]$ olur. O zaman her $p$ polinomu için $\varphi(p) = p(s)$'dir. Polinomlar $A$ içinde yoğundur: $f$ ve $\varepsilon > 0$ verildiğinde, $\lVert f' - q \rVert_\infty < \varepsilon$ olan bir $q$ polinomu (@thm:sw-stone-weierstrass) ve $p(x) = f(0) + \int_0^x q$ alın. O zaman $\lVert f - p \rVert < 2 \varepsilon$ olur. $\varphi$ sürekli olduğundan (@lem:gelf-character-norm) $\varphi = \delta_s$ olur.
3. $[0, 1]$ üzerinde $\hat{u} = u$'dur, dolayısıyla $r(u) = \lVert \hat{u} \rVert_\infty = 1$ olur, oysa $\lVert u \rVert = 1 + 1 = 2$'dir.
:::

::: solution exr:gelf-exponential
1. $\sum_n \lVert a^n \rVert / n! \le e^{\lVert a \rVert}$'dır, dolayısıyla seri mutlak yakınsar. Mutlak yakınsak iki serinin Cauchy çarpımı ve $a b = b a$ olduğundan geçerli olan binom formülü $e^a e^b = \sum_n \sum_k \frac{a^k b^{n-k}}{k! \, (n - k)!} = e^{a + b}$ verir. Demek ki $e^a e^{-a} = e^0 = 1$ olur.
2. Bir $\varphi$ karakteri için süreklilik $\varphi(e^a) = \sum_n \varphi(a)^n / n! = e^{\varphi(a)}$ verir. @thm:gelf-transform teoreminin 2. maddesi gereğince $\sigma(e^a) = \{ e^{\varphi(a)} : \varphi \in \Delta(A) \} = \{ e^z : z \in \sigma(a) \}$ olur.
3. İnvolüsyon normu korur (@chk:gelf-c-star), dolayısıyla süreklidir ve $(e^{i h})^* = \sum_n (-i h)^n / n! = e^{-i h}$ olur. $1$ ve $h$ ile üretilen kapalı alt cebir değişmelidir ve orada 1. madde $e^{i h} e^{-i h} = 1 = e^{-i h} e^{i h}$ verir.
:::

::: solution exr:gelf-polar
1. $T^* T$, köşegen elemanları $0$ ve $1$ olan köşegen matristir, yani bir izdüşümdür, dolayısıyla $|T| = T^* T$ olur. Görüntü kümesini $e_2$ gerer; $U e_2 = T e_2 = e_1$ ve $U e_1 = 0$'dır. Demek ki $U = T$ ve $T = T |T|$ olur.
2. $M_g^* M_g = M_{|g|^2}$'dir ve $M_{|g|}$ pozitiftir ve karesi budur, dolayısıyla @prop:gelf-square-root önermesinin 1. maddesi gereğince $|M_g| = M_{|g|}$ olur. $Z = \{ g = 0 \}$ olsun ve $Z$ dışında $v = g / |g|$, $Z$ üzerinde $v = 0$ olsun. O zaman $U = M_v$ olur. Gerçekten $M_v M_{|g|} = M_g$'dir. $M_{|g|}$'nin görüntü kümesinin kapanışı, $Z$ üzerinde $f = 0$ olan $f$'lerin kümesidir: böyle bir $f$ için $f_n = f \, \mathbf{1}_{\{|g| > 1/n\}} / |g|$, $M_{|g|} f_n \to f$ verir. $M_v$ bu kapanış üzerinde normu korur ve onun ortogonal tümleyeni üzerinde $M_v = 0$'dır.
3. $T$ normal olsun. O zaman $T^* T$ normaldir ve $|T| = f(T^* T)$, değişmeli olan $C^*(T)$'dedir. Demek ki $|T|$, $T$ ile ve $|T|^{-1}$ ile değişmelidir ve $|T| U = |T| T |T|^{-1} = T = U |T|$ olur. Tersine, $U |T| = |T| U$ olsun; $U$, @prop:gelf-square-root önermesinin 3. maddesi gereğince üniterdir. Eşlenik operatörler alınırsa $|T| U^* = U^* |T|$ olur. O zaman $T T^* = U |T| \, |T| U^* = |T| U U^* |T| = |T|^2 = T^* T$ olur.
:::

::: solution exr:gelf-real-mazur
1. Çarpım birleşmeli, değişmeli ve karmaşık çift doğrusaldır; $i (x + i y) = - y + i x$'tir ve birim $1 + i 0$'dır. $\lVert x + i y \rVert_0 = \lVert x \rVert + \lVert y \rVert$ olsun. O zaman üçgen eşitsizliği gereğince $\lVert z w \rVert_0 \le \lVert z \rVert_0 \lVert w \rVert_0$ olur. $e^{i \theta} (x + i y)$ vektörü $(x \cos \theta - y \sin \theta) + i (x \sin \theta + y \cos \theta)$'dır, dolayısıyla $\lVert z \rVert_1 = \sup_\theta \lVert e^{i \theta} z \rVert_0$ olur. Buradan $\lambda \in \mathbb{C}$ için $\lVert \lambda z \rVert_1 = |\lambda| \lVert z \rVert_1$ ve $\lVert z \rVert_0 \le \lVert z \rVert_1 \le 2 \lVert z \rVert_0$ çıkar, dolayısıyla norm tamdır. Ayrıca $\lVert e^{i \theta} z w \rVert_0 \le \lVert e^{i \theta} z \rVert_0 \lVert w \rVert_0 \le \lVert z \rVert_1 \lVert w \rVert_1$ olur. $\lVert z \rVert_2 = \sup \{ \lVert z w \rVert_1 : \lVert w \rVert_1 \le 1 \}$ normu alt çarpımsaldır, $\lVert 1 \rVert_2 = 1$'dir ve $\lVert z \rVert_1 / \lVert 1 \rVert_1 \le \lVert z \rVert_2 \le \lVert z \rVert_1$ eşitsizliklerini sağlar.
2. $z = \alpha + i \beta$ ve $q = a^2 - 2 \alpha a + \alpha^2 + \beta^2 \in A$ olsun. O zaman $B$ içinde $q = (a - z)(a - \overline{z})$'dir. $q \ne 0$ ise $q$'nun $A$ içinde, dolayısıyla $B$ içinde bir tersi vardır ve $B$ değişmeli olduğundan $a - z$, $B$ içinde tersinirdir. Bu, $z \in \sigma_B(a)$ ile çelişir. Demek ki $q = 0$ olur. $\sigma_B(a)$ spektrumu @prop:gelf-spectrum gereğince boş değildir.
3. $a \in A$ ve $\alpha + i \beta \in \sigma_B(a)$ olsun. $\beta = 0$ ise $(a - \alpha)^2 = 0$'dır ve $A$'nın sıfır böleni olmadığından $a = \alpha 1$ olur. $\beta \ne 0$ ise $j = (a - \alpha) / \beta$, $j^2 = -1$ eşitliğini sağlar. Demek ki ya $A = \mathbb{R} 1$'dir ya da $A$, $j^2 = -1$ olan bir $j$ içerir. İkinci durumda her $a \notin \mathbb{R} 1$, $j'^2 = -1$ olmak üzere $\alpha + \beta j'$'dür. O zaman $(j' - j)(j' + j) = 0$'dır, dolayısıyla $j' = \pm j$ ve $A = \mathbb{R} 1 + \mathbb{R} j$ olur; bu, $\mathbb{C}$'ye izomorftur.
:::

::: solution exr:gelf-isometric-transform
1. Dönüşüm normu koruyorsa $\lVert a^2 \rVert = \lVert \hat{a}^2 \rVert_\infty = \lVert \hat{a} \rVert_\infty^2 = \lVert a \rVert^2$ olur. Tersine, tümevarım $\lVert a^{2^k} \rVert = \lVert a \rVert^{2^k}$ verir. Demek ki @prop:gelf-radius gereğince $r(a) = \lim_k \lVert a^{2^k} \rVert^{2^{-k}} = \lVert a \rVert$, @thm:gelf-transform teoreminin 3. maddesi gereğince de $\lVert \hat{a} \rVert_\infty = r(a)$ olur.
2. $u(x) = x$ için $\lVert u^2 \rVert = 1 + 2 = 3$ ve $\lVert u \rVert^2 = 4$'tür.
:::

::: solution exr:gelf-wiener-two
$\sum |x_{m n}| < \infty$ olan $(x_{m n})$ ailelerinden oluşan ve çarpımı $(x * y)_{m n} = \sum_{j, k} x_{j k} \, y_{m - j, \, n - k}$ olan $\ell^1(\mathbb{Z}^2)$'yi kullanın. Kısım 11.1'deki gibi bu, birimi $e_{0 0}$ olan değişmeli bir Banach cebiridir. $\varphi$ bir karakter, $w_1 = \varphi(e_{1 0})$ ve $w_2 = \varphi(e_{0 1})$ olsun. $e_{1 0}$'ın ve $e_{-1, 0}$ tersinin normu $1$ olduğundan $|w_1| \le 1$ ve $|w_1^{-1}| \le 1$'dir, dolayısıyla $|w_1| = 1$ ve aynı biçimde $|w_2| = 1$ olur. Süreklilik gereğince $\varphi(x) = \sum x_{m n} w_1^m w_2^n$'dir ve $\mathbb{T}^2$'nin her noktası bir karakter verir. $w_1 = e^{i s}$ ve $w_2 = e^{i t}$ ile $x = (c_{m n})$'nin dönüşümü $f(s, t) \ne 0$'dır. @thm:gelf-transform teoreminin 4. maddesi gereğince $x$'in bir $y$ tersi vardır. $(s, t)$'deki karakteri $x * y = e_{0 0}$'a uygulamak $f(s, t) \sum y_{m n} e^{i (m s + n t)} = 1$ verir.
:::

::: solution exr:gelf-c-star-norm
1. $z - a$'nın tersi $b$ ise, $\pi(1) = 1$ olduğundan $\pi(b)$, $z - \pi(a)$'nın tersidir. Demek ki $\sigma(\pi(a)) \subseteq \sigma(a)$ ve $r(\pi(a)) \le r(a)$ olur.
2. $a^* a$ ve $\pi(a^* a) = \pi(a)^* \pi(a)$ öz-eşleniktir. @eq:gelf-c-star ve @prop:gelf-self-adjoint-real önermesinin 2. maddesi gereğince $\lVert \pi(a) \rVert^2 = \lVert \pi(a^* a) \rVert = r(\pi(a^* a)) \le r(a^* a) = \lVert a^* a \rVert = \lVert a \rVert^2$ olur.
3. İki norm cebiri bir C*-cebiri yapıyorsa birim dönüşüm, iki yönde de 2. maddedeki gibi bir dönüşümdür. Demek ki her norm en çok öteki kadardır.
:::

::: solution exr:gelf-gelfand1941
1. @prop:gelf-maximal önermesinin 1. maddesi gereğince maksimal idealler karakterlerin çekirdekleridir. Demek ki $a$, ancak ve ancak her karakter için $\varphi(a) = 0$ ise, yani $\hat{a} = 0$ ise radikaldedir. @thm:gelf-transform teoreminin 3. maddesi ve @prop:gelf-radius gereğince bu, ancak ve ancak $\lVert a^n \rVert^{1/n} \to 0$ ise geçerlidir.
2. $y \mapsto x - y$ değişken değiştirmesi $f * g = g * f$ verir. Fubini teoremi gereğince $\int_0^1 |f * g| \le \int_0^1 |g(y)| \int_y^1 |f(x - y)| \, dx \, dy \le \lVert f \rVert_1 \lVert g \rVert_1$ olur. Birleşme özelliği aynı biçimde çıkar.
3. Tümevarımla $|f^{* n}(x)| \le \lVert f \rVert_\infty^n x^{n-1} / (n - 1)!$ olur: adım $\int_0^x \lVert f \rVert_\infty \lVert f \rVert_\infty^n y^{n-1} / (n - 1)! \, dy = \lVert f \rVert_\infty^{n+1} x^n / n!$'dir. $[0, 1]$ üzerinde integral alın.
4. $\lVert f * g + \lambda g + \mu f \rVert_1 + |\lambda \mu| \le (\lVert f \rVert_1 + |\lambda|)(\lVert g \rVert_1 + |\mu|)$ olduğundan norm alt çarpımsaldır ve birim $(0, 1)$'dir. $\varphi$ bir karakter olsun. Sınırlı $f$ için 3. madde ve @lem:gelf-character-norm, $|\varphi(f, 0)|^n = |\varphi(f^{* n}, 0)| \le \lVert f \rVert_\infty^n / n!$ verir. Demek ki $|\varphi(f, 0)| \le \lVert f \rVert_\infty (n!)^{-1/n} \to 0$ olur. Sınırlı fonksiyonlar $L^1[0, 1]$ içinde yoğundur ve $\varphi$ süreklidir, dolayısıyla her $f$ için $\varphi(f, 0) = 0$ ve $\varphi(f, \lambda) = \lambda$ olur. Radikal bu tek karakterin çekirdeğidir, yani $L^1[0, 1] \times \{0\}$'dır. $L^1[0, 1]$'in bir $\psi$ karakteri, $A_1$'in bu biçimde olmayan $(f, \lambda) \mapsto \psi(f) + \lambda$ karakterini verirdi. Demek ki $L^1[0, 1]$'in hiç karakteri yoktur.
:::

::: solution exr:gelf-gelfandnaimark1943
1. $h = h^*$ ve gerçek $t$ için $\lVert h + i t \rVert^2 = \lVert (h - i t)(h + i t) \rVert = \lVert h^2 + t^2 \rVert \le \lVert h \rVert^2 + t^2$ olur. $\omega(h) = \alpha + i \beta$ yazın. O zaman $\alpha^2 + (\beta + t)^2 = |\omega(h + i t)|^2 \le \lVert h \rVert^2 + t^2$'dir, dolayısıyla bütün $t$'ler için $2 \beta t \le \lVert h \rVert^2$ ve $\beta = 0$ olur. $\lVert p \rVert \le 1$ olan $p = a^* a$ için $\sigma(p) \subseteq [0, 1]$'dir, dolayısıyla @prop:gelf-self-adjoint-real önermesinin 2. maddesi gereğince $\lVert 1 - p \rVert = r(1 - p) \le 1$ olur. O zaman $1 - \omega(p) = \omega(1 - p) \le 1$ ve $\omega(p) \ge 0$ olur. Ölçekleme, her $a$ için $\omega(a^* a) \ge 0$ verir.
2. Bütün $\lambda \in \mathbb{C}$'ler için $\omega((a + \lambda b)^* (a + \lambda b)) \ge 0$'dır. $\lambda = 1$ ve $\lambda = i$ ile bu, $\omega(b^* a) = \overline{\omega(a^* b)}$ verir ve o zaman Cauchy-Schwarz eşitsizliğinin ispatı $|\omega(a^* b)|^2 \le \omega(a^* a) \, \omega(b^* b)$ verir. Bu eşitsizlik gereğince $N$, her $c \in A$ için $\omega(c^* a) = 0$ olan $a$'ların kümesidir, dolayısıyla bir alt uzaydır. $a \in N$ ve $b \in A$ için $\omega((b a)^* (b a)) = \omega((b^* b a)^* a) = 0$ olur.
3. $r(a^* a) = \lVert a^* a \rVert = \lVert a \rVert^2$ olduğundan $\sigma(a^* a) \subseteq [0, \lVert a \rVert^2]$'dir. $C$, $1$ ve $a^* a$ ile üretilen kapalı alt cebir, yani değişmeli bir C*-cebiri olsun ve $k = \lVert a \rVert^2 - a^* a$ olsun. @lem:gelf-permanence lemmasının ispatı $B(H)$ yerine $A$ içinde de işler, dolayısıyla $\sigma_C(k) = \sigma(k) \subseteq [0, \lVert a \rVert^2]$ olur. @thm:gelf-naimark gereğince $\hat{c} = \sqrt{\hat{k}}$ olan öz-eşlenik bir $c \in C$ vardır, dolayısıyla $c^2 = k$ olur. O zaman $\lVert a \rVert^2 b^* b - b^* a^* a b = (c b)^* (c b)$'dir ve 1. madde eşitsizliği verir.
4. 3\. madde gereğince $\lVert [a b] \rVert^2 = \omega(b^* a^* a b) \le \lVert a \rVert^2 \lVert [b] \rVert^2$ olur. Demek ki $\pi_\omega(a)$, $A / N$ üzerinde iyi tanımlıdır, $\lVert a \rVert$ ile sınırlıdır ve $H_\omega$'ya genişler. $a$'ya göre doğrusal ve çarpımsaldır. Ayrıca $\langle [c], \pi_\omega(a) [b] \rangle = \omega(c^* a b) = \langle \pi_\omega(a^*) [c], [b] \rangle$ ve $\langle [1], \pi_\omega(a) [1] \rangle = \omega(a)$ olur.
5. $a^* a$'nın $C$ içindeki dönüşümü, $C$'nin bir $\psi$ karakterinde $\lVert a^* a \rVert = \lVert a \rVert^2$ değerini alır, çünkü $\sigma(a^* a) \subseteq [0, \lVert a \rVert^2]$ kümesi $r(a^* a)$'yı içerir. Burada @lem:gelf-character-norm gereğince $\lVert \psi \rVert = 1 = \psi(1)$'dir. @thm:hahn-norming teoreminin karmaşık biçimi (@exr:hahn-complex-real alıştırmasının 3. maddesi) gereğince $\psi$, $A$ üzerinde $\lVert \omega \rVert = 1$ olan doğrusal bir $\omega$ dönüşümüne, yani bir duruma genişler. O zaman $\lVert \pi_\omega(a) [1] \rVert^2 = \omega(a^* a) = \lVert a \rVert^2$ ve $\lVert [1] \rVert^2 = \omega(1) = 1$'dir, dolayısıyla $\lVert \pi_\omega(a) \rVert \ge \lVert a \rVert$ olur. 4. madde ile birlikte, $\bigoplus_\omega H_\omega$ üzerindeki $\pi(a) = \bigoplus_\omega \pi_\omega(a)$ direkt toplamı için $\lVert \pi(a) \rVert = \sup_\omega \lVert \pi_\omega(a) \rVert = \lVert a \rVert$ olur.
:::

::: solution exr:gelf-fft-aliasing
1. Kısım 11.1'deki gibi, $s = \sqrt{a^2 - 1}$ ve $r = a - s$ ile, $z^2 + 2 a z + 1$'in kökleri $-r$ ve $-1/r$'dir ve $1/r - r = 2 s$'dir. Demek ki $\frac{1}{a + \cos t} = \frac{1}{s} \sum_n (-r)^{|n|} e^{i n t}$ olur.
2. `Inverse(Seq{Lo: -1, C: []float64{0.5, 2, 0.5}}, N)` çağrısını yapın ve $n = 0$ için olan elemanı $1/\sqrt3$ ile karşılaştırın. $N$ çift olduğundan hata $\sum_{m \ne 0} d_{m N} = \frac{2}{\sqrt3} \frac{r^N}{1 - r^N}$'dir.

| $N$ | $d_0$'daki hata | formül |
| --- | --- | --- |
| $4$ | $5.983064 \cdot 10^{-3}$ | $5.983064 \cdot 10^{-3}$ |
| $8$ | $3.068319 \cdot 10^{-5}$ | $3.068319 \cdot 10^{-5}$ |
| $16$ | $8.15283 \cdot 10^{-10}$ | $8.15283 \cdot 10^{-10}$ |
| $32$ | $0$ | $5.76 \cdot 10^{-19}$ |

$N = 32$ için hata, çift duyarlığın yuvarlamasının altındadır.

3. $a = 1.01$ için $s = 0.141774$ ve $r = 0.868226$'dır. Hata $\frac{2}{s} \frac{r^N}{1 - r^N}$'dir: $N = 128$ için $1.97 \cdot 10^{-7}$, $N = 256$ için $2.75 \cdot 10^{-15}$'tir. Demek ki $N = 256$'dır. $-r$ ve $-1/r$ sıfırları şimdi çembere yakındır, dolayısıyla katsayılar yavaş azalır ve $1/s \approx 7.05$ çarpanı büyüktür.
:::

::: solution exr:gelf-lean
```lean
import Mathlib.Analysis.Normed.Algebra.GelfandFormula
import Mathlib.Analysis.Complex.Basic

open Filter Topology ENNReal

example {A : Type*} [NormedRing A] [NormedAlgebra ℂ A] [CompleteSpace A] (a : A) :
    Tendsto (fun n : ℕ => (‖a ^ n‖₊ : ℝ≥0∞) ^ (1 / n : ℝ)) atTop
      (𝓝 (spectralRadius ℂ a)) :=
  spectrum.pow_nnNorm_pow_one_div_tendsto_nhds_spectralRadius a

example {A : Type*} [NormedRing A] [NormedAlgebra ℂ A] [CompleteSpace A] [NormOneClass A]
    (a : A) (n : ℕ) :
    spectralRadius ℂ a ≤ (‖a ^ (n + 1)‖₊ : ℝ≥0∞) ^ (1 / (n + 1) : ℝ) := by
  simpa using spectrum.spectralRadius_le_pow_nnNorm_pow_one_div ℂ a n
```

Mathlib spektral yarıçapı `ℝ≥0∞` içinde alır, bu yüzden normlar bu türe zorlanır. İkinci önerme $r(a) \le \lVert a^{n+1} \rVert^{1/(n+1)}$ eşitsizliğidir; bu, $z \in \sigma(a)$ için $z^{n+1} \in \sigma(a^{n+1})$ olmasından çıkar ve `NormOneClass A`, @def:gelf-banach-algebra tanımındaki $\lVert 1 \rVert = 1$ koşuludur.
:::
