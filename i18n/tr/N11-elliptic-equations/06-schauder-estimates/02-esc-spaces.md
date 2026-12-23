---
title: "Hölder uzayları"
source: content/N11-elliptic-equations/06-schauder-estimates/02-esc-spaces.md
source_hash: "29defb32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uzayların ölçeği

Bu bölüm için doğru uzaylar, her biri bir **Hölder uzayı** (Hölder space) olan, @def:esm-holder-space tanımındaki $C^{m,\gamma}(\bar U)$ uzaylarıdır. $C^{m,\gamma}(\bar U)$'daki bir fonksiyonun $m$ sınırlı türevi vardır ve $|\alpha| = m$ olan $\partial^\alpha u$, $\gamma$ üssüyle [[holder-continuous|Hölder süreklidir]]. $[\partial_{ij} u]_\gamma$ yarı normlarının en büyüğü için $[D^2 u]_\gamma$, supremum bir $E$ kümesinin noktaları üzerinden alınıyorsa $[u]_{\gamma; E}$ yazarız. Aynı biçimde $C^m(\bar U)$, mertebesi en çok $m$ olan türevleri $\bar U$'ya sürekli olarak genişleyen fonksiyonların uzayıdır ve normu, supremumların toplamıdır.

Yarı norm ölçekleri bilir. $v(x) = u(rx)$ için
$$ [v]_\gamma = r^\gamma \, [u]_\gamma , \qquad [D^2 v]_\gamma = r^{2+\gamma} \, [D^2 u]_\gamma , $$ {#eq:esc-seminorm-scaling}
burada soldaki yarı normlar daha küçük ya da daha büyük olan bölgeye aittir. Bu bölümün bütün kestirimleri birim yuvar üzerinde ispatlanır ve bu kuralla öteki yuvarlara taşınır. @fig:esc-spaces uzayların birbirinin içinde nasıl durduğunu gösteriyor.

::: figure fig:esc-spaces {fig=n11-esc-spaces width=0.8}
Birim yuvar üzerindeki fonksiyonların uzayları, en büyüğünden en küçüğüne. Her çerçevenin yanında, daha büyük uzayda olan ve bir sonraki daha küçük uzayda olmayan bir fonksiyon durur.
:::

::: proposition prop:esc-rules (Hölder uzaylarında kurallar)
$U$ sınırlı ve $0 < \gamma \le 1$ olsun.

1. $C^{m,\gamma}(\bar U)$ bir Banach uzayıdır.
2. $[uv]_\gamma \le \sup |u| \, [v]_\gamma + \sup |v| \, [u]_\gamma$ ve $\lVert uv \rVert_{C^{0,\gamma}} \le \lVert u \rVert_{C^{0,\gamma}} \lVert v \rVert_{C^{0,\gamma}}$'dır. $|u| \ge \delta > 0$ ise $\big[ \frac1u \big]_\gamma \le \delta^{-2} [u]_\gamma$'dır.
3. $0 < \beta < \gamma$ için $[u]_\beta \le \big( 2 \sup |u| \big)^{1 - \beta/\gamma} \, [u]_\gamma^{\beta/\gamma}$'dır.
4. $u_j$'ler $C^{0,\gamma}(\bar U)$'da sınırlıysa ve her noktada $u$'ya yakınsıyorsa $u \in C^{0,\gamma}(\bar U)$ ve $[u]_\gamma \le \liminf_j [u_j]_\gamma$'dır.
:::

::: proof
Madde 4: $|u_j(x) - u_j(y)| \le [u_j]_\gamma |x - y|^\gamma$ eşitsizliğinde, yarı normların alt limite yakınsadığı bir alt dizi boyunca $j \to \infty$ alın.

Madde 1: bir $u_j$ Cauchy dizisi, mertebesi en çok $m$ olan türevleriyle birlikte, bir $u \in C^m(U)$ fonksiyonuna düzgün yakınsar. $|\alpha| = m$ ve sabit tutulan $j$ için, $k \to \infty$ iken $\partial^\alpha u_j - \partial^\alpha u_k$'ye 4. maddeyi uygulayın. Demek ki büyük $j$ için $[\partial^\alpha u_j - \partial^\alpha u]_\gamma$ küçüktür.

Madde 2: $u(x)v(x) - u(y)v(y) = u(x)(v(x) - v(y)) + v(y)(u(x) - u(y))$ ve $\frac{1}{u(x)} - \frac{1}{u(y)} = \frac{u(y) - u(x)}{u(x)u(y)}$ yazın. İkinci iddia, $\sup |uv| \le \sup |u| \sup |v|$ olduğundan çıkar.

Madde 3: $|u(x) - u(y)| = |u(x) - u(y)|^{1 - \beta/\gamma} \, |u(x) - u(y)|^{\beta/\gamma} \le (2 \sup |u|)^{1 - \beta/\gamma} \, [u]_\gamma^{\beta/\gamma} \, |x - y|^\beta$.
:::

Pürüzsüz fonksiyonlar $C^{0,\gamma}(\bar U)$'da yoğun değildir (@exr:esc-not-dense). Demek ki bir teoremi pürüzsüz fonksiyonlar için ispatlayıp normda limite geçemeyiz. Bunun yerini 4. madde alır: sınırlar bir limitten sonra da kalır ve normda yakınsama gerekmez.

## Kompaktlık ve interpolasyon

::: proposition prop:esc-compact (Kompakt gömmeler)
$U$ bir Lipschitz bölgesi, $m \ge 0$ ve $0 < \beta < \gamma \le 1$ olsun. $C^{m,\gamma}(\bar U)$'da sınırlı olan her dizinin, $C^{m,\beta}(\bar U)$'da, dolayısıyla $C^m(\bar U)$'da da, yakınsayan bir alt dizisi vardır.
:::

::: proof
$|\alpha| < m$ olsun. $\partial^\alpha u_j$ fonksiyonları ve gradyanları sınırlıdır. Demek ki $\partial^\alpha u_j$ her $p$ için $W^{1,p}(U)$'da ve @thm:esm-embedding gereğince $p > n$ için bir $C^{0,\gamma'}(\bar U)$'da sınırlıdır. $|\alpha| = m$ için fonksiyonlar $C^{0,\gamma}(\bar U)$'da sınırlıdır. İki durumda da kompakt $\bar U$ kümesi üzerinde sınırlı ve eş süreklidirler. @thm:asc-arzela-ascoli gereğince bir alt dizi, bütün $|\alpha| \le m$'ler için aynı anda, düzgün yakınsar. Türevlerin limitleri, $u$ limitinin türevleridir. @prop:esc-rules önermesinin 3. maddesini, $|\alpha| = m$ ile $\partial^\alpha u_j - \partial^\alpha u$'ya uygulayın: supremum $0$'a gider ve $[\cdot]_\gamma$ yarı normu sınırlıdır. Demek ki $[\partial^\alpha u_j - \partial^\alpha u]_\beta \to 0$'dır.
:::

Bir sonraki lemma, $\nabla u$ ile $D^2 u$'nun, $u$ ile $[D^2 u]_\gamma$ arasında olduğunu söyler. Yüksek olanın küçük bir katı ile alçak olanın büyük bir katıyla sınırlanabilirler.

::: lemma lem:esc-interpolation (İnterpolasyon)
1. $G$, $B_1$ yuvarı ya da $B_1^+ = \{ x \in B_1 : x_n > 0 \}$ yarım yuvarı olsun ve $G_r = rG$ olsun. Yalnızca $n$ ve $\gamma$'ya bağlı öyle bir $C$ sabiti vardır ki $0 < \delta \le r$ ve bütün $u \in C^{2,\gamma}(\bar G_r)$ için
$$ \sup_{G_r} |\nabla u| \le \delta^{1+\gamma} [D^2 u]_\gamma + \frac{C}{\delta} \sup_{G_r} |u| , \qquad \sup_{G_r} |D^2 u| \le \delta^\gamma [D^2 u]_\gamma + \frac{C}{\delta^2} \sup_{G_r} |u| . $$ {#eq:esc-interpolation}
2. $U$ bir Lipschitz bölgesi olsun. Her $\varepsilon > 0$ için öyle bir $C_\varepsilon$ sabiti vardır ki bütün $u \in C^{2,\gamma}(\bar U)$ için $\lVert u \rVert_{C^2(\bar U)} \le \varepsilon [D^2 u]_\gamma + C_\varepsilon \sup_U |u|$'dur.
:::

::: proof
*Madde 2.* Bir $\varepsilon$ için yanlış olduğunu varsayın. O zaman $\lVert u_j \rVert_{C^2(\bar U)} = 1$ ve $1 > \varepsilon [D^2 u_j]_\gamma + j \sup |u_j|$ olan $u_j$'ler vardır. Demek ki $u_j$, $C^{2,\gamma}(\bar U)$'da sınırlıdır. @prop:esc-compact gereğince bir alt dizi, $C^2(\bar U)$'da, $\lVert u \rVert_{C^2(\bar U)} = 1$ olan bir $u$'ya yakınsar. Ama $\sup |u_j| < \frac1j$'dir, dolayısıyla $u = 0$'dır. Bu bir çelişkidir.

*Madde 1.* $\delta = r = 1$ için 2. maddeyi $U = G$ üzerinde, yalnızca $n$'ye bağlı küçük bir $\varepsilon$ ile kullanın. @eq:esc-seminorm-scaling ile eşitsizlikler $\delta = r$ ve her $r > 0$ için, $G_r$'nin ötelenmişleri üzerinde de, çıkar. Şimdi $\delta < r$ ve $x \in G_r$ olsun. $G_r$ kümesi dışbükeydir. Demek ki $G' = \{ x + \frac\delta r (y - x) : y \in G_r \}$ kümesini içerir; bu, $G_\delta$'nın, $x \in G'$ olan bir ötelenmişidir. $G'$ için olan eşitsizlik $x$'teki sınırı verir.
:::

2\. maddenin ispatı $C_\varepsilon$ için bir değer vermez. Bir aralık için böyle bir değer hesaplanabilir (@exr:esc-interpolation-line). 1\. madde de bir değer gerektirmez, çünkü ölçekleme, $\varepsilon \to 0$ iken $C_\varepsilon$'un nasıl büyüdüğünü gösterir.

::: check chk:esc-spaces
1. $|x|^{5/2}$ hangi $\gamma$ ve $m$ için $C^{m,\gamma}(\bar B_1)$'dedir?
2. Bağlantılı bir açık küme üzerinde bir $\gamma > 1$ ile $[u]_\gamma < \infty$ olduğunu varsayın. $u$ nedir?
3. @eq:esc-interpolation ile verilen iki eşitsizliğin $u(x) \to u(\lambda x)$ altında doğru ölçeklendiğini kontrol edin.
4. @prop:esc-compact önermesinin ispatının hangi parçası $\beta = \gamma$ için bozulur?
:::
