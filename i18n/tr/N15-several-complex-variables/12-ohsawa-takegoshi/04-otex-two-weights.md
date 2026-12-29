---
title: "İki ağırlıklı bir kestirim"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/04-otex-two-weights.md
source_hash: "7cbcf8fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hörmander teoreminde bir ağırlık vardır. Şimdi, içinde ikinci bir $\psi$ fonksiyonu olan bir kestirim ispatlıyoruz. Bu fonksiyonun çoklu alt harmonik olması gerekmez. Yalnızca $\bar\partial \psi$'nin büyüklüğü önemlidir ve bu, @eq:dbar-levi-norm içindeki gibi birinci ağırlığın Levi formuyla ölçülür.

$\Omega \subseteq \mathbb{C}^n$ açık olsun. Bu kısımda $\psi$, $\Omega$ üzerinde, distribüsyonlar anlamındaki $\bar\partial_j \psi$ türevleri yerel sınırlı fonksiyonlar olan, sınırlı, sürekli ve gerçek bir fonksiyondur. Bir örnek, @lem:otex-tail içindeki $g_T$ ve $\Omega$ üzerinde pürüzsüz bir $t > t_0 > 0$ fonksiyonuyla, $\{ t = T \}$ kümesinin ölçüsü 0 ise, $\psi = g_T(t)$'dir. $g_T$'nin yerine $\gamma_\varepsilon$ yumuşatılmış fonksiyonlarını koyarsak bunu görürüz. Bunlar $[t_0, \infty)$ üzerinde $g_T$'ye düzgün yakınsar. Türevleri orada ortak bir sayıyla sınırlıdır ve $T$'nin dışında $g_T'$'ye yakınsar. Demek ki limitte hemen her yerde $\bar\partial \psi = g_T'(t) \, \bar\partial t$'dir.

::: lemma lem:otex-product (Çarpım kuralı) {lean="none: not in Mathlib"}
$\psi$ yukarıdaki gibi olsun. $u \in L^2_{\mathrm{loc}}(\Omega)$'nın distribüsyonlar anlamında $\bar\partial_j u = \alpha_j \in L^2_{\mathrm{loc}}(\Omega)$ türevleri olsun. O zaman şu geçerlidir:
$$ \bar\partial_j (u e^\psi) = e^\psi \bigl( \alpha_j + u \, \bar\partial_j \psi \bigr) , \qquad j = 1, \ldots, n . $$ {#eq:otex-product}
:::

::: proof
$\beta \in C^\infty_c(\Omega)$ olsun ve $\psi_\varepsilon = \psi * \kappa_\varepsilon$ yumuşatılmış fonksiyonlar olsun. Küçük $\varepsilon$ için bunlar $\beta$'nın desteğinin yakınında pürüzsüzdür. Demek ki $e^{\psi_\varepsilon} \beta$ bir test fonksiyonudur ve $u$ için olan denklem şunu verir:
$$ \int_\Omega u \, e^{\psi_\varepsilon} \, \bar\partial_j \beta \, d\lambda = - \int_\Omega e^{\psi_\varepsilon} \bigl( \alpha_j + u \, \bar\partial_j \psi_\varepsilon \bigr) \beta \, d\lambda . $$
$\beta$'nın desteği üzerinde $\psi_\varepsilon \to \psi$ düzgün yakınsaması vardır. Orada $\bar\partial_j \psi_\varepsilon = (\bar\partial_j \psi) * \kappa_\varepsilon$, @prop:lsp-mollify gereğince, $L^2$'de $\bar\partial_j \psi$'ye yakınsar. Demek ki iki tarafta da $\varepsilon \to 0$ alabiliriz.
:::

::: theorem thm:otex-two-weight (İki ağırlıklı kestirim) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ sözde dışbükey olsun ve $\varphi \in C^\infty(\Omega)$, Levi formu her noktada pozitif tanımlı olan gerçek bir fonksiyon olsun. $\psi$ yukarıdaki gibi olsun ve hemen her yerde $\lvert \bar\partial \psi \rvert_\varphi^2 < 1$ olsun. $\alpha$, katsayıları ölçülebilir olan ve şunları sağlayan bir $(0, 1)$-form olsun:

- $\int_\Omega \lvert \alpha \rvert_\varphi^2 \, e^{2\psi - \varphi} \, d\lambda < \infty$'dur ve distribüsyonlar anlamında $\bar\partial \alpha = 0$'dır;
- $\alpha \ne 0$ olan hemen her noktada $\bar\partial \psi = 0$'dır.

O zaman $\bar\partial u = \alpha$ olan ve şunu sağlayan bir $u \in L^2(\Omega, \varphi)$ vardır:
$$ \int_\Omega \lvert u \rvert^2 \bigl( 1 - \lvert \bar\partial \psi \rvert_\varphi^2 \bigr) e^{2\psi - \varphi} \, d\lambda \le \int_\Omega \lvert \alpha \rvert_\varphi^2 \, e^{2\psi - \varphi} \, d\lambda . $$ {#eq:otex-two-weight}
:::

$\psi = 0$ için bu, @thm:dbar-hormander teoremidir. Plan, bir ağırlık için minimal olan bir $u$ çözümü almak ve $u e^\psi$'nin başka bir ağırlık için minimal olduğunu görmektir. O zaman Hörmander'in üst sınırı $u e^\psi$ ve onun kendi türevi için geçerlidir.

::: proof
*Bir çözüm.* $M$, @eq:otex-two-weight eşitsizliğinin sağ tarafı olsun. $\psi$ sınırlı olduğundan $\int_\Omega \lvert \alpha \rvert_\varphi^2 e^{-\varphi} \, d\lambda < \infty$'dur. @thm:dbar-hormander gereğince $\bar\partial u = \alpha$ denkleminin $L^2(\Omega, \varphi)$'de bir çözümü vardır. $L^2(\Omega, \varphi)$ ve $L^2(\Omega, \varphi - \psi)$ uzayları, yine $\psi$ sınırlı olduğundan, aynı fonksiyonlardan oluşur. $u$, $\varphi - \psi$ ağırlığı için minimal çözüm olsun (@def:dbar-minimal). Demek ki şu geçerlidir:
$$ \int_\Omega \overline{w} \, u \, e^{\psi - \varphi} \, d\lambda = 0 \qquad \text{şu fonksiyonların hepsi için: } w \in \mathcal{O}(\Omega) \cap L^2(\Omega, \varphi) . $$ {#eq:otex-orthogonal}

*Yeni fonksiyon.* $v = u e^\psi \in L^2(\Omega, \varphi)$ olsun. @eq:otex-orthogonal gereğince $v$, $L^2(\Omega, \varphi)$'de bu uzayın bütün holomorf fonksiyonlarına ortogonaldir. @lem:otex-product gereğince, $\beta = e^\psi (\alpha + u \, \bar\partial \psi)$ ile, $\bar\partial v = \beta$'dır. Demek ki $v$, $\varphi$ ağırlığı için $\bar\partial v = \beta$'nın minimal çözümüdür ve $\beta$ bir türev olduğundan $\bar\partial \beta = 0$'dır.

*Türevinin büyüklüğü.* Hemen her noktada $\alpha = 0$ ya da $\bar\partial \psi = 0$'dır. Demek ki hemen her yerde şu geçerlidir:
$$ \lvert \beta \rvert_\varphi^2 = e^{2\psi} \bigl( \lvert \alpha \rvert_\varphi^2 + \lvert u \rvert^2 \, \lvert \bar\partial \psi \rvert_\varphi^2 \bigr) $$
$\lvert \bar\partial \psi \rvert_\varphi^2 < 1$ ile bu şunu verir:
$$ N = \int_\Omega \lvert u \rvert^2 \, \lvert \bar\partial \psi \rvert_\varphi^2 \, e^{2\psi - \varphi} \, d\lambda \le \int_\Omega \lvert u \rvert^2 e^{2\psi - \varphi} \, d\lambda < \infty , $$
ve $\int_\Omega \lvert \beta \rvert_\varphi^2 e^{-\varphi} \, d\lambda = M + N$ sonludur.

*Hörmander'in üst sınırı.* @thm:dbar-hormander gereğince $\bar\partial v = \beta$'nın, $L^2(\Omega, \varphi)$'deki normunun karesi en çok $M + N$ olan bir çözümü vardır. $v$ minimal çözümünün normu en küçüktür, dolayısıyla şu geçerlidir:
$$ \int_\Omega \lvert u \rvert^2 e^{2 \psi - \varphi} \, d\lambda = \int_\Omega \lvert v \rvert^2 e^{-\varphi} \, d\lambda \le M + N . $$
Sonlu $N$ sayısını çıkarıyoruz ve bu, @eq:otex-two-weight eşitsizliğidir.
:::

Kazanç, iki integralde de serbest bir $e^{2\psi}$ çarpanıdır. $\psi$ bir yerde büyükse $u$ orada küçüktür. Bedel, $1 - \lvert \bar\partial \psi \rvert_\varphi^2$ çarpanıdır ve @lem:otex-ode bunun nasıl ödeneceğini söyler: bu çarpan ağırlıklarla birbirini götürür.

::: example ex:otex-two-weight (Tek değişkende)
$n = 1$ olsun. O zaman $\lvert \bar\partial \psi \rvert_\varphi^2 = \lvert \psi_{\bar z} \rvert^2 / \varphi_{z \bar z}$'dir. $\Delta$ üzerinde $\varphi = -\log(1 - \lvert z \rvert^2)$ olsun. Bu fonksiyon için $\varphi_{z \bar z} = (1 - \lvert z \rvert^2)^{-2}$'dir. $0 < \delta < 1$ ve $0 < \varrho < 1$ için $\psi = \delta \min(\varphi, -\log(1 - \varrho^2))$ alın. Bu fonksiyon sınırlıdır ve $\lvert z \rvert < \varrho$ için $\lvert \bar\partial \psi \rvert_\varphi^2 = \delta^2 \lvert z \rvert^2 < \delta^2$'dir. $\lvert z \rvert < \varrho$ için $\alpha = 0$ ise şunu sağlayan bir çözüm elde ederiz:
$$ (1 - \delta^2) \int_\Delta \lvert u \rvert^2 e^{2 \psi - \varphi} \, d\lambda \le \int_\Delta \lvert \alpha \rvert^2 (1 - \lvert z \rvert^2)^2 \, e^{2\psi - \varphi} \, d\lambda . $$
$\lvert z \rvert < \varrho$ diskinde ağırlık $e^{(2\delta - 1)\varphi} = (1 - \lvert z \rvert^2)^{1 - 2\delta}$'dır. $\Delta$'nın geri kalanında $(1 - \varrho^2)^{-2\delta} (1 - \lvert z \rvert^2)$'dir.
:::

::: check chk:otex-two-weights
1. İspat, $\psi$'nin sınırlı olduğunu nerede kullanır? İki yer söyleyin.
2. $\alpha \ne 0$ olan yerde $\bar\partial \psi \ne 0$ ise $\beta$'nın büyüklüğüyle ilgili adımda ne bozulur?
3. $\chi \in C^\infty_c(\Omega)$ ile $\alpha = \bar\partial \chi$ olsun. $\bar\partial u = \alpha$'nın $L^2(\Omega, \varphi)$'deki $u$ minimal çözümü, $\chi$ ve holomorf fonksiyonların uzayı üzerine izdüşüm cinsinden nedir?
:::
