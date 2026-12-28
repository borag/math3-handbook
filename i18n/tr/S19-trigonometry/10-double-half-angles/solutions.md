---
title: Çözümler
source: content/S19-trigonometry/10-double-half-angles/solutions.md
source_hash: "f22f98fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dha-double
1. $\sin a = \frac{12}{13}$, bu yüzden $\sin 2a = 2 \cdot \frac{12}{13} \cdot \frac{5}{13} = \frac{120}{169}$ ve $\cos 2a = 2 \cdot \frac{25}{169} - 1 = -\frac{119}{169}$.
2. $2\sin 75^\circ \cos 75^\circ = \sin 150^\circ = \frac12$ ve $\cos^2 15^\circ - \sin^2 15^\circ = \cos 30^\circ = \frac{\sqrt3}{2}$.
3. Çarpım $\cos^2 x - \sin^2 x$ olur. Bu da @eq:dha-double ile $\cos 2x$ eder.
:::

::: answer chk:dha-half
1. $\sin^2 3x = \frac{1 - \cos 6x}{2}$ ve $\cos^2\frac{x}{2} = \frac{1 + \cos x}{2}$.
2. İki açı da dar açıdır, bu yüzden $\sin 22.5^\circ = \sqrt{\frac{1 - \frac{\sqrt2}{2}}{2}} = \frac{\sqrt{2 - \sqrt2}}{2}$ ve $\cos 22.5^\circ = \frac{\sqrt{2 + \sqrt2}}{2}$.
3. Burada $\frac{3\pi}{4} < \frac{x}{2} < \pi$ olduğundan sinüs pozitif, kosinüs negatiftir: $\sin\frac{x}{2} = \sqrt{\frac{1 - \frac19}{2}} = \frac23$ ve $\cos\frac{x}{2} = -\sqrt{\frac{1 + \frac19}{2}} = -\frac{\sqrt5}{3}$.
:::

::: answer chk:dha-triple
1. $\sin 3a = 3 \cdot \frac13 - 4 \cdot \frac{1}{27} = \frac{23}{27}$.
2. $\cos 135^\circ = 4\left(\frac{\sqrt2}{2}\right)^3 - 3 \cdot \frac{\sqrt2}{2} = \sqrt2 - \frac{3\sqrt2}{2} = -\frac{\sqrt2}{2}$. Bu doğrudur.
3. $\sin 54^\circ = \cos 36^\circ$ olduğundan fark $\frac{\sqrt5 + 1}{4} - \frac{\sqrt5 - 1}{4} = \frac24 = \frac12$ olur.
:::

::: answer chk:dha-tangent-half
1. $\sin x = \frac{2/3}{10/9} = \frac35$, $\cos x = \frac{8/9}{10/9} = \frac45$ ve $\tan x = \frac34$.
2. $36 - 1 = 35$, $2 \cdot 6 \cdot 1 = 12$ ve $36 + 1 = 37$. Kontrol edin: $1225 + 144 = 1369 = 37^2$.
3. $t = \frac{12/13}{1 + 5/13} = \frac{12}{18} = \frac23$.
:::

## Alıştırmalar

::: solution exr:dha-from-sine
$a$ ikinci bölgede olduğundan $\cos a = -\frac{12}{13}$ olur. O zaman $\sin 2a = 2 \cdot \frac{5}{13} \cdot \left(-\frac{12}{13}\right) = -\frac{120}{169}$, $\cos 2a = 1 - \frac{50}{169} = \frac{119}{169}$ ve $\tan 2a = -\frac{120}{119}$.
:::

::: solution exr:dha-one-term
(a) $\sin 30^\circ = \frac12$. (b) $\cos 45^\circ = \frac{\sqrt2}{2}$. (c) $\cos\frac{\pi}{6} = \frac{\sqrt3}{2}$. (d) $\tan 45^\circ = 1$.
:::

::: solution exr:dha-half-values
(a) $\cos 22.5^\circ = \sqrt{\frac{1 + \frac{\sqrt2}{2}}{2}} = \frac{\sqrt{2 + \sqrt2}}{2}$.

(b) $75^\circ$, $150^\circ$'nin yarısıdır ve $\cos 150^\circ = -\frac{\sqrt3}{2}$ olduğundan $\sin 75^\circ = \sqrt{\frac{1 + \frac{\sqrt3}{2}}{2}} = \frac{\sqrt{2 + \sqrt3}}{2}$.

(c) $112.5^\circ$, $225^\circ$'nin yarısıdır ve $\cos 225^\circ = -\frac{\sqrt2}{2}$. $112.5^\circ$ açısı ikinci bölgede olduğundan kosinüsü negatiftir: $\cos 112.5^\circ = -\sqrt{\frac{1 - \frac{\sqrt2}{2}}{2}} = -\frac{\sqrt{2 - \sqrt2}}{2}$.

(d) @prop:dha-tan-half ile ve $x = 135^\circ$ için $\tan 67.5^\circ = \frac{1 + \frac{\sqrt2}{2}}{\frac{\sqrt2}{2}} = \sqrt2 + 1$.
:::

::: solution exr:dha-squares
(a) $\frac{1 - \cos 6x}{2}$. (b) $2(1 + \cos 2x) - 1 = 1 + 2\cos 2x$. (c) $\sin^2 x \cos^2 x = \frac14 \sin^2 2x = \frac{1 - \cos 4x}{8}$.
:::

::: solution exr:dha-t-values
(a) $1 + t^2 = \frac{10}{9}$, bu yüzden $\sin x = \frac{2/3}{10/9} = \frac35$, $\cos x = \frac{8/9}{10/9} = \frac45$ ve $\tan x = \frac34$.

(b) $1 + t^2 = 10$, bu yüzden $\sin x = -\frac{6}{10} = -\frac35$, $\cos x = \frac{1 - 9}{10} = -\frac45$ ve $\tan x = \frac{-6}{1 - 9} = \frac34$.
:::

::: solution exr:dha-triple-check
$\cos a = \sqrt{1 - \frac19} = \frac{2\sqrt2}{3}$. O zaman $\sin 3a = 1 - \frac{4}{27} = \frac{23}{27}$ olur ve kosinüs için şunu buluruz:
$$ \cos 3a = 4 \cdot \frac{16\sqrt2}{27} - 3 \cdot \frac{2\sqrt2}{3} = \frac{64\sqrt2 - 54\sqrt2}{27} = \frac{10\sqrt2}{27} . $$
Kontrol edin: $\frac{529}{729} + \frac{200}{729} = 1$.
:::

::: solution exr:dha-identities
(a) $\frac{1 - \cos 2x}{\sin 2x} = \frac{2\sin^2 x}{2\sin x \cos x} = \frac{\sin x}{\cos x} = \tan x$.

(b) $\cos^4 x - \sin^4 x = \left(\cos^2 x - \sin^2 x\right)\left(\cos^2 x + \sin^2 x\right) = \cos 2x \cdot 1$.

(c) $\sin 4x = 2\sin 2x \cos 2x = 2 \cdot 2\sin x \cos x \cdot \cos 2x$.

(d) @ex:dha-square-sum ile $1 + \sin 2x = (\cos x + \sin x)^2$ ve $\cos 2x = (\cos x + \sin x)(\cos x - \sin x)$. $\cos 2x \ne 0$ olduğundan $\cos x + \sin x$ çarpanı 0 değildir ve sadeleştirebiliriz.
:::

::: solution exr:dha-fourth-power
(a) $\cos^4 x = \left(\frac{1 + \cos 2x}{2}\right)^2 = \frac{1 + 2\cos 2x + \cos^2 2x}{4}$ ve $\cos^2 2x = \frac{1 + \cos 4x}{2}$. Böylece $\cos^4 x = \frac{2 + 4\cos 2x + 1 + \cos 4x}{8} = \frac{3 + 4\cos 2x + \cos 4x}{8}$.

(b) Aynı yolla $\sin^4 x = \frac{3 - 4\cos 2x + \cos 4x}{8}$.

(c) (a) ile (b) arasındaki fark $\frac{8\cos 2x}{8} = \cos 2x$ olur. Bu, @exr:dha-identities alıştırmasının (b) maddesiyle aynıdır.
:::

::: solution exr:dha-range
(a) $2\sin^2 x = 1 - \cos 2x$ ve $2\sin x \cos x = \sin 2x$.

(b) Burada katsayılar $1$ ve $-1$ olduğundan $R = \sqrt2$, $\cos\varphi = \frac{1}{\sqrt2}$ ve $\sin\varphi = -\frac{1}{\sqrt2}$. Böylece $\varphi = -\frac{\pi}{4}$ ve $\sin 2x - \cos 2x = \sqrt2 \sin\left(2x - \frac{\pi}{4}\right)$.

(c) $f(x) = 1 + \sqrt2\sin\left(2x - \frac{\pi}{4}\right)$ fonksiyonu $1 - \sqrt2$ ile $1 + \sqrt2$ arasındaki değerleri alır. $2x - \frac{\pi}{4} = \frac{\pi}{2}$ olduğunda, örneğin $x = \frac{3\pi}{8}$ için en büyük değeri alır.
:::

::: solution exr:dha-rectangle
(a) Üst köşeler $(\pm\cos a, \sin a)$ noktalarıdır. Taban $2\cos a$, yükseklik $\sin a$ olduğundan alan $2\sin a \cos a = \sin 2a$ olur. $2a = \frac{\pi}{2}$, yani $a = \frac{\pi}{4}$ iken alan en büyüktür ve 1'e eşittir. O zaman $\sqrt2$ olan taban, $\frac{\sqrt2}{2}$ olan yüksekliğin iki katıdır.

(b) Çevre uzunluğu $2 \cdot 2\cos a + 2\sin a$ olur. @thm:afm-harmonic ile $2\sin a + 4\cos a = \sqrt{20}\sin(a + \varphi)$, bu yüzden en büyük değer $\sqrt{20} = 2\sqrt5 \approx 4.47$ olur. Bu değere $\sin a = \frac{1}{\sqrt5}$ ve $\cos a = \frac{2}{\sqrt5}$ olan $a$ için ulaşılır ve bu $a$ izin verilen aralıktadır.
:::

::: solution exr:dha-polygon-area
(a) Köşelere giden yarıçaplar çokgeni, iki kenarı 1 ve aralarındaki açı $\frac{2\pi}{n}$ olan $n$ ikizkenar üçgene ayırır. Bölümün girişinde olduğu gibi her birinin alanı $\frac12\sin\frac{2\pi}{n}$ olur.

(b) $n = 4$: $2\sin\frac{\pi}{2} = 2$. $n = 6$: $3\sin\frac{\pi}{3} = \frac{3\sqrt3}{2} \approx 2.60$. $n = 8$: $4\sin\frac{\pi}{4} = 2\sqrt2 \approx 2.83$. $n = 12$: $6\sin\frac{\pi}{6} = 3$. Alanlar, dairenin alanı olan $\pi$'ye doğru büyür.
:::

::: solution exr:dha-double-tan
(a) $\tan 2a = \frac{2/5}{1 - 1/25} = \frac{2/5}{24/25} = \frac{5}{12}$ ve $\tan 4a = \frac{10/12}{1 - 25/144} = \frac{5/6}{119/144} = \frac{120}{119}$.

(b) @eq:afm-tan-difference ile $\tan\left(4a - \frac{\pi}{4}\right) = \frac{\frac{120}{119} - 1}{1 + \frac{120}{119}} = \frac{1/119}{239/119} = \frac{1}{239}$.
:::

::: solution exr:dha-chord
(a) Uzaklığın karesi $(1 - \cos x)^2 + \sin^2 x = 1 - 2\cos x + \cos^2 x + \sin^2 x = 2 - 2\cos x$ olur. @eq:dha-power ile $2 - 2\cos x = 4\sin^2\frac{x}{2}$ ve karekökü $2\left|\sin\frac{x}{2}\right|$ olur.

(b) Komşu iki köşe merkezde $36^\circ$ açı yapar, bu yüzden kenar $2\sin 18^\circ = \frac{\sqrt5 - 1}{2} \approx 0.618$ olur.
:::

::: solution exr:dha-triples
(a) $5, 3$: $16, 30, 34$. $6, 5$: $11, 60, 61$. $7, 4$: $33, 56, 65$.

(b) $t = \frac{15/17}{1 + 8/17} = \frac{15}{25} = \frac35$. $m = 5$ ve $n = 3$ ile kural $16, 30, 34$ üçlüsünü verir. Bu üçlü 8, 15, 17 üçlüsünün iki katıdır.
:::

::: hint exr:dha-cos-product
Çarpımı $\sin 20^\circ$ ile çarpın ve $2\sin x \cos x = \sin 2x$ eşitliğini üç kez kullanın.
:::

::: solution exr:dha-cos-product
$p = \cos 20^\circ \cos 40^\circ \cos 80^\circ$ olsun. O zaman şu eşitlik geçerlidir:
$$ 8p\sin 20^\circ = 4\sin 40^\circ \cos 40^\circ \cos 80^\circ = 2\sin 80^\circ \cos 80^\circ = \sin 160^\circ = \sin 20^\circ . $$
$\sin 20^\circ \ne 0$ olduğundan $8p = 1$ ve $p = \frac18$.
:::

::: hint exr:dha-three-sines
$\sin\left(60^\circ - a\right)\sin\left(60^\circ + a\right)$ çarpımını toplam formülleriyle açın. Bu, iki kare farkıdır.
:::

::: solution exr:dha-three-sines
(a) @eq:afm-addition gereğince şu eşitlik geçerlidir:
$$ \sin\left(60^\circ - a\right)\sin\left(60^\circ + a\right) = \sin^2 60^\circ \cos^2 a - \cos^2 60^\circ \sin^2 a = \frac34\left(1 - \sin^2 a\right) - \frac14 \sin^2 a = \frac34 - \sin^2 a . $$
$\sin a$ ile çarpın: çarpım $\frac34\sin a - \sin^3 a = \frac14\left(3\sin a - 4\sin^3 a\right) = \frac14\sin 3a$ olur.

(b) $a = 20^\circ$ için: $\sin 20^\circ \sin 40^\circ \sin 80^\circ = \frac14 \sin 60^\circ = \frac{\sqrt3}{8}$.
:::

::: hint exr:dha-cubic
\(a) için $3 \cdot 140^\circ$ ve $3 \cdot 260^\circ$ değerlerini bulun. (b) için $140^\circ = 200^\circ - 60^\circ$ ve $260^\circ = 200^\circ + 60^\circ$ yazın.
:::

::: solution exr:dha-cubic
(a) $3 \cdot 140^\circ = 420^\circ = 360^\circ + 60^\circ$ ve $3 \cdot 260^\circ = 780^\circ = 720^\circ + 60^\circ$. Bu yüzden üç $a$ açısının her biri için $\cos 3a = \frac12$ olur ve $c = \cos a$, @ex:dha-cubic içindeki gibi $4c^3 - 3c = \frac12$ denklemini sağlar.

(b) Toplam formülleriyle şunu buluruz:
$$ \cos 140^\circ + \cos 260^\circ = 2\cos 200^\circ \cos 60^\circ = \cos 200^\circ = -\cos 20^\circ , $$
çünkü $\cos(x + 180^\circ) = -\cos x$ olur.
:::

::: hint exr:dha-golden-again
\(b) için iki denklemin toplamı $c + d = 2c^2 - 2d^2 = 2(c - d)(c + d)$ olur. $c$ ve $d$ pozitiftir.
:::

::: solution exr:dha-golden-again
(a) @eq:dha-double ile $\cos 72^\circ = 2\cos^2 36^\circ - 1$. Ayrıca $\cos 144^\circ = 2\cos^2 72^\circ - 1$ ve $\cos 144^\circ = \cos\left(180^\circ - 36^\circ\right) = -c$. Böylece $-c = 2d^2 - 1$ ve $c = 1 - 2d^2$.

(b) Toplam $c + d = 2c^2 - 2d^2 = 2(c - d)(c + d)$ verir. $c + d$ pozitif olduğundan onunla bölebiliriz: $1 = 2(c - d)$ ve $c - d = \frac12$.

(c) $d = 2c^2 - 1$ denkleminde $d = c - \frac12$ koyun: $2c^2 - c - \frac12 = 0$, yani $4c^2 - 2c - 1 = 0$. Pozitif kök $c = \frac{1 + \sqrt5}{4}$ ve buradan $d = \frac{\sqrt5 - 1}{4}$.
:::

::: hint exr:dha-nested-roots
\(a) için $2\cos^2\frac{x}{2} = 1 + \cos x$ eşitliğini ve $0 \le \frac{x}{2} \le \frac{\pi}{2}$ için $\cos\frac{x}{2}$'nin işaretini kullanın.
:::

::: solution exr:dha-nested-roots
(a) $4\cos^2\frac{x}{2} = 2 + 2\cos x$ ve $0 \le \frac{x}{2} \le \frac{\pi}{2}$ olduğundan $\cos\frac{x}{2} \ge 0$.

(b) $x = \frac{\pi}{4}$ için: $2\cos\frac{\pi}{8} = \sqrt{2 + 2\cos\frac{\pi}{4}} = \sqrt{2 + \sqrt2}$. $x = \frac{\pi}{8}$ için: $2\cos\frac{\pi}{16} = \sqrt{2 + 2\cos\frac{\pi}{8}} = \sqrt{2 + \sqrt{2 + \sqrt2}}$.

(c) $k = 3$ için çevrenin yarısı $8\sin\frac{\pi}{8} \approx 3.0615$ olur. $k = 4$ için $16\sin\frac{\pi}{16} \approx 3.1214$ olur. İkisi de $\pi \approx 3.1416$'dan küçüktür ve ikincisi ona daha yakındır.
:::

::: hint exr:dha-viete
\(a) için $n$ üzerinden tümevarım kullanın ve $y = \frac{x}{2^n}$ ile $\sin y = 2\sin\frac{y}{2}\cos\frac{y}{2}$ yazın. (b) için kosinüsler $\cos\frac{\pi}{4}$, $\cos\frac{\pi}{8}$ ve böyle devam eder.
:::

::: solution exr:dha-viete
(a) $n = 1$ için formül $\sin x = 2\sin\frac{x}{2}\cos\frac{x}{2}$ olur. $n$ için doğruysa $\sin\frac{x}{2^n} = 2\sin\frac{x}{2^{n + 1}}\cos\frac{x}{2^{n + 1}}$ yazın. Bu, $n + 1$ için formülü verir.

(b) $x = \frac{\pi}{2}$ için sol taraf 1 olur ve kosinüsler $\cos\frac{\pi}{4}, \ldots, \cos\frac{\pi}{2^{n + 1}}$ olur. @exr:dha-nested-roots alıştırmasının (b) maddesine göre bunlar çarpımın çarpanlarıdır. Böylece ilk $n$ çarpanın çarpımı $\frac{1}{2^n \sin\frac{\pi}{2^{n + 1}}}$ olur. @exr:dha-nested-roots alıştırmasının (c) maddesine göre, $k = n + 1$ için $2^{n + 1}\sin\frac{\pi}{2^{n + 1}}$ sayısı, birim çemberdeki $2^{n + 1}$ kenarlı bir çokgenin çevresinin yarısıdır. Bu sayı $\pi$'ye gittikçe yaklaşır. Bu yüzden $2^n\sin\frac{\pi}{2^{n + 1}}$ sayısı $\frac{\pi}{2}$'ye yaklaşır ve çarpım $\frac{2}{\pi}$'ye yaklaşır.

(c) Çarpanlar yaklaşık $0.70711$, $0.92388$, $0.98079$ ve $0.99518$'dir ve çarpımları yaklaşık $0.6376$ eder. Karşılaştırın: $\frac{2}{\pi} \approx 0.6366$.
:::
