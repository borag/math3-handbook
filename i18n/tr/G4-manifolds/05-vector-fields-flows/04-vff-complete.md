---
title: Tam alanlar
source: content/G4-manifolds/05-vector-fields-flows/04-vff-complete.md
source_hash: "a83d799d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kürenin dönmesi bütün zamanlar boyunca sürer, $x^2 \, \partial/\partial x$ alanının eğrileri ise sona erer. Bu fark, alanın bir özelliğidir.

::: definition def:vff-complete (Tam alan)
$M$ üzerindeki pürüzsüz bir $X$ vektör alanının her maksimal integral eğrisi $\mathbb{R}$'nin tamamında tanımlıysa, yani $\mathcal{D} = \mathbb{R} \times M$ ise $X$'e **tam vektör alanı** (complete vector field) denir.
:::

::: lean def:vff-complete
:::

@sec:vff-fields içindeki $S^1$, $S^2$, $T^2$ ve $S^3$ alanları tamdır, çünkü eğrilerini $\mathbb{R}$ üzerinde bulduk. $\mathbb{R}$ üzerindeki $x^2 \, \partial/\partial x$ alanı tam değildir. $(0, 1)$ üzerindeki $\partial/\partial x$ alanı da tam değildir, oysa aynı formül $\mathbb{R}$ üzerinde tam bir alan verir. Demek ki tamlık, formüle olduğu kadar manifolda da bağlıdır.

## Kompakt destekli alanlar

Bir $X$ alanının desteği, $X_p \ne 0$ olan noktalar kümesinin kapanışıdır.

::: lemma lem:vff-uniform-time (Düzgün bir zaman) {lean="none: the statement uses the maximal flow of a vector field, which this library has not defined yet"}
$K \subseteq M$ kompakt olsun. $(-\varepsilon, \varepsilon) \times K \subseteq \mathcal{D}$ olacak şekilde bir $\varepsilon > 0$ vardır.
:::

::: proof
@thm:vff-fundamental-flows gereğince $\mathcal{D}$ açıktır ve $\{0\} \times K$ kümesini içerir. Bu yüzden her $p \in K$ için $\mathcal{D}$ içinde $(-\varepsilon_p, \varepsilon_p) \times U_p$ biçiminde bir komşuluk vardır. Sonlu sayıda $U_p$, $K$'yi örter. $\varepsilon$, bunların $\varepsilon_p$ değerlerinin en küçüğü olsun.
:::

::: theorem thm:vff-compact-complete (Kompakt destek tamlık verir) {lean="none: this library has not stated it yet"}
Kompakt destekli pürüzsüz bir vektör alanı tamdır. Özel olarak, kompakt bir manifold üzerindeki her pürüzsüz vektör alanı tamdır.
:::

::: proof
$K$, $X$'in desteği olsun ve @lem:vff-uniform-time içindeki $\varepsilon$'u alın. $p \notin K$ için $X_p = 0$ olur ve $p$ noktasındaki sabit eğri, $\mathbb{R}$ üzerinde bir integral eğrisidir. Böylece $(-\varepsilon, \varepsilon) \times M \subseteq \mathcal{D}$ olur: her maksimal integral eğrisi, her başlangıç noktası çevresinde $|t| < \varepsilon$ için tanımlıdır.

$J_p = (a, b)$ ve $b < \infty$ olsun. $s \in J_p$ ve $s > b - \varepsilon$ olacak şekilde bir $s$ alın ve $q = \theta_s(p)$ olsun. @lem:vff-group-law gereğince $J_q = J_p - s$ olur ve bunun sağ ucu $b - s < \varepsilon$ değerindedir. Ama $J_q \supseteq (-\varepsilon, \varepsilon)$ olmalıdır. Bu bir çelişkidir, dolayısıyla $b = \infty$. Aynı yolla $a = -\infty$ bulunur.
:::

İspat daha fazlasını verir. Bir maksimal integral eğrisinin sonlu bir ucu varsa, eğri bu uca yakınken kompakt bir kümede kalamaz.

::: proposition prop:vff-escape (Kaçış lemması) {lean="none: this library has not stated it yet"}
$\gamma \colon J \to M$, pürüzsüz bir $X$ alanının maksimal integral eğrisi olsun ve $b = \sup J < \infty$ olsun. O zaman her kompakt $K \subseteq M$ için, $t_0 < t < b$ olan her $t$ için $\gamma(t) \notin K$ olacak şekilde bir $t_0 \in J$ vardır.
:::

::: proof
@lem:vff-uniform-time içinden $K$ için $\varepsilon$'u alın. $s \in J$ ve $s > b - \varepsilon$ olan bir $s$ için $\gamma(s) \in K$ ise, $q = \gamma(s)$ noktasından geçen eğri $|t| < \varepsilon$ için tanımlıdır. @lem:vff-group-law gereğince $J - s = J_q \supseteq (-\varepsilon, \varepsilon)$ olur, yani $J \supseteq (s - \varepsilon, s + \varepsilon)$ olur. $s + \varepsilon > b = \sup J$ olduğundan bu yanlıştır. Bu yüzden $t_0 > b - \varepsilon$ olan her $t_0 \in J$ işe yarar.
:::

$x^2 \, \partial/\partial x$ için kaçış @fig:vff-escape içindeki resimde görülür: $x_0 > 0$ noktasından geçen eğri, $1/x_0$ zamanından önce her $[-R, R]$ aralığını terk eder. $(0, 1)$ üzerinde $\partial/\partial x$ alanı da eksik olan $1$ uç noktasına doğru kaçar. Kompakt bir manifold üzerindeki bir eğrinin kaçacağı bir yer yoktur. Bu da @thm:vff-compact-complete için başka bir ispattır.

Teoremin kompakt manifoldların ötesinde de bir kullanımı vardır. Herhangi bir $X$ alanını kompakt destekli pürüzsüz bir $\beta$ fonksiyonuyla çarpın. $\beta X$ alanı tamdır ve $\beta = 1$ olan noktaların yakınında eğrileri $X$'in eğrileridir. Bu yöntem, @lem:tgt-bump içindeki tümsek fonksiyonlarıyla birlikte, akışlarla ilgili birçok yerel soruyu tam akışlarla ilgili sorulara dönüştürür.

## Tek parametreli gruplar

Tam bir alanın akışı, şu özelliklere sahip pürüzsüz bir $\theta \colon \mathbb{R} \times M \to M$ dönüşümüdür:
$$ \theta_0 = \mathrm{id}_M , \qquad \theta_s \circ \theta_t = \theta_{s + t} \quad \text{şu değerlerin her biri için: } s, t \in \mathbb{R} . $$ {#eq:vff-one-parameter}
Her $\theta_t$, tersi $\theta_{-t}$ olan bir $M$ difeomorfizmasıdır. @eq:vff-one-parameter özelliklerine sahip pürüzsüz bir $\theta \colon \mathbb{R} \times M \to M$ dönüşümüne $M$ üzerinde **difeomorfizmaların tek parametreli grubu** (one-parameter group of diffeomorphisms) denir. Böylece $t \mapsto \theta_t$, toplamsal $\mathbb{R}$ grubundan $M$'nin difeomorfizmaları grubuna giden bir homomorfizmadır.

::: proposition prop:vff-one-parameter (Tek parametreli gruplar akıştır) {lean="none: this library has not stated it yet"}
$\theta$, $M$'nin difeomorfizmalarının tek parametreli bir grubu olsun. $X_p = \frac{d}{dt}\big|_{t = 0} \theta_t(p)$ olarak tanımlayın; bu, $t \mapsto \theta_t(p)$ eğrisinin $0$ anındaki hız vektörüdür. O zaman $X$ pürüzsüz, tam bir vektör alanıdır ve $\theta$ onun akışıdır.
:::

::: proof
Bir haritada $X_p$'nin bileşenleri, koordinatlarla yazılmış pürüzsüz $\theta$ dönüşümünün $t = 0$ noktasında $t$'ye göre kısmi türevleridir, bu yüzden $p$'ye göre pürüzsüzdür. Sabit $p$ ve $t$ için @eq:vff-one-parameter, $\theta_{t + s}(p) = \theta_s(\theta_t(p))$ verir. $s = 0$ noktasında $s$'ye göre türev, solda $t \mapsto \theta_t(p)$ eğrisinin $t$ anındaki hız vektörüdür, sağda ise $X_{\theta_t(p)}$'dir. Bu yüzden bu eğri, $X$'in $p$'den başlayan ve $\mathbb{R}$ üzerinde tanımlı bir integral eğrisidir. Maksimaldir ve $\gamma_p$'dir.
:::

Demek ki tam alanlar ile difeomorfizmaların tek parametreli grupları aynı şeydir. Lie, $X$ alanına grubun sonsuz küçük dönüşümü adını verdi. @ex:vff-sphere-flow içindeki $R_t$ dönmeleri, $Z$ alanıyla $S^2$'nin tek parametreli bir grubunu oluşturur. $T^2$ üzerindeki Kronecker akışı, açılarda $(t, \alpha t)$ kadar yapılan ötelemelerin grubudur. $S^{2n - 1}$ üzerinde @eq:vff-odd-field alanının akışı, karmaşık koordinatlarda $\theta_t(z) = e^{it} z$ tek parametreli grubudur.

::: check chk:vff-complete
1. $\mathbb{R}$ üzerindeki $(1 + x^2) \, \partial/\partial x$ alanı tam mıdır? $0$ noktasından geçen eğrisini bulun.
2. $x \, \partial/\partial x$ alanı $\mathbb{R}$ üzerinde tam mıdır? $(0, \infty)$ üzerinde? $(0, 1)$ üzerinde?
3. $\theta_t(x) = e^t x$ dönüşümünün $\mathbb{R}$'nin tek parametreli bir grubu olduğunu gösterin ve alanını bulun.
:::
