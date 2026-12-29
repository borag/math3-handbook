---
title: Çözümler
source: content/N23-special-functions-asymptotics-approximation/06-steepest-descent/solutions.md
source_hash: "5f2e9460"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:sdpt-opening
1. $|t| \le \frac{2}{\sqrt n} = 0.02$ yeterlidir. Eksik kısım yaklaşık $1 - \operatorname{erf}(2) = \%0.47$'dir.
2. Küçük $t$ için fonksiyon yaklaşık $e^{-nt^4}$'tür, dolayısıyla genişlik $n^{-1/4}$ mertebesindedir.
3. İkincisinde. İntegral, $\int_0^1 e^{ixt^2} \, dt$'nin gerçek kısmıdır.
:::

::: answer chk:sdpt-laplace
1. $p_0 = q_0 = 1$ ile $\mu = 3$ ve $\alpha = \frac32$'dir. İlk terim $\frac13 \, \Gamma(\frac12) \, x^{-1/2} = \frac{\sqrt\pi}{3} \, x^{-1/2}$'dir.
2. $\varphi_2 = 1$, $\varphi_3 = 0$ ve $\varphi_4 = 1$'dir, dolayısıyla $A = -\frac18$'dir.
3. Koşul olmadan $\varphi$, uzakta $\varphi(a)$'ya yakın değerlere geri dönebilir ve o zaman bu parçalar da sayılır. $\varphi(t) = \frac{t}{1 + t^2}$ için $\varphi(t) > 0 = \varphi(0)$'dır, ama $[c, \infty)$ üzerindeki infimum 0'dır.
:::

::: answer chk:sdpt-laplace-use
1. $\binom{2n}{n} = \frac{(2n)!}{(n!)^2}$'dir. Kuvvetler ve kökler $\frac{4^n}{\sqrt{\pi n}}$ verir. Parantezler $\big( 1 + \frac{1}{24n} \big) \big( 1 + \frac{1}{12n} \big)^{-2} = 1 + \frac{1}{24n} - \frac{1}{6n} + O(n^{-2}) = 1 - \frac{1}{8n} + O(n^{-2})$ verir.
2. $\frac1\pi \int_0^\pi (x^2 + 2xr \cos\theta + r^2 \cos^2 \theta) \, d\theta = x^2 + \frac{r^2}2 = \frac{3x^2 - 1}{2} = P_2(x)$.
3. Hesse matrisinin satırları $(2, 1)$ ve $(1, 2)$'dir, dolayısıyla $\det H = 3$'tür ve değer $\frac{2\pi}{\sqrt3 \, x}$'tir. Sonuç kesindir: $u = \frac{u'}{\sqrt x}$ ve $v = \frac{v'}{\sqrt x}$ ile integral, $\frac1x$ çarpı bir sabittir.
:::

::: answer chk:sdpt-stationary
1. $\big| \frac{e^{ix} - 1}{ix} \big| \le \frac2x$ olduğundan birincisi $\frac1x$ mertebesindedir. 0 bir durağan nokta olduğundan ikincisi $x^{-1/2}$ mertebesindedir.
2. Destekteki tek durağan nokta 0'dır ve $\varphi(0) = 1$, $\varphi''(0) = -1$'dir. Baş terim $g(0) \, \sqrt{\frac{2\pi}x} \, e^{i(x - \pi/4)}$'tür.
3. $h$'nin pürüzsüzlüğü, her $N$ için $\int \xi^{2N} |\hat h(\xi)| \, d\xi$'yi sonlu yapar. $h$'nin yalnızca birkaç türevi varsa, yalnızca birkaç terime izin vardır.
:::

::: answer chk:sdpt-paths
1. $z^2 - 2z$ için eyer noktası, $f'' = 2$ ile 1'dir, dolayısıyla yönler $\pm i$'dir. $\cos z$ için eyer noktaları, $f'' = -\cos k\pi$ ile $k\pi$'dir. $k$ çift sayı ise yönler $\pm 1$, $k$ tek sayı ise $\pm i$'dir.
2. Orada $\operatorname{Re} f$ fonksiyonu $\cos s < 1$'dir. Demek ki bu noktalar $2\pi i$'nin üstündeki vadidedir.
3. Bir en dik iniş yolunda $f''(z_0) \, \omega^2 < 0$'dır. Burada yalnızca gerçek kısım negatif olmalıdır, dolayısıyla $\omega$ bu yönden, $\frac\pi4$'ün altında herhangi bir açıyla ayrılabilir. Yolun geri kalanının yalnızca daha alçakta kalması gerekir.
:::

::: answer chk:sdpt-airy
1. Baş terimler $\mathrm{Bi}' \approx \sqrt x \, \mathrm{Bi}$ ve $\mathrm{Ai}' \approx -\sqrt x \, \mathrm{Ai}$ verir. Demek ki Wronskiyen yaklaşık $2\sqrt x \, \mathrm{Ai} \, \mathrm{Bi} \approx 2\sqrt x \cdot \frac{1}{2\pi \sqrt x} = \frac1\pi$'dir. Denklemde $w'$'li terim olmadığından Wronskiyen sabittir. Demek ki limitine, $\frac1\pi$'ye, eşittir.
2. $\frac{5 \cdot 7 \cdot 9 \cdot 11}{216^2 \cdot 2} = \frac{3465}{93\,312} = \frac{385}{10\,368}$'dir. Öteki biçim için $\Gamma(\frac{13}2) = \frac{10\,395}{64} \sqrt\pi$ ve $\frac{4}{729} \cdot \frac{10\,395}{64} \cdot \frac{1}{24} = \frac{385}{10\,368}$'dir.
3. Açılım, $\mathrm{Ai}(x)$'in sektörde büyük $|x|$ için sıfırının olmadığını söyler. Negatif eksen üzerinde ise sonsuz sayıda sıfır vardır. Orada $\mathrm{Ai}$, aynı büyüklükte iki terimin toplamıdır. Hata terimlerindeki sabitler $\delta$'ya bağlıdır ve $\delta \to 0$ için sonsuz olurlar.
:::

::: answer chk:sdpt-examples
1. Yol $-\alpha$'dan geçmez. Orada $\operatorname{Re} f = \alpha - \tanh\alpha > 0$'dır, yani $\alpha$'dakinden büyüktür.
2. $\cosh\alpha = 2$, $\alpha = 1.316958$ ve $\tanh\alpha = 0.866025$ verir. Formül $J_{100}(50) \approx 1.118 \cdot 10^{-21}$ verir. Değer $1.1159 \cdot 10^{-21}$'dir.
3. $w = ib$ için $n(\sinh w - w) = in(\sin b - b)$ üssü sanaldır. Demek ki integrandın bu doğru parçası üzerindeki modülü 1'dir ve tepe yoktur.
:::

::: answer chk:sdpt-uniform
1. $h' = 0$ ise, yani $g(t) = g(0) + g'(0) \, t$ için $E$, 0'dır. Tersine, bütün $a$'lar için $E = 0$ ise bütün $a$'lar için $\int_a^\infty h'(t) \, e^{-xt^2} \, dt = 0$'dır ve böylece $h' = 0$'dır. Demek ki cevap, tam olarak derecesi en çok 1 olan $g$ fonksiyonlarıdır.
2. Oran $\frac{x}{a + x}$'tir. $a = x$ için $\frac12$'dir, dolayısıyla ifade $a \ge 0$ için düzgün değildir. $0 \le a \le 1$ için oranın 1'den farkı $\frac{a}{a + x} \le \frac1x$'tir, dolayısıyla orada düzgündür.
3. $\alpha - \tanh\alpha = \frac{\alpha^3}3 + O(\alpha^5)$'tir, dolayısıyla $\zeta^{3/2} \sim \frac{\alpha^3}2$ ve $\zeta \sim 2^{-2/3} \alpha^2$'dir. O zaman $\frac{4\zeta}{\tanh^2 \alpha} \to 2^{4/3}$'tür ve dördüncü kök $2^{1/3}$'tür.
:::

::: answer chk:sdpt-computing
1. $h = 0.1$ ve $2.2 \cdot 10^{-11}$ hatasıyla on değer.
2. $N \to \infty$ için toplam, adımı $h$ olan sonsuz yamuk toplamına yakınsar. Bu toplamın $e^{-2\pi a/h}$ mertebesinde kendi hatası vardır.
3. O zaman $\operatorname{Arg} \zeta \to \frac\pi2$ ve $\operatorname{Re} \zeta \to 0$ olur, dolayısıyla integrand azalmasını yitirir. Kullanabileceğimiz şerit daralır ve adım 0'a gitmelidir. $\operatorname{Arg} x = \frac\pi3$'te integral artık mutlak yakınsamaz.
:::

::: answer chk:sdpt-link-coefficients
1. $a_n = \frac{1}{n!}$'dir ve $\frac{e^r}{r^n}$, $r = n$'de en küçüktür. Demek ki $\frac{1}{n!} \le \frac{e^n}{n^n}$, yani $n! \ge \big( \frac ne \big)^n$'dir.
2. $\sqrt{2\pi n}$ çarpanı.
:::

## Çözümler

::: solution exr:sdpt-sine
$u = \sin t$ koyun. İntegral $\int_0^1 e^{-xu} (1 - u^2)^{-1/2} \, du$'dur ve $(1 - u^2)^{-1/2} = 1 + \frac{u^2}2 + \frac{3u^4}8 + \cdots$'dir. Watson lemması (@thm:asxp-watson) şunu verir:
$$ \int_0^{\pi/2} e^{-x \sin t} \, dt = \frac1x + \frac{1}{x^3} + \frac{9}{x^5} + O(x^{-7}) . $$
$x = 10$'da üç terimin toplamı $0.10109$'dur. Hata $-3.6 \cdot 10^{-5}$'tir.
:::

::: solution exr:sdpt-beta
$\varphi(t) = -\ln(1 - t^2) = t^2 + \frac{t^4}2 + \cdots$'dir, dolayısıyla $\varphi_2 = 2$, $\varphi_3 = 0$ ve $\varphi_4 = 12$'dir. $g = 1$ ile $A = -\frac{12}{8 \cdot 4} = -\frac38$ ve $\sqrt{\frac{2\pi}{n\varphi_2}} = \sqrt{\frac\pi n}$'dir. $n = 10$, $100$ ve $1000$ için değerler $0.539480$, $0.1765807$ ve $0.05602889$'dur. Hatalar $-1.0 \cdot 10^{-3}$, $-3.5 \cdot 10^{-6}$ ve yaklaşık $-1.1 \cdot 10^{-8}$'dir. Bağıl hata $\frac{1}{n^2}$ gibi azalır.
:::

::: solution exr:sdpt-reciprocal
1. $\varphi(t) = t + \frac1t$'nin minimumu 1'dedir ve $\varphi(1) = 2$, $\varphi_2 = 2$, $\varphi_3 = -6$, $\varphi_4 = 24$'tür. Demek ki $A = -\frac{24}{32} + \frac{5 \cdot 36}{24 \cdot 8} = \frac{3}{16}$ ve
$$ \int_0^\infty e^{-x(t + 1/t)} \, dt = \sqrt{\frac\pi x} \, e^{-2x} \Big( 1 + \frac{3}{16x} + O \Big( \frac1{x^2} \Big) \Big) . $$
2. Baş terim $1.155275 \cdot 10^{-9}$'dur, integralden $\%1.8$ küçüktür. Düzeltmeyle $1.176936 \cdot 10^{-9}$ elde ederiz, bu da integralden $\%0.028$ büyüktür.
:::

::: solution exr:sdpt-directions
1. $f'(z) = 1 - z^2$'dir, dolayısıyla eyer noktaları $\pm 1$, değerleri $f(\pm1) = \pm\frac23$'tür. $f''(z) = -2z$ olduğundan $f''(1) = -2$'dir ve yönler $\pm 1$'dir. $-1$'de $f''(-1) = 2$'dir ve yönler $\pm i$'dir.
2. Yol gerçek eksendir. Üzerinde $-1 < z < 1$ için $f'(z) > 0$'dır. Demek ki $f$, $-1$'e giderken $\frac23$'ten $-\frac23$'e iner. Orada $f' = 0$'dır ve $-1$'in solunda $f$ fonksiyonu yeniden yükselir. Demek ki yol sonsuzda değil, öteki eyer noktasında biter.
3. $z = a + ib$ ile $\operatorname{Im} f = b \, \big( 1 - a^2 + \frac{b^2}3 \big)$'tür. Demek ki $-1$'den çıkan yollar, $a^2 = 1 + \frac{b^2}3$'ün sol kolunun iki yarısıdır. Sonsuzdaki yönleri $e^{\pm 2\pi i/3}$'tür. Orada $z^3$, $|z|^3$'e yakındır ve $\operatorname{Re} f \to -\infty$ olur. Sonsuzdaki vadiler, $1$ ve $e^{\pm 2\pi i/3}$ yönlerinin çevresindeki sektörlerdir ve bu yollar son ikisinde biter.
:::

::: solution exr:sdpt-gamma-forms
1. $t = xe^w$ ile $dt = xe^w \, dw$ ve $t^x e^{-t} = x^x e^{x(w - e^w)}$'dir. Bu, birinci formülü verir. $\Gamma(x) = \int_0^\infty t^x e^{-t} \, \frac{dt}t$ için $\frac{dt}t = dw$'yi kullanın.
2. $\varphi(w) = e^w - w$ fonksiyonunun minimumu 0'dadır ve $\varphi_2 = \varphi_3 = \varphi_4 = 1$'dir. $g = 1$ için $A = -\frac18 + \frac{5}{24} = \frac1{12}$ elde ederiz. $g = e^w$ için $\frac12 - \frac12$ terimleri eklenir ve yine $A = \frac{1}{12}$'dir. $\varphi(s) = s - \ln s$ ve $g = \frac1s$ için $g'(1) = -1$, $g''(1) = 2$, $\varphi_2 = 1$, $\varphi_3 = -2$ ve $\varphi_4 = 6$'dır. Demek ki $A = 1 - 1 - \frac34 + \frac56 = \frac1{12}$'dir.
3. İkinci ve üçüncü integral, iki farklı değişkenle yazılmış aynı integraldir. $\Gamma(x + 1) = x \, \Gamma(x)$ gereğince birinci integral ikincisine eşittir. Demek ki üçünün de açılımı aynıdır ve açılımın katsayıları tektir.
:::

::: solution exr:sdpt-wallis
1. $\theta = \frac\pi2 - t$ ile $W_n = \int_0^{\pi/2} \cos^n t \, dt = \frac12 \int_{-\pi/2}^{\pi/2} e^{-n\varphi(t)} \, dt$'dir; burada $\varphi(t) = -\ln \cos t = \frac{t^2}2 + \frac{t^4}{12} + \cdots$'dir. Demek ki $\varphi_2 = 1$, $\varphi_3 = 0$, $\varphi_4 = 2$ ve $A = -\frac14$'tür. $n = 10$ için bu $0.386424$ verir ve $W_{10} = 0.386563$'tür.
2. İki biçimin çarpımı şudur:
$$ \frac{\pi}{2n} \Big( 1 - \frac1n \Big)^{-1/2} \Big( 1 - \frac{1}{4n} \Big) \Big( 1 - \frac{1}{4(n-1)} \Big) \big( 1 + O(n^{-2}) \big) = \frac{\pi}{2n} \Big( 1 + \frac{1}{2n} - \frac{1}{4n} - \frac{1}{4n} + O(n^{-2}) \Big) , $$
ve $\frac1n$'li terimler, olması gerektiği gibi, birbirini götürür.
:::

::: solution exr:sdpt-fresnel-tail
1. İki kez kısmi integrasyon yaparız, önce $e^{it^2} = \frac{1}{2it} \big( e^{it^2} \big)'$ ile:
$$ \int_x^\infty e^{it^2} \, dt = - \frac{e^{ix^2}}{2ix} + R , \qquad R = \frac{1}{2i} \int_x^\infty \frac{e^{it^2}}{t^2} \, dt = \frac{1}{2i} \Big( - \frac{e^{ix^2}}{2ix^3} + \frac{3}{2i} \int_x^\infty \frac{e^{it^2}}{t^4} \, dt \Big) . $$
Parantez en çok $\frac{1}{2x^3} + \frac{1}{2x^3} = \frac{1}{x^3}$'tür, dolayısıyla $|R| \le \frac{1}{2x^3}$'tür. Ayrıca $-\frac{1}{2ix} = \frac{i}{2x}$'tir.
2. $\frac{i}{2x} \, e^{ix^2}$'nin gerçek kısmı $-\frac{\sin x^2}{2x}$'tir. Demek ki @prop:res-fresnel gereğince
$$ \int_0^5 \cos(t^2) \, dt \approx \sqrt{\frac\pi8} + \frac{\sin 25}{10} = 0.6266571 - 0.0132352 = 0.6134219 . $$
Hata $0.00196$'dır ve sınır $\frac{1}{250} = 0.004$'tür.
:::

::: solution exr:sdpt-cubic-phase
$0 \le \theta \le \frac\pi6$ olsun. $z = re^{i\theta}$ için $|e^{ixz^3}| = e^{-xr^3 \sin 3\theta}$'dır. $\sin 3\theta \ge \frac{6\theta}\pi$ olduğundan, bu sektörün $|z| = R$ yayı üzerindeki integral en çok şudur:
$$ \int_0^{\pi/6} R \, e^{-6xR^3\theta/\pi} \, d\theta \le \frac{\pi}{6xR^2} \to 0 . $$
Cauchy teoremi gereğince $\int_0^\infty e^{ixt^3} \, dt$ has olmayan integrali vardır. Bu integral, $z^3 = ir^3$ olan $\frac\pi6$ açılı ışın üzerindeki integrale eşittir:
$$ \int_0^\infty e^{ixt^3} \, dt = e^{i\pi/6} \int_0^\infty e^{-xr^3} \, dr = e^{i\pi/6} \, \Gamma \big( \tfrac43 \big) \, x^{-1/3} . $$
$[1, \infty)$ üzerindeki parçanın durağan noktası yoktur. $e^{ixt^3} = \frac{1}{3ixt^2} \big( e^{ixt^3} \big)'$ ile bir kısmi integrasyon şunu verir:
$$ \Big| \int_1^\infty e^{ixt^3} \, dt \Big| \le \frac{1}{3x} + \int_1^\infty \frac{2}{3xt^3} \, dt = \frac{2}{3x} . $$
$x = 100$ için ana terim $0.16661 + 0.09619i$'dir ve integral $0.16490 + 0.09333i$'dir.
:::

::: solution exr:sdpt-middle-trinomial
1. $T_n$, $z^{-n} (1 + z + z^2)^n = (z^{-1} + 1 + z)^n$'nin sabit terimidir. $z = e^{i\theta}$ için bu, $(1 + 2\cos\theta)^n$'dir ve çember üzerindeki ortalama sabit terimi verir.
2. $\frac\pi2 \le |\theta| \le \pi$ için $|1 + 2\cos\theta| \le 1$'dir. Demek ki bu parça en çok 1'dir ve işareti ne olursa olsun, $3^n n^{-1/2}$'ye göre üstel olarak küçüktür. $|\theta| < \frac\pi2$ için integrand $e^{-n\varphi}$'dir; burada
$$ \varphi(\theta) = -\ln(1 + 2\cos\theta) = -\ln 3 + \frac{\theta^2}3 + \frac{\theta^4}{36} + \cdots . $$
Demek ki $\varphi_2 = \frac23$, $\varphi_3 = 0$, $\varphi_4 = \frac23$ ve $A = -\frac23 \cdot \frac{9}{32} = -\frac{3}{16}$'dır. Baş terim $\frac{1}{2\pi} \, 3^n \sqrt{\frac{3\pi}n} = \frac{3^{n+1/2}}{2\sqrt{\pi n}}$'dir. $n = 30$ için $T_{30} = 18\,252\,025\,766\,941$'dir ve baş terim $1.83668 \cdot 10^{13}$'tür, yani $T_{30}$'dan $\%0.63$ büyüktür.
:::

::: solution exr:sdpt-legendre-large
@eq:sdpt-legendre-integral içinde $x = \cosh a$ ve $r = \sinh a$ ile $\varphi(\theta) = -\ln(\cosh a + \sinh a \cos\theta)$ alırız. Logaritmanın argümanı, $\theta = 0$'daki $e^a$'dan $\theta = \pi$'deki $e^{-a} > 0$'a iner. Demek ki $\varphi$, $\varphi(0) = -a$ ile 0'da en küçüktür. Ayrıca $\cosh a + \sinh a \cos\theta = e^a - \frac12 \sinh a \; \theta^2 + O(\theta^4)$'tür, dolayısıyla $\varphi_2 = e^{-a} \sinh a$'dır. İntegrand $\theta$'ya göre çifttir. @cor:sdpt-interior gereğince $(-\pi, \pi)$ üzerindeki integral $e^{na} \sqrt{\frac{2\pi e^a}{n \sinh a}}$'ya asimptotiktir ve
$$ P_n(\cosh a) \sim \frac{1}{2\pi} \, e^{na} \sqrt{\frac{2\pi e^a}{n \sinh a}} = \frac{e^{(n + 1/2)a}}{\sqrt{2\pi n \sinh a}} . $$
$a = 1$ ve $n = 20$ için iki tarafın oranı $0.99578$'dir.
:::

::: solution exr:sdpt-constant-phase
1. $\frac{d}{ds} f(\gamma(s)) = f'(\gamma(s)) \, \gamma'(s)$, modülü $|f'(\gamma(s))|$ olan bir karmaşık sayıdır. Demek ki gerçek kısmı en az $-|f'|$'dür. Eşitlik, ancak ve ancak $f' \gamma' = -|f'|$ ise, yani $\gamma' = -\frac{|f'|}{f'} = -\frac{\overline{f'}}{|f'|}$ için geçerlidir.
2. O zaman $f' \gamma'$ gerçektir, dolayısıyla $\frac{d}{ds} \operatorname{Im} f(\gamma(s)) = \operatorname{Im} (f' \gamma') = 0$'dır.
3. Şimdi $f' \gamma'$ bütün $s$'ler için gerçektir ve modülü $|f'| \ne 0$'dır. Demek ki sürekli olduğundan, ya bütün $s$'ler için $-|f'|$'dür ya da bütün $s$'ler için $|f'|$'dür. $f$'ye ve $-f$'ye uygulanan 1. madde gereğince bu, en hızlı azalma ya da en hızlı artmadır.
:::

::: solution exr:sdpt-square
1. Kare üzerinde $g = 1$, dışında $g = 0$ koyabiliriz. O zaman $\varphi = s + t + st$, kare üzerinde $(0, 0)$ köşesinde en küçüktür. Ama oradaki gradyan 0 değil, $(1, 1)$'dir ve $g$ orada sürekli değildir.
2. $t$'ye göre integral elemanterdir:
$$ Q(x) = \int_0^1 e^{-xs} \, \frac{1 - e^{-x(1+s)}}{x(1 + s)} \, ds . $$
$u = xs$ ile $\int_0^\infty \frac{e^{-xs}}{x(1 + s)} \, ds = \frac{1}{x^2} \, S \big( \frac1x \big)$'tir. Demek ki $\frac{1}{x^2} S \big( \frac1x \big) - Q(x)$ iki pozitif parçadan oluşur:
$$ \int_1^\infty \frac{e^{-xs}}{x(1 + s)} \, ds \le \frac{e^{-x}}{2x^2} , \qquad \int_0^1 \frac{e^{-x} e^{-2xs}}{x(1 + s)} \, ds \le \frac{e^{-x}}{2x^2} . $$
3. Fark bütün mertebelerin ötesindedir, dolayısıyla $Q(x) \sim \sum_{n=0}^\infty (-1)^n n! \, x^{-n-2}$'dir. $x = 10$ için $Q = 0.0091559$ ve $\frac{1}{100} \, S(0.1) = 0.0091563$'tür.
:::

::: solution exr:sdpt-airy-fourier
1. $y$ gerçek olsun. @eq:sdpt-airy-integral içindeki $C$'nin ışınını $\frac\pi3$ açısından $\frac\pi2$ açısına döndürürüz. $0 \le \eta \le \frac\pi6$ ile $t = R \, e^{i(\pi/2 - \eta)}$ için $\operatorname{Re} t^3 = -R^3 \sin 3\eta \le -\frac{6\eta R^3}\pi$ ve $|\operatorname{Re} yt| = |y| R \sin\eta \le |y| R \eta$'dır. Demek ki $R^2 \ge \pi |y|$ için üssün gerçek kısmı en çok $-\frac{2\eta R^3}{\pi} + |y| R \eta \le -\frac{\eta R^3}\pi$'dir. Yay üzerindeki integral en çok $R \int_0^\infty e^{-\eta R^3/\pi} \, d\eta = \frac{\pi}{R^2} \to 0$'dır. Alttaki ışın ayna görüntüsüdür. Demek ki sanal eksen üzerindeki has olmayan integral vardır. Üzerinde $t = is$ ile, sonra $s$ yerine $-s$ koyarak şunu elde ederiz:
$$ \mathrm{Ai}(y) = \frac{1}{2\pi} \int_{-\infty}^\infty e^{i(s^3/3 + ys)} \, ds . $$
Verilen integralde $t = x^{-1/3} s$ koyun. Üs $i \big( \frac{s^3}3 + a x^{2/3} s \big)$ olur.
2. $\varphi(t) = \frac{t^3}3 - t$ için durağan noktalar $\pm1$'dir ve $\varphi(\pm1) = \mp\frac23$, $\varphi''(\pm1) = \pm2$'dir. İki terim şudur:
$$ \sqrt{\frac\pi x} \, \Big( e^{-2ix/3 + i\pi/4} + e^{2ix/3 - i\pi/4} \Big) = 2 \sqrt{\frac\pi x} \cos \Big( \frac{2x}3 - \frac\pi4 \Big) . $$
@eq:sdpt-airy-minus içindeki argüman $x^{2/3}$'tür, dolayısıyla $\zeta = \frac{2x}3$'tür. $2\pi x^{-1/3} \, \mathrm{Ai}(-x^{2/3})$'ün baş terimi $\frac{2\pi x^{-1/3}}{\sqrt\pi \, x^{1/6}} \cos \big( \frac{2x}3 - \frac\pi4 \big)$'tür, yani aynı fonksiyondur.
:::

::: solution exr:sdpt-moving-minimum
1. $\frac{1}{\sqrt t}$ fonksiyonunun minimumu yoktur. $t \to \infty$ iken azalarak 0'a yakınsar ve orada $g$ küçüktür. İntegrand, $t + \frac{x}{\sqrt t}$'nin en küçük olduğu yerde en büyüktür: $1 = \frac x2 \, t^{-3/2}$, dolayısıyla $t = t_0 = (x/2)^{2/3}$'tür. Bu nokta $x$ ile yer değiştirir.
2. $t$, $x^{2/3}$ mertebesindeyse üssün iki parçası aynı büyüklüktedir. $t = x^{2/3} s$ ile
$$ G(x) = x^{2/3} \int_0^\infty e^{-x^{2/3} \varphi(s)} \, ds , \qquad \varphi(s) = s + \frac{1}{\sqrt s} . $$
Şimdi $\varphi$ sabittir ve büyük parametre $X = x^{2/3}$'tür. Minimum $s_0 = 2^{-2/3}$'tedir ve $t_0 = X s_0$'dır. $s_0^{-3/2} = 2$ olduğundan $s_0^{-1/2} = 2s_0$ ve $\varphi(s_0) = 3s_0$'dır. Aynı yolla
$$ \varphi_2 = \frac34 \, s_0^{-5/2} = \frac{3}{2 s_0} , \qquad \varphi_3 = - \frac{15}{8} \, s_0^{-7/2} = - \frac{15}{4 s_0^2} , \qquad \varphi_4 = \frac{105}{16} \, s_0^{-9/2} = \frac{105}{8 s_0^3} . $$
Demek ki $A = \frac{1}{s_0} \big( {-\frac{105}{144}} + \frac{1125}{1296} \big) = \frac{5}{36 s_0}$ ve $\frac AX = \frac{5}{36 t_0}$'dır. Öndeki çarpan $X \sqrt{\frac{2\pi}{X\varphi_2}} = \sqrt{\frac{4\pi X s_0}{3}} = 2 \sqrt{\frac{\pi t_0}3}$'tür. @cor:sdpt-interior gereğince bu, iddiadır. $x = 100$ için $G(x)$'in baş terime oranı $1.0101611$'dir ve parantez $1.0102334$ verir.
:::

::: solution exr:sdpt-airy-zeros
1. $x > 0$ için @eq:sdpt-airy-cosh içindeki integrand pozitiftir, dolayısıyla $\mathrm{Ai}(x) > 0$'dır. $0 \le x \le 1$ için N4'teki kuvvet serileri (@eq:frob-ai-bi) şunu verir:
$$ \mathrm{Ai}(-x) = \mathrm{Ai}(0) \Big( 1 - \frac{x^3}{2 \cdot 3} + \cdots \Big) + |\mathrm{Ai}'(0)| \Big( x - \frac{x^4}{3 \cdot 4} + \cdots \Big) . $$
İki parantezde de terimlerin işaretleri sırayla değişir ve büyüklükleri azalır. Demek ki $\mathrm{Ai}(-x) > 0$'dır. Bu, $\zeta \le \frac23$ durumunu bitirir. $\frac23 \le \zeta \le \frac\pi4$ için @eq:sdpt-airy-bound sınırını kullanırız: $W(\zeta) \ge \cos \big( \zeta - \frac\pi4 \big) - \frac{0.115}{\zeta} > \frac{1}{\sqrt2} - 0.18 > 0$.
2. $\zeta_j$'de @eq:sdpt-airy-bound içindeki kosinüs $(-1)^j$'dir ve $\frac{0.115}{\zeta_j} < 0.15$'tir.
3. Denklem, @exr:asxp-liouville alıştırmasının 3. maddesidir. $\zeta > \zeta_0$ için $q(\zeta) = 1 + \frac{5}{36\zeta^2}$ çarpanı, $m = 1.107$ ile $m^2$'den küçüktür. $p < p'$, aralarında sıfır olmayan iki sıfır olsun ve orada $W > 0$ olsun (değilse $-W$'yi alın). $p' - p < \frac\pi m$ olduğunu varsayalım. O zaman $s(\zeta) = \sin(m(\zeta - p))$, $(p, p']$ üzerinde pozitiftir ve
$$ (W's - Ws')' = W''s - Ws'' = (m^2 - q) \, W s \ge 0 \qquad \text{şu küme üzerinde: } [p, p'] . $$
Demek ki $W's - Ws'$ azalmaz. $p$'de 0'dır, $p'$'de ise $W'(p') \, s(p')$'dür. Sıfırdan farklı bir çözüm için hiçbir noktada $W = W' = 0$ olamaz, dolayısıyla $W'(p') < 0$'dır ve değer negatiftir. Bu bir çelişkidir. Demek ki $p' - p \ge \frac\pi m > \frac{9\pi}{10}$'dur.
4. Madde 1 gereğince $\mathrm{Ai}$'nin bir $-x$ gerçek sıfırı için $\zeta > \zeta_0$'dır ve 2. madde gereğince bu değer hiçbir $\zeta_j$ değildir. 2. madde gereğince $(\zeta_{k-1}, \zeta_k)$ aralığı her $k \ge 1$ için bir sıfır içerir. Bütün sıfırlar basittir, dolayısıyla $W$ her birinde işaret değiştirir ve aralıktaki sıfırların sayısı tek sayıdır. Üç sıfır en az $\frac{18\pi}{10} > \pi$ uzunluğunu gerektirir. Demek ki tam olarak bir sıfır vardır. $\zeta = \big( k - \frac14 \big) \pi + v$ bu sıfır olsun. Aralığın ortası $\big( k - \frac14 \big) \pi$'dir, dolayısıyla $|v| < \frac\pi2$ ve
$$ \frac{2|v|}\pi \le |\sin v| = \big| \cos \big( \zeta - \tfrac\pi4 \big) \big| \le \frac{0.115}\zeta . $$
Demek ki $v = O(\frac1k)$ ve $\zeta = \big( k - \frac14 \big) \pi \, \big( 1 + O(k^{-2}) \big)$'dir. $a_k = - \big( \frac{3\zeta}2 \big)^{2/3}$ ve $\frac32 \big( k - \frac14 \big) \pi = \frac{3\pi(4k-1)}8$ ile bu, istenen formüldür.

| $k$ | $a_k$ | $-(3\pi(4k-1)/8)^{2/3}$ |
| --- | --- | --- |
| $1$ | $-2.3381074$ | $-2.3202508$ |
| $2$ | $-4.0879494$ | $-4.0818100$ |
| $3$ | $-5.5205598$ | $-5.5171639$ |
| $10$ | $-12.8287768$ | $-12.8281442$ |
:::

::: solution exr:sdpt-debye-oscillating
@eq:sdpt-bessel-contour içindeki üs, $f(w) = \frac{\sinh w}{\cos\beta} - w$ ile $nf(w)$'dir. $\pm i\beta$ noktaları eyer noktalarıdır ve
$$ f(\pm i\beta) = \pm i(\tan\beta - \beta) , \qquad f''(\pm i\beta) = \pm i \tan\beta . $$

*Yol.* Verilen yol, $c = \delta(\pi - \beta)$ ile $c - i\pi$'den $c + i\pi$'ye gider ve iki eyer noktasından da geçer. $u = \delta(|v| - \beta)$ olsun. Üzerinde
$$ \operatorname{Re} f = \frac{\sinh u \cos v}{\cos\beta} - u = u \, \Big( \frac{\sinh u}{u} \cdot \frac{\cos v}{\cos\beta} - 1 \Big) . $$
$\delta$ küçükse, $|v| \ne \beta$ için bunun negatif olduğunu gösteriyoruz. $|v| < \beta$ için $u < 0$ ve $\cos v > \cos\beta$'dır, dolayısıyla parantez pozitiftir. $|v| > \beta$ için $u > 0$'dır ve parantezin negatif olması gerekir. $\cos v \le 0$ ise bu açıktır. $\cos v > 0$ olsun. $\frac{\cos\beta - \cos v}{|v| - \beta}$ oranı $\beta < |v| \le \frac\pi2$ için pozitiftir ve $|v| \to \beta$ için $\sin\beta > 0$'a yakınsar. Demek ki en az bir $\kappa > 0$ kadardır. $\delta \pi \le 1$ ise $u \le 1$ ve $\frac{\sinh u}u \le 1 + u^2$'dir. Demek ki $\varepsilon = |v| - \beta$ ile parantez en çok şudur:
$$ (1 + \delta^2 \varepsilon^2) \Big( 1 - \frac{\kappa\varepsilon}{\cos\beta} \Big) - 1 \le \varepsilon \, \Big( \delta^2 \varepsilon - \frac{\kappa}{\cos\beta} \Big) < 0 $$
Bu, $\varepsilon \le \pi$ olduğundan küçük bir $\delta$ için geçerlidir.

*İki terim.* Yolu, $\operatorname{Re} f < 0$ olan $v = 0$'da böleriz. Her yarı, $\operatorname{Re} f = 0$ olan bir eyer noktası içerir ve geri kalanında $\operatorname{Re} f < 0$'dır, dolayısıyla @thm:sdpt-saddle uygulanır. Küçük $\delta$ için $i\beta$'daki $\omega$ yönü $i$'ye, $1$ tarafından yakındır; $-i\beta$'da ise $i$'ye $-1$ tarafından yakındır. $i\beta$'da $f'' \omega^2$ çarpımının argümanı $\frac\pi2 + 2\arg\omega$, $\pi$ ile $\frac{3\pi}2$ arasındadır, dolayısıyla gerçek kısmı negatiftir. $-i\beta$'da bu, simetri gereğince geçerlidir. @eq:sdpt-saddle içindeki, argümanlarının $\arg\omega$'dan farkı $\frac\pi4$'ten küçük olan kökler, $e^{i\pi/4}$ ve $e^{3i\pi/4}$ çarpı $\sqrt{\frac{2\pi}{n \tan\beta}}$'dır. $\psi = n(\tan\beta - \beta) + \frac\pi4$ olsun. $e^{3i\pi/4} = -e^{-i\pi/4}$ olduğundan iki terimin toplamı şudur:
$$ \frac{1}{2\pi i} \sqrt{\frac{2\pi}{n\tan\beta}} \; \big( e^{i\psi} - e^{-i\psi} \big) = \sqrt{\frac{2}{\pi n \tan\beta}} \, \sin\psi , $$
ve $\sin\psi = \cos \big( n(\tan\beta - \beta) - \frac\pi4 \big)$'tür. Hataların bağıl büyüklüğü her terimde $O(\frac1n)$'dir. $\beta = 1$ ve $n = 40$ için formül $-0.0896554$ verir ve değer $-0.0894907$'dir.
:::

::: solution exr:sdpt-coefficient-bound
1. $|\tau| \le r$ için $|\varepsilon| \le \frac12$ ile $p(\tau) = p_0(1 + \varepsilon)$'dur. Demek ki $s = \frac{n+\alpha}\mu$ ile $p(\tau)^{-s}$ esas kuvveti orada holomorftur ve $|p(\tau)^{-s}| = |p(\tau)|^{-s} \le \big( \frac{2}{p_0} \big)^s$'dir. Cauchy kestirimleri (@thm:cif-estimates) gereğince $q \, p^{-s}$ içinde $\tau^n$'nin katsayısı en çok $M \big( \frac2{p_0} \big)^s r^{-n}$'dir. @eq:sdpt-cn gereğince $c_n$ sayısı bu katsayının $\frac1\mu$ katıdır.
2. $s = \frac{n + \alpha}\mu$ olsun. $n$ numaralı terim için sınır şudur:
$$ B_n = \frac M\mu \, \Gamma(s) \, r^{-n} \Big( \frac{2}{p_0 x} \Big)^s . $$
$0 \le \theta \le 1$ için $\Gamma(s + \theta) \le \Gamma(s)^{1-\theta} \, \Gamma(s + 1)^\theta = s^\theta \, \Gamma(s)$'dir, çünkü $\Gamma$ logaritmik dışbükeydir (@prop:gmfn-gamma-log-convex). $\theta = \frac1\mu$ ile
$$ \frac{B_{n+1}}{B_n} \le s^{1/\mu} \, \frac1r \Big( \frac{2}{p_0 x} \Big)^{1/\mu} = \Big( \frac{2s}{p_0 r^\mu x} \Big)^{1/\mu} , $$
ve bu, $s \le \frac12 \, p_0 \, r^\mu x$ için en çok 1'dir.
:::

::: solution exr:sdpt-transition
1. $|a| \le a^*$ ve $x = n + an^{1/3} > 0$ olsun. @eq:sdpt-bessel-contour formülünü @prop:sdpt-cauchy-bessel içindeki $P$ yoluyla kullanırız. Bu yol, $e^{\mp i\pi/3}$ yönlerindeki ışınların üzerinde, uzunlukları $R$ olan iki doğru parçasından oluşur. Üs şudur:
$$ x \sinh w - nw = n(\sinh w - w) + an^{1/3} \sinh w . $$
$w = (2/n)^{1/3} t$ koyarız. O zaman
$$ \Big( \frac n2 \Big)^{1/3} J_n(x) = \frac{1}{2\pi i} \int_{P_n} e^{E_n(t, a)} \, dt , $$
Burada $P_n$, @prop:sdpt-airy-integral içindeki $C$ yolunun $|t| \le (n/2)^{1/3} R$ olan parçasıdır. Sabit bir $t$ için üssün birinci parçası $\frac{t^3}3$'e, ikincisi $2^{1/3} at$'ye, $|a| \le a^*$ için düzgün olarak, yakınsar. Sınır için $K = \max_{|w| \le R} \big| \frac{\sinh w}w \big|$ olsun. @eq:sdpt-cubic-bound ve oradaki $\kappa > 0$ sayısıyla
$$ \operatorname{Re} E_n(t, a) \le -\kappa n |w|^3 + a^* K n^{1/3} |w| = -2\kappa |t|^3 + 2^{1/3} a^* K |t| . $$
Sağ tarafın üsteli $C$ üzerinde integrallenebilirdir ve $n$ ile $a$'ya bağlı değildir. Her $t$ için $D_n(t)$, $e^{E_n(t, a)}$ ($t \notin P_n$ için 0) ile $e^{t^3/3 + 2^{1/3} at}$ arasındaki farkın modülünün $|a| \le a^*$ üzerindeki supremumu olsun. O zaman $D_n(t) \to 0$'dır ve $-\frac13 |t|^3 \le -2\kappa |t|^3$ olduğundan $D_n$ en çok integrallenebilir iki fonksiyonun toplamıdır. @thm:mct-dominated gereğince $\int_C D_n \, |dt| \to 0$'dır. Demek ki limit düzgündür ve şudur:
$$ \frac{1}{2\pi i} \int_C e^{t^3/3 + 2^{1/3} at} \, dt = \mathrm{Ai} \big( {-2^{1/3}} a \big) . $$
2. *$n$'ye kadar sıfır yoktur.* $\vartheta = x \frac{d}{dx}$ yazın. Bessel denklemi (@eq:frob-bessel) $\vartheta^2 J_n = (n^2 - x^2) J_n$'dir. Kuvvet serisi gereğince $J_n$ ve $\vartheta J_n$ küçük $x > 0$ için pozitiftir. $J_n > 0$ ve $x \le n$ olduğu sürece $\vartheta^2 J_n \ge 0$'dır, dolayısıyla $\vartheta J_n$ azalmaz ve pozitif kalır. O zaman $J_n$ artar. Demek ki $J_n$'nin $(0, n]$ içinde sıfırı yoktur.

*İlk sıfır.* $b = 2^{-1/3} |a_1| = 1.855757$ olsun, dolayısıyla $a \mapsto \mathrm{Ai}(-2^{1/3} a)$, $[0, b)$ üzerinde pozitiftir ve $b$'de basit bir sıfırı vardır. $\varepsilon > 0$ küçük olsun. $[0, b - \varepsilon]$ üzerinde bu fonksiyonun pozitif bir minimumu vardır ve $b + \varepsilon$'da negatiftir. 1. madde gereğince bütün büyük $n$'ler için $J_n(n + an^{1/3})$ fonksiyonu $0 \le a \le b - \varepsilon$ için pozitif, $a = b + \varepsilon$ için negatiftir. Demek ki $n + (b - \varepsilon) n^{1/3} < j_n < n + (b + \varepsilon) n^{1/3}$'tür. Bu, her $\varepsilon$ için geçerlidir.

$n = 100$ için biçim $100 + 1.855757 \cdot 100^{1/3} = 108.6137$ verir; bu, $j_{100}$'den $0.22$ küçüktür.
:::

::: solution exr:sdpt-airy-program
1. `examples/N23/steepest` paketinin `Airy` fonksiyonu @eq:sdpt-airy-rule formülüdür.

```go file=examples/N23/steepest/path.go region=airy
// Airy returns the trapezoidal rule with the step h and the nodes 0, h, ...,
// (n-1)h for the integral of Ai(x) on the path of steepest descent. The
// argument of x must be between -pi/3 and pi/3.
func Airy(x complex128, h float64, n int) complex128 {
    zeta := 2 * x * cmplx.Sqrt(x) / 3
    sum := cmplx.Exp(-zeta) / 2
    for k := 1; k < n; k++ {
        t := complex(float64(k)*h, 0)
        sum += cmplx.Exp(-zeta*cmplx.Cosh(3*t)) * cmplx.Cosh(t)
    }
    return cmplx.Sqrt(3*x) * complex(h/math.Pi, 0) * sum
}
```

25 basamakla $\mathrm{Ai}(2 + i) = 0.0016977668572655 - 0.0407180170532240 \, i$'dir.

| $N$ | $h$ | Sonuç | Bağıl hata |
| --- | --- | --- | --- |
| $5$ | $0.17$ | $0.0016990373 - 0.0407211800 \, i$ | $8.4 \cdot 10^{-5}$ |
| $10$ | $0.1$ | $0.0016977651 - 0.0407180114 \, i$ | $1.5 \cdot 10^{-7}$ |
| $20$ | $0.06$ | $0.0016977669 - 0.0407180171 \, i$ | $2.9 \cdot 10^{-13}$ |

2. $h$ ve $\frac h2$ ile, aynı $Nh$ için hesaplayın. Doğru basamakların sayısı iki katına çıkar, dolayısıyla fark birinci sonucun hatasını gösterir. Sonra, toplamın sonunun önemli olmadığını görmek için daha büyük bir $Nh$ ile hesaplayın.
3. Baş terim, $\%2.7$ bağıl hatayla $0.0011070 - 0.0416495 \, i$'dir. $u_1$'li terimle hata $\%0.57$'dir. Açılım yalnızca daha büyük $|x|$ için daha iyidir.
:::

::: solution exr:sdpt-lean
$F(t) = t \, (1 - t^2)^{n+1}$ olsun. O zaman
$$ F'(t) = (1 - t^2)^{n+1} - 2(n + 1) \, t^2 (1 - t^2)^n = (2n + 3)(1 - t^2)^{n+1} - (2n + 2)(1 - t^2)^n , $$
Çünkü $t^2 = 1 - (1 - t^2)$'dir. Ayrıca $F(1) = F(-1) = 0$'dır.

```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic

open intervalIntegral

theorem peak_recurrence (n : ℕ) :
    (2 * n + 3 : ℝ) * ∫ t in (-1 : ℝ)..1, (1 - t ^ 2) ^ (n + 1)
      = (2 * n + 2 : ℝ) * ∫ t in (-1 : ℝ)..1, (1 - t ^ 2) ^ n := by
  have hd (t : ℝ) : HasDerivAt (fun t : ℝ => t * (1 - t ^ 2) ^ (n + 1))
      ((2 * n + 3 : ℝ) * (1 - t ^ 2) ^ (n + 1)
        - (2 * n + 2 : ℝ) * (1 - t ^ 2) ^ n) t := by
    have h := (hasDerivAt_id t).mul
      ((((hasDerivAt_id t).pow 2).const_sub 1).pow (n + 1))
    refine HasDerivAt.congr_deriv h ?_
    simp only [Pi.pow_apply, id, Nat.add_sub_cancel]
    push_cast
    ring
  have hi (k : ℕ) (c : ℝ) : IntervalIntegrable
      (fun t : ℝ => c * (1 - t ^ 2) ^ k) MeasureTheory.volume (-1) 1 :=
    (by fun_prop : Continuous fun t : ℝ => c * (1 - t ^ 2) ^ k).intervalIntegrable _ _
  have h := integral_eq_sub_of_hasDerivAt (fun t _ => hd t)
    ((hi (n + 1) _).sub (hi n _))
  rw [integral_sub (hi (n + 1) _) (hi n _), integral_const_mul,
    integral_const_mul] at h
  norm_num at h
  linarith
```
:::
