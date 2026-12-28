---
title: Dönüşümlerin bir kataloğu
source: content/N5-complex-analysis/09-conformal/07-conf-catalogue.md
source_hash: "4665e4b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Möbius dönüşümleri diskleri ve yarı düzlemleri disklere ve yarı düzlemlere götürür. Başka bölgeler için başka fonksiyonlar gerekir: kuvvetler açıları açar ve kapatır, üstel fonksiyon şeritleri açılara götürür, Joukowski dönüşümü bir yarık açar. Bu dönüşümlerin bileşkeleri, sınırı basit olan birçok bölgeye ulaşır.

## Kuvvetler ve daire dilimleri

$0 < \theta \le 2\pi$ olsun ve $\Sigma_\theta = \{ z \ne 0 : 0 < \arg z < \theta \}$, açısı $\theta$ olan açık daire dilimi olsun. Burada $\arg z$, $(0, 2\pi)$ aralığında alınır. $\alpha \theta \le 2\pi$ olan $\alpha > 0$ için, [[complex-power|karmaşık kuvvet]] (@def:cps-power) fonksiyonunun bir dalı olan $z^\alpha = |z|^\alpha e^{i \alpha \arg z}$ kuvveti, $\Sigma_\theta$ kümesini $\Sigma_{\alpha\theta}$ kümesinin üzerine götürür. Bu kuvvet burada birebirdir, çünkü $z$'nin modülü ve argümanı, $z^\alpha$'nın modülü ve argümanı ile belirlenir. Türevi $\alpha z^{\alpha - 1}$ de hiç sıfır olmaz. Böylece $z \mapsto z^{\pi/\theta}$ dönüşümü $\Sigma_\theta$ kümesini $\mathbb{H}$ üzerine konform olarak götürür. Örneğin $z^2$ birinci çeyrek düzlemi $\mathbb{H}$ üzerine götürür ve esas karekök $\mathbb{C} \setminus (-\infty, 0]$ kümesini sağ yarı düzlem üzerine götürür.

## Üstel fonksiyon ve şeritler

@prop:cps-exp-strip gereğince üstel fonksiyon $\{ 0 < \operatorname{Im} z < \pi \}$ şeridini $\mathbb{H}$ üzerine götürür. $\operatorname{Im} z = t$ yatay doğrusu $\arg w = t$ ışınına, $\operatorname{Re} z = s$ düşey doğru parçası ise $|w| = e^s$ yarım çemberine gider. Sol yarım şerit $\{ \operatorname{Re} z < 0, \ 0 < \operatorname{Im} z < \pi \}$, $\mathbb{D}$ kümesinin üst yarısı üzerine gider. @fig:conf-exp-strip ikisini de gösteriyor. Ters dönüşümler logaritmanın dallarıdır (@def:cps-branch-log) ve $\operatorname{Log}$, $\mathbb{H}$ kümesini şerit üzerine götürür.

::: figure fig:conf-exp-strip {fig=n5-conf-exp-strip width=0.66 panels=2}
(a) $0 < \operatorname{Im} z < \pi$ şeridi, $\operatorname{Im} z = k\pi/6$ doğruları ve $s = -1.5, -1, -0.5, 0, 0.5$ için $\operatorname{Re} z = s$ doğru parçaları. Sol yarım şerit boyalıdır. (b) Bunların $e^z$ altındaki görüntüleri: $k\pi/6$ açılarındaki ışınlar ve $0.223$ ile $1.649$ arasında değişen $e^s$ yarıçaplı yarım çemberler. Sol yarım şerit, üst yarım disk üzerine gider (boyalı).
:::

## Sinüs ve yarım şeritler

Sinüs, $P = \{ -\frac{\pi}{2} < \operatorname{Re} z < \frac{\pi}{2}, \ \operatorname{Im} z > 0 \}$ yarım şeridini $\mathbb{H}$ üzerine konform olarak götürür. Bunu görmek için $\sin z = \frac{1}{2i} (e^{iz} - e^{-iz})$ ifadesini bir bileşke olarak yazın. $\zeta = e^{iz}$ dönüşümü $P$ kümesini $\mathbb{D}$ kümesinin sağ yarısı üzerine gönderir, çünkü $|e^{iz}| = e^{-\operatorname{Im} z} < 1$ ve $\arg e^{iz} = \operatorname{Re} z$ olur. $\eta = -i\zeta$ dönmesi $\mathbb{D}$ kümesinin sağ yarısını $\mathbb{D}$ kümesinin alt yarısı üzerine gönderir. Sonra şu eşitlik elde edilir:
$$ \sin z = \frac12 \Big( \eta + \frac1\eta \Big) , $$ {#eq:conf-sine-joukowski}
Sıradaki önerme $\eta \mapsto \eta + \frac1\eta$ dönüşümünün $\mathbb{D}$ kümesinin alt yarısını $\mathbb{H}$ üzerine götürdüğünü gösterir. $P$ kümesinin kenarları $(-\infty, -1]$ ve $[1, \infty)$ ışınlarına, $[-\frac{\pi}{2}, \frac{\pi}{2}]$ doğru parçası ise $[-1, 1]$ aralığına gider.

## Joukowski dönüşümü

::: proposition prop:conf-joukowski (Joukowski dönüşümü) {lean="none: this library has only the condition for two points with the same image, not the images of the regions and circles"}
$J(z) = z + \frac1z$ **Joukowski dönüşümü** (Joukowski map) şu özelliklere sahiptir.

1. $J(z) = J(w)$ eşitliği ancak ve ancak $z = w$ ya da $zw = 1$ ise sağlanır.
2. $J$, $\{ |z| > 1 \}$ kümesini $\mathbb{C} \setminus [-2, 2]$ üzerine konform olarak götürür ve $\mathbb{D} \setminus \{0\}$ kümesini de aynı bölge üzerine konform olarak götürür.
3. $r > 0$, $r \ne 1$ için $|z| = r$ çemberi, yarı eksenleri $r + \frac1r$ ve $|r - \frac1r|$ olan, odakları $\pm 2$ olan elips üzerine gider. Birim çember, iki kez örtülen $[-2, 2]$ doğru parçası üzerine gider.
4. $J$, $\mathbb{D}$ kümesinin alt yarısını $\mathbb{H}$ üzerine götürür.
:::

::: proof
1. $J(z) - J(w) = (z - w) \big( 1 - \frac{1}{zw} \big)$.
2. Birinci madde gereğince $J$, $|z| > 1$ üzerinde ve $0 < |z| < 1$ üzerinde birebirdir, çünkü orada $z \ne w$ için $zw = 1$ olamaz. Türevi $1 - \frac{1}{z^2}$ yalnızca $\pm 1$ noktalarında sıfır olur. $w \in \mathbb{C}$ olsun. $J(z) = w$ çözümleri, çarpımı $1$ olan $z^2 - wz + 1 = 0$ denkleminin kökleridir. Bir $e^{it}$ kökü birim çember üzerindeyse $w = 2 \cos t \in [-2, 2]$ olur. Demek ki $w \notin [-2, 2]$ için bir kök çemberin dışında, bir kök içindedir.
3. $z = r e^{it}$ için $J(z) = (r + \frac1r) \cos t + i (r - \frac1r) \sin t$ olur. Bu yarı eksenlere sahip bir elipsin odakları $\pm c$ olur ve $c^2 = (r + \frac1r)^2 - (r - \frac1r)^2 = 4$ eder.
4. $r < 1$ ve $-\pi < t < 0$ için hem $r - \frac1r$ hem $\sin t$ negatiftir, dolayısıyla $\operatorname{Im} J(z) > 0$ olur. 2. madde gereğince $\mathbb{H}$ kümesinin her noktasının $\mathbb{D}$ içinde tek bir ters görüntüsü vardır ve bu işaret kuralına göre o nokta alt yarıdadır.
:::

@fig:conf-joukowski çemberleri ve ışınları gösteriyor. $\arg z = t$ ışınları, aynı odaklara sahip $\frac{u^2}{4\cos^2 t} - \frac{v^2}{4\sin^2 t} = 1$ hiperbollerinin kollarına gider. $1$ noktasını içeren ve $-1$ noktasından geçen bir çember, $-2$ noktasında sivri uçlu kapalı bir eğriye gider. Bunlar @fig:conf-opening içindeki kanat profilleridir.

::: figure fig:conf-joukowski {fig=n5-conf-joukowski width=0.66 panels=2}
(a) $|z| = 1.2, 1.5, 2$ çemberleri ve birim çember, $k\pi/6$ açılarındaki ışınlarla birlikte. (b) Bunların $J(z) = z + \frac1z$ altındaki görüntüleri: yarı eksenleri $2.033$, $2.167$, $2.5$ ve $0.367$, $0.833$, $1.5$ olan, hepsinin odağı $\pm 2$ olan elipsler, $[-2, 2]$ doğru parçası (kalın) ve hiperbol kolları.
:::

## Bileşkeyle dönüşümler

::: example ex:conf-half-disc (Yarım diskin yarı düzleme götürülmesi)
$U = \{ |z| < 1, \ \operatorname{Im} z > 0 \}$ üst yarım disk olsun. $\zeta = \frac{1 + z}{1 - z}$ Möbius dönüşümü $-1, 0, 1$ noktalarını $0, 1, \infty$ noktalarına gönderir, dolayısıyla $(-1, 1)$ doğru parçasını pozitif gerçek eksene gönderir. Yayı, $0$ ve $\infty$ noktalarından geçen ve gerçek ekseni dik kesen bir doğruya gönderir ve $i$ noktası $i$ noktasına gider. Böylece $\zeta$, $U$ kümesini birinci çeyrek düzlem üzerine götürür ve $w = \zeta^2 = \big( \frac{1 + z}{1 - z} \big)^2$, $U$ kümesini $\mathbb{H}$ üzerine konform olarak götürür.
:::

Aynı adımlar genel olarak da işler. İki noktada $\theta$ açısıyla kesişen iki çember yayıyla sınırlı bölge bir ikigendir. İki köşeyi $0$ ve $\infty$ noktalarına gönderen bir Möbius dönüşümü bu ikigeni açısı $\theta$ olan bir daire dilimi üzerine götürür ve bir kuvvet bu daire dilimini $\mathbb{H}$ üzerine götürür. Bir şerit üstel fonksiyonla, disk ise bir Möbius dönüşümüyle $\mathbb{H}$ üzerine gider.

::: check chk:conf-catalogue
1. $0 < \arg z < \frac{\pi}{3}$ daire dilimini $\mathbb{D}$ üzerine götüren bir konform dönüşüm bulun.
2. $0 < \operatorname{Im} z < \frac{\pi}{2}$ şeridinin $e^z$ altındaki görüntüsünü bulun.
3. $|z| = 3$ çemberinin $J$ altındaki görüntüsünü bulun.
:::
