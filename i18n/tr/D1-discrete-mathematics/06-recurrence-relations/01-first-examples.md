---
title: Hanoi, doğrular ve tavşanlar
source: content/D1-discrete-mathematics/06-recurrence-relations/01-first-examples.md
source_hash: "b16df41f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım dört problem için indirgeme bağıntıları kurar. Her birinde $n$ büyüklüğündeki bir nesneyi daha küçük büyüklükte bir nesneye ve küçük bir ek parçaya ayırırız. Böylece $n$ büyüklüğü için sayı, daha küçük büyüklüklerin sayılarından gelir. Sonra indirgeme bağıntısını çözeriz: burada bir tahmin ve tümevarımla, Kısım 2'den itibaren ise bir yöntemle.

## Hanoi kuleleri

$T_n$, bölümün girişindeki kurallarla $n$ diskli bir kuleyi bir çubuktan başka bir çubuğa taşıyan en az hamle sayısı olsun. Bir disk için bir hamle gerekir, yani $T_1 = 1$ olur; ayrıca $T_0 = 0$ olur. Üç disk için 7 hamlenin yettiğini @fig:rec-hanoi içindeki resim gösterir.

::: proposition prop:hanoi-moves (Hanoi kuleleri)
Her $n \ge 1$ için $T_n = 2 T_{n-1} + 1$ olur. Dolayısıyla her $n \ge 0$ için $T_n = 2^n - 1$ olur.
:::

::: proof
Önce $2T_{n-1} + 1$ hamlenin yettiğini gösterelim. Üstteki $n - 1$ diski $T_{n-1}$ hamlede üçüncü çubuğa taşıyın; en büyük disk yerinde durur ve hiçbir hamleyi engellemez, çünkü her disk onun üzerine konabilir. Sonra en büyük diski taşıyın, ardından $n - 1$ diski $T_{n-1}$ hamlede onun üzerine taşıyın.

Sonra daha az hamlenin yetmediğini gösterelim. En büyük disk en az bir kez hareket etmelidir. İlk kez hareket ettiğinde kendi çubuğunu boş bırakır ve boş bir çubuğa gider, yani öteki $n - 1$ diskin hepsi üçüncü çubuktadır. Onları oraya getirmek en az $T_{n-1}$ hamle sürmüştür. En büyük disk son kez hareket ettiğinde varacağı çubuğa gider ve bundan sonra $n - 1$ disk başka bir çubuktan onun üzerine gelmelidir; bu da en az $T_{n-1}$ hamle daha sürer. Bu yüzden her çözümde en az $T_{n-1} + 1 + T_{n-1}$ hamle vardır.

Formül tümevarımla çıkar: $T_0 = 2^0 - 1$ olur ve $T_{n-1} = 2^{n-1} - 1$ ise $T_n = 2(2^{n-1} - 1) + 1 = 2^n - 1$ olur.
:::

::: lean prop:hanoi-moves
:::

Demek ki 64 disk için $2^{64} - 1 \approx 1.8 \cdot 10^{19}$ hamle gerekir. Saniyede bir hamleyle bu, $5 \cdot 10^{11}$ yıldan uzun sürer. İspat, @fig:rec-hanoi içindeki resmin izlediği algoritmayı da verir: $n$ diski taşıyan bir fonksiyon, $n - 1$ disk için kendini iki kez çağırır.

## Düzlemde doğrular

Düzlemde $n$ doğru çizin. Doğrular düzlemi kaç bölgeye ayırır? Cevap doğrulara bağlıdır. Hiçbir ikisi paralel değilse ve hiçbir üçü aynı noktadan geçmiyorsa doğruların genel konumda olduğunu söyleriz. $L_n$, genel konumdaki $n$ doğru için bölge sayısı olsun. Hiç doğru yokken tek bir bölge vardır, yani $L_0 = 1$ olur. İlk dört durumu @fig:rec-lines içindeki resim gösterir.

::: figure fig:rec-lines {fig=d1-lines-regions width=0.9}
Genel konumdaki bir, iki, üç ve dört doğru düzlemi 2, 4, 7 ve 11 bölgeye ayırır. Her pencere bütün kesişim noktalarını içerir, bu yüzden düzlemin her bölgesi pencereyle kesişir.
:::

::: proposition prop:lines-regions (Düzlemde doğrular) {lean="none: this library has only the numbers given by the recurrence, not the regions of the plane"}
Her $n \ge 1$ için $L_n = L_{n-1} + n$ olur. Dolayısıyla her $n \ge 0$ için $L_n = 1 + \frac{n(n+1)}{2}$ olur.
:::

::: proof
Genel konumdaki $n$ doğruyu alın ve sonuncusunu kaldırın. Kalan $n - 1$ doğru genel konumdadır ve $L_{n-1}$ bölge oluşturur. Şimdi son doğruyu yeniden çizin. Bu doğru, öteki doğruların her birini tek bir noktada keser ve bu $n - 1$ nokta birbirinden farklıdır, çünkü hiçbir üç doğru aynı noktadan geçmez. Noktalar son doğruyu $n$ parçaya böler: iki yarı doğru ve $n - 2$ doğru parçası. Her parça, $n - 1$ doğrunun oluşturduğu bir bölgeden geçer ve onu ikiye böler. Böylece son doğru tam $n$ bölge ekler. Formül tümevarımla çıkar, çünkü $1 + \frac{(n-1)n}{2} + n = 1 + \frac{n(n+1)}{2}$.
:::

Doğrular genel konumda olduğu sürece sayı, doğruların seçimine bağlı değildir. İki paralel doğru ya da aynı noktadan geçen üç doğru daha az bölge verir (@chk:rec-first-examples).

## Tavşanlar

F1 Bölüm 7'de Pisalı Leonardo'nun tavşanlarıyla tanışmıştık. 1. ayda bir çift yeni doğmuş tavşan bir tarlaya konur. Bir çift ikinci ayından itibaren yavrular: $m$. ayda tarlada olan bir çift, $m + 2$. ayda ve sonraki her ayda bir yeni çift verir. Hiçbir tavşan ölmez. Çiftleri @fig:rec-rabbits içindeki resim izler.

::: figure fig:rec-rabbits {fig=d1-fibonacci-rabbits width=0.85}
1'den 6'ya kadar aylardaki tavşan çiftleri. İçi boş noktalar genç çiftler, dolu noktalar yavrulayacak yaştaki çiftlerdir. Gri bir çizgi bir çifti bir ay sonraki kendisine bağlar. Vurgu renkli bir çizgi, dolu bir çifti onun sonraki ay doğan yeni çiftine bağlar.
:::

$R_n$, $n$. aydaki çift sayısı olsun. $n$. ayın çiftleri, $n - 1$. ayın çiftleri ile yeni doğan çiftlerdir. Bir çift, ancak ve ancak $n - 2$. ayda tarlada idiyse $n$. ayda yavrular. Bu yüzden $n \ge 3$ için şu olur:
$$ R_n = R_{n-1} + R_{n-2} , \qquad R_1 = R_2 = 1 , $$
ve Fibonacci sayılarının tanımına (@def:fibonacci) göre $R_n = F_n$ olur. 12. ayda $F_{12} = 144$ çift vardır. Tavşanlar gerçek bir tarlanın iyi bir modeli değildir ama aynı indirgeme bağıntısı birçok sayımda karşımıza çıkar.

## Karelerle ve dominolarla döşemeler

$1 \times n$ hücreli bir şerit, bir hücreyi dolduran karelerle ve iki komşu hücreyi dolduran dominolarla kaplanacaktır. $t_n$, döşemelerin sayısı olsun. Bir şeridin bir döşemesi, $n$'yi 1'lerin ve 2'lerin sıralı bir toplamı olarak yazmanın bir yoluyla aynı şeydir: parçaların büyüklüklerini soldan sağa okuyun. Dolayısıyla $t_3 = 3$ olur: $1 + 1 + 1$, $1 + 2$ ve $2 + 1$.

::: proposition prop:rec-square-domino (Bir şeridin döşemeleri)
Her $n \ge 0$ için $1 \times n$ hücreli şeridin karelerle ve dominolarla $t_n = F_{n+1}$ döşemesi vardır.
:::

::: proof
Boş şeridin parçasız tek bir döşemesi vardır, yani $t_0 = 1 = F_1$ olur; ayrıca $t_1 = 1 = F_2$ olur. $n \ge 2$ olsun. Şeridin döşemeleri ilk parçalarına göre iki sınıfa ayrılır. İlk parça bir kareyse geri kalan, $n - 1$ hücreli şeridin bir döşemesidir ve böyle her döşeme bir kez ortaya çıkar. İlk parça bir dominoysa geri kalan, $n - 2$ hücrenin bir döşemesidir. [[sum-rule|Toplama ilkesi]] gereğince $t_n = t_{n-1} + t_{n-2}$ olur. $(t_n)$ ve $(F_{n+1})$ dizileri aynı kurala uyar ve $n = 0$ ile $n = 1$ için aynıdır, bu yüzden güçlü tümevarımla bütün $n$ için aynıdırlar.
:::

::: lean prop:rec-square-domino
:::

İspat, bu kısmın tamamındaki örüntüyü izler: $n$ büyüklüğündeki nesneleri ilk parçalarına, en büyük disklerine ya da son doğrularına göre ayırırız ve geri kalan, daha küçük büyüklükte bir nesnedir. Aynı sayıları veren başka bir problemi @fig:rec-dominoes içindeki resim gösterir. İspatı @exr:rec-domino-strip alıştırması ister, @exr:rec-no-adjacent-ones alıştırması da üçüncü bir problem verir.

::: figure fig:rec-dominoes {fig=d1-domino-tilings width=0.85}
$n = 1, 2, 3, 4$ için $2 \times n$ hücreli bir şeridin dominolarla bütün döşemeleri. Bunlardan 1, 2, 3 ve 5 tane vardır. Dik dominolar daha koyudur. Her döşeme ya bir dik dominoyla ya da üst üste duran iki yatay dominoyla başlar.
:::

::: check chk:rec-first-examples
1. @prop:hanoi-moves önermesindeki çözüm 10 disk için kaç hamle ister?
2. Doğrulardan ikisi paralelse 3 doğru düzlemi kaç bölgeye ayırır? Üçü de aynı noktadan geçiyorsa kaç bölgeye ayırır?
3. $1 \times 4$ hücreli bir şeridin 5 döşemesini 1'lerin ve 2'lerin toplamı olarak sıralayın.
:::
