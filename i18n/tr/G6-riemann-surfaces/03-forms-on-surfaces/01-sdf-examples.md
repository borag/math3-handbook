---
title: "Dört diferansiyel"
source: content/G6-riemann-surfaces/03-forms-on-surfaces/01-sdf-examples.md
source_hash: "ece699d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yol boyunca alınan $\int f(z) \, dz$ integrali bir değişken değiştirmede değişir. $z = T(w)$ ise $f(z) \, dz = f(T(w)) \, T'(w) \, dw$ olur. Demek ki bir yüzey üzerinde integrali alınacak nesne bir fonksiyon değil, her haritada bir $f(z) \, dz$ ifadesidir ve haritalar arasında bu değişken değiştirme kuralı geçerlidir. Bu kısım, genel tanımdan önce böyle dört nesneyi hesaplar.

## Kural

Bu kısımda bir $X$ Riemann yüzeyi üzerindeki bir diferansiyel, bir atlasın her $z$ haritasında, $f$ meromorf olmak üzere bir $f(z) \, dz$ ifadesi veren bir kuraldır. İfadeler iki $z$ ve $w$ haritasının kesişiminde uyuşmalıdır; burada
$$ f(z) \, dz = g(w) \, dw \quad \text{şu demektir:} \quad g(w) = f(z(w)) \, \frac{dz}{dw} . $$ {#eq:sdf-substitution}
Kısım 3.3 bunu G4'ün formlarıyla kesinleştirir. $dz/dw$ çarpanı holomorftur ve sıfırı yoktur, çünkü geçiş dönüşümlerinin türevi sıfırdan farklıdır. Demek ki $f$ ve $g$'nin her noktada mertebesi aynıdır ve bir diferansiyelin sıfırlarından ve kutuplarından söz etmek anlamlıdır.

## Simit ve küre

$\Lambda \subset \mathbb{C}$ bir kafes olsun. $\mathbb{C}/\Lambda$'nın haritaları bölüm dönüşümünün yerel tersleridir ve bunların ikisinin farkı, kesişimin her bağlantılı parçası üzerinde sabit bir $\lambda \in \Lambda$'dır (@ex:rsurf-torus). $d(z + \lambda) = dz$ olduğundan $dz$ ifadesi bu haritaların hepsinde aynıdır.

::: proposition prop:sdf-torus-dz (Bir simit üzerindeki $dz$ diferansiyeli) {lean="none: this library has only the lattice, not the torus as a complex manifold"}
$\mathbb{C}$ üzerindeki $dz$ diferansiyeli $\mathbb{C}/\Lambda$ üzerinde sıfırı ve kutbu olmayan bir diferansiyele iner. $\mathbb{C}/\Lambda$ üzerinde kutbu olmayan her diferansiyel, bir $c \in \mathbb{C}$ sabiti için $c \, dz$'dir.
:::

::: proof
Birinci iddia yukarıdaki gözlemdir. $\omega$, kutbu olmayan bir diferansiyel olsun. Simidin haritalarında $\omega = f \, dz$'dir ve $dz/dw = 1$ ile @eq:sdf-substitution, $f$ fonksiyonlarının kesişimlerde uyuştuğunu söyler. Demek ki $f$, $\mathbb{C}/\Lambda$ üzerinde holomorf bir fonksiyondur ve @thm:rsurf-compact-constant gereğince sabittir.
:::

Küre üzerinde aynı ifade başka türlü davranır.

::: proposition prop:sdf-sphere-dz (Küre üzerindeki $dz$ diferansiyeli)
$\mathbb{C}$ üzerindeki $dz$ diferansiyeli $\mathbb{P}^1$ üzerinde bir diferansiyele genişler. $\infty$'daki $w = 1/z$ haritasında bu diferansiyel şudur:
$$ dz = - \frac{dw}{w^2} , $$ {#eq:sdf-sphere-dz}
dolayısıyla sıfırı yoktur ve biricik kutbu $\infty$'daki çift katlı kutuptur (@fig:sdf-sphere-pole). $\mathbb{P}^1$ üzerinde kutbu olmayan biricik diferansiyel $0$'dır.
:::

::: proof
$z = 1/w$'den $dz/dw = -1/w^2$ elde ederiz; bu, @eq:sdf-sphere-dz eşitliğidir. $f(z) \, dz$'nin $\mathbb{P}^1$ üzerinde kutbu olmasın. O zaman $f$ bir tam fonksiyondur ve $-f(1/w)/w^2$, $w = 0$ yakınında holomorftur. Demek ki $0$ yakınında $|f(1/w)| \le C |w|^2$, yani büyük $|z|$ için $|f(z)| \le C/|z|^2$ olur. Liouville teoremi (@thm:cif-liouville) gereğince $f$ sabittir ve bu sabit $0$'dır.
:::

::: lean prop:sdf-sphere-dz
:::

::: figure fig:sdf-sphere-pole {fig=g6-sdf-sphere-pole width=0.85}
$\infty$ yakınında $dz$ diferansiyeli. Her noktada ok, $dz$'nin üzerinde gerçek pozitif değerler aldığı $v$ yönüdür. (a) $z$ haritasında bütün oklar paraleldir. (b) $w = 1/z$ haritasında $w = r e^{i\theta}$ noktasındaki okun açısı $2\theta + \pi$'dir, bu yüzden ok, $w = 0$ çevresindeki bir çember boyunca iki kez döner.
:::

## y² = x⁵ − 1 üzerinde iki diferansiyel

$X$, Kısım 1.7'nin, $x = \infty$'un üzerinde tek bir $\infty$ noktası olan kompakt $y^2 = x^5 - 1$ yüzeyi olsun. $X$ üzerinde $x$ ve $y$ fonksiyonları meromorftur ve $2 y \, dy = 5 x^4 \, dx$'tir.

::: example ex:sdf-genus-two ($dx/y$ ve $x \, dx/y$)
$y \neq 0$ olan bir noktada $x$ fonksiyonu bir haritadır, bu yüzden $dx/y$'nin orada kutbu da sıfırı da yoktur. $x^5 - 1$'in bir $a$ kökünde, @eq:rsurf-branch-chart gereğince $y$ fonksiyonu $(a, 0)$ yakınında bir haritadır ve $dx/y = 2 \, dy/(5 x^4)$'tür. Burada $x$, $a \neq 0$'a yakındır, dolayısıyla yine kutup da sıfır da yoktur. $dx/y$'nin $y$ paydası $(a, 0)$'da sıfır olur, ama $dx$ de orada sıfır olur.

$\infty$'da, $x = 1/u$, $y = v/u^3$ ve $v^2 = u - u^6$ olmak üzere, @eq:rsurf-second-chart ile verilen $v$ haritasını kullanın. O zaman $dx = -du/u^2$ ve $2 v \, dv = (1 - 6 u^5) \, du$ olur, dolayısıyla
$$ \frac{dx}{y} = - \frac{u \, du}{v} = - \frac{2 u \, dv}{1 - 6 u^5} , \qquad \frac{x \, dx}{y} = - \frac{du}{v} = - \frac{2 \, dv}{1 - 6 u^5} . $$ {#eq:sdf-genus-two-infinity}
$u = v^2 + \cdots$ olduğundan birincisinin $\infty$'da çift katlı bir sıfırı vardır, ikincisinin ise orada ne sıfırı ne kutbu vardır. Demek ki iki diferansiyelin de $X$ üzerinde kutbu yoktur. $dx/y$'nin biricik sıfırı $\infty$'daki çift katlı sıfırdır. $x \, dx/y$'nin sıfırları $x = 0$'dadır: ikisi de basit olan $(0, i)$ ve $(0, -i)$ noktaları (@fig:sdf-zeros-poles).
:::

::: figure fig:sdf-zeros-poles {fig=g6-sdf-zeros-poles width=0.9}
$x$-küresinin üzerinde $y^2 = x^5 - 1$ yüzeyi; küre düz çizilmiştir ve $\infty$ sağdadır. Çarpılar, iki yaprağın buluştuğu yerler olan, $x^5 - 1$'in beş köküdür. (a) $dx/y$'nin, $\infty$'un üzerindeki tek noktada, çift katlı tek bir sıfırı vardır. (b) $x \, dx/y$'nin iki basit sıfırı, $x = 0$'ın üzerindeki $(0, \pm i)$ noktaları vardır. İkisinin de kutbu yoktur.
:::

$c_0 \, dx/y + c_1 x \, dx/y = 0$ ise sonsuz sayıda noktada $c_0 + c_1 x = 0$ olur, dolayısıyla $c_0 = c_1 = 0$'dır. Demek ki cinsi $0$, $1$ ve $2$ olan yüzeyler üzerinde kutbu olmayan $0$, $1$ ve $2$ bağımsız diferansiyel bulduk.

::: check chk:sdf-examples
1. $\mathbb{P}^1$ üzerindeki $z \, dz$ ve $dz/z$'yi $w = 1/z$ haritasında yazın ve sıfırlarını ve kutuplarını bulun.
2. $y^2 = x^5 - 1$ üzerinde $x^2 \, dx/y$'nin sıfırlarını ve kutuplarını bulun.
3. $\Lambda' = 2 \Lambda$ olsun. $F \colon \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$, $[z] \mapsto [2z]$ dönüşümü biholomorftur. $z' = 2z$ değişken değiştirmesi $dz'$'den $\mathbb{C}/\Lambda$ üzerinde hangi diferansiyeli yapar?
:::
