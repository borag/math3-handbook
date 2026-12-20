---
title: Kümeler
source: content/F1-proofs/04-sets/index.md
source_hash: "582994a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

12'yi bölen sayıları yazın: 1, 2, 3, 4, 6 ve 12. Şimdi 18'i bölen sayıları yazın: 1, 2, 3, 6, 9 ve 18. Her liste altı üyesi olan tek bir nesnedir ve bu iki nesneyi karşılaştırabiliriz. 1, 2, 3 ve 6 olmak üzere dört sayı her iki listede de vardır. Bunlar 12 ile 18'in ortak bölenleridir ve en büyüğü olan 6, en büyük ortak bölendir. @fig:sets-opening içindeki resim iki listeyi kesişen iki çemberin içine yerleştirir ve ortak sayıları boyalı kesişim bölgesine yazar.

::: figure fig:sets-opening {fig=f1-sets-opening width=0.6}
12'nin bölenleri ($A$ kümesi) ve 18'in bölenleri ($B$ kümesi). Boyalı kesişim bölgesi her iki kümede de bulunan sayıları, yani $\{1, 2, 3, 6\}$ kümesini içerir: bunlar 6'nın bölenleridir.
:::

Tek bir nesne gibi ele aldığımız nesneler topluluğuna küme denir. Kümeler matematiğin ortak dilidir. Düzlemdeki bir doğru noktaların bir kümesidir, bir denklemin çözümleri bir küme oluşturur ve sonraki iki bölümde bir fonksiyon ile bir bağıntı ikililerin birer kümesi olacaktır. Bu bölüm size bu dilin sözcüklerini ve simgelerini verir: elemanlar, alt kümeler, birleşimler, kesişimler, farklar ve tümleyenler. Ayrıca kitabın geri kalanında kullanacağınız bir ispat yöntemini de öğretir. İki kümenin eşit olduğunu göstermek için birinin bir elemanını alıp onun öbür kümede olduğunu gösterirsiniz, sonra aynısını ters yönde yaparsınız. Böyle bir ispatın her adımı Bölüm 1, 2 ve 3'ün mantığını kullanır: “ve”, “veya”, “değil”, “ise” ve niceleyiciler. Bölüm bir uyarıyla biter. Tanımlayabildiğimiz her topluluk bir küme değildir ve Bertrand Russell 1901'de bir çelişki doğuran bir tanım buldu.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümeyi elemanlarının listesiyle ve bir özellikle yazmak, bir nesnenin bir kümenin elemanı olup olmadığına karar vermek;
- “elemanıdır” ile “alt kümesidir” arasındaki farkı söylemek;
- bir kümenin başka bir kümenin alt kümesi olduğunu ispatlamak ve iki kapsama göstererek iki kümenin eşit olduğunu ispatlamak;
- birleşimleri, kesişimleri, farkları ve tümleyenleri hesaplamak ve Venn şemalarıyla çizmek;
- dağılma yasaları ve De Morgan yasaları gibi küme yasalarını mantık yasalarından ispatlamak;
- sonsuz bir aralıklar ailesinin birleşimini ve kesişimini hesaplamak;
- küçük bir kümenin alt kümelerini listelemek, sonlu kümelerin alt kümelerini ve sıralı ikililerini saymak;
- Russell paradoksunu ve matematiğin ondan nasıl kaçındığını açıklamak.

## Ön koşullar

Bölüm 1'in mantığına ihtiyacınız var: “ve”, “veya” ve “değil” bağlaçları, “$P$ ise $Q$” koşullu önermesi, “$P$ ancak ve ancak $Q$” iki yönlü koşullu önermesi ve önermeler için De Morgan yasaları. Bölüm 2'den “her” ve “vardır” niceleyicilerini ve niceleyicili önermelerin değillemesini bilmeniz gerekir. Bölüm 3'ten doğrudan ispatlara, çelişkiyle ispatlara ve karşı örneklere ihtiyacınız var. Okuldan tam sayıları, rasyonel ve gerçek sayıları, sayı doğrusunun aralıklarını ve denklemlerin çözüm kümelerini bilmeniz gerekir.
