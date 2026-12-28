---
title: Yapılamayan ve ilk bir oran
source: content/C7-combinatorial-optimization/12-travelling-salesman/02-trsp-first.md
source_hash: "dd4d029b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dört kasaba ve kötü bir yol

Dört kasaba bir sırada duruyor. Maliyetler $AB = BC = CD = 1$, $AC = BD = 2$ ve büyük bir $M$ sayısı ile $AD = M$'dir. Üç tur vardır. ABCD'nin maliyeti $3 + M$, ACBD'nin maliyeti $5 + M$, ABDC'nin maliyeti ise $1 + 2 + 1 + 2 = 6$'dır. Şimdi A'dan başlayın ve her zaman en yakın yeni kasabaya gidin. B'ye, C'ye ve D'ye yürürsünüz ve sonra geriye yalnızca kötü yol kalır. Sonuç, 6'ya karşı $3 + M$'ye mal olur. $M = 6000$ için bu, bin kat fazladır.

Buradaki maliyetler tuhaftır. A'dan D'ye, B ve C üzerinden yalnızca 3'e mal olan bir gidiş vardır; öyleyse neden biri $M$ ödesin? Maliyetler [[triangle-inequality|üçgen eşitsizliğini]] sağlıyorsa bu olamaz: $M \le 3$'tür.

## Üçgen eşitsizliği olmadan

Kötü yol, kötü bir örnekten fazlasıdır. Bir oran vaat etmek isteyen her hızlı algoritmayı yok eder.

::: proposition prop:trsp-no-ratio (Bütün maliyetler için hiçbir oran yoktur) {lean="none: NP-hardness of concrete problems is not in Mathlib"}
$\rho$, her $n$ için bir $\rho(n) \ge 1$ tam sayısı veren ve $n$'ye göre polinom zamanda hesaplanabilen bir fonksiyon olsun, örneğin $\rho(n) = 2^n$. P $\neq$ NP ise, $n \ge 3$ köşeli her tam çizge ve $c \ge 0$ maliyetleri için, maliyeti en çok $\rho(n) \cdot \operatorname{opt}$ olan bir tur döndüren polinom zamanlı hiçbir algoritma yoktur.
:::

::: proof
Böyle bir algoritmanın var olduğunu varsayın. Onu, $n \ge 3$ köşeli bir $G$ çizgesinin bir [[hamiltonian-cycle|Hamilton döngüsü]] olup olmadığına karar vermek için kullanırız. Her köşe çiftine bir maliyet verin: çift $G$'nin bir ayrıtıysa 1, değilse $\rho(n) \, n + 1$. $\rho(n)$ sayısı polinom zamanda hesaplanır, dolayısıyla yalnızca polinom sayıda basamağı vardır ve örneğin büyüklüğü polinomdur.

$G$'nin bir Hamilton döngüsü varsa $\operatorname{opt} = n$'dir ve algoritma, maliyeti en çok $\rho(n) \, n$ olan bir tur döndürür. Bu tur hiçbir pahalı çift içermez, dolayısıyla bütün çiftleri $G$'nin ayrıtlarıdır. $G$'nin hiçbir Hamilton döngüsü yoksa her tur pahalı bir çift içerir. Bu yüzden algoritmayı çalıştırır ve turuna bakarız. $G$'nin bir Hamilton döngüsü ancak ve ancak tur yalnızca $G$'nin ayrıtlarını kullanıyorsa vardır. Bu, NP-tam bir probleme (@thm:ckl-hamiltonian, @prop:ckl-undirected) polinom zamanda karar verir ve o zaman P $=$ NP'dir.
:::

İspat, üçgen eşitsizliğini sağlayan maliyetler hakkında hiçbir şey söylemez. Orada 1 ve $\rho(n) \, n + 1$ maliyetleri birlikte bulunamaz. Bu yüzden artık bu eşitsizliği problemin bir kuralı olarak alıyoruz.

::: definition def:trsp-metric (Metrik gezgin satıcı problemi) {lean="none: Mathlib has no optimization problems over tours"}
Bir **metrik gezgin satıcı problemi** (metric travelling salesman problem) örneği, $n \ge 3$ elemanlı sonlu bir $V$ kümesinden ve her farklı eleman çifti için bir $c(uv) \ge 0$ maliyetinden oluşur ve şunu sağlar:
$$ c(uw) \le c(uv) + c(vw) \qquad \text{bütün farklı elemanlar için: } u, v, w \in V . $$ {#eq:trsp-triangle}
Bir *tur*, $V$ üzerindeki tam çizgede bütün köşeleri içeren bir döngüdür. Görev, $n$ ayrıtının maliyetlerinin toplamı olan $c(C)$ maliyeti en küçük olan bir $C$ turu bulmaktır. Bu en küçük maliyet $\operatorname{opt}$'tur.
:::

Maliyetler yöne bağlı değildir ve farklı elemanların maliyeti 0 olabilir. Elemanlar hikâyelerimizde kasabalar, ifadelerde köşelerdir. Karar biçimi hâlâ NP-tamdır, çünkü 1 ve 2 maliyetleri her zaman @eq:trsp-triangle eşitsizliğini sağlar ve bir çizgenin bir Hamilton döngüsü ancak ve ancak en az bir tur yalnızca maliyeti 1 olan çiftleri kullanıyorsa vardır.

Eksik yolları olan bir yol haritası sorun değildir. Çizge bağlantılıysa $c(uv)$ için $u$'dan $v$'ye en kısa bir gidişin uzunluğunu, yani [[metric-closure-of-a-graph|metrik kapanışı]] alın. O zaman @prop:gopt-metric-closure gereğince bir tur, yollar üzerinde aynı uzunlukta bir kapalı yürüyüşün yerini tutar. Bu yürüyüş bir kasabadan iki kez geçebilir; sürücümüz C'den H'ye giderken bunu yapar.

## Kestirmeler

Bir *kapalı yürüyüş*, köşelerin bir $w_1, w_2, \dots, w_k$ listesidir. Her birinden bir sonrakine ve $w_k$'den yeniden $w_1$'e gider. Bir köşeyi birçok kez ziyaret edebilir ve maliyeti $k$ adımın toplamıdır. $c(vv) = 0$ koyarız, dolayısıyla bir adım yerinde de durabilir. O zaman @eq:trsp-triangle, maliyetler negatif olmadığından, bütün $u, v, w$ için, bazıları eşit olsa da geçerlidir.

::: lemma lem:trsp-shortcut (Kestirmeler) {lean="none: the exercise exr:trsp-lean-shortcut proves the inequality for lists of points in Lean"}
$W$ bir kapalı yürüyüş ve $S$, $W$'nin ziyaret ettiği köşelerin boş olmayan bir kümesi olsun. $S$'nin köşelerini ilk ziyaretlerinin sırasıyla listeleyin. Bu liste boyunca kapalı yürüyüş en çok $c(W)$'ye mal olur.
:::

::: proof
$W$ listesindeki köşelerin $k$ sayısı üzerinde tümevarım kullanırız. $k = \lvert S \rvert$ ise $W$, $S$'nin her köşesini tam olarak bir kez ve başka hiçbir şeyi ziyaret etmez; istediğimiz liste $W$'dir. $k > \lvert S \rvert$ olsun. O zaman listenin bir $w_i$ öğesi ya $S$'nin dışındadır ya da $S$'nin bir köşesinin daha sonraki bir ziyaretidir. Onu listeden çıkarın. Liste bir çember olarak okunmak üzere, $u$, $w_i$'den önceki öğe ve $v$ ondan sonraki öğe olsun. $u$'dan $w_i$'ye ve $w_i$'den $v$'ye iki adımın yerine $u$'dan $v$'ye bir adım geçer ve $c(uv) \le c(u w_i) + c(w_i v)$'dir. Demek ki yeni yürüyüş en çok $c(W)$'ye mal olur. $k - 1$ öğesi vardır ve $S$'deki ilk ziyaretlerin sırası aynıdır. Tümevarım varsayımı gereğince liste boyunca yürüyüş en çok yeni yürüyüş kadara mal olur.
:::

$S = V$ için sonuç bir turdur. Programda kestirmeler kısa bir döngüdür.

```go file=examples/C7/tour/tour.go region=shortcut
var tour []int
for _, v := range walk {
    if !slices.Contains(tour, v) {
        tour = append(tour, v)
    }
}
return tour
```

## İki kat alınmış bir ağaç

Ayrıtlarından biri çıkarılmış bir tur bir kapsayan ağaçtır. Demek ki bir en ucuz kapsayan ağaç en çok bir tur kadara mal olur ve böyle bir ağacı hızlı bulabiliriz. Bir ağaçtan nasıl bir tur yaparız? Çevresinde yürüyün. Her ayrıtı her yönde bir kez kullanırsanız bütün köşeleri ziyaret eder ve geri dönersiniz.

::: theorem thm:trsp-double-tree (İki kat alınmış ağaç) {lean="none: Mathlib has no minimum spanning trees with costs"}
$T$, metrik gezgin satıcı probleminin bir örneğinin bir en ucuz kapsayan ağacı olsun. $T$'nin her ayrıtını iki kez alın, bu çoklu çizgenin bir Euler devresini izleyin ve kestirmeleri kullanın. Sonuç, maliyeti en çok şu olan bir turdur:
$$ 2 c(T) \le \Bigl( 2 - \frac 2n \Bigr) \operatorname{opt} . $$
Yöntem $O(n^2)$ adım gerektirir.
:::

::: proof
$T$'nin her ayrıtını iki kez içeren çoklu çizge bağlantılıdır ve her köşenin derecesi $T$'deki derecesinin iki katıdır, yani bir çift sayıdır. Demek ki @thm:euler-trail gereğince bir [[eulerian-circuit|Euler devresi]] vardır. Devre, bütün köşelerden geçen bir $W$ kapalı yürüyüşüdür ve $c(W) = 2 c(T)$'dir. @lem:trsp-shortcut gereğince kestirmeler, maliyeti en çok $2 c(T)$ olan bir tur verir.

$C$, maliyeti $\operatorname{opt}$ olan bir tur olsun. $C$'nin en pahalı ayrıtının maliyeti en az $\operatorname{opt} / n$ ortalaması kadardır. Bu ayrıt olmadan $C$, bütün köşelerden geçen bir yoldur ve bu bir kapsayan ağaçtır. Demek ki $c(T) \le (1 - \frac1n) \operatorname{opt}$'tur.

Prim algoritması (@alg:prim), $n$ köşeli bir tam çizge için $T$'yi $O(n^2)$ adımda bulur. Çoklu çizgenin $2n - 2$ ayrıtı vardır; ziyaret edilmiş köşeleri işaretlersek devre ve kestirmeler $O(n)$ adım gerektirir.
:::

::: example ex:trsp-double-map (Sekiz kasaba)
Haritanın bir en ucuz kapsayan ağacının yolları BE, BH, DE, DG, AB, BC ve CF'dir ve uzunluğu 31'dir. A'dan başlayarak çevresindeki yürüyüş şudur:
$$ A, B, E, D, G, D, E, B, H, B, C, F, C, B, A \qquad \text{toplam } 62 \text{ km} . $$
İlk ziyaretlerin sırası A, B, E, D, G, H, C, F'dir. Bu tur $5 + 4 + 4 + 4 + 12 + 9 + 5 + 11 = 54$ km'dir. @fig:trsp-double-tree üç adımı gösterir. Teoremin sınırı $(2 - \frac14) \cdot 38 = 66.5$'tir.
:::

::: figure fig:trsp-double-tree {fig=c7-trsp-double-tree width=0.98}
Sekiz kasaba. (a) 31 km'lik bir en ucuz kapsayan ağaç. (b) Ağaç boyunca, her yolu iki kez kullanan 62 km'lik kapalı yürüyüş. Sayılar adımlarının sırasını verir. (c) 54 km'lik A, B, E, D, G, H, C, F turu. Kesikli çizgiler, yürüyüşün iki ya da daha çok adımının yerine geçen çiftlerdir.
:::

2 sayısı bu yöntem için en iyisidir. @exr:trsp-double-tight alıştırmasında çemberi olan bir yıldız, turu en iyi turun neredeyse iki katı uzunluğunda yapar.

## İki basit kural

Sürücümüz *en yakın komşu* kuralını kullanır. Haritada sonuç başlangıca bağlıdır.

| Başlangıç | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Turun uzunluğu | 42 | 38 | 48 | 38 | 48 | 50 | 38 | 38 |

Dört başlangıç en kısa bir tur bulur. Ama kural sabit bir oran vermez. En kötü durumda turu, en iyi turdan $\log n$ gibi büyüyen bir çarpan kadar uzundur ve hiçbir zaman daha fazla değildir [@rosenkrantzstearnslewis1977]. Bunun nedeni son adımlardır. Kural bazı kasabaları geride bırakır ve sonunda onları toplamak zorunda kalır.

*En yakın ekleme* kuralı bir kasabayla başlar. Her zaman, şimdiki turun kasabalarına en yakın olan bir kasabayı alır ve onu, uzunluğun en az büyüdüğü yere koyar. A'dan başlayarak B, E, D, G, H, C ve F'yi alır ve tur 10, 18, 24, 32, 34, 40, 42 olarak büyür. Bu kuralın oranı 2'dir, çünkü turu en çok bir en ucuz kapsayan ağacın iki katına mal olur (@exr:trsp-insertion).

::: check chk:trsp-first
1. Dört kasabalı örnekte $M = 3$ olsun. Şimdi en iyi turlar hangileridir?
2. @prop:trsp-no-ratio önermesinin ispatı neden $\rho(n)$'nin yalnızca polinom sayıda basamağı olmasını gerektirir?
3. Bir kapalı yürüyüş kasabaları A, B, C, B, D, A, E sırasıyla ziyaret ediyor. Kestirmeler hangi turu verir? Hangi adımların yerine başkası geçer?
4. On kasabalı bir haritanın bir en ucuz kapsayan ağacı 90 km'dir. En kısa tur için bir alt ve bir üst sınır verin.
:::
