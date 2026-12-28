---
title: Çözümler
source: content/N4-ordinary-differential-equations/01-first-order/solutions.md
source_hash: "d954e48a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:foe-models
1. Soğuma ve karışım modelleri doğrusaldır. Dördü de değişkenlerine ayrılabilirdir, çünkü hepsinde $f$ yalnızca duruma bağlıdır. Düşen cisim ve nüfus modelleri doğrusal değildir.
2. $v > v_T$ için integral $\frac{v_T}{2} \ln \frac{v + v_T}{v - v_T}$ olur ve çözüm $v(t) = v_T \coth\big( gt/v_T + c \big)$ biçimindedir. Burada $\coth c = 2$, yani $c = \frac12 \ln 3$. $(0, \infty)$ üzerinde $\coth > 1$ olduğu için hız $v_T$'ye doğru azalır ve ona ulaşmaz.
3. Burada $T - 200 = -190 e^{-kt}$ ve $T(4) = 50$ koşulu $e^{-4k} = 150/190 = 15/19$ verir. Buradan $T(8) = 200 - 190 (15/19)^2 = 200 - 118.4 = 81.6^\circ$ bulunur.
:::

::: answer chk:foe-isoclines
1. Eğimi $c$ olan izoklin $y = t + c$ doğrusudur ve eğimi $1$'dir. Eğimi $1$ olan izoklin $y = t + 1$'dir ve bu doğru boyunca alanın eğimi doğrunun kendi eğimine eşittir. Yani $y = t + 1$, bir doğru olan çözümdür.
2. $\beta(t) = t^2$ için $\beta' = 2t$ ve $f(t, \beta) = t^2 - t^2 = 0$ olur. Böylece $t > 0$ için $\beta' > f(t, \beta)$ ve $\beta$ bir üst çittir. Bir $y = at^2 + bt + c$ çözümü her $t$ için $2at + b = (a - 1)t^2 + bt + c$ olmasını gerektirir. Buradan $a = 1$, $b = 2a = 2$ ve $c = b = 2$ olur. Çözüm $t^2 + 2t + 2$'dir.
3. $y^2 - t$ eğimi, $y^2 < t$ olan yerde, yani $t = y^2$ parabolünün sağında, iki yarısı $y = \pm\sqrt{t}$ arasında negatiftir. Orada çözümler azalır.
:::

::: answer chk:foe-exact
1. Burada $M = y \cos t + 2t$ ve $N = \sin t - 1$ olduğundan $M_y = \cos t = N_t$ olur ve denklem bütün düzlemde tamdır. Bir potansiyel $F = y \sin t + t^2 - y$'dir.
2. Burada $M_y = 1$ ve $N_t = 2$ olduğundan $(N_t - M_y)/M = 1/y$ yalnızca $y$'ye bağlıdır ve @prop:foe-integrating-factor önermesinin 2. durumu $y > 0$ için $\mu = y$ verir. $y^2 + (2ty - y^2 e^y) y' = 0$ denklemi tamdır ve potansiyeli $F = t y^2 - (y^2 - 2y + 2) e^y$'dir.
3. $y \mapsto F(t, y)$ fonksiyonu $-\infty$'dan $\infty$'a artan olduğundan, $F = 1$ düzeyi bütün doğru üzerinde $t$'nin bir fonksiyonunun grafiğidir. Bu grafik $F = 0$ olan orijinden geçmez. Orijinin dışında $N = t^2 + 3y^2 > 0$ olduğundan, kapalı fonksiyon teoremi gereğince bu fonksiyon türevlenebilirdir ve her $t$ için denklemin çözümüdür.
:::

::: answer chk:foe-substitutions
1. $v = y/t$ ile @eq:foe-homogeneous-v denklemi $t v' = 1$ olur, yani $v = \ln|t| + C$ ve $y = t \ln|t| + Ct$. Doğrusal bir denklem olarak $y' - y/t = 1$ denkleminin integrasyon çarpanı $1/t$'dir ve $(y/t)' = 1/t$ aynı cevabı verir.
2. Bu, $n = 3$ olan bir Bernoulli denklemidir, dolayısıyla $w = y^{-2}$ değişkeni $w' - 2w = -2t$ denklemini sağlar.
3. $y = 1$ için iki taraf da sıfırdır. Burada $q_1 + 2 q_2 y_1 = -2 + 2 = 0$ ve $q_2 = 1$ olduğundan @eq:foe-riccati-known denklemi $v' = -1$ olur, $v = C - t$ ve $y = 1 + 1/(C - t)$ bulunur. Denklem $y' = (y - 1)^2$'dir ve bunlar onun değişkenlerine ayırmayla bulunan çözümleridir.
:::

::: answer chk:foe-phase-line
1. Denge noktaları $k\pi$'dir ($k$ bir tam sayı) ve $f'(k\pi) = \cos k\pi = (-1)^k$ olur. Yani $\pi$'nin çift katları kaynak, tek katları çukurdur. Oklar $(0, \pi)$ üzerinde yukarı, $(\pi, 2\pi)$ üzerinde aşağı bakar ve desen $2\pi$ periyodu ile tekrarlanır.
2. Denge noktaları $0$ ve $1$'dir. $1$'de $f'(1) = -1$ olur, yani çukurdur. $0$'da $f'(0) = 0$ olur ve test sonuç vermez. $0$'ın yakınında iki yanında da $f = y^2(1 - y) > 0$ olduğundan, $0$'ın altındaki çözümler artarak $0$'a yakınsar, $0$'ın üstündeki çözümler yukarı çıkıp uzaklaşır: $0$ yarı kararlıdır.
3. Hayır. $0.1$ değeri $0.2$ kaynağının altındadır, bu yüzden nüfus azalır ve sonlu zamanda $0$'a ulaşır.
:::

::: answer chk:foe-bifurcations
1. Denge noktaları $y^2 - 2y + r = 0$ denklemini çözer, yani $y = 1 \pm \sqrt{1 - r}$. $r < 1$ için iki tane vardır: $1 - \sqrt{1 - r}$ çukur, $1 + \sqrt{1 - r}$ kaynaktır. $r > 1$ için hiç yoktur ve bütün oklar yukarı bakar. Tek çatallanma değeri $r = 1$'dir ve bu bir eyer-düğüm çatallanmasıdır.
2. Denge noktaları $r > 0$ için $y = \ln r$'dir, $r \le 0$ için yoktur. Dolayısıyla $r = 0$ bir çatallanma değeridir. Ama bu, düzlemin bir noktasında eyer-düğüm çatallanması değildir: $f_y = -e^y$ hiçbir zaman sıfır olmaz ve $r$ azalarak $0$'a yaklaşırken tek çukur olan $\ln r$, bir kaynakla buluşmak yerine $-\infty$'a ıraksar.
3. $r = 1$ için denge noktaları $-1$, $0$ ve $1$'dir ve $0$ bir kaynaktır. $-0.1$ değeri $f < 0$ olan $(-1, 0)$ aralığındadır, dolayısıyla $y(t) \to -1$.
:::

::: answer chk:foe-numerics
1. Burada $s_1 = 0$, $s_2 = s_3 = 1$ ve $s_4 = 2$ olduğundan $y_1 = \tfrac16 (0 + 2 + 2 + 2) = 1 = 1^2$ olur. Sağ taraf yalnızca $t$'ye bağlıdır, dolayısıyla adım Simpson kuralıdır ve bu kural derecesi en çok $3$ olan polinomlar için kesindir.
2. Çarpan $1 - h + h^2/2 - h^3/6 + h^4/24$'tür, yani $e^{-h}$'nin $4$. dereceden Taylor polinomudur. Her $h$ için pozitiftir ve ancak ve ancak $0 < h < 2.785$ ise $1$'den küçüktür. Daha büyük $h$ için çözüm azalırken hesaplanan değerler büyür.
3. Mertebesi $4$ olan bir yöntemde ikinci çalıştırmanın hatası birincinin hatasının yaklaşık $1/16$'sıdır. Bu yüzden $0.0001$ farkı, ikinci çalıştırmanın hatasının yaklaşık $15$ katıdır. $2.4513$ değerinin hatası yaklaşık $0.0001/15 \approx 7 \cdot 10^{-6}$'dır.
:::

## Alıştırmalar

::: solution exr:foe-classify
1. Riccati, $q_0 = t^2$, $q_1 = 0$ ve $q_2 = 1$ ile.
2. Doğrusal.
3. Değişkenlerine ayrılabilir, çünkü $y' = t(y + y^3)$; ayrıca $n = 3$ ile Bernoulli.
4. Tam, çünkü $M_y = 1 = N_t$; ayrıca doğrusal, çünkü $y' = -(y + 2t)/(t + 1)$. Bir potansiyel $F = ty + t^2 + y$'dir.
5. Homojen, çünkü sağ taraf $v = y/t$ ile $(1 + v)/(1 - v)$'dir.

Denklem 2 için integrasyon çarpanı $(100 + t)^4$'tür ve $\big( (100 + t)^4 x \big)' = (100 + t)^4$ olur. Dolayısıyla $(100 + t)^4 x = (100 + t)^5/5 + C$ ve $x(0) = 0$ koşulu $C = -100^5/5$ verir:
$$ x(t) = \frac{100 + t}{5} - \frac{100^5}{5 (100 + t)^4} . $$
$x/(100 + t)$ derişimi, girişteki derişim olan $\tfrac15$'e yakınsar.
:::

::: solution exr:foe-isoclines-linear
Eğimi $c$ olan izoklin $y = t - c$ doğrusudur. Eğimi $1$ olan izoklin $y = t - 1$'dir, eğimi $1$ olan bir doğrudur, yani bir çözümdür. Bu doğrunun üstünde eğim $1$'den küçüktür, altında $1$'den büyüktür, dolayısıyla çözümler ona iki yandan yaklaşır. Formül $y = t - 1 + Ce^{-t}$ verir ve doğrudan farkı olan $Ce^{-t}$, $0$'a yakınsar.
:::

::: solution exr:foe-sine
$[-2\pi, 2\pi]$ içindeki denge noktaları $-2\pi, -\pi, 0, \pi, 2\pi$'dir. $f'(k\pi) = (-1)^k$ olduğundan $\pm\pi$ noktaları çukur, $0, \pm 2\pi$ noktaları kaynaktır. $y(0) = 1$ olan çözüm $\pi$'ye doğru artar. $y(0) = 3$ olan çözüm de $\pi$'ye doğru artar, çünkü $3 < \pi$. $y(0) = -4$ için $-2\pi < -4 < -\pi$ ve $\sin(-4) > 0$ olduğundan çözüm $-\pi$'ye doğru artar.
:::

::: solution exr:foe-cooling
$t$, gece yarısından itibaren saat olsun. O zaman $T - 20 = 10 e^{-kt}$ ve $T(1) = 28$ koşulu $e^{-k} = 0.8$ verir, yani $k = \ln 1.25 = 0.2231$. $37^\circ$ sıcaklığı $10 e^{-kt} = 17$ demektir, dolayısıyla $t = -\ln 1.7/k = -2.38$. Ölüm gece yarısından yaklaşık $2$ saat $23$ dakika önce, yaklaşık $21{:}37$'de gerçekleşmiştir.
:::

::: solution exr:foe-solve-exact
Burada $M_y = e^{ty} + ty e^{ty} = N_t$ olduğundan denklem bütün düzlemde tamdır. $(t_0, y_0) = (0, 0)$ ile @eq:foe-rectangle-potential şunu verir:
$$ F(t, y) = \int_0^t 2s \, ds + \int_0^y \big( t e^{ts} + 2s \big) ds = t^2 + e^{ty} - 1 + y^2 . $$
$y(0) = 1$ olan çözüm $e^{ty} + t^2 + y^2 = 2$ denklemini sağlar. $N = t e^{ty} + 2y \ne 0$ olduğu sürece $t$'nin bir fonksiyonudur. Düzey eğrisi üzerinde $N = 0$ olan iki nokta $(\pm 1.0936, \mp 0.3663)$ noktalarıdır; bunlar $F = 2$ ve $N = 0$ denklemlerine Newton yöntemi uygulanarak bulunur. Demek ki çözüm $(-1.0936, 1.0936)$ üzerinde vardır ve teğeti iki uçta da düşey olur. Düzey kümesi kapalı bir eğridir, çünkü üzerinde $t^2 + y^2 \le 2$ geçerlidir.
:::

::: solution exr:foe-mu-t
Burada $M_y - N_t = 2y - y = y$ ve $(M_y - N_t)/N = 1/t$ yalnızca $t$'ye bağlıdır. Dolayısıyla $\mu'/\mu = 1/t$ ve $\mu = t$ olur. $(t^3 + t y^2 + t^2) + t^2 y \, y' = 0$ denklemi tamdır ve potansiyeli şudur:
$$ F = \frac{t^4}{4} + \frac{t^2 y^2}{2} + \frac{t^3}{3} . $$
$(1, 1)$ noktasındaki değer $\frac14 + \frac12 + \frac13 = \frac{13}{12}$'dir. Böylece $t = 1$ çevresinde kökün pozitif olduğu aralıkta çözüm şudur:
$$ y = \frac{1}{t} \sqrt{\frac{13}{6} - \frac{t^4}{2} - \frac{2t^3}{3}} , $$
:::

::: solution exr:foe-bernoulli-solve
Burada $n = 2$ ve $w = 1/y$ değişkeni $w' - w/t = -t$ denklemini çözer. $1/t$ çarpanı $(w/t)' = -1$ verir, yani $w = t(C - t)$ olur ve şu bulunur:
$$ y = \frac{1}{t (C - t)} . $$
$y(1) = y_0$ koşulu $C = 1 + 1/y_0 > 1$ verir. Çözüm $t \to C$ iken sonsuza ıraksar, dolayısıyla hiçbir $y_0 > 0$ için $[1, \infty)$ aralığının tamamında var olmaz. Çözüm $[1, 1 + 1/y_0)$ üzerinde vardır. Yerine koymanın kaçırdığı sıfır çözümü ise her $t$ için vardır.
:::

::: solution exr:foe-homogeneous
Burada $F(v) = v^2 + 2v$ ve @eq:foe-homogeneous-v denklemi $t v' = v^2 + v$'dir. $v^2 + v = 0$ denkleminin kökleri $y = 0$ ve $y = -t$ ışınlarını verir. Diğer çözümler için basit kesirler şunu verir:
$$ \ln \Big| \frac{v}{v + 1} \Big| = \ln t + c , \qquad \frac{v}{v + 1} = Ct , \qquad v = \frac{Ct}{1 - Ct} , $$
Dolayısıyla $y = Ct^2/(1 - Ct)$ olur. $y(1) = 1$ değeri $C = \frac12$ verir ve $y = t^2/(2 - t)$, $t \to 2$ iken sonsuza ıraksar.
:::

::: solution exr:foe-riccati-t
$y = t$ için iki taraf da $1$'e eşittir. Burada $q_0 = 1 - t^2$, $q_1 = 0$ ve $q_2 = 1$ olduğundan @eq:foe-riccati-known denklemi $v' = -2tv - 1$ olur. $e^{t^2}$ çarpanı $(e^{t^2} v)' = -e^{t^2}$ verir, dolayısıyla şu bulunur:
$$ v(t) = e^{-t^2} \Big( C - \int_0^t e^{s^2} ds \Big) , \qquad y = t + \frac{e^{t^2}}{C - \int_0^t e^{s^2} ds} . $$
$y(0) = 0$ olan çözüm $y = t$'nin kendisidir ve formül ona ancak $C \to \infty$ iken ulaşır. $y(0) = 1$ olan çözümde $C = 1$'dir. Bu çözüm, $\int_0^{t^*} e^{s^2} ds = 1$ olan $t^*$ noktasında sonsuza ıraksar. $t \le \int_0^t e^{s^2} ds \le t e^{t^2}$ olduğundan $t^* \le 1$ ve $t^* e^{t^{*2}} \ge 1$ bulunur, bu da $t^* \ge 0.652$ verir. Simpson kuralı $t^* = 0.795$ değerini verir.
:::

::: solution exr:foe-transcritical
Denge noktaları $0$ ve $r$'dir ve $f_y = r - 2y$ değeri $0$'da $r$, $r$'de $-r$'dir. $r < 0$ için $0$ çukur, $r$ kaynaktır. $r > 0$ için $0$ kaynak, $r$ çukurdur. $r = 0$ için denklem $y' = -y^2$'dir ve $0$ yarı kararlıdır. Diyagram, orijinde kesişen $y = 0$ ve $y = r$ doğrularıdır; her biri bir yanda düz, öbür yanda kesikli çizilir. Dolayısıyla $r = 0$ bir çatallanma değeridir. $(0, 0)$ noktasında $f_r = y = 0$ olduğundan @prop:foe-saddle-node uygulanmaz.

$\varepsilon$ ile denge noktaları $y^2 - ry - \varepsilon = 0$ denklemini çözer ve diskriminant $r^2 + 4\varepsilon$'dur. $\varepsilon > 0$ için her $r$'de pozitiftir, her zaman iki basit denge noktası vardır ve @lem:foe-no-bifurcation çatallanma olmadığını gösterir. $\varepsilon < 0$ için diskriminant $r = \pm 2\sqrt{-\varepsilon}$'da sıfır olur; orada $y = r/2$, $f_{yy} = -2$ ve $f_r = y \ne 0$'dır. Yani bunlar iki eyer-düğüm çatallanmasıdır ve $|r| < 2\sqrt{-\varepsilon}$ için denge noktası yoktur.
:::

::: solution exr:foe-exact-test-proof
İkinci integral $\int_{y_0}^y N(t, s) \, ds$'dir ve birinci integral $y$'ye bağlı değildir. Dolayısıyla analizin temel teoremi gereğince $F_y = N(t, y)$ olur. $F_t$ için birinci integral $M(t, y_0)$ verir. İkincide $N_t$ dikdörtgen üzerinde süreklidir, bu yüzden integral işareti altında türev alabiliriz:
$$ \begin{aligned} F_t(t, y) &= M(t, y_0) + \int_{y_0}^y N_t(t, s) \, ds \\ &= M(t, y_0) + \int_{y_0}^y M_y(t, s) \, ds = M(t, y_0) + M(t, y) - M(t, y_0) = M(t, y) . \end{aligned} $$
Yolun parçaları $R$ içinde kalır, çünkü $R$ bir dikdörtgendir. Başka biçimli bir kümede parçalar kümeden çıkabilir ve o zaman Poincaré lemması gerekir.
:::

::: solution exr:foe-continuous-f
1. $0 \le t \le 1$ için $y' = -2(1 - t) = -2\sqrt{(1 - t)^2}$, çünkü $1 - t \ge 0$. $t > 1$ için iki taraf da $0$'dır. $t = 1$'de iki tek yönlü türev de $0$'dır.
2. $f(y) = -2\sqrt{|y|}$ fonksiyonu $0$'ın yakınında Lipschitz değildir, çünkü $y \to 0^+$ iken $f(y)/y \to -\infty$. İspat Lipschitz koşulunu iki kez kullanır: 1. maddede, çözümlerin tekliği bir denge noktasından geçen çözümü sabit yapar; 3. maddede ise $G$'nin sonsuza ıraksamasını sağlar. Burada $G(z) = \int_1^z ds/(-2\sqrt{s}) = 1 - \sqrt{z}$, $z \to 0$ iken çözümün vardığı zaman olan sonlu $1$ değerine yakınsar.
3. $0$ fonksiyonu da 1. maddedeki fonksiyon da denklemi çözer ve ikisi de $t = 1$'de sıfır olur.
:::

::: solution exr:foe-monotone
Önce $J$ içinde $y(a) = y(b)$ olan $a < b$ alalım. $y$'nin $[a, b]$ üzerinde sabit olduğunu gösterelim. Değilse, $[a, b]$ üzerinde $y$, $y(a)$'nın üstünde ya da altında bir değer alır; birinci durumu ele alalım ve $y$, $[a, b]$ üzerindeki maksimumunu $m$ noktasında alsın; $Y = y(m) > y(a)$ olsun. $y(a) < c < Y$ olan bir $c$ için $p$, $[a, m]$ içinde $y(p) = c$ olan son zaman olsun. O zaman $(p, m]$ üzerinde $y > c$ olur, dolayısıyla $f(c) = y'(p) \ge 0$. $q$, $[m, b]$ içinde $y(q) = c$ olan ilk zaman olsun. O zaman $[m, q)$ üzerinde $y > c$ olur, dolayısıyla $f(c) = y'(q) \le 0$. Böylece $(y(a), Y)$ üzerinde $f = 0$ ve süreklilikle $(y(a), Y]$ üzerinde de $f = 0$. Böyle bir $c$ ve onun $p$ zamanını sabitleyelim. $(p, m)$ üzerinde $y$'nin değerleri $(c, Y]$ içindedir, dolayısıyla orada $y' = f(y) = 0$ ve $y(p) = y(m)$, yani $c = Y$; bu yanlıştır.

Şimdi $y$ monoton olmasın. O zaman $y(t_2)$, hem $y(t_1)$'in hem $y(t_3)$'ün üstünde ya da ikisinin altında olacak biçimde $t_1 < t_2 < t_3$ vardır. İlk durumda, $\max(y(t_1), y(t_3))$ ile $y(t_2)$ arasında kesin olarak yer alan bir $c$ değeri, ara değer teoremi gereğince $(t_1, t_2)$ içindeki bir $a$ zamanında ve $(t_2, t_3)$ içindeki bir $b$ zamanında alınır. Birinci kısım gereğince $y$, $t_2$'yi içeren $[a, b]$ üzerinde sabittir, ama $y(t_2) \ne c$. İkinci durum aynıdır.
:::

::: solution exr:foe-normal-form
1. $(1, 0)$ noktasında: $f = 1 - 0 - 1 = 0$, $f_y = -1 + e^{-y} = 0$, $f_{yy} = -e^{-y} = -1$ ve $f_r = 1$. @prop:foe-saddle-node gereğince $\rho''(0) = 1 > 0$ olduğundan $\rho$'nun minimumu vardır ve $r > 1$ için iki, $r < 1$ için hiç denge noktası yoktur.
2. $e^{-y} = 1 - y + y^2/2 - \dots$ ile denklem $f = (r - 1) - y^2/2 + O(y^3)$ olur. Dolayısıyla $f = 0$ eşitliği $y \approx \pm\sqrt{2(r - 1)}$ verir.
3. $r = 1.02$ için 2. madde $\pm 0.2$ verir. $y + e^{-y} = 1.02$ denklemine $\pm 0.3$'ten başlayan Newton yöntemi $0.2069$ ve $-0.1935$ verir. $\pm 0.2$'den fark, iki kökü yaklaşık $y^2/6 \approx 0.007$ kadar yukarı kaydıran $y^3/6$ teriminden gelir.
:::

::: solution exr:foe-bernoulli-history
$y^n$'ye bölün: $a y^{-n} \, dy = y^{1 - n} p \, dx + b q \, dx$. $v = y^{1 - n}$ ile $dv = (1 - n) y^{-n} \, dy$ olur, dolayısıyla şunu buluruz:
$$ \frac{a \, dv}{1 - n} = v p \, dx + b q \, dx , $$
Bu, $v$ için doğrusal bir denklemdir. $P = \int p \, dx$ ile $e^{-(1 - n)P/a}$ integrasyon çarpanı şunu verir:
$$ v = e^{(1 - n)P/a} \Big( C + \frac{(1 - n) b}{a} \int e^{-(1 - n)P/a} q \, dx \Big) . $$
İkinci yöntem için $y = uv$'yi denkleme koyun: $a (u \, dv + v \, du) = uv p \, dx + b u^n v^n q \, dx$. $a \, dv = v p \, dx$ olacak biçimde $v$'yi, yani $v = e^{P/a}$'yı seçin. O zaman $a v \, du = b u^n v^n q \, dx$ olur ve bu, $a u^{-n} du = b v^{n - 1} q \, dx$ değişkenlerine ayrılabilir denklemidir. İki yöntem de aynı çözümleri verir.
:::

::: solution exr:foe-riccati-history
1. $y = v/t$ ile $y' = v'/t - v/t^2$ olur ve $y' = y^2 - 2/t^2$ denklemi $t v' = v^2 + v - 2 = (v + 2)(v - 1)$ hâlini alır. $s = \ln t$ değişkeninde bu, değişkenlerine ayrılabilir $dv/ds = (v + 2)(v - 1)$ denklemidir. $v = 1$ ve $v = -2$ sabit çözümleri $y = 1/t$ ve $y = -2/t$ verir. Diğerleri için $\frac13 \ln |(v - 1)/(v + 2)| = s + c$ olur, dolayısıyla şunlar bulunur:
$$ \frac{v - 1}{v + 2} = C t^3 , \qquad y = \frac{1 + 2Ct^3}{t (1 - Ct^3)} . $$
2. $m = 0$ için $y' = a y^2 + b$ denklemi değişkenlerine ayrılabilirdir. $ab > 0$ ise $y = \sqrt{b/a} \, \tan\big( a \sqrt{b/a} \, (t - t_0) \big)$. $ab < 0$ ise $y = -\sqrt{-b/a} \, \tanh\big( a \sqrt{-b/a} \, (t - t_0) \big)$ olur ve ayrıca $\pm\sqrt{-b/a}$ sabit çözümleri ile $\tanh$ yerine $\coth$ içeren çözümler vardır.
3. Burada $q_0 = b t^m$, $q_1 = 0$ ve $q_2 = a$ olduğundan @eq:foe-riccati-second denklemi $u'' + ab \, t^m u = 0$ olur. $m = 1$, $a = 1$ ve $b = -1$ için bu, @ex:foe-airy örneğindeki Airy denklemi $u'' = tu$'dur ve bu denklem süregelen örnek $y' = y^2 - t$ ile ilgilidir.
:::

::: solution exr:foe-pitchfork-compute
Birinci madde için, $f(r, \cdot)$ fonksiyonunun iki ızgara noktası arasındaki işaret değişimi bir sıfırı çevreler ve ikiye bölme yöntemi onu bulur. $0$ sıfırı, $f = -y^3$ olan $r = 0$ için de, her $r$ için bir işaret değişimidir. $0$'ı ızgara noktası olarak içermeyen bir $y$ ızgarası, ızgara üzerinde bir sıfırdan kaçınır. Yöntem her $r$ için $0$'ı, $r > 0$ için $\pm\sqrt{r}$'yi bulur ve $f_y$'nin işareti $r > 0$ için $0$'ı kesikli işaretler.

İkinci madde için, her çözüm bir çukura yakınsar, dolayısıyla son değerler yalnızca çukurların üzerindedir. Bir kaynağa ancak tam onun üzerinden başlayan bir başlangıç değerinden ulaşılır. $r = 0$ yakınında yaklaşma yavaştır: $r = 0$'da çözümler $t^{-1/2}$ gibi azalır ve küçük $r \ne 0$ için hız $0$'da $|r|$, $\pm\sqrt{r}$'de $2r$'dir. Bu yüzden $t = 50$'de orijine yakın son değerler bir bant içinde yayılır.

$y' = ry + y^3 - y^5$ için sıfırdan farklı denge noktaları $y^4 - y^2 - r = 0$ denklemini çözer, yani $y^2 = \big( 1 \pm \sqrt{1 + 4r} \big)/2$. $-\frac14 < r < 0$ için iki değer de pozitiftir ve sıfırdan farklı dört denge noktası vardır: dış çift çukur, iç çift kaynaktır ve $0$ bir çukurdur. Yani iki çukur ile $0$ çukuru ancak ve ancak $-\frac14 < r < 0$ ise bir arada bulunur. $r = -\frac14$'te dış ve iç çiftler iki eyer-düğüm çatallanmasında buluşur, $r = 0$'da ise iç çift $0$ ile subkritik bir dirgen çatallanmasında buluşur. $r$, $-1$'den yavaşça artarsa durum $r = 0$'a kadar $0$'da kalır, sonra bir dış kola sıçrar. $r$ sonra azalırsa durum dış kolda $r = -\frac14$'e kadar kalır ve sonra $0$'a sıçrar. Bu, @sec:foe-bifurcations kısmındaki histerezistir.
:::

::: solution exr:foe-lean
`hasDerivAt_id'` lemması $s \mapsto s$ fonksiyonunun türevi olan $1$'i verir; `HasDerivAt.const_mul`, `HasDerivAt.exp` ve `HasDerivAt.mul` ise sabit çarpan, bir fonksiyonun $\exp$'u ve çarpım için kurallardır. `convert h using 1` taktiği her ifadeyi iki türev arasındaki bir denkleme indirger ve `ring` onu ispatlar.

```lean
open Real

example (t : ℝ) :
    HasDerivAt (fun s : ℝ => Real.exp (2 * s)) (2 * Real.exp (2 * t)) t := by
  have h := ((hasDerivAt_id' t).const_mul 2).exp
  convert h using 1
  ring

example : (fun s : ℝ => Real.exp (2 * s)) 0 = 1 := by simp

example (c t : ℝ) :
    HasDerivAt (fun s : ℝ => c * Real.exp (2 * s)) (2 * (c * Real.exp (2 * t))) t := by
  have h := (((hasDerivAt_id' t).const_mul 2).exp).const_mul c
  convert h using 1
  ring

example (t : ℝ) :
    HasDerivAt (fun s : ℝ => Real.exp (-s) * Real.exp s) 0 t := by
  have h := ((hasDerivAt_neg t).exp).mul (Real.hasDerivAt_exp t)
  convert h using 1
  ring
```

Son örnek, sabit olan $e^{-t} e^t = 1$ eşitliğinden de çıkar. Alıştırmanın amacı çarpım kuralıdır; @prop:foe-integrating-factor önermesinin ispatı bu kuralı $(\mu y)' = \mu' y + \mu y'$ biçiminde kullanır.
:::
