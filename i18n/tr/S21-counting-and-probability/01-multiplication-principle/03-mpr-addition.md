---
title: "Toplama yoluyla sayma ilkesi"
source: content/S21-counting-and-probability/01-multiplication-principle/03-mpr-addition.md
source_hash: "c5d45b0c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çarpma yoluyla sayma ilkesi art arda yapılan seçimleri sayar: önce bu, sonra şu. Birçok sayımda ise bu ya da şu istenir. O zaman nesneleri gruplara ayırırız, her grubu sayarız ve toplarız.

## Çakışmayan durumlar

::: theorem thm:mpr-addition (Toplama yoluyla sayma ilkesi)
Bir nesne kümesi, her nesne tek bir grupta olacak biçimde gruplara ayrılmıştır. Grupların $a_1, a_2, \dots, a_k$ nesnesi varsa kümenin $a_1 + a_2 + \dots + a_k$ nesnesi vardır.
:::

::: proof
Nesneleri grup grup sayın. Her nesne kendi grubunda sayılır ve başka hiçbir grupta sayılmaz, bu yüzden her nesne yalnızca bir kez sayılmış olur.
:::

Bu kurala **toplama yoluyla sayma ilkesi** denir. Koşulu, her nesnenin tek bir grupta olmasıdır. Gruplar çakışmamalıdır ve birlikte bütün nesneleri içermelidir. Böyle gruplara sayımın durumları diyoruz.

::: example ex:mpr-even (Üç farklı rakamlı çift sayılar)
@pit:mpr-depends kutusunda başladığımız sayımı bitiriyoruz. 100'den 999'a kadar olan, üç farklı rakamlı çift sayıları son rakama göre iki duruma ayırın.

- Son rakam 0'dır. Birinci rakamın 1'den 9'a kadar 9 seçeneği vardır, ortadaki rakamın 8 seçeneği vardır. Bu durumda $9 \cdot 8 = 72$ sayı vardır.
- Son rakam 2, 4, 6 ya da 8'dir. Bu adımın 4 seçeneği vardır. Birinci rakam 0 değildir ve son rakam da değildir, bu yüzden 8 seçeneği vardır. Ortadaki rakam ikisinden de farklıdır, bu yüzden 8 seçeneği vardır. Bu durumda $4 \cdot 8 \cdot 8 = 256$ sayı vardır.

Her çift sayı tek bir durumdadır, bu yüzden toplama yoluyla sayma ilkesine göre $72 + 256 = 328$ sayı vardır.
:::

@ex:mpr-even örneğindeki her durumda çarpma yoluyla sayma ilkesi işe yarar, çünkü bir durumun içinde seçenek sayısı önceki adımlara bağlı değildir. Yaygın yol şudur: durumlara ayırın, her durumun içinde çarpın, sonra durumları toplayın.

## Haritadaki yollar

@fig:mpr-roads gibi bir yol haritası çoğu zaman iki ilkeyi birden ister.

::: figure fig:mpr-roads {fig=s21-mpr-roads width=0.8}
$A$ kentinden $B$ kentine üç yol, $B$'den $C$'ye iki yol gider. $A$'dan $C$'ye doğrudan giden iki yol daha vardır.
:::

::: example ex:mpr-roads (A'dan C'ye güzergâhlar)
@fig:mpr-roads içindeki haritada, bir kente geri dönmeden $A$'dan $C$'ye kaç güzergâh gider?

Bir güzergâh ya $B$'den geçer ya da doğrudan gider. $B$ üzerinden çarpma yoluyla sayma ilkesi $3 \cdot 2 = 6$ güzergâh verir. Doğrudan 2 güzergâh vardır. Hiçbir güzergâh iki türden birden değildir, bu yüzden $6 + 2 = 8$ güzergâh vardır.
:::

::: example ex:mpr-plates (Araç plakaları)
Bir ülkede araç plakası, AB 123 gibi 2 harf ve ardından 3 rakamdan ya da ABC 12 gibi 3 harf ve ardından 2 rakamdan oluşur. Plakalarda Ç, Ğ, İ, Ö, Ş ve Ü kullanılmaz, geriye alfabemizin 23 harfi kalır. Kaç plaka vardır?

Birinci türde $23^2 \cdot 10^3 = 529\,000$ plaka vardır. İkinci türde $23^3 \cdot 10^2 = 1\,216\,700$ plaka vardır. Birinci türdeki bir plakanın üçüncü yerinde rakam, ikinci türdeki bir plakanın orada harf vardır, bu yüzden hiçbir plaka iki türden birden değildir. Toplam $529\,000 + 1\,216\,700 = 1\,745\,700$ eder.
:::

::: pitfall pit:mpr-overlap (Çakışan gruplar)
“1'den 20'ye kadar kaç sayı çifttir ya da 3'e bölünebilir? 10 çift sayı ve 3'ün 6 tane katı var, yani 16 sayı.” Ama 6, 12 ve 18 iki grupta da vardır ve iki kez sayılır. Doğru sayı $16 - 3 = 13$'tür. Toplama yoluyla sayma ilkesi çakışmayan gruplar ister. Bölüm 6 çakışan grupları sayar.
:::

::: check chk:mpr-addition
1. Bir öğrenci 6 romandan, 4 şiir kitabından ve 5 tarih kitabından birini seçiyor. Kaç farklı biçimde seçebilir?
2. @fig:mpr-roads içindeki haritada $B$'den $C$'ye yeni bir yol yapılıyor. Şimdi $A$'dan $C$'ye kaç güzergâh gider?
3. 10'dan 99'a kadar olan kaç sayının iki rakamı birbirinden farklıdır? Çarpma yoluyla sayma ilkesiyle sayın, sonra bir de iki basamaklı tüm sayılardan iki rakamı eşit olanları çıkararak sayın.
4. 100'den 999'a kadar olan kaç tek sayının üç rakamı birbirinden farklıdır?
:::
