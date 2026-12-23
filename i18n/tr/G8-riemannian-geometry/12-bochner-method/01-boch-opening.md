---
title: "Uzunluğu sabit olan bir form"
source: content/G8-riemannian-geometry/12-bochner-method/01-boch-opening.md
source_hash: "25c01821"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Sigma$, cinsi $2$ olan kompakt bir yüzey ve $\omega$, $\Sigma$ üzerinde sıfırı olmayan bir $1$-form olsun. $\langle \omega^\sharp, Y \rangle = \omega(Y)$ olan $\omega^\sharp$ alanının da sıfırı yoktur. Ama @thm:ggb-poincare-hopf gereğince sıfırların indekslerinin toplamı $\chi(\Sigma) = -2$'dir. Demek ki $\Sigma$ üzerindeki her $1$-formun, kapalı olsun ya da olmasın, bir sıfırı vardır ve hiçbirinin uzunluğu $1$'e eşit bir sabit değildir. Düz simit üzerinde $dx$ ve $dy$'nin uzunluğu $1$'dir. Hangi eğrilik böyle formlara izin verir? @fig:boch-opening içindeki formlar $d\omega = 0$'ı ve ikinci bir denklemi, $\delta\omega = 0$'ı sağlar. Bu kısım $\delta$'yı tanımlar.

## Bir formun uzunluğu

$p \in M$'de $e_1, \dots, e_n$, $T_pM$'nin bir ortonormal tabanı ve $e^1, \dots, e^n$ dual taban olsun. $k$-formların iç çarpımı olarak, $i_1 < \dots < i_k$ olan $e^{i_1} \wedge \dots \wedge e^{i_k}$ formlarını ortonormal yapan iç çarpımı alıyoruz. Bu, dual uzay için @eq:wedge-inner iç çarpımıdır, dolayısıyla tabana bağlı değildir. Toplam yalnızca artan indisler üzerindendir. Demek ki $|e^1 \wedge e^2| = 1$'dir, $\sqrt2$ değildir. $1$-formlar için $|\omega| = |\omega^\sharp|$'tır.

$i_X\beta = \beta(X, \cdot, \dots, \cdot)$ içsel çarpımı, bir kama çarpımının eşleniğidir:
$$ \langle e^i \wedge \alpha, \beta \rangle = \langle \alpha, i_{e_i} \beta \rangle . $$ {#eq:boch-contraction}
Bunu $e^j$'lerin çarpımları için kontrol etmek yeter.

@prop:lcc-induced gereğince koneksiyon formlar üzerinde şöyle etki eder:
$$ (\nabla_X \omega)(Y_1, \dots, Y_k) = X\big( \omega(Y_1, \dots, Y_k) \big) - \sum_j \omega(Y_1, \dots, \nabla_X Y_j, \dots, Y_k) . $$ {#eq:boch-nabla-form}
$\alpha \wedge \beta$ için çarpım kuralını sağlar, $\nabla g = 0$ olduğundan $\langle \alpha, \beta \rangle$ için de sağlar.

Sık sık, $p$'nin yakınında, $p$'de $\nabla e_i = 0$ olan bir ortonormal çatı kullanıyoruz. Böyle bir çatı elde etmek için $T_pM$'nin bir ortonormal tabanını $p$'den çıkan jeodezikler boyunca paralel taşımayla hareket ettirin. Ona *$p$'de paralel* diyoruz.

::: lemma lem:boch-d (Koneksiyonla dış türev)
Her ortonormal çatı için $d\omega = \sum_i e^i \wedge \nabla_{e_i} \omega$'dır.
:::

::: proof
Sağ taraf olan $D\omega$ çatıya bağlı değildir. Fonksiyonlar üzerinde $Df = df$'dir. Çarpım kuralı, bir $\alpha$ $k$-formu için $D(\alpha \wedge \beta) = D\alpha \wedge \beta + (-1)^k \alpha \wedge D\beta$ verir. Bir $f$ fonksiyonu için
$$ (D \, df)(X, Y) = (\nabla_X df)(Y) - (\nabla_Y df)(X) = \operatorname{Hess} f(X, Y) - \operatorname{Hess} f(Y, X) = 0 . $$
@thm:dfm-exterior-derivative gereğince bu kurallar $d$'yi belirler.
:::

## Kodiferansiyel

::: definition def:boch-codifferential (Kodiferansiyel)
$\delta \colon \Omega^k(M) \to \Omega^{k-1}(M)$ **kodiferansiyel**i (codifferential), herhangi bir ortonormal çatı için şudur:
$$ \delta\omega = -\sum_{i=1}^{n} i_{e_i} \nabla_{e_i} \omega $$ {#eq:boch-codifferential}
Bir fonksiyon için $\delta f = 0$'dır.
:::

Bir yönlendirme gerektirmez. Bir $1$-form için $\delta\omega = -\operatorname{div} \omega^\sharp$'tır (@exr:boch-divergence), dolayısıyla $\mathbb{R}^n$'de $-\sum \partial_i \omega_i$'dir. $\omega = df$ için $\delta \, df = -\Delta f$ elde ederiz; burada $\Delta f = \operatorname{div} \operatorname{grad} f$, G4'teki gibi [[laplace-beltrami|Laplace operatörü]]dür.

Biri kompakt destekli olan, aynı dereceden $\alpha, \beta$ formları için şöyle olsun:
$$ (\alpha, \beta) = \int_M \langle \alpha, \beta \rangle \, dV_g , \qquad \|\alpha\|^2 = (\alpha, \alpha) , $$ {#eq:boch-l2}
burada $dV_g$, @eq:rmet-density ile verilen yoğunluktur.

::: proposition prop:boch-adjoint ($\delta$, $d$'nin eşleniğidir)
$\alpha \in \Omega^{k}(M)$ ve $\beta \in \Omega^{k+1}(M)$ olsun ve bunlardan biri kompakt destekli olsun. O zaman $(d\alpha, \beta) = (\alpha, \delta\beta)$'dır. Burada $M$ yönlendirilebilir olmak zorunda değildir.
:::

::: proof
$X$, bütün $Y$'ler için $\langle X, Y \rangle = \langle \alpha, i_Y \beta \rangle$ olan alan olsun. Kompakt desteklidir. $p$'de paralel olan bir çatı alın. $p$'de çarpım kuralı ve @eq:boch-contraction şunu verir:
$$ \begin{aligned} \operatorname{div} X = \sum_i e_i \langle X, e_i \rangle &= \sum_i \langle \nabla_{e_i} \alpha, i_{e_i} \beta \rangle + \sum_i \langle \alpha, i_{e_i} \nabla_{e_i} \beta \rangle \\ &= \langle d\alpha, \beta \rangle - \langle \alpha, \delta\beta \rangle . \end{aligned} $$ {#eq:boch-field}
@lem:boch-d lemmasını kullandık. @prop:lcc-divergence önermesinin 2\. maddesi gereğince $\operatorname{div} X$'in integrali $0$'dır.
:::

Demek ki $\delta\delta = 0$'dır, çünkü kompakt destekli bütün $\alpha$'lar için $(\delta\delta\beta, \alpha) = (\beta, dd\alpha) = 0$'dır.

$M$ yönlendirilmişse @def:wedge-hodge-star ile tanımlanan Hodge yıldızıyla da bir formül vardır. $k$-formlar üzerinde
$$ \delta = (-1)^{n(k+1)+1} \star d \, \star . $$ {#eq:boch-star}
Stokes teoremi gereğince $\int d(\alpha \wedge \star\beta) = 0$'dır, dolayısıyla $\beta \in \Omega^k$ için $(d\alpha, \beta) = \int d\alpha \wedge \star\beta = (-1)^k \int \alpha \wedge d \star \beta$ elde ederiz. $d \star \beta$ formunun derecesi $n - k + 1$'dir ve orada $\star\star = (-1)^{(n-k+1)(k-1)}$'dir. İki işaret @eq:boch-star formülünü verir. Örneğin düzlemde $\omega = x \, dx$ olsun. O zaman $\star\omega = x \, dy$ ve $\star d \star \omega = 1$'dir. İşaret $(-1)^5$'tir ve $\delta\omega = -1 = -\partial_x x$'tir.

## Hodge Laplasyeni

::: definition def:boch-hodge-laplacian (Hodge Laplasyeni)
$\Delta_H = d\delta + \delta d \colon \Omega^k(M) \to \Omega^k(M)$ operatörüne **Hodge Laplasyeni** (Hodge Laplacian) denir.
:::

Fonksiyonlar üzerinde
$$ \Delta_H f = \delta \, df = -\Delta f . $$ {#eq:boch-sign}
Demek ki $\Delta_H$'nin işareti $\Delta$'nınkinin tersidir. @prop:boch-adjoint gereğince, kompakt bir $M$ üzerinde
$$ (\Delta_H \omega, \omega) = \|d\omega\|^2 + \|\delta\omega\|^2 \ge 0 . $$ {#eq:boch-energy}

::: pitfall pit:boch-signs (Hangi Laplasyen?)
Birçok kitap, bizim $\Delta_H$ dediğimiz operatör için $\Delta$ yazar. Bu bölümde $\Delta$ yalnızca fonksiyonlar üzerinde etki eder ve $\Delta = \operatorname{div} \operatorname{grad}$'dır. Bir $\lambda \ge 0$ özdeğeri her zaman $-\Delta$'ya ya da $\Delta_H$'ye aittir.
:::

$dd = 0$ ve $\delta\delta = 0$ olduğundan hem $d$ hem $\delta$, $\Delta_H$ ile değişmelidir. Örneğin $z$, $S^2$ birim küresi üzerinde yükseklik olsun. @ex:stk-cap gereğince $\Delta z = -2z$'dir. Demek ki
$$ \Delta_H z = 2z , \qquad \Delta_H \, dz = d\Delta_H z = 2 \, dz . $$ {#eq:boch-dz}

::: check chk:boch-opening
1. Düzlemde $\omega = x^2 \, dy$ ve $\omega = x^2 \, dx$ için $\delta\omega$ ve $\Delta_H\omega$'yı hesaplayın.
2. $\mathbb{R}^3$'te $|dx \wedge dy + dy \wedge dz|$ nedir?
3. @prop:boch-adjoint neden destekler üzerinde bir koşul gerektirir?
:::
