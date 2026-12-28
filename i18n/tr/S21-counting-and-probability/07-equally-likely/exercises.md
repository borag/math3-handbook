---
title: Alıştırmalar
source: content/S21-counting-and-probability/07-equally-likely/exercises.md
source_hash: "d10064fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:eql-coin-die {level=1}
Bir madenî para ve bir zar atılıyor. Örnek uzayı $(\mathrm{T}, 3)$ gibi ikililerden oluşan bir küme olarak yazın ve eleman sayısını bulun. “Tura ve çift sayı” olayını bir küme olarak yazın ve olasılığını bulun.
:::

::: exercise exr:eql-banana {level=1}
BANANA kelimesinin altı harfi altı karta yazılıyor ve rastgele bir kart çekiliyor. A, N ve B için olasılığı bulun. A için cevap neden $\frac{1}{3}$ değildir?
:::

::: exercise exr:eql-card-rules {level=1}
52 kartlık bir desteden bir kart çekiliyor. Resimli kart, vale, kız ya da papazdır. Şunların olasılığını bulun: (a) papaz veya kız, (b) kırmızı kart veya resimli kart, (c) kupa olmayan kart, (d) ne kupa ne de as.
:::

::: exercise exr:eql-two-dice {level=1}
İki zar atılıyor. Şunların olasılığını bulun: (a) toplam en çok 4, (b) en az bir zar altı gösteriyor, (c) iki sayının çarpımı çift.
:::

::: exercise exr:eql-numbers {level=1}
İki olay için $P(A) = 0.45$, $P(B) = 0.3$ ve $P(A \cap B) = 0.1$ olsun. Şunları bulun: (a) $P(A \cup B)$, (b) ne $A$ ne de $B$ olayının gerçekleşme olasılığı, (c) $A$ olayının gerçekleşip $B$ olayının gerçekleşmeme olasılığı.
:::

::: exercise exr:eql-red-hand {level=1}
52 karttan 5 kartlık bir el dağıtılıyor. Şunların olasılığını bulun: (a) 5 kartın hepsi kırmızı, (b) elde dört as da var.
:::

::: exercise exr:eql-teachers {level=1}
5 öğretmen ve 7 öğrenci arasından kurayla 3 kişilik bir grup seçiliyor. Grupta yalnızca öğrenci olma olasılığını ve grupta en az bir öğretmen olma olasılığını bulun.
:::

::: exercise exr:eql-full-house {level=2}
Full, 5 kartlık bir eldir: aynı değerde üç kart ve başka bir değerde iki kart içerir. Örneğin üç papaz ve iki beşli. Fulleri sayın ve full olasılığını bulun.
:::

::: exercise exr:eql-two-pairs {level=2}
İki çiftli el, bir değerden iki kart, ikinci bir değerden iki kart ve üçüncü bir değerden beşinci bir kart içerir. İki çiftli bir el gelme olasılığını bulun. Cevap neden $\binom{13}{1}\binom{4}{2}\binom{12}{1}\binom{4}{2}\binom{44}{1}$ sayısının $\binom{52}{5}$ sayısına bölümü değildir?
:::

::: exercise exr:eql-letter {level=2}
BARDAK kelimesinin altı harfi rastgele bir sırayla yan yana diziliyor. İki A harfinin yan yana olma olasılığını bulun.
:::

::: exercise exr:eql-round-table {level=2}
Aralarında Ayşe ve Eren'in de bulunduğu sekiz kişi, 8 sandalyeli yuvarlak bir masaya rastgele bir sırayla oturuyor. Ayşe ile Eren'in yan yana oturma olasılığını bulun. @ex:eql-seats içindeki sıra ile karşılaştırın.
:::

::: exercise exr:eql-months {level=2}
Beş kişi doğdukları ayı söylüyor. 12 ayın eş olasılıklı olduğunu varsayın. En az ikisinin aynı ayı söyleme olasılığını bulun.
:::

::: exercise exr:eql-divisible {level=2}
1'den 100'e kadar olan sayılardan rastgele bir sayı seçiliyor. Sayının 2'ye, 3'e veya 5'e bölünme olasılığını bulun.
:::

::: exercise exr:eql-lower-bound {level=2}
Her $A$ ve $B$ olayı için $P(A \cap B) \ge P(A) + P(B) - 1$ olduğunu ispatlayın. Bir anket, bir okuldaki öğrencilerin $\%70$'inin müziği, $\%60$'ının sporu sevdiğini söylüyor. İkisini de seven öğrencilerin en küçük olası oranı nedir?
:::

::: exercise exr:eql-socks {level=3}
Bir çekmecede 6 çift çorap var ve 6 çiftin renkleri farklı. Rastgele dört çorap çıkarılıyor. Aralarında aynı renkten en az bir çift olma olasılığını bulun.
:::

::: exercise exr:eql-your-birthday {level=3}
Bir odada başka kaç kişi olmalıdır ki en az birinin sizinle aynı gün doğmuş olma olasılığı $\frac{1}{2}$'den büyük olsun? Cevabı doğum günü probleminin 23 sayısıyla karşılaştırın ve farkı açıklayın.
:::

::: exercise exr:eql-ranks {level=3}
5 kartlık bir elin 5 farklı değerde olma olasılığını bulun. Cevabı kullanarak bütün ellerin yarısından fazlasının 5 farklı değerde olduğunu gösterin.
:::

::: exercise exr:eql-more-heads {level=4}
Ayşe $n + 1$ hilesiz madenî para atıyor, Bob ise $n$ hilesiz madenî para atıyor. Ayşe'nin Bob'dan daha fazla tura atma olasılığının tam olarak $\frac{1}{2}$ olduğunu ispatlayın.
:::

## Konuşalım

1. Bir hava tahmini “yarın yağmur olasılığı $\%70$” diyor. Örnek uzay ne olabilir? Çıktıları eş olasılıklı mı? Bu olasılık, bir zarda altı gelme olasılığından nasıl farklıdır?
2. Doğum günü problemi, 365 günün hepsinin eş olasılıklı doğum günü olduğunu varsayar. Oysa bazı aylarda diğerlerinden daha fazla çocuk doğar ve ikizlerin doğum günü aynıdır. Bu durumlar ortak bir doğum gününü daha olası mı yoksa daha az olası mı kılar? Neden?
3. 49 sayıdan 6 sayı seçilen bir lotoda 1, 2, 3, 4, 5, 6 bileti diğer her bilet kadar olasılığa sahiptir. Neden az kişi onu seçer? İkramiyeyi diğer kazananlarla paylaşmak zorundaysanız onu seçmemek için bir neden var mı?
4. Proje. 23 kişilik ya da daha büyük birkaç grup bulun: sınıflar, spor takımları, bir futbol maçının oyuncuları. Doğum günlerini araştırın ya da sorun ve ortak doğum günü olan grupları sayın. Bu grupların oranını $p_{23} \approx 0.507$ ile ve gruplarınızın büyüklükleri için @fig:eql-opening içindeki değerlerle karşılaştırın.
