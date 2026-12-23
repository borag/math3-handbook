---
title: "Hilbert-Schmidt operatörleri"
source: content/N7-functional-analysis/10-compact-spectral-theorem/05-cst-hilbert-schmidt.md
source_hash: "4f375cf9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 3, bir integral operatörünü çekirdeğinin normuyla sınırladı: $\lVert T_k \rVert \le \lVert k \rVert_{L^2}$ (@prop:bop-kernel-bound). $K$'nin çekirdeği için
$$ \lVert k \rVert_{L^2}^2 = \int_0^1 \!\! \int_0^1 \big( \min(x, y) - x y \big)^2 \, dy \, dx = 2 \int_0^1 \frac{x^3}{3} (1 - x)^2 \, dx = \frac{1}{90} , $$
olur, çünkü çekirdek $y \le x$ için $y (1 - x)$'tir. Demek ki $\lVert K \rVert \le 1/\sqrt{90} = 0.10541$ olur, oysa $\lVert K \rVert = 1/\pi^2 = 0.10132$'dir. Bu kısım, çekirdeğin normunun özdeğerlerin bütün dizisini ölçtüğünü gösterir.

## Hilbert-Schmidt normu

Bu kısımda $H_1$ ve $H_2$ ayrılabilir Hilbert uzaylarıdır, dolayısıyla sayılabilir tam ortonormal sistemleri vardır (@thm:hilb-separable).

::: definition def:cst-hilbert-schmidt (Hilbert-Schmidt operatörü)
$T \in B(H_1, H_2)$ ve $(u_n)$, $H_1$'in sayılabilir bir tam ortonormal sistemi olsun. Şu koşul sağlanıyorsa $T$'ye **Hilbert-Schmidt operatörü** (Hilbert-Schmidt operator) denir:
$$ \lVert T \rVert_{\mathrm{HS}}^2 = \sum_n \lVert T u_n \rVert^2 < \infty . $$
$\lVert T \rVert_{\mathrm{HS}} \ge 0$ sayısı $T$'nin Hilbert-Schmidt normudur.
:::

::: lean def:cst-hilbert-schmidt
:::

Toplam $(u_n)$ sistemine bağlı değildir. $(v_m)$, $H_2$'nin sayılabilir bir tam ortonormal sistemi olsun. İki kez uygulanan @thm:hilb-parseval gereğince ve terimleri $\ge 0$ olan bir çift serinin toplamı iki sıradan herhangi biriyle alınabildiğinden şu geçerlidir:
$$ \sum_n \lVert T u_n \rVert^2 = \sum_n \sum_m |\langle v_m, T u_n \rangle|^2 = \sum_m \sum_n |\langle T^* v_m, u_n \rangle|^2 = \sum_m \lVert T^* v_m \rVert^2 . $$
Sağ yan $(u_n)$'ye bağlı değildir ve $\lVert T^* \rVert_{\mathrm{HS}} = \lVert T \rVert_{\mathrm{HS}}$ olur.

::: proposition prop:cst-hs-compact (Hilbert-Schmidt operatörleri kompakttır)
$T \in B(H_1, H_2)$ bir Hilbert-Schmidt operatörü olsun. O zaman:

1. $\lVert T \rVert \le \lVert T \rVert_{\mathrm{HS}}$ olur;
2. $T$ kompakttır;
3. $\lVert T \rVert_{\mathrm{HS}}^2 = \sum_n s_n(T)^2$ olur ve $H_1 = H_2$ ve $T$ öz-eşlenik ise $\lVert T \rVert_{\mathrm{HS}}^2 = \sum_n \mu_n^2$ olur.
:::

::: proof
Madde 1 için $c_n = \langle u_n, x \rangle$ ile $x = \sum_n c_n u_n$ olsun. Süreklilik gereğince $T x = \sum_n c_n T u_n$ ve toplamlar için Cauchy-Schwarz eşitsizliği gereğince $\lVert T x \rVert \le \sum_n |c_n| \lVert T u_n \rVert \le \lVert x \rVert \, \lVert T \rVert_{\mathrm{HS}}$ olur.

Madde 2 için $P_N$, $u_1, \dots, u_N$'nin germesi üzerine ortogonal izdüşüm olsun. O zaman $T P_N$ sonlu ranklıdır. $T - T P_N$ operatörü $u_n$'yi $n \le N$ için $0$'a, $n > N$ için $T u_n$'ye gönderir. Madde 1 gereğince $\lVert T - T P_N \rVert^2 \le \sum_{n > N} \lVert T u_n \rVert^2 \to 0$ olur. Demek ki $T$, @prop:fred-ideal gereğince kompakttır.

Madde 3 için $T$ kompakttır, dolayısıyla $T^* T$'nin @thm:cst-schmidt teoremindeki $e_n$ özvektörlerini, $\ker T$'nin sayılabilir bir tam ortonormal sistemiyle birlikte alın. Bu, $H_1$'in bir tam ortonormal sistemidir. O zaman $\lVert T e_n \rVert^2 = s_n^2$'dir ve $T$, $\ker T$ üzerinde $0$'dır. $T$ öz-eşlenik ise $s_n(T) = |\mu_n|$'dir.
:::

::: lean prop:cst-hs-compact
:::

Tersine, $\sum_n s_n^2 < \infty$ olan kompakt bir $T$, aynı taban gereğince bir Hilbert-Schmidt operatörüdür.

## Çekirdekleri karesi integrallenebilir olan integral operatörleri

::: theorem thm:cst-hilbert-schmidt-kernel (Hilbert-Schmidt operatörleri ve çekirdekler) {lean="none: Mathlib has no integral operators with a kernel in L2 and no complete system of products in L2 of the square"}
1. $k \in L^2([0, 1]^2)$ olsun. O zaman $L^2[0, 1]$ üzerindeki $T_k$ integral operatörü bir Hilbert-Schmidt operatörüdür ve $\lVert T_k \rVert_{\mathrm{HS}} = \lVert k \rVert_{L^2}$ olur.
2. $L^2[0, 1]$ üzerindeki her $T$ Hilbert-Schmidt operatörü, tek bir $k \in L^2([0, 1]^2)$ için $T_k$'dir.
:::

::: proof
$(u_n)$, $L^2[0, 1]$'in bir tam ortonormal dizisi, örneğin $\sqrt2 \sin(n \pi x)$ olsun. $w_{mn}(x, y) = u_m(x) \overline{u_n(y)}$ olsun. Fubini teoremi (@thm:fub-fubini) gereğince $\langle w_{mn}, w_{m'n'} \rangle = \langle u_m, u_{m'} \rangle \overline{\langle u_n, u_{n'} \rangle}$ olur, dolayısıyla $w_{mn}$'ler $L^2([0, 1]^2)$ içinde ortonormaldir.

Bunlar tamdır. $f, g \in L^2[0, 1]$ için $f(x) \overline{g(y)}$ çarpımının normu $\lVert f \rVert \lVert g \rVert$'dir, dolayısıyla $f$ ve $g$'yi $u_n$'lerle açmak, çarpımın $w_{mn}$'lerin kapalı germesinde olduğunu gösterir. Demek ki kapalı germe dikdörtgenlerin gösterge fonksiyonlarını, dolayısıyla basamak fonksiyonlarını içerir; bunlar da @ex:fred-l2-kernels örneğindeki gibi $L^2([0, 1]^2)$ içinde yoğundur.

Madde 1 için Fubini teoremi şunu verir:
$$ \langle u_m, T_k u_n \rangle = \int_0^1 \!\! \int_0^1 \overline{u_m(x)} \, k(x, y) \, u_n(y) \, dy \, dx = \langle w_{mn}, k \rangle . $$
Demek ki önce $L^2[0, 1]$, sonra $L^2([0, 1]^2)$ içinde @thm:hilb-parseval gereğince şu geçerlidir:
$$ \sum_n \lVert T_k u_n \rVert^2 = \sum_n \sum_m |\langle u_m, T_k u_n \rangle|^2 = \sum_{m, n} |\langle w_{mn}, k \rangle|^2 = \lVert k \rVert_{L^2}^2 . $$

Madde 2 için $c_{mn} = \langle u_m, T u_n \rangle$ olsun. O zaman $\sum_{m, n} |c_{mn}|^2 = \lVert T \rVert_{\mathrm{HS}}^2 < \infty$ olur, dolayısıyla $k = \sum_{m, n} c_{mn} w_{mn}$, $L^2([0, 1]^2)$ içinde yakınsar (@lem:hilb-series). Yukarıdaki özdeşlik gereğince bütün $m$ ve $n$ için $\langle u_m, T_k u_n \rangle = c_{mn} = \langle u_m, T u_n \rangle$ olur. Demek ki her $n$ için $T_k u_n = T u_n$ ve süreklilik gereğince $T_k = T$ olur. $T = T_{k'}$ de geçerliyse $\lVert k - k' \rVert_{L^2} = \lVert T_{k - k'} \rVert_{\mathrm{HS}} = 0$ olur.
:::

Demek ki $k$'nin $w_{mn}$ tabanındaki katsayıları, $T_k$'nin $u_n$ tabanındaki matris elemanlarıdır. $T_k$ öz-eşlenik ise, $\ker T_k$ içinde tamamlanan $e_n$ özvektörleri tabanında matris köşegendir ve şu geçerlidir:
$$ k(x, y) = \sum_n \mu_n \, e_n(x) \, \overline{e_n(y)} \quad \text{şu uzayda: } L^2([0, 1]^2) . $$ {#eq:cst-kernel-expansion}
Kısım 10.6, bu serinin ne zaman düzgün yakınsadığını gösterir.

## $1/n^4$ toplamı

$K$ için @prop:cst-hs-compact ve @thm:cst-hilbert-schmidt-kernel şunu verir:
$$ \sum_{n=1}^{\infty} \frac{1}{n^4 \pi^4} = \lVert K \rVert_{\mathrm{HS}}^2 = \frac{1}{90} , \qquad \text{dolayısıyla} \qquad \sum_{n=1}^{\infty} \frac{1}{n^4} = \frac{\pi^4}{90} . $$

::: check chk:cst-hilbert-schmidt
1. $\ell^2$ üzerindeki özdeşlik bir Hilbert-Schmidt operatörü müdür? Kompakt mıdır?
2. $L^2[0, 1]$ üzerinde çekirdeği $x y$ olan integral operatörü için $\lVert T \rVert_{\mathrm{HS}}$'yi bulun ve $\lVert T \rVert$ ile karşılaştırın.
3. $T$, $H_1$ üzerinde bir Hilbert-Schmidt operatörü ve $S \in B(H_1)$ olsun. $S T$'nin, $\lVert S T \rVert_{\mathrm{HS}} \le \lVert S \rVert \, \lVert T \rVert_{\mathrm{HS}}$ olan bir Hilbert-Schmidt operatörü olduğunu gösterin.
:::
