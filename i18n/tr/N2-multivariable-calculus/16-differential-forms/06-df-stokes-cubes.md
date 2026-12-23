---
title: Küpler için Stokes teoremi
source: content/N2-multivariable-calculus/16-differential-forms/06-df-stokes-cubes.md
source_hash: "23ca99ba"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $k$-formun integralini almak için $k$ boyutlu ve yönü olan bir kümeye ihtiyacımız var. Bu tür kümelerin en basiti $[0, 1]^k$ küpünün görüntüleridir.

## Küpler ve integralleri

::: definition def:singular-cube (Tekil küp)
$k \ge 1$ olsun. Pürüzsüz bir $c \colon [0, 1]^k \to U$ dönüşümüne $U$ içinde $k$ boyutlu bir **tekil küp** (singular cube), yani tekil bir $k$-küp denir. Pürüzsüz olmak, $c$'nin $[0, 1]^k$'yi içeren bir açık kümede pürüzsüz bir dönüşüme genişlemesi demektir. Tekil bir $0$-küp, $U$'nun bir noktasıdır. Tam sayı katsayılı tekil $k$-küplerin $m_1 c_1 + \dots + m_r c_r$ biçimindeki biçimsel toplamına **küp zinciri** (chain of cubes) denir.
:::

::: lean def:singular-cube
:::

Tekil sözcüğü, $c$'nin birebir olmak zorunda olmadığını söyler: görüntü bir eğri ya da bir nokta olabilir. $[0, 1]$ üzerindeki bir eğri tekil bir 1-küptür, birim kare üzerindeki bir yüzey yaması da tekil bir 2-küptür. $[0, 1]^k$'nin birim dönüşümü $I^k$, $\mathbb{R}^k$ içinde tekil bir $k$-küptür.

::: definition def:integral-form-cube (Bir formun küp üzerindeki integrali)
$k \ge 1$ olsun, $\omega$, $U$ üzerinde sürekli bir $k$-form olsun ve $c$, $U$ içinde tekil bir $k$-küp olsun. $c^{*} \omega$ geri çekmesi, $[0, 1]^k$ üzerinde $k$ dereceli bir formdur ve $\omega$'nın $c$ üzerindeki integrali şudur:
$$ \int_c \omega = \int_{[0, 1]^k} c^{*} \omega , $$ {#eq:df-integral-cube}
burada sağ taraf @eq:df-integral-top içindeki gibidir. Tekil bir 0-küp, yani bir $\mathbf{p}$ noktası, ve bir $f$ fonksiyonu için integral $f(\mathbf{p})$'dir. Bir zincir üzerinde $\int_{m_1 c_1 + \dots + m_r c_r} \omega = m_1 \int_{c_1} \omega + \dots + m_r \int_{c_r} \omega$ olur.
:::

::: lean def:integral-form-cube
:::

$k = 1$ için bu, $c$ eğrisi boyunca @eq:df-line-integral içindeki eğrisel integraldir. $\mathbb{R}^3$ içinde $k = 2$ için $\omega$, $\mathbf{F}$'nin akı formu olsun. @eq:df-pullback-value ve @eq:df-two-form-flux gereğince $c^{*} \omega = \mathbf{F}(c) \cdot (c_u \times c_v) \, du \wedge dv$ olur. Yani $\int_c \omega$, @def:flux-integral içindeki gibi, $\mathbf{F}$'nin $c_u \times c_v$ normaliyle $c$ yamasından geçen akısıdır.

## Sınır

Bir küpün sınırı, bir boyut eksik küplerden oluşan bir zincirdir. $1 \le i \le k$ ve $\alpha \in \{0, 1\}$ için $c$'nin $(i, \alpha)$ yüzü, şu tekil $(k - 1)$-küptür:
$$ c_{(i, \alpha)}(t_1, \dots, t_{k-1}) = c(t_1, \dots, t_{i-1}, \alpha, t_i, \dots, t_{k-1}) , $$ {#eq:df-face}
burada $\alpha$'yı $i$. yere koyarız. $c$'nin sınırı şu zincirdir:
$$ \partial c = \sum_{i=1}^{k} \sum_{\alpha = 0, 1} (-1)^{i + \alpha} \, c_{(i, \alpha)} . $$ {#eq:df-cube-boundary}
Bir 1-küp için $\partial c = c(1) - c(0)$ olur: bitiş noktası eksi başlangıç noktası. $I^2$ karesi için işaretleriyle birlikte dört yüz, saat yönünün tersine dolaşılan dört kenardır (@fig:df-cube-boundary).

::: figure fig:df-cube-boundary {fig=n2-cube-boundary width=0.6}
$I^2$ birim karesi ve dört yüzü. $(i, \alpha)$ yüzü $t_i$ koordinatını $\alpha$'da sabitler, öbür koordinatın yönünde ilerler ve $(-1)^{i + \alpha}$ işaretini taşır. İşaretlerle birlikte alt ve sağ kenar ileri, üst ve sol kenar geri doğru ilerler. Böylece sınır saat yönünün tersine dolaşır.
:::

## Teorem

::: theorem thm:stokes-cube (Küpler için Stokes teoremi) {lean="none: the statement uses the boundary of a singular cube, which this library has not defined yet"}
$k \ge 1$ olsun, $\omega$, $U$ üzerinde $C^1$ sınıfından bir $(k - 1)$-form olsun ve $c$, $U$ içinde tekil bir $k$-küp olsun. O zaman
$$ \int_c d\omega = \int_{\partial c} \omega . $$ {#eq:df-stokes-cube}
:::

::: proof
Önce $c = I^k$ olsun, yani $[0, 1]^k$'nin birim dönüşümü olan, $\mathbb{R}^k$ içindeki küp. $\mathbb{R}^k$ üzerindeki bir $(k - 1)$-form, $f \, dx_1 \wedge \dots \wedge \widehat{dx_i} \wedge \dots \wedge dx_k$ terimlerinin toplamıdır. Burada şapka, $dx_i$ çarpanının çıkarıldığını gösterir. @eq:df-stokes-cube eşitliğinin iki tarafı da $\omega$'da doğrusaldır, bu yüzden $\omega$'yı böyle bir terime eşit alın. $d\omega = \sum_j f_{x_j} \, dx_j \wedge dx_1 \wedge \dots \wedge \widehat{dx_i} \wedge \dots \wedge dx_k$ ifadesinde yalnızca $j = i$ kalır ve $dx_i$'yi $i$. yere taşımak $i - 1$ çarpanın üzerinden geçer. Fubini teoremiyle (@thm:fubini-box), önce $x_i$ değişkenine göre integral alarak, ve analizin temel teoremiyle (@thm:ftc-second) şunu buluruz:
$$ \int_{I^k} d\omega = (-1)^{i-1} \int_{[0, 1]^k} f_{x_i} = (-1)^{i-1} \int_{[0, 1]^{k-1}} \big( f(\dots, 1, \dots) - f(\dots, 0, \dots) \big) , $$
burada $f(\dots, \alpha, \dots)$ ifadesinde $i$. yerde $\alpha$, öbür yerlerde $t_1, \dots, t_{k-1}$ bulunur. Şimdi sınıra bakalım. $(j, \alpha)$ yüzünde $x_j$ koordinatı $\alpha$ sabitidir, bu yüzden $dx_j$'nin geri çekmesi 0'dır. $j \ne i$ için $\omega$ formu $dx_j$'yi içerir ve yüze geri çekmesi 0'dır. $j = i$ için yüz, $x_1, \dots, \widehat{x_i}, \dots, x_k$'yi $t_1, \dots, t_{k-1}$'ye götürür ve $\omega$'nın geri çekmesi $f(\dots, \alpha, \dots) \, dt_1 \wedge \dots \wedge dt_{k-1}$'dir. $\alpha = 1$ için $(-1)^{i+1}$ ve $\alpha = 0$ için $(-1)^i$ işaretleriyle şunu elde ederiz:
$$ \int_{\partial I^k} \omega = (-1)^{i+1} \int_{[0, 1]^{k-1}} f(\dots, 1, \dots) + (-1)^{i} \int_{[0, 1]^{k-1}} f(\dots, 0, \dots) , $$
bu da aynı sayıdır.

Şimdi $c$ tekil bir $k$-küp olsun. @thm:pullback-commutes-d ve ilk adım gereğince şunu elde ederiz:
$$ \int_c d\omega = \int_{I^k} c^{*}(d\omega) = \int_{I^k} d(c^{*} \omega) = \int_{\partial I^k} c^{*} \omega . $$
$c$'nin $(i, \alpha)$ yüzü $c \circ I^k_{(i, \alpha)}$'dır, bu yüzden $\int_{I^k_{(i, \alpha)}} c^{*} \omega = \int_{[0, 1]^{k-1}} (c \circ I^k_{(i, \alpha)})^{*} \omega = \int_{c_{(i, \alpha)}} \omega$ olur. Yüzler üzerinden işaretleriyle toplayın ve $\int_{\partial c} \omega$'yı elde edin.
:::

## Dört teorem yeniden

Teorem, @fig:df-stokes-unified içindeki resimde olduğu gibi, @eq:df-four-theorems içindeki dört teoremi küpler için içerir.

- $k = 1$, bir 0-form $f$ ve bir $c$ eğrisi için teorem $\int_c df = f(c(1)) - f(c(0))$ olur: gradyan teoremi.
- $\mathbb{R}^2$ içinde $k = 2$ ve $\omega = P \, dx + Q \, dy$ için $d\omega = (Q_x - P_y) \, dx \wedge dy$ olur. $c$, $D = c([0, 1]^2)$ üzerine bir difeomorfizma ve $\det Dc > 0$ ise @eq:df-cov-forms sol tarafı $\iint_D (Q_x - P_y) \, dA$ hâline getirir. Sağ taraf ise $\partial D$ çevresinde, saat yönünün tersine alınan eğrisel integraldir. Bu, $D$ için Green teoremidir.
- $\mathbb{R}^3$ içinde $k = 2$ ve $\mathbf{F}$'nin iş formu $\omega$ için $d\omega$, $\operatorname{curl} \mathbf{F}$'nin akı formudur. Teorem, birim kare üzerindeki $c$ yaması için Stokes teoremidir (@thm:stokes-patch).
- $k = 3$, $c(\mathbf{t}) = (a_1 + (b_1 - a_1) t_1, \ a_2 + (b_2 - a_2) t_2, \ a_3 + (b_3 - a_3) t_3)$ kutusu ve $\mathbf{F}$'nin akı formu $\omega$ için $d\omega = \operatorname{div} \mathbf{F} \, dx \wedge dy \wedge dz$ olur. $(1, 0)$ yüzü $x = a_1$ düzleminde yatar, normali $c_{t_2} \times c_{t_3}$, $+\mathbf{e}_1$ yönündedir ve işareti $-1$'dir. Bu yüzden yüz, $-\mathbf{e}_1$ dış normaliyle sayılır; aynısı öbür beş yüz için de geçerlidir. Bu, kutu için Gauss teoremidir (@thm:gauss-box).

::: check chk:df-stokes-cube
1. @thm:stokes-cube teoremini $c = I^2$ ve $\omega = x \, dy$ için kontrol edin: iki tarafı da hesaplayın.
2. Tekil bir 3-küpün kaç yüzü vardır? $(1, 0)$, $(2, 1)$ ve $(3, 1)$ yüzlerinin işaretlerini yazın.
:::
