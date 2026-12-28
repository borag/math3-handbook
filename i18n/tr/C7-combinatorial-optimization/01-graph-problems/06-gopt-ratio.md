---
title: En iyiye ulaşılamadığında
source: content/C7-combinatorial-optimization/01-graph-problems/06-gopt-ratio.md
source_hash: "9dd95fa5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kasabalardaki nöbetçiler

Bir kasabadaki nöbetçi, orada biten bütün yolları gözetler. Her yolun gözetlenmesi gerekiyorsa kaç kasabaya nöbetçi gerekir? Bu, @fig:gopt-opening içindeki haritada en küçük büyüklükte bir [[vertex-cover|köşe örtüsü]] sorusudur. Okumayı sürdürmeden önce deneyin.

En küçük köşe örtüsü problemi NP-zordur (@cor:ckl-clique-cover). Bu yüzden büyük bir çizge için, en iyi cevabı veren hızlı bir algoritma beklemeyiz. Daha azını isteriz: ispatıyla birlikte, en iyiye yakın bir cevap.

Basit bir yöntem şudur. Bir yol alın, *iki* ucuna da birer nöbetçi koyun ve artık gözetlenen bütün yolları silin. Hiç yol kalmayana kadar bunu yineleyin. Haritada BE ile başlayın. O zaman AB, BC, BH, DE ve EH de gözetlenir. Sonra AC'yi alın; bu AH, CD ve CF'yi çıkarır. DG ve FG yolları kalır. FG'yi alın. Nöbetçiler A, B, C, E, F ve G'de durur. Bunlar altı nöbetçidir, en iyi cevap ise beştir.

Yöntem bir yol için iki kasaba alır, ama israf sınırlıdır. BE, AC ve FG yollarının ortak ucu yoktur, dolayısıyla her çözüm bunlar için üç farklı nöbetçi gerektirir. Biz bu sayının tam olarak iki katını kullandık.

## Oran

::: definition def:gopt-ratio (Bir algoritmanın oranı) {lean="none: Mathlib has no approximation algorithms"}
Örneklerinin maliyetleri negatif olmayan bir problem düşünün. Bir algoritma, olurlu kümesi olan her örnek için bir olurlu $F$ kümesi döndürsün.

Bir en küçükleme probleminde, böyle her örnek için $c(F) \le \rho \cdot \operatorname{opt}$ ise algoritmanın *oranı* $\rho \ge 1$'dir. Bir en büyükleme probleminde, böyle her örnek için $c(F) \ge \rho \cdot \operatorname{opt}$ ise oranı, $0 < \rho \le 1$ olmak üzere, $\rho$'dur.
:::

Oranı ispatlanmış polinom zamanlı bir algoritmaya *yaklaşım algoritması* denir. Bir oran ne söyler ve ne söylemez?

- *Her* örnek hakkında bir önermedir. Örneklerin çoğunda cevap orandan çok daha iyi olabilir.
- Kümelerden değil, maliyetlerden söz eder. Oranı 2 olan bir örtünün en küçük bir örtüyle ortak kasabası az olabilir.
- Yalnızca bir problem için geçerlidir. Bir köşe örtüsünün dışındaki kasabalar bir bağımsız küme oluşturur (@prop:npc-cover-independent). Haritada AH, BE, CF ve DG eşlemesi, örtü olarak sekiz kasabanın hepsini verir. Oran $\frac85$'tir ve bu, bir örtü için iyidir. Kalan bağımsız küme boştur, en büyüğünün ise üç kasabası vardır. Demek ki örtüler için bir oran, bağımsız kümeler için bir oran vermez.

Maliyetlerin negatif olmamasının bir nedeni vardır. Optimal değer negatifse $2 \operatorname{opt}$, $\operatorname{opt}$'tan küçüktür ve hiçbir cevabın oranı 2 değildir.

::: theorem thm:gopt-vertex-cover-two (Maksimal bir eşlemeden bir örtü) {lean="none: Math3/C7/Ch01GraphProblems.lean will state it with SimpleGraph.vertexCoverNum"}
$G$, $n$ köşeli ve $m$ ayrıtlı sonlu bir çizge ve $M$, $G$'nin hiçbir ayrıt eklenemeyen bir eşlemesi olsun. $M$'nin ayrıtlarının uçlarından oluşan $X$ kümesi bir köşe örtüsüdür ve şu geçerlidir:
$$
\lvert X \rvert = 2 \lvert M \rvert \le 2 \beta(G) .
$$
$M$'yi ayrıtlar üzerinden bir geçişte kuran bir algoritma $O(n + m)$ adım alır ve en küçük köşe örtüsü için oranı 2'dir.
:::

::: proof
$e$, $X$'te hiçbir ucu olmayan bir ayrıt olsun. O zaman $e$'nin $M$'nin hiçbir ayrıtıyla ortak ucu yoktur ve $M \cup \{e\}$ bir eşlemedir. Bu, $M$'nin seçimiyle çelişir. Demek ki her ayrıtın $X$'te bir ucu vardır. $M$'nin ayrıtlarının ortak ucu yoktur, dolayısıyla $\lvert X \rvert = 2 \lvert M \rvert$'dir. Her köşe örtüsü $M$'nin her ayrıtının bir ucunu içerir ve bu uçlar farklıdır. Demek ki $\lvert M \rvert \le \beta(G)$'dir; bu, @prop:match-weak-duality önermesidir.

Algoritma ayrıt listesinden bir kez geçer. İki ucu da işaretsizse ayrıtı alır ve iki ucu işaretler. İşaretler başlangıçta $n$ adıma mal olur, her ayrıt da sabit sayıda adıma mal olur. Sonunda hiçbir ayrıt eklenemez: her ayrıtın, algoritma ona baktığında işaretli bir ucu vardı ya da o anda oldu ve işaretler kalır.
:::

Hiçbir ispat bu algoritma için daha küçük bir oran veremez. Tek ayrıtlı çizgede algoritma iki köşe alır, oysa biri yeter. @exr:gopt-cover-tight alıştırmasında, köşe sayısı herhangi bir çift sayı olan ve eşleme nasıl seçilirse seçilsin oranın 2 olduğu çizgeler bulursunuz. @fig:gopt-cover haritayı gösterir; orada BE, AC, FG eşlemesi beşe karşı altı kasaba verir.

::: figure fig:gopt-cover {fig=c7-gopt-cover width=0.95}
Haritanın, dolu kareler olarak çizilmiş iki köşe örtüsü. Sol: kalın BE, AC ve FG yolları maksimal bir eşlemedir ve altı ucu bir örtüdür. Sağ: A, B, C, E ve G olmak üzere beş kasaba en küçük bir örtüdür.
:::

Başka bir düşünce, önce gözetlenmeyen yolu en çok olan kasabayı almaktır. @exr:gopt-greedy-cover alıştırmasında bu yöntemin hiçbir sabit oranı olmadığını gösterirsiniz. Her kasabanın bir maliyeti olduğunda nöbetçi çiftleri artık işe yaramaz, çünkü bir ayrıtın bir ucu pahalı, öbürü ucuz olabilir. Bölüm 10 bu durumu ele alır.

## Bilinmeyen bir sayı için bir sınır

İspatın, bütün ciltte geri dönen bir biçimi vardır. $\beta(G)$'yi hızlı hesaplayamayız, bu yüzden onu ve $\lvert X \rvert$'i üçüncü bir sayıyla, burada bir eşlemenin büyüklüğüyle karşılaştırırız. Bu sayı en çok $\beta(G)$'dir ve algoritmanın onunla bir ilişkisi vardır. Böyle sayıların yaygın bir kaynağı, daha çoğuna izin verdiği için daha kolay olan ikinci bir problemdir.

::: definition def:gopt-relaxation (Bir problemin gevşetmesi) {lean="none: Mathlib has no optimization problems with relaxations"}
$P$, $f(x)$'i bütün $x \in X$ üzerinden minimize etme problemi olsun. $X \subseteq Y$ ve her $x \in X$ için $g(x) \le f(x)$ olmak üzere, $g(x)$'i bütün $x \in Y$ üzerinden minimize etme problemine $P$'nin bir **gevşetme**si (relaxation) denir. $P$ bir en büyükleme problemiyse gevşetme, $X \subseteq Y$ ve her $x \in X$ için $g(x) \ge f(x)$ olmak üzere, $g$'yi $Y$ üzerinde maksimize eder.
:::

$x \in X$, $P$ için optimalse $x \in Y$'dir ve gevşetmenin en küçük değeri en çok $g(x) \le f(x)$'tir. Demek ki bir en küçükleme probleminin gevşetmesi optimal değer için bir alt sınır, bir en büyükleme probleminin gevşetmesi ise bir üst sınır verir. $X$ boşsa sınırlanacak bir şey yoktur. Gevşetmenin optimal bir $x$ çözümü $X$'te bulunuyor ve $g(x) = f(x)$ oluyorsa $x$, $P$ için optimaldir.

“Gevşetme” sözcüğünün, en kısa yol algoritmalarında başka bir anlamı vardır. Orada bir ayrıt gevşetilir (D12'deki [[edge-relaxation|ayrıt gevşetme]]) ve bu, bir uzaklığı iyileştirir. O, başka bir şeydir.

::: example ex:gopt-relaxations (Harita üzerinde iki gevşetme)
*Tur ve ağ.* $X$, sekiz kasabanın turlarının ailesi, $Y$ ise kasabaları bağlayan bütün çift kümelerinin ailesi olsun. Her tur kasabaları bağlar, dolayısıyla $X \subseteq Y$'dir ve maliyetler aynıdır. $Y$'deki en küçük maliyet 31'dir: aralarında yol olmayan bir çiftin yerine en kısa bir rotanın yolları konabilir, dolayısıyla çiftler yollardan daha iyi bir şey vermez. Demek ki her tur en az 31 km'dir. En kısa tur 38 km'dir. Küçük bir değişiklik daha fazlasını verir. Bir çifti çıkarılmış bir tur kasabaları hâlâ bağlar ve her çiftin maliyeti en az 4'tür, dolayısıyla her tur en az $31 + 4 = 35$ km'dir.

*Köşe örtüsü ve bir doğrusal program.* Her $v$ kasabasına bir $x_v$ sayısı verin; nöbetçi varsa $x_v = 1$, yoksa $x_v = 0$ olsun. Bir örtü, her $uv$ yolu için $x_u + x_v \ge 1$ olan, sıfırlardan ve birlerden oluşan bir vektördür. Şimdi bütün gerçek $x_v \ge 0$ sayılarına izin verin. Bu bir [[linear-program|doğrusal program]]dır:
$$
\min \sum_{v} x_v \quad \text{kısıtlar:} \quad x_u + x_v \ge 1 \ \text{her yol için: } uv, \quad x \ge 0 .
$$
Her kasaba için $x_v = \frac12$ olan vektörün değeri 4'tür. Hiçbir vektörün değeri daha küçük değildir: her kasabayı bir kez içeren AH, BE, CF ve DG yollarının dört eşitsizliğini toplayın. Demek ki gevşetmenin değeri 4'tür ve bu, bir örtüde en az dört kasaba olduğunu ispatlar.

En küçük örtüde beş kasaba vardır, dolayısıyla gevşetme değeri 1 farkla kaçırır. Dört nöbetçinin yeterli olduğunu varsayın. BEH üçgeni ikisini gerektirir, C, D, G, F döngüsü de öbür ikisini gerektirir. Demek ki A'da nöbetçi yoktur ve komşuları B, C ve H'de vardır. Döngünün C'de bir nöbetçisi vardır, dolayısıyla öbürü G'dedir. O zaman DE yolunu kimse gözetlemez.
:::

Gevşetmeyle bir ilişkisi olan algoritmanın optimumla da bir ilişkisi vardır. Bir en küçükleme probleminin, değeri $r$ olan bir gevşetmesi bulunduğunu ve algoritmanın her zaman $c(F) \le \rho r$ olan bir küme döndürdüğünü varsayın. O zaman $c(F) \le \rho r \le \rho \operatorname{opt}$ olur. Bir oran hakkında bir şey okuduğunuzda, iki eşitsizlikten hangisinin ispatlandığını sorun. Birincisi daha güçlüdür. Ayrıca $\operatorname{opt} \le \rho r$ olduğunu, yani gevşetmenin kendisinin de gerçek değerden hiçbir zaman çok uzak olmadığını söyler. Bölüm 10'da bir orana giden standart yol budur.

Bazı problemler için öyle bir sınır vardır ki, P ile NP eşit olmadıkça, polinom zamanlı hiçbir algoritmanın oranı o sınırın altında olamaz. Böyle ispatlar D14'e aittir ve Bölüm 10 sonuçlardan bazılarını ifade eder.

::: check chk:gopt-ratio
1. @thm:gopt-vertex-cover-two teoreminin algoritması 100 köşeli bir örtü döndürüyor. En küçük örtü hakkında ne bilirsiniz?
2. Çiftler sorusunun, bir kasabanın hiçbir çiftte olmayabildiği ya da birkaç çiftte olabildiği, ama çift sayısının $n / 2$ olduğu bir gevşetmesini verin. Haritadaki değeri nedir?
3. Negatif maliyetli bir problem için $\operatorname{opt}$'a göre bir oran neden işe yaramaz?
:::
