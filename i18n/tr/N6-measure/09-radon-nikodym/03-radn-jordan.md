---
title: Jordan ayrışımı
source: content/N6-measure/09-radon-nikodym/03-radn-jordan.md
source_hash: "8cd8dbb1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Hahn ayrışımı $(P, N)$, $\nu$'yü iki ölçüye böler. Biri yalnızca $P$'yi görür, öbürü yalnızca $N$'yi görür.

::: definition def:radn-mutually-singular (Karşılıklı tekil ölçüler)
$\mathcal{A}$ üzerindeki iki $\lambda_1$ ve $\lambda_2$ ölçüsü için $\lambda_1(E) = 0$ ve $\lambda_2(X \setminus E) = 0$ olacak şekilde bir $E \in \mathcal{A}$ kümesi varsa bu ölçülere **karşılıklı tekil** (mutually singular) denir. Bunu $\lambda_1 \perp \lambda_2$ ile yazarız.
:::

Yani $\lambda_1$, $X \setminus E$ üzerinde yaşar, $\lambda_2$ ise $E$ üzerinde yaşar. Bağıntı simetriktir: $X \setminus E$ kümesi $\lambda_2 \perp \lambda_1$ olduğunu gösterir. Örneğin $\mathbb{R}$ üzerinde $E = \{0\}$ ile $m \perp \delta_0$ olur, dolayısıyla $\delta_0 \perp m$ de olur.

::: theorem thm:radn-jordan (Jordan ayrışımı)
$\nu$, $(X, \mathcal{A})$ üzerinde bir Hahn ayrışımı $(P, N)$ olan bir işaretli ölçü olsun. O zaman
$$ \nu^+(A) = \nu(A \cap P) , \qquad \nu^-(A) = -\nu(A \cap N) \qquad (A \in \mathcal{A}) $$ {#eq:radn-jordan}
ölçüleri, $\nu = \nu^+ - \nu^-$ ve $\nu^+ \perp \nu^-$ olacak şekilde sonlu ölçülerdir ve bu özellikleri taşıyan tek çift bunlardır. Herhangi iki sonlu $\lambda_1$ ve $\lambda_2$ ölçüsü için $\nu = \lambda_1 - \lambda_2$ ise $\nu^+ \le \lambda_1$ ve $\nu^- \le \lambda_2$ olur.
:::

::: proof
$A \mapsto \nu(A \cap P)$ dönüşümü sayılabilir toplamsaldır ve $P$ pozitif olduğu için $\ge 0$'dır. Demek ki $\nu^+$ bir sonlu ölçüdür, $\nu^-$ de öyledir. $A$, $A \cap P$ ve $A \cap N$ kümelerinin ayrık birleşimi olduğundan $\nu(A) = \nu^+(A) - \nu^-(A)$ olur. Ayrıca $\nu^+(N) = 0$ ve $\nu^-(P) = 0$ olduğundan $\nu^+ \perp \nu^-$ olur. $\nu = \lambda_1 - \lambda_2$ ise
$$ \nu^+(A) = \lambda_1(A \cap P) - \lambda_2(A \cap P) \le \lambda_1(A \cap P) \le \lambda_1(A) , $$
ve aynı biçimde $\nu^-(A) \le \lambda_2(A)$ olur. Teklik @exr:radn-jordan-proof ile ispatlanır.
:::

$(\nu^+, \nu^-)$ çifti $\nu$'nün Jordan ayrışımıdır; bu kavrama **işaretli ölçünün Jordan ayrışımı** (Jordan decomposition of a signed measure) denir. @thm:radn-hahn içindeki tekliğe göre bu çift, $(P, N)$ seçimine bağlı değildir.

::: definition def:radn-total-variation (Toplam değişim)
Bir $\nu$ işaretli ölçüsünün **toplam değişim ölçüsü** (total variation measure) $|\nu| = \nu^+ + \nu^-$ ölçüsüdür.
:::

O zaman $|\nu(A)| \le \nu^+(A) + \nu^-(A) = |\nu|(A)$ olur ve bir $A$ kümesi ancak ve ancak $|\nu|(A) = 0$ ise $\nu$ için sıfır kümesidir. $|\nu|(X) = \nu(P) - \nu(N)$ sayısı, $\nu$'nün toplam değişimidir. $\nu$'nün bir yoğunluğu varsa parçalarının da yoğunlukları vardır.

::: proposition prop:radn-density-parts
$f$, $\mu$ için integrallenebilir olsun ve $\nu = f \cdot \mu$ olsun. O zaman $\nu^+ = f^+ \cdot \mu$, $\nu^- = f^- \cdot \mu$ ve $|\nu| = |f| \cdot \mu$ olur.
:::

::: proof
$P = \{f \ge 0\}$ ve $N = \{f < 0\}$ Hahn ayrışımını alın. O zaman $\nu^+(A) = \int_{A \cap P} f \, d\mu = \int_A f^+ \, d\mu$ ve $\nu^-(A) = -\int_{A \cap N} f \, d\mu = \int_A f^- \, d\mu$ olur. $f^+ + f^- = |f|$ ile bunları toplayın.
:::

@fig:radn-opening içindeki ölçü için $\nu^+([0, x]) = \int_0^x f^+ \, dm$ ve $\nu^-([0, x]) = \int_0^x f^- \, dm$ eğrileri @fig:radn-jordan içinde çizilmiştir. @sec:radn-signed içindeki $x_0 \approx 0.551$ sıfırı ve $\sin \pi x_0 = \sqrt{1 - 1/(4\pi^2)}$ ile toplam kütleler $\nu^+(X) = 3 \sin \pi x_0 + \frac32 x_0 \approx 3.788$ ve $\nu^-(X) = \nu^+(X) - \frac32 \approx 2.288$ olur. Böylece $|\nu|(X) \approx 6.076$ bulunur.

::: figure fig:radn-jordan {fig=n6-radn-jordan width=0.95}
$\nu = f \cdot m$ ölçüsünün Jordan ayrışımı; $[0, 3]$ üzerinde $f(x) = \pi \cos \pi x + \frac12$. $x \mapsto \nu^+([0, x])$ ve $x \mapsto \nu^-([0, x])$ eğrileri artar ve her biri, öbürünün yükseldiği yerde sabittir. Farkları kesikli çizilen $F(x) = \sin \pi x + \frac{x}{2}$ eğrisidir. Toplamları ise $6.076$'da biten $x \mapsto |\nu|([0, x])$ eğrisidir.
:::

@fig:radn-jordan içindeki eğriler, N3'teki $p$ ve $n$ artan fonksiyonlarıdır. Sıradaki sonuç bunu $\mathbb{R}$ üzerindeki her işaretli ölçü için söyler.

::: proposition prop:radn-distribution-jordan (Jordan'ın iki ayrışımı)
$\nu$, $\mathcal{B}(\mathbb{R})$ üzerinde bir işaretli ölçü, $F(x) = \nu((-\infty, x])$ ve $a < b$ olsun. O zaman $F \in BV[a, b]$ olur ve @thm:bv-jordan içindeki $v$, $p$ ve $n$ fonksiyonları $v(x) = |\nu|((a, x])$, $p(x) = \nu^+((a, x])$ ve $n(x) = \nu^-((a, x])$ olur.
:::

::: proof
$a = t_0 < \dots < t_k = x$ ve $I_i = (t_{i-1}, t_i]$ olsun. O zaman
$$ \sum_{i=1}^{k} |F(t_i) - F(t_{i-1})| = \sum_{i=1}^{k} |\nu(I_i)| \le \sum_{i=1}^{k} |\nu|(I_i) = |\nu|((a, x]) . $$
Demek ki $F \in BV[a, b]$ ve $v(x) \le |\nu|((a, x])$ olur. Karşıt yön için: $F$, yukarıdan süreklilik nedeniyle sağdan süreklidir. O zaman @prop:bv-variation-continuous içindeki ispatın sağ taraf durumu, $v$'nin sağdan sürekli olduğunu gösterir; $p$ ve $n$ de öyledir. @thm:omeas-stieltjes gereğince bunlar, $(a, b]$ üzerinde $\mu_p$ ve $\mu_n$ sonlu ölçülerinin dağılım fonksiyonlarıdır. $F(x) - F(a) = p(x) - n(x)$ olduğundan, $\nu^+ + \mu_n$ ve $\mu_p + \nu^-$ sonlu ölçüleri her $(s, t] \subseteq (a, b]$ aralığında eşittir. @thm:salg-uniqueness gereğince $(a, b]$'nin bütün Borel kümelerinde eşittirler. Böylece orada $\nu = \mu_p - \mu_n$ olur. $\nu^\pm$'nin $(a, b]$ üzerindeki kısıtlamaları, $\nu$'nün kısıtlamasının Jordan ayrışımıdır, bu yüzden @thm:radn-jordan, $\nu^+ \le \mu_p$ ve $\nu^- \le \mu_n$ verir. Dolayısıyla $|\nu|((a, x]) \le p(x) + n(x) = v(x)$ olur. Sonra $p$ ve $n$, $p - n = F - F(a)$ ve $p + n = v$ eşitliklerinden çıkar.
:::

::: check chk:radn-jordan
1. $\nu = \delta_0 - 2\delta_1$ için $\nu^+$, $\nu^-$ ve $|\nu|$ ölçüsünü bulun.
2. $\nu \mapsto |\nu|(X)$, $\mathcal{A}$ üzerindeki işaretli ölçüler için bir norm mudur?
3. $[0, 1]$ üzerinde $\nu = f \cdot m$ ve $f(x) = 2x - 1$ olsun. $|\nu|([0, 1])$ değerini bulun.
:::
