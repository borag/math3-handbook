---
title: "Yaklaşık kaç? Yuvarlama"
source: content/S4-big-numbers/03-rounding-big-numbers/index.md
source_hash: "dc95b1b2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan, Eren ve Kim kasabalarındaki bir futbol maçına gidiyor. Maçın sonunda stadyumun büyük panosu kaç kişinin geldiğini gösteriyor. @fig:s4-rnd4-opening içindeki resme bakın.

::: figure fig:s4-rnd4-opening {fig=s4-rnd4-opening width=1}
Stadyumun panosu kesin kişi sayısını gösteriyor: $24\,873$. Ertesi gün kasaba gazetesi “Maçta yaklaşık $25\,000$ kişi vardı” diye yazıyor.
:::

Ertesi gün Eren kasaba gazetesini okuyor. “Yaklaşık $25\,000$ kişi geldiğini yazıyor,” diyor. “Ama pano $24\,873$ gösteriyordu. Gazete yanlış mı yazmış?”

“Yanlış yazmamış,” diyor Kim. “Yaklaşık diyor. $25\,000$'i akılda tutmak kolay ve $24\,873$'e yakın.”

“Ne kadar yakın?” diye soruyor Canan. $24\,873$'ten ileriye doğru sayıyor: 127 daha ekleyince $25\,000$ ediyor. “Bu kadar çok kişi için yakın bir sayı,” diyor.

Gazete sayıyı yuvarladı. S2'de sayıları en yakın onluğa ve en yakın yüzlüğe yuvarladınız. Bu bölümde büyük sayıları en yakın binliğe, on binliğe, yüz binliğe ve milyona yuvarlayacaksınız.

## Hedefler

Bu bölümde şunları öğreneceksiniz:

- bir sayıyı sayı doğrusuyla ve rakamlarla en yakın onluğa, yüzlüğe ya da binliğe yuvarlamak;
- büyük sayıları en yakın on binliğe, yüz binliğe ya da milyona yuvarlamak;
- yalnızca bir rakama, yuvarlanan basamaktan sonraki rakama bakmak ve yalnızca bir kez yuvarlamak;
- 9'ların 0'a dönüştüğü 9960 gibi bir sayıyı yuvarlamak;
- verilen bir sayıya yuvarlanan bütün sayıları bulmak;
- haberlerdeki yuvarlanmış sayıları okumak.

## Başlamadan önce

1000'e kadar bir sayıyı en yakın onluğa ve en yakın yüzlüğe yuvarlayabiliyorsunuz. Ortadaki bir sayının yukarı yuvarlandığını biliyorsunuz (S2, Bölüm 7). Büyük sayıları üçer rakamlı gruplar hâlinde okuyabiliyorsunuz ve her rakamın değerini söyleyebiliyorsunuz (Bölüm 2).

::: note {for=parents}
Yuvarlamak, kesin bir sayının yerine basit bir sayı koymaktır: 10'un, 100'ün, 1000'in ve benzerlerinin en yakın katı. Sayı doğrusu kuralın neden işe yaradığını gösterir, rakamlar ise hızlı bir yol verir. Üç hata sık görülür. Birincisi, yuvarlamak yerine rakamları kesip atmaktır. Böylece 4372, 4300 olur. İkincisi, sağdan başlayarak adım adım yuvarlamaktır. Böylece 4349 önce 4350, sonra 4400 olur. Üçüncüsü, sıfırları unutmaktır. Böylece $24\,873$ en yakın binliğe yuvarlanınca 25 olur. Çocuktan, seçim yapmadan önce sayının hangi iki sayı arasında olduğunu söylemesini isteyin.
:::
