---
title: "Çözümler"
source: content/C6-signal-processing/02-sampling/solutions.md
source_hash: "9785f57b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:smpl-opening
1. Bunlar kHz cinsinden $|1 - 8j|$ ve $1 + 8j$ sayılarıdır: $1, 7, 9, 15, 17, 23, 25$.
2. $49 - 2 \cdot 24 = 1$ ve bu $(-12, 12]$ içindedir. Tekerlek saniyede bir kez ileriye dönüyor gibi görünür.
:::

::: answer chk:smpl-spectrum
1. $\pm 5000$ kadar kaydırılmış kopyalar $5000 - 3000 = 2000$'den dışarıya doğru uzanır. Demek ki toplam $2000 \le |\xi| \le 2500$ için yanlış olabilir.
2. $\sum_n (-1)^n e^{-\pi n^2} = \sum_k e^{-\pi(k + 1/2)^2}$. Değer $0.9136$'dır. Sağda iki terim, yani $2e^{-\pi/4} = 0.9119$ yeter; sonraki ikisi $0.0017$ ekler.
:::

::: answer chk:smpl-space
1. $\operatorname{sinc}(t)$ ve $\operatorname{sinc}(t - 3)$ fonksiyonları ortogonaldir, dolayısıyla birinci integral $0$'dır. $F = 2$ ve $n = 0$ için $\sqrt2 \operatorname{sinc}(2t)$'nin normu $1$'dir, dolayısıyla ikinci integral $\frac12$'dir.
2. İkisi de $0$'dır. Hiç filtre kullanılmadığı hâlde burada iki hata eşittir.
:::

::: answer chk:smpl-oversampling
1. Evet. Tek sayı olan $n$'ler üzerinden $|\operatorname{sinc}(\frac n2)| = \frac{2}{\pi|n|}$ büyüklüklerinin toplamı sonsuzdur. $\operatorname{sinc}(\frac n2)$'nin işaretlerini taşıyan $\varepsilon$ büyüklüğündeki hatalar sınırsız birikir. @thm:smpl-missing teoreminin ispatında daha pürüzsüz bir $\hat g$ bunu onarır.
2. Sonsuz bir $E$ için $V$ fonksiyonu, bir çarpan farkıyla, artık bir polinom değildir. $v = 0$ olmadan $\frac\pi\lambda < |\omega| \le \pi$ kümesinin tamamında $0$ olabilir. Örneğin $E$ bütün tam sayılar ve $v$, $f$'nin örnekleri olsun.
:::

::: answer chk:smpl-hold
1. $k \ne 0$ olan $kF$ katlarında. Bir sabit aynı sabit olarak kalır ve $0$ frekansının bütün kopyaları çarpanın sıfırlarına düşer.
2. $4$'e bölünür.
:::

::: answer chk:smpl-quantization
1. Adım $\frac{2}{4096} = 0.000488$ volt, en büyük hata bunun yarısı, yani $0.000244$ volttur.
2. Titretme gürültüsü olmadan çıktı $0$'dır ve hata her zaman $-0.3\, \Delta$'dır. Çıkarılan titretme gürültüsüyle hata $(-\frac\Delta2, \frac\Delta2]$ üzerinde düzgün dağılmıştır.
:::

::: answer chk:smpl-sigma-delta
1. Bitler $1, 1, -1, 1, 1, 1, -1, 1$'dir; durumlar $-\frac12, -1, \frac12, 0$ ve sonra yine aynılarıdır. Ortalama $\frac{6 - 2}{8} = \frac12$'dir.
2. Her adım duruma $x[n] - q[n] \ge 1.1 - 1 = 0.1$ ekler. Demek ki durum sınırsız büyür. Bir bit, adım başına $1$'den fazlasını ödeyemez.
:::

::: answer chk:smpl-irregular
1. $B = 10$ ve $\frac aB = 3$ bir tam sayıdır, dolayısıyla hız $20$ kHz'dir. $33 - 40 = -7$ olduğundan ton $7$ kHz'e katlanır.
2. $h - h(t_j)$ fonksiyonu, uzunluğu $\delta$'ya kadar olan bir aralığın sol ucunda $0$ olurdu. Yansıtmadan sonra aralığın uzunluğu $2\delta$'dır, dolayısıyla çarpan $2\delta W$ olurdu. Yöntem $\frac{1}{2W}$'nin altında boşluklar isterdi.
:::

::: answer chk:smpl-rate
1. $\cos(\frac{3\pi \cdot 2n}{4}) = \cos(\frac{3\pi n}{2}) = \cos(\frac{\pi n}{2})$. Ton katlanır, çünkü $\frac{3\pi}{4} > \frac\pi2$'dir.
2. $\frac{32\,000}{48\,000} = \frac23$, dolayısıyla $L = 2$ ve $M = 3$'tür. Bant, $24\,000$ ve $16\,000$ Hz'in küçük olanında, yani $16\,000$ Hz'de biter.
:::

## Çözümler

::: solution exr:smpl-five-thousand
Burada $r = 5000 > 4000$'dir, dolayısıyla $\nu_0 = 3000$ ve $s = -1$ olur. $3000$ Hz duyarsınız ve örnekler $-\sin(2\pi \cdot 3000\, t)$'nin örnekleridir. $n = 0, 1, 2$ için iki liste de $0$, $\sin(\frac{5\pi}{4}) = -\sin(\frac{3\pi}{4}) = -0.7071$ ve $\sin(\frac{5\pi}{2}) = -\sin(\frac{3\pi}{2}) = 1$'dir.
:::

::: solution exr:smpl-eighty-decibels
$6.0206\, B + 1.7609 \ge 80$, yani $B \ge 12.995$ gerekir. Bu, $6.0206 \cdot 13 + 1.7609 = 80.03$ dB oranıyla $B = 13$ verir.
:::

::: solution exr:smpl-every-second
1. $w[n] = \frac12(1 + (-1)^n)$ ve $(-1)^n = e^{-i\pi n}$'dir. Demek ki dönüşüm $\frac12 \sum_n x[n]\, e^{-in\omega} + \frac12 \sum_n x[n]\, e^{-in(\omega + \pi)}$'dir.
2. $|\omega| < \frac\pi2$ için ikinci terim $0$'dır, çünkü o zaman $\omega + \pi$'nin $2\pi$'nin her katına uzaklığı $\frac\pi2$'den büyüktür. $|\omega| < \frac\pi2$ için kazancı $2$ ve başka her yerde $0$ olan ideal filtre $\hat x(\omega)$'yı geri verir.
:::

::: solution exr:smpl-radio-band
$B = 20$ ve $\frac aB = 4.4$'tür, dolayısıyla $m = 4$ olur. Hız, $\frac45 \cdot 108 = 86.4$ MHz'den $108$ MHz'e kadar olan daha geniş bant için, $\frac{2 \cdot 108}{5} = 43.2$ MHz'dir. $100 - 2 \cdot 43.2 = 13.6 < 21.6$ olduğundan istasyon $13.6$ MHz'e katlanır.
:::

::: solution exr:smpl-folding
*Madde 1.* $2\pi(\nu - jF)\frac nF = 2\pi\nu\frac nF - 2\pi jn$. Kosinüsün periyodu $2\pi$'dir ve kosinüs çift bir fonksiyondur.

*Madde 2.* $q = \lfloor \nu/F \rfloor$ olsun; o zaman $\nu = qF + r$ olur. $r \le \frac F2$ ise $j = q$ alın; $|\nu - jF| = r$ olur. $r > \frac F2$ ise $j = q + 1$ alın; $|\nu - jF| = F - r < \frac F2$ olur. Demek ki $\nu_0$ istediğimiz biçimdedir.

$j \ne k$ olmak üzere $|\nu - jF|$ ve $|\nu - kF|$'nin ikisi de $[0, \frac F2]$ içinde olsun. Üçgen eşitsizliği gereğince $F \le |j - k| F \le |\nu - jF| + |\nu - kF| \le F$ olur. Demek ki her yerde eşitlik vardır ve iki sayı da $\frac F2$'dir. Dolayısıyla, onu iki $j$ tam sayısı verdiğinde bile, değer biriciktir. $0$ değeri yalnızca tek bir $j$'ye aittir.

*Madde 3.* $r \le \frac F2$ ise $\nu = qF + \nu_0$ ve $\sin(2\pi\nu\frac nF) = \sin(2\pi qn + 2\pi\nu_0\frac nF) = \sin(2\pi\nu_0\frac nF)$ olur. $r > \frac F2$ ise $\nu = (q + 1)F - \nu_0$'dır ve aynı adım $\sin(-2\pi\nu_0\frac nF)$ verir. $\nu_0 = 0$ için bütün değerler $0$'dır, $\nu_0 = \frac F2$ için ise $\sin(\pi n) = 0$'dır.

*Madde 4.* $n = 1$ alın. $\frac{2\pi\nu_0}{F}$ açısı, kosinüsün kesin azalan olduğu $[0, \pi]$ içindedir. Demek ki farklı $\nu_0$'lar farklı örnekler verir.
:::

::: solution exr:smpl-folded-phase
1. @prop:smpl-folding önermesinin ispatı gereğince $2\pi\nu\frac nF$, $2\pi s\nu_0\frac nF$ artı $2\pi$'nin bir katıdır. Demek ki, kosinüs çift bir fonksiyon ve $s = \pm1$ olduğundan, $\cos(2\pi\nu\frac nF + \varphi) = \cos(2\pi s\nu_0\frac nF + \varphi) = \cos(2\pi\nu_0\frac nF + s\varphi)$ olur. $\varphi = -\frac\pi2$ ile sol taraf bir sinüstür, sağ taraf ise $\cos(2\pi\nu_0\frac nF - s\frac\pi2) = s\sin(2\pi\nu_0\frac nF)$'dir.
2. İkinci sinüsün örnekleri $-\sin(2\pi \cdot 3000\, t)$'nin örnekleridir. Ses yüksek olduğu hâlde toplamın bütün örnekleri $0$'dır.
3. Örnekler $\cos(\pi n + \varphi) = (-1)^n \cos\varphi$'dir. $\cos\varphi$'yi verirler, daha fazlasını vermezler. Özellikle $\varphi$ ve $-\varphi$ aynı görünür ve $\varphi = \frac\pi2$ sessizlik verir.
:::

::: solution exr:smpl-hold
1. Dönüşüm $\int_{n/F}^{(n+1)/F} e^{-2\pi it\xi} \, dt$'dir. Aralığın orta noktası $\frac{n + 1/2}{F}$'dir, dolayısıyla değer $e^{-2\pi i(n + 1/2)\xi/F}$ çarpı $\int_{-1/(2F)}^{1/(2F)} e^{-2\pi it\xi} \, dt = \frac1F \operatorname{sinc}(\frac \xi F)$'dir. $x[n]$ ile çarpın ve toplayın. $L^1$ normlarının toplamı $\frac1F \sum_n |x[n]| < \infty$'dur, dolayısıyla dönüşümleri terim terim toplayabiliriz. $x[n]\, e^{-2\pi in\xi/F}$'nin toplamı $\hat x(\frac{2\pi\xi}{F})$'dir.
2. $\Lambda(s)$ fonksiyonu $|s| \le 1$ için $1 - |s|$, başka her yerde $0$'dır. Toplamın $\frac nF$'deki değeri $x[n]$'dir ve toplam arada doğrusaldır, dolayısıyla $Lx$'tir. $\Lambda$'nın dönüşümü $\operatorname{sinc}(\xi)^2$, $\Lambda(Ft - n)$'ninki $\frac1F e^{-2\pi in\xi/F} \operatorname{sinc}(\frac \xi F)^2$'dir. Önceki gibi toplayın.
3. $a < t < b$ olduğundan $(t - a)(t - b)$ çarpanı $0$ değildir ve $c$ vardır. $\varphi$ fonksiyonu $a$, $t$ ve $b$'de $0$'dır. Rolle teoremi gereğince $\varphi'$'nün $(a, t)$ içinde bir sıfırı ve $(t, b)$ içinde bir sıfırı vardır, dolayısıyla $\varphi''$'nün bunların arasında bir $\tau$ sıfırı vardır. $[a, b]$ üzerinde $\varphi'' = f'' - 2c$'dir, dolayısıyla $c = \frac12 f''(\tau)$ olur. Buradan şu çıkar:
$$ |f(t) - Lx(t)| = \frac12 |f''(\tau)|\, (t - a)(b - t) \le \frac M2 \cdot \frac{1}{4F^2} = \frac{M}{8F^2} , $$
çünkü $(t - a)(b - t)$ çarpımı aralığın ortasında en büyüktür.
:::

::: solution exr:smpl-lost-sample-three
1. @eq:smpl-one-lost gereğince $f(0) = \frac12 \sum_{n \ne 0} \operatorname{sinc}(\frac n3) f(n)$'dir. $3$'ün katları için çarpan $0$'dır, dolayısıyla bu örnekler hesaba katılmaz.
2. Fonksiyonun bandı uygundur, çünkü $\operatorname{sinc}(\frac t6)^2$'nin dönüşümü $[-\frac16, \frac16]$ üzerinde bir üçgendir. Değerler şunlardır:

| $n$ | 1 | 2 | 4 | 5 |
| --- | --- | --- | --- | --- |
| $\operatorname{sinc}(\frac n3)$ | 0.8270 | 0.4135 | -0.2067 | -0.1654 |
| $f(n)$ | 0.9119 | 0.6839 | 0.1710 | 0.0365 |

$n$ ve $-n$ terimleri eşittir, dolayısıyla $\frac12$ çarpanı sadeleşir. $|n| \le 2$ terimleri $0.7541 + 0.2828 = 1.0369$, $|n| \le 5$ olanlar $0.9955$ verir. Kesin değer $1$'dir.
:::

::: solution exr:smpl-downsampling
Toplamlar mutlak yakınsar, dolayısıyla sıralarını değiştirebiliriz:
$$ \frac1M \sum_{j=0}^{M-1} \hat x\Big( \frac{\omega + 2\pi j}{M} \Big) = \sum_k x[k]\, e^{-ik\omega/M} \cdot \frac1M \sum_{j=0}^{M-1} e^{-2\pi ijk/M} . $$
$M$, $k$'yi bölüyorsa iç toplamın bütün terimleri $1$'dir ve ortalama $1$'dir. Bölmüyorsa bu, oranı $z = e^{-2\pi ik/M} \ne 1$ olan ve $z^M = 1$ sağlayan bir geometrik toplamdır, dolayısıyla $\frac{z^M - 1}{z - 1} = 0$'dır. Geriye yalnızca $k = Mn$ kalır ve sonuç $\sum_n x[Mn]\, e^{-in\omega}$'dır.

Örnekte $\hat x(\omega) = \frac{1}{1 - ae^{-i\omega}}$'dır. $z = e^{-i\omega/2}$ koyun. Formül $\frac12 \big( \frac{1}{1 - az} + \frac{1}{1 + az} \big) = \frac{1}{1 - a^2z^2} = \frac{1}{1 - a^2e^{-i\omega}}$ verir. Bu, olması gerektiği gibi, $x[2n] = (a^2)^n$'nin dönüşümüdür.
:::

::: solution exr:smpl-exchange-rates
$n$'de sol taraf $(\uparrow_L x)[Mn]$'dir. Bu, $L$, $Mn$'yi bölüyorsa $x[\frac{Mn}{L}]$, öteki durumda $0$'dır. Sağ taraf, $L$, $n$'yi bölüyorsa $(\downarrow_M x)[\frac nL] = x[\frac{Mn}{L}]$, öteki durumda $0$'dır. $L$ ve $M$'nin $1$'den büyük ortak böleni yoksa $L$, $Mn$'yi ancak ve ancak $n$'yi bölüyorsa böler ve iki taraf çakışır.

$d > 1$ ikisini de bölsün ve $n = \frac Ld$ alın. O zaman $L$, $Mn = \frac Md L$'yi böler ama $n$'yi bölmez. Sol taraf $x[\frac Md]$, sağ taraf $0$'dır. Demek ki bazı $x$'ler için farklıdırlar. $L = M = 2$ için sol taraf $x$'tir, sağ taraf ise tek sayı olan bütün zamanlarda $0$ konmuş $x$'tir.
:::

::: solution exr:smpl-sigma-delta-state
1. $v = u[n-1] + x[n]$ olsun. O zaman $|v| \le 2$'dir. $0 \le v \le 2$ ise $q[n] = 1$ ve $u[n] = v - 1 \in [-1, 1]$ olur. $-2 \le v < 0$ ise $q[n] = -1$ ve $u[n] = v + 1 \in [-1, 1)$ olur. $u[0]$'dan başlayan tümevarımla bu, lemmanın birinci maddesini ispatlar.
2. $y = u[n] - x[n]$ olsun; o zaman $|y| \le 2$'dir. $u[n-1] = y + q[n]$ gerekir. $y \ge 0$ ise $q[n] = -1$, $y < 0$ ise $q[n] = 1$ koyun. İki durumda da, birinci maddedeki gibi, $|u[n-1]| \le 1$ ve $u[n] = u[n-1] + x[n] - q[n]$ olur. $u[0]$'dan başlayın ve $n = 0, -1, -2, \dots$ boyunca aşağı inin. Bu, $n \le 0$ için bütün durumları ve bitleri verir.
3. Kurma gereğince $u[n-1] + x[n] = u[n] + q[n]$'dir. $q[n] = 1$ ise bu, kuralın istediği gibi, en az $0$'dır. $q[n] = -1$ ise bu $u[n] - 1$'dir ve $u[n] = 1$ olmadıkça negatiftir. Demek ki tek istisna $u[n] = 1$'dir. O zaman $v = 0$'dır ve kural $1$ bitini alır, geriye doğru adım ise $-1$'i alır. Lemma ve @thm:smpl-sigma-delta yalnızca durumların denklemini kullanır, dolayısıyla istisna zarar vermez.
:::

::: solution exr:smpl-nyquist-loss
1. $n \in E$ için herhangi $c_n$ sayılarını seçin. $\sum_{n \in E} c_n \operatorname{sinc}(Ft - n)$ fonksiyonu $[-\frac F2, \frac F2]$'ye bant sınırlıdır. Örnekleri $n \in E$ için $c_n$, öteki bütün $n$'ler için $0$'dır. Onu $f$'ye ekleyin. Bilinen örnekler değişmez, kayıp olanlar ise istediğimiz herhangi bir miktar kadar değişir.
2. $f$ integrallenebilir olduğundan $\hat f$ süreklidir. $|\xi| > \frac F2$ olan hemen her $\xi$ için $0$'dır, dolayısıyla süreklilik gereğince $\hat f(\frac F2) = 0$'dır. Örneklerin büyüklüklerinin toplamı sonlu olduğundan $\hat x$ de süreklidir. @thm:smpl-spectrum teoreminin 2. maddesi gereğince hemen her $\omega \in [-\pi, \pi]$ için, dolayısıyla böyle her $\omega$ için $\hat x(\omega) = F\hat f(\frac{F\omega}{2\pi})$'dir. $\omega = \pi$'de bu, $\sum_n x[n](-1)^n = 0$ verir. Tek bir örnek kayıpsa bu denklemi onun için çözün.
3. Fonksiyon şudur:
$$ \frac{\sin \pi t}{\pi} \Big( \frac1t - \frac{1}{t - 1} \Big) = -\frac{\sin \pi t}{\pi t(t - 1)} . $$
Süreklidir ve $\frac{1}{t^2}$ gibi azalır, dolayısıyla integrallenebilirdir. $1$ hızındaki örnekleri $n = 0$ ve $n = 1$'de $1$, başka her yerde $0$'dır ve bunların $(-1)^n$ işaretleriyle toplamı, olması gerektiği gibi, $0$'dır. Demek ki bu fonksiyon ve $0$ fonksiyonu, $0$ ve $1$ dışındaki bütün $n$'lerde çakışır.
:::

::: solution exr:smpl-constant-input
1. Bütün çıktılar eşittir, dolayısıyla ortalama $Q(x)$'tir; bu, $\theta < \frac12$ için $m\Delta$, $\theta \ge \frac12$ için $(m + 1)\Delta$'dır. $x$'e yalnızca $\theta = 0$ için eşittir. Daha çok ölçüm işe yaramaz.
2. $U = \frac D\Delta + \frac12$ koyun; bu, $[0, 1)$ üzerinde düzgün dağılmıştır. O zaman $Q(x + D) = \Delta\lfloor m + \theta + U \rfloor = \Delta(m + \lfloor \theta + U \rfloor)$ olur. Son taban fonksiyonunun değeri, $U \ge 1 - \theta$ ise $1$'dir ve bunun olasılığı $\theta$'dır; öteki durumda $0$'dır. Demek ki beklenen değer $\Delta(m + \theta) = x$ ve varyans $\theta(1 - \theta)\Delta^2$'dir.
3. $N$ çıktının ortalamasının varyansı $\frac{\theta(1 - \theta)\Delta^2}{N} \le \frac{\Delta^2}{4N}$'dir ve eşitlik $\theta = \frac12$ için sağlanır. Standart sapma en çok $\frac{\Delta}{2\sqrt N}$'dir, dolayısıyla $N = 2500$'dür. Çıkarılan titretme gürültüsüyle varyans her $x$ için $\frac{\Delta^2}{12N}$'dir ve $\frac{10\,000}{12} = 833.3$, $N = 834$ verir.
:::

::: solution exr:smpl-bad-folding
1. $\psi(\xi - k)$ fonksiyonu $[k - \frac12, k + \frac12]$ dışında $0$'dır. Demek ki $k \ge 1$ için $f_M$'nin dönüşümü, sıfır ölçülü bir küme farkıyla, $[-\frac12, \frac12]$ içinde $0$'dır ve $P_1 f_M = 0$ olur. $M$ parça üst üste binmez, dolayısıyla $\lVert f_M \rVert^2 = M\lVert \psi \rVert^2$'dir.
2. $g$, $\hat g = \psi$ olan fonksiyon olsun. O zaman $f_M(t) = g(t) \sum_{k=1}^{M} e^{2\pi ikt}$ ve $n$ tam sayıları için $f_M(n) = M g(n)$ olur. $g \in \mathcal{B}_1$ olduğundan örnekleme serisi $g$'dir. Demek ki $Sf_M = Mg$'dir ve normu $M\lVert \psi \rVert$'dir.
3. $f_M$ ve $Mg$'nin spektrumları üst üste binmez, dolayısıyla şu geçerlidir:
$$ \lVert f_M - Sf_M \rVert^2 = M\lVert \psi \rVert^2 + M^2\lVert \psi \rVert^2 = (1 + M)\, \lVert f_M \rVert^2 . $$
$M$ parça aynı yere katlanır ve orada enerjileri değil genlikleri toplanır. Gerçek bir fonksiyon için $k = \pm1, \dots, \pm M$ ve gerçek değerli, çift fonksiyon olan bir $\psi$ kullanın. O zaman çarpan $\sqrt{1 + 2M}$'dir.
:::

::: hint exr:smpl-second-order
1. $u[n] = v[n] - v[n-1]$. Bunun $n$ ve $n - 1$'deki değerlerinin farkını alın.
2. $h = \frac1\lambda$ ve $G_n = g_1(Wt - nh)$ ile kısmi toplamayı iki kez yapın. $G_n - 2G_{n+1} + G_{n+2}$ ikinci farkı, $g_1''$'nün, uzunluğu $2h$ olan bir aralık üzerinde yüksekliği $h$ olan bir üçgene karşı integralidir. Bütün $n$'ler için birlikte üçgenlerin toplamı $h$ sabitidir. Demek ki büyüklüklerin toplamı en çok $h\int |g_1''|$'dür. Serinin önündeki $\frac1\lambda$ çarpanı ikinci $h$'yi verir.
3. $(u[n], v[n])$ ikilisini düzlemde bir nokta olarak izleyin. Bit aynı kaldığı ve girdi sabit olduğu sürece nokta bir parabol boyunca ilerler. Hiçbir adımın dışına çıkamadığı bir bölge arayın; önce sabit bir girdi için bir programla arayın.
:::

::: hint exr:smpl-landau
$A$, $T$ içindeki frekansları, sonra uzunluğu $R$ olan bir $I$ aralığındaki zamanları, sonra yine $T$ içindeki frekansları tutan operatör olsun. İzi $|T|R$'dir. Özdeğerlerinin karelerinin toplamının, $|T|R$ eksi $R$'ye göre küçük bir terim olduğunu gösterin. Demek ki yaklaşık $|T|R$ özdeğer $1$'e yakındır ve ötekilerin neredeyse hepsi $0$'a yakındır. $I$'nın yakınında, $1$'e yakın özdeğerlerden daha az örnek zamanı varsa özfonksiyonların bir bileşimi bu zamanların hepsinde $0$'dır. Enerjisinin neredeyse tamamı $I$ içindedir ve zamanlar arasındaki uzaklık en az $d$ olduğundan örneklerinin karelerinin toplamı küçüktür. Bu, kararlılıkla çelişir.
:::

::: solution exr:smpl-sigma-delta-run
Program `examples/C6/sampling/sigmadelta.go` içindedir ve sonuçlar @sec:smpl-sigma-delta kısmındaki tablodadır: $0.2126$, $0.0832$, $0.0264$, $0.0081$ ve $0.0051$. $t$ zamanlarının başka bir ızgarası son basamağı değiştirir. Her örneğin işaretiyle ve belleksiz olarak hatalar $1.2207$, $1.2133$, $1.2113$, $1.2108$ ve $1.2105$'tir. Hız arttığında küçük olmazlar. O zaman bitler, $f \ge 0$ olan yerde $1$, başka yerde $-1$ olan fonksiyonu betimler; bu fonksiyon $f$'nin ne kadar büyük olduğunu unutmuştur.
:::

::: solution exr:smpl-lean
```lean
import Mathlib

theorem smpl_sinc_le_one (x : ℝ) : |Real.sinc x| ≤ 1 :=
  Real.abs_sinc_le_one x

theorem smpl_sinc_zero : Real.sinc 0 = 1 :=
  Real.sinc_zero

theorem smpl_sinc_int (n : ℤ) (hn : n ≠ 0) : Real.sinc (Real.pi * n) = 0 := by
  have h : Real.pi * n ≠ 0 :=
    mul_ne_zero Real.pi_ne_zero (Int.cast_ne_zero.mpr hn)
  rw [Real.sinc_of_ne_zero h, mul_comm, Real.sin_int_mul_pi, zero_div]
```

Mathlib birinci sınırı $|\sin x| \le |x|$'ten ispatlar. Üçüncü ifade, `Real.sinc`'in $0$ dışındaki tanımını kullanır.
:::
