---
title: "Weyl dizileri"
source: content/N12-spectral-theory/08-essential-spectrum/03-essp-weyl-sequences.md
source_hash: "4a680d07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir özvektör $(A - \lambda) x = 0$'ı sağlar. Spektrumun bir noktası için yalnızca $(A - \lambda) x$'in küçük olduğu vektörler gerekir; esas spektrumun bir noktası için ise farklı yönlerde sonsuz sayıda böyle vektör gerekir.

::: definition def:essp-weyl-sequence (Weyl dizisi)
$A$ öz-eşlenik ve $\lambda \in \mathbb{R}$ olsun. $D(A)$'da, $\lVert (A - \lambda) x_n \rVert \to 0$ olan ortonormal bir $(x_n)$ dizisine $\lambda$ için bir **Weyl dizisi** (Weyl sequence) denir. $x_n \rightharpoonup 0$ ve $\lVert (A - \lambda) x_n \rVert \to 0$ olan $x_n \in D(A)$ birim vektörlerinin bir dizisine $\lambda$ için bir **tekil Weyl dizisi** (singular Weyl sequence) denir.
:::

Ortonormal bir dizi $0$'a zayıf yakınsar, çünkü Bessel eşitsizliği (@prop:hilb-bessel) gereğince $\sum_n |\langle y, x_n \rangle|^2 \le \lVert y \rVert^2$'dir. Demek ki her Weyl dizisi bir tekil Weyl dizisidir. Bir sonraki teorem için “Weyl ölçütü” adı standarttır; bu, N8'deki düzgün dağılım ölçütü değildir.

::: theorem thm:essp-weyl-criterion (Weyl ölçütü)
$A$ öz-eşlenik ve $\lambda \in \mathbb{R}$ olsun.

1. $\lambda \in \sigma(A)$, ancak ve ancak $\lVert (A - \lambda) x_n \rVert \to 0$ olan $x_n \in D(A)$ birim vektörleri varsa geçerlidir.
2. Şunlar denktir: (a) $\lambda \in \sigma_{ess}(A)$; (b) $\lambda$ için bir Weyl dizisi vardır; (c) $\lambda$ için bir tekil Weyl dizisi vardır.
:::

::: proof
$I_n = (\lambda - \frac1n, \lambda + \frac1n)$ olsun. Bir $x \in \operatorname{ran} E(I_n)$ vektörü için $\mu_x(\mathbb{R} \setminus I_n) = 0$'dır. Demek ki $x \in D(A)$'dır ve @eq:spub-unbounded-norm gereğince
$$ \lVert (A - \lambda) x \rVert^2 = \int_{I_n} (t - \lambda)^2 \, d\mu_x(t) \le \frac{1}{n^2} \lVert x \rVert^2 . $$ {#eq:essp-small-interval}

*Madde 1.* $\lambda \in \rho(A)$ ise $x \in D(A)$ için $\lVert x \rVert = \lVert R(\lambda) (\lambda - A) x \rVert \le \lVert R(\lambda) \rVert \lVert (A - \lambda) x \rVert$'tir, dolayısıyla birim vektörler için $\lVert (A - \lambda) x_n \rVert$, $0$'a yakınsayamaz. $\lambda \in \sigma(A)$ ise @prop:spub-spectrum-support gereğince $E(I_n) \ne 0$'dır. Bir $x_n \in \operatorname{ran} E(I_n)$ birim vektörü için @eq:essp-small-interval gereğince $\lVert (A - \lambda) x_n \rVert \le \frac1n$'dir.

*(a), (b)'yi gerektirir.* @prop:essp-characterization gereğince her $\operatorname{ran} E(I_n)$ sonsuz boyutludur. Demek ki $x_1, \ldots, x_{n-1}$'e ortogonal bir $x_n \in \operatorname{ran} E(I_n)$ birim vektörü seçebiliriz. O zaman $(x_n)$ ortonormaldir ve $\lVert (A - \lambda) x_n \rVert \le \frac1n$'dir.

*(b), (c)'yi gerektirir*: yukarıdaki gibi, Bessel eşitsizliği gereğince.

*(c), (a)'yı gerektirir.* $(x_n)$ bir tekil Weyl dizisi olsun. 1. madde gereğince $\lambda \in \sigma(A)$'dır. $\lambda \in \sigma_d(A)$ olduğunu varsayın. @prop:essp-characterization gereğince $P = E((\lambda - \varepsilon, \lambda + \varepsilon))$ sonlu ranklı olacak biçimde bir $\varepsilon > 0$ vardır. $e_1, \ldots, e_m$, $\operatorname{ran} P$'nin ortonormal bir tabanı olsun. O zaman $x_n \rightharpoonup 0$ olduğundan $P x_n = \sum_k \langle e_k, x_n \rangle e_k \to 0$'dır. Öte yandan $(\lambda - \varepsilon, \lambda + \varepsilon)$'un dışında $|t - \lambda| \ge \varepsilon$'dur, dolayısıyla
$$ \lVert (A - \lambda) x_n \rVert^2 \ge \int_{|t - \lambda| \ge \varepsilon} (t - \lambda)^2 \, d\mu_{x_n}(t) \ge \varepsilon^2 \lVert (I - P) x_n \rVert^2 . $$
Demek ki $(I - P) x_n \to 0$ da olur ve $1 = \lVert x_n \rVert \le \lVert P x_n \rVert + \lVert (I - P) x_n \rVert \to 0$'dır; bu bir çelişkidir. Demek ki $\lambda \in \sigma_{ess}(A)$'dır.
:::

Sınırlı operatörler için @def:sptr-approximate tanımındaki gibi, 1. madde öz-eşlenik bir operatörün spektrumunun yaklaşık özdeğerlerden oluştuğunu söyler. 2. madde, ölçütün en çok kullanılan biçimidir: $\lambda$'yı $\sigma_{ess}$'e koymak için, neredeyse çözüm olan ve sonsuza doğru uzaklaşan ya da gittikçe hızlı salınan test fonksiyonları kurun.

::: example ex:essp-cutoff-waves (Gittikçe büyük ölçeklerde kesilen dalgalar)
$H^2(\mathbb{R})$ üzerinde $H_0 = -\frac{d^2}{dx^2}$ ve $k \ge 0$ ile $\lambda = k^2$ olsun. $\lVert \varphi \rVert = 1$ olan gerçek değerli bir $\varphi \in C_c^\infty(-1, 1)$'i sabit tutun ve şunu alın:
$$ u_n(x) = L_n^{-1/2} \varphi \Big( \frac{x - c_n}{L_n} \Big) e^{ikx} , \qquad L_n = 2^n , \quad c_n = 4^n . $$
O zaman $\lVert u_n \rVert = 1$'dir ve $u_n$, $(4^n - 2^n, 4^n + 2^n)$'nin dışında sıfırdır. $4^{n+1} - 2^{n+1} \ge 4^n + 2^n$ olduğundan bu açık aralıklar ayrıktır, dolayısıyla $(u_n)$ ortonormaldir. $g_n(x) = \varphi((x - c_n)/L_n)$ ile
$$ (H_0 - k^2) u_n = -L_n^{-1/2} (g_n'' + 2ik \, g_n') e^{ikx} , \qquad \lVert (H_0 - k^2) u_n \rVert \le \frac{2k \lVert \varphi' \rVert}{L_n} + \frac{\lVert \varphi'' \rVert}{L_n^2} \to 0 , $$
çünkü $\lVert L_n^{-1/2} g_n' \rVert = L_n^{-1} \lVert \varphi' \rVert$ ve $\lVert L_n^{-1/2} g_n'' \rVert = L_n^{-2} \lVert \varphi'' \rVert$'dir. Demek ki $(u_n)$, $k^2$ için bir Weyl dizisidir (@fig:essp-weyl-sequence). Demek ki $[0, \infty) \subset \sigma_{ess}(H_0)$'dır. $\langle u, H_0 u \rangle = \lVert u' \rVert^2 \ge 0$ olduğundan ayrıca $\sigma(H_0) \subset [0, \infty)$'dur ve bu, $\sigma_{ess}(H_0) = [0, \infty)$ olduğunu Fourier dönüşümü olmadan yeniden ispatlar.
:::

::: figure fig:essp-weyl-sequence {fig=n12-essp-weyl-sequence width=0.95}
(a) $k = 2$ ve $\varphi(x) = c \, e^{-1/(1 - x^2)}$ tümseği için @ex:essp-cutoff-waves örneğindeki $u_1$, $u_2$ ve $u_3$'ün gerçek kısımları: gittikçe daha geniş ve daha alçak, gittikçe daha uzaktaki tümsekler. (b) $\lVert (H_0 - k^2) u_n \rVert$ normu, logaritmik ölçeklerde $L_n = 2^n$'ye göre. Kesikli doğru olan $4 \lVert \varphi' \rVert / L_n$ gibi düşer.
:::

::: check chk:essp-weyl-sequences
1. Bütün $n$ için $c_n = 0$ olan $u_n$ dizisi neden bir Weyl dizisi değildir? Bir tekil Weyl dizisi midir?
2. $A$, sonsuz katlı bir $\lambda$ özdeğeri olan sınırlı bir operatör olsun. $\lambda$ için bir Weyl dizisi verin.
:::
