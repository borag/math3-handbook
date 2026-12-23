---
title: "Çözümler"
source: content/C6-signal-processing/01-lti-systems/solutions.md
source_hash: "76661c4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ltis-opening
1. Burada $x[n] = (-1)^n = e^{i\pi n}$'dir, dolayısıyla $\omega = \pi$ olur. Çıktılar sırayla $-\frac13 (-1)^n$, $0$ ve özyineleme için $\frac{1}{19} (-1)^n$'dir.
2. $\frac13 (1 + 2 \cos \omega)$ çarpanı $\cos \omega = -\frac12$ için $0$'dır, dolayısıyla $\omega = \frac{2\pi}{3}$'tür. Bir periyotta $3$ örnek vardır. Bu tonun tam bir periyodunun ortalaması $0$'dır.
3. $n (a x[n] + b z[n]) = a\, n x[n] + b\, n z[n]$ olduğundan doğrusaldır. Zamanla değişmeyen bir sistem değildir. $Sx$ girdisi için $n\, x[n-1]$ verir, geciktirilmiş çıktı ise $(n-1)\, x[n-1]$'dir.
:::

::: answer chk:ltis-impulse
1. $h = \delta - S\delta$, yani $h[0] = 1$ ve $h[1] = -1$'dir. Üç adımlık gecikme için $h = S^3 \delta$'dır; $0$'dan farklı tek örneği $h[3] = 1$'dir.
2. Çıktı, $0, 1, 2, 3$ zamanlarında $2h + 5 S^2 h = (2, 2, 0, 0) + (0, 0, 5, 5) = (2, 2, 5, 5)$'tir.
3. $x[1], x[2], \dots$ dizisi $3$'e yakınsar ve bir Banach limiti yakınsak bir dizinin limitine eşittir. Demek ki $Tx$ sabit $3$ sinyalidir. $h = 0$ ile toplam $0$ verir.
:::

::: answer chk:ltis-convolution
1. Polinomlar $(1 + 2t^2)(1 + t + t^2) = 1 + t + 3t^2 + 2t^3 + 2t^4$ verir, dolayısıyla çıktı $(1, 1, 3, 2, 2)$'dir. Ters çevrilmiş yanıtla toplamlar $1$, $0 + 1$, $2 + 0 + 1$, $2 + 0$ ve $2$'dir.
2. Yalnızca özyineleme nedenseldir. Öteki ikisi $x[n+1]$'i kullanır. Bu ikisi, üçer katsayıyla, FIR'dir. Özyinelemenin yanıtı $0.1 \cdot 0.9^n$'dir; bu, $n \ge 0$ için hiçbir zaman $0$ olmaz, dolayısıyla özyineleme IIR'dir.
:::

::: answer chk:ltis-stability
1. Hayır, çünkü $\sum \frac{1}{n+1}$ ıraksar. Girdi olarak birim basamak için $n \ge 0$'daki çıktı $1 + \frac12 + \dots + \frac{1}{n+1}$'dir ve bu sınırsız büyür.
2. $\lVert h \rVert_1 = 1 + 1 = 2$. $(-1)^n$ girdisi $(-1)^n - (-1)^{n-1} = 2 (-1)^n$ verir ve bu norma ulaşır.
:::

::: answer chk:ltis-frequency
1. $\hat h(\omega) = 1 - e^{-i\omega}$; $\hat h(0) = 0$ ve $\hat h(\pi) = 2$'dir.
2. Büyüklük $2$, açı $-\frac{\pi}{2}$'dir, dolayısıyla @prop:ltis-eigenvectors[(c)] gereğince çıktı $2 \cos\big( \frac{\pi n}{2} - \frac{\pi}{2} \big) = 2 \sin \frac{\pi n}{2}$'dir.
3. $\ell^2$ üzerinde bu, $\frac13 \lvert 1 + 2 \cos \omega \rvert$'nın maksimumudur; bu da $\omega = 0$'da $1$'dir. $\ell^\infty$ üzerinde $\lVert h \rVert_1 = 1$'dir. $h \ge 0$ için iki norm da $\hat h(0)$'dır.
:::

::: answer chk:ltis-delay
1. $20 \log_{10} 0.5 = -6.02$ dB. $-40$ dB'nin kazancı $10^{-2} = 0.01$'dir.
2. $\hat h(\omega) = e^{-3i\omega}$'nın fazı $-3\omega$'dır. İki gecikme de $3$ örnektir.
:::

::: answer chk:ltis-matched
1. $r[0] = 3$, $r[1] = 1 \cdot 1 + (-1) \cdot 1 = 0$ ve $r[2] = (-1) \cdot 1 = -1$. Simetri gereğince $r[-1] = 0$ ve $r[-2] = -1$'dir. Bu, uzunluğu 3 olan Barker kodudur.
2. @eq:ltis-noise-gain gereğince $4 \cdot (1 + 1 + 1 + 1) = 16$'dır.
3. $h[n] = \overline{s[2-n]}$, $h = (-i, 2, 1)$ verir. $2$ zamanındaki çıktı $s[0] h[2] + s[1] h[1] + s[2] h[0] = 1 + 4 + i(-i) = 6$, yani $s$'nin enerjisidir.
:::

::: answer chk:ltis-continuous
1. Sabit, $\xi = 0$ olan tondur ve $\hat h(0) = 1$'dir. Demek ki gerilim $5$ volttur. Hiç akım akmaz.
2. $RC = 10^{-3}$ s'dir, dolayısıyla frekans yine $\frac{1}{2\pi RC} = 159.155$ hertzdir. Yalnızca $RC$ çarpımı önemlidir.
:::

## Alıştırmalar

::: solution exr:ltis-convolve
Kopyalar $0$ zamanından başlayan $1 \cdot (1, -1)$, $1$ zamanından başlayan $2 \cdot (1, -1)$ ve $2$ zamanından başlayan $3 \cdot (1, -1)$'dir. Toplamları $(1, -1 + 2, -2 + 3, -3) = (1, 1, 1, -3)$'tür. Ters çevrilmiş yanıtla toplamlar $1 \cdot 1$, sonra $2 \cdot 1 - 1$, sonra $3 \cdot 1 - 2$ ve sonra $-3$'tür. Filtre komşuların farkını alır, dolayısıyla çıktının toplamı teleskopik olarak sadeleşir. Polinomların diliyle, örneklerin toplamı $t = 1$'deki değerdir ve $H(1) = 1 - 1 = 0$'dır.
:::

::: solution exr:ltis-six-systems
1. Doğrusaldır ve zamanla değişmez; $h = S^2\delta - 3\delta$'dır.
2. Doğrusaldır, zamanla değişmeyen bir sistem değildir. $Sx$ girdisi için çıktı $x[-n-1]$, geciktirilmiş çıktı ise $x[-(n-1)] = x[-n+1]$'dir.
3. $0$ girdisi $1$ çıktısını verdiğinden doğrusal değildir. Zamanla değişmez.
4. $x$ ve $-x$ girdileri aynı çıktıyı verdiğinden doğrusal değildir. Zamanla değişmez.
5. Doğrusaldır, zamanla değişmeyen bir sistem değildir. $0$ zamanındaki darbe $1$ büyüklüğüyle çıkar, $2$ zamanındaki darbe ise $0$ verir.
6. Doğrusaldır ve zamanla değişmez. $j = k - 1$ ile $\sum_{k \le n} x[k-1] = \sum_{j \le n-1} x[j]$ olur. Darbe yanıtı birim basamaktır.
:::

::: solution exr:ltis-average-response
$\hat h(\omega) = \frac13 (1 + e^{-i\omega} + e^{-2i\omega}) = \frac13 e^{-i\omega} (1 + 2 \cos \omega)$. Sıfırlar $\omega = \pm \frac{2\pi}{3}$'tür. Ortalama tam bir periyodu kapsadığından filtre, periyodu $3$ ve ortalaması $0$ olan her sinyali giderir.

On iki değerin ortalaması için $\hat h(\omega) = \frac{1}{12} \sum_{k=0}^{11} e^{-ik\omega}$'dır. Geometrik toplam gereğince bu, ancak ve ancak $e^{-12i\omega} = 1$ ve $e^{-i\omega} \ne 1$ ise, yani $j = 1, \dots, 11$ için $\omega = \frac{2\pi j}{12}$'de $0$'dır. Bu tonlar birlikte, periyodu on iki ay ve ortalaması $0$ olan bütün desenleri verir. Demek ki ortalama, mevsimlerle gelen değişimi giderir ve yavaş eğilimi bırakır.
:::

::: solution exr:ltis-chain
$\frac{1}{16}(1 + 4t + 6t^2 + 4t^3 + t^4) = \big( \frac{1+t}{2} \big)^4$. Demek ki filtre, dört kez uygulanan iki komşu ortalamasıdır. İkili ortalama için $\frac12(1 + e^{-i\omega}) = e^{-i\omega/2} \cos \frac{\omega}{2}$'dir. Zincirin kazancı $\cos^4 \frac{\omega}{2}$'dir. $\omega = \frac{\pi}{2}$'de bu $\big( \frac{1}{\sqrt2} \big)^4 = \frac14$ ve $20 \log_{10} \frac14 = -12.04$ dB'dir.
:::

::: solution exr:ltis-eigenvectors
(b) $Sx = \lambda x$ denklemi bütün $n$'ler için $x[n-1] = \lambda\, x[n]$ olduğunu söyler. $\lambda = 0$ ise $x = 0$ olur; bunu dışlamıştık. Demek ki $x[n] = \lambda^{-1} x[n-1]$'dir ve iki yönde tümevarımla bütün $n \in \mathbb{Z}$'ler için $x[n] = \lambda^{-n} x[0]$ olur. $x \ne 0$ olduğundan $x[0] \ne 0$'dır. $\lvert \lambda \rvert < 1$ ise $n \to \infty$ iken $\lvert x[n] \rvert \to \infty$ olur. $\lvert \lambda \rvert > 1$ ise $n \to -\infty$ iken $\lvert x[n] \rvert \to \infty$ olur. Demek ki sınırlı bir $x$ için $\lvert \lambda \rvert = 1$'dir. $\lambda = e^{-i\omega}$ yazın. O zaman $x = x[0]\, e_\omega$ olur. Tersine $S e_\omega = e^{-i\omega} e_\omega$'dır.

(c) $h$ gerçekse $\overline{\hat h(\omega)} = \sum_n h[n]\, e^{in\omega} = \hat h(-\omega)$ olur. Gerçek bir $h$ ile evrişim, girdinin gerçek kısmını çıktının gerçek kısmına götürür. $e_\omega$ girdisinin gerçek kısmı $\cos \omega n$'dir. (a) gereğince çıktısı $\hat h(\omega)\, e^{i\omega n} = \lvert \hat h(\omega) \rvert\, e^{i(\omega n + \theta)}$'dır ve bunun gerçek kısmı $\lvert \hat h(\omega) \rvert \cos(\omega n + \theta)$'dır.
:::

::: solution exr:ltis-step-response
Yanıt $n \ge 0$ için $h[n] = (1-a)\, a^n$'dir. $u$ girdisi için çıktı $n \ge 0$ iken $y[n] = \sum_{k=0}^n h[k] = 1 - a^{n+1}$, daha önce $0$'dır. $a = 0.9$ için $0.9^{n+1} \le 0.05$, yani $n + 1 \ge \frac{\log 0.05}{\log 0.9} = 28.4$ gerekir. Demek ki $y$, $0.95$'e ilk kez $n = 28$'de, basamağın 29. örneğiyle ulaşır.

Kararlı ve nedensel bir filtre için $y[n] = \sum_{k=0}^n h[k]$, seri yakınsadığından, $\sum_k h[k] = \hat h(0)$'a yakınsar.
:::

::: solution exr:ltis-autocorrelation
(a) $r_x[0] = \sum_n x[n]\, \overline{x[n]} = \lVert x \rVert_2^2$. $m = n - k$ ile $r_x[-k] = \sum_n x[n-k]\, \overline{x[n]} = \sum_m x[m]\, \overline{x[m+k]} = \overline{r_x[k]}$ olur.

(b) $\langle S^k x, x \rangle = \sum_n \overline{x[n-k]}\, x[n] = r_x[k]$. $x \mapsto \hat x$ dönüşümü iç çarpımları korur ($n$ yerine $-n$ indisiyle @prop:ltwo-polarized) ve $S^k x$'in dönüşümü $e^{-ik\omega} \hat x$'tir. Demek ki şu geçerlidir:
$$ r_x[k] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{e^{-ik\omega}\, \hat x(\omega)}\; \hat x(\omega)\, d\omega = \frac{1}{2\pi} \int_{-\pi}^{\pi} \lvert \hat x(\omega) \rvert^2\, e^{ik\omega}\, d\omega . $$
$x \in \ell^1$ ise $\tilde x \in \ell^1$'dir ve @prop:ltis-convolution-rules gereğince $r_x = x * \tilde x \in \ell^1$ olur. @eq:ltis-product-rule gereğince dönüşümü $\hat x \cdot \overline{\hat x} = \lvert \hat x \rvert^2$'dir.

(c) Cauchy-Schwarz eşitsizliği gereğince $\lvert r_x[k] \rvert \le \lVert S^k x \rVert_2 \lVert x \rVert_2 = \lVert x \rVert_2^2$ olur. $x \ne 0$ olsun ve bir $k \ne 0$ için eşitlik bulunduğunu varsayın. O zaman $S^k x = c\, x$'tir ve iki tarafın normu aynı olduğundan $\lvert c \rvert = 1$ olur. Demek ki bütün $n$'ler için $\lvert x[n-k] \rvert = \lvert x[n] \rvert$'dir ve $\lvert x \rvert$'in periyodu $\lvert k \rvert$'dir. $0$ olmayan periyodik bir sinyalin enerjisi sonsuzdur; bu, $x \in \ell^2$ ile çelişir.
:::

::: solution exr:ltis-remove-constant
(a) Koşullar $h[0] + h[1] = 0$ ve $h[0] - h[1] = 1$'dir. Demek ki $h = (\frac12, -\frac12)$'dir. Yanıt $\frac12(1 - e^{-i\omega}) = i\, e^{-i\omega/2} \sin \frac{\omega}{2}$, kazanç $\lvert \sin \frac{\omega}{2} \rvert$'dir.

(b) @eq:ltis-rational gereğince yanıt $\hat h(\omega) = \frac{1+a}{2} \cdot \frac{1 - e^{-i\omega}}{1 - a\, e^{-i\omega}}$'dır. $\omega = 0$'da $0$'dır. $\omega = \pi$'de $\frac{1+a}{2} \cdot \frac{2}{1+a} = 1$'dir. Kazanç şunu sağlar:
$$ \lvert \hat h(\omega) \rvert^2 = \frac{(1+a)^2}{4} \cdot \frac{2 - 2 \cos \omega}{1 - 2a \cos \omega + a^2} . $$
$a = 0.9$ ve $\omega = 0.5$ için kazanç $0.979$'dur. (a)'daki filtrenin orada kazancı $\sin 0.25 = 0.247$'dir, dolayısıyla yavaş tonların çoğunu da giderir. Özyineleme sabiti giderir ve öteki tonların neredeyse hepsini bırakır. Bunun bedeli yavaş bir başlangıçtır: bir zamanda başlayan bir sabit $0.9^n$ gibi söner.
:::

::: solution exr:ltis-delay-at-zero
Yanıt $n \ge 0$ için $h[n] = a^n$'dir ve $\sum_n n\, a^n e^{-in\omega} = \frac{a e^{-i\omega}}{(1 - a e^{-i\omega})^2}$'dir. $\hat h$ ile bölün; $\tau(\omega) = \operatorname{Re} \frac{a e^{-i\omega}}{1 - a e^{-i\omega}}$ elde edilir. $\omega = 0$'da bu $\frac{a}{1-a}$'dır. $\omega = \pi$'de $\frac{-a}{1+a}$'dır; bu, $a > 0$ için negatiftir. $a < 0$ için iki uç yer değiştirir: filtre hızlı tonları geçirir ve onları geciktirir.
:::

::: solution exr:ltis-noise-gain
(a) @eq:ltis-noise-gain gereğince varyans $\sigma^2 \sum_n \lvert h[n] \rvert^2$'dir. $L$ filtre katsayısı üzerinde $1$ sabitiyle Cauchy-Schwarz eşitsizliği gereğince $1 = \lvert \sum_n h[n] \rvert^2 \le L \sum_n \lvert h[n] \rvert^2$ olur. Demek ki varyans en az $\sigma^2/L$'dir. Eşitlik yalnızca $L$ filtre katsayısının hepsi eşit olduğunda sağlanır; o zaman her biri $\frac1L$'dir.

(b) $\sum_{n \ge 0} (1-a)^2 a^{2n} = \frac{(1-a)^2}{1-a^2} = \frac{1-a}{1+a}$. $L = \frac{1+a}{1-a}$ bir tam sayı olduğunda bu, o $L$ için $\frac1L$'dir. @eq:ltis-linear-phase gereğince $L$ örneğin nedensel ortalamasının gecikmesi $\frac{L-1}{2} = \frac{a}{1-a}$'dır; bu, özyinelemenin $\omega = 0$'daki gecikmesiyle aynıdır (@exr:ltis-delay-at-zero). $a = 0.9$ için bu, $L = 19$ ve $9$ gecikmesini verir. Demek ki saklanan tek bir değer kullanan özyineleme, son 19 örneğin ortalaması kadar beyaz gürültü giderir ve yavaş sinyaller için gecikmesi de aynıdır.
:::

::: solution exr:ltis-banach-limit
$L$'yi, gerçek $u, v$ için $L(u + iv) = L(u) + iL(v)$ ile karmaşık dizilere genişletin. O zaman $L$, $\mathbb{C}$ üzerinde doğrusaldır ve birinci terimi yine yok sayar. Demek ki $T$ doğrusaldır.

*Sınırlı.* $x \in \ell^\infty$ olsun ve $L(x[1], x[2], \dots)$ yerine $L(x)$ yazın. $e^{i\alpha} L(x) = \lvert L(x) \rvert$ olan bir $\alpha$ seçin. O zaman $\lvert L(x) \rvert = L(e^{i\alpha} x)$ gerçektir, dolayısıyla $v[n] = \operatorname{Re}(e^{i\alpha} x[n])$ gerçek dizisi için $L(v)$'dir. $v[n] \le \lVert x \rVert_\infty$ ve $L$ negatif olmayan dizilerde negatif olmadığından $L(v) \le \lVert x \rVert_\infty L(1) = \lVert x \rVert_\infty$ olur. Demek ki $\lVert T \rVert \le 1$'dir. $L(1, 1, \dots) = 1$ olduğundan sabit $1$ sinyali için $T1 = 1$'dir. Demek ki $\lVert T \rVert = 1$'dir.

*Zamanla değişmez.* $T(Sx)$, $L(x[0], x[1], x[2], \dots)$ sabitidir. Birinci terimi atmak $L(x[1], x[2], \dots)$ verir. Demek ki $T(Sx) = Tx$'tir. $Tx$ sinyali sabittir, dolayısıyla $S(Tx) = Tx$ de geçerlidir.

*Darbe yanıtı.* $\delta[1] = \delta[2] = \dots = 0$'dır, dolayısıyla $T\delta$, $L(0, 0, \dots) = 0$ sabitidir.
:::

::: solution exr:ltis-hilbert
$(0, \pi)$ üzerinde $m(\omega) = -i$ ve $(-\pi, 0)$ üzerinde $m(\omega) = i$ olsun. @eq:ltis-inversion gereğince dönüşümü $m$ olan sinyal şudur:
$$ \frac{1}{2\pi} \Big( i \int_{-\pi}^0 e^{in\omega}\, d\omega - i \int_0^\pi e^{in\omega}\, d\omega \Big) = \frac{1}{2\pi} \int_0^\pi (-i) \big( e^{in\omega} - e^{-in\omega} \big)\, d\omega = \frac1\pi \int_0^\pi \sin n\omega\, d\omega . $$
$n \ne 0$ için bu $\frac{1 - \cos \pi n}{\pi n} = \frac{1 - (-1)^n}{\pi n}$, $n = 0$ için $0$'dır. Demek ki tek sayı olan $n$'ler için $\frac{2}{\pi n}$, çift sayı olan $n$'ler için $0$'dır; bu da $h$'dir. Buradan $h \in \ell^2$ ve $\hat h = m$ çıkar.

@thm:ltis-multiplier gereğince $T_m$, $\ell^2$ üzerinde normu $\lVert m \rVert_\infty = 1$ olan sınırlı bir DZD sistemidir. Darbe yanıtı $h$'dir ve $p = 2$ ile @thm:ltis-convolution gereğince $x \mapsto x * h$'dir. Hemen her yerde $\lvert m \rvert = 1$ olduğundan $\lVert T_m x \rVert_2 = \lVert m \hat x \rVert_2 = \lVert x \rVert_2$ olur. Hemen her yerde $m^2 = -1$ olduğundan $T_m T_m x = -x$ olur.

$\sum_n \lvert h[n] \rvert = \frac4\pi \big( 1 + \frac13 + \frac15 + \dots \big)$ toplamı ıraksar. @thm:ltis-stability gereğince filtre kararlı değildir.
:::

::: solution exr:ltis-unbounded
$h, x \in \ell^2$ için Cauchy-Schwarz eşitsizliği $\sum_k \lvert x[k]\, h[n-k] \rvert \le \lVert x \rVert_2 \lVert h \rVert_2$ verir. Demek ki $x * h$ vardır ve sınırlıdır.

$n \ge 1$ için $h[n] = \frac1n$, öteki durumda $h[n] = 0$ alın. $N \ge 2$ için, $1 \le k \le 2N$ iken $x[k] = 1$ ve öteki durumda $x[k] = 0$ olsun; o zaman $\lVert x \rVert_2^2 = 2N$'dir. $N < n \le 2N$ için çıktı $\sum_{j=1}^{n-1} \frac1j \ge \sum_{j=1}^{N} \frac1j \ge \log N$'dir. Demek ki $\lVert x * h \rVert_2^2 \ge N (\log N)^2$ ve $\lVert x * h \rVert_2 / \lVert x \rVert_2 \ge \frac{1}{\sqrt2} \log N$ olur. Hiçbir sabit bunu bütün $N$'ler için sınırlamaz.

Genel olarak, $x \mapsto x * h$'nin $\ell^2$'yi $\ell^2$'ye sınırlı biçimde götürdüğünü varsayın. Bu bir DZD sistemidir, dolayısıyla @thm:ltis-multiplier gereğince $\hat h$, $L^\infty$'dadır. Demek ki dönüşümü hiçbir sıfır ölçülü kümenin dışında sınırlı olmayan her $h \in \ell^2$ bir örnektir ve örneklerin hepsi bunlardır: $\hat h \in L^\infty$ için $T_{\hat h}$ sistemi sınırlıdır ve @thm:ltis-convolution gereğince evrişime eşittir. Örneğin $[-\pi, \pi]$ üzerinde $\hat h(\omega) = \lvert \omega \rvert^{-1/4}$ olan $h$, $\ell^2$'dedir, çünkü $\lvert \omega \rvert^{-1/2}$ integrallenebilirdir.
:::

::: solution exr:ltis-colored-noise
$g^* w = \sum_j \overline{g_j}\, w_j$ olduğundan $\mathbb{E}\, \lvert g^* w \rvert^2 = \sum_{j,k} \overline{g_j}\, K_{jk}\, g_k = g^* K g$ olur. Bu, $g \ne 0$ için pozitiftir. $K$ matrisi Hermitsel ve pozitif tanımlıdır, dolayısıyla tersi $K^{-1/2}$ olan, Hermitsel pozitif tanımlı bir $K^{1/2}$ karekökü vardır. $f = K^{1/2} g$ ve $z = K^{-1/2} s$ koyun. O zaman $g^* s = f^* z$ ve $g^* K g = f^* f$ olur. Cauchy-Schwarz eşitsizliği gereğince şu geçerlidir:
$$ \lvert g^* s \rvert^2 = \lvert f^* z \rvert^2 \le (f^* f)(z^* z) = (g^* K g)(s^* K^{-1} s) . $$
Eşitlik ancak ve ancak $f = c\,z$, yani $c \ne 0$ ile $g = c\, K^{-1} s$ ise sağlanır. $K = \sigma^2 I$ için bu, $g = c\, s$ uyumlu filtresidir. Korelasyonsuz elemanlar için $K$ köşegendir ve $g_j = c\, s_j / \sigma_j^2$'dir: gürültüsü çok olan bir örnek küçük bir ağırlık alır.

Hesap bir yöntem de gösterir. Kaydı $K^{-1/2}$ ile çarpın. Bu, gürültüyü beyaz yapar ve $s$'yi $z$'ye dönüştürür. Sonra $z$ için uyumlu filtreyi kullanın.
:::

::: solution exr:ltis-barker-search
Bir diziyi bir sayının bitleri olarak yazın. `examples/C6/lti/` içindeki `LowSides` fonksiyonu sayıyı kendisinin $k$ bit kaydırılmış hâliyle karşılaştırır; bu, farklı işaretlerin sayısından $r[k]$'yi verir. 13 işaret için 8192 diziden 4'ünü bulur: Kısım 1.7'deki kod, onun negatifi, her iki işaretinden biri değiştirilmiş kod ve bunun negatifi. Bütün işaretleri değiştirmek $r[k]$'yi korur, her iki işaretten birini değiştirmek ise $r[k]$'yi $(-1)^k$ ile çarpar. Tersten okunan kod, her iki işaretinden biri değiştirilmiş kodun kendisidir, dolayısıyla ters çevirme yeni bir şey vermez.

Öteki uzunluklar için sayılar şunlardır.

| Uzunluk | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 9 | 10 | 11 | 12 | 13 | 14 | 15 | 16 |
| ------- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Sayı | 4 | 4 | 8 | 4 | 0 | 4 | 0 | 0 | 0 | 4 | 0 | 4 | 0 | 0 | 0 |
:::

::: solution exr:ltis-lean-energy
Her terimi $(1/4)^n$ olarak yeniden yazın, sonra geometrik serinin $(1 - \frac14)^{-1} = \frac43$ toplamını kullanın.

```lean
import Mathlib

theorem ltis_energy_half : ∑' n : ℕ, ((1 / 2 : ℝ) ^ n) ^ 2 = 4 / 3 := by
  have h : ∀ n : ℕ, ((1 / 2 : ℝ) ^ n) ^ 2 = (1 / 4 : ℝ) ^ n := by
    intro n
    rw [← pow_mul, mul_comm, pow_mul]
    norm_num
  rw [tsum_congr h, tsum_geometric_of_norm_lt_one (by norm_num)]
  norm_num
```
:::
