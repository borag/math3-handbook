---
title: "3 üssü"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/07-cyfd-exponent-three.md
source_hash: "68d47778"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$3$ üssü için teoremin tamamını, iki durumla birlikte, ispatlayabiliriz. İspat, $\omega = \zeta_3$ ve $\lambda = 1 - \omega$ olmak üzere $\mathbb{Z}[\omega]$ halkasında bir sonsuz iniştir. Öteki üslerin ikinci durumu için de bir modeldir.

## Halka ve küpleri

$\mathbb{Z}[\omega]$ halkasında tek türlü çarpanlama geçerlidir (@prop:cyfd-euclidean) ve birimleri $\pm1, \pm\omega, \pm\omega^2$'dir. @lem:cyfd-lambda gereğince $\lambda$ elemanı, kalan sınıfı cismi $\mathbb{F}_3$ olan bir asaldır ve $\lambda^2$ bir birim ile $3$'ün çarpımıdır. $x \neq 0$ için $v(x)$, $\lambda$'nın $x$'teki üssü olsun. Demek ki $v(3) = 2$ ve $v(9) = 4$'tür ve her $n \neq 0$ tam sayısı için $v(n)$ çift sayıdır.

::: lemma lem:cyfd-cubes (9 modülünde küpler)
$\mathbb{Z}[\omega]$'da $\lambda \nmid x$ ise $x^3 \equiv 1$ ya da $x^3 \equiv -1 \pmod 9$ olur.
:::

::: proof
Kalan sınıfı cisminin sınıfları $0, 1, -1$'dir, dolayısıyla $x \equiv \pm1 \pmod\lambda$ olur. $x$ yerine $-x$ koyabiliriz, dolayısıyla $x = 1 + \lambda t$ olsun. O zaman $x - \omega = \lambda(t + 1)$ olur ve $1 + \omega = -\omega^2$ olduğundan $x - \omega^2 = \lambda t + (1 - \omega)(1 + \omega) = \lambda(t - \omega^2)$ olur. Demek ki şu geçerlidir:
$$ x^3 - 1 = (x - 1)(x - \omega)(x - \omega^2) = \lambda^3 \, t(t + 1)(t - \omega^2) . $$
$\lambda$ modülünde son üç çarpan $t$, $t + 1$ ve $t - 1$'dir ve bunlardan biri $0$'dır. Demek ki $\lambda^4$, $x^3 - 1$'i böler.
:::

::: lean lem:cyfd-cubes
:::

::: lemma lem:cyfd-unit-three (3 modülünde birimler)
$\mathbb{Z}[\omega]$'nın bir $u$ birimi $3$ modülünde $1$'e ya da $-1$'e denkse $u = 1$ ya da $u = -1$ olur.
:::

::: proof
$\omega - 1 = -\lambda$ ve $\omega^2 - 1 = -\lambda(1 + \omega)$'dır ve ikisi için de $v = 1$'dir. $\omega + 1 = -\omega^2$ ve $\omega^2 + 1 = -\omega$ sayıları birimdir. Bunların hiçbiri $3$'e bölünmez. Aynısı $-\omega$ ve $-\omega^2$ için de doğrudur.
:::

::: lean lem:cyfd-unit-three
:::

## Teorem

İniş denklemi değiştirir. $x^3 + y^3 = z^3$ ile başlasak bile bir sonraki denklemin sağında bir birim vardır. Demek ki teoremi bütün birimler için birlikte ispatlıyoruz. @fig:cyfd-descent ispatın yinelediği adımı gösterir.

::: theorem thm:cyfd-three (3 üssü) {lean="none: this library has the statement only for integers, not for the Eisenstein integers"}
$u$, $\mathbb{Z}[\omega]$'nın bir birimi olsun. O zaman $x^3 + y^3 = uz^3$ denkleminin $\mathbb{Z}[\omega]$'da $xyz \neq 0$ olan hiçbir çözümü yoktur. Özel olarak, $x^3 + y^3 = z^3$ ve $xyz \neq 0$ olan hiçbir $x, y, z$ tam sayısı yoktur.
:::

::: proof
$xyz \neq 0$ olan bir çözüm olduğunu varsayın. Bir asal eleman $x, y, z$ sayılarından ikisini bölüyorsa küpü üçüncü terimi böler ve kendisi üçüncü sayıyı böler. $x$, $y$, $z$'yi ona böleriz. Sonlu sayıda adımdan sonra üç sayı ikişer ikişer aralarında asaldır. Demek ki $\lambda$ bunlardan en çok birini böler ve üç durum vardır.

*Durum A: $\lambda \nmid xyz$.* @lem:cyfd-cubes gereğince $9$ modülünde denklem $\pm1 \pm 1 \equiv \pm u$'dur. Sol taraf $0$ ya da $\pm2$'dir. $0$ ise $9$ bir birimi böler, bu yanlıştır. $\pm2$ ise $9$, $2 - u$'yu ya da $2 + u$'yu böler. Bu sayılar $0$ değildir ve normları en çok $(2 + 1)^2 = 9$'dur. Ama $\operatorname{N}(9) = 81$'dir. Demek ki durum A olanaksızdır.

*Durum B: $\lambda \mid z$.* Aynı türden başka bir $x_1^3 + y_1^3 = u_1z_1^3$ çözümü olduğunu gösteriyoruz; sayıları ikişer ikişer aralarında asaldır, $\lambda \nmid x_1y_1$ ve $v(z_1) = v(z) - 1$'dir. Ayrıca $\lambda \mid z_1$'dir. O zaman adımı sonsuza kadar yineleyebiliriz; bu olanaksızdır, çünkü $v(z), v(z_1), \dots$ pozitif tam sayıları sonsuza kadar azalamaz.

$9$ modülünde $x^3 + y^3$ sol tarafı $0$ ya da $\pm2$'dir. $\lambda$'ya bölünür, $2$ ise bölünmez. Demek ki $x^3 + y^3 \equiv 0 \pmod 9$ ve $3v(z) \geq 4$ olur. Demek ki $v(z) \geq 2$'dir. Şimdi çarpanlara ayırıyoruz:
$$ (x + y)(x + \omega y)(x + \omega^2 y) = uz^3 . $$
Üç çarpandan ikisinin farkı bir birim ile $\lambda y$'nin çarpımıdır, dolayısıyla onun için $v = 1$'dir. Üç çarpanın $v$ üslerinin toplamı $3v(z) \geq 6$'dır. Demek ki bir çarpan $\lambda^2$'ye bölünür ve o zaman öteki ikisi için tam olarak $v = 1$'dir. $y$ yerine $\omega y$ ya da $\omega^2 y$ koyarsak $y^3$ değişmez. Demek ki $\lambda^2$'nin $x + y$'yi böldüğünü varsayabiliriz ve o zaman $v(x + y) = 3v(z) - 2$ olur.

$\lambda$ ile ilişkili olmayan ve çarpanlardan ikisini bölen bir asal, @lem:cyfd-coprime ispatındaki gibi, $\lambda y$'yi ve $\lambda x$'i böler. Demek ki $x$'i ve $y$'yi böler, bu yanlıştır. Dolayısıyla şu üç sayı
$$ \frac{x + y}{\lambda} , \quad \frac{x + \omega y}{\lambda} , \quad \frac{x + \omega^2 y}{\lambda} $$
ikişer ikişer aralarında asaldır ve çarpımları $u(z/\lambda)^3$'tür. Tek türlü çarpanlama gereğince her biri bir birim ile bir küpün çarpımıdır. Şöyle yazıyoruz:
$$ x + y = \varepsilon_1\lambda a^3 , \quad x + \omega y = \varepsilon_2\lambda b^3 , \quad x + \omega^2 y = \varepsilon_3\lambda c^3 . $$ {#eq:cyfd-three-factors}
Burada $a, b, c$ ikişer ikişer aralarında asaldır, $\lambda \nmid bc$ ve $3v(a) = 3v(z) - 3$'tür, dolayısıyla $v(a) = v(z) - 1 \geq 1$ olur. $1 + \omega + \omega^2 = 0$ olduğundan şu geçerlidir:
$$ (x + y) + \omega(x + \omega y) + \omega^2(x + \omega^2 y) = 0 . $$
@eq:cyfd-three-factors eşitliklerini yerine koyuyor ve $\varepsilon_2\omega\lambda$'ya bölüyoruz. Bu, şu eşitliği sağlayan $\varepsilon$ ve $u_1$ birimlerini verir:
$$ b^3 + \varepsilon c^3 = u_1 a^3 . $$ {#eq:cyfd-descent}
Sağ taraf $\lambda^3$'e, dolayısıyla $3$'e bölünür. @lem:cyfd-cubes gereğince $\pm1 \pm \varepsilon \equiv 0 \pmod 3$ olur. Demek ki @lem:cyfd-unit-three gereğince $\varepsilon = \pm1$ ve $\varepsilon = \varepsilon^3$ olur. Yeni çözüm $x_1 = b$, $y_1 = \varepsilon c$, $z_1 = a$'dır.

*Durum C: $\lambda \mid x$ ya da $\lambda \mid y$.* Denklem $x$ ve $y$'ye göre simetriktir, dolayısıyla $\lambda \mid x$ olsun. O zaman $\lambda \nmid yz$ ve $uz^3 = x^3 + y^3 \equiv y^3 \pmod{\lambda^3}$ olur. @lem:cyfd-cubes gereğince $\pm u \equiv \pm 1 \pmod 3$ olur, dolayısıyla $u = \pm1$ ve $u = u^3$'tür. Dolayısıyla $(uz)^3 + (-y)^3 = x^3$ olur. Bu, birimi $1$ olan, durum B türünden bir çözümdür. Demek ki durum C de olanaksızdır.
:::

::: figure fig:cyfd-descent {fig=t2-cyfd-descent width=0.95}
İnişin bir adımı. Üç çarpanda $\lambda$'nın üsleri $3v(z) - 2$, $1$ ve $1$'dir. Parçaların $b$, $c$ ve $a$ küpkökleri, $\lambda$'nın üssünün $1$ eksik olduğu yeni bir çözümdür.
:::

Adım, tek türlü çarpanlamayı iki kez kullanır: bir kez en büyük ortak bölenler için, bir kez de küpler için. Bütün birimleri bildiğimizi de kullanır.

::: example ex:cyfd-three-sharp (Kıl payı kaçanlar)
- $1^3 + 2^3 = 9$ eşitliğinde $v(9) = 4$'tür. Demek ki $x^3 + y^3$, $\lambda^4$'e bölünebilir, ama $4$, $3$'ün bir katı değildir. $1 + 2 = 3$, $1 + 2\omega$ ve $1 + 2\omega^2$ sayılarının üsleri, ispattaki gibi, $2$, $1$, $1$'dir.
- Birim olmayan bir $u$ tam sayısı için çözümler olabilir. Örneğin $1^3 + 1^3 = 2 \cdot 1^3$ ve $17^3 + 37^3 = 6 \cdot 21^3$'tür.
- $xyz = 0$ ile, $x = -y$, $z = 0$ gibi çözümler vardır. $\mathbb{Z}[\omega]$'da $1^3 + (-\omega)^3 = 0$ da vardır.
:::

Teorem, $x^3 + y^3 = 1$ eğrisinin rasyonel noktalarının yalnızca $(1, 0)$ ve $(0, 1)$ olduğunu söyler. Kısım 9 aynı eğrinin sonlu cisimler üzerindeki noktalarını sayar ve orada eğrinin birçok noktası vardır.

::: check chk:cyfd-exponent-three
1. $x = 1$, $y = 8$ için $v(x + y)$, $v(x + \omega y)$ ve $v(x + \omega^2 y)$'yi hesaplayın.
2. Yalnızca $x^3 + y^3 = z^3$ denklemini istiyorsak, teorem neden bir $u$ birimine izin vermelidir?
3. $x^3 + y^3 = 3z^3$ denkleminin $\mathbb{Z}[\omega]$'da $\lambda \nmid xyz$ olan hiçbir çözümü olmadığını gösterin.
:::
