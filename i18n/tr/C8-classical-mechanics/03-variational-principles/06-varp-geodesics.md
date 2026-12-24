---
title: "Serbest hareket ve jeodezikler"
source: content/C8-classical-mechanics/03-variational-principles/06-varp-geodesics.md
source_hash: "30620c3c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir yüzey üzerinde, yüzeyin kuvvetinden başka hiçbir kuvvet olmadan kayan bir noktanın etkisi $\int \frac12\lvert v \rvert^2 \, dt$'dir. Bu kısım, noktanın uzunluğun durağan eğrilerini izlediğini gösterir. Sonra potansiyeli, metriği değiştirerek geri getirir [@arnold1989, §45].

## Serbest hareket

$(Q, g)$ bir Riemann manifoldu olsun. Serbest hareket, $U = 0$ olan doğal sistemin, yani $L = \frac12\lvert v \rvert_g^2$'nin bir hareketidir. Bir haritada Lagrange denklemleri $\sum_j \frac{d}{dt}\big(g_{ij}\,(q^j)'\big) = \frac12\sum_{j,k} \partial_i g_{jk}\,(q^j)'(q^k)'$ biçimindedir. Türevi alın ve $(g^{ij})$ ters matrisiyle çarpın:
$$ (q^k)'' + \sum_{i,j} \Gamma^k_{ij}\,(q^i)'(q^j)' = 0 , \qquad \Gamma^k_{ij} = \frac12\sum_l g^{kl} \big( \partial_i g_{jl} + \partial_j g_{il} - \partial_l g_{ij} \big) . $$ {#eq:varp-geodesic-equation}

@eq:tlie-length ile verilen $L_g(\gamma) = \int \lvert\gamma'\rvert_g \, dt$ uzunluğunun Lagranjiyeni $\lvert v \rvert_g$'dir ve $v \ne 0$ olan yerde pürüzsüzdür. Demek ki regüler bir eğrinin, @def:varp-action tanımındaki varyasyonlarla, uzunluk için durağan olup olmadığını sorabiliriz. Uzunluk parametreye bağlı değildir, etki ise bağlıdır.

::: proposition prop:varp-free-motion (Serbest hareket jeodezik harekettir) {lean="none: Mathlib has no geodesics of a Riemannian metric"}
$\gamma \colon [a, b] \to Q$ pürüzsüz olsun.

1. $\gamma$ bir serbest hareketse $\lvert\gamma'\rvert_g$ hızı sabittir.
2. $\gamma$'nın hızı sabit bir $c > 0$ ise, $\gamma$ ancak ve ancak uzunluk için durağansa bir serbest harekettir.
3. Regüler bir eğri, ancak ve ancak sabit hızla katedildiğinde bir serbest hareket oluyorsa uzunluk için durağandır.
:::

::: proof
*Madde 1.* $\frac12\lvert\gamma'\rvert_g^2$ enerjisi, @prop:varp-beltrami gereğince her haritada ve dolayısıyla $[a, b]$ üzerinde sabittir.

*Madde 2.* $\gamma_s$, uçları sabit bir varyasyon olsun. Küçük $\lvert s \rvert$ için $B(s, t) = \lvert\gamma_s'(t)\rvert_g$ hızı pozitiftir, dolayısıyla $B$ pürüzsüzdür. $s = 0$'da $B = c$'dir, dolayısıyla $\partial_s(\frac12 B^2) = c \, \partial_s B$'dir. $[a, b]$ üzerinden integral alın. Etkinin $s = 0$'daki türevi, uzunluğun türevinin $c$ katıdır. Demek ki biri ancak ve ancak öbürü $0$ ise $0$'dır ve @thm:varp-hamilton-principle iddiayı verir.

*Madde 3.* $\varphi$, $\varphi' > 0$ olan pürüzsüz bir fonksiyon olmak üzere, $\sigma = \gamma \circ \varphi$ sabit hızlı olsun. $\gamma_s$, $\gamma$'nın bir varyasyonuysa $\gamma_s \circ \varphi$, $\sigma$'nın uzunlukları aynı olan bir varyasyonudur. Demek ki $\gamma$, ancak ve ancak $\sigma$ uzunluk için durağansa uzunluk için durağandır. 2. maddeyi kullanın.
:::

Madde 2'deki eğrilere [jeodezik]{.idx} denir. Sabit bir eğri de bir serbest harekettir. @eq:varp-geodesic-equation denklemleri [jeodezik denklemleri]{.idx}dir.

::: example ex:varp-great-circles (Büyük çemberler)
$Q$, $\mathbb{R}^3$'teki birim küre olsun ve üzerinde indüklenmiş metrik bulunsun (@prop:tlie-induced-metric). Küre üzerindeki bir $\mathbf{x}(t)$ eğrisinin bir varyasyonunun $\mathbf{h}(t)$ alanı küreye teğettir, dolayısıyla $\mathbf{h} \cdot \mathbf{x} = 0$'dır. Kısmi integrasyon şunu verir:
$$ \delta S = \int_a^b \mathbf{x}' \cdot \mathbf{h}' \, dt = -\int_a^b \mathbf{x}'' \cdot \mathbf{h} \, dt . $$
$\mathbf{p}$ ve $\mathbf{w}$ birbirine dik birim vektörler ve $c > 0$ olsun. $\mathbf{x} = \cos(ct)\,\mathbf{p} + \sin(ct)\,\mathbf{w}$ eğrisi için $\mathbf{x}'' = -c^2\mathbf{x}$'tir, dolayısıyla $\delta S = 0$'dır. Bu, $\mathbf{p}$ ve $\mathbf{w}$'nin düzlemindeki büyük çember üzerinde bir serbest harekettir. $t = 0$'da konumu $\mathbf{p}$, hız vektörü $c\mathbf{w}$'dir ve bir hareket, başlangıç durumu için biriciktir. Demek ki sabit hızlı büyük çemberler, durgun olmayan bütün serbest hareketlerdir. @fig:varp-great-circles bunlardan üçünü gösterir. Bir büyük çemberin $\pi$'den uzun bir yayı durağandır, ama uçları arasındaki en kısa yol değildir.
:::

::: figure fig:varp-great-circles {fig=c8-varp-great-circles width=0.6}
Birim küre üzerinde, bir noktadan aynı hızla başlayan üç serbest hareket; @eq:varp-geodesic-equation denklemlerinden enlem ve boylam koordinatlarında hesaplanmıştır. Noktalar eşit zaman aralıklarındadır. Her hareket, merkezden geçen bir düzlemde kalır.
:::

## Jacobi metriği

Şimdi $L = \frac12\lvert v \rvert_g^2 - U$, $Q$ üzerinde bir doğal sistem olsun. Enerjisi $E$ olan bir hareket için $\frac12\lvert v \rvert_g^2 = E - U \ge 0$'dır, dolayısıyla hareket $U \le E$ bölgesinde kalır.

::: definition def:varp-jacobi-metric (Jacobi metriği)
$E$ bir sayı olsun ve $Q_E = \{p \in Q : U(p) < E\}$ olsun; bu, $Q$'nun açık bir alt kümesidir. $E$ enerjisinin **Jacobi metriği** (Jacobi metric), $Q_E$ üzerindeki şu Riemann metriğidir:
$$ g_E = 2(E - U)\,g . $$ {#eq:varp-jacobi-metric}
:::

::: lean def:varp-jacobi-metric
:::

::: theorem thm:varp-jacobi-metric (Enerjisi aynı olan hareketler jeodeziktir) {lean="none: Mathlib has no geodesics of a Riemannian metric"}
$\gamma \colon [a, b] \to Q_E$, bütün $t$'ler için $\frac12\lvert\gamma'(t)\rvert_g^2 + U(\gamma(t)) = E$ olan pürüzsüz bir eğri olsun. O zaman $\gamma$, ancak ve ancak $g_E$ Jacobi metriğinin uzunluğu için durağansa doğal sistemin bir hareketidir.
:::

İspat @exr:varp-jacobi-metric alıştırmasıdır. İspat, $\gamma$ boyunca eşit olan ama varyasyonları boyunca eşit olmayan $\sqrt{2(E - U)}$ ile $\lvert\gamma'\rvert_g$'yi karşılaştırır. $U = 0$ için $g_E$ metriği, $g$'nin sabit bir katıdır ve teorem, @prop:varp-free-motion önermesinin 2. maddesidir. Teorem, mekaniğin bir problemini ikiye ayırır. Yörüngeyi $g_E$'nin geometrisi verir, sonra $dt = \lvert d\gamma\rvert_g/\sqrt{2(E - U)}$ zamanı verir. @fig:varp-jacobi enerjisi aynı olan dört hareket gösterir.

::: figure fig:varp-jacobi {fig=c8-varp-jacobi width=0.6}
$U = \frac12(x^2 + 2y^2)$ çukurunda, bir noktadan dört yönde başlayan, enerjisi $E = 1$ olan hareketler. Hepsi elipsin içindeki $U \le 1$ bölgesinde kalır. Jacobi metriği açık bölge üzerinde yaşar. Bir hareket elipse değdiği yerde durgundur ve geri döner.
:::

::: pitfall pit:varp-jacobi-boundary (Metrik, hareketin durduğu yerde biter)
$g_E$ metriği, eğrinin tamamı boyunca $U < E$ olmasını gerektirir. $U = E$ olan yerde hız $0$'dır ve $g_E$ de $0$'dır, bir metrik değildir. Salınan bir sarkaç, iki dönüşünde böyle noktalara ulaşır (@eq:nwtn-pendulum). Onun için teorem yalnızca dönüşler arasındaki parçalarda geçerlidir (@fig:varp-jacobi).
:::

::: example ex:varp-jacobi-kepler (Örnek yörüngenin enerjisinde Kepler problemi)
Bölüm 1'deki örnek yörüngede olduğu gibi $m = k = 1$, $U = -1/r$ ve $E = -0.28$ olsun. Jacobi metriği, $0 < r < 1/0.28 = 3.571429$ delinmiş diski üzerinde $g_E = 2(1/r - 0.28)(dx^2 + dy^2)$'dir. Örnek yörünge için $r \le 18/7 = 2.571429$'dur, dolayısıyla yörünge içeride kalır. Bir periyot boyunca $g_E$ için uzunluğu $\int \lvert\mathbf{x}'\rvert^2 \, dt$'dir, yani kinetik enerjinin integralinin iki katıdır. @exr:nwtn-virial gereğince kinetik enerjinin ortalaması $-E$'dir. $14.993321$ periyoduyla bu şunu verir:
$$ 0.56 \cdot 14.993321 = 8.396260 = 2\pi\sqrt a , \qquad a = \tfrac{25}{14} . $$
Değer yalnızca $a$'ya bağlıdır. Enerjisi $E$ olan bütün elipsler, $g_E$'nin aynı uzunlukta kapalı jeodezikleridir.
:::

::: check chk:varp-geodesics
1. Düzlemdeki serbest hareketin denklemlerini kutupsal koordinatlarda, $g = dr^2 + r^2 d\theta^2$ ile yazın. Hangi $\Gamma^k_{ij}$'ler $0$ değildir?
2. $\mathbb{R}^3$'teki $x^2 + y^2 = 1$ silindiri üzerindeki serbest hareketleri bulun. $(1, 0, 0)$'ı $(1, 0, 1)$'e kaç jeodezik bağlar?
3. $y$'yi aşağıya doğru ölçün ve birim kütle için, $y > 0$ yarı düzleminde, $U = -gy$ ve $E = 0$ olsun. Jacobi metriğini, uzunluğu iniş süresi olan metrikle karşılaştırın.
:::
