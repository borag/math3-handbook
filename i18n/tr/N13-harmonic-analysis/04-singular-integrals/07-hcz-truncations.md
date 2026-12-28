---
title: "Hemen her yerdeki değerler"
source: content/N13-harmonic-analysis/04-singular-integrals/07-hcz-truncations.md
source_hash: "a56bfbb4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f \in L^p$ için @thm:hcz-main teoreminin $T$ operatörü $L^p$'de bir limittir. Hemen her noktadaki limiti istiyoruz ve bunun için bütün kesilmeler için aynı anda geçerli olan tek bir sınır gerekir. $T$, çekirdeği $K$ olan bir Calderón-Zygmund operatörü olsun. $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ ve her $x$ için şunlar tanımlansın:
$$ T_\varepsilon f(x) = \int_{|x - y| > \varepsilon} K(x, y) f(y) \, dy , \qquad T^* f(x) = \sup_{\varepsilon > 0} |T_\varepsilon f(x)| . $$ {#eq:hcz-maximal-truncation}
İntegral, Kısım 4.4'teki gibi mutlak yakınsar. Sabit tutulan $x$ için $\varepsilon$'a göre sağdan süreklidir, dolayısıyla rasyonel $\varepsilon$'lar üzerinden supremum aynıdır ve $T^* f$ bir Borel fonksiyonudur.

::: pitfall
Bu kısımda $T^*$ maksimal kesilmedir. $T$'nin eşlenik operatörü değildir. Doğrusal değildir, ama alt doğrusaldır.
:::

Hilbert dönüşümü için Bölüm 3, $H^* f \le C (M(Hf) + Mf)$ Cotlar eşitsizliğini ispatlar (@thm:hht-cotlar). Orada bu, $\frac12$ kuvvetini taşıyan bir biçimden çıkar ve burada her $r < 1$ kuvvetine izin veririz. Kuvvetle birlikte eşitsizlik, $M(Tf)$'nin her yerde sonsuz olabildiği $f \in L^1$ için de yararlıdır.

::: theorem thm:hcz-cotlar (Cotlar eşitsizliği) {lean="none: new; the Carleson project proves a form of it, but Mathlib does not"}
$T$, $A$ ve $\delta$ sabitleriyle bir Calderón-Zygmund operatörü olsun.

1. $0 < r < 1$ olsun. Yalnızca $n$, $\delta$ ve $r$'ye bağlı bir $C$ sabiti vardır öyle ki $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ ve her $x$ için
$$ T^* f(x) \le C \Big( \big( M(|Tf|^r)(x) \big)^{1/r} + A \, Mf(x) \Big) . $$ {#eq:hcz-cotlar}
2. Yalnızca $n$ ve $\delta$'ya bağlı, şunu sağlayan bir $C$ sabiti vardır:
$$ \lVert T^* f \rVert_p \le C A \max(p, p') \lVert f \rVert_p \quad (1 < p < \infty) , \qquad |\{T^* f > \alpha\}| \le \frac{C A}{\alpha} \lVert f \rVert_1 . $$ {#eq:hcz-maximal-bounds}
:::

Düşünce, $T_\varepsilon f(x)$'i $x$ yakınındaki $w$ noktalarında $Tf$ ile karşılaştırmaktır. $f_2$, $f$'nin $B_\varepsilon(x)$ dışındaki parçası olsun. O zaman $T_\varepsilon f(x)$, $x$ noktasında $Tf_2$'nin integralidir ve $K$'nin pürüzsüzlüğü gereğince hemen hemen $Tf_2(w)$'dir. $f$'nin $x$ yakınındaki parçası ortalamasıyla denetlenir.

::: proof
*Madde 1.* $\{|x - y| \le \varepsilon\}$ üzerinde $f_1 = f$, başka yerlerde $f_1 = 0$ ve $f_2 = f - f_1$ olsun. $B = B_{\varepsilon/2}(x)$ olsun. @prop:hcz-kernel-formula gereğince hemen her $w \in B$, $Tf_2(w) = \int K(w, y) f_2(y) \, dy$'yi sağlar. $|x - y| > \varepsilon$ için $|x - y| > 2|x - w|$'dir, dolayısıyla @def:hcz-kernel tanımının 3. koşulu şunu verir:
$$ |T_\varepsilon f(x) - Tf_2(w)| \le A \Big( \frac\varepsilon2 \Big)^\delta \int_{|x - y| > \varepsilon} \frac{|f(y)|}{|x - y|^{n + \delta}} \, dy \le \frac{2^n \omega_n}{2^\delta - 1} \, A \, Mf(x) . $$
Son adım için bölgeyi $2^k \varepsilon < |x - y| \le 2^{k+1} \varepsilon$ kabuklarına kesin. Böyle bir kabuk üzerinde integral en çok $(2^k \varepsilon)^{-n-\delta} \, \omega_n (2^{k+1} \varepsilon)^n \, Mf(x)$'tir. $f_1$ fonksiyonu $L^1 \cap L^p$'dedir ve @thm:hcz-weak teoreminden sonra gördüğümüz gibi $T$'nin iki genişlemesi de orada çakışır. $Tf_2 = Tf - Tf_1$ olduğundan hemen her $w \in B$ için şunu elde ederiz:
$$ |T_\varepsilon f(x)| \le |Tf(w)| + |Tf_1(w)| + C A \, Mf(x) . $$
$r < 1$ için alt toplamsal olan $r$'inci kuvveti ve $w \in B$ üzerinden ortalamayı alın. Birinci terim en çok $M(|Tf|^r)(x)$ verir. İkincisi @prop:hmx-kolmogorov ve $f_1 \in L^1$ için zayıf sınırla sınırlanır:
$$ \frac{1}{|B|} \int_B |Tf_1|^r \, dw \le \frac{1}{1 - r} \Big( \frac{C A}{|B|} \lVert f_1 \rVert_1 \Big)^r \le \frac{1}{1 - r} \big( 2^n C A \, Mf(x) \big)^r . $$
Şimdi $\frac1r$ kuvvetini alın. Sabit $\varepsilon$'a bağlı değildir.

*Madde 2.* $r = \frac12$ ve $h = |Tf|^{1/2}$ olsun. $p > 1$ için $L^{2p}$ üzerindeki maksimal eşitsizliğin (@ex:hip-maximal) yalnızca $n$'ye bağlı bir sabiti vardır, çünkü $2p \ge 2$'dir. Demek ki $\lVert (Mh)^2 \rVert_p = \lVert Mh \rVert_{2p}^2 \le C_n \lVert h \rVert_{2p}^2 = C_n \lVert Tf \rVert_p$'dir. @eq:hcz-weak-lp ve $\lVert Mf \rVert_p \le C_n p' \lVert f \rVert_p$ ile bu, ilk sınırı verir.

$p = 1$ ve $N = C A \lVert f \rVert_1$ olsun, dolayısıyla zayıf sınır gereğince $|\{h > t\}| \le N t^{-2}$'dir. $h \le h 1_{\{h > t\}} + t$ olduğundan @thm:ldiff-maximal-inequality şunu verir:
$$ |\{Mh > 2t\}| \le \frac{3^n}{t} \int_{\{h > t\}} h \, dx = \frac{3^n}{t} \Big( t \, |\{h > t\}| + \int_t^\infty |\{h > s\}| \, ds \Big) \le \frac{2 \cdot 3^n N}{t^2} . $$
Demek ki $(Mh)^2$, $8 \cdot 3^n N$ sabitiyle bir zayıf sınırı sağlar ve $Mf$ de $3^n \lVert f \rVert_1$ ile sağlar. Şimdi @eq:hcz-cotlar ikinci sınırı verir.
:::

$1 < p < \infty$ için Hölder eşitsizliği, $r = \frac12$ ile @eq:hcz-cotlar eşitsizliğini Bölüm 3'ün biçimi olan $T^* f \le C (M(Tf) + A \, Mf)$'ye çevirir.

::: corollary cor:hcz-pointwise (Hemen her yerde tekil integraller) {lean="none: new; Mathlib has no singular integrals"}
$K(x - y)$ bir Calderón-Zygmund çekirdeği olsun, $K$, @eq:hcz-cancel koşulunu sağlasın ve $\int_{\varepsilon < |x| < 1} K \, dx$'in $\varepsilon \to 0$ için bir limiti olduğunu varsayalım. $1 \le p < \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ olsun. O zaman hemen her $x$ için $T_\varepsilon f(x) \to Tf(x)$'tir.
:::

::: proof
@thm:hcz-main gereğince $T$ bir Calderón-Zygmund operatörüdür ve iki kısmın kesilmeleri aynıdır. $\Lambda f(x)$, $\varepsilon \to 0$ için $|T_\varepsilon f(x) - Tf(x)|$'in üst limiti olsun. Kompakt destekli $h \in C^1(\mathbb{R}^n)$ için @thm:hcz-main teoreminin 3. maddesi gereğince hemen her yerde $\Lambda h = 0$'dır. Demek ki hemen her yerde $\Lambda f \le T^*(f - h) + |T(f - h)|$'dir. @eq:hcz-maximal-bounds, @eq:hcz-main ve Markov eşitsizliği gereğince
$$ |\{\Lambda f > 2\alpha\}| \le \Big( \frac{C}{\alpha} \lVert f - h \rVert_p \Big)^p , $$
burada $C$, $h$'ye bağlı değildir. Böyle $h$'ler $L^p$'de yoğundur, dolayısıyla $\{\Lambda f > 2\alpha\}$ her $\alpha > 0$ için sıfır ölçülü bir kümedir.
:::

Demek ki bir Riesz dönüşümü için @eq:hcz-riesz-transform içindeki limit hemen her $x$'te, $f \in L^1$ için de vardır. $n = 1$ için bu, @cor:hht-pointwise sonucudur. Evrişim olmayan bir Calderón-Zygmund operatörü de @eq:hcz-maximal-bounds sınırlarını taşır, ama kesilmelerinin yakınsaması gerekmez.

::: check chk:hcz-truncations
1. $T = I$ birim operatörü için $T_\varepsilon$ ve $T^*$ nedir?
2. 1\. maddenin ispatının hangi adımı $r = 1$ ve $f \in L^1$ için bozulur?
3. @cor:hcz-pointwise sonucunun varsayımları altında hemen her yerde $|Tf| \le T^* f$ olduğunu gösterin.
:::
