---
title: "Domino ilkesi: tümevarımla ispat"
source: content/S20-sequences-and-series/08-proof-by-induction/index.md
source_hash: "694b55ac"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir masanın üzerine uzun bir domino sırası dizin. Dominolar birbirine yeterince yakın olsun, öyle ki biri devrilince sonrakine çarpsın. İlk dominoyu itin. Sonu olmayan bir sırada bile her domino devrilir mi? Her dominoyu tek tek izlemenize gerek yok. İki bilgi yeter: ilk domino devrilir ve devrilen her domino kendinden sonrakini devirir.

::: figure fig:dmn-opening {fig=s20-dmn-opening width=1}
Bir domino sırası. Bir itiş ilk dominoyu başlatır. Devrilen her domino sonrakine çarpar, böylece devrilme bütün sıra boyunca ilerler.
:::

Önceki bölümlerde birçok formülü bir tablodan bulduk: tek sayıların toplamı, bir geometrik serinin toplamı, bir kuralın terimleri. Bir tablo yalnızca birkaç durumu kontrol eder, bir formül ise bütün doğal sayılar hakkında konuşur. Bu bölüm, @fig:dmn-opening içindeki dominoların yaptığı gibi, hepsini iki adımla kontrol eden bir yöntem veriyor. Bu yöntem tümevarımla ispattır.

::: note {for=teachers}
@sec:dmn-patterns, 40 durumda ya da 5 durumda doğru olup sonra bozulan örüntüleri gösterir, böylece öğrenciler ispata duyulan gereksinimi hisseder. @sec:dmn-principle ilkeyi ifade eder, başlangıç adımını, tümevarım adımını ve tümevarım hipotezini adlandırır ve yazılı ispat için sabit bir biçim verir. @sec:dmn-sums toplam formüllerini ve indirgeme bağıntısı olan bir kural için bir formülü ispatlar. @sec:dmn-divisibility bölünebilirlik özelliklerini ve eşitsizlikleri ispatlar, bazılarını 1'den başka bir sayıdan başlatarak. @sec:dmn-pitfalls yanlış ispatları gösterir ve ilkenin daha güçlü bir biçimini verir. Sık görülen hatalar, $n + 1$ için olan önermeyi ispatlamadan önce kullanan bir tümevarım adımı ve unutulan bir başlangıç adımıdır. Öğrencilerden her adımda “Varsayalım” ve “Göstermeliyiz” ifadelerini iki ayrı satıra yazmalarını isteyin.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir durum tablosunun, bütün doğal sayılar hakkındaki bir önermeyi neden ispatlamadığını açıklamak;
2. tümevarım ilkesini ifade etmek ve iki adımını adlandırmak;
3. toplam formüllerini, bölünebilirlik özelliklerini ve eşitsizlikleri tümevarımla ispatlamak;
4. önerme gerektiriyorsa tümevarıma 1'den başka bir sayıda başlamak;
5. yanlış bir tümevarım ispatındaki hatayı bulmak.

## Başlamadan önce

S11'den [[counterexample|karşı örnek]] kavramını, S16'dan da iki sütunlu ispattaki gibi her satırın bir gerekçesi olduğu ispat alışkanlığını bilmeniz gerekir. Bölüm 3'ten @thm:gau-sum teoremindeki $1 + 2 + \dots + n = \frac{n(n + 1)}{2}$ toplamını, Bölüm 5'ten de @thm:gsm-sum teoremindeki geometrik serinin toplamını bilmeniz gerekir. Bölüm 6'dan [[sigma-notation|toplam sembolünü]], Bölüm 7'den [[fibonacci-sequence|Fibonacci dizisini]] ve onun [[recursive-rule|indirgeme bağıntısını]] bilmeniz gerekir. S10'dan bir doğal sayının [[factorization-into-primes|asal çarpanlara ayrılışını]] bilmeniz gerekir.
