---
title: Rasyonel eşitsizlikler
source: content/S17-functions-and-graphs/12-sign-charts/03-sgn-rational.md
source_hash: "bb4dfc61"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\frac{6}{x} > x - 1$ eşitsizliği hangi $x$ değerleri için doğrudur? Kısım 2'de, işaretini bilmediğimiz $x$ ile çarpamayacağımızı gördük. Bu kısımda işareti bilinmeyen bir ifadeyle hiç çarpmayacağız. Bunun yerine bütün terimleri bir tarafa taşıyıp tek bir kesir olarak yazacağız. Bir kesrin işareti, @prop:sgn-quotient gereği, bir çarpımın işaretidir. Gerisini Kısım 1'deki işaret tablosu yapar.

## Rasyonel eşitsizlikler

::: definition def:sgn-rat-ineq (Rasyonel eşitsizlik)
Polinomların iki bölümü arasında $<$, $>$, $\le$ ya da $\ge$ ile kurulan ve paydalardan en az biri sabit olmayan bir eşitsizliğe **rasyonel eşitsizlik** denir. Bir polinom, paydası 1 olan bir bölüm sayılır. Eşitsizliğin tanım kümesi, hiçbir paydanın 0 olmadığı bütün $x$ değerlerinin kümesidir.
:::

Örneğin $\frac{6}{x} > x - 1$ ve $\frac{2}{x - 1} \ge \frac{1}{x + 1}$ birer rasyonel eşitsizliktir. Birincinin tanım kümesi $x \ne 0$ olan bütün $x$ değerleridir. İkincinin tanım kümesi $1$ ve $-1$ dışındaki bütün $x$ değerleridir. Tanım kümesinin dışındaki bir sayı hiçbir zaman çözüm olmaz, çünkü orada bir tarafın değeri yoktur.

::: proposition prop:sgn-rational (Bir bölüm ve bir çarpım)
$p$ ve $q$ birer polinom olsun ve $x$, $q(x) \ne 0$ olan bir sayı olsun. O zaman $\frac{p(x)}{q(x)}$ ile $p(x)q(x)$ aynı işarete sahiptir. Bu yüzden $\frac{p(x)}{q(x)} > 0$ eşitsizliğinin çözümleri $p(x)q(x) > 0$ eşitsizliğinin çözümleridir. $\frac{p(x)}{q(x)} \ge 0$ eşitsizliğinin çözümleri, $p(x)q(x) \ge 0$ eşitsizliğinin çözümlerinden $q(x) \ne 0$ olanlardır. Aynısı $<$ ve $\le$ için de geçerlidir.
:::

::: proof
İlk cümle, $a = p(x)$ ve $b = q(x)$ alınarak @prop:sgn-quotient ile elde edilir. $q(x) = 0$ ise $p(x)q(x) = 0$ olur. Bu yüzden $x$, $p(x)q(x) > 0$ eşitsizliğinin çözümü değildir ve $\frac{p(x)}{q(x)} > 0$ eşitsizliğinin tanım kümesinde de yer almaz. $\ge$ için bu sayıları elle çıkarmamız gerekir, çünkü bu sayılarda $p(x)q(x) = 0 \ge 0$ doğrudur.
:::

Yani $\frac{p(x)}{q(x)}$ için hazırlanan bir işaret tablosunda $p$ ve $q$'nun çarpanları aynı biçimde birer satır alır. $p$'nin sıfırları son satırda 0 verir, $q$'nun sıfırları ise “tanımsız” verir.

Bir rasyonel eşitsizliği çözmek için şu adımları izleriz.

1. Tanım kümesini bulun: hiçbir paydanın 0 olmadığı sayılar.
2. Bütün terimleri sol tarafa taşıyın, böylece sağ taraf 0 olsun.
3. Ortak payda kullanarak sol tarafı tek bir $\frac{p(x)}{q(x)}$ kesri olarak yazın.
4. $p$ ve $q$'yu tamamen çarpanlarına ayırın.
5. $p$ ve $q$'nun sıfırlarıyla bir işaret tablosu yapın.
6. Çözüm kümesini okuyun. $p$'nin sıfırlarını yalnızca $\ge$ ve $\le$ için ekleyin. $q$'nun hiçbir sıfırını eklemeyin.

::: example ex:sgn-rat-first (Açılıştaki eşitsizlik)
$\frac{6}{x} > x - 1$ eşitsizliğini çözün.

Tanım kümesi $x \ne 0$'dır. Terimleri taşıyıp ortak payda olarak $x$'i kullanırız:
$$ \frac{6}{x} - (x - 1) = \frac{6 - x^2 + x}{x} = \frac{-(x^2 - x - 6)}{x} = \frac{-(x - 3)(x + 2)}{x}. $$
Böylece eşitsizlik $\frac{-(x - 3)(x + 2)}{x} > 0$ olur. Sıfırlar $-2$, 0 ve 3'tür, hepsi farklıdır ve sabit $-1$'dir.

| | $(-\infty, -2)$ | $-2$ | $(-2, 0)$ | $0$ | $(0, 3)$ | $3$ | $(3, \infty)$ |
|---|---|---|---|---|---|---|---|
| $-(x - 3)$ | $+$ | $+$ | $+$ | $+$ | $+$ | $0$ | $-$ |
| $x + 2$ | $-$ | $0$ | $+$ | $+$ | $+$ | $+$ | $+$ |
| $x$ | $-$ | $-$ | $-$ | $0$ | $+$ | $+$ | $+$ |
| bölüm | $+$ | $0$ | $-$ | tanımsız | $+$ | $0$ | $-$ |

Çözüm kümesi $(-\infty, -2) \cup (0, 3)$'tür. Deneme olarak $x = -3$ için sol taraf $-2$, sağ taraf $-4$'tür ve $-2 > -4$ doğrudur. @fig:sgn-compare iki grafiği gösteriyor.
:::

::: figure fig:sgn-compare {fig=s17-sgn-compare width=0.8}
$y = \frac{6}{x}$ ve $y = x - 1$ grafikleri. $x = -2$ ve $x = 3$ noktalarında kesişirler. $\frac{6}{x}$ grafiği, $x$ ekseninde işaretlenen $(-\infty, -2)$ ve $(0, 3)$ aralıklarında doğrunun yukarısındadır.
:::

::: example ex:sgn-rat-two (İki kesir)
$\frac{2}{x - 1} \ge \frac{1}{x + 1}$ eşitsizliğini çözün.

Tanım kümesi $x \ne 1$ ve $x \ne -1$'dir. Ortak payda $(x - 1)(x + 1)$ ile,
$$ \frac{2}{x - 1} - \frac{1}{x + 1} = \frac{2(x + 1) - (x - 1)}{(x - 1)(x + 1)} = \frac{x + 3}{(x - 1)(x + 1)}. $$
Sıfırlar $-3$, $-1$ ve 1'dir, hepsi farklıdır ve sabit 1'dir. @prop:sgn-rational ve @cor:sgn-alternate gereği sağdan sola işaretler $+$, $-$, $+$, $-$ olur. Yani bölüm $(-3, -1)$ ve $(1, \infty)$ aralıklarında pozitiftir, $-3$'te 0'dır. $-1$ ve 1 sayıları tanım kümesinde değildir. Çözüm kümesi şudur:
$$ [-3, -1) \cup (1, \infty). $$
@fig:sgn-rational bölümün grafiğini gösteriyor.
:::

::: figure fig:sgn-rational {fig=s17-sgn-rational width=0.8}
$y = \frac{x + 3}{(x - 1)(x + 1)}$ grafiği. $-3$'te 0'dır; kesikli düşey doğruların bulunduğu $-1$ ve 1'de değeri yoktur. $(-3, -1)$ ve $(1, \infty)$ aralıklarında $x$ ekseninin yukarısındadır.
:::

Bir çarpan aynı anda hem payın hem de paydanın içinde bulunabilir. Onu sadeleştirebiliriz ama sıfırı tanım kümesinin dışında kalır.

::: example ex:sgn-rat-cancel (Sadeleştirilen bir çarpan)
$\frac{x^2 - 1}{x - 1} > 0$ eşitsizliğini çözün.

Tanım kümesi $x \ne 1$'dir. $x \ne 1$ için $\frac{x^2 - 1}{x - 1} = \frac{(x - 1)(x + 1)}{x - 1} = x + 1$ olur. Bu yüzden eşitsizlik $x + 1 > 0$ ve $x \ne 1$ demektir. Çözüm kümesi $(-1, 1) \cup (1, \infty)$'dur. Bölüm 11, $\frac{x^2 - 1}{x - 1}$ grafiğinin $(1, 2)$ noktasında bir boşluğu olan $y = x + 1$ doğrusu olduğunu gösterir.
:::

Bir paydanın hiç sıfırı yoksa işareti sabittir ve iki tarafı onunla çarpabiliriz. Payda her yerde pozitifse eşitsizliğin yönü değişmez, her yerde negatifse değişir. Örneğin her $x$ için $x^2 + 1 > 0$ olur. Bu yüzden $\frac{x}{x^2 + 1} \le \frac{1}{2}$ eşitsizliği ile $2x \le x^2 + 1$ eşitsizliğinin, yani $(x - 1)^2 \ge 0$ eşitsizliğinin çözümleri aynıdır. Her gerçek sayı bir çözümdür.

::: example ex:sgn-rat-non (Rasyonel olmayan bir örnek: bir karekök)
$\frac{\sqrt{x}}{x - 4} > 0$ eşitsizliği rasyonel eşitsizlik değildir, çünkü $\sqrt{x}$ bir polinom değildir. Bu kısmın yöntemini doğrudan kullanamayız. Ama işaret kuralları yine de işe yarar. $x > 0$ için $\sqrt{x}$ pozitiftir, bu yüzden bölüm $x - 4$'ün işaretini taşır. $x = 0$'da bölüm 0'dır, $x < 0$ için ise değeri yoktur. Böylece çözüm kümesi $(4, \infty)$'dur. Kısım 4 karekökleri ele alır.
:::

::: pitfall pit:sgn-multiply (İşareti bilinmeyen bir ifadeyle hiç çarpmayın)
$\frac{6}{x} > x - 1$ eşitsizliğine sık görülen bir başlangıç, iki tarafı $x$ ile çarpmaktır. Bu, $6 > x^2 - x$ yani $(x - 3)(x + 2) < 0$ verir ve çözüm kümesi $(-2, 3)$ olur. Bu cevap üç yönden yanlıştır. $-6 > -2$ yanlış olduğu hâlde $x = -1$'i içerir. Tanım kümesinde olmayan $x = 0$'ı içerir. Ve çözüm olan $x = -3$'ü kaçırır. $x$ ile çarpmak yalnızca $x > 0$ için doğrudur. $x < 0$ için eşitsizlik yön değiştirir (@prop:ine-moves). Bunu @ex:sgn-rat-first ve @fig:sgn-compare ile karşılaştırın.
:::

::: check chk:sgn-rational
1. $\frac{x - 4}{x + 2} \le 0$ eşitsizliğini çözün.
2. $\frac{1}{x} < 1$ eşitsizliğini çözün.
3. $\frac{x + 1}{x - 3} \ge 2$ eşitsizliğini çözün.
:::
