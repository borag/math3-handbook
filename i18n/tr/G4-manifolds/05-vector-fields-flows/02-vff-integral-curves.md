---
title: İntegral eğrileri
source: content/G4-manifolds/05-vector-fields-flows/02-vff-integral-curves.md
source_hash: "d26d2b23"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki bir alanın akış çizgisi, hızı kendi her noktasında alanın değeri olan bir eğridir (@def:flow-line). Aynı tanım bir manifold üzerinde de işler; bunun için @def:tgt-velocity ile verilen hız kullanılır.

::: definition def:vff-integral-curve (İntegral eğrisi)
$X$, $M$ üzerinde pürüzsüz bir vektör alanı olsun. Açık bir $J \subseteq \mathbb{R}$ aralığı üzerinde tanımlı ve şu koşulu sağlayan pürüzsüz bir $\gamma \colon J \to M$ eğrisine $X$'in bir **integral eğrisi** (integral curve) denir:
$$ \gamma'(t) = X_{\gamma(t)} \qquad \text{şu değerlerin her biri için: } t \in J . $$ {#eq:vff-integral-curve}
$0 \in J$ ise $\gamma(0)$ noktasına eğrinin başlangıç noktası denir.
:::

::: lean def:vff-integral-curve
:::

Bir $(U, (x^i))$ haritasında eğrinin koordinatlarını $\hat{\gamma}^i = x^i \circ \gamma$, alanın bileşenlerini ise $\varphi(U)$ üzerinde fonksiyonlar olarak $\hat{X}^i = X^i \circ \varphi^{-1}$ ile yazın. @def:tgt-velocity gereğince $\gamma'(t) = \sum_i (\hat{\gamma}^i)'(t) \, \partial/\partial x^i$ olur. Böylece eğri $U$ içinde kaldığı sürece @eq:vff-integral-curve, şu diferansiyel denklem sistemidir:
$$ (\hat{\gamma}^i)'(t) = \hat{X}^i\big( \hat{\gamma}^1(t), \dots, \hat{\gamma}^n(t) \big) , \qquad i = 1, \dots, n . $$ {#eq:vff-ode}
Başlangıç noktası $p$ olan bir integral eğrisi, N1'deki anlamda (@def:solution-ivp), @eq:vff-ode sisteminin $\hat{\gamma}(0) = \varphi(p)$ ile verilen başlangıç değer probleminin bir çözümüdür.

::: example ex:vff-latitude (Enlem çemberleri)
@ex:vff-sphere-rotation içindeki $Z = (-y, x, 0)$ dönme alanının integral eğrileri enlem çemberleridir. $S^2$ üzerinde $r \ge 0$ olmak üzere $p = (r\cos\alpha, r\sin\alpha, z_0)$ noktası için
$$ \gamma(t) = \big( r\cos(\alpha + t), \ r\sin(\alpha + t), \ z_0 \big) $$
eğrisi $S^2$ üzerindedir ve hızı $(-r\sin(\alpha + t), r\cos(\alpha + t), 0) = Z_{\gamma(t)}$'dir. $S^2$ içindeki bir eğri olarak hızı, @prop:sie-tangent-subspace gereğince, $\mathbb{R}^3$ içindeki hızına eşittir. Kutuplarda $r = 0$ olur ve integral eğrisi sabittir; bir alanın her sıfırında böyledir. @fig:vff-sphere-rotation içindeki resmin (a) paneli, alanı beş enlem çemberi boyunca çizer.
:::

::: figure fig:vff-sphere-rotation {fig=g4-vff-sphere-rotation width=1.0}
(a) $S^2$ üzerinde $(-y, x, 0)$ dönme alanı, beş enlem çemberi boyunca; bunlar alanın integral eğrileridir. Kutuplar alanın sıfırlarıdır. (b) Bu alanın $\pi/3$ anındaki akışı, kürenin küçük bir karesini enlem çemberleri boyunca taşır. Bu, $z$ ekseni etrafında $\pi/3$ kadar dönmedir.
:::

## Varlık ve teklik

N3'ün teoremleri @eq:vff-ode sisteminin çözümlerini verir. Bu teoremler $\mathbb{R}^n$'nin tamamında bir Lipschitz koşulu ister, bu yüzden önce alanı keseriz.

::: lemma lem:vff-cutoff (Bir alanı kesmek) {lean="none: this library has not stated it yet"}
$F \colon W \to \mathbb{R}^n$, açık bir $W \subseteq \mathbb{R}^n$ kümesi üzerinde pürüzsüz olsun ve $\bar{B}$, $W$ içinde kapalı bir yuvar olsun. $\bar{B}$ üzerinde $F$'ye eşit olan, $W$ içindeki kompakt bir kümenin dışında sıfır olan ve $\mathbb{R}^n$ üzerinde [[lipschitz-map|Lipschitz]] olan pürüzsüz bir $\tilde{F} \colon \mathbb{R}^n \to \mathbb{R}^n$ dönüşümü vardır.
:::

::: proof
Aynı merkezli, $W$ içinde daha büyük bir kapalı $\bar{B}'$ yuvarını ve $\bar{B}$ üzerinde $1$, $\bar{B}'$ dışında $0$ olan pürüzsüz bir $\beta$ fonksiyonunu alın; @lem:tgt-bump ispatındaki gibi. $W$ üzerinde $\tilde{F} = \beta F$, $W$ dışında $\tilde{F} = 0$ yazın. Türevi süreklidir ve $\bar{B}'$ dışında sıfırdır, dolayısıyla bir $L$ ile sınırlıdır. N2'deki ortalama değer eşitsizliğiyle $|\tilde{F}(\mathbf{x}) - \tilde{F}(\mathbf{y})| \le L |\mathbf{x} - \mathbf{y}|$ olur.
:::

::: theorem thm:vff-integral-curves (İntegral eğrileri)
$X$, $M$ üzerinde pürüzsüz bir vektör alanı olsun ve $p \in M$ olsun.

1. Bir $\varepsilon > 0$ ve $\gamma(0) = p$ olan bir $\gamma \colon (-\varepsilon, \varepsilon) \to M$ integral eğrisi vardır.
2. $X$'in bir anda çakışan iki integral eğrisi, tanım kümelerinin kesişiminde çakışır.
3. $\gamma_p(0) = p$ olan ve tanım kümesi $J_p$, $p$'den başlayan her integral eğrisinin tanım kümesini içeren tek bir $\gamma_p \colon J_p \to M$ integral eğrisi vardır. Böyle her eğri $\gamma_p$'nin bir kısıtlamasıdır.
:::

::: proof
1. $p$ noktasında bir $(U, \varphi)$ haritası ve $\varphi(U)$ içinde $\varphi(p)$ etrafında kapalı bir $\bar{B}$ yuvarı alın. $\hat{X} = (\hat{X}^1, \dots, \hat{X}^n)$ alanını @lem:vff-cutoff ile keserek $\bar{B}$ üzerinde $\hat{X}$'e eşit, Lipschitz bir $\tilde{X}$ elde edin. $[0, 1]$ üzerinde ve $t \mapsto -t$ değişken değiştirmesinden sonra $[-1, 0]$ üzerinde uygulanan @thm:cmap-picard-lindelof gereğince, $\mathbf{y}' = \tilde{X}(\mathbf{y})$, $\mathbf{y}(0) = \varphi(p)$ probleminin $[-1, 1]$ üzerinde bir çözümü vardır. Çözüm süreklidir, bu yüzden bir $\varepsilon > 0$ için $|t| < \varepsilon$ iken açık $B$ yuvarı içinde kalır. Orada @eq:vff-ode sistemini çözer. Çözüm $C^1$'dir, dolayısıyla $\hat{X}(\mathbf{y}(t))$ de $C^1$'dir, dolayısıyla $\mathbf{y}$ $C^2$'dir ve böyle devam eder: $\mathbf{y}$ pürüzsüzdür. $\gamma = \varphi^{-1} \circ \mathbf{y}$ eğrisi istediğimiz integral eğrisidir.
2. $\gamma_1$ ve $\gamma_2$, $J_1$ ve $J_2$ üzerinde $t_0$ anında çakışan integral eğrileri olsun. $S$, $\gamma_1(t) = \gamma_2(t)$ olan $t \in J_1 \cap J_2$ değerlerinin kümesi olsun. $S$, $t_0$'ı içerir. $M$ Hausdorff olduğu için $S$, $J_1 \cap J_2$ içinde kapalıdır. $S$ açıktır: $\gamma_1(t_1) = \gamma_2(t_1) = q$ ise $q$ noktasında bir harita ve 1. maddedeki gibi kesilmiş bir $\tilde{X}$ alanı alın. $t_1$ yakınında iki eğri de $\tilde{X} = \hat{X}$ olan yuvarda kalır, yani ikisi de $t_1$ anında aynı değeri alan birer $\mathbf{y}' = \tilde{X}(\mathbf{y})$ çözümüdür. @thm:cmap-picard-lindelof içindeki teklik, $t_1$ yakınında $\gamma_1 = \gamma_2$ verir. $J_1 \cap J_2$ aralığı bağlantılıdır, dolayısıyla $S = J_1 \cap J_2$ olur.
3. $J_p$, $p$'den başlayan tüm integral eğrilerinin tanım kümelerinin birleşimi olsun. $0$'ı içeren açık aralıkların birleşimi olduğu için $J_p$ açık bir aralıktır. $t \in J_p$ için, tanım kümesi $t$'yi içeren herhangi böyle bir $\gamma$ eğrisi ile $\gamma_p(t) = \gamma(t)$ yazın. 2. madde gereğince bu değer $\gamma$ seçimine bağlı değildir. Her $t$ yakınında $\gamma_p$ bir integral eğrisiyle çakışır, dolayısıyla $\gamma_p$ bir integral eğrisidir.
:::

::: lean thm:vff-integral-curves
:::

$\gamma_p$ eğrisine $X$'in $p$'den başlayan maksimal integral eğrisi (maximal integral curve) denir. Maksimal, eğrinin daha büyük bir aralık üzerinde bir integral eğrisine genişletilemeyeceği anlamına gelir. N2'de bir akış çizgisinin yalnızca $C^1$ sınıfından olması istenir, ama 1. maddedeki argümanla pürüzsüz bir alanın akış çizgileri pürüzsüzdür.

## Simit üzerinde doğrusal akışlar

Simit üzerinde sabit bir alanın integral eğrileri, açı haritalarında doğrulardır. @fig:vff-kronecker içindeki resimde görüldüğü gibi, davranışları eğime bağlıdır.

::: proposition prop:vff-kronecker (Kronecker akışları) {lean="none: this library has not stated it yet"}
$\alpha \in \mathbb{R}$ olsun ve @eq:smf-torus ile verilen $T^2$ simiti üzerinde $X = \partial/\partial u + \alpha \, \partial/\partial v$ alanını alın. $\mathbf{x}(u_0, v_0)$ noktasından geçen maksimal integral eğrisi şudur:
$$ \gamma(t) = \mathbf{x}(u_0 + t, \ v_0 + \alpha t) , \qquad t \in \mathbb{R} . $$ {#eq:vff-kronecker}

1. $\alpha = a/b$ ise ($a$ ve $b > 0$ tam sayılar), her $t$ için $\gamma(t + 2\pi b) = \gamma(t)$ olur ve $\gamma$'nın görüntüsü kapalı bir eğridir.
2. $\alpha$ irrasyonel ise $\gamma$ birebirdir ve görüntüsü $T^2$ içinde yoğundur.
:::

::: proof
$(u_0 + t, v_0 + \alpha t)$ noktasını içeren bir açı haritasında eğrinin koordinatları $u_0 + t$ ve $v_0 + \alpha t$'dir; türevleri $1$ ve $\alpha$, yani $X$'in bileşenleridir. Dolayısıyla $\gamma$ bir integral eğrisidir, tüm $\mathbb{R}$ üzerinde tanımlıdır ve maksimaldir.

1. $t + 2\pi b$ anında açılar $2\pi b$ ve $2\pi a$ kadar artmıştır ve $\mathbf{x}$ her açıda $2\pi$ periyotludur.
2. Dönel simit, $\mathbf{x}(u, v) \mapsto (e^{iu}, e^{iv})$ ile $S^1 \times S^1 \subseteq \mathbb{C}^2$ kümesine difeomorftur. Bu dönüşümle $\gamma(2\pi s)$, $(e^{iu_0} e^{2\pi i s}, e^{iv_0} e^{2\pi i \alpha s})$ olur. Bu, @prop:sie-dense-line içindeki yoğun doğrunun $(e^{iu_0}, e^{iv_0})$ sabit noktasıyla çarpılmış hâlidir. Sabit bir noktayla çarpma $S^1 \times S^1$ üzerinde bir homeomorfizmadır, dolayısıyla iki özelliği de korur.
:::

Bu türden bir akışa **Kronecker akışı** (Kronecker flow) ya da simit üzerinde doğrusal akış (linear flow on the torus) denir. $\alpha = 2/3$ için eğri, $u$ üç kez, $v$ iki kez dönünce kapanır. $\alpha = \sqrt{2}$ için eğri hiç kapanmaz ve $t$ büyürken simitin her noktasına yaklaşır.

::: figure fig:vff-kronecker {fig=g4-vff-kronecker width=1.0}
Yarıçapları $2$ ve $0.75$ olan simit üzerinde $\partial/\partial u + \alpha \, \partial/\partial v$ alanının integral eğrileri. (a) $\alpha = 2/3$, $0 \le t \le 6\pi$ için: eğri kapanır. (b) $\alpha = \sqrt{2}$, $0 \le t \le 60$ için: eğri kapanmaz ve turları yüzeye yayılır.
:::

## Kaçan eğriler

Bir integral eğrisi bütün zamanlar için tanımlı olmayabilir. $M = \mathbb{R}$ üzerinde $X = x^2 \, \partial/\partial x$ alanını alın. İntegral eğrileri $x' = x^2$ denklemini çözer. $x_0 \ne 0$ için $x(0) = x_0$ olan çözüm şudur:
$$ x(t) = \frac{x_0}{1 - x_0 t} , $$ {#eq:vff-escape}
çünkü türevi $x_0^2/(1 - x_0 t)^2 = x(t)^2$'dir. $x_0 > 0$ için çözüm $(-\infty, 1/x_0)$ üzerinde tanımlıdır ve $t \to 1/x_0$ iken $x(t)$ sonsuza ıraksar. O anın yakınında sınırsız olduğu için $1/x_0$'ın ötesine genişletilemez. $x_0 < 0$ için $(1/x_0, \infty)$ üzerinde tanımlıdır, $x_0 = 0$ için ise $\mathbb{R}$ üzerinde sabit eğridir. @fig:vff-escape içindeki resim bu eğrileri gösterir.

::: figure fig:vff-escape {fig=g4-vff-escape width=0.7}
$\mathbb{R}$ üzerinde $x^2 \, \partial/\partial x$ alanının $x(t) = x_0/(1 - x_0 t)$ maksimal integral eğrileri; $x_0 = -2, -1, -\frac12, 0, \frac12, 1, 2$ için. $x_0 > 0$ olan eğriler, kesikli çizgilerle gösterilen $t = 1/x_0$ anlarında sonsuza ulaşır. $x_0 < 0$ olan eğriler $t = 1/x_0 < 0$ anında $-\infty$'dan gelir ve $0$'a yakınsar.
:::

$x^2 \, \partial/\partial x$ alanı tüm $\mathbb{R}$ üzerinde pürüzsüzdür, ama o kadar hızlı büyür ki eğrileri her sınırlı kümeden sonlu zamanda çıkar. $\mathbb{R}$ manifoldu kompakt değildir ve @sec:vff-complete kısmı nedenin bu olduğunu gösterir.

::: check chk:vff-integral-curves
1. $\mathbb{R}^2$ üzerinde $\partial/\partial x + y \, \partial/\partial y$ alanının integral eğrilerini bulun.
2. $\alpha = -3/4$ iken @eq:vff-kronecker eğrisinin görüntüsü kapalı mıdır? Başlangıcına hangi zamandan sonra döner?
3. $\mathbb{R}$ üzerinde $x^2 \, \partial/\partial x$ alanının $x_0 = -1$ noktasından geçen maksimal integral eğrisini ve tanım kümesini bulun.
:::
