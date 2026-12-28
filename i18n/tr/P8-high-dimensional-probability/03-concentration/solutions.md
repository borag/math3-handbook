---
title: Çözümler
source: content/P8-high-dimensional-probability/03-concentration/solutions.md
source_hash: "0f732ce5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cms-opening
1. Küre $\{-1, 1\}$ kümesidir. $\varepsilon > 0$ için takke $u$ noktasıdır ve ölçüsü $\frac12$'dir. Sınır $e^{-\varepsilon^2/2} \ge e^{-1/2} > 0.6$ olur.
2. $e^{-n/200} \le 10^{-6}$ eşitsizliği $n \ge 200 \cdot 6 \log 10 = 2763.1$ için, yani $n \ge 2764$ için geçerlidir.
3. Koninin orijine yakın noktaları vardır. Bunların $\varepsilon u$ noktasına uzaklığı $\varepsilon$'a yakındır ve $\varepsilon > 1/\sqrt2$ için $\varepsilon > \sqrt{1 - \varepsilon^2}$ olur.
:::

::: answer chk:cms-function
1. Ölçüsü en az $\frac12$ olan bir kümenin bir ya da iki noktası vardır. Bir $a$ noktası için $t \le 1$ ise $\{a\}_t = \{a\}$ olur, $t > 1$ ise $\{a\}_t$ bütün uzaydır. Böylece $t \le 1$ için $\alpha(t) = \frac12$ ve $t > 1$ için $\alpha(t) = 0$ olur.
2. $f/L$ fonksiyonu $1$-Lipschitz'dir ve ortancası $Mf/L$'dir. Böylece $\mu(f \ge Mf + t) = \mu(f/L \ge Mf/L + t/L) \le \alpha(t/L)$ olur.
3. Sabit bir fonksiyon kendi ortancasına eşittir, bu yüzden üç küme de boştur ve sınırlar doğrudur.
:::

::: answer chk:cms-gauss
1. Bu sabit $\lVert A \rVert$'dır. $\big\lvert \lvert Ax \rvert - \lvert Ay \rvert \big\rvert \le \lvert A(x - y) \rvert \le \lVert A \rVert \, \lvert x - y \rvert$ olur ve $y = 0$ alınınca daha küçük bir sabitin mümkün olmadığı görülür.
2. $(h, g)$'nin dağılımının $\mathbb{R}^{2n}$ içinde bir standart Gauss vektörünün dağılımı olması için kullanılır; böylece döndürülmüş ikilinin dağılımı aynıdır. Adım 2 bunu, çarpımın ortalamasını ayırmak için yeniden kullanır.
3. $g_\varphi$'nin sabit bir değeri için $\dot g_\varphi$ üzerinden ortalama alınan adım. Doğrusal yolun hızı $g - h$'dir ve koordinatlarının, noktanın koordinatlarıyla kovaryansı $s - (1 - s) = 2s - 1$'dir. Bu yüzden nokta ile hız yalnızca $s = \frac12$ için bağımsızdır.
:::

::: answer chk:cms-sphere
1. $\lvert f \rvert \le 2$ verir, böylece $F$ Lipschitz olur; ayrıca $\mathbb{E} F(g) = 0$ verir, böylece üste hiçbir ortalama kalmaz.
2. Sınır yalnızca $t > 3\pi \sqrt{\log2} = 7.8$ için $1$'in altındadır. $f$'nin iki değeri arasındaki fark en çok $2$'dir, bu yüzden bu $t$ değerleri için olasılık zaten $0$'dır. Teorem $n = 1$ için hiçbir şey söylemez.
3. $\xi \mapsto f(\sqrt n \, \xi)/\sqrt n$ fonksiyonu birim küre üzerinde $1$-Lipschitz'dir. Bu yüzden $f(\sqrt n \, \theta)$'nın ortalamasından sapması, en çok $2e^{-cn(t/\sqrt n)^2} = 2e^{-ct^2}$ olasılıkla en az $t$'dir.
:::

::: answer chk:cms-isoperimetry
1. Burada $a = 0.674$'tür ve $A_a = \{ x \ne 0 \}$ kümesinin ölçüsü $1$'dir.
2. $\xi_1 = \sin\varphi > 0$ olan bir noktanın $A$'ya uzaklığı $2\sin\frac\varphi2$'dir. Bu uzaklık $\varphi < \frac\pi2$ için $\sqrt2$'nin altındadır, bu yüzden yalnızca $e_1$ noktası eksiktir ve ölçü $1$'dir.
3. $t$ uzaklığı bir kirişin uzunluğudur. Bu uzaklıktaki noktanın yüksekliği $t\sqrt{1 - t^2/4}$'tür; bu, $t$'den küçüktür ve $t \le \sqrt2$ için en az $t/\sqrt2$'dir. Kaybedilen çarpan $1/\sqrt2$'nin karesidir.
:::

::: answer chk:cms-spaces
1. Dönüşüm $\frac a{\sqrt{2\pi}}$-Lipschitz'dir, bu yüzden $\mathbb{P}(f(U) - \mathbb{E} f(U) \ge t) \le e^{-4t^2/(\pi a^2)}$ olur.
2. $f(x) = x_1$ için, her boyutta, $\mathbb{P}(\lvert U_1 - \frac12 \rvert \ge t) = 1 - 2t$ eşitliği $t \le \frac12$ iken geçerlidir.
3. $U^{\mathsf T}V$ ortogonal matrisinin determinantı $-1$'dir, bu yüzden $-1$ özdeğeri vardır. $v$ bir birim özvektör olsun. O zaman $Vv = -Uv$ ve $\lvert (U - V)v \rvert = \lvert 2Uv \rvert = 2$ olur. Bir $v$ birim vektörü için Cauchy-Schwarz eşitsizliği $\lvert (U - V)v \rvert \le \lvert U - V \rvert$ verir. Demek ki determinantları farklı olan iki matrisin uzaklığı en az $2$'dir ve determinantlar arasındaki fark $2$'dir.
:::

::: answer chk:cms-projection
1. İzdüşüm birim dönüşümdür, bu yüzden her zaman $\lvert Px \rvert = \lvert x \rvert$ olur. Teorem olasılık için yalnızca bir sınır verir. Bu sınır doğrudur ama zayıftır.
2. $\log 10^6/\log 10^3 = 2$ çarpanıyla.
3. Hayır. $m < n$ olduğu için $A$ matrisinin sıfırdan farklı bir çekirdeği vardır. $x_1 - x_2 \ne 0$ çekirdekteyse $Ax_1 = Ax_2$ olur ve alt sınır geçerli olmaz.
:::

::: answer chk:cms-limits
1. Evet, $L_1 = \sqrt n$ alınarak @prop:cms-lp içindeki madde 1 gereğince.
2. Üs $4 \cdot 10^{-4} \cdot 10^6/\pi^3 = 12.9$'dur ve sınır $2e^{-12.9} = 5.0 \cdot 10^{-6}$'dır.
3. Evet: $\lvert f(X) - \mathbb{E} f(X) \rvert \le \sup f - \inf f$. Ama bu sınır yoğunlaşmadan değil, $f$'nin değer aralığından gelir.
:::

::: answer chk:cms-computing
1. Adım 1, $b = \varepsilon$ ve $d = \frac14\varepsilon(1 - \varepsilon^2)$ verir; döngünün bir adımı da $b = \varepsilon + \frac12\varepsilon(1 - \varepsilon^2) = \frac{3\varepsilon - \varepsilon^3}2$ verir.
2. İki terimin oranı $1 - \varepsilon^2$'ye yakındır, bu yüzden adım sayısının mertebesi $\varepsilon^{-2} \log(10^{17}/\varepsilon^2)$'dir. $\varepsilon = 10^{-3}$ için bu kestirim yaklaşık $5 \cdot 10^7$'dir ve $n = 10$ için döngü $3.7 \cdot 10^7$ adım atar. $n = 10$ için takke ölçünün neredeyse yarısını taşır, bu yüzden $(1 - b)/2$ hiç basamak kaybetmez.
3. Boş olmayan herhangi bir kümeye uzaklık, @prop:cms-equivalence içindeki madde 2'nin ispatı gereğince $1$-Lipschitz'dir.
:::

## Alıştırmalar

::: solution exr:cms-cap-bound
1. Sınır $e^{-12.5} = 3.73 \cdot 10^{-6}$'dır. Olması gerekenden $13.2$ kat büyüktür.
2. İki takkenin sınırı $7.5 \cdot 10^{-6}$'dır. Bölüm 2'deki sınır $2e^{-3 \cdot 25/8} = 1.7 \cdot 10^{-4}$'tür.
3. $n\varepsilon^2/2 = 6\log10$ eşitliği $\varepsilon = \sqrt{12 \log 10/n} = 0.0526$ verir.
:::

::: solution exr:cms-which-lipschitz
$\lvert x \rvert$: evet, üçgen eşitsizliği gereğince; $1$ sabiti en küçük sabittir ($y = 0$). $\lvert x \rvert^2$: Lipschitz değildir, çünkü $\lvert re_1 \rvert^2 - \lvert 0 \rvert^2 = r^2$, $r$'nin bir katıyla sınırlı değildir. $\max_i x_i$: evet, @ex:cms-maximum gereğince. $0$ ve $e_1$ noktalarının uzaklığı $1$, değerleri $0$ ve $1$'dir, bu yüzden $1$ sabiti en küçük sabittir. $\lVert x \rVert_1$: Cauchy-Schwarz eşitsizliği gereğince $\big\lvert \lVert x \rVert_1 - \lVert y \rVert_1 \big\rvert \le \sum_i \lvert x_i - y_i \rvert \le \sqrt n \, \lvert x - y \rvert$ olur ve $x = (1, \ldots, 1)$ ile $y = 0$ için eşitlik vardır. Bu yüzden en küçük sabit $\sqrt n$'dir ve fonksiyon yalnızca $n = 1$ için $1$-Lipschitz'dir.
:::

::: solution exr:cms-archimedes
1. $n = 3$ ve $k = 1$ için @eq:rvd-coordinates içindeki $1 - y^2$'nin üssü $0$'dır. Bu yüzden $\theta_1$'in yoğunluğu $(-1, 1)$ üzerinde sabittir ve bu sabit $\frac12$'dir. Kuşağın ölçüsü $\int_a^b \frac12 \, dy$'dir.
2. Bu noktaların yüksekliği $\sin 30^\circ = \frac12$ ile $1$ arasındadır. Bu yüzden cevap dörtte birdir.
3. Algoritma $b = \varepsilon$ ve $d > 0$ ile başlar. $n \ge 5$ için en az bir adım atar ve her adım pozitif $2d$ sayısını ekler.
:::

::: solution exr:cms-uniform-map
1. $\Phi$ fonksiyonu süreklidir ve $0$'dan $1$'e artar. Bu yüzden her $x$ için $\mathbb{P}(\Phi(g_1) \le \Phi(x)) = \mathbb{P}(g_1 \le x) = \Phi(x)$ olur ve $\Phi(g_1)$ düzgün dağılımlıdır. $\frac1{\sqrt{2\pi}} e^{-x^2/2}$ türevinin maksimumu $\frac1{\sqrt{2\pi}}$'dir ve $0$'da alınır. Ortalama değer teoremi gereğince bu bir Lipschitz sabitidir. $0$'daki bölümler ona yakınsar, bu yüzden en küçük sabit odur.
2. $F$ sabit olmadığı için $L > 0$'dır. $\alpha'$, düzgün dağılımın yoğunlaşma fonksiyonu olsun. $[0, \frac12]$ kümesi $\alpha'(t) \ge \frac12 - t$ eşitsizliğini $t \le \frac12$ için verir. $\gamma^1$'in yoğunlaşma fonksiyonu @prop:cms-half-measure gereğince $1 - \Phi(t)$'dir. Bu yüzden @prop:cms-lipschitz-image içindeki madde 1, $\frac12 - t \le 1 - \Phi(t/L)$, yani $\Phi(t/L) - \Phi(0) \le t$ verir. $t$'ye bölün ve $t \to 0$ alın. Sonuç $\frac1{L\sqrt{2\pi}} \le 1$ olur.
:::

::: solution exr:cms-median-mean
1. Kuyruğun integrali (@prop:fub-layer-cake) şunu verir:
$$ \mathbb{E} \lvert Y - m \rvert = \int_0^\infty \mathbb{P}(\lvert Y - m \rvert \ge t) \, dt \le \int_0^\infty 2e^{-t^2/K^2} \, dt = \sqrt\pi \, K . $$
Bu yüzden $Y$ integrallenebilirdir ve $\lvert \mathbb{E} Y - m \rvert \le \sqrt\pi \, K$ olur. Varsayım, $Y - m$ için @thm:sgv-equivalence içindeki (1) önermesidir. Bu yüzden $\lVert Y - m \rVert_{\psi_2} \le \sqrt3 K$ olur. @prop:sgv-norm içindeki madde 4 gereğince $Y - \mathbb{E} Y = (Y - m) - \mathbb{E}(Y - m)$ değişkeninin normu en çok $2\sqrt3 K$'dir. $(2\sqrt3 K)^2 = 12K^2$ olduğundan, bu sabitle (1) önermesi iddianın kendisidir.
2. $m$, $m = \mathbb{E} Y + s$ ve $s > 0$ olan bir ortanca olsun. O zaman $\frac12 \le \mathbb{P}(Y \ge m) = \mathbb{P}(Y - \mathbb{E} Y \ge s) \le 2e^{-s^2/K^2}$ olur, dolayısıyla $s \le K\sqrt{\log4}$ olur. $m < \mathbb{E} Y$ için $-Y$'yi kullanın. @thm:sgv-equivalence gereğince $\lVert Y - \mathbb{E} Y \rVert_{\psi_2} \le \sqrt3 K$ olur. $\mathbb{E} Y - m$ sabitinin normu, @prop:sgv-norm içindeki madde 2 gereğince en çok $K\sqrt{\log4}/\sqrt{\log2} = \sqrt2 K$'dir. Bu yüzden $\lVert Y - m \rVert_{\psi_2} \le (\sqrt3 + \sqrt2)K$ ve $(\sqrt3 + \sqrt2)^2 = 5 + 2\sqrt6 < 10$ olur.
:::

::: solution exr:cms-sets-functions
1. $-f$ fonksiyonu $1$-Lipschitz'dir ve ortancası $-Mf$'dir. $-f$ için birinci sınır $\mu(-f \ge -Mf + t) \le \alpha(t)$'dir; bu, $f$ için ikinci sınırdır. $\{ \lvert f - Mf \rvert \ge t \}$ kümesi iki kümenin birleşimidir ve bu, üçüncü sınırı verir.
2. $f/L$ fonksiyonu $1$-Lipschitz'dir ve ortancası $Mf/L$'dir. Bu yüzden $\mu(\lvert f - Mf \rvert \ge t) \le 2\alpha(t/L)$ olur.
3. $m < m'$ ortancalar olsun ve $m' - m \ge Lt$ olduğunu varsayalım. O zaman $\frac12 \le \mu(f \ge m') \le \mu(f \ge m + Lt) \le \alpha(t) < \frac12$ olur; bu bir çelişkidir.
:::

::: solution exr:cms-great-subspheres
1. $\eta$, $\xi$'nin $V$ üzerine izdüşümü olsun. $\eta = 0$ ise $d(\xi, V) = 1$ olur ve $S_V$'nin her noktasının $\xi$'ye uzaklığı $\sqrt2$'dir. $\eta \ne 0$ olsun ve $\varphi \in [0, \frac\pi2)$, $\xi$ ile $\eta$ arasındaki açı olsun. O zaman $d(\xi, V) = \sin\varphi$ olur ve $S_V$'nin $\eta/\lvert \eta \rvert$ noktasının $\xi$'ye uzaklığı $2\sin\frac\varphi2$'dir. $\cos\frac\varphi2 \ge \frac1{\sqrt2}$ olduğu için şu geçerlidir:
$$ \sin\varphi = 2\sin\tfrac\varphi2 \cos\tfrac\varphi2 \ge \sqrt2 \, \sin\tfrac\varphi2 , \qquad \text{dolayısıyla} \quad 2\sin\tfrac\varphi2 \le \sqrt2 \sin\varphi . $$
2. $f(\xi) = d(\xi, V)$ fonksiyonu $1$-Lipschitz'dir ve @ex:cms-subspace gereğince $\mathbb{E} f(\theta) \le (\mathbb{E} f(\theta)^2)^{1/2} = \sqrt{k/n}$ olur. Madde 1 gereğince olay $\{ f \ge \sqrt{k/n} + t \} \subseteq \{ f - \mathbb{E} f(\theta) \ge t \}$ içinde kalır. Şimdi @thm:cms-sphere içindeki tek kuyruk sınırını kullanın.
3. $t = 0.02$ alın. Olasılık en çok $e^{-400/(9\pi^2)} < 0.012$'dir ve $\delta = \sqrt2(\sqrt{0.001} + 0.02) < 0.0731$ olur.
:::

::: solution exr:cms-psi2-lipschitz
1. @thm:sgv-equivalence içindeki (4) önermesi, $f(g) - \mathbb{E} f(g)$ için $K = \frac{\pi L}{2\sqrt2}$ ile geçerlidir. Bu yüzden norm en çok $\frac4{\sqrt3} K = \pi\sqrt{2/3} \, L < 2.57 L$'dir.
2. $f(x) = x_1$ ve $L = 1$ için norm $\lVert g_1 \rVert_{\psi_2} = \sqrt{8/3}$'tür.
3. @thm:cms-sphere gereğince @thm:sgv-equivalence içindeki (1) önermesi $K^2 = \frac{9\pi^2}n$ ile geçerlidir. Bu yüzden norm en çok $\sqrt3 K = \frac{3\sqrt3 \, \pi}{\sqrt n}$'dir.
:::

::: solution exr:cms-l1-norm
1. $\mathbb{E} \lvert g_1 \rvert = \sqrt{2/\pi}$ ve $\mathbb{E} g_1^2 = 1$'dir. Bu yüzden $\mathbb{E} Y = \sqrt{2/\pi} \, n$ ve $\operatorname{Var} Y = (1 - \frac2\pi)n$ olur. Oran $\sqrt{\frac\pi2 - 1}/\sqrt n = 0.756/\sqrt n$'dir. $n = 1000$ için bu, @fig:cms-lp içindeki gibi $0.024$'tür.
2. En küçük sabit, @exr:cms-which-lipschitz gereğince $\sqrt n$'dir. @thm:cms-gauss, $L^2 = n$ ve $t = \varepsilon \, \mathbb{E} Y$ ile her kuyruk için $\frac{2t^2}{\pi^2n} = \frac{4\varepsilon^2n}{\pi^3}$ üssünü verir.
3. @prop:sgv-norm içindeki madde 4 gereğince $\lVert \lvert g_i \rvert - \mathbb{E} \lvert g_i \rvert \rVert_{\psi_2} \le 2\sqrt{8/3}$ olur. Bu yüzden @thm:sgv-hoeffding, $\sum K_i^2 = \frac{32n}3$ ile şu üssü verir:
$$ \frac{3t^2}{128n} = \frac{3\varepsilon^2n}{64\pi} = 0.0149 \, \varepsilon^2n . $$
Lipschitz fonksiyonları üzerine teorem $\frac4{\pi^3}\varepsilon^2n = 0.129 \, \varepsilon^2n$ verir; bu, $8.6$ kat daha iyidir. Her ikisinin de $\varepsilon$ ve $n$ cinsinden mertebesi doğrudur.
:::

::: solution exr:cms-signs
1. Satırlar bağımsızdır, bu yüzden değişkenler bağımsızdır. Karışık terimlerin ortalaması $0$ olduğu için $\mathbb{E} \langle r_i, x \rangle^2 = \sum_j x_j^2 = 1$ olur. @eq:sgv-signs gereğince $\lVert \langle r_i, x \rangle \rVert_{\psi_2} \le \sqrt{8/3}$ olur, bu yüzden @lem:sgv-product, $\lVert \langle r_i, x \rangle^2 \rVert_{\psi_1} \le \frac83$ verir. Merkezleme en çok $2$ çarpanını getirir (@def:sgv-psi1 sonrasındaki metne bakın).
2. $\lvert Ax \rvert^2 - 1 = \sum_{i=1}^m \frac1m (\langle r_i, x \rangle^2 - 1)$ olur. @eq:sgv-bernstein-weights eşitsizliğini $K = \frac{16}3$, $a_i = \frac1m$ ve $t = \varepsilon$ ile kullanın. Üs, $\frac{\varepsilon^2m}{4K^2} = \frac{9\varepsilon^2m}{1024}$ ile $\frac{\varepsilon m}{2K} = \frac{96\varepsilon m}{1024}$ sayılarından küçük olanıdır. $\varepsilon < 1$ için bu, birincisidir.
3. $\lvert z^2 - 1 \rvert < \varepsilon$ ve $z \ge 0$ ise $\lvert z - 1 \rvert \le \lvert z - 1 \rvert (z + 1) < \varepsilon$ olur. $x_i = x_j$ için ispatlanacak bir şey yoktur. Diğer ikililer için madde 2'yi $\frac{x_i - x_j}{\lvert x_i - x_j \rvert}$ birim vektörüne uygulayın. Birleşim sınırı gereğince @eq:cms-distances en çok $N^2 e^{-9\varepsilon^2m/1024}$ olasılıkla geçerli olmaz. Bu, $m \ge \frac{1024}3 \varepsilon^{-2} \log N$ koşulu altında en çok $\frac1N$'dir, bu yüzden $C = 342$ yeterlidir. İspat $m \le n$ koşulunu kullanmaz. $m > n$ için önerme doğrudur, ama böyle bir dönüşüm boyutu azaltmaz.
:::

::: solution exr:cms-exponent
1. @prop:rvd-gallery gereğince $\mathbb{E}\theta_1^2 = \frac1n$'dir ve $\mathbb{E}\theta_1 = 0$'dır. Bu yüzden şu geçerlidir:
$$ \frac1n = \int_0^\infty 2t \, \mathbb{P}(\lvert \theta_1 \rvert \ge t) \, dt \le \int_0^\infty 4te^{-at^2} \, dt = \frac2a . $$
2. $s > 0$ sayısını sabit tutalım. $t = s/\sqrt n$ ile varsayım gereğince $\mathbb{P}(\lvert \sqrt n \, \theta_1 \rvert \ge s) \le 2e^{-a_ns^2/n}$ olur. @thm:rvd-maxwell gereğince sol taraf $2(1 - \Phi(s)) > 0$ sayısına yakınsar. Bu yüzden $\limsup \frac{a_n}n \le -\frac1{s^2} \log(1 - \Phi(s))$ eşitsizliği her $s > 0$ için geçerlidir. $N(0, 1)$'in yoğunluğu $[s, s + 1]$ üzerinde azalır, bu yüzden $1 - \Phi(s) \ge \frac1{\sqrt{2\pi}} e^{-(s+1)^2/2}$ olur. Dolayısıyla şu elde edilir:
$$ \limsup_{n \to \infty} \frac{a_n}n \le \frac{(s + 1)^2 + \log(2\pi)}{2s^2} \to \frac12 \qquad (s \to \infty) . $$
:::

::: solution exr:cms-two-sets
1. $f(\xi) = d(\xi, A)$ ve $\kappa = \mathbb{E} f(\theta)$ olsun. @thm:cms-sphere gereğince $D = \{ \lvert f - \kappa \rvert \ge \delta \}$ kümesinin ölçüsü en çok $2e^{-cn\delta^2}$'dir. Bu yüzden $A$ ve $B$, $D$'nin içinde kalmaz. $\lvert 0 - \kappa \rvert < \delta$ olacak şekilde bir $a' \in A$ vardır, bu yüzden $\kappa < \delta$ olur. $f(b) < \kappa + \delta < 2\delta$ olacak şekilde bir $b \in B$ vardır. Uzaklığın tanımı gereğince bir $a \in A$ için $\lvert a - b \rvert < 2\delta$ olur.
2. $B$, $A_{2\delta}$'nın tümleyeni olsun. Bütün noktalarının $A$'ya uzaklığı en az $2\delta$'dır. Bu yüzden madde 1, $A$ ve $B$ için mümkün değildir ve $\sigma_{n-1}(B) \le 2e^{-cn\delta^2}$ olur.
:::

::: solution exr:cms-average-lipschitz
1. @eq:cms-path içinde $\lvert \cdot \rvert^p$ için Jensen eşitsizliği şunu verir:
$$ \lvert f(g) - f(h) \rvert^p \le \frac2\pi \int_0^{\pi/2} \Big( \frac\pi2 \Big)^p \lvert \langle \nabla f(g_\varphi), \dot g_\varphi \rangle \rvert^p \, d\varphi . $$
Ortalamayı alın ve onu integralle yer değiştirin. Sabit bir $\varphi$ ve $\nabla f(g_\varphi)$'nin sabit bir $v$ değeri için $\langle v, \dot g_\varphi \rangle$, $\lvert v \rvert Z$'nin dağılımına sahiptir. Bu yüzden integrali alınan ifadenin ortalaması $\big( \frac\pi2 \big)^p \, \mathbb{E} \lvert Z \rvert^p \, \mathbb{E} \lvert \nabla f(g_\varphi) \rvert^p$'dir ve $g_\varphi$, $g$'nin dağılımına sahiptir.
2. Madde 1 ve Tonelli teoremi gereğince hemen her $y$ için $\mathbb{E} \lvert f(g) - f(y) \rvert^p < \infty$ olur. Böyle bir $y$ alın. O zaman $f(g)$'nin $p$'inci momenti sonludur, bu yüzden $f(g)$ integrallenebilirdir. $g$'nin sabit bir değeri için $f(g) - \mathbb{E} f(h)$ değişkeni, $f(g) - f(h)$'nin $h$ üzerinden ortalamasıdır. Bu yüzden Jensen eşitsizliği gereğince $\mathbb{E} \lvert f(g) - \mathbb{E} f(g) \rvert^p \le \mathbb{E} \lvert f(g) - f(h) \rvert^p$ olur. $p$'inci kuvvet için Markov eşitsizliği iddiayı verir.
3. Burada $\lvert \nabla f(g) \rvert^4 = 16 \lvert g \rvert^4$, $\mathbb{E} \lvert g \rvert^4 = n^2 + 2n$ ve $\mathbb{E} Z^4 = 3$'tür. Sınır şudur:
$$ \frac{\pi^4}{16} \cdot 3 \cdot \frac{16(n^2 + 2n)}{\delta^4n^4} = \frac{3\pi^4(n + 2)}{\delta^4n^3} . $$
Mertebesi $n^{-2}$'dir. Sınır $0$'a yakınsar, ama yalnızca $n$'nin bir kuvveti gibi. Bu fonksiyon için @eq:sgv-chi-squared üstel bir sınır verir.
:::

::: solution exr:cms-second-moment
1. $p = 2$ ile @exr:cms-average-lipschitz gereğince $f(g)$'nin ikinci momenti sonludur ve $\mathbb{E}(f(g) - f(h))^2 \le \frac{\pi^2}4 \, \mathbb{E} \lvert \nabla f(g) \rvert^2$ olur, çünkü $\mathbb{E} Z^2 = 1$'dir. Sol taraf $2\operatorname{Var} f(g)$'dir, çünkü $f(g)$ ve $f(h)$ bağımsızdır ve dağılımları aynıdır.
2. @lem:cms-smoothing içindeki $f_\varepsilon$ fonksiyonları için $\lvert \nabla f_\varepsilon \rvert \le L$ olur, bu yüzden $\operatorname{Var} f_\varepsilon(g) \le \frac{\pi^2}8 L^2$ olur. Her yerde $\lvert f_\varepsilon - f \rvert \le \varepsilon L \sqrt n$ olduğundan varyanslar $\operatorname{Var} f(g)$'ye yakınsar; burada $\varepsilon \to 0$ alınır.
3. $f(x) = x_1$ için varyans $1$, sağ taraf $\frac{\pi^2}8 = 1.23$'tür. $f(x) = \lvert x \rvert^2$ için varyans $2n$, sağ taraf $\frac{\pi^2}8 \cdot 4n = 4.93n$'dir. Doğrusal fonksiyon, $1$'in altında hiçbir sabitin mümkün olmadığını gösterir. Bölüm 5 eşitsizliği $1$ sabitiyle ispatlar.
:::

::: solution exr:cms-extension-constant
1. $a = \lvert x \rvert$, $b = \lvert y \rvert$ olsun ve $\varphi$, $x$ ile $y$ arasındaki açı olsun. O zaman şu geçerlidir:
$$ \lvert x - y \rvert^2 - b^2 \Big\lvert \frac xa - \frac yb \Big\rvert^2 = (a^2 + b^2 - 2ab\cos\varphi) - (2b^2 - 2b^2\cos\varphi) = (a - b)(a + b - 2b\cos\varphi) . $$
Son çarpan en az $a - b$'dir, bu yüzden çarpım en az $(a - b)^2 \ge 0$'dır. Eşitlik ancak ve ancak $a = b$ ise vardır.
2. $\xi \in S^{n-1}$ için $\lvert f(\xi) \rvert \le \mathbb{E} \lvert \xi - \theta \rvert \le (\mathbb{E} \lvert \xi - \theta \rvert^2)^{1/2}$ olur. Burada $\mathbb{E} \lvert \xi - \theta \rvert^2 = 2 - 2\,\mathbb{E}\langle \xi, \theta \rangle = 2$'dir. O zaman @thm:cms-sphere ispatındaki birinci terim en çok $\sqrt2 \, \lvert x - y \rvert$'dir. İkincisi madde 1 gereğince en çok $\lvert x - y \rvert$'dir ve $y = 0$ için $\lvert F(x) \rvert \le \sqrt2 \lvert x \rvert$ olur.
3. $L$, $3$'ün yerine konunca ispat $c = \frac1{L^2\pi^2}$ verir. $L = 1 + \sqrt2$ için bu, $\frac1{(3 + 2\sqrt2)\pi^2} = 0.0174$'tür; önceki değer $0.0113$ idi.
4. Kutupsal koordinatlar $w(r)^n = na \int_0^r s^{n-1} e^{-s^2/2} \, ds$ verir. $e^{-s^2/2}$ çarpanı $e^{-r^2/2}$ ile $1$ arasındadır; bu, iki sınırı verir. Bu yüzden $w(r)/r \le a^{1/n}$ olur. $w^n$'nin türevini alın ve alt sınırı kullanın:
$$ w'(r) = \frac{a \, r^{n-1} e^{-r^2/2}}{w(r)^{n-1}} \le a^{1/n} \exp\Big( -\frac{r^2}2 + \frac{(n-1) r^2}{2n} \Big) \le a^{1/n} . $$
$x \ne 0$ noktasında $F$'nin türevi simetrik bir matristir. Özdeğeri $w'(\lvert x \rvert)$ olan yön $x$'tir; $w(\lvert x \rvert)/\lvert x \rvert$ özdeğeri ise $x$'e ortogonal yönlere aittir. Bu yüzden operatör normu en çok $a^{1/n}$'dir. $0$ ile kesişmeyen bir doğru parçası alın. Ortalama değer eşitsizliği (@thm:mean-value-inequality) gereğince uçlarının görüntüleri arasındaki uzaklık, uzunluğunun en çok $a^{1/n}$ katıdır. $F$ sürekli olduğundan, doğru parçası boyunca alınan bir limit bunu bir ucu $0$'da olan bir doğru parçası için de verir. $0$'dan geçen bir doğru parçasını $0$ noktasında bölün ve iki kestirimi toplayın.

Geriye $a$'yı sınırlamak kalır. $x > 0$ için $\Gamma(x + 1) \ge \int_x^\infty s^x e^{-s} \, ds \ge x^x e^{-x}$ olur. @prop:cvar-sphere-area gereğince $\omega_n = \pi^{n/2}/\Gamma(\frac n2 + 1) \le (2\pi e/n)^{n/2}$ olur, bu yüzden $a^{1/n} \le \sqrt{e/n}$ olur.
:::

::: solution exr:cms-two-point
İspat [@benyamini1984] kaynağını izler. $\rho$ yansıması uzaklıkları ve $\sigma$ ölçüsünü korur (@thm:cvar-polar).

1. $A$, $\rho A$ ve $S_+$ kümeleri kapalıdır, bu yüzden $A^u$ kapalıdır. $\langle x, u \rangle > 0$ olan bir $x$ noktası için $\{ x, \rho x \}$ ikilisine bakın. $A$ ve $A^u$ kümelerinin bu ikilide aynı sayıda noktası vardır. Bu yüzden $\mathbf{1}_A(x) + \mathbf{1}_A(\rho x) = \mathbf{1}_{A^u}(x) + \mathbf{1}_{A^u}(\rho x)$ olur. Bu $x$'ler üzerinden integral alın. $\langle x, u \rangle = 0$ kümesi değişmez.

2. $x, y \in S_+$ için $\langle x, \rho y \rangle = \langle x, y \rangle - 2\langle x, u \rangle \langle y, u \rangle$ olur, bu yüzden $\lvert x - \rho y \rvert^2 - \lvert x - y \rvert^2 = 4\langle x, u \rangle\langle y, u \rangle \ge 0$ olur.

Şimdi $x \in (A^u)_{\le t}$ olsun. $A^u$ kümesi kompakttır, bu yüzden bir $y \in A^u$ için $\lvert x - y \rvert \le t$ olur. Aşağıdaki her durumda $x$'in $(A_{\le t})^u$ içinde olduğunu gösteririz.

*Hem $y$ hem $\rho y$, $A$'dadır.* $\lvert \rho x - \rho y \rvert = \lvert x - y \rvert$ olduğundan hem $x$ hem $\rho x$, $A_{\le t}$'dedir. Bu yüzden $x \in A_{\le t} \cap \rho A_{\le t}$ olur.

*Bunlardan yalnız biri $A$'dadır ve $x \in S_+$'dır.* O zaman $y \in S_+$ olur. $y \in A$ ise $x \in A_{\le t}$ olur. $\rho y \in A$ ise $\rho x \in A_{\le t}$ olur. Her iki durumda $x \in S_+ \cap (A_{\le t} \cup \rho A_{\le t})$ olur.

*Bunlardan yalnız biri $A$'dadır ve $x \notin S_+$'dır.* O zaman $y$ ve $\rho x$, $S_+$'dadır. Birinci iddia gereğince $\lvert \rho x - y \rvert \le \lvert \rho x - \rho y \rvert = \lvert x - y \rvert \le t$ olur. Bu yüzden $x$ ve $\rho x$'in her ikisinin de $y$'ye uzaklığı en çok $t$'dir ve bir yansımadan sonra her ikisinin de $\rho y$'ye uzaklığı en çok $t$'dir. $y$ ve $\rho y$'den biri $A$'dadır, bu yüzden $x \in A_{\le t} \cap \rho A_{\le t}$ olur.

$A_{\le t}$ kümesi kapalıdır, bu yüzden madde 1, $\sigma((A^u)_{\le t}) \le \sigma((A_{\le t})^u) = \sigma(A_{\le t})$ verir.

3. Sınıf $A$'yı içerir. $M$, $\sigma(C \cap B)$'nin $\mathcal{C}$ üzerindeki supremumu olsun ve $C_k \in \mathcal{C}$ için $\sigma(C_k \cap B) \to M$ olsun. $f_k = d(\cdot, C_k)$ fonksiyonları $1$-Lipschitz'dir ve değerleri $[0, 2]$ içindedir. @thm:asc-arzela-ascoli gereğince bir alt dizi bir $f$ fonksiyonuna düzgün yakınsar. Bu alt dizi için $f_k$ gösterimini koruruz. $C = \{ f = 0 \}$ olsun; bu kapalı bir kümedir.

$\delta > 0$ olsun. Büyük $k$ için her yerde $\lvert f_k - f \rvert \le \delta$ olur, bu yüzden $C_k \subseteq \{ f \le \delta \}$ olur. Bu, $\sigma(\{ f \le \delta \}) \ge \sigma(A)$ verir ve $\delta \to 0$ için $\sigma(C) \ge \sigma(A)$ elde ederiz. Özellikle $C$ boş değildir. Aynı biçimde $\sigma(C \cap B) \ge M$ olur.

$t \ge 0$ ve $x \in C_{\le t}$ olsun. Bir $y \in C$ için $\lvert x - y \rvert \le t$ olur. Büyük $k$ için ($k$'nin ne kadar büyük olması gerektiği $x$'e bağlı değildir) $f_k(x) \le f_k(y) + t \le t + \delta$ olur. Bu yüzden $C_{\le t} \subseteq (C_k)_{\le t + \delta}$ ve $\sigma(C_{\le t}) \le \sigma(A_{\le t + \delta})$ olur. $A_{\le t + \delta}$ kümeleri $A_{\le t}$ kümesine azalarak iner; burada $\delta \to 0$ alınır. Bu yüzden $\sigma(C_{\le t}) \le \sigma(A_{\le t})$ olur. $t = 0$ için bu, $\sigma(C) \le \sigma(A)$ verir. Bu yüzden $C \in \mathcal{C}$ ve $\sigma(C \cap B) = M$ olur.

4. *Farkın ölçüsü $0$'dır.* $\sigma(B \setminus C) > 0$ olduğunu varsayalım. $\sigma(B) = \sigma(C)$ olduğundan $\sigma(C \setminus B) > 0$ da olur. Bu iki küme üzerindeki konilerin hacmi pozitiftir. Lebesgue yoğunluk teoremi (@thm:ldiff-density) gereğince hemen hemen bütün noktaları yoğunluk noktasıdır. $K = \{ r\xi : 0 < r \le 1, \ \xi \in E \}$ bir koni ve $0 < r < 1$ olsun. $\frac1{2r}$ ile çarpma, $K$'nin $r\xi$ yakınındaki noktalarını tam olarak $K$'nin $\frac12\xi$ yakınındaki noktalarına gönderir, çünkü her iki noktanın uzunluğu $1$'in altındadır. Bu yüzden $r\xi$, $K$'nin bir yoğunluk noktasıysa $\frac12\xi$ de öyledir. Dolayısıyla öyle $x \in C \setminus B$ ve $y \in B \setminus C$ vardır ki $\frac12x$ ve $\frac12y$ iki koninin yoğunluk noktalarıdır.

$\langle x, e \rangle < s \le \langle y, e \rangle$ olur. $u = (y - x)/\lvert y - x \rvert$ olsun. O zaman $\langle u, e \rangle > 0$ olur, $\rho x = y$ olur, çünkü $\lvert x \rvert = \lvert y \rvert$'dir, ve $\langle y, u \rangle = (1 - \langle x, y \rangle)/\lvert y - x \rvert > 0$ olur. $\rho$ dönüşümü doğrusaldır ve uzaklıkları korur. Bu yüzden $\frac12y$, hem $\rho(C \setminus B)$ üzerindeki koninin hem $B \setminus C$ üzerindeki koninin bir yoğunluk noktasıdır. $\frac12y$ çevresindeki küçük bir yuvarda iki koninin her biri hacmin yarısından fazlasını kaplar. Bu yüzden kesişimlerinin hacmi, $\{ \langle \cdot, u \rangle > 0 \}$ içinde de, pozitiftir. Bu, şu kümenin ölçüsünün pozitif olduğu anlamına gelir:
$$ Z = \{ z : \langle z, u \rangle > 0 , \ z \in B \setminus C , \ \rho z \in C \setminus B \} $$


$C$ ile $C^u$'yu, $\langle z, u \rangle > 0$ olan bir $\{ z, \rho z \}$ ikilisi üzerinde karşılaştırın. $\langle z, e \rangle - \langle \rho z, e \rangle = 2\langle z, u \rangle\langle u, e \rangle > 0$ olduğundan $\rho z \in B$ ise $z \in B$ olur. Bu yüzden $C^u$'nun, ikilinin $B$'deki noktalarından içerdiği sayı en az $C$'ninki kadardır. $z \in Z$ için $C$ kümesi ikilinin $B$'deki hiçbir noktasını içermez, $C^u$ ise $z$ noktasını içerir. Bu yüzden $\sigma(C^u \cap B) \ge \sigma(C \cap B) + \sigma(Z) > M$ olur. Ama madde 1 ve 2 gereğince $C^u \in \mathcal{C}$'dir; bu bir çelişkidir.

*$C$ kümesi $B$'yi içerir.* $0 < \sigma(B) < 1$ olduğundan $-1 < s < 1$ olur. $\{ \langle \xi, e \rangle > s \} \setminus C$ kümesi kürede açıktır ve ölçüsü $0$'dır, bu yüzden boştur. $B$, $\{ \langle \xi, e \rangle > s \}$ kümesinin kapanışıdır ve $C$ kapalıdır, bu yüzden $B \subseteq C$ olur.

5. Kapalı bir $A$ kümesi için madde 4, $\sigma(B_{\le t}) \le \sigma(C_{\le t}) \le \sigma(A_{\le t})$ eşitsizliklerini bütün $t \ge 0$ için verir. Şimdi $A$ bir Borel kümesi olsun. $\sigma$ ölçüsü kompakt küre üzerinde sonludur, bu yüzden içten düzenlidir (@thm:rmk-regular, @prop:rmk-inner-finite). Bu yüzden $\sigma(A_k) > 0$ ve $\sigma(A_k) \to \sigma(A)$ olacak şekilde $A_k \subseteq A$ kapalı kümeleri vardır. $B_k = \{ \langle \xi, e \rangle \ge s_k \}$ kümesinin ölçüsü $\sigma(A_k)$ olsun. $\{ \langle \xi, e \rangle \ge s' \}$ kümesinin ölçüsü $s' \in [-1, 1]$ değişkenine göre sürekli ve kesin azalandır. Bu yüzden $s_k \ge s$ ve $s_k \to s$ olur.

$x \in B_t$ olsun. Bir $y \in B$ için $\lvert x - y \rvert < t$ olur. $B$, $\{ \langle \xi, e \rangle > s \}$ kümesinin kapanışı olduğundan $y$'yi bu açık kümede seçebiliriz. Bu yüzden büyük $k$ için $y \in B_k$ ve $\lvert x - y \rvert \le t - \frac1k$ olur. Bu, $B_t$'nin her noktasının bütün büyük $k$ için $(B_k)_{\le t - 1/k}$ içinde olduğu anlamına gelir. Baskın yakınsaklık gereğince şu geçerlidir:
$$ \sigma(B_t) \le \liminf_{k \to \infty} \sigma\big( (B_k)_{\le t - 1/k} \big) \le \liminf_{k \to \infty} \sigma\big( (A_k)_{\le t - 1/k} \big) \le \sigma(A_t) . $$
:::

::: solution exr:cms-least-dimension
1. `Keeps` programını $m = 100, 120, \ldots, 220$ için, her $m$ için $50$ izdüşümle çalıştırdık. Paylar $0$, $0.02$, $0.22$, $0.62$, $0.96$, $1$ ve $1$'dir. Bunlar bağımsız değildir, çünkü izdüşümün bir çalıştırması her $m$ için aynı taban vektörlerini kullanır. Yarısı için en küçük $m$, $160$'a yakındır; izdüşümlerin neredeyse tamamı için ise $180$'e yakındır. Noktalar ve izdüşümler rastgeledir, bu yüzden başka bir çalıştırma sonuçları bir adım kaydırabilir.
2. Sınır $24 \cdot 25 \cdot \log 100 = 2763$'tür. Olması gerekenden on kattan fazla büyüktür. $n$'nin bile üzerindedir, bu yüzden burada daha küçük bir boyut vermez. Sınırın $100$ noktalı bütün kümeler için ve $0.99$ olasılıkla geçerli olması gerekir; birleşim sınırı da tek vektör için sınır da bir şeyler kaybeder.
3. $4950$ uzaklık ve iki işaret vardır, bu yüzden $9900$ hatanın maksimumunu alın. @prop:sgv-maximum gereğince maksimumun ortalaması en çok $\sqrt{2 \log 9900} = 4.29$ standart sapmadır. $\frac15 = 4.29 \sqrt{(1 - m/n)/(2m)}$ denkleminin $n = 1000$ ile çözümü $m = 187$'dir. Bu, madde 1'deki $160$'ın üzerindedir, çünkü $4.29$ ortalama için yalnızca bir üst sınırdır. @sec:cms-computing kısmındaki tabloda $10\,000$ değişken için verilen $3.86$ ortalamasıyla çözüm $157$'dir. Her ikisi de ispat değil öngörüdür, çünkü hatalar yalnızca yaklaşık olarak Gauss dağılımlıdır.
:::

::: solution exr:cms-lean-direction
Her iki taraf da negatif değildir, bu yüzden kareleri karşılaştırmak yeterlidir. $a = \lvert x \rvert$, $b = \lvert y \rvert$ ve $q = \langle x, y \rangle/(ab) \le 1$ ile karelerin farkı $(a - b)^2 + 2(ab - 1)(1 - q) \ge 0$ olur.

```lean
open scoped RealInnerProductSpace

example {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E] {x y : E}
    (hx : 1 ≤ ‖x‖) (hy : 1 ≤ ‖y‖) :
    ‖‖x‖⁻¹ • x - ‖y‖⁻¹ • y‖ ≤ ‖x - y‖ := by
  have ha : 0 < ‖x‖ := by linarith
  have hb : 0 < ‖y‖ := by linarith
  have h1 : ‖‖x‖⁻¹ • x‖ = 1 := by
    rw [norm_smul, norm_inv, norm_norm, inv_mul_cancel₀ ha.ne']
  have h2 : ‖‖y‖⁻¹ • y‖ = 1 := by
    rw [norm_smul, norm_inv, norm_norm, inv_mul_cancel₀ hb.ne']
  have hp : ⟪x, y⟫ ≤ ‖x‖ * ‖y‖ := real_inner_le_norm x y
  have hq : ‖x‖⁻¹ * (‖y‖⁻¹ * ⟪x, y⟫) = ⟪x, y⟫ / (‖x‖ * ‖y‖) := by
    field_simp
  have hab : 1 ≤ ‖x‖ * ‖y‖ := one_le_mul_of_one_le_of_one_le hx hy
  have hr : ⟪x, y⟫ / (‖x‖ * ‖y‖) ≤ 1 := (div_le_one (by positivity)).2 hp
  have hs : ⟪x, y⟫ / (‖x‖ * ‖y‖) * (‖x‖ * ‖y‖) = ⟪x, y⟫ :=
    div_mul_cancel₀ _ (by positivity)
  refine le_of_sq_le_sq ?_ (norm_nonneg _)
  rw [norm_sub_sq_real, norm_sub_sq_real, h1, h2, real_inner_smul_left,
    real_inner_smul_right, hq]
  nlinarith [sq_nonneg (‖x‖ - ‖y‖), mul_nonneg (sub_nonneg.2 hab) (sub_nonneg.2 hr)]
```
:::
