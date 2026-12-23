---
title: "Süreklilik yetmez"
source: content/N11-elliptic-equations/06-schauder-estimates/01-esc-opening.md
source_hash: "427e9b1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yolda bir logaritma

Bir boyutta, $f$ sürekli olmak üzere $-u'' = f$, $u \in C^2$ verir. Düzlemde denklem iki ikinci türevin toplamını verir ve farkları kötü davranabilir. $\Delta u$ sürekli olacak ve $\partial_{12} u$ sınırlı olmayacak biçimde bir fonksiyon arıyoruz.

$xy$ ile başlayın. Harmoniktir ve karışık türevi $1$'dir. Onu, $0$'da sonsuza giden, ama bunu $\Delta(xy \, g)$'nin fark etmeyeceği kadar yavaş yapan bir $g(r)$ fonksiyonuyla çarpın. Bir hesap (@exr:esc-product-laplacian) şunu verir:
$$ \Delta \big( xy \, g(r) \big) = xy \Big( g''(r) + \frac{5 g'(r)}{r} \Big) . $$ {#eq:esc-product-laplacian}
$g(r) = r^{-\beta}$ için parantezin büyüklüğü $r^{-\beta-2}$'dir ve bu fazla büyüktür. $r g'(r) \to 0$ ve $g(r) \to \infty$ olan bir fonksiyona ihtiyacımız var. Logaritma için $r g' = \pm 1$'dir ve onun bir kökü daha yavaştır.

::: proposition prop:esc-counterexample (Sürekli bir Laplasyen, sınırsız bir Hessian)
$B_{1/4} \subset \mathbb{R}^2$ diskinde $u(0) = 0$ ve $r > 0$ için $s = -\log r$ ile $u = xy \, \sqrt{s}$ olsun. O zaman $u$, $B_{1/4}$ üzerinde $C^1$ sınıfındandır ve $0$'ın dışında pürüzsüzdür. Laplasyeni, $B_{1/4}$ üzerinde, $0$'daki değeri $0$ olan sürekli bir fonksiyona genişler ve $u$, bu $f = -\Delta u$ fonksiyonuyla $-\Delta u = f$'nin bir zayıf çözümüdür. Ama $0$'da $\partial_{12} u \to +\infty$'dur.
:::

::: proof
$g(r) = s^{1/2}$ olsun. $s'(r) = -\frac1r$ olduğundan
$$ g' = -\frac{1}{2r} \, s^{-1/2} , \qquad g'' = \frac{1}{2r^2} \, s^{-1/2} - \frac{1}{4r^2} \, s^{-3/2} . $$
@eq:esc-product-laplacian ile
$$ f = -\Delta u = \frac{xy}{r^2} \Big( 2 s^{-1/2} + \frac14 \, s^{-3/2} \Big) . $$ {#eq:esc-counter-f}
Burada $\big| \frac{xy}{r^2} \big| \le \frac12$'dir ve $r \to 0$ için $s \to \infty$'dur. Demek ki $f \to 0$'dır. Karışık türev için $\partial_1 u = y g + x^2 y \, \frac{g'}{r}$'dir ve
$$ \partial_{12} u = g + r g' + x^2 y^2 \, \frac1r \Big( \frac{g'}{r} \Big)' = s^{1/2} - \frac12 \, s^{-1/2} + \frac{x^2 y^2}{r^4} \Big( s^{-1/2} - \frac14 \, s^{-3/2} \Big) . $$ {#eq:esc-counter-mixed}
$s^{1/2}$ dışındaki bütün terimler sınırlıdır, dolayısıyla $\partial_{12} u \to \infty$'dur.

Birinci türevler en çok $C r \, s^{1/2}$'dir ve $0$'a gider. Demek ki $\nabla u(0) = 0$ ile $u \in C^1(B_{1/4})$'tür. Bir $\varphi$ test fonksiyonu için $B_\varepsilon$'un dışında kısmi integrasyon uygulayın. Çember üzerindeki integral en çok $C \varepsilon \cdot \varepsilon (-\log \varepsilon)^{1/2} \to 0$'dır. Buradan $\int \nabla u \cdot \nabla \varphi \, dx = \int f \varphi \, dx$ çıkar.
:::

::: example ex:esc-counter-numbers (Yavaş ne kadar yavaştır?)
$x = y$ köşegeni üzerinde $\frac{xy}{r^2} = \frac12$'dir ve iki formül aşağıdaki değerleri verir.

| $r$ | $s = -\log r$ | $-\Delta u$ | $\partial_{12} u$ |
| --- | --- | --- | --- |
| $10^{-2}$ | $4.605$ | $0.479$ | $2.02$ |
| $10^{-6}$ | $13.82$ | $0.271$ | $3.65$ |
| $10^{-12}$ | $27.63$ | $0.191$ | $5.21$ |

Bir santimetreden bir atomun genişliğinin yüzde birine inerken ikinci türev $2.6$ katına çıkar. Hiçbir sayısal deney bu fonksiyona tekil demezdi. Ama “$D^2 u$, $\sup |f| + \sup |u|$'nun bir katıyla sınırlıdır” diyen bir teorem yanlıştır.
:::

Belki $u$ yanlış çözümdür de aynı denklemin başka bir çözümü daha iyidir? Hayır. İki zayıf çözümün farkı harmonik bir fonksiyondur ve harmonik fonksiyon pürüzsüzdür. Demek ki $C^2$ sınıfından *hiçbir* fonksiyon $0$'ın yakınında $-\Delta v = f$'yi çözmez (@exr:esc-no-solution).

## Yalnızca sürekli olan bir katsayı

Aynı fonksiyon, $f = 0$ olsa bile, sürekli katsayıların da yetmediğini gösterir.

::: example ex:esc-continuous-coefficient (Sağ tarafı 0 olan bir denklem)
$u$, @prop:esc-counterexample önermesinin fonksiyonu olsun. @eq:esc-counter-mixed gereğince $B_{1/4}$'te $\partial_{12} u > 0$'dır. Gerçekten de orada $s \ge \log 4 > 1.38$'dir, dolayısıyla $s^{1/2} - \frac12 s^{-1/2} \ge 0.75$'tir ve son parantez pozitiftir. Şunları koyun:
$$ \eta = \frac{f}{2 \, \partial_{12} u} , \qquad A = \begin{pmatrix} 1 & \eta \\ \eta & 1 \end{pmatrix} . $$
O zaman $\sum_{i,j} a_{ij} \, \partial_{ij} u = \Delta u + 2\eta \, \partial_{12} u = 0$'dır. @eq:esc-counter-f gereğince $|f| \le s^{-1/2} + \frac18 s^{-3/2} \le 0.93$'tür, dolayısıyla $|\eta| \le 0.93 / 1.5 < 0.63$'tür. $A$'nın özdeğerleri $1 \pm \eta$'dır, dolayısıyla $A$ düzgün eliptiktir. $0$'ın yakınında $|\eta| \le \frac{C}{s} = \frac{C}{|\log r|}$'dir, dolayısıyla $A$, $A(0) = I$ ile süreklidir. Demek ki $u$, $0$ dışındaki her noktada sürekli katsayılı homojen bir eliptik denklemi çözer ve $D^2 u$ sınırlı değildir.
:::

$\eta$ katsayısı $0$'ın yakınında yaklaşık $\frac{1}{|\log r|}$ kadar değişir ve bu, her $r^\gamma$ kuvvetinden daha yavaştır. Bir $\omega$ süreklilik modülü üzerindeki doğru koşul, $\int_0^1 \frac{\omega(r)}{r} \, dr$'nin sonlu olmasıdır. Bu, $\frac{1}{|\log r|}$ için sağlanmaz, her kuvvet için ise sağlanır. @exr:esc-dini bu koşulu ele alır. Kuvvetler neredeyse bütün uygulamalar için yeter ve daha fazlasını verirler: $D^2 u$'nun kuvveti $f$'ninkiyle *aynıdır*.

## Ne umulabilir

::: example ex:esc-gamma-zero (Küçük bir üssün bedeli)
Düzlemin kutupsal koordinatlarında $\Delta (r^m \sin 2\theta) = (m^2 - 4) \, r^{m-2} \sin 2\theta$'dır. Demek ki $\gamma > 0$ için
$$ u = \frac{r^{2+\gamma} \sin 2\theta}{\gamma (4 + \gamma)} \qquad \text{fonksiyonu şunu sağlar:} \qquad \Delta u = r^\gamma \sin 2\theta . $$ {#eq:esc-gamma-family}
Sağ tarafın birim diskteki büyüklüğü $1$'dir ve sağ taraf, $\gamma$ üssüyle Hölder süreklidir. İkinci türevler de $r^\gamma$ çarpı $\theta$'nın pürüzsüz bir fonksiyonu biçimindedir, dolayısıyla üsleri aynıdır. Ama küçük $\gamma$ için büyüklükleri yaklaşık $\frac{1}{2\gamma}$'dır. Böylece istediğimiz kestirimin sabiti $\gamma \to 0$ için sonsuza gider.

$\gamma \to 1$ için ikinci bir sınır vardır. $m = 3$ olan denklem zararsızdır, ama $r^3 \log r \, \sin 3\theta$'nın Laplasyeni $6 r \sin 3\theta$'dır. Bu bir Lipschitz fonksiyonudur ve $u$'nun ikinci türevlerinin büyüklüğü $r |\log r|$'dir, dolayısıyla Lipschitz değildirler. $1$ üssü dışarıda kalır.
:::

Demek ki teorem $0 < \gamma < 1$ için geçerli olmalı ve iki uçta da bozulmalıdır. Sabit, ölçekleri sayar: bir noktanın yakınında sonsuz sayıda $B_{2^{-k}}$ yuvarı vardır, her ölçek $2^{-k\gamma}$ büyüklüğünde bir hata ekler ve bu hataların toplamı yaklaşık $\frac1\gamma$'dır.

::: check chk:esc-opening
1. @prop:esc-counterexample önermesinin ispatında $g(r) = -\log r$ nerede başarısız olurdu?
2. $\mathbb{R}^3$ üzerinde, Laplasyeni sürekli ve bir ikinci türevi sınırsız olan bir fonksiyon verin.
3. @ex:esc-continuous-coefficient örneğinde $\eta$, $0$'da Hölder sürekli midir?
4. $g = \sqrt{-\log r}$ için $\partial_{11} (xy \, g)$'yi $y = 0$ ekseni üzerinde ve köşegen üzerinde hesaplayın. Sınırlı mıdır?
:::
