---
title: Çözümler
source: content/P8-high-dimensional-probability/11-applications/solutions.md
source_hash: "8e1eaadc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:aps-opening
1. $\Sigma = \frac12 \cdot 4 e_1 e_1^{\mathsf T} = 2 e_1 e_1^{\mathsf T}$. Beklenen değer $e_1$'dir, bu yüzden kovaryans matrisi $e_1 e_1^{\mathsf T}$ olur.
2. En çok $k$, çünkü $\Sigma$'nın görüntüsü $k$ değer tarafından gerilir.
3. @ex:aps-two-measurements gereğince birinci vektör için $\lvert \beta \rvert < \lvert \alpha \rvert$ gerekir. Aynı şekilde ikincisi için $\lvert \alpha \rvert < \lvert \beta \rvert$ gerekir.
:::

::: answer chk:aps-covariance
1. $\log 9$ sayısı ağın $9^n$ noktasından gelir. $8$ sabitinin bir $2$ çarpanı, ağdan küreye geçişten gelir.
2. Rastgele bir işaretin $\psi_2$ normu $1/\sqrt{\log 2}$ olur ve $X$ izotroptur. Bu yüzden @prop:rvd-product ispatı $K = \frac{4}{\sqrt{3 \log 2}} \le 2.78$ verir.
3. $X$'i $Z$'nin yerine kullanın. O zaman $\mathbb{E} \lVert \Sigma_N - \Sigma \rVert \le C K^2 (\sqrt{n/N} + n/N)$ olur ve $\lVert \Sigma \rVert$ çarpanı bulunmaz. Yani hata $\Sigma$'ya göre ölçülmez.
:::

::: answer chk:aps-general
1. @thm:aps-covariance, çünkü $X$'in $\psi_2$ normunun $n$'ye bağlı olmayan bir sınırı vardır. Bu teoremde logaritma yoktur.
2. Burada $XX^{\mathsf T} = vv^{\mathsf T} = \Sigma$ olur, bu yüzden hata $0$'dır. Sınırda $K = 1$ ve $r = 1$'dir ve sınır pozitiftir.
3. @cor:mci-expectation, beklenen değeri $0$ olan toplananlar ister. Ayrıca $\mathbb{E} Y^2 = \mathbb{E} (XX^{\mathsf T})^2 - \Sigma^2$ eşitliği $\mathbb{E} XX^{\mathsf T} = \Sigma$ eşitliğini kullanır.
:::

::: answer chk:aps-components
1. $v_N$ bir özvektörse $-v_N$ de bir özvektördür. Hiçbir kural bunlardan birini seçmez.
2. O zaman $\Sigma = I$ ve $\gamma = 0$ olur. Her birim vektör $\Sigma$'nın bir birinci özvektörüdür, bu yüzden $v_N$ hiçbir şeyi kestirmez.
3. Burada $r \le k$'dir. İspatının 1. adımı gereğince @eq:aps-covariance, $n$'nin yerine $k$ konduğunda da geçerlidir. $r$ sayısı $k$'den çok daha küçük olabilir, ama onun sınırında $K^2$'nin yerinde $K^4$ vardır.
:::

::: answer chk:aps-recovery
1. $D_x = \{ h : h \le 0 \}$. $\alpha \ne 0$ olmak üzere bir $b = \alpha x$ ölçümü yeterlidir, çünkü çekirdeği $\{0\}$'dır.
2. @thm:gcp-escape kapalı kümeler için bir önermedir. Çekirdek daha büyük koniyi ıskalarsa $D_x$'i de ıskalar.
3. $w(T)^2 \le \frac54 n$ olduğunu söyler. Kürenin her alt kümesi için $w(T)^2 \le n$'dir ve $n$ ölçüm $x$'i hiçbir program olmadan belirler.
:::

::: answer chk:aps-isometry
1. İki $s$-seyrek vektörün farkının $2s$ tane sıfırdan farklı koordinatı olabilir ve $A$ bu farkı $0$'a göndermemelidir. İspat ayrıca $h$'nin $J$ içindeki kısmını sonraki bloklarla karşılaştırır.
2. $A_J$'nin satırları izotroptur, çünkü bir satırın iki elemanının kovaryansı $0$'dır. @prop:rvd-product ise bağımsız koordinatlar ister.
3. Hayır. $m$'den fazla sütun doğrusal bağımlıdır, bu yüzden $Ax = 0$ olan $2s$-seyrek bir $x \ne 0$ vardır.
:::

::: answer chk:aps-noise
1. Sınır $C w(T)/\sqrt m$'dir. Gerçekte ise hemen hemen kesin olarak $\ker A = \{0\}$ ve $\Delta_A(T) = 0$ olur.
2. $m \le n/2$ için çekirdek bir birim vektör içerir, bu yüzden $\Delta_A(T) = 2$'dir. Sınır $\sqrt{n/m}$ mertebesindedir. Yalnızca $m$, $n$'nin sabit bir parçasıysa doğru mertebededir.
3. Yalnızca $x \in T$ olduğunu biliyoruz. O zaman $T$'nin $x + \ker A$ içindeki bütün noktaları veriyle uyuşur ve $w(T)/\sqrt m$ terimi bunların uzaklıklarını sınırlar.
:::

::: answer chk:aps-low-rank
1. $n$, $\sqrt n$ ve $1$.
2. $D = \{ a e_1 : a \ge 0 \}$ için $\Pi_D g = (g_1)_+ e_1$ olur ve karenin beklenen değeri $\frac12$'dir.
3. Hayır. $n_1 = n_2 = r$ için sınır $3r^2$'dir ve $r^2$ ölçüm her matrisi belirler.
:::

::: answer chk:aps-computing
1. İlk adımda $x = 0$ ve $y = P(0) = 0$ olur. Algoritma $0$ döndürür, bu da doğru cevaptır.
2. $x = 0$ ve $y = P(0) = \frac{3}{10} (3, 1) = (0.9, 0.3)$ olur; bu aynı zamanda yeni $z$'dir.
3. Küçük bir $\lvert y - x \rvert$ ile durduysa hayır. @eq:aps-stopping gereğince $\lVert y \rVert_1$ o zaman neredeyse en küçük değerdir ve deneyin vektörü, normu bu kadar küçük olan biricik nokta değildir.
:::

## Alıştırmalar

::: solution exr:aps-halves
İz $2 - 2^{1-n}$, norm ise $1$'dir, bu yüzden $r = 2 - 2^{1-n} < 2$ olur. Her $n$ için sınır en çok $C K^4 \big( \sqrt{2/N} + 2/N \big)$ olur.
:::

::: solution exr:aps-accuracy
On kat daha küçük bir hata için yüz kat daha fazla nokta gerekir: $N = 1\,000\,000$.
:::

::: solution exr:aps-corner
@eq:aps-cone-l1 gereğince $D_x$, $h_1 + h_2 \le 0$ yarı düzlemidir. $1 \times 2$ bir matrisin çekirdeği $0$'dan geçen bir doğru içerir ve böyle her doğrunun, $0$'dan geçen bir doğruyla sınırlanan bir yarı düzlemde sıfırdan farklı noktaları vardır. Bu yüzden böyle hiçbir matris $(1, 1)$'i geri kazanmaz.
:::

::: solution exr:aps-dependent
$Ah = 0$ olan ve en çok $2s$ tane sıfırdan farklı koordinatı bulunan bir $h \ne 0$ vardır. $p$ ve $q$ $s$-seyrek vektörler olmak üzere $h = p - q$ yazın; örneğin $p$ ve $-q$, $h$'nin destekleri ayrık iki parçası olsun. O zaman $Ap = Aq$ ve $p \ne q$ olur, bu yüzden hiçbir yöntem $p$'yi $q$'dan ayırt edemez. $m < 2s$ ise herhangi $2s$ sütun bağımlıdır.
:::

::: solution exr:aps-unknown-mean
1. $Y_i = X_i - \mu$ ve $\bar Y = \bar X - \mu$ olsun. O zaman $\frac1N \sum_i (Y_i - \bar Y)(Y_i - \bar Y)^{\mathsf T} = \frac1N \sum_i Y_i Y_i^{\mathsf T} - \bar Y \bar Y^{\mathsf T}$ olur, çünkü $\frac1N \sum_i Y_i = \bar Y$'dir.
2. $\bar Y \bar Y^{\mathsf T}$ matrisinin normu $\lvert \bar Y \rvert^2$'dir ve bunun beklenen değeri $\frac1N \mathbb{E} \lvert Y_1 \rvert^2 = \frac1N \operatorname{tr} \Sigma \le \frac nN \lVert \Sigma \rVert$ olur. Madde 1'deki ilk matris, $X - \mu$ için $\Sigma_N$'dir. $\Sigma \ne 0$ ise $K \ge 1$ olur, bu yüzden yeni terim en çok, $C = 1$ alınan @eq:aps-covariance sınırının ikinci terimi kadardır. Dolayısıyla $C + 1$ yeterlidir.
3. $\mathbb{E} \bar Y \bar Y^{\mathsf T} = \frac1N \Sigma$ olduğu için $\mathbb{E} \hat\Sigma = \frac{N-1}N \Sigma$ olur. Çarpan, $N \ge 2$ için, $\frac1{N-1}$'dir.
:::

::: solution exr:aps-kernel
*Bir çözüm vardır.* $Az = Ax$ ve $f(z) \le f(x)$ koşullarını sağlayan $z$'lerin kümesi $x$'i içerir. Bu küme kapalıdır, çünkü $f$ süreklidir; sınırlıdır da, çünkü bir $c > 0$ ile $f(z) \ge c \lvert z \rvert$ olur. Bu yüzden $f$'nin bu kümede bir en küçük değeri vardır ve bu, $x + \ker A$ üzerindeki en küçük değerdir.

*Biriciklik.* $z \ne x$ başka bir çözüm ve $h = z - x$ olsun. O zaman $Ah = 0$ ve $f(x + h) \le f(x)$ olur, bu yüzden $h \in \ker A \cap D_x$ ve $h \ne 0$'dır. Öbür yön için $h \ne 0$, $\ker A \cap D_x$ içinde olsun. $f(x + \tau h) \le f(x)$ olan bir $\tau > 0$ vardır. $x + \tau h$ noktası $Az = Ax$ eşitliğini sağlar ve $x$ değildir. Bu yüzden $x$ biricik çözüm değildir.
:::

::: solution exr:aps-supports
$\delta \le 1$ eşitsizliğinden $m \ge s$ elde ederiz. $\tau = \sqrt{2s \log(en/s)} + u$ olsun. $s$ sütunluk bir $J$ kümesi için @thm:gcp-gaussian-matrix, $\frac1{\sqrt m} A_J$ matrisinin tekil değerlerinin, en çok $2 e^{-\tau^2/2}$ olasılıklı bir olay dışında, $1 - \delta$ ile $1 + \delta$ arasında bulunduğunu söyler. Burada $\tau^2 \ge 2s \log(en/s) + u^2$'dir. En çok $(en/s)^s$ tane $J$ kümesi vardır, bu yüzden birleşim sınırı şunu verir:
$$ 2 \Big( \frac{en}s \Big)^s e^{-\tau^2/2} \le 2 e^{-u^2/2} . $$

$n = 1000$ ve $s = 30$ için parantez $21.92 + u$ olur ve $\delta = \frac16$ için $m \ge 36 \, (21.92 + u)^2$ gerekir. Bu, olasılığın hiçbir şey söylemediği $u = 0$ için $17\,000$'den, $u = 3$ için ise $22\,000$'den fazladır.
:::

::: solution exr:aps-few-samples
1. @cor:man-weyl gereğince $\Sigma_N$'nin en küçük özdeğeri en az $\lambda_n - \lVert \Sigma_N - \Sigma \rVert > 0$ olur. Bu yüzden $\Sigma_N$'nin rankı $n$'dir. Rankı en çok $N$ olduğundan $N \ge n$'dir.
2. $S = \Sigma^{-1/2} \Sigma_N \Sigma^{-1/2}$ matrisinin rankı en çok $N < n$'dir. Bu yüzden bir $x$ birim vektörü için $Sx = 0$ ve $\lvert (S - I) x \rvert = 1$ olur.
:::

::: solution exr:aps-components
@thm:rmn-davis-kahan teoremini $S = \Sigma$, $T = \Sigma_N$ ve $k = 1$ ile kullanın. $\lambda_1$'in öbür özdeğerlere uzaklığı $\lambda_1 - \lambda_2 = \gamma$'dır ve @eq:rmn-davis-kahan içindeki ikinci sınır @eq:aps-components olur. Sağ taraf $v_N$'nin seçimine bağlı değildir. En büyük sol taraf bir rastgele değişkendir; bu, @thm:aps-section ispatının başındaki gibi alt dizili bir argümanla görülür. Beklenen değeri alın ve @eq:aps-covariance sınırını kullanın.

Örnekte $S - \Sigma = \operatorname{diag}(-\gamma, \gamma)$ matrisinin normu $\gamma$'dır. Birinci özvektörler $\pm e_1$ ve $\pm e_2$'dir, aralarındaki uzaklık $\sqrt2$'dir. Demek ki aralık büyüklüğünde bir hata, birinci bileşeni bir dik açı kadar döndürebilir.
:::

::: solution exr:aps-width
1. $\lvert g_1 \rvert$'in yoğunluğu $u > 0$ için $\frac2{\sqrt{2\pi}} e^{-u^2/2}$'dir. $u = \tau + v$ koyun ve $(\tau + v)^2 = \tau^2 + 2\tau v + v^2$ eşitliğini kullanın.
2. $q = \tau^2/2 \ge 0$ ile $1 - \frac sn = 1 - e^{-q} \le \min(1, q) \le \sqrt q$ olur. $a e^{-a}$ fonksiyonunun maksimumu $\frac1e$'dir ve $a = 1$'de alınır; $a = \tau v$ koyun.
3. $e^{-\tau^2/2} = \frac sn$ eşitliği ile madde 1 ve 2 gereğince şu geçerlidir:
$$ (n - s) \, \mathbb{E} ( \lvert g_1 \rvert - \tau )_+^2 \le s \cdot \frac{\tau}{\sqrt2} \cdot \frac2{\sqrt{2\pi}} \int_0^\infty v^2 e^{-\tau v - v^2/2} \, dv \le \frac s{e \sqrt\pi} \int_0^\infty v e^{-v^2/2} \, dv = \frac s{e \sqrt\pi} < \frac s4 . $$
Ayrıca $s(1 + \tau^2) = s + 2s \log(n/s)$'dir. Toplam, @eq:aps-descent-width eşitsizliğinin sağ tarafından küçüktür.
:::

::: solution exr:aps-lower
1. $x = X_1/\lvert X_1 \rvert$ vektörü $X_2, \ldots, X_N$ vektörlerinden bağımsızdır. Bu yüzden şu geçerlidir:
$$ \mathbb{E} L \ge \mathbb{E} \langle (\Sigma_N - I) x, x \rangle = \frac1N \mathbb{E} \lvert X_1 \rvert^2 + \frac1N \sum_{i=2}^N \mathbb{E} \langle X_i, x \rangle^2 - 1 = \frac{n + (N - 1)}N - 1 = \frac{n-1}N . $$
2. $z_j \in \mathbb{R}^N$, örneklemin $j$'inci koordinatlarının vektörü olsun. $z_j$'ler bağımsız standart Gauss vektörleridir ve $\Sigma_N - I$ matrisinin birinci sütununun elemanları $j \ge 2$ için $\frac1N \langle z_1, z_j \rangle$'dir. $z_1$'i sabit tutarsak bunlar, $\frac1N \lvert z_1 \rvert$ ile $\mathbb{R}^{n-1}$ içindeki bir standart Gauss vektörünün koordinatlarının çarpımlarıdır. Bu yüzden $\mathbb{E} L \ge \frac1N a_N a_{n-1}$ olur ve @thm:aps-section ispatındaki gibi $a_k \ge \sqrt{2k/\pi}$'dir.
3. $W = \sum_i (X_i^2 - 1)$ olsun. Toplananların ikinci momenti $2$, dördüncü momenti $60$'tır. Bu yüzden $\mathbb{E} W^2 = 2N$ ve $\mathbb{E} W^4 = 60N + 12N(N - 1) \le 60N^2$ olur. Hölder eşitsizliği $\mathbb{E} W^2 \le (\mathbb{E} \lvert W \rvert)^{2/3} (\mathbb{E} W^4)^{1/3}$ verir. Dolayısıyla şu geçerlidir:
$$ \mathbb{E} L = \frac1N \mathbb{E} \lvert W \rvert \ge \frac{(2N)^{3/2}}{N \sqrt{60} \, N} \ge \frac{0.36}{\sqrt N} . $$

*Önerme.* $n \ge 2$ için $n - 1 \ge \frac n2$'dir. İki sınırın ortalaması $\mathbb{E} L \ge \frac{n}{4N} + 0.22 \sqrt{n/N}$ verir. $n = 1$ için $\frac1N \le \frac1{\sqrt N}$'dir ve madde 3 iddiayı $0.18$ ile verir. Bu yüzden $c = 0.18$ yeterlidir.
:::

::: solution exr:aps-low-rank
1. $Y = UV^{\mathsf T} + W$ olsun. $p \in \mathbb{R}^{n_2}$ için $UV^{\mathsf T} p$ ve $Wp = W(I - VV^{\mathsf T}) p$ vektörleri ortogonaldir. Bu yüzden $\lvert Yp \rvert^2 \le \lvert V^{\mathsf T} p \rvert^2 + \lvert (I - VV^{\mathsf T}) p \rvert^2 = \lvert p \rvert^2$ ve $\lVert Y \rVert \le 1$ olur. $U^{\mathsf T} W = 0$ eşitliğinden $\langle W, X \rangle = 0$ ve $\langle Y, X \rangle = \sum_k \sigma_k = \lVert X \rVert_*$ elde ederiz. $\lVert X + \tau H \rVert_* \le \lVert X \rVert_*$ ve $\tau > 0$ ise @eq:aps-nuclear gereğince şu geçerlidir:
$$ \lVert X \rVert_* \ge \langle Y, X + \tau H \rangle = \lVert X \rVert_* + \tau \langle Y, H \rangle . $$
Bu yüzden $\langle Y, H \rangle \le 0$ olur ve bu, böyle $H$'lerin limitleri için de geçerlidir.
2. $G \mapsto G_\perp$ dönüşümü, $U^{\mathsf T} W = 0$ ve $WV = 0$ koşullarını sağlayan $W$ matrislerinin uzayı üzerine ortogonal izdüşümdür. Bu uzayın boyutu $(n_1 - r)(n_2 - r)$'dir. Bir standart Gauss vektörünün iki ortogonal parçası bağımsızdır ve $G_1$, boyutu $n_1 n_2 - (n_1 - r)(n_2 - r) = r(n_1 + n_2 - r)$ olan bir uzayda standart Gauss vektörüdür.
3. Madde 1 gereğince $H \in T$ için $\langle Z, H \rangle \le 0$ olur: bunun için $\tau > 0$ ise $W = G_\perp/\tau$, $\tau = 0$ ise $Z = 0$ alın. Bu yüzden $\langle G, H \rangle \le \langle G - Z, H \rangle \le \lVert G_1 - \tau UV^{\mathsf T} \rVert_F$ olur. $G_1$'in beklenen değeri $0$ olduğundan ve $G_1$, $\tau$'dan bağımsız olduğundan şu geçerlidir:
$$ w(T)^2 \le \mathbb{E} \lVert G_1 \rVert_F^2 + \mathbb{E} \tau^2 \lVert UV^{\mathsf T} \rVert_F^2 = r (n_1 + n_2 - r) + r \, \mathbb{E} \tau^2 . $$
$r = n_1$ veya $r = n_2$ ise $\tau = 0$'dır. Aksi hâlde $\tau$, $(n_1 - r) \times (n_2 - r)$ bir Gauss matrisinin normudur ve bu, $1$-Lipschitz bir fonksiyondur. @thm:gcp-gaussian-matrix ve @thm:lsi-poincare gereğince şu geçerlidir:
$$ \mathbb{E} \tau^2 \le \big( \sqrt{n_1 - r} + \sqrt{n_2 - r} \big)^2 + 1 \le 2 (n_1 + n_2 - 2r) + 1 . $$
Toplam en çok $r \, (3(n_1 + n_2) - 5r + 1)$ olur ve $1 \le 2r$ eşitsizliği @eq:aps-low-rank sınırını verir.
:::

::: solution exr:aps-coupons
$M$, $N_j = 0$ olan $j$'lerin sayısı olsun. $\log(1 - \frac1n) \ge -\frac1{n-1}$ ve $N \le \frac12 n \log n$ eşitsizliklerinden şu elde edilir:
$$ \mathbb{E} M = n \Big( 1 - \frac1n \Big)^N \ge n \exp\Big( - \frac{n \log n}{2(n-1)} \Big) = n^{\frac{n-2}{2(n-1)}} \ge 10^{4/9} > 2.78 , $$
çünkü üs ve taban $n$ ile birlikte büyür. $M$'nin varyansı en çok beklenen değeri kadardır (@ex:rmn-coupon). Chebyshev eşitsizliği gereğince $\mathbb{P}(M = 0) \le 1/\mathbb{E} M \le 0.36$ olur. $M \ge 1$ ise hata en az $1$'dir. Bu yüzden hatanın beklenen değeri en az $0.64$'tür.
:::

::: solution exr:aps-noise
$a = a_m$ ve $w = w(T)$ olsun. $\rho = 0$ ise $w = 0$ ve $\eta = 0$ olur, bu yüzden $T$ bir tek noktadır ve $x = z$'dir. $\rho > 0$ olsun. $V$ boşsa bütün $x, z \in T$ için $\lvert x - z \rvert < \rho$ olur. $V$ boş değilse @thm:aps-section ispatındaki gibi $w(V) \le 2w/\rho$ olur.

$F(A) = \min_{v \in V} \lvert Av \rvert$ fonksiyonu $\mathbb{R}^{mn}$ üzerinde $1$-Lipschitz'dir ve @eq:gcp-escape-mean gereğince $\mathbb{E} F(A) \ge a - 2w/\rho$ olur. @thm:lsi-herbst gereğince, en az $1 - e^{-a^2/8}$ olasılıkla, şu geçerlidir:
$$ F(A) > \mathbb{E} F(A) - \frac a2 \ge \frac a2 - \frac{2w}\rho = \frac{a\rho - 4w}{2\rho} = \frac{2 \eta \sqrt m}\rho . $$
$A$ bunu sağlasın; $x$, $z$ ve $b$ sonuçtaki gibi, $h = x - z$ olsun. O zaman $\lvert Ah \rvert \le 2\eta \sqrt m$ olur. $\lvert h \rvert \ge \rho$ ise $\lvert Ah \rvert \ge \rho F(A) > 2\eta \sqrt m$ olur, bu ise yanlıştır. Bu yüzden $\lvert h \rvert < \rho$'dur.

$a \ge \sqrt{2m/\pi}$ eşitsizliğinden, çarpanı $5.02$'den küçük olan $\rho \le 4 \sqrt{\frac\pi2} \, \big( \frac w{\sqrt m} + \eta \big)$ sınırını ve $a^2/8 \ge \frac m{4\pi} \ge \frac m{13}$ eşitsizliğini elde ederiz.
:::

::: solution exr:aps-one-bit
$\gamma_i = \langle A_i, x \rangle$ olsun. Bunlar bağımsız $N(0, 1)$ değişkenleridir ve $A_i'$ vektörleri bütün $\gamma_i$'lerden bağımsızdır.

1. Hemen hemen kesin olarak $b_i A_i = \lvert \gamma_i \rvert x + b_i A_i'$ olur. Beklenen değer $\sqrt{2/\pi} \, x + \mathbb{E} b_i \, \mathbb{E} A_i' = \sqrt{2/\pi} \, x$'tir.
2. $0 \le \langle z, \hat x - x \rangle = \langle z - x, \hat x - x \rangle + \langle x, \hat x - x \rangle$. Son terim $-\frac12 \lvert \hat x - x \rvert^2$'dir, çünkü her iki nokta da birim vektördür.
3. $\gamma_i$'lerin değerlerini sabit tutarsak $b_i$'ler sabit işaretlerdir ve $b_i A_i'$ vektörleri $x^\perp$ içinde bağımsız standart Gauss vektörleridir. Toplamlarının $\sqrt m$ ile bölümü de $x^\perp$ içinde bir standart Gauss vektörüdür.
4. $g'$ madde 3'teki vektör ve $\xi = \sqrt{\frac\pi2} \frac1m \sum_i \lvert \gamma_i \rvert - 1$ olsun. O zaman $z - x = \xi x + \sqrt{\frac\pi{2m}} \, g'$ olur. $\xi$'nin varyansı $\frac\pi{2m} (1 - \frac2\pi)$'dir, bu yüzden $\mathbb{E} \lvert \xi \rvert \le \sqrt{(\frac\pi2 - 1)/m}$ olur. Ayrıca $\lvert \langle x, \hat x - x \rangle \rvert = \frac12 \lvert \hat x - x \rvert^2 \le \lvert \hat x - x \rvert \le \Delta(T) \le \sqrt{2\pi} \, w(T)$'dir. $\sup_{p \in T} \langle g', p - x \rangle = \sup_{p \in T} \langle g', p \rangle$ değişkeninin beklenen değeri, $T$'nin $x^\perp$ üzerine izdüşümünün genişliğidir ve bu en çok $w(T)$'dir (@prop:gcp-width). Madde 2 gereğince beklenen değer en çok şu kadardır:
$$ 2 \Big( \sqrt{\tfrac\pi2 - 1} \cdot \sqrt{2\pi} + \sqrt{\tfrac\pi2} \Big) \frac{w(T)}{\sqrt m} \le \frac{6.3 \, w(T)}{\sqrt m} . $$
:::

::: solution exr:aps-four-moments
1. $u^2 - \psi(u)$, $\lvert u \rvert \le R$ için $0$'dır, aksi hâlde en çok $u^2 \le u^4/R^2$ olur. Bu yüzden $\mathbb{E} \psi(\langle X, x \rangle) \ge 1 - L/R^2$'dir. $\psi$'nin eğimi en çok $2R$'dir.
2. $X_i'$ kopya olsun. Jensen eşitsizliği gereğince $\mathbb{E} D \le \frac1N \mathbb{E} \sup_x \sum_i ( \psi(\langle X_i', x \rangle) - \psi(\langle X_i, x \rangle) )$ olur. Toplananlar bağımsız ve simetriktir, bu yüzden onlara bağımsız rastgele $\varepsilon_i$ işaretleri verebiliriz. Supremum, beklenen değerleri aynı olan iki supremuma ayrılır ve $\mathbb{E} D \le \frac2N \mathbb{E} \sup_x \sum_i \varepsilon_i \psi(\langle X_i, x \rangle)$ olur. Şimdi $g_i$'nin dağılımı, bağımsız bir $N(0, 1)$ değişkeni $g_i'$ ile kurulan $\varepsilon_i \lvert g_i' \rvert$'nin dağılımıyla aynıdır ve $\mathbb{E} \lvert g_i' \rvert = \sqrt{2/\pi}$'dir. $g_i'$ değişkenleri için Jensen eşitsizliği $\sqrt{\pi/2}$ çarpanını verir.
3. Örneklemi sabit tutalım. İki birim vektör $x$ ve $y$ için sürecin uzaklığının karesi $\sum_i ( \psi(\langle X_i, x \rangle) - \psi(\langle X_i, y \rangle) )^2 \le 4R^2 \sum_i \langle X_i, x - y \rangle^2$ olur. Sağ taraf, supremumu $2R \, \lvert \sum_i g_i X_i \rvert$ olan $2R \sum_i g_i \langle X_i, x \rangle$ sürecine aittir. @thm:gcp-sudakov-fernique ve $\mathbb{E} \lvert \sum_i g_i X_i \rvert^2 = Nn$ gereğince şu geçerlidir:
$$ \mathbb{E} D \le \frac2N \sqrt{\frac\pi2} \cdot 2R \sqrt{Nn} = 4R \sqrt{\frac{\pi n}{2N}} . $$
$u^2 \ge \psi(u)$ olduğundan $\lambda_{\min}(\Sigma_N) \ge 1 - \frac L{R^2} - D$ olur. $R = 2\sqrt L$ için beklenen değer en az $\frac34 - 8 \sqrt{\frac{\pi L n}{2N}}$'dir. Bu, $N \ge 512 \pi L n$ için en az $\frac12$'dir ve $512 \pi < 1609$'dur.
:::

::: solution exr:aps-table
Paketin testi, her $(s, m)$ ikilisi için yeni bir tohumla ve en çok $1000$ adımla şu sayıları verir.

| $m$ | $10$ | $20$ | $30$ | $40$ | $50$ | $60$ | $70$ | $80$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $s = 5$ | $0$ | $2$ | $16$ | $20$ | $20$ | $20$ | $20$ | $20$ |
| $s = 10$ | $0$ | $0$ | $0$ | $11$ | $19$ | $20$ | $20$ | $20$ |
| $s = 20$ | $0$ | $0$ | $0$ | $0$ | $0$ | $3$ | $16$ | $20$ |

$m = 90$ ile $120$ arasında bütün sayılar $20$'dir. En az $10$ başarılı ilk $m$ sırasıyla $30$, $40$ ve $70$'tir; $20$ başarılı ilk $m$ ise $40$, $60$ ve $80$'dir. Formül $43.1$, $72.4$ ve $117.1$ verir. Bu çalıştırmalarda bütün vektörler formüldekinden daha az ölçümle bulundu. Değişim, @eq:aps-width-tau ile verilen en iyi sınırların, yani $24.6$, $40.8$ ve $65.8$'in yakınındadır.
:::

::: solution exr:aps-lean-unique
Varsayımı $h = z - x$ için kullanın. Bunun görüntüsü $Az - Ax = 0$'dır ve `simpa`, $x_i + (z_i - x_i)$ ifadesini $z_i$'ye dönüştürür.

```lean
example {m n : ℕ} (A : Matrix (Fin m) (Fin n) ℝ) (x : Fin n → ℝ)
    (hx : ∀ h : Fin n → ℝ, A.mulVec h = 0 → h ≠ 0 →
      ∑ i, |x i| < ∑ i, |x i + h i|)
    (z : Fin n → ℝ) (hz : A.mulVec z = A.mulVec x) (hne : z ≠ x) :
    ∑ i, |x i| < ∑ i, |z i| := by
  have h := hx (z - x) (by rw [Matrix.mulVec_sub, hz, sub_self])
    (sub_ne_zero.2 hne)
  simpa using h
```
:::
