---
title: Toplamın tanjantı ve iki doğru arasındaki açı
source: content/S19-trigonometry/09-addition-formulas/03-afm-tangent.md
source_hash: "388df3a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 2'de bir çizim $\tan 15^\circ = 2 - \sqrt3$ sonucunu verdi. Bu sayıyı bir hesapla bulabilir miyiz? Farkın tanjantı için bir kurala ihtiyacımız var. Bu kural sinüs ve kosinüs formüllerinden gelir, çünkü $\tan x = \frac{\sin x}{\cos x}$ olur.

## Formül

::: theorem thm:afm-tangent (Toplamın ve farkın tanjantı)
$a$ ve $b$, $\tan a$, $\tan b$ ve $\tan(a + b)$ değerlerinin tanımlı olduğu açılar olsun. O zaman $1 - \tan a \tan b \ne 0$ olur ve şu eşitlik geçerlidir:
$$ \tan(a + b) = \frac{\tan a + \tan b}{1 - \tan a \tan b} . $$ {#eq:afm-tan-sum}
$\tan a$, $\tan b$ ve $\tan(a - b)$ tanımlı ise $1 + \tan a \tan b \ne 0$ olur ve şu eşitlik geçerlidir:
$$ \tan(a - b) = \frac{\tan a - \tan b}{1 + \tan a \tan b} . $$ {#eq:afm-tan-difference}
:::

::: proof
Tanjantlar tanımlı olduğu için $\cos a \ne 0$, $\cos b \ne 0$ ve $\cos(a + b) \ne 0$ olur. @thm:afm-addition gereğince şunu yazabiliriz:
$$ \tan(a + b) = \frac{\sin a \cos b + \cos a \sin b}{\cos a \cos b - \sin a \sin b} . $$
Pay ve paydayı 0 olmayan $\cos a \cos b$ ile bölün:
$$ \tan(a + b) = \frac{\frac{\sin a}{\cos a} + \frac{\sin b}{\cos b}}{1 - \frac{\sin a}{\cos a} \cdot \frac{\sin b}{\cos b}} = \frac{\tan a + \tan b}{1 - \tan a \tan b} . $$
Yeni payda $\frac{\cos(a + b)}{\cos a \cos b}$ olur ve bu 0 değildir. İkinci formül, birincide $b$ yerine $-b$ yazınca çıkar, çünkü $\tan(-b) = \frac{\sin(-b)}{\cos(-b)} = -\tan b$.
:::

::: example ex:afm-tan-15 (Yeniden $15^\circ$'nin tanjantı)
$\tan 45^\circ = 1$ ve $\tan 30^\circ = \frac{1}{\sqrt3}$ ile @eq:afm-tan-difference şunu verir:
$$ \tan 15^\circ = \frac{1 - \frac{1}{\sqrt3}}{1 + \frac{1}{\sqrt3}} = \frac{\sqrt3 - 1}{\sqrt3 + 1} = \frac{(\sqrt3 - 1)^2}{3 - 1} = \frac{4 - 2\sqrt3}{2} = 2 - \sqrt3 . $$
Bu, Bölüm 2'deki değerdir.
:::

$\tan a \tan b = 1$ olduğunda formülün paydası 0 olur. O zaman $\cos(a + b) = 0$ olur, yani $\tan(a + b)$ tanımsızdır. Örneğin $\tan 30^\circ \tan 60^\circ = \frac{1}{\sqrt3} \cdot \sqrt3 = 1$ ve $30^\circ + 60^\circ = 90^\circ$.

## İki doğru arasındaki açı

Bölüm 5'e göre, pozitif $x$ ekseniyle $\theta$ açısı yapan bir doğrunun eğimi $m = \tan\theta$ olur. $\theta$ açısını, Bölüm 5'teki eğim açısı gibi, $0^\circ \le \theta < 180^\circ$ olacak biçimde alırız. Düşey bir doğrunun eğimi tanımsızdır. Paralel olmayan iki doğru kesişir ve iki çift açı oluşturur. İki açının toplamı $180^\circ$ olduğu için biri en çok $90^\circ$ olur. Bu açıya **iki doğru arasındaki açı** deriz. @fig:afm-lines içindeki resim bir örnek gösterir.

::: figure fig:afm-lines {fig=s19-afm-lines width=0.75}
$y = 3x$ doğrusu $x$ ekseniyle $\theta_1$ açısı, $y = \frac12 x$ doğrusu ise $\theta_2$ açısı yapar. Doğrular arasındaki açı $\theta_1 - \theta_2 = 45^\circ$ olur.
:::

::: proposition prop:afm-angle-lines (İki doğru arasındaki açı)
İki doğrunun eğimleri $m_1$ ve $m_2$ olsun ve $m_1 m_2 \ne -1$, $m_1 \ne m_2$ olsun. O zaman aralarındaki $\varphi$ açısı şu eşitliği sağlar:
$$ \tan\varphi = \left| \frac{m_1 - m_2}{1 + m_1 m_2} \right| . $$ {#eq:afm-angle-lines}
:::

::: proof
Doğruların $x$ ekseniyle yaptığı açılar $\theta_1$ ve $\theta_2$ olsun, yani $m_1 = \tan\theta_1$ ve $m_2 = \tan\theta_2$. Öteleme açıları değiştirmez, bu yüzden @fig:afm-lines içindeki gibi iki doğruyu da orijinden geçecek biçimde öteleyebiliriz. İkinci doğrudan birinciye olan açı $\theta_1 - \theta_2$ olur ve @eq:afm-tan-difference gereğince şu eşitlik geçerlidir:
$$ \tan(\theta_1 - \theta_2) = \frac{m_1 - m_2}{1 + m_1 m_2} . $$
$\theta_1 - \theta_2$ açısı $-180^\circ$ ile $180^\circ$ arasındadır. Doğrular arasındaki açılar $|\theta_1 - \theta_2|$ ve $180^\circ - |\theta_1 - \theta_2|$ olur. Tanjantları $\pm\tan(\theta_1 - \theta_2)$ olur, çünkü $\tan(-x) = -\tan x$ ve $\tan(180^\circ - x) = -\tan x$. En çok $90^\circ$ olan $\varphi$ açısının tanjantı en az 0'dır. Bu yüzden $\tan\varphi$ bu kesrin mutlak değeridir.
:::

::: example ex:afm-two-lines ($45^\circ$ yapan iki doğru)
@fig:afm-lines içindeki $y = 3x$ ve $y = \frac12 x$ doğruları için $\tan\varphi = \left| \frac{3 - \frac12}{1 + \frac32} \right| = 1$ olur. Yani aralarındaki açı $45^\circ$'dir.
:::

$m_1 m_2 = -1$ olursa ne olur? O zaman formülün paydası 0 olur ve $\tan\varphi$ tanımsızdır. Demek ki $\varphi = 90^\circ$ olur: doğrular diktir. Bu, S14'teki kuraldır (@thm:ppl-perp); şimdi yeni bir ispatı vardır.

::: pitfall pit:afm-tan-sum (Toplamın tanjantı)
$\tan(a + b) = \tan a + \tan b$ kuralı yanlıştır. $a = b = 30^\circ$ için sol taraf $\tan 60^\circ = \sqrt3 \approx 1.73$, sağ taraf $\frac{2}{\sqrt3} \approx 1.15$ olur. Sık unutulan kısım $1 - \tan a \tan b$ paydasıdır.
:::

::: check chk:afm-tangent
1. $75^\circ = 45^\circ + 30^\circ$ yazarak $\tan 75^\circ$ değerini tam olarak bulun.
2. $\tan a = 2$ ve $\tan b = 3$ olsun. $\tan(a + b)$ değerini bulun. $a$ ve $b$ dar açı ise $a + b$ kaçtır?
3. $y = 2x + 1$ ve $y = -3x + 4$ doğruları arasındaki açıyı bulun.
:::
