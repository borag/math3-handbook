---
title: Sprague-Grundy teoremi
source: content/D11-olympiad-combinatorics/12-games/05-cgt-sprague-grundy.md
source_hash: "98565498"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birkaç yığınlı Nim, yan yana oynanan tek yığınlı oyunlardan oluşur. Birçok oyun bu biçimde bölünür. Kısım 6'daki Kayles oyununda bir hamle bir sıra lobutu iki sıraya ayırabilir ve bundan sonra iki sıra ayrı birer oyundur. Böyle oyunları çözmek için parçaların nasıl birleştiğini bilmemiz gerekir. Bu kısım, her parçanın tek bir Nim yığını gibi davrandığını ve parçaların Nim toplamıyla birleştiğini gösterir.

## Oyunların toplamı

::: definition def:cgt-sum (Oyunların toplamı)
$G$ ve $H$ tarafsız oyunlar olsun. **Oyunların toplamı** (sum of games) olan $G + H$ oyununun bir konumu, $G$'nin bir $x$ konumu ile $H$'nin bir $y$ konumundan oluşan $(x, y)$ ikilisidir. Bir hamle iki oyundan birini seçer ve hamleyi orada yapar. Yani $(x, y)$ konumunun seçenekleri, $x'$ konumu $x$'in bir seçeneği olmak üzere $(x', y)$ ikilileri ile $y'$ konumu $y$'nin bir seçeneği olmak üzere $(x, y')$ ikilileridir.
:::

$(x, y)$ konumu, hem $x$ hem de $y$ uç konum olduğunda uç konumdur. Daha çok oyunun toplamı da aynı biçimde tanımlanır ve $k$ yığınlı Nim, tek yığınlı $k$ oyunun toplamıdır. Toplam yine sonludur, çünkü her hamle parçalardan birinde en uzun oynanışı kısaltır.

$x$ ve $y$ konumlarının sonuçları $(x, y)$ konumunun sonucunu belirlemez. 1 ve 2 taşlı iki Nim yığınının ikisi de N-konumudur. Toplamları da bir N-konumudur, çünkü 2'den 1'e giden hamle iki eşit yığın bırakır. 2 ve 2 taşlı iki yığın da N-konumudur ama toplamları bir P-konumudur. Bu yüzden her parça hakkında P ya da N etiketinden daha ince bir bilgiye ihtiyacımız var.

## Grundy değeri

::: definition def:cgt-mex (Mex)
Doğal sayılardan oluşan sonlu bir $S$ kümesinin **mex** değeri, $S$'de bulunmayan en küçük doğal sayıdır. Bunu $\operatorname{mex} S$ ile yazarız.
:::

::: lean def:cgt-mex
:::

Ad, İngilizce “minimum excluded” (dışarıda kalan en küçük) ifadesinin kısaltmasıdır. Örneğin $\operatorname{mex} \{0, 1, 3\} = 2$, $\operatorname{mex} \{1, 2\} = 0$ ve $\operatorname{mex} \emptyset = 0$. Mex vardır, çünkü $S$'de bulunmayan doğal sayılar boş olmayan bir küme oluşturur ve [[well-ordering-principle|iyi sıralama ilkesi]] geçerlidir.

::: definition def:cgt-grundy (Grundy değeri)
$x$, sonlu bir tarafsız oyunun konumu olsun. $x$'in **Grundy değeri** (Grundy value) şudur:
$$ \mathcal{G}(x) = \operatorname{mex} \{ \mathcal{G}(y) : y \text{ şunun bir seçeneği: } x \} . $$ {#eq:cgt-grundy}
:::

::: lean def:cgt-grundy
:::

Tanım özyinelemelidir ve @thm:cgt-zermelo etiketleriyle aynı nedenle tutarlıdır: $x$'in her $y$ seçeneğinde en uzun oynanış daha kısadır, bu yüzden değeri önce tanımlanır. Bir uç konumun değeri $\operatorname{mex} \emptyset = 0$'dır. @fig:cgt-mex, çizgesiyle verilen bir oyunu ve her köşedeki değeri gösteriyor.

::: figure fig:cgt-mex {fig=d11-cgt-mex}
Bir köşede bir pul durur ve bir hamle onu bir ok boyunca aşağı kaydırır. Her köşedeki sayı o köşenin Grundy değeridir, yani oklarının uçlarındaki değerlerin mex'idir. En üstteki köşenin okları 3, 1 ve 0 değerlerine gider, bu yüzden değeri 2'dir. Boyalı köşelerin değeri 0'dır ve bunlar P-konumlarıdır.
:::

Nim'de $n$ taşlı bir yığının seçenekleri $0, 1, \dots, n - 1$ yığınlarıdır. Tümevarımla bunların değerleri $0, 1, \dots, n - 1$ olur, bu yüzden yığının değeri $n$'dir. $S = \{1, 2\}$ olan çıkarma oyununda değerler $0, 1, 2, 0, 1, 2, \dots$ dizisidir, yani $n$'nin 3'e bölümünden kalan.

Mex'ten iki olgu hemen çıkar. $\mathcal{G}(x) = g$ olsun.

1. Her $h < g$ için $x$'in değeri $h$ olan bir seçeneği vardır.
2. $x$'in hiçbir seçeneğinin değeri $g$ değildir.

Bazı seçeneklerin değerleri $g$'den büyük olabilir. Bu anlamda değeri $g$ olan bir konum, her daha küçük yığına gidebilen $g$ taşlık bir Nim yığını gibi görünür ve fazladan seçenekler bunu değiştirmez. Değerin ilk kullanımı etikettir.

::: lemma lem:cgt-grundy-zero (Değer 0 ise P-konumu)
Bir $x$ konumu, ancak ve ancak $\mathcal{G}(x) = 0$ ise bir P-konumudur.
:::

::: proof
$P$, değeri 0 olan konumların kümesi olsun. $\mathcal{G}(x) = 0$ ise 2. olguya göre hiçbir seçeneğin değeri 0 değildir, bu yüzden hiçbir hamle $P$'den $P$'ye gitmez. $\mathcal{G}(x) > 0$ ise 1. olguya göre bir seçeneğin değeri 0'dır ve bir hamle $P$'ye gider. Kısım 1'deki argümana göre $P$, P-konumlarının kümesidir.
:::

::: lean lem:cgt-grundy-zero
:::

## Teorem

::: theorem thm:cgt-sprague-grundy (Sprague-Grundy teoremi)
$G$'nin $x$ konumu ve $H$'nin $y$ konumu için şu eşitlik geçerlidir:
$$ \mathcal{G}(x, y) = \mathcal{G}(x) \oplus \mathcal{G}(y) . $$ {#eq:cgt-sprague-grundy}
:::

::: proof
$x$ ve $y$'den başlayan en uzun oynanışların uzunlukları toplamı üzerinde güçlü tümevarım kullanırız. $(x, y)$'nin her seçeneğinin toplamı daha küçüktür, bu yüzden formül onun için geçerlidir. $a = \mathcal{G}(x)$, $b = \mathcal{G}(y)$ ve $s = a \oplus b$ olsun. $(x, y)$'nin hiçbir seçeneğinin değerinin $s$ olmadığını ve her $t < s$ için değeri $t$ olan bir seçenek bulunduğunu göstereceğiz. O zaman mex $s$ olur.

*Hiçbir seçeneğin değeri $s$ değildir.* Bir $(x', y)$ seçeneği alalım. Tümevarımla değeri $\mathcal{G}(x') \oplus b$ olur. 2. olguya göre $\mathcal{G}(x') \ne a$ olur, bu yüzden $\mathcal{G}(x') \oplus b \ne a \oplus b$ olur, çünkü $b$'yi sadeleştirebiliriz. $(x, y')$ seçenekleri için, oyunların rolleri değiştirilerek aynı şey yapılır.

*Her $t < s$ elde edilir.* $t < s$ olsun ve $u = t \oplus s$ alalım. $t$ ile $s$'nin farklı olduğu en soldaki basamağa bakalım. $t < s$ olduğu için orada $s$'nin basamağı 1, $t$'nin basamağı 0'dır ve bu basamak $u$'nun baştaki basamağıdır. $s = a \oplus b$ bu basamakta 1'e sahip olduğundan, $a$ ve $b$'den tek biri bu basamakta 1'e sahiptir; diyelim ki $a$. O zaman @thm:cgt-bouton ispatındaki gibi $a \oplus u < a$ olur. 1. olguya göre $x$'in $\mathcal{G}(x') = a \oplus u$ olan bir $x'$ seçeneği vardır. Tümevarımla
$$ \mathcal{G}(x', y) = a \oplus u \oplus b = s \oplus u = t . $$
Bu basamağa bunun yerine $b$ sahipse, aynı argüman değeri $t$ olan bir $(x, y')$ seçeneği verir.
:::

R. P. Sprague bu teoremi 1935'te ispatladı [@sprague1935] ve P. M. Grundy onu 1939'da yeniden buldu [@grundy1939]. @lem:cgt-grundy-zero ile birlikte teorem her toplamı çözer: değerleri $g_1, \dots, g_k$ olan oyunların toplamı, ancak ve ancak $g_1 \oplus \dots \oplus g_k = 0$ ise bir P-konumudur. Bouton teoremi, her parçanın bir Nim yığını olduğu ve $\mathcal{G}(n) = n$ olan özel durumdur.

Teoremi ünlü yapan biçim şudur. Belki farklı oyunlara ait iki $x$ ve $x'$ konumuna, her tarafsız oyunun her $z$ konumu için $x + z$ ve $x' + z$ toplamlarının etiketi aynıysa denk diyelim. Teorem ve @lem:cgt-grundy-zero gereğince $x + z$, ancak ve ancak $\mathcal{G}(x) = \mathcal{G}(z)$ ise bir P-konumudur. Yani bir $x$ konumu, $\mathcal{G}(x)$ taşlı bir Nim yığınına denktir. Her sonlu tarafsız oyunun her konumu, her toplamda tek bir Nim yığını gibi davranır.

Teorem kazandıran hamleyi de verir. Toplamı sıfırdan farklı bir $s$ olan bir oyunda, değeri $g$ olan ve $g \oplus s < g$ sağlayan bir parça seçin ve orada değeri $g \oplus s$ olan bir seçeneğe gidin. Böyle bir seçenek 1. olguya göre vardır.

::: example ex:cgt-sum (İki çıkarma oyununun toplamı)
$G$, değerleri $n \bmod 3$ olan $S = \{1, 2\}$ çıkarma oyunu, $H$ ise değerleri $n \bmod 4$ olan $S = \{1, 2, 3\}$ çıkarma oyunu olsun. $G + H$ oyununun $(x, y)$ konumunun değeri $(x \bmod 3) \oplus (y \bmod 4)$'tür. Bu konum, ancak ve ancak $x \bmod 3 = y \bmod 4$ ise bir P-konumudur. Örneğin $(5, 7)$ konumunun değeri $2 \oplus 3 = 1$'dir. $H$ parçasının değeri 3'tür ve $3 \oplus 1 = 2 < 3$ olduğundan kazandıran hamle $H$'de 7'den değeri 2 olan 6'ya gider. @fig:cgt-sum, $x \le 5$ ve $y \le 7$ olan bütün konumların değerlerini gösteriyor.
:::

::: figure fig:cgt-sum {fig=d11-cgt-sum}
Solda: bir hamlenin 1 ya da 2 taş aldığı $G$ çıkarma oyununun 0'dan 5'e kadar yığınları. Onların altında, bir hamlenin 1, 2 ya da 3 taş aldığı $H$ çıkarma oyununun 0'dan 7'ye kadar yığınları. Her yığının altında Grundy değeri yazılıdır ve değeri 0 olan yığınlar boyalıdır. Sağda: $G + H$ oyununun $(x, y)$ konumları; $x$ satırlar boyunca aşağı, $y$ sütunlar boyunca yatay gider. Her hücre iki değerin Nim toplamını taşır. 0 olan hücreler boyalıdır; bunlar toplamın P-konumlarıdır.
:::

## Değerleri hesaplamak

examples/D11/grundy programı, $x$'in her seçeneğinin daha küçük bir sayı olduğu bir oyunun $0, 1, \dots, n - 1$ konumlarının değerlerini hesaplar. Kayles'te olduğu gibi bir hamle bir konumu bir toplama bölebilir, bu yüzden her seçenek bir konum listesidir ve değeri, @thm:cgt-sprague-grundy gereğince, bunların değerlerinin Nim toplamıdır.

::: algorithm alg:cgt-grundy (Grundy değerleri sırayla)
1. $x = 0, 1, \dots, n - 1$ için:
2. $\quad$ $x$'in her seçeneği için, yani $y_1, \dots, y_j$ konum listesi için, $\mathcal{G}(y_1) \oplus \dots \oplus \mathcal{G}(y_j)$ değerini hesaplayın
3. $\quad$ $\mathcal{G}(x)$, bu sayıların mex'i olsun
:::

```go file=examples/D11/grundy/grundy.go region=grundy
g := make([]int, n)
for x := 0; x < n; x++ {
    var reach []int
    for _, parts := range options(x) {
        v := 0
        for _, y := range parts {
            v ^= g[y] // the value of a sum is the nim-sum
        }
        reach = append(reach, v)
    }
    g[x] = Mex(reach)
}
return g
```

Testler teoremin kendisini 200 rastgele oyun üzerinde kontrol eder. Her konum ikilisi için toplamı oyunun bir taramasıyla çözerler ve etiketi iki değerin Nim toplamıyla karşılaştırırlar.

::: check chk:cgt-sprague-grundy
1. $\operatorname{mex} \{0, 2, 3\}$, $\operatorname{mex} \{0, 1, 2\}$ ve $\operatorname{mex} \{4\}$ değerlerini hesaplayın.
2. $S = \{1, 3, 4\}$ olan çıkarma oyununda 0'dan 9'a kadar yığınların Grundy değerlerini hesaplayın ve @ex:cgt-one-three-four ile karşılaştırın.
3. @fig:cgt-mex içinde en üstteki köşeden hangi hamleler kazandırır?
4. @ex:cgt-sum içinde $(4, 6)$ konumundan kazandıran bir hamle bulun.
:::
