---
title: Dışbükey örtüler
source: content/D11-olympiad-combinatorics/10-combinatorial-geometry/01-cgeo-hull.md
source_hash: "b06962df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzlemdeki bir nokta kümesi, kendi iki noktası arasındaki doğru parçasını her zaman içeriyorsa dışbükeydir. Bir disk, bir üçgen ve bir yarı düzlem dışbükeydir. Bir çokgenin içi, kenarlarıyla birlikte dışbükey bir küme ise çokgen dışbükeydir. Bu bölümde sonlu bir nokta kümesinin hiçbir üç noktası bir doğru üzerinde değilse küme genel konumdadır. Bölüm 5 ayrıca iki noktanın aynı $x$-koordinatına sahip olmamasını da istemişti. Burada buna ihtiyacımız yok.

## Sonlu bir kümenin köşeleri

$S$ sonlu bir nokta kümesi olsun. $S$'nin bir $p$ noktasından geçen öyle bir doğru varsa ki $S$'nin diğer bütün noktaları bu doğrunun kesin olarak bir tarafında kalıyorsa, $p$ noktasına $S$'nin köşesi denir. $S$ içinde $x$-koordinatı en küçük olan ve bunlar arasında $y$-koordinatı en küçük olan nokta her zaman bir köşedir. Bunu görmek için bu noktadan geçen düşey doğruyu biraz döndürün. Böylece düşey doğru üzerinde onun üstünde kalan noktalar sağ tarafa geçer.

$S$'nin köşeleri, kümenin çevresindeki sırayla birleştirilirse $S$'yi içeren dışbükey bir çokgen oluşur. Bu çokgen $S$'nin dışbükey örtüsüdür ve köşeleri $S$'nin köşeleridir. @fig:cgeo-hull bir kümeyi ve örtüsünü gösteriyor. $S$'nin noktalarındaki çivilerin etrafına gerilen bir lastik bant örtünün biçimini alır. Bu olguları çalışma olgusu olarak kullanıyoruz. Aşağıdaki monoton zincir örtüyü kurar ve böylece örtünün var olduğunu gösterir.

::: figure fig:cgeo-hull {fig=d11-cgeo-hull}
Solda: on iki nokta ve dışbükey örtüleri. Köşeler dolu noktalardır. İçi boş her nokta, üç köşenin oluşturduğu bir üçgenin içinde yer alır. Sağda: soldan sağa kurulan monoton zincirin alt zinciri. Yeni $r$ noktası son kenarla birlikte sağa dönüş yapar, bu yüzden $q$ noktası zincirden çıkar (kesikli kenarlar) ve zincir $r$'ye devam eder.
:::

$S$'nin diğer noktalarının oluşturduğu bir üçgenin içindeki nokta köşe değildir. Genel konumdaki noktalar için bunun karşıtı da doğrudur ve bu, yalnızca üçgenleri kullanan bir test verir.

::: proposition prop:cgeo-corner (Köşeler ve üçgenler)
$S$ genel konumda sonlu bir nokta kümesi ve $p$, $S$'nin bir noktası olsun. O zaman $p$, ancak ve ancak köşeleri $S$'nin diğer üç noktası olan hiçbir üçgenin içinde bulunmuyorsa $S$'nin bir köşesidir.
:::

::: proof
Önce $p$'nin $abc$ üçgeninin içinde olduğunu varsayalım. Burada $a$, $b$ ve $c$, $S$'nin diğer noktalarıdır. $\ell$, $p$'den geçen bir doğru olsun. $a$, $b$ ve $c$ noktaları $\ell$'nin kesin olarak bir tarafında yer alsaydı, bu açık yarı düzlem dışbükey olduğu için bütün üçgeni içerirdi. Oysa $p$, $\ell$ üzerindedir. Demek ki $p$'den geçen hiçbir doğrunun diğer bütün noktaları tek tarafta değildir ve $p$ bir köşe değildir.

Şimdi $p$'nin köşe olmadığını varsayalım ve $S$'nin başka bir $a$ noktasını alalım. $S$'nin hiçbir üçüncü noktası $pa$ doğrusu üzerinde değildir. $p$ ve $a$ dışındaki bütün noktaların bu doğrunun kesin olarak bir tarafında olduğunu varsayalım. O zaman doğruyu $p$ etrafında biraz döndürebiliriz. Böylece $a$ aynı tarafa geçer ve başka hiçbir nokta doğruyu aşmaz. O durumda $p$ bir köşe olurdu. Demek ki $S$'nin noktaları $pa$ doğrusunun her iki tarafında da vardır.

Her ışının açısını, $p$'den $a$'ya giden ışından başlayarak saat yönünün tersine ölçelim. $p$'den $a$'ya giden doğrunun solundaki noktaların açıları $0°$ ile $180°$ arasındadır, sağındaki noktaların açıları $180°$ ile $360°$ arasındadır. $b$, solda en büyük $\beta$ açısına sahip nokta, $c$ ise sağda en küçük $\gamma$ açısına sahip nokta olsun. Bütün noktalar $[0°, \beta]$ aralığındaki ya da $[\gamma, 360°)$ aralığındaki açılardadır.

$\gamma - \beta \ge 180°$ ise $p$'den çıkan bütün ışınlar, $\gamma$'dan $\beta$'ya kadar uzanan $360° - (\gamma - \beta) \le 180°$ büyüklüğünde bir açının içinde kalır. Eşitlik, $b$, $p$ ve $c$ noktalarını bir doğru üzerine koyardı ve genel konum buna izin vermez. Demek ki bütün ışınlar $180°$'den küçük bir açının içindedir. Bu açının dışında kalıp $p$'den geçen bir doğrunun bir tarafında diğer bütün noktalar yer alır. O zaman $p$ bir köşe olurdu, bu ise yanlıştır. Dolayısıyla $\gamma - \beta < 180°$.

$a$, $b$ ve $c$ noktalarına giden ışınlar arasındaki üç açı $\beta$, $\gamma - \beta$ ve $360° - \gamma$'dır ve her biri $180°$'den küçüktür. $p$'den çıkan, aralarındaki üç açının hepsi $180°$'den küçük olan üç ışın, $p$'den geçen bir doğrunun sınırladığı bir yarı düzlemde yer almaz. Bu yüzden $p$, $abc$ üçgeninin içindedir.
:::

Sonlu bir kümenin her noktası bir köşe ise küme dışbükey konumdadır. $S$'nin bir köşesi, onu içeren $S$'nin her alt kümesinin de köşesidir, çünkü aynı doğru işe yarar. Böylece @prop:cgeo-corner dört noktalı bir test verir.

::: corollary cor:cgeo-four (Dört nokta karar verir)
Genel konumdaki sonlu bir küme, ancak ve ancak her dört noktası dışbükey konumdaysa dışbükey konumdadır.
:::

::: proof
Küme dışbükey konumdaysa her alt kümesi de dışbükey konumdadır. Bir $p$ noktası köşe değilse @prop:cgeo-corner, $p$'nin $abc$ üçgeninin içinde olduğu üç başka nokta $a$, $b$, $c$ verir. O zaman $a$, $b$, $c$, $p$ dört noktası dışbükey konumda değildir.
:::

Demek ki bir kümede $n$ köşeli bir dışbükey çokgen, ancak ve ancak kümenin, hiçbiri öteki üçünün oluşturduğu bir üçgenin içinde bulunmayan $n$ noktası varsa gizlidir. Bölüm 5, genel konumdaki beş noktanın her zaman dışbükey bir dörtgen içerdiğini (@prop:php-klein) ve $\binom{2n-4}{n-2} + 1$ noktanın dışbükey bir $n$-gen içerdiğini (@cor:php-convex-polygon) ispatlamıştı. Sonraki örnek, Bölüm 4'teki tarzda ekstremal bir seçim kullanır.

::: example ex:cgeo-empty-triangle (Boş bir üçgen)
Genel konumdaki $n \ge 3$ noktalı her kümede, üçgeninin içinde kümenin başka hiçbir noktası bulunmayan üç nokta vardır.

Üçgenlerin sayısı sonludur ve hiçbir üç nokta bir doğru üzerinde olmadığı için her üçgenin alanı pozitiftir. Alanı en küçük olan bir $abc$ üçgenini alın. Kümenin bir $d$ noktası bu üçgenin içinde olsaydı, $abd$ üçgeni $abc$ içinde kalır ve daha küçük bir alana sahip olurdu. Demek ki $abc$ boştur.
:::

## Monoton zincir

Örtüyü hesaplamak için bir dönüşün yönünü belirleyen bir teste ihtiyacımız var. $o$, $a$, $b$ noktaları için şunu tanımlayalım:

$$\operatorname{cross}(o, a, b) = (a_x - o_x)(b_y - o_y) - (a_y - o_y)(b_x - o_x).$$ {#eq:cgeo-cross}

Bu, $oab$ üçgeninin işaretli alanının iki katıdır. $o \to a \to b$ yolu sola, yani saat yönünün tersine dönüyorsa pozitif, sağa dönüyorsa negatif, üç nokta bir doğru üzerindeyse sıfırdır. Test yalnızca çarpım ve farklar kullanır, bu yüzden tam sayı koordinatlar için kesindir.

A. M. Andrew'un monoton zinciri noktaları soldan sağa sıralar, önce örtünün alt kısmını, sonra üst kısmını kurar [@andrew1979].

::: algorithm alg:cgeo-hull (Monoton zincir)
1. noktaları $x$'e göre sıralayın, $x$-koordinatları eşitse $y$'ye göre sıralayın
2. alt zincir: noktaları bu sırayla alın. Bir $r$ noktasını eklemeden önce, zincirin sonunda iki nokta $q'$, $q$ varken ve $\operatorname{cross}(q', q, r) \le 0$ iken zincirin son noktasını çıkarın. Sonra $r$'yi ekleyin
3. üst zincir: noktaları ters sırayla alın ve aynı zincire aynı kuralla devam edin, ama alt zincirin hiçbir noktasını çıkarmayın
4. zincirin son noktası yine ilk noktadır. Onu atın. Zincir köşeleri saat yönünün tersine sıralar
:::

Alt zincirde $q'$, $q$, $r$ sağa dönüyorsa ya da düz gidiyorsa $q$ zincirden çıkar. O zaman $q$, soldan sağa doğru $q'$ ile $r$ arasında kalan $q'r$ doğru parçasının üzerinde ya da üstündedir. $q$'dan geçen ve düşey olmayan her doğrunun üzerinde ya da altında $q'$ veya $r$ vardır. Bu yüzden bu doğruların hiçbirinde şimdiye kadar okunan bütün noktalar kesin olarak doğrunun üstünde değildir ve $q$ alt kısmın bir köşesi değildir. Kalan noktalar yalnızca sola dönüş yapar ve zincir, şimdiye kadar okunan noktaların örtüsünün alt sınırıdır. Ayrıntıları @exr:cgeo-chain-proof ister, @fig:cgeo-hull bir çıkarmayı gösterir. examples/D11/hull programı algoritmayı izler.

```go file=examples/D11/hull/hull.go region=chain
var h []Point
for _, a := range p {
    for len(h) >= 2 && Cross(h[len(h)-2], h[len(h)-1], a) <= 0 {
        h = h[:len(h)-1]
    }
    h = append(h, a)
}
lower := len(h) + 1
for i := len(p) - 2; i >= 0; i-- {
    a := p[i]
    for len(h) >= lower && Cross(h[len(h)-2], h[len(h)-1], a) <= 0 {
        h = h[:len(h)-1]
    }
    h = append(h, a)
}
```

Her nokta zincire en çok iki kez girer, her kısımda bir kez, ve her çıkarma bir girişi geri alır. Bu yüzden sıralamadan sonraki iş $n$ ile doğrusaldır ve sıralama $O(n \log n)$ adım sürer. Programın testleri, genel konumdaki rastgele kümelerde köşeleri @prop:cgeo-corner içindeki üçgen testiyle karşılaştırır.

::: check chk:cgeo-hull
1. $S$, $(0, 0)$, $(4, 0)$, $(4, 4)$, $(0, 4)$, $(1, 2)$, $(3, 2)$ noktalarının kümesi olsun. Hangi noktalar köşedir? Diğer her nokta için, onu içeren, $S$'nin üç noktasından oluşan bir üçgen söyleyin.
2. @alg:cgeo-hull algoritmasının alt zincirini $(0, 0)$, $(1, 2)$, $(2, 1)$, $(3, 3)$, $(4, 0)$ noktaları üzerinde çalıştırın. Hangi noktaları ve ne zaman çıkarır?
3. Beş nokta genel konumdadır. Bunlardan tam olarak üçü köşe olabilir mi? Tam olarak ikisi?
4. @ex:cgeo-empty-triangle ispatı için genel konum neden gereklidir?
:::
