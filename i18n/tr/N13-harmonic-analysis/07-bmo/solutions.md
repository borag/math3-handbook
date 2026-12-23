---
title: "Çözümler"
source: content/N13-harmonic-analysis/07-bmo/solutions.md
source_hash: "cf36cd7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hbm-opening
1. Ortalama $\frac r2$'dir ve ortalama uzaklık $\frac2r \int_0^{r/2} (\frac r2 - x) \, dx = \frac r4$'tür. $r$'ye göre sınırlı değildir.
2. $0 < t < 1$ için $\log x + 1 > t$'nin de çözümleri vardır: $x > e^{t-1}$. Demek ki ölçü $e^{-1-t} + 1 - e^{t-1}$'dir.
3. $\frac6e$. $3$ çarpanı uzaklığı çarpar ve $5$ sabitinin önemi yoktur.
:::

::: answer chk:hbm-space
1. $8 = 2^3$'tür, dolayısıyla en çok $3 \cdot 2^n$ kadar.
2. @eq:hbm-any-constant eşitsizliğinin sağ tarafı, $2$ çarpanı olmadan, $c$ sabitinin sonucudur. Bu, en iyi $c$ için de geçerlidir.
3. Evet. Bir dyadik aralık $[0, \infty)$'un ya da $(-\infty, 0)$'ın içindedir. Demek ki onun üzerinde fonksiyon $\log |x|$ ya da $0$'dır.
:::

::: answer chk:hbm-john-nirenberg
1. $\frac{\alpha}{2e} > 1$ ise, yani $\alpha > 2e = 5.44$ için sağ taraf $1$'in altındadır.
2. $R = R_j$ için @eq:hbm-jn-measure içinde. İspat ilk adımı $R_j$ küplerinde yineler ve bunun için $F$ fonksiyonu $\mathcal{D}(Q)$'daki bütün küpler üzerinden bir supremumdur.
3. $x = e^{-1-s}$ ile ya da $\int_0^1 \log^2 x \, dx = 2$'den ortalama $2 - 2 + 1 = 1$'dir. Bu, Hölder eşitsizliğinin söylediği gibi, $(\frac2e)^2 = 0.541$'den büyüktür.
:::

::: answer chk:hbm-singular
1. $T$, $L^2$ üzerinde sınırlı bir operatördür ve $f 1_{Q^*} \in L^2$'dir, çünkü $f$ sınırlıdır ve $Q^*$'ın ölçüsü sonludur.
2. Koşul 3, @eq:hbm-far-part eşitsizliğini verir: @eq:hbm-local içindeki yakınsaklığı ve 3. maddede uzak parçanın sınırını. Koşul 1, @eq:hbm-constant içindeki sonlu sabiti ve 2. maddedeki son integralin yakınsaklığını verir.
3. $Q = [-r, r]$ olsun, böylece $Q^* = [-2r, 2r]$'dir. $F_Q$'nun birinci terimi $\frac1\pi \log \frac{2r + x}{2r - x}$'tir. İkincisi $\frac1\pi \int_{2r}^\infty \big( \frac{1}{x - y} + \frac{1}{x + y} \big) \, dy = - \frac1\pi \log \frac{2r + x}{2r - x}$'tir. Demek ki $F_Q = 0$'dır ve $H1$ sabitlerin sınıfıdır.
:::

::: answer chk:hbm-sharp
1. $r \ne 0$ için $Q_r = \{ry : y \in Q\}$ olsun. $rx$'i içeren küpler, $x \in Q$ olan $Q_r$ küpleridir ve $f$'nin $Q_r$ üzerindeki ortalama salınımı $Q$ üzerindekidir. Demek ki $f^\#$'nin $\{x \ne 0\}$ üzerinde tek bir değeri vardır. $\lVert f^\# \rVert_\infty = \lVert f \rVert_{\mathrm{BMO}}$ olduğundan bu değer $\lVert f \rVert_{\mathrm{BMO}}$'dur. $f$ fonksiyonu hiçbir $L^{p_0}(\mathbb{R})$'de değildir ve @eq:hbm-fefferman-stein eşitsizliğinin sağ tarafı sonsuzdur.
2. $|f_{Q_j'}| \le \alpha$'da. $|f|$'nin $Q_j$'nin kendisi üzerindeki ortalaması $\alpha$'nın üstündedir ve neredeyse $2^n \alpha$ olabilir. O zaman $R$ üzerinde $2 \alpha$'nın üstündeki bir ortalama, $|f - f_{Q_j}|$'nin ortalaması için hiçbir alt sınır vermez.
3. @eq:hbm-bounded gereğince varsayımlar $A_2 = A_\infty = 1$ ile sağlanır. Sınır $\lVert f \rVert_p \le C \lVert f \rVert_p$'dir ve yeni bir şey söylemez.
:::

::: answer chk:hbm-carleson
1. Hiçbir $a$ için. $a \le -1$ ise her çadırın ölçüsü sonsuzdur. $a > -1$ ise $(y, t) \mapsto (ry, rt)$ değişken değiştirmesi, $B_r$ üzerindeki çadırın ölçüsünün $c \, r^{n + a + 1}$ olduğunu gösterir. Bu, büyük $r$ için en çok $C r^n$ değildir.
2. $R_1 < \infty$ olsun diye $t$'nin $E$ üzerindeki sınırı için ve $E$'nin her noktası bir adımda çıkarılsın diye $t_k \to 0$ için.
3. Hayır. $|x| < 1$ için $f(x) = |x|^{-n/4}$, başka yerde $f = 0$ olsun. O zaman $f \in L^2$'dir. Ölçü bir Carleson ölçüsü olsaydı $f$, karşıt gereğince BMO'da, dolayısıyla her küpün $L^4$'ünde olurdu. Ama $\int_{|x| < 1} |x|^{-n} \, dx = \infty$'dur.
:::

::: answer chk:hbm-paraproduct
1. $\int \psi \, dx = 0$, yani $\hat\psi(0) = 0$.
2. $\Delta_j b \cdot \Delta_{j+i} f$'nin frekansları, @fig:hbm-paraproduct resminin sağındaki gibi, $0$ çevresinde bir yuvarı doldurur. Bir $\xi$ noktası bu yuvarların sonsuz tanesinin içindedir, dolayısıyla $5$ gibi bir çarpan yoktur.
3. İkisi de öyledir. $\operatorname{sgn} \in \mathrm{BMO}$ olduğundan birincisini @thm:hbm-paraproduct verir. $\operatorname{sgn}$ sınırlı olduğundan $\Pi_f b$ tanımlıdır ve ikincisini @prop:hbm-product önermesinden sonraki sınır verir.
:::

::: answer chk:hbm-commutator
1. $b f - b f = 0$'dır. Birim dönüşüm, çekirdeği $0$ olan bir Calderón-Zygmund operatörüdür ve @eq:hbm-commutator-sharp eşitsizliği $0 \le \dots$ der, bu da doğrudur.
2. @thm:hbm-fefferman-stein, $[b, T] f$'nin $p_0 \le p$ olan bir $L^{p_0}$'da olmasını gerektirir. Sınırlı $b$ için bunu $T$'nin sınırlarından biliyoruz.
3. $b \in \mathrm{VMO}$ için $(0, r)$ üzerindeki ortalama salınım $r \to 0$ iken $0$'a yakınsar. $\log |x|$ için ise @eq:hbm-log-scaling gereğince bütün $r$'lerde $\frac2e$'dir.
:::

::: answer chk:hbm-computing
1. $s = 2$ için blokların ortalama salınımları $0$ ve $\frac12$'dir. $s = 4$ için ortalama $\frac14$, ortalama salınım $\frac14 (3 \cdot \frac14 + \frac34) = \frac38$'dir. Sonuç $\frac12$'dir.
2. $A_m \to \infty$'dur. İlk iki hücrenin ortalamaları $2 \cdot 2^{m/2}$ ve $2 (\sqrt2 - 1) 2^{m/2}$'dir. Farklarının yarısı $(2 - \sqrt2) \, 2^{m/2}$'dir. Demek ki $A_m$ en az bu sayıdır ve $f$, $\mathrm{BMO}_d$'de değildir.
3. $\Delta_{<j-2} b$ onu içerdiğinden $\Pi_f b$'de ve $R(b, f)$'de, ortalamaların çarpımında. $\Pi_b f$'de değildir.
:::

## Alıştırmalar

::: solution exr:hbm-half-space
$f_Q = \theta$'dır. $Q$'nun $\theta$ payı üzerinde ortalamadan uzaklık $1 - \theta$, $1 - \theta$ payı üzerinde $\theta$'dır. Toplam $2 \theta (1 - \theta) \le \frac12$'dir ve $\theta = \frac12$ için eşitlik vardır. Merkezi $0$ olan küpler için $\theta = \frac12$'dir. Demek ki $\lVert f \rVert_{\mathrm{BMO}} = \frac12$'dir.
:::

::: solution exr:hbm-dilation
$Q_r = \{ry : y \in Q\}$ olsun. $y = rx$ değişken değiştirmesi $g_Q = f_{Q_r}$ verir ve $|g - g_Q|$'nun $Q$ üzerindeki ortalaması $|f - f_{Q_r}|$'nin $Q_r$ üzerindeki ortalamasıdır. $Q$ bütün küpleri dolaşırsa $Q_r$ de dolaşır. $L^p$'de $\lVert g \rVert_p = r^{-n/p} \lVert f \rVert_p$'dir. Demek ki BMO, bir ölçek değişikliği altında $L^\infty$ gibi davranır.
:::

::: solution exr:hbm-linear
Uzunluğu $r$ olan bir aralık üzerinde ortalama merkezdeki değerdir ve ortalama salınım $\frac2r \int_0^{r/2} s \, ds = \frac r4$'tür. Bunun bir sınırı yoktur, dolayısıyla $f \notin \mathrm{BMO}(\mathbb{R})$'dir.
:::

::: solution exr:hbm-bounded
$c = \frac{a + b}{2}$ olsun. $m = f_Q$ ortalaması, $(f - m)^2$'nin $Q$ üzerindeki ortalamasını en küçük yapan sabittir. Cauchy-Schwarz eşitsizliği gereğince
$$ \Big( \frac{1}{|Q|} \int_Q |f - f_Q| \, dx \Big)^2 \le \frac{1}{|Q|} \int_Q (f - f_Q)^2 \, dx \le \frac{1}{|Q|} \int_Q (f - c)^2 \, dx \le \Big( \frac{b - a}{2} \Big)^2 . $$
$b = -a = \lVert f \rVert_\infty$ ile ikinci iddiayı elde ederiz. $\operatorname{sgn}$ ve $Q = [-1, 1]$ için ortalama $0$, ortalama salınım $1 = \lVert \operatorname{sgn} \rVert_\infty$'dur.
:::

::: solution exr:hbm-absolute
$\big| |f| - |f_Q| \big| \le |f - f_Q|$ olduğundan $|f|$ ve $c = |f_Q|$ için @eq:hbm-any-constant sınırı verir. $f(x) = \operatorname{sgn}(x) \log |x|$ olsun. O zaman $|f| = \big| \log |x| \big|$, birinci iddia gereğince BMO'dadır. $r < 1$ olan $[-r, r]$ üzerinde, $f$ tek fonksiyon olduğundan, $f$'nin ortalaması $0$'dır. $|f|$'nin ortalaması $\frac1r \int_0^r \log \frac1x \, dx = 1 + \log \frac1r$'dir ve bunun bir sınırı yoktur.
:::

::: solution exr:hbm-max
$\max(f, g) = \frac12 (f + g + |f - g|)$'dir. @exr:hbm-absolute gereğince $\lVert \, |f - g| \, \rVert_{\mathrm{BMO}} \le 2 \lVert f - g \rVert_{\mathrm{BMO}} \le 2 \lVert f \rVert_{\mathrm{BMO}} + 2 \lVert g \rVert_{\mathrm{BMO}}$'dur. Üçgen eşitsizliği $\frac12 (1 + 2) = \frac32$ çarpanını verir.
:::

::: solution exr:hbm-drift
$k \ge 0$, $\log_2 \frac{\ell(R)}{\ell(Q)}$'nun tam kısmı olsun. Her koordinatta, daha uzun bir aralığın içindeki bir aralık onun içinde, uzun olanın uzunluğunu aşmayan her uzunluğa büyüyebilir. Demek ki $\ell(Q_i) = 2^i \ell(Q)$ olan $Q = Q_0 \subset Q_1 \subset \dots \subset Q_k \subseteq R$ küpleri vardır. Her adım için @prop:hbm-equivalent önermesinin 3. maddesi gereğince $|f_{Q_{i-1}} - f_{Q_i}| \le 2^n \lVert f \rVert_{\mathrm{BMO}}$'dur. $\ell(R) < 2 \ell(Q_k)$ olduğundan $Q_k$'den $R$'ye son adımın sınırı da aynıdır. Toplam $2^n (k + 1) \lVert f \rVert_{\mathrm{BMO}}$'dur.

$f = \log |x|$, $R = [-1, 1]^n$ ve $r < 1$ ile $Q = rR$ olsun. O zaman $f_R - f_Q = \log \frac1r = \log 2 \cdot \log_2 \frac{\ell(R)}{\ell(Q)}$'dur.
:::

::: solution exr:hbm-complete
$Q_0$, merkezi $0$ ve kenarı $1$ olan küp olsun ve $Q_N = 2^N Q_0$ olsun. $f_1, f_2, \dots$'nin sınıfları bir Cauchy dizisi olsun. Bütün $k$'ler için $(f_k)_{Q_0} = 0$ olacak biçimde sabitler çıkarın. @eq:hbm-drift gereğince $f_k - f_l$'nin $Q_N$ üzerindeki ortalaması en çok $2^n N \lVert f_k - f_l \rVert_{\mathrm{BMO}}$'dur, dolayısıyla
$$ \frac{1}{|Q_N|} \int_{Q_N} |f_k - f_l| \, dx \le (1 + 2^n N) \, \lVert f_k - f_l \rVert_{\mathrm{BMO}} . $$
Buradan, @thm:lsp-riesz-fischer gereğince, $(f_k)$ her $N$ için $L^1(Q_N)$'de yakınsar. Farklı $N$'ler için limitler daha küçük küp üzerinde hemen her yerde çakışır. Demek ki öyle tek bir $f \in L^1_{\mathrm{loc}}$ vardır ki her $Q$ küpü için $L^1(Q)$'da $f_k \to f$'dir.

$\varepsilon > 0$ olsun ve $k, l \ge K$ için $\lVert f_k - f_l \rVert_{\mathrm{BMO}} \le \varepsilon$ olsun. Sabit tutulan bir küp için, $l \to \infty$ iken $f_k - f_l$'nin ortalama salınımı $f_k - f$'ninkine yakınsar. Demek ki $k \ge K$ için $\lVert f_k - f \rVert_{\mathrm{BMO}} \le \varepsilon$'dur. Bu yüzden $f = f_K - (f_K - f) \in \mathrm{BMO}$ ve $f_k \to f$'dir.
:::

::: solution exr:hbm-growth
$Q_0$ son çözümdeki gibi olsun. @eq:hbm-drift gereğince $|f|$'nin $2^{j+1} Q_0$ üzerindeki ortalaması $j \ge 0$ için en çok $|f_{Q_0}| + (1 + 2^n (j + 1)) \lVert f \rVert_{\mathrm{BMO}} \le C (j + 1)$'dir. $2^{j+1} Q_0 \setminus 2^j Q_0$ üzerinde $|x| \ge 2^{j-1}$'dir. Demek ki orada $(1 + |x|)^n \ge 2^{(j-1)n}$ ve bir $c > 0$ ile $\log(2 + |x|) \ge c \, (j + 1)$'dir. Bu küme üzerindeki integral en çok şudur:
$$ C (j + 1) \, 2^{(j+1)n} \cdot 2^{-(j-1)n} (c (j + 1))^{-s} = C' (j + 1)^{1-s} , $$
ve $j$ üzerinden toplam $s > 2$ için yakınsar. $f$ yerel integrallenebilir olduğundan $Q_0$ üzerinde integral sonludur.

$s = 2$ ve $f = \log |x|$ olsun. $|x| \ge 2$ için $1 + |x| \le 2|x|$ ve $\log(2 + |x|) \le \log |x|^2 = 2 \log |x|$'tir. Demek ki $|x| \ge 2$ üzerindeki integral en az $c \int_2^\infty \frac{dr}{r \log r} = \infty$'dur.

$a > 0$ ile $f = |x|^a$ ve $s = 3$ için integral sonsuzdur. Demek ki $f \notin \mathrm{BMO}$'dur.
:::

::: solution exr:hbm-polynomial
Karmaşık sıfırlarla $P(x) = c \prod_{i=1}^d (x - z_i)$ yazın. O zaman $\log |P| = \log |c| + \sum_i \log |x - z_i|$'dir, dolayısıyla $z = \alpha + i \beta$ için $\log |x - z|$'nin yarı normunu sınırlamak yeter. Bir öteleme $\alpha = 0$ yapar. $\beta = 0$ için fonksiyon $\log |x|$'tir. $\beta \ne 0$ için $x \mapsto \beta x$ genleşmesi $\log |\beta| + \log |x - i|$ verir. Demek ki $z = i$ alabiliriz ve
$$ \log |x - i| = \tfrac12 \log (1 + x^2) = \max(\log |x|, 0) + g(x) , \qquad 0 \le g(x) \le \tfrac12 \log 2 . $$
$|x| \le 1$ için $g = \frac12 \log (1 + x^2)$, $|x| > 1$ için $g = \frac12 \log (1 + x^{-2})$'dir. $\varphi(s) = \max(\operatorname{Re} s, 0)$ ile @eq:hbm-lipschitz gereğince birinci terimin yarı normu en çok $2 \lVert \log |x| \, \rVert_{\mathrm{BMO}}$'dur. @exr:hbm-bounded gereğince $g$'ninki en çok $\frac14 \log 2$'dir. $d$ tane sınırı toplayın.
:::

::: solution exr:hbm-distance
*Madde 1.* Sınırlı bir $g$ için $\lVert f - g \rVert_{\mathrm{BMO}} < \frac{1}{2^n e \, c}$ olduğunu varsayalım. @cor:hbm-lp-norms sonucunun 2. maddesi gereğince $e^{c|f - g|}$ her küp üzerinde integrallenebilirdir. Yarı norm $0$ ise $f - g$ sabittir ve bu yine doğrudur. $e^{c|f|} \le e^{c \lVert g \rVert_\infty} e^{c|f - g|}$ olduğundan $e^{c|f|}$ fonksiyonu her küp üzerinde integrallenebilirdir. Bu bir çelişkidir.

*Madde 2.* $0$'ın yakınında $e^{c|f|} = |x|^{-c}$'dir ve $0$'dan uzakta fonksiyon sınırlı kümeler üzerinde sınırlıdır. Demek ki ancak ve ancak $c < n$ ise her küp üzerinde integrallenebilirdir (@prop:cvar-power-integrable). $c = n$ ile 1. madde, her sınırlı fonksiyonun $\log |x|$'e BMO'daki uzaklığının en az $\frac{1}{2^n e n}$ olduğunu söyler. Demek ki $\log |x|$, $L^\infty$'un kapanışında değildir.

Garnett ve Jones her $f \in \mathrm{BMO}$ için bir karşıt ispatladılar. $c_0$, $e^{c|f - f_Q|}$'nun bütün küpler üzerindeki ortalamalarının ortak bir sınırı olan $c$'lerin supremumu olsun. O zaman $f$'nin $L^\infty$'a uzaklığı en çok $\frac{1}{c_0}$'ın bir sabit katıdır [@garnettjones1978].
:::

::: solution exr:hbm-dyadic
*Madde 1.* Bir dyadik aralık $[0, \infty)$'un ya da $(-\infty, 0)$'ın içindedir. Birinci durumda onun üzerinde $f = \log |x|$, ikincisinde $f = 0$'dır. Demek ki ortalama salınımı en çok $\lVert \log |x| \, \rVert_{\mathrm{BMO}}$'dur. @eq:hbm-cut gereğince $f \notin \mathrm{BMO}$'dur.

*Madde 2.* $Q$ bir küp olsun. @lem:hmx-shifted-grids gereğince $Q \subseteq Q'$ ve $\ell(Q') \le 6 \ell(Q)$ olan $\tau$ ve $Q' \in \mathcal{D}^\tau$ vardır. Demek ki
$$ \frac{1}{|Q|} \int_Q |f - f_{Q'}| \, dx \le \frac{|Q'|}{|Q|} \cdot \frac{1}{|Q'|} \int_{Q'} |f - f_{Q'}| \, dx \le 6^n \lVert f \rVert_\tau . $$
Şimdi @eq:hbm-any-constant eşitsizliğini kullanın. Demek ki $2^n$ ızgara için yarı normlar sonluysa $f$ BMO'dadır.
:::

::: solution exr:hbm-commutator-converse
$h \in L^1(\mathbb{R})$ sınırlı bir kümenin dışında $0$ olsun. $h$ ve $yh$ için @cor:hht-pointwise sonucunun 2. maddesi gereğince, @eq:hbm-commutator-x içindeki gibi, hemen her $x$ için $x \, Hh(x) - H(yh)(x) = \frac1\pi \int h \, dy$ elde ederiz. Bunu $h = 1_I$ ve $h = b 1_I$ için kullanırız. Hemen her $x \in I$ için
$$ x \, S(1_I) - S(y 1_I) = b(x) \big( x \, H1_I - H(y 1_I) \big) - \big( x \, H(b 1_I) - H(y b 1_I) \big) = \frac1\pi \Big( b(x) \, \ell - \int_I b \, dy \Big) . $$
Bu, @eq:hbm-converse eşitliğidir.

$I$ üzerinde mutlak değerlerin integralini alırız. Cauchy-Schwarz eşitsizliği ve $S$'nin sınırı gereğince
$$ \frac\ell\pi \int_I |b - b_I| \, dx \le \lVert x 1_I \rVert_2 \, \lVert S(1_I) \rVert_2 + \ell^{1/2} \lVert S(y 1_I) \rVert_2 \le 2 B_0 \ell^{1/2} \Big( \frac{\ell^3}{12} \Big)^{1/2} = \frac{B_0 \ell^2}{\sqrt3} . $$
Demek ki $I$ üzerindeki ortalama salınım en çok $\frac{\pi}{\sqrt3} B_0$'dır. Merkezi başka olan bir aralık için $b$'yi öteleriz. $H$ operatörü ötelemelerle değişmelidir, dolayısıyla ötelenmiş fonksiyon varsayımı aynı $B_0$ ile sağlar.
:::

::: solution exr:hbm-maximal
$Mf = M|f|$ ve $\lVert \, |f| \, \rVert_{\mathrm{BMO}} \le 2 \lVert f \rVert_{\mathrm{BMO}}$ olduğundan $f \ge 0$ olduğunu varsayabiliriz. $B \subseteq B'$ yuvarlar ya da küplerse @prop:hbm-equivalent önermesinin 2. maddesi gereğince $|f_B - f_{B'}| \le C \frac{|B'|}{|B|} \lVert f \rVert_{\mathrm{BMO}}$'dur.

*Sonlu değerler.* $r \ge 1$ ve $x \in \mathbb{R}^n$ olsun. $B_r(x) \subseteq B_{r + |x - x_0|}(x_0)$ olduğundan $f$'nin $B_r(x)$ üzerindeki ortalaması en çok $(1 + |x - x_0|)^n Mf(x_0)$'dır. Şimdi $R > 0$ ve $|x| < R$ olsun. $r < 1$ için ortalama en çok $M(f 1_{B_{R+1}(0)})(x)$'tir ve bu, @thm:ldiff-maximal-inequality zayıf sınırı gereğince böyle hemen her $x$ için sonludur. Demek ki hemen her yerde $Mf < \infty$'dur.

Şimdi $Q$ bir küp, $\ell = \ell(Q)$ ve $c = \inf_Q Mf < \infty$ olsun. $M_1 f$, $r \le \ell$ yarıçapları üzerinden, $M_2 f$, $r > \ell$ üzerinden supremum olsun. Demek ki $Mf = \max(M_1 f, M_2 f)$'dir.

*Büyük yuvarlar.* $x, x' \in Q$ ve $r > \ell$ olsun. O zaman $B_r(x) \subseteq B_{r + \sqrt n \ell}(x')$'dür ve ölçülerin oranı en çok $(1 + \sqrt n)^n$'dir. Demek ki $B_r(x)$ üzerindeki ortalama en çok $Mf(x') + C \lVert f \rVert_{\mathrm{BMO}}$'dur. Buradan $M_2 f(x) \le c + C \lVert f \rVert_{\mathrm{BMO}}$'dur.

*Küçük yuvarlar.* $g = (f - f_{3Q}) 1_{3Q}$ olsun. $r \le \ell$ ve $x \in Q$ için $B_r(x) \subseteq 3Q$'dur, dolayısıyla $M_1 f(x) \le f_{3Q} + Mg(x)$'tir. $3Q$ küpü her $x' \in Q$ için $B_{2 \sqrt n \ell}(x')$'nün içindedir. Demek ki $f_{3Q} \le Mf(x') + C \lVert f \rVert_{\mathrm{BMO}}$ ve $f_{3Q} \le c + C \lVert f \rVert_{\mathrm{BMO}}$'dur.

Birlikte, $Q$ üzerinde $c \le Mf \le c + C \lVert f \rVert_{\mathrm{BMO}} + Mg$'dir. @prop:ldiff-maximal-lp ve $p = 2$ ile @cor:hbm-lp-norms gereğince
$$ \frac{1}{|Q|} \int_Q |Mf - c| \, dx \le C \lVert f \rVert_{\mathrm{BMO}} + C' |Q|^{-1/2} \lVert g \rVert_2 \le C'' \lVert f \rVert_{\mathrm{BMO}} . $$
Demek ki $Mf$ yerel integrallenebilirdir ve @eq:hbm-any-constant iddiayı verir.
:::

::: solution exr:hbm-compact-converse
$S$, $[b, H]$'nin $L^2(\mathbb{R})$'ye genişlemesi, $z_k$, $I_k$'nin merkezi olsun ve şöyle olsun:
$$ f_k = |I_k|^{-1/2} 1_{I_k} , \qquad g_k(y) = \frac{y - z_k}{|I_k|} \, f_k(y) . $$
O zaman $\lVert f_k \rVert_2 = 1$ ve $\lVert g_k \rVert_2 = \frac{1}{\sqrt{12}}$'dir. Bir ötelemeden sonra @eq:hbm-converse, $x$ ve $y$ yerine $x - z_k$ ve $y - z_k$ ile, $I_k$ için geçerlidir. Onu $|I_k|$'ye böleriz. Demek ki $I_k$ üzerinde
$$ |b - b_{I_k}| \le \pi |I_k|^{1/2} \big( \tfrac12 |S f_k| + |S g_k| \big) . $$
Cauchy-Schwarz eşitsizliği ortalama salınım için şunu verir:
$$ \frac{1}{|I_k|} \int_{I_k} |b - b_{I_k}| \, dx \le \pi \big( \tfrac12 \lVert S f_k \rVert_2 + \lVert S g_k \rVert_2 \big) . $$

$f_k$ ve $g_k$'nin $0$'a zayıf yakınsadığını gösteririz. $\varphi \in L^2(\mathbb{R})$ olsun. $|I_k| \to 0$ ise ya da uzunlukları sınırlı aralıklar sonsuza gidiyorsa $|\langle f_k, \varphi \rangle| \le \lVert \varphi 1_{I_k} \rVert_2 \to 0$'dır. Birinci durumda bu, $|\varphi|^2$'nin integralinin mutlak sürekliliğidir. İkinci durumda yakınsama şundan ötürü geçerlidir: bu integralin $(-R, R)$'nin dışındaki parçası $R \to \infty$ iken $0$'a yakınsar. $|I_k| \to \infty$ ise $\varphi \in L^1 \cap L^2$ için $|\langle f_k, \varphi \rangle| \le |I_k|^{-1/2} \lVert \varphi \rVert_1 \to 0$'dır. Böyle fonksiyonlar $L^2$'de yoğundur ve $\lVert f_k \rVert_2 = 1$'dir, dolayısıyla bütün $\varphi$'ler için limit $0$'dır. $|g_k| \le f_k$ olduğundan aynı ispat $g_k$ için de işler.

Kompakt bir operatör zayıf yakınsak dizileri yakınsak dizilere götürür (@prop:fred-weak-to-norm). Demek ki $\lVert S f_k \rVert_2 \to 0$ ve $\lVert S g_k \rVert_2 \to 0$'dır ve ortalama salınım için son sınır iddiayı verir.
:::

::: solution exr:hbm-small-cubes
*Yaklaşımdan küçük küplere.* $g$ düzgün sürekli olsun. $\ell(Q) \le a$ olan bir küp üzerinde ortalama salınımı en çok $\sup \{ |g(x) - g(y)| : |x - y| \le \sqrt n \, a \}$'dır ve bu, $a \to 0$ iken $0$'a yakınsar. Demek ki $\eta(a) \le \lVert f - g \rVert_{\mathrm{BMO}} + o(1)$'dir. $g$'yi $f$'ye yakın seçin.

*Küçük küplerden yaklaşıma.* $\varphi \ge 0$, $C_c^\infty$'da, $[-\frac12, \frac12]^n$'nin dışında $0$ ve integrali $1$ olsun. $\varphi_\varepsilon(x) = \varepsilon^{-n} \varphi(\frac x\varepsilon)$ ve $f_\varepsilon = f * \varphi_\varepsilon$ olsun. Bu fonksiyon BMO'dadır, çünkü $f$'nin ötelenmişlerinin bir ortalamasıdır ve yarı normu en çok $\lVert f \rVert_{\mathrm{BMO}}$'dur. $P$, merkezi $x$ ve kenarı $\varepsilon$ olan küp olsun. $\int \nabla \varphi_\varepsilon = 0$ olduğundan
$$ |\nabla f_\varepsilon(x)| = \Big| \int_P \nabla \varphi_\varepsilon(x - y) \, (f(y) - f_P) \, dy \Big| \le \frac C\varepsilon \lVert f \rVert_{\mathrm{BMO}} . $$
Demek ki $f_\varepsilon$ düzgün süreklidir. $\lVert f - f_\varepsilon \rVert_{\mathrm{BMO}} \le C \eta(3 \varepsilon)$ olduğunu gösteririz.

$\ell(Q) \le \varepsilon$ olsun. $f_\varepsilon$'un $Q$ üzerindeki ortalama salınımı, en çok $f$'nin $Q$'nun ötelenmişleri üzerindeki ortalama salınımlarının supremumudur. Demek ki $f - f_\varepsilon$'un $Q$ üzerindeki ortalama salınımı en çok $2 \eta(\varepsilon)$'dur.

$\ell(Q) > \varepsilon$ olsun. $Q$'yu, sıfır ölçülü kümeler farkıyla ayrık olan ve toplam ölçüsü en çok $2^n |Q|$ olan, $\varepsilon$ kenarlı $P_i$ küpleriyle örtün. $x \in P_i$ için $f_\varepsilon(x)$'teki $f$ değerleri $3 P_i$'den gelir, dolayısıyla
$$ |f_\varepsilon(x) - f_{3P_i}| \le \int \varphi_\varepsilon(x - y) \, |f(y) - f_{3P_i}| \, dy \le \frac{C}{|3P_i|} \int_{3 P_i} |f - f_{3P_i}| \, dy \le C \eta(3 \varepsilon) . $$
$|f - f_{3P_i}|$'nin $P_i$ üzerindeki ortalaması en çok $3^n \eta(3 \varepsilon)$'dur. Demek ki $|f - f_\varepsilon|$'un $P_i$ üzerindeki integrali en çok $C \eta(3 \varepsilon) |P_i|$'dir. $i$ üzerinden toplam, $|f - f_\varepsilon|$'un $Q$ üzerindeki ortalamasının en çok $2^n C \eta(3 \varepsilon)$ olduğunu gösterir. Şimdi $c = 0$ ile @eq:hbm-any-constant eşitsizliğini kullanın.
:::

::: solution exr:hbm-compute-levels
Rastgele değerlerin tek bir seçimi için (bkz. `TestHilbertLevels`) program $0.8377$ dyadik yarı normunu ve şunları bulur:

| $\alpha$ | $1$ | $2$ | $3$ | $4$ |
|---|---|---|---|---|
| $\lvert Hf \rvert > \alpha$ olan pay | $0.2605$ | $0.0549$ | $0.0113$ | $0.0023$ |

$A = 0.8377$ ile @eq:hbm-john-nirenberg sınırı yalnızca $\alpha > 2eA = 4.554$ için $1$'in altındadır, dolayısıyla bu $\alpha$'lar hakkında hiçbir şey söylemez. Uzunluğu $1$ olan her adım payı neredeyse $5$'e böler. Nedeni @eq:hbm-sgn içindedir. $f$'nin $a$ noktasında $2$ kadar sıçradığı yerde $Hf$ fonksiyonu, işaret farkıyla, $\frac2\pi \log |x - a|$ artı sınırlı bir fonksiyon gibi davranır. Demek ki $|x - a| < c e^{-\pi \alpha / 2}$ için $|Hf| > \alpha$'dır. Bu, her adım için bir $e^{-\pi/2} = 0.208$ çarpanıdır.
:::

::: solution exr:hbm-lean
İspat, @prop:hbm-equivalent önermesinin 1. maddesinin ispatıdır.

```lean
import Mathlib.MeasureTheory.Integral.Average

open MeasureTheory

theorem osc_le {α : Type*} [MeasurableSpace α] {μ : Measure α} [IsFiniteMeasure μ]
    {f : α → ℝ} (hf : Integrable f μ) (c : ℝ) :
    ∫ x, |f x - ⨍ y, f y ∂μ| ∂μ ≤ 2 * ∫ x, |f x - c| ∂μ := by
  set m := ⨍ y, f y ∂μ with hm
  have e : μ.real Set.univ * (c - m) = ∫ x, (c - f x) ∂μ := by
    have h := measure_smul_average μ f
    rw [integral_sub (integrable_const c) hf, integral_const, ← h]
    simp only [smul_eq_mul, mul_sub, hm]
  have h1 : μ.real Set.univ * |c - m| ≤ ∫ x, |f x - c| ∂μ := by
    calc μ.real Set.univ * |c - m| = |∫ x, (c - f x) ∂μ| := by
          rw [← e, abs_mul, abs_of_nonneg measureReal_nonneg]
      _ ≤ ∫ x, |c - f x| ∂μ := abs_integral_le_integral_abs
      _ = ∫ x, |f x - c| ∂μ := by simp_rw [abs_sub_comm c]
  have hc : Integrable (fun x => |f x - c|) μ := (hf.sub (integrable_const c)).abs
  calc ∫ x, |f x - m| ∂μ ≤ ∫ x, (|f x - c| + |c - m|) ∂μ :=
        integral_mono (hf.sub (integrable_const m)).abs (hc.add (integrable_const _))
          fun x => abs_sub_le (f x) c m
    _ = ∫ x, |f x - c| ∂μ + μ.real Set.univ * |c - m| := by
        rw [integral_add hc (integrable_const _), integral_const, smul_eq_mul]
    _ ≤ 2 * ∫ x, |f x - c| ∂μ := by linarith
```

$\mu \ne 0$ koşulu gerekli değildir. $\mu = 0$ için iki taraf da $0$'dır.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
