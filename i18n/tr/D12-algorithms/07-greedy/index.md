---
title: Açgözlü algoritmalar ve değiştirme argümanları
source: content/D12-algorithms/07-greedy/index.md
source_hash: "c2dd8e45"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir konferans salonuna bir gün için on iki istek gelir. Her istek bir zaman aralığıdır ve çakışan iki istek salonu birlikte kullanamaz. @fig:grd-opening içindeki resim on iki aralığı gösterir. Salon olabildiğince çok istek kabul etmek için hangi istekleri kabul etmelidir? Basit bir kural işe yarar: önce biten isteği kabul edin, onunla çakışan istekleri çıkarın ve bunu yineleyin. Kural $2, 4, 6, 8, 10, 12$ numaralı altı aralığı kabul eder. $2^{12}$ alt kümenin hepsini tarayan bir arama, aralıklardan hiçbir yedisinin ikişer ikişer ayrık olmadığını ve altı aralıktan oluşan tek kümenin bu olduğunu doğrular.

::: figure fig:grd-opening {fig=d12-grd-opening width=0.95}
Bir konferans salonu için zaman aralıkları olarak on iki istek. “Önce biten isteği kabul edin ve yineleyin” kuralı, vurgu renginde gösterilen altı aralığı kabul eder. Aralıklardan hiçbir yedisi ikişer ikişer ayrık değildir.
:::

Bu türden bir kural açgözlüdür. Her seferinde bir seçim yapar, o anda en iyi görünen seçimi, ve hiçbir seçimi geri almaz. Açgözlü kurallar hızlı ve kısadır, ama bunların çoğu, problemlerin çoğunda yanlıştır. Asıl iş ispattadır. Bu bölüm, bir açgözlü kuralın optimal olduğunu ispatlamak için iki yol verir. Birincisinde açgözlü çözüm, adım adım, diğer her çözümün önünde kalır. İkincisinde bir değiştirme argümanı, optimal bir çözümü her seferinde küçük bir takasla, onu kötüleştirmeden açgözlü çözüme dönüştürür.

Bölüm, bu iki yöntemi çizelgelemeye, metni sıkıştıran Huffman kodlarına ve en küçük kapsayan ağaçlara uygular. En küçük kapsayan ağaçlarda Kruskal ve Prim algoritmalarına Borůvka algoritmasını ekler. Sonra açgözlü yöntemin neden işe yaradığını sorar. Büyük bir problem ailesi için cevap, değiştirme aksiyomu olan bir küme sistemi, yani matroiddir. Rado ve Edmonds teoremi, açgözlü yöntemin bütün ağırlıklar için ancak ve ancak sistem bir matroid ise optimal olduğunu söyler. Bölüm, açgözlü yöntemin başarısız olduğu problemlerle ve Mathlib'deki matroidlerle sona erer.

`examples/D12/greedy` Go paketi bölümün bütün algoritmalarını, küçük girdilerde kaba kuvvetle karşılaştıran testleriyle birlikte içerir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- en erken bitiş zamanıyla ayrık aralıklardan oluşan en büyük kümeyi bulmak ve bunun optimal olduğunu önde kalma argümanıyla ispatlamak;
- aralıkları, derinlikleri kadar az sayıda odaya ayırmak; en büyük gecikmeyi ya da tamamlanma zamanlarının ağırlıklı toplamını bir değiştirme argümanıyla en küçük yapmak;
- bir önek kodunu ikili bir ağaçla tanımlamak, Kraft eşitsizliğini ifade edip ispatlamak, bir yığınla Huffman kodu kurmak ve bunun optimal olduğunu ispatlamak;
- en küçük kapsayan ağaçların kesim ve döngü özelliklerini ifade etmek, Borůvka algoritmasını $O(m \log n)$ adımda çalıştırmak ve ağırlıklar farklıysa ağacın tek olduğunu göstermek;
- bir matroidin aksiyomlarını ifade etmek, çizgesel ve düzgün matroidleri vermek ve Rado ve Edmonds teoremini ispatlamak;
- açgözlü bir kuralın başarısız olduğu örnekler vermek ve kesirli sırt çantası problemini açgözlü yöntemle çözmek.

## Ön koşullar

D1'den [[spanning-tree|kapsayan ağaçlar]] (@def:spanning-tree), kesim özelliği (@thm:cut-property), Kruskal ve Prim algoritmaları (@alg:kruskal, @alg:prim, @thm:kruskal-correct), [[rooted-tree|köklü ağaçlar]] (@def:rooted-tree) ve açgözlü boyama (@alg:greedy-coloring, @thm:greedy-bound) gerekir. Bölüm 1'den kelime RAM (@def:amz-word-ram) gerekir. Bölüm 4'ten öncelik kuyrukları (@def:dst-priority-queue, @prop:dst-heap-ops), Bölüm 5'ten birleştir-bul yapısı (@alg:dsu-find, @alg:dsu-union) gerekir.
