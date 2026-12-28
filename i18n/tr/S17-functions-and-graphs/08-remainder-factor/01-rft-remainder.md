---
title: Kalan teoremi
source: content/S17-functions-and-graphs/08-remainder-factor/01-rft-remainder.md
source_hash: "6cd1d24b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 7'nin sonunda iki hesap arasında bir bağ gördük. $p(x) = 2x^3 - 5x^2 + x - 4$ polinomunun $x - 3$'e Horner yöntemiyle bölünmesi alt satır olarak $2, 1, 4, 8$ sayılarını verir ve son sayı olan 8, kalandır (@thm:pdiv-synthetic). S15, Bölüm 3'teki Horner şeması $p(3)$ değerini aynı adımlarla hesaplar ve o da 8 ile biter (@ex:poly-value). Demek ki $p$ polinomunun $x - 3$ ile bölümünden kalan, $p(3)$ değeridir. Bu kısımda bunun her polinom ve her sayı için doğru olduğunu iki satırlık bir ispatla göstereceğiz.

## Teorem

Bölme teoremine göre (@thm:pdiv-division), bir $p$ polinomu ve $x - a$ böleni için bir $q$ bölümü ve bir $r$ kalanı vardır:
$$ p(x) = (x - a)\,q(x) + r. $$
Kalan 0'dır ya da derecesi 1'den küçüktür, yani kalan bir sayıdır. Şimdi bu eşitlikte $x = a$ yazın.

::: theorem thm:rft-remainder (Kalan teoremi)
$p$ bir polinom ve $a$ bir sayı olsun. O zaman $p$ polinomunun $x - a$ ile bölümünden kalan, $p(a)$ değeridir. Başka bir deyişle, şu eşitliği sağlayan bir $q$ polinomu vardır:
$$ p(x) = (x - a)\,q(x) + p(a). $$
Bu ifadeye **kalan teoremi** denir.
:::

::: proof
@thm:pdiv-division gereğince, $p(x) = (x - a)\,q(x) + r$ olacak biçimde bir $q$ polinomu ve bir $r$ kalanı vardır; burada $r = 0$ ya da $r$'nin derecesi 1'den küçüktür. Yani $r$ bir sayıdır. Eşit iki polinomun her sayıda aynı değeri vardır, bu yüzden iki tarafta da $x = a$ yazabiliriz:
$$ p(a) = (a - a)\,q(a) + r = 0 \cdot q(a) + r = r. $$
Demek ki $r$ kalanı $p(a)$'dır.
:::

İspat bize $q$ bölümünü söylemez. Bölüm için yine bir bölme işlemi gerekir. Ama kalan için tek bir değer yeter ve bir değeri bulmak çoğu zaman bir bölme yapmaktan kolaydır.

@fig:rft-shift teoremi $p(x) = x^3 - 4x^2 + x + 6$ ve $a = 4$ için gösteriyor. Kalan $p(4) = 10$'dur ve $p(x) - 10 = (x - 4)\left(x^2 + 1\right)$ olur. Yani $p$'nin grafiğini 10 birim aşağı ötelersek yeni grafik $x$ eksenini 4'te keser.

::: figure fig:rft-shift {fig=s17-rft-shift width=0.8}
$p(x) = x^3 - 4x^2 + x + 6$ fonksiyonunun grafiği ve $p(x) - 10 = (x - 4)\left(x^2 + 1\right)$ fonksiyonunun grafiği. Üstteki grafiğin her noktası, alttaki grafiğin karşılık gelen noktasının 10 birim yukarısındadır. Alttaki grafik $x$ eksenini 4'te keser ve 10, $p(4)$ kalanıdır.
:::

::: example ex:rft-remainder-examples
(a) $x^{100} - 2x^{51} + 3$ polinomunun $x - 1$ ile bölümünden kalan, 1'deki değerdir: $1 - 2 + 3 = 2$. Bölme işlemi 100 adım sürerdi.

(b) Aynı polinomun $x + 1$ ile bölümünden kalan, $-1$'deki değerdir, çünkü $x + 1 = x - (-1)$. Burada $(-1)^{100} = 1$ ve $(-1)^{51} = -1$ olduğundan kalan $1 - 2(-1) + 3 = 6$ olur.

(c) $2x^3 - 5x^2 + x - 4$ polinomunun $x - 3$ ile bölümünden kalan, Horner yönteminde olduğu gibi $p(3) = 54 - 45 + 3 - 4 = 8$'dir.

(d) $x^3 - 4x^2 + x + 6$ polinomunun $x$ ile bölümünden kalan, $p(0) = 6$, yani sabit terimdir. Genel olarak bir polinomun $x$ ile bölümünden kalan, onun sabit terimidir.
:::

## $ax - b$ ile bölme

$a \ne 0$ olmak üzere $ax - b$ böleni için Bölüm 7'deki @prop:pdiv-linear-divisor önermesini kullanırız. $ax - b$ ile bölümden kalan, $x - \frac{b}{a}$ ile bölümden kalanla aynı sayıdır.

::: corollary cor:rft-linear (Birinci dereceden bir polinomla bölümden kalan)
$a \ne 0$ olsun. Bir $p$ polinomunun $ax - b$ ile bölümünden kalan, $p\left(\frac{b}{a}\right)$'dır.
:::

::: proof
@prop:pdiv-linear-divisor gereğince $ax - b$ ile bölümden kalan, $x - \frac{b}{a}$ ile bölümden kalanla aynıdır. @thm:rft-remainder gereğince bu kalan $p\left(\frac{b}{a}\right)$'dır.
:::

$\frac{b}{a}$ sayısı, $ax - b$ böleninin köküdür. Yani her durumda, birinci dereceden bir polinomla bölümden kalan, $p$'nin bölenin kökündeki değeridir.

::: example ex:rft-linear
$p(x) = 4x^3 - 2x^2 + 6x - 1$ polinomunun $2x - 1$ ile bölümünden kalanı bulun. $2x - 1$'in kökü $\frac{1}{2}$'dir, bu yüzden kalan şudur:
$$ p\left(\tfrac{1}{2}\right) = 4 \cdot \tfrac{1}{8} - 2 \cdot \tfrac{1}{4} + 6 \cdot \tfrac{1}{2} - 1 = \tfrac{1}{2} - \tfrac{1}{2} + 3 - 1 = 2. $$
:::

## Bilinmeyen katsayılar

Teorem ters yönde de işe yarar. Bir kalanı biliyorsak $p$'nin bir değerini biliriz ve bu, bilinmeyen bir katsayı için bir denklem verir.

::: example ex:rft-find-k
$k$ hangi sayı olduğunda $x^3 + kx + 4$ polinomunun $x - 2$ ile bölümünden kalan 10 olur? @thm:rft-remainder gereğince kalan, 2'deki değerdir:
$$ 2^3 + 2k + 4 = 12 + 2k. $$
Demek ki $12 + 2k = 10$ ve $k = -1$. Kontrol edin: $x^3 + 0x^2 - x + 4$ polinomunun $x - 2$'ye Horner yöntemiyle bölünmesi alt satır olarak $1, 2, 3, 10$ sayılarını verir.
:::

## Daha yüksek dereceli bölenler

Kalan teoremi, derecesi 1 olan bir bölen hakkındadır. Derecesi 2 olan bir bölende kalan genel olarak bir sayı değildir ve $p$'nin bir değeri de değildir.

::: example ex:rft-not-number
Kalan teoremi burada kullanılamaz. $x^3$ polinomunun $x^2 - 1$ ile bölümünden kalan bir sayı değildir. Yazılı bölme şunu verir:
$$ x^3 = x\left(x^2 - 1\right) + x, $$
ve kalan, derecesi 1 olan $x$'tir. $x^2 - 1$'in kökleri 1 ve $-1$'dir ve $p(1) = 1$ ile $p(-1) = -1$ değerleri iki farklı sayıdır. Yani “kalan, kökteki değerdir” cümlesi burada anlamlı değildir.
:::

Köklerdeki değerler yine de bize çok şey söyler. Bir $p$ polinomu için $p(1) = 3$ ve $p(2) = 5$ olduğunu bildiğimizi ve $(x - 1)(x - 2)$ ile bölümünden kalanı istediğimizi düşünün. Bölenin derecesi 2'dir, bu yüzden kalan, bazı $c$ ve $d$ sayıları için $cx + d$ biçimindedir:
$$ p(x) = (x - 1)(x - 2)\,q(x) + cx + d. $$
$x = 1$ ve $x = 2$ için ilk çarpım 0'dır. Demek ki $c + d = p(1) = 3$ ve $2c + d = p(2) = 5$. İkinci denklemden birincisini çıkarın: $c = 2$ ve sonra $d = 1$ bulunur. Kalan $2x + 1$'dir.

::: example ex:rft-two-remainders
$p(x) = x^3 - 3x^2 + 4x + 1$ için $p(1) = 1 - 3 + 4 + 1 = 3$ ve $p(2) = 8 - 12 + 8 + 1 = 5$ olur. Yukarıdaki hesaba göre, bu polinomun $(x - 1)(x - 2) = x^2 - 3x + 2$ ile bölümünden kalan $2x + 1$'dir. Yazılı bölme de aynı sonucu verir:
$$ x^3 - 3x^2 + 4x + 1 = x\left(x^2 - 3x + 2\right) + 2x + 1. $$
@fig:rft-two-remainders içinde $y = 2x + 1$ doğrusu, $p$'nin grafiğinin $(1, 3)$ ve $(2, 5)$ noktalarından geçer.
:::

::: figure fig:rft-two-remainders {fig=s17-rft-two-remainders width=0.8}
$p(x) = x^3 - 3x^2 + 4x + 1$ fonksiyonunun grafiği ve $p$'nin $(x - 1)(x - 2)$ ile bölümünden kalan olan $y = 2x + 1$ doğrusu. Doğru, grafiğin 1 ve 2 üzerindeki noktalarından geçer.
:::

Yani $a \ne b$ olmak üzere $(x - a)(x - b)$ böleni için kalan, $(a, p(a))$ ve $(b, p(b))$ noktalarından geçen doğrudur. Kısım 5 bu fikri daha çok noktaya genişletir.

::: pitfall pit:rft-sign
$x + 2$ böleni $x - (-2)$'dir, bu yüzden $p$'nin $x + 2$ ile bölümünden kalan $p(-2)$'dir, $p(2)$ değil. Aynı biçimde $3x + 1$ ile bölümden kalan $p\left(-\frac{1}{3}\right)$'tür. Yerine koymadan önce “bölen $= 0$” denklemini çözün ve onun kökünü kullanın.
:::

::: check chk:rft-remainder
1. $x^4 - 3x^2 + 5$ polinomunun $x - 2$ ve $x + 2$ ile bölümünden kalanı bulun.
2. $x^{20} + x^{10} + 1$ polinomunun $x + 1$ ile bölümünden kalanı bulun.
3. $3x^2 - x + 2$ polinomunun $3x - 2$ ile bölümünden kalanı bulun.
4. $x^2 + kx - 3$ polinomunun $x - 2$ ile bölümünden kalan 7'dir. $k$'yi bulun.
:::
