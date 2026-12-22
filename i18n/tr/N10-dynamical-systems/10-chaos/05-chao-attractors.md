---
title: Garip çekiciler
source: content/N10-dynamical-systems/10-chaos/05-chao-attractors.md
source_hash: "6be62aeb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:chao-opening içindeki çözümler birbirinden ayrılır ama tek bir sınırlı küme üzerinde kalır. Bu tür kümeler, N4'teki gibi (@def:pbt-trapping) bir tuzak bölgesiyle bulunur. Şimdi bölgenin kendi iç noktaları kümesine gönderilmesi de istenir.

::: definition def:chao-attracting-set (Çeken küme)
$f$, $\mathbb{R}^d$ üzerinde sürekli bir dönüşüm olsun. $f(K)$ kümesi $K$'nin iç noktaları kümesinde olan kompakt bir $K$ kümesine $f$'nin tuzak bölgesi denir ve şu kümeye $K$'nin **çeken küme**si (attracting set) denir:
$$ \Lambda = \bigcap_{n \ge 0} f^n(K) $$
Bir $\varphi_t$ akışı için tuzak bölgesinde her $t > 0$ için $\varphi_t(K)$ kümesinin $K$'nin iç noktaları kümesinde olması gerekir ve $\Lambda = \bigcap_{t \ge 0} \varphi_t(K)$ olur.
:::

$f^n(K)$ kümeleri kompakttır, boş değildir ve iç içedir, bu yüzden $\Lambda$ kompakttır ve boş değildir. $\Lambda$ değişmezdir: $f(\Lambda) \subseteq \Lambda$ hemen görülür ve her $y \in \Lambda$ için $y = f(x_n)$ olacak biçimde $x_n \in f^n(K)$ vardır. Bu yüzden $x_n$ dizisinin bir yığılma noktası $x$, $\Lambda$ içindedir ve $f(x) = y$ olur. $\Lambda$, $K$'den başlayan her yörüngeyi çeker: $f^n(x)$ dizisinin $\Lambda$'dan $\varepsilon$ uzaklıkta kalan bir alt dizisinin her $f^m(K)$ içinde, dolayısıyla $\Lambda$ içinde bir yığılma noktası olurdu. Bir çeken küme, çeken bir sabit nokta kadar basit olabilir. Lyapunov üssü pozitif olan yoğun bir yörünge taşıyan çeken kümeye **garip çekici** (strange attractor) denir. Bu ad Ruelle ve Takens'e [@ruelle1971] aittir. Onlar bu tür kümeleri türbülansın bir modeli olarak önermiştir.

Şu sisteme **Lorenz sistemi** (Lorenz system) denir:
$$ x' = \sigma (y - x) , \qquad y' = \rho x - y - x z , \qquad z' = x y - \beta z , $$
Bu, N4'teki @eq:dep-lorenz denklemidir. Başka türlü söylemedikçe $\sigma = 10$, $\rho = 28$ ve $\beta = \frac83$ alırız.

::: proposition prop:chao-lorenz-trapping (Lorenz sisteminin bir tuzak bölgesi)
$\sigma, \rho, \beta > 0$ olsun ve $V(x, y, z) = x^2 + y^2 + (z - \sigma - \rho)^2$ olsun. $U = \{ V \le c \}$ kümesi Lorenz sisteminin tuzak bölgesi olacak biçimde bir $c > 0$ vardır. Bunun çeken kümesi $\Lambda$'nın hacmi $0$'dır.
:::

::: proof
@prop:dep-lorenz-bounded gereğince şu eşitlik geçerlidir:
$$ \frac{d}{dt} V = -2 \bigl( \sigma x^2 + y^2 + \beta z^2 - \beta (\sigma + \rho) z \bigr) , $$
Bu türev $E = \{ \sigma x^2 + y^2 + \beta (z - \frac{\sigma + \rho}{2})^2 \le \frac{\beta}{4} (\sigma + \rho)^2 \}$ elipsoidinin dışında negatiftir. $c$, $V$'nin $E$ üzerindeki maksimumundan büyük olsun. $V = c$ yüzeyinde, $E$'nin dışında, $V$'nin türevi negatiftir. Bu yüzden $U$ içinde başlayan bir çözüm, bir $t > 0$ anında $V = c$ değerine ulaşamaz, çünkü o ana kadar $V$'nin artması gerekirdi. Dolayısıyla $t > 0$ için $\varphi_t(U)$, $\{ V < c \}$ iç kümesinde yer alır. Vektör alanının diverjansı $-(\sigma + 1 + \beta)$ olduğundan Liouville formülü $\operatorname{vol} \varphi_t(U) = e^{-(\sigma + 1 + \beta) t} \operatorname{vol} U$ verir. $\Lambda$ kümesi her $\varphi_t(U)$ içinde olduğundan hacmi $0$'dır.
:::

Standart değerlerde hacim her birim zamanda $e^{-41/3}$ çarpanıyla küçülür, ama @fig:chao-opening içindeki resim $\Lambda$ üzerinde pozitif bir üs gösterir. Küme bir yönde yassıdır, başka bir yönde uzatılmıştır. Lorenz, uzatmayı tek bir değişkende görmenin bir yolunu buldu. Bir çözüm boyunca $z(t)$ fonksiyonunun ardışık maksimumlarını $z_1, z_2, \ldots$ diye kaydetti ve $z_{n+1}$ değerini $z_n$ değerine karşı çizdi. @fig:chao-lorenz-map sonucu gösteriyor: noktalar ince bir eğri üzerindedir. Bu eğri, çadır dönüşümü gibi bir dönüşümün grafiğidir.

::: figure fig:chao-lorenz-map {fig=n10-chao-lorenz-map panels=1 width=0.55}
Lorenz dönüşümü: $(1, 1, 1)$ noktasından başlayan çözümde $20 < t \le 620$ için $z(t)$ fonksiyonunun ardışık maksimumlarının $800$ çifti $(z_n, z_{n+1})$ içinden ilk $400$ tanesi. $800$ çiftin hepsi, tepesi $(38.6, 46.3)$ yakınında olan ve $31.1$ ile $46.3$ değerleri arasında uzanan ince bir eğri üzerindedir. İki yanına uydurulan doğruların eğimleri $1.48$ ve $-1.51$'dir. Köşegen kesikli çizilmiştir.
:::

Eğrinin iki yanı da $1$'den diktir. Bu yüzden Lorenz dönüşümü, çadır dönüşümü gibi her küçük aralığı uzatır ve bütün çevrimleri iter. Lorenz bundan yola çıkarak çekici üzerindeki çözümlerin periyodik olmadığını savundu [@lorenz1963]. Bu akıl yürütme bir ispat değildir: eğrinin küçük bir kalınlığı vardır ve dönüşüm yalnızca hesaplamayla tanımlanır. Bunu kesin hâle getirmek yaklaşık kırk yıl sürdü.

::: theorem thm:chao-tucker (Tucker)
$\sigma = 10$, $\rho = 28$ ve $\beta = \frac83$ olsun. Lorenz sisteminin, orijini içeren ama $C_\pm$ denge noktalarını içermeyen bir tuzak bölgesi vardır. Bunun çeken kümesi yoğun bir yörünge içerir ve sistem bu küme üzerinde başlangıç koşullarına hassas bağımlılık gösterir. Aynısı bu değerlere yakın bütün parametreler için de geçerlidir.
:::

Tucker'ın ispatı [@tucker2002], çözüm kümelerini bütün hatalar için kesin sınırlarla izlemek üzere bir bilgisayar kullanır. Bilgisayarın çözümleri izleyemediği orijin yakınında ise bir normal biçim kullanır. İspat, Smale'in yeni yüzyıl için ortaya koyduğu problemlerden on dördüncüsünü yanıtladı.

Hénon, aynı yapıyı daha az hesapla gösteren bir düzlem dönüşümü aradı. Onun dönüşümü şudur:
$$ H(x, y) = (1 - a x^2 + y, \, b x) , \qquad a = 1.4 , \quad b = 0.3 . $$ {#eq:chao-henon}
Lojistik dönüşümün aralığı katlaması gibi, düzlemi bir parabol boyunca katlar ve alanları $|\det DH| = b$ çarpanıyla küçültür. Hénon, $H$'nin köşeleri $(-1.33, 0.42)$, $(1.32, 0.133)$, $(1.245, -0.14)$ ve $(-1.06, -0.5)$ olan dörtgeni kendi iç noktaları kümesine gönderdiğini kontrol etti [@henon1976]. Çeken kümesinin alanı $0$'dır. @fig:chao-henon-zoom bunu üç ölçekte gösteriyor.

::: figure fig:chao-henon-zoom {fig=n10-chao-henon-zoom panels=3 width=1.0}
Tek bir yörüngenin $2 \cdot 10^6$ noktasından Hénon çekicisi. (a) Bütün çekici, $[-1.5, 1.5] \times [-0.45, 0.45]$ içinde ve $(0.6314, 0.1894)$ sabit noktasının çevresinde bir kutuyla. (b) $[0.55, 0.70] \times [0.15, 0.21]$ kutusu: üç grupta altı şerit. (c) (b) içindeki $[0.625, 0.64] \times [0.186, 0.192]$ kutusu: her şerit yine birkaç şeritten oluşur.
:::

Şeritleri çaprazlayan yönde çekici bir Cantor kümesine, şeritler boyunca ise bir eğriye benzer. @sec:chao-lyapunov içindeki $0.4195$ ve $-1.6235$ Lyapunov üsleri, bir garip çekici olduğunu düşündürür. $a$ ve $b$'nin bu değerleri için gerçekten garip çekici olup olmadığı bilinmiyor. Bölüm 9, bir at nalının dinamiği kaydırma dönüşümündeki kadar açık kıldığı parametreler için Hénon dönüşümünü inceler.

::: check chk:chao-attractors
1. $f(x) = x/2$ için $[-1, 1]$ tuzak bölgesinin ve $f(x) = 2x/(1 + x^2)$ için $[-2, 2]$ tuzak bölgesinin çeken kümesini bulun.
2. $H$'nin düzlemin bir homeomorfizması olduğunu gösterin ve tersini bulun.
3. Çeken kümenin $K$'ye yakın noktaları çekmesi için, bir dönüşümün tuzak bölgesinde neden yalnızca $f(K) \subseteq K$ değil, $f(K)$'nin $K$'nin iç noktaları kümesinde olması gerekir?
:::
