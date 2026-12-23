---
title: Ortalama ergodik teorem
source: content/N16-ergodic-theory/12-amenable-groups/06-flr-mean-ergodic.md
source_hash: "567130c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Von Neumann'ın teoremi (@thm:bkh-von-neumann) ortalamalar hakkında tek bir olguya ihtiyaç duyar: zamanda bir adım onları az değiştirir. Bir Følner dizisinde bu özellik tanım gereği vardır.

::: theorem thm:flr-mean-ergodic (Amenabl gruplar için ortalama ergodik teorem)
$\Gamma$, $(X, \mathcal{B}, \mu)$ olasılık uzayı üzerinde etki etsin ve $\mu$'yü korusun. $(F_n)$, $\Gamma$'nın bir Følner dizisi olsun.

1. $f \in L^2(\mu)$ ise $\lVert A_{F_n}f - \mathbb{E}[f \mid \mathcal{I}_\Gamma] \rVert_2 \to 0$'dır.
2. $f \in L^1(\mu)$ ise $\lVert A_{F_n}f - \mathbb{E}[f \mid \mathcal{I}_\Gamma] \rVert_1 \to 0$'dır.
:::

::: proof
*Madde 1.* $V_hf = f \circ T_h$ dönüşümleri, $L^2$'nin iç çarpımı koruyan, birebir örten doğrusal dönüşümleridir. $M$, $u \in L^2$ ve $h \in \Gamma$ olmak üzere $V_hu - u$ fonksiyonlarının germesi olsun. $\langle f, V_hu - u \rangle = \langle V_h^{-1}f - f, u \rangle$'dur. Demek ki $f$, ancak ve ancak bütün $h$'ler için $f \circ T_{h^{-1}} = f$ ise $M$'ye ortogonaldir. @lem:flr-invariant gereğince bu $f$'ler, sıfır ölçülü kümeler farkıyla, $L^2(\mathcal{I}_\Gamma)$'yı oluşturur. @thm:hilb-decomposition ve @prop:hilb-perp-perp gereğince her $f \in L^2$, $f_1 \in L^2(\mathcal{I}_\Gamma)$ ve $f_2 \in \overline{M}$ olmak üzere $f = f_1 + f_2$'dir. @thm:cexp-l2-projection gereğince $f_1 = \mathbb{E}[f \mid \mathcal{I}_\Gamma]$'dır.

Hemen her yerde $A_{F_n}f_1 = f_1$'dir. Öbür kısım için @eq:flr-average, $\lVert A_{F_n}(V_hu - u) \rVert_2 \le \lVert u \rVert_2 \cdot \lvert hF_n \triangle F_n \rvert / \lvert F_n \rvert \to 0$ verir. Demek ki her $v \in M$ için $A_{F_n}v \to 0$'dır. $\lVert A_{F_n}v \rVert_2 \le \lVert v \rVert_2$ olduğundan bu, $M$'nin kapanışına genişler ve $A_{F_n}f_2 \to 0$'dır.

*Madde 2.* $\varepsilon > 0$ olsun ve $\lVert f - g \rVert_1 < \varepsilon$ olan bir $g \in L^2$ seçelim. Ne $A_{F_n}$ ne de koşullu beklenen değer $L^1$ normunu büyütür (@prop:cexp-contraction). Demek ki $\lVert A_{F_n}f - \mathbb{E}[f \mid \mathcal{I}_\Gamma] \rVert_1 \le 2\varepsilon + \lVert A_{F_n}g - \mathbb{E}[g \mid \mathcal{I}_\Gamma] \rVert_1$'dir. Son norm en çok $L^2$ normu kadardır ve o da $0$'a yakınsar.
:::

Limit Følner dizisine bağlı değildir. $\mathbb{Z}$ için teorem, $l_n \to \infty$ olduğu sürece, herhangi $c_n$ başlangıçlarıyla $[c_n, c_n + l_n)$ aralıkları için doğrudur. Birbiriyle değişmeli iki dönüşüm için @eq:flr-square-average ortalamalarının limitini verir.

::: example ex:flr-coloring (Düzlemin bir boyaması)
$\mathbb{Z}^2$'nin her noktasını hilesiz bir parayla siyaha ya da beyaza boyayın; $0$ noktası siyahsa $f(x) = 1$, değilse $f(x) = 0$ olsun. Kaydırma ergodiktir (@prop:flr-bernoulli). Demek ki $[0, n)^2$ karesindeki siyah noktaların oranı $L^2$'de $\frac12$'ye yakınsar. Noktalar bağımsız olduğundan bu oranın standart sapması $\frac{1}{2n}$'dir. Hesaplanmış bir boyamada $n = 8$, $64$ ve $1024$ için oranlar $0.4531$, $0.5078$ ve $0.4998$'dir (@fig:flr-average).
:::

::: figure fig:flr-average {fig=n16-flr-average width=0.95 panels=2}
Solda: $[0, 32)^2$'nin rastgele bir boyaması ve kenarları $4$, $8$ ve $16$ olan kareler. Sağda: aynı boyamada $n = 4, 8, \dots, 1024$ için $[0, n)^2$'deki siyah noktaların oranı. Gri şerit $\frac12 \pm \frac1n$, yani iki standart sapmadır.
:::

Teorem, tek bir boyamanın ortalamalarının yakınsadığını söylemez.

::: check chk:flr-mean-ergodic
1. $\Gamma$ sonlu ve $F_n = \Gamma$ olsun. Teorem ne söyler?
2. İspat, $f \circ T_g^{-1}$'in $F_n$ üzerinden ortalamaları için nerede bozulurdu? Hangi gruplar için fark yoktur?
:::
