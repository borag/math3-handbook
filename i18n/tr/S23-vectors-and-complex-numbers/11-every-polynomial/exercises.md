---
title: Alıştırmalar
source: content/S23-vectors-and-complex-numbers/11-every-polynomial/exercises.md
source_hash: "d9be992d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fta-degree {level=1}
Her polinomun derecesini, baş katsayısını ve sabit terimini bulun.

(a) $3z^4 - iz + 2$ (b) $(z - i)^3$ (c) $(1 + i)z^2 - (1 + i)z^2 + 5z - 1$ (d) $(2z + i)(iz - 1)$
:::

::: exercise exr:fta-is-root {level=1}
Sayının polinomun kökü olup olmadığına karar verin.

(a) $i$ ve $z^3 - z^2 + z - 1$ (b) $1 + i$ ve $z^2 - 2z + 2$ (c) $-1 + i$ ve $z^2 + 2z - 2$ (d) $2i$ ve $z^4 - 16$
:::

::: exercise exr:fta-factor {level=1}
Her polinomu birinci dereceden çarpanların çarpımı olarak yazın.

(a) $z^2 + 9$ (b) $z^2 - 4z + 5$ (c) $z^4 - 16$ (d) $z^3 + z^2 + z + 1$
:::

::: exercise exr:fta-conjugate-given {level=1}
$1 + 2i$ sayısı $z^3 - 3z^2 + 7z - 5$ polinomunun bir köküdür. Hesap yapmadan ikinci bir kökü söyleyin. Sonra köklerin toplamını kullanarak üçüncü kökü bulun.
:::

::: exercise exr:fta-sum-product {level=1}
Her polinomun köklerinin toplamını ve çarpımını bulun.

(a) $z^2 - (3 + i)z + 4$ (b) $2z^3 - 4z^2 + iz + 6$ (c) $z^5 - 1$
:::

::: exercise exr:fta-build-roots {level=2}
Baş katsayısı $1$ olan ve kökleri verilen sayılar olan bir polinom bulun ve çarpımı açın.

(a) $2$, $i$ ve $-i$ (b) $i$ ve $2 + i$ (c) en küçük derece, gerçek katsayılar ve $3i$ ile $1$ kökleri
:::

::: exercise exr:fta-multiplicity {level=2}
$1$'in $z^3 - 3z + 2$ polinomunun bir kökü olduğunu gösterin ve polinomu birinci dereceden çarpanların çarpımı olarak yazın. Her kökün katlılığını bulun ve köklerin katlılıklarıyla sayılan toplamının $0$ olduğunu kontrol edin.
:::

::: exercise exr:fta-real-sixth {level=2}
$x^6 - 1$ polinomunu, @cor:fta-real-factors sonucundaki gibi, birinci ve ikinci dereceden gerçek çarpanların çarpımı olarak yazın. Altıncı dereceden birim kökleri kullanın.
:::

::: exercise exr:fta-odd {level=2}
(a) Gerçek katsayılı, derecesi $4$ olan ve gerçek kökü bulunmayan bir polinom verin.

(b) Gerçek katsayılı, derecesi $5$ olan bir polinomun, katlılıklarıyla sayılınca $1$, $3$ ya da $5$ gerçek kökü olduğunu açıklayın.
:::

::: exercise exr:fta-symmetric {level=2}
$z_1, z_2, z_3$, $z^3 - 2z^2 + 3z - 4$ polinomunun kökleri olsun. $z_1 + z_2 + z_3$, $z_1 z_2 + z_1 z_3 + z_2 z_3$, $z_1 z_2 z_3$ ve $z_1^2 + z_2^2 + z_3^2$ değerlerini hesaplayın. Son cevap, köklerin hepsinin gerçek olmadığını neden gösterir?
:::

::: exercise exr:fta-two-circles {level=2}
$p(z) = z^2 + 2$ olsun. @lem:fta-small ve @lem:fta-large lemmalarını kullanarak $|z| = 1$ ve $|z| = 3$ çemberlerinin görüntülerinin dolanım sayılarını bulun. $p$'nin kökleriyle karşılaştırın.
:::

::: exercise exr:fta-unity-vieta {level=2}
$\omega = \cos\frac{2\pi}{5} + i\sin\frac{2\pi}{5}$ olsun. @thm:fta-vieta teoremini $z^5 - 1$ için kullanarak, birbirinden farklı iki beşinci dereceden birim kökün çarpımlarının toplamı olan $\sum_{0 \le j < k \le 4} \omega^j \omega^k$ değerini hesaplayın.
:::

::: exercise exr:fta-diagonals {level=3}
$n \ge 2$ olsun ve $1, \omega, \dots, \omega^{n - 1}$, $n$. dereceden birim kökler, yani birim çembere çizilmiş düzgün bir çokgenin köşeleri olsun. $1$ köşesinin diğer $n - 1$ köşeye uzaklıklarının çarpımının $n$ olduğunu ispatlayın:
$$ |1 - \omega|\,|1 - \omega^2| \cdots |1 - \omega^{n - 1}| = n. $$
:::

::: exercise exr:fta-equal {level=3}
$p$ ve $q$, derecesi en çok $n$ olan polinomlar olsun ve birbirinden farklı $n + 1$ karmaşık sayı $c$ için $p(c) = q(c)$ olsun. $p$ ve $q$'nun katsayılarının aynı olduğunu ispatlayın.
:::

::: exercise exr:fta-root-bound {level=3}
$p$'nin derecesi $n \ge 1$ olsun ve $M = |a_0| + \dots + |a_{n - 1}|$ olsun. $p$'nin her $c$ kökü için $|c| \le \max\left(1, \frac{M}{|a_n|}\right)$ olduğunu ispatlayın. Bunu $z^3 - z + 1$ için uygulayın ve köklerle karşılaştırın.
:::

::: exercise exr:fta-cubes {level=3}
$z_1, z_2, z_3$, $z^3 - z + 1$ polinomunun kökleri olsun. Kökleri bulmadan $z_1^3 + z_2^3 + z_3^3$ ve $\frac{1}{z_1} + \frac{1}{z_2} + \frac{1}{z_3}$ değerlerini hesaplayın.
:::

::: exercise exr:fta-real-roots-pair {level=3}
$p$ gerçek katsayılı bir polinom olsun ve $c$, $p$'nin gerçek olmayan, katlılığı $2$ olan bir kökü olsun. $p$'nin derecesinin en az $4$ olduğunu ve $(z^2 - 2\operatorname{Re} c\; z + |c|^2)^2$ ifadesinin $p$'nin bir çarpanı olduğunu ispatlayın.
:::

::: exercise exr:fta-min-modulus {level=4 source=fefferman1967}
Bu alıştırma, d'Alembert ve Argand'a uzanan, @thm:fta-fundamental için başka bir ispatın fikrini verir. $p$'nin derecesi $n \ge 1$ olsun ve $p(c) \ne 0$ olsun. $|p(z)| < |p(c)|$ olacak şekilde bir $z$ sayısı bulunduğunu ispatlayın. Demek ki $|p|$ en küçük değerini yalnızca bir kökte alabilir.
:::

::: exercise exr:fta-real-enough {level=4 source=fine1997}
Karmaşık katsayılı bir $p$ polinomu için $\overline{p}$, katsayıları $p$'nin katsayılarının eşleniği olan polinom olsun. $p\,\overline{p}$ polinomunun gerçek katsayılı olduğunu ispatlayın. Şunu çıkarın: derecesi en az $1$ olan her gerçek katsayılı polinomun bir karmaşık kökü varsa, derecesi en az $1$ olan her karmaşık katsayılı polinomun da bir karmaşık kökü vardır.
:::

## Konuşalım

1. Bir arkadaşınız şöyle diyor: “$z^2 = i$ denklemi için yeni bir sayı gerekir, tıpkı $x^2 = -1$ için $i$'nin gerektiği gibi.” Cebirin temel teoremi buna ne cevap verir?
2. Teorem bir kökün var olduğunu söyler ama ona bir formül vermez. Bu türden bir önerme yararlı mıdır? $z^5 + z + 1$ polinomunun köklerini dört basamağa kadar nasıl bulurdunuz?
3. @fig:fta-leash içindeki tasmalı köpeği bir arkadaşınıza açıklayın. Köpek ağacı neden geçemez?
4. Proje: bir bilgisayarla $|z| = r$ çemberlerinin $z^4 - 2z + 2$ altındaki görüntülerini birçok $r$ değeri için çizin. Hangi $r$ değerlerinde dolanım sayısı değişir ve köklerin modülleri nedir?
