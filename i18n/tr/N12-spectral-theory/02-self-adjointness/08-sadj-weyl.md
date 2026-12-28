---
title: "Weyl alternatifi"
source: content/N12-spectral-theory/02-self-adjointness/08-sadj-weyl.md
source_hash: "a43d3d1f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$-i \frac{d}{dx}$ için eksiklik indeksleri $e^{\pm x}$'ten okundu. Bir yarı doğru üzerindeki $\tau = -\frac{d^2}{dx^2} + q$ için $\tau u = \pm i u$'nun çözümleri kapalı biçimde nadiren bilinir. Weyl 1910'da, soyut teori var olmadan önce, denklemi çözmeden bunların karesi integrallenebilir olup olmadığına karar vermenin bir yolunu buldu.

Bu kısım boyunca $q$, $[0, \infty)$ üzerinde gerçek ve süreklidir ve $\tau u = -u'' + q u$'dur. Her $z \in \mathbb{C}$ ve her $x_0 \ge 0$ noktası için $\tau u = z u$ denklemi $(u, u')' = (u', (q - z) u)$ doğrusal sistemidir. Her $[0, b]$ aralığına uygulanan Picard ve Lindelöf teoremi (@thm:cmap-picard-lindelof) gereğince, verilen $u(x_0)$ ve $u'(x_0)$ ile $[0, \infty)$ üzerinde yalnız bir çözümü vardır. Çözümler $2$ boyutlu bir uzay oluşturur. Aynı denklemin iki $u, v$ çözümü için $W(u, v) = u v' - u' v$ Wronskiyeni sabittir, çünkü $W' = u v'' - u'' v = 0$'dır.

## Green özdeşliği

$[a, b]$ üzerinde $C^2$ sınıfından $v, w$ fonksiyonları için $[v, w] = \bar v w' - \bar v' w$ olsun. İki kısmi integrasyon Green özdeşliğini verir:
$$ \int_a^b \big( \bar v \, \tau w - \overline{\tau v} \, w \big) \, dx = [v, w](a) - [v, w](b) . $$ {#eq:sadj-green}
İşaret farkıyla bu, bir potansiyelle @eq:sadj-boundary-form-interval formudur; $q$ gerçek olduğundan $q$ terimi götürülür.

::: definition def:sadj-limit-point (Limit nokta ve limit çember)
Bir $z \in \mathbb{C}$ için $\tau u = z u$'nun her çözümü $L^2(0, \infty)$'daysa $\tau$ ifadesi $\infty$'da **limit çember durumu**ndadır (limit circle case). Aksi hâlde $\infty$'da **limit nokta durumu**ndadır (limit point case).
:::

Çözümler $[0, \infty)$ üzerinde sürekli olduğundan yalnızca $\infty$ yakınındaki davranışları önemlidir. Tanım, $z$'ye bağlıymış gibi görünür. Weyl teoremi bağlı olmadığını söyler.

::: theorem thm:sadj-weyl-alternative (Weyl alternatifi)
1. Bir $z_0 \in \mathbb{C}$ için $\tau u = z_0 u$'nun her çözümü $L^2(0, \infty)$'daysa, her $z \in \mathbb{C}$ için $\tau u = z u$'nun her çözümü $L^2(0, \infty)$'dadır.
2. $\operatorname{Im} z \ne 0$ için $\tau u = z u$ denkleminin $L^2(0, \infty)$'da bir $u \ne 0$ çözümü vardır. Limit nokta durumunda bu çözüm bir çarpan farkıyla biriciktir.
:::

::: proof
Madde 1. $u_1, u_2$, $\tau u = z_0 u$'nun $W(u_1, u_2) = 1$ olan, ikisi de $L^2(0, \infty)$'da olan çözümleri olsun ve $u$, $\tau u = z u$'yu çözsün. O zaman $-u'' + (q - z_0) u = (z - z_0) u$'dur ve sabitlerin değişimi, $c \ge 0$ için, şu eşitliği sağlayan $c_1, c_2$ sabitlerini verir:
$$ u(x) = c_1 u_1(x) + c_2 u_2(x) - (z - z_0) \int_c^x G(x, t) \, u(t) \, dt , \qquad G(x, t) = u_1(t) u_2(x) - u_1(x) u_2(t) . $$
(Kontrol etmek için iki kez türev alın; integralin üst sınırının katkısı, $W(u_1, u_2) = 1$ çarpı $-(z - z_0) u(x)$ çarpanıdır.) $M_c = \max(\lVert u_1 \rVert_{L^2(c, \infty)}, \lVert u_2 \rVert_{L^2(c, \infty)})$ olsun ve $N(x) = \lVert u \rVert_{L^2(c, x)}$ olsun; bu, $x$ ile artar. Cauchy-Schwarz eşitsizliği gereğince $c \le s \le x$ için $\big| \int_c^s G(s, t) u(t) \, dt \big| \le \big( |u_1(s)| + |u_2(s)| \big) M_c N(x)$'tir. $s$'ye göre $L^2(c, x)$ normunu alınca $N(x) \le (|c_1| + |c_2|) M_c + 2 |z - z_0| M_c^2 N(x)$ elde edilir. $c \to \infty$ iken $M_c \to 0$ olduğundan $2 |z - z_0| M_c^2 \le \frac{1}{2}$ olan bir $c$ seçebiliriz. O zaman bütün $x \ge c$ için $N(x) \le 2 (|c_1| + |c_2|) M_c$ olur, dolayısıyla $u \in L^2(c, \infty)$'dur ve $u$, $[0, c]$ üzerinde süreklidir.

Madde 2 aşağıda Weyl çemberleriyle ispatlanıyor. Biriciklik: bağımsız iki çözüm $L^2$'de olsaydı hepsi orada olurdu ve $\tau$ limit çember durumunda olurdu.
:::

## Weyl çemberleri

$y > 0$ olan $z = x + i y$'yi ve bir $\alpha \in [0, \pi)$ açısını sabit tutalım. $\theta$ ve $\varphi$, $\tau u = z u$'nun, $\theta(0) = \cos\alpha$, $\theta'(0) = -\sin\alpha$, $\varphi(0) = \sin\alpha$ ve $\varphi'(0) = \cos\alpha$ olan çözümleri olsun. O zaman $W(\theta, \varphi) = 1$'dir ve $\varphi$, $\cos\alpha \, u(0) - \sin\alpha \, u'(0) = 0$ koşulunu sağlar. $m \in \mathbb{C}$ için $\psi_m = \theta + m \varphi$ olsun. @eq:sadj-green özdeşliğini $v = w = \psi_m$ ile $[0, b]$ üzerinde uygulayın. Sol yan $(z - \bar z) \int_0^b |\psi_m|^2 = 2 i y \int_0^b |\psi_m|^2$'dir ve $[\psi, \psi] = 2 i \operatorname{Im}(\bar \psi \psi')$'dür. $0$'da $\operatorname{Im}(\bar \psi_m(0) \psi_m'(0)) = \operatorname{Im}\big( (\cos\alpha + \bar m \sin\alpha)(-\sin\alpha + m \cos\alpha) \big) = \operatorname{Im} m$'dir. Demek ki şu geçerlidir:
$$ y \int_0^b |\psi_m|^2 \, dx = \operatorname{Im} m - \operatorname{Im}\big( \overline{\psi_m(b)} \, \psi_m'(b) \big) . $$ {#eq:sadj-weyl-identity}

::: lemma lem:sadj-weyl-circles (Weyl çemberleri)
$b > 0$ için
$$ D_b = \Big\{ m \in \mathbb{C} : y \int_0^b |\psi_m|^2 \, dx \le \operatorname{Im} m \Big\} = \big\{ m : \operatorname{Im}\big( \overline{\psi_m(b)} \, \psi_m'(b) \big) \ge 0 \big\} $$
kümesi, üst yarı düzlemde, yarıçapı $r_b = \big( 2 y \int_0^b |\varphi|^2 \big)^{-1}$ olan kapalı bir disktir. $b < b'$ ise $D_{b'} \subset D_b$'dir.
:::

::: proof
İki betimleme @eq:sadj-weyl-identity gereğince aynıdır. $Q(m) = \operatorname{Im}(\overline{\psi_m(b)} \psi_m'(b)) = \frac{1}{2i} [\psi_m, \psi_m](b)$ olsun. Açarak ve $[\varphi, \theta] = -\overline{[\theta, \varphi]}$ kullanarak şu elde edilir:
$$ Q(m) = a |m|^2 + 2 \operatorname{Re}(e \, m) + d , \qquad a = \tfrac{1}{2i} [\varphi, \varphi](b) , \quad e = \tfrac{1}{2i} [\theta, \varphi](b) , \quad d = \tfrac{1}{2i} [\theta, \theta](b) , $$
burada $a$ ve $d$ gerçektir. $\varphi$'nin kendisi için @eq:sadj-weyl-identity gereğince (burada $0$'daki terim $\operatorname{Im}(\sin\alpha \cos\alpha) = 0$'dır), $P = \int_0^b |\varphi|^2 > 0$ olmak üzere $a = -y P$'dir. Demek ki $Q(m) \ge 0$, $\big| m - \frac{\bar e}{y P} \big|^2 \le \frac{|e|^2 - a d}{a^2}$ demektir. Sağ yanı hesaplamak için $M$, sütunları $(\theta(b), \theta'(b))$ ve $(\varphi(b), \varphi'(b))$ olan matris ve $J = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ olsun. O zaman $v, w$'nin $V, W$ sütunları için $[v, w](b) = \bar V^{\mathsf T} J W$'dur, dolayısıyla $M^* J M$ matrisinin elemanları $[\theta, \theta]$, $[\theta, \varphi]$, $[\varphi, \theta]$ ve $[\varphi, \varphi]$'dir. Determinantı $[\theta, \theta][\varphi, \varphi] + |[\theta, \varphi]|^2 = |\det M|^2 \det J = |W(\theta, \varphi)|^2 = 1$'dir. $[\theta, \theta][\varphi, \varphi] = (2i)^2 a d = -4 a d$ ve $|[\theta, \varphi]|^2 = 4 |e|^2$ olduğundan bu $|e|^2 - a d = \frac{1}{4}$ verir, dolayısıyla $D_b$, merkezi $\frac{\bar e}{y P}$, yarıçapı $\frac{1}{2 |a|} = \frac{1}{2 y P}$ olan disktir. $\psi_m \ne 0$ olduğundan $m \in D_b$ için $\operatorname{Im} m \ge y \int_0^b |\psi_m|^2 > 0$'dır. $D_b$'nin birinci betimlemesindeki integral $b$ ile artar, dolayısıyla diskler iç içedir.
:::

Şimdi @thm:sadj-weyl-alternative teoreminin ispatını bitirelim. $D_b$ diskleri kompakt ve iç içedir, dolayısıyla $D_\infty$ kesişimleri boş değildir. $r_b \to 0$ ise bir nokta, aksi hâlde $r_\infty > 0$ yarıçaplı bir disktir; adlar buradan gelir. $m \in D_\infty$ için, bütün $b$'ler için $y \int_0^b |\psi_m|^2 \le \operatorname{Im} m$'dir, dolayısıyla $\psi_m$, $L^2(0, \infty)$'da sıfırdan farklı bir çözümdür. $\operatorname{Im} z < 0$ için karmaşık eşlenik alın: $q$ gerçek olduğundan $\bar u$, $\tau \bar u = \bar z \bar u$'yu çözer. Üstelik $r_\infty > 0$ olması, ancak ve ancak $\varphi \in L^2(0, \infty)$ ise geçerlidir. O durumda $\varphi$ ve $\psi_m$ karesi integrallenebilir, bağımsız iki çözümdür ve $\tau$ limit çember durumundadır. Limit nokta durumunda $r_\infty = 0$ ve $\varphi \notin L^2(0, \infty)$'dur.

::: algorithm alg:sadj-weyl-circle ($b$'deki Weyl çemberi)
1. girdi: $q$ potansiyeli, $y = \operatorname{Im} z > 0$ olan bir $z$ sayısı, $\alpha$ açısı, $b$ noktası ve adımların $N$ sayısı
2. $s = b / N$ olsun ve $x = 0$'da $(\theta, \theta', \varphi, \varphi', P) = (\cos\alpha, -\sin\alpha, \sin\alpha, \cos\alpha, 0)$ olsun
3. $j = 0, \dots, N - 1$ için $\theta'' = (q - z) \theta$, $\varphi'' = (q - z) \varphi$, $P' = |\varphi|^2$ sistemini klasik Runge-Kutta yönteminin bir adımıyla $js$'den $(j + 1)s$'ye ilerletin
4. $b$'de $e = \frac{1}{2i} \big( \bar\theta \varphi' - \bar\theta' \varphi \big)$ olsun
5. $\frac{\bar e}{y P}$ merkezini ve $\frac{1}{2 y P}$ yarıçapını döndürün
:::

`WeylCircle` Go fonksiyonu algoritmayı uygular. $z = i$, $\alpha = 0$ ve $N = 4000 b$ ile, $b = 2, 3, 6$'daki yarıçap $q = 0$ için $0.1741$, $0.0396$, $0.0006$; $q = -x^4$ için $0.3761$, $0.3010$, $0.2437$'dir.

$q = 0$ için çemberler $m = -\omega$'ya büzülür, çünkü $L^2$'deki $e^{-\omega x}$ çözümü, $\omega = \frac{1 - i}{\sqrt 2}$ olmak üzere, $\theta - \omega \varphi$'dir. $q = -x^4$ için yarıçap, $0.2$ yakınında pozitif bir limite yakınsar (@fig:sadj-weyl-circles).

::: figure fig:sadj-weyl-circles {fig=n12-sadj-weyl-circles width=0.95}
$z = i$ ve $u(0) = 0$ koşulu için $\partial D_b$ Weyl çemberleri. Solda: $q = 0$ ve $b = 1.5, 2, 3$; çemberler $\frac{-1 + i}{\sqrt 2}$ noktasına büzülür, bu limit nokta durumudur. Sağda: $q = -x^4$ ve $b = 1.5, 2, 3, 6$; çemberler pozitif yarıçaplı bir çembere büzülür, bu limit çember durumudur.
:::

## Yarı doğru üzerinde öz-eşleniklik

$\alpha \in [0, \pi)$ için $H_\alpha = \tau$, sınırlı bir kümenin dışında sıfır olan ve $\cos\alpha \, u(0) - \sin\alpha \, u'(0) = 0$ koşulunu sağlayan $u \in C^2[0, \infty)$ fonksiyonları üzerinde tanımlansın. Böyle iki fonksiyon için $[v, u](0) = 0$'dır, çünkü $(u(0), u'(0))$ ve $(v(0), v'(0))$'ın ikisi de gerçek $(\sin\alpha, \cos\alpha)$ vektörünün katlarıdır. Demek ki büyük bir aralık üzerinde @eq:sadj-green, $H_\alpha$'nın simetrik olduğunu gösterir.

::: corollary cor:sadj-weyl-self-adjoint (Weyl limit nokta testi)
$H_\alpha$, ancak ve ancak $\tau$, $\infty$'da limit nokta durumundaysa esasen öz-eşleniktir. Limit çember durumunda $H_\alpha$'nın eksiklik indeksleri $(1, 1)$'dir ve öz-eşlenik genişlemeleri, $(0, 1)$ üzerindeki momentumlar gibi, bir çember oluşturur.
:::

::: proof
$v \in D(H_\alpha^*)$, $H_\alpha^* v = \pm i v$ olan bir vektör olsun. Sınırlı bir $(a, b) \subset (0, \infty)$ aralığı üzerinde $H_\alpha$, $C_c^\infty(a, b)$ üzerindeki $\tau$'yu içerir; bunun eşleniği, @ex:sadj-momentum-adjoint örneğindeki gibi $m = 2$ ile @lem:sadj-weak-derivative ve @prop:sadj-sum-product gereğince, $H^2(a, b)$ üzerindeki $\tau$'dur. Demek ki $v \in H^2(a, b)$'dir ve $v'' = (q \mp i) v$ süreklidir: $v$, $\tau v = \pm i v$'nin $[0, \infty)$ üzerinde klasik bir çözümüdür. $u \in D(H_\alpha)$ için @eq:sadj-green, $0 = \langle v, \tau u \rangle - \langle \tau v, u \rangle = [v, u](0) = \overline{v(0)} u'(0) - \overline{v'(0)} u(0)$ verir. $(u(0), u'(0)) = (\sin\alpha, \cos\alpha)$ olan bir $u$ ile bu, $v$'nin $0$'daki koşulu sağladığını söyler. Demek ki $v$, $\varphi(0) = \sin\alpha$ ve $\varphi'(0) = \cos\alpha$ olan $\varphi(\cdot, \pm i)$ çözümünün bir katıdır.

Tersine, $\varphi(\cdot, \pm i) \in L^2(0, \infty)$ ise aynı özdeşlik onun $\ker(H_\alpha^* \mp i)$'de olduğunu gösterir. Buradan, $\varphi(\cdot, \pm i) \in L^2(0, \infty)$ ise $n_\pm = 1$, aksi hâlde $n_\pm = 0$ çıkar. $\varphi(\cdot, -i) = \overline{\varphi(\cdot, i)}$ olduğundan $n_+ = n_-$'dir. @thm:sadj-weyl-alternative teoreminin ispatının sonu gereğince $\varphi(\cdot, i) \in L^2$ olması, ancak ve ancak limit çember durumunda geçerlidir. @cor:sadj-essential-criterion ispatı bitirir. Limit çember durumunda $K_+$'dan $K_-$ üzerine üniter dönüşümler bir çember oluşturur ve @thm:sadj-extensions gereğince genişlemeler de öyle.
:::

Limit çember durumunda bir parçacık sonsuza ulaşabilir ve geri dönmek için bir kurala ihtiyaç duyar. Alttan sınırlı bir potansiyel bunun olmasına hiçbir zaman izin vermez.

::: proposition prop:sadj-bounded-below (Alttan sınırlı potansiyeller)
Bir $C$ sabiti için $[0, \infty)$ üzerinde $q \ge -C$ ise $\tau$, $\infty$'da limit nokta durumundadır.
:::

İspat @exr:sadj-bounded-below alıştırmasıdır. $q = 0$ için, kompakt destekli ve $0$'da bir koşulu olan $C^2$ fonksiyonları üzerindeki $-\frac{d^2}{dx^2}$ esasen öz-eşleniktir.

## Kaçan bir parçacık

::: example ex:sadj-quartic ($-x^4$ potansiyeli)
$q(x) = -x^4$ olsun. $\tau u = 0$ denklemi olan $u'' = -x^4 u$'nun her gerçek çözümünün $O(1/x)$ olduğunu, dolayısıyla bütün çözümlerin $L^2(0, \infty)$'da ve $\tau$'nun limit çember durumunda olduğunu gösterelim. Şunu alalım:
$$ H = \frac{u'^2}{x^2} + x^2 u^2 + \frac{2 u u'}{x^3} = \Big( \frac{u'}{x} + \frac{u}{x^2} \Big)^2 + u^2 \Big( x^2 - \frac{1}{x^4} \Big) \qquad (x \ge 1) . $$
Türev alıp $u'' = -x^4 u$ kullanılınca $H' = -\frac{6 u u'}{x^4}$ dışındaki bütün terimler götürülür. $x \ge 2$ için ikinci biçim $u^2 \le \frac{2H}{x^2}$ verir. Bu biçim ayrıca $\big| \frac{u'}{x} + \frac{u}{x^2} \big| \le \sqrt{H}$ verir, dolayısıyla $\frac{|u'|}{x} \le \sqrt{H} + \frac{|u|}{x^2} \le 2 \sqrt{H}$ olur. Buradan $|H'| \le \frac{12 \sqrt 2 \, H}{x^4} \le \frac{17 H}{x^4}$ çıkar. Gronwall'ın akıl yürütmesi gereğince $x \ge 2$ için $H(x) \le H(2) e^{17 / 24}$'tür, dolayısıyla $u^2 \le \frac{2H}{x^2}$ integrallenebilirdir. Karmaşık bir çözümün gerçek ve sanal kısımları gerçek çözümlerdir.
:::

Klasik olarak, Hamilton fonksiyonu $p^2 + q(x)$ olan, $E \ge 0$ enerjili bir parçacık $x' = 2 \sqrt{E + x^4}$ ile hareket eder, dolayısıyla $x = 1$'den $\infty$'a en çok $\int_1^\infty \frac{dx}{2 x^2} = \frac{1}{2}$ sürede ulaşır (@fig:sadj-escape). $\infty$'daki bir sınır koşulu, kuantum parçacığının nasıl geri döndüğünü söyler.

::: figure fig:sadj-escape {fig=n12-sadj-escape width=0.85}
$x = 1$'den $0$ enerjisiyle klasik hareket. $-x^4$ potansiyelinde parçacık $x(t) = \frac{1}{1 - 2t}$ ile hareket eder ve sonsuza $t = \frac{1}{2}$'de (kesikli) ulaşır. $-x^2$ potansiyelinde $x(t) = e^{2t}$ ile hareket eder ve her anda sonlu bir yerdedir.
:::

## Ters kare potansiyeli

$q$, $(0, \infty)$ üzerinde sürekli olsun; $0$ yakınında sınırsız olabilir. O zaman $\tau u = z u$'nun her çözümü $L^2(0, 1)$'deyse $\tau$, $0$'da limit çember durumundadır ve @thm:sadj-weyl-alternative $0$'da da geçerlidir: 1. maddenin ispatı $c \to \infty$ yerine $c \to 0$ ile yürür.

::: proposition prop:sadj-inverse-square (Ters kare potansiyeli)
$c$ gerçek olmak üzere $(0, \infty)$ üzerinde $q(x) = \frac{c}{x^2}$ olsun. O zaman $\tau$, ancak ve ancak $c \ge \frac{3}{4}$ ise $0$'da limit nokta durumundadır.
:::

İspat @exr:sadj-inverse-square alıştırmasıdır. $\tau u = 0$ denkleminin, $a(a - 1) = c$ olan $x^a$ çözümleri vardır, yani şu geçerlidir:
$$ a_\pm = \frac{1}{2} \pm \sqrt{\frac{1}{4} + c} , $$ {#eq:sadj-inverse-square-exponents}
ve $x^a \in L^2(0, 1)$ olması, ancak ve ancak $a > -\frac{1}{2}$ ise geçerlidir. $a_+ \ge \frac{1}{2}$ üssü her zaman iyidir ve $a_- > -\frac{1}{2}$, $c < \frac{3}{4}$ demektir (@fig:sadj-inverse-square).

::: figure fig:sadj-inverse-square {fig=n12-sadj-inverse-square width=0.85}
$-u'' + \frac{c}{x^2} u = 0$'ın $x^a$ çözümlerinin $a_\pm = \frac{1}{2} \pm \sqrt{\frac{1}{4} + c}$ üsleri, $c \ge -\frac{1}{4}$'e karşı. $x^a$ çözümü, kesikli $a = -\frac{1}{2}$ doğrusunun üstünde (boyalı) $0$ yakınında karesi integrallenebilirdir. Alt dal boyalı bölgeden $c = \frac{3}{4}$'te çıkar; noktalar $c = 0$, $\frac{3}{4}$ ve $2$'yi işaretliyor.
:::

::: check chk:sadj-weyl
1. $q = 0$, $z = i$, $\alpha = 0$ ve $m = \frac{-1 + i}{\sqrt 2}$ için @eq:sadj-weyl-identity özdeşliğini $b \to \infty$ alarak kontrol edin.
2. $c = -\frac{3}{16}$ için $a_\pm$ üslerini bulun ve $0$'daki duruma karar verin.
:::
