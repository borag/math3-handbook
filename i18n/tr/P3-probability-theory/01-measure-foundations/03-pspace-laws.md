---
title: Rastgele elemanlar ve dağılımları
source: content/P3-probability-theory/01-measure-foundations/03-pspace-laws.md
source_hash: "1cfc90b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:pspace-three-models kısmında atışların bütün dizisi tek bir nesneydi: $\{0, 1\}^{\mathbb{N}}$ uzayının bir noktası. Cilt, bu türden başka nesnelere de ihtiyaç duyar. $S_0 = 0$, $S_k = \xi'_1 + \cdots + \xi'_k$ ve $\xi'_i = 2 \xi_i - 1 = \pm 1$ adımlarıyla bir basit rastgele yürüyüş alın. $k = 0, \ldots, n$ için $(k/n, S_k/\sqrt{n})$ noktalarını doğru parçalarıyla birleştirin. Sonuç, $[0, 1]$ üzerinde rastgele bir sürekli fonksiyondur. Bölüm 13, bu fonksiyonun $n \to \infty$ iken dağılımını sorar ve cevap Brown hareketidir. “Yolun $1$ düzeyinin altında kalma olasılığı nedir?” gibi bir soru, sürekli fonksiyonların $C[0, 1]$ uzayında değer alan tek bir rastgele nesne hakkında bir sorudur. Bu kısım, böyle nesnelere bir ad ve bir dağılım verir.

## Rastgele elemanlar

::: definition def:pspace-random-element (Rastgele eleman)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı ve $(E, \mathcal{E})$ bir ölçülebilir uzay olsun. $E$'nin bir **rastgele eleman**ı (random element), her $B \in \mathcal{E}$ için $X^{-1}(B) \in \mathcal{F}$ olan bir $X \colon \Omega \to E$ dönüşümüdür.
:::

Bir rastgele değişken, Borel kümeleriyle birlikte $\mathbb{R}$'nin bir rastgele elemanıdır (P1, @def:random-variable). Bir rastgele vektör, Borel kümeleriyle birlikte $\mathbb{R}^n$'nin bir rastgele elemanıdır. Bir rastgele dizi, çarpım σ-cebiriyle birlikte $\mathbb{R}^{\mathbb{N}}$'nin bir rastgele elemanıdır. Bu σ-cebir, $k \ge 1$ ve $B$ Borel olmak üzere $\{ x : x_k \in B \}$ kümelerinin ürettiği σ-cebirdir. Bir rastgele fonksiyon, $\| x \|_\infty = \sup_t |x(t)|$ [[uniform-norm|düzgün normunun]] Borel kümeleriyle birlikte $C[0, 1]$'in bir rastgele elemanıdır. Tanım, $\mathcal{E}$'nin her kümesi için bir koşul ister, ama koşulu bir üreteç üzerinde kontrol etmek yeter.

::: proposition prop:pspace-measurable-generator (Bir üreteç üzerinde ölçülebilirlik)
$E$'nin alt kümelerinden oluşan bir $\mathcal{C}$ ailesi için $\mathcal{E} = \sigma(\mathcal{C})$ olsun. Bir $X \colon \Omega \to E$ dönüşümü, ancak ve ancak her $C \in \mathcal{C}$ için $X^{-1}(C) \in \mathcal{F}$ ise $E$'nin bir rastgele elemanıdır.
:::

::: proof
Bir yön açıktır. Öbür yön için $\mathcal{G} = \{ B \subseteq E : X^{-1}(B) \in \mathcal{F} \}$ olsun. Ters görüntüler tümleyenleri ve sayılabilir birleşimleri korur: $X^{-1}(B^c) = X^{-1}(B)^c$ ve $X^{-1}(\bigcup B_k) = \bigcup X^{-1}(B_k)$. Dolayısıyla $\mathcal{G}$ bir σ-cebirdir. Varsayım gereği $\mathcal{C}$'yi içerir, bu yüzden $\sigma(\mathcal{C}) = \mathcal{E}$'yi de içerir.
:::

İspatın yöntemi “iyi kümeler ilkesi”dir: özelliği taşıyan kümeleri toplayın, bunların bir σ-cebir oluşturduğunu gösterin ve bir üretecin bu özelliği taşıdığını gösterin. P1, @prop:rv-halflines yarı doğrular durumuydu. Önermenin sık geri dönen üç kullanımı vardır.

::: example ex:pspace-coordinates (Koordinatlarıyla diziler ve vektörler)
$\Omega$'dan $\mathbb{R}^{\mathbb{N}}$'ye giden bir $X = (X_1, X_2, \ldots)$ dönüşümü, ancak ve ancak her $X_k$ bir rastgele değişkense bir rastgele dizidir. $\{ x : x_k \in B \}$ kümeleri çarpım σ-cebirini üretir ve böyle bir kümenin ters görüntüsü $\{ X_k \in B \}$'dir. Aynı biçimde, $\mathbb{R}^n$'nin Borel kümeleri $B_1 \times \cdots \times B_n$ çarpımlarıyla üretildiği için (N6, Kısım 7.1), $X = (X_1, \ldots, X_n)$, ancak ve ancak her $X_k$ bir rastgele değişkense bir rastgele vektördür. @sec:pspace-three-models kısmındaki $D$ basamak dönüşümü, her $d_k$ basamağı bir rastgele değişken olduğu için $\{0, 1\}^{\mathbb{N}}$'nin bir rastgele elemanıdır.
:::

::: example ex:pspace-random-function (Değerleriyle rastgele fonksiyonlar)
$X \colon \Omega \to C[0, 1]$ olsun ve $t$ anındaki değer için $X_t(\omega) = X(\omega)(t)$ yazın. O zaman $X$, ancak ve ancak her $X_t$ bir rastgele değişkense bir rastgele fonksiyondur.

$X$ bir rastgele fonksiyonsa, $X_t$, $X$ ile $x \mapsto x(t)$ dönüşümünün bileşkesidir. Bu dönüşüm $C[0, 1]$ üzerinde süreklidir, dolayısıyla Borel'dir. Tersine, her $X_t$'nin bir rastgele değişken olduğunu varsayın. $C[0, 1]$'in bir kapalı yuvarı şöyle yazılır:
$$ \{ x : \| x - y \|_\infty \le r \} = \bigcap_{t \in \mathbb{Q} \cap [0, 1]} \{ x : |x(t) - y(t)| \le r \} , $$
Bunun nedeni, sürekli bir fonksiyonun rasyonel noktalardaki değerleriyle belirlenmesidir. Bu yüzden yuvarın ters görüntüsü, $\{ |X_t - y(t)| \le r \}$ olaylarının sayılabilir bir kesişimidir ve bir olaydır. Bir açık yuvar, aynı merkezli ve $r - \frac1k$ yarıçaplı kapalı yuvarların birleşimidir. $C[0, 1]$ uzayı [[separable-space|ayrılabilir]] bir uzaydır, çünkü köşeleri rasyonel koordinatlı olan kırık çizgiler onda yoğundur. Bu yüzden her açık küme sayılabilir sayıda açık yuvarın birleşimidir ve açık yuvarlar Borel kümelerini üretir. @prop:pspace-measurable-generator ispatı tamamlar.

Demek ki açılış paragrafındaki rastgele yürüyüş yolu bir rastgele fonksiyondur. $t$ anındaki değeri, $S_k$'lerden ikisinin doğrusal bir fonksiyonudur ve bir rastgele değişkendir. Aynı argüman, Bölüm 13'teki sürekli yollu bütün süreçler için geçerlidir.
:::

::: example ex:pspace-limits (Rastgele değişkenlerin limitleri)
$X_1, X_2, \ldots$ rastgele değişkenler olsun. O zaman $\sup_n X_n$, $\inf_n X_n$, $\limsup_n X_n$ ve $\liminf_n X_n$, $[-\infty, \infty]$'un rastgele elemanlarıdır ve $X_n$'nin yakınsadığı küme bir olaydır.

Supremum için $\{ \sup_n X_n \le x \} = \bigcap_n \{ X_n \le x \}$ her $x$ için bir olaydır ve $[-\infty, x]$ yarı doğruları $[-\infty, \infty]$'un Borel kümelerini üretir. İnfimum $-\sup_n (-X_n)$'dir ve $\limsup_n X_n = \inf_m \sup_{n \ge m} X_n$'dir. Dizi, $\mathbb{R}$ içinde ancak ve ancak $\liminf_n X_n = \limsup_n X_n$ ve ikisi sonlu ise yakınsar. Bu küme, $[-\infty, \infty]^2$'nin bir rastgele vektörü altında köşegenin ters görüntüsüdür. Bölüm 4, bu örneği güçlü yasanın $\{ S_n / n \to \mu \}$ olayı için kullanır.
:::

## Bir rastgele elemanın dağılımı

::: definition def:pspace-law (Dağılım)
$(E, \mathcal{E})$'nin bir $X$ rastgele elemanının *dağılımı*, $\mathcal{E}$ üzerinde şöyle tanımlanan $\mu_X$ olasılığıdır:
$$ \mu_X(B) = \mathbb{P}(X \in B) = \mathbb{P}\big( X^{-1}(B) \big) , \qquad B \in \mathcal{E} . $$ {#eq:pspace-law}
$E$'nin, belki farklı olasılık uzaylarında tanımlı iki rastgele elemanı $X$ ve $Y$ için $\mu_X = \mu_Y$ ise $X$ ile $Y$'ye *dağılımca eşit* denir ve $X \stackrel{d}{=} Y$ yazılır.
:::

N6'nın diliyle dağılım, $\mathbb{P} \circ X^{-1}$ görüntü ölçüsüdür (@prop:mfn-image-measure). $\mu_X$'in bir olasılık olması, @prop:pspace-three-models ispatındaki gibi, ters görüntülerin ayrık birleşimleri korumasından çıkar. Bir rastgele değişken için bu, P1, @def:distribution içindeki dağılımdır ve @thm:pspace-law-unique gereğince dağılım fonksiyonuyla belirlenir. Bir rastgele vektör için bu, ortak dağılım fonksiyonuyla belirlenen ortak dağılımdır.

Bir rastgele dizinin dağılımı, bütün $n$ değerleri için ilk $n$ teriminin dağılımlarıyla belirlenir. $\{ x : x_1 \in B_1, \ldots, x_n \in B_n \}$ kümeleri çarpım σ-cebirini üreten bir π-sistemi oluşturur ve olasılıkları $(X_1, \ldots, X_n)$'nin ortak dağılımlarıyla verilir. @thm:pspace-law-unique gereğince iki rastgele dizinin dağılımları ancak ve ancak sonlu boyutlu dağılımları aynıysa aynıdır. Aynı biçimde, @ex:pspace-random-function ve $\{ x : x(t_1) \in B_1, \ldots, x(t_n) \in B_n \}$ kümelerinden oluşan bir π-sistemi sayesinde, bir rastgele fonksiyonun dağılımı, sonlu sayıda andaki değerlerinin ortak dağılımlarıyla belirlenir. @exr:pspace-cylinder-sigma, ayrıntıları $\{0, 1\}^{\mathbb{N}}$ içinde ister. Bu sonlu boyutlu dağılımlar bir sürecin verisidir. Bölüm 3'te ifade edilen ve P4'te ispatlanan Kolmogorov genişleme teoremi, tutarlı sonlu boyutlu dağılımlardan bir rastgele dizi kurar.

::: example ex:pspace-law-first-head (İlk turanın dağılımı)
@sec:pspace-three-models kısmındaki her modelde, $T$ ilk turanın geldiği sıra olsun; hiç tura gelmezse $T = \infty$ olsun. O zaman $T$, bütün alt kümeleri olay olan $\{1, 2, \ldots\} \cup \{\infty\}$ kümesinin bir rastgele elemanıdır: $\{T = k\}$ bir silindirdir ve $\{T = \infty\}$, $C(0, \ldots, 0)$ silindirlerinin kesişimidir. Dağılımı geometrik dağılımdır: $\mu_T(\{k\}) = 2^{-k}$ ve $\mu_T(\{\infty\}) = 0$. İkili basamaklar modelinde ancak ve ancak $2^{-k} \le x < 2^{-k+1}$ ise $T(x) = k$ olur. İki $T$ değişkeni farklı uzaylar üzerindeki dönüşümlerdir ve dağılımca eşittirler. @ex:pspace-first-head-even içindeki olay, çift sayılar kümesi $B$ için $\{ T \in B \}$'dir ve olasılığı $\mu_T(B) = \frac13$ yalnızca dağılımın bir özelliğidir.
:::

Dağılım, olasılık uzayını unutur. $X$ hakkında kendi başına sorduğumuz her şey, yani $\{ X \in B \}$ olaylarının olasılıkları, ortalama ya da varyans, yalnızca $\mu_X$'e bağlıdır. Bu yüzden bir model, @sec:pspace-three-models kısmında olduğu gibi, aynı dağılımı veren başka bir modelle değiştirilebilir ve bir rastgele değişken hakkındaki bir teorem genellikle onun dağılımı hakkındaki bir teoremdir. Birkaç rastgele değişken söz konusuysa önemli olan ortak dağılımdır. $X$'in ve $Y$'nin dağılımları, P1, @pit:jd-marginals-not-enough içinde gösterildiği gibi, $X + Y$'nin dağılımını belirlemez.

Her dağılım için bir model vardır. $\mu$, $(E, \mathcal{E})$ üzerinde bir olasılıksa $\Omega = E$, $\mathcal{F} = \mathcal{E}$, $\mathbb{P} = \mu$ ve $X(\omega) = \omega$ alın. O zaman $X$, dağılımı $\mu$ olan bir rastgele elemandır ve bu, P1, @prop:rv-canonical içindeki kanonik modeldir. Bir atış dizisinin kanonik modeli, @sec:pspace-three-models içindeki çarpım modelidir ve Bölüm 12, Markov zincirlerini kanonik modelleri içinde kurar.

::: pitfall pit:pspace-measurable-target (Hedefin σ-cebiri önemlidir)
Bir rastgele eleman, hedefin verilen bir σ-cebirine göre ölçülebilirdir. Hedef $\{0, 1\}^{\mathbb{N}}$'nin bütün alt kümeleri olay olsaydı, $D$ basamak dönüşümü bir rastgele eleman olmazdı. $[0, 1)$'in, P1, Kısım 1.8 içindeki Vitali kümesi gibi, Borel olmayan bir $V$ alt kümesini alın. $D$ bire birdir, dolayısıyla $D^{-1}(D(V)) = V$ olur ve $D(V)$ kümesinin ters görüntüsü bir olay değildir. Hedefte daha büyük bir σ-cebir ölçülebilirliği zorlaştırır, daha küçük bir σ-cebir kolaylaştırır. Bu yüzden hedefin hangi σ-cebire sahip olduğunu her zaman söyleyin.
:::

::: check chk:pspace-laws
1. $X$ bir rastgele değişken olsun. @prop:pspace-measurable-generator ile $X^2$ ve $|X|$'in rastgele değişken olduğunu gösterin.
2. $U$, $[0, 1)$ üzerinde düzgün olsun, $2^{-k} \le x < 2^{-k+1}$ için $T(x) = k$ olsun ve $T(U)$ rastgele değişkenini düşünün. $\mathbb{P}(T(U) \ge 3)$ değerini bulun.
3. İki rastgele değişkenin dağılımı aynı. Olasılığı $1$ olan bir kümede eşit olmak zorunda mıdırlar?
:::
