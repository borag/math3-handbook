---
title: Lebesgue türev teoremi
source: content/N6-measure/10-differentiation/04-ldiff-theorem.md
source_hash: "0f270a9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@eq:ldiff-average-error gereğince, küçük yuvarlar üzerinde $|f(y) - f(x)|$ değerinin ortalaması $0$'a yakınsarsa ortalamalar $x$ noktasında yakınsar. Bu tür noktaların bir adı vardır.

::: definition def:ldiff-lebesgue-point (Lebesgue noktası)
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ olsun. Şu eşitlik sağlanıyorsa $x$ noktasına $f$'nin bir **Lebesgue noktası** (Lebesgue point) denir:
$$ \lim_{r \to 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} |f(y) - f(x)| \, dy = 0 . $$ {#eq:ldiff-lebesgue-point}
:::

@eq:ldiff-average-error gereğince $f$'nin her süreklilik noktası bir Lebesgue noktasıdır ve bir Lebesgue noktasında $A_r f(x) \to f(x)$ olur. $f = \mathbf{1}_{[0, 1]}$ için, $r \le 1$ iken $|f(y) - f(0)|$ değerinin $B(0, r)$ üzerindeki ortalaması $\frac12$'dir, bu yüzden $0$ bir Lebesgue noktası değildir.

::: theorem thm:ldiff-lebesgue-differentiation (Lebesgue türev teoremi)
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ olsun. O zaman $\mathbb{R}^n$'nin hemen her noktası $f$'nin bir Lebesgue noktasıdır. Özel olarak şu sağlanır:
$$ \lim_{r \to 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} f \, dm = f(x) \qquad \text{şu değerlerin hemen hepsi için: } x . $$ {#eq:ldiff-differentiation}
:::

Buna **Lebesgue türev teoremi** denir. İspatın fikri @fig:ldiff-proof içindeki resimdedir. $f = g + h$ yazın; burada $g$ süreklidir ve $\lVert h \rVert_1$ küçüktür. $g$ fonksiyonu sorun çıkarmaz. $h$ fonksiyonu yalnızca ölçüsü küçük bir kümede büyük olabilir ve maksimal eşitsizlik, aynısını onun ortalamaları için de söyler.

::: figure fig:ldiff-proof {fig=n6-ldiff-proof width=0.95}
Solda: $[0, 1]$ üzerinde sekiz basamaklı bir basamak fonksiyonu $f$ (mürekkep rengi) ve $\lVert f - g \rVert_1 \approx 0.046$ olan, sıçramalarda kısa aralıklarda doğrusal olan sürekli bir $g$ (vurgu rengi). Sağda: $|h| = |f - g|$ (mürekkep rengi) ve $Mh$ (vurgu rengi). $\alpha = 0.2$ için $Mh > \alpha$ olan noktalar, toplam uzunluğu yaklaşık $0.08$ olan kalın parçaları oluşturur ve bu, $3 \lVert h \rVert_1 / \alpha = 0.69$ sınırının altındadır. Bu parçaların dışında $f$'nin ortalamaları $g$'nin ortalamalarına yakın kalır.
:::

::: proof
$x \in \mathbb{R}^n$ için şunu tanımlayın:
$$ \Omega f(x) = \limsup_{r \to 0} \frac{1}{m(B(x, r))} \int_{B(x, r)} |f(y) - f(x)| \, dy , $$
böylece $\Omega f(x) = 0$ iken $x$ bir Lebesgue noktasıdır. $|x| < R$ ve $r < 1$ için $B(x, r)$ yuvarı $B(0, R + 1)$ içinde kalır, bu yüzden $B(0, R)$ üzerinde $\Omega f = \Omega (f \mathbf{1}_{B(0, R+1)})$ olur. Sayılabilir sayıda sıfır kümesinin birleşimi sıfır kümesidir, bu yüzden teoremi $R = 1, 2, \dots$ için her $f \mathbf{1}_{B(0, R+1)}$ fonksiyonu için ispatlamak yeterlidir; bu fonksiyon $L^1(\mathbb{R}^n)$ içindedir. O hâlde $f \in L^1(\mathbb{R}^n)$ olsun.

$\varepsilon > 0$ olsun. @thm:lsp-dense gereğince $\lVert f - g \rVert_1 < \varepsilon$ olan, kompakt destekli sürekli bir $g$ vardır. $h = f - g$ alın. @eq:ldiff-average-error gereğince her yerde $\Omega g = 0$ olur. $|f(y) - f(x)| \le |g(y) - g(x)| + |h(y)| + |h(x)|$ olduğundan şu sağlanır:
$$ \Omega f(x) \le \Omega g(x) + Mh(x) + |h(x)| = Mh(x) + |h(x)| . $$
$\alpha > 0$ olsun. $\Omega f(x) > 2\alpha$ ise $Mh(x) > \alpha$ ya da $|h(x)| > \alpha$ olur. @thm:ldiff-maximal-inequality ve @prop:lint-markov gereğince $\{ \Omega f > 2\alpha \}$ kümesi, ölçüsü en çok şu değer olan ölçülebilir bir kümenin içinde kalır:
$$ \frac{3^n}{\alpha} \lVert h \rVert_1 + \frac{1}{\alpha} \lVert h \rVert_1 < \frac{(3^n + 1) \varepsilon}{\alpha} . $$
 Bu, her $\varepsilon > 0$ için geçerlidir, bu yüzden $\{ \Omega f > 2\alpha \}$ bir sıfır kümesidir ve Lebesgue ölçülebilirdir. Bu kümelerin $\alpha = 1, \frac12, \frac13, \dots$ için birleşimi, $\{ \Omega f > 0 \}$ sıfır kümesidir. @eq:ldiff-average-error gereğince, @eq:ldiff-differentiation limiti her Lebesgue noktasında geçerlidir.
:::

$f$ bir sıfır kümesinde değişirse ortalamalar değişmez ama @eq:ldiff-lebesgue-point içindeki $f(x)$ değeri değişir. Teorem ayrıca hemen her yerde $|f| \le Mf$ olduğunu verir. $\mathbb{R}$ üzerinde teorem, @rem:riem-milestone açıklamasındaki ifadedir.

Bir gösterge fonksiyonu için teorem, kümeler hakkında bir şey söyler.

::: definition def:ldiff-density-point (Yoğunluk noktası)
$E \subseteq \mathbb{R}^n$ ölçülebilir olsun. Şu eşitlik sağlanıyorsa $x$ noktasına $E$'nin bir **yoğunluk noktası** (point of density) denir:
$$ \lim_{r \to 0} \frac{m(E \cap B(x, r))}{m(B(x, r))} = 1 . $$
:::

::: theorem thm:ldiff-density (Lebesgue yoğunluk teoremi)
$E \subseteq \mathbb{R}^n$ ölçülebilir olsun. O zaman $E$'nin hemen her noktası $E$'nin bir yoğunluk noktasıdır ve hemen her $x \notin E$ noktasında $m(E \cap B(x, r)) / m(B(x, r))$ oranı $0$'a yakınsar.
:::

::: proof
$\mathbf{1}_E$ fonksiyonu yerel integrallenebilirdir ve $A_r \mathbf{1}_E(x)$ bu orandır. @thm:ldiff-lebesgue-differentiation teoremini uygulayın.
:::

Demek ki ölçülebilir bir küme her yere eşit biçimde yayılamaz. Her $I$ aralığı için $m(E \cap I) = \frac12 m(I)$ olan ölçülebilir bir $E \subseteq \mathbb{R}$ kümesi yoktur (@exr:ldiff-half-density). @ex:omeas-fat-cantor-intervals örneğindeki şişman Cantor kümesi hiçbir aralık içermez ama noktalarının hemen hepsi yoğunluk noktasıdır. Bir sınır noktasında oran, @fig:ldiff-density içinde görüldüğü gibi $0$ ile $1$ arasında bir sayıya yakınsayabilir.

::: figure fig:ldiff-density {fig=n6-ldiff-density width=0.95}
Solda: bir eşkenar üçgen $E$ ve bir iç nokta, bir kenar üzerindeki nokta, bir köşe ve bir dış nokta çevresinde çizilmiş yarıçapı $r = 0.15$ olan daireler. Sağda: bu dört nokta için $m(E \cap B(x, r)) / m(B(x, r))$ oranının $r$'ye göre grafiği; her biri kendi noktasının renginde. $r \to 0$ iken oran sırasıyla $1$, $\frac12$, $\frac16$ ve $0$'a yakınsar. Köşenin açısı $\frac{\pi}{3}$'tür, yani tam açının altıda biridir.
:::

::: check chk:ldiff-theorem
1. $\mathbb{R}$ üzerinde $f = \mathbf{1}_{[0, 1]}$ fonksiyonunun Lebesgue noktalarını bulun.
2. $f = \mathbf{1}_{\mathbb{Q}}$ olsun. $0$, $f$'nin bir Lebesgue noktası mıdır? $f$'ye hemen her yerde eşit olan $0$ fonksiyonunun bir Lebesgue noktası mıdır?
3. İspat, $g$'nin sürekli olduğunu nerede, $\lVert h \rVert_1$'in küçük olduğunu nerede kullanıyor?
:::
