---
title: Tam sayılar ve bölme
source: content/F1-proofs/08-integers/index.md
source_hash: "aae9163b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

23 şekeri 5 çocuk arasında, her çocuğa aynı sayıda gelecek biçimde paylaştırın. Her çocuk 4 şeker alır ve 3 şeker artar. Bunu okulda “23'ün 5'e bölümü 4, kalan 3” diye öğrendiniz ve $23 = 4 \cdot 5 + 3$ diye yazdınız. Kalan 3, 5'ten küçüktür, çünkü 5 şeker artsaydı her çocuk bir şeker daha alabilirdi. Kalanlı bölme denen bu küçük olgu, bu bölümün aracıdır. Onunla iki sayıyı bölen en büyük sayıyı buluruz, $3x + 5y = 1$ gibi denklemleri tam sayılarda çözeriz ve sayıları 2 tabanında ya da başka herhangi bir tabanda yazarız. @fig:division-line içindeki resim, kalanlı bölmeyi sayı doğrusu üzerinde gösteriyor.

::: figure fig:division-line {fig=f1-division-line width=0.85}
5 ile kalanlı bölme. Yaylar, 0'dan 5'in $a$ sayısını geçmeyen en büyük katına kadar 5'er birimlik adımlardır. Bu kattan $a$'ya kadar olan kalın parça, $0 \leq r < 5$ olan $r$ kalanıdır. (a) $a = 23$. (b) $a = -7$: kalan 3'tür, $-2$ değil.
:::

Kalanlı bölmeyi Bölüm 3 ve 6'da okuldan bilinen bir olgu olarak kullandınız. Burada onu ispatlıyoruz. Bir ispat için bir başlangıç noktası gerekir, bu yüzden bölüm, kitabın verilmiş kabul ettiği tam sayı kurallarının bir listesiyle başlıyor. Bu kurallardan ve Bölüm 7'deki iyi sıralama ilkesinden başka her şeyi ispatlarız: bölme algoritmasını, en büyük ortak bölen için Öklid algoritmasını, Bézout özdeşliğini ve sayıların bir tabanda gösterimini. Bu bölümdeki iki algoritma iki bin yıldan da eskidir ve ikisi de güvenli bir web sayfasını kontrol eden her bilgisayarda hâlâ kullanılır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- tam sayıların aritmetik ve sıralama kurallarını belirtmek ve bunlardan basit sonuçlar ispatlamak;
- bölünebilmeyle ilgili olguları tanımdan ispatlamak;
- bölme algoritmasını, hiçbir zaman negatif olmayan bir kalanla belirtmek ve ispatlamak;
- iki tam sayının en büyük ortak bölenini Öklid algoritmasıyla hesaplamak ve algoritmanın neden durduğunu ve neden doğru cevabı verdiğini açıklamak;
- genişletilmiş algoritmayla $ax + by = \gcd(a, b)$ olacak biçimde $x$ ve $y$ tam sayılarını bulmak ve $ax + by = c$ denkleminin ne zaman tam sayı çözümü olduğuna karar vermek;
- en küçük ortak katları hesaplamak ve $\gcd(a, b) \operatorname{lcm}(a, b) = ab$ eşitliğini kullanmak;
- bir doğal sayıyı $b \geq 2$ olan herhangi bir tabanda yazmak ve basamaklarının tek türlü belirlendiğini ispatlamak.

## Ön koşullar

Bölüm 1 ile 3 arasındaki mantığa ve ispat yöntemlerine, ayrıca Bölüm 3'ün kullandığı “$a$, $b$'yi böler” anlamına ihtiyacınız var. Bölüm 6'dan, bir resim ve bazı alıştırmalar için kısmi sıralamaları ve Hasse diyagramlarını (@def:hasse-diagram) bilmeniz gerekir. Bölüm 7'den tümevarımla ispatı (@thm:induction), güçlü tümevarımı (@thm:strong-induction), iyi sıralama ilkesini (@thm:well-ordering) ve Fibonacci sayılarını (@def:fibonacci) bilmeniz gerekir.
