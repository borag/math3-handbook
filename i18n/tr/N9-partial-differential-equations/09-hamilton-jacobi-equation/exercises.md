---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/exercises.md
source_hash: "08a0465e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:phj-square-hamiltonian {level=1}
$u(x, 0) = g(x)$ ile $u_t + (u_x)^2 = 0$'ın karakteristiklerini ve $u$'nun onlar boyunca değerini bulun. Problemi $g(x) = x^2$ için çözün ve çözümü kontrol edin.
:::

::: exercise exr:phj-quartic {level=1}
$n = 1$ ve $H(p) = \frac{p^4}{4}$ olsun. $L$'yi bulun ve ikinci bir maksimumla $H$'nin geri geldiğini kontrol edin.
:::

::: exercise exr:phj-outside-disc {level=1}
Düzlemde $|x| > 1$ için, birim çember üzerinde $u = 0$ ile $|\nabla u| = 1$'i karakteristiklerle çözün. Kapalı $|x| \ge 1$ kümesi üzerinde $C^2$ sınıfından kaç çözüm vardır?
:::

::: exercise exr:phj-parabola-data {level=1}
$H(p) = \frac12 p^2$ ve $g(x) = x^2$ olsun. $g$ Lipschitz olmadığı hâlde, Hopf-Lax formülünün $u = \frac{x^2}{1 + 2t}$ verdiğini gösterin. Denklemi kontrol edin.
:::

::: exercise exr:phj-exponential {level=2}
$x$ ekseni yakınında $u(x, 0) = 1$ ile $u_x^2 + u_y^2 = u^2$'yi çözün. Kaç çözüm vardır? Sonucu $v = \log u$ ile açıklayın.
:::

::: exercise exr:phj-clairaut-plane {level=2}
$f \in C^2(\mathbb{R}^2)$ olsun ve $u = xu_x + yu_y + f(u_x, u_y)$'yi ele alın.

1. $u = ax + by + f(a, b)$ düzlemlerinin çözüm olduğunu gösterin.
2. $f(a, b) = -\frac12 (a^2 + b^2)$ için ve $f(a, b) = \sqrt{1 + a^2 + b^2}$ için zarflarını bulun.
:::

::: exercise exr:phj-smooth-duality {level=2}
Süperlineer olan ve bütün $p$'ler ile bütün $w \ne 0$'lar için $w \cdot D^2H(p)w > 0$'ı sağlayan $H \in C^2(\mathbb{R}^n)$ için @prop:phj-duality önermesini ikinci bir yolla ispatlayın. $DH$'nin, $\mathbb{R}^n$'nin $C^1$ bir $P$ tersi olan bir birebir örten dönüşümü olduğunu, $DL = P$ olduğunu ve 3. maddenin bundan çıktığını gösterin. $D^2L$ ile $D^2H$ arasında nasıl bir ilişki vardır?
:::

::: exercise exr:phj-ellipse {level=2}
$a > b > 0$ ile $\frac{x^2}{a^2} + \frac{y^2}{b^2} = 1$ elipsinin, içeri bakan normaller için, odak eğrisini bulun. İlk odak noktası nerede ve hangi uzaklıktadır? @fig:phj-opening ile karşılaştırın.
:::

::: exercise exr:phj-lipschitz-slope {level=2}
$u$ ve $u_1$, aynı $H$ ve $g$ ile $g_1$ Lipschitz verileri için Hopf-Lax çözümleri olsun.

1. $g \le g_1$ ise $u \le u_1$ olduğunu gösterin.
2. $H(p) = \frac12 |p|^2$ ve $g$'nin Lipschitz sabiti $K$ olsun. Her $y$ minimum noktasının $|x - y| \le Kt$'yi sağladığını gösterin. Küçük $\lambda > 0$ için $y$'yi $y + \lambda(x - y)$ ile karşılaştırın.
:::

::: exercise exr:phj-steps {level=3}
1. @eq:phj-steps ile, $u(x, t)$'nin, $y_m = x$ olmak üzere, $\sum_{k=1}^m \frac tm L\big( \frac{m}{t} (y_k - y_{k-1}) \big) + g(y_0)$'ın bütün $y_0, \dots, y_{m-1}$'ler üzerinden minimumu olduğunu gösterin.
2. Şimdi $n = 1$, dışbükey olmayan $L(q) = (q^2 - 1)^2$ ve $g(x) = 2|x|$ olsun. $u$'yu bu $L$ ile @eq:phj-hopf-lax aracılığıyla tanımlayın. $u(0, 1) = 1$ olduğunu, ama $\frac12$ uzunluğundaki iki adımın $0$ değerini verdiğini gösterin. İki adımın yolunu açıklayın.
:::

::: exercise exr:phj-stability {level=3}
$u$ ve $v$, aynı dışbükey ve süperlineer $H$ ile, $g$ ve $g_1$ Lipschitz verileri için Hopf-Lax çözümleri olsun. $\sup |u - v| \le \sup |g - g_1|$ olduğunu gösterin. Sonra, @thm:phj-unique teoreminin @eq:phj-cauchy problemini iyi konulmuş bir problem yaptığı verileri, bir çözüm sınıfını ve iki uzaklığı belirtin.
:::

::: exercise exr:phj-semiconcave-data {level=3}
$H$ dışbükey ve süperlineer, $g$ de Lipschitz ve $C$ sabitiyle yarı içbükey olsun. Her $t > 0$ için $u(\cdot, t)$'nin aynı $C$ sabitiyle yarı içbükey olduğunu ispatlayın.
:::

::: exercise exr:phj-oscillator {level=3}
$n = 1$ ve $H(p, x) = \frac12 (p^2 + x^2)$ olsun. @eq:phj-hamilton denklemlerini çözün ve $0 \le t < \frac\pi2$ için $u(x, 0) = 0$ ile $u_t + H(u_x, x) = 0$'ın çözümünü bulun. $t = \frac\pi2$'de ne olur?
:::

::: exercise exr:phj-many-solutions {level=3}
$u(x, 0) = 0$ ile $u_t + (u_x)^2 = 0$'ı ele alın.

1. Her $m > 0$ için, eğimleri $0$, $m$ ve $-m$ olan ve denklemi hemen her yerde çözen bir Lipschitz çözüm bulun.
2. Denklemi hemen her yerde çözen her Lipschitz çözümün $u \le 0$'ı sağladığını gösterin.
:::

::: exercise exr:phj-hamilton1828 {level=4 source=hamilton1828}
Hamilton'ın 1828 tarihli incelemesi bir aynadan çıkan ışınlarla başlar. $\nu$, bir $U \subseteq \mathbb{R}^3$ açık yuvarı üzerinde birim vektörlerden oluşan bir $C^1$ alanı, bir ışın ailesinin yönleri olsun.

1. Bir $V \in C^2(U)$ için $\nu = \nabla V$ olmasının ancak ve ancak $D\nu$ matrisi simetrikse mümkün olduğunu gösterin. O zaman $|\nabla V| = 1$ olduğunu ve $x$'ten $\nu(x)$ yönünde geçen doğruların karakteristikler olduğunu gösterin.
2. Bütün ışınlar bir $O$ noktasından çıksın ve pürüzsüz bir $S$ aynası onları yansıtsın. $V(x)$, $O$'dan $S$'ye, oradan $x$'e giden yolun uzunluğu olsun. $V$'nin $C^1$ sınıfından olduğu yerde $\nabla V$'nin, yansıyan ışının $x$'teki yönü olduğunu gösterin. Yansıma yasası, yansımadan önceki ve sonraki $e$ ve $e'$ yönleri için $e - e'$'nün $S$'ye normal olduğunu söyler.
3. İncelemenin başlangıcını okuyun. Hamilton bu sonucu nasıl ifade eder?
:::

::: exercise exr:phj-hopf1965 {level=4 source=hopf1965}
Hopf çözümleri düzlemlerden kurar. $H$ dışbükey ve süperlineer, $g$ dışbükey, Lipschitz ve $C^1$ sınıfından olsun; $G(p) = \sup_y (p \cdot y - g(y))$ olsun, bu $\infty$ olabilir.

1. $G(p) < \infty$ olan her $p$ için $p \cdot x - G(p) - tH(p)$'nin denklemi çözdüğünü kontrol edin.
2. Hopf-Lax çözümünün $u(x, t) = \max_p \big( p \cdot x - G(p) - tH(p) \big)$ olduğunu gösterin.
3. $g$ dışbükey ve Lipschitz ise sağ taraf her sürekli $H$ için anlamlıdır. Hopf'un makalesinde bunun hakkında ne ispatladığını bulun.
:::

::: exercise exr:phj-points {level=2 compute=true}
Birim kare üzerinde $(0.2, 0.3)$, $(0.8, 0.4)$, $(0.4, 0.9)$ noktalarından oluşan üç noktaya uzaklığı, $h = \frac{1}{20}, \frac{1}{40}, \frac{1}{80}, \frac{1}{160}$ için @alg:phj-sweeping ile hesaplayın. Kesin uzaklıkla karşılaştırın. Hata ve tur sayısı nasıl davranır? Hata nerede en büyüktür?
:::

::: exercise exr:phj-lean {level=2 lean=true}
Mathlib ile Lean'de, gerçek bir iç çarpım uzayındaki vektörler için $p \cdot q \le \frac12 |p|^2 + \frac12 |q|^2$ Young eşitsizliğini ispatlayın.
:::

## Konuşalım

- Açılıştaki yangın en kısa yolu izler. Işığın en hızlı yolu izlediği söylenir. Snell yasasını, ışının doğruyu geçtiği nokta üzerinden bir minimumla bulun.
- Bir arkadaşınız, denklemi hemen her noktada sağlayan iki çözümün eşit olması gerektiğini söylüyor. Neyin yanlış gittiğini tartışmak için @fig:phj-two-solutions içindeki resmi kullanın.
- Hopf-Lax formülünü, teslimat planlayan birine açıklayın: $g(y)$ bekleme süreli birçok $y$ deposu ve hız için bir maliyet.
- Proje: bir lambanın bir fincanda ya da bir yüzükte oluşturduğu parlak eğrinin fotoğrafını çekin. Paralel ışınlar için bir çemberin odak eğrisini hesaplayın ve karşılaştırın.
