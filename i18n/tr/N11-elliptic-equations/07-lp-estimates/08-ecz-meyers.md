---
title: "L²'den biraz fazlası"
source: content/N11-elliptic-equations/07-lp-estimates/08-ecz-meyers.md
source_hash: "ac56ff5a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bedelsiz bir kazanç

Şimdi katsayılar yalnızca sınırlı ve ölçülebilir olsun ve $u \in H^1(U)$, $-\operatorname{div}(A \nabla u) = f$'nin bir zayıf çözümü olsun. Dondurmak işe yaramaz: $A$'nın hiçbir yuvar üzerinde bir sabite yakın olması gerekmez. Tanım $\nabla u \in L^2$ verir, fazlasını vermez. Yolun sonu bu mudur?

Değildir. Bölüm 2 ve 4'ün iki eşitsizliği birleşir. Caccioppoli eşitsizliği, $|\nabla u|^2$'nin bir yuvar üzerindeki ortalamasını $|u - m|^2$'nin daha büyük bir yuvar üzerindeki ortalamasıyla sınırlar. Sobolev-Poincaré eşitsizliği bunu, $s < 2$ üssüyle $|\nabla u|^s$'nin bir ortalamasıyla sınırlar. Demek ki *daha büyük* üslü ortalama, *daha küçük* üslü ortalamayla sınırlıdır. Hölder eşitsizliği, her fonksiyon için, öteki yöne gider. Demek ki bu bir **ters Hölder eşitsizliği**dir (reverse Hölder inequality). Onu bütün yuvarlarda sağlayan fonksiyonlar azdır ve bunlar göründüklerinden daha iyidir.

::: example ex:ecz-reverse-power (Kuvvetler)
$\mathbb{R}^n$ üzerinde $a > 0$ ile $g(x) = |x|^{-a}$ olsun ve $q > 1$ olsun. $aq < n$ ise $0$ çevresindeki bütün $B_r$ yuvarları için
$$ \Big( \frac{1}{|B_r|} \int_{B_r} g^q \, dx \Big)^{1/q} = \Big( \frac{n}{n - aq} \Big)^{1/q} r^{-a} = \Big( \frac{n}{n - aq} \Big)^{1/q} \, \frac{n - a}{n} \cdot \frac{1}{|B_r|} \int_{B_r} g \, dx . $$ {#eq:ecz-reverse-power}
Öteki yuvarlar için de böyle bir sınır vardır (@exr:ecz-reverse-power). Fonksiyon $L^{n/a}(B_1)$'de değildir, ama bütün $\sigma < \frac na$ üsleri için $L^\sigma(B_1)$'dedir ve $q$, $\frac na$'dan küçüktür. Her zaman biraz yer vardır. $q$ üssü yukarı, $\frac na$'ya giderse sabit sonsuza gider.
:::

**Gehring lemması** (Gehring's lemma) genel bir fonksiyon için de yer olduğunu söyler.

::: lemma lem:ecz-gehring (Gehring lemması)
$q > 1$ ve $M \ge 1$ olsun. Yalnızca $n$, $q$ ve $M$'ye bağlı, şu özelliği olan $\varepsilon_0 > 0$ ve $C$ vardır. $g, h \in L^q(B_1)$ negatif olmasın ve her $B_{2r}(x) \subset B_1$ yuvarı için şu koşul sağlansın:
$$ \frac{1}{|B_r|} \int_{B_r(x)} g^q \, dy \le M \Big( \frac{1}{|B_{2r}|} \int_{B_{2r}(x)} g \, dy \Big)^q + \frac{1}{|B_{2r}|} \int_{B_{2r}(x)} h^q \, dy . $$ {#eq:ecz-reverse}
O zaman $0 < \varepsilon \le \varepsilon_0$ için
$$ \lVert g \rVert_{L^{q+\varepsilon}(B_{1/2})} \le C \big( \lVert g \rVert_{L^q(B_1)} + \lVert h \rVert_{L^{q+\varepsilon}(B_1)} \big) . $$ {#eq:ecz-gehring}
:::

::: proof
$\frac12 \le \rho < \sigma \le \frac34$ ve $R = \sigma - \rho$ olsun. $\lambda_0 = \big( \frac{20}{R} \big)^{n/q} \big( \frac{1}{|B_1|} \int_{B_1} g^q \, dx \big)^{1/q}$ olsun. $x \in B_\rho$ ve $\frac{R}{20} \le r \le \frac R2$ için $g^q$'nun $B_r(x)$ üzerindeki ortalaması en çok $\lambda_0^q$'dur. $B_1$'in bu özelliği olan noktalarının kümesi için $\{ g > \lambda \}$ yazarız.

*Adım 1: düzey kümelerinin bir karşılaştırması.* $\lambda > \lambda_0$ için şunu gösteriyoruz:
$$ \int_{B_\rho \cap \{ g > \lambda \}} g^q \, dx \le C \lambda^{q-1} \int_{B_\sigma \cap \{ g > \eta\lambda \}} g \, dx + C \int_{B_\sigma \cap \{ h > \lambda/8 \}} h^q \, dx , \qquad \eta = \frac{1}{4 M^{1/q}} . $$ {#eq:ecz-levels}
$x \in B_\rho$, $g^q$'nun $g(x) > \lambda$ olan bir Lebesgue noktası olsun. $g^q$'nun $B_r(x)$ üzerindeki ortalaması $r$'ye göre süreklidir, küçük $r$ için $\lambda^q$'nun üstünde ve $r = \frac{R}{20}$ için $\lambda^q$'nun altındadır. $r_x$, bu ortalamanın $\lambda^q$'ya eşit olduğu en büyük $r \le \frac{R}{20}$ olsun. $r_x \le r \le \frac R2$ için ortalama en çok $\lambda^q$'dur. Vitali lemması (@thm:ldiff-vitali-lemma) gereğince, $r_k = r_{x_k}$ olmak üzere bu türden sayılabilir çoklukta ayrık $B_{2 r_k}(x_k)$ yuvarı vardır, öyle ki $B_{10 r_k}(x_k)$ yuvarları $B_\rho \cap \{ g > \lambda \}$'nın hemen hemen tümünü örter. $10 r_k \le \frac R2$ olduğundan
$$ \int_{B_\rho \cap \{ g > \lambda \}} g^q \, dx \le \sum_k \int_{B_{10 r_k}(x_k)} g^q \, dx \le \sum_k |B_{10 r_k}| \, \lambda^q = 5^n \sum_k |B_{2 r_k}| \, \lambda^q . $$ {#eq:ecz-vitali-sum}
$D_k = B_{2 r_k}(x_k)$ olsun. $B_\sigma$'nın içindedir. $g^q$'nun $B_{r_k}(x_k)$ üzerindeki ortalaması $\lambda^q$'dur. Demek ki @eq:ecz-reverse şunu verir:
$$ \lambda \le M^{1/q} \, \frac{1}{|D_k|} \int_{D_k} g \, dx + \Big( \frac{1}{|D_k|} \int_{D_k} h^q \, dx \Big)^{1/q} . $$
Son terim en çok $\frac\lambda4$ ise $g$'nin integralini $\eta\lambda$ yüksekliğinde ayırın. $g \le \eta\lambda$ olan parça en çok $M^{1/q} \eta \lambda = \frac\lambda4$ verir. Demek ki $\frac\lambda2 |D_k| \le M^{1/q} \int_{D_k \cap \{ g > \eta\lambda \}} g \, dx$'tir. Son terim $\frac\lambda4$'ün üstündeyse $\big( \frac\lambda4 \big)^q |D_k| \le \int_{D_k} h^q \, dx$'tir ve $h \le \frac\lambda8$ olan parça sol tarafın en çok yarısını verir. İki durumda da
$$ |D_k| \, \lambda^q \le C \lambda^{q-1} \int_{D_k \cap \{ g > \eta\lambda \}} g \, dx + C \int_{D_k \cap \{ h > \lambda/8 \}} h^q \, dx . $$
$D_k$'ler $B_\sigma$'nın ayrık alt kümeleridir. $k$ üzerinden toplayın ve @eq:ecz-vitali-sum eşitsizliğini kullanın.

*Adım 2: düzeyler üzerinden integral.* $N > \lambda_0$, $g_N = \min(g, N)$ ve $0 < \varepsilon \le 1$ olsun. $g_N^\varepsilon \le \lambda_0^\varepsilon + \int_{\lambda_0}^{N} \varepsilon \lambda^{\varepsilon-1} \, 1_{\{ g > \lambda \}} \, d\lambda$ olduğundan
$$ \int_{B_\rho} g^q g_N^\varepsilon \, dx \le \lambda_0^\varepsilon \int_{B_1} g^q \, dx + \varepsilon \int_{\lambda_0}^N \lambda^{\varepsilon-1} \int_{B_\rho \cap \{ g > \lambda \}} g^q \, dx \, d\lambda . $$
@eq:ecz-levels eşitsizliğini yerine koyun ve integrallerin sırasını değiştirin. $g$'li parça en çok şu olur:
$$ C \varepsilon \int_{B_\sigma} g \int_0^{\min(g/\eta, N)} \lambda^{q + \varepsilon - 2} \, d\lambda \, dx \le \frac{C \varepsilon}{q - 1} \int_{B_\sigma} g \, \Big( \frac{g_N}{\eta} \Big)^{q + \varepsilon - 1} dx \le C_1 \varepsilon \int_{B_\sigma} g^q g_N^\varepsilon \, dx . $$
Burada $C_1$ yalnızca $n$, $q$ ve $M$'ye bağlıdır. $h$'li parça en çok $C \int_{B_1} h^{q+\varepsilon} \, dx$'tir.

*Adım 3: yutma.* $\varepsilon_0 = \min \big( 1, \frac{1}{2 C_1} \big)$ ve $\varepsilon \le \varepsilon_0$ olsun. $H(\rho) = \int_{B_\rho} g^q g_N^\varepsilon \, dx$ fonksiyonu sonludur ve yeterince büyük $N$ için şunu sağlar:
$$ H(\rho) \le \frac12 H(\sigma) + C (\sigma - \rho)^{-n/q} \Big( \int_{B_1} g^q \, dx \Big)^{1 + \varepsilon/q} + C \int_{B_1} h^{q+\varepsilon} \, dx $$
Burada $\sigma - \rho < 1$ ve $\varepsilon \le 1$ olduğunu kullandık, böylece üs $\varepsilon$'a bağlı değildir. $N$ bir $\rho$, $\sigma$ çifti için yeterince büyük değilse, yani $N \le \lambda_0$ ise, $g_N \le \lambda_0$'dır ve eşitsizlik birinci terim olmadan doğrudur. @lem:esc-absorb gereğince $H(\frac12)$, $\sigma - \rho$ yerine $1$ konmuş son iki terimle sınırlıdır. Sınır $N$'ye bağlı değildir. $N \to \infty$ alın ve $q + \varepsilon$'uncu kökü alın.
:::

## Meyers teoremi

::: theorem thm:ecz-meyers (Meyers teoremi)
Yalnızca $n$, $a_0$ ve $a_1$'e bağlı, şu özelliği olan $p_0 > 2$ ve $C$ vardır. $A$, bir $B_R = B_R(x_0)$ yuvarı üzerinde @eq:ewk-elliptic koşulunu sağlasın, $2 \le p \le p_0$ ve $f \in L^p(B_R)$ olsun ve $u \in H^1(B_R)$, $B_R$'de $-\operatorname{div}(A \nabla u) = f$'nin bir zayıf çözümü olsun. O zaman $\nabla u \in L^p(B_{R/2})$'dir ve
$$ \Big( \frac{1}{|B_{R/2}|} \int_{B_{R/2}} |\nabla u|^p \, dx \Big)^{1/p} \le C \Big( \frac{1}{|B_R|} \int_{B_R} |\nabla u|^2 \, dx \Big)^{1/2} + C R \, \Big( \frac{1}{|B_R|} \int_{B_R} |f|^p \, dx \Big)^{1/p} . $$ {#eq:ecz-meyers}
:::

**Meyers teoremi**ndeki (Meyers' theorem) $p_0 - 2$ kazancı küçük olabilir, ama $u$'ya ya da $A$'nın desenine bağlı değildir.

::: proof
$\tilde u(x) = \frac1R u(x_0 + Rx)$ ve $\tilde f(x) = R f(x_0 + Rx)$ olsun. O zaman $\nabla \tilde u(x) = \nabla u(x_0 + Rx)$'tir ve $B_R = B_1$ olduğunu varsayabiliriz.

$B_{2r}(x) \subset B_1$ olsun ve $m$, $u$'nun $B_{2r}(x)$ üzerindeki ortalaması olsun. $r$ ve $2r$ yarıçaplarıyla @prop:edq-caccioppoli gereğince
$$ \int_{B_r(x)} |\nabla u|^2 \, dy \le \frac{C}{r^2} \int_{B_{2r}(x)} |u - m|^2 \, dy + r^2 \int_{B_{2r}(x)} f^2 \, dy . $$
$s = \frac{2n}{n+2}$ olsun. O zaman $1 \le s < 2$, $s < n$ ve $s^* = 2$'dir. @cor:esm-sobolev-poincare gereğince
$$ \frac{C}{r^2} \int_{B_{2r}(x)} |u - m|^2 \, dy \le \frac{C}{r^2} \Big( \int_{B_{2r}(x)} |\nabla u|^s \, dy \Big)^{2/s} . $$
$|B_r|$'ye bölün. $\frac{2n}{s} = n + 2$ olduğundan $r$'nin kuvvetleri birbirini götürür. $r \le 1$ olduğundan $r^2$ çarpanını da atabiliriz ve $M \ge 1$ alabiliriz. Demek ki
$$ \frac{1}{|B_r|} \int_{B_r(x)} |\nabla u|^2 \, dy \le M \Big( \frac{1}{|B_{2r}|} \int_{B_{2r}(x)} |\nabla u|^s \, dy \Big)^{2/s} + \frac{2^n}{|B_{2r}|} \int_{B_{2r}(x)} f^2 \, dy . $$ {#eq:ecz-meyers-reverse}
Bu, $g = |\nabla u|^s$, $q = \frac2s > 1$ ve $h = (2^n f^2)^{1/q}$ için @eq:ecz-reverse eşitsizliğidir. @lem:ecz-gehring gereğince, $h \in L^{q + \varepsilon}(B_1)$ ise, $\varepsilon \le \varepsilon_0$ için $g \in L^{q+\varepsilon}(B_{1/2})$'dir. $p = s(q + \varepsilon) = 2 + s\varepsilon$ ile bunlar $\nabla u \in L^p$ ve $f \in L^p$ koşullarıdır. @eq:ecz-gehring kestiriminin $\frac1s$'inci kuvveti, $p_0 = 2 + s\varepsilon_0$ ile, @eq:ecz-meyers kestirimidir. $p = 2$ için kestirim aşikârdır.
:::

Düzlemde bir kazanç, ne denli küçük olursa olsun, büyük bir kazançtır. $W^{1,2}$ uzayı sınırlı olmayan fonksiyonlar içerir, $p > 2$ olan $W^{1,p}$ ise yalnızca sürekli fonksiyonlar içerir.

::: corollary cor:ecz-plane (Düzlemde süreklilik)
$n = 2$ olsun ve $u$, $f \in L^{p_0}(B_R)$ ile @thm:ecz-meyers teoremindeki gibi bir zayıf çözüm olsun. Sıfır ölçülü bir kümede değiştirildikten sonra $u$, $\bar B_{R/2}$ üzerinde $\gamma = 1 - \frac{2}{p_0}$ üssüyle Hölder süreklidir; bu üs yalnızca $a_0$ ve $a_1$'e bağlıdır.
:::

::: proof
@thm:ecz-meyers gereğince $u \in W^{1,p_0}(B_{R/2})$'dir. Şimdi $k = 1$ ile @thm:esm-embedding teoremini kullanın.
:::

$n \ge 3$ için kazanç yetmez, çünkü $p_0$'ın $n$'nin üstünde olması gerekmez. Bölüm 9'un konusu budur.

## Kazanç ne büyüklüktedir?

::: example ex:ecz-radial (Tekil bir çözümün üssü)
Düzlemde $A$'nın $x$ yönündeki özdeğeri $a_1$, $x$'e dik yöndeki özdeğeri $a_0$ olsun. Kutupsal koordinatlarda $-\operatorname{div}(A \nabla u) = 0$ şudur:
$$ \frac{a_1}{r} \, \partial_r (r \, \partial_r u) + \frac{a_0}{r^2} \, \partial_{\theta\theta} u = 0 . $$
$u = r^\alpha \cos\theta$ fonksiyonu bunu $a_1 \alpha^2 = a_0$ için, dolayısıyla $\alpha = \sqrt{a_0 / a_1}$ için sağlar. $B_1$'de bir zayıf çözümdür (@exr:ecz-corner-coefficients, $0$ noktasını benzer bir durumda ele alır). Gradyanının büyüklüğü $r^{\alpha - 1}$'dir. Demek ki
$$ \nabla u \in L^p(B_1) \iff (1 - \alpha) \, p < 2 \iff p < \frac{2}{1 - \sqrt{a_0/a_1}} . $$ {#eq:ecz-meyers-limit}
$a_0 = 1$ ve $a_1 = 4$ için $u = r^{1/2} \cos\theta$ elde ederiz ve sınır $p = 4$'tür. $\frac{a_1}{a_0} \to \infty$ iken sınır $2$'ye gider. $\frac{a_1}{a_0} \to 1$ iken sonsuza gider.
:::

@fig:ecz-gehring sınırı gösteriyor. Düzlemde başka hiçbir katsayı daha kötü değildir: simetrik bir matris için $\operatorname{div}(A \nabla u) = 0$'ın çözümlerinin gradyanı, @eq:ecz-meyers-limit içindeki sayının altındaki bütün $p$'ler için, daha küçük yuvarlar üzerinde $L^p$'dedir. Bu, Astala'nın, ispatsız ifade ettiğimiz, kuazikonform dönüşümler üzerine teoreminden [@astala1994] çıkar. $n \ge 3$ için en iyi üs bilinmemektedir.

::: figure fig:ecz-gehring {fig=n11-ecz-gehring width=0.95}
\(a) Düzlemde $g = |x|^{-1/2}$ için ters Hölder eşitsizliğinin iki tarafı: @eq:ecz-reverse-power içindeki sabit, $q$'ya karşı. $q < 4$ için sonludur ve böyle her $q$'nun üstünde yer vardır. (b) @ex:ecz-radial örneğinin $2 / (1 - \sqrt{a_0/a_1})$ üssü, $a_1/a_0$ oranına karşı, $(4, 4)$ noktasıyla.
:::

::: check chk:ecz-meyers
1. Hölder eşitsizliği her $g$ için @eq:ecz-reverse eşitsizliğinin hangi yönünü verir?
2. @thm:ecz-meyers teoreminin ispatındaki $s$ ve $q$'yu $n = 2$ ve $n = 3$ için hesaplayın.
3. $n = 2$ ve $a = \frac12$ ile $g = |x|^{-a}$ olsun. @eq:ecz-reverse-power içindeki sabiti $q = 2$ ve $q = 3$ için hesaplayın.
4. Hangi $\frac{a_1}{a_0}$ oranı için @eq:ecz-meyers-limit içindeki sınır $3$'e eşittir?
:::
