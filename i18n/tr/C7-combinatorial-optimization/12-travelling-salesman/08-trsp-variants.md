---
title: Başka turlar
source: content/C7-combinatorial-optimization/12-travelling-salesman/08-trsp-variants.md
source_hash: "c20aadf9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tur yerine bir yol

Sürücü eve dönmek istemiyor. A'dan başlıyor ve akşam G'de bir randevusu var. Sekiz kasabanın hepsinden geçen hangi gidiş kısadır? İki uç verilmiştir ve bir yol arıyoruz.

Ağaç öncekiyle aynıdır. Ama şimdi başka dereceler doğrudur. Bir yürüyüşün başlangıcının ve sonunun derecesi tek sayı, öbür bütün kasabaların derecesi çift sayı olmalıdır. Haritanın ağacında A, F, G, H kasabalarının derecesi tek sayıdır. A ve G için istediğimiz budur. Yalnızca F ve H *yanlıştır*. Bu yüzden 14 km'lik FH ayrıtını ekleriz ve A'dan G'ye bir Euler patikası vardır:
$$ A, B, H, F, C, B, E, D, G \qquad \text{toplam } 31 + 14 = 45 \text{ km}. $$
Kestirme B'nin ikinci ziyaretini atlar. A, B, H, F, C, E, D, G yolu yine 45 km'dir, çünkü C'den E'ye gidiş zaten B'den geçer. En iyi yol 33 km'dir. Son G yerine H ise yanlış kasabalar F ve G'dir. Yürüyüş $31 + 6 = 37$'ye mal olur ve en iyi yol yine 33'e mal olur.

Bu, Hoogeveen'in algoritmasıdır [@hoogeveen1991]. Oranı $\frac32$'den kötüdür. Bunun nedeni eşlemedir. Yanlış köşeler bir turu iki eşlemeye böler, ama bir yolu bir eşlemeye ve hepsine dokunmayan bir kalana böler.

::: theorem thm:trsp-path (Hoogeveen 1991) {lean="none: Mathlib has no minimum spanning trees or matchings with costs; checked by the Go tests"}
$c$, $V$ üzerinde metrik bir örneğin maliyetleri ve $s \neq t$ iki köşe olsun. Bir en ucuz $T$ kapsayan ağacı bulun. $W$, $T$'deki derecesinin paritesi yanlış olan köşelerin kümesi olsun; paritenin yanlış olması, $s$ ve $t$ için derecenin çift, öbür köşeler için tek sayı olması demektir. $W$ üzerinde bir en ucuz $M$ mükemmel eşlemesi ekleyin, $s$'den $t$'ye bir Euler patikasını izleyin ve kestirmeleri kullanın. Sonuç, $s$'den $t$'ye bütün köşelerden geçen bir yoldur. Maliyeti en çok, böyle bir yolun en küçük maliyetinin $\frac53$ katıdır.
:::

::: proof
*Cevap bir yoldur.* $S$, $T$'de derecesi tek sayı olan köşelerin kümesi olsun. $W$ kümesi, $S$ ile $\{s, t\}$'nin simetrik farkıdır, dolayısıyla $\lvert W \rvert$ çift sayıdır ve $M$ vardır. $W$ boşsa $M$ de boştur. $T$ ile $M$ birlikte alındığında derecesi tek sayı olan köşeler tam olarak $s$ ve $t$'dir ve çizge bağlantılıdır. @thm:euler-trail teoreminin ikinci maddesi gereğince $s$'den $t$'ye bir Euler patikası vardır. @lem:trsp-shortcut lemmasının ispatındaki gibi listesinden öğeler çıkarın, ama $s$'nin ilk ziyaretini ve $t$'nin son ziyaretini yerinde bırakın ve öbür her köşenin bir ziyaretini tutun. Hiçbir adım yürüyüşü daha pahalı yapmaz.

*s'den t'ye iki yürüyüş.* $P$, $s$'den $t$'ye bütün köşelerden geçen, maliyeti $\operatorname{opt}$ olan bir en iyi yol olsun. Bir kapsayan ağaçtır, dolayısıyla $c(T) \le \operatorname{opt}$'tur. $T$ ile $P$'nin ayrıtlarının birlikte, ortak ayrıtı olmayan üç $W$-birleşimi içerdiğini gösteriyoruz. Hem $T$'de hem $P$'de olan bir ayrıt orada iki kez vardır.

$Q$, $T$'de $s$'den $t$'ye giden yol olsun. $T$'nin derecesi tek sayı olan köşeleri $S$, $Q$'nunkiler $s$ ve $t$'dir. Demek ki $T$'nin $Q$ dışındaki ayrıtlarının dereceleri tam olarak $W$'nin köşelerinde tek sayıdır (@eq:wmat-join-sum). Bu, birinci $W$-birleşimidir: $T \setminus Q$.

$w_1, w_2, \dots, w_{2q}$, $W$'nin köşelerinin $P$ üzerindeki sırasıyla listesi olsun. $J$, $P$'nin $w_1$ ile $w_2$, $w_3$ ile $w_4$ arasındaki ve böyle süren ayrıtlarının kümesi olsun. Bu, ikinci $W$-birleşimidir. Kalan $P \setminus J$ ayrıtlarının dereceleri $\{s, t\}$ ile $W$'nin simetrik farkında tek sayıdır. $s$ ve $t$'deki pariteyi değiştiren $Q$'nun ayrıtlarını ekleyin. Demek ki $Q$ ile $P \setminus J$'nin birlikte dereceleri tam olarak $W$'de tek sayıdır. Bu, üçüncü $W$-birleşimidir.

*Eşleme.* Bir $W$-birleşimi, $W$'nin köşelerini çiftler hâlinde birleştiren, ortak ayrıtı olmayan $\lvert W \rvert / 2$ yol içerir (@lem:wmat-join-paths). Üçgen eşitsizliği gereğince bunların uç çiftleri, $W$ üzerinde en çok birleşim kadara mal olan bir mükemmel eşleme oluşturur. Demek ki üç birleşimin her biri en az $c(M)$'ye mal olur ve
$$ 3 c(M) \le c(T) + c(P) \le 2 \operatorname{opt} . $$
Yürüyüş $c(T) + c(M) \le \operatorname{opt} + \frac23 \operatorname{opt}$'a mal olur.
:::

Yalnızca bir uç verilmişse ya da hiçbir uç verilmemişse oran yeniden $\frac32$'dir (@exr:trsp-one-end). İki uç için, oranı $\frac32$ olan bir algoritma ancak 2019'da Zenklusen'den geldi [@zenklusen2019]. Traub, Vygen ve Zenklusen 2020'de yolun turdan hiç de zor olmadığını ispatladı. Turlar için oranı $\rho$ olan bir algoritmadan, her sabit $\varepsilon > 0$ için, yollar için oranı $\rho + \varepsilon$ olan bir algoritma elde ederler [@traubvygenzenklusen2020]. Bu iki sonucu ispatsız ifade ediyoruz.

## Tek yönlü yollar

Şimdi maliyetler yöne bağlıdır, çünkü bazı yollar diktir ya da yalnızca bir şeridi vardır. Bu probleme **asimetrik gezgin satıcı problemi** (asymmetric travelling salesman problem) denir. Onda farklı köşelerin her sıralı $(u, v)$ ikilisinin bir $c(u, v) \ge 0$ maliyeti vardır ve şu geçerlidir:
$$ c(u, w) \le c(u, v) + c(v, w) . $$ {#eq:trsp-directed-triangle}
Bir tur, bütün köşelerden geçen yönlü bir döngüdür; $n = 2$ için ise öbür köşeye gidiş ve dönüştür. İşte beş kasaba. Satır gidişin başlangıcı, sütun sonudur.

| | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| 1 | 0 | 2 | 7 | 9 | 7 |
| 2 | 2 | 0 | 5 | 7 | 9 |
| 3 | 6 | 8 | 0 | 2 | 4 |
| 4 | 4 | 6 | 4 | 0 | 2 |
| 5 | 8 | 10 | 2 | 4 | 0 |

Şimdi bir ağaç işe yaramaz, çünkü aynı maliyetle geri yürüyemeyiz. Başka neyi bulmak kolaydır? Her kasaba, kendisinden sonra gelen bir kasaba gerektirir. Bu yüzden her satır için bir sütun seçin; farklı satırlar için farklı sütunlar olsun ve hiçbir zaman köşegendeki eleman seçilmesin. Bu bir atama problemidir ve onu Macar yöntemi çözer (@alg:wmat-hungarian). Cevap, her kasabayı bir kez içeren yönlü döngülerin bir kümesidir, yani bir *döngü örtüsüdür*. Bir örtüde bir döngünün yalnızca iki kasabası olabilir.

::: example ex:trsp-five-directed (İki yineleme)
Beş kasabanın en ucuz örtüsünün döngüleri 1, 2, 1 ve 3, 4, 5, 3'tür. $4 + 6 = 10$'a mal olur. Her döngüden bir kasabayı, 1 ve 3'ü, tutun ve öbürlerini şimdilik unutun. Bu iki kasabanın en ucuz örtüsü, $7 + 6 = 13$'e mal olan 1, 3, 1 döngüsüdür. Bütün yayları bir araya koyun. 1 kasabası hem 1, 2, 1 hem 1, 3, 1 döngüsü üzerindedir ve 3 kasabası kalanı bağlar. Euler devresi, maliyeti 23 olan 1, 2, 1, 3, 4, 5, 3, 1'dir. Kestirmeler, $2 + 5 + 2 + 2 + 8 = 19$'a mal olan 1, 2, 3, 4, 5, 1 turunu verir. Bu bir en iyi turdur.
:::

Genel yöntem Frieze, Galbiati ve Maffioli'dendir [@friezegalbiatimaffioli1982]. Bunu bir kasaba kalana kadar yineler.

::: theorem thm:trsp-asymmetric (Frieze, Galbiati ve Maffioli 1982) {lean="none: Mathlib has no assignment problem with costs; checked by the Go tests"}
$n \ge 2$ olsun ve $c$, @eq:trsp-directed-triangle eşitsizliğini sağlasın. $V_1 = V$ ile başlayın. $\lvert V_i \rvert \ge 2$ olduğu sürece $V_i$'nin bir en ucuz döngü örtüsünü bulun ve $V_{i+1}$, bu örtünün her döngüsünden bir köşe içersin. Bütün örtülerin bütün yaylarının bir Euler devresini alın ve kestirmeleri kullanın. Bu, $O(n^3)$ adımda maliyeti en çok $\lfloor \log_2 n \rfloor \cdot \operatorname{opt}$ olan bir tur verir.
:::

::: proof
*Yinelemelerin sayısı.* Bir örtünün her döngüsünün en az iki köşesi vardır, dolayısıyla $\lvert V_{i+1} \rvert \le \frac12 \lvert V_i \rvert$'dir. Son yineleme $r$ numaralı yineleme olsun. O zaman $2 \le \lvert V_r \rvert \le n / 2^{r-1}$'dir, dolayısıyla $2^r \le n$ ve $r \le \lfloor \log_2 n \rfloor$'dir.

*Bir yinelemenin maliyeti.* Bir en iyi tur alın ve $V_i$'de olmayan bütün köşeleri çıkarın. @lem:trsp-shortcut içindeki gibi, bu türden her adım iki $u, w, v$ adımının yerine bir $u, v$ adımı koyar ve @eq:trsp-directed-triangle gereğince daha pahalı değildir. Sonuç, $V_i$'den geçen yönlü bir döngüdür; $\lvert V_i \rvert = 2$ ise iki yaydır. Demek ki sonuç, $V_i$'nin maliyeti en çok $\operatorname{opt}$ olan bir döngü örtüsüdür ve en ucuz örtü en çok bu kadara mal olur.

*Euler devresi.* Her örtüde $V_i$'nin her köşesine giren bir yay ve ondan çıkan bir yay vardır. Demek ki bütün örtülerin birleşiminde bu iki sayı her köşede eşittir. Birleşim bağlantılıdır: $i$ yinelemesinde bırakılan bir köşe, $V_{i+1}$'in bir köşesiyle aynı döngü üzerindedir ve son yinelemeden sonra yalnızca bir köşe kalır. @thm:dig-euler-directed gereğince bir Euler devresi vardır. En çok $r \cdot \operatorname{opt}$'a mal olur ve kestirmeler onu daha pahalı yapmaz.

*Süre.* Macar yöntemi $m$ köşe için $O(m^3)$ adım gerektirir (@thm:wmat-egervary). Büyüklükler en çok $n, \frac n2, \frac n4, \dots$'tür ve küplerin toplamı en çok $\frac87 n^3$'tür.
:::

Köşegendeki elemanları kullanmayan bir örtü, programda yalnızca bir satır daha demektir.

```go file=examples/C7/tour/directed.go region=cover
c := make([][]int, len(towns))
for i, u := range towns {
    for _, v := range towns {
        c[i] = append(c[i], d[u][v])
    }
    c[i][i] = matching.None // no town is its own successor
}
next, _, _, _, _ := matching.Hungarian(c)
```

Bir örneğin bütün maliyetleri simetrikse yöntem hâlâ işler, ama Kısım 12.3'ten çok daha kötü olabilir. Haritada en ucuz örtü 36'ya mal olur. Döngüleri A, B, E, H ile C, F ve D, G'dir. Böyle örtüleri @exr:trsp-assignment alıştırmasında incelersiniz.

## Bilinenler

$\log_2 n$ oranı yavaş büyür, ama büyümesinin hiçbir sınırı yoktur. Neredeyse kırk yıl boyunca kimse, yönlü maliyetler için sabit bir oranın olanaklı olup olmadığını bilmiyordu. Svensson, Tarnawski ve Végh olanaklı olduğunu ispatladı [@svenssontarnawskivegh2020]. Bunu ve tablonun öbür sonuçlarını ispatsız ifade ediyoruz. İlk sütun, her zaman üçgen eşitsizliğiyle, problemin adını verir.

| Problem | Oran | Kaynak |
| --- | --- | --- |
| iki ucu verilmiş yol | $\frac32$ | [@zenklusen2019] |
| yönlü maliyetler | bir sabit, 506 | [@svenssontarnawskivegh2020] |
| yönlü maliyetler | $22 + \varepsilon$ | [@traubvygen2022] |
| yönlü maliyetler | $17 + \varepsilon$ | [@traubvygen2024] |
| düzlemde noktalar, düz uzaklıklarla | $1 + \varepsilon$ | [@arora1998] |

Son satır Arora'nın bir teoremidir. Her sabit $\varepsilon > 0$ için düzlemdeki noktalar için polinom zamanlı bir algoritma vardır, ama $\varepsilon$ küçüldükçe süresi hızla büyür. 2026 tarihli iki ön baskı, yönlü maliyetler için daha küçük sabitler iddia eder: 15'in altında bir oran [@vygen2026] ve yaklaşık 12.26'lık bir oran [@hajiaghayiyun2026]. Onlara 27 Aralık 2026'da yeniden baktık. Hakem incelemesinden geçmemişlerdi ve bu bölümde hiçbir şey onları kullanmaz.

::: check chk:trsp-variants
1. Bir sürücü A'dan başlıyor ve F'de bitiriyor. 31 km'lik ağaç için haritanın hangi kasabaları yanlıştır?
2. Hoogeveen'in teoreminde $T$, $s$'den $t$'ye bir yol olsun. $W$ nedir ve algoritma ne döndürür?
3. Yönlü maliyetleri olan 100 kasaba için en çok kaç yineleme olabilir?
4. Beş kasaba için 5, 4, 3, 2, 1, 5 turunun maliyetini hesaplayın.
:::
