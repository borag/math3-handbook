---
title: İspat
source: content/N5-complex-analysis/10-riemann-mapping/05-rmt-proof.md
source_hash: "cc44ebee"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U \ne \mathbb{C}$ basit bağlantılı bir bölge ve $a \in U$ olsun. İspat, aranan dönüşümü @eq:rmt-family ile verilen $\mathcal{S}_a$ ailesinde arar: $U$'yu $\mathbb{D}$'nin içine götüren ve $g(a) = 0$ olan birebir holomorf $g$ dönüşümleri. İspat, $|g'(a)|$ değeri en büyük olan bir üyeyi alır ve bunun örten olduğunu gösterir. Ekstremal problem fikri Fejér ile Riesz'e aittir.

## Aile boş değildir

::: proposition prop:rmt-nonempty (İlk dönüşüm)
$\mathcal{S}_a$ ailesi boş değildir.
:::

::: proof
$b \in \mathbb{C} \setminus U$ seçin. $z - b$ fonksiyonu $U$ üzerinde birebirdir ve orada sıfırı yoktur. @prop:rmt-square-root gereğince $U$ üzerinde birebir bir $h$ karekökü vardır ve $h(U)$ kümesi $-h(U)$ kümesiyle kesişmez. $h(U)$ kümesi açıktır, bu yüzden $\rho > 0$ olmak üzere bir $D(h(a), \rho)$ diski içerir. O zaman $-h(U)$ kümesi $D(-h(a), \rho)$ diskini içerir ve $h(U)$ bu diskle kesişmez: her $z \in U$ için $|h(z) + h(a)| \ge \rho$. Böylece
$$ g_0(z) = \frac{\rho}{h(z) + h(a)} $$
fonksiyonu $U$ üzerinde holomorf ve birebirdir ve $|g_0| \le 1$ olur. Sabit değildir, bu yüzden maksimum modül ilkesine göre $|g_0| < 1$ olur. $\varphi_{g_0(a)}$ diskin bir otomorfizmasıdır ve $g_0(a)$'yı $0$'a götürür (@prop:conf-phi), bu yüzden $\varphi_{g_0(a)} \circ g_0$ dönüşümü $\mathcal{S}_a$ içinde yer alır.
:::

::: lean prop:rmt-nonempty
:::

## En büyük türev

::: proposition prop:rmt-extremal (Ekstremal dönüşüm) {lean="none: rests on thm:rmt-injective-limit"}
$M = \sup \{ |g'(a)| : g \in \mathcal{S}_a \}$ olsun. O zaman $0 < M < \infty$ olur ve $|f'(a)| = M$ olan bir $f \in \mathcal{S}_a$ vardır.
:::

::: proof
@prop:rmt-nonempty gereğince ailenin bir üyesi vardır ve bu üyenin $a$ noktasındaki türevi $0$ değildir (@prop:argp-univalent-derivative), bu yüzden $M > 0$. $\bar D(a, r) \subseteq U$ olacak şekilde $r > 0$ seçin. Her $g \in \mathcal{S}_a$ için $|g| < 1$ olduğundan, Cauchy kestirimleri (@thm:cif-estimates) gereğince $|g'(a)| \le 1/r$ olur ve $M \le 1/r$ bulunur.

$|g_n'(a)| \to M$ olacak şekilde $g_n \in \mathcal{S}_a$ seçin. $\mathcal{S}_a$ ailesi $1$ ile sınırlıdır, bu yüzden Montel teoremi (@thm:rmt-montel) gereğince bir alt dizi, bir $f \in H(U)$ fonksiyonuna yerel düzgün yakınsar. Weierstrass teoremi gereğince $f'(a)$, alt dizinin türevlerinin $a$ noktasındaki limitidir, yani $|f'(a)| = M > 0$. Demek ki $f$ sabit değildir ve @thm:rmt-injective-limit gereğince $f \in \mathcal{S}_a$ olur.
:::

## Ekstremal dönüşüm örtendir

::: proposition prop:rmt-onto (Ekstremal dönüşüm örtendir) {lean="none: needs the square root trick of Koebe with a computation of the derivative; the proof is long"}
$f \in \mathcal{S}_a$ ve $|f'(a)| = M$ olsun. O zaman $f(U) = \mathbb{D}$ olur.
:::

::: proof
Bir $c \in \mathbb{D}$ noktasının $f$'nin değeri olmadığını varsayın. $f(a) = 0$ olduğundan $c \ne 0$ olur. $\varphi_c \circ f$ fonksiyonu $U$ üzerinde birebirdir, değerlerini $\mathbb{D}$ içinde alır ve sıfırı yoktur. @prop:rmt-square-root gereğince birebir bir $s$ karekökü vardır ve $|s|^2 = |\varphi_c \circ f| < 1$ olduğundan $s(U) \subseteq \mathbb{D}$ olur. $w = s(a)$ olsun. O zaman $w^2 = \varphi_c(f(a)) = \varphi_c(0) = -c$ olur ve $g = \varphi_w \circ s$ dönüşümü $\mathcal{S}_a$ içinde yer alır.

$f$'yi $g$ cinsinden yazalım. $s = \varphi_{-w} \circ g$ ve $f = \varphi_{-c} \circ s^2$ olduğundan $f = Q \circ g$ olur, burada
$$ Q(\zeta) = \varphi_{-c} \big( \varphi_{-w}(\zeta)^2 \big) . $$ {#eq:rmt-koebe-q}
$Q$ dönüşümü $\mathbb{D}$'yi $\mathbb{D}$'nin içine götürür ve $Q(0) = \varphi_{-c}(w^2) = \varphi_{-c}(-c) = 0$ olur. $Q$ birebir değildir, çünkü kare alma $\pm \zeta \ne 0$ noktalarında aynı değeri alır ve $\varphi_{-w}$ örtendir. Bu yüzden $Q$ bir dönme değildir ve Schwarz lemması (@thm:conf-schwarz-lemma) $|Q'(0)| < 1$ verir. Türev ayrıca hesaplanabilir. @eq:conf-phi-derivative ve $|w|^2 = |c|$ ile,
$$ Q'(0) = \varphi_{-c}'(-c) \cdot 2 w \cdot \varphi_{-w}'(0) = \frac{2 w (1 - |w|^2)}{1 - |c|^2} = \frac{2 w}{1 + |c|} , \qquad |Q'(0)| = \frac{2 \sqrt{|c|}}{1 + |c|} < 1 . $$ {#eq:rmt-koebe-derivative}
Zincir kuralından $f'(a) = Q'(0) \, g'(a)$ olur, yani $|g'(a)| = |f'(a)| / |Q'(0)| > M$ bulunur. $g \in \mathcal{S}_a$ olduğundan bu, $M$'nin tanımıyla çelişir.
:::

İspattaki $g$ dönüşümü *Koebe adımı*dır (Koebe step): diskin iki otomorfizması arasında bir karekök. Görüntü $c$ noktasını içermediğinde, $a$ noktasındaki türevi $\frac{1 + |c|}{2 \sqrt{|c|}}$ çarpanıyla büyütür. @fig:rmt-koebe-step içindeki resim, bunu $c = 1/2$ noktasını içermeyen bir bölge için gösteriyor.

::: figure fig:rmt-koebe-step {fig=n5-rmt-koebe-step width=1}
$c = \frac12$ noktasını içermeyen $W = \mathbb{D} \setminus [\frac12, 1)$ için Koebe adımı. (a) $W$ bölgesi ve $|z| = 0.2$ ile $0.4$ çemberleri. (b) $\varphi_c$ ve argümanı $(0, \pi)$ aralığında olan karekökten sonra: üst yarım disk, $w = \sqrt{-c} = i/\sqrt 2$. (c) $\varphi_w$ sonrasında: $\mathbb{D}$ içinde $0$'ı içeren bir bölge. Bileşkenin $0$ noktasındaki türevi $\frac{1 + c}{2 \sqrt c} \approx 1.061$'dir.
:::

## İspatın sonu

::: proof (@thm:rmt-riemann-mapping ispatı)
@prop:rmt-extremal gereğince $|f'(a)| = M$ olan bir $f \in \mathcal{S}_a$ vardır ve @prop:rmt-onto gereğince $f$ örtendir. Böylece $f$, $U$'yu $\mathbb{D}$ üzerine götüren birebir ve örten bir holomorf dönüşümdür ve @prop:argp-univalent-derivative gereğince $f' \ne 0$ olduğundan $f$ bir konform dönüşümdür. $f'(a) = M e^{i\theta}$ yazın. O zaman $e^{-i\theta} f$, $\mathbb{D}$ üzerine bir konform dönüşümdür, $a$'yı $0$'a götürür ve $a$ noktasındaki türevi $M > 0$'dır. @thm:rmt-uniqueness gereğince bu dönüşüm tektir.
:::

İspat daha fazlasını gösterir. Riemann dönüşümü $f$, bütün $g \in \mathcal{S}_a$ arasında $|g'(a)|$ değeri en büyük olandır ve $\mathcal{S}_a$ içinde $g'(a) = M$ olan tek üyedir. Hatta birebir olsun olmasın, $U$'yu $\mathbb{D}$'nin içine götüren ve $g(a) = 0$ olan bütün holomorf $g$ dönüşümleri arasında da ekstremaldir: $g \circ f^{-1}$, $\mathbb{D}$'yi $\mathbb{D}$'nin içine götürür ve $0$'ı sabit tutar, bu yüzden Schwarz lemması gereğince $|g'(a)| \le f'(a)$ olur.

İspat basit bağlantılılığı yalnızca karekökler aracılığıyla kullandı: @prop:rmt-nonempty içinde ve @prop:rmt-onto içinde. Bu yüzden söylediğinden fazlasını ispatlar. Sıfırı olmayan her holomorf fonksiyonun bir karekökü olduğu her $U \ne \mathbb{C}$ bölgesi, $\mathbb{D}$ ile konform denktir. Bir sonraki kısım bunu kullanır.

::: check chk:rmt-proof
@prop:rmt-onto ispatında $c = 0.36$ olsun. $g$, $a$ noktasındaki türevi hangi çarpanla büyütür?
:::
