---
title: "Hikâye ve kısa yol"
source: content/S20-sequences-and-series/03-gauss-sum/01-gau-story.md
source_hash: "356b8765"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Carl Friedrich Gauss, 30 Nisan 1777'de Almanya'nın kuzeyindeki Braunschweig'da doğdu. Ünlü bir matematikçi oldu ve sayılar, astronomi ve yerkürenin biçimi üzerinde çalıştı [@oconnor1996b]. Onun toplamının hikâyesi birçok biçimde anlatılır. Elimizdeki en eski anlatımla başlıyoruz.

## En eski anlatım

Gauss 1855'te Göttingen'de öldü. Ertesi yıl, onu Göttingen'de tanıyan Wolfgang Sartorius von Waltershausen, onun anısına kısa bir kitap yayımladı [@sartorius1856, s. 12 ile 13]. Kitap, Gauss'un 1784'te, yedinci yaş gününden sonra, Büttner adlı bir öğretmenin okuluna girdiğini anlatır. Yaklaşık yüz çocuk alçak tavanlı tek bir odada otururdu ve öğretmen elinde bir kamçıyla aralarında dolaşırdı.

İki yıl sonra Gauss aritmetik sınıfına geçti. Büttner bir aritmetik serinin toplamını soru olarak daha yeni vermişti ki Gauss taş tahtasını masaya koydu ve Braunschweig lehçesiyle “Ligget se'” dedi: işte orada duruyor. Tahtasında tek bir sayı vardı ve bu sayı doğruydu. Öteki cevapların çoğu yanlıştı. Kitap, Gauss'un yaşlandığında bu hikâyeyi sık sık ve zevkle anlattığını söyler.

Kitap, sınıfın hangi sayıları toplaması gerektiğini söylemez ve Gauss'un toplamı nasıl bulduğunu da söylemez. Sonraki kitaplar bu ayrıntıları doldurur. Çoğu, sayıların 1'den 100'e kadar olduğunu ve Gauss'un bunları 101'lik 50 çift hâlinde topladığını söyler [@oconnor1996b]. Brian Hayes hikâyenin birçok sürümünü bir araya getirdi [@hayes2006]. Sayılar, Gauss'un yaşı ve yöntem bir sürümden ötekine değişir, bu yüzden o odada ne olduğunu bilemeyiz. @fig:gau-timeline tarihleri sıraya koyuyor.

::: figure fig:gau-timeline {fig=s20-gau-timeline width=1}
Hikâyenin tarihleri. Gauss 1777'de doğar, 1784'te Büttner'in okuluna girer ve yaklaşık iki yıl sonra aritmetik sınıfına geçer. 1855'te ölür ve Sartorius von Waltershausen'in anı kitabı hikâyeyi 1856'da anlatır. 2006'da Hayes hikâyenin sürümlerini karşılaştırır.
:::

## Çiftlerle kısa yol

Hikâyedeki kısa yol, sayı adedi çift olan her durumda işe yarar. @fig:gau-pairs (a) bunu 1'den 10'a kadar olan sayılar için gösteriyor. İlk ve son sayı $1 + 10 = 11$ eder. Her uçtan bir adım içeri girdiğimizde soldaki sayı 1 artar, sağdaki sayı 1 azalır, bu yüzden çiftin toplamı yine 11 olur. 10 sayı 5 çift oluşturur ve toplam $5 \cdot 11 = 55$ olur.

::: figure fig:gau-pairs {fig=s20-gau-pairs width=1}
(a) 1'den 10'a kadar olan sayılar 5 çift oluşturur ve her çiftin toplamı 11'dir. (b) 1'den 9'a kadar olan sayılar 10'luk 4 çift oluşturur ve ortadaki 5 sayısının eşi yoktur.
:::

Sayı adedi tek sayı olduğunda ortada bir sayı kalır. @fig:gau-pairs (b) 1'den 9'a kadar olan sayıları gösteriyor: 10'luk dört çift ve ortadaki 5. Toplam $4 \cdot 10 + 5 = 45$ olur. Bu işe yarar ama iki durumu farklı biçimde ele almamız gerekir. Daha iyi bir kısa yol ikisini de aynı biçimde ele alır.

## İki satırla kısa yol

Toplamı, @fig:gau-rows içindeki gibi, bir kez düz, bir kez ters sırayla iki kez yazın. Her sütunda bir sayı ve onun eşi bulunur, bu yüzden her sütunun toplamı aynıdır.

::: figure fig:gau-rows {fig=s20-gau-rows width=1}
$1 + 2 + \dots + 9$ toplamı düz ve ters sırayla yazılmış. 9 sütunun her birinin toplamı 10'dur, bu yüzden iki satırın toplamı $9 \cdot 10 = 90$ eder ve bir satır 45 eder.
:::

::: proposition prop:gau-first-n (İlk $n$ sayma sayısının toplamı)
Her $n \ge 1$ doğal sayısı için şu eşitlik geçerlidir:
$$ 1 + 2 + 3 + \dots + n = \frac{n(n + 1)}{2}. $$
:::

::: proof
Toplama $S$ deyin. Onu düz ve ters sırayla yazın:
$$ S = 1 + 2 + \dots + (n - 1) + n, \qquad S = n + (n - 1) + \dots + 2 + 1. $$
İki satırı sütun sütun toplayın. $k$. sütunda üstteki sayı $k$, alttaki sayı $n + 1 - k$ olduğundan sütunun toplamı $n + 1$ eder. $n$ sütun vardır, bu yüzden $2S = n(n + 1)$ olur. 2'ye bölün.
:::

İspat, $n$'nin çift mi tek mi olduğunu sormaz. $n(n + 1)$ çarpımı her zaman çifttir, çünkü iki ardışık sayıdan biri çifttir. Bu yüzden formül her zaman bir doğal sayı verir.

::: example ex:gau-thousand (Daha büyük toplamlar)
$n = 100$ için formül $\frac{100 \cdot 101}{2} = 5050$ verir. Bu, hikâyedeki sayıdır. $n = 1000$ için $\frac{1000 \cdot 1001}{2} = 500\,500$ verir.

$51 + 52 + \dots + 100$ toplamı, 100'e kadar olan toplamdan 50'ye kadar olan toplamın çıkarılmasıyla bulunur: $5050 - \frac{50 \cdot 51}{2} = 5050 - 1275 = 3775$. İki satır yöntemi de aynı sonucu verir. 50 sayı vardır ve her sütunun toplamı $51 + 100 = 151$ eder, bu yüzden toplam $\frac{50 \cdot 151}{2} = 3775$ olur.
:::

::: pitfall pit:gau-odd-pairs (Tek sayıda terimin çiftleri)
Tom $1 + 2 + \dots + 99$ toplamını çiftlerle bulmaya çalışır: “Her çiftin toplamı 100 ve 99 sayı 50 çift oluşturur, bu yüzden toplam 5000.” Ama 99 sayı 49 çift oluşturur ve ortada bir sayı kalır: 50. Toplam $49 \cdot 100 + 50 = 4950$ olur. Formül, çift saymaya gerek kalmadan $\frac{99 \cdot 100}{2} = 4950$ verir.
:::

::: check chk:gau-story
1. Hikâyenin en eski anlatımı, sınıfın toplaması gereken sayılar hakkında ne söylüyor?
2. $1 + 2 + \dots + 60$ toplamını bulun.
3. $101 + 102 + \dots + 200$ toplamını iki yolla bulun.
4. @prop:gau-first-n ispatında $n = 20$ iken 7. sütunda hangi iki sayı durur?
:::
