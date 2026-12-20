---
title: Baş katsayı 1 olmadığında
source: content/S15-polynomials-and-quadratic-equations/05-factoring/03-fac-leading.md
source_hash: "ada3c21e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi iki $x^2$ kare karosu, yedi $x$ şeridi ve üç birim kare alın: bunlar $2x^2 + 7x + 3$ polinomunu verir. Birkaç denemeyle karolar kenarları $2x + 1$ ve $x + 3$ olan bir dikdörtgene yerleşir (@fig:fac-tiles-two). Yani $2x^2 + 7x + 3 = (2x + 1)(x + 3)$. Bunu karo kullanmadan nasıl bulabiliriz?

::: figure fig:fac-tiles-two {fig=s15-fac-tiles-two width=0.6}
$2x^2 + 7x + 3$ polinomunun karoları tek bir dikdörtgende. İki $x^2$ karesi üst üste durur ve üzerlerinde bir şerit yatar. Altı şerit ve üç birim kare geri kalan yeri doldurur. Kenarlar $2x + 1$ ve $x + 3$'tür.
:::

## Önce ortak bir sayı çarpanı

Bütün katsayıların ortak bir çarpanı varsa önce onu dışarı alın. O zaman parantezin içindeki baş katsayı 1 olabilir:
$$ 3x^2 + 6x - 24 = 3\left(x^2 + 2x - 8\right) = 3(x + 4)(x - 2). $$
Aynı biçimde, negatif bir baş katsayı $-1$'i dışarı aldığımızda pozitif olur:
$$ -x^2 + x + 6 = -\left(x^2 - x - 6\right) = -(x - 3)(x + 2). $$
Ama $2x^2 + 7x + 3$ polinomunun ortak çarpanı yoktur ve yeni bir yönteme ihtiyacımız vardır.

## Orta terimi ayırma

Cevabın açılımına bakın ve iki orta terimi ayrı tutun:
$$ (2x + 1)(x + 3) = 2x^2 + 6x + x + 3. $$
Orta terim $7x$, $6x$ ve $x$ olarak ayrılmıştır. $6$ ve $1$ katsayılarının toplamı $b = 7$, çarpımı ise $6 = 2 \cdot 3 = ac$'dir. Orta terim ayrıldıktan sonra gruplandırma işi bitirir:
$$ 2x^2 + 6x + x + 3 = 2x(x + 3) + (x + 3) = (x + 3)(2x + 1). $$

::: definition def:fac-split (Orta terimi ayırma)
**Orta terimi ayırma**, $ax^2 + bx + c$ ifadesini üç adımda çarpanlarına ayıran yöntemdir. Önce $m + n = b$ ve $mn = ac$ olan iki sayı bulun: $m$ ve $n$. Sonra $bx$'i $mx + nx$ olarak yazın. Sonra $ax^2 + mx + nx + c$ ifadesini gruplandırarak çarpanlarına ayırın.
:::

$a = 1$ olduğunda yöntem Kısım 2'deki kuraldır: $m + n = b$ ve $mn = c$ olmalıdır. Birçok kitap buna, $ac$ çarpımından dolayı *ac yöntemi* der. @fig:fac-split-grid ayırmayı, Bölüm 3'teki gibi dört hücreli bir ızgara olarak gösteriyor.

::: figure fig:fac-split-grid {fig=s15-fac-split-grid width=0.75}
$7x = 9x - 2x$ ayırmasından sonra $6x^2 + 7x - 3$ polinomunun ızgarası. $6x^2$, $9x$, $-2x$ ve $-3$ hücreleri iki satırlı ve iki sütunlu bir ızgarayı doldurur. Satırların ve sütunların ortak çarpanları, $3x$, $-1$ ve $2x$, $3$, $3x - 1$ ve $2x + 3$ kenarlarını verir.
:::

::: example ex:fac-split
$6x^2 + 7x - 3$ ifadesini çarpanlarına ayırın.

Adım 1. $ac = 6 \cdot (-3) = -18$. Çarpımı $-18$ ve toplamı 7 olan bir çift gerekir. $(18, -1)$, $(9, -2)$, $(6, -3)$ çiftlerinin toplamları 17, 7 ve 3'tür. Demek ki $m = 9$ ve $n = -2$.

Adım 2. $6x^2 + 7x - 3 = 6x^2 + 9x - 2x - 3$.

Adım 3. $6x^2 + 9x - 2x - 3 = 3x(2x + 3) - (2x + 3) = (2x + 3)(3x - 1)$.

Kontrol: $(2x + 3)(3x - 1) = 6x^2 - 2x + 9x - 3 = 6x^2 + 7x - 3$.
:::

$m$ ve $n$'nin sırası önemli değildir. $6x^2 - 2x + 9x - 3$ ile $2x(3x - 1) + 3(3x - 1) = (3x - 1)(2x + 3)$ buluruz, aynı çarpım.

## Yöntem neden işe yarar

İki soru kalıyor. Ayırmadan sonra gruplandırma her zaman başarılı olur mu? Tam sayılarla bir çarpanlara ayırma varsa, $m$ ve $n$ için yapılan arama her zaman bir çift bulur mu? İki sorunun cevabı da evet.

::: proposition prop:fac-split
$a \ne 0$ olsun ve $m + n = b$, $mn = ac$ olsun. O zaman
$$ a\left(ax^2 + bx + c\right) = (ax + m)(ax + n). $$
:::

::: proof
| Adım | Gerekçe |
|---|---|
| $a\left(ax^2 + bx + c\right) = a^2x^2 + abx + ac$ | dağılma özelliği |
| $= a^2x^2 + (m + n)ax + mn$ | $b = m + n$ ve $ac = mn$ |
| $= a^2x^2 + max + nax + mn$ | dağılma özelliği |
| $= (ax + m)(ax + n)$ | çarpımın açılımı |
:::

Demek ki $ax^2 + bx + c = \frac{1}{a}(ax + m)(ax + n)$. @ex:fac-split örneğinde $6\left(6x^2 + 7x - 3\right) = (6x + 9)(6x - 2) = 3(2x + 3) \cdot 2(3x - 1)$ olur ve $3 \cdot 2 = 6$ çarpanı sadeleşir. Gruplandırma aynı sadeleştirmeyi adım adım yapar.

::: proposition prop:fac-split-converse
$p$, $q$, $r$ ve $s$ tam sayılarıyla $ax^2 + bx + c = (px + q)(rx + s)$ olsun. O zaman $m = ps$ ve $n = qr$ tam sayıları için $m + n = b$ ve $mn = ac$ olur.
:::

::: proof
Açılım $(px + q)(rx + s) = prx^2 + (ps + qr)x + qs$ biçimindedir. Yani her $x$ için $ax^2 + bx + c = prx^2 + (ps + qr)x + qs$ olur. $x = 0$ için değerler $c = qs$ verir. $x = 1$ ve $x = -1$ için değerler $a + b = pr + (ps + qr)$ ve $a - b = pr - (ps + qr)$ verir. Bu iki eşitliği toplayın ve 2'ye bölün: $a = pr$. Sonra $b = ps + qr$. Böylece $m + n = ps + qr = b$ ve $mn = ps \cdot qr = (pr)(qs) = ac$ olur.
:::

Demek ki $ax^2 + bx + c$ tam sayılarla çarpanlarına ayrılıyorsa, çarpımı $ac$ olan sonlu sayıdaki çift arasında bir $m$, $n$ çifti vardır. Listedeki hiçbir çiftin toplamı $b$ değilse, üç terimli tam sayılarla çarpanlarına ayrılmaz.

::: example ex:fac-split-two
(a) $2x^2 - 5x - 12$. Burada $ac = -24$ ve $-8$, $3$ çiftinin toplamı $-5$'tir. Yani $2x^2 - 8x + 3x - 12 = 2x(x - 4) + 3(x - 4) = (x - 4)(2x + 3)$.

(b) $4x^2 - 4x - 15$. Burada $ac = -60$ ve $-10$, $6$ çiftinin toplamı $-4$'tür. Yani $4x^2 - 10x + 6x - 15 = 2x(2x - 5) + 3(2x - 5) = (2x - 5)(2x + 3)$.

(c) $3x^2 + 4x + 2$. Burada $ac = 6$ ve $(1, 6)$, $(2, 3)$ pozitif çiftlerinin toplamları 7 ve 5'tir. Hiçbir çiftin toplamı 4 değildir, bu yüzden @prop:fac-split-converse gereğince üç terimli tam sayılarla çarpanlarına ayrılmaz.
:::

::: pitfall pit:fac-split-ac
Çiftin çarpımı $c$ değil, $ac$ olmalıdır. $2x^2 + 7x + 3$ için çarpımı $c = 3$ olan çiftler $1$, $3$ ve $-1$, $-3$'tür ve hiçbirinin toplamı 7 değildir. Doğru çarpım $ac = 6$'dır ve çift $1$, $6$'dır.
:::

## Tahmin ve kontrol

Küçük katsayılarda $(px + q)(rx + s)$ parantezlerini doğrudan tahmin de edebilirsiniz. $pr$ çarpımı $a$, $qs$ çarpımı $c$ olmalıdır. Seçenekleri tek tek deneyin ve her seferinde $(ps + qr)x$ orta terimini hesaplayın. $3x^2 + 10x + 8$ için: $(3x + q)(x + s)$ ve $qs = 8$ ile, $q = 4$, $s = 2$ seçimi $6x + 4x = 10x$ orta terimini verir. Yani $3x^2 + 10x + 8 = (3x + 4)(x + 2)$. $a$ ve $c$'nin bölenleri azsa bu yol hızlıdır, çoksa orta terimi ayırma daha güvenlidir.

::: check chk:fac-leading
1. $2x^2 + 11x + 5$ ve $3x^2 - 10x + 8$ ifadelerini orta terimi ayırarak çarpanlarına ayırın.
2. $6x^2 + x - 2$ ifadesini çarpanlarına ayırın.
3. $-2x^2 + 8x + 10$ ifadesini çarpanlarına ayırın.
4. $2x^2 + 3x + 4$ ifadesinin tam sayılarla çarpanlarına ayrılmadığını gösterin.
:::
