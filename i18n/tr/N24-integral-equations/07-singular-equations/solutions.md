---
title: Çözümler
source: content/N24-integral-equations/07-singular-equations/solutions.md
source_hash: "de199573"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:siec-opening
1. $At + C$ payı $t = -1$'de 0 olmalıdır, dolayısıyla $C = A = -2\alpha U$'dur. Çözüm $-2\alpha U \sqrt{\frac{1 + x}{1 - x}}$'tir. İntegrali $\pi C = -2\pi\alpha U$'dur, dolayısıyla kaldırma katsayısı $-2\pi\alpha$'dır.
2. Yalnızca $A = C = 0$ için, çünkü hem $C = -A$ hem $C = A$ gereklidir. $\alpha U \ne 0$ için bu bir çözüm değildir.
3. $\frac xh$ değişkenine göre $\frac{dt}{x - t}$ çekirdeği değişmez. Demek ki $\gamma$, $\frac xh$'nin aynı fonksiyonudur. Dolaşım $h$ çarpanını alır. $C_L$'nin tanımındaki $2h$ genişliği onu götürür ve önceki gibi $C_L = 2\pi\alpha$'dır.
:::

::: answer chk:siec-constant
1. Bütün $a \ne \pm 1$ için, çünkü $b = 1$'dir ve koşul $a^2 \ne 1$'dir.
2. $S\tau = \tau$'dur, dolayısıyla $\varphi = \frac{\tau}{1 + i} = \frac{1 - i}{2} \, \tau$'dur.
3. Kompakt bir $K$ ile $aI + bS = \lambda I + K$ ise $S - \frac{\lambda - a}{b} I$ kompakttır. Ama $S$, sonsuz boyutlu bir uzay üzerinde 1 gibi, sonsuz boyutlu bir başkası üzerinde $-1$ gibi etki eder. Bunların en az biri üzerinde $S - cI$, birim operatörün 0 olmayan bir çarpanla katıdır ve bu kompakt değildir.
:::

::: answer chk:siec-regularizer
1. 0'dır, çünkü bir sayı $S$ ile değişmelidir.
2. Burada $a^2 - b^2 = -t^2$'dir, dolayısıyla $B\varphi = -\frac{1}{t^2} (-tS\varphi) = \frac1t S\varphi$'dir. @eq:siec-commutator-t gereğince $S(t\psi) = tS\psi + 2\psi_{-1}$'dir. $\psi = S\varphi$ ve $\psi_{-1} = -\varphi_{-1}$ ile bu, $BA\varphi = \frac1t S(tS\varphi) = \varphi - \frac{2\varphi_{-1}}{t}$ verir.
3. $B$ sınırlı bir operatör olsun diye $e = \frac{1}{a^2 - b^2}$ fonksiyonu sınırlı olmalıdır. $[e, S]$ kompakt olsun diye ayrıca sürekli olmalıdır. $a^2 - b^2$ kapalı eğri üzerinde sürekli olduğundan, sıfırı yoksa ikisi de sağlanır.
:::

::: answer chk:siec-solvability
1. $\psi(t) + \int_\Gamma k(\tau, t) \psi(\tau) \, d\tau = 0$ olan her $\psi \in L^2(\Gamma)$ için $\int_\Gamma f(t) \psi(t) \, dt = 0$.
2. Birinci terimde $n \ge 0$ olan $t^n$ kuvvetleri, ikincisinde $n \le -3$ olanlar vardır. Demek ki $f_{-1} = f_{-2} = 0$ gereklidir ve yeterlidir de.
3. $\dim \ker A = 2 + 1 = 3$'tür. Demek ki üç serbest sabit vardır ve $f$ bir koşul sağlar.
:::

::: answer chk:siec-interval
1. Keyfî bir $C$ ile $\varphi(x) = \frac{T_4(x) + C}{\sqrt{1 - x^2}}$.
2. @eq:siec-both-ends koşulu $\int_{-1}^1 \frac{t + c}{\sqrt{1 - t^2}} \, dt = \pi c = 0$'dır. Demek ki yalnızca $c = 0$ için.
3. $\sqrt{1 - t^2}$ fonksiyonu $\frac{1}{\sqrt{1 - t^2}}$'nin bir katı değildir, dolayısıyla sıfır uzayında değildir. Sıfır uzayı yalnızca, $T\varphi = -x$'in $\mathcal{L}$'deki bütün çözümlerinin $\sqrt{1 - x^2} + \frac{C}{\sqrt{1 - x^2}}$ olduğunu söyler. $\sqrt{1 - t^2} = \frac{T_0 - T_2}{2\sqrt{1 - t^2}}$ açılımı, olması gerektiği gibi, $-\frac12 U_1 = -x$ verir.
:::

::: answer chk:siec-logarithm
1. $\varphi(t) = \frac{3 \, T_3(t)}{\sqrt{1 - t^2}}$. Uzunluk 2'dir, dolayısıyla bu tek çözümdür.
2. Aralığın uzunluğu 4'tür; $c = 2$ ve $h = 2$'dir. $x = 2 + 2u$ ile $f = 2p + q + 2pT_1(u)$ elde ederiz. Demek ki koşul $f_0 = 2p + q = 0$'dır.
3. $L$ operatörü $\frac{T_n}{\sqrt{1 - t^2}}$'yi $\frac1n T_n$'ye gönderir, $T_n$'yi $\frac1n T_n$'ye değil. İki fonksiyon farklıdır. Formül, $w = \frac{1}{\sqrt{1 - t^2}}$ ağırlığıyla bir $L(wT_n) = \frac1n T_n$ eşitliğidir.
:::

::: answer chk:siec-hypersingular
1. $x\sqrt{1 - x^2} = \frac12 \sqrt{1 - x^2} \, U_1(x)$'tir, dolayısıyla sonuç $\frac12 \cdot (-2) \, U_1(x) = -2x$'tir.
2. Hayır. Türev 0'da 1'den $-1$'e sıçrar, dolayısıyla orada Hölder sürekli değildir. $x = 0$ için $\int_{|t| > \varepsilon} \frac{1 - |t|}{t^2} \, dt - \frac2\varepsilon = -2 + 2\log\varepsilon$'dur ve bunun limiti yoktur.
3. @eq:siec-hypersingular ve madde 1 gereğince $\delta(x) = \frac1\kappa \sqrt{1 - x^2} \, \big( p_0 + \frac{p_1}{2} x \big)$'tir. Bu, ancak ve ancak $|p_1| \le 2p_0$ ise hiçbir yerde negatif değildir. Demek ki $p_0 < |p_1| \le 2p_0$ için basıncın kendisi bir uçta negatif olabilir ve çatlak yine de açıktır.
:::

## Alıştırmalar

::: solution exr:siec-second-kind
1. $S\tau = \tau$'dur. Demek ki $\varphi = c\tau$, $3c = 1$ verir ve $\varphi = \frac\tau3$'tür. $1 \ne 4$ olduğundan @thm:siec-constant gereğince bu tek çözümdür.
2. $\operatorname{Re} \tau = \frac12 \big( \tau + \frac1\tau \big)$ ve $S\frac1\tau = -\frac1\tau$'dur. Operatör, $\tau$ üzerinde 3 çarpanı, $\frac1\tau$ üzerinde $-1$ çarpanıdır. Demek ki $\varphi = \frac\tau6 - \frac{1}{2\tau}$'dur.
3. $b \ne \pm 1$ için. $\tau^n$ fonksiyonları $L^2(\Gamma)$'da ortogonaldir. $I + bS$ operatörü onları $n \ge 0$ için $1 + b$ ile, $n < 0$ için $1 - b$ ile çarpar. Demek ki tersin normu $\max \big( \frac{1}{|1 + b|}, \frac{1}{|1 - b|} \big)$'dir.
:::

::: solution exr:siec-excluded
1. Bu, $a = b = 1$ ile @thm:siec-constant içindeki madde 2'dir. $S\tau = \tau$ olduğundan çözümler vardır: $S\psi = -\psi$ ile $\varphi = \frac\tau2 + \psi$. Fourier serisi cinsinden, $\sum |\psi_n|^2 < \infty$ ile $\psi = \sum_{n < 0} \psi_n \tau^n$'dir. Çözümde sonsuz çoklukta serbest sabit vardır.
2. $S\frac1\tau = -\frac1\tau \neq \frac1\tau$'dur, dolayısıyla $Sf = f$ koşulu sağlanmaz. Bunu doğrudan da görürüz: $\varphi + S\varphi = 2P_+\varphi$'de $n < 0$ olan $\tau^n$ kuvvetleri yoktur.
3. $(1 + \delta)I + S$ operatörü $\tau$'yu $2 + \delta$ ile, $\frac1\tau$'yu $\delta$ ile çarpar. Demek ki $\varphi = \frac{\tau}{2 + \delta} + \frac{\varepsilon}{\delta\tau}$'dur. $\delta \to 0$ için ikinci terim sınırsız büyür. $\frac\varepsilon\tau$, $f = \tau$ verisindeki bir hataysa, $\delta$, $\varepsilon$'dan çok daha küçük olunca çözüm işe yaramaz.
:::

::: solution exr:siec-first-density
1. @eq:siec-two-integrals gereğince birinci yol $\frac1\pi \int_{-1}^1 \frac{dt}{\sqrt{1 - t^2}} + x \cdot 0 = 1$ verir. İkinci yol $T \big( \frac{T_1}{\sqrt{1 - t^2}} \big) = U_0 = 1$ verir.
2. $t^2 = \frac12 (T_0 + T_2)$'dir, dolayısıyla dönüşüm $\frac12 U_1 = x$'tir. $t^3 = \frac14 (3T_1 + T_3)$'tür, dolayısıyla dönüşüm $\frac14 (3U_0 + U_2) = \frac14 (3 + 4x^2 - 1) = x^2 + \frac12$'dir.
3. Madde 2 ve madde 1 gereğince $T \big( \frac{t^3 - t/2}{\sqrt{1 - t^2}} \big) = x^2$'dir. @thm:siec-finite-hilbert içindeki madde 1 gereğince $\mathcal{L}$'deki bütün çözümler şunlardır:
$$ \varphi(x) = \frac{x^3 - \frac12 x + C}{\sqrt{1 - x^2}} , \qquad C \in \mathbb{C} . $$
:::

::: solution exr:siec-constant-density
1. Küçük $\varepsilon$ için
$$ \int_{-1}^{x - \varepsilon} \frac{dt}{t - x} + \int_{x + \varepsilon}^1 \frac{dt}{t - x} = \log\frac{\varepsilon}{1 + x} + \log\frac{1 - x}{\varepsilon} = \log\frac{1 - x}{1 + x} . $$
Demek ki $(T1)(x) = \frac1\pi \log\frac{1 - x}{1 + x}$'tir. Bir logaritma gibi, $x \to -1$ için $+\infty$'a, $x \to 1$ için $-\infty$'a ıraksar. 1 yoğunluğu uçlarda 0'a yakınsamaz ve bu, @prop:plem-ends içindeki madde 2'nin logaritmasıdır.
2. $\lVert 1 \rVert_{\mathcal{L}}^2 = \int_{-1}^1 \sqrt{1 - t^2} \, dt = \frac\pi2$ ve $\int_{-1}^1 1 \, dt = 2$'dir. Demek ki @eq:siec-hilbert-norm, $\lVert T1 \rVert_{\mathcal{L}}^2 = \frac\pi2 - \frac4\pi$ der. $\pi^2$ ile çarptıktan sonra
$$ \int_{-1}^1 \Big( \log\frac{1 - x}{1 + x} \Big)^2 \sqrt{1 - x^2} \, dx = \frac{\pi^3}{2} - 4\pi = 2.936768 . $$
Bir kuadratür kuralı aynı sayıyı verir.
:::

::: solution exr:siec-hilbert-kernel
1. $\sin 2s$'nin ortalaması 0'dır. @eq:siec-hilbert-fourier gereğince $\mathcal{H}\cos 2s = -\sin 2s$'dir. Demek ki keyfî bir $c$ sabitiyle $\varphi(s) = -\cos 2s + c$'dir ve @ex:siec-hilbert-equation gereğince $L^2(-\pi, \pi)$'de başka çözüm yoktur.
2. $\sin^2 s = \frac12 - \frac12 \cos 2s$'nin ortalaması $\frac12 \ne 0$'dır. Demek ki çözüm yoktur. $\sin^2 s - \frac12 = -\frac12 \cos 2s$ fonksiyonunun ortalaması 0'dır. $\mathcal{H}\sin 2s = \cos 2s$'den $\varphi(s) = -\frac12 \sin 2s + c$ elde ederiz.
3. $\varphi = p\cos 2s + q\sin 2s$ koyun. O zaman $\varphi + \mathcal{H}\varphi = (p + q)\cos 2s + (q - p)\sin 2s$'dir. Demek ki $q = \frac12$, $p = -\frac12$ ve $\varphi(s) = \frac12 (\sin 2s - \cos 2s)$'dir. $I + \mathcal{H}$ operatörü, $e^{ins}$ fonksiyonları üzerinde $n \ne 0$ için $1 \pm i$ ile, $n = 0$ için 1 ile çarpmadır. Bu sayıların hiçbiri 0 değildir, dolayısıyla yalnızca bu tek çözüm vardır.
:::

::: solution exr:siec-commutator-powers
1. @eq:siec-commutator-kernel gereğince çekirdek $\frac{t - \tau}{\pi i(\tau - t)} = -\frac{1}{\pi i}$'dir. Demek ki
$$ [\tau, S]\varphi = -\frac{1}{\pi i} \int_\Gamma \varphi(\tau) \, d\tau . $$
Bu bir sabittir. Birim çember üzerinde $\int_\Gamma \varphi \, d\tau = 2\pi i\varphi_{-1}$'dir, dolayısıyla sabit, @eq:siec-commutator-t içindeki gibi, $-2\varphi_{-1}$'dir.
2. $\frac{t^m - \tau^m}{\tau - t} = -\sum_{j=0}^{m-1} t^j \tau^{m-1-j}$'dir. Demek ki
$$ [a, S]\varphi = -\frac{1}{\pi i} \sum_{j=0}^{m-1} t^j \int_\Gamma \tau^{m-1-j} \varphi(\tau) \, d\tau . $$
Sonuç, $t$'nin derecesi $m$'den küçük olan bir polinomudur, dolayısıyla boyut en çok $m$'dir. Birim çember üzerinde integral $2\pi i\varphi_{j-m}$ ve $[a, S]\varphi = -2\sum_{j=0}^{m-1} \varphi_{j-m} t^j$'dir. $\varphi_{-m}, \ldots, \varphi_{-1}$ sayıları keyfîdir. Demek ki görüntü, derecesi $m$'den küçük olan bütün polinomların uzayıdır ve boyutu $m$'dir.
3. $\frac1t - \frac1\tau = \frac{\tau - t}{t\tau}$'dur, dolayısıyla çekirdek $\frac{1}{\pi i \, t\tau}$'dur. Buradan $[a, S]\varphi = \frac{1}{\pi i t} \int_\Gamma \frac{\varphi(\tau)}{\tau} \, d\tau$'dur. Bu, $\frac1t$'nin bir katıdır ve birim çember üzerinde $\frac{2\varphi_0}{t}$'dir.
:::

::: solution exr:siec-two-regularizers
1. $B_1$ ve $B_2$ düzenlileştirici olsun. O zaman
$$ B_1 - B_2 = B_1(I - AB_2) + (B_1A - I)B_2 . $$
İki terim de sınırlı bir operatörle kompakt bir operatörün çarpımıdır, dolayısıyla kompakttır (@prop:fred-ideal).
2. $(B + K)A - I = (BA - I) + KA$ ve $A(B + K) - I = (AB - I) + AK$ kompakttır.
3. Madde 1'deki formül, $B_1 = B'$ ve $B_2 = B$ ile, yalnızca $I - AB$ ve $B'A - I$'nın kompakt olduğunu kullanır. Demek ki $B' - B$ kompakttır ve madde 2 gereğince $B'$ bir düzenlileştiricidir.
4. Tanım $A$ ve $B$'ye göre simetriktir, dolayısıyla $A$, $B$'nin bir düzenlileştiricisidir ve $B$ bir Fredholm operatörüdür. @thm:fred-index-stable gereğince $BA = I + (BA - I)$ operatörünün indeksi $I$'nınkidir, yani 0'dır. Demek ki $\operatorname{ind} B + \operatorname{ind} A = 0$'dır. Örneğin birinci operatörü için $\operatorname{ind} A = 1$ ve $B = \frac{1}{4t} \big( (1 + t)I - (1 - t)S \big)$'dir. $\frac{1}{4t}$ ile çarpma tersinirdir, dolayısıyla $B$ ile $(1 + t)I - (1 - t)S$'nin operatör indeksleri aynıdır. Bu, ikinci operatördür ve indeksi $-1$'dir.
:::

::: solution exr:siec-one-end
1. $f = 1$ için $T \big( \sqrt{\frac{1 + t}{1 - t}} \big) = T \big( \frac{1 + t}{\sqrt{1 - t^2}} \big) = U_{-1} + U_0 = 1$ gerekir. Demek ki $\varphi_1(x) = -\sqrt{\frac{1 - x}{1 + x}}$'tir.
2. Aynı yolla $T \big( \sqrt{\frac{1 - t}{1 + t}} \big) = -1$'dir ve @eq:siec-bounded-left, $\varphi_2(x) = \sqrt{\frac{1 + x}{1 - x}}$ verir. Bütün çözümler $\frac{x + C}{\sqrt{1 - x^2}}$'dir; iki durumda $C = -1$ ve $C = 1$'dir. İntegral $\pi C$'dir, dolayısıyla integrali 0 olan çözüm $\frac{x}{\sqrt{1 - x^2}}$'dir.
3. @exr:siec-first-density içindeki madde 3 gereğince çözümler $\frac{x^3 - \frac12 x + C}{\sqrt{1 - x^2}}$'dir ve pay $x = 1$'de 0 olmalıdır. Demek ki $C = -\frac12$ ve $x^3 - \frac12 x - \frac12 = (x - 1) \big( x^2 + x + \frac12 \big)$'dir. Buradan
$$ \varphi_1(x) = -\sqrt{\frac{1 - x}{1 + x}} \, \Big( x^2 + x + \frac12 \Big) . $$
4. @eq:siec-both-ends koşulu $\int_{-1}^1 \frac{t^2 + c}{\sqrt{1 - t^2}} \, dt = \pi \big( \frac12 + c \big) = 0$'dır, dolayısıyla $c = -\frac12$'dir. Bu $c$ için çözümler $\frac{x^3 - x + C}{\sqrt{1 - x^2}}$'dir. $C = 0$ ile $\varphi(x) = -x\sqrt{1 - x^2}$ elde ederiz. $x^2 - \frac12 = \frac12 T_2$ ve $x = \frac12 U_1$ olduğundan bu, $n = 2$ için @eq:siec-chebyshev içindeki ikinci formülle uyuşur.
:::

::: solution exr:siec-lift
1. @eq:siec-wing-lift içinde $t = \cos\theta$ koyun. O zaman $\sqrt{\frac{1 + t}{1 - t}} \, dt$, $(0, \pi)$ üzerinde $(1 + \cos\theta) \, d\theta$ olur ve
$$ C_L = 2\int_0^\pi (1 + \cos\theta) \Big( \alpha - \sum_{n \ge 0} c_n \cos n\theta \Big) d\theta = 2\pi \Big( \alpha - c_0 - \frac{c_1}{2} \Big) . $$
2. $w'(x) = \beta(1 - 3x^2) = \beta \big( {-\frac12} - \frac32 T_2(x) \big)$'tir. Demek ki $c_0 = -\frac\beta2$, $c_1 = 0$ ve $C_L = 2\pi \big( \alpha + \frac\beta2 \big)$'dir. $f = -2U(\alpha - w')$ için @eq:siec-both-ends sağlanıyorsa çözüm iki kenarda da sınırlıdır. Bu, $\alpha - c_0 = 0$, yani $\alpha = -\frac\beta2$'dir. Bu açı için kaldırma kuvveti 0'dır. O zaman @eq:siec-wing denkleminin sağ tarafı $-3\beta U \, T_2$'dir, dolayısıyla $\gamma(x) = 6\beta U x \sqrt{1 - x^2}$'dir. $\beta > 0$ için kanadın arka yarısı yukarı, ön yarısı aşağı iter.
3. $\gamma_1 = 2\alpha U \frac{1 - x}{\sqrt{1 - x^2}}$ için $\int x\gamma_1 \, dx = 2\alpha U \int_0^\pi (\cos\theta - \cos^2\theta) \, d\theta = -\pi\alpha U$'dur. Dolaşım $2\pi\alpha U$'dur. Demek ki $x_* = -\frac12$'dir.
4. @eq:siec-wing denkleminin arka kenar koşulunu sağlayan çözümü sağ tarafa göre doğrusaldır. Demek ki $\gamma = \gamma_1 + \gamma_w$'dir; burada $\gamma_1$, $\alpha$ açılı düz levha için çözümdür, $\gamma_w$ ise $\alpha = 0$'a karşılık gelir ve $\alpha$'ya bağlı değildir. Madde 3 gereğince $\int \big( x + \frac12 \big) \gamma_1 \, dx = 0$'dır ve geriye yalnızca $\int \big( x + \frac12 \big) \gamma_w \, dx$ kalır.
:::

::: solution exr:siec-log-outside
1. İki taraf da $x$'in çift fonksiyonudur, dolayısıyla $x > 1$ olsun. İntegralin altında türev alabiliriz. @eq:plem-inverse-root gereğince $\int_{-1}^1 \frac{1}{\sqrt{1 - t^2}} \frac{dt}{t - x}$ integrali $2\pi i \cdot \frac{i}{2\sqrt{x^2 - 1}} = -\frac{\pi}{\sqrt{x^2 - 1}}$'dir. Demek ki sol tarafın türevi $-\frac{1}{\sqrt{x^2 - 1}}$'dir ve bu, $-\log \big( x + \sqrt{x^2 - 1} \big)$'in türevidir. Buradan iki tarafın farkı bir sabittir. $x \to \infty$ için $\log|x - t| = \log x + O(\frac1x)$'tir, dolayısıyla sol taraf $-\log x + O(\frac1x)$'tir. Sağ taraf $\log 2 - \log(2x) + o(1) = -\log x + o(1)$'dir. Demek ki sabit 0'dır.
2. $x = 1 + d$ için $x + \sqrt{x^2 - 1} = 1 + \sqrt{2d} + O(d)$'dir. Demek ki potansiyel $\log 2 - \sqrt{2d} + O(d)$'dir. Şerit üzerinde sabittir. Dışarıda, uçta sonsuz bir eğimle düşer ve orada elektrik alanı sonsuzdur.
3. $x + \sqrt{x^2 - 1} = 2$ eşitliği $x^2 - 1 = (2 - x)^2$ verir, dolayısıyla $x = \frac54$'tür. Elipsin yarı eksenleri $a = \frac54$ ve $b = \sqrt{a^2 - 1} = \frac34$'tür. @eq:layr-ellipse-capacity gereğince kapasitesi $\frac{a + b}{2} = 1$'dir. Karmaşık $z$ için potansiyel $\log 2 - \log|z + \sqrt{z^2 - 1}|$'dir ve $|z + \sqrt{z^2 - 1}| = R$ kümesi, odakları $\pm 1$ ve $a + b = R$ olan elipstir. Demek ki elips, potansiyelin 0 olduğu kümedir. Yükü, dışarıdaki potansiyel aynı kalacak biçimde, şeritten bu elipse taşırsak elips denge yoğunluğunu taşır ve sabiti 0'dır. @eq:layr-capacity gereğince bu, kapasitenin 1 olması demektir.
:::

::: solution exr:siec-capacity
1. Kapasite $\frac h2$'ye yakınsar. Uzunluk $\ell = 2h$'dir, dolayısıyla bu, @eq:siec-interval-capacity içindeki gibi, $\frac\ell4$'tür. $\ell = 4$ için kapasite 1'dir.
2. Uzunluk elemanı $ds = \sqrt{a^2\sin^2 t + b^2\cos^2 t} \, dt$'dir. Demek ki $\psi_0 \, ds$ yükü, üst yarıda ($0 < t < \pi$) ve alt yarıda, $\frac{dt}{2\pi}$'dir. $|dx| = a\sin t \, dt = \sqrt{a^2 - x^2} \, dt$ ile iki yarı birlikte şu yoğunluğu verir:
$$ 2 \cdot \frac{1}{2\pi\sqrt{a^2 - x^2}} = \frac{1}{\pi\sqrt{a^2 - x^2}} . $$
$b$'ye bağlı değildir ve $[-a, a]$ aralığının denge yoğunluğudur.
3. Burada $a = 2$ ve kapasite $\frac{2 + b}{2} = 1 + \frac b2 \ne 1$'dir. Demek ki her $b > 0$ için $S_0\psi = 1$'in tam olarak bir çözümü vardır. $V = -\frac{1}{2\pi} \log \big( 1 + \frac b2 \big)$ ile bu $\psi = \frac{\psi_0}{V}$'dir. Toplam yükü $\frac1V = -\frac{2\pi}{\log(1 + b/2)}$'dir; küçük bir $b$ için yaklaşık $-\frac{4\pi}{b}$'dir. İnce şeridin denklemi tek türlü çözülebilir, ama öyle olmayan bir denkleme yakındır ve çözümü büyüktür.
:::

::: solution exr:siec-finite-end
1. $|g(t)| \le Mt^{1 + \alpha}$ ile $\varphi(t) = \varphi(0) + \varphi'(0) t + g(t)$ yazın. O zaman
$$ \int_\varepsilon^1 \frac{\varphi(t)}{t^2} \, dt = \varphi(0) \Big( \frac1\varepsilon - 1 \Big) - \varphi'(0) \log\varepsilon + \int_\varepsilon^1 \frac{g(t)}{t^2} \, dt . $$
Son integral yakınsar. Demek ki sonlu kısım $-\varphi(0) + \int_0^1 \frac{g(t)}{t^2} \, dt$'dir. $\varphi = 1$ ve $\varphi = 1 + t$ için $g = 0$'dır ve iki sonlu kısım da $-1$'dir.
2. $\varphi = 1$ için yeni integral $\frac12 \int_0^{1/2} \frac{du}{u^2}$'dir. $\frac12 \int_\varepsilon^{1/2} \frac{du}{u^2} = \frac{1}{2\varepsilon} - 1$'dir ve sonlu kısmı, önceki gibi, $-1$'dir. $\varphi(t) = t$ için eski değer $\int_0^1 \frac{dt}{t}$'nin sonlu kısmıdır ve bu 0'dır. Yeni integral $\int_0^{1/2} \frac{du}{u}$'dur ve $\int_\varepsilon^{1/2} \frac{du}{u} = -\log 2 - \log\varepsilon$'dur, dolayısıyla sonlu kısmı $-\log 2$'dir. Logaritma uzunluk birimine bağlıdır ve değişken değiştirmesinin olağan kuralı yanlıştır.
3. $\varphi(-t)$'nin 0'daki türevi $-\varphi'(0)$ olduğundan iki sonlu kısımda $-\frac{\varphi(0)}{\varepsilon} + \varphi'(0) \log\varepsilon$ ve $-\frac{\varphi(0)}{\varepsilon} - \varphi'(0) \log\varepsilon$ terimleri vardır. Toplamda logaritmalar birbirini götürür ve $-\frac{2\varphi(0)}{\varepsilon}$ kalır. Bu, @eq:siec-finite-part ifadesidir. Demek ki bir iç noktada uzunluk biriminin etkisi yoktur.
:::

::: solution exr:siec-not-onto
1. $\varphi \in L^2(-1, 1)$ için $\tilde\varphi$, $\mathbb{R}$ üzerinde, $(-1, 1)$'in dışında 0 olan fonksiyon olsun. $\pm 1$'in yakınında 0 olan $\varphi$ Lipschitz fonksiyonları için $T\varphi$, $iS\tilde\varphi$'nin $(-1, 1)$'e kısıtlamasıdır. @prop:plem-line içindeki madde 2 gereğince $S$, $L^2(\mathbb{R})$ üzerinde üniterdir, dolayısıyla $\lVert T\varphi \rVert \le \lVert \varphi \rVert$'dir. Bu fonksiyonlar $L^2(-1, 1)$'de yoğundur ve $T$, $\mathcal{L}$'den $\mathcal{L}$'ye süreklidir. Buradan sınır bütün $\varphi \in L^2(-1, 1)$'ler için geçerlidir.
2. @thm:siec-finite-hilbert gereğince $\mathcal{L}$'deki sıfır uzayını $\frac{1}{\sqrt{1 - t^2}}$ gerer. Bu fonksiyon $L^2(-1, 1)$'de değildir, çünkü $\int_{-1}^1 \frac{dt}{1 - t^2}$ ıraksar. Demek ki $T$, $L^2(-1, 1)$ üzerinde birebirdir. $T\varphi = 1$'in $\mathcal{L}$'deki çözümleri $\frac{t + C}{\sqrt{1 - t^2}}$'dir. $\frac{|t + C|^2}{1 - t^2}$ karesi 1'in yakınında yalnızca $C = -1$ için, $-1$'in yakınında yalnızca $C = 1$ için integrallenebilirdir. Demek ki hiçbir çözüm $L^2(-1, 1)$'de değildir.
3. @thm:siec-finite-hilbert içindeki madde 4 gereğince iki ucun da yakınında sınırlı olan bir çözüm vardır. Yerel Hölder süreklidir, dolayısıyla sınırlıdır ve $L^2(-1, 1)$'dedir.
4. $\lambda(f) = \int_{-1}^1 \frac{f(t)}{\sqrt{1 - t^2}} \, dt$ olsun ve $g \in L^2(-1, 1)$, $\lambda(f) = 0$ olan her $f$ polinomu için $\int_{-1}^1 fg \, dt = 0$'ı sağlasın. $\lambda(1) = \pi$ olduğundan, her $p$ polinomu için $p - \frac{\lambda(p)}{\pi}$ polinomu bu özelliktedir. Demek ki $\kappa = \frac1\pi \int_{-1}^1 g \, dt$ ile
$$ \int_{-1}^1 p \, g \, dt = \kappa \, \lambda(p) , \qquad \int_{-1}^1 p(t) \Big( g(t) - \frac{\kappa}{\sqrt{1 - t^2}} \Big) dt = 0 \quad \text{her polinom için: } p . $$
Parantezdeki fonksiyon integrallenebilirdir ve $[-1, 1]$ üzerindeki her sürekli fonksiyon polinomların düzgün bir limitidir. Demek ki parantez hemen hemen her yerde 0'dır ve $g = \frac{\kappa}{\sqrt{1 - t^2}}$'dir. Bu yalnızca $\kappa = 0$ için $L^2(-1, 1)$'dedir. Demek ki $g = 0$'dır ve polinomlar @prop:hilb-perp-perp gereğince yoğundur. $T$'nin görüntüsü onları içerir ve 1'i içermez. Demek ki yoğundur, ama kapalı değildir. Bir Fredholm operatörünün görüntüsü kapalıdır.
:::

::: solution exr:siec-power
1. $z \notin [-1, 1]$ için $\frac{z - 1}{z + 1}$ sayısı $(-\infty, 0]$'da değildir. Demek ki esas kuvvetle $F$, $[-1, 1]$ üzerinde olmayan noktalarda holomorftur ve $|z| \to \infty$ iken $F(z) \to 1$'dir. $\frac{z - 1}{z + 1} = 1 - \frac{2}{z + 1}$ olduğundan sanal kısmın işareti $\operatorname{Im} z$'ninkidir. Demek ki yukarıdan (sol taraf budur) ve aşağıdan limitler $F^\pm = e^{\pm \pi i\mu} \rho$'dur. Buradan $F^+ - F^- = 2i\sin(\pi\mu) \, \rho$'dur. $\Phi$, $\rho$'nun Cauchy integrali olsun. $F - 1 - 2i\sin(\pi\mu) \, \Phi$ fonksiyonunun $(-1, 1)$ üzerinde sıçraması yoktur ve @ex:plem-root içindeki gibi, düzlemden $\pm 1$ çıkarılınca kalan kümede holomorftur. @prop:plem-ends gereğince $\pm 1$'in yakınında, sabit bir çarpan farkıyla, en çok $|z \mp 1|^{-|\mu|}$ mertebesindedir. $|\mu| < 1$ olduğundan tekil noktalar kaldırılabilirdir. Sonsuzda 0'a yakınsar, dolayısıyla 0'dır. Bu yüzden
$$ S\rho = \Phi^+ + \Phi^- = \frac{F^+ + F^- - 2}{2i\sin\pi\mu} = \frac{\cos(\pi\mu) \, \rho - 1}{i\sin\pi\mu} , $$
ve $T = iS$, @eq:siec-power eşitliğini verir. $\mu = \frac14$ ve $x = 0.3$ için formül $-0.557593$ verir ve esas değer için bir kuadratür kuralı aynı sayıyı verir.
2. $\varphi = C\rho$ için $\varphi + \lambda T\varphi = C\rho \, \big( 1 + \lambda\cot\pi\mu \big) - \frac{C\lambda}{\sin\pi\mu}$ elde ederiz. Demek ki $\lambda = -\tan\pi\mu$, yani $\mu = -\frac1\pi \arctan\lambda$ gerekir ve bu $(-\frac12, \frac12)$'dedir. O zaman $C = -\frac{\sin\pi\mu}{\lambda} = \cos\pi\mu$'dür. Çözüm şudur:
$$ \varphi(t) = \cos(\pi\mu) \, \Big( \frac{1 - t}{1 + t} \Big)^\mu , \qquad \lambda = -\tan\pi\mu . $$
3. Tanjantın periyodu $\pi$'dir. Demek ki $\mu > 0$ için $\mu' = \mu - 1$ ve $\mu < 0$ için $\mu' = \mu + 1$ ile $0 < |\mu'| < 1$'dir ve $\cos(\pi\mu') \, \rho_{\mu'} = -\cos(\pi\mu) \, \rho_{\mu'}$ de bir çözümdür; burada $\rho_{\mu'} = \big( \frac{1 - t}{1 + t} \big)^{\mu'}$'dür. İki çözümün farkı $\cos(\pi\mu) \, (\rho + \rho_{\mu'})$'dür. $\mu > 0$ için $\rho_{\mu'} = \rho \, \frac{1 + t}{1 - t}$'dir, dolayısıyla $\rho + \rho_{\mu'} = \frac{2\rho}{1 - t}$'dir. $\mu < 0$ için $\frac{2\rho}{1 + t}$'dir. Bu fonksiyonlar $\varphi + \lambda T\varphi = 0$'ı çözer.
4. Uçların yakınında fonksiyonlar uzaklığın kuvvetleridir. Birinci çözümün üsleri $|\mu| < \frac12$ ile $\pm\mu$'dür, dolayısıyla $L^2(-1, 1)$'dedir. İkinci çözümün ve homojen denklemin çözümünün bir uçtaki üssü $-|\mu'| = |\mu| - 1 < -\frac12$'dir, dolayısıyla $L^2(-1, 1)$'de değildirler. 2. maddedeki çözüm bir uçta, $d$ uzaklığı için $d^{|\mu|}$ gibi 0'a yakınsar, öteki uçta $d^{-|\mu|}$ gibi büyür. Üs $\lambda$'ya bağlıdır. Demek ki uçları her zaman bir karekök betimlemez: bu, $|\lambda| \to \infty$ limiti olan birinci tür denkleme özgüdür.
:::

::: solution exr:siec-two-intervals
1. İki aralığın merkezleri $\pm\frac{a + b}{2}$, yarı uzunlukları $h = \frac{b - a}{2}$'dir. Denklemi iki aralık üzerinde de $T_n$'nin sıfırlarında isteriz. $x$ noktasının bulunduğu aralık için integralleri @prop:siec-log-chebyshev verir. Öteki için, $T_n$'nin $v_j$ sıfırlarıyla $\int_{-1}^1 \frac{g(v)}{\sqrt{1 - v^2}} \, dv \approx \frac\pi n \sum_j g(v_j)$ kuralını kullanırız. Bu, $2n$ bilinmeyenli doğrusal bir sistemdir. Bunu `examples/N24/singular` paketinin `Pieces` fonksiyonu yapar. $n = 16$ ile şunları verir:

| $a$ | $b$ | $Q$ | $e^{-\pi/Q}$ | $\frac12 \sqrt{b^2 - a^2}$ |
|---|---|---|---|---|
| 1 | 2 | 21.84072596 | 0.8660254038 | 0.8660254038 |
| 0.5 | 1 | 3.75344908 | 0.4330127019 | 0.4330127019 |
| 1 | 3 | $-9.06472028$ | 1.4142135624 | 1.4142135624 |

Uzunluğu $\ell$ olan bir aralık için $Q = \frac{\pi}{\log(4/\ell)}$'dir ve $e^{-\pi/Q} = \frac\ell4$ kapasitedir.

2. Kapasitelerin kareleri $\frac34$, $\frac{3}{16}$ ve 2'dir. Tahmin $c = \frac12 \sqrt{b^2 - a^2}$'dir.
3. $\varphi$ çift fonksiyon olsun. $t$ ve $-t$ noktaları birlikte $\log|x - t| + \log|x + t| = \log|x^2 - t^2|$ verir. $s = t^2$ ve $\chi(s) = \frac{\varphi(\sqrt s)}{2\sqrt s}$ ile, $f = 1$ için denklem şu hâle gelir:
$$ -\frac1\pi \int_{a^2}^{b^2} \log|x^2 - s| \, \chi(s) \, ds = 1 \qquad (a^2 \le x^2 \le b^2) . $$
$a > 0$ olduğundan değişken değiştirmesi pürüzsüzdür ve $\chi$ yine karekökün tersi gibi büyüyebilir. Bu, uzunluğu $\ell = b^2 - a^2$ olan bir aralık üzerinde Symm denklemidir. @thm:siec-symm gereğince çözümünün integrali $\frac{\pi}{\log(4/\ell)}$'dir ve $Q$ bu sayının iki katıdır. Demek ki $c = e^{-\pi/Q} = \big( \frac\ell4 \big)^{1/2} = \frac12 \sqrt{b^2 - a^2}$'dir.
4. $\varphi(x)$, $f(x)$ için denklemi çözüyorsa $\varphi(-x)$ onu $f(-x)$ için çözer. Demek ki $\varphi$'nin çift kısmı $f$'nin çift kısmına, tek kısmı tek kısmına karşılık gelir.

*Çift fonksiyon olan yoğunluklar.* Madde 3 gereğince bunlar, uzunluğu $b^2 - a^2$ olan bir aralık üzerinde Symm denkleminin çözümleridir. $b^2 - a^2 \ne 4$ için söz konusu her $f$ çift fonksiyonuna tam olarak bir çözüm karşılık gelir ve $f = 0$ için bu 0'dır. $b^2 - a^2 = 4$ için sıfır uzayının boyutu 1'dir ve $f = 1$ için çözüm yoktur.

*Tek fonksiyon olan yoğunluklar.* Denklem şudur:
$$ \frac1\pi \int_a^b \log\frac{x + t}{|x - t|} \, \varphi(t) \, dt = f(x) \qquad (a \le x \le b) . $$
Çekirdeğin $x$'e göre türevi $\frac{1}{x + t} + \frac{1}{t - x} = \frac{2t}{t^2 - x^2}$'dir. $s = t^2$ ve $\omega(s) = \varphi(\sqrt s)$ ile @eq:siec-log-derivative, sol tarafın $x$'teki türevinin $\frac1\pi \operatorname{PV} \int_{a^2}^{b^2} \frac{\omega(s)}{s - x^2} \, ds$ olduğunu gösterir. Demek ki $f = 0$ için @thm:siec-finite-hilbert, $[a^2, b^2]$ aralığı üzerinde, $\omega_0(s) = \frac{1}{\sqrt{(s - a^2)(b^2 - s)}}$ ile $\omega(s) = C\omega_0(s)$ verir. Bu yoğunluk için denklemin sol tarafı bir sabittir. Sabit, $C$ çarpı pozitif bir sayıdır, çünkü $\frac{x + t}{|x - t|} > 1$'dir. Demek ki $C = 0$'dır ve her büyüklük için, tek fonksiyon olan en çok bir çözüm vardır. $f(x) = x$ için türev 1'dir ve bunu her $C$ için $\omega(s) = \big( s - \frac{a^2 + b^2}{2} + C \big) \omega_0(s)$ verir. O zaman sol taraf $x$ artı bir sabittir ve bir $C$ bu sabiti 0 yapar. Demek ki her büyüklük için, tek fonksiyon olan bir çözüm vardır.

Hepsi birlikte: $b^2 - a^2 \ne 4$ için iki denklemin de tam olarak bir çözümü vardır. $b^2 - a^2 = 4$ için $f = 1$'li denklemin çözümü yoktur. $f(x) = x$'li denklemin yine çözümleri vardır ve bunlara sıfır uzayındaki çift yoğunluğun her katını ekleyebiliriz. $a = q$ ve $b = q\sqrt5$ için program, $f = 1$ ile şu toplam yükleri verir:

| $q$ | 0.90 | 0.99 | 1.01 | 1.10 |
|---|---|---|---|---|
| $Q$ | 29.8176 | 312.5858 | $-315.7275$ | $-32.9618$ |

$f(x) = x$ ve $q = 1.0001$ için iki aralık üzerindeki yükler $-2.1166$ ve $2.1166$'dır, dolayısıyla özel bir şey olmaz. $q = 1$'in kendisinde doğrusal sistemin matrisi, yuvarlama hataları farkıyla tekildir.
:::

::: solution exr:siec-hilbert-schmidt
1. @lem:siec-commutator gereğince $[a, S]$, yay uzunluğuna göre de, çekirdeği sınırlı olan bir integral operatörüdür. Eğrinin uzunluğu sonludur, dolayısıyla çekirdek $L^2(\Gamma \times \Gamma)$'dadır. @thm:cst-hilbert-schmidt-kernel gereğince operatör bir Hilbert-Schmidt operatörüdür.
2. $n \ge 0$ için $\sigma_n = 1$ ve $n < 0$ için $\sigma_n = -1$ olsun; böylece $St^n = \sigma_n t^n$'dir. $e_n = \frac{t^n}{\sqrt{2\pi}}$ fonksiyonları $L^2(\Gamma)$'nın bir ortonormal tabanını oluşturur. $\sum_k |a_k| < \infty$ olduğundan $a$ için toplam düzgün yakınsar ve
$$ [a, S]e_n = \sum_{k \in \mathbb{Z}} a_k (\sigma_n - \sigma_{n+k}) \, e_{n+k} , \qquad \lVert [a, S]e_n \rVert^2 = \sum_{k \in \mathbb{Z}} |a_k|^2 \, |\sigma_n - \sigma_{n+k}|^2 . $$
$|\sigma_n - \sigma_{n+k}|^2$ sayısı, $n$ ve $n + k$, $-1$ ile 0 arasındaki boşluğun farklı taraflarındaysa 4, değilse 0'dır. Sabit bir $k$ için bu tam olarak $|k|$ tane $n$ sayısı için böyledir. Bütün terimler en az 0'dır, dolayısıyla önce $n$ üzerinden toplayabiliriz ve @eq:siec-hs-norm eşitliğini elde ederiz.
3. $a(t) = \sum_{j \ge 1} 2^{-j} t^{4^j}$ olsun. Toplam düzgün yakınsar, dolayısıyla $a$ süreklidir ve $[a, S]$, @lem:siec-commutator gereğince kompakttır. Ama $\sum_k |k| \, |a_k|^2 = \sum_{j \ge 1} 4^j \cdot 4^{-j} = \infty$'dur.
:::

::: solution exr:siec-one-zero
Her $w \in L^2(\Gamma)$ için $\langle v_n, w \rangle \to 0$ ise $v_n \rightharpoonup 0$ yazarız. $a(t_0)^2 = b(t_0)^2$ olsun. O zaman $a + b$ ya da $a - b$, $t_0$'da 0'dır.

1. $|a + b| < \varepsilon$ olan $E$ kümesi açıktır ve $t_0$'ı içerir. $\eta$, $E$ üzerinde $|E|^{-1/2}$ sayısı, başka yerde 0 olsun; burada $|E|$ toplam uzunluktur. $v_n = t^n\eta$'nın katsayıları, $\eta$'nınkilerin $n$ kadar kaydırılmışlarıdır. @eq:plem-circle gereğince $Sv_n - v_n$, $v_n$'nin negatif kuvvetli parçasının $-2$ katıdır. Demek ki
$$ \lVert Sv_n - v_n \rVert^2 = 4 \cdot 2\pi \sum_{k < -n} |\eta_k|^2 \to 0 \qquad (n \to \infty) . $$
Şimdi $Av_n = (a + b)v_n + b(Sv_n - v_n)$'dir. Birinci terimin normu en çok $\varepsilon\lVert v_n \rVert = \varepsilon$'dur ve ikincisi 0'a yakınsar. Ayrıca $v_n \rightharpoonup 0$'dır, çünkü $\langle v_n, w \rangle$, bir çarpan farkıyla, integrallenebilir $\eta\bar w$ fonksiyonunun bir Fourier katsayısıdır ve bunlar 0'a yakınsar.
2. $M$, $A$'nın sıfır uzayı olsun. $A$ operatörü $M^\perp$'den görüntünün üzerine birebirdir. Görüntü kapalıdır, dolayısıyla bir Banach uzayıdır ve @thm:omap-bounded-inverse gereğince ters operatör sınırlıdır. Bu, bir $c > 0$ ile $u \in M^\perp$ için $\lVert Au \rVert \ge c\lVert u \rVert$ verir. $\varepsilon = \frac c2$ için $v_n$'yi alın. $Q$, $M$ üzerine ortogonal izdüşüm olsun. $M$ sonlu boyutlu olduğundan $v_n \rightharpoonup 0$, $Qv_n \to 0$ verir. Demek ki $u_n = v_n - Qv_n \in M^\perp$ için $\lVert u_n \rVert \to 1$ ve $Au_n = Av_n$'dir. Buradan $c \le \limsup \lVert Av_n \rVert \le \frac c2$'dir; bu bir çelişkidir. Demek ki görüntü kapalıysa $M$ sonsuz boyutludur.
3. Şimdi $\eta$, $|a - b| \ge \varepsilon$ olan yerde 0'dır. $v_n = t^{-n}\eta$ olsun. O zaman $Sv_n + v_n$, $v_n$'nin $n \ge 0$ kuvvetli parçasının iki katıdır ve 0'a yakınsar. $Av_n = (a - b)v_n + b(Sv_n + v_n)$'den aynı sınırı elde ederiz ve kalanı değişmez.
4. Birim çember üzerinde $S$'nin bir ortogonal tabanda gerçek $\pm 1$ çarpanları vardır, dolayısıyla $S^* = S$'dir. Buradan $A^* = \bar a I + S\bar b = \bar a I + \bar b S - [\bar b, S]$'dir ve son operatör @lem:siec-commutator gereğince kompakttır. $\bar a + \bar b$ ya da $\bar a - \bar b$ fonksiyonu $t_0$'da 0'dır. Kompakt bir $K$ operatörü $v_n \rightharpoonup 0$'ı $Kv_n \to 0$'a götürür (@prop:fred-weak-to-norm). Demek ki madde 1 ve 3, $A^*$ için de geçerlidir: $\limsup \lVert A^*v_n \rVert \le \varepsilon$.

*İspatın sonu.* $A$'nın $R$ görüntüsü kapalı olsun. Madde 2 ve 3 gereğince $\ker A$ sonsuz boyutludur. $R^\perp = \ker A^*$'ın sonlu boyutlu olduğunu varsayın. $g \in R$ için $Au = g$ olan bir $u \in M^\perp$ seçin. O zaman $\lVert u \rVert \le \frac1c \lVert g \rVert$'dir ve
$$ \lVert g \rVert^2 = \langle Au, g \rangle = \langle u, A^*g \rangle \le \frac1c \, \lVert g \rVert \, \lVert A^*g \rVert . $$
Demek ki bütün $g \in R = (\ker A^*)^\perp$'ler için $\lVert A^*g \rVert \ge c\lVert g \rVert$'dir. Bu, 2. maddenin $A^*$ için sınırıdır ve $v_n$ ile aynı akıl yürütme bir çelişki verir. Demek ki $R^\perp$ de sonsuz boyutludur. Her durumda $A$ bir Fredholm operatörü değildir.
:::

::: solution exr:siec-flap
1. Eğimin $c$'de bir sıçraması vardır ve eğim arka kenarın yakınında sabittir. Demek ki, @thm:siec-finite-hilbert teoreminin ispatından sonra gördüğümüz gibi, @eq:siec-wing-lift geçerlidir. $\alpha$ açısı $2\pi\alpha$ verir. Flap şunu verir:
$$ 2\delta \int_c^1 \sqrt{\frac{1 + t}{1 - t}} \, dt = 2\delta \int_0^{\theta_c} (1 + \cos\theta) \, d\theta = 2\delta(\theta_c + \sin\theta_c) . $$
2. Genişlik 2'dir, dolayısıyla $c = 1 - 0.4 = 0.6$ ve $\theta_c = 0.9273$'tür. İki kaldırma kuvvetinin oranı $\frac{\theta_c + \sin\theta_c}{\pi} = 0.5498$'dir. Flap genişliğin yüzde 20'sini kaplar ve kaldırma kuvvetinin yüzde 55'ini verir.
3. Sağ taraf $x < c$ için $f(x) = 0$, $x > c$ için $f(x) = -2$'dir ve $f(c) = -1$'dir. Kesin değer $2 \big( \frac\pi3 + \frac{\sqrt3}{2} \big) = 3.826446$'dır. Program şunları verir:

| $n$ | kaldırma | hata |
|---|---|---|
| 8 | 3.755519 | $-7.1 \cdot 10^{-2}$ |
| 16 | 4.018152 | $1.9 \cdot 10^{-1}$ |
| 32 | 3.821210 | $-5.2 \cdot 10^{-3}$ |
| 64 | 3.875233 | $4.9 \cdot 10^{-2}$ |
| 128 | 3.826103 | $-3.4 \cdot 10^{-4}$ |
| 256 | 3.838699 | $1.2 \cdot 10^{-2}$ |

$f(x) = e^x$ için on katsayı $10^{-9}$'luk bir hata verir. Burada 256 katsayı iki basamak verir. $f$ fonksiyonunun $c$'de bir sıçraması vardır, dolayısıyla $b_k$ katsayıları yalnızca $\frac1k$ gibi azalır. Programdaki toplamlar aynı zamanda, sıçraması olan bir fonksiyon için bir kuadratür kuralıdır. $n = 16$, 64 ve 256 için $c$ noktası iki düğümün arasındadır ve hata $\frac1n$ gibi azalır. $n = 8$, 32 ve 128 için $n + 1$ sayısı 3'ün bir katıdır ve $c = \cos\frac\pi3$ bir düğümdür. Orada ortalama değer hatayı çok daha küçük yapar ve hata $\frac{1}{n^2}$ gibi azalır. Demek ki hata, düğümlerin $c$'nin yakınında nasıl durduğuna bağlıdır. $-1$ yerine $f(c) = 0$ ile program $n = 8$ için 4.802717 verir. Bu düğümün $c$'nin hangi tarafında olduğuna $\cos\frac\pi3$'teki bir yuvarlama hatası karar verir, dolayısıyla bir program onu dikkatle ele almalıdır. $b_k$ için integralleri kesin olarak hesaplamak ya da 1. maddedeki formülü kullanmak daha iyidir.
:::

::: solution exr:siec-algebra-lean
@eq:siec-product eşitliğinin ispatı, $a$ ve $b$'nin $S$ ile değişmeli olduğunu ve $S^2 = 1$'i kullanır. Demek ki $(a + bS)(a - bS) = a^2 - b^2 = (a - bS)(a + bS)$'dir. $u$, $a^2 - b^2$'nin $\mathcal{A}$'daki görüntüsüyse $(a - bS)u^{-1}$ sağdan bir ters, $u^{-1}(a - bS)$ soldan bir terstir. Değişmeli olması gerekmeyen bir halkada ikisini de göstermemiz gerekir. `Algebra.commutes` lemması, $R$'nin elemanlarının $\mathcal{A}$'daki her şeyle değişmeli olduğunu söyler.

```lean
import Mathlib.Algebra.Algebra.Basic
import Mathlib.Tactic.Abel

theorem isUnit_add_mul {R A : Type*} [CommRing R] [Ring A] [Algebra R A]
    (a b : R) (S : A) (hS : S * S = 1) (h : IsUnit (a ^ 2 - b ^ 2)) :
    IsUnit (algebraMap R A a + algebraMap R A b * S) := by
  have key (c : R) : (algebraMap R A a + algebraMap R A c * S) *
      (algebraMap R A a - algebraMap R A c * S) = algebraMap R A (a ^ 2 - c ^ 2) := by
    have h1 : algebraMap R A c * S * algebraMap R A a =
        algebraMap R A a * (algebraMap R A c * S) := by
      rw [← Algebra.commutes]
    have h2 : algebraMap R A c * S * (algebraMap R A c * S) = algebraMap R A c ^ 2 := by
      rw [mul_assoc, ← mul_assoc S, ← Algebra.commutes c S, mul_assoc _ S S, hS, mul_one, sq]
    rw [add_mul, mul_sub, mul_sub, h1, h2, map_sub, map_pow, map_pow, sq (algebraMap R A a)]
    abel
  have key' := key (-b)
  rw [map_neg, neg_mul, sub_neg_eq_add, ← sub_eq_add_neg, neg_sq] at key'
  obtain ⟨u, hu⟩ := h.map (algebraMap R A)
  rw [isUnit_iff_exists_and_exists]
  refine ⟨⟨(algebraMap R A a - algebraMap R A b * S) * ↑u⁻¹, ?_⟩,
    ⟨↑u⁻¹ * (algebraMap R A a - algebraMap R A b * S), ?_⟩⟩
  · rw [← mul_assoc, key, ← hu, u.mul_inv]
  · rw [mul_assoc, key', ← hu, u.inv_mul]
```
:::
