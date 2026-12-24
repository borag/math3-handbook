---
title: "Küresel harmonikler"
source: content/N12-spectral-theory/10-schrodinger-operators/10-schr-n9-link.md
source_hash: "c5f98fd7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## N9'da küresel harmonikler {#sec:schr-link-n9 link=N9}

N9'un $\mathcal{H}_l$'si bizim $h_\ell$'mizdir ve N9'un $l$ dereceli küresel harmonikleri (@def:psv-spherical-harmonic) bizim $\mathcal{H}_\ell$'mizi oluşturur. @prop:psv-dimension, $P_\ell = h_\ell \oplus |x|^2 P_{\ell - 2}$ ayrışımını, $2\ell + 1$ boyutunu ve ortogonalliği içerir ve şunu ekler: $\ell$ dereceli bir $Y$ küresel harmoniği, kürenin $\Delta_S$ Laplasyeni için $-\Delta_S Y = \ell(\ell + 1) Y$'yi sağlar. $\Delta = \partial_r^2 + \frac2r \partial_r + \frac{1}{r^2} \Delta_S$ ile, @eq:schr-radial içindeki $\ell(\ell + 1)/r^2$ terimi buradan gelir; @eq:schr-product, $\Delta_S$'den kaçınır. @thm:psv-spherical-harmonics, @thm:schr-spherical-harmonics teoreminin 3. maddesindeki gibi ispatlanan tamlıktır.

N9 iki yönde daha ileri gider. $h_\ell$'nin, $x_3$ ekseni etrafındaki dönmelerle değişmeyen polinomları, @eq:psv-axial gereğince, $p_\ell$ $\ell$ dereceli Legendre polinomu olmak üzere $r^\ell p_\ell(x_3/r)$'nin katlarıdır. N9, $h_\ell$'nin bir tabanını $p_\ell^{(m)}$ türevlerinden, $r^{\ell - m} p_\ell^{(m)}(x_3/r)$ çarpı $(x_1 + i x_2)^m$'nin gerçek ve sanal kısımları olarak elde eder (@fig:psv-harmonics). $1/|x - y|$'nin bu polinomlarla @eq:psv-generating açılımı, yuvarda Dirichlet problemini çözer. Hidrojenin bunların ikisine de ihtiyacı yoktur: @thm:schr-hydrogen ispatı yalnızca $\mathcal{H}_\ell$'nin boyutunu ve tamlığı kullanır. N9, diskte, davul için değişkenleri ayırır (@thm:psv-disc) ve orada bizim $v_{n\ell}$ radyal polinomlarımızın yerini Bessel fonksiyonları alır.

::: check chk:schr-link-n9
1. Küre üzerinde $Y = x_1 x_2$ için $-\Delta_S Y = 6 Y$ olduğunu, $\Delta(x_1 x_2) = 0$'dan ve $\Delta$'nın kutupsal koordinatlardaki formülünden kontrol edin.
2. $H$'nin, $n = 3$ ve $\ell = 2$ olan ve açısal kısmı yalnızca $x_3/r$'ye bağlı olan özvektörünü yazın. $2$ dereceli Legendre polinomu $(3c^2 - 1)/2$'dir.
:::
