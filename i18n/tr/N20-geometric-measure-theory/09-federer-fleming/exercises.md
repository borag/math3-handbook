---
title: Alıştırmalar
source: content/N20-geometric-measure-theory/09-federer-fleming/exercises.md
source_hash: "d77e3dbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S$ düzlemdeki birim çember, $D$ ise düzlemdeki kapalı birim disktir; ikisi de alışılmış yönlendirmeyi taşır. “Dolgu”, kompakt destekli ve sınırı verilen sınır olan bir integral akım demektir.

::: exercise exr:fefl-short {level=1}
$k \ge 1$ için $T_k = \sum_{j=1}^k [\![(0, \frac jk), (\frac1k, \frac jk)]\!]$ olsun.

1. $\mathbf{M}(T_k)$ ve $\mathbf{M}(\partial T_k)$ değerlerini hesaplayın.
2. Zayıf limit $T$'yi bulun. Bu limit hangi küme üzerinde yaşar ve $\vec{T}$ nedir?
3. $T$ doğrultulabilir midir? @thm:fefl-closure içindeki hangi sınır sağlanmaz?
:::

::: exercise exr:fefl-triangle {level=1}
$\Delta$, $\mathbb{R}^3$ uzayının $x_3 = 0$ düzleminde alanı $a$ olan bir üçgen olsun; $T$ de $\partial [\![\Delta]\!]$ için bir dolgu olsun.

1. $\mathbf{M}(T) \ge a$ olduğunu gösterin.
2. $\operatorname{supp} T$ düzlemin içinde değilse $\mathbf{M}(T) > a$ olduğunu gösterin. $T \llcorner x_3^2$ akımına bakın.
:::

::: exercise exr:fefl-segment {level=1}
$\mathbb{R}^n$ içinde $p \ne q$ olsun. $[\![p, q]\!]$ akımını kalibre eden bir kalibrasyon bulun. Sabit katsayılı hangi formlar bu özelliği taşır?
:::

::: exercise exr:fefl-polygon {level=1}
$P_k$, köşeleri $S$ üzerinde olan $k$ köşeli düzgün çokgen olsun ve $S$'nin yönlendirmesini taşısın. $\mathbf{F}_{\mathbb{Z}}([\![S]\!] - [\![P_k]\!]) \to 0$ olduğunu gösterin. Üst sınırı ve $\mathbf{M}([\![S]\!] - [\![P_k]\!])$ değerini $k = 6$ için hesaplayın.
:::

::: exercise exr:fefl-curve-grid {level=2}
$T$, düzlemde $a$'dan $b$'ye giden $\ell$ uzunluğunda bir eğri olsun ve kenarı $\varepsilon$ olan karelerden bir ızgara alın. @thm:fefl-deformation ifadesini $T$ için elle ispatlayın. Eğriyi uzunluğu en çok $\varepsilon$ olan parçalara bölün, her bölme noktasını ızgaranın en yakın bir köşesine taşıyın ve bu köşeleri ayrıtlar boyunca birleştirin. $\mathbf{M}(P)$, $\mathbf{M}(R)$ ve $\mathbf{M}(S)$ için $T = P + \partial R + S$ yazılışında açık sınırlar bulun.
:::

::: exercise exr:fefl-centers {level=2}
$u$, $[-\frac12, \frac12]^n$ küpünde düzgün dağılımlı olsun ve $\lambda = 2 \max_i |u_i|$ olsun. Bu, @eq:fefl-retraction içindeki $\lambda$ sayısının $m = n - 1$ için hâlidir.

1. $n = 2$ için $\frac1\lambda$ ifadesinin beklenen değerinin $2$ olduğunu gösterin.
2. $\lambda^{-(n-1)}$ ifadesinin beklenen değerinin $n$ olduğunu gösterin.
3. $\lambda^{-n}$ ifadesinin beklenen değeri nedir? Bu, $n$ boyutlu bir akımı küpün sınırına itmek hakkında ne söyler?
:::

::: exercise exr:fefl-dust {level=2}
$T_k$, $(\frac ik, \frac jk)$ noktalarında ($1 \le i, j \le k$) başlayan ve $e_1$ yönünde giden, uzunluğu $k^{-2}$ olan $k^2$ doğru parçasının toplamı olsun. $\mathbf{M}(T_k)$ ve $\mathbf{M}(\partial T_k)$ değerlerini hesaplayın ve zayıf limiti bulun. Bu neden @thm:fefl-closure ile çelişmez?
:::

::: exercise exr:fefl-annulus {level=2}
$S_1$ ve $S_2$, $\mathbb{R}^3$ uzayının $x_3 = 0$ düzleminde $0$ merkezli, yarıçapları $1$ ve $2$ olan çemberler olsun; her ikisi de saat yönünün tersine yönlendirilmiş olsun.

1. $[\![S_2]\!] - [\![S_1]\!]$ için en küçük kütleli dolguyu bulun ve bunun biricik olduğunu gösterin. Desteğinde bir delik vardır.
2. Aynısını $[\![S_2]\!] + [\![S_1]\!]$ için yapın.
:::

::: exercise exr:fefl-hull {level=2}
$T$, boyutu $m \ge 1$ olan kütleyi en küçükleyen bir akım olsun ve $C$, $\operatorname{supp} \partial T$ kümesinin dışbükey örtüsü olsun. $\operatorname{supp} T \not\subset C$ olduğunu varsayın.

1. Öyle bir $e$ birim vektörü ve öyle bir $a$ sayısı bulun ki $f(x) = \langle e, x \rangle - a$ fonksiyonu $C$ üzerinde en çok $0$ olsun ve $\lVert T \rVert(\{f > 0\}) > 0$ olsun.
2. $p(x) = x - \max(f(x), 0) \, e$ olsun. $\mathbf{M}(p_\# T)$ ile $\mathbf{M}(T)$ değerlerini karşılaştırın ve $\nabla^E f = 0$ eşitliğinin $E \cap \{f > 0\}$ üzerinde hemen her yerde sağlandığını gösterin.
3. $T$'nin $f$ ile dilimlerini kullanarak kütlesi daha küçük bir dolgu bulun. Bundan ne çıkar?
:::

::: exercise exr:fefl-catenoid {level=2 compute=true}
$c$'nin ve @eq:fefl-catenoid ile verilen alanın $h = 0.5, 1, 1.1, 1.2, 1.3$ için bir tablosunu yapın; burada $c$, $c \cosh \frac{h}{2c} = 1$ denkleminin büyük olan çözümüdür. Katenoit ile iki diskin alanlarının eşit olduğu uzaklığı ve bir çözümün var olduğu en büyük uzaklığı bulun.
:::

::: exercise exr:fefl-omega {level=2}
1. $\frac12 \Omega^2$ formunu $\mathbb{C}^2$ içinde ve $\mathbb{C}^3$ içinde hesaplayın. İkinci formun Öklid normunu bulun ve kokütleyle karşılaştırın.
2. Bu formun $\mathbb{C}^3$ içindeki değerini $\partial_{x_1}, \partial_{y_1}, \partial_{x_2}, \cos \alpha \, \partial_{y_2} + \sin \alpha \, \partial_{x_3}$ vektörlerinin gerdiği düzlem üzerinde hesaplayın.
:::

::: exercise exr:fefl-lines {level=2}
$D_1 = \{(z, 0) : |z| \le 1\}$ ve $D_2 = \{(0, w) : |w| \le 1\}$, $\mathbb{C}^2$ içinde doğal yönlendirmeleriyle alınsın. $[\![D_1]\!] + [\![D_2]\!]$ ve $[\![D_1]\!] - [\![D_2]\!]$ akımlarının kütleyi en küçüklediğini gösterin. Destek, $0$ yakınında bir yüzey midir?
:::

::: exercise exr:fefl-code {level=2 compute=true}
$c$, kenarı $2$ olan bir küpün bir köşede buluşan üç yüzünün toplamı olsun; yüzler küpün sınırındaki yönlendirmelerini taşısın. $c + Dy$ ifadesinin en küçük kütlesini programla hesaplayın. Sonra bu değeri üç izdüşümle elle ispatlayın.
:::

::: exercise exr:fefl-unimodular {level=2}
$D$, elemanları $0$, $1$ ve $-1$ olan ve her satırında en çok bir tane $1$ ve en çok bir tane $-1$ bulunan bir matris olsun. $D$'nin tümüyle unimodüler olduğunu gösterin. Bu durumda her tekil olmayan kare $A$ bloğu ve tam sayılardan oluşan her $b$ için $Ax = b$ sisteminin tam sayılardan oluşan bir çözümü olduğunu gösterin.
:::

::: exercise exr:fefl-closure-one {level=3}
@thm:fefl-closure ifadesini $m = 1$ için eğrilerle ve dilim kullanmadan ispatlayın.

1. Boyutu $1$ olan ve katlılıkları tam sayı olan bir $P$ ızgara zincirinin, en çok $\frac12 \mathbf{M}(\partial P)$ tane yolun ve kapalı yolların toplamı olduğunu gösterin. Bütün uzunlukların toplamı $\mathbf{M}(P)$ olmalıdır.
2. @thm:fefl-deformation yardımıyla $T_j$ yerine ızgara zincirleri koyun. $j$ numaralı zincirin kapalı yollarını azalan uzunluğa göre numaralandırın ve Arzelà ile Ascoli'nin teoremiyle (@thm:asc-arzela-ascoli) her yolun limitlerini alın.
3. İlk $N$ kapalı yoldan sonra gelen kapalı yolların bir $\omega$ formuna katkısının $N \to \infty$ için, $j$'ye göre düzgün olarak, $0$'a gittiğini gösterin.
:::

::: exercise exr:fefl-two-fillings {level=3}
$h > 0$ için $S_h$, @ex:fefl-circles içindeki zıt yönlendirmeli devir olsun.

1. $T$, $S_h$ için $\mathbf{M}(T) < 2\pi$ koşulunu sağlayan en küçük kütleli bir dolgu olsun. $\langle T, x_3, t \rangle \ne 0$ olduğunu hemen her $t \in (0, h)$ için gösterin.
2. $g(s) = \lVert T \rVert( \{ |x_3 - \frac h2| < s \} )$ olsun. @thm:fefl-isoperimetric yardımıyla $g(s) \ge \delta s^2$ eşitsizliğini $0 < s < \frac h2$ için gösterin; burada $\delta > 0$, $h$'ye ve $T$'ye bağlı olmayan bir sabittir.
3. İki diskin en küçük kütleye sahip olduğu en küçük bir $h$ bulunduğunu gösterin. Bu $h$ için $S_h$ devrinin en küçük kütleli iki farklı dolgusu olduğunu gösterin.
:::

::: exercise exr:fefl-lean {level=3 lean=true}
$A$, tam sayılardan oluşan, tümüyle unimodüler olan ve determinantı $0$'dan farklı olan bir kare matris olsun. $A^{-1}$ matrisinin bütün elemanlarının $0$, $1$ ya da $-1$ olduğunu Lean'de ispatlayın. `Matrix.IsTotallyUnimodular` kullanın.
:::

::: exercise exr:fefl-lagrangian {level=4 source=harveylawson1982}
$\mathbb{C}^m = \mathbb{R}^{2m}$ içinde $\phi$, $dz_1 \wedge \dots \wedge dz_m$ formunun gerçek kısmı olsun. $\phi$'nin bir kalibrasyon olduğunu gösterin. Yönlendirilmiş bir $m$-düzlem $V$ üzerindeki değerin ancak ve ancak, determinantı $1$ olan bir $U$ üniter matrisi için yönlendirmesiyle birlikte $V = U(\mathbb{R}^m)$ ise $1$ olduğunu gösterin.
:::

## Konuşalım

1. Bir sabun zarının, bir kâğıt modelin ve bir integral akımın sınırı aynı olabilir. Bunların her biri neyi alan olarak sayar?
2. Bir kalibrasyon, bir minimumu tek bir formla ispatlar. Akışlar, kesimler ya da fiyatlar için bu türden başka ispatları nerede gördünüz?
3. Gerçek sayıları bilgisayarda işlemek daha kolay olduğu hâlde, tam sayılar bir limitte neden yardımcı olur?

Proje: kenarı $3$ olan bir küpün ayrıtları üzerinde kapalı bir yol seçin. Programla bu yolun en iyi dolgusunu bulun, $w$ formunu yazdırın ve ikisini de çizin. Sonra yolun telden bir modelini sabunlu suya daldırın ve karşılaştırın.
