---
title: Çözümler
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/solutions.md
source_hash: "ca4e1276"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:zp-property
1. $x + 3 = 0$ ya da $x - 8 = 0$, yani $x = -3$ ya da $x = 8$. Sonra $4x - 1 = 0$ ya da $2x + 5 = 0$, yani $x = \frac{1}{4}$ ya da $x = -\frac{5}{2}$.
2. @cor:zp-three-factors gereği $5 = 0$ ya da $x = 0$ ya da $x + 9 = 0$. 5 çarpanı hiçbir zaman 0 olmaz, bu yüzden kökler 0 ve $-9$'dur.
3. $x = 2$ ya da $x = -1$ ya da $x = 6$.
4. $a = 0$ ve $b = 3$ alın. O zaman $ab = 0$ olur ama $b$ sıfır değildir. Özellik “ikisinden biri” der, “ikisi de” demez.
:::

::: answer chk:zp-quadratic
1. $2x^2 - x = 3$, yani $2x^2 - x - 3 = 0$ ve $a = 2$, $b = -1$, $c = -3$.
2. Hayır. $x^2 - 4x + 4 = x^2 + 1$ denkleminden $-4x + 3 = 0$ çıkar ve bu birinci derecedendir. Çözümü $x = \frac{3}{4}$'tür.
3. $(x + 5)(x - 2) = 0$, yani $x = -5$ ya da $x = 2$. Sonra $3x^2 - 12 = 3(x - 2)(x + 2) = 0$, yani $x = 2$ ya da $x = -2$.
4. $1 - 4 + 3 = 0$, yani $-1$ bir köktür. $1 + 4 + 3 = 8$, yani 1 bir kök değildir.
:::

::: answer chk:zp-pitfalls
1. 0 kökü eksik. Öğrenci $x$'e böldü ve $x$ sıfır olabilir. İki kökü de, yani 0 ve 5'i bulmak için $x^2 - 5x = x(x - 5) = 0$ yazın.
2. @prop:zp-cancel gereği $x = 3$ ya da $x + 4 = 0$. Yani $x = 3$ ya da $x = -4$.
3. $x^2 + x - 2 = 4$, yani $x^2 + x - 6 = (x + 3)(x - 2) = 0$. Kökler $-3$ ve 2'dir. Kontrol edin: $(-4) \cdot (-1) = 4$ ve $1 \cdot 4 = 4$.
4. Karesini alın: $x^2 = x + 6$, yani $(x - 3)(x + 2) = 0$. $x = 3$ için $\sqrt{9} = 3$, yani 3 bir köktür. $x = -2$ için $\sqrt{4} = 2$ olur ve bu $-2$ değildir. Yani $-2$ sağlamaz ve tek kök 3'tür.
:::

::: answer chk:zp-problems
1. Genişlik $x$ m olsun. O zaman $x(x + 3) = 40$, yani $x^2 + 3x - 40 = (x + 8)(x - 5) = 0$. Genişlik pozitiftir, bu yüzden $x = 5$. Kenarlar 5 m ve 8 m'dir.
2. $x + x^2 = 42$, yani $x^2 + x - 42 = (x + 7)(x - 6) = 0$. Sayılar 6 ve $-7$'dir. Kontrol edin: $6 + 36 = 42$ ve $-7 + 49 = 42$.
3. $20t - 5t^2 = 20$ denkleminden $t^2 - 4t + 4 = (t - 2)^2 = 0$ çıkar. Yani yalnızca $t = 2$. Bu, @fig:zp-throw içindeki eğrinin tepesidir.
:::

::: answer chk:zp-higher
1. $2x^3 - 18x = 2x(x^2 - 9) = 2x(x - 3)(x + 3)$, yani kökler 0, 3 ve $-3$'tür.
2. $x^2(x + 1) - 4(x + 1) = (x + 1)(x - 2)(x + 2)$, yani kökler $-1$, 2 ve $-2$'dir.
3. $(x - 3)(x + 4) = 0$, bu da $x^2 + x - 12 = 0$ demektir.
4. $(3x - 2)(x - 1) = 0$, bu da $3x^2 - 5x + 2 = 0$ demektir.
:::

## Alıştırmalar

::: solution exr:zp-solve-factored
1. $x = 7$ ya da $x = -1$.
2. $x = 0$ ya da $x = -\frac{5}{2}$.
3. $3x - 4 = 0$, yani $x = \frac{4}{3}$ tek köktür.
4. $x = -2$, $x = 2$ ya da $x = \frac{1}{5}$.
:::

::: solution exr:zp-is-quadratic
1. İkinci dereceden: $2x^2 - 8 = 0$, $a = 2$, $b = 0$, $c = -8$.
2. İkinci dereceden değil: $x^2$ terimleri birbirini götürür ve $-3x - 1 = 0$ birinci derecedendir. Çözümü $-\frac{1}{3}$'tür.
3. İkinci dereceden: $2x^2 - x - 1 = 0$, $a = 2$, $b = -1$, $c = -1$.
4. İkinci dereceden: $-x^2 - 3x + 5 = 0$, $a = -1$, $b = -3$, $c = 5$. $-1$ ile çarparak denk biçimi $x^2 + 3x - 5 = 0$ elde edin.
:::

::: solution exr:zp-roots-check
(a) $9 - 15 + 6 = 0$, yani 3 bir köktür. $4 + 10 + 6 = 20$, yani $-2$ bir kök değildir.

(b) $x^3 - 2x^2 - 3x = x(x - 3)(x + 1)$. Yani $-1$, 0 ve 3 köktür, 2 ise kök değildir: $8 - 8 - 6 = -6$.
:::

::: solution exr:zp-factor-basic
$(x - 3)(x - 4) = 0$ denkleminden 3 ve 4 çıkar. $(x + 5)(x - 4) = 0$ denkleminden $-5$ ve 4 çıkar. $(x - 3)(x + 3) = 0$ denkleminden 3 ve $-3$ çıkar. $(x + 3)^2 = 0$ denkleminden yalnızca $-3$ çıkar.
:::

::: solution exr:zp-common-factor
$4x(x - 3) = 0$ denkleminden 0 ve 3 çıkar. $5x(x + 3) = 0$ denkleminden 0 ve $-3$ çıkar. $x(x - 1) = 0$ denkleminden 0 ve 1 çıkar.
:::

::: solution exr:zp-graph-read
(a) Grafik $x$ ekseniyle $-2$ ve 3'te kesişir. Kontrol edin: $4 + 2 - 6 = 0$ ve $9 - 3 - 6 = 0$.

(b) $x^2 - 4 = (x - 2)(x + 2) = 0$, yani grafik $x$ ekseniyle $(-2, 0)$ ve $(2, 0)$ noktalarında kesişir.
:::

::: solution exr:zp-standard-then-factor
1. $(2x - 1)(x - 3) = 0$, yani $x = \frac{1}{2}$ ya da $x = 3$.
2. $3x^2 + x - 2 = (3x - 2)(x + 1) = 0$, yani $x = \frac{2}{3}$ ya da $x = -1$.
3. $x^2 + x - 12 = (x + 4)(x - 3) = 0$, yani $x = -4$ ya da $x = 3$.
4. $x^2 - x - 6 = 14$, yani $x^2 - x - 20 = (x - 5)(x + 4) = 0$ ve $x = 5$ ya da $x = -4$.
:::

::: solution exr:zp-find-error
$x = 7$ için çarpım $6 \cdot 11 = 66$ eder, yani 7 yanlıştır. $x = 2$ için çarpım $1 \cdot 6 = 6$ eder, yani 2 doğrudur.

Doğrusu: $x^2 + 3x - 4 = 6$, yani $x^2 + 3x - 10 = (x + 5)(x - 2) = 0$ ve kökler $-5$ ile 2'dir. Kontrol edin: $(-6) \cdot (-1) = 6$.

2 sayısı şans eseri doğru çıkar: $x = 2$ için bir çarpan 6, öbür çarpan 1'dir. Yöntem genelde bunu vermez (@pit:zp-not-zero).
:::

::: solution exr:zp-divide-error
@prop:zp-cancel gereği $x(x + 3) = 5(x + 3)$ denkleminden $x = 5$ ya da $x = -3$ çıkar. $x + 3$'e bölmek $-3$ kökünü kaybettirir.

$2x^3 - 8x = 2x(x - 2)(x + 2) = 0$ denkleminden 0, 2 ve $-2$ çıkar. $x$'e bölmek 0 kökünü kaybettirir.
:::

::: solution exr:zp-sqrt-eq
Birincisi: $x^2 = x + 12$, yani $(x - 4)(x + 3) = 0$. Kontrol edin: $\sqrt{16} = 4$, yani 4 bir köktür. Ama $\sqrt{9} = 3$, $-3$ değildir, yani $-3$ sağlamaz. Tek kök 4'tür.

İkincisi: $(x + 1)^2 = x + 7$, yani $x^2 + x - 6 = (x + 3)(x - 2) = 0$. Kontrol edin: $x = 2$ için $3 = \sqrt{9}$, yani 2 bir köktür. $x = -3$ için sol taraf $-2$, sağ taraf $\sqrt{4} = 2$ olur, yani $-3$ sağlamaz. Tek kök 2'dir.
:::

::: solution exr:zp-consecutive-odd
Sayılar $n$ ve $n + 2$ olsun. O zaman $n^2 + 2n - 143 = (n + 13)(n - 11) = 0$, yani $n = 11$ ya da $n = -13$. Çiftler 11 ile 13 ve $-13$ ile $-11$'dir.
:::

::: solution exr:zp-garden
Uzunluğun ve genişliğin toplamı 13'tür. Genişlik $x$ m olsun; o zaman uzunluk $13 - x$ m'dir ve $x(13 - x) = 40$. Yani $x^2 - 13x + 40 = (x - 5)(x - 8) = 0$. Bahçe 8 m uzunluğunda ve 5 m genişliğindedir. 8 kökü aynı dikdörtgeni döndürülmüş hâlde verir.
:::

::: solution exr:zp-from-roots
1. $(x - 3)(x + 2) = 0$, bu da $x^2 - x - 6 = 0$ demektir.
2. $x(x - 5) = 0$, bu da $x^2 - 5x = 0$ demektir.
3. $(2x + 1)(x - 4) = 0$, bu da $2x^2 - 7x - 4 = 0$ demektir.
4. $(x + 3)^2 = 0$, bu da $x^2 + 6x + 9 = 0$ demektir.

Bu denklemlerin sıfırdan farklı her katı da doğrudur (@prop:zp-given-roots).
:::

::: solution exr:zp-cubic-group
$x^2(x + 3) - 4(x + 3) = (x + 3)(x - 2)(x + 2) = 0$ denkleminden $-3$, 2 ve $-2$ çıkar.

$x^4 - 10x^2 + 9 = (x^2 - 1)(x^2 - 9) = (x - 1)(x + 1)(x - 3)(x + 3) = 0$ denkleminden $1$, $-1$, 3 ve $-3$ çıkar.
:::

::: hint exr:zp-throw-model
\(a) şıkkında bütün terimleri bir tarafa alın ve 5'e bölün. (b) şıkkında top $t = 0$ anında ve (a) şıkkındaki zamanda geri döndüğünde aynı 0 yüksekliğindedir.
:::

::: solution exr:zp-throw-model
(a) $5t^2 - 25t + 30 = 0$, yani $t^2 - 5t + 6 = (t - 2)(t - 3) = 0$. Top 2 saniye sonra ve 3 saniye sonra 30 m yüksekliktedir. $h = 0$ için $5t(5 - t) = 0$, yani top 5 saniye sonra geri döner.

(b) Tepe 0 ile 5'in tam ortasında, $t = 2.5$ anındadır. Orada $h = 62.5 - 31.25 = 31.25$ m olur. Top 31.25 m yüksekliğe çıkar, bu yüzden 35 m'ye ulaşamaz.
:::

::: hint exr:zp-other-root
$b$'yi bulmak için $x = 2$'yi denklemde yerine koyun. İkinci yol için, $r$ ve $s$ birbirinden farklı iki kök ise $r + s = -\frac{b}{a}$ olur.
:::

::: solution exr:zp-other-root
$8 + 2b - 6 = 0$, yani $b = -1$. Çarpanlara ayırarak $2x^2 - x - 6 = (2x + 3)(x - 2)$ buluruz, yani öbür kök $-\frac{3}{2}$'dir. @eq:zp-sum-of-roots ile $2 + s = \frac{1}{2}$, yani yine $s = -\frac{3}{2}$.
:::

::: hint exr:zp-square-of-quadratic
$A = x^2 - 5x$ ve $B = 6$ ile iki tane ikinci dereceden denklem elde edersiniz.
:::

::: solution exr:zp-square-of-quadratic
@prop:zp-squaring gereği $x^2 - 5x = 6$ ya da $x^2 - 5x = -6$. Birincisinden $(x - 6)(x + 1) = 0$, yani 6 ve $-1$ çıkar. İkincisinden $(x - 2)(x - 3) = 0$, yani 2 ve 3 çıkar. Dört kök vardır: $-1$, 2, 3 ve 6.

Bu, @prop:zp-at-most-two ile çelişmez. Açtığımızda denklemde $x^4$ terimi bulunur, yani denklem ikinci dereceden değildir ve önerme uygulanmaz.
:::

::: hint exr:zp-clock
\(b) şıkkında saatteki on iki saatin her birinin karesini alın. (c) şıkkında ispatın @thm:zp-zero-product teoremini kullanan adımını bulun.
:::

::: solution exr:zp-clock
(a) Örneğin $3 \cdot 4 = 12$, $2 \cdot 6 = 12$ ve $6 \cdot 6 = 36$; bunların hepsi saatte 0'dır.

(b) $x = 0, 1, \ldots, 11$ için saatteki kareler $0, 1, 4, 9, 4, 1, 0, 1, 4, 9, 4, 1$'dir. Yani $x \cdot x = x$ eşitliği ancak ve ancak $x = 0$, 1, 4 ya da 9 ise doğrudur: dört kök.

(c) İspat $(r - s)(a(r + s) + b) = 0$ ifadesine ve $r - s \ne 0$ koşuluna ulaşır, sonra sıfır çarpım özelliğini kullanarak ikinci çarpanın 0 olduğunu söyler. Saatte bu adım çöker. Örneğin $x^2 - x = 0$ denkleminde $r = 4$ ve $s = 0$ için çarpım $4 \cdot 3 = 12$ eder ve bu saatte 0'dır, ama çarpanların hiçbiri 0 değildir.
:::

::: hint exr:zp-babylonian
\(b) şıkkında kareköke $m$ deyin, böylece $m^2 = \frac{d^2}{4} + A$ olur. O zaman $x + d = m + \frac{d}{2}$ olur ve iki kare farkını kullanabilirsiniz.
:::

::: solution exr:zp-babylonian
(a) $x(x + 7) = 60$, yani $x^2 + 7x - 60 = (x + 12)(x - 5) = 0$. Genişlik pozitiftir, yani 5'tir ve uzunluk 12'dir.

(b) $m = \sqrt{\frac{d^2}{4} + A}$ ve $x = m - \frac{d}{2}$ olsun.

| Adım | Gerekçe |
|---|---|
| $x + d = m + \frac{d}{2}$ | $x = m - \frac{d}{2}$ ifadesine $d$ ekleyin |
| $x(x + d) = (m - \frac{d}{2})(m + \frac{d}{2})$ | iki ifadeyi yerine koyun |
| $= m^2 - \frac{d^2}{4}$ | iki kare farkı |
| $= \frac{d^2}{4} + A - \frac{d^2}{4} = A$ | $m$'nin tanımı |

Yani $x$, $x(x + d) = A$ denkleminin bir köküdür.

(c) $x = -m - \frac{d}{2}$ ile aynı hesap $x + d = -m + \frac{d}{2}$ verir ve $x(x + d) = m^2 - \frac{d^2}{4} = A$ olur. Tablet için bu kök $-8.5 - 3.5 = -12$'dir. Negatiftir ve bir dikdörtgenin kenarı pozitiftir, bu yüzden problemi cevaplamaz.
:::
