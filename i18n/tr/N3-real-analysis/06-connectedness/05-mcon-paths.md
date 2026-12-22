---
title: Yol bağlantılı kümeler
source: content/N3-real-analysis/06-connectedness/05-mcon-paths.md
source_hash: "1bafec97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kümenin her noktasından diğer her noktasına kümeden çıkmadan yürüyebiliyorsak küme bağlantılı görünür. Bu kısım yürüyüşü sürekli bir dönüşüm olarak tanımlar ve sonucu bağlantılılıkla karşılaştırır.

## Yollar

::: definition def:mcon-path (Yol)
Bir $X$ metrik uzayında sürekli bir $\gamma \colon [0, 1] \to X$ dönüşümüne **yol** (path) denir. Yol, başlangıcı $\gamma(0)$ ile bitişi $\gamma(1)$'i birleştirir.
:::

::: lean def:mcon-path
:::

::: definition def:mcon-path-connected (Yol bağlantılı uzay)
Bir $X$ metrik uzayının herhangi iki noktası $X$ içinde bir yolla birleştirilebiliyorsa $X$'e **yol bağlantılı** (path-connected) denir. Bir alt küme, alt uzay metriğiyle yol bağlantılıysa yol bağlantılı olarak adlandırılır.
:::

::: lean def:mcon-path-connected
:::

Yolları ters çevirebilir ve birbiri ardına ekleyebiliriz. $\gamma$, $x$'i $y$'ye birleştiriyorsa $t \mapsto \gamma(1 - t)$, $y$'yi $x$'e birleştirir. $\delta$, $y$'yi $z$'ye birleştiriyorsa
$$ (\gamma \ast \delta)(t) = \begin{cases} \gamma(2t) , & 0 \le t \le \tfrac12 , \\ \delta(2t - 1) , & \tfrac12 \le t \le 1 , \end{cases} $$
dönüşümü $x$'i $z$'ye birleştirir. Bu dönüşüm iki kapalı yarıda süreklidir ve iki formül $t = \tfrac12$ noktasında aynı değeri verir, dolayısıyla @exr:mcont-pasting alıştırması gereğince süreklidir. Böylece “bir yol $x$'i $y$'ye birleştirir” bir denklik bağıntısıdır ve sınıfları $X$'in [yol bileşenleri]{.idx} olur.

$\mathbb{R}^n$'nin her doğru parçası bir yoldur, bu yüzden $\mathbb{R}^n$'nin her yuvarı yol bağlantılıdır, $\mathbb{R}^n$ de öyle. Çember yol bağlantılıdır: $(\cos s, \sin s)$ ve $(\cos t, \sin t)$ noktalarını $u \mapsto (\cos((1-u)s + ut), \sin((1-u)s + ut))$ birleştirir. Yol bağlantılı bir uzayın sürekli görüntüsü yol bağlantılıdır, çünkü $\gamma$ bir yolsa $f \circ \gamma$ da bir yoldur.

::: theorem thm:mcon-path-connected (Yol bağlantılı uzaylar bağlantılıdır)
Her yol bağlantılı metrik uzay bağlantılıdır.
:::

::: proof
$X$ yol bağlantılı ve boş olmayan bir uzay olsun ve $p \in X$ seçelim. Her $x \in X$ için $p$'den $x$'e giden bir $\gamma_x$ yolu seçelim. Bu yolun $\gamma_x([0, 1])$ görüntüsü @thm:mcon-intervals ve @thm:mcon-image gereğince bağlantılıdır ve $p$ ile $x$'i içerir. Dolayısıyla $X$, ortak noktası $p$ olan bu görüntülerin birleşimidir ve @prop:mcon-unions gereğince bağlantılıdır.
:::

::: lean thm:mcon-path-connected
:::

## Topoloğun sinüs eğrisi

@thm:mcon-path-connected teoreminin karşıtı geçersizdir. Standart örnek, $x \to 0$ iken $-1$ ile $1$ arasında giderek hızlanarak salınan $\sin(1/x)$ fonksiyonunun grafiğini kullanır (@fig:mcon-sine-curve).

::: proposition prop:mcon-sine-curve (Topoloğun sinüs eğrisi)
$\mathbb{R}^2$ içinde $G = \{ (x, \sin(1/x)) : 0 < x \le 1 \}$ ve $J = \{ 0 \} \times [-1, 1]$ olsun. $S = G \cup J$ kümesine **topoloğun sinüs eğrisi** (topologist's sine curve) denir. $S$ bağlantılıdır ve yol bağlantılı değildir. $S$ içinde $J$'nin bir noktasını $G$'nin bir noktasına birleştiren hiçbir yol yoktur.
:::

::: proof
*Bağlantılı.* @ex:mcon-images örneğinde görüldüğü gibi $G$ grafiği bağlantılıdır. $J$'nin her $(0, y)$ noktası $G$'nin noktalarının limitidir. $\sin \theta = y$ olacak biçimde $\theta \in [-\pi/2, \pi/2]$ alalım ve $k \ge 1$ için $x_k = 1/(\theta + 2\pi k)$ diyelim. O zaman $(x_k, \sin(1/x_k)) = (x_k, y) \to (0, y)$ olur. Yani $G \subseteq S \subseteq \overline{G}$ ve @prop:mcon-closure gereğince $S$ bağlantılıdır.

*Yol bağlantılı değil.* $\gamma(0) \in J$ ve $\gamma(1) \in G$ olan bir $\gamma = (x, y) \colon [0, 1] \to S$ yolu olduğunu varsayalım. $J$ kapalı ve $\gamma$ sürekli olduğundan $\gamma^{-1}(J)$ kümesi kapalıdır. Bu yüzden $t_0$ supremumunu içerir ve $t_0 < 1$ olur. $t > t_0$ için $\gamma(t)$ noktası $G$'dedir, dolayısıyla $x(t) > 0$ iken $x(t_0) = 0$ olur.

$\gamma$, $t_0$'da sürekli olduğundan, $t_1 = \min(t_0 + \delta, 1)$ olmak üzere $t \in [t_0, t_1]$ için $\lVert \gamma(t) - \gamma(t_0) \rVert < 1$ olacak biçimde bir $\delta > 0$ vardır. O zaman $x(t_1) > 0$ olur. Yeterince büyük bir $k$ için
$$ a = \frac{1}{\pi/2 + 2\pi k} , \qquad b = \frac{1}{3\pi/2 + 2\pi k} $$
sayıları $(0, x(t_1))$ aralığındadır. $x$ için $[t_0, t_1]$ üzerinde @thm:intermediate-value uygulanırsa bu aralıkta $x(s) = a$ ve $x(s') = b$ olacak biçimde $s, s'$ anları vardır. $\gamma(s)$ ve $\gamma(s')$ noktaları $G$'dedir, dolayısıyla $y(s) = \sin(1/a) = 1$ ve $y(s') = \sin(1/b) = -1$ olur. O zaman
$$ 2 = \lvert y(s) - y(s') \rvert \le \lvert y(s) - y(t_0) \rvert + \lvert y(t_0) - y(s') \rvert < 1 + 1 , $$
bu da yanlıştır. Demek ki böyle bir yol yoktur.
:::

::: figure fig:mcon-sine-curve {fig=n3-mcon-sine-curve width=0.8}
Topoloğun sinüs eğrisi. $0 < x \le 1$ için $\sin(1/x)$ grafiği, $y$ eksenine yakın yerlerde $-1$ ile $1$ arasında giderek hızlanarak salınır. Eksen üzerindeki $J$ parçası grafiğin kapanışındadır. Küme bağlantılıdır ama parçadan grafiğe giden hiçbir yol yoktur.
:::

İspat daha fazlasını gösterir. $S$'nin yol bileşenleri $G$ ve $J$'dir, çünkü her biri yol bağlantılıdır. Demek ki bağlantılı bir kümenin iki yol bileşeni olabilir ve yol bileşenlerinin kapalı olması gerekmez: $G$ kapalı değildir.

## $\mathbb{R}^n$'nin açık kümeleri

$\mathbb{R}^n$'nin açık kümelerinde iki kavram birbiriyle uyuşur ve yollar, @fig:mcon-open-path içindeki gibi basit bir biçim alır. [Çokgensel yol]{.idx}, birbiri ardına gelen sonlu sayıda doğru parçasından oluşan bir yoldur.

::: theorem thm:mcon-open-path-connected ($\mathbb{R}^n$'nin açık bağlantılı kümeleri)
$U \subseteq \mathbb{R}^n$ açık ve bağlantılı olsun. O zaman $U$'nun herhangi iki noktası $U$ içinde bir çokgensel yolla birleştirilebilir. Özel olarak $U$ yol bağlantılıdır.
:::

::: proof
$U$'nun boş olmadığını varsayalım ve $p \in U$ seçelim. $W$, $U$'nun $p$'ye $U$ içinde bir çokgensel yolla birleştirilebilen noktalarının kümesi olsun. O zaman $p \in W$ olur. $q \in U$ alalım ve $B(q, r) \subseteq U$ olacak biçimde $r > 0$ seçelim. Her $z \in B(q, r)$ için $q$'dan $z$'ye giden doğru parçası, @sec:mcon-images kısmında gösterildiği gibi $B(q, r)$ içindedir.

*$W$ açıktır.* $q \in W$ ise her $z \in B(q, r)$ noktası, $p$'den $q$'ya giden bir çokgensel yol ve onun ardından $q$'dan $z$'ye giden doğru parçasıyla $p$'ye birleştirilir. Yani $B(q, r) \subseteq W$.

*$U \setminus W$ açıktır.* $q \notin W$ olsun. Bir $z \in B(q, r)$ noktası $W$'de olsaydı, $p$'den $z$'ye giden bir çokgensel yol ve onun ardından $z$'den $q$'ya giden doğru parçası sayesinde $q$ da $W$'de olurdu. Yani $B(q, r) \subseteq U \setminus W$.

Böylece $W$, $U$ içinde hem açık hem kapalıdır ve boş değildir. $U$ bağlantılı olduğundan @prop:mcon-two-values gereğince $W = U$ olur.
:::

::: lean thm:mcon-open-path-connected
:::

::: figure fig:mcon-open-path {fig=n3-mcon-open-path width=0.5}
C harfi biçiminde açık bağlantılı bir $U$ kümesi ve içinde $a$'dan $b$'ye giden bir çokgensel yol. @thm:mcon-open-path-connected ispatındaki gibi, her köşenin çevresinde $U$ içinde kalan küçük bir disk vardır.
:::

Teorem, $U$'nun açık olmasını ister. Topoloğun sinüs eğrisi bağlantılı ve kapalıdır, ama yol bağlantılı değildir. Öbür yönde teorem bir araçtır: $\mathbb{R}^n$'nin açık bir kümesinin bağlantılı olduğunu göstermek için noktalarını yollarla birleştirmek yeter.

Karmaşık analizde açık bağlantılı bir kümeye [bölge]{.idx} denir. N5, karmaşık düzlemin bölgelerinde çokgensel yollar boyunca integral alır.

::: check chk:mcon-paths
1. $\{ (x, 0) : x \ge 0 \}$ kapalı ışını çıkarılmış düzlemin yol bağlantılı olduğunu gösterin.
2. $\mathbb{Q}^2$ kümesi yol bağlantılı mıdır? $(\mathbb{Q} \times \mathbb{R}) \cup (\mathbb{R} \times \mathbb{Q})$ kümesi yol bağlantılı mıdır?
3. @prop:mcon-sine-curve ispatında $\gamma(t_0)$ neden $J$'nin bir noktasıdır?
:::

## $\mathbb{R}^n$'de yol bağlantılı kümeler {#sec:mcon-link-n2 link=N2}

N2'nin Bölüm 2'si öbür sırayı izlemişti. Önce $\mathbb{R}^n$'nin yollarını ve [[path-connected]] kümelerini tanımlamış (@def:path-connected), ara değer teoremini bunlar üzerinde bir yolla bileşke alarak ve N1'i kullanarak ispatlamıştı (@prop:path-connected-ivt). Bağlantılı kümeler yalnızca bir açıklamada geçmişti (@rem:top-connected). @exr:top-open-connected, @thm:mcon-open-path-connected teoreminin ispatıydı ve @exr:top-sine-curve topoloğun sinüs eğrisiydi.

Bu bölümün sırası metrik uzaylara daha iyi uyar. Bağlantılılık yalnızca açık kümeleri kullanır, bu yüzden topolojik bir özelliktir ve $\mathbb{Q}_p$ gibi doğru parçası olmayan uzaylarda da uygulanır. O zaman ara değer teoremi yollara ihtiyaç duymaz (@cor:mcon-ivt). N2'deki bir [[convex-set]], herhangi iki noktası arasındaki doğru parçasını içerir, bu yüzden yol bağlantılıdır ve dolayısıyla bağlantılıdır. $\mathbb{R}^n$'nin her yuvarı böyle bir kümedir ve @thm:mcon-open-path-connected teoreminin merkezden giden doğru parçasını kullanan adımı buydu.
