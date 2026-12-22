---
title: Kutupsal biçim ve kökler
source: content/N5-complex-analysis/01-holomorphic/02-hol-polar.md
source_hash: "935096ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sıfırdan farklı bir $z$ karmaşık sayısının modülü $|z|$ ve birim çember üzerinde $z/|z|$ yönü vardır. N1, birim çemberin her noktasını bir açıyla tanımlar (@prop:elem-circle). Bir açı sayesinde karmaşık sayıların çarpımı bir resim kazanır: modüller çarpılır, açılar toplanır.

## Argüman

::: definition def:hol-argument (Argüman)
$z \neq 0$ olsun. Bir $\theta$ gerçek sayısı
$$ z = |z| (\cos\theta + i \sin\theta) $$ {#eq:hol-polar}
eşitliğini sağlıyorsa $\theta$, $z$'nin bir argümanıdır; bu kavrama **karmaşık sayının argümanı** (argument of a complex number) denir. $z$'nin bütün argümanlarının kümesini $\arg z$ ile yazarız. @eq:hol-polar biçimi $z$'nin kutupsal biçimidir.
:::

::: lean def:hol-argument
:::

@prop:elem-circle gereğince birim çemberin $z/|z|$ noktası, tek bir $\theta \in [0, 2\pi)$ için $\cos\theta + i \sin\theta$ olur. Sinüs ve kosinüsün periyodu $2\pi$'dir ve daha küçük bir periyotları yoktur. Bu yüzden $\arg z$ kümesi $\theta + 2\pi\mathbb{Z}$'dir. Yani argüman tek bir açı değil, bir açılar kümesidir. $0$ sayısının argümanı yoktur. N2'nin [[polar-coordinates]] kavramında $|z|$ yarıçap $r$'dir ve her argüman, $z = (r\cos\theta, r\sin\theta)$ olacak şekilde bir $\theta$ açısıdır.

::: definition def:hol-principal-arg (Esas argüman)
$z \neq 0$ sayısının $(-\pi, \pi]$ aralığındaki argümanına $z$'nin **esas argüman**ı (principal argument) denir ve bu sayı $\operatorname{Arg} z$ ile yazılır.
:::

::: lean def:hol-principal-arg
:::

Örneğin $\operatorname{Arg} i = \pi/2$, $\operatorname{Arg}(-1) = \pi$ ve $\operatorname{Arg}(1 - i) = -\pi/4$'tür, ayrıca $\arg(1 - i) = -\pi/4 + 2\pi\mathbb{Z}$'dir.

## Çarpımlar ve kuvvetler

::: proposition prop:hol-polar-product (Kutupsal biçimde çarpımlar)
$z = |z|(\cos\theta + i\sin\theta)$ ve $w = |w|(\cos\varphi + i\sin\varphi)$ olsun. O zaman
$$ zw = |z||w| \big( \cos(\theta + \varphi) + i \sin(\theta + \varphi) \big) . $$
Yani $\theta + \varphi$, $zw$'nin bir argümanıdır ve küme olarak $\arg(zw) = \arg z + \arg w$'dir.
:::

::: proof
@eq:hol-product ile çarpımı açın. $(\cos\theta + i\sin\theta)(\cos\varphi + i\sin\varphi)$ çarpımının gerçek kısmı $\cos\theta\cos\varphi - \sin\theta\sin\varphi = \cos(\theta + \varphi)$, sanal kısmı $\sin\theta\cos\varphi + \cos\theta\sin\varphi = \sin(\theta + \varphi)$'dir. Bu, toplam formüllerinden gelir (@prop:elem-addition).
:::

::: lean prop:hol-polar-product
:::

Sabit bir $w \neq 0$ ile çarpma, düzlemin bir dönüşümüdür. @prop:hol-polar-product gereğince bu dönüşüm her noktayı $0$ çevresinde $w$'nin bir argümanı kadar döndürür ve $0$'a uzaklığını $|w|$ ile ölçekler. @fig:hol-multiplication dönüşümü $w = 1 + i$ için gösteriyor. A1'in diliyle, $w = c + di$ ile çarpma, $\mathbb{R}^2$'nin, matrisi
$$ \begin{pmatrix} c & -d \\ d & c \end{pmatrix} = |w| \begin{pmatrix} \cos\varphi & -\sin\varphi \\ \sin\varphi & \cos\varphi \end{pmatrix} , $$ {#eq:hol-rotation-matrix}
olan doğrusal dönüşümüdür: bir dönme ve ardından bir ölçekleme. Bu matrisler @sec:hol-cauchy-riemann kısmında yeniden karşımıza çıkar.

::: figure fig:hol-multiplication {fig=n5-hol-multiplication width=0.45}
$w = 1 + i$ ile çarpma, düzlemi $0$ çevresinde $\pi/4$ kadar döndürür ve $|w| = \sqrt2$ ile ölçekler. Köşeleri $0$, $1$ ve $z = 0.5 + 0.75i$ olan üçgen, köşeleri $0$, $w$ ve $wz = -0.25 + 1.25i$ olan üçgene gider. Her kenar $\sqrt 2$ ile çarpılır.
:::

@prop:hol-polar-product ve $n$ üzerinden tümevarım, de Moivre formülünü verir: her $n \ge 0$ tam sayısı için
$$ (\cos\theta + i \sin\theta)^n = \cos n\theta + i \sin n\theta . $$ {#eq:hol-de-moivre}
Formül negatif $n$ için de geçerlidir, çünkü @eq:hol-inverse gereğince $(\cos\theta + i\sin\theta)^{-1} = \cos\theta - i\sin\theta$'dır.

## Kökler

::: proposition prop:hol-roots (n. dereceden kökler)
$w = |w|(\cos\varphi + i\sin\varphi) \neq 0$ ve $n \ge 1$ olsun. $z^n = w$ denkleminin tam $n$ çözümü vardır:
$$ z_k = |w|^{1/n} \Big( \cos\frac{\varphi + 2\pi k}{n} + i \sin\frac{\varphi + 2\pi k}{n} \Big), \qquad k = 0, 1, \dots, n - 1 . $$ {#eq:hol-roots}
:::

::: proof
Her $z_k$, @eq:hol-de-moivre gereğince denklemi sağlar. $k = 0, \dots, n - 1$ için $(\varphi + 2\pi k)/n$ argümanlarının farkı $2\pi$'den küçüktür, bu yüzden $z_k$ sayıları birbirinden farklıdır. Tersine, $z^n = w$ olsun ve $z = |z|(\cos\theta + i\sin\theta)$ yazalım. O zaman $|z|^n = |w|$'dir ve $n\theta$, $w$'nin bir argümanıdır, yani bir $m$ tam sayısı için $n\theta = \varphi + 2\pi m$'dir. $m = qn + k$ yazalım, burada $0 \le k < n$. O zaman $\theta$ ile $(\varphi + 2\pi k)/n$ arasındaki fark $2\pi q$'dur ve $z = z_k$ olur.
:::

::: lean prop:hol-roots
:::

Kökler, $0$ merkezli ve yarıçapı $|w|^{1/n}$ olan çember üzerinde, $n$ kenarlı düzgün bir çokgenin köşelerinde yer alır. @fig:hol-roots, $1 + i$ sayısının beşinci dereceden köklerini gösteriyor. $w = 1$ için $e_k = \cos(2\pi k/n) + i\sin(2\pi k/n)$ kökleri $n$. dereceden birim köklerdir. Herhangi bir $w$ sayısının kökleri $z_0 e_k$'dir.

::: figure fig:hol-roots {fig=n5-hol-roots width=0.4}
$1 + i$ sayısının beş tane beşinci dereceden kökü $z_0, \dots, z_4$. Bu kökler, yarıçapı $2^{1/10} = 1.072$ olan çember üzerinde $\pi/20 + 2\pi k/5$ açılarında durur ve düzgün bir beşgen oluşturur. $1 + i$ sayısının argümanı $\pi/4 = 5 \cdot \pi/20$'dir.
:::

## Esas argümanın sıçraması

Esas argüman, her $z \neq 0$ için bir argüman seçer ama bu seçimin bedelini bir sıçrama ile öder. @fig:hol-principal-arg, negatif gerçek eksene yakın iki noktayı gösteriyor: $z = -1 + 0.25i$ ve $\bar z$. Bu noktalar birbirine yakındır, ama $\operatorname{Arg} z$ değeri $\pi$'ye yakın, $\operatorname{Arg} \bar z$ değeri ise $-\pi$'ye yakındır.

::: figure fig:hol-principal-arg {fig=n5-hol-principal-arg width=0.45}
Esas argüman, kalın çizilen negatif gerçek eksende sıçrar. $z = -1 + 0.25i$ için $\operatorname{Arg} z = \pi - \arctan\tfrac14 = 2.897$ ve $\operatorname{Arg} \bar z = -2.897$'dir. Yaylar pozitif gerçek eksenden iki noktaya doğru uzanır.
:::

::: proposition prop:hol-arg-continuous (Esas argümanın sürekli olduğu yerler)
$\operatorname{Arg}$ fonksiyonu $\mathbb{C} \setminus (-\infty, 0]$ üzerinde süreklidir. $(-\infty, 0)$ içindeki hiçbir noktada sürekli değildir ve $\mathbb{C} \setminus \{0\}$ üzerinde, bütün $z$ için $\theta(z) \in \arg z$ olan hiçbir sürekli $\theta$ fonksiyonu yoktur.
:::

::: proof
$\operatorname{Re} z > 0$ sağ yarı düzleminde $\operatorname{Arg} z = \arctan(\operatorname{Im} z / \operatorname{Re} z)$'dir ve bu sürekli bir fonksiyondur. $\operatorname{Im} z > 0$ üst yarı düzleminde $\operatorname{Arg} z = \arccos(\operatorname{Re} z / |z|)$'dir, çünkü bu sayı $(0, \pi)$ içindedir, kosinüsü doğrudur ve sinüsü pozitiftir. Alt yarı düzlemde $\operatorname{Arg} z = -\arccos(\operatorname{Re} z / |z|)$'dir. Bu üç açık küme $\mathbb{C} \setminus (-\infty, 0]$ kümesini örter, bu yüzden $\operatorname{Arg}$ orada süreklidir. $x < 0$ için $x + i/n$ noktalarında $\operatorname{Arg} \to \pi$, $x - i/n$ noktalarında $\operatorname{Arg} \to -\pi$'dir.

$\theta$, $\mathbb{C} \setminus \{0\}$ üzerinde sürekli olsun ve $\theta(z) \in \arg z$ sağlasın. $[0, 2\pi]$ üzerinde $g(t) = (\theta(\cos t + i \sin t) - t)/2\pi$ fonksiyonu süreklidir ve tam sayı değerleri alır, bu yüzden ara değer teoremi gereğince sabittir. Ama $\cos t + i\sin t$, $t = 0$ ve $t = 2\pi$ için aynı noktadır, dolayısıyla $g(2\pi) = g(0) - 1$ olur. Bu bir çelişkidir.
:::

::: lean prop:hol-arg-continuous
:::

İspatın ikinci kısmı, N2'deki dolanım sayısının yeni bir biçimidir: $0$ çevresinde bir kez dolanan bir noktayı izleyen açı $2\pi$ kadar artar (@def:winding-number). Bölüm 2, logaritma için aynı engelle karşılaşır ve Bölüm 3 bunu bir integrale dönüştürür.

::: check chk:hol-polar
1. $-\sqrt3 + i$, $-2i$ ve $-1 - i$ sayılarının kutupsal biçimini ve esas argümanını bulun.
2. $-8$ sayısının üç küp kökünü bulun.
3. $n \ge 2$ için $n$. dereceden birim köklerin toplamının $0$ olduğunu gösterin.
:::
