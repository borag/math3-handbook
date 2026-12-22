---
title: Bir kez daha sayın
source: content/D11-olympiad-combinatorics/06-counting-twice/01-dbc-twice.md
source_hash: "24e97cbf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

D1 Bölüm 1, iki yoldan sayma teoremini (@thm:double-counting) ispatladı. $R$, sonlu bir $A$ kümesindeki $a$ ile sonlu bir $B$ kümesindeki $b$ için $(a, b)$ ikililerinden oluşan bir küme olsun. $R$'nin ikililerini birinci bileşenlerine göre ve ikinci bileşenlerine göre sayarsanız aynı sayıyı bulursunuz:
$$ \sum_{a \in A} r(a) = \lvert R \rvert = \sum_{b \in B} c(b) . $$
Burada $r(a)$, $a$ ile başlayan ikililerin sayısı, $c(b)$ ise $b$ ile biten ikililerin sayısıdır. Teorem tek satırdır ve bir ispatın bütün işi $R$'nin seçiminde yatar. D1'in tuzağı (@pit:cnt-name-the-set) bunu üç sözcükle söyler: kümeye ad verin.

## Noktalar ve kümeler

Bu bölümdeki problemlerin çoğu aynı biçimdedir. Sonlu bir nokta kümesi ve onun alt kümelerinden oluşan bir liste vardır. Sonlu bir kümenin alt kümelerinden oluşan bir listeye küme sistemi denir ve alt kümelerine çoğu zaman blok denir. Liste bir alt kümeyi iki kez içerebilir.

Küme sistemini bir tablo olarak yazın. Tabloda her küme için bir satır, her nokta için bir sütun vardır. $S$ satırı ile $p$ sütunundaki eleman, $p \in S$ ise 1, değilse 0'dır. Bu tablo, küme sisteminin geliş matrisidir. @fig:dbc-opening içindeki sağ taraf, Fano düzleminin geliş matrisidir.

Geliş matrisindeki 1'ler, $p \in S$ olan $(S, p)$ ikilileridir. Bunları satırlara göre sayarsanız kümelerin büyüklüklerini bulursunuz. Sütunlara göre sayarsanız her nokta için onu içeren kümelerin sayısını bulursunuz. Yani
$$ \sum_{S} \lvert S \rvert = \sum_{p} r(p) , $$ {#eq:dbc-rows-columns}
burada $r(p)$, $p$'yi içeren kümelerin sayısıdır. Bu, “içinde bulunur” bağıntısı için @thm:double-counting teoremidir. D1 Bölüm 9'daki el sıkışma lemması (@thm:handshake), kümelerin bir çizgenin ayrıtları olduğu özel durumdur: her ayrıtın iki noktası vardır ve $r(v)$, $v$'nin derecesidir.

Bir tablo 1'lerin ikililerini de sayabilir. Aynı satırda $p$ ve $q$ sütunlarındaki iki 1, o satırın kümesinin hem $p$'yi hem $q$'yu içerdiğini söyler. $k$ tane 1 içeren bir satırda böyle $\binom{k}{2}$ ikili vardır. $p, q$ sütun ikilisinde ise bu noktaların ikisini birden içeren küme sayısı kadar böyle ikili vardır. Yani
$$ \sum_{S} \binom{\lvert S \rvert}{2} = \sum_{\{p, q\}} \lambda(p, q) , $$ {#eq:dbc-pairs}
burada sağdaki toplam, farklı noktaların ikilileri üzerinden alınır ve $\lambda(p, q)$, hem $p$'yi hem $q$'yu içeren kümelerin sayısıdır. İki kez saydığımız küme, $p \ne q$ ikisi de $S$ içinde olan $(S, p, q)$ üçlülerinin kümesidir. Burada $p$ ile $q$'nun sırası önemli değildir.

## Düzenli küme sistemleri

Sistem düzenli olduğunda sayımlar denkleme dönüşür. @fig:dbc-opening içindeki Fano düzleminde her doğrunun 3 noktası vardır, her nokta 3 doğru üzerindedir ve her nokta ikilisi 1 doğru üzerindedir. O zaman @eq:dbc-rows-columns $7 \cdot 3 = 7 \cdot 3$ der, bu yeni bir şey söylemez. @eq:dbc-pairs ise $7 \binom{3}{2} = \binom{7}{2}$, yani $21 = 21$ der. İki sayım olması gerektiği gibi uyuşur. İlginç olan, uyuşmadıkları sistemlerdir, çünkü o zaman sistem var olamaz.

::: proposition prop:dbc-design (Düzenli bir sistemin sayımları)
Her biri $k$ noktalı $m$ küme, $n$ noktalı bir kümenin içinde bulunsun ve $k \ge 2$ olsun. Her noktanın kümelerin tam $r$ tanesinde bulunduğunu ve farklı her nokta ikilisinin kümelerin tam $\lambda$ tanesinde bulunduğunu varsayın. O zaman
$$ n r = m k , \qquad \lambda \binom{n}{2} = m \binom{k}{2} , \qquad \lambda (n - 1) = r (k - 1) . $$
:::

::: proof
Birinci denklem @eq:dbc-rows-columns denklemidir: $m$ satırın her birinde $k$ tane 1, $n$ sütunun her birinde $r$ tane 1 vardır. İkincisi @eq:dbc-pairs denklemidir: her satır $\binom{k}{2}$ ikili verir ve $\binom{n}{2}$ nokta ikilisinin her biri $\lambda$ kümede bulunur. Üçüncüsü için bir $p$ noktası seçin ve $q \ne p$ olan, $p$ ile $q$'nun ikisi de $S$ içinde bulunan $(q, S)$ ikililerini sayın. $n - 1$ tane $q$ noktasının her biri $\lambda$ küme verir. $p$'yi içeren $r$ tane $S$ kümesinin her biri $k - 1$ tane $q$ noktası verir.
:::

::: lean prop:dbc-design
:::

Böylece $r$ ve $m$, $n$, $k$ ve $\lambda$ tarafından belirlenir ve ikisi de tam sayı olmalıdır. Bu sınama birçok sistemi bir anda eler.

::: example ex:dbc-committees (Var olamayan komiteler)
On kişi dörder kişilik komiteler kurmak istiyor ve herhangi iki kişinin tek bir komitede birlikte oturmasını istiyor. $n = 10$, $k = 4$ ve $\lambda = 1$ ile @prop:dbc-design gereğince her kişi $r = 9/3 = 3$ komitede yer alır. O zaman komite sayısı $m = nr/k = 30/4$ olur ve bu bir tam sayı değildir. Demek ki böyle komiteler yoktur. İkinci denklem de aynı şeyi söyler: $m \binom{4}{2} = 6m$, $\binom{10}{2} = 45$'e eşit olmak zorunda kalırdı.
:::

Sınama gereklidir ama yeterli değildir. $n = 43$ nokta, $k = 7$ noktalı kümeler ve $\lambda = 1$ alın. Sayımlar $r = 42/6 = 7$ ve $m = 43 \cdot 7/7 = 43$ verir, ikisi de tam sayıdır. Yine de böyle bir sistem yoktur: bu, R. H. Bruck ve H. J. Ryser'in 1949 tarihli bir teoreminden çıkar ve sayımdan daha fazlasını ister. Sayımların tuttuğu ve bir sistemin var olduğu durumlar, tasarım teorisinin konusudur.

::: example ex:dbc-grid (3 modülünde ızgara)
$x$ ve $y$'nin $\{0, 1, 2\}$ içinde olduğu $(x, y)$ biçimindeki dokuz noktayı alın. Bir doğru, $(a, b) \ne (0, 0)$ için $ax + by \equiv c \pmod 3$ koşulunu sağlayan noktalar kümesidir. Dört yön vardır: üç satır, üç sütun ve üçer köşegenden oluşan iki aile. Böylece 3 noktalı 12 doğru vardır. Farklı iki nokta tek bir doğru üzerindedir, çünkü noktaların farkı yönü belirler. @prop:dbc-design sayımları $9r = 12 \cdot 3$, yani $r = 4$ ve $\binom{9}{2} = 36 = 12 \binom{3}{2}$ olur. Burada sayımlar tutar ve sistem vardır.
:::

## Program olarak sayım

examples/D11/doublecount programı bir küme sisteminin geliş matrisini kurar ve @eq:dbc-pairs denkleminin iki tarafını da sayar. Noktalar $0, 1, \dots, n - 1$'dir ve `m[r][p]`, tablonun elemanıdır. İlk döngü kümelere göre, ikincisi nokta ikililerine göre sayar. `m[r][p] * m[r][q]` çarpımı, ancak ve ancak $r$ kümesi iki noktayı da içeriyorsa 1'dir.

```go file=examples/D11/doublecount/doublecount.go region=pairs
for _, s := range sets {
    k := len(s)
    bySets += k * (k - 1) / 2
}
least, most = len(sets), 0
for p := 0; p < n; p++ {
    for q := p + 1; q < n; q++ {
        both := 0
        for r := range sets {
            both += m[r][p] * m[r][q]
        }
        byPairs += both
        least, most = min(least, both), max(most, both)
    }
}
```

Program ayrıca $\lambda(p, q)$ değerinin en küçüğünü ve en büyüğünü tutar. Fano düzlemi için sınamalar 21 ve 21 bulur ve her $\lambda$ 1'dir. @ex:dbc-grid içindeki 12 doğru için 36 ve 36 bulurlar, yine her $\lambda$ 1'dir ve her nokta 4 doğru üzerindedir. 500 rastgele küme sisteminde iki sayım, @eq:dbc-pairs denkleminin söylediği gibi her zaman uyuşur.

İkinci döngü yaklaşık $n^2 m / 2$ adım, birinci döngü $m$ adım sürer. Bu sık görülen bir örüntüdür. İki yoldan saymada bir tarafı hesaplamak kolaydır, öbür tarafı sınırlamak kolaydır ve bir ispat ikisine de ihtiyaç duyar.

::: check chk:dbc-twice
1. 30 öğrencinin her biri tam 4 kulübe üyedir ve her kulübün 8 üyesi vardır. Kaç kulüp vardır? Bunun yerine her kulübün 7 üyesi olabilir mi?
2. $n = 7$, $k = 3$ ve $\lambda = 1$ için @prop:dbc-design ile $r$ ve $m$'yi hesaplayın ve Fano düzlemiyle karşılaştırın.
3. @ex:dbc-grid içindeki doğrulardan $(0, 0)$ noktasından geçen ve o noktanın satırı ya da sütunu olmayan ikisini yazın. $(0, 0)$'dan toplam kaç doğru geçer?
:::
