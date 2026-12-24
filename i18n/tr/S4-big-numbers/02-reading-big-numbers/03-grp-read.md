---
title: Büyük sayıları okumak ve yazmak
source: content/S4-big-numbers/02-reading-big-numbers/03-grp-read.md
source_hash: "7ea33fa5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1'den 999'a kadar her sayıyı zaten okuyabilirsiniz. Bölükler sayesinde çok daha büyük sayıları okumak için başka bir şeye gerek yoktur.

## Her bölüğü okuyun, sonra adını söyleyin

Büyük bir sayıyı okumak için soldan başlayın. İlk bölükteki sayıyı okuyun ve bölüğün adını söyleyin. Sonra aynısını sonraki bölükle yapın. Birler bölüğünün adını söylemeyin. @fig:s4-grp-read, $245\,368\,107$'nin nasıl okunduğunu gösteriyor.

::: figure fig:s4-grp-read {fig=s4-grp-read width=0.9}
$245\,368\,107$'yi bölük bölük okuma: 245 milyon, 368 bin, 107.
:::

Yani $245\,368\,107$, “iki yüz kırk beş milyon üç yüz altmış sekiz bin yüz yedi” diye okunur.

::: example ex:grp-read-aloud (Sesli okuyun)
$56\,020$'yi ve $8\,400\,316$'yı sesli okuyun.

*Cevap.* $56\,020$'nin iki bölüğü var: 56 ve 020. “Elli altı bin yirmi” diye okuyun. $8\,400\,316$'nın üç bölüğü var: 8, 400 ve 316. “Sekiz milyon dört yüz bin üç yüz on altı” diye okuyun.
:::

## Sayının içindeki sıfırlar

Şimdi Kim'in tabelasındaki sayıyı, $3\,040\,500$'ü okuyun. Bölükler 3, 040 ve 500'dür. İlk bölüğü okuyun: “üç milyon”. Sonraki bölük 040, yani kırk. Bu yüzden “kırk bin” diye okuyun. Son bölük 500: “beş yüz”. Yani sayı “üç milyon kırk bin beş yüz” diye okunur.

Sıfırlar sesli okunmaz ama basamakların yerini tutar. @fig:s4-grp-zeros içindeki (a) resminde tabloya bakın. Sıfırlar hiç yüz binlik, hiç binlik, hiç onluk ve hiç birlik olmadığını söyler.

::: figure fig:s4-grp-zeros {fig=s4-grp-zeros width=1}
(a) Tabloda $3\,040\,500$. (b) Tabloda $5\,000\,207$. Boyalı kutularda sıfırlar var. Üç sıfırdan oluşan bir bölük sesli okunmaz, ama üç sıfırı da yazılmalıdır.
:::

@fig:s4-grp-zeros içindeki (b) resminde binler bölüğü 000'dır. Hiç binlik yoktur, bu yüzden “bin” demeyiz. $5\,000\,207$'yi “beş milyon iki yüz yedi” diye okuruz.

## Sözcüklerden rakamlara

Sözcüklerle verilen bir sayıyı rakamlarla yazmak için her seferinde bir bölük yazın. İlk bölükten sonraki her bölüğe üç rakam yazılır. Boş kalan basamakları sıfırlarla doldurun.

::: example ex:grp-words-to-digits (Rakamlarla yazın)
Rakamlarla yazın: “altı milyon yetmiş bin dokuz”.

*Cevap.* Milyonlar bölüğü 6'dır. Binler bölüğü yetmiş, yani 70'tir, ama üç rakam gerekir: 070. Birler bölüğü dokuz, yani 9'dur, bu yüzden 009 olur. Sayı $6\,070\,009$'dur. Milyonları olduğu için yedi rakamı vardır.
:::

::: pitfall pit:grp-lost-zeros (Sıfırları kaybetmeyin)
Canan “beş milyon iki yüz yedi” sözünü duyuyor ve 5207 yazıyor. Ama 5207 on binden küçüktür, yani hiç milyonu yoktur. Bir milyonun yedi rakamı vardır, bu yüzden sayının da yedi rakamı olmalıdır. Binler bölüğü boştur ve 000 diye yazılmalıdır: $5\,000\,207$.
:::

## Çözümlenmiş hâl

S2, Bölüm 1'de bir sayıyı [[expanded-form|çözümlenmiş hâlde]] yazdınız: rakamlarının değerlerinin toplamı olarak. Bu, büyük sayılar için de işe yarar. Sıfır olan rakamları yazmayın, çünkü değerleri yoktur.

$$3\,040\,500 = 3\,000\,000 + 40\,000 + 500$$

@fig:s4-grp-expanded bunu ok kartlarıyla gösteriyor. Her kart bir rakamın değerini gösterir. Kartları sağ uçları hizalı olarak üst üste koyduğunuzda büyük kartın sıfırlarını küçük kartlar örter ve sayıyı görürsünüz.

::: figure fig:s4-grp-expanded {fig=s4-grp-expanded width=1}
(a) Üç ok kartı: $3\,000\,000$, $40\,000$ ve 500. (b) Sağ uçları hizalı olarak üst üste konan kartlar $3\,040\,500$'ü gösterir.
:::

::: example ex:grp-from-expanded (Çözümlenmiş hâlden geri dönüş)
$2\,000\,000 + 600\,000 + 8000 + 30$ hangi sayıdır?

*Cevap.* 2 milyonlar basamağında, 6 yüz binler basamağında, 8 binler basamağında ve 3 onlar basamağındadır. Diğer bütün basamaklara 0 yazılır. Sayı $2\,608\,030$'dur.
:::

::: check chk:grp-read
1. $407\,060$'ı sesli okuyun.
2. Rakamlarla yazın: “bir milyon üç bin yirmi”.
3. $9\,050\,400$'ü çözümlenmiş hâlde yazın.
:::
