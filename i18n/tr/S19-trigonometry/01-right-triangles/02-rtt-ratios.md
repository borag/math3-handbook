---
title: "Sinüs, kosinüs ve tanjant"
source: content/S19-trigonometry/01-right-triangles/02-rtt-ratios.md
source_hash: "1d44876c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Dik kenarları 3 ve 4 olan dik üçgenin hipotenüsü 5'tir. Karşısındaki dik kenar 3 olan küçük dar açısına, yani $A$ açısına bakın. @thm:rtt-ratios içindeki üç oran $\frac{3}{5}$, $\frac{4}{5}$ ve $\frac{3}{4}$'tür. $A$ açısına sahip her dik üçgenin bu üç oranı aynıdır. Oranlar açıya ait sayılardır, bu yüzden adları olmayı hak ederler.

## Üç oran

::: definition def:rtt-trig (Bir dar açının sinüsü, kosinüsü ve tanjantı)
$A$, bir dik üçgenin dar açısı olsun. O zaman şu oranlar tanımlanır:
$$ \sin A = \frac{\text{karşı kenar}}{\text{hipotenüs}}, \qquad \cos A = \frac{\text{komşu kenar}}{\text{hipotenüs}}, \qquad \tan A = \frac{\text{karşı kenar}}{\text{komşu kenar}} . $$
$\sin A$ ifadesini “$A$'nın sinüsü”, $\cos A$ ifadesini “$A$'nın kosinüsü”, $\tan A$ ifadesini “$A$'nın tanjantı” diye okuruz.
:::

$A$ açısının **sinüs**ü, **kosinüs**ü ve **tanjant**ı, @thm:rtt-ratios gereği seçtiğimiz üçgene bağlı değildir. $A$ açısına sahip her dik üçgen aynı üç sayıyı verir. Tanımın geçerli olmasının nedeni budur: her dar açı için tek bir değer verir. Bazı kitaplarda komşu kenarın karşı kenara oranı da kullanılır. Buna $A$'nın kotanjantı denir ve $\cot A$ diye yazılır: $\cot A = \frac{1}{\tan A}$.

$C$ köşesinde dik açı bulunan bir $ABC$ üçgeninde, alışılmış $a$, $b$ ve $c$ harfleriyle şu eşitlikler geçerlidir:
$$ \sin A = \frac{a}{c}, \quad \cos A = \frac{b}{c}, \quad \tan A = \frac{a}{b}, \qquad \sin B = \frac{b}{c}, \quad \cos B = \frac{a}{c}, \quad \tan B = \frac{b}{a} . $$ {#eq:rtt-abc}

::: example ex:rtt-345 (3, 4, 5 üçgeni)
Dik kenarları $a = 3$ ve $b = 4$ olan dik üçgenin hipotenüsü $c = 5$'tir. @eq:rtt-abc gereği $\sin A = \frac35$, $\cos A = \frac45$ ve $\tan A = \frac34$. Öbür dar açı için $\sin B = \frac45$, $\cos B = \frac35$ ve $\tan B = \frac43$. Bir açının sinüsü, öbür açının kosinüsüdür. Kısım 3 bunun nedenini açıklar.
:::

## Hesap makinesinden değerler

Bir hesap makinesi her açı için üç oranı verir. Önce makineyi derece kipine ayarlayın. Çoğu hesap makinesi derece kipinde ekranda DEG gösterir. Tablo, bazı açıların değerlerini dört ondalık basamağa yuvarlanmış olarak verir.

| $A$ | $10^\circ$ | $20^\circ$ | $30^\circ$ | $40^\circ$ | $50^\circ$ | $60^\circ$ | $70^\circ$ | $80^\circ$ |
|---|---|---|---|---|---|---|---|---|
| $\sin A$ | 0.1736 | 0.3420 | 0.5000 | 0.6428 | 0.7660 | 0.8660 | 0.9397 | 0.9848 |
| $\cos A$ | 0.9848 | 0.9397 | 0.8660 | 0.7660 | 0.6428 | 0.5000 | 0.3420 | 0.1736 |
| $\tan A$ | 0.1763 | 0.3640 | 0.5774 | 0.8391 | 1.1918 | 1.7321 | 2.7475 | 5.6713 |

Hesap makinesi çizimleri ölçmez. Değerleri, sonraki kitaplarda karşılaşacağınız formüllerle hesaplar. Şimdilik hesap makinesinin verdiği değeri, @ex:rtt-measure içindeki gibi özenli bir çizimle kontrol edebilirsiniz: hesap makinesi $\tan 35^\circ \approx 0.7002$ verir, çizim de 0.70 vermişti.

::: pitfall pit:rtt-sin-times (Sinüs bir çarpım değildir)
$\sin A$ tek bir sayıdır, yani $A$ açısının sinüsüdür. “sin” ile $A$'nın çarpımı değildir ve açısız “sin” hiçbir şey ifade etmez. Bu yüzden sadeleştirme yapamazsınız: $\frac{\sin A}{A}$ ifadesi “sin” değildir ve $\sin 2A$, $2 \sin A$ değildir. Örneğin $\sin 60^\circ \approx 0.866$, ama $2 \sin 30^\circ = 1$.
:::

## Hipotenüsü 1 olan üçgen

Hipotenüs 1 olduğunda tanım kısalır: karşı kenar $\sin A$, komşu kenar $\cos A$ olur. Hipotenüsü $c$ olan benzer üçgenin kenarları bunların $c$ katıdır, bu yüzden dik kenarlar $c \sin A$ ve $c \cos A$'dır. @fig:rtt-unit her iki üçgeni gösteriyor. Bu uzunlukları kitap boyunca kullanırız.

::: figure fig:rtt-unit {fig=s19-rtt-unit width=1}
(a) Hipotenüsü 1 ve dar açısı $A$ olan bir dik üçgenin dik kenarları $\sin A$ ve $\cos A$'dır. (b) Hipotenüsü $c$ ve açısı $A$ olan bir dik üçgenin dik kenarları $c \sin A$ ve $c \cos A$'dır.
:::

$\text{karşı kenar} = c \sin A$, $\text{komşu kenar} = c \cos A$ ve $\text{karşı kenar} = \text{komşu kenar} \cdot \tan A$ kuralları, üç tanımın çarpılarak yazılmış hâlidir.

## Oranların üç özelliği

$(\sin A)^2$ yerine $\sin^2 A$, $(\cos A)^2$ yerine $\cos^2 A$ yazarız. Bu, trigonometri kitaplarının hepsinde kullanılan bir yazım kuralıdır.

::: proposition prop:rtt-basic (Üç özellik)
Her $A$ dar açısı için:

(a) $0 < \sin A < 1$ ve $0 < \cos A < 1$, ayrıca $\tan A > 0$;

(b) $\tan A = \dfrac{\sin A}{\cos A}$;

(c) $\sin^2 A + \cos^2 A = 1$.
:::

::: proof
$A$ açısına sahip, dik kenarları $a$ ve $b$, hipotenüsü $c$ olan bir dik üçgen alın. Üç uzunluk da pozitiftir, bu yüzden üç oran da pozitiftir. Pisagor bağıntısı (@thm:pyt-similar) gereği $c^2 = a^2 + b^2 > a^2$, dolayısıyla $c > a$ ve $\sin A = \frac{a}{c} < 1$. Aynı biçimde $c > b$ ve $\cos A < 1$. Bu, (a) maddesini ispatlar.

\(b) için $\dfrac{\sin A}{\cos A} = \dfrac{a/c}{b/c} = \dfrac{a}{b} = \tan A$.

\(c) için yine Pisagor bağıntısı gereği $\sin^2 A + \cos^2 A = \dfrac{a^2}{c^2} + \dfrac{b^2}{c^2} = \dfrac{a^2 + b^2}{c^2} = 1$.
:::

Tanjantın bir üst sınırı yoktur: $\tan 80^\circ \approx 5.67$ ve $90^\circ$'ye yakın bir açının tanjantı daha da büyüktür. (c) eşitliği, @fig:rtt-unit içindeki hipotenüsü 1 olan üçgen için Pisagor bağıntısıdır. Bölüm 8 bunu bütün açılar için ispatlar.

## Bir oran, öbür ikisini verir

@prop:rtt-basic gereği üç orandan biri, öbür ikisini belirler.

::: example ex:rtt-from-sine (Sinüsten kosinüse ve tanjanta)
Bir $A$ dar açısı için $\sin A = \frac{5}{13}$. $\cos A$ ve $\tan A$ değerlerini bulun.

\(c) gereği $\cos^2 A = 1 - \frac{25}{169} = \frac{144}{169}$. Kosinüs pozitiftir, bu yüzden $\cos A = \frac{12}{13}$. (b) gereği $\tan A = \frac{5/13}{12/13} = \frac{5}{12}$.

İkinci bir yol: karşı kenarı 5, hipotenüsü 13 olan bir dik üçgen çizin. Pisagor bağıntısı komşu kenarı $\sqrt{169 - 25} = 12$ olarak verir ve tanımlar aynı cevapları verir.
:::

::: check chk:rtt-ratios
1. Dik kenarları 8 ve 15 olan bir dik üçgen var. 8 uzunluğundaki dik kenarın karşısındaki açının sinüsünü, kosinüsünü ve tanjantını bulun.
2. Bir dar açı için $\cos A = 0.6$. $\sin A$ ve $\tan A$ değerlerini bulun.
3. Bir dar açı için $\tan A = 3$ olabilir mi? $\sin A = 1.2$ olabilir mi? Nedenlerini yazın.
:::
