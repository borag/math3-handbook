---
title: "Fazla uzun yaylar"
source: content/G8-riemannian-geometry/07-second-variation/01-svar-opening.md
source_hash: "75851d8f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Küre üzerindeki hesap

$0 \le t \le L$ için $\gamma(t) = (\cos t, \sin t, 0)$, $S^2$'nin ekvatorunun bir yayı olsun. Onu kuzeye, iki uçta da $0$ olan $u(t) = \varepsilon \sin\frac{\pi t}{L}$ yüksekliği kadar itin. Bu, $c_\varepsilon = \cos u \, \gamma + \sin u \, e_3$ eğrisidir. Türevin meridyen boyunca $u'$, paralel boyunca $\cos u$ bileşeni vardır. Dolayısıyla
$$ L(c_\varepsilon) = \int_0^L \sqrt{u'^2 + \cos^2 u} \, dt = L + \frac12 \int_0^L (u'^2 - u^2) \, dt + O(\varepsilon^4) . $$ {#eq:svar-pushed-length}
Burada $\sin^2$'nin ve $\cos^2$'nin $[0, L]$ üzerindeki ortalama değerleri $\frac12$'dir, dolayısıyla
$$ L(c_\varepsilon) = L + \frac{\varepsilon^2 L}{4} \Big( \frac{\pi^2}{L^2} - 1 \Big) + O(\varepsilon^4) . $$ {#eq:svar-sphere-length}
$L > \pi$ için $\varepsilon^2$'nin katsayısı negatiftir ve küçük $\varepsilon \ne 0$ için $c_\varepsilon$ eğrisi yaydan kısadır. $L = 4$ için katsayı $\frac{\pi^2}{16} - 1 = -0.383$'tür.

@eq:svar-pushed-length içinde iki etki yarışır. $u'^2$ terimi jeodezikten ayrılmanın bedelidir. Uzun bir yay üzerinde itme yumuşaktır ve bedel küçüktür. $-u^2$ terimi kazançtır, çünkü bir paralel ekvatordan kısadır. Bu terim kürenin $1$ olan eğriliğinden gelir.

## Her boyutta aynı hesap

Bir manifold üzerinde itme, $E$, $\gamma$'ya ortogonal bir paralel birim alan olmak üzere, bir $V(t) = \sin\frac{\pi t}{L} E(t)$ alanı boyunca olur. $u^2$'nin $1$ çarpanı $K(E, \gamma')$ kesit eğriliği olur. Bu eğrilik, uzunluğu $L > \pi/\sqrt{k}$ olan bir jeodezik boyunca en az $k > 0$ ise itme eğriyi kısaltır. $n$ boyutta $n - 1$ ortogonal $E$ yönü vardır ve eğriliklerinin toplamı $\operatorname{Ric}(\gamma', \gamma')$'dür. Bu toplam en az $(n - 1)k$ ise itme eğriyi en az bir yönde kısaltır.

Demek ki $\operatorname{Ric} \ge (n-1)k > 0$ olan tam bir manifoldda hiçbir en kısa jeodezik $\pi/\sqrt{k}$'den uzun değildir. @thm:hori-hopf-rinow gereğince iki noktayı her zaman bir en kısa jeodezik birleştirir. Dolayısıyla çap en çok $\pi/\sqrt{k}$'dir. Bu, @sec:svar-bonnet-myers kısmının teoremidir. Onun için gereken formül @sec:svar-second kısmındadır.

İkinci varyasyon daha fazlasını söyler. Bir jeodezik, ilk eşlenik noktasından sonra yakındaki eğriler arasında en kısa değildir (@sec:svar-jacobi). Onu kısaltmanın bağımsız yollarının sayısı, içerideki eşlenik noktaların sayısıdır (@sec:svar-index). @sec:svar-cut kısmı, jeodeziğin bütün eğriler arasında en kısa olmaktan nerede çıktığını sorar. @sec:svar-synge kısmı, uzun jeodeziklerin yerine kapalı jeodezikleri kullanır.

::: check chk:svar-opening
1. $L = 2$ ve $L = 2\pi$ için @eq:svar-sphere-length içindeki $\varepsilon^2$'nin katsayısını hesaplayın.
2. Uzunluğu $L$ olan bir yay üzerinde $\varepsilon \sin\frac{2\pi t}{L}$ itmesi için $L(c_\varepsilon) - L$, $O(\varepsilon^4)$ farkıyla nedir? Hangi $L$'den itibaren yayı kısaltır?
3. Düzlemde, $0 \le t \le L$ için $(t, 0)$ doğru parçasını $u(t) = \varepsilon \sin\frac{\pi t}{L}$ kadar itin. @eq:svar-sphere-length formülünün yerini ne alır?
:::
