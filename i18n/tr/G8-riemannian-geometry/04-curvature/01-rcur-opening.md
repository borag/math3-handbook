---
title: "Koordinatların yok edemediği şey"
source: content/G8-riemannian-geometry/04-curvature/01-rcur-opening.md
source_hash: "1bae4bc8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ boyutlu bir Riemann manifoldunun bir $p$ noktasını ve $x(p) = 0$ olan bir $x$ haritasını sabit tutun. Farklı haritalarda $p$'deki Taylor katsayılarını karşılaştırıyoruz.

## Değerler ve birinci türevler

Yeni bir $y$ haritası için, $b$ ve $c$ alt indislere göre simetrik olmak üzere, $x^i = a^i_k y^k + \frac{1}{2} b^i_{kl} y^k y^l + \frac{1}{6} c^i_{klm} y^k y^l y^m + \dots$ ve $\tilde{g}_{kl} = \frac{\partial x^i}{\partial y^k} \frac{\partial x^j}{\partial y^l} \, g_{ij}$'dir.

*Değerler.* $\frac{1}{2} n(n + 1)$ tane $g_{ij}(0)$ değeri vardır. $a$ matrisi, $T_pM$'nin ortonormal bir tabanıyla, $\tilde{g}(0)$'ı birim matris yapar. Bundan sonra $g_{ij}(0) = \delta_{ij}$ ve $a = 1$ olsun.

*Birinci türevler.* Bunlardan $n \cdot \frac{1}{2} n(n + 1)$ tane vardır. Aynı sayıda $b^i_{kl}$ katsayısı serbesttir. $b^i_{kl} = -\Gamma^i_{kl}(0)$ ile $\tilde{g}$'nin $0$'daki bütün birinci türevleri sıfır olur. Gerçekten de çarpım kuralı gereğince $\partial_m \tilde{g}_{kl}(0) = \partial_m g_{kl}(0) + b^l_{km} + b^k_{lm}$'dir ve koneksiyon metrik olduğundan $0$'da $\partial_m g_{kl} = \Gamma^l_{mk} + \Gamma^k_{ml}$'dir.

## İkinci türevler

$\frac{1}{2} n(n+1) \cdot \frac{1}{2} n(n+1)$ tane $\partial_k \partial_l g_{ij}(0)$ ikinci türevi vardır. Elimizdekini korumak için yalnızca $c^i_{klm}$ katsayılarını kullanabiliriz. Bunlardan $n \cdot \binom{n+2}{3}$ tane vardır. Fark şudur:
$$ \frac{n^2 (n+1)^2}{4} - \frac{n^2 (n+1)(n+2)}{6} = \frac{n^2 (n+1)}{12} \big( 3(n+1) - 2(n+2) \big) = \frac{n^2(n^2 - 1)}{12} . $$ {#eq:rcur-count}
Demek ki her koordinat seçiminden sonra en az bu kadar sayı kalır. $n = 1$ için bu $0$'dır: her eğrinin birim hızlı bir parametresi vardır, dolayısıyla eğri doğruya yerel olarak izometriktir. $n = 2, 3, 4$ için $1$, $6$ ve $20$'dir.

$n = 2$ için bu sayıyı biliyorsunuz. @thm:egr-theorema-egregium gereğince $\mathbb{R}^3$'teki bir yüzeyin Gauss eğriliği yalnızca metriğe bağlıdır. $p$'de $g_{ij} = \delta_{ij}$ ve $\partial_k g_{ij} = 0$ olan bir haritada Brioschi formülü (@thm:egr-brioschi) şudur:
$$ K(p) = \partial_1 \partial_2 g_{12} - \tfrac{1}{2} \, \partial_1 \partial_1 g_{22} - \tfrac{1}{2} \, \partial_2 \partial_2 g_{11} . $$ {#eq:rcur-brioschi}

Sıradaki kısım, bileşenleri ikinci türevlerin doğru bileşimleri olan bir tensör bulur. Simetrileri tam olarak $\frac{1}{12} n^2(n^2-1)$ serbest bileşen bırakır (@prop:rcur-dimension).

::: check chk:rcur-opening
1. $n = 2$ için @eq:rcur-count içindeki üç sayıyı (ikinci türevler, $c$ katsayıları, fark) hesaplayın.
2. $c$'nin, @eq:rcur-brioschi içindeki ikinci türevler bileşimini değiştirmediğini gösterin.
:::
