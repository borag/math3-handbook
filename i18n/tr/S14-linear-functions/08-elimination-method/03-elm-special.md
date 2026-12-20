---
title: Bir formül ve özel durumlar
source: content/S14-linear-functions/08-elimination-method/03-elm-special.md
source_hash: "c9677f7e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'deki yerine koyma gibi, yok etme de $0 = 5$ ya da $0 = 0$ gibi bir denklemle bitebilir. Ayrıca $ax + by = c$, $dx + ey = f$ biçimindeki her sistemin çözümü için bir formüle de götürebilir. Bu kısımda formülü ve geçerli olduğu koşulu bulacak, sonra özel durumları okuyacağız.

## Formül

$ax + by = c$, $dx + ey = f$ sisteminden $y$'yi yok ederiz. Birinci denklemi $e$ ile, ikinci denklemi $b$ ile çarpın ve çıkarın: $y$'li terimler $bey$ ve $bey$'dir, bu yüzden birbirini götürür. Aynı biçimde $x$'i de yok edebiliriz. Bu bize şu teoremi verir.

::: theorem thm:elm-formula (Bir sistemin çözümü)
$a$, $b$, $c$, $d$, $e$ ve $f$ sayıları $ae - bd \neq 0$ koşulunu sağlasın. $ax + by = c$, $dx + ey = f$ sisteminin tam olarak bir çözümü vardır:
$$x = \frac{ce - bf}{ae - bd}, \qquad y = \frac{af - cd}{ae - bd}.$$
:::

::: proof
Önce $(x, y)$ bir çözüm olsun. Birinci denklemi $e$ ile, ikinci denklemi $b$ ile çarpın ve çıkarın:
$$(ae - bd)x = ce - bf.$$
Birinci denklemi $d$ ile, ikinci denklemi $a$ ile çarpın ve ikinci sonuçtan birinci sonucu çıkarın: $(ae - bd)y = af - cd$. $ae - bd \neq 0$ olduğu için bölebiliriz. Demek ki bir çözüm ancak teoremdeki ikili olabilir.

Şimdi bu ikilinin bir çözüm olduğunu kontrol edelim. $D = ae - bd$ yazalım. O zaman $a(ce - bf) + b(af - cd) = ace - abf + abf - bcd = c(ae - bd) = cD$ olur. $D$'ye bölün: $ax + by = c$. Aynı biçimde $d(ce - bf) + e(af - cd) = cde - bdf + aef - cde = fD$ olur, yani $dx + ey = f$. Demek ki bu ikili bir çözümdür ve tek çözümdür.
:::

Örneğin $x + 2y = 7$, $3x - y = 7$ sistemini alın. Burada $a = 1$, $b = 2$, $c = 7$, $d = 3$, $e = -1$ ve $f = 7$'dir. O zaman $ae - bd = -1 - 6 = -7$ olur ve
$$x = \frac{7 \times (-1) - 2 \times 7}{-7} = \frac{-21}{-7} = 3, \qquad y = \frac{1 \times 7 - 7 \times 3}{-7} = \frac{-14}{-7} = 2.$$
Bu, Kısım 2'deki $(3, 2)$ çözümüdür. Formül ispatlarda işe yarar. Tek bir sistem için yok etme adımları çoğu zaman daha kısa ve daha güvenlidir.

## Formül ne zaman işlemez

$ae - bd = 0$ ise teorem bir şey söylemez. Sıradaki önerme, sol tarafların birinin ötekinin katı olduğu olağan durumu ele alır.

::: proposition prop:elm-zero (Orantılı sol taraflar)
$k$ bir sayı olsun ve $ax + by = c$, $kax + kby = f$ sistemini ele alın.

1. $f \neq kc$ ise sistemin çözümü yoktur.
2. $f = kc$ ise sistemin çözümleri, $ax + by = c$ denkleminin çözümleriyle aynıdır.
:::

::: proof
@thm:elm-add teoremini $-k$ katıyla uygularsak sistemin çözümleri, $ax + by = c$, $0 = f - kc$ sisteminin çözümleriyle aynıdır. $f \neq kc$ ise ikinci denklem yanlıştır, bu yüzden hiçbir ikili çözüm değildir. $f = kc$ ise ikinci denklem $0 = 0$ olur ve her ikili bunu sağlar. O zaman çözümler, $ax + by = c$ denkleminin çözümleridir.
:::

Bu önermede $ae - bd = a \times kb - b \times ka = 0$ olur. $a$ ya da $b$ 0 değilse $ax + by = c$ denklemi bir doğrudur, bu yüzden 2. durum sonsuz çoklukta çözüm verir. @fig:elm-cases iki durumu gösteriyor.

::: figure fig:elm-cases {fig=s14-elm-cases width=0.85}
Solda: $x + 2y = 5$ ve $2x + 4y = 7$ paralel doğrulardır ve yok etme $0 = -3$ verir. Sağda: $3x - y = 2$ ve $6x - 2y = 4$ aynı doğrudur ve yok etme $0 = 0$ verir.
:::

::: example ex:elm-none (Çözüm yok)
$x + 2y = 5$, $2x + 4y = 7$ sistemini çözün.

Adım 1. Birinci denklemi 2 ile çarpın: $2x + 4y = 10$.

Adım 2. Bunu ikinci denklemden çıkarın: $0 = 7 - 10 = -3$.

Bu yanlıştır, bu yüzden sistemin çözümü yoktur. İkinci denklemin sol tarafı birincinin sol tarafının iki katıdır, ama $7 \neq 2 \times 5$. Bu, @prop:elm-zero önermesinin $k = 2$ için 1. durumudur.
:::

::: example ex:elm-many (Sonsuz çoklukta çözüm)
$3x - y = 2$, $6x - 2y = 4$ sistemini çözün.

Birinci denklemi 2 ile çarpın ve ikinci denklemden çıkarın: $0 = 0$. Demek ki çözümler $3x - y = 2$ denkleminin çözümleridir, yani $(x, 3x - 2)$ ikilileridir. Örneğin $(0, -2)$, $(1, 1)$ ve $(2, 4)$ birer çözümdür.
:::

::: example ex:elm-right-sides (Örnek olmayan bir durum: eşit sağ taraflar)
Tuan, $x + y = 2$, $3x + 4y = 6$ sistemine bakıyor. $6 = 3 \times 2$ olduğunu görüyor ve sistemin sonsuz çoklukta çözümü olduğunu söylüyor. Ama $3x + 4y$ sol tarafı, $x + y$ ifadesinin 3 katı değildir. Burada $ae - bd = 4 - 3 = 1 \neq 0$ olduğu için tam olarak bir çözüm vardır. İkinci denklemden birinci denklemin 3 katını çıkarın: $y = 0$, sonra $x = 2$. Çözüm $(2, 0)$'dır.
:::

::: pitfall pit:elm-all-pairs (Her ikili değil)
Bao, $3x - y = 2$, $6x - 2y = 4$ sistemini çözüyor ve $0 = 0$ buluyor. “Her $(x, y)$ ikilisi bir çözümdür” yazıyor. Ama $(0, 0)$ bir çözüm değildir: $3 \times 0 - 0 = 0$, 2 değil. $0 = 0$ denklemi, ikinci denklemin bir şey eklemediği anlamına gelir. İkililer yine de birinci denklemi sağlamalıdır, bu yüzden çözümler $(x, 3x - 2)$ ikilileridir.
:::

::: check chk:elm-special
1. $2x - 3y = 4$, $4x - 6y = 9$ sistemini çözün.
2. $x + 3y = 6$, $3x + 9y = 18$ sistemini çözün.
3. $2x + y = 7$, $3x - y = 8$ sistemini çözmek için @thm:elm-formula teoremini kullanın ve cevabınızı kontrol edin.
4. $2x + ky = 3$, $4x + 6y = 5$ sisteminin çözümü olmaması için $k$ hangi sayı olmalıdır?
:::
