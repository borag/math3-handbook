---
title: Sınırdaki bir hipotez
source: content/P7-mathematical-statistics/06-delta-method/08-dlth-boundary.md
source_hash: "f19f06ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Partiler arasındaki bir varyans negatif olamaz. Onun $0$ olduğu hipotezi, gerçek parametreyi parametre kümesinin kenarına koyar ve @thm:dlth-wilks uygulanamaz. P2 bir durumu hesaplamıştı (@pit:hyt-wilks-boundary).

Model, $\theta_0$ çevresindeki bir $B$ yuvarında var olsun ve orada @cor:mzes-mle sonucunun koşullarını sağlasın. Ama yalnızca $\theta_1 \ge 0$ olan parametrelere izin veriyoruz: $\Theta$ parametre kümesi için $\Theta \cap B = \{ \theta \in B : \theta_1 \ge 0 \}$'dır. Hipotez $\theta_1 = 0$'dır, dolayısıyla $\Theta_0 = \{ \theta \in \Theta : \theta_1 = 0 \}$'dır.

::: theorem thm:dlth-boundary (Sınırda tek bir parametre) {lean="none: not in Mathlib"}
$\theta_0 \in \Theta_0$ gerçek parametre olsun. $\hat\theta$ ve $\hat\theta^0$, Kısım 6.6'daki gibi, $\ell_n$'nin $\Theta$ ve $\Theta_0$ üzerindeki tutarlı yaklaşık maksimumları olsun. O zaman standart normal bir $Z$ ile $Q_n^L \Rightarrow \max(Z, 0)^2$ olur. Limitin dağılım fonksiyonu şudur:
$$ \tfrac12 + \tfrac12 P(\chi^2_1 \le x) \qquad (x \ge 0) . $$ {#eq:dlth-half-mass}
:::

::: proof
$\theta_0 = 0$ olsun. @lem:dlth-quadratic, $B$ üzerindeki model için geçerlidir. $0$ yakınında $\Theta$ ve $\Theta_0$ kümeleri, $C = \{ h_1 \ge 0 \}$ yarı uzayı ve $C_0 = \{ h_1 = 0 \}$ alt uzayıdır. Son ispatın 2. adımı yalnızca $0$'ın iki kümede de olduğunu kullanır, dolayısıyla $\hat h$ ve $\hat h^0$, $O_P(1)$'dir ve @eq:dlth-square onlar için sağlanır. $\hat w$ ve $\hat w^0$ noktaları, $1$'e giden bir olasılıkla, $I^{1/2} C$'de ve $I^{1/2} C_0$'dadır. Her birini, kendi kümesinin $Z_n$'ye en yakın noktasıyla karşılaştırırız. Bu noktalar, $1$'e giden bir olasılıkla, $B \cap \Theta$'daki ve $B \cap \Theta_0$'daki parametrelere karşılık gelir. $d$, bir noktanın bir kümeye uzaklığı olmak üzere şunu elde ederiz:
$$ Q_n^L = d(Z_n, I^{1/2} C_0)^2 - d(Z_n, I^{1/2} C)^2 + o_P(1) . $$ {#eq:dlth-cones}
$\nu$, $I^{-1/2} e_1$ yönündeki birim vektör olsun. $e_1^{\mathsf T} I^{-1/2} I^{1/2} h = h_1$ olduğundan iki küme $\{ w : \nu^{\mathsf T} w = 0 \}$ ve $\{ w : \nu^{\mathsf T} w \ge 0 \}$'dır. Demek ki karelerin farkı $(\nu^{\mathsf T} Z_n)^2 - \min(\nu^{\mathsf T} Z_n, 0)^2 = \max(\nu^{\mathsf T} Z_n, 0)^2$'dir. $\nu^{\mathsf T} Z_n$ değişkeninin limit dağılımı $N(0, 1)$'dir ve $z \mapsto \max(z, 0)^2$ dönüşümü süreklidir.
:::

Bütün örneklemlerin yaklaşık yarısında istatistik neredeyse $0$'dır. $\%5$ düzeyinde bir test için $\frac12 P(\chi^2_1 > c) = 0.05$ gerekir. Demek ki $c = 1.645^2 = 2.706$'dır, $3.841$ değil (@fig:dlth-boundary). İstatistiğin pozitif bir değeri için $\chi^2_1$'in p-değeri yarıya indirilmelidir. $0$ değeri için p-değeri $1$'dir.

::: figure fig:dlth-boundary {fig=p7-dlth-boundary width=0.85}
@eq:dlth-half-mass dağılım fonksiyonu (düz çizgi) $\frac12$ yüksekliğinde başlar. $\chi^2_1$'inki (kesikli) $0$'da başlar. $0.95$ yüksekliğine $2.706$'da ve $3.841$'de ulaşırlar.
:::

::: example ex:dlth-batches (Partiler arasındaki bir varyans)
Her birinde $K$ değer olan $m$ parti için $y_{ij} = \mu + b_i + e_{ij}$ olsun; $b_i \sim N(0, \sigma_b^2)$ ve $e_{ij} \sim N(0, \sigma^2)$ bağımsız olsun. Bir gözlem bir partidir, yani normal bir vektördür. Kovaryans matrisinin elemanları $\sigma_b^2$'dir, köşegende buna $\sigma^2$ eklenir. Bu, bütün $\sigma_b^2 > -\sigma^2/K$ için bir kovaryans matrisidir. Demek ki teorem $\sigma_b^2 = 0$ ve $m \to \infty$ için geçerlidir.

$\frac12$ payı bir limittir. $\sigma_b^2$'nin kestirimi ancak ve ancak partiler arasındaki $F$ istatistiği en çok $\frac{m}{m - 1}$ ise $0$'dır. Gerçek $\sigma_b^2$, $0$ ise $m = 6$ ve $K = 5$ için bunun olasılığı $P(F_{5, 24} \le 1.2) = 0.661$'dir.
:::

::: example ex:dlth-mixture (İkinci bir bileşen var mı?)
$f$ ve $g$ bilinen, farklı iki yoğunluk ve $\theta \ge 0$ olmak üzere yoğunluk $(1 - \theta) f + \theta g$ olsun. $\theta = 0$'daki skor $\frac gf - 1$'dir. $\theta < 0$ için bu bir yoğunluk olmayabilir. Ama ispat, @eq:dlth-quadratic açılımını yalnızca $\theta \ge 0$ için kullanır ve bu, $\int g^2/f < \infty$ ise sağlanır. Demek ki limit yine @eq:dlth-half-mass ile verilendir. $g$'nin serbest parametreleri varsa $\theta = 0$ altında veri onlar hakkında hiçbir şey söylemez ve limit dağılımı başka türdendir; [@brazzalemameli2024] derlemesine bakın.
:::

*Birkaç işaret.* @eq:dlth-cones gereğince limit, parametre kümesinin $\theta_0$ yakınındaki biçimine bağlıdır. İki parametre $\theta_1, \theta_2 \ge 0$ koşulunu sağlasın ve $k = 2$ ile hipotez $\theta_1 = \theta_2 = 0$ olsun. O zaman $I^{1/2} C$, açısı $\alpha$ olan bir açısal bölgedir; burada $\cos \alpha = I_{12}/\sqrt{I_{11} I_{22}}$'dir. @exr:dlth-quarter gereğince limit, $\chi^2_0$ ($0$ noktası), $\chi^2_1$ ve $\chi^2_2$'nin şu ağırlıklarla karışımıdır:
$$ \frac{\pi - \alpha}{2 \pi} , \qquad \frac12 , \qquad \frac{\alpha}{2 \pi} . $$ {#eq:dlth-weights}
Burada $\pi$, $3.14\ldots$ sayısıdır, olasılıkların bir vektörü değil. $\chi^2_j$ dağılımlarının böyle ağırlıklarla bir karışımı bir **ki-bar-kare dağılımı**dır (chi-bar-squared distribution).

::: check chk:dlth-boundary
1. İstatistiğin değeri $3.1$'dir. p-değerini doğru ve yanlış dağılımla hesaplayın.
2. Ağırlıklar hangi $\alpha$ için $\frac14, \frac12, \frac14$'tür? Bu, $I$ hakkında ne söyler?
3. $\theta_1 \ge 0$ kısıtlaması olmayan testte neden bu sorun yoktur?
:::
