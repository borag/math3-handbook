---
title: "Çözümler"
source: content/C6-signal-processing/04-filters/solutions.md
source_hash: "da1a6d46"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fltr-opening
1. $\omega = \frac{2\pi \cdot 1000}{44\,100} = 0.1425 = 0.0454\pi$.
2. Hiçbir şey. 200 Hz'deki kazanç herhangi bir sayı olabilir.
3. Kazancın karesi alınır. Demek ki durdurma bandı hatası en çok $0.0001$'dir; bu, 80 dB'dir. Geçirme bandında kazanç $(1 - \delta_p)^2$ ile $(1 + \delta_p)^2$ arasındadır, dolayısıyla hata en çok $2\delta_p + \delta_p^2$'dir.
:::

::: answer chk:fltr-ideal
1. $h[0] = \frac13$, $h[1] = \frac{\sqrt3}{2\pi} = 0.2757$, $h[2] = \frac{\sqrt3}{4\pi} = 0.1378$ ve $h[3] = 0$.
2. Darbe yanıtını döndürür; katsayıları $0$'da $\frac12$, başka yerde $\frac{\sin(\pi n/2)}{\pi n}$'dir. Enerji $\frac{1}{2\pi} \int \lvert m \rvert^2 = \frac12$'dir, yani $\delta$'nın enerjisinin yarısıdır.
3. İdeal filtre nedensel değildir. Boşluğu olan, kararlı, ama nedensel olmayan bir filtre, yanıtı $\max(0, 1 - \frac{2\lvert \omega \rvert}{\pi})$ olan filtredir. Bunun grafiği sıçramasız doğru parçalarından oluşur. Demek ki Fourier katsayıları, bir sabitle $\frac{1}{n^2}$'nin çarpımını aşmaz ve $\ell^1$'dedir.
:::

::: answer chk:fltr-linear-phase
1. $M = 1$ ile antisimetriktir, dolayısıyla IV. tiptendir. $\omega = 0$'daki sıfır zorunludur.
2. $M = 90$, dolayısıyla 45 örnek ya da $5.6$ milisaniye.
3. $(h * g)[M + N - n] = \sum_k h[M - k]\, g[N - (n - k)] = (h * g)[n]$. IV. tip için iki çarpan da işaret değiştirir, dolayısıyla $h * h$ simetriktir. $2M + 1$ katsayısı vardır, dolayısıyla I. tiptendir.
:::

::: answer chk:fltr-window
1. Pencere $\lvert n \rvert \le K$ için $1$, başka yerde $0$'dır. Dönüşümü Dirichlet çekirdeğidir ve formül, bir kısmi Fourier toplamının bu çekirdekle evrişim olduğunu söyler.
2. Geçiş bandının genişliği yaklaşık yarıya iner. Zayıflama, $\beta$'ya bağlı olduğundan, yaklaşık aynı kalır.
3. $\beta = 0.5842 \cdot 9^{0.4} + 0.07886 \cdot 9 = 2.117$. $\frac{22}{0.71785} = 30.6$ ile $M = 31$, dolayısıyla 32 katsayı elde ederiz.
:::

::: answer chk:fltr-least-squares
1. Kutunun ortalaması, $a_0 = \frac{\omega_c}{\pi}$.
2. $Q_{00} = \frac{2\pi}{3}$ ve $b_0 = \frac\pi3$, dolayısıyla $a_0 = \frac12$. $Q_{11} = \frac\pi3 + \frac{\sqrt3}{4} = 1.4802$ ve $b_1 = \sin \frac\pi3 = 0.8660$, dolayısıyla $a_1 = 0.5851$.
3. Durdurma bandında $W = 100$, geçirme bandında $W = 1$. Bu ağırlıkla durdurma bandındaki $0.001$'lik bir hata, geçirme bandındaki $0.01$'lik bir hata kadar hesaba katılır.
:::

::: answer chk:fltr-equiripple
1. En iyi sabit, en küçük ve en büyük değerin ortalaması olan $\frac32$'dir. $x - \frac32$ hatası $0$'da $-\frac32$, $3$'te $\frac32$'dir ve $r = 1$ ile iki nokta yeter.
2. Burada $r = K + 1 = 4$'tür ve dönüşümlü işaretli $r + 1 = 5$ nokta vardır. @prop:fltr-lower-bound gereğince $E \ge 0.1$'dir. Bir üst sınır için, en az $0.3$ olan, $X$'in bütünü üzerindeki en büyük hata gerekir.
3. Daha az noktayla $r + 1$ almaşma noktası olamaz. Tam olarak $r$ noktayla bir polinom bütün değerlerden geçer ve hata $0$'dır. $r$'den az noktayla böyle sonsuz sayıda polinom vardır ve biriciklik bozulur.
:::

::: answer chk:fltr-wiener
1. Ortalama $0$'dır ve $c_x[k] = \frac12 \cos \omega_0 k$'dir. Bu $\ell^1$'de değildir, dolayısıyla dizinin bizim anlamımızda bir yoğunluğu yoktur. Bütün gücü $\pm\omega_0$ frekanslarındadır.
2. Kazancın karesi $\cos^2 \frac\omega2$'dir. Demek ki yoğunluk $0$'da $1$, $\pi$'de $0$'dır.
3. Her frekansta $\hat h = \frac14$. Filtre $\frac14$ ile çarpar, çünkü hiçbir frekans bir başkasından daha iyi değildir.
:::

::: answer chk:fltr-lms
1. $h_{n+1} = h_n + \mu(3 - h_n)$, dolayısıyla $h_n = 3 - 3(1 - \mu)^n$. $0 < \mu < 2$ için $3$'e yakınsar ve $\mu = 1$ tek bir adım sonra oradadır.
2. $R$'nin bütün elemanları 4 katına çıkar. Aynı davranışı elde etmek için $\mu$'yü $4$'e bölün.
3. Katsayılar hiç yerinden oynamaz. $R$ matrisi $0$'dır, dolayısıyla pozitif tanımlı değildir ve $h^*$ belirlenmez.
:::

## Alıştırmalar

::: solution exr:fltr-read
1. $\omega_p = 0.3\pi$ ve $\omega_s = 0.5\pi$. Hatalar yaklaşık $\delta_p = 0.10$ ve $\delta_s = 0.05$'tir. Hesaplanan değerler $0.1014$ ve $0.0507$'dir, dolayısıyla zayıflama $25.9$ dB'dir.
2. 3'ü geçirme bandında ve 4'ü durdurma bandında olmak üzere 7 ekstrem nokta vardır ve hatanın işaretleri dönüşümlüdür. 11 katsayı için $K = 5$ ve $r + 1 = 7$'dir. Demek ki @thm:fltr-alternation gereğince bu, geçirme bandında $1$ ve durdurma bandında $2$ ağırlığı için en iyi filtredir.
:::

::: solution exr:fltr-one-two-one
$A(\omega) = 2 + 2 \cos \omega = 4 \cos^2 \frac\omega2$. Filtre, $M = 2$ ile I. tiptendir. Kazanç $4$, $2$ ve $0$'dır. $\pi$'deki sıfırı tip zorunlu kılmaz: $(1, 4, 1)$ katsayılarının oradaki kazancı $2$'dir.
:::

::: solution exr:fltr-sixty-decibels
Büyüklük $10^{60/20} = 1000$'e, enerji $10^6$'ya bölünür. $50$ çarpanı için $20 \log_{10} 50 = 34.0$ dB gerekir.
:::

::: solution exr:fltr-high-pass
1. $\hat g(\omega) = \sum_n h[n]\, e^{i\pi n} e^{-in\omega} = \hat h(\omega - \pi)$.
2. Gerçek $h$ için $g$'nin $\omega$'daki kazancı, $h$'nin $\pi - \omega$'daki kazancıdır. Demek ki geçirme bandı $\delta_p$ hatasıyla $[\pi - \omega_p, \pi]$, durdurma bandı $\delta_s$ ile $[0, \pi - \omega_s]$'dir. Geçiş bandı genişliğini korur.
3. $g[M - n] = (-1)^{M-n} h[M - n] = (-1)^M (-1)^n h[n] = (-1)^M g[n]$'dir. Demek ki I. tip I. tipi, II. tip IV. tipi verir. II. tipin $\pi$'deki zorunlu sıfırı, IV. tip için olması gerektiği gibi, $0$'a taşınır.
:::

::: solution exr:fltr-type-two
$M = 2K + 1$ olsun. @eq:fltr-symmetric içindeki $n$ ve $M - n$ terimleri eşittir ve $n = K - k$ için $\frac M2 - n = k + \frac12$'dir. Demek ki $A(\omega) = \sum_{k=0}^{K} 2h[K - k] \cos (k + \frac12)\omega$'dır.
$$ \cos (k + \tfrac12)\omega + \cos (k - \tfrac12)\omega = 2 \cos k\omega \cos \tfrac\omega2 $$
eşitliğinden, her $\cos (k + \frac12)\omega$, $\cos \frac\omega2$ ile $\cos \omega$'nın bir polinomunun çarpımıdır: $k = 0$ için polinom $1$'dir ve formül $k$ durumunu $k - 1$ durumundan verir. Toplam aynı biçimdedir. $\omega = \pi$'de $\cos \frac\pi2$ çarpanı $0$'dır.
:::

::: solution exr:fltr-window
Sonlu $w$ sinyalinin dönüşümü sonlu bir toplamdır, dolayısıyla onu integralle yer değiştirebiliriz:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat h(\nu) \sum_n w[n]\, e^{-in(\omega - \nu)}\, d\nu = \sum_n w[n]\, e^{-in\omega} \cdot \frac{1}{2\pi} \int_{-\pi}^{\pi} \hat h(\nu)\, e^{in\nu}\, d\nu . $$
Son çarpan, $\ell^2$'deki ters çevirme formülü gereğince $h[n]$'dir ve toplam $\hat g(\omega)$'dır. $w$'nin sonlu olduğunu yer değiştirme için kullandık. $\hat h \in L^2(-\pi, \pi)$ sınırlı bir aralık üzerinde integrallenebilir olduğundan integraller vardır.
:::

::: solution exr:fltr-kaiser-eighty
$\beta = 0.1102 \cdot 71.3 = 7.857$ ve $\frac{72}{2.285 \cdot 0.05\pi} = 200.6$'dır, dolayısıyla $M = 201$'dir ve filtrenin 202 katsayısı vardır. I. tip, çift sayı olan bir $M$ gerektirir, dolayısıyla $M = 202$ ve 203 katsayı. Gecikme 101 örnektir; bu, $12.6$ milisaniyedir.
:::

::: solution exr:fltr-two-taps
Denklemler $2h[0] + 0.9\, h[1] = 1$ ve $0.9\, h[0] + 2h[1] = 0.9$'dur. Determinant $4 - 0.81 = 3.19$'dur, dolayısıyla $h[0] = \frac{2 - 0.81}{3.19} = 0.3730$ ve $h[1] = \frac{1.8 - 0.9}{3.19} = 0.2821$'dir. @eq:fltr-error-tap gereğince hata $h[0] = 0.3730$'dur. Tek katsayı için $2h[0] = 1$ ve hata $\frac12$'dir.
:::

::: solution exr:fltr-predict
1. $k \ge 0$ için $g[k] = c_x[k + 2] = 0.81\, c_x[k]$'dir. Demek ki $h = (0.81, 0, \dots, 0)$ denklemleri çözer. $(0.9^{\lvert j - k \rvert})$ matrisi pozitif tanımlıdır, çünkü her $x[n]$, daha önceki bütün değerlerle ilişkisiz olan yeni $\sqrt{0.19}\, w[n]$ sayısını içerir. Demek ki katsayıları sıfırdan farklı olan bir bileşimin ortalama karesi hiçbir zaman $0$ değildir. Hata $1 - 0.81^2 = 0.3439$'dur.
2. $d[n] = x[n+1]$ için $0 \le k < L$ iken $g[k] = c_x[k+1] = 0.9\, c_x[k]$'dir. $d[n] = x[n]$ için sağ taraf $c_x[k]$'dir. Matris aynıdır, dolayısıyla bütün katsayılar $0.9$ ile çarpılır.
3. $h$, $x[n]$ için katsayılar olsun, dolayısıyla $e = 1 - \sum_k h[k]\, c_x[k]$'dir. Öngörünün hatası $1 - \sum_k 0.9\, h[k] \cdot 0.9\, c_x[k] = 1 - 0.81(1 - e) = 0.19 + 0.81\, e$'dir. $L = 2$ için bu, $0.19 + 0.81 \cdot 0.37304 = 0.4922$'dir.
:::

::: solution exr:fltr-two-intervals
$c = \cos \frac\pi4 = \frac{\sqrt2}{2}$ koyun. $x = \cos \omega$ cinsinden bantlar, $1$ istediğimiz $[c, 1]$ ve $0$ istediğimiz $[-1, -c]$'dir. $p(x) = \frac12 + ax$'i deneyin. $c$ ve $1$'deki hatalar $\frac12 - ac$ ve $\frac12 - a$'dır. $a = \frac{1}{1 + c} = 2 - \sqrt2 = 0.5858$ için bunlar, $\frac32 - \sqrt2 = 0.0858$ büyüklüğüyle, zıt işaretlidir. Hata her aralıkta doğrusaldır. $-1, -c, c, 1$'de bu büyüklükte $+, -, +, -$ değerlerini alır, dolayısıyla 4 noktada almaşır. $1$ derecesi için üç nokta yeter ve @thm:fltr-alternation, $p$'nin en iyi olduğunu söyler. Filtre katsayıları $\frac a2 = 0.2929$ ile $(\frac a2, \frac12, \frac a2)$'dir.

Kesilmiş ideal filtrede $p(x) = \frac12 + \frac2\pi x$'tir ve $x = 1$'deki hata $\frac2\pi - \frac12 = 0.137$'dir.
:::

::: solution exr:fltr-least-squares
1. $A = \sum_k a_k \cos k\omega$ ile $W(A - D)^2 = WA^2 - 2WDA + WD^2$ olarak çarpın ve integral alın. $W$ ve $D$ sınırlı olduğundan bütün integraller vardır.
2. $a^{\mathsf T} Q a = \int_0^\pi W A^2\, d\omega \ge 0$. Bu $0$ ise hemen hemen her yerde $WA^2 = 0$'dır, dolayısıyla $W > 0$ olan kümenin hemen hemen her noktasında $A = 0$'dır. Bu kümenin ölçüsü pozitiftir, dolayısıyla $A$'nın $[0, \pi]$ içinde sonsuz sayıda sıfırı vardır. Ama bir $p$ polinomuyla $A(\omega) = p(\cos \omega)$'dır ve $\cos$, $[0, \pi]$ üzerinde birebirdir. Demek ki $p = 0$'dır. $T_0, \dots, T_K$ polinomları doğrusal bağımsızdır, dolayısıyla $a = 0$'dır. Yalnızca bir noktada $W \ne 0$ ise bütün integraller $0$ ve $Q = 0$'dır.
3. $Q$ simetrik ve pozitif tanımlıdır, dolayısıyla tersinirdir. $Qa^* = b$ olsun. O zaman şu geçerlidir:
$$ J(a) = (a - a^*)^{\mathsf T} Q (a - a^*) - b^{\mathsf T} a^* + \int_0^\pi W D^2\, d\omega . $$
Birinci terim $a \ne a^*$ için pozitif, $a = a^*$ için $0$'dır.
:::

::: solution exr:fltr-lower-bound
$m = \min_i \lvert e(x_i) \rvert > 0$ olsun ve $E < m$ olduğunu varsayın. Hatası $e_q = W(f - q)$ ve $\lVert e_q \rVert = E < m$ olan en iyi $q$ polinomunu alın. O zaman $e - e_q = W(q - p)$'dir. $x_i$'de $\lvert e_q(x_i) \rvert < \lvert e(x_i) \rvert$'dir, dolayısıyla $e(x_i) - e_q(x_i)$'nin işareti $e(x_i)$'ninkidir ve bu sayı $0$ değildir. $W > 0$ olduğundan $q - p$ polinomunun $x_0 < \dots < x_r$'deki işaretleri dönüşümlüdür. Ara değer teoremi gereğince $r$ tane $(x_{i-1}, x_i)$ aralığının her birinde bir sıfırı vardır. Sıfır, $X$'in bir boşluğunda olabilir, ama bunun önemi yoktur, çünkü $q - p$, $\mathbb{R}$'nin bütününde tanımlıdır. Derecesi en çok $r - 1$ olan ve $r$ sıfırı bulunan bir polinom $0$'dır. Bu, $x_i$'lerdeki sıfırdan farklı değerleriyle çelişir. Demek ki $m \le E$'dir.
:::

::: solution exr:fltr-wiener-infinite
1. $u[n]$ ve $v[n]$ sayıları, $x[k]$'lerin ve $w[k]$'lerin sonlu bileşimlerinin karesel ortalamada limitleridir. Demek ki $\mathbb{E}\, [u[n]\, \overline{v[n]}] = 0$'dır ve farkın ortalama karesi $\mathbb{E}\, \lvert u[n] \rvert^2 + \mathbb{E}\, \lvert v[n] \rvert^2 = c_u[0] + c_v[0]$'dır. @eq:fltr-filtered-density gereğince $S_u = \lvert 1 - \hat h \rvert^2 S_x$ ve $S_v = \lvert \hat h \rvert^2 S_w$'dir. $c[0]$ sayısı yoğunluğun ortalamasıdır, dolayısıyla hata şudur:
$$ \frac{1}{2\pi} \int_{-\pi}^{\pi} \big( \lvert 1 - \hat h \rvert^2 S_x + \lvert \hat h \rvert^2 S_w \big)\, d\omega . $$
2. $S = S_x + S_w > 0$ ve gerçek olan $q = \frac{S_x}{S}$'yi koyun. Sol taraf $S \lvert \hat h \rvert^2 - 2 S_x \operatorname{Re} \hat h + S_x$'tir. Sağ taraf $S \lvert \hat h \rvert^2 - 2 S q \operatorname{Re} \hat h + S q^2 + S_x (1 - q)$'dur. Burada $Sq = S_x$ ve $Sq^2 = S_x q$'dur, dolayısıyla iki taraf eşittir.
3. $S$ fonksiyonunun Fourier katsayıları, büyüklüklerinin toplamı sonlu olan $c_x[-n] + c_w[-n]$'dir ve $S$ hiçbir yerde $0$ değildir. @thm:gelf-wiener gereğince $\frac1S$'nin aynı türden bir serisi vardır. $S_x \cdot \frac1S$ çarpımı, $\ell^1$'deki iki dizinin evrişiminin dönüşümüdür, dolayısıyla $h_0 \in \ell^1$ ile $\hat h_0$'dır. $h = h_0$ için @eq:fltr-complete-square eşitliğinin birinci terimi $0$'dır ve hata, @eq:fltr-wiener-response içindeki ikinci integraldir. Başka her $h \in \ell^1$ için sürekli $S \lvert \hat h - \hat h_0 \rvert^2$ fonksiyonu özdeş olarak $0$ değildir, dolayısıyla integrali pozitiftir.
:::

::: solution exr:fltr-step-bound
1. $R = \begin{pmatrix} 1 & 0.9 \\ 0.9 & 1 \end{pmatrix}$ matrisinin, özvektörü $(1, 1)$ olan $1.9$ özdeğeri ve özvektörü $(1, -1)$ olan $0.1$ özdeğeri vardır. Sınır $\mu < \frac{2}{1.9} = 1.053$'tür.
2. $\lvert 1 - 1.9\mu \rvert$ ve $\lvert 1 - 0.1\mu \rvert$'nin büyüğü, $1.9\mu - 1 = 1 - 0.1\mu$ iken, yani $\mu = 1$ için en küçüktür. Çarpan her adımda $0.9$'dur. $0.9^n \le \frac{1}{1000}$'den $n \ge 65.6$, dolayısıyla 66 adım elde ederiz.
3. O zaman $R = I$'dır ve $\mu = 1$ ile ortalama hata tek bir adım sonra $0$'dır. @eq:fltr-lms-square gereğince bu adım kullanılamaz: $L = 2$ için ortalama kare $\mu < \frac12$ gerektirir. Aynı uyarı 2. madde için de geçerlidir.
:::

::: hint exr:fltr-parks-mcclellan
II. tip için $A(\omega) = \cos \frac\omega2 \cdot p(\cos \omega)$ yazın. Ağırlıklı hata $W(D - A) = W \cos \frac\omega2 \cdot \big( \frac{D}{\cos(\omega/2)} - p \big)$'dir. Durdurma bandında $D = 0$'dır ve yeni ağırlığın $0$ olduğu $\pi$ frekansı ızgaranın dışında bırakılmalıdır. 74 katsayı için $p$ polinomunun derecesi $36$'dır. Zayıflamayı pencerenin $59.26$ dB'siyle karşılaştırın.
:::

::: hint exr:fltr-lms-square
1. $e[n] = v[n] - u_n^{\mathsf T} x_n$'dir ve $u_n$, $x_n$'den ve $v[n]$'den bağımsızdır. @eq:fltr-lms-floor ile limit $\sigma^2 \big( 1 + \frac{\mu L}{2 - (L+2)\mu} \big)$'dür. Küçük $\mu$ için eklenen kesir yaklaşık $\frac{\mu L}{2}$'dir.
2. $u_{n+1} u_{n+1}^{\mathsf T}$'yi yazın, beklenen değer alın ve $\mu^2$ ile dört $x$ çarpanı içeren terimi atın. Denklemin çözümü $C = \frac{\mu\sigma^2}{2} I$'dır, dolayısıyla eklenen hata $\frac{\mu\sigma^2}{2} \operatorname{tr} R$'dir. $R$ pozitif tanımlı olduğundan çözüm biriciktir.
3. $\mu \operatorname{tr} R$'yi $0.1$ yakınında seçin ve başlangıçtan sonraki çok sayıda adım üzerinden ortalama alın.
:::

::: solution exr:fltr-exchange-run
Program `examples/C6/filters/exchange.go`'dur. Zayıflamalar $33.44$, $58.01$ ve $60.99$ dB, dönüşümlü işaretli ekstremumların sayıları 18, 34 ve 36'dır. Bu, 63 ve 67 katsayıyla, @thm:fltr-alternation teoreminin istediğinden bir fazladır. Adım sayısı ızgaraya ve ilk referansa bağlıdır ve on dolayında ya da daha azdır. Ortadaki katsayı dışında, ortadan sayılan her ikinci katsayı, yuvarlama farkıyla, $0$'dır. 33 katsayı için bu, uçlardaki iki katsayıyı $0$ yapar. @ex:fltr-equiripple bunu bantların simetrisiyle açıklar.
:::

::: solution exr:fltr-lean
```lean
import Mathlib

theorem fltr_geometric (x : ℝ) (h : |x| < 1) :
    HasSum (fun n : ℕ => x ^ n) (1 / (1 - x)) := by
  have s : Summable (fun n : ℕ => x ^ n) :=
    summable_geometric_of_abs_lt_one h
  have t : ∑' n : ℕ, x ^ n = 1 / (1 - x) := by
    rw [tsum_geometric_of_abs_lt_one h, one_div]
  exact t ▸ s.hasSum
```

`HasSum f s` ifadesi, serinin yakınsadığını ve toplamının $s$ olduğunu söyler. Mathlib toplamı $(1 - x)^{-1}$ olarak yazar ve `one_div` biçimi değiştirir.
:::
