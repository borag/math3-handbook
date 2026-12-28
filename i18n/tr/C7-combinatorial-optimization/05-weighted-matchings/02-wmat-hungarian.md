---
title: "İki taraf"
source: content/C7-combinatorial-optimization/05-weighted-matchings/02-wmat-hungarian.md
source_hash: "410b610e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Dört kişi dört işi paylaşıyor. Her kişi bir iş alıyor ve tablo her kişinin her iş için kaç saate ihtiyacı olduğunu söylüyor.

| | a | b | c | d |
| --- | --- | --- | --- | --- |
| 1 | 3 | 1 | 4 | 2 |
| 2 | 3 | 3 | 1 | 4 |
| 3 | 7 | 2 | 3 | 1 |
| 4 | 7 | 1 | 5 | 3 |

Toplamda az saat tutan bir atama bulmaya çalışın. Kişiler sırayla seçerse 1 b'yi, 2 c'yi, 3 d'yi alır ve 4 a'yı almak zorunda kalır. Bu, $1 + 1 + 1 + 7 = 10$ saat tutar. 1 ve 4 numaralı kişilerin ikisi de b işini istiyor ve onu kimin alması gerektiği belli değil.

Bu, [[bipartite-graph|iki parçalı bir çizge]]de bir en ucuz mükemmel eşlemedir: kişiler bir tarafta, işler öbür taraftadır. Bu aynı zamanda her arzın ve her talebin 1 olduğu bir [[transportation-problem|ulaştırma problemi]]dir.

## Fiyatlar

Bütün işi yapmayı öneren bir ajans düşünün. Ajans $i$ kişisinin zamanı için $u_i$ fiyatını, $j$ işi için $v_j$ fiyatını ister ve iki fiyat da saat cinsindendir. $i$ kişisi ile $j$ işi birlikte daha iyisini yapabilseydi ajanstan ayrılırlardı. Bu yüzden ajansın şuna ihtiyacı vardır:
$$ u_i + v_j \le c_{ij} \qquad \text{izin verilen her çift için: } ij . $$ {#eq:wmat-prices}
Bunu bir atamanın çiftleri üzerinden toplayın. Her kişi ve her iş orada bir kez geçer. Demek ki her atamanın maliyeti en az $\sum_i u_i + \sum_j v_j$'dir. Bu, iki tür noktayla yine çemberli gerekçedir. @fig:wmat-prices içinde bir örnek var.

::: figure fig:wmat-prices {fig=c7-wmat-prices width=0.75}
Her satırda ve her sütunda bir fiyatla saat tablosu. İki fiyatın toplamı bir yerdeki sayıya tam olarak eşitse o yerin bir çerçevesi vardır. Dolu yerler bir atama oluşturur.
:::

Resimdeki fiyatların toplamı $3 + 1 + 2 + 3 + 0 - 2 + 0 - 1 = 6$'dır. Örneğin 3b çifti için $2 - 2 = 0 \le 2$ olur. Dolu yerler 1a, 2c, 3d ve 4b'dir ve maliyetleri $3 + 1 + 1 + 1 = 6$'dır. Demek ki en küçük maliyet 6 saattir.

Yine, @eq:wmat-prices bir çift için eşitlikse o çifte *sıkı* deriz. $c_{ij} - u_i - v_j$ sayısı çiftin *gevşekliğidir*. Sıkı çiftlerden oluşan bir atamanın maliyeti bütün fiyatların toplamıdır, bu yüzden o bir en ucuz atamadır. Bundan bir plan çıkar: @eq:wmat-prices koşulunu sağlayan fiyatlar ve sıkı çiftlerden oluşan bir eşleme tutun ve eşlemeyi büyütün. Sıkı çiftler yetmezse fiyatları yeni bir çift sıkı olacak biçimde değiştirin.

## Elle bir evre

$v_j = 0$ ve $u_i = \min_j c_{ij}$ fiyatlarıyla başlarız. Tabloda bu $u = (1, 1, 1, 1)$'dir ve sıkı çiftler 1b, 2c, 3d ve 4b'dir. İlk üç kişi 1b, 2c ve 3d'yi alır. 4 numaralı kişi hâlâ serbesttir. @fig:wmat-hungarian şimdi ne olduğunu gösteriyor.

::: figure fig:wmat-hungarian {fig=c7-wmat-hungarian width=1.0}
4 numaralı kişinin evresi. Eşlenmiş çiftler kalın, öbür sıkı çiftler incedir ve bir sonraki adımda sıkı olacak çift kesiklidir. Ağaçtaki kişiler ve işler doludur; sayılar fiyatlardır. Son panel, 4, b, 1, a yolu boyunca yapılan değişimden sonraki eşlemeyi gösterir.
:::

1. 4 numaralı kişinin yalnızca bir sıkı çifti, 4b vardır ve b, 1 numaralı kişiye aittir. Bu yüzden ağaçta $P = \{4, 1\}$ kişileri ve $J = \{b\}$ işi vardır. 4'te ya da 1'de başka sıkı çift yoktur.
2. $P$'deki kişiler fiyatlarını aynı $\varepsilon$ kadar yükseltir, $J$'deki iş ise fiyatını $\varepsilon$ kadar düşürür. 4b ve 1b sıkı çiftleri sıkı kalır. $P$ ile öbür işler arasındaki çiftlerin en küçük gevşekliği 1d çiftinde $2 - 1 - 0 = 1$'dir. $\varepsilon = 1$ ile $u = (2, 1, 1, 2)$ ve $v = (0, -1, 0, 0)$ elde ederiz ve 1d sıkıdır.
3. d işi 3 numaralı kişiye aittir. Şimdi $P = \{4, 1, 3\}$ ve $J = \{b, d\}$ olur. En küçük gevşeklik 1a çiftinde $3 - 2 - 0 = 1$'dir. Yine $\varepsilon = 1$ ile $u = (3, 1, 2, 3)$ ve $v = (0, -2, 0, -1)$ elde ederiz.
4. a işi serbesttir ve oraya, b'ye sahip olan 1 numaralı kişiden geldik; b'ye de 4 numaralı kişiden ulaşılmıştı. Bu yüzden 1 numaralı kişi a işine geçer ve 4 numaralı kişi b'yi alır.

Bunlar @fig:wmat-prices içindeki fiyatlardır. 4, b, 1, a yolu, sıkı çiftlerden oluşan bir [[augmenting-path|artırıcı yol]]dur.

## Yöntem

Şimdi bunu $n$ kişi, $n$ iş ve gerçek sayı olan maliyetler için yazalım. Bazı çiftler yasak olabilir. Bir çizgenin paralel ayrıtları varsa bunların en ucuzunu tutun.

::: algorithm alg:wmat-hungarian (Macar yöntemi) {lean="none: checked by the Go tests"}
1. $v_j = 0$ ve $u_i = \min_j c_{ij}$ koyun ve boş eşlemeyle başlayın; $i$ kişisinin izin verilen hiçbir çifti yoksa $P = \{i\}$ döndürün
2. bir $s$ kişisi serbest olduğu sürece: $P = \{s\}$ ve $J = \emptyset$ ile bir evre başlatın
3. $\quad$ $\varepsilon$, $i \in P$ ve $j \notin J$ olan izin verilen $ij$ çiftlerinin en küçük gevşekliği olsun; böyle bir çift yoksa $P$'yi döndürün
4. $\quad$ $i \in P$ için $u_i$'ye $\varepsilon$ ekleyin ve $j \in J$ için $v_j$'den $\varepsilon$ çıkarın
5. $\quad$ gevşekliği şimdi 0 olan, $i \in P$ ve $j \notin J$ koşullarını sağlayan bir $ij$ çifti alın; $j$'ye $i$'yi yazın ve $j$'yi $J$'ye koyun
6. $\quad$ $j$ bir kişiye aitse bu kişiyi $P$'ye koyun ve 3. adıma gidin
7. $\quad$ değilse $j$'den $s$'ye geri gidin: $j$'yi ona yazılmış olan kişiye verin, sonra aynısını bu kişinin eski işiyle yapın ve $s$'nin bir işi olana kadar sürdürün
8. eşlemeyi ve fiyatları döndürün
:::

Buna **Macar yöntemi** (Hungarian method) denir. Adı Harold Kuhn seçti, çünkü ispatın düşüncesi Kőnig'in ve Egerváry'nin çalışmasından gelir.

::: theorem thm:wmat-egervary (Algoritmasıyla birlikte Egerváry teoremi) {lean="none: the statement is about an algorithm and its number of steps"}
$n$ kişi ve $n$ iş için, izin verilen her çiftin gerçek sayı olan bir $c_{ij}$ maliyeti olsun. @alg:wmat-hungarian en çok $n$ evreden sonra şu iki cevaptan biriyle durur.

1. Bir atama ve @eq:wmat-prices koşulunu sağlayan, atamanın her çifti için eşitlik veren fiyatlar. O zaman atama en ucuzdur ve
$$ \min_M \sum_{ij \in M} c_{ij} = \max \Bigl\{ \sum_i u_i + \sum_j v_j : u_i + v_j \le c_{ij} \text{, izin verilen her çift için: } ij \Bigr\} . $$ {#eq:wmat-egervary}
2. İzin verilen çiftleri $\lvert P \rvert$'den az işle olan kişilerin bir $P$ kümesi. O zaman hiçbir atama yoktur.

Bütün maliyetler tam sayıysa bütün fiyatlar her adımda tam sayıdır. Yöntem $O(n^3)$ adım sürer; burada bir adım, bir toplama, bir karşılaştırma ya da bir sayının atanmasıdır.
:::

::: proof
*Değişmezler.* Her adımdan sonra üç şeyin geçerli olduğunu ileri sürüyoruz: fiyatlar @eq:wmat-prices koşulunu sağlar, eşlemenin her çifti sıkıdır ve $i$'nin $j \in J$'ye yazıldığı her $ij$ çifti de sıkıdır. Bunlar başlangıçta geçerlidir. $P$'deki, $s$ dışındaki her kişi $J$'deki kendi işiyle birlikte gelmiştir. Bu yüzden eşlemenin bir çiftinin ya iki ucu da ağaçtadır ya da hiçbiri değildir. Yazılmış bir çiftin iki ucu da ağaçtadır. 4. adımda iki ucu da ağaçta olan bir çift gevşekliğini korur, çünkü $+\varepsilon$ ile $-\varepsilon$ birbirini götürür. Hiçbir ucu ağaçta olmayan bir çift değişmez. Yalnızca iş $J$'deyse gevşeklik $\varepsilon$ kadar büyür. Yalnızca kişi $P$'deyse gevşeklik $\varepsilon$ kadar azalır ve $\varepsilon$'un seçimi gereğince negatif olmaz.

*Bir evre biter.* 5. adım bir çift bulur, çünkü gevşekliği en küçük olan bir çiftin gevşekliği 4. adımdan sonra 0'dır. Her tur $J$'ye yeni bir iş koyar, bu yüzden en çok $n$ tur vardır.

*Serbest bir iş.* 7. adımda $j$'den $s$'ye geri giden yol, yazılmış çiftlerle eşlemenin çiftleri arasında gidip gelir. Bunların hepsi sıkıdır. Değiştirmeden sonra işi olan bütün kişilerin yine bir işi vardır ve $s$'nin de bir işi vardır. Demek ki eşlemenin bir çifti daha olur ve en çok $n$ evre vardır. Sonda atamanın maliyeti $\sum_i u_i + \sum_j v_j$'dir. @eq:wmat-prices toplanınca hiçbir atamanın daha ucuz olmadığı ve başka hiçbir fiyatın toplamının daha büyük olmadığı görülür. Bu, 1. maddedir.

*3. adımda çift yok.* $P$ kümesinde $s$ kişisi ve $J$'deki işlerin kişileri vardır. Bu yüzden $\lvert P \rvert = \lvert J \rvert + 1$ olur. $P$ ile öbür işler arasında hiçbir çift yoksa $P$'deki kişilerin izin verilen çiftleri yalnızca $J$'deki işlerledir. Bu kadar iş yetmez ve @thm:hall teoreminin kolay yarısı gereğince hiçbir atama yoktur.

*Tam sayılar.* Başlangıç fiyatları tam sayıdır, her gevşeklik bir tam sayıdır ve her $\varepsilon$ da öyledir.

*Süre.* Her $j \notin J$ işi için, $P$ ile $j$ arasındaki çiftlerin en küçük gevşekliğini ve ona sahip olan kişiyi tutarız. $P$'ye bir kişi geldiğinde $n$ yeni gevşekliği saklananlarla karşılaştırırız. $\varepsilon$'u en çok $n$ sayı arasında buluruz. Bir değişiklikten sonra saklanan sayılardan $\varepsilon$ çıkarırız. Bu yüzden her tur $O(n)$, bir evre $O(n^2)$, bütün evreler $O(n^3)$ adım sürer.
:::

Hiçbir atama olmadığında fiyatlar ne söyler? O durumda 4. adıma *her* $\varepsilon > 0$ için izin vardır. Fiyatların toplamı $\varepsilon \lvert P \rvert - \varepsilon \lvert J \rvert = \varepsilon$ kadar büyür. Demek ki fiyatların en büyük toplamı yoktur. Bir dual program, öbür programın çözümünün olmadığını böyle söyler.

## Doğrusal program

$i$ kişisi $j$ işini alırsa $x_{ij}$ 1, almazsa 0 olsun. Gevşetme, $\sum c_{ij} x_{ij}$ toplamını şu kısıtlar altında en küçük yapmaktır:
$$ \sum_j x_{ij} = 1 \ \text{ her değer için: } i, \qquad \sum_i x_{ij} = 1 \ \text{ her değer için: } j, \qquad x_{ij} \ge 0 . $$
@prop:pldy-duality gereğince dualinin her denklem için serbest bir değişkeni vardır. Dual, $\sum_i u_i + \sum_j v_j$ toplamını @eq:wmat-prices kısıtı altında en büyük yapmaktır. @prop:lpsx-transport-dual içinde $w_i = -u_i$ harfleri aynı fiyatları gösterir. Teorem dualiteden fazlasını söyler: gevşetmenin, elemanları 0 ve 1 olan bir optimal çözümü vardır. Demek ki iki parçalı bir çizgede gevşetmenin aralığı yoktur. Tam sayı olan maliyetler için dualin tam sayılı bir optimal çözümü bile vardır. Bölüm 7 bunun genel nedenini programın matrisinde bulur.

::: pitfall pit:wmat-prices (Sıfırın altındaki fiyatlar)
Örnekte b işinin fiyatı $-2$'dir. Bu bir hata değildir, çünkü değişkenler serbesttir. Bütün $v_j$'lere bir $t$ sayısı ekleyin ve onu bütün $u_i$'lerden çıkarın: ne @eq:wmat-prices içinde ne de toplamda bir şey değişir. Bu yüzden bütün $v_j$'leri negatif olmayan sayılar yapabilirsiniz. Ama bütün fiyatları negatif olmayan sayılar yapmak her zaman mümkün değildir. 1 numaralı kişinin a ve b için 0 saate, 2 ve 3 numaralı kişilerin c için 0 saate ihtiyacı olsun ve bütün öbür çiftlerin maliyeti 1 olsun. Hiçbir fiyat negatif değilse bütün fiyatlar 0'dır. Ama her atamanın maliyeti en az 1'dir, çünkü 2 ile 3'ün ikisi birden c'yi alamaz.
:::

::: check chk:wmat-hungarian
1. Örnekte sonda hangi çiftler sıkıdır? 6 saatlik ikinci bir atama var mı?
2. Dikkat kutusundaki tablo için toplamı 1 olan fiyatlar bulun.
3. 2 numaralı kişinin bütün maliyetleri 5 artıyor. Fiyatlar ve en iyi atama nasıl değişir?
4. Örneğin hangi turlarında $\varepsilon = 0$'dır? Yöntem böyle bir turda ne kazanır?
:::
