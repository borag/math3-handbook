---
title: "Çözümler"
source: content/P4-stochastic-processes/03-harmonic-drift/solutions.md
source_hash: "4b5b6402"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:drift-opening
1. $0$'dan başlayınca ortalama $\rho = 0.8$'dir. $7$'den başlayınca $7 - 1 + 0.8 = 6.8$'dir.
2. Birim zamanda gelen ortalama iş $2\rho$ hizmet birimidir, dolayısıyla yük $2\rho$'dur. Sıra yalnızca $\rho < \frac12$ için kararlıdır.
3. Eşitsizlik $X_n$'yi alttan sınırlar. $\rho < 1$ için sınır $-\infty$'a ıraksar ve $X_n \ge 0$ hakkında hiçbir şey söylemez.
:::

::: answer chk:drift-harmonic
1. $y_1 y_2$'nin, $x$'in dört komşusu üzerindeki ortalaması $\frac14 \big( (x_1 + 1) x_2 + (x_1 - 1) x_2 + x_1 (x_2 + 1) + x_1 (x_2 - 1) \big) = x_1 x_2$'dir. Demek ki $x_1 x_2$ harmoniktir. $y_1^2$'nin ortalaması $x_1^2 + \frac12$'dir, dolayısıyla $x_1^2$ harmonik değildir.
2. Burada $r = \frac13$'tür, dolayısıyla $h(2) = \frac19$'dur. Dönüş olasılığı $0.25 + 0.75 \cdot \frac13 = \frac12$'dir.
3. $c = \mathbf{1}_{\{y\}}$ ve $\varphi = 0$. O zaman maliyet, $X_k = y$ olan $k < \tau_A$ anlarını sayar.
:::

::: answer chk:drift-superharmonic
1. $P \min(f, g) \le Pf \le f$ ve $P \min(f, g) \le Pg \le g$'dir. Demek ki $P \min(f, g) \le \min(f, g)$'dir.
2. $(\frac23)^x$ fonksiyonu $x \ge 1$'de harmoniktir. $0$'da bir adım sonraki ortalaması $0.4 + 0.6 \cdot \frac23 = 0.8 \le 1$'dir.
3. $f(X_n)$'nin yakınsaması, alttan sınırlı bir üst martingal gerektirir. $f(x) = x$ fonksiyonu, $\mathbb{Z}$ üzerindeki, kalıcı olan basit rastgele yürüyüş için harmoniktir ve sabit değildir. Burada $f(X_n) = X_n$ yakınsamaz.
:::

::: answer chk:drift-transience
1. $F = \{0\}$ ve $f(x) = (\frac23)^x$. $x \ge 1$'de harmoniktir ve $f(1) = \frac23 < 1 = f(0)$'dır.
2. İspat, $0 < \alpha < d - 2$ olan bir $\alpha$'ya ihtiyaç duyar. $d = 2$ için böyle bir sayı yoktur. @eq:drift-power-laplacian içindeki toplam $\alpha^2 |z|^{-\alpha - 2} > 0$'dır, dolayısıyla $|x|^{-\alpha}$ uzaklarda üst harmonik değildir.
3. $f = 1$ sabit fonksiyonu her zincir için, kalıcı bir zincir için de, sınırlı ve üst harmoniktir.
:::

::: answer chk:drift-recurrence
1. Sürüklenme $p_x (2x + 1) + (1 - p_x)(1 - 2x) = 1 + 2x (2 p_x - 1) = 1 + 4c$'dir.
2. $x \ge 1$'de $\mathbb{E}[(A_1 - 1)^2] = 1$, $0$'da $\mathbb{E}[A_1^2] = 2$'dir. İkisi de pozitiftir, dolayısıyla $x^2$ yardım etmez.
3. İspat yolu $\{V \le M\}$ içinde tutar ve bu kümedeki bir yolun bir durumu sonsuz kez ziyaret etmesine ihtiyaç duyar. $V = 1$ için $\{V \le 1\}$ kümesi $S$'dir ve geçici bir yol her sonlu kümeden ayrılır.
:::

::: answer chk:drift-foster
1. $x \ge 1$'de sürüklenme $p - (1 - p) = -(1 - 2p)$'dir. $F = \{0\}$ ve $\varepsilon = 1 - 2p$ ile $\mathbb{E}_x[\tau_0] \le x/(1 - 2p)$ elde ederiz.
2. $x \ge x_0$'da sürüklenme $1 + 4c$'dir. $c < -\frac14$ için negatif bir sabittir.
3. Ortalama $50/(1 - 0.95) = 1000$ adım.
:::

::: answer chk:drift-comparison
1. @eq:drift-queue-x gereğince $PV = V - (1 - \rho) \mathbf{1}_{\{x \ge 1\}} + \rho \mathbf{1}_{\{0\}}$'dır. Demek ki $(1 - \rho)(1 - \pi(0)) \le \rho \, \pi(0)$'dır, bu da $\pi(0) \ge 1 - \rho$ demektir. @eq:drift-queue-empty gereğince bu bir eşitliktir.
2. $0.5 \cdot 1.5 / (2 \cdot 0.5) = 0.75$.
3. $V(x) = 0.8^{-x}$, $F = \{0\}$ ve $\lambda = 0.8 \, e^{0.2} \approx 0.97712$ alın. O zaman $\mathbb{P}_{10}(\tau_0 \ge 301) \le 0.8^{-10} \lambda^{301} \approx 0.0088$'dir.
:::

## Alıştırmalar

::: solution exr:drift-two-servers
1. Sonraki durumun ortalaması $\max(x - 2, 0) + 1.5$'tir. Sürüklenme $0$'da $1.5$, $1$'de $0.5$ ve $x \ge 2$'de $-0.5$'tir.
2. Zincir indirgenemezdir: varış olmayınca $2$ azalır ya da $1$'den veya $2$'den $0$'a iner ve $0$'dan her duruma bir adımda ulaşır. $V(x) = x$ fonksiyonunun sürüklenmesi $F = \{0, 1\}$ dışında $\rho - 2 < 0$'dır ve $PV$, $F$ üzerinde sonludur. @thm:drift-foster uygulanır.
3. @thm:drift-foster $\mathbb{E}_{10}[\tau_F] \le 10/0.5 = 20$ verir. $\tau_F$'den önce sırada en az $2$ müşteri vardır, dolayısıyla $X_{\tau_F} = 10 + \sum_{i \le \tau_F} (A_i - 2)$'dir. Wald özdeşliği $\mathbb{E}_{10}[X_{\tau_F}] = 10 - \frac12 \mathbb{E}_{10}[\tau_F]$ verir. Demek ki $\mathbb{E}_{10}[\tau_F] = 2 (10 - \mathbb{E}_{10}[X_{\tau_F}])$'dir. $X_{\tau_F} \in \{0, 1\}$ olduğundan bu, $18$ ile $20$ arasındadır.
:::

::: solution exr:drift-walk-numbers
Burada $r = \frac37$'dir. @ex:drift-walk-minimal gereğince yürüyüş $4$'ten başlayıp $0$'a $(\frac37)^4 = \frac{81}{2401} \approx 0.0337$ olasılıkla ulaşır. $0$'a $0.3 + 0.7 \cdot \frac37 = 0.6$ olasılıkla geri döner. Güçlü Markov özelliği gereğince dönüşlerin sayısı $0.6^k \cdot 0.4$ olasılıkla $k$'dir. Ortalaması $0.6/0.4 = 1.5$'tir.
:::

::: solution exr:drift-maximum
1. $f$ harmonik ve maksimumu $M = f(x)$ olsun. O zaman $M = \sum_y P(x, y) f(y)$, en çok $M$ olan sayıların bir ortalamasıdır. Demek ki $P(x, y) > 0$ olan her $y$ için $f(y) = M$'dir. Bunu yollar boyunca yineleriz. $P$ indirgenemez olduğundan $S$ üzerinde $f = M$'dir.
2. $f$ üst harmonik ve minimumu $m = f(x)$ olsun. O zaman $m \le Pf(x) \le f(x) = m$'dir, dolayısıyla $P(x, y) > 0$ olan her $y$ için $f(y) = m$'dir ve yine $S$ üzerinde $f = m$'dir.
3. Sonsuz bir küme üzerinde $f$'nin en büyük ya da en küçük değeri olmayabilir. Örneğin $f(x) = x$, $\mathbb{Z}$ üzerindeki basit rastgele yürüyüş için harmoniktir.
:::

::: solution exr:drift-walk-mean
$x \ge 1$'de $x^2$'nin sürüklenmesi $p(2x + 1) + (1 - p)(1 - 2x) = 1 - 2(1 - 2p) x$'tir. $0$'da $p$'dir. Demek ki @eq:drift-comparison, $g(x) = 2(1 - 2p) x$, $s(0) = p$ ve $x \ge 1$ için $s(x) = 1$ ile sağlanır. Durağan dağılım, $r = p/(1 - p)$ ile $\pi(k) = (1 - r) r^k$'dir, dolayısıyla $1 - \pi(0) = r$'dir ve
$$ \pi(s) = p (1 - r) + r = p + (1 - p) r = 2p . $$
Buradan $\sum_x x \pi(x) \le p/(1 - 2p)$ çıkar. Kesin ortalama $r/(1 - r) = p/(1 - 2p)$'dir, dolayısıyla sınır bir eşitliktir. $p = 0.4$ için ikisi de $2$'dir.
:::

::: solution exr:drift-uniqueness
Bütün $x$'ler için $\mathbb{P}_x(\tau_A < \infty) = 1$ olsun. @prop:mkv-harmonic-hitting gereğince her çözüm $f(x) = \mathbb{E}_x[\varphi(X_{\tau_A})]$'dır, dolayısıyla en çok bir çözüm vardır. Bu fonksiyon bir çözümdür. $\varphi \ge 0$ için bu, $c = 0$ ile @thm:drift-minimal-solution teoremidir; genel durumda $\varphi$'ye bir sabit ekleriz.

Tersine, $\varphi = 1$ alın. $1$ ve $h(x) = \mathbb{P}_x(\tau_A < \infty)$ fonksiyonlarının ikisi de sınırlıdır, $A$ dışında harmoniktir ve $A$ üzerinde $1$'e eşittir. Çözüm biricik ise $h = 1$'dir.
:::

::: solution exr:drift-outward-bounded
1. Bir $f$ harmonik fonksiyonu, $0 < p_x < 1$ ile $f(x) = p_x f(x + 1) + (1 - p_x) f(x - 1)$ eşitliğini sağlar. Demek ki $f(0)$ ve $f(1)$, $f(2), f(3), \ldots$ ile $f(-1), f(-2), \ldots$ değerlerini sırayla belirler. $h(0) = \frac12$ ile $h(1) = \frac23$ farklı olduğundan $\alpha + \beta h(0) = f(0)$ ve $\alpha + \beta h(1) = f(1)$ olan $\alpha$ ve $\beta$ vardır. $\alpha + \beta h$ fonksiyonu harmoniktir ve bu iki noktadaki değerleri $f$'ninkilerle aynıdır, dolayısıyla $f$'dir.
2. $h(-3) = \frac12 (\frac23)^3 = \frac{4}{27} \approx 0.148$'dir.
3. Liouville özelliği sınırlı fonksiyonlar hakkındadır ve $(\frac23)^x$, $x \to -\infty$ iken sınırlı değildir. Fonksiyon, @thm:drift-recurrence-superharmonic gereğince, yürüyüşün geçici olduğunu bir kez daha gösterir.
:::

::: solution exr:drift-least
1. $V(x) = \mathbb{E}_x[\tau_F]$, $c = 1$ ve $\varphi = 0$ ile @eq:drift-system gereğince $F$ dışında $V = 1 + PV$ eşitliğini sağlar. $w \ge 0$ ise ve $F$ dışında $Pw \le w - 1$ ise $F$ üzerinde $w \ge 0$ ve $F$ dışında $w \ge 1 + Pw$'dir, dolayısıyla @thm:drift-minimal-solution gereğince $w \ge V$'dir.
2. $5x$ fonksiyonunun sürüklenmesi her $x \ge 1$'de $5 (0.4 - 0.6) = -1$'dir. İki çözümün farkı her $x \ge 1$'de harmoniktir. Demek ki @ex:drift-walk-minimal gereğince çözümler $V(x) = 5x + \alpha + \beta (\frac32)^x$'tir. $x \to \infty$ iken $\beta \ge 0$'a, $0$'da $\alpha + \beta \ge 0$'a ihtiyacımız vardır. Bu iki koşul altında $V(x) = 5x + (\alpha + \beta) + \beta \big( (\frac32)^x - 1 \big) \ge 5x$'tir. Demek ki en küçük çözüm, $\alpha = \beta = 0$ ile, $5x = \mathbb{E}_x[\tau_0]$'dır.
:::

::: solution exr:drift-general-arrivals
1. @cor:drift-queue sonucunun $\rho < 1$ için ispatı yalnızca $A_1$'in ortalamasını kullanır, dolayısıyla zincir pozitif kalıcıdır ve $\pi(0) = 1 - \rho$'dur. $V(x) = x^2$ için $x \ge 1$'deki sürüklenme $-2(1 - \rho) x + \mathbb{E}[(A_1 - 1)^2] = -2(1 - \rho) x + \sigma^2 + (1 - \rho)^2$, $0$'daki sürüklenme $\sigma^2 + \rho^2$'dir. $g(x) = 2(1 - \rho) x$ ile @thm:drift-comparison şunu verir:
$$ 2 (1 - \rho) \sum_x x \pi(x) \le (1 - \rho)(\sigma^2 + \rho^2) + \rho \big( \sigma^2 + (1 - \rho)^2 \big) = \sigma^2 + \rho (1 - \rho) . $$
2. $x \ge 1$ için $x^3$'ün sürüklenmesi $-3 (1 - \rho) x^2 + 3 x \, \mathbb{E}[(A_1 - 1)^2] + \mathbb{E}[(A_1 - 1)^3]$'tür. Yeterince büyük bütün $x$ için bu en çok $-(1 - \rho) x^2$'dir. Demek ki @eq:drift-comparison, $g(x) = (1 - \rho) x^2$ ile ve sınırlı olan ve büyük $x$ için $0$ olan bir $s$ fonksiyonuyla sağlanır. Buradan $\pi(x^2) < \infty$ çıkar. Demek ki $V(x) = x^2$, $\pi$'ye göre integrallenebilirdir ve 1. maddedeki $PV = V - g + s$ özdeşliğini $\pi$'ye göre toplayabilir ve $\pi(PV) = \pi(V)$'yi sadeleştirebiliriz. Bu, $\pi(g) = \pi(s)$ verir.
3. Burada $\rho = 0.8$ ve $\sigma^2 = 1.6 - 0.64 = 0.96$'dır. Ortalama sıra $0.4 + 0.96/0.4 = 2.8$'dir. Poisson varışları için $\sigma^2 = 0.8$'dir ve ortalama $2.4$'tür. Çiftler hâlinde varışlar daha çok değişkenlik gösterir ve sıra aynı yükte daha uzundur.
:::

::: solution exr:drift-tail
$x \ge 1$ için, $\lambda = \rho \, e^{1 - \rho}$ ile $PV(x) = \lambda V(x)$'tir. $0$'da $PV(0) = \mathbb{E}[\rho^{-A_1}] = e^{1 - \rho}$'dur. Demek ki $b = (1 - \rho) e^{1 - \rho}$ ile $PV = \lambda V + b \mathbf{1}_{\{0\}}$'dır. $g = (1 - \lambda) V$ ile @thm:drift-comparison, $(1 - \lambda) \pi(V) \le b \, \pi(0) = b (1 - \rho)$ verir; bu, iddianın kendisidir. $x \ge k$ için $V(x) \ge \rho^{-k}$ olduğundan $\pi(\{k, k + 1, \ldots\}) \le \rho^k \pi(V)$'dir. $\rho = 0.8$ için $\pi(V)$'nin sınırı yaklaşık $2.1355$'tir ve $2.1355 \cdot 0.8^{20} \approx 0.0246$'dır.
:::

::: solution exr:drift-plane
$|z| > 1$ için $g(z) = (\log |z|)^{1/2}$ olsun ve $L = \log |z|$ yazın. Düzlem üzerindeki bir $\phi(\log |z|)$ fonksiyonunun Laplasyeni $\phi''(\log |z|)/|z|^2$'dir. $\phi(u) = u^{1/2}$ ile bu, $-\frac14 L^{-3/2} |z|^{-2}$'dir. $g$'nin bir üçüncü kısmi türevi, $k = 1, 2, 3$ ile $\phi^{(k)}(L) q(z)$ terimlerinin bir toplamıdır; burada $q$, $-3$ dereceden homojendir. $\phi^{(k)}$ türevleri $[\log 2, \infty)$ üzerinde sınırlıdır. Demek ki üçüncü türevler $|z| \ge 2$ için en çok $C |z|^{-3}$'tür. @prop:drift-zd önermesinin ispatındaki gibi, $|x| \ge 4$ için
$$ PV(x) - V(x) = \frac14 \Big( -\frac{1}{4 |x|^2 (\log |x|)^{3/2}} + O(|x|^{-3}) \Big) . $$
$(\log |x|)^{3/2}/|x| \to 0$ olduğundan bu, yeterince büyük bütün $|x|$ için negatiftir. $V$ fonksiyonu negatif değildir ve $\mathbb{Z}^2$ üzerinde sonsuza ıraksar. Demek ki @prop:drift-recurrence-criterion gereğince yürüyüş kalıcıdır.

$\log |z|$ fonksiyonu harmoniktir, dolayısıyla ana terimi $0$'dır ve sürüklenmenin işareti hataya bağlıdır. Bu, @pit:drift-critical-power içindeki güçlüktür.
:::

::: solution exr:drift-green
1. $\tau_y$'deki güçlü Markov özelliği gereğince $G(x, y) = \mathbb{P}_x(\tau_y < \infty) \, G(y, y) \le G(y, y)$'dir; $y$ geçici olduğundan bu sonludur (@thm:recurrence-criterion). Ayrıca $\sum_z P(x, z) G(z, y) = \sum_{n \ge 0} P^{n+1}(x, y) = G(x, y) - \mathbf{1}_{\{x = y\}}$'dir. Demek ki $G(\cdot, y)$, $y$ dışında harmoniktir ve $y$'deki sürüklenmesi $-1$'dir. Sabit bir fonksiyonun sürüklenmesi $0$'dır, dolayısıyla $G(\cdot, y)$ sabit değildir.
2. $P$ kalıcı ise ve $f$, $|f| \le M$ olan bir üst harmonik fonksiyon ise $f + M \ge 0$, @thm:drift-recurrence-superharmonic gereğince sabittir. $P$ geçici ise 1. madde, sabit olmayan sınırlı bir üst harmonik fonksiyon verir. Harmonik fonksiyonlar için karşıtı geçersizdir: @ex:drift-outward örneğindeki birinci yürüyüş geçicidir ve sınırlı harmonik fonksiyonları sabittir.
3. $x \le 0$ için yürüyüş $0$'a hemen hemen kesin olarak ulaşır. $x > 0$ için $0$'a $(\frac23)^x$ olasılıkla ulaşır. $0$'dan $0.6 \cdot \frac23 + 0.4 = 0.8$ olasılıkla geri döner, dolayısıyla $G(0, 0) = 1/0.2 = 5$'tir. Buradan $x \le 0$ için $G(x, 0) = 5$ ve $x > 0$ için $G(x, 0) = 5 (\frac23)^x$ çıkar. $0$'da sürüklenme $0.6 \cdot \frac{10}{3} + 0.4 \cdot 5 - 5 = -1$'dir.
:::

::: solution exr:drift-finite-range
$|\xi_1| \le K$ olsun, $0 < \alpha < d - 2$ ve $g(z) = |z|^{-\alpha}$ olsun. $\mathbb{Z}^d \setminus \{0\}$ üzerinde $f = g$ ve $f(0) = 1$ olsun. $|x| \ge 2K$ için $x$'ten $x + \xi_1$'e doğru parçası $\{|z| \ge |x|/2\}$ içindedir ve orada $g$'nin üçüncü türevleri en çok $C' |x|^{-\alpha - 3}$'tür. $x$'teki Taylor formülü şunu verir:
$$ \mathbb{E}[g(x + \xi_1)] - g(x) = \sum_i \partial_i g(x) \, \mathbb{E}[\xi_{1,i}] + \frac12 \sum_{i,j} \partial_i \partial_j g(x) \, \mathbb{E}[\xi_{1,i} \xi_{1,j}] + O(|x|^{-\alpha - 3}) . $$
Birinci toplam $0$'dır, ikincisi Laplasyenin $\sigma^2$ katıdır. @eq:drift-power-laplacian gereğince sağ taraf $\frac{\sigma^2}{2} \alpha (\alpha + 2 - d) |x|^{-\alpha - 2} + O(|x|^{-\alpha - 3})$'tür; bu, $|x| \ge R$ için negatiftir. $f(x) \to 0$ olduğundan $F = \{|x| < R\}$ ile @prop:drift-transience-criterion yürüyüşün geçici olduğunu gösterir.
:::

::: solution exr:drift-reducible
1. @thm:drift-foster teoreminin ispatındaki Adım 1 ve Adım 2 indirgenemezliği kullanmaz. Demek ki zincir her başlangıçtan $F$'ye ulaşır ve ona sonsuza dek geri döner; sonlu $F$ kümesi üzerindeki $Y$ zinciri tanımlıdır. Sonlu bir zincirin bir $D \subseteq F$ kapalı sınıfı vardır. $a \in D$ olsun. $D$ üzerindeki $Y$ zinciri sonlu ve indirgenemezdir, dolayısıyla $\mathbb{E}_a[\kappa] < \infty$'dur ve @eq:drift-foster-return, $\mathbb{E}_a[\tau_a^+] < \infty$ verir. Demek ki $a$, $X$ için pozitif kalıcıdır. Sınıfı @prop:cmc-recurrent-closed gereğince kapalıdır ve bütün durumları, bu sınıf üzerindeki zincire uygulanan @thm:cmc-positive-recurrence gereğince pozitif kalıcıdır.
2. $C$ kapalı bir sınıf olsun. $C$'nin bir durumundan başlayan zincir $C$'de kalır ve $F$'ye ulaşır, dolayısıyla $C$ ile $F$ kesişir. Farklı sınıflar ayrıktır, dolayısıyla en çok $|F|$ kapalı sınıf vardır. $C$ üzerinde zincir indirgenemezdir ve $F$ yerine $F \cap C$ ile @eq:drift-foster koşulunu sağlar. Demek ki @thm:drift-foster gereğince $C$ pozitif kalıcıdır.
3. Zincir her başlangıçtan $F$'ye ulaşır. Sonlu $Y$ zinciri kapalı sınıflarından birine hemen hemen kesin olarak girer. 1. madde gereğince bu sınıfın durumları $X$'in kapalı sınıflarındadır.
:::

::: solution exr:drift-log-correction
$\beta \ne 0$ ile, $x \ge 2$ için $V(x) = (\log x)^\beta$ olsun ve $L = \log x$ yazın. Sürüklenme $\frac12 (V(x + 1) + V(x - 1) - 2V(x)) + (p_x - \frac12)(V(x + 1) - V(x - 1))$'dir. $V$'nin $3$. ve $4$. mertebeden türevleri $O(x^{-3} L^{\beta - 1})$ ve $O(x^{-4} L^{\beta - 1})$'dir. Demek ki sürüklenme şudur:
$$ \tfrac12 V''(x) + \Big( \frac{1}{2x} + \frac{2c}{xL} \Big) V'(x) + O(x^{-4} L^{\beta - 1}) . $$
$V' = \beta L^{\beta - 1}/x$ ve $V'' = \beta (\beta - 1) L^{\beta - 2}/x^2 - \beta L^{\beta - 1}/x^2$ ile $L^{\beta - 1}$'li terimler birbirini götürür ve sürüklenme şudur:
$$ \frac{\beta L^{\beta - 2}}{x^2} \Big( \frac{\beta - 1}{2} + 2c + O(x^{-2} L) \Big) . $$
$c < \frac14$ olsun ve $0 < \beta < 1 - 4c$ alın. Ayraç negatif bir sayıya yakınsar, dolayısıyla sürüklenme büyük $x$ için negatiftir. $V$ fonksiyonu, herhangi $V(0), V(1) \ge 0$ değerleriyle, sonsuza ıraksar ve zincir @prop:drift-recurrence-criterion gereğince kalıcıdır.

$c > \frac14$ olsun ve $1 - 4c < \beta < 0$ alın. Ayraç pozitif bir sayıya yakınsar ve $\beta < 0$'dır, dolayısıyla sürüklenme büyük $x$ için negatiftir. Şimdi $V$ sınırlıdır ve $0$'a iner. $V(0) = V(1) = 1$ ile ve büyük bir $R$ için $F = \{0, \ldots, R - 1\}$ ile @prop:drift-transience-criterion zincirin geçici olduğunu gösterir.
:::

::: solution exr:drift-foster-queue
1. $a_0 > 0$ olduğundan zincir her $x \ge 1$'den pozitif olasılıkla $1$ aşağı iner, dolayısıyla her yerden $0$'a ulaşır. $a_0 + a_1 < 1$ olduğundan $a_k > 0$ olan bir $k \ge 2$ vardır ve zincir pozitif olasılıkla $x \ge 1$'den $k - 1 \ge 1$ yukarı, $0$'dan ise $k$'ye gider. Demek ki $0$'dan istenildiği kadar büyük durumlara ve aşağı adımlarla her duruma ulaşır. Zincir indirgenemezdir. @cor:drift-queue sonucunun ispatı yalnızca $A_1$'in ortalamasını kullanır, dolayısıyla burada da geçerlidir.
2. $a(s) - s$ fonksiyonu $[0, 1]$ üzerinde konvekstir, $1$'deki değeri $0$ ve oradaki sol türevi $\rho - 1 < 0$'dır. Konveks bir fonksiyon teğetinin üstünde kalır, dolayısıyla $s < 1$ için $a(s) - s \ge (1 - \rho)(1 - s) > 0$'dır. $\Pi(s) = \sum_x \pi(x) s^x$ olsun ve $X_0$'ın dağılımı $\pi$ olsun. O zaman $X_1 = \max(X_0 - 1, 0) + A_1$'in dağılımı da $\pi$'dir ve $A_1$, $X_0$'dan bağımsızdır. Demek ki $0 < s < 1$ için
$$ \Pi(s) = a(s) \Big( \pi(0) + \frac{\Pi(s) - \pi(0)}{s} \Big) , \qquad \Pi(s) \, (a(s) - s) = \pi(0) \, (1 - s) \, a(s) . $$
@eq:drift-queue-empty gereğince $\pi(0) = 1 - \rho$'dur. $s = 0$'da formül $\pi(0) = 1 - \rho$ biçimini alır. Kontrol olarak, $s \to 1$ iken $(1 - s)/(a(s) - s) \to 1/(1 - \rho)$'dur, dolayısıyla $\Pi(1) = 1$'dir.
3. $\pi(1)$, @eq:drift-generating fonksiyonunun $0$'daki türevidir. $0$'daki logaritmik türevi $-1 + \frac{a_1}{a_0} - \frac{a_1 - 1}{a_0} = \frac{1}{a_0} - 1$'dir. Demek ki $\pi(1) = (1 - \rho) \big( \frac{1}{a_0} - 1 \big)$'dir; bu, Poisson dağılımı için $(1 - \rho)(e^\rho - 1)$'dir. $\rho = 0.8$ için yaklaşık $0.2451$'dir.
:::

::: solution exr:drift-general-state
1. $\mathbb{E}[1 + (ax + \xi_1)^2] = 2 + a^2 x^2 = a^2 (1 + x^2) + 2 - a^2$.
2. $b = 2 - a^2$ olsun. $C$ üzerinde 1. madde en çok $\lambda V(x) + b$ verir. $C$ dışında $b < (\lambda - a^2) V(x)$'tir, dolayısıyla $a^2 V(x) + b < \lambda V(x)$'tir. @eq:drift-exponential-moment eşitsizliğinin ispatı $S$'nin sayılabilir olmasını değil, yalnızca Markov özelliğini ve $V \ge 1$ koşulunu kullanır, dolayısıyla ikinci iddiayı verir.
3. $C$ kümesi bir $[-R, R]$ aralığıdır. $|x| \le R$ için $X_1$'in $y$'deki yoğunluğu $\varphi(y - ax) \ge \varphi(|y| + |a| R)$'dir; burada $\varphi$, mutlak değere göre azalan standart normal yoğunluktur. $\delta = \int \varphi(|y| + |a| R) \, dy > 0$ olsun ve $\nu$'nün yoğunluğu $\varphi(|y| + |a| R)/\delta$ olsun.
4. $X_0$'ın dağılımı $\pi$ ise $a X_0 + \xi_1$ normaldir, ortalaması $0$ ve varyansı $a^2/(1 - a^2) + 1 = 1/(1 - a^2)$'dir. $x$'ten başlayınca $X_n$'nin dağılımı normaldir, ortalaması $a^n x$ ve varyansı $1 + a^2 + \cdots + a^{2(n - 1)} = (1 - a^{2n})/(1 - a^2)$'dir. Bunlar $0$'a ve $1/(1 - a^2)$'ye yakınsar, dolayısıyla dağılımlar $\pi$'ye zayıf yakınsar. Burada $\int V \, d\pi = 1 + 1/(1 - a^2) = (2 - a^2)/(1 - a^2)$'dir. Bu, her $\lambda > a^2$ için $(2 - a^2)/(1 - \lambda)$'dan küçüktür ve $\lambda \to a^2$ iken sınır ona yakınsar.
:::

::: solution exr:drift-compute
1. Kesin ortalama $50/0.05 = 1000$'dir. $10^4$ çalıştırma ve testin $3$ tohumuyla ortalama $1009.0$, standart hata $6.4$'tür.
2. $M_n = \sum_{i \le n} (A_i - \rho)$ olsun; bu, $\mathbb{E}[M_{n \wedge \tau_0}^2] = \rho \, \mathbb{E}_x[n \wedge \tau_0] \le \rho \, \mathbb{E}_x[\tau_0] < \infty$ olan bir martingaldir. Demek ki $M_{n \wedge \tau_0}$, $L^2$ içinde sınırlıdır ve $L^2$ içinde $M_{\tau_0}$'a yakınsar (@exr:mconv-l2-cauchy); $\mathbb{E}_x[M_{\tau_0}^2] = \rho x/(1 - \rho)$'dur. $0 = x + \sum_{i \le \tau_0} (A_i - 1)$ olduğundan $M_{\tau_0} = (1 - \rho) \tau_0 - x = (1 - \rho) (\tau_0 - \mathbb{E}_x[\tau_0])$'dır. Demek ki $\tau_0$'ın varyansının $(1 - \rho)^2$ katı $\rho x/(1 - \rho)$'dur. $\rho = 0.95$ ve $x = 50$ için varyans $380\,000$, standart sapma yaklaşık $616$'dır. $10^4$ çalıştırmanın ortalamasının standart hatası yaklaşık $6.2$'dir. $9.0$ farkı yaklaşık $1.5$ standart hatadır, bu da olağandır.
3. $616^2 \approx 3.8 \cdot 10^5$ çalıştırmaya ihtiyacımız vardır.
:::

::: solution exr:drift-lean-supermartingale
$-f$ süreci bir alt martingaldir. Negatif olmayan $f_n$ için $L^1$ normu integraldir ve bu, bütün uzay üzerindeki üst martingal özelliği gereğince en çok $\int f_0$'dır. Demek ki `Submartingale.exists_ae_tendsto_of_bdd`, $-f$'ye uygulanır ve limitin işaretini değiştiririz.

```lean
import Mathlib.Probability.Martingale.Convergence
open MeasureTheory Filter Topology

example {Ω : Type*} {m0 : MeasurableSpace Ω} {μ : Measure Ω} [IsFiniteMeasure μ]
    {ℱ : Filtration ℕ m0} {f : ℕ → Ω → ℝ} (hf : Supermartingale f ℱ μ)
    (h0 : ∀ n ω, 0 ≤ f n ω) :
    ∀ᵐ ω ∂μ, ∃ c, Tendsto (fun n => f n ω) atTop (𝓝 c) := by
  have hb : ∀ n, eLpNorm ((-f) n) 1 μ ≤ ENNReal.ofReal (∫ ω, f 0 ω ∂μ) := by
    intro n
    have hm : ∫ ω, f n ω ∂μ ≤ ∫ ω, f 0 ω ∂μ := by
      simpa using hf.setIntegral_le (Nat.zero_le n) MeasurableSet.univ
    rw [Pi.neg_apply, eLpNorm_neg,
      eLpNorm_one_eq_lintegral_eNorm (hf.integrable n).aestronglyMeasurable,
      ← ofReal_integral_norm_eq_lintegral_eNorm (hf.integrable n)]
    simp only [Real.norm_of_nonneg (h0 n _)]
    exact ENNReal.ofReal_le_ofReal hm
  have hs := (iSup_le hb).trans_lt ENNReal.ofReal_lt_top
  filter_upwards [hf.neg.exists_ae_tendsto_of_bdd hs] with ω ⟨c, hc⟩
  exact ⟨-c, by simpa using hc.neg⟩
```
:::
