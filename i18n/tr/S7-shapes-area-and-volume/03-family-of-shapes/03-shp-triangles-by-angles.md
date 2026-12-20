---
title: Açılarına göre üçgenler
source: content/S7-shapes-area-and-volume/03-family-of-shapes/03-shp-triangles-by-angles.md
source_hash: "b168afaa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısım 2'de üçgenleri kenarlarına göre ayırdınız. Şimdi onları açılarına göre ayıracaksınız. Bölüm 1'deki dik açı denetleyicinizi ya da bir açıölçer kullanın.

## Üç çeşit üçgen

Bir üçgenin en büyük açısına bakın. Üçgenin çeşidini o belirler.

- **Dik üçgen**in bir [[right-angle|dik açısı]] vardır.
- **Dar açılı üçgen**in üç [[acute-angle|dar açısı]] vardır.
- **Geniş açılı üçgen**in bir [[obtuse-angle|geniş açısı]] vardır.

@fig:shp-by-angles her çeşitten bir üçgen gösteriyor. Küçük kare dik açıyı işaretler. Yaylar, (b) içindeki dar açıları ve (c) içindeki geniş açıyı işaretler.

::: figure fig:shp-by-angles {fig=s7-shp-by-angles width=0.75}
Açılarına göre ayrılmış üçgenler: bir dik üçgen, bir dar açılı üçgen ve bir geniş açılı üçgen.
:::

Bir dik üçgende dik açıyı oluşturan iki kenar [[perpendicular|dik]] kenarlardır. Bir sayfanın köşesini bir kenardan öbürüne düz bir çizgi boyunca keserseniz bir dik üçgen elde edersiniz. Gönye de bir dik üçgendir.

## Yalnızca bir büyük açı

Yukarıdaki tanımlar “bir dik açı” ve “bir geniş açı” diyor. Bir üçgenin iki dik açısı olabilir mi? Ya da bir dik açısı ve bir geniş açısı? Deneyin. AB kenarını çizin. A'da ve B'de, öbür iki kenarı AB ile dik açı yapacak şekilde çizin. @fig:shp-two-right içindeki (a) resmi ne olduğunu gösteriyor.

::: figure fig:shp-two-right {fig=s7-shp-two-right width=0.65}
(a) A'da ve B'de dik açılar varsa iki kenar yan yana yukarı çıkar ve hiç kesişmez. (b) A'da ve B'de geniş açılar varsa kenarlar birbirinden uzaklaşır.
:::

İki kenar da AB'ye diktir, bu yüzden [[parallel|paralel]]dir ve hiç kesişmez. Üçüncü köşe yoktur, dolayısıyla üçgen de yoktur. (b) resminde kenarlar birbirinden uzaklaşır ve daha da az kesişir.

::: proposition prop:shp-one-large (En çok bir büyük açı)
Bir üçgenin dik ya da geniş olan en çok bir açısı vardır. Öbür iki açısı dardır.
:::

::: proof (Neden işe yarar)
Dik açı $90^\circ$'dir, geniş açı ise $90^\circ$'den büyüktür. Bir üçgenin $90^\circ$ ya da daha büyük iki açısı olsun. Bu iki açı birlikte $90 + 90 = 180$ derece ya da daha fazla eder. Oysa bir üçgenin üç açısının toplamı tam olarak $180^\circ$'dir (@prop:prot-triangle-sum). O zaman üçüncü açıya hiçbir şey kalmaz, oysa üçgenin üç açısı vardır. Demek ki en çok bir açı $90^\circ$ ya da daha büyüktür, öbür ikisi $90^\circ$'den küçüktür: dardır.
:::

Yani her üçgenin en az iki dar açısı vardır. Bir üçgeni açılarına göre ayırmak için yalnızca en büyük açısına bakmanız yeter. En büyük açı dar ise üç açı da dardır.

::: example ex:shp-third-angle (İki açıdan çeşidi bulun)
Bir üçgenin açıları $50^\circ$ ve $60^\circ$'dir. Üçüncü açı $180 - 50 - 60 = 70$ derecedir. En büyük açı $70^\circ$'dir, bu yüzden üçgen dar açılıdır. Açıları $35^\circ$ ve $55^\circ$ olan bir üçgenin üçüncü açısı $180 - 35 - 55 = 90$ derecedir, yani dik üçgendir. Açıları $20^\circ$ ve $40^\circ$ olan bir üçgenin üçüncü açısı $120^\circ$'dir, yani geniş açılıdır.
:::

## Aynı anda iki yolla ayırın

Her üçgenin kenarlarına göre bir çeşidi ve açılarına göre bir çeşidi vardır. İkisini @fig:shp-sort-table içindeki gibi üç satırlı ve üç sütunlu bir tabloda birleştirebiliriz.

::: figure fig:shp-sort-table {fig=s7-shp-sort-table width=0.7}
Kenarlara (satırlar) ve açılara (sütunlar) göre ayrılmış üçgenler. İki kutu boş kalır.
:::

Dokuz kutunun yedisinde bir üçgen vardır. Çarpı olan iki kutu boş kalır. Bir eşkenar üçgenin her açısı $60^\circ$'dir (@prop:shp-equi-angles), bu yüzden eşkenar üçgen her zaman dar açılıdır. Hiçbir zaman dik üçgen ya da geniş açılı üçgen olmaz.

::: example ex:shp-set-squares (İki gönye)
Bir okul araç kutusunda çoğu zaman iki gönye bulunur. İkisi de dik üçgendir. Birincisinde dik açıdaki iki kenar eşittir. Yani ikizkenar bir dik üçgendir. Taban açıları @prop:shp-iso-base gereği eşittir ve toplamları $90^\circ$ eder, bu yüzden her biri $45^\circ$'dir. İkinci gönyenin açıları $30^\circ$, $60^\circ$ ve $90^\circ$'dir. Üç açısı da farklıdır. İki kenarı eşit olsaydı, @prop:shp-iso-base gereği iki açısı eşit olurdu. Demek ki hiçbir iki kenarı eşit değildir ve çeşitkenar bir dik üçgendir.
:::

::: check chk:shp-angles
1. Bir üçgenin açıları $45^\circ$ ve $45^\circ$'dir. Üçüncü açıyı bulun. Üçgeni açılarına ve kenarlarına göre ayırın.
2. Açıları $100^\circ$ ve $85^\circ$ olan bir üçgen olabilir mi? Nedenini söyleyin.
3. İkizkenar bir üçgen geniş açılı olabilir mi? Bir tane çizin ya da neden olamayacağını söyleyin.
:::
