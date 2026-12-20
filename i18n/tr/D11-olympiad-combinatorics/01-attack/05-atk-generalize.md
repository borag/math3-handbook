---
title: Kolaylaştırmak için genelleştirin
source: content/D11-olympiad-combinatorics/01-attack/05-atk-generalize.md
source_hash: "7030dcbf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kulağa yanlış gelir ama genel bir soruyu yanıtlamak, özel bir soruyu yanıtlamaktan çoğu zaman daha kolaydır. Pólya buna mucidin paradoksu dedi [@polya2014]. Genel bir önerme ispata üzerinde çalışacak daha çok malzeme verir. Bir tümevarımda daha güçlü bir önerme, bir sonraki adım için daha güçlü bir hipotezdir. Genel bir kural adım adım ispatlanabilir, oysa özel durum tutunacak bir yer vermez.

## Tümevarım için daha güçlü bir önerme

::: example ex:atk-inverse-squares-weak (Tümevarıma direnen bir sınır)
Her $n \ge 1$ için şunu gösterin:
$$ 1 + \frac{1}{4} + \frac{1}{9} + \dots + \frac{1}{n^2} < 2 . $$
:::

Toplama $s(n)$ deyin. Tümevarımı deneyin. Başlangıç adımı doğrudur: $s(1) = 1 < 2$. Adım için $s(n) < 2$ olduğunu varsayın. O zaman $s(n + 1) = s(n) + \frac{1}{(n+1)^2} < 2 + \frac{1}{(n+1)^2}$ olur ve bu $s(n + 1) < 2$ olduğunu göstermez. $s(n) < 2$ hipotezi hiç boşluk bırakmaz: $s(n)$'nin 2'nin biraz altında olmasına izin verir ve o zaman her pozitif terim toplamı 2'nin üstüne iter.

Bu yüzden bir sonraki terim için boşluk bırakan bir hipoteze ihtiyacımız var ve bu boşluk $n$ büyüdükçe küçülmelidir. $g(n) > 0$ olmak üzere $s(n) \le 2 - g(n)$ biçiminde bir önerme, adım işlerse, işimizi görür. $g(n) = 1/n$ deneyin. $n = 1$ için sınır $2 - 1 = 1 = s(1)$ olur, yani başlangıç adımı eşitlikle sağlanır ve $n$ büyüdükçe $g(n)$ sıfıra gider.

::: proposition prop:atk-inverse-squares (Daha güçlü bir sınır)
Her $n \ge 1$ için
$$ 1 + \frac{1}{4} + \dots + \frac{1}{n^2} \le 2 - \frac{1}{n} . $$
Özel olarak toplam 2'den küçüktür.
:::

::: proof
$n = 1$ için iki taraf da 1'dir. Sınırın $n$ için doğru olduğunu varsayın. O zaman şu olur:
$$ s(n + 1) \le 2 - \frac{1}{n} + \frac{1}{(n+1)^2} , $$
ve bunun en çok $2 - \frac{1}{n+1}$ olmasını istiyoruz. Bu, şu eşitsizlikle aynı şeydir:
$$ \frac{1}{(n+1)^2} \le \frac{1}{n} - \frac{1}{n+1} = \frac{1}{n(n+1)} , $$
ve bu eşitsizlik $n(n+1) \le (n+1)^2$ olduğu için doğrudur. Böylece sınır $n + 1$ için de geçerlidir.
:::

::: lean prop:atk-inverse-squares
:::

Hipotez daha güçlü olduğu için daha güçlü önerme ispatlaması daha kolay çıktı. @fig:atk-strengthen toplamları $2 - 1/n$ sınırıyla karşılaştırıyor. Doğru güçlendirmeyi bulmak biraz denemek ister. İhtiyacınız olan adımı yazın, bunun hipotezden ne istediğine bakın ve hipotezi buna uyacak biçimde seçin. Burada adım $\frac{1}{(n+1)^2} \le g(n) - g(n+1)$ koşulunu istedi ve $g(n) = 1/n$ en basit seçimdi.

::: figure fig:atk-strengthen {fig=d11-atk-strengthen}
$s(n) = 1 + \frac14 + \dots + \frac{1}{n^2}$ toplamları (dolu noktalar) ve $2 - \frac{1}{n}$ sınırı (içi boş noktalar). Sınır toplama eşit başlar ve onun üstünde kalır, aradaki fark büyür. Kesikli çizgi, zayıf önermenin kullandığı 2 yüksekliğidir.
:::

::: pitfall pit:atk-too-strong
Bir güçlendirme fazla ileri gidebilir. $s(n) \le 2 - \frac{2}{n}$ sınırı daha $n = 1$ için yanlıştır. $s(n) \le \frac{3}{2} - \frac{1}{2n}$ sınırı $n = 1$ ve $n = 2$ için doğrudur ama $n = 3$ için yanlıştır, çünkü $s(3) \approx 1.361 > 1.333$. Daha güçlü bir önermeyi ispatlamaya çalışmadan önce, Kısım 2'deki gibi küçük durumlarda deneyin.
:::

## Genel bir kuralla çember

Açılıştaki resmin çemberine dönüyoruz. Yalnızca bir çember üzerindeki noktalara bakarsak $n$ nokta için bölgeleri saymak zordur. Bu yüzden daha genel bir soru soruyoruz: kirişler, nerede olurlarsa olsunlar, kaç bölge oluşturur? Burada kiriş, iki ucu çemberin üzerinde olan bir doğru parçasıdır. Daire içindeki hiçbir noktanın üç kirişin üzerinde birden bulunmadığı herhangi bir sonlu kiriş kümesi alın. Yanıt yalnızca iki sayıya bağlı çıkıyor: kaç kiriş olduğu ve kaç kez kesiştikleri.

::: lemma lem:atk-chords (Kirişlerden oluşan bölgeler)
Bir çemberin $m$ kirişini, dairenin içindeki hiçbir nokta kirişlerden üçünün ya da daha fazlasının üzerinde olmayacak biçimde çizin ve $c$, dairenin içinde iki kirişin kesiştiği noktaların sayısı olsun. O zaman kirişler daireyi tam olarak $1 + m + c$ bölgeye ayırır.
:::

Kuralı küçük durumlarda kontrol edin: bir kiriş $1 + 1 + 0 = 2$ bölge verir, kesişen iki kiriş $1 + 2 + 1 = 4$ bölge verir ve kesişmeyen iki kiriş $1 + 2 + 0 = 3$ bölge verir. Kural her türlü kirişe izin verdiği için onu her seferinde bir kiriş ekleyerek ispatlayabiliriz. $n$ noktalık özel durumda böyle bir adım yoktur.

::: proof
Önce bölgeleri tarif edelim. Bir kirişin doğrusu daireyle yalnızca kirişin kendisinde kesişir, çünkü kirişin uçları çemberin üzerindedir. Böylece kiriş, dairenin kalanını doğrusunun iki açık tarafına ayırır. Hiçbir kirişin üzerinde olmayan bir daire noktası, her kiriş için doğrusunun bir tarafındadır. Böyle iki nokta, ancak ve ancak her kirişin aynı tarafında bulunuyorlarsa aynı bölgededir. Her doğrunun aynı tarafındalarsa aralarındaki doğru parçası hiçbir kirişi kesmez. Bir doğrunun farklı taraflarındalarsa, aralarındaki daire içindeki her yol o kirişi keser. Dolayısıyla her bölge, açık dairenin bütün doğruların belirli taraflarında kalan kısmıdır ve bir dairenin yarı düzlemlerle kesişimi olarak dışbükey bir kümedir.

Şimdi kirişleri tek tek çizelim. İlk kirişten önce tek bölge vardır: daire. Bazı kirişler çizilmiş olsun ve yeni kiriş bunlardan $j$ tanesini dairenin içinde kessin. $j$ kesişim noktası birbirinden farklıdır, çünkü hiçbir nokta üç kirişin üzerinde değildir, bu yüzden yeni kirişi $j + 1$ parçaya ayırırlar. Her parça eski kirişlerden hiçbirini kesmez, bu yüzden bir eski bölgenin içindedir ve o bölgeyi bir yanından öbür yanına geçer. Bölge dışbükey olduğundan yeni kirişin doğrusu onu iki dışbükey parçaya ayırır. İki parça aynı bölgede olamaz: bölge dışbükey olduğundan yeni kirişin iki parça arasındaki kısmını da içerirdi, ama o kısım bir kesişim noktası içerir ve bu nokta eski bir kirişin üzerindedir. Böylece yeni kiriş tam olarak $j + 1$ eski bölgeyi ikiye böler ve $j + 1$ bölge ekler. @fig:atk-chord-add, $j = 3$ olan bir adımı gösteriyor.

Her kesişim noktası tam olarak iki kirişin üzerindedir, bu yüzden bir kez, iki kirişinden sonra çizileni eklerken sayılır. Kirişler üzerinden toplarsak sonda bölge sayısı şudur:
$$ 1 + \sum_{\text{kirişler}} (j + 1) = 1 + m + c . $$
:::

::: figure fig:atk-chord-add {fig=d11-atk-chord-add}
Vurgu renginde çizilen yeni kiriş, dört eski kirişin üçünü kesiyor. Üç kesişim noktası onu dört parçaya ayırıyor ve parçalar kiriş boyunca numaralanmış. Her parça bir eski bölgeyi geçer ve onu ikiye böler, böylece bölge sayısı $1 + 4 + 4 = 9$'dan $1 + 5 + 7 = 13$'e çıkar.
:::

Şimdi özel durum bir kesişim sayımıdır.

::: proposition prop:atk-circle-regions (Çember üzerindeki noktalar)
Bir çember üzerine $n$ nokta koyun ve aralarındaki bütün kirişleri, dairenin içinde üç kiriş aynı noktadan geçmeyecek biçimde çizin. O zaman kirişler daireyi
$$ R(n) = 1 + \binom{n}{2} + \binom{n}{4} $$
bölgeye ayırır.
:::

::: proof
Her nokta çifti için bir tane olmak üzere $m = \binom{n}{2}$ kiriş vardır. Bir ucu ortak olan iki kiriş yalnızca çember üzerinde buluşur. Çember üzerinde bu sırayla $A, B, C, D$ olan dört farklı uca sahip iki kiriş alın. Bunlar, ancak ve ancak $ABCD$ dışbükey dörtgeninin köşegenleri $AC$ ve $BD$ ise daire içinde kesişir. Dört noktayı ikişer ikişer eşleştirmenin diğer iki yolu, kesişmeyen $AB, CD$ ya da $AD, BC$ kenarlarını verir. Böylece noktaların her 4 elemanlı kümesi tam olarak bir kesişim verir ve kirişlerle ilgili koşul gereğince farklı kümeler farklı kesişim noktaları verir. Dolayısıyla $c = \binom{n}{4}$ olur ve @lem:atk-chords formülü verir.
:::

Formül $n = 1, \dots, 10$ için $1, 2, 4, 8, 16, 31, 57, 99, 163, 256$ değerlerini verir. Alıştırmalar, ilk beş değerin neden 2'nin kuvveti olduğunu gösteriyor ve @lem:atk-chords sonucunu, üç kirişin merkezde buluştuğu @fig:atk-circle-six içindeki altıgene genişletiyor.

`examples/D11/smallcases` içindeki `CircleRegions` programı bölgeleri üçüncü bir yoldan sayar: kesişim noktalarını bulur, çizimin düzlem çizgesini kurar ve Euler formülünü kullanır; bu formül D1 Bölüm 13'teki @thm:euler-formula teoremidir. Rastgele noktalarda @prop:atk-circle-regions ile uyuşur, düzgün bir altıgenin köşelerinde ise 30 verir.

Bu kısmın iki parçasında da genel önerme kendi başına bir amaç değildi. Bir araçtı ve özel durum ondan kendiliğinden çıktı.

::: check chk:atk-generalize
1. $n \ge 2$ için $s(n) \le \frac{7}{4} - \frac{1}{n}$ olduğunu tümevarımla gösterin ve her $n \ge 1$ için $s(n) < \frac{7}{4}$ sonucunu çıkarın.
2. İki kiriş kesişiyor ve üçüncü bir kiriş ikisini de farklı iki noktada kesiyor. Kaç bölge vardır? @lem:atk-chords ile kontrol edin.
3. @prop:atk-circle-regions ile $R(7)$ ve $R(8)$ değerlerini hesaplayın.
:::
