---
title: "Bir vektör alanının türevi"
source: content/G8-riemannian-geometry/02-levi-civita-connection/01-lcc-opening.md
source_hash: "de4b37a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ üzerindeki bir vektör alanının türevi bileşen bileşen alınır. Bir manifold üzerinde iki şey bozulur. Birincisi $\mathbb{R}^3$ içindeki bir yüzeyde görülür, ikincisi her haritada ortaya çıkar.

## Türev teğet düzlemden çıkar

$c(t) = (\sin\varphi \cos t, \sin\varphi \sin t, \cos\varphi)$, birim küre üzerinde, kuzey kutbundan $\varphi$ açısı uzaklıktaki çember olsun. $X(t) = (-\sin t, \cos t, 0)$ birim alanı onun boyunca doğuyu gösterir. $\mathbb{R}^3$ içindeki türevi $X'(t) = (-\cos t, -\sin t, 0)$'dır ve bu, doğrudan ekseni gösterir. $c(t)$'deki bir teğet vektör $c(t)$'ye diktir, ama $\langle X', c \rangle = -\sin\varphi$'dir. $X'$'nün $c$ boyunca bileşeni $-\sin\varphi \, c$'dir, dolayısıyla teğet bileşen şudur:
$$ X' + \sin\varphi \, c = \cos\varphi \, (-\cos\varphi \cos t, \, -\cos\varphi \sin t, \, \sin\varphi) . $$ {#eq:lcc-opening}
Parantez içindeki vektör, kuzeyi gösteren birim vektördür. Demek ki teğet bileşenin uzunluğu $|\cos\varphi|$'dir. $\varphi = 60^\circ$'de bu, @fig:lcc-opening içindeki gibi $0.5$'tir. Ekvatorda $0$'dır. $\mathbb{R}^3$ içindeki yüzeyler için G3 bu teğet bileşeni türev olarak aldı (@def:geo-covariant-derivative).

## Bileşenlerin türevleri bir vektör değildir

Bir dış uzay olmadan, bir haritadaki bileşenlerin türevini almayı deneyebilirsiniz. Düzlemde $\partial_x$ sabit alanını alın. $(x, y)$ haritasında bileşenleri $1$ ve $0$'dır ve bunların türevleri sıfırdır. Kutupsal koordinatlarda $\partial_x = \cos\theta \, \partial_r - \frac{\sin\theta}{r} \, \partial_\theta$'dır ve bileşenler sabit değildir. Bir harita alanın değişmediğini, öteki değiştiğini söyler.

Genel hesap nedenini gösterir. $x$ ve $y$ iki harita ve $x$ haritasında $X = X^i \partial_i$ olsun. Burada $\partial_i$, $\partial/\partial x^i$'nin kısa yazılışıdır. Bir kez üstte ve bir kez altta bulunan, yinelenen bir indis üzerinden toplam alınır ve bu, kitabın geri kalanı için geçerlidir. $y$ haritasında bileşenler $\tilde{X}^a = \frac{\partial y^a}{\partial x^i} X^i$'dir. Bunların türevleri şunlardır:
$$ \frac{\partial \tilde{X}^a}{\partial x^j} = \frac{\partial y^a}{\partial x^i} \, \frac{\partial X^i}{\partial x^j} + \frac{\partial^2 y^a}{\partial x^j \, \partial x^i} \, X^i . $$ {#eq:lcc-second-derivatives}
Birinci terim bir vektörün kuralıdır. İkinci terim, haritalar bir afin dönüşümle bağlı olmadığı anda ortaya çıkar. Haritaya bağlı olmayan bir türev, bir düzeltme terimi gerektirir.

## Bir türev hangi kurallara uymalıdır?

G4'te vektör alanlarının, metrik gerektirmeyen bir türevi vardır: $\mathcal{L}_X Y = [X, Y]$ Lie türevi. Bu, sorumuzu cevaplamaz. Bir $f$ fonksiyonu için $[fX, Y] = f[X, Y] - (Yf) X$'tir. Demek ki $[X, Y]$'nin $p$'deki değeri yalnızca $X_p$ vektörüne değil, $X$'in türevlerine de bağlıdır.

Bu nedenle, $Y$'nin $X$ boyunca $\nabla_X Y$ türevi için iki kural isteriz:

1. $p$'de $X$'e yalnızca $X_p$ vektörü üzerinden bağlıdır ve ona göre doğrusaldır;
2. $Y$'ye göre $\mathbb{R}$ üzerinde doğrusaldır ve $\nabla_X(fY) = (Xf) Y + f \, \nabla_X Y$'dir.

$\mathbb{R}^3$ içindeki türevin teğet bileşeni iki özelliği de taşır. Birçok başka operatör de taşır; örneğin, sabit bir $a$ vektörüyle, $\mathbb{R}^2$ üzerindeki alışılmış türev artı $\langle a, X \rangle Y$. Demek ki kurallar tek bir türev seçmez. Sonraki kısımlar bunların hepsini birden inceler ve Kısım 2.7'de seçimi metrik yapar.

::: check chk:lcc-opening
1. Birim küre üzerindeki hangi $\varphi = \text{sabit}$ çemberleri için @eq:lcc-opening içindeki $X'$'nün teğet bileşeninin uzunluğu $1/\sqrt{2}$'dir?
2. Düzlemde $\partial_y$'yi kutupsal koordinatlarda hesaplayın ve bileşenlerinin sabit olmadığını kontrol edin.
3. $\mathbb{R}^2$ üzerinde $X = \partial_x$ ve $Y = \partial_y$ olsun. Orijinde $f = 1$ olan ve orada $[fX, Y] \ne f[X, Y]$ olan bir $f$ fonksiyonu bulun.
:::
