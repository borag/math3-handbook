---
title: İki ve dört karenin toplamları
source: content/T1-elementary-number-theory/06-sums-of-squares/index.md
source_hash: "13a62d4b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi sayılar iki karenin toplamıdır? 5 sayısı $2^2 + 1^2$'ye eşittir, 25 ise hem $5^2 + 0^2$ hem de $4^2 + 3^2$'ye eşittir. 3 sayısı iki karenin toplamı değildir, 21 de değildir. $n = x^2 + y^2$ yazmanın her yolu, @fig:sqs-opening içinde görüldüğü gibi, yarıçapı $\sqrt n$ olan çember üzerinde tam sayı koordinatlı bir noktadır.

::: figure fig:sqs-opening {fig=t1-sqs-opening width=0.95}
$n = 5$, $25$ ve $65$ için $x^2 + y^2 = n$ çemberleri üzerindeki tam sayı koordinatlı noktalar. İşaretler ve sıra önemlidir, bu yüzden $5 = (\pm 2)^2 + (\pm 1)^2 = (\pm 1)^2 + (\pm 2)^2$ yazımı 8 nokta verir.
:::

Fermat asal sayılar için cevabı 1640'ta buldu: tek sayı olan bir asal, ancak ve ancak 4'e bölündüğünde kalan 1 ise iki karenin toplamıdır. Bu bölüm onun iddiasını iki kez ispatlar: bir kez güvercin yuvası ilkesiyle, bir kez de tek bir involüsyonla. Sonra iki karenin toplamı olan bütün sayıları bulur, her çember üzerindeki noktaları $a + bi$ biçimindeki Gauss tam sayılarıyla sayar ve her pozitif tam sayının dört karenin toplamı olduğunu söyleyen Lagrange teoremini ispatlar. Bölüm üç kareyle ve küpler ile daha yüksek kuvvetler için Waring problemiyle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $n$ sayısının iki karenin toplamı olup olmadığına asal çarpanlara ayrılışından karar vermek ve yazılış yollarını saymak;
- $p \equiv 1 \pmod 4$ olan bir asalı, $p$ modülünde $-1$'in bir karekökünden yola çıkarak hızla $x^2 + y^2$ biçiminde yazmak;
- $\mathbb{Z}[i]$ içinde kalanlı bölme yapmak, orada Öklid algoritmasını çalıştırmak ve Gauss asallarını listelemek;
- her pozitif tam sayının dört karenin toplamı olduğunu ve $4^a(8b + 7)$ biçimindeki sayıların üç karenin toplamı olmadığını ispatlamak;
- Waring problemini ve $g(2) = 4$, $g(3) = 9$ ile $g(4) = 19$ değerlerini ifade etmek.

## Ön koşullar

F1'den [[prime|asal]] sayıları, [[congruence|denklikleri]], [[euclid-lemma|Öklid lemmasını]] ve onun [[bezout-identity|Bézout özdeşliğiyle]] ispatını, [[fundamental-theorem-of-arithmetic|aritmetiğin temel teoremini]] ve [[pigeonhole-principle|güvercin yuvası ilkesini]] (@cor:card-pigeonhole) bilmeniz gerekir. Bölüm 3'ten, $-1$'in tek sayı olan bir $p$ asalı modülünde ancak ve ancak $p \equiv 1 \pmod 4$ ise kare olduğunu (@sec:qres-minus-one-two) ve Euler ölçütünü (@thm:qres-euler-criterion) bilmeniz gerekir. @sec:sqs-gaussian kısmında okuldan bildiğiniz $a + bi$ karmaşık sayıları ve onların mutlak değeri kullanılır.
