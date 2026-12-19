---
title: Sözcüklerden sembollere
source: content/S11-expressions-and-equations/02-writing-expressions/01-from-words-to-symbols.md
source_hash: "154ac05d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Lena'nın ağabeyi $n$ yaşında, Lena ise ondan 5 yaş küçük. Yani Lena'nın yaşı “$n$'den 5 eksik”tir. Sözlerde 5 önce gelir ama ifadede ikinci gelir: Lena $n - 5$ yaşındadır. Ağabeyinin yaşından başlar ve 5 çıkarırsınız. @fig:wri-less-than, $n = 8$ için iki sırayı da bir sayı doğrusunda gösterir.

::: figure fig:wri-less-than {fig=s11-wri-less-than width=0.75}
(a) “$n$'den 5 eksik” ifadesi $n$'den başlar ve 5 adım sola gider. $n = 8$ için $3$'te biter. (b) $5 - n$ ifadesi 5'ten başlar ve $n$ adım sola gider. $n = 8$ için $-3$'te biter.
:::

Ağabey 8 yaşındaysa Lena 3 yaşındadır. $5 - n$ ifadesi $-3$ verir ve bu bir yaş olamaz. Tek bir sayıyla yapılan deneme, $5 - n$ ifadesinin burada yanlış olduğunu gösterir.

## Dört işlem için kullanılan sözler

Birçok söz öbeği aynı işlemi anlatır. Tabloda yaygın olanlar verilmiştir. Her satırda $a$ ve $b$ sayıların yerine geçer.

| Sözler | İfade |
| --- | --- |
| $a$ ile $b$'nin toplamı; $a$ artı $b$; $a$'dan $b$ fazla; $a$'ya $b$ eklenmesi | $a + b$ |
| $a$ ile $b$'nin farkı; $a$ eksi $b$; $a$'dan $b$ eksik; $a$'nın $b$ kadar azaltılması; $a$'dan $b$'yi çıkarmak | $a - b$ |
| $a$ ile $b$'nin çarpımı; $a$ çarpı $b$ | $ab$ |
| $a$'nın iki katı; $a$'nın üç katı | $2a$; $3a$ |
| $a$'nın $b$'ye bölümü; $a$'nın $b$'ye bölünmesi; $a$'nın $b$ parçaya paylaştırılması | $\frac{a}{b}$ |
| $a$'nın yarısı; $a$'nın üçte biri; $a$'nın $\frac{3}{4}$'ü | $\frac{a}{2}$; $\frac{a}{3}$; $\frac{3}{4}a$ |

Bir toplamda ve bir çarpımda sıra değeri değiştirmez: $a + b$ ve $b + a$ eşittir. Bir farkta ve bir bölümde ise sıra değeri değiştirir. Bu iki işlemde başlangıçta hangi sayının olduğunu bulun ve onu önce yazın. Kesirli ifadelerdeki “...'in ...'i” yapısı “çarpı” anlamına gelir: 20'nin $\frac{3}{4}$'ü, $\frac{3}{4} \cdot 20 = 15$'tir.

Bir değer tablosu, $n - 5$ ile $5 - n$ arasındaki farkı görmeyi kolaylaştırır. @fig:wri-less-table, $n = 0$ ile $8$ arasında ikisinin de değerlerini verir.

::: figure fig:wri-less-table {fig=s11-wri-less-table width=0.8}
$n = 0$ ile $8$ arasında $n - 5$ ve $5 - n$ ifadelerinin değerleri. İki satır yalnızca $n = 5$'te aynıdır; burada iki değer de $0$'dır. Diğer her sütunda bir değer, öbürünün ters işaretlisidir.
:::

## Çözümlü örnekler

::: example ex:wri-less-than-triple (Bir sayının üç katından eksik)
“$n$'nin üç katından 7 eksik” sözünü bir ifade olarak yazın.

Adım 1. Başlangıç sayısını bulun. “7 eksik” sözü, bir şeyden 7 çıkarılacağını söyler. O şey “$n$'nin üç katı”dır, yani $3n$'dir.

Adım 2. İşlemi başlangıç sayısından sonra yazın: $3n - 7$.

Adım 3. Bir sayıyla deneyin. $n = 4$ için 4'ün üç katı 12'dir ve 12'den 7 eksik 5'tir. İfade $3 \cdot 4 - 7 = 12 - 7 = 5$ verir. İki cevap da aynıdır.
:::

::: example ex:wri-doubled-sum (Toplamın iki katı)
“$a$ ile $b$'nin toplamının iki katı” sözünü bir ifade olarak yazın.

Adım 1. İlk adımı bulun. Sözler önce $a + b$ toplamını oluşturur.

Adım 2. Sonraki adımı toplamın tamamına uygulayın. $a + b$'nin tamamını iki katına çıkarırsınız, bu yüzden $2(a + b)$ yazarsınız. Parantezler önce toplamın yapıldığını söyler.

Adım 3. Sayılarla deneyin. $a = 3$ ve $b = 4$ için toplam 7'dir ve 7'nin iki katı 14'tür. İfade $2(3 + 4) = 2 \cdot 7 = 14$ verir. $2a + b$ dizisi $6 + 4 = 10$ verir, demek ki $2a + b$ farklı bir ifadedir: yalnızca $a$'yı iki katına çıkarır.
:::

Bu bölümün 3. kısmı, @sec:brackets-and-order, parantez gerektiren daha başka söz öbekleri gösterir.

## İfade olmayan bir söz öbeği

“$n$'den 5 eksik” söz öbeği bir sayıya ad verir. “5, $n$'den küçüktür” söz öbeği ise farklıdır: iki sayıyı karşılaştıran bir cümledir. Bunu $5 < n$ diye yazarız. $n = 8$ için doğru, $n = 2$ için yanlıştır. Bir cümle doğru ya da yanlış olur, bir ifadenin ise değeri vardır. Bu yüzden “5, $n$'den küçüktür” bir ifade değildir. Sondaki “-tür” ekine dikkat edin.

::: pitfall pit:wri-less-than (“...den eksik” sözündeki sıra)
Öğrenciler “$n$'den 5 eksik” sözünü sık sık $5 - n$ diye yazar, çünkü sözlerde 5 önce gelir. Bu yanlıştır: doğru ifade $n - 5$'tir. Aynı tuzak, $x - 4$ olan “$x$'ten 4 çıkarmak” sözünde ve $\frac{12}{n}$ olan “12'yi $n$'ye bölmek” sözünde de vardır. İfadenizi 8 ya da 10 gibi bir sayıyla deneyin. Sözler ve ifade farklı değerler veriyorsa sırayı değiştirin.
:::

::: check chk:wri-words
1. İfade olarak yazın: $x$'ten 9 fazla; $x$'ten 9 eksik; 9'dan $x$ eksik; $x$'in yarısını alın, sonra 1 ekleyin.
2. “$n$'nin iki katından 4 eksik” sözünü ifade olarak yazın ve $n = 10$ için değerini bulun.
3. “6, $y$'den küçüktür” bir ifade midir? Nedenini söyleyin.
4. “$a$ ile $b$'nin toplamının üç katı” sözünü ifade olarak yazın.
:::
