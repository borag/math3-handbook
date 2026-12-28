---
title: "Çözümler"
source: content/N13-harmonic-analysis/11-restriction/solutions.md
source_hash: "b63f84c7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kontrol sorularının yanıtları

::: answer chk:hrs-opening
1. $\hat f$, $L^{p'}$'de bir fonksiyondur. Yalnızca hemen her yerde tanımlıdır ve $S^{n-1}$'in ölçüsü $0$'dır.
2. Yalnızca $p = 1$ için. $f(x) = e^{2\pi i x \cdot \xi_0} e^{-\pi|x|^2/N^2}$ için $\hat f(\xi_0) = N^n$'dir, ama $\lVert f \rVert_p = c N^{n/p}$'dir.
3. Bütün $1 \le p \le 2$ için. $p' \ge 2$ olduğundan, $\mu$'nün desteği üzerinde Hölder eşitsizliği $\lVert \hat f \rVert_{L^2(\mu)}$'yü $C \lVert \hat f \rVert_{p'}$ ile sınırlar.
:::

::: answer chk:hrs-tt-star
1. $Eg(x) = \sum_j g(\xi_j) e^{2\pi i x \cdot \xi_j}$'dir. @fig:hrs-opening içinde noktalar öteki uzaydadır: $\hat f(\xi)$, $e^{-\pi|\xi|^2}$ ile, noktaları $-x_j$ olan böyle bir dalga toplamının çarpımıdır.
2. $|Eg(x)| \le \int |g| \, d\mu \le \mu(\mathbb{R}^n)^{1/2} \lVert g \rVert_{L^2(\mu)}$'dür. En iyi sabit $A = \mu(\mathbb{R}^n)^{1/2}$'dir, çünkü $g = 1$ ve $x = 0$ için eşitlik geçerlidir.
3. Birinci adımda: $\hat f$'yi test etmekte kullandığımız $\overline{Rf}$ fonksiyonu, üstteki çizgi farkıyla, $\hat f$'nin kendisidir.
:::

::: answer chk:hrs-necessary
1. Hiçbir $n \ge 2$ için. $\frac{n+3}{2(n+1)} = \frac{n+1}{2n}$ denklemi $n^2 + 3n = n^2 + 2n + 1$, yani $n = 1$ verir.
2. Kalınlık $\delta^4$'tür, dolayısıyla tüpün kenarları $\delta^{-1}$ ve $\delta^{-4}$'tür. $\delta \cdot \delta^{-5/p'} \le C \delta^{1/2}$ koşulu $p' \ge 10$ verir.
3. $g = 1_{S_\delta}$'nın yerine $e^{-2\pi i x_0 \cdot \xi} 1_{S_\delta}(\xi)$'yi koyarız.
:::

::: answer chk:hrs-stein-tomas
1. $p = 2$ için $a = 0$'dır ve dilimlerin sınırı $|t - s|$ ile azalmaz. $s$ üzerinden integral $\int \varphi(s) \, ds$ olurdu ve $\lVert \varphi \rVert_2$ bunu sınırlamaz.
2. @eq:hrs-slice-bounds içindeki ikinci sınır. Bir hiperdüzlem için $\check\mu$ normal yönünde azalmaz. Birinci sınır yine de doğrudur.
3. $\lVert \hat f \rVert_{L^2(\sigma)} = (4\pi)^{1/2}$ olduğundan $\lVert f \rVert_{4/3} \ge c > 0$'dır.
:::

::: answer chk:hrs-paraboloid
1. $a = \frac12$, $q = 4$ ve $q' = \frac43$'tür.
2. $t < 0$ için çözüm yoktur ve $t > 0$ için operatörler üniter değildir. $t > 0$ için sınır yine de doğrudur: @eq:hrs-one-time aynı sabitle geçerlidir ve @eq:hrs-square içindeki kare, $t + s \ge |t - s|$ zamanının operatörünü içerir.
3. Yalnızca $f = 0$ için. Aksi hâlde bütün $t$'ler üzerinden integral sonsuzdur.
:::

::: answer chk:hrs-plane
1. $p' = 5$, dolayısıyla $q = \frac53$'tür.
2. $\theta' = \theta$ ve $\theta' = \theta + \pi$ için. Karşılıklı noktaların toplamı $0$'dır, dolayısıyla $\Phi$ bunların yakınında birebir değildir. Küçük yaylar karşılıklı noktalar içermez.
3. $p' = 4$ için $r = 2$'dir ve @eq:hrs-plane-energy içindeki $|s - t|^{-1}$ çekirdeği integrallenebilir değildir.
:::

::: answer chk:hrs-bochner-riesz
1. $1 < p < \infty$ için. Bir aralığın gösterge fonksiyonu, kaydırılmış iki işaret fonksiyonunun bir doğrusal bileşimidir, dolayısıyla sınır Hilbert dönüşümü için olandan çıkar. $p = 1$ ve $p = \infty$ için geçersizdir.
2. Plancherel teoremi gereğince $\sup m_a = 1$'dir.
3. Yalnızca @eq:hrs-polar içindeki iç integralin @thm:hrs-stein-tomas ile sınırlanmasında.
:::

::: answer chk:hrs-torus
1. $12$ tane $m = 2k$ noktası için. İki çember $k$'de birbirine teğettir, dolayısıyla değeri $m$ olan biricik toplam $k + k$'dir.
2. Toplamı $m$ olan çiftlerin sayısı $1, 2, \dots, N, \dots, 2, 1$'dir. Karelerin toplamı $\frac{N(2N^2 + 1)}{3}$'tür ve bu, $N^2$'den çok daha büyüktür. Demek ki doğrular için sabiti sabit tutulan hiçbir sınır geçerli değildir.
3. $k$'nin yansıtılmış çemberin üzerinde olduğunu söylediği yerde. Bu, $l = m - k \in \Lambda$ koşuludur.
:::

::: answer chk:hrs-computing
1. Her $\omega_j$'deki kütlesi $\frac{2\pi}{M}$ olan ölçünün genişletme operatörünü.
2. $2\pi \cdot 50$'den büyük, dolayısıyla en az $315$.
3. $b_{2k} = 4$'tür, dolayısıyla $16$.
:::

## Alıştırmalar

::: solution exr:hrs-end-points
$n = 5$ için: $p = \frac{12}{8} = \frac32$ ve $p' = 3$. $n = 7$ için: $p = \frac{16}{10} = \frac85$ ve $p' = \frac83$.
:::

::: solution exr:hrs-cap
Küre üzerinde $|\xi - e_3|^2 = 2 - 2\xi_3$'tür. Demek ki $|\xi - e_3| \le \delta$, $1 - \xi_3 \le \frac{\delta^2}{2}$ koşuludur. Kürenin $\xi_3 = s$ ve $\xi_3 = t$ düzlemleri arasındaki parçasının alanı $2\pi(t - s)$'dir, dolayısıyla $\sigma(S_\delta) = 2\pi \cdot \frac{\delta^2}{2} = \pi\delta^2$'dir. Tüpün hacmi $\pi \big( \frac{1}{12\delta} \big)^2 \cdot \frac{1}{3\delta^2} = \frac{\pi}{432 \, \delta^4}$'tür.
:::

::: solution exr:hrs-radius
$\int |\hat f|^q \, d\sigma_r = r^{n-1} \int |\hat f(r\omega)|^q \, d\sigma(\omega)$'dır. $\hat f(r\omega)$ fonksiyonu, $f_r(x) = r^{-n} f(\frac xr)$'nin dönüşümünün $\omega$'daki değeridir ve $\lVert f_r \rVert_p = r^{-n + n/p} \lVert f \rVert_p = r^{-n/p'} \lVert f \rVert_p$'dir. $f \mapsto f_r$ dönüşümü $\mathcal{S}(\mathbb{R}^n)$'nin bir birebir örten dönüşümüdür. Demek ki en iyi sabit $r^{(n-1)/q - n/p'} C$'dir. $q = 2$ için bu, $p' = \frac{2n}{n-1}$ ise $r$'ye bağlı değildir. Ama o zaman Kısım 11.3 gereğince $C = \infty$'dur. Buna karşılık simit üzerinde @eq:hrs-zygmund-dual eşitsizliğinin sabiti, $p' = 4 = \frac{2n}{n-1}$ ile, bütün yarıçaplar için aynıdır.
:::

::: solution exr:hrs-antipodes
Altı çift vardır: $\pm(5, 0)$, $\pm(0, 5)$, $\pm(3, 4)$, $\pm(3, -4)$, $\pm(4, 3)$ ve $\pm(4, -3)$. İki sırayla $(8, 4) = (5, 0) + (3, 4)$'tür, dolayısıyla $b_{(8, 4)} = 2$'dir. @thm:hrs-zygmund teoreminin ispatı başka çift olmadığını gösterir. $(8, 6) = 2 \cdot (4, 3)$ için $b_{(8, 6)} = 1$ elde ederiz.
:::

::: solution exr:hrs-hyperplane
$h \in \mathcal{S}(\mathbb{R})$, $\int h = 1$ olan bir fonksiyon ve $g \in \mathcal{S}(\mathbb{R}^{n-1})$, $\psi$'nin desteği üzerinde $\hat g = 1$ olan bir fonksiyon olsun. $f_N(x', x_n) = g(x') \, h(\frac{x_n}{N})$ için $\lVert f_N \rVert_p = N^{1/p} \lVert g \rVert_p \lVert h \rVert_p$'dir ve $\psi$'nin desteği üzerinde $\hat f_N(\xi', 0) = N \hat g(\xi') \hat h(0) = N$'dir. Demek ki @eq:hrs-restriction, $N$'ye bağlı olmayan bir $C$ sabitiyle, bütün $N \ge 1$ için $N \, \mu(S)^{1/q} \le C N^{1/p}$ verir. $\mu(S) > 0$ olduğundan bu, $\frac1p \ge 1$ olmasını zorunlu kılar.
:::

::: solution exr:hrs-tt-star
*1'den 2 çıkar.* Bu, $q = 2$ için @eq:hrs-dual-bounds denkliğidir.

*2'den 1 ve 3 çıkar.* $f \in \mathcal{S}(\mathbb{R}^n)$ olsun. $Rf$ fonksiyonu sınırlıdır, dolayısıyla $L^2(\mu)$'dedir. @eq:hrs-duality içinde $g = Rf$ koyarız:
$$ \lVert Rf \rVert_{L^2(\mu)}^2 = \int f \, \overline{E(Rf)} \, dx \le \lVert f \rVert_p \, \lVert E(Rf) \rVert_{p'} \le A \, \lVert f \rVert_p \, \lVert Rf \rVert_{L^2(\mu)} . $$
Böleriz ve 1'i elde ederiz. O zaman $\lVert f * \check\mu \rVert_{p'} = \lVert E(Rf) \rVert_{p'} \le A \lVert Rf \rVert_{L^2(\mu)} \le A^2 \lVert f \rVert_p$'dir ve bu 3'tür.

*3'ten 1 çıkar.* Bu, @eq:hrs-tt-star eşitsizliğidir.
:::

::: solution exr:hrs-constant
Simetri gereğince $E1 = \hat\sigma$'dır. Sınırlıdır ve radyaldir. Büyük $r = |x|$ için @eq:hos-sphere, $|E1(x)| \le C r^{-(n-1)/2}$ verir. Demek ki $\int_1^\infty r^{n-1-q(n-1)/2} \, dr$ sonluysa $\int |E1|^q \, dx$ de sonludur ve bu, $q > \frac{2n}{n-1}$ için geçerlidir.

Şimdi $q \le \frac{2n}{n-1}$ olsun. Uzunluğu $\frac12$ olan her aralıkta, $|{\cos(2\pi r - \frac{\pi(n-1)}{4})}| \ge \frac{\sqrt3}{2}$ olan kümenin ölçüsü $\frac16$'dır. $r \ge r_0$ için hata terimi en çok $\frac12 r^{-(n-1)/2}$'dir, dolayısıyla bu kümeler üzerinde $|E1| \ge r^{-(n-1)/2}$'dir. Buradan integral en az $c \sum_{j \ge j_0} j^{n-1-q(n-1)/2}$'dir ve üs en az $-1$ olduğundan bu toplam ıraksar.
:::

::: solution exr:hrs-knapp
$\psi(\xi_0) > 0$ olsun. $\hat f$'nin bir ötelemesi $f$'yi modülü $1$ olan bir fonksiyonla çarpar ve bir dönme normları değiştirmez. Demek ki $\xi_0 = 0$ olsun ve $S$, $0$'ın yakınında, $h(0) = 0$ ve $\nabla h(0) = 0$ olan $h$'nin grafiği olsun. O zaman $|y| \le \delta_0$ için $|h(y)| \le C_0 |y|^2$'dir ve bu parça üzerinde $\psi \ge c$ alabiliriz. $\chi_1 \in C_c^\infty(\mathbb{R}^{n-1})$ birim yuvar üzerinde $1$, $\chi_2 \in C_c^\infty(\mathbb{R})$ de $[-C_0, C_0]$ üzerinde $1$ olsun ve $\hat f$ şöyle tanımlansın:
$$ \hat f(\xi) = \chi_1\Big( \frac{\xi'}{\delta} \Big) \, \chi_2\Big( \frac{\xi_n}{\delta^2} \Big) \qquad (0 < \delta \le \delta_0) . $$
O zaman $|y| \le \delta$ olan $(y, h(y))$ noktalarında $\hat f = 1$'dir, dolayısıyla $\lVert \hat f \rVert_{L^q(\mu)} \ge c \, \delta^{(n-1)/q}$'dur. $\delta = 1$ için olan $F$ fonksiyonuyla $f(x) = \delta^{n+1} F(\delta x', \delta^2 x_n)$'dir, dolayısıyla $\lVert f \rVert_p = \delta^{(n+1)(1 - 1/p)} \lVert F \rVert_p = \delta^{(n+1)/p'} \lVert F \rVert_p$'dir. @eq:hrs-restriction sınırı bütün küçük $\delta$'lar için $\delta^{(n-1)/q} \le C \delta^{(n+1)/p'}$ verir ve bu, @eq:hrs-knapp-condition koşuludur.
:::

::: solution exr:hrs-scaling
$f \ne 0$ ve $\lambda > 0$ için $f_\lambda(x) = f(\lambda x)$ alın. $f_\lambda$ için çözüm $u_\lambda(x, t) = u(\lambda x, \lambda^2 t)$'dir. Demek ki $\lVert u_\lambda \rVert_q = \lambda^{-(n+2)/q} \lVert u \rVert_q$ ve $\lVert f_\lambda \rVert_2 = \lambda^{-n/2} \lVert f \rVert_2$'dir. $f_\lambda$ için sınır $\lambda^{n/2 - (n+2)/q} \lVert u \rVert_q \le C \lVert f \rVert_2$'dir ve $\lVert u \rVert_q > 0$'dır. $\lambda$'nın üssü $0$ değilse $\lambda \to \infty$ ya da $\lambda \to 0$ bir çelişki verir. Demek ki $\frac{n+2}{q} = \frac n2$'dir.
:::

::: solution exr:hrs-gaussian
$\beta = \operatorname{Re} \alpha > 0$, $\gamma = \operatorname{Im} \alpha$ ve $z(t) = 1 + 4i\alpha t = 1 - 4\gamma t + 4i\beta t$ olsun. $t \ne 0$ için $z(t)$'nin sanal kısmı $0$ değildir ve $z(0) = 1$'dir. Demek ki karekökün esas dalı $z(t)$ boyunca pürüzsüzdür. @thm:ftr-gaussian ve $\alpha$'ya göre analitik devam gereğince $\hat f(\xi) = (\frac\pi\alpha)^{1/2} e^{-\pi^2\xi^2/\alpha}$'dır. $e^{-4\pi^2 it\xi^2}$ ile çarpar ve $(\frac\pi\alpha)^{1/2} e^{-\pi^2\xi^2 z(t)/\alpha}$ elde ederiz. Bu, şu fonksiyonun dönüşümüdür:
$$ u(x, t) = z(t)^{-1/2} \, e^{-\alpha x^2/z(t)} . $$
$\operatorname{Re} \frac{\alpha}{z} = \frac{1}{|z|^2} \operatorname{Re}(\alpha - 4i|\alpha|^2 t) = \frac{\beta}{|z|^2}$'dir. Demek ki $D(t) = |z(t)|^2 = 16|\alpha|^2 t^2 - 8\gamma t + 1$ ile
$$ \int_{\mathbb{R}} |u|^6 \, dx = D^{-3/2} \int_{\mathbb{R}} e^{-6\beta x^2/D} \, dx = \Big( \frac{\pi}{6\beta} \Big)^{1/2} \frac{1}{D(t)} , \qquad \int_{\mathbb{R}} \frac{dt}{D(t)} = \frac{2\pi}{\sqrt{64|\alpha|^2 - 64\gamma^2}} = \frac{\pi}{4\beta} . $$
$\lVert f \rVert_2^6 = (\frac{\pi}{2\beta})^{3/2}$ olduğundan oranın altıncı kuvveti şudur:
$$ \Big( \frac{\pi}{6\beta} \Big)^{1/2} \cdot \frac{\pi}{4\beta} \cdot \Big( \frac{2\beta}{\pi} \Big)^{3/2} = \frac{2\sqrt2}{4\sqrt6} = \frac{1}{2\sqrt3} = 12^{-1/2} . $$
:::

::: solution exr:hrs-paraboloid
$\chi \in C_c^\infty(\mathbb{R}^n)$, $\chi \ge 0$ ve $|\xi| \le 1$ için $\chi = 1$ olan bir fonksiyon olsun ve $\mu$, $S$ üzerinde $\int G \, d\mu = \int G(\xi, -2\pi|\xi|^2) \, \chi(\xi) \, d\xi$ olan ölçü olsun. $\sigma$'ya göre pürüzsüz bir yoğunluğu vardır. $-2\pi|\xi|^2$'nin Hesse matrisi birim matrisin $-4\pi$ katıdır, dolayısıyla $S$'nin Gauss eğriliği $0$'dan farklıdır. $n + 1$ boyutunda eşlenik üs $q = \frac{2(n+2)}{n}$'dir. @thm:hrs-stein-tomas ve @lem:hrs-tt-star gereğince $\lVert Eg \rVert_q \le C \lVert g \rVert_{L^2(\mu)}$'dür.

*Birim yuvardaki frekanslar.* $f \in \mathcal{S}(\mathbb{R}^n)$, $|\xi| > 1$ için $\hat f(\xi) = 0$ olan bir fonksiyon olsun. @eq:hrs-schrodinger gereğince, $g(\xi, -2\pi|\xi|^2) = \hat f(\xi)$ ile $u = Eg$'dir. Demek ki $\lVert u \rVert_q \le C \lVert \hat f \rVert_2 = C \lVert f \rVert_2$'dir.

*Yarıçapı $R$ olan bir yuvardaki frekanslar.* $|\xi| > R$ için $\hat f(\xi) = 0$ ve $f_R(x) = f(\frac xR)$ olsun. $f_R$'nin $R^n \hat f(R\xi)$ dönüşümü $|\xi| > 1$ için $0$'dır ve $f_R$ için çözüm $u(\frac xR, \frac{t}{R^2})$'dir. Birinci durum şunu verir:
$$ R^{(n+2)/q} \, \lVert u \rVert_q \le C \, R^{n/2} \, \lVert f \rVert_2 . $$
$\frac{n+2}{q} = \frac n2$ olduğundan $R$'nin iki kuvveti sadeleşir. Demek ki sabit $R$'ye bağlı değildir.

*Bütün $f$'ler.* İkinci durumun bütün $R$'ler için fonksiyonları $L^2(\mathbb{R}^n)$'de yoğundur ve birinci ispattaki gibi Fatou lemmasıyla bitiririz.
:::

::: solution exr:hrs-cone
$d\sigma = \sqrt2 \, r \, dr \, d\theta$ olan $\xi = (r\cos\theta, r\sin\theta, r)$ koordinatlarını kullanırız. $x' = |x'| (\cos\alpha, \sin\alpha)$ ile $x = (x', x_3)$ olsun. O zaman
$$ \hat\mu(x) = \int_1^2 e^{-2\pi i r x_3} \Big( \int_0^{2\pi} e^{-2\pi i r|x'| \cos(\theta - \alpha)} \, \psi \, d\theta \Big) \sqrt2 \, r \, dr . $$
Her $\theta$ için $|{\sin(\theta - \alpha)}|$ ile $|{\cos(\theta - \alpha)}|$'dan en az biri en az $\frac{1}{\sqrt2}$'dir. Demek ki $[0, 2\pi]$'yi en çok $10$ aralığa bölebiliriz. Bunların her birinde ya fazın ikinci türevi modülce en az $\frac{1}{\sqrt2}$'dir ya da birinci türevi öyledir ve monotondur. @prop:hos-amplitude gereğince içteki integral, $|x'| \ge 1$ için, en çok $C|x'|^{-1/2}$'dir; buradaki $C$ sabiti $r$'ye ve $\alpha$'ya bağlı değildir. Bu, iddiayı $|x_3| \le 2|x'|$ için ispatlar. Koninin normalleri $(\cos\theta, \sin\theta, -1)$'in katlarıdır. Demek ki $|x_3| \ge 2|x'|$ olan hiçbir birim vektör $S$'ye normal değildir ve orada @thm:hos-surface-decay teoreminin 2. maddesi $|x|$'in her kuvvetiyle bir sınır verir.

*Yöntem.* Koni ilk iki değişken üzerinde bir grafiktir. $x_3 = t$ dilimlerinin normları $L^2(\mathbb{R}^2)$ üzerinde $C$ ve $L^1$'den $L^\infty$'a $C|t|^{-1/2}$'dir. $\frac1p = \frac{1 + a}{2}$ ile $L^p$'den $L^{p'}$'ye norm $C|t|^{-a/2}$'dir ve @thm:hip-hls, $1 - \frac a2 = \frac1p - \frac{1}{p'} = a$ olmasını gerektirir. Demek ki, düzlemdeki çember için olduğu gibi, $a = \frac23$, $p = \frac65$ ve $p' = 6$'dır. Ayrıca $p < \frac{1}{a} = \frac32$'dir. Demek ki sınır $1 \le p \le \frac65$ için geçerlidir. Koni, doğruları boyunca düzdür ve bir doğrunun çevresindeki, kenarları $1$, $\delta$ ve $\delta^2$ olan bir kutu, @exr:hrs-knapp alıştırmasındaki gibi, daha büyük hiçbir $p$'nin mümkün olmadığını gösterir.
:::

::: solution exr:hrs-equal
$\Lambda$ kümesi simetriktir, dolayısıyla bütün $b_m$'ler sayılabilir. $k = l$ olan $N$ sıralı çift vardır. Her $m = 2k$ için $b_m = 1$'dir ve bunlar birlikte $N$ verir. $l = -k$ olan $N$ sıralı çift vardır, dolayısıyla $b_0 = N$'dir ve bu $N^2$ verir. Öteki $N(N - 2)$ sıralı çift için $k \ne \pm l$'dir. @thm:hrs-zygmund teoreminin ispatı gereğince bunlardan toplamı aynı olan ikisi yalnızca sırada farklıdır. Demek ki $b_m = 2$ olan $\frac{N(N-2)}{2}$ tane $m$ değeri verirler ve bunların katkısı $2N(N - 2)$'dir. Toplam $N + N^2 + 2N^2 - 4N = 3N^2 - 3N$'dir.

Şimdi $\Lambda$, $2z \notin \mathbb{Z}^2$ olan bir çember üzerindeki tam sayı noktaları olsun. Hiçbir $k + l$ toplamı $2z$'ye eşit değildir. $k \ne l$ olan $N(N-1)$ sıralı çiftin hepsi $b_m = 2$ verir, dolayısıyla $\lVert P \rVert_4^4 = N + 2N(N - 1) = 2N^2 - N$'dir.
:::

::: solution exr:hrs-critical
*Çekirdek $L^p$'dedir.* $g \in \mathcal{S}(\mathbb{R}^n)$, birim yuvar üzerinde $\hat g = 1$ olan bir fonksiyon olsun. O zaman $B_1^a g = K_a$'dır, dolayısıyla $K_a \in L^p$'dir.

*Kuyruğun $L^2$'deki kütlesi için bir sınır.* $e$ bir birim vektör, $R \ge 1$, $h = \frac eR$ ve $M > a + \frac12$ bir tam sayı olsun. $(e^{2\pi i h \cdot x} - 1)^M K_a(x)$ fonksiyonunun dönüşümü $D(\xi) = \sum_{j=0}^M (-1)^{M-j} \binom Mj m_a(\xi - jh)$'dir. $\frac{\xi}{|\xi|} \cdot e \le -\frac12$ ve $0 < 1 - |\xi| < \frac{1}{4R}$ olan $\xi$ noktalarına bakalım. $j \ge 1$ için
$$ |\xi - jh| \ge \Big( \xi - jh \Big) \cdot \frac{\xi}{|\xi|} \ge 1 - \frac{1}{4R} + \frac{1}{2R} > 1 , $$
dolayısıyla $|D(\xi)| = m_a(\xi) \ge (1 - |\xi|)^a$'dır. Bu $\xi$'ler üzerinden integral alır ve $\lVert D \rVert_2^2 \ge c R^{-1-2a}$ elde ederiz. Plancherel teoremi gereğince
$$ c R^{-1-2a} \le \int_{\mathbb{R}^n} |e^{2\pi i h \cdot x} - 1|^{2M} |K_a(x)|^2 \, dx . $$
İntegrali $|x| = \varepsilon R$'de keseriz. Daha küçük $|x|$ için birinci çarpan en çok $(\frac{2\pi|x|}{R})^{2M}$'dir. @lem:hrs-kernel ile bu parça en çok şudur:
$$ C R^{-2M} \int_0^{\varepsilon R} \rho^{2M} (1 + \rho)^{-n-1-2a} \rho^{n-1} \, d\rho \le C \big( R^{-2M} + \varepsilon^{2M-1-2a} R^{-1-2a} \big) , $$
çünkü $2M > 1 + 2a$'dır. Küçük ve sabit tutulan bir $\varepsilon$ ve bütün büyük $R$'ler için bu en çok $\frac c2 R^{-1-2a}$'dır. Öteki parçada birinci çarpan en çok $4^M$'dir. Demek ki $\int_{|x| > \varepsilon R} |K_a|^2 \, dx \ge c' R^{-1-2a}$'dır.

*$L^2$'den $L^p$'ye.* @lem:hrs-kernel gereğince $|x| > \varepsilon R$ için $|K_a|^2 \le |K_a|^p \, (C R^{-(n+1)/2-a})^{2-p}$'dir. Buradan
$$ \int_{|x| > \varepsilon R} |K_a|^p \, dx \ge c'' R^{-1-2a} \, R^{(2-p)(\frac{n+1}{2} + a)} = c'' R^{\, n - p(\frac{n+1}{2} + a)} . $$
$K_a \in L^p$ olduğundan sol taraf $R \to \infty$ için $0$'a yakınsar. Demek ki üs negatiftir ve bu, $a > \frac np - \frac{n+1}{2}$'dir.
:::

::: solution exr:hrs-foschi
Yoğunluk ve Fatou lemması gereğince $f \in \mathcal{S}(\mathbb{R}^n)$ almak yeter. @ex:hrs-gaussian ve @exr:hrs-gaussian içindeki Gauss fonksiyonları sabitlerin daha küçük olamayacağını gösterir. Yeterince büyük olduklarını gösteriyoruz.

*$n = 2$ durumu.* @eq:hrs-schrodinger ve @prop:plch-product gereğince $u(\cdot, t)^2$'nin dönüşümünün $\eta$'daki değeri $\int \hat f(\xi) \hat f(\eta - \xi) e^{-4\pi^2 it(|\xi|^2 + |\eta - \xi|^2)} \, d\xi$'dir. $\xi = \frac\eta2 + w$ olsun. O zaman $|\xi|^2 + |\eta - \xi|^2 = \frac12|\eta|^2 + 2|w|^2$'dir. $w$'yi, $\lambda = |w|^2$ ile, kutupsal koordinatlarda yazarız; demek ki $dw = \frac12 \, d\lambda \, d\theta$'dır. Modülü $1$ olan bir çarpan farkıyla dönüşüm şudur:
$$ \frac12 \int_0^\infty e^{-8\pi^2 it\lambda} \, H(\eta, \lambda) \, d\lambda , \qquad H(\eta, \lambda) = \int_0^{2\pi} \hat f(\tfrac\eta2 + w) \, \hat f(\tfrac\eta2 - w) \, d\theta . $$
Plancherel teoremini önce $x$'te, sonra $\lambda$'nın frekansının $4\pi\lambda$ olduğu $t$'de kullanırız. Cauchy-Schwarz eşitsizliği $|H|^2 \le 2\pi \int_0^{2\pi} |\hat f(\frac\eta2 + w)|^2 |\hat f(\frac\eta2 - w)|^2 \, d\theta$ verir. Demek ki
$$ \lVert u \rVert_4^4 = \frac14 \cdot \frac{1}{4\pi} \int_{\mathbb{R}^2} \int_0^\infty |H|^2 \, d\lambda \, d\eta \le \frac{2\pi}{16\pi} \cdot 2 \int_{\mathbb{R}^2} \int_{\mathbb{R}^2} |\hat f(\tfrac\eta2 + w)|^2 \, |\hat f(\tfrac\eta2 - w)|^2 \, dw \, d\eta = \frac14 \, \lVert f \rVert_2^4 . $$

*$n = 1$ durumu.* $\xi \in \mathbb{R}^3$ için $F(\xi) = \hat f(\xi_1) \hat f(\xi_2) \hat f(\xi_3)$ olsun. $u(\cdot, t)^3$'ün dönüşümünün $\eta$'daki değeri, $F(\xi) \, e^{-4\pi^2 it|\xi|^2}$'nin $\xi_1 + \xi_2 + \xi_3 = \eta$ düzlemi üzerinde $d\xi_1 \, d\xi_2$'ye göre integralidir. Bu, alanın $\frac{1}{\sqrt3}$ katıdır. $w \in \mathbb{R}^2$, düzlemin, orijini $\frac\eta3 (1, 1, 1)$'de olan Kartezyen koordinatları olsun. O zaman $|\xi|^2 = \frac{\eta^2}{3} + |w|^2$'dir. $\lambda = |w|^2$ ve $H(\eta, \lambda) = \int_0^{2\pi} F \, d\theta$ ile, aynı biçimde, bu kez $t$'de $2\pi\lambda$ frekansıyla şunu buluruz:
$$ \lVert u \rVert_6^6 = \frac13 \cdot \frac14 \cdot \frac{1}{2\pi} \int_{\mathbb{R}} \int_0^\infty |H|^2 \, d\lambda \, d\eta \le \frac{1}{24\pi} \cdot 2\pi \cdot 2 \int_{\mathbb{R}} \int_{\mathbb{R}^2} |F|^2 \, dw \, d\eta = \frac16 \cdot \sqrt3 \, \lVert f \rVert_2^6 = 12^{-1/2} \, \lVert f \rVert_2^6 . $$
Son adımda, toplamları $\eta$ ve $\eta + d\eta$ olan iki düzlemin uzaklığının $\frac{d\eta}{\sqrt3}$ olduğunu kullandık.

Eşitlik, $F$'nin $\theta$'ya bağlı olmamasını gerektirir. [@foschi2007] bu özelliğin yalnızca $e^{-a|x|^2 + b \cdot x + c}$ fonksiyonlarında bulunduğunu ispatlar.
:::

::: solution exr:hrs-carleson-sjolin
Bütün $a > 0$ için $L^4(\mathbb{R}^2)$ üzerindeki sınırı kaynak göstererek alır, gerisini ispatlarız. $a$ indeksi $p$'ye bağlıdır, dolayısıyla kabuk kabuk interpolasyon yaparız. $\varphi_k$, verilen $a$ için, @eq:hrs-shells içindeki kabuklar olsun. Çarpanı $\varphi_k$ olan operatörün $L^p$ üzerindeki normu için $\lVert \varphi_k \rVert_{p \to p}$ yazarız.

*$L^4$ üzerinde tek bir kabuk.* $0 < \varepsilon < 1$ için $\lVert \varphi_k \rVert_{4 \to 4} \le C_\varepsilon 2^{\varepsilon k}$ olduğunu iddia ediyoruz. $\Psi(s) = \tilde\varphi(2^k(1 - s))$ ve $\Theta(t) = \int_t^\infty (\tau - t)^{-\varepsilon} \, \Psi''(\tau) \, d\tau$ olsun. $\int_s^\tau (t - s)^\varepsilon (\tau - t)^{-\varepsilon} \, dt$ integrali, bir $c_\varepsilon > 0$ sayısıyla $c_\varepsilon (\tau - s)$'dir. Demek ki
$$ \Psi(s) = \int_s^\infty (\tau - s) \, \Psi''(\tau) \, d\tau = \frac{1}{c_\varepsilon} \int_s^\infty (t - s)^\varepsilon \, \Theta(t) \, dt , \qquad \varphi_k(\xi) = \frac{1}{c_\varepsilon} \int_0^1 (t - |\xi|^2)_+^\varepsilon \, \Theta(t) \, dt . $$
Burada $y_+ = \max(y, 0)$'dır ve $t > 1$ için $\Theta(t) = 0$'dır. $(t - |\xi|^2)_+^\varepsilon$ çarpanı, yarıçapı $\sqrt t$ olan $\varepsilon$ mertebeli ortalamanın çarpanının $t^\varepsilon$ katıdır. Kaynaktan alınan sınır gereğince $L^4$ üzerindeki normu $0 < t \le 1$ için en çok $C_\varepsilon$'dur. Demek ki $\lVert \varphi_k \rVert_{4 \to 4} \le C_\varepsilon \int_0^1 |\Theta| \, dt$'dir. $v = 2^k(1 - t)$ değişken değiştirmesi, $\theta(v) = \int_{-\infty}^v (v - u)^{-\varepsilon} \, \tilde\varphi''(u) \, du$ ile $\Theta(t) = 2^{k(1 + \varepsilon)} \theta(v)$ verir. Bu fonksiyon $v < \frac12$ için $0$'dır. Yerel integrallenebilirdir ve $\int \tilde\varphi'' \, du = \int u \, \tilde\varphi'' \, du = 0$ olduğundan büyük $v$ için $O(v^{-2-\varepsilon})$'dur. Buradan $\int_0^1 |\Theta| \, dt \le 2^{k\varepsilon} \int |\theta| \, dv$'dir.

*$L^\infty$ üzerinde tek bir kabuk.* Norm en çok $\lVert \check\varphi_k \rVert_1$'dir. $k \ge 2$ ve $n = 2$ için, $N = 1$ ile @eq:hrs-shell-kernel sınırının $|x| \ge 1$ üzerinde integralini alır ve $|x| \le 1$ için $|\check\varphi_k| \le C2^{-k}$'yi kullanırız. Bu şunu verir:
$$ \lVert \check\varphi_k \rVert_1 \le C \, 2^{-k} \Big( 1 + \int_{1 \le |x| \le 2^k} |x|^{-1/2} \, dx + 2^{2k} \int_{|x| > 2^k} |x|^{-5/2} \, dx \Big) \le C \, 2^{k/2} . $$

*İnterpolasyon ve toplam.* $4 \le p \le \infty$ olsun. Riesz-Thorin teoremi $\lVert \varphi_k \rVert_{p \to p} \le C_\varepsilon 2^{\varepsilon k} 2^{k(\frac12 - \frac2p)}$ verir ve $n = 2$ için $\frac12 - \frac2p = a(p)$'dir. $2 \le p \le 4$ için $L^4$ ile, normun en çok $\max |\tilde\varphi|$ olduğu $L^2$ arasında interpolasyon yapar ve $C_\varepsilon 2^{\varepsilon k}$ elde ederiz. Demek ki $2 \le p \le \infty$ için
$$ \lVert B_1^a \rVert_{p \to p} \le C + \sum_{k \ge 2} 2^{-ka} \, \lVert \varphi_k \rVert_{p \to p} \le C + C_\varepsilon \sum_{k \ge 2} 2^{k(\max(a(p), 0) + \varepsilon - a)} . $$
$\varepsilon < a - \max(a(p), 0)$ ise bu sonludur. $p \le 2$ için sınırlar dualiteden çıkar.
:::

::: solution exr:hrs-compute
`examples/N13/restriction` programı $k$ noktalarını $|k|^2$'ye göre listeler ve @alg:hrs-energy algoritmasını uygular. $N(M) > 0$ olan her $M$ için sonuç, @exr:hrs-equal alıştırmasının söylediği gibi, $3 - \frac{3}{N(M)}$'ye eşittir. En büyük nokta sayısı $48$'dir. $M = 5525 = 5^2 \cdot 13 \cdot 17$ ve $M = 9425 = 5^2 \cdot 13 \cdot 29$ için ortaya çıkar. En büyük değer $3 - \frac{3}{48} = 2.9375$'tir.

$0$ merkezli ve $N$ noktalı bir çember üzerinde başka hiçbir katsayı daha fazlasını vermez. $A = \sum_k |c_k|^2$ olsun. $\frac N2$ tane $\{k, -k\}$ çiftinin her biri için $s = |c_k|^2 + |c_{-k}|^2$ ve $g = |c_k| |c_{-k}|$ olsun; demek ki $g \le \frac s2$'dir. $s$'nin çiftler üzerinden toplamı $A$'dır. @thm:hrs-zygmund teoreminin ispatında $m \ne 0$ toplamları en çok $2A^2 - \sum_k |c_k|^4 - 4 \sum g^2 = 2A^2 - \sum s^2 - 2 \sum g^2$ verir ve $|b_0| \le 2 \sum g$'dir. Demek ki
$$ \lVert P \rVert_4^4 \le 2A^2 - \sum s^2 - 2 \sum g^2 + 4 \Big( \sum g \Big)^2 . $$
Sağ taraf her $g$ ile büyür. $g = \frac s2$ koyarız ve $\sum s^2 \ge \frac2N A^2$'yi kullanırız. Bu, $\lVert P \rVert_4^4 \le 3A^2 - \frac32 \sum s^2 \le (3 - \frac3N) A^2$ verir. $3 - \frac3N$, $3$'e yakınsadığından, bütün çemberler birlikte ele alındığında en iyi sayı yine $3$'tür.
:::

::: solution exr:hrs-lean
Mathlib'de birinci kısım düzlem geometrisinin bir teoremidir. $12$ noktanın `L` kümesi ve sayım sonludur, dolayısıyla gerisini `decide` ispatlar.

```lean
import Mathlib.Analysis.InnerProductSpace.PiL2
import Mathlib.Geometry.Euclidean.Basic
import Mathlib.Tactic.NormNum

open EuclideanGeometry

/-- Two different circles in the plane have at most two common points. -/
theorem common_point {z w k l p : EuclideanSpace ℝ (Fin 2)} {r : ℝ}
    (hzw : z ≠ w) (hkl : k ≠ l)
    (hk : dist k z = r) (hl : dist l z = r) (hp : dist p z = r)
    (hk' : dist k w = r) (hl' : dist l w = r) (hp' : dist p w = r) :
    p = k ∨ p = l :=
  eq_of_dist_eq_of_dist_eq_of_finrank_eq_two (by simp) hzw hkl
    hk hl hp hk' hl' hp'

/-- The integer points on the circle with radius 5 around 0. -/
def L : Finset (ℤ × ℤ) :=
  (Finset.Icc (-5) 5 ×ˢ Finset.Icc (-5) 5).filter fun k => k.1 ^ 2 + k.2 ^ 2 = 25

example : L.card = 12 := by decide +kernel

theorem count :
    ∑ m ∈ (L ×ˢ L).image (fun p => p.1 + p.2),
      ((L ×ˢ L).filter fun p => p.1 + p.2 = m).card ^ 2 = 396 := by
  decide +kernel
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi. `+kernel` seçeneği hesaplamayı çekirdeğe bırakır.
:::
