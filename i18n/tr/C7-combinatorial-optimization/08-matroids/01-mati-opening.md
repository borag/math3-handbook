---
title: Bütün renkleri içeren bir ağaç
source: content/C7-combinatorial-optimization/08-matroids/01-mati-opening.md
source_hash: "342b237d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:mati-opening resmine bir daha bakın. Köylere 1'den 6'ya kadar numara veriyor, firmalara da *renkler* diyoruz. Bisiklet yolları bir çizgenin ayrıtlarıdır:

| Ayrıt | a | b | c | d | e | f | g | h | i |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| Uçlar | 12 | 14 | 15 | 23 | 25 | 35 | 36 | 45 | 56 |
| Renk | 1 | 2 | 3 | 4 | 2 | 1 | 4 | 5 | 4 |

Hiçbir rengin iki kez gelmediği bir kapsayan ağaç arıyoruz. Beş ayrıtı vardır, dolayısıyla beş rengin her birini bir kez kullanır.

## Açgözlü seçim başarısız olur

Ayrıtları a'dan i'ye doğru gözden geçirin ve iki kural da hâlâ sağlanıyorsa ayrıtı alın. a, b, c, d ayrıtlarının renkleri 1, 2, 3, 4'tür ve döngü içermezler. Hepsini alırız. Şimdi e'nin rengi 2'dir ve bu renk kullanılmıştır. f ayrıtının rengi 1'dir, g ve i'ninki 4'tür. h ayrıtının rengi yeni olan 5'tir, ama 1, 4, 5 döngüsünü kapatır. Demek ki dört ayrıtla takılıp kaldık ve 6 köyünün bisiklet yolu yoktur.

::: example ex:mati-two-rules (Her kural ne söyler)
$\{a, b, c, d\}$ kümesi her kural için ayrı ayrı büyüyebilir. Yalnızca döngülerden kaçınmak istersek $g$'yi ya da $i$'yi ekleyebiliriz. Yalnızca farklı renkler istersek $h$'yi ekleyebiliriz. Ama hiçbir ayrıt iki kural için birden iyi değildir. Bunu bir kuralla karşılaştırın: bağlantılı bir çizgenin henüz kapsayan ağaç olmayan bir ormanının her zaman eklenebilecek bir ayrıtı vardır. Bu, bir matroidin değiştirme aksiyomudur (@def:grd-matroid) ve iki matroidi birleştirdiğimizde yitirilir.
:::

## Bir değiştirmeler zinciri

Baştan başlamayın. $g$'yi ekliyoruz, çünkü 6 köyüne bir bisiklet yolu gerekir. Şimdi 4 rengi iki kez gelir, dolayısıyla $d$'yi çıkarırız. 3 köyü artık yalnızca 6'ya bağlıdır ve onu $f$ ile yeniden bağlayabiliriz. 1 rengi iki kez gelir, dolayısıyla $a$ çıkar. 2 köyü son bisiklet yolunu yitirmiştir ve $e$ onu geri getirir. 2 rengi iki kez gelir, dolayısıyla $b$ çıkar. Sonunda $h$, 4 köyünü bağlar ve rengi olan 5 yenidir. Zincir şudur:
$$ g, \ d, \ f, \ a, \ e, \ b, \ h . $$ {#eq:mati-chain}
Numarası tek sayı olan yerlerdeki harfler girer, öbürleri çıkar. Yeni küme, @fig:mati-opening resminin sağındaki $\{c, e, f, g, h\}$'dir. Bu, renkleri 3, 2, 1, 4, 5 olan bir kapsayan ağaçtır.

Zinciri adım adım yeniden okuyun. $g$ ile $d$'yi, $f$ ile $a$'yı ve $e$ ile $b$'yi değiştirdiğimizde renkler aynı kalır. $d$ ile $f$'yi, $a$ ile $e$'yi ve $b$ ile $h$'yi değiştirdiğimizde ağı onarırız. Demek ki iki kural için değiştirmeler sırayla gelir. İlk $g$ ayrıtı birinci kural için, son $h$ ayrıtı ikinci kural için serbesttir. Kısım 8.6 bunu bir algoritmaya dönüştürür.

Kaç çözüm vardır? Program beş ayrıtlı bütün kümeleri denedi. Yalnızca $\{c, e, f, g, h\}$ ve $\{c, e, f, h, i\}$ bütün renkleri içeren kapsayan ağaçlardır. Ayrıtların şanslı bir sırası bunların birini bulur, ama bu sırayı önceden bilemeyiz.

## Ağaç olmadığında

Rengi 1 olan firma, $f$ bisiklet yolunu rengi 4 olan firmaya satıyor. Hâlâ bir çözüm var mıdır? Program yalnızca dört ayrıt bulur ve işte program gerektirmeyen bir neden. rengi 4 olan bütün bisiklet yollarını çıkarın. Bunlar artık $d, f, g, i$'dir. Geriye $a, b, c, e, h$ kalır ve bunlar yalnızca 1, 2, 4, 5 köylerini birbirine bağlar. 3 ve 6 köyleri yalnızdır. Demek ki üç parça vardır ve onları birleştirmek için rengi 4 olan en az iki bisiklet yolu gerekir. Ama bir taneye izin vardır.

Bu gerekçe bir yönde her zaman işler. $k$ rengin bütün ayrıtlarını çıkarmak geriye $k + 1$'den çok parça bırakıyorsa renkleri farklı bir kapsayan ağaç yoktur. Tek neden bu mudur? Kısım 8.5'te öyle olduğunu gösteriyoruz: böyle bir ağaç yoksa bunu bir renk kümesi ispatlar. İspat, renkler ve ağaçlar hakkında değildir. Herhangi iki matroid için işler.

::: check chk:mati-opening
1. Zinciri $g$ yerine $i$ ile başlatın. Hangi ayrıtlar girer ve çıkar, hangi ağacı elde edersiniz?
2. Ayrıtları i'den geriye, a'ya doğru sırayla alın. Açgözlü seçim bütün renkleri içeren bir ağaç bulur mu?
3. Şimdi $f$'nin rengi 4'tür ve 4 firması iki bisiklet yolu yapabilir. Kurallara uyan bir kapsayan ağaç bulun.
4. Altı köşeli bağlantılı bir çizgenin ayrıtlarında yalnızca dört renk vardır. Neden renkleri farklı bir kapsayan ağacı yoktur? Bunu hangi $k$ gösterir?
:::
