---
title: Çözümler
source: content/P8-high-dimensional-probability/08-gaussian-comparison/solutions.md
source_hash: "f9b226db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gcp-opening
1. $\max(X_1, X_2) = \frac12 (X_1 + X_2) + \frac12 \lvert X_1 - X_2 \rvert$ ve $X_1 - X_2 \sim N(0, a^2)$. Dolayısıyla ortalama $\frac a2 \sqrt{2/\pi} = a/\sqrt{2\pi}$ olur.
2. Birinci ortalama $0$'dır. İkincisi $\mathbb{E} \lvert \langle g, t \rangle \rvert = \lvert t \rvert \sqrt{2/\pi}$ olur.
:::

::: answer chk:gcp-interpolation
1. $f(x) = x^3$ ile $\mathbb{E} g^4 = 3 \, \mathbb{E} g^2$ elde ederiz, $f(x) = x$ ise $\mathbb{E} g^2 = 1$ verir. Dolayısıyla $\mathbb{E} g^4 = 3$.
2. $\mathbb{E} f(X)$ en az $\mathbb{E} f(Y)$ kadardır. $f$'nin ikinci türevlerinin $H$ matrisi pozitif yarı tanımlıdır, $D = \Sigma^X - \Sigma^Y$ de öyledir. O zaman $\sum_{i,j} D_{ij} H_{ij} = \operatorname{tr}(D^{1/2} H D^{1/2}) \ge 0$ ve $\phi' \ge 0$ olur.
:::

::: answer chk:gcp-slepian
1. @thm:gcp-slepian için gereken varsayımlar sağlanır, dolayısıyla olasılık en az $\mathbb{P}(Y_i \le \tau \text{ bütün } i \text{ için}) = \Phi(\tau)^n$ kadardır.
2. $X$ ile $Y$'yi değiş tokuş edebiliriz, dolayısıyla @eq:gcp-slepian bütün $\tau_i$ için eşitlikle sağlanır. Dağılımlar aynıdır; kovaryans matrisleri eşit olduğundan öyle de olmalıdır.
:::

::: answer chk:gcp-sudakov-fernique
1. $\frac a{\sqrt2} g_i$ değişkenlerinin uzaklıkları $a$'dır. Dolayısıyla $\mathbb{E} \max_i X_i \le \frac a{\sqrt2} \mathbb{E} \max_i g_i$.
2. $p_i$'yi $\sum_j p_i p_j$ olarak yazmak için. Bu, $D_{ii} p_i$ köşegen terimlerini ikililere ait terimlere dönüştürür ve geriye yalnızca uzaklıklar kalır.
:::

::: answer chk:gcp-gordon
1. $-X$ ve $-Y$ tabloları aynı varsayımları sağlar ve $\min_i \max_j (-X_{ij}) = - \max_i \min_j X_{ij}$ olur. Dolayısıyla $\mathbb{E} \max_i \min_j X_{ij} \ge \mathbb{E} \max_i \min_j Y_{ij}$.
2. $X_{11} \sim N(0, \sigma^2)$ ve $Y_{11} \sim N(0, \eta^2)$ olsun. $\sigma > \eta$ ise @eq:gcp-gordon-law her $\tau > 0$ için geçersizdir. $\sigma < \eta$ ise her $\tau < 0$ için geçersizdir.
:::

::: answer chk:gcp-matrices
1. İki standart taban. Bunlar birim kürelerin üzerindedir, dolayısıyla en büyük elemanın ortalaması en çok $\mathbb{E} \max_{j \le n} g_j + \mathbb{E} \max_{i \le m} h_i \le \sqrt{2 \log n} + \sqrt{2 \log m}$ olur. $mn$ bağımsız değişken için $\sqrt{2 \log(mn)}$ sınırı daha iyidir.
2. İspat her iki küre üzerinden bir maksimum alır, hiçbir zaman bir minimum almaz. Ayrıca $s_1(G) = s_1(G^{\mathsf T})$, dolayısıyla $m$ ile $n$ aynı rolü oynar.
:::

::: answer chk:gcp-sudakov
1. Bütün uzaklıklar $\sqrt2$'dir. Dolayısıyla $1$ yarıçaplı bir yuvar yalnızca merkezini içerir ve $N(T, d, 1) = \infty$ olur.
2. Hayır. Yuvar, uzaklıkları $\sqrt2$ olan sonsuz bir ortonormal dizi içerir. @prop:rmn-packing gereğince $N(B, \varepsilon) = \infty$ eşitliği $\varepsilon \le \frac1{\sqrt2}$ için geçerlidir.
:::

::: answer chk:gcp-width
1. $y$ kadar öteleme her değişkene aynı $\langle g, y \rangle$ değerini ekler ve bunun ortalaması $0$'dır. Mutlak değer bu adımı engeller. Örneğin $\{0\}$ ve $\{y\}$ kümeleri $0$ ve $\lvert y \rvert \sqrt{2/\pi}$ verir.
2. $a_m - 5 \ge \sqrt{2 \log 100} = 3.035$ olması gerekir. $a_{65} = 8.031$ ve $a_{66} = 8.093$ olduğundan bu, $m \ge 66$ için sağlanır.
:::

::: answer chk:gcp-computing
1. $K \ge 2 \log(200) \cdot 10^4$, dolayısıyla $K = 105\,967$ örnek gerekir.
2. $\mathbb{E} \langle g, y \rangle = 0$ olduğundan ortalama yine $w(T)$'dir. Ama o zaman hata çubuğunda $r$ yerine $\max_i \lvert t_i \rvert$ gerekir. $0$'dan uzak noktalar için ortak $\langle g, y \rangle$ terimi $\lvert y \rvert / \sqrt K$ mertebesinde bir hata verir.
:::

## Alıştırmalar

::: solution exr:gcp-segment
Bir doğru parçası üzerindeki doğrusal bir fonksiyon maksimumunu bir uç noktada alır. Dolayısıyla yukarıdaki ilk cevap gereğince her iki kümenin genişliği $\mathbb{E} \max(\langle g, x \rangle, \langle g, y \rangle) = \lvert x - y \rvert/\sqrt{2\pi}$ olur.
:::

::: solution exr:gcp-opposite
Supremum her iki durumda da $\lvert \langle g, x \rangle \rvert$, ortalaması da $\lvert x \rvert \sqrt{2/\pi}$ olur. Bu, $2 \lvert x \rvert$ uzaklığı için @exr:gcp-segment ile uyuşur.
:::

::: solution exr:gcp-two
$a \ge b$ için sağ taraf $\frac12(a + b) + \frac12(a - b) = a$ olur ve $a$ ile $b$'ye göre simetriktir. $g_1 - g_2 \sim N(0, 2)$ olduğundan maksimumun ortalaması $\frac12 \sqrt2 \sqrt{2/\pi} = 1/\sqrt\pi$ olur.
:::

::: solution exr:gcp-sum
1. $\sup_{s, t} \langle g, s + t \rangle = \sup_s \langle g, s \rangle + \sup_t \langle g, t \rangle$, çünkü $s$ ve $t$ birbirinden bağımsız olarak değişir. Her iki supremum da $-\infty$'dan büyüktür ve integrallenebilir değişkenlerle alttan sınırlıdır. Dolayısıyla ortalamalar, sonsuz olduklarında da toplanır.
2. Küme, $-v_i$'den $v_i$'ye giden doğru parçalarının toplamıdır. Madde 1 ve @exr:gcp-opposite gereğince genişlik $\sqrt{2/\pi} \sum_i \lvert v_i \rvert$ olur. Standart taban, küpü ve $n \sqrt{2/\pi}$ genişliğini verir.
:::

::: solution exr:gcp-parts
1. $f$ ve $f'$ ılımlı büyümeli olduğundan, $f$ ve $f'$ fonksiyonlarının $\varphi$ ile ve $x \varphi$ ile çarpımları integrallenebilirdir ve $f(x) \varphi(x) \to 0$ yakınsaması $x \to \pm\infty$ için geçerlidir. Dolayısıyla $\int x f(x) \varphi(x) \, dx = - \int f(x) \varphi'(x) \, dx = \int f'(x) \varphi(x) \, dx$.
2. $g$'nin, numarası $i$ olan dışındaki bütün koordinatlarını sabit tutalım. Madde 1, bu koordinatın fonksiyonu için geçerlidir. Öbür koordinatlar üzerinden integral alalım. Fonksiyonlar ılımlı büyümeli olduğundan bütün integraller mutlak yakınsar, dolayısıyla Fubini teoremi (@thm:fub-fubini) iddiayı verir.
3. $A = \Sigma^{1/2}$ ve $h(z) = f(Az)$ olsun. $\lvert Az \rvert \le \lVert A \rVert \lvert z \rvert$ olduğundan $h$ fonksiyonu ve $\partial_l h(z) = \sum_j A_{jl} \, \partial_j f(Az)$ türevleri ılımlı büyümelidir. $X$ vektörünün dağılımı $Ag$'nin dağılımıdır (@prop:lind-gaussian-linear). Madde 2 gereğince şu elde edilir:
$$ \mathbb{E} X_i f(X) = \sum_l A_{il} \, \mathbb{E} g_l h(g) = \sum_l \sum_j A_{il} A_{jl} \, \mathbb{E} \, \partial_j f(Ag) = \sum_j \Sigma_{ij} \, \mathbb{E} \, \partial_j f(X) , $$
çünkü $A A^{\mathsf T} = \Sigma$.
:::

::: solution exr:gcp-mean-length
1. $a_k a_{k+1} = 2 \, \Gamma(\frac k2 + 1)/\Gamma(\frac k2) = k$. Jensen eşitsizliği gereğince $a_k^2 \le \mathbb{E} \lvert g^{(k)} \rvert^2 = k$. Bir koordinat daha eklemek vektörü uzatır, dolayısıyla $a_{k-1} \le a_k$ ve $a_k^2 \ge a_{k-1} a_k = k - 1$ eşitsizlikleri $k \ge 2$ için geçerlidir. $k = 1$ için alt sınır $0$'dır.
2. $x = k - \frac12$ ve $y = k + \frac12$ koyalım. O zaman $b_k = x + \frac1{8x}$, $b_{k+1} = y + \frac1{8y}$, $xy = k^2 - \frac14$ ve $x^2 + y^2 = 2xy + 1$ olur. Dolayısıyla şu elde edilir:
$$ b_k b_{k+1} = xy + \frac{x^2 + y^2}{8xy} + \frac1{64xy} = k^2 - \frac14 + \frac14 + \frac18 \cdot \frac1{xy} + \frac1{64xy} = k^2 + \frac9{64k^2 - 16} . $$
Buna göre $q_k q_{k+1} = k^2/(b_k b_{k+1}) = \big( 1 + \frac9{k^2(64k^2 - 16)} \big)^{-1}$. Bu sayı $k$ ile artar, dolayısıyla $q_{k+1} q_{k+2} > q_k q_{k+1}$ ve $q_{k+2} > q_k$ olur. Madde 1 gereğince $a_k^2/k \to 1$, dolayısıyla $q_k \to 1$. Limiti $1$ olan artan bir $q_k, q_{k+2}, q_{k+4}, \ldots$ dizisinde bütün terimler, limit olan $1$ değerinin altındadır. Dolayısıyla $a_k^2 < b_k$.
3. Madde 1 gereğince $a_{k+1} - a_k = (k - a_k^2)/a_k$. Bu, $(k - b_k)/\sqrt{b_k}$ değerinden büyüktür. $x = k - \frac12$ ile $k - b_k = \frac12 - \frac1{8x} = \frac{4x - 1}{8x}$ olur. Öbür yanda $\sqrt{k+1} - \sqrt k = 1/(\sqrt{k+1} + \sqrt k)$ ve $(\sqrt{k+1} + \sqrt k)^2 \ge 4k + 1 = 4x + 3$ olur. Dolayısıyla $(4x - 1)^2 (4x + 3) \ge 64 x^2 b_k = 64x^3 + 8x$ olması yeterlidir, bu da $16x^2 - 28x + 3 \ge 0$ demektir. Bu, $x \ge \frac52$ için, yani $k \ge 3$ için sağlanır. $\sqrt k - a_k$ sayıları $k = 1, 2, 3$ için $0.202$, $0.161$ ve $0.136$ olur.
:::

::: solution exr:gcp-width-rules
1. Daha büyük bir küme üzerindeki supremum daha büyüktür. Her $g$ için $t \mapsto \langle g, t \rangle$ fonksiyonu süreklidir, dolayısıyla $T$ üzerindeki ve kapanış üzerindeki supremumları aynıdır. Bir dışbükey bileşim için $\sum_i \lambda_i \langle g, t_i \rangle \le \max_i \langle g, t_i \rangle$ olur, dolayısıyla dışbükey örtü daha büyük bir değer vermez.
2. $\sup_{t \in T} \langle g, Ut + y \rangle = \sup_{t \in T} \langle U^{\mathsf T} g, t \rangle + \langle g, y \rangle$. $U^{\mathsf T} g$ vektörünün dağılımı $g$'nin dağılımıdır ve $\mathbb{E} \langle g, y \rangle = 0$ olur. $a \ge 0$ için $aT$ üzerindeki supremum $a \sup_T \langle g, t \rangle$, $a < 0$ için ise $\lvert a \rvert \sup_T \langle -g, t \rangle$ olur; burada $-g$'nin dağılımı $g$'nin dağılımıdır.
3. $s$ ve $t$ üzerinden supremum $\sup_t \langle g, t \rangle + \sup_s \langle -g, s \rangle$ olur. Her ikisinin de ortalaması $w(T)$'dir.
4. İki $s, t \in T$ noktası için kural 1 ve @exr:gcp-segment gereğince $w(T) \ge w(\{s, t\}) = \lvert s - t \rvert/\sqrt{2\pi}$ olur. Supremum alalım. Kural 3 ve $\langle g, s - t \rangle \le \lvert g \rvert \Delta(T)$ gereğince $w(T) \le \frac12 \Delta(T) \, \mathbb{E} \lvert g \rvert \le \frac{\sqrt n}2 \Delta(T)$ olur.
5. $g'$, $\mathbb{R}^k$ içinde standart bir Gauss vektörü olsun. $T$ üzerindeki $\langle g', \psi(t) \rangle$ ve $\langle g, t \rangle$ süreçlerinin kanonik metrikleri $\lvert \psi(s) - \psi(t) \rvert$ ve $\lvert s - t \rvert$ olur. Dolayısıyla iddia, @thm:gcp-sudakov-fernique ile verilen sonuçtur.
:::

::: solution exr:gcp-sparse
1. $J$'yi sabit tutalım. $J$ dışında $0$ olan birim vektörler üzerinden $\langle g, x \rangle$ iç çarpımının supremumu $\lvert g_J \rvert$ olur. Sıfırdan farklı koordinatlarının sayısı daha az olan bir vektör de bir $J$'ye aittir.
2. $0 < q \le 1$ için binom formülü $\binom ns q^s \le (1 + q)^n \le e^{nq}$ verir. $q = s/n$ koyalım. Bu, istenen sınırdır. $g \mapsto \lvert g_J \rvert$ fonksiyonu $1$-Lipschitz'dir ve ortalaması $a_s \le \sqrt s$ olur. @thm:lsi-herbst gereğince $\lvert g_J \rvert - a_s$ değişkenleri @prop:sgv-maximum için gereken varsayımı $\sigma = 1$ ile sağlar. Dolayısıyla $w(T_s) \le a_s + \sqrt{2 \log \tbinom ns} \le \sqrt s + \sqrt{2 s \log(en/s)}$.
3. $s \le n$ olduğundan $\log(en/s) \ge 1$ ve $\sqrt s \le \sqrt{s \log(en/s)}$ olur. Dolayısıyla $C = 1 + \sqrt2$ yeterlidir.
:::

::: solution exr:gcp-cross-cover
1. @thm:gcp-sudakov ve @prop:gcp-width-table içindeki madde 3 gereğince $c \, \varepsilon \sqrt{\log N(K, \varepsilon)} \le \sqrt{2 \log(2n)}$, dolayısıyla $\log N(K, \varepsilon) \le 2 \log(2n)/(c \varepsilon)^2$ olur. $\frac12 K$ kümesinin çapı $1$'dir ve $2n$ köşesi vardır; ayrıca $N(K, \varepsilon) = N(\frac12 K, \frac\varepsilon2)$ olur. Dolayısıyla @lem:gcp-maurey şunu verir: $\log N(K, \varepsilon) \le \lceil 4/\varepsilon^2 \rceil \log(2n)$. İki sınır aynı biçimdedir.
2. Farklı iki köşenin uzaklığı en az $\sqrt2 \ge 2 \varepsilon$ olur. Dolayısıyla @prop:rmn-packing şunu verir: $N(K, \varepsilon) \ge P(K, 2\varepsilon) \ge 2n$.
:::

::: solution exr:gcp-maurey
$x = \sum_i \lambda_i v_i$ olsun ve $Z$, $\lambda_i$ olasılıkla $v_i$ değerini alsın; böylece $\mathbb{E} Z = x$ olur. Bağımsız bir $Z'$ kopyası için $\langle Z - x, Z' - x \rangle$ iç çarpımının ortalaması $0$'dır, dolayısıyla $\mathbb{E} \lvert Z - Z' \rvert^2 = 2 \, \mathbb{E} \lvert Z - x \rvert^2$. Çap en çok $1$'dir, dolayısıyla $\mathbb{E} \lvert Z - x \rvert^2 \le \frac12$. $k = \lceil 1/\varepsilon^2 \rceil$ olsun ve $Z_1, \ldots, Z_k$, $Z$'nin bağımsız kopyaları olsun. Karışık terimlerin ortalaması yine $0$'dır, dolayısıyla şu elde edilir:
$$ \mathbb{E} \Big\lvert \frac1k \sum_{i=1}^k Z_i - x \Big\rvert^2 = \frac1k \, \mathbb{E} \lvert Z - x \rvert^2 \le \frac1{2k} \le \frac{\varepsilon^2}2 < \varepsilon^2 . $$
Dolayısıyla köşelerin bir seçimi için bunlardan $k$ tanesinin ortalamasının $x$'e uzaklığı $\varepsilon$'dan küçüktür. $k$ köşenin ortalamaları $K$'nin noktalarıdır ve bunlardan en çok $V^k$ tane vardır. Bunlar $x$'e bağlı değildir, dolayısıyla $K$'nin bir örtüsünün merkezleridir.
:::

::: solution exr:gcp-variances
1. $n = 1$ için hiçbir koşul yoktur. $X_1 = 2 g_1$ ve $Y_1 = g_1$ olsun. O zaman $\mathbb{P}(X_1 \le \tau) < \mathbb{P}(Y_1 \le \tau)$ eşitsizliği $\tau > 0$ için geçerlidir. $n = 2$ için $X = (2g_1, 2g_2)$ ve $Y = (g_1, g_2)$ olsun. İkilinin her iki kovaryansı da $0$'dır ve maksimumların ortalamaları $2/\sqrt\pi$ ve $1/\sqrt\pi$ olur.
2. $i \ne j$ için $\lVert X_i - X_j \rVert_{L^2}^2 = \mathbb{E} X_i^2 + \mathbb{E} X_j^2 - 2 \, \mathbb{E} X_i X_j \le \mathbb{E} Y_i^2 + \mathbb{E} Y_j^2 - 2 \, \mathbb{E} Y_i Y_j = \lVert Y_i - Y_j \rVert_{L^2}^2$ olur. Dolayısıyla @thm:gcp-sudakov-fernique uygulanabilir.
:::

::: solution exr:gcp-absolute
1. Birinci eşitsizlik $a \le \lvert a \rvert$ olduğundan geçerlidir. $\sup_t \lvert \langle g, t \rangle \rvert = \max( \sup_t \langle g, t \rangle, \sup_t \langle -g, t \rangle )$ olur. $0 \in T$ ise her iki sayı da en az $0$'dır, dolayısıyla maksimum en çok toplamları kadardır. Toplamın ortalaması $2 w(T)$'dir.
2. Madde 1'i, genişliği $w(T)$ olan $T - t_0$ kümesine uygulayın ve $\lvert \langle g, t \rangle \rvert \le \lvert \langle g, t - t_0 \rangle \rvert + \lvert \langle g, t_0 \rangle \rvert$ eşitsizliğini kullanın.
3. $T$, $0$'dan $x \ne 0$ noktasına giden doğru parçası olsun. O zaman $w(T) = \lvert x \rvert/\sqrt{2\pi}$ ve $\overline w(T) = \mathbb{E} \lvert \langle g, x \rangle \rvert = \lvert x \rvert \sqrt{2/\pi} = 2 w(T)$ olur.
:::

::: solution exr:gcp-chevet-norms
1. $T = S^{n-1}$ ve $S = S^{m-1}$ birim kürelerini alalım. O zaman $r(T) = r(S) = 1$ ve sağ taraf $a_n + a_m \le \sqrt n + \sqrt m$ olur.
2. $j$ sütunu $G e_j$'dir ve uzunluğu $\max_{\lvert y \rvert \le 1} \langle G e_j, y \rangle$ olur. $T$, $\ell^1$'in $\mathbb{R}^n$ içindeki yuvarı, $S$ de $\mathbb{R}^m$'nin birim yuvarı olsun. Her ikisi de $0$'ı içerir ve $r(T) = r(S) = 1$ olur. Sağ taraf $\mathbb{E} \max_j \lvert g_j \rvert + a_m \le \sqrt{2 \log(2n)} + \sqrt m$ olur. Soldaki supremum en az sütun uzunluklarının en büyüğü kadardır, çünkü $e_j \in T$.
3. Her iki küme de küptür; $r(T) = \sqrt n$ ve $r(S) = \sqrt m$ olur. Sınır $\sqrt m \, n \sqrt{2/\pi} + \sqrt n \, m \sqrt{2/\pi} = \sqrt{2/\pi} \, \sqrt{mn} \, (\sqrt n + \sqrt m)$ olur.
:::

::: solution exr:gcp-polytope-volume
$\frac12 K$ kümesi $V$ noktanın dışbükey örtüsüdür ve çapı en çok $1$'dir. $\varepsilon > 0$ için bu küme, $\frac\varepsilon2$ ve $\lceil 4/\varepsilon^2 \rceil \le 4/\varepsilon^2 + 1$ ile kullanılan @lem:gcp-maurey gereğince, yarıçapı $\frac\varepsilon2$ olan en çok $V^{4/\varepsilon^2 + 1}$ yuvarın bir birleşiminin içindedir. Dolayısıyla $K$, yarıçapı $\varepsilon$ olan aynı sayıda yuvarın içindedir ve şu elde edilir:
$$ \frac{\operatorname{vol}(K)}{\operatorname{vol}(B)} \le V^{4/\varepsilon^2 + 1} \varepsilon^n = \exp\Big( \frac{4 \log V}{\varepsilon^2} + \log V + n \log \varepsilon \Big) . $$
$\varepsilon = 4 \sqrt{(\log V)/n}$ seçelim. Birinci terim $\frac n4$ olur, ikincisi de varsayım gereğince en çok $\frac n4$ olur. Dolayısıyla sağ taraf en çok $(\sqrt e \, \varepsilon)^n$ olur, bu da @eq:gcp-polytope-volume ile verilen sınırdır.
:::

::: solution exr:gcp-section
$T = \{ x \in S^{n-1} : \sum_i \lvert x_i \rvert \le 1/\rho \}$ olsun. Bu küme kapalıdır. Boş değilse $\rho T$, $K$'nin bir alt kümesidir, dolayısıyla şu elde edilir:
$$ w(T) \le \frac1\rho \, w(K) \le \frac{\sqrt{2 \log(2n)}}\rho = \frac{a_m}2 . $$
@thm:gcp-escape gereğince $E$, en az $1 - e^{-(a_m/2)^2/2} = 1 - e^{-a_m^2/8}$ olasılıkla $T$ ile kesişmez. $T$ boşsa bu aşikârdır. $E$'nin $T$ ile kesişmediğini varsayalım ve $x \in K \cap E$, $x \ne 0$ olsun. O zaman $x/\lvert x \rvert \in E$ noktası $T$'de değildir, dolayısıyla $\sum_i \lvert x_i \rvert > \lvert x \rvert/\rho$ olur. Sol taraf en çok $1$'dir ve $\lvert x \rvert < \rho$ elde edilir.
:::

::: solution exr:gcp-dvoretzky
1. $L$, kapalı yarı uzayların bir kesişimidir ve $0 \in L$ olur. $y \in L$ için $\lvert y \rvert^2 = \langle y, y \rangle \le \lVert y \rVert \le b \lvert y \rvert$, dolayısıyla $\lvert y \rvert \le b$ olur. Dolayısıyla $L$ kapalı ve sınırlıdır, yani kompakttır.
2. @lem:gcp-product sonucunu $n \times k$ boyutlu $G$ matrisi için, $\lvert x \rvert = 1$, $x \in \mathbb{R}^k$ ve $y \in L$ ile kullanalım. Burada $g \in \mathbb{R}^k$ ve $h \in \mathbb{R}^n$, dolayısıyla $A_{xy} = \langle Gx, y \rangle + \lvert y \rvert \gamma$ ve $B_{xy} = \lvert y \rvert \langle g, x \rangle + \langle h, y \rangle$ olur. @thm:gcp-chevet ispatındaki gibi şu elde edilir:
$$ \mathbb{E} \max_x \lVert Gx \rVert \le \mathbb{E} \max_{x, y} B_{xy} \le \mathbb{E} ( b \lvert g \rvert + \lVert h \rVert ) \le b \sqrt k + M . $$
Minimum için, sonlu kümelere uygulanan @thm:gcp-gordon ve @thm:gcp-gaussian-matrix ispatındaki gibi bir limit $\mathbb{E} \min_x \max_y B_{xy} \le \mathbb{E} \min_x \max_y A_{xy}$ verir. Sağ taraf en çok $\mathbb{E} \min_x \lVert Gx \rVert + b \, \mathbb{E} \max(\gamma, 0) = \mathbb{E} \min_x \lVert Gx \rVert + b/\sqrt{2\pi}$ olur. Solda $\langle h, y \rangle = \lVert h \rVert$ olan $y$'yi alalım. O zaman $B_{xy} \ge \lVert h \rVert - b \lvert g \rvert$ eşitsizliği bütün $x$ için geçerlidir, dolayısıyla sol taraf en az $M - b \sqrt k$ olur. $1/\sqrt{2\pi} < 1 \le \sqrt k$ olduğundan iddia elde edilir.
3. $G \mapsto \min_x \lVert Gx \rVert$ ve $G \mapsto \max_x \lVert Gx \rVert$ fonksiyonları $b$-Lipschitz'dir, çünkü $\big\lvert \lVert Gx \rVert - \lVert G'x \rVert \big\rvert \le b \lvert (G - G')x \rvert \le b \lVert G - G' \rVert_F$. $b \sqrt k$ sapmasıyla kullanılan @thm:lsi-herbst gereğince, $2 e^{-k/2}$ kadar bir olasılık dışında şu geçerlidir:
$$ (1 - \varepsilon) M \le M - 3b \sqrt k \le \lVert Gx \rVert \le M + 2b \sqrt k \le (1 + \varepsilon) M \qquad (\lvert x \rvert = 1) . $$
Ayrıca $M \le b \, \mathbb{E} \lvert g \rvert \le b \sqrt n$, dolayısıyla $\sqrt k \le \frac\varepsilon3 \sqrt n$ ve $k \le n$ olur. $\tau = \sqrt k$ ile kullanılan @thm:gcp-gaussian-matrix gereğince, $(1 - \varepsilon) \sqrt n \le \lvert Gx \rvert \le (1 + \varepsilon) \sqrt n$ eşitsizlikleri bütün $x$ birim vektörleri için, $2 e^{-k/2}$ kadar bir olasılık dışında geçerlidir. $4 e^{-3/2} < 1$ olduğundan her iki özelliği de taşıyan bir $G$ matrisi vardır. Görüntü kümesi $E$'nin boyutu $k$'dir. $z = Gx \in E$ için birinci satırı ikinciye bölün.
4. $\sum_i \lvert x_i \rvert \le \sqrt n \lvert x \rvert$, dolayısıyla $b = \sqrt n$ ve $M = n \sqrt{2/\pi}$ olur. Buna göre $k \le \frac{2}{9\pi} \varepsilon^2 n$ seçilebilir. Yuvarlak kesitlerin boyutu $n$ ile orantılıdır.
:::

::: solution exr:gcp-compute
1. $\sum_i X_i$ toplamının varyansı $n + n(n-1) \rho \ge 0$ olur, dolayısıyla $\rho \ge -\frac1{n-1} = -\frac19$ ve $\rho \le 1$. Böyle bir $\rho$ için $\bar g = \frac1n \sum_i g_i$ ve şu tanımları alalım:
$$ X_i = \sqrt{1 - \rho} \, (g_i - \bar g) + \sqrt{\tfrac{1 + (n-1)\rho}n} \; g_0 . $$
Varyanslar $(1 - \rho)(1 - \frac1n) + \frac{1 + (n-1)\rho}n = 1$, kovaryanslar $-\frac{1-\rho}n + \frac{1 + (n-1)\rho}n = \rho$ olur. $\bar g$ ve $g_0$'ın ortalaması $0$ olduğundan ve bunlar bütün $i$ için aynı olduğundan, maksimumun ortalaması $\sqrt{1 - \rho} \; \mathbb{E} \max_i g_i$ olur.
2. Formül $1.622$, $1.539$, $1.333$, $1.088$, $0.769$ ve $0$ verir. Maksimumun varyansı en çok $1$'dir (@thm:lsi-poincare), dolayısıyla $100\,000$ örneğin ortalamasının standart sapması en çok $0.0032$ olur. Bir çalıştırma $1.624$, $1.544$, $1.326$, $1.091$, $0.770$ ve $0.002$ kestirimlerini verdi.
:::

::: solution exr:gcp-lean-smooth
$M$ sayısı $x_i$'lerden biridir, dolayısıyla toplam en az $e^{\beta M}$ olur ve her terim en çok $e^{\beta M}$ olur. Logaritma bu eşitsizlikleri korur.

```lean
example {n : ℕ} (x : Fin n → ℝ) (β M : ℝ) (hβ : 0 < β)
    (hM : IsGreatest (Set.range x) M) :
    M ≤ 1 / β * Real.log (∑ i, Real.exp (β * x i)) ∧
      1 / β * Real.log (∑ i, Real.exp (β * x i)) ≤ M + Real.log n / β := by
  obtain ⟨⟨k, hk⟩, h⟩ := hM
  have hx : ∀ i, x i ≤ M := fun i => h ⟨i, rfl⟩
  have hn : (0 : ℝ) < n := by exact_mod_cast k.pos
  have h1 : Real.exp (β * M) ≤ ∑ i, Real.exp (β * x i) := by
    rw [← hk]
    exact Finset.single_le_sum (f := fun i => Real.exp (β * x i))
      (fun i _ => (Real.exp_pos _).le) (Finset.mem_univ k)
  have h2 : ∑ i, Real.exp (β * x i) ≤ n * Real.exp (β * M) := by
    calc ∑ i, Real.exp (β * x i) ≤ ∑ _i : Fin n, Real.exp (β * M) :=
          Finset.sum_le_sum fun i _ =>
            Real.exp_le_exp.2 (mul_le_mul_of_nonneg_left (hx i) hβ.le)
      _ = n * Real.exp (β * M) := by simp
  have h3 : β * M ≤ Real.log (∑ i, Real.exp (β * x i)) := by
    rw [← Real.log_exp (β * M)]
    exact Real.log_le_log (Real.exp_pos _) h1
  have h4 : Real.log (∑ i, Real.exp (β * x i)) ≤ Real.log n + β * M := by
    rw [← Real.log_exp (β * M), ← Real.log_mul hn.ne' (Real.exp_pos _).ne']
    exact Real.log_le_log ((Real.exp_pos _).trans_le h1) h2
  constructor
  · rw [one_div, ← div_eq_inv_mul, le_div_iff₀ hβ]; linarith
  · rw [one_div, ← div_eq_inv_mul, div_le_iff₀ hβ, add_mul,
      div_mul_cancel₀ _ hβ.ne']; linarith
```
:::
