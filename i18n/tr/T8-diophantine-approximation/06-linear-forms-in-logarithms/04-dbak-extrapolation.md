---
title: Ekstrapolasyon
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/04-dbak-extrapolation.md
source_hash: "7ddb6273"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şu anda $N$ tane $l$ noktası ve bütün $\lvert m\rvert \leq N^2$ için $\varphi_m(l) = 0$ olur, çünkü $\Phi$ bunun için kuruldu. Türevlerin bir kısmıyla ödeme yapıp daha fazla nokta elde edebilir miyiz? Edebiliriz: türevlerin yarısını kaybederiz ve noktaların sayısı $N$'nin bir kuvveti kadar büyür.

$J \geq 0$ tam sayıları için şöyle tanımlayalım:
$$ S_J = N^{1 + J/(8n)}, \qquad T_J = \frac{N^2}{2^J} . $$ {#eq:dbak-steps}

::: proposition prop:dbak-extrapolation (Ekstrapolasyon) {lean="none: a step of the proof on paper"}
$J_1 \geq 0$ bir tam sayı olsun, $N$ büyük olsun, bu kez $J_1$'e de bağlı olarak, ve @prop:dbak-auxiliary içindeki fonksiyonları alalım. O zaman $0 \leq J \leq J_1$ için şu geçerlidir:
$$ \varphi_m(l) = 0 \qquad\text{şu değerler için: } \lvert m\rvert \leq T_J \text{ ve şu koşulu sağlayan bütün } l \text{ tam sayıları: } 1 \leq l \leq S_J . $$ {#eq:dbak-extrapolation}
:::

@fig:dbak-extrapolation içinde görüldüğü gibi, her adımda $T_J$ mertebesi düşer ve noktaların sayısı $S_J$ büyür.

::: figure fig:dbak-extrapolation {fig=t8-dbak-extrapolation width=0.85}
$n = 2$ için adımlar. Yatay eksen $\log S_J/\log N$ üssüdür, düşey eksen ise $T_J/N^2$'dir. Her adım mertebeyi yarıya indirir ve noktaların sayısını $N^{1/16}$ ile çarpar. Kesikli çizgi $S_J = N^6$ hedefidir.
:::

İspat $J$ üzerinde tümevarımla yapılır. $J = 0$ için iddia @prop:dbak-auxiliary ile verilir. Şimdi $J < J_1$ olsun, @eq:dbak-extrapolation eşitliğinin $J$ için geçerli olduğunu varsayalım ve $\lvert m\rvert \leq T_{J+1}$, $S_J < l \leq S_{J+1}$ ve $f = \varphi_m$ olsun. $f(l) = 0$ olduğunu göstermeliyiz. $S = \lfloor S_J\rfloor$ ve $T = \lfloor T_{J+1}\rfloor + 1$ yazarız.

*Yüksek mertebeden sıfırlar.* @eq:dbak-phi-prime eşitliği $j$ kez kullanılırsa, $f^{(j)}$ türevi, $\lvert m'\rvert = j$ olmak üzere $\varphi_{m + m'}$ fonksiyonlarının bir doğrusal bileşimidir. $j \leq T_{J+1}$ için $\lvert m + m'\rvert \leq 2T_{J+1} = T_J$ olur. Bu yüzden varsayım gereğince $0 \leq j \leq T - 1$ ve $k = 1, \dots, S$ için $f^{(j)}(k) = 0$ olur. Demek ki $f$'nin bu $k$'lerin her birinde mertebesi en az $T$ olan bir sıfırı vardır ve $E(z) = \prod_{k=1}^S(z - k)^T$ olmak üzere $g = f/E$ bir tam fonksiyondur.

*Çember.* $\rho = N^{1 + (J+2)/(8n)}$ olsun. O zaman $\rho = N^{1/(8n)}S_{J+1}$ olur ve büyük $N$ için bu en az $2S_{J+1}$'dir. Noktalar ve çember @fig:dbak-circles içindedir. $\lvert z\rvert = \rho$ için $\lvert z - k\rvert \geq \rho - S_J \geq \frac\rho2$ ve $\lvert l - k\rvert < l \leq S_{J+1}$ olur. Böylece şunu elde ederiz:
$$ \Bigl\lvert\frac{E(l)}{E(z)}\Bigr\rvert \leq \Bigl(\frac{2S_{J+1}}{\rho}\Bigr)^{ST} = \bigl(2N^{-1/(8n)}\bigr)^{ST} . $$ {#eq:dbak-ratio}
$l$ noktası çemberin içindedir. $g$ için maksimum ilkesi gereğince (@thm:cif-maximum-modulus), $\lvert g(l)\rvert$ en çok $\lvert g\rvert$'nin çember üzerindeki en büyük değeri kadardır. Bu nedenle şu geçerlidir:
$$ \lvert f(l)\rvert \leq \bigl(2N^{-1/(8n)}\bigr)^{ST}\max_{\lvert z\rvert = \rho}\lvert f(z)\rvert . $$ {#eq:dbak-max-principle}

::: figure fig:dbak-circles {fig=t8-dbak-circles width=0.7}
Bir adım. Dolu noktalar yüksek mertebeden $1, \dots, S$ sıfırlarıdır. İçi boş noktalar, $S_{J+1}$'e kadar olan yeni tam sayılardır. Çemberin yarıçapı $\rho$'dur ve bu $N^{1/(8n)}$ kat daha büyüktür.
:::

*Her iki sınır.* $X = N^{3 + J/(8n)}$ olsun. $S \geq \frac12S_J$ ve $T \geq T_{J+1}$ olduğundan şu geçerlidir:
$$ ST \geq \frac12N^{1 + J/(8n)} \cdot \frac{N^2}{2^{J+1}} = \frac{X}{2^{J+2}} . $$ {#eq:dbak-gain}
Şimdi $L \leq N^{2 - 2/(8n)}$ eşitsizliği $L\rho \leq N^{3 + J/(8n)} = X$ verir. Bu yüzden @lem:dbak-values içindeki 1. madde, $\lvert f\rvert$'yi çember üzerinde $\exp(c(N^3 + X)) \leq \exp(2cX)$ ile üstten sınırlar. @eq:dbak-max-principle ile birlikte şunu elde ederiz:
$$ \log\lvert f(l)\rvert \leq X\Bigl(2c - \frac{1}{2^{J+2}}\log\frac{N^{1/(8n)}}{2}\Bigr) . $$ {#eq:dbak-upper}
Öte yandan $Ll \leq LS_{J+1} \leq N^{3 + (J-1)/(8n)} \leq X$ olur. $f(l) \neq 0$ ise @lem:dbak-values içindeki 3. madde şunu verir:
$$ \log\lvert f(l)\rvert \geq -c(N^3 + Ll) \geq -2cX . $$ {#eq:dbak-lower}
$J$ sayısı, sabit $J_1$ sayısından küçüktür. Bu yüzden büyük $N$ için @eq:dbak-upper içindeki logaritma, iki eşitsizliğin $c$ sabitleri için $2^{J_1 + 2} \cdot 4c$'den büyüktür. O zaman @eq:dbak-upper ile @eq:dbak-lower çelişir. Demek ki $f(l) = 0$ olur. Bu, @prop:dbak-extrapolation önermesini ispatlar.

Denge çok hassastır. Her iki sınırda aynı $X$ kuvveti vardır ve kazanç bir $\log N$ çarpanıdır. Bu çarpan sabitleri yener, çünkü adımların sayısı $N$ seçilmeden önce sabitlenir.

::: example ex:dbak-parameters (İki ve üç logaritma için üsler)
Tabloda $N$'nin üsleri vardır. “Kazanç” sütunu $ST$'nin üssüdür.

| $n$ | $J$ | $L$ | $S_J$ | $\rho$ | kazanç | $L\rho$ | $LS_{J+1}$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $2$ | $0$ | $15/8$ | $1$ | $9/8$ | $3$ | $3$ | $47/16$ |
| $2$ | $79$ | $15/8$ | $95/16$ | $97/16$ | $127/16$ | $127/16$ | $63/8$ |
| $3$ | $0$ | $23/12$ | $1$ | $13/12$ | $3$ | $3$ | $71/24$ |
| $3$ | $167$ | $23/12$ | $191/24$ | $193/24$ | $239/24$ | $239/24$ | $119/12$ |

Her satırda kazanç $L\rho$'ya eşittir ve $LS_{J+1}$ daha küçüktür. Sonraki kısım $J_1 = 16n^2 + 8n$ adım kullanır. Bu sayı $n = 2$ için $80$, $n = 3$ için $168$'dir ve o zaman $S_{J_1} = N^{2n+2}$ olur. $n = 2$ için son mertebe $T_{80} = N^2/2^{80}$, yalnızca $N \geq 2^{640}$ için en az $N^{15/8}$ olur. Bunun bir zararı yoktur, çünkü $N$ sonucun bir parçası değildir.
:::

::: pitfall pit:dbak-order (Önce adımlar, sonra büyüklük)
Bir tek $N$ ile sonsuz sayıda adım atamayız. $J > 2\log N/\log2$ adımdan sonra $N^2/2^J$ mertebesi $1$'den küçüktür. Seçim sırası şöyledir: $n$ ve $\alpha_i$, $\beta_r$ sayıları; sonra $J_1$; sonra $N$; sonra $p(\lambda)$ katsayıları.
:::

::: check chk:dbak-extrapolation
1. $n = 2$ ve $J = 16$ için $S_J$'nin üssü ve $T_J/N^2$ çarpanı nedir?
2. Bu kısımda $l$ noktası neden bir tam sayı olmalıdır?
3. $L$'nin $N^{2 - 1/(8n)}$ olduğunu varsayın. $L\rho$ ve $ST$'nin üslerini karşılaştırın. Adım yine de işe yarar mı?
:::
