---
title: Bir problemin içinde başka bir problem
source: content/C7-combinatorial-optimization/01-graph-problems/07-gopt-transform.md
source_hash: "94aba868"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çevirin, çözün, geri çevirin

Bir yordam bir problemi çözer, sizin elinizde ise başka bir problem vardır. Sık sık örneğinizi çevirebilir, yordamı çalıştırabilir ve cevabını geri çevirebilirsiniz. D12, bir problemin zor olduğunu ispatlamak için [[polynomial-time-reduction|indirgemeler]] kullandı (@def:npc-reduction). Burada onları problem çözmek için kullanırız, dolayısıyla çözümler için geri dönüş yoluna da ihtiyacımız vardır.

## En büyük ağırlıklı eşlemeler

Eşlemeler hakkındaki iki soru farklı görünür. Birincisi, köşeleri serbest bırakabilen, toplam ağırlığı en büyük bir eşleme ister. İkincisi, maliyeti en küçük bir mükemmel eşleme ister.

$xy = 5$, $yz = 4$ ve $xz = 3$ ağırlıklı bir $x, y, z$ üçgeniyle başlayın. Bir eşlemenin en çok bir ayrıtı vardır, dolayısıyla en büyük ağırlık 5'tir. 3 bir tek sayı olduğundan mükemmel eşleme yoktur. Mükemmel eşlemeler için bir yordam nasıl yardım edebilir? Üçgenin ikinci bir kopyası $x', y', z'$'yü alın ve her köşeyi kopyasıyla birleştirin. Serbest kalan $z$ köşesi artık $z'$ ile eşlenebilir ve $x'y'$, $xy$ ayrıtını kopyalar. Demek ki altı köşenin $xy$, $x'y'$, $zz'$ mükemmel eşlemesi vardır.

::: proposition prop:gopt-matching-transform (En büyük ağırlık ve mükemmel eşlemeler) {lean="none: Mathlib has no matchings with weights"}
1. $G$'nin $n$ köşesi ve $w(e)$ ağırlıklı $m$ ayrıtı olsun. $G_2$, $G$'nin iki kopyasından ve her $v$ köşesinden $v'$ kopyasına giden bir $vv'$ ayrıtından oluşsun. Birinci kopyanın bir $e$ ayrıtının maliyeti $-w(e)$, bütün öbür ayrıtların maliyeti 0'dır. O zaman $G_2$'nin $2n$ köşesi, $2m + n$ ayrıtı ve bir mükemmel eşlemesi vardır ve şu geçerlidir:
$$
\begin{aligned} & \min \{ \text{bir mükemmel eşlemenin maliyeti; çizge: } G_2 \} \\ & \qquad = - \max \{ w(M) : M \text{ bir eşlemedir; çizge: } G \} . \end{aligned}
$$
Optimal bir mükemmel eşlemenin birinci kopyadaki ayrıtları, $G$'nin en büyük ağırlıklı bir eşlemesini oluşturur.
2. $G$'nin $n$ köşesi ve $c(e)$ maliyetli ayrıtları olsun. $K = 1 + \sum_{e} \lvert c(e) \rvert$ olsun ve her ayrıta $K - c(e)$ ağırlığını verin. $M$ en büyük ağırlıklı bir eşleme olsun. $M$'nin $n / 2$ ayrıtı varsa bu, en küçük maliyetli bir mükemmel eşlemedir. Aksi hâlde $G$'nin mükemmel eşlemesi yoktur.
:::

::: proof
*Madde 1.* $vv'$ ayrıtları $G_2$'nin bir mükemmel eşlemesidir. $M$, $G$'nin bir eşlemesi olsun. Birinci kopyada $M$'yi, ikinci kopyada aynı ayrıtları ve $M$'nin serbest bıraktığı her $v$ köşesi için $vv'$ ayrıtını alın. Bu, $G_2$'nin maliyeti $-w(M)$ olan bir $N$ mükemmel eşlemesidir. Demek ki soldaki minimum en çok sağdaki sayıdır.

Şimdi $N$, $G_2$'nin herhangi bir mükemmel eşlemesi olsun. Birinci kopyadaki ayrıtları $G$'nin bir $M$ eşlemesini oluşturur. $N$'nin bütün öbür ayrıtlarının maliyeti sıfırdır, dolayısıyla $N$'nin maliyeti $-w(M)$'dir. Bu öbür eşitsizliği verir. Optimal bir $N$'nin optimal bir $M$ verdiğini de gösterir.

*Madde 2.* $M_1$ ve $M_2$ eşlemeler olsun ve $M_2$'nin $M_1$'den daha çok ayrıtı olsun. Bir eşlemenin yeni ağırlığı, ayrıt sayısının $K$ katı eksi maliyetidir. Demek ki $M_2$'nin ağırlığı eksi $M_1$'in ağırlığı en az şudur:
$$
K - c(M_2) + c(M_1) = K - c(M_2 \setminus M_1) + c(M_1 \setminus M_2) \ge K - \sum_{e} \lvert c(e) \rvert = 1 .
$$
Dolayısıyla en büyük ağırlıklı bir eşlemenin ayrıt sayısı olabilecek en büyük sayıdır. $G$'nin bir mükemmel eşlemesi varsa bu sayı $n/2$'dir. O zaman $M$ mükemmeldir ve hepsinin ağırlığı $K n / 2 - c$ olan mükemmel eşlemeler arasında maliyeti $c$ en küçük olandır. $G$'nin mükemmel eşlemesi yoksa $M$'nin $n/2$'den az ayrıtı vardır.
:::

Ağırlıklar ve maliyetler iki maddede de negatif olabilir ve $G$'nin paralel ayrıtları olabilir. $K$'nin büyüklüğü en çok, girdinin büyüklüğünün yaklaşık iki katıdır, dolayısıyla ikinci çeviri uzun sayılar oluşturmaz.

@sec:gopt-instance kısmındaki dört kasabanın çiftleri için maliyetlerin toplamı 34'tür, dolayısıyla $K = 35$'tir. AB, AC, AH, BC, BH ve CH için ağırlıklar 30, 29, 30, 30, 31 ve 26'dır. Ayrık iki çiftin en büyük ağırlığı $29 + 31 = 30 + 30 = 60 = 2 \cdot 35 - 10$'dur ve 10, @sec:gopt-instance kısmındaki en küçük maliyettir. Bölüm 5 iki problemden biri için bir algoritma verir, dolayısıyla ikisini de çözer.

## Bütün kasabalardan geçen yürüyüşler

Bir sürücü tur sorusunu başka türlü sorardı: yollar üzerinde aynı kasabada başlayıp biten ve her kasabayı en az bir kez ziyaret eden en kısa [[walk|yürüyüş]] hangisidir? Sürücü bir kasabadan iki kez geçebilir. @fig:gopt-closure içindeki sol ağda bu gereklidir. T kasabasının yalnızca bir yolu vardır, dolayısıyla yollar üzerinde bir tur yoktur.

::: figure fig:gopt-closure {fig=c7-gopt-closure width=0.95}
Sol: beş yolu olan beş kasaba ve yolların uzunlukları. Oklar, uzunluğu 15 olan ve QT yolunu iki kez kullanan P, Q, T, Q, R, S, P kapalı yürüyüşünü gösterir. Sağ: bu ağın metrik kapanışı. Her kasaba çiftinin, uzunluğu en kısa rotanınki olan bir ayrıtı vardır. Kalın ayrıtlar, uzunluğu yine 15 olan P, Q, T, R, S turudur.
:::

$G$, $c(e) \ge 0$ maliyetli bağlantılı bir çizge olsun. Bu **çizgenin metrik kapanışı** (metric closure of a graph), $G$'nin köşeleri üzerindeki [[complete-graph|tam çizge]]dir. Metrik kapanışta $uv$ ayrıtının maliyeti $d(u, v)$, yani $G$'de $u$'dan $v$'ye bir yolun en küçük maliyetidir.

Bu maliyetler $d(u, w) \le d(u, v) + d(v, w)$ [[triangle-inequality|üçgen eşitsizliği]]ni sağlar, çünkü $u$'dan $v$'ye bir yol ile $v$'den $w$'ye bir yol, $u$'dan $w$'ye bir yürüyüş verir. Bazı maliyetler 0 ise iki farklı köşenin uzaklığı 0 olabilir. Floyd ve Warshall algoritması bütün uzaklıkları $O(n^3)$ adımda hesaplar.

::: proposition prop:gopt-metric-closure (Kapalı yürüyüşler ve turlar) {lean="none: Mathlib has no metric closure of a weighted graph"}
$G$, $n \ge 3$ köşeli ve $c(e) \ge 0$ maliyetli bağlantılı bir çizge olsun.

1. $W$, $G$'de her köşeyi ziyaret eden bir kapalı yürüyüş olsun. İlk ziyaretlerin sırası metrik kapanışın bir turudur ve maliyeti en çok $W$'nin maliyetidir.
2. $C$, metrik kapanışın bir turu olsun. $C$'nin her $uv$ ayrıtının yerine, $G$'de $u$'dan $v$'ye $d(u, v)$ maliyetli bir yol koyun. Sonuç, $G$'de her köşeyi ziyaret eden bir kapalı yürüyüştür ve maliyeti $C$'ninkiyle aynıdır.

Demek ki $G$'nin bütün köşelerinden geçen bir kapalı yürüyüşün en küçük maliyeti, metrik kapanışın bir turunun en küçük maliyetine eşittir.
:::

::: proof
*Madde 1.* Köşeler, ilk ziyaretlerinin sırasıyla $v_1, \dots, v_n$ olsun; burada $W$, $v_1$'de başlar ve biter. Her köşe bu listede bir kez geçer, dolayısıyla $v_1, \dots, v_n, v_1$ bir turdur. $W$'yi ilk ziyaretlerde kesin. $v_i$'den $v_{i+1}$'e giden parça $G$'de bir yürüyüştür, $v_n$'den $v_1$'e dönen son parça da öyledir. Maliyetler negatif olmadığından $u$'dan $v$'ye bir yürüyüşün maliyeti en az $d(u, v)$'dir. Parçalar birlikte $W$'dir. $n$ eşitsizliği toplayın.

*Madde 2.* Yollar birbirine uyar, çünkü her biri kendinden öncekinin bittiği yerde başlar. Yürüyüş her köşeden geçer, çünkü tur geçer. Maliyeti uzaklıkların toplamıdır, bu da $C$'nin maliyetidir.

Turlar sonlu sayıdadır, dolayısıyla bir turun en küçük maliyeti $t$ vardır. Madde 2 gereğince bütün köşelerden geçen, maliyeti $t$ olan bir kapalı yürüyüş vardır. Madde 1 gereğince böyle hiçbir yürüyüşün maliyeti daha az değildir.
:::

@fig:gopt-closure içindeki ağda P, Q, T, Q, R, S, P yürüyüşünün ilk ziyaretlerinin sırası P, Q, T, R, S'dir. Tur, T, Q, R rotasının yerini tutan 3 maliyetli TR çiftini kullanır. Sekiz kasaba için en kısa A, B, C, F, G, D, E, H turu yalnızca yol olan çiftleri kullanır, dolayısıyla burada bir sürücünün bir kasabayı iki kez ziyaret etmesi gerekmez.

$c \ge 0$ koşulu gereklidir. Bir ayrıtın maliyeti negatifse bir yürüyüş o ayrıt boyunca istediği kadar çok gidip gelebilir ve en kısa yürüyüş yoktur. $G$ bağlantılı değilse bütün köşelerden geçen kapalı yürüyüş yoktur ve kapanışta sonsuz uzaklıklar olurdu.

Üçgen eşitsizliğini sağlayan turlar için bir yöntem artık her bağlantılı ağdaki kapalı yürüyüşler için bir yöntemdir ve Bölüm 12 bunu kullanır. Yürüyüşün kasabaların yalnızca bazılarını ziyaret etmesi gerekiyorsa metrik kapanışı alın ve yalnızca bu kasabaları tutun (@exr:gopt-some-towns).

::: pitfall pit:gopt-ratio-transform (Bir çeviri oranı yitirebilir)
@prop:gopt-matching-transform önermesinin 2. maddesi optimal çözümleri korur. Bir oranı korumaz. $K = 35$ örneğinde AB ile CH çiftlerinin ağırlığı 56'dır; bu, en büyük ağırlık olan 60'ın 0.93'ünden fazladır. Maliyetleri ise 10'a karşı 14'tür. Büyük sabit, maliyetlerin farkını gizler. Her çeviride, en iyiye yalnızca yakın olan çözümlere ne olduğunu kontrol edin.
:::

::: check chk:gopt-transform
1. Sekiz kasabası ve on iki yolu olan harita için $G_2$'nin kaç köşesi ve kaç ayrıtı vardır?
2. @prop:gopt-matching-transform önermesinin 2. maddesinde $G$, maliyetleri 1, 10 ve 1 olan üç ayrıtlı bir yol olsun, ama $K = 0$ alın. Hangi eşlemenin ağırlığı en büyüktür?
3. @fig:gopt-closure içindeki ağda S ile T'nin ve Q ile S'nin uzaklıklarını hesaplayın.
:::
