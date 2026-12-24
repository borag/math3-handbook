---
title: Logaritmik Sobolev eşitsizlikleri
source: content/P8-high-dimensional-probability/05-entropy-method/05-lsi-gross.md
source_hash: "3a532f8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:lsi-tensorization gereğince tek bir işaret için bir eşitsizlik, küp üzerinde bir eşitsizlik verir. Merkezî limit teoremi de onu Gauss uzayına taşır.

::: lemma lem:lsi-two-points (Bir rastgele işaret) {lean="none: planned; not in Mathlib"}
$\varepsilon_1$ bir rastgele işaret ve $f : \{-1, 1\} \to \mathbb{R}$ olsun. O zaman şu geçerlidir:
$$ \operatorname{Ent}\big( f(\varepsilon_1)^2 \big) \le \tfrac12 \big( f(1) - f(-1) \big)^2 . $$ {#eq:lsi-two-points}
:::

Bu, iki gerçek sayı hakkında bir önermedir (@exr:lsi-two-points). @fig:lsi-two-points her iki tarafı gösteriyor. İki değer birbirine yakın olduğunda taraflar ikinci mertebeye kadar uyuşur.

::: figure fig:lsi-two-points {fig=p8-lsi-two-points width=0.75 panels=1}
$f(x) = 1 + sx$ için @eq:lsi-two-points eşitsizliğinin iki tarafı: entropi (düz çizgi) ve $2s^2$ sınırı (kesikli çizgi). $s = 1$ noktasında $f$'nin değerlerinden biri $0$'dır ve iki taraf $2 \log 2 = 1.386$ ve $2$ olur (noktalar).
:::

::: theorem thm:lsi-cube (Küp üzerinde logaritmik Sobolev eşitsizliği) {lean="none: rests on lem:lsi-two-points"}
Her $f : \{-1, 1\}^n \to \mathbb{R}$ için şu geçerlidir:
$$ \operatorname{Ent}\big( f(\varepsilon)^2 \big) \le \frac12 \sum_{i=1}^n \mathbb{E} \big( f(\varepsilon) - f(\varepsilon^{(i)}) \big)^2 . $$ {#eq:lsi-cube}
:::

::: proof
$\varepsilon_i$ dışındaki bütün işaretleri sabit tutalım. Lemma, $\operatorname{Ent}^{(i)}(f(\varepsilon)^2) \le \frac12 (f(\varepsilon) - f(\varepsilon^{(i)}))^2$ olduğunu söyler. Sağ taraf, $\varepsilon_i$'nin her iki değeri için aynıdır. Beklenen değerleri alın, $i$ üzerinden toplayın ve @thm:lsi-tensorization sonucunu kullanın.
:::

::: theorem thm:lsi-gauss (Gauss uzayında logaritmik Sobolev eşitsizliği) {lean="none: not in Mathlib"}
$f : \mathbb{R}^n \to \mathbb{R}$ sürekli türevlenebilir olsun ve $f(g)$ ile $\lvert \nabla f(g) \rvert$ karesi integrallenebilir olsun. O zaman şu geçerlidir:
$$ \operatorname{Ent}\big( f(g)^2 \big) \le 2 \, \mathbb{E} \lvert \nabla f(g) \rvert^2 . $$ {#eq:lsi-gauss}
:::

Bu, Gross'un **logaritmik Sobolev eşitsizliği**dir (logarithmic Sobolev inequality). $f(g)$'nin büyüklüğü hakkında, varyansı için bir sınırdan daha fazlasını söyler: sağ taraf sonluysa $f(g)^2 \log f(g)^2$ integrallenebilirdir. @fig:lsi-clt küpten Gauss uzayına geçiş adımını gösteriyor.

::: figure fig:lsi-clt {fig=p8-lsi-clt width=1.0 panels=2}
$m$ işaretin normalleştirilmiş toplamı $S_m$'nin $f(x) = 1 + \sin x$ fonksiyonu. Sol: $f$'nin grafiği ve $S_{16}$'nın $17$ değerindeki değerleri (noktalar). Bir işareti ters çevirmek $S_{16}$'yı $\frac12$ uzaklığındaki bir komşuya taşır. Sağ: $m \le 40$ için $f(S_m)^2$'nin entropisi (düz çizgi) ve @eq:lsi-cube eşitsizliğinin sınırı (kesikli çizgi). İnce çizgiler $0.718$ ve $1.135$ limitleridir; bunlar bu $f$ için @eq:lsi-gauss eşitsizliğinin iki tarafıdır.
:::

::: proof
Önce $f$'nin her mertebeden sürekli türevleri olsun ve $f$ bir yuvarın dışında $0$ olsun. @thm:lsi-poincare ispatındaki, $nm$ işaretin $S_m$ toplamlarını alalım. @eq:lsi-clt-step eşitsizliğini veren kestirim şimdi şunu verir:
$$ \operatorname{Ent}\big( f(S_m)^2 \big) \le 2 \, \mathbb{E} \lvert \nabla f(S_m) \rvert^2 + \frac{n C'}{2\sqrt m} , $$
çünkü sabit, $\frac14$ yerine $\frac12$'dir. $y^2 \log y^2$ fonksiyonu, $y = 0$ noktasındaki $0$ değeriyle süreklidir. Bu yüzden $f^2 \log f^2$, $f^2$ ve $\lvert \nabla f \rvert^2$ sınırlı ve süreklidir, $m \to \infty$ da @eq:lsi-gauss eşitsizliğini verir.

Şimdi $f$ teoremdeki gibi olsun ve $f_R$'ler o ispatın 2. Adımındaki fonksiyonlar olsun. Oradaki düzgün yaklaşım, $f_R$ için @eq:lsi-gauss eşitsizliğini verir. $R \to \infty$ için $\mathbb{E} f_R(g)^2 \to \mathbb{E} f(g)^2$ ve $\mathbb{E} \lvert \nabla f_R(g) \rvert^2 \to \mathbb{E} \lvert \nabla f(g) \rvert^2$ olur. $f_R^2 \log f_R^2$ fonksiyonları her noktada $f^2 \log f^2$ fonksiyonuna yakınsar ve hepsinin değeri en az $-\frac1e$ olur. Fatou lemması gereğince şu geçerlidir:
$$ \mathbb{E}\big[ f(g)^2 \log f(g)^2 \big] \le \liminf_{R \to \infty} \mathbb{E}\big[ f_R(g)^2 \log f_R(g)^2 \big] , $$
dolayısıyla $\operatorname{Ent}(f(g)^2) \le \liminf \operatorname{Ent}(f_R(g)^2) \le 2 \, \mathbb{E} \lvert \nabla f(g) \rvert^2$.
:::

::: example ex:lsi-exponential (Eşitlik veren fonksiyonlar)
$n = 1$ ve $a \in \mathbb{R}$ olmak üzere $f(x) = e^{ax}$ olsun. $\mathbb{E} e^{sg} = e^{s^2/2}$ eşitliğinden ve onun türevi $\mathbb{E}[g e^{sg}] = s e^{s^2/2}$ eşitliğinden, $s = 2a$ ile şunu elde ederiz:
$$ \operatorname{Ent}(e^{2ag}) = 2a \cdot 2a e^{2a^2} - e^{2a^2} \cdot 2a^2 = 2a^2 e^{2a^2} , \qquad 2 \, \mathbb{E} f'(g)^2 = 2a^2 e^{2a^2} . $$
Demek ki üstel fonksiyonlar eşitlik verir ve $2$ sabiti en iyi sabittir. Varyans için eşitlik doğrusal fonksiyonlardaydı.
:::

Logaritmik Sobolev eşitsizliği Poincaré eşitsizliğinden daha güçlüdür. Bir dağılım @eq:lsi-gauss eşitsizliğini $2$ yerine $2v$ sabitiyle sağlıyorsa @eq:lsi-poincare eşitsizliğini $v$ sabitiyle sağlar (@exr:lsi-poincare-from-log). Öbür yön yanlıştır: doğru üzerindeki üstel dağılımın bir Poincaré eşitsizliği vardır [@bakrygentilledoux2014, Bölüm 4], ama logaritmik Sobolev eşitsizliği yoktur (@exr:lsi-exponential-law). Küp üzerinde @thm:lsi-cube, ortalamaların $L^q$ normları için de sınırlar verir (@exr:lsi-hypercontractive).

::: check chk:lsi-gross
1. $A \subseteq \{-1, 1\}^n$ kümesinin $k > 0$ noktası olsun. @thm:lsi-cube sonucunu $\mathbf{1}_A$'ya uygulayın. Küpün, uçlarından yalnız biri $A$'da olan ayrıtlarının sayısı için ne elde edersiniz?
2. @thm:lsi-gauss ispatı, $f$'nin bir yuvarın dışında $0$ olduğunu nerede kullanır?
:::
