---
title: Üç terim
source: content/N16-ergodic-theory/11-multiple-recurrence/04-fmr-roth.md
source_hash: "75fd8ca3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Üç terim için ortalamalar bütün sistemi görmez. Yalnızca Kronecker çarpanını, yani özfonksiyonların ürettiği kısmı görürler. Bu çarpan üzerinde her yörünge tümüyle sınırlıdır, dolayısıyla @thm:fmr-compact uygulanabilir.

::: theorem thm:fmr-roth (Üçlü dönüşler)
$(X, \mathcal{B}, \mu, T)$ ergodik olsun. Dönüşümün tersinir, uzayın da standart olması gerekmez. $\mathcal{K}$, Kronecker çarpanının σ-cebiri olsun.

1. Sınırlı ölçülebilir $f$ ve $g$ için
$$ \frac1N \sum_{n=0}^{N-1} \Big( U^n f \cdot U^{2n} g - U^n \mathbb{E}[f \mid \mathcal{K}] \cdot U^{2n} \mathbb{E}[g \mid \mathcal{K}] \Big) \to 0 \quad \text{şurada: } L^2(\mu) . $$ {#eq:fmr-characteristic}
2. $\mu(A) > 0$ ise @eq:fmr-positive, $k = 3$ için sağlanır.
:::

::: proof
*Madde 1, indirgeme.* $f' = \mathbb{E}[f \mid \mathcal{K}]$ ve $g' = \mathbb{E}[g \mid \mathcal{K}]$ yazalım. Bu fonksiyonlar sınırlıdır ve
$$ U^n f \, U^{2n} g - U^n f' \, U^{2n} g' = U^n(f - f') \, U^{2n} g + U^n f' \, U^{2n}(g - g') . $$
Koşullu beklenen değer, $L^2(X, \mathcal{K}, \mu)$ üzerine ortogonal izdüşümdür (@thm:cexp-l2-projection). Bu uzay $H_d$'dir (@lem:kpm-algebra) ve $H_c$ onun ortogonal tümleyenidir. Demek ki $f - f'$ ve $g - g'$, $H_c$'dedir. Şunu ispatlamak yeterlidir: $f$ ve $g$ sınırlıysa ve bunlardan biri $H_c$'deyse, $u_n = U^n f \cdot U^{2n} g$'nin ortalamaları $L^2(\mu)$'de $0$'a yakınsar.

*Farklar.* $h \ge 0$ olsun. $u_{n+h} \overline{u_n}$'nin bütün çarpanları $U^n$ içerir ve $T^n$ integrali korur. Demek ki
$$ \langle u_{n+h}, u_n \rangle = \int \big( U^h f \cdot \overline{f} \big) \cdot U^n \big( U^{2h} g \cdot \overline{g} \big) \, d\mu . $$ {#eq:fmr-roth-differences}
$T$ ergodik olduğundan ortalama ergodik teorem (@thm:bkh-von-neumann), $n$ üzerinden ortalamaların integrallerin çarpımına yakınsadığını söyler. Bu çarpım $\langle U^h f, f \rangle \, \langle U^{2h} g, g \rangle$'dir. Demek ki @lem:wmx-van-der-corput içindeki $\gamma_h$ sayısı bunun mutlak değeridir.

*Farklar üzerinden ortalamalar.* $f \in H_c$ olsun. O zaman $\gamma_h \le \lVert g \rVert^2 \, \lvert \langle U^h f, f \rangle \rvert$'dir. @prop:kpm-splitting gereğince $\langle U^h f, f \rangle$ sayıları yoğunlukta $0$'a yakınsar, dolayısıyla mutlak değerlerinin ortalamaları $0$'a yakınsar (@lem:wmx-density-one). Bunun yerine $g \in H_c$ olsun ve $b_m = \lvert \langle U^m g, g \rangle \rvert$ olsun. O zaman $\gamma_h \le \lVert f \rVert^2 \, b_{2h}$'dir. $b_m$ sayıları negatif değildir, dolayısıyla
$$ \frac1H \sum_{h=0}^{H-1} b_{2h} \le 2 \cdot \frac{1}{2H} \sum_{m=0}^{2H-1} b_m \to 0 . $$ {#eq:fmr-double-times}
Her iki durumda da @lem:wmx-van-der-corput iddiayı verir.

*Madde 2.* $f = \mathbb{E}[1_A \mid \mathcal{K}]$ olsun. O zaman $0 \le f \le 1$ ve $\int f \, d\mu = \mu(A) > 0$'dır. $1_A, 1_A$ çifti için @eq:fmr-characteristic ifadesinin $1_A$ fonksiyonuyla iç çarpımını alalım. $\mu(A \cap T^{-n}A \cap T^{-2n}A)$'nın ortalamaları ile $\int 1_A \, U^n f \, U^{2n} f \, d\mu$'nün ortalamaları arasındaki fark $0$'a yakınsar. $T^{-1}\mathcal{K} \subseteq \mathcal{K}$ olduğundan $U^n f \, U^{2n} f$ fonksiyonu $\mathcal{K}$-ölçülebilirdir. Demek ki son integral $\int f \, U^n f \, U^{2n} f \, d\mu$'dür. $f \in H_d$ olduğundan $f$'nin yörüngesi tümüyle sınırlıdır. @thm:fmr-compact gereğince ortalamaların alt limiti pozitiftir.
:::

::: corollary cor:fmr-roth-integers (Roth teoremi)
$E \subseteq \mathbb{Z}$ ve $d^*(E) > 0$ olsun. O zaman $E$, $n \ge 1$ olmak üzere üç $a, a + n, a + 2n$ sayısı içerir.
:::

::: proof
@thm:fmr-roth içindeki madde 2 ergodik sistemler için doğrudur. @prop:fmr-ergodic-reduction gereğince bütün sistemler için doğrudur. Bunun yeterli olduğunu @eq:fmr-positive koşulundan sonra gördük.
:::

Roth teoreminin ispatı tamamlandı. Yalnızca üç terimi isteyen bir okur @sec:fmr-after ile devam edebilir.

## Limit bir alandır

::: example ex:fmr-area (Bir aralık için alan)
Çemberin irrasyonel bir dönmesini ve $A = [0, 0.1)$'i alın. @eq:fmr-rotation-mean gereğince ortalamalar $\int_0^1 c(t) \, dt$'ye yakınsar. Bu, $x$, $x + t$ ve $x + 2t$'nin $A$'da olduğu $(x, t)$ ikililerinin kümesinin alanıdır. Demek ki limit, $A$ içindeki üç terimli aritmetik dizilerin hepsini sayar. Küme, @fig:fmr-kronecker içindeki gibi, köşeleri $(0, 0)$, $(0, 0.05)$, $(0.1, 0)$ ve $(0.1, -0.05)$ olan bir paralelkenardır. Alanı $0.1 \cdot 0.05 = 0.005$'tir.
:::

::: figure fig:fmr-kronecker {fig=n16-fmr-kronecker width=0.95 panels=2}
@ex:fmr-area içindeki $(x, t)$ ikilileri. Solda: paralelkenar. Her $t$ için satırın genişliği $c(t)$'dir. Sağda: $\alpha = \sqrt2 - 1$ ile $t = n\alpha$'nın $1$ modülünde ilk $200$ değeri ve her biri için $c(t)$ genişliği.
:::

## Bu neden dört terim için yetmez

::: example ex:fmr-four-terms (Dört terim Kronecker çarpanından fazlasını görür)
$\alpha$ irrasyonel olsun ve simit üzerinde $F(x, y) = (x + \alpha, y + x)$ olsun. Tümevarımla
$$ F^n(x, y) = \Big( x + n\alpha, \; y + nx + \frac{n(n-1)}{2} \alpha \Big) . $$ {#eq:fmr-skew-powers}
$f(x, y) = e^{2\pi i y}$ olsun. @ex:kpm-skew gereğince $f \in H_c$'dir, dolayısıyla $\mathbb{E}[f \mid \mathcal{K}] = 0$'dır. Sabit tutulan $(x, y)$ için $F^n(x, y)$'nin ikinci koordinatı $q(n)$, $1$ modülünde indirgemeden önce, $n$'nin derecesi $2$ olan bir polinomudur. Demek ki üçüncü farkları $0$'dır, yani $q(0) - 3q(n) + 3q(2n) - q(3n) = 0$'dır. Böylece bütün $n$'ler için
$$ f \cdot U^n \big( \overline{f}^{\,3} \big) \cdot U^{2n} \big( f^3 \big) \cdot U^{3n} \overline{f} = 1 . $$ {#eq:fmr-four-terms}
Bu çarpımın ortalamaları $1$'dir. Ama $f$, $\overline{f}^{\,3}$, $f^3$ ve $\overline{f}$ fonksiyonlarının dördünün de Kronecker çarpanı üzerine izdüşümü $0$'dır. Demek ki @eq:fmr-characteristic ifadesinin üç fonksiyon ve $n, 2n, 3n$ zamanları için bir benzeri yoktur.
:::

Host ve Kra, her uzunluk için $\mathcal{K}$'nin rolünü üstlenen daha büyük bir çarpan buldu (@sec:fmr-after). Furstenberg'in ispatı başka bir yol tutar. @eq:fmr-positive özelliğinin her çarpandan daha büyük bir çarpana tırmandığını ve sonunda bütün sisteme ulaştığını gösterir.

::: check chk:fmr-roth
1. Madde 1'in ispatı $T$'nin ergodik olduğunu nerede kullanır?
2. $T$ zayıf karıştırıcı olsun. $\mathcal{K}$ nedir ve madde 1 ne söyler?
3. $q(n) = n(n-1)$ için $q(0) - 3q(n) + 3q(2n) - q(3n) = 0$ olduğunu doğrulayın.
:::
