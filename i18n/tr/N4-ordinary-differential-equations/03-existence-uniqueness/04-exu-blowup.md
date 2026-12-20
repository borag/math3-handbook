---
title: Her kompakt kümeyi terk etmek
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/04-exu-blowup.md
source_hash: "75428fb3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Maksimal bir $(\omega_-, \omega_+)$ aralığı iki nedenle sona erebilir. Çözüm, $1/(1 - t)$ fonksiyonunun $t = 1$ noktasında yaptığı gibi sonsuza gidebilir. Ya da grafik, $y > 0$ yarı düzleminde $y' = -t/y$ denkleminin bir çözümünün $y = 0$ doğrusuna ulaştığında yaptığı gibi, $U$ kümesinin sınırına çarpabilir. Bu kısım üçüncü bir nedenin olmadığını ispatlar. Maksimal bir çözüm $U$ kümesinin ortasında duramaz: grafiği $U$ içindeki her kompakt kümeyi terk eder ve geri dönmez.

## Teorem

Bir $K \subseteq U$ kompakt kümesi ve $\delta > 0$ için, $K_\delta$ kümesi; bir $(t, \mathbf{x}) \in K$ için $|s - t| \le \delta$ ve $\lVert \mathbf{y} - \mathbf{x} \rVert \le \delta$ koşullarını sağlayan $(s, \mathbf{y})$ noktalarının kümesi olsun. $(t, \mathbf{x}) \mapsto \max(|t|, \lVert \mathbf{x} \rVert)$ fonksiyonu $\mathbb{R} \times \mathbb{R}^n$ üzerinde bir normdur ve $K_\delta$, bu norma göre $K$'ye uzaklığı en çok $\delta$ olan noktaların kümesidir. $U$'nun tümleyeni kapalıdır ve $K$ ile ayrıktır, bu yüzden $K$'ye uzaklığı pozitiftir (@cor:mcont-nearest-point). Dolayısıyla yeterince küçük bir $\delta > 0$ için $K_\delta \subseteq U$ olur. $K_\delta$ kümesi kapalı ve sınırlıdır, bu yüzden kompakttır.

::: theorem thm:exu-blowup (Maksimal bir çözüm her kompakt kümeyi terk eder)
$\mathbf{f}$, $U$ üzerinde sürekli ve $\mathbf{x}$'e göre yerel Lipschitz olsun ve $\mathbf{x}$, $(\omega_-, \omega_+)$ üzerinde maksimal bir çözüm olsun. O zaman her $K \subseteq U$ kompakt kümesi için, bütün $t \in (t_K, \omega_+)$ değerlerinde $(t, \mathbf{x}(t)) \notin K$ olacak şekilde bir $t_K < \omega_+$ vardır. Aynısı $\omega_-$ ucunda da geçerlidir.
:::

::: proof
$\omega_+ = \infty$ ise $t_K$ değerini $K$'nin noktalarının bütün zamanlarından büyük alalım. $\omega_+ < \infty$ olsun. $K_\delta \subseteq U$ olacak şekilde bir $\delta > 0$ seçelim, $M > 0$ sayısı $K_\delta$ üzerinde $\lVert \mathbf{f} \rVert$ için bir sınır olsun ve $h = \min(\delta, \delta/M)$ olsun.

Her $(s, \boldsymbol{\xi}) \in K$ noktası için $[s - \delta, s + \delta] \times \bar B(\boldsymbol{\xi}, \delta)$ kutusu $K_\delta$ içinde yer alır. Bu yüzden @thm:exu-picard-lindelof, $a = r = \delta$ ve $M$ sınırıyla, $(s, \boldsymbol{\xi})$ noktasından geçen bir çözümü $[s - h, s + h]$ üzerinde verir. $h$ uzunluğu $K$'nin bütün noktaları için aynıdır.

İfadenin yanlış olduğunu varsayalım. O zaman $\omega_+$'ya istenildiği kadar yakın, $(t, \mathbf{x}(t)) \in K$ olan $t$ zamanları vardır. Bunlardan $t > \omega_+ - h$ olan birini alalım. $(t, \mathbf{x}(t))$ noktasından geçen ve $[t - h, t + h]$ üzerinde tanımlı $\mathbf{y}$ çözümü, $t$ anında $\mathbf{x}$ ile aynıdır. @lem:exu-gluing gereğince ikisi $(\omega_-, \omega_+) \cup [t, t + h]$ üzerinde bir çözümde birleşir ve $t + h > \omega_+$ olur. Bu, $\mathbf{x}$'in maksimallığıyla çelişir. $\omega_-$ ucu da, $[s - h, s]$ üzerindeki çözümlerle aynı biçimde ispatlanır.
:::

İspat, ifadeden daha fazlasını gösterir: $t$ anında $K$ içinde olan bir çözüm, yalnızca $K$'ye bağlı bir $h$ ile en az $t + h$ anına kadar yaşar. @fig:exu-maximal içindeki resim terk etmenin iki yolunu gösterir. (a) panelinde tanım kümesi bir yarı düzlemdir ve grafik onun kenarına çarpar. (b) panelinde tanım kümesi bütün düzlemdir ve çözüm sonsuza gider.

::: figure fig:exu-maximal {fig=n4-exu-maximal panels=2 cols=2 width=1.0}
(a) $y > 0$ yarı düzleminde $y' = -t/y$ denkleminin, $y(0) = 2$ olan maksimal çözümü $y = \sqrt{4 - t^2}$. Maksimal aralığı $(-2, 2)$'dir. Çözüm, kesikli çizgiyle gösterilen kompakt $K$ dikdörtgenini terk eder ve sağ tarafın tanımlı olmadığı $y = 0$ kenarına çarpar. (b) $y' = 1 + y^2$ denkleminin, $y(0) = 0$ olan ve $(-\pi/2, \pi/2)$ üzerindeki maksimal çözümü $y = \tan t$. Düzlemin her kompakt kümesini, kesikli çizgiyle gösterilen $t = \pm\pi/2$ asimptotlarıyla sonsuza giderek terk eder.
:::

## Bir şerit üzerinde patlama

$U$ bir $J \times \mathbb{R}^n$ şeridi olduğunda, bir çözümün sonlu zamanda ulaşabileceği tek sınır sonsuzdadır.

::: corollary cor:exu-blowup-strip (Bir şerit üzerinde patlama)
$-\infty \le \alpha < \beta \le \infty$ için $U = (\alpha, \beta) \times \mathbb{R}^n$ olsun ve $\mathbf{x}$, $(\omega_-, \omega_+)$ üzerinde maksimal bir çözüm olsun. $\omega_+ < \beta$ ise $t \to \omega_+$ için $\lVert \mathbf{x}(t) \rVert \to \infty$ olur. $\omega_- > \alpha$ ise $t \to \omega_-$ için $\lVert \mathbf{x}(t) \rVert \to \infty$ olur.
:::

::: proof
$\omega_+ < \beta$ olsun, $t_0 \in (\omega_-, \omega_+)$ ve $R > 0$ olsun. $K = [t_0, \omega_+] \times \bar B(\mathbf{0}, R)$ kümesi kompakttır ve $\alpha < t_0$ ile $\omega_+ < \beta$ olduğundan $U$ içinde yer alır. @thm:exu-blowup gereğince $\omega_+$'ya yakın $t$ değerleri için $(t, \mathbf{x}(t)) \notin K$ olur. Bu $t$ değerlerinde zaman $[t_0, \omega_+]$ içinde olduğundan $\lVert \mathbf{x}(t) \rVert > R$ olur.
:::

Yani çözüm yalnızca sınırsız olmakla kalmaz: normu sonsuza ıraksar. $\omega_+ < \infty$ olduğunda ve $t \to \omega_+$ için $\lVert \mathbf{x}(t) \rVert \to \infty$ olduğunda, çözümün sonlu zamanda patladığını söyleriz ve buna **sonlu zamanda patlama** (finite-time blow-up) deriz. $y(0) = c > 0$ olan $y' = y^2$ için patlama zamanı $1/c$'dir. @fig:exu-opening içinde görüldüğü gibi, daha büyük bir başlangıç değeri daha erken patlar.

::: example ex:exu-cubic-damping (Geçmişte bir patlama)
$U = \mathbb{R}^2$ üzerinde $x' = -x^3$ denkleminin, $x(0) = x_0 \ne 0$ olan çözümleri $x = x_0/\sqrt{1 + 2x_0^2 t}$ biçimindedir. Maksimal aralık $(-1/(2x_0^2), \infty)$'dir. Zamanda ileri gidildiğinde çözüm $0$'a sönümlenir, geri gidildiğinde ise $t = -1/(2x_0^2)$ anında patlar. Bölüm 1'deki faz doğrusu yalnızca sönümlenmeyi görür: $0$'a doğru okları gösterir ve bir çözümün ihtiyaç duyduğu zamanı göstermez.
:::

::: example ex:exu-riccati-blowup (Süregelen örnek patlar)
Bölüm 1'deki şu iddiayı gösterelim: $y' = y^2 - t$ denkleminin ters huniyi $\beta(t) = \sqrt{t + 1}$ üzerinden terk eden çözümleri sonlu zamanda sonsuza gider.

Önce, $b \ge 1$ ve $b^2 \ge 2t_1 + 4$ olan bir $(t_1, b)$ noktasına ulaşan bir çözümün $t_1 + 2/b$ anından önce patladığını gösterelim. $y \ge b$ ve $t_1 \le t \le t_1 + 2/b$ iken $t \le t_1 + 2 \le b^2/2 \le y^2/2$ olur, dolayısıyla $y' \ge y^2/2 > 0$ olur. Böylece $y$ artar ve bu aralıkta $b$'nin üstünde kalır, ayrıca $(1/y)' = -y'/y^2 \le -\tfrac12$ olur. O zaman $1/y(t) \le 1/b - (t - t_1)/2$ olur ve sağ taraf $t_1 + 2/b$ anında $0$ olur. Pozitif bir çözüm bu zamana ulaşamaz, bu yüzden $\omega_+ \le t_1 + 2/b$ olur ve @cor:exu-blowup-strip gereğince $y \to \infty$ olur.

Şimdi bir çözüm $\beta$ eğrisini bir $t_0$ anında yukarı doğru kessin. @prop:foe-fences gereğince çözüm $\beta$'nın üstünde kalır, dolayısıyla $t \ge t_0$ için $y \ge \sqrt{t + 1}$ ve $y' = y^2 - t \ge 1$ olur. $\omega_+ < \infty$ ise @cor:exu-blowup-strip gereğince işimiz biter. Aksi halde bütün $t \ge t_0$ için $y(t) \ge t - t_0$ olur ve büyük $t$ için bu, $y(t) \ge 1$ ve $y(t)^2 \ge (t - t_0)^2 \ge 2t + 4$ verir. İlk paragraftaki sonuç gereğince çözüm patlar, yani her iki durumda da $\omega_+ < \infty$ olur.
:::

## Global varlık

Teorem, global varlık sorusunu bir sınır sorusuna çevirir. Bir şerit üzerinde sınırlı kalan bir çözüm kompakt kümeleri terk edemez, bu yüzden şerit var olduğu sürece o da vardır. En basit sınır, $\mathbf{f}$ üzerindeki bir büyüme koşuludur.

::: proposition prop:exu-linear-growth (Doğrusal büyüyen alanlar)
$\mathbf{f}$, $U = (\alpha, \beta) \times \mathbb{R}^n$ üzerinde sürekli ve $\mathbf{x}$'e göre yerel Lipschitz olsun ve $(\alpha, \beta)$ üzerinde şu koşulu sağlayan sürekli $a, b \ge 0$ fonksiyonları olsun:
$$ \lVert \mathbf{f}(t, \mathbf{x}) \rVert \le a(t) + b(t) \lVert \mathbf{x} \rVert \qquad \text{şu noktaların her biri için: } (t, \mathbf{x}) \in U . $$ {#eq:exu-linear-growth}
O zaman her maksimal çözüm $(\alpha, \beta)$ aralığının tamamında vardır.
:::

::: proof
$\mathbf{x}$, $\mathbf{x}(t_0) = \mathbf{x}_0$ olan ve $(\omega_-, \omega_+)$ üzerinde tanımlı maksimal bir çözüm olsun ve $\omega_+ < \beta$ olduğunu varsayalım. Kompakt $[t_0, \omega_+]$ aralığında $a$ ve $b$ fonksiyonlarının maksimumları $A$ ve $B$ olsun. $t_0 \le t < \omega_+$ için integral denklemi şunu verir:
$$ \lVert \mathbf{x}(t) \rVert \le \lVert \mathbf{x}_0 \rVert + \int_{t_0}^t \big( A + B \lVert \mathbf{x}(s) \rVert \big) \, ds \le \lVert \mathbf{x}_0 \rVert + A(\omega_+ - t_0) + B \int_{t_0}^t \lVert \mathbf{x}(s) \rVert \, ds . $$
Her $c \in (t_0, \omega_+)$ için $[t_0, c]$ üzerinde Grönwall eşitsizliği $\lVert \mathbf{x}(t) \rVert \le \big( \lVert \mathbf{x}_0 \rVert + A(\omega_+ - t_0) \big) e^{B(\omega_+ - t_0)}$ verir. Sınır $c$'ye bağlı değildir, bu yüzden $\mathbf{x}$, $[t_0, \omega_+)$ üzerinde sınırlıdır. Bu, @cor:exu-blowup-strip ile çelişir. $\omega_-$ ucu da aynı biçimde ispatlanır.
:::

$\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ doğrusal sistemleri, $a = \lVert \mathbf{b} \rVert$ ve $b = \lVert A \rVert$ ile @eq:exu-linear-growth koşulunu sağlar, bu yüzden çözümleri katsayıların bütün aralığında vardır. Sarkaç gibi, $D_{\mathbf{x}}\mathbf{f}$ türevi sınırlı olan her alan da böyledir, çünkü o zaman $\lVert \mathbf{f}(t, \mathbf{x}) \rVert \le \lVert \mathbf{f}(t, \mathbf{0}) \rVert + L \lVert \mathbf{x} \rVert$ olur. Doğrusaldan hızlı bir büyüme patlayabilir de patlamayabilir de: zamanda ileri gidildiğinde $x' = x^2$ patlar, $x' = -x^3$ patlamaz. Korunan bir enerji gibi denklemin kendisinden gelen sınırlar, çoğu zaman $\mathbf{f}$ üzerindeki sınırlardan daha iyidir. @sec:exu-time-change bir örnek verir.

::: check chk:exu-blowup
1. $x' = x \cos x + \sin t$ denkleminin her çözümü bütün $\mathbb{R}$ üzerinde var mıdır?
2. $y' = y^3$ denkleminin $y(0) = 1$ olan çözümünün maksimal aralığını ve $y$'nin sağ ucundaki limitini bulun.
3. $\mathbb{R} \times \mathbb{R}^n$ şeridi üzerindeki maksimal bir çözüm $[0, \omega_+)$ üzerinde sınırlıdır. $\omega_+$ hakkında ne söyleyebilirsiniz?
:::
