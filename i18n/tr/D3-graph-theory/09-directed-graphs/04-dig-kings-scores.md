---
title: Krallar ve puanlar
source: content/D3-graph-theory/09-directed-graphs/04-dig-kings-scores.md
source_hash: "1f8b8e79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir turnuva oyuncularını sıralar ama çoğu zaman hiçbir sıralama adil değildir: uzunluğu 3 olan bir yönlü döngüde her oyuncu birini yener, birine yenilir. Bu kısımda puanların ne söyleyebileceğini soruyoruz. En çok galibiyeti olan oyuncu herkese yakındır ve olası puan listelerinin basit bir testi vardır.

## Krallar

::: definition def:dig-king (Kral)
Bir $T$ turnuvasında diğer her köşeye uzunluğu en çok 2 olan bir yönlü yolla ulaşan bir $v$ köşesine $T$'nin bir **kral**ı (king) denir. Yani her $w \ne v$ için ya $v \to w$ ya da bir $x$ köşesi için $v \to x \to w$ olur.
:::

::: lean def:dig-king
:::

H. G. Landau 1953'te tavukların gagalama sırasını inceledi [@landau1953]. En çok galibiyeti olan tavuğun her zaman bir kral olduğunu fark etti.

::: theorem thm:dig-landau-king (Landau'nun kral teoremi)
Her turnuvada, puanı en büyük olan köşe bir kraldır.
:::

::: proof
$v$ en büyük puanlı köşe olsun ve $w \ne v$, $v$'nin yenmediği bir köşe olsun, yani $w \to v$. $v$'nin yendiği hiçbir köşenin $w$'yi yenmediğini varsayalım. O zaman $w$, $v$'nin yendiği her köşeyi yener ve $v$'yi de yener. Böylece $s(w) \ge s(v) + 1$ olur ve bu, $v$'nin seçimiyle çelişir. Demek ki bir $x$ için $v \to x \to w$ olur.
:::

::: lean thm:dig-landau-king
:::

@fig:dig-king bir kraldan çıkan yolları gösteriyor. Bir turnuvanın birçok kralı olabilir: uzunluğu 3 olan yönlü döngüde üç köşe de kraldır. Diğerlerinin hepsini yenen bir köşe tek kraldır. Hiçbir köşe diğer hepsini yenmiyorsa en az üç kral vardır (@exr:dig-three-kings).

::: figure fig:dig-king {fig=d3-dig-king width=0.62}
Altı köşeli bir turnuva. $v$ kralının puanı en büyük olan 3'tür. $a$, $b$ ve $c$'yi kalın yaylarla yener. $v$'yi yenen $d$ ve $e$'ye ise $v \to a \to d$ ve $v \to b \to e$ kesikli yollarıyla ulaşır. Diğer yaylar incedir.
:::

## Puan dizileri

::: definition def:dig-score-sequence (Puan dizisi)
$n$ köşeli bir turnuvanın **puan dizisi** (score sequence), puanlarının artan sırayla yazılmış listesidir: $s_1 \le s_2 \le \dots \le s_n$.
:::

::: lean def:dig-score-sequence
:::

Puanlar basit bir gerekli koşulu sağlar. Herhangi $k$ köşe kendi aralarında $\binom{k}{2}$ oyun oynar ve bu oyunların her biri bu $k$ köşeden birine bir puan verir. Bu yüzden en küçük $k$ puanın toplamı en az $\binom{k}{2}$'dir. Landau bu koşulun yeterli olduğunu ispatladı.

::: theorem thm:dig-landau-scores (Landau'nun puan dizileri teoremi) {lean="none: Mathlib has no tournaments and no score sequences; the proof is long"}
$0 \le s_1 \le s_2 \le \dots \le s_n$ tam sayıları ancak ve ancak şu koşul sağlanıyorsa bir turnuvanın puan dizisidir:
$$ \sum_{i=1}^{k} s_i \ge \binom{k}{2} \quad \text{şu değerler için: } k = 1, \dots, n, \quad \text{eşitlik şu değerde: } k = n . $$ {#eq:dig-landau}
:::

::: proof
Koşulun gerekli olduğunu yukarıda gösterdik. Karşıtı için $s_i$ sayıları @eq:dig-landau koşulunu sağlasın ve $1, \dots, n$ köşelerini alalım. $K_n$'nin, $i$ köşesinin tam olarak $s_i$ oyun kazandığı bir yönlendirmesini arıyoruz. İki parçalı bir $H$ çizgesi kuralım. $X$ tarafında köşelerin her $\{u, v\}$ ikilisi için bir köşe vardır; bu bir oyundur. $Y$ tarafında her $v$ köşesinin $s_v$ kopyası vardır. $\{u, v\}$ oyunu, $u$'nun bütün kopyalarına ve $v$'nin bütün kopyalarına komşudur.

$X$ için Hall koşulunu (@thm:hall) kontrol edelim. $S$ bir oyun kümesi olsun ve $U$ bu oyunlarda oynayan köşelerin kümesi olsun, $\lvert U \rvert = k$. $S$'nin komşuları $U$'nun köşelerinin bütün kopyalarıdır, bu yüzden
$$ \lvert N(S) \rvert = \sum_{v \in U} s_v \ge s_1 + \dots + s_k \ge \binom{k}{2} \ge \lvert S \rvert . $$
İlk eşitsizlik, $s_1, \dots, s_k$ en küçük $k$ değer olduğu için geçerlidir. Son eşitsizlik ise $S$'nin oyunlarının $U$ içindeki ikililer olması nedeniyle geçerlidir. Böylece $H$'nin $X$'i örten bir eşlemesi vardır. $k = n$ için eşitlik olduğundan iki tarafın da $\binom{n}{2}$ köşesi vardır, bu yüzden eşleme $Y$'yi de örter. Her oyunun galibi, eşleştiği kopyanın ait olduğu köşe olsun. O zaman $v$ köşesi, tam olarak kopyalarına eşlenen $s_v$ oyunu kazanır.
:::

Test için yalnızca bir sıralama ve bir geçiş yeter. `examples/D3/digraph` içindeki `Landau` fonksiyonu bunu yapar ve test onu en çok altı köşeli bütün turnuvalarda çalıştırır.

```go file=examples/D3/digraph/digraph.go region=landau
s = slices.Sorted(slices.Values(s))
sum := 0
for k, x := range s {
    sum += x
    if sum < (k+1)*k/2 { // the k+1 smallest scores
        return false
    }
}
n := len(s)
return sum == n*(n-1)/2
```

Koşul, puan dizisinin kısmi toplamlar anlamında, geçişli turnuvanın $0, 1, \dots, n - 1$ merdiveninin üstünde kaldığını söyler. @fig:dig-landau dört köşeli turnuvaların dört puan dizisini gösteriyor. Bir turnuva ancak ve ancak $k < n$ olan her kısmi toplam $\binom{k}{2}$'den kesin olarak büyükse güçlü bağlantılıdır (@exr:dig-strong-scores).

::: figure fig:dig-landau {fig=d3-dig-landau width=0.9}
Dört köşeli turnuvaların dört puan dizisi, $s_1, \dots, s_4$ yüksekliklerindeki sütunlar olarak çizilmiş. Kesikli çizgi, geçişli turnuvanın $0, 1, 2, 3$ merdivenidir. Her dizinin kısmi toplamları merdivenin kısmi toplamlarından küçük değildir ve toplamların hepsi 6'dır.
:::

## Döngüsel üçgenler ve geçişli parçalar

Puanlar, uzunluğu 3 olan yönlü döngüleri, yani [döngüsel üçgen]{.idx}leri de sayar. Üç köşe ya bir döngüsel üçgen ya da bir geçişli turnuva oluşturur ve geçişli olanda diğer ikisini yenen tek bir köşe vardır. Bir $v$ köşesi, tam olarak $\binom{s(v)}{2}$ ikilinin iki köşesini de yener. Bu yüzden döngüsel üçgenlerin sayısı şudur:
$$ \binom{n}{3} - \sum_{v} \binom{s(v)}{2} . $$ {#eq:dig-cyclic-triangles}
Dışbükeylik nedeniyle toplam, puanlar olabildiğince eşit olduğunda en küçüktür. Bu yüzden puan dizisi, bir turnuvanın bir sıralamadan ne kadar uzak olduğunu belirler.

$n$ köşeli her turnuva, $1 + \lfloor \log_2 n \rfloor$ köşeli bir geçişli turnuva içerir. Gerçekten, bir $v$ köşesinin puanı ortalama olan $(n - 1)/2$'den küçük değildir, dolayısıyla $v$ en az $\lfloor n/2 \rfloor$ köşeyi yener. $v$'yi ve tümevarımla, $v$'nin yendiği köşeler arasındaki bir geçişli turnuvayı alın. Sınırın mertebesi doğrudur. Her oyunun adil bir yazı turayla belirlendiği rastgele bir turnuvada, $k$ köşeli geçişli turnuvaların ortalama sayısı şudur:
$$ \binom{n}{k} \, k! \, 2^{-\binom{k}{2}} < \left(n \, 2^{-(k-1)/2}\right)^{k} $$
$k \ge 2 \log_2 n + 2$ için bu sayı 1'den küçüktür, bu yüzden birinci moment ilkesi (@prop:dp-first-moment) gereğince $k$ köşeli hiçbir geçişli turnuva içermeyen bir turnuva vardır.

::: check chk:dig-kings-scores
1. $(0, 2, 2, 2)$ bir puan dizisi midir? $(0, 0, 3, 3)$ bir puan dizisi midir?
2. 1'in diğer hepsini yendiği ve $2 \to 3 \to 4 \to 2$ olduğu, $\{1, 2, 3, 4\}$ üzerindeki turnuvanın krallarını bulun.
3. Bütün puanları 2 olan beş köşeli bir turnuvanın döngüsel üçgenlerini saymak için @eq:dig-cyclic-triangles formülünü kullanın.
:::
