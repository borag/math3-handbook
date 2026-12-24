---
title: İndirgenmiş sınır
source: content/N20-geometric-measure-theory/06-finite-perimeter/06-fper-reduced.md
source_hash: "430911a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$D1_E$ ölçüsü $E$'nin sınırının nerede olduğunu bilir. Sınırın hangi noktalarda bir yönü vardır? @fig:fper-reduced bir kümenin sınırı üzerinde üç nokta ve her birinin çevresinde küçük bir disk gösteriyor. Dış normalin, sınırın diskteki parçası üzerinde ortalamasını alırız. Normaller yaklaşık olarak uyuşuyorsa ortalamanın uzunluğu yaklaşık $1$ olur. Uyuşmuyorlarsa bir kısmı birbirini götürür.

::: figure fig:fper-reduced {fig=n20-fper-reduced width=0.95}
Pürüzsüz bir noktada, $90°$'lik bir köşede ve $\{ |y| < x^2, \ x > 0 \}$ kümesinin sivri noktasında küçük diskler. Ok, dış normallerin, sınırın diskteki parçası üzerindeki ortalamasıdır. Uzunluğu küçük diskler için sırasıyla $1$'e, $\frac{\sqrt2}{2}$'ye ve $0$'a yakınsar.
:::

Bu kısımda $E$ kümesi $U$ açık kümesinde yerel sonlu çevrelidir.

::: definition def:fper-reduced-boundary (İndirgenmiş sınır)
$E$'nin $U$ içindeki **indirgenmiş sınır**ı (reduced boundary) $\partial^*E$, bütün küçük $r > 0$ değerleri için $|D1_E|(\overline{B}(x, r)) > 0$ olan ve
$$ \nu_E(x) = \lim_{r \to 0} \frac{-D1_E(\overline{B}(x, r))}{|D1_E|(\overline{B}(x, r))} $$ {#eq:fper-normal-limit}
limitinin var olduğu ve uzunluğunun $1$ olduğu bütün $x \in U$ noktalarının kümesidir. $\nu_E(x)$ vektörü $E$'nin $x$'teki *dış normalidir*.
:::

Kutupsal biçimden gelen bir $\nu_E$ fonksiyonumuz zaten var; bu fonksiyon yalnızca $|D1_E|$'ye göre hemen her yerde tanımlıdır. Sıradaki sonuç, ikisinin orada uyuştuğunu söyler. Bundan sonra $\nu_E$'nin $\partial^*E$ üzerindeki değerlerini @eq:fper-normal-limit belirler.

::: proposition prop:fper-reduced-full (Hemen her nokta)
$\partial^*E$ kümesi bir Borel kümesidir ve $\nu_E \colon \partial^*E \to S^{n-1}$ bir Borel fonksiyonudur. $|D1_E|(U \setminus \partial^*E) = 0$ olur ve @eq:fper-normal-limit, $|D1_E|$'ye göre hemen her noktada kutupsal biçimdeki fonksiyonu verir. Her $x \in \partial^*E$ için şu geçerlidir:
$$ \lim_{r \to 0} \frac{1}{|D1_E|(\overline{B}(x, r))} \int_{\overline{B}(x, r)} |\nu_E(y) - \nu_E(x)|^2 \, d|D1_E|(y) = 0 . $$ {#eq:fper-excess}
:::

::: proof
$\nu$, kutupsal biçimdeki fonksiyon olsun. @cor:hcov-lebesgue-points gereğince $|D1_E|$'ye göre hemen her $x$, $\nu$'nün bir Lebesgue noktasıdır. Böyle bir noktada @eq:fper-normal-limit içindeki bölüm, $\nu$'nün $\overline{B}(x, r)$ üzerindeki ortalamasıdır ve uzunluğu $1$ olan $\nu(x)$'e yakınsar. Bu, ikinci iddiayı ispatlar.

*Borel kümeleri.* $\mu$, $U$ üzerinde bir Radon ölçüsü olsun. $r$'yi sabit tutalım. $x \mapsto \mu(\overline{B}(x, r))$ fonksiyonu, $\overline{B}(x, r) \subset U$ olan yerlerde üstten yarı süreklidir: $x_j \to x$ ise $\overline{B}(x_j, r)$ yuvarlarından sonsuz sayıdasında bulunan noktalar $\overline{B}(x, r)$ içindedir. $D1_E$'nin bileşenleri iki Radon ölçüsünün farklarıdır. Bu yüzden @eq:fper-normal-limit içindeki bölüm, her $r$ için $x$'in bir Borel fonksiyonudur. $r$'nin fonksiyonu olarak sağdan süreklidir. Bu yüzden $r \to 0$ için limit, ancak ve ancak rasyonel $r$ için limit varsa vardır ve ikisi aynıdır. O hâlde limitin var olduğu küme bir Borel kümesidir ve limit bir Borel fonksiyonudur.

*Son formül.* $|\nu(y) - \nu_E(x)|^2 = 2 - 2 \nu(y) \cdot \nu_E(x)$ olur. $\overline{B}(x, r)$ üzerinde ortalama alın. Sağ taraf $2 - 2|\nu_E(x)|^2 = 0$ değerine yakınsar.
:::

::: example ex:fper-corner (Köşeler ve sivri noktalar)
*Bir kare.* $Q = (0, 1)^2$ olsun. Bir kenarın içinde normal sabittir, bu yüzden bu noktalar $\partial^*Q$'ya aittir. $0$ köşesindeki küçük bir diskte sınırın aynı uzunlukta iki parçası vardır ve normalleri $(-1, 0)$ ile $(0, -1)$'dir. Ortalama $(-\frac12, -\frac12)$'dir. Uzunluğu her küçük $r$ için $\frac{\sqrt2}{2} = 0.7071$ olur, dolayısıyla $0 \notin \partial^*Q$. İndirgenmiş sınır, dört köşesi çıkarılmış sınırdır.

*Bir sivri nokta.* $E = \{ (x, y) : 0 < x < 1, \ |y| < x^2 \}$ olsun. $(x, \pm x^2)$ noktalarında dış normal $\frac{(-2x, \pm 1)}{\sqrt{1 + 4x^2}}$, uzunluk elemanı ise $\sqrt{1 + 4x^2} \, dx$ olur. Sınırın $\overline{B}(0, r)$ içindeki parçası, bir $\rho \le r$ sayısı için $0 \le x \le \rho$ ile verilir. Bu yüzden normallerin ortalaması şudur:
$$ \frac{\int_0^\rho (-4x, 0) \, dx}{2 \int_0^\rho \sqrt{1 + 4x^2} \, dx} , \qquad \text{uzunluğu için üst sınır: } \frac{2\rho^2}{2\rho} = \rho \to 0 . $$
İki tarafın normalleri yaklaşık olarak zıttır. Hem köşeler hem de sivri noktalar, topolojik sınırın, indirgenmiş sınırın dışarıda bıraktığı noktalarıdır.
:::

## Bir yuvarla kesmek

$E$'nin küçük bir yuvardaki çevresini $E$'nin oradaki ölçüsüyle karşılaştırmak istiyoruz. Bunun için $E$'yi yuvarla keseriz. Yeni kümenin sınırı, eski sınırın yuvar içindeki parçasından ve kürenin bir parçasından oluşur.

::: lemma lem:fper-cut ($E \cap B(x, r)$ kümesinin çevresi)
$n \ge 2$ ve $\overline{B}(x, R) \subset U$ olsun, $E$ de bir Borel kümesi olsun. Hemen her $r \in (0, R)$ için, $B_r = B(x, r)$ olmak üzere, bütün $X \in C^1(U; \mathbb{R}^n)$ alanları için şu geçerlidir:
$$ \int_{E \cap B_r} \operatorname{div} X \, dy = \int_{B_r} X \cdot \nu_E \, d|D1_E| + \int_{E \cap \partial B_r} X \cdot \frac{y - x}{r} \, d\mathcal{H}^{n-1}(y) . $$ {#eq:fper-cut}
Bu $r$ değerleri için $P(E \cap B_r) = P(E; B_r) + \mathcal{H}^{n-1}(E \cap \partial B_r)$ olur.
:::

::: proof
$x = 0$ olsun. $\overline{B}(0, R)$ üzerinde sürekli bir $X$ alanı ve $0 < \rho < R$ için $G_X(\rho) = \int_{E \cap \partial B_\rho} X \cdot \frac y\rho \, d\mathcal{H}^{n-1}$ olsun. $|y|$ fonksiyonuyla kullanılan @cor:arco-coarea-change gereğince bu, $\rho$'nun ölçülebilir ve sınırlı bir fonksiyonudur.

*Yarıçapların sıfır kümesi.* $\mathcal{P}$, bileşenleri rasyonel katsayılı polinomlar olan alanların sayılabilir kümesi olsun. Bütün $X \in \mathcal{P}$ alanları için
$$ \lim_{\delta \to 0} \frac1\delta \int_{r - \delta}^r G_X(\rho) \, d\rho = G_X(r) $$ {#eq:fper-good-radius}
eşitliğini sağlayan $r$ yarıçaplarını kullanırız. @thm:ldiff-lebesgue-differentiation gereğince hemen her $r$ bu özelliği taşır. Stone ve Weierstrass teoremi (@thm:sw-stone-weierstrass) gereğince $\overline{B}(0, R)$ üzerindeki her sürekli alan, $\mathcal{P}$'deki alanların bir düzgün limitidir. $|G_X - G_Y| \le n \omega_n R^{n-1} \sup |X - Y|$ olduğundan @eq:fper-good-radius, bu $r$ değerlerinde bütün sürekli $X$ alanları için geçerlidir.

*Formül.* $\eta_\delta(y)$ fonksiyonu $|y| \le r - \delta$ için $\eta_\delta(y) = 1$, $|y| \ge r$ için $\eta_\delta(y) = 0$ olsun ve arada $|y|$'ye göre doğrusal olsun. $\eta_\delta X$ alanı Lipschitz'dir ve $U$ içinde kompakt desteklidir. Bu yüzden @eq:fper-normal ve kutupsal koordinatlar şunu verir:
$$ \int_E \eta_\delta \operatorname{div} X \, dy - \frac1\delta \int_{r - \delta}^r G_X(\rho) \, d\rho = \int \eta_\delta \, X \cdot \nu_E \, d|D1_E| . $$
$\delta \to 0$ olsun. O zaman her noktada $\eta_\delta \to 1_{B_r}$ olur ve baskın yakınsaklıktan @eq:fper-cut elde edilir.

Demek ki $-D1_{E \cap B_r}$, $\nu_E |D1_E| \llcorner B_r$ ve $\frac yr \mathcal{H}^{n-1} \llcorner (E \cap \partial B_r)$ ölçülerinin toplamıdır. Bu ölçüler ayrık kümeler üzerinde yaşar, bu yüzden toplam değişimler toplanır.
:::

$E$'yi bir sıfır kümesi üzerinde değiştirirsek, kutupsal koordinatlar gereğince $\mathcal{H}^{n-1}(E \cap \partial B_r)$ hemen her $r$ için değişmez.

::: lemma lem:fper-density (Yoğunluk sınırları)
$n \ge 2$ olsun. Yalnızca $n$'ye bağlı olan ve şu özelliği taşıyan bir $c > 0$ sabiti vardır. Her $x \in \partial^*E$ için öyle bir $r_0 > 0$ vardır ki bütün $r \in (0, r_0)$ için şunlar geçerlidir:
$$ |E \cap B(x, r)| \ge c \, r^n , \qquad |B(x, r) \setminus E| \ge c \, r^n , $$ {#eq:fper-volume-density}
$$ c \, r^{n-1} \le P(E; B(x, r)) \le 2 n \omega_n \, r^{n-1} . $$ {#eq:fper-area-density}
:::

::: proof
$B_r = B(x, r)$, $\nu = \nu_E(x)$ ve $m(r) = |E \cap B_r|$ olsun. @eq:fper-normal-limit gereğince $B_{r_0} \Subset U$ olan ve şunu sağlayan bir $r_0$ vardır:
$$ -\nu \cdot D1_E(\overline{B_r}) \ge \tfrac12 |D1_E|(\overline{B_r}) \qquad \text{şu değerler için: } 0 < r < r_0 . $$ {#eq:fper-half}

*Üst sınır.* $|D1_E|(\partial B_r)$ ölçüsü, sayılabilir sayıda $r$ dışında bütün $r$ değerleri için $0$'dır. $r < r_0$, @lem:fper-cut lemmasının da geçerli olduğu böyle bir yarıçap olsun. @eq:fper-cut eşitliğini, diverjansı $0$ olan $X = \nu$ sabit alanıyla kullanın. @eq:fper-half gereğince şu elde edilir:
$$ \tfrac12 P(E; B_r) \le \int_{B_r} \nu \cdot \nu_E \, d|D1_E| = - \int_{E \cap \partial B_r} \nu \cdot \frac{y - x}{r} \, d\mathcal{H}^{n-1} \le \mathcal{H}^{n-1}(E \cap \partial B_r) . $$ {#eq:fper-sphere-bound}
Sağ taraf en çok $n \omega_n r^{n-1}$'dir. Bu, @eq:fper-area-density içindeki üst sınırı hemen her $r$ için verir. İki taraf da $r$'ye göre soldan süreklidir, bu yüzden sınır her $r < r_0$ için geçerlidir.

*Hacim.* Kutupsal koordinatlar gereğince $m$ mutlak süreklidir ve hemen her $r$ için $m'(r) = \mathcal{H}^{n-1}(E \cap \partial B_r)$ olur. @lem:fper-cut ve @eq:fper-sphere-bound gereğince $P(E \cap B_r) \le 3 m'(r)$ olur. $E \cap B_r$ için @eq:fper-isoperimetric eşitsizliği şunu verir:
$$ m(r)^{(n-1)/n} \le \frac{3}{2 \sqrt n} \, m'(r) \qquad \text{hemen her yarıçap için: } r \in (0, r_0) . $$ {#eq:fper-ode}
Ayrıca her $r > 0$ için $m(r) > 0$ olur, çünkü aksi hâlde $B_r$ içinde $D1_E = 0$ olurdu. Bu yüzden $m^{1/n}$, $(0, r_0)$ aralığının kompakt alt aralıkları üzerinde mutlak süreklidir ve türevi $\frac1n m^{1/n - 1} m' \ge \frac{2}{3 \sqrt n}$ eşitsizliğini sağlar. $0$'dan başlayarak integral alırız ve $m(r) \ge \big( \frac{2r}{3 \sqrt n} \big)^n$ buluruz.

$U \setminus E$ kümesinin $x$'teki normali $-\nu$'dür ve $x \in \partial^*(U \setminus E)$ olur. Bu yüzden aynı sınır $|B_r \setminus E|$ için de geçerlidir.

*Alt sınır.* @thm:fper-relative gereğince $C(n) P(E; B_r) \ge \big( \frac{2r}{3 \sqrt n} \big)^{n-1}$ olur.
:::

$r_0$ yarıçapı noktaya bağlıdır. @ex:fper-corner içindeki sivri noktalı $E$ kümesini ve küçük bir $d > 0$ ile onun $x = (d, d^2)$ sınır noktasını alın. $r \le d$ için $|E \cap B(x, r)| \le 2r \cdot 2 (d + r)^2 \le 16 d^2 r$ olur. Bu, $r > \frac{16 d^2}{c}$ için $c \, r^2$'den küçüktür. Bu yüzden $r_0$ en çok $\frac{16 d^2}{c}$'dir, yani sivri noktaya olan $d$ uzaklığından çok daha küçüktür. $0$ sivri noktasının kendisinde $|E \cap B(0, r)| \le \frac23 r^3$ olur ve hiçbir $r_0 > 0$ işe yaramaz.

@prop:fper-line gereğince $n = 1$ için $\partial^*E$'nin bir noktası, $E$'nin bir aralığının uç noktasıdır. Orada küçük $r$ için $|E \cap B(x, r)| = r$ ve $P(E; B(x, r)) = 1$ olur.

::: check chk:fper-reduced
1. İç açısı $\beta$ olan bir çokgen köşesinde ortalama normalin uzunluğunu bulun.
2. $|E \Delta B(x, 1)| = 0$ olan bir $x$ noktası indirgenmiş sınırda mıdır?
3. @lem:fper-density lemmasının ispatı, $x$'in yalnızca $|D1_E|$'nin desteğinde değil, indirgenmiş sınırda olduğunu nerede kullanır?
:::
