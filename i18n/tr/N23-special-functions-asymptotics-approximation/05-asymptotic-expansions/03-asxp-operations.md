---
title: İşlemler
source: content/N23-special-functions-asymptotics-approximation/05-asymptotic-expansions/03-asxp-operations.md
source_hash: "5206adb3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Cebir

Yakınsak kuvvet serileriyle yapılan hesaplardan hangileri açılımlar için de doğrudur? Cebirsel olanlar doğrudur. Bunları $z \to \infty$ iken $\frac1z$'nin kuvvetleri için ifade ediyoruz. $\frac1z$ yerine $z$ ile $z \to 0$ iken de geçerlidirler ve $D$ bir sektöre eşitse bu sektörde düzgün olarak geçerlidirler.

::: proposition prop:asxp-algebra (Toplamlar, çarpımlar ve oranlar) {lean="none: Mathlib has no asymptotic expansions"}
$D$ içinde $z \to \infty$ iken $f \sim \sum_{n \ge 0} a_n z^{-n}$ ve $g \sim \sum_{n \ge 0} b_n z^{-n}$ olsun.

1. $\alpha, \beta \in \mathbb{C}$ için $\alpha f + \beta g \sim \sum_{n \ge 0} (\alpha a_n + \beta b_n) z^{-n}$'dir.
2. $c_n = \sum_{k=0}^{n} a_k b_{n-k}$ ile $f g \sim \sum_{n \ge 0} c_n z^{-n}$'dir.
3. $b_0 \ne 0$ ise $D$ içinde $g$'nin $\infty$ yakınında sıfırı yoktur ve $\frac fg \sim \sum_{n \ge 0} d_n z^{-n}$'dir. Burada
$$ d_0 = \frac{a_0}{b_0} , \qquad d_n = \frac{1}{b_0} \Big( a_n - \sum_{k=1}^{n} b_k d_{n-k} \Big) \quad (n \ge 1) . $$ {#eq:asxp-quotient}
:::

::: proof
$N \ge 0$ sabit olsun. $f_N$ ve $g_N$, $n < N$ olan terimlerin toplamları olsun. Bütün mertebe sembolleri $D$ içinde $z \to \infty$ içindir.

*Madde 1.* Hata $\alpha (f - f_N) + \beta (g - g_N) = O(z^{-N})$'dir.

*Madde 2.* $f g - f_N g_N = f (g - g_N) + g_N (f - f_N)$'dir. $N \ge 1$ için $f$ ve $g_N$, $\infty$ yakınında sınırlıdır, dolayısıyla sağ taraf $O(z^{-N})$'dir. $\frac1z$'nin polinomu olan $f_N g_N$'nin $n < N$ için katsayıları $c_n$'lerdir ve öteki terimleri $O(z^{-N})$'dir. $N = 0$ için iddia, $f g$'nin $\infty$ yakınında sınırlı olduğudur ve bu doğrudur.

*Madde 3.* $g \to b_0 \ne 0$ olduğundan, $|z| > r$ olan bütün $z \in D$ için $|g(z)| \ge \frac12 |b_0|$ olacak şekilde bir $r$ vardır. $d_n$'yi @eq:asxp-quotient ile tanımlayın ve $q_N = \sum_{n<N} d_n z^{-n}$ olsun. $d_n$ sayıları bütün $n$'ler için $\sum_{k=0}^{n} b_k d_{n-k} = a_n$ denklemini sağlar. Demek ki $\frac1z$'nin polinomu olan $g_N q_N$'nin $n < N$ için katsayıları $a_n$'lerdir ve $g_N q_N = f_N + O(z^{-N})$'dir. $q_N$, $\infty$ yakınında sınırlı olduğundan
$$ f - g q_N = (f - f_N) + (f_N - g_N q_N) - (g - g_N) q_N = O(z^{-N}) . $$
$g$'ye böleriz; $\frac1g$, $\infty$ yakınında sınırlıdır. Demek ki $\frac fg - q_N = O(z^{-N})$'dir.
:::

::: example ex:asxp-quotient (1/S oranı)
$x \to 0+$ iken $S(x) \sim 1 - x + 2x^2 - 6x^3 + 24x^4 - 120 x^5 + \cdots$ için, $a_0 = 1$ ve $n \ge 1$ için $a_n = 0$ ile @eq:asxp-quotient kuralı $d_0 = 1$ ve $d_n = -\sum_{k=1}^{n} (-1)^k k! \, d_{n-k}$ verir. Demek ki
$$ d_1 = 1 , \quad d_2 = d_1 - 2 d_0 = -1 , \quad d_3 = d_2 - 2 d_1 + 6 d_0 = 3 , \quad d_4 = d_3 - 2 d_2 + 6 d_1 - 24 d_0 = -13 , $$
Aynı yolla $d_5 = 71$ bulunur:
$$ \frac{1}{S(x)} \sim 1 + x - x^2 + 3x^3 - 13 x^4 + 71 x^5 - \cdots , \qquad x \to 0+ . $$
$x = 0.05$ noktasında fonksiyonun değeri $1/S(x) = 1.0478106$'dır. İlk dört terim $1.047875$ verir; hata $6.4 \cdot 10^{-5}$'tir ve sonraki terim $-8.1 \cdot 10^{-5}$'tir.
:::

$b_0 = 0$ olan bir oran, en az bir $b_m \ne 0$ ise sorun değildir: önce $z^{-m}$ çarpanını dışarı alın. Ama bütün $b_n$'ler 0 ise, $g$'nin açılımı bize $g$'nin sıfırları olup olmadığını bile söylemez.

## İntegral alma

::: proposition prop:asxp-integration (Terim terim integral alma) {lean="none: Mathlib has no asymptotic expansions"}
$f \colon [x_0, \infty) \to \mathbb{C}$ sürekli olsun, $x_0 > 0$ olsun ve $x \to \infty$ iken $f(x) \sim \sum_{n \ge 2} a_n x^{-n}$ olsun. O zaman $x \ge x_0$ için $\int_x^\infty f(t) \, dt$ mutlak yakınsar ve
$$ \int_x^\infty f(t) \, dt \sim \sum_{n=2}^{\infty} \frac{a_n}{n - 1} \, x^{1-n} , \qquad x \to \infty . $$ {#eq:asxp-integration}
:::

::: proof
İlk hata için koşul $f(t) = O(t^{-2})$ olduğunu söyler, dolayısıyla integral mutlak yakınsar. $N \ge 2$ olsun. Öyle $C$ ve $X \ge x_0$ sabitleri vardır ki $t \ge X$ için $\big| f(t) - \sum_{n=2}^{N-1} a_n t^{-n} \big| \le C t^{-N}$'dir. $x \ge X$ için $(x, \infty)$ üzerinde integral alırız. $n \ge 2$ için $\int_x^\infty t^{-n} \, dt = \frac{x^{1-n}}{n - 1}$ olduğundan şunu elde ederiz:
$$ \Big| \int_x^\infty f(t) \, dt - \sum_{n=2}^{N-1} \frac{a_n}{n - 1} \, x^{1-n} \Big| \le C \int_x^\infty t^{-N} \, dt = \frac{C}{N - 1} \, x^{1-N} . $$
Bu, @eq:asxp-integration açılımıdır.
:::

$n = 0$ ve $n = 1$ terimleri ayrıca ele alınmalıdır. $f \sim \sum_{n \ge 0} a_n x^{-n}$ ve $h(t) = f(t) - a_0 - \frac{a_1}{t}$ olsun. O zaman $\int_{x_0}^x f(t) \, dt = a_0 (x - x_0) + a_1 \ln \frac{x}{x_0} + \int_{x_0}^\infty h \, dt - \int_x^\infty h \, dt$'dir. Demek ki integralin, bir logaritma ve bir sabit içeren bir açılımı vardır. Sabit, $f$'nin bütün değerlerine bağlıdır ve $a_n$ katsayıları onu belirlemez.

## Türev alma

Bir fonksiyon küçük olduğu hâlde türevi büyük olabilir. Gerçek $x$ için $f(x) = e^{-x} \sin(e^x)$ olsun. O zaman $|f(x)| \le e^{-x}$'tir, dolayısıyla $x \to \infty$ iken $f \sim 0 + \frac0x + \frac{0}{x^2} + \cdots$ olur. Ama
$$ f'(x) = \cos(e^x) - e^{-x} \sin(e^x) $$
Bu türevin limiti yoktur, dolayısıyla $\frac1x$'in kuvvetlerine göre bir açılımı da yoktur. Gerçek fonksiyonlarda, daha çok bilgi olmadan bir açılımın türevini alamayız.

Holomorf fonksiyonlarda alabiliriz. $z$'deki türev, $z$ çevresindeki bir çember üzerinde bir integraldir, dolayısıyla fonksiyon için bir sınır türev için de bir sınır verir. Çember sektörün içinde kalmalıdır ve sektör bu yüzden küçülür. @fig:asxp-sectors bu çemberi gösteriyor.

::: figure fig:asxp-sectors {fig=n23-asxp-sectors width=0.38}
$|z| = R$ çemberinin dışında $\alpha < \arg z < \beta$ sektörü (açık renkli), burada $\alpha = -40^\circ$ ve $\beta = 65^\circ$'dir, ve daha küçük bir $\alpha' \le \arg z \le \beta'$ kapalı sektörü (koyu renkli), burada $\alpha' = -15^\circ$ ve $\beta' = 40^\circ$'dir. Küçük sektörün sınırındaki bir $z$ noktasının çevresindeki çemberin yarıçapı, $\varepsilon = \frac12 \sin 25^\circ = 0.21$ ile $\varepsilon |z|$'dir ve çember büyük sektörün içinde kalır.
:::

::: theorem thm:asxp-differentiation (Bir sektörde türev alma) {lean="none: Mathlib has no asymptotic expansions"}
$\alpha < \beta \le \alpha + 2\pi$ ve $R \ge 0$ olsun ve $f$, $|z| > R$, $\alpha < \arg z < \beta$ için holomorf olsun. $z \to \infty$ iken bu sektörde düzgün olarak $f(z) \sim \sum_{n \ge 0} a_n z^{-n}$ olduğunu varsayalım. O zaman
$$ f'(z) \sim - \sum_{n=1}^{\infty} n \, a_n z^{-n-1} , \qquad z \to \infty , $$ {#eq:asxp-differentiation}
Bu, $\alpha < \alpha' \le \beta' < \beta$ olan daha küçük her $\alpha' \le \arg z \le \beta'$ kapalı sektöründe düzgün olarak geçerlidir.
:::

::: proof
$\gamma = \min(\alpha' - \alpha, \, \beta - \beta', \, \frac\pi2)$ ve $\varepsilon = \frac12 \sin \gamma$ olsun, dolayısıyla $0 < \varepsilon \le \frac12$'dir. $z$, küçük sektörde $|z| > 2R$ olan bir nokta olsun. $|\zeta - z| \le \varepsilon |z|$ olan her $\zeta$ için $|\zeta| \ge \frac12 |z| > R$'dir. $\zeta$ ile $z$'nin yönleri arasındaki fark en çok $\arcsin \varepsilon$'dur. $\varepsilon < \sin \gamma$ ve $\gamma \le \frac\pi2$ olduğundan $\arcsin \varepsilon < \gamma$'dır. Demek ki $|\zeta - z| \le \varepsilon |z|$ kapalı diski büyük sektörün içindedir.

$N \ge 0$ ve $r_N(z) = f(z) - \sum_{n<N} a_n z^{-n}$ olsun. Bu fonksiyon büyük sektörde holomorftur. Öyle $C$ ve $R_1 \ge R$ sabitleri vardır ki bu sektörde $|\zeta| > R_1$ olan bütün $\zeta$'lar için $|r_N(\zeta)| \le C |\zeta|^{-N}$'dir. $|z| > 2R_1$ için disk üzerinde $|r_N(\zeta)| \le 2^N C |z|^{-N}$'dir. Disk üzerinde Cauchy kestirimi (@thm:cif-estimates) şunu verir:
$$ |r_N'(z)| \le \frac{2^N C |z|^{-N}}{\varepsilon |z|} = \frac{2^N C}{\varepsilon} \, |z|^{-N-1} . $$
$r_N'(z) = f'(z) + \sum_{n=1}^{N-1} n \, a_n z^{-n-1}$ olduğundan bu, @eq:asxp-differentiation açılımının $z^{-N-1}$ kuvvetinden önceki hatası için istenen koşuldur. Sabit, küçük sektörün tamamında aynıdır.
:::

Aynı ispat $z \to 0$ iken de işler. $f$, $0 < |z| < r$ ve $\alpha < \arg z < \beta$ için holomorfsa ve bu sektörde düzgün olarak $f(z) \sim \sum a_n z^n$ ise, daha küçük her kapalı sektörde düzgün olarak $f'(z) \sim \sum_{n \ge 1} n a_n z^{n-1}$'dir. Özel olarak, gerçek eksen üzerindeki bir açılım bu ekseni içeren bir sektörde de geçerliyse onun türevini alabiliriz.

## Bütün yönler

Seri ıraksaksa bir sektör sonsuzun tam bir komşuluğu olamaz.

::: proposition prop:asxp-convergent (Bütün yönler) {lean="none: Mathlib has no asymptotic expansions"}
$R \ge 0$ olmak üzere $f$, $|z| > R$ için holomorf olsun ve $z \to \infty$ iken bütün yönlerde düzgün olarak $f(z) \sim \sum_{n \ge 0} a_n z^{-n}$ olsun. O zaman seri, $|z| > R$ olan her $z$ için $f(z)$'ye yakınsar.
:::

::: proof
$h(w) = f(1/w)$ fonksiyonu $0 < |w| < \frac1R$ için, $R = 0$ ise bütün $w \ne 0$ için holomorftur. $N = 0$ için koşul $h$'nin 0 yakınında sınırlı olduğunu söyler. Demek ki 0 kaldırılabilir bir tekil noktadır (@thm:laur-riemann-removable). $h(0)$'ı doğru tanımladıktan sonra $h$, $|w| < \frac1R$ için $\sum c_n w^n$ Taylor serisinin toplamıdır. Yakınsak bir kuvvet serisi $w \to 0$ iken bir açılımdır, dolayısıyla $f(z) \sim \sum c_n z^{-n}$'dir. @prop:asxp-unique gereğince bütün $n$'ler için $a_n = c_n$'dir.
:::

Yararlı olan, karşıt ters biçimdir. Seri bütün $z$'ler için ıraksarsa, bütün büyük $|z|$ için holomorf olan hiçbir fonksiyonun bütün yönlerdeki açılımı bu seri olamaz. Demek ki ıraksak bir açılımı olan bir fonksiyonun ya bir kesimi vardır ya da açılım bir yönde geçerliliğini yitirir. @sec:asxp-stokes bunu $S$ fonksiyonu için gösterir.

::: check chk:asxp-operations
1. $x \to 0+$ iken $S(x)^2$'nin açılımının ilk üç terimini bulun.
2. $f(x) = \frac{1}{x^2 + 1}$ olsun. $\int_x^\infty f(t) \, dt = \frac\pi2 - \arctan x$'i açmak için @prop:asxp-integration önermesini kullanın.
3. $|\arg z| \le \frac\pi2 - \delta$ içinde $z \to \infty$ iken $e^{-z}$ fonksiyonunun, bütün katsayıları 0 olan bir açılımı vardır. Bu, @prop:asxp-convergent ile neden çelişmez?
:::
