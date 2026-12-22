---
title: "Sınırlar: Singleton, Hamming, Plotkin ve Gilbert-Varshamov"
source: content/D5-coding-theory/04-bounds/index.md
source_hash: "54422a7c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluğu 8 olan ikili kelimelerden, herhangi ikisi en az 3 yerde farklı olacak biçimde kaç tane seçebiliriz? Yanıt 20'dir, 9 uzunluğu için de 40'tır (@fig:cbd-opening). Daha uzun kelimeler için kesin sayı çoğunlukla bilinmiyor. Bu bölüm iki yönden sınırlar ispatlar. Bir sayma akıl yürütmesi bir kodun çok büyük olamayacağını, açgözlü ya da rastgele bir seçim ise büyük kodların var olduğunu gösterir.

::: figure fig:cbd-opening {fig=d5-cbd-opening width=1}
Uzunluğu $n$ olan ve bütün uzaklıkları en az $d$ olan ikili kelimelerin en büyük sayısı. Bu bölümün sınırları ve kısa aramalar, çerçeveli üçü dışında bütün değerleri ispatlar. Bu üçü için $A_2(8, 3) \le 20$'yi literatürden alıyoruz.
:::

Uzun kodlar için sınırlar, $\delta$ göreli uzaklığı ile $R$ oranının düzleminde eğriler olur. Eğriler arada bir boşluk bırakır ve ikili kodlar için bu boşluğu kimse kapatmamıştır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Singleton, Hamming ve Plotkin sınırlarını ispatlamak ve verilen $n$ ve $d$ için hangisinin en iyi olduğunu söylemek;
- bir MDS kodunu, üreteç matrisinin ya da denetim matrisinin sütunlarından tanımak;
- Gilbert-Varshamov sınırını açgözlü bir seçimle, bir denetim matrisinin sütunlarıyla ve rastgele bir doğrusal kodla ispatlamak;
- her sınırı, uzun kodlar için, $\delta$'nın kesin aralığıyla birlikte bir eğriye dönüştürmek;
- bir kod ailesinin asimptotik olarak iyi olup olmadığına karar vermek.

## Ön koşullar

Bölüm 1'den en küçük uzaklık (@def:chan-min-distance), oran (@def:chan-rate), yuvarlar ve hacimleri (@thm:chan-ball-volume) ve @thm:chan-correct-detect gerekir. Uzun kodlar için ayrıca $h_q$ entropi fonksiyonu (@prop:chan-entropy-increasing) ve bir yuvarın entropiyle kestirimi (@thm:chan-ball-entropy) gerekir. Bölüm 2'den üreteç ve denetim matrisleri, bilgi kümeleri (@def:lcod-information-set), en küçük uzaklığı sütunlarla veren kural (@thm:lcod-columns), dual kod (@def:lcod-dual) ve rastgele kodlar (@prop:lcod-random-contains) gerekir.

Bazı örnekler Bölüm 3'ün Hamming kodlarını, onların duali olan simpleks kodlarını ve Golay kodunu kullanır. Bu örnekleri atlayabilirsiniz. D1'den Markov eşitsizliği (@prop:dp-markov) ve [[double-counting|iki yoldan sayma]] gerekir.
