---
title: Çarpım tablolarından kalanlar
source: content/S3-multiplying-and-dividing/07-remainders/04-remainders-from-the-tables.md
source_hash: "d2ddebcf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$29 \div 6$ işlemini bulmak için 29 sayma pulu gerekmez. @fig:rem-line içindeki gibi sayı doğrusunda altışar sayın: 6, 12, 18, 24. Sonraki adım 30 olurdu ve bu, 29'u geçer. Demek ki 4 adım sığar ve 24'ten 29'a 5 daha vardır. Böylece $29 \div 6 = 4 \text{ kalan } 5$ olur.

::: figure fig:rem-line {fig=s3-rem-line width=1}
$29 \div 6$: 6'lık 4 sıçrama 24'e ulaşır, 5 daha 29'a ulaştırır.
:::

::: proposition prop:rem-tables (Sığan en büyük işlem)
Bir sayıya bölmek için, o sayının çarpım tablosunda, paylaştığınız sayıdan büyük olmayan en büyük çarpımı bulun. Bu çarpımın öbür çarpanı cevaptır, aradaki fark ise kalandır.
:::

::: proof (Neden işe yarar)
Çarpım, dolu gruplardaki nesnelerin sayısıdır. Tablodaki daha büyük bir çarpım fazla olur. Bu yüzden dolu gruplar, sığan en büyük çarpımı kullanır ve geriye kalan farktır.
:::

::: example ex:rem-legs (Masa ayakları)
Eren'in 30 masa ayağı var ve her masa için 4 ayak gerekiyor. $7 \times 4 = 28$ eder, $8 \times 4 = 32$ ise fazladır. Böylece $30 \div 4 = 7 \text{ kalan } 2$ olur: Eren 7 masa yapabilir ve 2 ayak artar.
:::

::: pitfall pit:rem-past-the-number (Sayıyı geçmeyin)
$29 \div 6$ için Kim $5 \times 6 = 30$ alıyor, çünkü 30, 29'a yakın. Ama 30, 29'dan büyüktür, bu yüzden 6'lık 5 dolu grup sığmaz. $4 \times 6 = 24$ alın.
:::

## Oyun: Artan sayı yarışı

Bir zar, 10 ile 30 arasındaki kartlardan oluşan bir deste ve 0'dan 15'e kadar bir yol ile iki kişinin oynadığı bir oyun. Her oyuncunun 0'da bir pulu var. Sıra size geldiğinde bir kart çekin ve zarı atın. Karttaki sayıyı zardaki sayıya bölün ve pulunuzu kalan kadar ilerletin. Zarda 1 gelirse kalan olmaz, bu yüzden sıranız boşa gider. 15'e ilk ulaşan oyuncu kazanır. @fig:rem-game bir turu gösteriyor.

::: figure fig:rem-game {fig=s3-rem-game width=0.95}
Artan sayı yarışı: 23 kartı ve zardaki 4, $23 \div 4 = 5 \text{ kalan } 3$ verir, bu yüzden Canan 3 ilerler.
:::

::: check chk:rem-tables
1. $25 \div 3$ ve $25 \div 7$ işlemlerini bulun.
2. $40 \div 9$ ve $50 \div 8$ işlemlerini bulun.
3. Artan sayı yarışında elde edebileceğiniz en büyük kalan kaçtır?
:::
