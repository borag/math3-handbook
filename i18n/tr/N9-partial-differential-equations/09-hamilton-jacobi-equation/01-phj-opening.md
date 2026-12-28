---
title: "Dalga cepheleri"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/01-phj-opening.md
source_hash: "6fb19a19"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K \subset \mathbb{R}^n$ boş olmayan kapalı bir küme olsun. $K$ üzerinde başlayan ve $1$ hızıyla ilerleyen yangın $x$'e şu süreden sonra ulaşır:
$$ d_K(x) = \min_{y \in K} |x - y| , $$ {#eq:phj-distance}
bu, $x$'in $K$'ye uzaklığıdır. Minimum vardır, çünkü $K$'nin yalnızca $x$ çevresindeki kapalı bir yuvarda bulunan noktaları önemlidir. Bu fonksiyon hangi denklemi sağlar?

::: proposition prop:phj-distance (Uzaklığın denklemi) {lean="none: this library has only that the distance is Lipschitz, not that its gradient has length `1`"}
$d_K$ fonksiyonu $1$ sabitiyle Lipschitz'dir. $x \notin K$ ise ve $d_K$, $x$'te türevlenebilirse, $|\nabla d_K(x)| = 1$'dir. Bu durumda $x$'e en yakın tek bir $y \in K$ noktası vardır ve $\nabla d_K(x) = \frac{x - y}{|x - y|}$ olur.
:::

::: proof
Lipschitz sınırı @prop:ms-distance-to-set-lipschitz önermesidir. Türevlenebilir olduğu her noktada $|\nabla d_K(x)| \le 1$ verir.

$y$ en yakın bir nokta, $r = |x - y| = d_K(x) > 0$ ve $e = \frac{x - y}{r}$ olsun. $0 < h < r$ için $x - he$ noktasının $y$'ye uzaklığı $r - h$'dir, dolayısıyla $d_K(x - he) \le r - h$ olur. Demek ki $d_K(x) - d_K(x - he) \ge h$'dir; $h$'ye bölme ve $h \to 0$, $\nabla d_K(x) \cdot e \ge 1$ verir. Cauchy ve Schwarz eşitsizliği gereğince $|\nabla d_K(x)| \ge 1$, dolayısıyla $1$'dir ve o eşitsizlikteki eşitlik $\nabla d_K(x) = e$ verir. Demek ki gradyan $y = x - re$'yi belirler.
:::

::: definition def:phj-eikonal (Eikonal denklemi)
$c$, bir $U \subseteq \mathbb{R}^n$ açık kümesi üzerinde pozitif sürekli bir fonksiyon olsun. Şu denkleme
$$ |\nabla u(x)| = \frac{1}{c(x)} $$ {#eq:phj-eikonal}
$c$ hızıyla **eikonal denklemi** (eikonal equation) denir.
:::

::: lean def:phj-eikonal
:::

Ad, Yunancada görüntü anlamına gelen sözcükten gelir, çünkü optikte ışık cephelerini bu denklem yönetir. Bir ışık cephesi $x$'ten, normali boyunca $c(x)$ hızıyla, $u(x)$ zamanında geçer. Önerme gereğince $d_K$, en yakın iki noktası olan hiçbir $x \notin K$ noktasında türevlenebilir değildir.

::: example ex:phj-disc (Bir çemberin içi)
$K$ birim çember olsun. O zaman $d_K(x) = \big| 1 - |x| \big|$'tir. Kapalı diskin dışında bu $|x| - 1$'dir ve pürüzsüzdür. İçeride $1 - |x|$'tir ve çemberin her noktasının en yakın olduğu merkezde bir köşesi vardır. Başka hiçbir seçim köşeden kaçınamaz. $u$, açık diskte $C^1$ sınıfından, kapalı disk üzerinde sürekli ve çember üzerinde $0$ olsun. O zaman $u$'nun içerideki bir noktada bir maksimumu ya da minimumu vardır (@thm:extreme-value-rn). Orada $\nabla u = 0$'dır, dolayısıyla $|\nabla u| = 1$ bozulur.
:::

Demek ki diskte $|\nabla u| = 1$ için sınır değer probleminin $C^1$ çözümü yoktur. Denklemi yalnızca hemen her noktada istersek, bu kez çok fazla çözüm vardır.

::: example ex:phj-zigzag (Çok fazla çözüm)
$(-1, 1)$ üzerinde $u(\pm 1) = 0$ ile $|u'| = 1$'i ele alın. Sınıra uzaklık $1 - |x|$'tir. Ama eğimleri $1$ ve $-1$ olan, $0$'da başlayıp $0$'da biten her zikzak fonksiyonu, köşeleri dışında, denklemi sağlar. Uzaklığın yalnızca yukarı bakan bir köşesi vardır. Bunun dışındaki her zikzağın aşağı bakan bir köşesi vardır.
:::

Demek ki bölüm iki soru sorar. Pürüzsüz bir çözüm nerede vardır ve ne kadar ileri gider? Çözüm köşelerle nasıl sürdürülebilir ve doğru devamı ayırt eden nedir?

::: check chk:phj-opening
1. Düzlemde $K = \{(1, 0), (-1, 0)\}$ olsun. $d_K$ nerede türevlenebilir değildir?
2. Bir cephe $c = 2$ hızıyla ilerliyor ve $x_2 = 0$ doğrusundan başlıyor. $x_2 > 0$ için $u$'yu bulun ve @eq:phj-eikonal denklemini kontrol edin.
:::
