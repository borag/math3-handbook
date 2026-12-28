---
title: "Birlikte büyüyen ağaçlar"
source: content/C7-combinatorial-optimization/10-lp-rounding/06-lpro-steiner.md
source_hash: "34fca5ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki firma haritamızda kablo ısmarlıyor. Birincisinin A ve G'de, ikincisinin C ve F'de büroları var. Kablolar yollar boyunca döşenir ve bir yolun maliyeti uzunluğudur. Farklı firmalar bir yolu paylaşabilir. Hangi yolları açarız? A'dan G'ye en kısa rotanın uzunluğu 15, CF yolununki 5'tir. Birlikte bu 20 eder. Ama daha iyi bir plan vardır: AC, CF ve FG yollarının maliyeti $6 + 5 + 6 = 17$'dir ve iki firma da bağlanır.

::: definition def:lpro-steiner-forest (Steiner ormanı) {lean="none: Mathlib has no network design problems"}
$G = (V, E)$, $c_e \ge 0$ maliyetli bir çizge ve $(s_1, t_1), \dots, (s_r, t_r)$ köşe ikilileri olsun. *Steiner ormanı problemi*, her $i$ için $s_i$ ve $t_i$ köşeleri $(V, F)$'nin aynı bileşeninde olacak biçimde, maliyeti en küçük olan bir $F \subseteq E$ kümesi arar. Bu özelliği taşıyan ve döngüsü olmayan bir $F$ kümesine ikililer için bir **Steiner ormanı** (Steiner forest) denir. $s_i \ne t_i$ olan ikililerdeki köşelere *terminal* deriz ve $k$, farklı terminallerin sayısıdır.

Bir $R \subseteq V$ köşe kümesi için, $G$'de $R$'nin bütün köşelerini içeren bir ağaca **Steiner ağacı** (Steiner tree) denir. En ucuz bir Steiner ağacını bulmak, $r$, $R$'nin sabit bir köşesi olmak ve $v$ öbürlerinin üzerinden geçmek üzere, $(r, v)$ ikilileriyle elde edilen özel durumdur.
:::

Hiçbir maliyet negatif değildir. Demek ki bir döngünün bir ayrıtını çıkarırsak çözüm kötüleşmez ve en ucuz çözümlerden biri bir ormandır. $R$'nin dışındaki köşeler yardım edebilir: bir yıldızda bütün yapraklar merkez üzerinden bağlanır (@exr:lpro-steiner-cheaper). $R = V$ için Steiner ağacı bir kapsayan ağaçtır ve bulması kolaydır. İki köşe için bir en kısa yoldur. Genel olarak problem, yalnızca Steiner ağaçları için bile NP-zordur.

## Çok sayıda hendek

Bir $U \subseteq V$ kümesi $s_i$ ve $t_i$'den tam olarak birini içeriyorsa ikiliyi *ayırır*. O zaman her çözümün $\delta(U)$'da bir ayrıtı vardır. Program ve duali şunlardır:
$$ \min \sum_e c_e x_e \quad \text{kısıtlar:} \quad x(\delta(U)) \ge 1 \ \text{ her küme için: } U \text{, bir ikiliyi ayıran}, \qquad x \ge 0 ; $$ {#eq:lpro-forest-program}
$$ \max \sum_U y_U \quad \text{kısıtlar:} \quad \sum_{U \, : \, e \in \delta(U)} y_U \le c_e \ \text{ her ayrıt için: } e, \qquad y \ge 0 , $$ {#eq:lpro-forest-dual}
burada $U$, bir ikiliyi ayıran kümelerin üzerinden geçer. Bunlar üstel sayıda olabilir, ama yalnızca birkaçını kullanacağız.

Bir en kısa yol için bir hendek yeterliydi. Şimdi hâlâ bir bağlantıya ihtiyacı olan her bileşenin çevresinde, hepsi aynı hızla, birer hendek büyütürüz.

::: algorithm alg:lpro-steiner-forest (Büyüyen hendeklerle Steiner ormanı)
**Girdi.** $c \ge 0$ maliyetli bir çizge ve her biri çizgede bağlı olan köşe ikilileri.

**Çıktı.** Bir $F'$ Steiner ormanı ve @eq:lpro-forest-dual programının olurlu bir $y$ çözümü.

1. $F = \emptyset$ ve $y = 0$ ile başlayın.
2. $(V, F)$'nin bir $U$ bileşeni bir ikiliyi ayırıyorsa ona *etkin* deyin. Hiçbir bileşen etkin değilse 4. adıma gidin.
3. İki farklı bileşen arasındaki bir $e$ ayrıtının bedeli ödenene kadar, yani $\sum_{U : e \in \delta(U)} y_U = c_e$ olana kadar bütün etkin $U$ bileşenleri için $y_U$'yu aynı hızla yükseltin. Aynı anda birkaç ayrıtın bedeli ödense bile yalnızca bu bir ayrıtı $F$'ye koyun. 2. adıma gidin.
4. Her ikili için $F$'de iki köşesi arasındaki yolu alın. $F'$, bu yollardaki bütün ayrıtların kümesi olsun. $F'$ ve $y$'yi döndürün.
:::

İki etkin bileşen arasındaki bir ayrıtın bedeli iki taraftan ödenir, dolayısıyla 2 hızıyla para alır. Etkin bir bileşen ile edilgen bir bileşen arasındaki bir ayrıtın hızı 1'dir. Sonraki olay, şu oranların en küçüğü kadar süre sonra gelir: $e$ için hâlâ açık olan miktarın $e$'nin hızına oranı. Programın bir turu şudur. `comp` değişkeni her köşenin bileşenini tutar, `on` etkin bileşenler için 1'dir, `open` ise her maliyetin hâlâ ödenecek parçasını tutar.

```go file=examples/C7/approx/moats.go region=wait
next, wait := -1, new(big.Rat) // the first edge that will be paid, and the time until then
for i, e := range g.Edges {
    u, v := comp[e.U], comp[e.V]
    if speed := on[u] + on[v]; u != v && speed > 0 {
        if t := new(big.Rat).Quo(open[i], rat(speed)); next < 0 || t.Cmp(wait) < 0 {
            next, wait = i, t
        }
    }
}
if next < 0 {
    return r, ErrApart
}
for i, e := range g.Edges {
    if u, v := comp[e.U], comp[e.V]; u != v {
        open[i].Sub(open[i], new(big.Rat).Mul(wait, rat(on[u]+on[v])))
    }
}
```

::: example ex:lpro-map-forest (Haritada iki firma)
Başlangıçta A, C, F ve G etkindir (@fig:lpro-moats). CF yolunun uzunluğu 5'tir ve iki taraftan para alır, dolayısıyla bedeli $\frac52$ anında ödenmiş olur. Şimdi $\{C, F\}$ bileşeni ikinci firmanın iki bürosunu da içerir ve hiçbir şeyi ayırmaz. Durur. Yalnızca A ve G büyür. AC yolu C'den $\frac52$ almıştır ve A'dan $\frac72$ gerektirir. FG yolu F'den $\frac52$ almıştır ve G'den $\frac72$ gerektirir. İkisinin de bedeli $\frac72$ anında ödenmiş olur. Program AC'yi alır. FG yolu hâlâ iki bileşenin arasındadır ve 0 bekleme süresinden sonra o gelir. Artık hiçbir bileşen etkin değildir.

Dual çözüm $y_{\{A\}} = y_{\{G\}} = \frac72$ ve $y_{\{C\}} = y_{\{F\}} = \frac52$'dir, toplamı 12'dir. Üç yolun hepsi gereklidir, dolayısıyla son adım hiçbir şey çıkarmaz ve maliyet 17'dir. Aşağıdaki teorem $17 \le 1.5 \cdot 12 = 18$ verir. Bütün yol kümeleri üzerinde bir arama, optimumun 17 olduğunu gösterir.
:::

::: figure fig:lpro-moats {fig=c7-lpro-moats width=0.98}
A, G ve C, F ikilileri için üç anda hendekler. Bir yolun renkli kalın parçasının bedeli zaten ödenmiştir. Dolu kasabalar etkin bileşenlerdedir. (a) $\frac32$ anında dört hendek büyür. (b) $\frac52$ anında CF yolunun bedeli ödenmiştir ve C ile F durur. (c) $\frac72$ anında AC ve FG yollarının bedeli ödenmiştir.
:::

Bu çalışmada son adıma iş düşmedi. Bu bir rastlantıdır. Yalnızca A, G ikilisini alın. İki hendek büyür ve yol boyunca başka yollar da satın alırlar: 4 anında DG, 5'te AB ve AH, 6'da AC ve FG, $\frac{15}{2}$'de CD. Bunun maliyeti 31'dir. $F$'de A'dan G'ye yol AC, CD ve DG'den oluşur. Son adım bu üç yolu tutar ve maliyeti 16 olan yolları atar. Dual çözümün değeri 15'tir, dolayısıyla bulunan yol bir en kısa yoldur.

## Her hendek için iki ayrıt

Oran nereden gelir? Önceki kısımdaki sayıma göre $F'$'nün hendekleri kaç kez geçtiğini bilmemiz gerekir. Bir hendek birçok kez geçilebilir: merkezi bir terminal olan bir yıldızı düşünün. Ama her anda birkaç hendek vardır ve *ortalama* geçiş sayısı 2'den küçüktür. Nedeni, bir ağaçta köşe başına ortalama olarak ikiden az ayrıt ucu olmasıdır.

::: lemma lem:lpro-degrees (Etkin bileşenlerdeki ayrıtlar) {lean="none: a step in the proof of the theorem"}
@alg:lpro-steiner-forest algoritmasının, etkin bileşenlerin $\mathcal{A}$ kümesinin boş olmadığı herhangi bir anını alın. O zaman
$$ \sum_{U \in \mathcal{A}} \lvert \delta(U) \cap F' \rvert \le 2 \lvert \mathcal{A} \rvert - 2 . $$
:::

::: proof
$F_0$, bu andaki $F$ kümesi olsun. $(V, F_0)$'ın her bileşenini bir köşeye büzün ve $F'$'nün farklı bileşenler arasındaki ayrıtlarını tutun. Bu çizgeye $H$ deyin. $\lvert \delta(U) \cap F' \rvert$ sayısı, $U$'nun $H$'deki derecesidir. $H$'deki bir döngü, son $F$ kümesinde bir döngü verirdi, çünkü her bileşen $F_0 \subseteq F$'nin ayrıtlarıyla bağlantılıdır. Ama $F$ bir ormandır, dolayısıyla $H$ bir ormandır.

*Edilgen yaprak yoktur.* $U$'nun $H$'deki derecesi 1 olsun ve $e$, $F'$'nün oradaki ayrıtı olsun. Adım 4 gereğince $e$ ayrıtı, bir $i$ için $F$'de $s_i$ ile $t_i$ arasındaki yolun üzerindedir. Bu yolun bütün ayrıtları $F'$'dedir. Demek ki yol $U$'nun sınırını yalnızca bir kez, $e$'de geçer. O hâlde $U$, $s_i$ ve $t_i$'den tam olarak birini içerir ve $U$ etkindir. Demek ki etkin olmayan bir bileşenin derecesi 0'dır ya da en az 2'dir.

*Sayım.* Derecesi 0 olan edilgen bileşenleri $H$'den silin. $N \ge 1$, kalan köşelerin sayısı olsun. $N$ köşeli bir ormanın en çok $N - 1$ ayrıtı vardır (@prop:tree-forest-edges), dolayısıyla bütün derecelerin toplamı en çok $2N - 2$'dir. $N - \lvert \mathcal{A} \rvert$ edilgen bileşenin her birinin derecesi en az 2'dir. Etkin olanlara en çok $2N - 2 - 2(N - \lvert \mathcal{A} \rvert) = 2 \lvert \mathcal{A} \rvert - 2$ kalır.
:::

@fig:lpro-degrees böyle bir $H$ çizgesi gösterir. Algoritmanın son adımı gereklidir, çünkü hiçbir edilgen bileşen yaprak olmamalıdır (@exr:lpro-deletion).

::: figure fig:lpro-degrees {fig=c7-lpro-degrees width=0.8}
İspattan bir $H$ çizgesi. Dolu daireler etkin bileşenler, boş kareler edilgen olanlardır. Sayılar derecelerdir. Beş etkin bileşenin derecelerinin toplamı $8 = 2 \cdot 5 - 2$'dir ve her edilgen bileşenin derecesi 2'dir.
:::

::: theorem thm:lpro-steiner-forest (Agrawal, Klein ve Ravi; Goemans ve Williamson) {lean="none: the statement is about an algorithm; checked by the Go tests"}
$c \ge 0$ olsun, her ikili $G$'de bağlı olsun ve $k \ge 2$ farklı terminallerin sayısı olsun. O zaman @alg:lpro-steiner-forest en çok $n - 1$ tur sonra bir $F'$ Steiner ormanı ve @eq:lpro-forest-dual programının olurlu bir $y$ çözümüyle durur ve
$$ c(F') \le \Bigl( 2 - \frac2k \Bigr) \sum_U y_U \le \Bigl( 2 - \frac2k \Bigr) L \le \Bigl( 2 - \frac2k \Bigr) \operatorname{opt} , $$
burada $L$, @eq:lpro-forest-program programının değeridir. $n$ köşe, $m$ ayrıt ve $r$ ikili için $O(n(n + m + r))$ işlem yeter.
:::

::: proof
*Durur.* $U$ etkin olsun ve $(s_i, t_i)$ ikilisini ayırsın. Bu iki köşe $G$'de bağlıdır, dolayısıyla $\delta(U)$'nun bir ayrıtı vardır. Aldığı miktar büyür, dolayısıyla sonlu bir süre sonra iki bileşen arasındaki bir ayrıtın bedeli ödenmiş olur. Her tur iki bileşeni bir ayrıtla birleştirir. Demek ki $F$ her zaman bir ormandır ve en çok $n - 1$ tur vardır. Bir turda bütün köşelerin, ayrıtların ve ikililerin üzerinden bir kez geçeriz. Adım 4'te $r$ yolun her biri $O(n)$ adım alır.

*Çözümler.* Bir ayrıtın aldığı miktar yalnızca uçları farklı bileşenlerdeyken büyür. Bedeli ödendiğinde zaman, ayrıt $F$'ye girene ya da uçları başka bir yoldan birleşene kadar durur. Bundan sonra hiçbir hendek onu kesmez. Demek ki $y$ olurludur. Sonunda hiçbir bileşen bir ikiliyi ayırmaz. Demek ki her ikili için $F$'nin, köşeleri arasında bir yolu vardır ve $F$ bir orman olduğundan bu yol tektir. $F'$ kümesi bütün bu yolları içerir.

*Maliyet.* $F'$'nün her ayrıtının bedeli ödenmiştir, dolayısıyla
$$ c(F') = \sum_{e \in F'} \ \sum_{U \, : \, e \in \delta(U)} y_U = \sum_U \lvert \delta(U) \cap F' \rvert \, y_U . $$
Bu toplam da $\sum_U y_U$ da zamanla büyür. Olaysız kısa bir $\tau$ süresi boyunca birincisi $\tau \sum_{U \in \mathcal{A}} \lvert \delta(U) \cap F' \rvert$, ikincisi $\tau \lvert \mathcal{A} \rvert$ kadar büyür. @lem:lpro-degrees gereğince birinci büyüme, ikincinin en çok $\frac{2 \lvert \mathcal{A} \rvert - 2}{\lvert \mathcal{A} \rvert} = 2 - \frac{2}{\lvert \mathcal{A} \rvert}$ katıdır. Her etkin bileşen bir terminal içerir ve bileşenler ayrıktır, dolayısıyla $\lvert \mathcal{A} \rvert \le k$'dir. Bütün süre üzerinden toplam ilk eşitsizliği verir. Öbürleri zayıf dualite ve @eq:lpro-pattern kalıbıdır.
:::

Bir ikili için $k = 2$ ve oran 1'dir. Demek ki yöntem, buluşan iki hendekle bir en kısa yol bulur. $R = V$ için bütün bileşenler sona kadar etkindir. Her ayrıtın bedeli iki taraftan ödenir, dolayısıyla ayrıtların bedeli maliyetlerinin sırasında ödenir ve yöntem bir en ucuz kapsayan ağaç bulur. Dual çözüm Kısım 3.6'daki çözümdür ve maliyet onun $2 - \frac2n$ katına kadar çıkabilir. @exr:lpro-tight-forest alıştırmasında ormanın kendisinin maliyeti optimumun neredeyse $2 - \frac2k$ katıdır.

İyi veri yapılarıyla yöntem $O(n^2 \log n)$ adımda çalışır [@goemanswilliamson1995a].

Steiner ağaçları için daha basit bir yöntemin oranı da $2 - \frac2k$'dir. Metrik kapanışta terminallerin bir en ucuz kapsayan ağacını alın ve ayrıtlarının yerine en kısa yolları koyun (@exr:lpro-double-tree). Birçok ikili için hangi terminallerin aynı ağaca ait olduğunu bilmeyiz. Bunu hendekler bulur.

::: check chk:lpro-steiner
1. Haritada A, B ve G, D ikililerini alın. Yöntemi elle çalıştırın. Hangi yollar satın alınır ve dual değer nedir?
2. @ex:lpro-map-forest içinde hangi $U$ kümeleri için $y_U > 0$'dır ve $F'$'nün kaç yolu bunların her birini geçer?
3. Bütün maliyetler 0. Algoritma ne döndürür?
:::
