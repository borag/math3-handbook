---
title: "Yerine koyma"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/01-sys-substitution.md
source_hash: "0d8a9ead"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S14'te $y = 2x + 1$ ve $x + y = 7$ gibi sistemleri çözdünüz. Her denklem birinci derecedendi ve grafiği bir doğruydu. Şimdi bir birinci dereceden denklemi tutuyoruz ve diğer denklemin ikinci dereceden olmasına izin veriyoruz.

## Bir tanesi ikinci dereceden olan sistemler

::: definition def:sys-linear-quadratic (Biri birinci, öteki ikinci dereceden iki denklem)
Bu bölümde, bilinmeyenleri $x$ ve $y$ olan, **biri birinci, öteki ikinci dereceden iki denklemden oluşan sistem**leri inceliyoruz. Böyle bir sistemin çözümü, her iki denklemi de sağlayan bir $(x, y)$ ikilisidir.
:::

Burada birinci dereceden bir denklem $px + qy = r$ biçimindedir ve $p$ ile $q$ aynı anda 0 değildir. $x$ ve $y$ cinsinden ikinci dereceden bir denklem $x^2$, $xy$ ya da $y^2$ gibi terimler içerir ve daha yüksek dereceden terim içermez. $y = x^2 - 3$, $xy = 8$ ve $x^2 + y^2 = 13$ örnektir.

Her $(x, y)$ çözümü düzlemin bir noktasıdır. Bir nokta, ancak ve ancak iki grafiğin de üzerindeyse çözümdür. Yani $y = mx + n$, $y = ax^2 + bx + c$ sistemi, bir doğru ile bir parabolün ortak noktalarını sorar.

## Yöntem

Yöntem, S14 Bölüm 7'deki yerine koyma yöntemidir.

1. Birinci dereceden denklemden bir bilinmeyeni ötekiyle yazın, örneğin $y = mx + n$.
2. Bu ifadeyi ikinci dereceden denklemde yerine yazın. Sonuç, tek bilinmeyenli ve derecesi en çok 2 olan bir denklemdir.
3. Bu denklemi çözün.
4. Her kök için diğer bilinmeyeni, 1. adımdaki birinci dereceden denklemden hesaplayın.
5. Her ikiliyi sistemin iki denkleminde de kontrol edin.

2\. adım iki yönde de doğrudur. $(x, y)$ ikilisinin sistemi sağladığını varsayın. O zaman $y = mx + n$ olur, dolayısıyla 2. adımdaki denklem $x$ için sağlanır. Tersine, $x$ sayısının 2. adımdaki denklemi sağladığını varsayın ve $y = mx + n$ alın. O zaman $(x, y)$ ikilisi birinci dereceden denklemi sağlar. İkinci dereceden denklem de sağlanır, çünkü o, 2. adımdaki denklemdir. Demek ki sistemin çözümleri tam olarak 4. adımdaki ikililerdir. 5. adımdaki kontrol hesap hatalarını bulur, çözüm elemez.

::: example ex:sys-first
$y = x^2$, $y = x + 2$ sistemini çözün.

$y = x + 2$ ifadesini birinci denklemde yerine yazın: $x + 2 = x^2$, yani $x^2 - x - 2 = 0$. Bu, $(x - 2)(x + 1) = 0$ biçiminde çarpanlarına ayrılır, dolayısıyla $x = 2$ ya da $x = -1$ olur. $y = x + 2$ denkleminden $y = 4$ ve $y = 1$ buluruz. Çözümler $(2, 4)$ ve $(-1, 1)$'dir.

Kontrol: $4 = 2^2$ ve $4 = 2 + 2$; $1 = (-1)^2$ ve $1 = -1 + 2$. @fig:sys-substitution doğru ile parabolün iki ortak noktasını gösteriyor.
:::

::: figure fig:sys-substitution {fig=s15-sys-substitution width=0.8}
$y = x^2$ parabolü ile $y = x + 2$ doğrusu $(-1, 1)$ ve $(2, 4)$ noktalarında kesişir. $x^2 - x - 2 = 0$ denkleminin $-1$ ve $2$ kökleri, ortak noktaların $x$ koordinatlarıdır.
:::

3\. adımdaki denklemin kökleri, ortak noktaların $x$ koordinatlarıdır. $x^2 - x - 2$ ifadesi $x^2 - (x + 2)$ farkıdır, yani parabol ile doğru arasındaki yükseklik farkıdır. Bu fark, parabolün doğrunun yukarısında olduğu yerde pozitif, altında olduğu yerde negatif, ortak noktalarda ise 0'dır.

::: example ex:sys-circle
$x - y = 1$, $x^2 + y^2 = 13$ sistemini çözün.

Birinci denklemden $y = x - 1$ olur. O zaman
$$ x^2 + (x - 1)^2 = 13, \qquad 2x^2 - 2x + 1 = 13, \qquad x^2 - x - 6 = 0. $$
Dolayısıyla $(x - 3)(x + 2) = 0$ ve $x = 3$ ya da $x = -2$ olur. Sonra $y = x - 1$ denkleminden $y = 2$ ve $y = -3$ bulunur. Çözümler $(3, 2)$ ve $(-2, -3)$'tür. Kontrol: $9 + 4 = 13$ ve $4 + 9 = 13$.
:::

$x^2 + y^2 = 13$ denkleminin grafiği bir parabol değildir. Pisagor bağıntısına göre (S12, Bölüm 9), orijinden $(x, y)$ noktasına olan uzaklık $\sqrt{x^2 + y^2}$ olur. Yani denklem, bu uzaklığın $\sqrt{13}$ olduğunu söyler ve grafiği merkezi $(0, 0)$, yarıçapı $\sqrt{13}$ olan çemberdir. Kısım 4 bu tür çemberlerle yeniden karşılaşır.

::: example ex:sys-product
$x + 2y = 11$, $xy = 15$ sistemini çözün.

Burada $x$'i $y$ cinsinden yazmak daha kolaydır: $x = 11 - 2y$. O zaman $(11 - 2y)y = 15$, yani $2y^2 - 11y + 15 = 0$ olur. Diskriminant $121 - 120 = 1$ olduğundan $y = \frac{11 \pm 1}{4}$, yani $y = 3$ ya da $y = \frac52$ bulunur. Sonra $x = 11 - 2y$ denkleminden $x = 5$ ve $x = 6$ elde edilir. Çözümler $(5, 3)$ ve $\left(6, \frac52\right)$'dir. Kontrol: $5 \cdot 3 = 15$ ve $6 \cdot \frac52 = 15$.
:::

::: pitfall pit:sys-wrong-equation (Diğer bilinmeyeni yanlış denklemden bulmak)
@ex:sys-circle içinde bir öğrenci $x = 3$ buluyor ve sonra $y$'yi $x^2 + y^2 = 13$ denkleminden hesaplıyor. Bu, $y^2 = 4$ verir, yani $y = 2$ ya da $y = -2$ olur. Ama $(3, -2)$ bir çözüm değildir, çünkü $3 - (-2) = 5 \ne 1$. Diğer bilinmeyeni her zaman birinci dereceden denklemden hesaplayın. O zaman her kök tek bir ikili verir.
:::

## Koşullu bir problem

Hayattan bir problemde denklemler çoğu zaman $x \ge 0$ gibi koşullarla birlikte gelir. O zaman sistemin bir çözümü, problem için yanlış bir cevap olabilir.

::: example ex:sys-ball
Bölümün başındaki örnekte top $y = 2 + x - 0.1x^2$ eğrisi boyunca uçuyor ve rampa $x \ge 0$ olmak üzere $y = 0.4x + 0.4$ doğrusudur. Yerine koyma, kökleri $8$ ve $-2$ olan $x^2 - 6x - 16 = 0$ denklemini verir. Sistemin iki çözümü vardır: $(8, 3.6)$ ve $(-2, -0.4)$. Yalnızca birincisi $x \ge 0$ koşulunu sağlar. Demek ki top rampaya $(8, 3.6)$ noktasında çarpar.
:::

::: example ex:sys-two-unknowns
İki sayının toplamı 3, çarpımı $-10$'dur. Sayıları bulun.

Sayılara $x$ ve $y$ deyin. O zaman $x + y = 3$ ve $xy = -10$ olur. Birinci denklemden $y = 3 - x$ bulunur. O zaman $x(3 - x) = -10$, yani $x^2 - 3x - 10 = 0$ ve $(x - 5)(x + 2) = 0$ olur. $x = 5$ için $y = -2$, $x = -2$ için $y = 5$ buluruz. Sistemin iki çözümü vardır: $(5, -2)$ ve $(-2, 5)$. Ama problemin tek bir cevabı vardır: sayılar 5 ve $-2$'dir.
:::

Bu sistem, $x$ ile $y$ yer değiştirdiğinde değişmez. Kısım 4 bu tür sistemleri Vieta formülleriyle daha hızlı çözer.

::: check chk:sys-substitution
1. $y = x^2 - 2x$, $y = x + 4$ sistemini çözün ve çözümleri kontrol edin.
2. $x + y = 3$, $x^2 + y^2 = 29$ sistemini çözün.
3. $y - 2x = 1$, $xy = 3$ sistemini çözün.
4. Bir öğrenci $y = x + 1$, $x^2 + y^2 = 25$ sistemini çözüyor ve $x = 3$ ile $x = -4$ köklerini buluyor. Sonra $(3, \pm 4)$ ve $(-4, \pm 3)$ olmak üzere dört çözüm yazıyor. Hatayı bulun.
:::
