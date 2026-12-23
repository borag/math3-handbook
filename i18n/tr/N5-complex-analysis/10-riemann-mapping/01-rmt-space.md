---
title: H(U) uzayı
source: content/N5-complex-analysis/10-riemann-mapping/01-rmt-space.md
source_hash: "e8f891a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Montel teoremi, holomorf fonksiyonların kompakt kümeleri hakkında bir ifadedir. Bu yüzden önce bir açık kümenin fonksiyonları üzerinde bir metrik bulmamız gerekir. Bölüm 4 yerel düzgün yakınsaklığı kullanmıştı: her kompakt alt küme üzerinde düzgün yakınsaklık (@def:cif-locally-uniform). Bu kısımda, yakınsak dizileri tam da yerel düzgün yakınsak diziler olan bir metrik bulacağız. Baştan sona $U \subseteq \mathbb{C}$ açık bir kümedir, $C(U)$ bütün sürekli $U \to \mathbb{C}$ fonksiyonlarının kümesidir ve $H(U) \subseteq C(U)$, $U$ üzerindeki holomorf fonksiyonların kümesidir. Bir $K$ kompakt kümesi ve $K$ üzerinde bir $f$ fonksiyonu için $\lVert f \rVert_K = \max_{z \in K} |f(z)|$ yazarız.

## Tükenişler

::: definition def:rmt-exhaustion (Kompakt kümelerle tükeniş)
$U$ açık kümesinin bir *tükenişi* (exhaustion), birleşimi $U$ olan ve her $K_n$'nin $K_{n+1}$'in iç kısmında (iç noktalarının kümesinde) kaldığı $K_1, K_2, \dots$ kompakt kümeler dizisidir.
:::

::: lean def:rmt-exhaustion
:::

$\mathbb{C}$'den farklı her $U$ açık kümesinin bir tükenişi vardır. Şöyle tanımlayın:
$$ K_n = \{ z \in \mathbb{C} : |z| \le n , \ \operatorname{dist}(z, \mathbb{C} \setminus U) \ge 1/n \} . $$ {#eq:rmt-exhaustion}
Kapalı $\mathbb{C} \setminus U$ kümesine olan uzaklık $z$'nin sürekli bir fonksiyonudur, bu yüzden $K_n$ kapalıdır. Sınırlıdır, bu yüzden kompakttır (@thm:cpt-heine-borel) ve $U$ içinde kalır. $\{ |z| < n + 1 , \ \operatorname{dist}(z, \mathbb{C} \setminus U) > 1/(n + 1) \}$ kümesi açıktır, $K_n$'yi içerir ve $K_{n+1}$ içinde kalır. Her $z \in U$'nun $\mathbb{C} \setminus U$ kümesine olan uzaklığı pozitiftir, bu yüzden büyük $n$ değerleri için $z \in K_n$ olur. $U = \mathbb{C}$ için $K_n = \bar D(0, n)$ alın. @fig:rmt-exhaustion içindeki resim, yarıklı düzlem için bu kümeleri gösteriyor.

::: figure fig:rmt-exhaustion {fig=n5-rmt-exhaustion width=0.5}
$U = \mathbb{C} \setminus (-\infty, 0]$ yarıklı düzlemi için @eq:rmt-exhaustion içindeki $K_2$, $K_3$ ve $K_5$ kümeleri. Her biri, ışın boyunca bir kanalı ve $0$ çevresinde küçük bir diski çıkarılmış kapalı bir disktir.
:::

Bir tükeniş her kompakt kümeyi yakalar. $K \subseteq U$ kompaktsa, $K_n$ kümelerinin içleri $K$'nin bir açık örtüsünü oluşturur ve bu örtünün sonlu bir alt örtüsü vardır. İçler artan olduğundan $K$, bir $K_n$'nin iç kısmında kalır.

## Metrik

::: proposition prop:rmt-metric (Yerel düzgün yakınsaklığın metriği) {lean="none: needs the comparison of the metric of an exhaustion with locally uniform convergence; the proof is long"}
$(K_n)$, $U$'nun bir tükenişi olsun. $f, g \in C(U)$ için şunu yazın:
$$ \rho(f, g) = \sum_{n = 1}^{\infty} 2^{-n} \min \big( 1, \lVert f - g \rVert_{K_n} \big) . $$ {#eq:rmt-metric}
Bu durumda $\rho$, $C(U)$ üzerinde bir metriktir ve ancak ve ancak $U$ üzerinde $f_k \to f$ yerel düzgün yakınsaması varsa $\rho(f_k, f) \to 0$ olur.
:::

::: proof
Terimleri en çok $2^{-n}$ olduğundan seri yakınsar. $\rho(f, g) = 0$ ise her $K_n$ üzerinde $f = g$ olur, dolayısıyla $U$ üzerinde de olur. Simetri açıktır. Üçgen eşitsizliği için, $s, t \ge 0$ iken $\min(1, s + t) \le \min(1, s) + \min(1, t)$ olduğunu not edin ve bunu her terime uygulayın.

$U$ üzerinde $f_k \to f$ yerel düzgün yakınsasın. $\varepsilon > 0$ alın ve $2^{-N} < \varepsilon/2$ olacak şekilde $N$ seçin. $n > N$ olan terimlerin toplamı $\varepsilon/2$'den küçüktür. $K_n$ kompakt olduğundan, ilk $N$ terimin her biri $0$'a yakınsar. Böylece büyük $k$ için $\rho(f_k, f) < \varepsilon$ olur.

Tersine, $\rho(f_k, f) \to 0$ olsun ve $K \subseteq U$ kompakt olsun. O zaman bir $n$ için $K \subseteq K_n$ olur ve $2^{-n} \min(1, \lVert f_k - f \rVert_{K_n}) \le \rho(f_k, f)$ geçerlidir. Böylece $\lVert f_k - f \rVert_K \le \lVert f_k - f \rVert_{K_n} \to 0$ olur.
:::

Metrik tükenişe bağlıdır, ama @prop:rmt-metric gereğince yakınsak dizileri bağlı değildir. Bu yüzden bütün bu metriklerin kapalı kümeleri ve kompakt kümeleri aynıdır. Bundan sonra $C(U)$ ve $H(U)$ böyle bir metrik taşır.

::: theorem thm:rmt-complete (Tamlık)
$C(U)$ metrik uzayı tamdır ve $H(U)$ onun kapalı bir alt kümesidir. Dolayısıyla $H(U)$ de tamdır.
:::

::: proof
$(f_k)$, $\rho$ için bir Cauchy dizisi olsun. Her $n$ ve her $\varepsilon \in (0, 1)$ için, $k, l \ge N$ iken $\rho(f_k, f_l) < 2^{-n} \varepsilon$ olacak şekilde bir $N$ vardır ve o zaman $\lVert f_k - f_l \rVert_{K_n} < \varepsilon$ olur. Demek ki $K_n$ üzerindeki kısıtlamalar, maksimum normuna göre bir Cauchy dizisi oluşturur. Her $z \in U$ için $f_k(z)$ sayıları bir Cauchy dizisi oluşturur ve bunun bir limiti $f(z)$ vardır. $\lVert f_k - f_l \rVert_{K_n} < \varepsilon$ eşitsizliğinde $l \to \infty$ alınca $k \ge N$ için $\lVert f_k - f \rVert_{K_n} \le \varepsilon$ elde edilir. Yani her $K_n$ üzerinde $f_k \to f$ düzgün yakınsar. $U$'nun her noktası bir $K_n$'nin iç kısmındadır. Orada $f$, sürekli fonksiyonların düzgün limitidir, bu yüzden $f$ süreklidir. Her kompakt küme bir $K_n$ içinde kalır, bu yüzden $f_k \to f$ yerel düzgün yakınsar ve @prop:rmt-metric gereğince $\rho(f_k, f) \to 0$ olur. Böylece $C(U)$ tamdır (@def:cmpl-complete).

$f_k \in H(U)$ ve $C(U)$ içinde $f_k \to f$ ise, Weierstrass teoremi (@thm:cif-weierstrass) gereğince $f$ holomorftur. Böylece $H(U)$ kapalıdır ve tam bir metrik uzayın kapalı alt kümeleri de tamdır.
:::

::: lean thm:rmt-complete
:::

Weierstrass'ın aynı teoremine göre $f \mapsto f'$ dönüşümü $H(U)$'dan $H(U)$'ya süreklidir: $f_k \to f$ yerel düzgün yakınsıyorsa $f_k' \to f'$ de yerel düzgün yakınsar. Özellikle her $a \in U$ için $f \mapsto f'(a)$, $H(U)$ üzerinde sürekli bir fonksiyondur. Dönüşüm teoreminin ispatı, bir fonksiyon kümesi üzerinde $|f'(a)|$ değerini maksimum yapacaktır ve bu süreklilik, ispatın ihtiyaç duyduğu şeyin ilk yarısıdır. İkinci yarısı kompaktlıktır; o da sonraki kısmın konusudur.

::: check chk:rmt-space
$U = \mathbb{D}$ ve $K_n = \bar D(0, 1 - 1/(n + 1))$ olsun. $m = 1$ için $\rho(z^m, 0)$ değerini $2^{-10}$ duyarlılıkla hesaplayın ve $m \to \infty$ iken $\rho(z^m, 0) \to 0$ olup olmadığına karar verin.
:::
