---
title: Düz norm ve koboyut 1
source: content/N20-geometric-measure-theory/08-currents/08-curr-flat-norm.md
source_hash: "f839d69e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aralarındaki uzaklık küçük olan iki paralel tabaka her form için neredeyse eşittir, ama farklarının kütlesi iki alanın toplamıdır. Başka bir uzaklığa ihtiyacımız var. Bu kısımda bütün akımlar $\mathbb{R}^n$ üzerindedir ve kompakt desteklidir.

## Düz norm

::: definition def:curr-flat-norm (Düz norm)
$T \in \mathcal{D}_m(\mathbb{R}^n)$ kompakt destekli ve sonlu kütleli olsun. $T$'nin **düz norm**u (flat norm) şudur:
$$ \mathbf{F}(T) = \inf \big\{ \mathbf{M}(A) + \mathbf{M}(B) : T = A + \partial B \big\} , $$ {#eq:curr-flat-norm}
burada infimum, sonlu kütleli ve kompakt destekli, $m$ boyutlu bütün $A$ akımları ve $m + 1$ boyutlu bütün $B$ akımları üzerinden alınır. Bir $T$ integral akımı için $\mathbf{F}_{\mathbb{Z}}(T)$ sayısı, $T = A + \partial B$ olan bütün $A$ ve $B$ integral akımları üzerinden alınan infimumdur.
:::

$T$'yi $B$ ile doldurup hacmin bedelini ödeyebiliriz ya da bir $A$ parçasını tutup onun alanının bedelini ödeyebiliriz. $B = 0$ seçimi $\mathbf{F}(T) \le \mathbf{M}(T)$ verir. $T$ integral akımsa $\mathbf{F}(T) \le \mathbf{F}_{\mathbb{Z}}(T) \le \mathbf{M}(T)$ olur. Her iki sayı da üçgen eşitsizliğini sağlar. $T$ normal ise $\partial B = T - A$ ve $\partial A = \partial T$ sonlu kütlelidir, bu yüzden $A$ ve $B$ normaldir.

$T = A + \partial B$ ve $\omega \in \mathcal{D}^m(\mathbb{R}^n)$ için $T(\omega) = A(\omega) + B(d\omega)$ olur. Böylece şunu elde ederiz:
$$ |T(\omega)| \le \mathbf{F}(T) \, \max \big( \sup \lVert \omega \rVert, \ \sup \lVert d\omega \rVert \big) . $$ {#eq:curr-flat-bound}
Bundan iki sonuç çıkar. $\mathbf{F}(T) = 0$ ise $T = 0$ olur, dolayısıyla $\mathbf{F}$, sonlu kütleli ve kompakt destekli akımlar üzerinde bir normdur. $\mathbf{F}(T_j - T) \to 0$ ise $T_j \to T$ zayıf yakınsar. $\sup \lVert \omega \rVert \le 1$ ve $\sup \lVert d\omega \rVert \le 1$ olan bir form $\mathbf{F}(T)$ için bir alt sınır da ispatlar ve @exr:curr-flat-duality bu sınırların keskin olduğunu söyler. Bölüm 9, sabit bir yuvardaki, $\mathbf{M}(T_j) + \mathbf{M}(\partial T_j)$ toplamı sınırlı olan integral akımlar için karşıtını ispatlar: bu durumda zayıf yakınsama $\mathbf{F}_{\mathbb{Z}}(T_j - T) \to 0$ olmasını gerektirir. Sınır süreklidir, çünkü $T = A + \partial B$ için $\partial T = \partial A$ olması, normal $T$ için $\mathbf{F}(\partial T) \le \mathbf{M}(A)$ verir, dolayısıyla $\mathbf{F}(\partial T) \le \mathbf{F}(T)$ olur.

@fig:curr-opening içindeki $k$ çember için diskler bir dolgudur, bu yüzden çemberlerin toplamının düz normu en çok $\frac{\pi}{k}$ olur. Dokunaçlar için dolgunun hacmi $\frac{\pi}{k^3}$ olur.

::: example ex:curr-parallel (İki paralel doğru parçası)
$h > 0$ olmak üzere $T = [\![(0, 0), (1, 0)]\!] - [\![(0, h), (1, h)]\!]$ olsun. Her şeyi tutun: bedel $2$ olur. Ya da $B$, doğru parçalarının arasındaki dikdörtgen olsun. O zaman $A$ iki kısa kenardan oluşur (@fig:curr-flat) ve bedel $h + 2h$ olur. Böylece $\mathbf{F}_{\mathbb{Z}}(T) \le \min(2, 3h)$ olur, oysa her $h$ için $\mathbf{M}(T) = 2$ olur.

$3h$ sayısı kesin değer değildir. $h < 1$ için her kısa kenarın yerine, yarıçapı $1$ olan bir çemberin dikdörtgenin içine doğru bükülen bir yayını koyun. Bir yayın açısı $\varphi = 2 \arcsin \frac h2$ olur. İki yayın uzunluğu $2\varphi$ olur ve $B$'nin alanı $\varphi - \sin \varphi$ kadar azalır. Bedel $h + \varphi + \sin \varphi$ olur. $h = \frac12$ için bu $1.489$ eder, yani $3h = 1.5$ değerinden küçüktür.
:::

::: figure fig:curr-flat {fig=n20-curr-flat width=0.95}
(a) Zıt yönlü iki paralel doğru parçası. $B$ dikdörtgendir, $A$ ise kısa kenarların ikilisidir. (b) Aynısı, yarıçapı $1$ olan yaylarla.
:::

## Koboyut 1

::: theorem thm:curr-codim-one (Koboyutu 1 olan integral akımlar) {lean="none: Mathlib has no currents and no sets of finite perimeter"}
$n \ge 2$ olsun ve $T \in \mathcal{D}_{n-1}(\mathbb{R}^n)$, $\partial T = 0$ olan bir integral akım olsun. O zaman kompakt destekli, değerleri $\mathbb{Z}$ içinde olan ve $T = \partial \big( [\![\mathbb{R}^n]\!] \llcorner u \big)$ eşitliğini sağlayan yalnız bir $u \in BV(\mathbb{R}^n)$ vardır. $j \in \mathbb{Z}$ için $E_j = \{u \ge j\}$ olsun. Bu kümeler iç içedir, yerel sonlu çevrelidir ve şunlar geçerlidir:
$$ T = \sum_{j \in \mathbb{Z}} \partial [\![E_j]\!] , \qquad \lVert T \rVert = \sum_{j \in \mathbb{Z}} |D\mathbf{1}_{E_j}| , \qquad \mathbf{M}(T) = \sum_{j \in \mathbb{Z}} P(E_j) . $$ {#eq:curr-layers}
:::

::: proof
*Fonksiyon.* $S = C_0(T)$ konisi, $\partial S = T$ olan bir integral akımdır (@cor:curr-integral-cone). Boyutu $n$'dir, bu yüzden @thm:curr-top-dimension gereğince $u \in BV(\mathbb{R}^n)$ olmak üzere $S = [\![\mathbb{R}^n]\!] \llcorner u$ olur. $S$ doğrultulabilir olduğundan, kümesi üzerinde $u = \pm \theta$, dışında $u = 0$ olur, bu yüzden $u$ tam sayı değerler alır ve kompakt desteklidir. $u'$ böyle başka bir fonksiyon ise $\partial([\![\mathbb{R}^n]\!] \llcorner (u - u')) = 0$ olur. @cor:curr-constancy gereğince $u - u'$ sabittir ve destekler kompakt olduğu için bu sabit $0$'dır.

*Katmanlar.* Her noktada $u = \sum_{j \ge 1} \mathbf{1}_{E_j} - \sum_{j \le 0} (1 - \mathbf{1}_{E_j})$ olur ve $u \in L^1(\mathbb{R}^n)$ olduğu için toplamlar $L^1$ içinde yakınsar. $[\![\mathbb{R}^n]\!]$ akımının sınırı $0$'dır, bu yüzden $-\partial([\![\mathbb{R}^n]\!] \llcorner (1 - \mathbf{1}_{E_j})) = \partial [\![E_j]\!]$ olur. Bu, @eq:curr-layers içindeki ilk formülü verir.

*Kütle.* @thm:curr-top-dimension gereğince $\lVert T \rVert = |Du|$ olur. $j - 1 \le t < j$ için $\{u > t\} = E_j$ olur. Böylece @thm:fper-coarea ile verilen koalan formülü, her $B$ Borel kümesi için şunu söyler:
$$ |Du|(B) = \int_{-\infty}^\infty |D\mathbf{1}_{\{u > t\}}|(B) \, dt = \sum_{j \in \mathbb{Z}} |D\mathbf{1}_{E_j}|(B) . $$
$B = \mathbb{R}^n$ için bu, kütle formülüdür. Toplam sonludur, bu yüzden her $E_j$ sonlu çevrelidir.
:::

Demek ki sınırları üst üste gelebilse de katmanlar birbirini götürmez. Düzlemdeki kapalı bir eğri için $u$ dolanım sayısıdır (@fig:curr-codim-one).

::: figure fig:curr-codim-one {fig=n20-curr-codim-one width=0.95}
(a) İçinde küçük bir ilmek olan kapalı bir eğri. Dolanım sayısı ilmeklerin arasında $1$, küçük ilmeğin içinde $2$'dir. (b) $E_1$ ve $E_2$ kümeleri.
:::

Düz norm da fonksiyonlarla ilgili bir probleme dönüşür. $T$ teoremdeki gibi olsun. $B = [\![\mathbb{R}^n]\!] \llcorner v$ olmak üzere $T = A + \partial B$ ise bedel $|D(u - v)|(\mathbb{R}^n) + \int |v| \, dx$ olur. Böylece $\mathbf{F}(T)$, bu toplamın kompakt destekli $v \in BV(\mathbb{R}^n)$ fonksiyonları üzerinden alınan infimumudur.

::: check chk:curr-flat-norm
1. Yarıçapı $r$ olan bir $D$ diski için $\mathbf{F}_{\mathbb{Z}}(\partial [\![D]\!]) \le \min(\pi r^2, 2 \pi r)$ olduğunu gösterin. Hangi $r$ değerleri için disk daha iyi seçimdir?
2. Bir $S$ çemberi için $T_j = [\![S]\!] - [\![S + \frac1j e_1]\!]$ olsun. $\mathbf{F}(T_j) \to 0$ olduğunu gösterin. $\lim \mathbf{M}(T_j)$ nedir?
3. Düzlemdeki kapalı bir eğri bir $p$ noktasının çevresinde bir kez, bir $q$ noktasının çevresinde $-1$ kez dolanıyor. $p$ ve $q$, $E_0$, $E_1$ kümelerinden hangilerinin içindedir?
:::
