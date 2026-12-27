---
title: Birkaç eşitsizlik bir arada
source: content/S14-linear-functions/11-half-planes/03-hpl-systems.md
source_hash: "ee9999cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hangi noktalar $y \geq 1$, $y \leq x + 1$ ve $x + y \leq 7$ eşitsizliklerinin üçünü birden sağlar? Her eşitsizlik kapalı bir yarı düzlem verir. Bir nokta, üç yarı düzlemin üçünde de bulunuyorsa üçünü birden sağlar. Bu yüzden çözümler, yarı düzlemlerin ortak kısmıdır ve düzlemin bir bölgesidir.

## Bölge ve köşeleri

Birlikte sağlanması gereken birkaç eşitsizlik, Bölüm 6'da birkaç denklemin yaptığı gibi bir eşitsizlik sistemi oluşturur. Yarı düzlemlerin ortak kısmına sistemin bölgesi denir. İki sınır doğrusunun kesiştiği yerde bölgenin bir köşesi olabilir. Bir köşe iki sınır doğrusunun üzerinde bulunur, bu yüzden iki denklemli bir [[system-of-equations|denklem sistemini]] sağlar. Onu Bölüm 6, 7 ve 8'deki yöntemlerle buluruz.

::: example ex:hpl-triangle (Bir üçgen)
$y \geq 1$, $y \leq x + 1$ ve $x + y \leq 7$ eşitsizliklerinin bölgesini ve köşelerini bulun.

Adım 1. Üç sınır doğrusunu çizin. Üç eşitsizlikte de $\leq$ ya da $\geq$ olduğu için doğrular kesiksizdir. Bölge $y = 1$ doğrusunun yukarısında, $y = x + 1$ doğrusunun altında ve $x + y = 7$ doğrusunun altındadır.

Adım 2. Köşeleri bulun. $y = 1$ ve $y = x + 1$ doğruları $1 = x + 1$ olduğu yerde, yani $(0, 1)$ noktasında kesişir. $y = 1$ ve $x + y = 7$ doğruları $(6, 1)$ noktasında kesişir. $y = x + 1$ ve $x + y = 7$ için yerine koyma yöntemi $x + (x + 1) = 7$ verir. Buradan $x = 3$ olur ve köşe $(3, 4)$ noktasıdır.

Adım 3. Her köşeyi üçüncü eşitsizlikle kontrol edin. $(0, 1)$: $0 + 1 \leq 7$. $(6, 1)$: $1 \leq 6 + 1$. $(3, 4)$: $4 \geq 1$. Hepsi doğrudur, bu yüzden üç nokta da bölgenin köşesidir.

Adım 4. İçeriden bir noktayı, örneğin $(3, 2)$ noktasını kontrol edin: $2 \geq 1$, $2 \leq 4$ ve $5 \leq 7$. Bölge, köşeleri $(0, 1)$, $(6, 1)$ ve $(3, 4)$ olan üçgendir.
:::

@fig:hpl-triangle üç yarı düzlemi ve ortak kısmını gösteriyor.

::: figure fig:hpl-triangle {fig=s14-hpl-triangle width=0.6}
$y \geq 1$, $y \leq x + 1$ ve $x + y \leq 7$ eşitsizliklerinin bölgesi: köşeleri $(0, 1)$, $(6, 1)$ ve $(3, 4)$ olan boyalı üçgen. Üçgenin her kenarı bir sınır doğrusu üzerindedir.
:::

## Girinti yok

Üçgenin hiç girintisi yoktur: herhangi iki noktasını alırsanız, bu iki noktanın tam ortasındaki nokta da üçgenin içindedir. Bu, her yarı düzlem için geçerlidir ve bu yüzden birinci dereceden eşitsizlik sistemlerinin her bölgesi için de geçerlidir.

::: proposition prop:hpl-midpoint (Orta nokta bölgede kalır)
$(x_1, y_1)$ ve $(x_2, y_2)$ noktaları $px + qy \leq r$ eşitsizliğinin çözümleriyse, bunların orta noktası $\left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right)$ de bir çözümdür. Aynısı $<$, $\geq$ ve $>$ için de geçerlidir. Yani iki nokta birinci dereceden eşitsizlik sisteminin bölgesindeyse, orta noktaları da bölgededir.
:::

::: proof
Orta noktada sol taraf şudur:
$$p \times \frac{x_1 + x_2}{2} + q \times \frac{y_1 + y_2}{2} = \frac{(px_1 + qy_1) + (px_2 + qy_2)}{2}.$$
$px_1 + qy_1$ ve $px_2 + qy_2$ en çok $r$ olduğu için toplamları en çok $2r$ olur ve yarısı en çok $r$ olur. $<$, $\geq$ ve $>$ için ispatlar aynıdır. İki nokta bir sistemin her eşitsizliğini sağlıyorsa, bu akıl yürütmeyle orta nokta da her eşitsizliği sağlar.
:::

@sec:hpl-above içindeki örnek olmayan durumdaki I. ve III. bölgeler $(1, 1)$ ve $(-1, -1)$ noktalarını içerir ama bunların orta noktasını içermez. Bu yüzden @prop:hpl-midpoint gereğince bu iki bölge birlikte, hiçbir birinci dereceden eşitsizlik sisteminin bölgesi değildir.

::: example ex:hpl-empty (Örnek olmayan bir durum: hiç bölge yok)
$y > x + 2$ ve $y < x - 1$ sisteminin çözümü yoktur. Sınır doğruları paraleldir. Birinci yarı düzlem üstteki doğrunun yukarısındadır, ikincisi alttaki doğrunun altındadır. Bir çözüm için $x + 2 < y < x - 1$ gerekir. Buradan $x + 2 < x - 1$, yani $2 < -1$ olur ve bu yanlıştır. Bir eşitsizlik sisteminin de, tıpkı bir denklem sistemi gibi, çözümü olmayabilir.
:::

::: pitfall pit:hpl-corner (Kesikli doğru üzerindeki köşe)
$x \geq 0$, $y \geq 0$ ve $x + y < 4$ sistemi için Mai, $(4, 0)$ köşesini bir çözüm olarak yazıyor. Ama $4 + 0 < 4$ yanlıştır. Köşe, kesikli $x + y = 4$ doğrusunun üzerindedir, bu yüzden bölgeye ait değildir. Bir köşe ancak kesiksiz doğruların üzerindeyse çözümdür.
:::

::: check chk:hpl-systems
1. $(2, 2)$ noktası $y \geq 1$, $y \leq x + 1$, $x + y \leq 7$ sisteminin bir çözümü müdür? $(5, 3)$ noktası?
2. $x \geq 0$, $y \geq 0$ ve $x + 2y \leq 8$ eşitsizliklerinin bölgesinin köşelerini bulun.
3. $y \geq 2x + 1$, $y \leq 2x - 3$ sisteminin çözümü var mıdır? Açıklayın.
4. $(1, 4)$ ve $(5, 0)$ noktaları $x + y \leq 5$ eşitsizliğinin çözümleridir. Hesap yapmadan söyleyin: orta noktaları bir çözüm müdür? Kontrol edin.
:::
