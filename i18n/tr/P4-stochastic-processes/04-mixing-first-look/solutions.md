---
title: "Çözümler"
source: content/P4-stochastic-processes/04-mixing-first-look/solutions.md
source_hash: "43611984"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mixt-opening
1. Dokuz karma; uzaklık $0.085$'tir.
2. “Kazanırsınız” olayının iki dağılım altındaki olasılıkları en çok $0.167$ kadar farklıdır. Demek ki şansınız $0.333$ ile $0.667$ arasındadır.
3. $B$, bir karmadan sonra olanaklı olan sıraların kümesi olsun. Karılmış deste 1 olasılıkla, düzgün dağılımlı bir deste ise en çok $2^{52}/52! < 10^{-51}$ olasılıkla $B$'dedir.
:::

::: answer chk:mixt-distance
1. $\bar d(100) \le 0.2$'dir, dolayısıyla $d(300) \le d(100) \, \bar d(100)^2 \le 0.004$'tür.
2. Her satır $\pi$'dir, çünkü bir $\mu$ dağılımı için $\mu P$ bu satıra eşittir. Demek ki $d(1) = 0$'dır. $d(0) = 1 - \min_x \pi(x)$ olduğundan karışma zamanı, bu değerin altındaki $\varepsilon$ için 1, aksi hâlde 0'dır.
3. Dağılımı $\mu$ olan bir başlangıç için $X_t$'nin dağılımı $\sum_x \mu(x) P^t(x, \cdot)$ ortalamasıdır. Her olay için $\pi$'den farkı, en çok $d(t)$ olan farkların bir ortalamasıdır.
:::

::: answer chk:mixt-coupling
1. Teorem $T_{x, y}$'yi kullanır, dolayısıyla $t$'den önceki rastgele bir anda buluşmak yetmez. Ama ispat yalnızca, sınırın tek bir $t$ anında $\mathbb{P}(X_t \ne Y_t)$'nin küçük olmasına ihtiyaç duyar.
2. Yalnızca $m$ koordinatın seçilmesi gerekir, dolayısıyla sınır $m (1 - \frac1n)^t$'dir.
3. $100 \log 100 + 100 \log 100 \approx 921.03$'tür, dolayısıyla $922$ adım yeter.
:::

::: answer chk:mixt-sst
1. Hayır. Bu anda $B$ kesinlikle en üsttedir, düzgün dağılım altında ise yalnızca $\frac1n$ olasılıkla en üsttedir.
2. Her $y$ için $P^t(x, y) \ge (1 - \varepsilon) \pi(y)$'dir. $f(y) \ge 0$ ile çarpın ve $y$ üzerinden toplayın.
3. Bütün $x, y$ için $P^m(x, y) = \pi(y)$'dir, dolayısıyla $P^m$'nin her satırı $\pi$'dir ve $d(m) = 0$'dır.
:::

::: answer chk:mixt-riffle
1. $2^t \ge 132600$ olması gerekir. $2^{17} = 131072$ olduğundan bu $t = 18$'dir.
2. İki: $1, 2$ ve $3, 4, 5$. 3 kartı 2 kartından önce durur.
3. Ters çevrilmiş destenin 52 yükselen dizisi vardır ve $k$ karma en çok $2^k$ tane verir. Demek ki $2^k \ge 52$ ve $k \ge 6$'dır.
:::

::: answer chk:mixt-spectral
1. İkinci özdeğer $-0.8$'dir. Demek ki $\gamma = 1.8$ ve $\gamma_* = 0.2$'dir.
2. $\frac12 (1 + \lambda_j)$'dir, özfonksiyonlar aynıdır.
3. $t_{\mathrm{rel}} = 100$'dür. Alt sınır $99 \log 2 \approx 68.6$, üst sınır $\lceil 100 \log 4000 \rceil = 830$'dur.
:::

::: answer chk:mixt-conductance
1. Dağılım düzgündür ve $\{0\}$ ile $\{1\}$ kümelerinin her biri için $\Phi = a$'dır. Demek ki $\Phi_* = a$'dır.
2. $\Phi(A) = 10^{-6}/0.3$'tür, dolayısıyla $t_{\mathrm{mix}}(\frac14) \ge \frac{0.3}{4 \cdot 10^{-6}} = 75000$'dir.
3. Cheeger eşitsizliği ve onun sonucu olan @eq:mixt-cheeger-mixing. Sonuncusu tembel bir zincire de ihtiyaç duyar. $\Phi_*$'ın tanımı ve darboğaz sınırı ona ihtiyaç duymaz.
:::

## Alıştırmalar

::: solution exr:mixt-three-values
$\mu - \nu$ farkları $\frac16, 0, -\frac16$'dır. Demek ki $d_{TV}(\mu, \nu) = \frac16$'dır ve $B = \{1\}$'de bu değere ulaşılır. $(X, Y)$, $(1, 1)$, $(2, 2)$, $(3, 3)$ ve $(1, 3)$ değerlerini $\frac13, \frac13, \frac16, \frac16$ olasılıklarıyla alsın. O zaman $X$'in dağılımı $\mu$'dür, $Y$ düzgün dağılımlıdır ve $\mathbb{P}(X \ne Y) = \frac16$'dır.
:::

::: solution exr:mixt-lazy-weight
1. $P_\delta$ köşegenin dışında $(1 - \delta) P$'dir, dolayısıyla aynı durumlar yollarla birbirine bağlanır. Köşegen en az $\delta > 0$'dır, dolayısıyla zincir aperiyodiktir. Ayrıca $\pi P_\delta = \delta \pi + (1 - \delta) \pi = \pi$'dir.
2. Her adım durumu $1 - \delta$ olasılıkla değiştirir. $u_t$, $t$ anında başlangıçta olma olasılığı olsun. O zaman $u_{t + 1} - \frac12 = (2 \delta - 1)(u_t - \frac12)$'dir, dolayısıyla $d(t) = |u_t - \frac12| = \frac12 |2 \delta - 1|^t$'dir. $\delta = \frac12$ için zincir bir adımdan sonra durağandır.
:::

::: solution exr:mixt-two-states
Durağan dağılım $\pi(0) = \frac{b}{a + b}$ ve $\pi(1) = \frac{a}{a + b}$'dir. $\lambda = 1 - a - b$ ile tümevarım $P^t(0, 1) = \pi(1)(1 - \lambda^t)$ ve $P^t(1, 0) = \pi(0)(1 - \lambda^t)$ verir. İki durum üzerinde uzaklık, tek bir durumdaki farktır. Demek ki
$$ d(t) = \frac{\max(a, b)}{a + b} |\lambda|^t , \qquad \bar d(t) = |P^t(0, 1) - P^t(1, 1)| = |\lambda|^t . $$
$0 < |\lambda| < 1$ ise $d$ kesin azalandır. Yalnızca $a = b = 1$ için sabittir; orada zincirin periyodu 2'dir. $\lambda = 0$ için 1 anından itibaren $0$'dır.
:::

::: solution exr:mixt-not-submultiplicative
1. @prop:mixt-submultiplicative gereğince $d(2t) \le d(t) \, \bar d(t) \le 2 d(t)^2$'dir.
2. $a = b$ için $d(t) = \frac12 |\lambda|^t$'dir, dolayısıyla $2 d(t)^2 = \frac12 |\lambda|^{2t} = d(2t)$'dir. $a = b$ ve $\lambda \ne 0$ için bu, $d(t)^2$'den büyüktür.
:::

::: solution exr:mixt-biased-cube
$\pi(x) = \prod_i p^{x_i} (1 - p)^{1 - x_i}$ olsun. $y$, $x$'in $i$. değeri $0$'dan $1$'e değiştirilmiş hâli ise $\pi(x) \frac pn = \pi(y) \frac{1 - p}{n}$'dir, çünkü öteki çarpanlar aynıdır. Demek ki $\pi$ tersinirdir ve durağandır. Zincir indirgenemezdir ve her durumda yerinde kalabilir.

$\tau$, bütün koordinatların seçilmiş olduğu ilk an olsun. Bütün seçimler verildiğinde, $n$ yere son konan değerler bağımsızdır ve dağılımları $(1 - p, p)$'dir, dolayısıyla $\tau$ verildiğinde, $\tau$'daki durumun dağılımı $\pi$'dir. Bu bir güçlü durağanlık zamanıdır ve kuyruk olasılığı @prop:mixt-hypercube önermesindeki gibidir.

Zincir $(1, \ldots, 1)$ durumunda $p$ olasılıkla, $(0, \ldots, 0)$ durumunda $1 - p$ olasılıkla yerinde kalır. Demek ki yalnızca $p = \frac12$ için tembeldir.
:::

::: solution exr:mixt-odd-cycle
@prop:mixt-eigenvalues önermesinin ispatındaki $e_k$ fonksiyonları $\cos \frac{2 \pi k}{n}$ özdeğerlerini verir. İkinci en büyüğü $\cos \frac{2 \pi}{n}$'dir, dolayısıyla $\gamma = 1 - \cos \frac{2 \pi}{n}$'dir. $k = \frac{n \pm 1}{2}$ için özdeğer $\cos(\pi \pm \frac \pi n) = -\cos \frac \pi n$'dir. Mutlak değeri en büyük olan budur, çünkü $\cos \frac \pi n > \cos \frac{2 \pi}{n}$'dir ve hiçbir $\frac{2 \pi k}{n}$ açısı $\pi$'ye daha yakın değildir. Demek ki $\gamma_* = 1 - \cos \frac \pi n$'dir.

$n = 21$ için her zaman hareket eden yürüyüşte $t_{\mathrm{rel}} \approx 89.5$, tembel yürüyüşte $t_{\mathrm{rel}} = \frac{2}{1 - \cos(2 \pi/21)} \approx 45.0$'dır. Tembel yürüyüş, yarısı kadar sık hareket ettiği hâlde, daha iyidir. Öteki yürüyüş zamanın tek mi çift mi olduğunu unutmak zorundadır ve uzunluğu tek sayı olan bir döngüde bunu ancak döngüyü dolanarak yapabilir.
:::

::: solution exr:mixt-tree
Ağacın $n - 1$ ayrıtı vardır, dolayısıyla derecelerin toplamı $2(n - 1)$'dir. $A$, kökün bir çocuğunun kendisi ile onun altındaki köşelerin kümesi olsun. İçinde $\frac{n - 1}{2}$ köşe ve $\frac{n - 3}{2}$ ayrıt vardır ve tek bir ayrıt dışarı çıkar. Demek ki derecelerinin toplamı $n - 3 + 1 = n - 2$ ve $\pi(A) = \frac{n - 2}{2(n - 1)} < \frac12$'dir. Tembel yürüyüş için ayrıtın akışı $\frac{1}{2 \cdot 2(n - 1)}$'dir. Dolayısıyla $\Phi(A) = \frac{1}{2(n - 2)}$'dir ve @prop:mixt-bottleneck iddiayı verir.

İki köşe arasındaki uzaklık en çok $2 \log_2 n$'dir. Ağacın kısa yolları vardır, ama yürüyüş onları nadiren kullanır, çünkü her iç köşede üç ayrıttan ikisi aşağı gider. $n = 31$ için sınır $14.5$'tir ve bir program karışma zamanını 69 bulur.
:::

::: solution exr:mixt-cliques
Her klikte $\binom n2$ ayrıt vardır, dolayısıyla aralarındaki ayrıtla birlikte bir klikteki derecelerin toplamı $D = n(n - 1) + 1 = n^2 - n + 1$'dir. Hepsinin toplamı $2D$'dir. Tembel yürüyüş için $\Phi(A) = \frac{c}{2 v}$'dir; burada $c$, $A$'dan çıkan ayrıtların sayısı, $v$ ise $A$ içindeki derecelerin toplamıdır. Burada $v \le D$'dir.

$A$ kliklerden biri ise $c = 1$ ve $v = D$'dir, dolayısıyla $\Phi(A) = \frac{1}{2D}$'dir. $0 < \pi(A) \le \frac12$ olan başka her $A$ için, bir kliğin $A$'da, $1 \le j \le n - 1$ olmak üzere, $j$ köşesi vardır. Demek ki $c \ge j(n - j) \ge n - 1 \ge 1$'dir ve yine $\Phi(A) \ge \frac{1}{2D}$'dir.
:::

::: solution exr:mixt-depth
Hedef $15$'e göre simetriktir, dolayısıyla $A = \{0, \ldots, 14\}$ için $\pi(A) = \frac12(1 - \pi(15)) < \frac12$'dir. Metropolis kuralı $\pi(14) P(14, 15) = \frac12 \min(\pi(14), \pi(15)) = \frac12 \pi(15)$ verir. Ayrıca $\pi(A) \ge \pi(7) = e^\beta \pi(15)$'tir. Demek ki $\Phi(A) \le \frac12 e^{-\beta}$'dır ve @prop:mixt-bottleneck $t_{\mathrm{mix}}(\frac14) \ge \frac12 e^\beta$ verir. $\beta = 6$ için bu $201.7$'dir. Örneğin $607.5$ sınırı kesin $\pi(A)$'yı kullanır.
:::

::: solution exr:mixt-eulerian
Yükselen dizilerin sayısı, kırılmaların sayısının 1 fazlasıdır; burada kırılma, $i + 1$ kartının $i$ kartının üstünde durduğu bir $i$ sayısıdır. $n$ kartlık her deste, $n - 1$ kartlık bir deste ile en alttaki kartın $c$ sayısından oluşan yalnız bir ikiliden gelir.

$c$'yi en alta koyun. $c - 1, c$ çifti bir kırılma değildir, çünkü $c$ sondadır. $c \le n - 1$ ise $c, c + 1$ çifti bir kırılmadır. $2 \le c \le n - 1$ için bu çiftler eski destenin $c - 1, c$ çiftinin yerini alır. Demek ki $c = n$ ise ya da $c - 1$ eski destenin bir kırılması idiyse kırılmaların sayısı aynı kalır. Aksi hâlde bir artar.

$r$ yükselen dizisi olan eski bir destenin $r - 1$ kırılması vardır. Demek ki sayı, $c$'nin $r$ değeri için aynı kalır ve öteki $n - r$ değer için artar. $r$ yükselen dizisi olan yeni bir deste, $r$ tane olan eski bir desteden $r$ biçimde ya da $r - 1$ tane olan eski bir desteden $n - (r - 1)$ biçimde gelir.
:::

::: solution exr:mixt-torus
İki yürüyüş de aynı koordinatı seçsin. Onda uyuşuyorlarsa orada birlikte hareket ederler. Uyuşmuyorlarsa, @prop:mixt-cycle önermesindeki bağlaşımda olduğu gibi, ikisinden biri hareket eder. Her yürüyüş kendi başına alıştırmadaki yürüyüştür ve uyuşan bir koordinat öyle kalır.

Herhangi bir anda bir koordinatı düşünün. Yürüyüşler onda uyuşana kadar ortalama en çok $\frac{n^2}{4}$ seçime ihtiyaç duyar. Seçilmeleri arasındaki süreler hareketlerden bağımsızdır ve ortalamaları $m$'dir. Demek ki ortalama süre en çok $\frac{m n^2}{4}$'tür. Markov eşitsizliği gereğince, en çok $\frac12$ olasılıkla $L = \lceil m n^2/2 \rceil$ adımdan fazla sürer. Bu her durum çiftinden geçerlidir, dolayısıyla Markov özelliği gereğince koordinat, $L$ adımlık $j$ bloktan sonra en çok $2^{-j}$ olasılıkla hâlâ farklıdır. Birleşim sınırı gereğince en az bir koordinatın farklı olması olasılığı en çok $m \, 2^{-j}$'dir. $j = \lceil \log_2 (4m) \rceil$ için bu en çok $\frac14$'tür ve @thm:mixt-coupling-bound uygulanır.
:::

::: solution exr:mixt-separation
1. $R(x, y) = \frac{P(x, y) - c \, \pi(y)}{1 - c}$ matrisinin elemanları negatif değildir ve satır toplamları 1'dir. Her adımdan önce, $c$ olasılıkla tura gelen bir madenî para atın. Tura gelirse sonraki durumu $\pi$'den, yazı gelirse $R(x, \cdot)$'ten çekin. O zaman sonraki durumun dağılımı $c \pi + (1 - c) R(x, \cdot) = P(x, \cdot)$'tir, dolayısıyla bu, paraların ve durumların filtrasyonuyla, zincirdir. $\tau$, ilk turanın adımından sonraki an olsun. $\tau = t$ verildiğinde $X_t$ durumu $\pi$'den yeni bir çekiliştir. Ayrıca $\mathbb{P}_x(\tau > t) = (1 - c)^t$'dir.

2. Tersinirlik gereğince $P^t(z, y)/\pi(y) = P^t(y, z)/\pi(z)$'dir. Demek ki $u(z) = P^t(x, z)$ ve $v(z) = P^t(y, z)$ ile, $\sum_z \pi(z) = 1$ olmak üzere Cauchy-Schwarz eşitsizliği gereğince
$$ \frac{P^{2t}(x, y)}{\pi(y)} = \sum_z \frac{u(z) v(z)}{\pi(z)} = \sum_z \pi(z) \Big( \frac{\sqrt{u(z) v(z)}}{\pi(z)} \Big)^2 \ge \Big( \sum_z \sqrt{u(z) v(z)} \Big)^2 , $$
elde edilir. $\sqrt{uv} \ge \min(u, v)$ ve $\sum_z \min(u, v) = \sum_z (u - (u - v)^+) = 1 - d_{TV}(u, v) \ge 1 - \bar d(t)$ olduğundan oran en az $(1 - \bar d(t))^2$'dir. Demek ki tersinir zincirler için ayrılma, toplam varyasyon küçük olduktan kısa süre sonra küçüktür.
:::

::: solution exr:mixt-random-to-top
1. $t$ adımdan sonra seçilen $m$ kart en üsttedir; en son seçilen birincidir. Öteki $n - m$ kart artan sırayla onları izler. Seçilen kartları son seçilişlerinin sırasıyla listeleyin. Kartların adlarının bir permütasyonu seçimlerin dağılımını değiştirmez. Demek ki $M = m$ verildiğinde bu liste, $m$ farklı kartın $\frac{n!}{(n - m)!}$ listesi arasında düzgün dağılımlıdır. Demek ki $\sigma$'nın koşullu olasılığı, son $n - m$ kartı artan ise, yani $n - m \le \ell(\sigma)$ ise, $\frac{(n - m)!}{n!}$, aksi hâlde $0$'dır. $m$ üzerinden toplayın.

2. $\ell \le n$ için düzgün dağılımlı bir sıranın son $\ell$ kartı $\frac{1}{\ell!}$ olasılıkla artandır. Demek ki $\ell(\sigma) = \ell$, $\ell < n$ ise bütün sıraların $\frac{1}{\ell!} - \frac{1}{(\ell + 1)!}$ payı için, $\ell = n$ ise $\frac{1}{n!}$ payı için sağlanır. $\frac12 \sum_\sigma |\frac{1}{n!} q_{\ell(\sigma)} - \frac{1}{n!}|$ toplamı formüldür. Bu, ters karma için uzaklıktır ve @lem:mixt-inverse gereğince üstten rastgele yere karma için de uzaklıktır. $M$'nin dağılımı adım adım çıkar: $m$ farklı karttan sonra sonraki seçim $1 - \frac mn$ olasılıkla yeni bir kart verir.
:::

::: solution exr:mixt-l2
1. $\pi$ ağırlıklı Cauchy-Schwarz eşitsizliği gereğince
$$ 4 \, d_{TV}(P^t(x, \cdot), \pi)^2 = \Big( \sum_y \pi(y) \Big| \frac{P^t(x, y)}{\pi(y)} - 1 \Big| \Big)^2 \le \sum_y \pi(y) \Big( \frac{P^t(x, y)}{\pi(y)} - 1 \Big)^2 . $$
@eq:mixt-expansion gereğince $y \mapsto \frac{P^t(x, y)}{\pi(y)} - 1$ fonksiyonunun ortonormal tabandaki katsayıları $j \ge 2$ için $\lambda_j^t f_j(x)$'tir. Demek ki sağ taraf $\sum_{j \ge 2} \lambda_j^{2t} f_j(x)^2$'dir.

2. Burada özfonksiyonlar, $\chi_A^2 = 1$ olan $\chi_A$'lardır. Demek ki
$$ 4 \, d(t)^2 \le \sum_{k = 1}^n \binom nk \Big( 1 - \frac kn \Big)^{2t} \le \sum_{k = 1}^n \binom nk e^{-2tk/n} = (1 + e^{-2t/n})^n - 1 \le \exp(n e^{-2t/n}) - 1 . $$
$t \ge \frac12 n \log n + \frac34 n$'de $n e^{-2t/n} \le e^{-3/2}$ ve $\frac12 \sqrt{\exp(e^{-3/2}) - 1} < 0.25$'tir. Bu, $n = 20$ için $t_{\mathrm{mix}}(\frac14) \le 45$, $n = 100$ için $306$ verir; bağlaşım orada $88$ ve $600$ verir. Baştaki $\frac12 n \log n$ terimi bağlaşımınkinin yarısıdır ve $39$ ve $275$ kesin değerleri ona yakındır.
:::

::: solution exr:mixt-test-function
1. Bir sabit çıkarırsak $\mathcal{E}(f)$ de $\pi(f^2) - \pi(f)^2$ varyansı da aynı kalır. Demek ki $\pi(f) = 0$ alabiliriz ve o zaman iddia @eq:mixt-gap-minimum ifadesidir.

2. Çift sayı olan $n$ için her hareket $f$'yi, $0$'da ve $\frac n2$'de de, tam 1 değiştirir. Zincir $\frac12$ olasılıkla hareket eder, dolayısıyla $\mathcal{E}(f) = \frac14$'tür. Sonra, $\pi(f) = \frac n4$ ve
$$ \pi(f^2) = \frac1n \Big( 2 \sum_{k = 1}^{n/2 - 1} k^2 + \frac{n^2}{4} \Big) = \frac{(n - 1)(n - 2)}{12} + \frac n4 = \frac{n^2 + 2}{12} . $$
Varyans $\frac{n^2 + 2}{12} - \frac{n^2}{16} = \frac{n^2 + 8}{48}$, oran ise $\frac{12}{n^2 + 8}$'dir. $n = 20$ için bu $0.0294$, gerçek aralık $0.0245$ ve $2 \Phi_* = 0.1$'dir. Burada eğimi yavaş değişen bir test fonksiyonu bir gösterge fonksiyonunu yener.
:::

::: solution exr:mixt-bayer-diaconis
1. Bir kartın bitlerini, son bit ilk basamak olmak üzere, 2 tabanında bir sayı olarak okuyun. Bu, $\{0, 1\}^k$'den $\{0, \ldots, a - 1\}$'e birebir örten bir dönüşümdür, dolayısıyla sayılar bağımsız ve düzgün dağılımlıdır. @prop:mixt-riffle-sst önermesinin ispatındaki ilk adım gereğince deste bu sayılara göre sıralanmıştır ve sayıları eşit olan kartlar sıralarını korur.

2. $\sigma$'nın kartları yukarıdan aşağıya $\sigma_1, \ldots, \sigma_n$ ve $s_i$, $\sigma_i$ kartının sayısı olsun. Sonuç ancak ve ancak, $\sigma_i > \sigma_{i + 1}$ olan $e$ yerde $s_i < s_{i + 1}$ olmak üzere, $s_1 \le s_2 \le \cdots \le s_n$ ise $\sigma$'dır, çünkü sayıları eşit olan kartlar artan sırada durur. $t_i$, $s_i$ ile eşitliğe izin verilen $j < i$ yerlerinin sayısının toplamı olsun. O zaman $t_1 < \cdots < t_n$, $\{0, \ldots, a - 1 + (n - 1 - e)\}$ içindeki herhangi bir kesin artan listedir. Böyle $\binom{a + n - 1 - e}{n}$ liste vardır.

3. 2\. madde gereğince ters karmalar $\sigma$'yı $a^{-n} \binom{a + n - 1 - e}{n}$ olasılıkla verir. Demek ki @lem:mixt-inverse lemmasının ispatı gereğince $k$ iki desteli karma, $\rho = \sigma^{-1}$ ters permütasyonunu bu olasılıkla verir. $\rho$ destesinde $i$ kartı $\sigma_i$ yerinde durur. Demek ki $i + 1$ kartı, tam $e$ tane $i$ sayısı için $i$ kartının üstünde durur ve $\rho$'nun $r = e + 1$ yükselen dizisi vardır. Olasılık $2^{-nk} \binom{2^k + n - r}{n}$'dir.
:::

::: solution exr:mixt-cheeger-sharp
1. $\gamma \ge 1$ ise gösterilecek bir şey yoktur. $\gamma < 1$ ve $u = \mathcal{E}(g)/\langle g, g \rangle_\pi$ olsun. O zaman @eq:mixt-cheeger-step gereğince $u \le \gamma$'dır. Son kestirim yapılmadan, ispatın 3. adımı $\Phi_*^2 \le u(2 - u)$ verir. $u(2 - u)$ fonksiyonu $[0, 1]$ üzerinde artar, dolayısıyla $\Phi_*^2 \le \gamma(2 - \gamma) = 1 - (1 - \gamma)^2$'dir. $\gamma$ için çözün.

2. $n$ çift sayı olmak üzere, döngü üzerindeki tembel yürüyüş için $\Phi_* = \frac1n$ ve $\gamma \le \frac{\pi^2}{n^2}$'dir. Sınır, çift sayı olan bütün $n$'ler için $c \, n^{-\alpha} \le \pi^2 n^{-2}$ verirdi; bu, $\alpha < 2$ ve büyük $n$ için yanlıştır.

3. @exr:mixt-cliques alıştırmasındaki gibi $\Phi(A) = \frac{c}{2v}$'dir; çizge bağlantılı olduğundan $c \ge 1$, derecelerin toplamı $2m$ olduğundan $v \le m$'dir. Demek ki $\Phi_* \ge \frac{1}{2m}$'dir. Zincir tembel ve tersinirdir ve $\pi_{\min} \ge \frac{1}{2m}$'dir. @eq:mixt-cheeger-mixing gereğince $t_{\mathrm{mix}}(\frac14) \le \lceil 8m^2 \log(8m) \rceil$'dir.
:::

::: solution exr:mixt-compute
İşi @alg:mixt-riffle içindeki `RiffleTV` fonksiyonu yapar.

1. $k \le 10$ için Kısım 4.1'deki tabloya bakın. Sonra $d(11) \approx 0.022$ ve $d(12) \approx 0.011$'dir. Son adımlarda uzaklık yarıya iner.
2. 32 kart için $d(6) \approx 0.322$ ve $d(7) \approx 0.164$'tür, dolayısıyla 7 karma gerekir. 104 kart için $d(8) \approx 0.454$ ve $d(9) \approx 0.237$'dir, dolayısıyla 9 karma gerekir.
:::

::: solution exr:mixt-lean-tv
Simetri `tvDist_comm` lemmasıdır. İkinci ifade, $\pi$ üzerinden üçgen eşitsizliği ve sonra ikinci terim için simetridir.

```lean
import Mathlib.MeasureTheory.Measure.TotalVariation.Defs
open MeasureTheory

example {S : Type*} [MeasurableSpace S] (μ ν : Measure S) :
    tvDist μ ν = tvDist ν μ :=
  tvDist_comm μ ν

example {S : Type*} [MeasurableSpace S] (μ ν π : Measure S) [IsProbabilityMeasure π]
    (ε : ℝ) (hμ : tvDist μ π ≤ ε) (hν : tvDist ν π ≤ ε) : tvDist μ ν ≤ 2 * ε := by
  have h := tvDist_triangle μ π ν
  rw [tvDist_comm π ν] at h
  linarith
```
:::
