---
title: "Formlar: KLMN teoremi ve Hardy eşitsizliği"
source: content/N12-spectral-theory/07-perturbation-theory/04-krel-klmn.md
source_hash: "85ff6d58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$'teki $-c/|x|^2$ potansiyeli $L^2 + L^\infty$'da değildir (@exr:krel-power) ve delta potansiyeli bir fonksiyon değildir. İkisi de formlar anlamında $-\Delta$ ile karşılaştırıldığında küçüktür. $A \ge 0$ öz-eşlenik, kapalı formu $q$ ve form tanım kümesi $Q(q) = D(A^{1/2})$ olsun (@thm:qfrm-representation).

::: theorem thm:krel-klmn (KLMN teoremi)
$\beta$, $Q(q)$ üzerinde, bir $a < 1$ ve bir $b \ge 0$ için şunu sağlayan simetrik bir yarı çift doğrusal form olsun:
$$ |\beta(u)| \le a \, q(u) + b \lVert u \rVert^2 \qquad (u \in Q(q)) $$ {#eq:krel-form-bound}
O zaman $Q(q)$ üzerindeki $q + \beta$ kapalıdır ve $-b$ ile alttan sınırlıdır. Demek ki $D(C) \subset Q(q)$ ve $u \in Q(q)$, $v \in D(C)$ için $\langle u, C v \rangle = q(u, v) + \beta(u, v)$ olan tek bir öz-eşlenik $C \ge -b$ operatörü vardır. $q$ formunun her öz tanım kümesi, $q + \beta$ formunun da bir öz tanım kümesidir.
:::

Bu, adını Kato, Lions, Lax, Milgram ve Nelson'dan alan **KLMN teoremi**dir. Gerçek değerli bir $V$ fonksiyonu için $\beta(u, v) = \int V \bar u v$ ise @thm:krel-klmn teoremindeki $C$ operatörünü $A \dotplus V$ ile gösteririz; bu, @exr:qfrm-form-sum alıştırmasının gösterimini genişletir. $A = -\Delta$ olduğunda onu $-\Delta + V$ ile gösteririz.

::: proof
@eq:krel-form-bound gereğince $(q + \beta)(u) \ge (1 - a) q(u) - b \lVert u \rVert^2 \ge -b \lVert u \rVert^2$'dir. $q$'nun $\lVert u \rVert_q^2 = q(u) + \lVert u \rVert^2$ ve $q + \beta$'nın $\lVert u \rVert_{q + \beta}^2 = (q + \beta)(u) + (1 + b) \lVert u \rVert^2$ form normlarını alın. Yine @eq:krel-form-bound gereğince
$$ (1 - a) \lVert u \rVert_q^2 \le \lVert u \rVert_{q + \beta}^2 \le (1 + a + 2b) \lVert u \rVert_q^2 . $$
Demek ki iki norm $Q(q)$ üzerinde denktir. $Q(q)$ birincisine göre, dolayısıyla ikincisine göre de tamdır ve $q + \beta$ kapalıdır. Denk normların yoğun alt uzayları aynıdır; bu, formların öz tanım kümelerini verir. $C$'yi @thm:qfrm-representation verir.
:::

$H^2(\mathbb{R}^n)$ üzerindeki $A = -\Delta$ için $A^{1/2}$, $2\pi |\xi|$ çarpanıdır (@prop:spub-laplacian), dolayısıyla $Q(q) = H^1(\mathbb{R}^n)$ ve $q(u) = \int 4\pi^2 |\xi|^2 |\hat u|^2 \, d\xi = \lVert \nabla u \rVert^2$'dir. @thm:qfrm-representation teoreminin 2. maddesi gereğince $H^2$ formun bir öz tanım kümesidir; $H^2$'nin daha güçlü normuna göre $H^2$'de yoğun olan $C_c^\infty(\mathbb{R}^n)$ de öyledir (@prop:ubd-laplacian-core).

## Hardy eşitsizliği

::: theorem thm:krel-hardy (Hardy eşitsizliği)
$n \ge 3$ olsun. Her $u \in H^1(\mathbb{R}^n)$ için
$$ \int_{\mathbb{R}^n} \frac{|u(x)|^2}{|x|^2} \, dx \le \frac{4}{(n - 2)^2} \int_{\mathbb{R}^n} |\nabla u(x)|^2 \, dx , $$ {#eq:krel-hardy}
ve daha küçük hiçbir sabit bütün $u \in H^1(\mathbb{R}^n)$ için geçerli değildir.
:::

Bu eşitsizliğe **Laplasyen için Hardy eşitsizliği** (Hardy's inequality for the Laplacian) denir. $\mathbb{R}^3$'te sabit $4$'tür.

::: proof
$u \in C_c^\infty(\mathbb{R}^n)$, $c = \frac{n - 2}{2}$ ve $F(x) = x / |x|^2$ olsun; öyle ki $x \ne 0$ için $|F|^2 = |x|^{-2}$ ve $\operatorname{div} F = (n - 2) |x|^{-2}$ olur. $2 \operatorname{Re}(\bar u \nabla u) = \nabla |u|^2$ olduğundan
$$ 0 \le \int |\nabla u + c F u|^2 = \int |\nabla u|^2 + c^2 \int \frac{|u|^2}{|x|^2} + c \int F \cdot \nabla |u|^2 . $$
Son terime $\{|x| > \varepsilon\}$ üzerinde kısmi integrasyon uygulayın. Sınır terimi en çok, $\varepsilon^{-1} \sup |u|^2$ ile kürenin $\omega \varepsilon^{n-1}$ alanının çarpımıdır; bu ise $n \ge 3$ olduğundan $\varepsilon \to 0$ iken $0$'a yakınsar. Demek ki $c \int F \cdot \nabla |u|^2 = -c(n - 2) \int |u|^2 |x|^{-2} = -2c^2 \int |u|^2 |x|^{-2}$'dir ve eşitsizlik $c^2 \int |u|^2 |x|^{-2} \le \int |\nabla u|^2$, yani @eq:krel-hardy olur. $u \in H^1$ için, $H^1$'de $u_k \to u$ olan ve bir alt dizi için hemen her yerde yakınsayan $u_k \in C_c^\infty$ seçin (@prop:lsp-riesz-subsequence). Fatou lemması $u$ için @eq:krel-hardy eşitsizliğini verir.

*Sabit.* $0 < \varepsilon < 1$ için $u_\varepsilon(x) = \varphi(|x|)$ olsun; burada $r < 1$ için $\varphi(r) = r^{\varepsilon - c} (1 - r)$ ve $r \ge 1$ için $\varphi = 0$'dır. O zaman $u_\varepsilon \in H^1(\mathbb{R}^n)$'dir ve kutupsal koordinatlarla
$$ \begin{gathered} \int \frac{|u_\varepsilon|^2}{|x|^2} = \omega \int_0^1 r^{2\varepsilon - 1} (1 - r)^2 \, dr = \frac{\omega}{\varepsilon (2\varepsilon + 1)(2\varepsilon + 2)} , \\ \int |\nabla u_\varepsilon|^2 = \omega \int_0^1 r^{2\varepsilon - 1} \big( (\varepsilon - c) - (\varepsilon - c + 1) r \big)^2 \, dr . \end{gathered} $$
İkinci integral, $\omega (\varepsilon - c)^2 / 2\varepsilon$ ile $\varepsilon \to 0$ iken sınırlı kalan bir terimin toplamıdır. Demek ki sağdaki integralin soldakine oranı $c^2$'ye yakınsar (@fig:krel-hardy) ve $1/c^2$'den küçük hiçbir sabit işe yaramaz.
:::

::: figure fig:krel-hardy {fig=n12-krel-hardy width=0.95}
(a) $\mathbb{R}^3$'teki $u_\varepsilon$ ailesinin $\varphi(r) = r^{\varepsilon - 1/2} (1 - r)$ radyal profilleri, $\varepsilon = 0.4$, $0.2$ ve $0.1$ için, $r = 0.1$'de $1$ değerini alacak biçimde ölçeklenmiş. (b) $\int |\nabla u_\varepsilon|^2 / \int |u_\varepsilon|^2 |x|^{-2}$ oranı, $\varepsilon$'a göre. $(\varepsilon + \frac12)^2$'ye eşittir ve $\varepsilon \to 0$ iken, en iyi sabit olan $4$'ün tersine, $c^2 = \frac14$'e azalır.
:::

::: example ex:krel-inverse-square ($\mathbb{R}^3$'te $-c/|x|^2$ potansiyeli)
$c > 0$ ile $H^1(\mathbb{R}^3)$ üzerinde $\beta(u) = -c \int |u|^2 |x|^{-2}$ olsun. @eq:krel-hardy gereğince $|\beta(u)| \le 4c \lVert \nabla u \rVert^2$'dir.

$c < \frac14$ için @eq:krel-form-bound, $a = 4c < 1$ ve $b = 0$ ile geçerlidir. KLMN teoremi gereğince $-\Delta \dotplus (-c/|x|^2)$ öz-eşlenik ve $\ge 0$'dır ve $C_c^\infty(\mathbb{R}^3)$ formun bir öz tanım kümesidir.

$c > \frac14$ için en iyi sabit, $\lVert \nabla u \rVert^2 < c \int |u|^2 |x|^{-2}$ olan bir $u \in H^1$ verir, dolayısıyla $(q + \beta)(u) < 0$'dır. $u_\lambda(x) = u(\lambda x)$ için iki integral de $\lambda^{2 - 3}$ ile, $\lVert u_\lambda \rVert^2$ ise $\lambda^{-3}$ ile ölçeklenir, dolayısıyla $\lambda \to \infty$ iken $(q + \beta)(u_\lambda) / \lVert u_\lambda \rVert^2 = \lambda^2 (q + \beta)(u) / \lVert u \rVert^2 \to -\infty$'dur. Form alttan sınırlı değildir, dolayısıyla alttan sınırlı hiçbir öz-eşlenik operatörün formu bu değildir ve $c = \frac14$ bir eşiktir. @exr:krel-half-line onunla yarı doğru üzerinde karşılaşır.
:::

## Delta potansiyeli

Bir boyutta $|u(0)|^2$, $-\frac{d^2}{dx^2}$'ye göre form anlamında sınırlıdır ve göreli sınırı $0$'dır. Gerçekten de $u \in H^1(\mathbb{R})$ için $|u(0)|^2 = -\int_0^\infty (|u|^2)' \, dx \le 2 \int_0^\infty |u| |u'|$'dür ve aynısı $(-\infty, 0)$ üzerinde de geçerlidir. İkisinin ortalaması, her $\varepsilon > 0$ için $|u(0)|^2 \le \lVert u \rVert \lVert u' \rVert \le \varepsilon \lVert u' \rVert^2 + \frac{1}{4\varepsilon} \lVert u \rVert^2$ verir.

::: proposition prop:krel-delta (Nokta etkileşimi)
$\alpha \in \mathbb{R}$ olsun. $H^1(\mathbb{R})$ üzerindeki $q_\alpha(u) = \lVert u' \rVert^2 + \alpha |u(0)|^2$ formu kapalı ve alttan sınırlıdır. Operatörü olan $H_\alpha$'nın tanım kümesi, $(-\infty, 0)$ ve $(0, \infty)$'a kısıtlamaları $H^2$'de olan ve $u'(0+) - u'(0-) = \alpha u(0)$'ı sağlayan $u \in H^1(\mathbb{R})$ fonksiyonlarından oluşur ve $0$'ın dışında $H_\alpha u = -u''$'dür.
:::

$H_\alpha$'ya $-\frac{d^2}{dx^2} + \alpha \delta$ **nokta etkileşimi** (point interaction) denir; **delta potansiyeli** (delta potential) de denir. İspatı @exr:krel-delta alıştırmasıdır. Sıçrama koşulu, $-u'' + \alpha \delta u = E u$'nun $0$'ın bir yanından öteki yanına integralini almaktan gelir.

::: example ex:krel-delta-bound-state (Delta potansiyelinin bağlı durumu)
$\alpha < 0$ ve $\psi(x) = e^{\alpha |x| / 2} \in H^1(\mathbb{R})$ olsun. $0$'daki tek taraflı türevleri $\pm \frac\alpha2$'dir, dolayısıyla $\psi'(0+) - \psi'(0-) = \alpha = \alpha \psi(0)$ ve $\psi \in D(H_\alpha)$'dır. $0$'ın dışında $-\psi'' = -\frac{\alpha^2}{4} \psi$'dir. Demek ki $-\frac{\alpha^2}{4}$, $H_\alpha$'nın bir özdeğeridir. $\alpha \ge 0$ için form $\ge 0$'dır, dolayısıyla negatif özdeğer yoktur.
:::

::: check chk:krel-klmn
1. $|u(0)|^2 \le \varepsilon \lVert u' \rVert^2 + \frac{1}{4\varepsilon} \lVert u \rVert^2$ eşitsizliğinin ve KLMN teoreminin, $\varepsilon$'un seçimiyle, $\alpha < 0$ için $H_\alpha \ge -\frac{\alpha^2}{4}$ verdiğini gösterin.
2. $\mathbb{R}^5$'te KLMN teoremi, Hardy eşitsizliğiyle birlikte, $-\Delta \dotplus (-c/|x|^2)$'yi hangi $c$ için tanımlar?
:::
