---
title: Potansiyeller
source: content/C7-combinatorial-optimization/03-paths-trees/02-spst-potentials.md
source_hash: "9e42de6e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Negatif maliyetli bir yayı olan küçük bir yönlü çizgede, maliyeti 3 olan $s \to a$, maliyeti $-2$ olan $a \to t$ ve maliyeti 2 olan $s \to t$ yayları var. $s$'den $t$'ye giden ve maliyeti 1'den küçük olan bir yürüyüş var mıdır? Köşelere $\pi(s) = 0$, $\pi(a) = 3$ ve $\pi(t) = 1$ sayılarını verin. Hiçbir yay sayıyı kendi maliyetinden fazla artırmaz: farklar 3, $-2$ ve 1'dir. Demek ki $s$'den $t$'ye giden hiçbir yürüyüşün maliyeti 1'den küçük değildir ve $s, a, t$ yürüyüşünün maliyeti tam olarak 1'dir.

## Olurlu potansiyeller

Bu bölümde bir $D = (V, A)$ yönlü çizgesi sonludur. İlmeklere ve paralel yaylara izin verilir. D12'nin kullandığımız olguları geçerli kalır. Paralel yaylardan yalnızca en ucuzu önemlidir. Maliyeti en az 0 olan bir ilmeğin rolü yoktur ve maliyeti negatif olan bir ilmek bir negatif döngüdür. Her $a$ yayının gerçek bir $c(a)$ maliyeti vardır. $v$'den $w$'ye giden bir yay, paralel yaylar varken de $a = (v, w)$ diye yazılır. Bir *yürüyüş* köşeleri ve yayları tekrarlayabilir ve maliyeti her yayı, yürüyüşün onu kullandığı kadar sayar. Bir *yol* hiçbir köşeyi tekrarlamaz. D12, maliyeti en küçük olan bir yürüyüşe en kısa yol der (@def:gra-shortest-weight). Biz de öyle yaparız ve bunun maliyetini, yani $s$'den $v$'ye *uzaklığı* $\delta(s, v)$ ile yazarız. Negatif döngü yoksa bir yürüyüşün döngülerini kesip çıkarabiliriz ve maliyet artmaz. Demek ki o zaman en kısa yollardan biri, sözcüğün dar anlamıyla bir yoldur.

::: definition def:spst-potential (Olurlu potansiyel)
$D = (V, A)$, $c$ gerçek maliyetleri olan bir yönlü çizge olsun. Aşağıdaki koşulu sağlayan bir $\pi : V \to \mathbb{R}$ fonksiyonuna $c$ için bir **olurlu potansiyel** (feasible potential) denir:
$$ \pi(w) - \pi(v) \le c(a) \quad \text{her yay için: } a = (v, w) . $$ {#eq:spst-potential}
$a = (v, w)$ yayının *indirgenmiş maliyeti* $c_\pi(a) = c(a) + \pi(v) - \pi(w)$ sayısıdır.
:::

Demek ki $\pi$ ancak ve ancak bütün indirgenmiş maliyetler negatif değilse olurludur. İndirgenmiş maliyeti 0 olan bir yay *sıkıdır*. Bir çizgenin her ayrıtının yerine aynı maliyetli iki yay, her yönde bir tane, konursa @eq:spst-potential koşulu, ipler için olan @eq:spst-strings koşulu olur.

$s$'den $t$'ye giden bir $P$ yürüyüşünün indirgenmiş maliyetleri teleskopik olarak toplanır: her iç köşe bir kez $+$ işaretiyle, bir kez $-$ işaretiyle görünür. Dolayısıyla
$$ c_\pi(P) = c(P) + \pi(s) - \pi(t) . $$ {#eq:spst-telescope}
Düzeltme yalnızca iki uca bağlıdır. Demek ki $c$ ile $c_\pi$'nin en kısa yolları aynıdır ve her döngünün maliyeti ikisi için de aynıdır. Bu, @prop:gra-johnson önermesidir; orada fonksiyonun adı $h$'dir. C4'te bir sütunun indirgenmiş maliyeti, satırların çarpanlarını çıkarır (@def:lpsx-reduced-cost). $(v, w)$ yayının sütununda $w$ satırındaki eleman $1$, $v$ satırındaki eleman $-1$ ise bu aynı sayıdır.

::: pitfall pit:spst-sign (Kullanımda iki işaret var)
Bazı kitaplar bir potansiyeli ters işaretle, $\pi(v) - \pi(w) \le c(a)$ ile tanımlar. O zaman sayılar bir yol boyunca azalır ve sınır $\pi(s) - \pi(t)$ olur. Bu ciltte potansiyel bir yol boyunca en çok maliyet kadar *artar*. Başka bir kitaptan bir formül kullanmadan önce işareti bir yayla deneyin.
:::

Hangi maliyetlerin olurlu bir potansiyeli vardır? $\pi$ olurluysa her $C$ döngüsü için $c(C) = c_\pi(C) \ge 0$ olur. Demek ki [[negative-cycle|negatif döngü]] yoktur. Tersine, negatif döngü olmasın. Yeni bir $q$ köşesi ve $q$'dan her köşeye maliyeti 0 olan bir yay ekleyin. @prop:gra-johnson gereğince $\pi(v) = \delta(q, v)$ uzaklıkları @eq:spst-potential koşulunu sağlar. Bellman ve Ford'un algoritması bunları hesaplar ya da bir negatif döngü bulur (@thm:gra-bellman-ford). *Demek ki ancak ve ancak negatif döngü yoksa bir olurlu potansiyel vardır.* Maliyetler tam sayıysa bu uzaklıklar da tam sayıdır.

## En büyük fark

::: theorem thm:spst-duality (En kısa yollar ve potansiyeller) {lean="none: exercise exr:spst-lean-potential proves the inequality for walks in a graph"}
$D$, $c$ gerçek maliyetleri olan ve negatif döngüsü olmayan bir yönlü çizge olsun ve $t$'ye $s$'den ulaşılabilsin. O zaman
$$ \delta(s, t) = \max \{ \pi(t) - \pi(s) : \pi \text{ bir olurlu potansiyel} \} . $$
Maliyetler tam sayıysa maksimuma, değerleri tam sayı olan bir potansiyelle ulaşılır.
:::

::: proof
$\pi$ bir olurlu potansiyel ve $P$, $s$'den $t$'ye giden bir yürüyüş olsun. @eq:spst-telescope gereğince $c(P) - (\pi(t) - \pi(s)) = c_\pi(P) \ge 0$ olur. Demek ki $\pi(t) - \pi(s) \le \delta(s, t)$.

Eşitlik için iyi bir potansiyel gerekir. $\rho$ herhangi bir olurlu potansiyel olsun. Negatif döngü olmadığı için böyle bir potansiyel vardır ve tam sayı maliyetler için tam sayı değerli bir tane alırız. $d(v)$, $c_\rho \ge 0$ indirgenmiş maliyetleri için $s$'den $v$'ye uzaklık olsun. Bu $\infty$ olabilir ama $d(t)$ sonludur. Uzaklıkları $d(t)$ yüksekliğinde kesin ve toplayın:
$$ \pi(v) = \rho(v) + \min(d(v), d(t)) . $$ {#eq:spst-cut-off}
$\pi$'nin olurlu olduğunu görmek için $a = (v, w)$ bir yay olsun ve $d'(v) = \min(d(v), d(t))$ yazın. $d'(w) - d'(v) \le c_\rho(a)$ olduğunu iddia ediyoruz. $d(v) \ge d(t)$ ise sol taraf en çok 0'dır. $d(v) < d(t)$ ise $d'(w) \le d(w) \le d(v) + c_\rho(a) = d'(v) + c_\rho(a)$ olur. Şimdi
$$ \pi(w) - \pi(v) = \rho(w) - \rho(v) + d'(w) - d'(v) \le \rho(w) - \rho(v) + c_\rho(a) = c(a) . $$
$d(s) = 0$ olduğundan $\pi(t) - \pi(s) = \rho(t) - \rho(s) + d(t)$ olur. Bir en kısa yol için @eq:spst-telescope gereğince bu, $\delta(s, t)$'dir.
:::

İspat uzaklıkları keser, çünkü bazı köşelere $s$'den ulaşılamayabilir. Bütün $\delta(s, v)$ uzaklıkları sonlu olduğunda $\pi(v) = \delta(s, v)$ fonksiyonunun kendisi bir çözümdür.

Tamamlayıcı gevşekliğin burada basit bir biçimi vardır. $\pi$, farkı en büyük olan bir potansiyel olsun. @eq:spst-telescope gereğince $s$'den $t$'ye giden bir $P$ yürüyüşünün maliyeti $\delta(s, t) + c_\pi(P)$'dir. *Demek ki $P$ ancak ve ancak her yayı sıkıysa en kısadır.* Ve $c_\pi(a)$, $a$ yayını kullanan bir yürüyüşün en az ne kadar kaybettiğini söyler.

::: example ex:spst-route (A'dan G'ye rota)
Haritayı 24 yaylı bir yönlü çizge olarak ve potansiyeli $\pi(v) = 15 - \delta(v, G)$ olarak alın. A'dan H'ye kadar değerleri $0, 3, 6, 11, 7, 9, 15, 3$'tür. $\pi(G) - \pi(A) = 15$ olduğunu biliyoruz. Üç rotanın indirgenmiş maliyetlerine bakın.

| rota | yaylarının indirgenmiş maliyetleri | toplam | uzunluk |
| --- | --- | --- | --- |
| A, C, D, G | 0, 0, 0 | 0 | 15 |
| A, B, E, D, G | 2, 0, 0, 0 | 2 | 17 |
| A, B, C, D, G | 2, 2, 0, 0 | 4 | 19 |

A'dan B'ye giden yay için sayı $5 + 0 - 3 = 2$'dir. A'dan B'ye giden biri, öbür bütün seçimleri kusursuz olsa bile, o anda 2 kilometre kaybetmiştir. @fig:spst-potential bu üç rotayı gösterir.
:::

::: figure fig:spst-potential {fig=c7-spst-potential width=0.8}
A'dan G'ye giden üç rota. Yatay koordinat o ana kadarki uzunluktur, düşey koordinat $\pi(v) = 15 - \delta(v, G)$ potansiyelidir. Hiçbir adım köşegenden daha dik değildir. Düz çizgili A, C, D, G rotası köşegenin üzerinde kalır. Kesikli A, B, E, D, G rotası onun 2 birim sağında, noktalı A, B, C, D, G rotası ise 4 birim sağında biter. Bu yatay aralık, indirgenmiş maliyetlerin toplamıdır.
:::

## Arkasındaki doğrusal program

$\delta^-(v)$, $v$'ye giren yayların kümesi, $\delta^+(v)$ ise $v$'den çıkan yayların kümesi olsun. İlmekler ikisinde de yer almaz. $s \ne t$ için $s$'den $t$'ye bir birim aksın:
$$ \min cx \quad \text{kısıtlar:} \quad x \ge 0, \quad x(\delta^-(v)) - x(\delta^+(v)) = \begin{cases} 1 & \text{şu durumda: } v = t, \\ -1 & \text{şu durumda: } v = s, \\ 0 & \text{öbür durumlarda}. \end{cases} $$ {#eq:spst-flow}
$s$'den $t$'ye giden bir yolun geliş vektörü olurludur ve değeri yolun maliyetidir. @prop:pldy-duality önermesinin kuralları duali verir. Dualde her köşe için serbest bir $\pi(v)$ bilinmeyeni, her yay için $\pi(w) - \pi(v) \le c(a)$ kısıtı ve en büyüğü aranan $\pi(t) - \pi(s)$ amaç fonksiyonu vardır. Demek ki @thm:spst-duality, @eq:spst-flow programının bir yol olan bir optimal çözümü olduğunu söyler. Hipotezler olmadan ne olduğunu da gösterir.

- *$t$'ye ulaşılamıyor ve negatif döngü yok.* $U$, $s$'den ulaşılamayan köşelerin kümesi olsun. $U$'ya hiçbir yay girmez. Demek ki $U$ üzerinde $\pi$'ye herhangi bir $M \ge 0$ sayısını ekleyebiliriz ve $\pi$ olurlu kalır. $\pi(t) - \pi(s)$ farkının üst sınırı yoktur ve @eq:spst-flow programının olurlu çözümü yoktur.
- *$t$'ye ulaşılabiliyor ve bir negatif döngü var.* O zaman hiçbir potansiyel olurlu değildir. @eq:spst-flow programı sınırsızdır, çünkü döngünün geliş vektörünü tekrar tekrar ekleyebiliriz.

$t$'ye ulaşılamıyorsa ve bir negatif döngü varsa iki programın da olurlu çözümü yoktur.

::: pitfall pit:spst-negative-cycle (Uzaktaki bir negatif döngü)
Bir yönlü çizgede maliyeti 5 olan $s \to t$ yayı ve $s$'den ulaşılamayan bir negatif döngü olsun. $\delta(s, t) = 5$ uzaklığı sonludur ama olurlu bir potansiyel yoktur ve @eq:spst-flow programı sınırsızdır. Çare, $s$'den $t$'ye giden hiçbir yürüyüşün üzerinde olmayan her köşeyi silmektir. Bu, $\delta(s, t)$'yi değiştirmez. Hâlâ bir negatif döngü varsa $\delta(s, t) = -\infty$'dur, yoksa teorem uygulanabilir.
:::

## Tahminle arama

Dijkstra algoritması köşelere $s$'ye uzaklıklarının sırasıyla bakar. Her yöne, $t$'den uzaklaşan yönlere de gider. $v$'den $t$'ye kalan uzaklık için bir $h(v)$ tahminimiz olduğunu varsayın. O zaman, o ana kadarki uzaklık artı tahminin en küçük olduğu köşeden devam etmek doğaldır. Bu ne zaman doğrudur?

Tahminden iki şey isteriz:
$$ h(t) = 0 \quad \text{ve} \quad h(v) \le c(a) + h(w) \ \text{ her yay için: } a = (v, w) . $$ {#eq:spst-guess}
İkincisi, bir adımın tahmini kendi maliyetinden fazla düşüremeyeceğini söyler. $v$'den $t$'ye giden bir yürüyüş boyunca eşitsizlikleri toplamak $h(v) \le \delta(v, t)$ verir: tahmin hiçbir zaman fazla büyük değildir. Bu kısmın diliyle, *$-h$ bir olurlu potansiyeldir* ve indirgenmiş maliyetleri şöyledir:
$$ c_{-h}(a) = c(a) - h(v) + h(w) \ge 0 . $$

::: algorithm alg:spst-astar (A* araması) {lean="none: checked by the Go tests"}
Girdi: $c$ gerçek maliyetleri olan bir yönlü çizge, iki köşe $s$ ve $t$, @eq:spst-guess koşullarını sağlayan bir $h$ tahmini.
1. $d[s] = 0$ ve öbür her köşe için $d[v] = \infty$ alın. Hiçbir köşe bitmiş değildir.
2. Bitmemiş ve $d[v] < \infty$ olan köşeler arasından $d[u] + h(u)$ değeri en küçük olan bir $u$ köşesi seçin. Böyle bir köşe yoksa durun ve $t$'ye ulaşılamadığını söyleyin.
3. $u$'yu bitirin. $u = t$ ise durun, $d[t]$'yi döndürün ve bir yol bulmak için son yaylar boyunca geri gidin.
4. $w$'nin bitmemiş olduğu ve $d[u] + c(a) < d[w]$ olan her $a = (u, w)$ yayı için $d[w] = d[u] + c(a)$ alın ve $a$'yı $w$'nin son yayı olarak not edin. 2. adıma gidin.
:::

Bu yönteme **A* araması** (A* search) denir. $h = 0$ ve negatif olmayan maliyetlerle bu, $t$'de duran Dijkstra algoritmasıdır.

::: theorem thm:spst-astar (Bir tahmin aramayı küçültür) {lean="none: Mathlib has no graph search algorithms; checked by the Go tests"}
$D$'nin $n$ köşesi ve $m$ yayı olsun ve $h$, @eq:spst-guess koşullarını sağlasın.

1. @alg:spst-astar en çok $n$ tur ve $O(n^2 + m)$ adım sonra durur. $\delta(s, t)$'yi ve bir en kısa yolu döndürür ya da $t$'ye $s$'den ulaşılamadığını doğru olarak söyler.
2. $t$'ye ulaşılabilsin ve $K = \delta(s, t)$ olsun. Bitmiş her $v$ köşesi için $d[v] = \delta(s, v)$ ve $\delta(s, v) + h(v) \le K$ olur. $\delta(s, v) + h(v) < K$ olan her $v$ köşesi bitmiştir.
3. $h'$, @eq:spst-guess koşullarını sağlayan ve $h' \le h$ olan başka bir tahmin olsun ve $t$'ye ulaşılabilsin. $h$'li arama $v$'yi bitirir ve $h'$'lü arama bitirmezse $\delta(s, v) + h(v) = \delta(s, v) + h'(v) = K$ olur.
:::

::: proof
$-h$ bir olurlu potansiyel olduğundan negatif döngü yoktur.

1. $d'[v] = d[v] - h(s) + h(v)$ alın. O zaman bir tur, $d'[u]$ değeri en küçük olan bitmemiş köşeyi seçer. 4. adımdaki karşılaştırma $d'[u] + c_{-h}(a) < d'[w]$ ile aynıdır. Demek ki çalışma, Dijkstra algoritmasının $c_{-h} \ge 0$ maliyetleriyle bir çalışmasıdır. Yönlü çizgeler için de geçerli olan (@sec:gra-bellman-ford) @thm:dijkstra-correct gereğince, $u$ bittiğinde $d'[u]$, $c_{-h}$ için $s$'den $u$'ya uzaklıktır. @eq:spst-telescope gereğince $c$ için uzaklık $d'[u] + h(s) - h(u) = d[u]$'dur ve en kısa yollar aynıdır. Seçilebilecek bir köşe yoksa ulaşılabilen bütün köşeler bitmiştir ve $t$ bunlar arasında değildir. Her tur bir köşe bitirir ve en çok $n$ sayıyı karşılaştırır. 4. adımın bütün uygulamaları birlikte her yaya en çok bir kez bakar.
2. Seçilen köşelerin $d'[u]$ değerleri hiçbir zaman azalmaz. Çünkü en küçük değer $u$'nunkiydi ve her yeni değer $d'[u] + c_{-h}(a) \ge d'[u]$'dur. Son seçilen köşe $t$'dir ve $d'[t] = K - h(s)$'dir. Demek ki bitmiş her $v$ için $\delta(s, v) - h(s) + h(v) \le K - h(s)$ olur. Şimdi $\delta(s, v) + h(v) < K$ olsun ve $v$'nin sonda bitmemiş olduğunu varsayın. $s$'den $v$'ye giden bir en kısa yol alın ve $w$, bu yolun bitmemiş ilk köşesi olsun. $w$, ilk seçilen köşe olan $s$ değildir. $w$'nin önündeki $u$ köşesi doğru uzaklıkla bitirilmiştir. $u$ köşesi $t$ değildir, çünkü $c_{-h}$ için uzaklıklar yol boyunca azalmaz ve $v$'deki uzaklık $d'[t]$'den küçüktür. Demek ki arama $u$'dan $w$'ye giden yaya bakmıştır ve $d'[w]$, $c_{-h}$ için $s$'den $w$'ye uzaklıktır. $c_{-h}$ maliyetleri negatif olmadığından $d'[w] \le \delta(s, v) - h(s) + h(v) < d'[t]$ olur. Demek ki son tur $t$'yi değil $w$'yi seçerdi; bu bir çelişkidir.
3. $h$ ve $h'$ için 2. madde gereğince $K \ge \delta(s, v) + h(v) \ge \delta(s, v) + h'(v) \ge K$ olur.
:::

Demek ki daha büyük bir tahmin, toplamı tam olarak $K$ olan köşeler dışında, aynı köşeleri ya da daha azını bitirir. Toplamı $K$ olanlar için beraberlik kuralı karar verir. Maliyetler negatif olmasın ve $h \ge 0$ olsun; $h' = 0$ olan Dijkstra ile karşılaştırın. İstisnalarda $\delta(s, v) = K$ ve $h(v) = 0$'dır. Demek ki her $v \ne t$ için $h(v) > 0$ ise istisna yoktur. $t$'ye her köşeden ulaşılabiliyorsa en iyi tahmin gerçek kalan uzaklık olan $h(v) = \delta(v, t)$'dir ve o zaman bitmiş bütün köşeler $s$'den $t$'ye giden en kısa yolların üzerindedir.

::: example ex:spst-guess-map (Harita için bir tahmin)
@fig:gopt-opening içindeki resimde her yolun uzunluğu, uçlarının yatay uzaklığı artı düşey uzaklığıdır. $h(v)$, $v$'den G'ye, iki eksen boyunca ölçülen aynı uzaklık olsun. Bu uzaklık için üçgen eşitsizliği gereğince @eq:spst-guess koşulları sağlanır.

| kasaba | A | B | C | D | E | F | G | H |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| tahmin $h$ | 15 | 10 | 9 | 4 | 6 | 6 | 0 | 10 |
| G'ye uzaklık | 15 | 12 | 9 | 4 | 8 | 6 | 0 | 12 |

A'dan başlayın. O zaman B, C ve H açıktır ve toplamları $5 + 10$, $6 + 9$ ve $5 + 10$, yani hepsi 15'tir. Programımız beraberlikleri, o ana kadarki uzaklığı en büyük olanı seçerek bozar, dolayısıyla C'yi alır. Sonra D'nin toplamı $11 + 4 = 15$, F'ninki $11 + 6 = 17$ olur. Program D'yi, sonra da G'yi alır. Dört kasaba bitmiştir. Dijkstra araması sekizini de bitirir. Başka bir beraberlik kuralıyla B, H ve E de bitirilebilir, çünkü toplamları tam olarak 15'tir. F hiçbir zaman bitirilmez.
:::

Arama dual çözümü de verir. $\rho = -h$ ile @eq:spst-cut-off gereğince ve $h(s)$ sabiti farkıyla
$$ \pi(v) = \min(d[v] + h(v), \ d[t]) - h(v) $$ {#eq:spst-search-potential}
fonksiyonu, $\pi(t) - \pi(s) = \delta(s, t)$ olan bir olurlu potansiyeldir. Burada $d[v]$, aramanın sonundaki değerdir. Bu, bitmemiş bir köşe için de geçerlidir: böyle bir köşe için hem $d[v] + h(v)$ hem $\delta(s, v) + h(v)$ en az $d[t]$'dir, dolayısıyla minimum $d[t]$'dir. Örnekte $\pi = (0, 5, 6, 11, 9, 9, 15, 5)$ elde ederiz.

Programın döngüsü aşağıdadır. En küçük toplamı bütün köşelere bakarak bulur.

```go file=examples/C7/paths/search.go region=search
for !done[t] {
    u := -1
    for v := range d.N { // the open vertex with the smallest sum of distance and guess
        if done[v] || r.Dist[v] == None {
            continue
        }
        if u < 0 || r.Dist[v]+guess[v] < r.Dist[u]+guess[u] ||
            r.Dist[v]+guess[v] == r.Dist[u]+guess[u] && r.Dist[v] > r.Dist[u] {
            u = v
        }
    }
    if u < 0 {
        return r // t is not reachable from s
    }
    done[u] = true
    r.Finished = append(r.Finished, u)
    for _, i := range out[u] {
        if a := d.Arcs[i]; !done[a.To] && r.Dist[u]+a.Cost < r.Dist[a.To] {
            r.Dist[a.To], r.Last[a.To] = r.Dist[u]+a.Cost, i
        }
    }
}
```

@fig:spst-astar, duvarlı bir ızgara üzerinde iki tahmini karşılaştırır.

::: figure fig:spst-astar {fig=c7-spst-astar width=0.95}
$26 \cdot 13$ noktalı ve birim maliyetli bir ızgara üzerinde $s$'den $t$'ye iki arama. Kalın bir köşeli ayraç olarak çizilen duvar 13 noktayı kaplar ve sola açıktır. Büyük noktalar bitmiştir, küçükler bitmemiştir. Çizgi, 22 adımlık bir en kısa yoldur. Solda: arama 0 tahminiyle 325 noktanın 284'ünü bitirir. Sağda: tahmin, $t$'ye yatay uzaklık artı düşey uzaklıktır ve 74 nokta bitmiştir.
:::

İki uzaklığın büyüğü olan $\max(\lvert x_v - x_t \rvert, \lvert y_v - y_t \rvert)$ tahminiyle arama 175 nokta bitirir. Bu tahmin öbür ikisinin arasındadır, sayı da öyledir. Tahmin duvarı bilmez. Arama köşeli ayracın içine girer, onu doldurur ve çevresinden dolanır.

::: check chk:spst-potentials
1. @ex:spst-route içinde A, H, E, D, G rotasının ve D'den C'ye geri giden yayın indirgenmiş maliyetlerini hesaplayın.
2. Bir yönlü çizgenin $v$ ve $w$ köşeleri, maliyeti 3 olan bir $v \to w$ yayı ve maliyeti $-2$ olan bir $w \to v$ yayı var. $\pi(w) - \pi(v)$ hangi değerleri alabilir? İkinci maliyet $-4$ olursa ne değişir?
3. Haritadaki arama $h(v) = \delta(v, G)$ tahminiyle hangi kasabaları bitirir? Beraberlik kuralı önemli midir?
:::
