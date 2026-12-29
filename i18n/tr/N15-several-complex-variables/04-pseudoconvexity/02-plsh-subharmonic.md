---
title: "Düzlemde alt harmonik fonksiyonlar"
source: content/N15-several-complex-variables/04-pseudoconvexity/02-plsh-subharmonic.md
source_hash: "7480ee08"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir aralık üzerindeki dışbükey bir fonksiyon, afin bir fonksiyonla iki noktada uyuşuyorsa bunların arasında bu afin fonksiyonu aşmaz. Düzlemde afin fonksiyonların yerini harmonik fonksiyonlar, nokta çiftlerinin yerini çemberler alır. Bu bölümün fonksiyonları sık sık sürekli değildir ve $-\infty$ değerini alabilirler. $\log \lvert z \rvert$ bir örnektir.

$X$ bir metrik uzay olsun. Her $c \in \mathbb{R}$ için $\{ v < c \}$, $X$ içinde açıksa $v \colon X \to [-\infty, \infty)$ fonksiyonu *üstten yarı süreklidir*. Aynı koşul, her $a \in X$ için $\limsup_{x \to a} v(x) \le v(a)$'dır. Kompakt bir $X \ne \emptyset$ uzayı üzerindeki böyle bir fonksiyon hakkında iki olguya ihtiyacımız var.

Birincisi, $v$ bir en büyük değer alır. Çünkü $c < \sup v$ olan $\{ v < c \}$ açık kümeleri $X$'i örtemez; örtselerdi bunlardan sonlu sayıdası da örterdi.

İkincisi, $v$, sürekli fonksiyonların azalan bir dizisinin limitidir:
$$ g_k(x) = \max_{y \in X} \bigl( \max(v(y), -k) - k \operatorname{dist}(x, y) \bigr) , \qquad k = 1, 2, \ldots $$ {#eq:plsh-regular}
Her $g_k$, Lipschitz sabiti $k$ olan fonksiyonların bir supremumudur, dolayısıyla süreklidir. İfade $k$ büyürken azalır ve $g_k \ge v$'dir ($y = x$ alın). $c > v(x)$ olsun. $x$'in çevresindeki, yarıçapı $\delta$ olan yuvar üzerinde $v < c$ olan bir $\delta > 0$ vardır. Bu yuvarın dışında ifade en çok $\max(\max_X v, -k) - k \delta$'dır ve bu, büyük $k$ için $c$'nin altındadır. Demek ki büyük $k$ için $g_k(x) \le \max(c, -k) = c$'dir ve $g_k(x) \to v(x)$'tir.

Üstten yarı sürekli fonksiyonlar Borel fonksiyonlarıdır. $\mathbb{C}$'deki bir çember üzerinde üstten sınırlıdırlar, dolayısıyla
$$ M_v(a, r) = \frac{1}{2\pi} \int_0^{2\pi} v(a + r e^{i\theta}) \, d\theta $$ {#eq:plsh-mean}
*çember ortalaması* $[-\infty, \infty)$'da bir sayı olarak vardır.

::: definition def:plsh-subharmonic (Alt harmonik fonksiyon) {lean="none: Mathlib has UpperSemicontinuousOn and Real.circleAverage, but not this definition"}
$U \subseteq \mathbb{C}$ açık olsun. Bir $v \colon U \to [-\infty, \infty)$ fonksiyonu üstten yarı sürekliyse ve her $a \in U$ için, $\overline{D}(a, r_a) \subset U$ olan ve şunu sağlayan bir $r_a > 0$ sayısı varsa $U$ üzerinde *alt harmoniktir*:
$$ v(a) \le M_v(a, r) \qquad \text{şu değerler için: } 0 < r \le r_a . $$ {#eq:plsh-sub-mean}
:::

Bütün bölümde iki uzlaşım geçerlidir. $v = -\infty$ fonksiyonu, $U$ üzerinde ya da $U$'nun yalnızca bir bileşeni üzerinde, alt harmoniktir. $U$ kümesinin bağlantılı olması gerekmez ve boş olabilir. Başka kitaplar $-\infty$ fonksiyonunu dışlar; bu yüzden onlardan bir teorem kullanmadan önce tanımları karşılaştırın.

Tanım yalnızca küçük çemberler ister. Demek ki yereldir: $U$'nun her noktasının, $v$'nin üzerinde alt harmonik olduğu bir komşuluğu varsa $v$, $U$ üzerinde alt harmoniktir. Aynı nedenle, @eq:plsh-sub-mean eşitsizliğinin $U$'daki büyük bir çember için geçerli olduğu hemen açık değildir. Bu, sıradaki önermenin 2. maddesidir.

$C^2$ sınıfından gerçek bir $h$ fonksiyonu, $\partial \bar\partial h = \frac14 \bigl( \frac{\partial^2 h}{\partial x^2} + \frac{\partial^2 h}{\partial y^2} \bigr) = 0$ ise harmoniktir. @thm:harm-mean-value gereğince @eq:plsh-sub-mean koşulunu eşitlikle sağlar.

::: proposition prop:plsh-subharmonic (Alt harmonik fonksiyonlar üzerine altı olgu) {lean="none: not in Mathlib"}
$U \subseteq \mathbb{C}$ açık ve $v$, $U$ üzerinde alt harmonik olsun.

1. *Maksimum ilkesi.* $U$ bağlantılıysa ve $v$, $U$'nun bir noktasında bir en büyük değer alıyorsa $v$ sabittir. $U$ sınırlıysa, $m \in \mathbb{R}$ ise ve her $p \in \partial U$ için $\limsup_{z \to p} v(z) \le m$ ise $U$ üzerinde $v \le m$'dir.
2. *Karşılaştırma.* $\overline{D}(a, r) \subset U$ olsun ve $h$, $\overline{D}(a, r)$ üzerinde sürekli, $D(a, r)$ üzerinde harmonik olsun. Çember üzerinde $v \le h$ ise disk üzerinde $v \le h$'dir. $v(a) \le M_v(a, r)$ eşitsizliği her $\overline{D}(a, r) \subset U$ kapalı diski için geçerlidir.
3. *Ortalamaların büyümesi.* $D(a, R) \subseteq U$ olsun. O zaman $M_v(a, r)$, $0 < r < R$ için $r$ ile artar ve $r \to 0$ iken $v(a)$'ya yaklaşır.
4. *İntegrallenebilirlik.* $U$'nun her $C$ bileşeni üzerinde ya $v = -\infty$'dur ya da $v$, $C$'nin her kompakt altkümesi üzerinde integrallenebilirdir. İkinci durumda, $r > 0$ olan her $\overline{D}(a, r) \subset C$ kapalı diski için $M_v(a, r) > -\infty$'dur.
5. *Pürüzsüz fonksiyonlar.* $U$ üzerinde $C^2$ sınıfından gerçek bir $v$ fonksiyonu, ancak ve ancak $U$ üzerinde $\partial \bar\partial v \ge 0$ ise alt harmoniktir.
6. *Yumuşatılmış fonksiyonlar.* $\kappa$, $\mathbb{C} = \mathbb{R}^2$ üzerinde yalnızca $\lvert z \rvert$'ye bağlı bir yumuşatıcı olsun ve $v$, $U$'nun her kompakt altkümesi üzerinde integrallenebilir olsun. $\varepsilon > 0$ için $U_\varepsilon$, $\overline{D}(z, \varepsilon) \subset U$ olan bütün $z$'lerin kümesi olsun. O zaman
$$ v_\varepsilon(z) = \int_{\lvert \zeta \rvert \le 1} v(z + \varepsilon \zeta) \, \kappa(\zeta) \, d\lambda(\zeta) , \qquad z \in U_\varepsilon , $$ {#eq:plsh-mollified}
$U_\varepsilon$ üzerinde alt harmoniktir ve $C^\infty$ sınıfındandır. Her $z$ noktasında, $\varepsilon$ azalarak 0'a giderken $v_\varepsilon(z)$ değerleri azalarak $v(z)$'ye gider.
:::

@def:lsp-mollifier tanımından, $\kappa \ge 0$'ın $C^\infty$ sınıfından olduğunu, $\lvert z \rvert \ge 1$ için $\kappa(z) = 0$ olduğunu ve $\int \kappa \, d\lambda = 1$ olduğunu hatırlayın.

::: proof
*Madde 1.* $m = v(b)$ en büyük değer olsun. $m = -\infty$ için ispatlanacak bir şey yoktur. $m \in \mathbb{R}$ için $\{ v = m \} = \{ v \ge m \}$ kümesi $U$ içinde kapalıdır. Aynı zamanda açıktır. Çünkü $v(a) = m$ ve $0 < r \le r_a$ olsun. @eq:plsh-sub-mean gereğince $m - v \ge 0$'ın çember üzerindeki ortalaması en çok 0'dır. $m - v$ çemberin bir noktasında pozitif olsaydı, üstten yarı süreklilik gereğince bu noktanın çevresindeki bir yay üzerinde, belli bir $\eta > 0$ sayısıyla, en az $\eta$ olurdu ve ortalama pozitif olurdu. Demek ki $a$'nın çevresindeki bütün küçük çemberler üzerinde $v = m$'dir. $U$ bağlantılı olduğundan $U$ üzerinde $v = m$'dir.

İkinci iddia için, $p \in \partial U$ için $v(p) = \limsup_{z \to p} v(z)$ koyun. Bu, $\overline{U}$ kompakt kümesi üzerinde üstten yarı sürekli bir fonksiyon verir. Bir en büyük değeri vardır. Bu değerin $m$'den büyük olduğunu varsayın. O zaman $v$ onu bir $b \in U$ noktasında alır ve $v$, $U$'nun $b$'yi içeren $C$ bileşeni üzerinde sabittir. $C$ kümesi sınırlıdır, dolayısıyla bir $p$ sınır noktası vardır ve $p \in \partial U$'dur. Orada $v(p) > m$'dir; bu bir çelişkidir.

*Madde 2.* $h$ fonksiyonu için @eq:plsh-sub-mean içinde eşitlik vardır. Demek ki $v - h$, $D(a, r)$ üzerinde alt harmoniktir. Çemberin bir $p$ noktasında üst limiti en çok $v(p) - h(p) \le 0$'dır. 1\. madde gereğince disk üzerinde $v - h \le 0$'dır.

$g_k$, $v$ fonksiyonu için, çember üzerinde @eq:plsh-regular içindeki sürekli fonksiyonlar olsun. @thm:harm-dirichlet-disc gereğince, bir ölçek değişikliğinden sonra, $\overline{D}(a, r)$ üzerinde sürekli, içeride harmonik ve çember üzerinde $g_k$'ye eşit olan bir $h_k$ vardır. O zaman çember üzerinde $v \le g_k = h_k$'dir, dolayısıyla şunlar geçerlidir:
$$ v(z) \le h_k(z) \quad \text{şunlar için: } \lvert z - a \rvert < r , \qquad h_k(a) = \frac{1}{2\pi} \int_0^{2\pi} g_k(a + r e^{i\theta}) \, d\theta . $$ {#eq:plsh-majorant}
$h_k(a)$ için olan formül, yarıçapı $s < r$ olan çemberlerdeki ortalama değer özelliğinden, $s \to r$ ile çıkar. $g_1 - g_k \ge 0$ fonksiyonları artarak $g_1 - v$'ye gider. @thm:mct-monotone gereğince $h_k(a)$ sayıları $M_v(a, r)$'ye yaklaşır; bu $-\infty$ olsa da böyledir. $z = a$ ile $v(a) \le M_v(a, r)$ elde ederiz.

*Madde 3.* $0 < s < r < R$ olsun. @eq:plsh-majorant içindeki eşitsizliğin yarıçapı $s$ olan çember üzerinde integralini alın. $h_k$'nin bu çember üzerindeki ortalaması $h_k(a)$'dır. Demek ki her $k$ için $M_v(a, s) \le h_k(a)$'dır ve $k \to \infty$, $M_v(a, s) \le M_v(a, r)$ verir. $c > v(a)$ olsun. O zaman $a$'nın çevresindeki bir disk üzerinde $v < c$'dir, dolayısıyla küçük $r$ için $v(a) \le M_v(a, r) \le c$'dir.

*Madde 4.* $\overline{D}(b, R) \subset U$ ve $v(b) > -\infty$ olsun. $v(b) \le M_v(b, r)$ eşitsizliğinin, $2\pi r$ çarpanıyla, $0 < r < R$ üzerinde integralini alın. Kutupsal koordinatlarda (@eq:cvar-polar-plane) bu şudur:
$$ \pi R^2 \, v(b) \le \int_{D(b, R)} v \, d\lambda . $$ {#eq:plsh-area-mean}
$v$ disk üzerinde üstten sınırlı olduğundan $D(b, R)$ üzerinde integrallenebilirdir. $E$, $C$'nin, $v$'nin üzerinde integrallenebilir olduğu bir komşuluğu olan noktalarının kümesi olsun. Bu küme açıktır. $a \in C$, $E$'nin noktalarının bir limiti olsun ve $D(a, 3R) \subseteq C$ olan bir $R > 0$ seçin. $D(a, R)$'de $E$'nin bir noktası vardır ve onun yakınında $v$ integrallenebilirdir, dolayısıyla bir $b \in D(a, R)$ için $v(b) > -\infty$'dur. O zaman $v$, $D(b, R)$ üzerinde integrallenebilirdir ve $a \in D(b, R)$'dir. Demek ki $a \in E$'dir ve $E$, $C$ içinde kapalıdır. Bu yüzden $E = C$ ya da $E = \emptyset$'dir. İkinci durumda $C$ üzerinde $v = -\infty$'dur, çünkü bir tane sonlu değer bile $E$'nin bir noktasını verirdi.

$E = C$ olduğunu varsayın. Tonelli teoremi gereğince hemen hemen her $s \in (0, r)$ için $M_v(a, s) > -\infty$'dur. Ortalamalar artar, dolayısıyla $M_v(a, r) > -\infty$ da olur.

*Madde 5.* $v$, $C^2$ sınıfından ve $\overline{D}(a, R) \subset U$ olsun. $0 < r \le R$ için $m(r) = M_v(a, r)$ yazın. Kutupsal koordinatlarda şu geçerlidir:
$$ 4 \partial \bar\partial v = \frac{\partial^2 v}{\partial r^2} + \frac1r \frac{\partial v}{\partial r} + \frac{1}{r^2} \frac{\partial^2 v}{\partial \theta^2} . $$
$\theta$ üzerinden ortalamayı alın. Son terim 0 verir, çünkü $\frac{\partial v}{\partial \theta}$'nın periyodu $2\pi$'dir. $m'' + \frac1r m' = \frac1r (r m')'$ elde ederiz ve $r \to 0$ iken $r m'(r) \to 0$'dır. Demek ki şu geçerlidir:
$$ r \, m'(r) = 4 \int_0^r s \, M_{\partial \bar\partial v}(a, s) \, ds . $$ {#eq:plsh-derivative}
$\partial \bar\partial v \ge 0$ ise $m$ artar ve $v(a) = \lim_{s \to 0} m(s) \le m(r)$'dir. $\partial \bar\partial v(a) < 0$ ise $a$ yakınında $\partial \bar\partial v < 0$'dır. Demek ki küçük $r$ için $m$ kesin azalır ve $v(a) > m(r)$'dir. O zaman $v$ alt harmonik değildir.

*Madde 6.* $\kappa$ yalnızca $\lvert \zeta \rvert$'ye bağlı olduğundan kutupsal koordinatlar şunu verir:
$$ v_\varepsilon(z) = 2\pi \int_0^1 M_v(z, \varepsilon s) \, \kappa(s) \, s \, ds , \qquad 2\pi \int_0^1 \kappa(s) \, s \, ds = 1 . $$
3\. madde gereğince $\varepsilon \to 0$ iken $M_v(z, \varepsilon s)$ değerleri azalarak $v(z)$'ye gider. Monoton yakınsaklık gereğince $v_\varepsilon(z)$ azalarak $v(z)$'ye gider. $\omega = z + \varepsilon \zeta$ ile şunu da yazabiliriz:
$$ v_\varepsilon(z) = \varepsilon^{-2} \int_U v(\omega) \, \kappa \Bigl( \frac{\omega - z}{\varepsilon} \Bigr) \, d\lambda(\omega) . $$
Burada $z$ yalnızca pürüzsüz çarpandadır. $U_\varepsilon$'un bir noktasının yakınındaki $z$'ler için integral, $v$'nin üzerinde integrallenebilir olduğu sabit bir kompakt küme üzerinden alınır. Demek ki integral altında istediğimiz kadar türev alabiliriz (@thm:mct-parameter-derivative) ve $v_\varepsilon$, $C^\infty$ sınıfındandır. $\overline{D}(a, r) \subset U_\varepsilon$ olsun. Fubini teoremi gereğince $M_{v_\varepsilon}(a, r)$, $M_v(a + \varepsilon \zeta, r) \, \kappa(\zeta) \ge v(a + \varepsilon \zeta) \, \kappa(\zeta)$'nın integralidir, dolayısıyla en az $v_\varepsilon(a)$'dır.
:::

## Holomorf bir fonksiyonun logaritması

::: example ex:plsh-log (log |f| fonksiyonu)
$f$, $U \subseteq \mathbb{C}$ üzerinde holomorf olsun ve $\log 0 = -\infty$ koyun. O zaman $\log \lvert f \rvert$ alt harmoniktir. Üstten yarı süreklidir, çünkü $\lvert f \rvert$ süreklidir. $f$'nin bir sıfırında @eq:plsh-sub-mean eşitsizliği aşikârdır. $f(a) \ne 0$ olan bir noktanın yakınında $f = e^g$ olan holomorf bir $g$ vardır ve $\log \lvert f \rvert = \operatorname{Re} g$ harmoniktir.

$f(z) = z - b$ alın. $\lvert a - b \rvert > r$ için fonksiyon $\overline{D}(a, r)$ yakınında harmoniktir, dolayısıyla $M_v(a, r) = \log \lvert a - b \rvert$'dir. $\lvert a - b \rvert < r$ ve $\zeta = a + r e^{i\theta}$ için $\lvert \zeta - b \rvert = \bigl\lvert r - (\bar b - \bar a) e^{i\theta} \bigr\rvert$'dir. Bu, $r - (\bar b - \bar a) \omega$ holomorf fonksiyonunun $\omega = e^{i\theta}$'daki modülüdür ve bu fonksiyonun $\lvert \omega \rvert \le 1$ için sıfırı yoktur. Logaritmasının ortalaması $\omega = 0$'daki değerdir, yani $\log r$'dir. İkisi birlikte şunu verir:
$$ M_v(a, r) = \max(\log \lvert a - b \rvert , \log r) , \qquad v(z) = \log \lvert z - b \rvert . $$ {#eq:plsh-log-mean}
$r = \lvert a - b \rvert$ için de formül geçerlidir, çünkü ortalamalar $r$ ile artar. @fig:plsh-means içinde, $a = 0$ ve $b = \frac12$ için $r$'nin bu fonksiyonunu görürsünüz. Çember $b$ noktasının çevresini dolaşmadığı sürece sabittir, sonra büyür.
:::

::: figure fig:plsh-means {fig=n15-plsh-means width=0.95 panels=2}
$v(z) = \log \lvert z - \frac12 \rvert$ fonksiyonu. Solda: 0 çevresinde yarıçapı 0.3, 0.5 ve 0.8 olan çemberler üzerinde, açıya göre değerleri. Ortadaki çemberde 0 açısındaki değer $-\infty$'dur. Sağda: yarıçapı $r$ olan çember üzerindeki ortalama. Noktalar 4000 açı üzerinden toplamlardan gelir, çizgi ise @eq:plsh-log-mean formülüdür.
:::

## Hartogs lemması

$v_1, v_2, \ldots$, her $z$ için $\limsup_k v_k(z) \le c$ olan fonksiyonlar olsun. Genel olarak, bir küme üzerindeki en büyük değerler için bundan hiçbir şey çıkmaz: kötü nokta $k$ ile hareket edebilir. Alt harmonik fonksiyonlarda saklanamaz, çünkü bir noktadaki büyük bir değer çevresinde büyük ortalamaları zorunlu kılar.

::: lemma lem:plsh-hartogs (Hartogs lemması) {lean="none: not in Mathlib"}
$U \subseteq \mathbb{C}$ açık olsun ve $v_1, v_2, \ldots$, $U$ üzerinde alt harmonik olsun. Her $K \subset U$ kompakt kümesi için, her $k$ için $K$ üzerinde $v_k \le M_K$ olan bir $M_K$ sayısı bulunduğunu varsayın. $c \in \mathbb{R}$ olsun ve her $z \in U$ için $\limsup_{k \to \infty} v_k(z) \le c$ olduğunu varsayın. O zaman her $K \subset U$ kompakt kümesi ve her $\varepsilon > 0$ için, her $k \ge k_0$ için $K$ üzerinde $v_k \le c + \varepsilon$ olan bir $k_0$ vardır.
:::

::: proof
$a \in K$ olsun ve $\overline{D}(a, 2r) \subset U$ olan bir $r > 0$ seçin. Her $k \ge k_a$ için $D(a, \delta)$ üzerinde $v_k \le c + \varepsilon$ olan bir $\delta > 0$ ve bir $k_a$ bulmak yeter. Çünkü böyle disklerden sonlu sayıdası $K$'yi örter.

$M$, $v_k$'lerin $\overline{D}(a, 2r)$ üzerindeki ortak bir üst sınırı olsun. $v_k$'nin yerine $v_k - M$, $c$'nin yerine $c - M$ koyun. Demek ki bu disk üzerinde $v_k \le 0$ olduğunu varsayabiliriz. $c \ge 0$ ise işimiz bitmiştir. $c < 0$ olsun. $c + \varepsilon < 0$ olduğunu da varsayabiliriz.

$D(a, r)$ üzerindeki $-v_k \ge 0$ fonksiyonları için Fatou lemması (@thm:mct-fatou) şunu verir:
$$ \liminf_{k \to \infty} \int_{D(a, r)} (-v_k) \, d\lambda \ge \int_{D(a, r)} \liminf_{k \to \infty} (-v_k) \, d\lambda \ge -c \, \pi r^2 . $$
Demek ki $k \ge k_a$ için $\int_{D(a, r)} v_k \, d\lambda \le (c + \frac\varepsilon2) \pi r^2$ olan bir $k_a$ vardır. $0 < \delta \le \frac r2$ ve $\lvert z - a \rvert < \delta$ olsun. O zaman $D(a, r) \subseteq D(z, r + \delta)$'dır ve $D(z, r + \delta)$'nın kapanışı $D(a, 2r)$'nin içindedir. @eq:plsh-area-mean ve $v_k \le 0$ gereğince şu geçerlidir:
$$ \pi (r + \delta)^2 \, v_k(z) \le \int_{D(z, r + \delta)} v_k \, d\lambda \le \int_{D(a, r)} v_k \, d\lambda \le \Bigl( c + \frac\varepsilon2 \Bigr) \pi r^2 . $$ {#eq:plsh-two-discs}
$\delta \to 0$ iken $(c + \frac\varepsilon2) \frac{r^2}{(r + \delta)^2}$ sayısı $c + \frac\varepsilon2$'ye yaklaşır. Demek ki bir $\delta$ için en çok $c + \varepsilon$'dur ve $\lvert z - a \rvert < \delta$ olan her $z$ ve her $k \ge k_a$ için $v_k(z) \le c + \varepsilon$'dur.
:::

::: example ex:plsh-lemma (Lemma keyfi fonksiyonlar için doğru değildir)
$U = \mathbb{C}$ üzerinde $v_k(z) = \frac1k \log \lvert z \rvert$ olsun. O zaman $z \ne 0$ için $v_k(z) \to 0$'dır ve $v_k(0) = -\infty$'dur. Lemma $c = 0$ ile geçerlidir: $\lvert z \rvert \le R$ ve $R > 1$ için $v_k \le \frac1k \log R$'dir. Aşağıdan yakınsama düzgün değildir ve lemma bunu iddia etmez.

Şimdi $u_k(z) = \max(0, 1 - k \lvert z - \frac1k \rvert)$ olsun. Her $z$ için $u_k(z) \to 0$'dır, ama $u_k(\frac1k) = 1$'dir. Bu fonksiyonlar süreklidir ve değerleri $[0, 1]$'dedir. Alt harmonik değildirler, çünkü $u_k(\frac1k)$, $\frac1k$'nin çevresindeki her ortalamadan büyüktür.
:::

::: check chk:plsh-subharmonic
1. $v(z) = -\lvert z \rvert^2$ alt harmonik midir? $v(z) = \lvert \operatorname{Re} z \rvert$ alt harmonik midir?
2. $\mathbb{C} \setminus \{0\}$ üzerinde $v = 0$ ve $v(0) = 1$ olsun. Tanımın hangi parçası sağlanmaz? $v(0) = -1$ ise ne olur?
3. Lemmanın ispatında neden $D(z, r)$'yi değil de daha büyük olan $D(z, r + \delta)$ diskini kullanırız?
:::
