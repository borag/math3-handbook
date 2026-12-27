---
title: Küçüktür içeren cümleler
source: content/S11-expressions-and-equations/10-inequalities/01-statements-with-less-than.md
source_hash: "9b6ca760"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir terazinin sol kefesine iki $x$ kutusu ve üç birim, sağ kefesine de on bir birim koyun. $2x + 3 = 11$ [[equation|denkleminde]] kefeler dengededir ve bu yalnızca $x = 4$ için olur. Başka sayılarda terazinin dengesi @fig:ine-balance içindeki gibi bozulur. $x = 3$ için sol tarafın ağırlığı $9$ olur. Bu değer $11$'den küçük olduğu için sol kefe yükselir. $x = 5$ için ağırlık $13$ olur. Bu değer $11$'den büyük olduğu için sol kefe alçalır.

::: figure fig:ine-balance {fig=s11-ine-balance width=0.85}
$2x + 3$ ile $11$'in karşılaştırıldığı terazi. (a)'da $x = 3$ ve sol kefe daha hafiftir. (b)'de $x = 5$ ve sol kefe daha ağırdır. Dengesi bozulan bir terazi bir eşitsizlik gösterir.
:::

## Dört işaret

Sayı doğrusunda küçük bir sayı, büyük bir sayının solunda yer alır. “$a$, $b$'den küçüktür” demek için $a < b$, “$a$, $b$'den büyüktür” demek için $a > b$ yazarız. İşaretin açık tarafı büyük sayıya bakar. Diğer iki işaret ise iki sayının eşit olabilmesine de izin verir.

| İşaret | Okunuşu | Doğru örnekler |
| --- | --- | --- |
| $a < b$ | $a$, $b$'den küçüktür | $3 < 7$, $-5 < -2$ |
| $a > b$ | $a$, $b$'den büyüktür | $7 > 3$, $0 > -1$ |
| $a \le b$ | $a$, $b$'den küçük ya da $b$'ye eşittir | $3 \le 7$, $4 \le 4$ |
| $a \ge b$ | $a$, $b$'den büyük ya da $b$'ye eşittir | $7 \ge 3$, $4 \ge 4$ |

$a < b$ cümlesi, $b > a$ ile aynı şeyi söyler. Bir eşitsizliği iki uçtan da okuyabilirsiniz.

::: definition def:ine-inequality (Eşitsizlik)
İki ifadenin $<$, $>$, $\le$ veya $\ge$ işaretlerinden biriyle bağlandığı cümleye **eşitsizlik** denir. Cümle bir sayı için doğru olduğunda o sayı, eşitsizliğin bir çözümüdür. Bir eşitsizliğin [[solution-set|çözüm kümesi]], onun bütün çözümlerinin kümesidir.
:::

::: lean def:ine-inequality
:::

Buna göre “$2x + 3 < 11$”, $x$ içeren bir eşitsizliktir. $x = 3$ için doğru, $x = 5$ için yanlıştır. @fig:ine-opening içindeki boy kuralı da $h \ge 120$ eşitsizliğidir.

## Çözüm kümeleri ışınlardır

$x = 2$ gibi bir denklemin tek çözümü vardır. $x < 2$ eşitsizliğinin ise pek çok çözümü vardır: $1$, $0$, $-7$, $1.9$ ve $1.999$ sayılarının hepsi çözümdür. Hiçbir liste bunların hepsini içeremez, bu yüzden onları çizeriz. @fig:ine-four-signs, $2$ sayısıyla kurulan dört eşitsizliği gösterir.

::: figure fig:ine-four-signs {fig=s11-ine-four-signs width=0.6}
$x < 2$, $x > 2$, $x \le 2$ ve $x \ge 2$ eşitsizliklerinin çözüm kümeleri. Her küme, $2$'den başlayan bir ışındır. İçi boş nokta, $2$'nin çözüm olmadığını gösterir. İçi dolu nokta, $2$'nin çözüm olduğunu gösterir.
:::

::: example ex:ine-read-set (Bir çözüm kümesini okuyun)
$-3$, $0$, $2$, $2.5$ ve $10$ sayılarından hangileri $x \ge 2$ eşitsizliğinin çözümüdür?

Adım 1. Her sayıyı deneyin: $-3 \ge 2$ yanlıştır, $0 \ge 2$ yanlıştır, $2 \ge 2$ doğrudur, $2.5 \ge 2$ doğrudur, $10 \ge 2$ doğrudur.

Adım 2. Çözümler $2$, $2.5$ ve $10$'dur. Bunlar @fig:ine-four-signs içindeki $x \ge 2$ ışını üzerinde yer alır ve $2$, içi dolu noktanın altında bulunur.
:::

## Sayıları bir tabloda deneyin

Bir değer tablosu, bir eşitsizliğin hangi sayılar için doğru olduğunu gösterir. @fig:ine-test-numbers, $2x + 1 < 9$ eşitsizliğinde $0$'dan $6$'ya kadar olan doğal sayıları dener.

::: figure fig:ine-test-numbers {fig=s11-ine-test-numbers width=0.75}
$2x + 1 < 9$ eşitsizliği $0, 1, 2, 3$ için doğru, $4, 5, 6$ için yanlıştır. Değişim, $2x + 1 = 9$ eşitliğinin sağlandığı $4$'te olur.
:::

Tablo yalnızca yedi sayıyı dener. Aralarında $3.5$ gibi başka çözümler de vardır: $2 \cdot 3.5 + 1 = 8 < 9$. $0$'ın altında da $-10$ gibi daha birçok çözüm vardır. @sec:solving-inequalities içinde bütün çözümleri aynı anda bulacaksınız: bunlar $x < 4$ olan sayılardır.

Şunlar eşitsizlik değildir. $2x + 1 = 9$ cümlesi bir denklemdir. $2x + 1$ dizisi bir [[expression|ifadedir]]: karşılaştırma işareti yoktur, bu yüzden doğru ya da yanlış olmaz. $5 < 3$ cümlesi ise bir eşitsizliktir, ama harf içermez ve yanlıştır.

::: pitfall pit:ine-open-closed (İçi boş mu, içi dolu mu)
$x < 2$ eşitsizliğinin çözüm kümesi $2$'yi içermez, çünkü $2 < 2$ yanlıştır. $2$'de içi boş bir nokta çizin. $x \le 2$ eşitsizliğinin çözüm kümesi $2$'yi içerir, çünkü $2 \le 2$ doğrudur. İçi dolu bir nokta çizin. Karar vermek için uçtaki sayıyı eşitsizlikte yerine koyun ve kontrol edin.
:::

::: pitfall pit:ine-read-backward (Harften başlayarak okuyun)
$5 > x$ cümlesi, $x$'in $5$'ten küçük olduğunu söyler. $>$ işareti sağı gösteriyor gibi görünse de bu eşitsizliğin ışını $5$'in soluna gider. Harf sağdaysa önce cümleyi ters çevirin: $5 > x$, $x < 5$ ile aynıdır.
:::

::: check chk:ine-statements
1. Şu cümlelerden her biri doğru mu, yanlış mı: $-4 < -6$, $3 \ge 3$, $0 > -0.1$?
2. $x > -1$ ve $x \le 4$ eşitsizliklerinin çözüm kümelerini çizin.
3. $7 \le y$ eşitsizliğini harf solda olacak şekilde yazın.
4. $x = 4$, $3x - 2 \ge 10$ eşitsizliğinin bir çözümü müdür?
:::
