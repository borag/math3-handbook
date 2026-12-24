---
title: "Çözümler"
source: content/N12-spectral-theory/07-perturbation-theory/solutions.md
source_hash: "9bad8e29"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:krel-opening
1. Kutupsal koordinatlarda $\lVert \psi \rVert^2 = 4\pi \int_0^\infty r^2 e^{-r} \, dr = 8\pi$'dir. $4\pi \int_0^\infty r^{-2} e^{-r} r^2 \, dr = 4\pi$ olduğundan $\frac1r \psi$ fonksiyonu $L^2$'dedir. Demek ki $\Delta \psi = (\frac14 - \frac1r) \psi \in L^2$'dir ve Plancherel teoremi gereğince $(1 + 4\pi^2 |\xi|^2) \hat\psi \in L^2$'dir; bu ise $\psi \in H^2(\mathbb{R}^3)$ demektir. Evet, $\psi / |x| \in L^2$'dir ve normu $2\sqrt\pi$'dir.
2. $\frac{2}{\sqrt\pi \, s} = \frac{3}{2s^2}$ eşitliği $s = \frac{3\sqrt\pi}{4} \approx 1.33$ verir. Oran $\frac{2}{\sqrt\pi \, s} \cdot \frac{2s^2}{3} = \frac{4s}{3\sqrt\pi}$'dir ve $s \to 0$ iken $0$'a yakınsar.
:::

::: answer chk:krel-relative
1. $f(t) = t/(t - i\mu)$ ile $B (A - i\mu)^{-1} = \lambda f(A)$'dır, dolayısıyla @prop:ston-calculus-rules gereğince $c(\mu) = \lambda \sup_{t \in \sigma(A)} |t| / \sqrt{t^2 + \mu^2}$'dir. $A$ sınırlı olmadığından $\sigma(A)$ da sınırlı değildir ve supremum $1$'dir. Demek ki her $\mu$ için $c(\mu) = \lambda$'dır ve @prop:krel-relative-resolvent önermesinin 3. maddesi gereğince göreli sınır $\lambda$'dır.
2. $B (A - i\mu)^{-1}$, $|t|^{1/2} / (t - i\mu)$ ile çarpmadır ve normu $\sup_t (|t| / (t^2 + \mu^2))^{1/2}$'dir. $s = |t|$'nin $s / (s^2 + \mu^2)$ fonksiyonu, $1/(2|\mu|)$ maksimumunu $s = |\mu|$'de alır. Demek ki $c(\mu) = (2|\mu|)^{-1/2}$'dir ve $0$'a yakınsar.
:::

::: answer chk:krel-kato-rellich
1. $\lVert V_1 \rVert_2^2 = 4\pi \int_0^R r^{-2} r^2 \, dr = 4\pi R$'dir, dolayısıyla $\lVert V_1 \rVert_2 = 2\sqrt{\pi R}$ ve $\lVert V_2 \rVert_\infty = 1/R$'dir.
2. $\lVert B x \rVert \le 0 \cdot \lVert A x \rVert + \lVert B \rVert \lVert x \rVert$'tir, dolayısıyla $a = 0$ ve $b = \lVert B \rVert$'dir. 3. madde $A + B \ge m - \lVert B \rVert$ verir; bu, temel sınırdır.
:::

::: answer chk:krel-klmn
1. $u \in H^1(\mathbb{R})$ ve $\varepsilon = 1/|\alpha|$ için $q_\alpha(u) \ge \lVert u' \rVert^2 - |\alpha| \big( \varepsilon \lVert u' \rVert^2 + \frac{1}{4\varepsilon} \lVert u \rVert^2 \big) = -\frac{\alpha^2}{4} \lVert u \rVert^2$'dir. Herhangi bir $\varepsilon < 1/|\alpha|$, $a = |\alpha| \varepsilon < 1$ ile form sınırını verir, dolayısıyla KLMN teoremi uygulanır ve $u \in D(H_\alpha)$ için $\langle u, H_\alpha u \rangle = q_\alpha(u) \ge -\frac{\alpha^2}{4} \lVert u \rVert^2$'dir. @ex:krel-delta-bound-state gereğince sınıra ulaşılır.
2. $\mathbb{R}^5$'te @eq:krel-hardy eşitsizliğinin sabiti $\frac{4}{9}$'dur, dolayısıyla $|\beta(u)| \le \frac{4|c|}{9} \lVert \nabla u \rVert^2$'dir. KLMN teoremi $|c| < \frac94$ için uygulanır.
:::

::: answer chk:krel-riesz
1. $R(z) = \operatorname{diag}((z - 1)^{-1}, (z - 2)^{-1}, (z - 5)^{-1})$'dir. $1$ ve $2$ noktaları $\Gamma$'nın içinde, $5$ dışındadır, dolayısıyla $P_\Gamma = \operatorname{diag}(1, 1, 0)$'dır.
2. @thm:krel-kato-rellich gereğince $A_n$, $D(A)$ üzerinde öz-eşleniktir. $y \in \mathcal{H}$ için $x = (A - i)^{-1} y$ olsun. O zaman $(A_n - i) x = y + \frac1n K x$'tir, dolayısıyla $(A_n - i)^{-1} y - (A - i)^{-1} y = -\frac1n (A_n - i)^{-1} K (A - i)^{-1} y$'dir. İki rezolventin de normu en çok $1$'dir; bu da sınırı verir.
:::

::: answer chk:krel-analytic
1. Burada $\lambda_0 = 0$, $\psi_0 = e_1$, $\lambda_1 = 1$, $\psi_1 = e_2$ ve $B e_1 = e_2$'dir. Demek ki $E_1 = \langle e_1, B e_1 \rangle = 0$ ve $E_2 = -|\langle e_2, B e_1 \rangle|^2 / 1 = -1$'dir. Kesin özdeğer, ilk terimleri aynı olmak üzere, $\frac12 (1 - \sqrt{1 + 4\beta^2}) = \frac12 (1 - 1 - 2\beta^2 + 2\beta^4 - \cdots) = -\beta^2 + \beta^4 - \cdots$'tür.
2. Yakınsaklık yarıçapı $\gamma$'dır, dolayısıyla seri $|\beta| < \gamma$ olan gerçek $\beta$ için yakınsar, $|\beta| > \gamma$ için ıraksar. $\beta = \pm\gamma$'da hâlâ yakınsar, çünkü $(1 + x)^{1/2}$'nin binom serisi $|x| = 1$ için yakınsar.
:::

::: answer chk:krel-anharmonic
1. $\langle g_0, H_{osc} g_0 \rangle = \lVert g_0' \rVert^2 + \lVert x g_0 \rVert^2 = \frac12 + \frac12 = 1$'dir, dolayısıyla enerji $1 + \beta \langle g_0, x^4 g_0 \rangle = 1 + \frac34 \beta$'dır. Bu, $1$. mertebeden kısmi toplamdır ve $E(\beta)$ için bir üst sınırdır; bu da $E_2 < 0$ ile uyuşur.
2. Terimler $0.075$, $0.0131$, $0.00520$, $0.00302$ ve $0.00224$'tür, dolayısıyla $k \le 5$ için en küçüğü sonuncusudur, $k = 5$'tekidir. İki terimin oranı yaklaşık $\frac32 k \beta$'dır ve bu, $k > 2/(3\beta) \approx 6.7$ için $1$'den büyüktür. @alg:krel-bender-wu ile terimler $k = 6$'da $0.00200$, $k = 7$'de $0.00208$'dir ve oradan itibaren büyür.
:::

::: answer chk:krel-convergence
1. $R_n(i) = (i - n)^{-1} I$'nın normu $(1 + n^2)^{-1/2} \to 0$'dır. Bir $(i - A)^{-1}$ rezolventi, $i - A$'nın tersi olarak birebirdir, dolayısıyla $\mathcal{H} \ne \{ 0 \}$ üzerinde $0$ değildir.
2. $L \ge 1$ için $\varphi$'nin desteği $(-L, L)$'nin kompakt bir alt kümesidir, dolayısıyla $\varphi \in D(H_L)$ ve $H_L \varphi = -\varphi'' = A \varphi$'dir. Daha küçük $L$ için bu yalnızca, $\varphi$'nin desteği zaten $(-L, L)$'de yatıyorsa geçerlidir.
:::

::: solution exr:krel-bounded
$D(A) \subset \mathcal{H} = D(B)$ ve $\lVert B x \rVert \le 0 \cdot \lVert A x \rVert + \lVert B \rVert \lVert x \rVert$'tir, dolayısıyla her $a > 0$, hatta $a = 0$'ın kendisi de işe yarar ve göreli sınır $0$'dır. $A$ sınırlı ve $D(A) = \mathcal{H}$ ise @eq:krel-relative, $\mathcal{H}$ üzerinde $\lVert B x \rVert \le (a \lVert A \rVert + b) \lVert x \rVert$ verir, dolayısıyla $B$ sınırlıdır.
:::

::: solution exr:krel-derivative
$u \in H^2(\mathbb{R})$ için $\widehat{u'} = 2\pi i \xi \hat u$ ve $\widehat{u''} = -4\pi^2 \xi^2 \hat u$'dur. $t \ge 0$ için $t \le \varepsilon t^2 + \frac{1}{4\varepsilon}$'dur, çünkü fark $(\sqrt\varepsilon \, t - \frac{1}{2\sqrt\varepsilon})^2$'dir. $t = 2\pi |\xi|$ ile bu, noktasal olarak $|2\pi \xi \hat u| \le \varepsilon \, 4\pi^2 \xi^2 |\hat u| + \frac{1}{4\varepsilon} |\hat u|$ verir. $L^2$ normlarını alın, üçgen eşitsizliğini ve Plancherel teoremini kullanın: $\lVert u' \rVert \le \varepsilon \lVert u'' \rVert + \frac{1}{4\varepsilon} \lVert u \rVert$. $\varepsilon$ keyfî olduğundan göreli sınır $0$'dır.

$u_\lambda(x) = u(\lambda x)$ için $\lVert u_\lambda^{(j)} \rVert = \lambda^{j - 1/2} \lVert u^{(j)} \rVert$'dir. $\lVert u' \rVert \le a \lVert u'' \rVert$ bütün $u \in H^2$ için geçerli olsaydı $\lambda^{1/2} \lVert u' \rVert \le a \lambda^{3/2} \lVert u'' \rVert$, yani bütün $\lambda > 0$ için $\lVert u' \rVert \le a \lambda \lVert u'' \rVert$ olurdu. $\lambda \to 0$ iken bu, her $u \in H^2$ için $u' = 0$ verir; bu ise yanlıştır.
:::

::: solution exr:krel-riesz-matrix
$$ R(z) = (z - A)^{-1} = \begin{pmatrix} \frac{1}{z - 1} & \frac{1}{(z - 1)(z - 2)} \\ 0 & \frac{1}{z - 2} \end{pmatrix} . $$
$|z - 1| = \frac12$'nin içindeki biricik kutup $z = 1$'dir. Oradaki rezidüler $1$, $\frac{1}{1 - 2} = -1$ ve $0$'dır, dolayısıyla
$$ P_\Gamma = \begin{pmatrix} 1 & -1 \\ 0 & 0 \end{pmatrix} . $$
Doğrudan çarpma $P_\Gamma^2 = P_\Gamma$ verir. $P_\Gamma^* = \begin{pmatrix} 1 & 0 \\ -1 & 0 \end{pmatrix} \ne P_\Gamma$'dır, dolayısıyla izdüşüm ortogonal değildir. Görüntüsünü $e_1$ gerer ve $A e_1 = e_1$'dir. Çekirdeğini $(1, 1)$ gerer ve $A (1, 1) = (2, 2)$'dir. Bunlar $1$ ve $2$'nin özuzaylarıdır ve birbirine ortogonal değildir.
:::

::: solution exr:krel-linear-series
Burada $\lambda_k = 2k + 1$ ve $\psi_k = g_k$'dir. $\langle g_{n-1}, x g_n \rangle = \sqrt{n/2}$ ve $x$ üç köşegenli olduğundan $x g_0 = \frac{1}{\sqrt2} g_1$'dir. Demek ki $E_1 = \langle g_0, x g_0 \rangle = 0$'dır ve @eq:krel-second-order formülüne yalnızca $k = 1$ katkıda bulunur:
$$ E_2 = - \frac{|\langle g_1, x g_0 \rangle|^2}{\lambda_1 - \lambda_0} = - \frac{1/2}{2} = - \frac14 . $$
:::

::: solution exr:krel-relative-resolvent
$|\mu'| \ge |\mu| > 0$ olsun. $(A - i\mu)(A - i\mu')^{-1}$ operatörü, $f(t) = (t - i\mu)/(t - i\mu')$ ile $f(A)$'dır ve $|f(t)|^2 = (t^2 + \mu^2)/(t^2 + \mu'^2) \le 1$'dir. Demek ki @prop:ston-calculus-rules gereğince normu en çok $1$'dir.
$$ B (A - i\mu')^{-1} = B (A - i\mu)^{-1} \cdot (A - i\mu)(A - i\mu')^{-1} , $$
olduğundan $c(\mu') \le c(\mu)$'dür. $\mu' = -\mu$ için $|f| = 1$'dir, dolayısıyla $c(\mu) = c(-\mu)$'dür ve $c$, $|\mu|$'nün artmayan bir fonksiyonudur.

$c_\infty = \lim_{|\mu| \to \infty} c(\mu)$ olsun; $c$ artmadığından bu limit vardır. $a_0$ göreli sınır olsun. $B$, $A$-sınırlı değilse 2. madde gereğince bütün $\mu$ için $c(\mu) = \infty$'dur ve iki taraf da $\infty$'dur. Aksi durumda 1. madde, uygun her $(a, b)$ çifti için $c(\mu) \le a + b/|\mu|$ verir, dolayısıyla $c_\infty \le a$ ve $c_\infty \le a_0$'dır. 2. madde her $c(\mu)$'nün uygun bir $a$ olduğunu gösterir, dolayısıyla bütün $\mu$ için $a_0 \le c(\mu)$ ve $a_0 \le c_\infty$'dur.
:::

::: solution exr:krel-sobolev-infinity
Kutupsal koordinatlarda (@thm:cvar-polar), $r = \gamma s / 2\pi$ ile
$$ \int_{\mathbb{R}^3} \frac{d\xi}{(4\pi^2 |\xi|^2 + \gamma^2)^2} = 4\pi \int_0^\infty \frac{r^2 \, dr}{(4\pi^2 r^2 + \gamma^2)^2} = \frac{4\pi}{8\pi^3 \gamma} \int_0^\infty \frac{s^2 \, ds}{(1 + s^2)^2} = \frac{1}{2\pi^2 \gamma} \cdot \frac{\pi}{4} = \frac{1}{8\pi\gamma} . $$
Son integral, $s = \tan\theta$ ile, $\frac{\pi}{4}$'tür. $u \in H^2(\mathbb{R}^3)$ için Cauchy-Schwarz eşitsizliği ve Plancherel teoremi şunu verir:
$$ \lVert \hat u \rVert_1 = \int \frac{(4\pi^2 |\xi|^2 + \gamma^2) |\hat u|}{4\pi^2 |\xi|^2 + \gamma^2} \, d\xi \le \frac{\lVert \Delta u \rVert + \gamma^2 \lVert u \rVert}{\sqrt{8\pi\gamma}} . $$
Demek ki $\hat u \in L^1$'dir ve @thm:ftr-inversion gereğince $u$, $\int \hat u(\xi) e^{2\pi i x \xi} \, d\xi$ sınırlı sürekli fonksiyonuna hemen her yerde eşittir ve $\lVert u \rVert_\infty \le \lVert \hat u \rVert_1$'dir. $(8\pi\gamma)^{-1/2} = a$ olacak biçimde $\gamma = 1/(8\pi a^2)$ seçin. O zaman $\gamma^{3/2} (8\pi)^{-1/2} = (8\pi)^{-2} a^{-3} = \frac{1}{64\pi^2 a^3}$'tür; bu ise @eq:krel-sobolev-infinity eşitsizliğidir.
:::

::: solution exr:krel-delta
*Form.* @prop:krel-delta önermesinden önceki sınır gereğince $\beta(u) = \alpha |u(0)|^2$, her $\varepsilon > 0$ için, $a = |\alpha| \varepsilon$ ve $b = |\alpha| / 4\varepsilon$ ile @eq:krel-form-bound koşulunu sağlar. $\varepsilon < 1/|\alpha|$ alın. $H^1(\mathbb{R})$ üzerindeki $\lVert u' \rVert^2$ formu, @thm:krel-klmn teoreminden sonra $n = 1$ için gösterildiği gibi, $-\frac{d^2}{dx^2}$'nin kapalı formudur. Demek ki @thm:krel-klmn gereğince $q_\alpha$ kapalı ve alttan sınırlıdır.

*Operatör.* $u \in D(H_\alpha)$ ve $f = H_\alpha u$ olsun, öyle ki bütün $v \in H^1(\mathbb{R})$ için $\int \bar v' u' + \alpha \bar v(0) u(0) = \int \bar v f$ olur. $v \in C_c^\infty(0, \infty)$ için bu, $(0, \infty)$ üzerinde zayıf anlamda $u'' = -f$ olduğunu söyler, dolayısıyla $u|_{(0, \infty)} \in H^2(0, \infty)$'dur ve aynısı $(-\infty, 0)$ üzerinde de geçerlidir. Genel bir $v \in H^1(\mathbb{R})$ için her yarı doğru üzerinde kısmi integrasyon uygulayın. $v$ ve $u'$ fonksiyonları yarı doğruların $H^1$'inde yattığından $\pm\infty$'da $0$'a yakınsar, dolayısıyla
$$ \int_{\mathbb{R}} \bar v' u' = -\bar v(0) \big( u'(0+) - u'(0-) \big) - \int_{\mathbb{R} \setminus \{0\}} \bar v u'' . $$
$0$'ın dışında $u'' = -f$ ile özdeşlik, bütün $v$ için $\bar v(0) \big( \alpha u(0) - u'(0+) + u'(0-) \big) = 0$ olur; bu, sıçrama koşuludur. Tersine, $u$'nun bu özellikleri varsa aynı hesap bütün $v \in H^1$ için $q_\alpha(v, u) = \langle v, -u'' \rangle$ verir, dolayısıyla @thm:qfrm-representation gereğince $u \in D(H_\alpha)$ ve $0$'ın dışında $H_\alpha u = -u''$'dür.

*Negatif özdeğerler.* $\kappa > 0$ ve $u \ne 0$ ile $H_\alpha u = -\kappa^2 u$ olsun. $0$'ın dışında $u'' = \kappa^2 u$'dur ve $L^2$'deki çözümler $x > 0$ için $c_+ e^{-\kappa x}$, $x < 0$ için $c_- e^{\kappa x}$'tir. $u \in H^1$ sürekli olduğundan $c_+ = c_- = c \ne 0$'dır ve sıçrama koşulu $-2\kappa c = \alpha c$ verir. Demek ki $\alpha < 0$ ve $\kappa = -\alpha/2$'dir: biricik negatif özdeğer, özfonksiyonu @ex:krel-delta-bound-state örneğindeki fonksiyon olan $-\frac{\alpha^2}{4}$'tür ve basittir. $\alpha \ge 0$ için $\langle u, H_\alpha u \rangle = q_\alpha(u) \ge 0$'dır, dolayısıyla $H_\alpha \ge 0$'dır.
:::

::: solution exr:krel-hellmann-feynman
$\beta, \beta_0 \in U$ gerçek olsun; $\psi = \psi(\beta)$ ve $\psi_0 = \psi(\beta_0)$ yazın. İkisi de $D(A)$'da yatar. $A + \beta_0 B$ öz-eşlenik ve $E(\beta_0)$ gerçek olduğundan
$$ E(\beta) \langle \psi_0, \psi \rangle = \langle \psi_0, (A + \beta_0 B) \psi \rangle + (\beta - \beta_0) \langle \psi_0, B \psi \rangle = E(\beta_0) \langle \psi_0, \psi \rangle + (\beta - \beta_0) \langle \psi_0, B \psi \rangle . $$
$\beta - \beta_0$'a bölün:
$$ \frac{E(\beta) - E(\beta_0)}{\beta - \beta_0} \langle \psi_0, \psi \rangle = \langle \psi_0, B \psi \rangle . $$
$\beta \to \beta_0$ iken $\mathcal{H}$'de $\psi \to \psi_0$'dır. @thm:krel-rellich teoreminden sonraki açıklama gereğince, $A + \beta_0 B$'nin grafik normunda $\psi \to \psi_0$'dır; bu norm $A$'nınkine denktir, dolayısıyla @eq:krel-relative gereğince $B \psi \to B \psi_0$'dır. Limit $E'(\beta_0) \lVert \psi_0 \rVert^2 = \langle \psi_0, B \psi_0 \rangle$'dır.
:::

::: solution exr:krel-strong-functions
$\dot{\mathbb{R}} = \mathbb{R} \cup \{ \infty \}$ olsun ve $\mathcal{A}$, her $x$ için $f(A_n) x \to f(A) x$ olan $f \in C(\dot{\mathbb{R}})$ fonksiyonlarının, yani $\mathbb{R}$ üzerinde sürekli ve $\pm\infty$'da ortak bir limiti olan böyle $f$'lerin kümesi olsun. Sınırlı Borel $f, g$ için $\lVert f(A) \rVert \le \sup |f|$ ve $(fg)(A) = f(A) g(A)$'yı kullanıyoruz (@prop:ston-calculus-rules ve @prop:spub-integral).

$f_z(A_n) = R_n(z)$ olduğundan $\mathcal{A}$, sabitleri ve $z \notin \mathbb{R}$ için $f_z(t) = (z - t)^{-1}$'i içerir. Doğrusal bir uzaydır ve $\overline{f_z} = f_{\bar z}$'dir. $f, g \in \mathcal{A}$ için
$$ (fg)(A_n) x - (fg)(A) x = f(A_n) \big( g(A_n) x - g(A) x \big) + \big( f(A_n) - f(A) \big) g(A) x \to 0 , $$
çünkü $\lVert f(A_n) \rVert \le \sup |f|$'dir. Demek ki $\mathcal{A}$, eşleniğe göre kapalı bir cebirdir. Supremum normunda kapalıdır: $f_k \in \mathcal{A}$ ile $\sup |f_k - f| \to 0$ ise $\lVert f(A_n) x - f(A) x \rVert \le 2 \sup |f - f_k| \lVert x \rVert + \lVert f_k(A_n) x - f_k(A) x \rVert$'tir. $f_i$ fonksiyonu $\dot{\mathbb{R}}$'nin noktalarını ayırır, çünkü $\mathbb{R}$ üzerinde birebirdir, orada hiç $0$ olmaz ve $\infty$'da $0$'dır. $\mathcal{A}$ sabitleri içerdiğinden, bütün elemanlarının $0$ olduğu bir nokta yoktur. Karmaşık Stone-Weierstrass teoremi (@thm:sw-complex) gereğince $\mathcal{A} = C(\dot{\mathbb{R}})$'dir. Bu, sonsuzda sıfır olan sürekli fonksiyonları içerir.

$f$ sınırlı ve sürekli olsun; $0 \le g \le 1$ ile $g_k(t) = g(t/k)$ olsun. O zaman $f g_k$ ve $1 - g_k$, $C(\dot{\mathbb{R}})$'dedir ve
$$ f(A_n) x - f(A) x = \big( (f g_k)(A_n) x - (f g_k)(A) x \big) + f(A_n) (1 - g_k)(A_n) x - f(A) (1 - g_k)(A) x . $$
Baskın yakınsaklık gereğince $\lVert (1 - g_k)(A) x \rVert^2 = \int |1 - g_k|^2 \, d\mu_x \to 0$'dır. $\varepsilon > 0$ verilsin; $\lVert (1 - g_k)(A) x \rVert < \varepsilon$ olan bir $k$'yi sabit tutun. Büyük $n$ için $\lVert (1 - g_k)(A_n) x \rVert < 2\varepsilon$'dur ve ilk parantez $\varepsilon$'dan küçüktür. Demek ki büyük $n$ için $\lVert f(A_n) x - f(A) x \rVert \le \varepsilon + 3 \sup |f| \, \varepsilon$'dur.
:::

::: solution exr:krel-bender-wu
$\psi = e^{-x^2/2} P$ için $\psi'' = e^{-x^2/2} (P'' - 2x P' + (x^2 - 1) P)$'dir, dolayısıyla $(-\frac{d^2}{dx^2} + x^2 + \beta x^4) \psi = e^{-x^2/2} (L P + P + \beta x^4 P)$'dir. $P = \sum_k \beta^k P_k$'yi ve $E_0 = 1$ ile $E(\beta) = \sum_j E_j \beta^j$'yi $H(\beta) \psi = E(\beta) \psi$'de yerine koyun. $\beta^k$ mertebeli terimler $L P_k + P_k + x^4 P_{k-1} = \sum_{j=0}^{k} E_j P_{k-j}$ verir ve $j = 0$ terimi $P_k$'yi götürür. Bu, @eq:krel-bender-wu-recursion bağıntısıdır; $L x^{2m} = -2m(2m - 1) x^{2m-2} + 2x \cdot 2m x^{2m-1}$'dir.

*Mertebe 1.* $P_1 = c_1 x^2 + c_2 x^4$ ile $L P_1 = E_1 - x^4$'tür ve $L P_1 = 8 c_2 x^4 + (4 c_1 - 12 c_2) x^2 - 2 c_1$'dir. Demek ki $c_2 = -\frac18$, $c_1 = 3 c_2 = -\frac38$ ve $E_1 = -2 c_1 = \frac34$'tür:
$$ P_1 = -\frac38 x^2 - \frac18 x^4 . $$

*Mertebe 2.* Sağ taraf $E_1 P_1 - x^4 P_1 + E_2 = -\frac{9}{32} x^2 - \frac{3}{32} x^4 + \frac38 x^6 + \frac18 x^8 + E_2$'dir. $m = 4$'ten aşağıya doğru $16 c_4 = \frac18$, $12 c_3 - 56 c_4 = \frac38$, $8 c_2 - 30 c_3 = -\frac{3}{32}$ ve $4 c_1 - 12 c_2 = -\frac{9}{32}$ eşitlikleri $c_4 = \frac{1}{128}$, $c_3 = \frac{13}{192}$, $c_2 = \frac{31}{128}$ ve $c_1 = \frac{21}{32}$ verir. Demek ki $E_2 = -2 c_1 = -\frac{21}{16}$'dır.

*Mertebe 3.* $E_1 P_2 + E_2 P_1 - x^4 P_2 + E_3$ sağ tarafı için $r_0 = 0$'dır ve
$$ r_1 = \tfrac{63}{64} , \quad r_2 = \tfrac{177}{512} , \quad r_3 = -\tfrac{155}{256} , \quad r_4 = -\tfrac{121}{512} , \quad r_5 = -\tfrac{13}{192} , \quad r_6 = -\tfrac{1}{128} . $$
$c_m = (r_m + (2m + 2)(2m + 1) c_{m+1})/(4m)$ indirgeme bağıntısı $c_6 = -\frac{1}{3072}$, $c_5 = -\frac{17}{3072}$, $c_4 = -\frac{47}{1024}$, $c_3 = -\frac{271}{1024}$, $c_2 = -\frac{243}{256}$ ve $c_1 = -\frac{333}{128}$ verir. Demek ki, @eq:krel-anharmonic-series serisindeki gibi, $E_3 = -2 c_1 = \frac{333}{64}$'tür.
:::

::: solution exr:krel-linear-exact
$x^2 + \beta x = (x + \frac\beta2)^2 - \frac{\beta^2}{4}$'tür. $(W f)(x) = f(x + \frac\beta2)$ olsun; bu, $C_c^\infty(\mathbb{R})$'yi kendi üzerine götüren ve $\frac{d}{dx}$ ile değişmeli olan üniter bir operatördür. $C_c^\infty$ üzerinde $W H_{osc} W^{-1} = -\frac{d^2}{dx^2} + (x + \frac\beta2)^2 = H_{osc} + \beta x + \frac{\beta^2}{4}$'tür. İki taraf da $C_c^\infty$ üzerinde esasen öz-eşleniktir: sol taraf, $W$, $H_{osc}$'nin öz tanım kümesi olan $C_c^\infty$'u kendisine götürdüğü için, sağ taraf @thm:krel-kato-rellich teoreminin 2. maddesi ve @ex:krel-oscillator-x gereğince. Demek ki kapanışları aynıdır ve $H_{osc} + \beta x = W H_{osc} W^{-1} - \frac{\beta^2}{4}$'tür. Özdeğerler, $W g_n = g_n(\cdot + \frac\beta2)$ özvektörleriyle, $2n + 1 - \frac{\beta^2}{4}$'tür. $n = 0$ için $E(\beta) = 1 - \frac{\beta^2}{4}$'tür: @exr:krel-linear-series alıştırmasındaki gibi $E_1 = 0$ ve $E_2 = -\frac14$, $k \ge 3$ için de $E_k = 0$'dır.
:::

::: solution exr:krel-power
$V = |x|^{-p}$, $V_1 = V \chi_{\{|x| < 1\}}$ ve $V_2 = V - V_1$ olsun; $V_2$, $1$ ile sınırlıdır. Kutupsal koordinatlarla $\lVert V_1 \rVert_2^2 = 4\pi \int_0^1 r^{2 - 2p} \, dr$'dir; bu, ancak ve ancak $p < \frac32$ ise sonludur. $p \ge \frac32$ için böyle bir ayırma yoktur: $\lVert W_2 \rVert_\infty = M$ ile $V = W_1 + W_2$ ise $V \ge 2M$ olan yuvar üzerinde $|W_1| \ge V - M \ge \frac12 V$'dir ve $\int V^2$, $0$ çevresindeki her yuvar üzerinde ıraksar. Demek ki $|x|^{-p} \in L^2 + L^\infty$, ancak ve ancak $0 < p < \frac32$ ise geçerlidir.

Bu $p$'ler ve her gerçek $c$ için @thm:krel-kato, $c$'nin iki işareti için de, $-\Delta + c |x|^{-p}$'nin $H^2(\mathbb{R}^3)$ üzerinde öz-eşlenik, $C_c^\infty(\mathbb{R}^3)$ üzerinde esasen öz-eşlenik ve alttan sınırlı olduğunu söyler. $p = 2$ durumu bu aralığın dışındadır. @ex:krel-inverse-square onu formlarla ele alır: $c < \frac14$ için çekici $-c/|x|^2$ potansiyeli bir form toplamı verir, $c > \frac14$ için form alttan sınırlı değildir. Göreli sınır ve KLMN koşulu yalnızca potansiyelin büyüklüğünü görür. İşareti ise formun alt sınırı yoluyla işin içine girer: $c > 0$ olan itici bir $c/|x|^2$ potansiyelinin formu pozitiftir ve bu form, @exr:qfrm-form-sum gereğince, her $c$ için $-\Delta$'nınkine eklenebilir.
:::

::: solution exr:krel-half-line
$u \in C_c^\infty(0, \infty)$ için kısmi integrasyonla, sınır terimleri olmadan, $\int_0^\infty x^{-1} (|u|^2)' \, dx = \int_0^\infty x^{-2} |u|^2 \, dx$'tir. Demek ki
$$ 0 \le \int_0^\infty \Big| u' - \frac{u}{2x} \Big|^2 dx = \int_0^\infty |u'|^2 + \frac14 \int_0^\infty \frac{|u|^2}{x^2} - \frac12 \int_0^\infty \frac{|u|^2}{x^2} , $$
bu ise istenen eşitsizliktir. $c \le \frac14$ için $\langle u, (-\frac{d^2}{dx^2} - \frac{c}{x^2}) u \rangle = \lVert u' \rVert^2 - c \int |u|^2 x^{-2} \ge \min(1, 1 - 4c) \lVert u' \rVert^2 \ge 0$ verir.

$c > \frac14$ için $(0, 1)$ üzerinde $\varphi(x) = x^{1/2 + \varepsilon} (1 - x)$, başka yerlerde $\varphi = 0$ alın. @thm:krel-hardy teoreminin ispatındaki gibi $\int \varphi^2 x^{-2} = 1/(\varepsilon (2\varepsilon + 1)(2\varepsilon + 2))$'dir ve $\int \varphi'^2$, $(\frac12 + \varepsilon)^2 / 2\varepsilon$ ile sınırlı bir terimin toplamıdır, dolayısıyla oran $\frac14$'e yakınsar. Küçük $\varepsilon$ için $\lVert \varphi' \rVert^2 < c \int \varphi^2 x^{-2}$'dir. $\varphi$'yi $0$ ve $1$ yakınında kesip yumuşatmak, yukarıda ispatlanan eşitsizlik gereğince iki integrali de az değiştirir, dolayısıyla bir $u \in C_c^\infty(0, \infty)$ için $\lVert u' \rVert^2 - c \int |u|^2 x^{-2} < 0$'dır. $u_\lambda(x) = u(\lambda x)$ için iki integral de $\lambda$ ile, $\lVert u_\lambda \rVert^2$ ise $\lambda^{-1}$ ile ölçeklenir, dolayısıyla $\lVert u_\lambda \rVert^2$'ye oranı $\lambda^2$ ile ölçeklenir ve $-\infty$'a gider.

$q = -c/x^2$ ile @eq:sadj-inverse-square-exponents, $a_\pm = \frac12 \pm \sqrt{\frac14 - c}$ olur; bunlar $-u'' - c u / x^2 = 0$'ın $x^a$ çözümlerinin üsleridir. Ancak ve ancak $c \le \frac14$ ise gerçektirler. $c > \frac14$ için çözümler, $\kappa = \sqrt{c - \frac14}$ ile, $x^{1/2} \cos(\kappa \log x)$ ve $x^{1/2} \sin(\kappa \log x)$'tir ve $0$ yakınında sonsuz kez salınırlar. Bu, aynı eşiktir.
:::

::: solution exr:krel-strong-not-spectrum
$R_n(z)$, $(z - x/n)^{-1}$ ile çarpmadır; bu, her $x$ için $z^{-1}$'e yakınsar ve $1/|\operatorname{Im} z|$ ile sınırlıdır. Baskın yakınsaklık gereğince her $f \in L^2$ için $R_n(z) f \to z^{-1} f = R(z) f$'dir, dolayısıyla güçlü rezolvent anlamında $A_n \to 0$'dır. $x/n$'nin esas görüntüsü $\mathbb{R}$'dir, dolayısıyla $\sigma(A_n) = \mathbb{R}$'dir, buna karşılık $\sigma(0) = \{ 0 \}$'dır. 1. madde geçerlidir: $0 \in \sigma(A_n)$. 2. madde geçersizdir: $1 \notin \sigma(A)$'dır, ama bütün $n$ için $1 \in \sigma(A_n)$'dir. Gerçekten de yakınsama normda değildir: $\lVert R_n(i) - R(i) \rVert = \sup_x |(i - x/n)^{-1} + i| = \sup_s |s| / \sqrt{1 + s^2} = 1$.
:::

::: solution exr:krel-atoms
*Bir çekirdek terimi.* @thm:krel-kato gereğince her $a > 0$ için, $V = -Z/|x|$ ve $u \in H^2(\mathbb{R}^3)$ için $\lVert V u \rVert \le a \lVert \Delta u \rVert + b \lVert u \rVert$'yu sağlayan bir $b$ vardır. $u \in C_c^\infty(\mathbb{R}^{3N})$ olsun ve $x_j$ dışındaki değişkenler için $x'$ yazın. Sınırı $u(\cdot, x')$'ye uygulamak ve $x'$'ye göre $L^2$ normunu almak, Minkowski eşitsizliğiyle, şunu verir:
$$ \lVert V(x_j) u \rVert \le a \lVert \Delta_j u \rVert + b \lVert u \rVert \le a \lVert \Delta u \rVert + b \lVert u \rVert , $$
çünkü $\Delta_j$ ve $\Delta$, $4\pi^2 |\xi_j|^2 \le 4\pi^2 |\xi|^2$ çarpanlarıdır.

*Bir etkileşim terimi.* Öteki değişkenler sabit tutularak yapılan $y = (x_j - x_k)/\sqrt2$, $w = (x_j + x_k)/\sqrt2$ ortogonal değişken değişikliği $L^2$ normunu korur ve $\Delta$ ile değişmelidir. Yeni değişkenlerde $|x_j - x_k|^{-1} = (\sqrt2 |y|)^{-1}$'dir; bu, $y$ değişkeninde birinci türden bir potansiyeldir. Demek ki onun da göreli sınırı $0$'dır.

*Toplam.* Bu terimlerin sonlu $V$ toplamı, üçgen eşitsizliği gereğince, @eq:krel-relative eşitsizliğini her $a > 0$ ile sağlar. @sec:krel-relative kısmındaki kapanış argümanı gereğince, $H^2(\mathbb{R}^{3N})$ üzerindeki $-\Delta$'nın $C_c^\infty(\mathbb{R}^{3N})$ öz tanım kümesiyle (@prop:ubd-laplacian-core), sınır $H^2(\mathbb{R}^{3N})$ üzerinde geçerlidir. $V$ gerçek değerlidir, dolayısıyla $M_V$ simetriktir. @thm:krel-kato-rellich, $H$'nin $H^2(\mathbb{R}^{3N})$ üzerinde öz-eşlenik, $C_c^\infty(\mathbb{R}^{3N})$ üzerinde esasen öz-eşlenik ve alttan sınırlı olduğunu verir.
:::

::: solution exr:krel-divergence
1. $E_{k+1}/E_k$ oranları $k = 1, \ldots, 4$ için $-1.75$, $-3.96$, $-5.80$, $-7.42$'dir; buna karşı $-2.25$, $-3.75$, $-5.25$, $-6.75$ bulunur. İkisinin oranı $k = 10$'da $1.024$, $k = 20$'de $1.0041$ ve $k = 29$'da $1.0018$'dir ve $1$'e yakınsar. @eq:krel-bender-wu bağıntısının sağ taraflarının $k + 1$ ve $k$ için oranı, $\Gamma(k + \frac32) = (k + \frac12) \Gamma(k + \frac12)$ gereğince, tam olarak $-\frac32 (k + \frac12)$'dir.
2. @eq:krel-bender-wu gereğince her $\beta \ne 0$ için $|E_{k+1} \beta^{k+1}| / |E_k \beta^k| \approx \frac32 (k + \frac12) |\beta| \to \infty$'dur. Demek ki terimler $0$'a yakınsamaz ve seri her $\beta \ne 0$ için ıraksar.
3. $y = x - t$ ile $\lVert u_t' \rVert^2 = \lVert g_0' \rVert^2 = \frac12$'dir ve $g_0^2$'nin tek sayı mertebeli momentleri sıfır olduğundan $\lVert x u_t \rVert^2 = \int (y + t)^2 g_0^2 \, dy = \frac12 + t^2$'dir. Ayrıca $\lVert x^2 u_t \rVert^2 = \int (y + t)^4 g_0^2 \, dy = \frac34 + 6 t^2 \cdot \frac12 + t^4$'tür. Bu, formülü verir. $\beta < 0$ için $t \to \infty$ iken $\beta t^4$ terimi baskın çıkar ve $\lVert u_t \rVert = 1$'dir, dolayısıyla form alttan sınırlı değildir.
:::

::: solution exr:krel-ground-states
$60$ fonksiyonla ızgaradaki $E(\beta)$ değerleri, $80$ fonksiyonla bulunanlarla en çok $9 \cdot 10^{-15}$ farkla uyuşur. Örneğin $E(0.1) = 1.0652855095437$, $E(0.2) = 1.1182926543670$, $E(0.5) = 1.2418540596515$ ve $E(1) = 1.3923516415303$'tür. $1$, $2$ ve $3$ mertebelerinden kısmi toplamlar sırasıyla $\beta = 0.02$, $0.06$ ve $0.08$'e kadar $E(\beta)$'ya $10^{-3}$'ten yakın kalır ve ilk kez $\beta = 0.04$, $0.08$ ve $0.10$'da bunu sağlamaz. $\beta = 0.1$'de hatalar $9.7 \cdot 10^{-3}$, $3.4 \cdot 10^{-3}$ ve $1.8 \cdot 10^{-3}$'tür. Her yüksek mertebe biraz daha geniş bir aralık kazandırır, ama $\beta = 1$'de hatalar $0.36$, $0.95$ ve $4.2$'dir ve mertebeyle birlikte büyür.
:::

::: solution exr:krel-lean-step
`Real.le_sqrt`, $x \ge 0$ ve $s \ge 0$ için $x \le \sqrt{s}$'yi $x^2 \le s$'ye çevirir. $S = \sqrt{x^2 + \mu^2 y^2}$ ile $x \le S$ ve $\mu y \le S$ sınırları `nlinarith` ile elde edilir. O zaman $a x + b y = a x + \frac{b}{\mu} (\mu y) \le a S + \frac{b}{\mu} S$'dir.

```lean
import Mathlib

/-- The real step of part 1: `a x + b y ≤ (a + b / μ) √(x² + μ² y²)`. -/
theorem relative_step (a b x y μ : ℝ) (ha : 0 ≤ a) (hb : 0 ≤ b) (hx : 0 ≤ x)
    (hy : 0 ≤ y) (hμ : 0 < μ) :
    a * x + b * y ≤ (a + b / μ) * Real.sqrt (x ^ 2 + μ ^ 2 * y ^ 2) := by
  have hs : 0 ≤ x ^ 2 + μ ^ 2 * y ^ 2 := by positivity
  have h1 : x ≤ Real.sqrt (x ^ 2 + μ ^ 2 * y ^ 2) :=
    (Real.le_sqrt hx hs).2 (by nlinarith [sq_nonneg (μ * y)])
  have h2 : μ * y ≤ Real.sqrt (x ^ 2 + μ ^ 2 * y ^ 2) :=
    (Real.le_sqrt (mul_nonneg hμ.le hy) hs).2 (by nlinarith [sq_nonneg x])
  have h3 : b / μ * (μ * y) = b * y := by
    rw [div_mul_eq_mul_div, mul_comm μ y, ← mul_assoc, mul_div_assoc, div_self hμ.ne', mul_one]
  have hbm : 0 ≤ b / μ := div_nonneg hb hμ.le
  rw [← h3, add_mul]
  nlinarith [mul_le_mul_of_nonneg_left h1 ha, mul_le_mul_of_nonneg_left h2 hbm]
```

$u \in D(A)$ için $x = \lVert A u \rVert$ ve $y = \lVert u \rVert$ alın. O zaman @eq:krel-relative ve teorem $\lVert B u \rVert \le a x + b y \le (a + b/\mu) \sqrt{x^2 + \mu^2 y^2}$ verir ve karekök, @eq:krel-pythagoras gereğince $\lVert (A - i\mu) u \rVert$'dur.

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
