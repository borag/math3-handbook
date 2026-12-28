---
title: Çözümler
source: content/P7-mathematical-statistics/02-decision-theory/solutions.md
source_hash: "ace9c03d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dcsn-opening
1. $p = \frac12$ noktasında yanlılık $0$, varyans $\frac{10/4}{144}$'tür, dolayısıyla hata $0.0174$'tür. $p = 0$ noktasında kestirim her zaman $\frac{1}{12}$, hata $\frac{1}{144} = 0.0069$'dur.
2. $p = \frac12$ noktasında hatası $0$'dır. Hiçbir yerde ondan daha kötü olmayan bir kestirimin hatası da orada $0$'dır, dolayısıyla $0, \ldots, 10$ içindeki her $x$ için $\frac12$'dir. Bu, aynı kestirimdir.
3. @eq:dcsn-ten-tosses eşitliğindeki gibi $p$'ye bağlı değildir: $\frac{100 \cdot \frac14}{110^2} = \frac{1}{484} = 0.00207$.
:::

::: answer chk:dcsn-risk
1. @eq:dcsn-test-risk gereğince $p \le \frac12$ için $R(p) = p^n$, $p > \frac12$ için $R(p) = 1 - p^n$'dir.
2. $X$ verildiğinde turaların ve yazıların bütün sıralanışları eşit olasılıklıdır, dolayısıyla ilk atış $X/n$ olasılıkla turadır. Kural $X/n$'dir. Riski $\frac{p(1 - p)}{n}$, ilk atışın riski $p(1 - p)$'dir.
3. $\lvert a \rvert \le \lvert \theta \rvert + 1 + \lvert a - \theta \rvert^2$ eşitsizliğinden ve sonlu riskten $\int \int \lvert a \rvert \, \delta(x, da) \, P_\theta(dx) < \infty$ elde ederiz. Kare kayıp dışbükeydir, $A = \mathbb{R}^k$ da öyle.
:::

::: answer chk:dcsn-bayes
1. Sonsal dağılımın kütlesi $\frac23$ olasılığında $\frac23$, $\frac13$ olasılığında $\frac13$'tür. Kare kayıp için Bayes kuralı onun ortalaması olan $\frac49 + \frac19 = \frac59$'u verir. Test $\frac23$ olasılığını söyler.
2. Sonsal dağılım $0$ noktasındaki nokta kütlesidir ve $a$'nın sonsal kaybı $a^2$'dir. Demek ki Bayes kuralları, $P_0$'a göre hemen hemen kesin olarak $\delta(X) = 0$ olan kurallardır. Sıfır kümeleri aynı olduğundan bu, $P_1$'e göre de hemen hemen kesin olarak geçerlidir. @prop:dcsn-bayes-admissible önermesinin 1. maddesi gereğince kabul edilebilirdirler, ama $\theta = 1$ için yararsızdırlar.
3. $N(\bar\theta, v)$'nin ortancası $\bar\theta$'dır. Kayba eklenen bir sabit minimumun yerini değiştirmez, dolayısıyla ikinci kural sonsal ortalamadır.
:::

::: answer chk:dcsn-minimax
1. Hayır. $p(1 - p)$ fonksiyonu $[0, \frac14]$ üzerinde artar, dolayısıyla en büyük risk $\frac{3}{16n}$'dir. $\delta_n$ için ispat geçersiz olur, çünkü önselinin $[0, \frac14]$ dışında kütlesi vardır. $n \ge 42$ için $\frac{3}{16n}$ sayısı $\frac{1}{4(\sqrt n + 1)^2}$'den küçüktür, dolayısıyla $\delta_n$ orada minimaks değildir.
2. Bayes riski $0.3$'tür ve risk hiçbir yerde daha büyük değildir. @thm:dcsn-minimax gereğince kural minimaks, $\pi$ en elverişsizdir.
3. Varyans ve yanlılığın karesi $\frac{c^2 d \sigma^2}{n} + (1 - c)^2 \lvert \theta \rvert^2$ verir. Bu, $c \ne 1$ için sınırsızdır. Demek ki yalnızca $c = 1$ minimakstır.
:::

::: answer chk:dcsn-admissibility
1. Varyans $\frac{j^2}{(1 + j)^2}$, yanlılık $-\frac{\theta}{1 + j}$'dir. $\frac{j^2 + \theta^2}{(1 + j)^2}$ riski ancak ve ancak $\theta^2 < 1 + 2j$ ise $1$'den küçüktür.
2. $N(0, j)$ için 2. özellik sağlanmaz: sınırlı bir $U$ kümesinin kütlesi $0$'a yakınsar. $j \cdot N(0, j)$ için 3. özellik sağlanmaz: fark $\frac{j}{1 + j} \to 1$'dir.
3. Hayır. $\max(X, 0)$ kuralı daha iyidir: $\theta \ge 0$ için $\theta$'ya hiçbir zaman $X$'ten daha uzak değildir ve $X < 0$ olduğunda daha yakındır.
:::

::: answer chk:dcsn-stein
1. $g(x) = (c - 1) x$ alın. O zaman $\operatorname{div} g = (c - 1) d$ ve $E_\theta \lvert g(X) \rvert^2 = (c - 1)^2 (d + \lvert \theta \rvert^2)$ olur. Risk, varyansın ve yanlılığın verdiği gibi $d + 2(c - 1) d + (c - 1)^2 (d + \lvert \theta \rvert^2) = c^2 d + (1 - c)^2 \lvert \theta \rvert^2$'dir.
2. $d - 2$ sayısı $0$'dır ve kural $X$'in kendisidir. Riski $2$'dir. İspat, $d = 2$ için yanlış olan $E_\theta \lvert X \rvert^{-2} < \infty$ eşitsizliğini kullanır. Başka hiçbir ispat da işe yaramaz, çünkü $X$, $d = 2$ için kabul edilebilirdir (@exr:dcsn-plane).
3. Teoremi $X/\sigma$ için kullanın ve $\sigma$ ile çarpın. Kural $\big( 1 - \frac{(d - 2) \sigma^2}{\lvert X \rvert^2} \big) X$'tir ve $0$ noktasındaki riski $2 \sigma^2$'dir.
:::

::: answer chk:dcsn-finite
1. $(\frac23, \frac13)$ önseli. $X = 2$ için önsel ile olasılığın iki çarpımı $\frac23 \cdot \frac{6}{27}$ ve $\frac13 \cdot \frac{12}{27}$'dir; bunlar eşittir, dolayısıyla iki cevap da en iyidir. $X = 3$ için $\frac23$ cevabı, $X \le 1$ için $\frac13$ cevabı en iyidir. İki kuralın da Bayes riski $\frac{7}{27}$'dir.
2. Ters cevapları veren kurallar: “$X < m$ ise $\frac23$ de”. $(1, 1)$ noktası $S$'de değildir. $R_1 = 1$ olan bir kural her $X$ için $\frac23$ der ve o zaman $R_2 = 0$'dır.
3. Bir kural iki destek üzerindeki cevaplarını ayrı ayrı seçebilir. Demek ki $S = [0, 1]^2$ ve $V = 0$'dır. Her önsel için $r(\pi) = 0 = V$'dir, dolayısıyla her önsel en elverişsizdir.
:::

::: answer chk:dcsn-equivariance
1. En büyük değer, kırpılmış ortalama ve $\bar X + 1$ eşdeğişkendir. $c$ kadar bir öteleme $\frac{1}{n + 1} \sum_i X_i$'ye yalnızca $\frac{n c}{n + 1}$ ekler.
2. Eşdeğişken kurallar $X + c$ kurallarıdır. En iyisi yanlılığı olmayandır, dolayısıyla $\delta_P = X - \mathbb{E} \, \varepsilon$'dur.
3. Her eşdeğişken kural $X + c$'dir ve $\mathbb{E}(\varepsilon + c)^2 = \infty$'dur. Demek ki hiçbir eşdeğişken kuralın riski sonlu değildir.
:::

::: answer chk:dcsn-computing
1. $\frac{\ln 2}{2N} \le 10^{-6}$ olmalıdır, dolayısıyla $N \ge 346\,574$'tür.
2. Bütün riskleri $5$'e bölün ve sonunda $V_-$ ile $V_+$'yı $5$ ile çarpın. Fark için sınır $5 \sqrt{\ln k/(2N)}$'dir.
3. $\lvert \tanh u \rvert < 1$'dir ve $u \to 0$ iken $\tanh(u)/u \to 1$ olur. Demek ki $\delta_m(x)/x = m^2 \, \frac{\tanh(mx)}{mx} \to m^2$'dir. En iyi $c = \frac{m^2}{1 + m^2}$ çarpanı küçük $m$ için yaklaşık $m^2$'dir, dolayısıyla iki kural küçük $m$ ve çok büyük olmayan $x$ için neredeyse aynıdır.
:::

## Alıştırmalar

::: solution exr:dcsn-half
Risk $(p - \frac12)^2$'dir. $t = (p - \frac12)^2$ koyun; o zaman $p(1 - p) = \frac14 - t$ olur. $t < \frac{1}{n}(\frac14 - t)$ eşitsizliği $t < \frac{1}{4(n + 1)}$ demektir. Sabitin riski ancak ve ancak $\lvert p - \frac12 \rvert < \frac{1}{2 \sqrt{n + 1}}$ ise daha küçüktür.
:::

::: solution exr:dcsn-weighted
$X = x$'ten sonra sonsal yoğunluk bir sabit çarpı $p^x (1 - p)^{n - x}$'tir. Demek ki $a$'nın sonsal kaybı bir sabit çarpı şudur:
$$ \int_0^1 (p - a)^2 \, p^{x - 1} (1 - p)^{n - x - 1} \, dp . $$
$1 \le x \le n - 1$ için bu, $(p - a)^2$'nin $\operatorname{Beta}(x, n - x)$ altındaki ortalamasının bir sabit katıdır. Bu dağılımın $\frac{x}{n}$ ortalamasında en küçüktür.

$x = 0$ için $p^{-1}$ çarpanı, $a \ne 0$ ise integrali sonsuz yapar. $a = 0$ için integral $\int_0^1 p (1 - p)^{n - 1} \, dp < \infty$'dur. Demek ki $a = 0 = \frac{x}{n}$ tek minimum noktasıdır. Aynı biçimde $x = n$ için tek minimum noktası $a = 1$'dir. $X/n$'nin riski $\frac{p(1 - p)/n}{p(1 - p)} = \frac1n$'dir, dolayısıyla Bayes riski sonludur ve @thm:dcsn-bayes gereğince Bayes kuralıdır.
:::

::: solution exr:dcsn-plus-one
$X$ kuralının riski bütün $\theta$ değerleri için $1$'dir. $X + 1$ kuralının varyansı $1$, yanlılığı $1$'dir, dolayısıyla riski bütün $\theta$ değerleri için $2$'dir.
:::

::: solution exr:dcsn-risk-set
$\phi_i$, $i$ noktasında $2$ deme olasılığı olsun. O zaman $R_1 = \frac12 (\phi_1 + \phi_2)$ ve $R_2 = 1 - \frac12 (\phi_2 + \phi_3)$'tür. Rastgele çekim içermeyen sekiz kural $(0, 1)$, $(\frac12, 1)$, $(0, \frac12)$, iki kez $(\frac12, \frac12)$, $(1, \frac12)$, $(\frac12, 0)$ ve $(1, 0)$ noktalarını verir. Demek ki $S$, köşeleri $(0, \frac12)$, $(\frac12, 0)$, $(1, 0)$, $(1, \frac12)$, $(\frac12, 1)$ ve $(0, 1)$ olan altıgendir.

$\phi_1 = 0$, $\phi_3 = 1$ ve $\phi_2 = \frac12$ için iki risk de $\frac14$'tür. $(\frac12, \frac12)$ önseli için bir kuralın Bayes riski $\frac12 + \frac14 (\phi_1 - \phi_3) \ge \frac14$'tür. Demek ki değer $\frac14$'tür ve bu önsel en elverişsizdir (@thm:dcsn-minimax). Minimaks kural birinci noktada $1$, üçüncüde $2$ der, ikincide ise hilesiz bir para atar.
:::

::: solution exr:dcsn-weighted-minimax
$X/n$'nin riski her $p \in (0, 1)$ için $\frac1n$'dir. Demek ki bu, $X/n$'nin düzgün önsel için Bayes riskine eşittir ve $X/n$ bu önsel için Bayes kuralıdır. @thm:dcsn-minimax gereğince minimakstır.
:::

::: solution exr:dcsn-constant-risk
$\delta$'nın riski sabit $c < \infty$ olsun ve $\delta$'nın minimaks olmadığını varsayın. O zaman bir $\delta'$ kuralı için $\sup_\theta R(\theta, \delta') < c$ olur. Demek ki bütün $\theta$ değerleri için $R(\theta, \delta') < R(\theta, \delta)$'dır. O zaman $\delta'$, $\delta$'dan daha iyidir ve $\delta$ kabul edilebilir değildir.
:::

::: solution exr:dcsn-uniform-prior
$X/n$'nin Bayes riski $\int_0^1 \frac{p(1 - p)}{n} \, dp = \frac{1}{6n}$'dir. $\delta_n$'ninki, $\frac{1}{4(\sqrt n + 1)^2}$ sabit riskidir. Birincisi ancak ve ancak $2 (\sqrt n + 1)^2 < 3 n$ ise, yani $\sqrt n \, (\sqrt{1.5} - 1) > 1$ ise daha küçüktür. Bu, $\sqrt n > 4.449$ ve $n > 19.8$, yani $n \ge 20$ demektir. Bu önsel için en iyi kural $\frac{X + 1}{n + 2}$ sonsal ortalamasıdır.
:::

::: solution exr:dcsn-linex
Lebesgue ölçüsü için sonsal dağılım $N(x, 1)$'dir. Dağılımı bu olan $\vartheta$ için $\mathbb{E} \, e^{a - \vartheta} = e^{a - x + \frac12}$'dir, dolayısıyla sonsal kayıp şudur:
$$ \rho(a \mid x) = e^{a - x + \frac12} - (a - x) - 1 . $$
Türevi olan $e^{a - x + \frac12} - 1$, $a = x - \frac12$ noktasında $0$'dır ve artar, dolayısıyla bu nokta minimum noktasıdır.

$Z = X - \theta$ olsun; dağılımı $N(0, 1)$'dir. $X - \frac12$ kuralının riski $\mathbb{E} \, e^{Z - \frac12} + \frac12 - 1 = \frac12$'dir. $X$ kuralının riski $\mathbb{E} \, e^Z - 1 = e^{\frac12} - 1 = 0.649$'dur. İki sayı da $\theta$'ya bağlı değildir, dolayısıyla $X - \frac12$ daha iyidir ve $X$ kabul edilebilir değildir.
:::

::: solution exr:dcsn-affine
Risk $a^2 + \big( (a - 1) \theta + b \big)^2$'dir. $a > 1$ için en az $a^2 > 1$'dir, dolayısıyla $X$ daha iyidir.

$a < 0$ ve $c = \frac{b}{1 - a}$ olsun. O zaman $(a - 1) \theta + b = -(1 - a)(\theta - c)$ ve $1 - a > 1$'dir. Demek ki risk $a^2 + (1 - a)^2 (\theta - c)^2 > (\theta - c)^2$'dir; sağ taraf sabit $c$ kuralının riskidir.
:::

::: solution exr:dcsn-quantile
$q$, $\Pi$ sonsal dağılımının bir $\alpha$-kantili olsun: $\Pi(\theta \le q) \ge \alpha$ ve $\Pi(\theta \ge q) \ge 1 - \alpha$. $\Pi$'nin ortalaması olduğundan bütün sonsal kayıplar sonludur. $a > q$ olsun. $L(\theta, a) - L(\theta, q)$ farkı $\theta \le q$ için $(1 - \alpha)(a - q)$'dur. $\theta > q$ için en az $-\alpha (a - q)$'dur: $q < \theta < a$ için $(a - \theta) - \alpha (a - q)$, $\theta \ge a$ için $-\alpha(a - q)$'dur. Dolayısıyla şu geçerlidir:
$$ \begin{aligned} \rho(a) - \rho(q) &\ge (a - q) \big( (1 - \alpha) \, \Pi(\theta \le q) - \alpha \, \Pi(\theta > q) \big) \\ &= (a - q) \big( \Pi(\theta \le q) - \alpha \big) \ge 0 . \end{aligned} $$
$a < q$ için, iki tarafın yeri değiştirilerek aynı adımlar $\rho(a) - \rho(q) \ge (q - a) \big( \Pi(\theta \ge q) - (1 - \alpha) \big) \ge 0$ verir.
:::

::: solution exr:dcsn-common-mean
$O$, ilk satırı $\frac{1}{\sqrt d} (1, \ldots, 1)$ olan ortogonal bir matris olsun ve $U = OX$ olsun. O zaman $U$'nun dağılımı $N(O \theta, \mathbf{1}_d)$'dir. $U$'nun birinci koordinatı $U_1 = \sqrt d \, \bar X$'tir ve $O(\bar X \mathbf{1}) = (U_1, 0, \ldots, 0)$'dır. Demek ki $U' = (U_2, \ldots, U_d)$ ile $OY = (0, U')$ ve $\lvert Y \rvert = \lvert U' \rvert$ olur.

$O$ dönmesi toplam kare hatayı korur. Kuralı, birinci koordinat için $U_1$'e ve öteki $d - 1$ koordinat için $\big( 1 - \frac{d - 3}{\lvert U' \rvert^2} \big) U'$'ye dönüştürür. Birinci kısmın riski $1$'dir. İkinci kısım, $(d - 1) - 2 = d - 3$ olduğundan $d - 1 \ge 3$ boyuttaki James-Stein kuralıdır. @thm:dcsn-james-stein gereğince riski $(d - 1) - (d - 3)^2 E_\theta \lvert U' \rvert^{-2}$'dir. Toplam $d - (d - 3)^2 E_\theta \lvert Y \rvert^{-2} < d$'dir.
:::

::: solution exr:dcsn-exponential
$x_{(1)} = \min_i x_i$ olsun. Olabilirlik, $\theta < x_{(1)}$ için $e^{n \theta - \sum_i x_i}$, aksi hâlde $0$'dır. İntegraline bölünmüş hâli $n \, e^{-n (x_{(1)} - \theta)}$'dır. Demek ki bu dağılım altında $x_{(1)} - \theta$ üstel dağılımlıdır, ortalaması $\frac1n$'dir ve $\delta_P = X_{(1)} - \frac1n$'dir.

$P_\theta$ altında $X_{(1)} - \theta$ değişkeni, $n$ bağımsız üstel değişkenin en küçüğüdür. Üstel dağılımlıdır; ortalaması $\frac1n$, varyansı $\frac{1}{n^2}$'dir. Demek ki $\delta_P$'nin riski $\frac{1}{n^2}$'dir. $\bar X - 1$ kuralı eşdeğişkendir ve riski $\frac1n$'dir; bu, ötekinin riskinin $n$ katıdır.
:::

::: solution exr:dcsn-not-closed
$\Theta = \{1, 2\}$, $A = (0, 1]$, $L(1, a) = 1 + a$, $L(2, a) = 1$ ve $P_1 = P_2$ olsun. Bir kuralın eyleminin ortalaması $s$ ise risk vektörü $(1 + s, 1)$'dir. Burada $s \in (0, 1]$'dir ve böyle her $s$ olanaklıdır. Demek ki $S = \{(1 + s, 1) : 0 < s \le 1\}$'dir ve kapalı değildir.

En büyük risk $1 + s$'dir. İnfimumu $V = 1$'dir ve hiçbir kural ona ulaşmaz. Sabit $\frac{s}{2}$ kuralı, ortalaması $s$ olan bir kuraldan daha iyidir. Demek ki hiçbir kural kabul edilebilir değildir.
:::

::: solution exr:dcsn-plane
*Madde 1.* $h = 0$ ise iki taraf da $0$'dır. Aksi hâlde her yerde $m > 0$'dır. $h$ sınırlı ve bir diskin dışında $0$ olduğundan integral işaretinin altında türev alabiliriz. $\nabla_x \varphi(x - \theta) = (\theta - x) \, \varphi(x - \theta)$ eşitliğinden şunu elde ederiz:
$$ \nabla m(x) = \int (\theta - x) \, \varphi(x - \theta) \, h(\theta)^2 \, d\theta = m(x) \big( \delta_\pi(x) - x \big) , $$
burada $\delta_\pi$ sonsal ortalamadır. Demek ki $\delta_\pi(x) = x + \frac{\nabla m(x)}{m(x)}$'tir. @eq:dcsn-posterior-mean gereğince $x$'in sonsal kaybı $\delta_\pi(x)$'inkinden $\lvert x - \delta_\pi(x) \rvert^2$ kadar büyüktür. @eq:dcsn-bayes-exchange eşitliğindeki gibi $m$ yoğunluğuyla integral alın:
$$ r(\pi, X) - r(\pi) = \int \frac{\lvert \nabla m(x) \rvert^2}{m(x)} \, dx . $$

$h^2$ fonksiyonu Lipschitz süreklidir ve bir diskin dışında $0$'dır. Her koordinatta bir kısmi integrasyon türevi $\varphi$'den $h^2$'ye taşır:
$$ \nabla m(x) = \int \varphi(x - \theta) \, \nabla (h^2)(\theta) \, d\theta = 2 \int \varphi(x - \theta) \, h(\theta) \, \nabla h(\theta) \, d\theta . $$
Cauchy-Schwarz eşitsizliği gereğince $\lvert \nabla m(x) \rvert^2 \le 4 \, m(x) \int \varphi(x - \theta) \lvert \nabla h(\theta) \rvert^2 \, d\theta$ olur. $m(x)$ ile bölün ve $x$ üzerinden integral alın. $\int \varphi(x - \theta) \, dx = 1$ olduğundan Tonelli teoremi $4 \int \lvert \nabla h \rvert^2 \, d\theta$ sınırını verir.

*Madde 2.* $j \ge 2$ olsun ve $\pi_j$'nin yoğunluğu $h_j^2$ olsun. $h_j$ fonksiyonu Lipschitz süreklidir. $1 < \lvert \theta \rvert < j$ için $\lvert \nabla h_j(\theta) \rvert = \frac{1}{\lvert \theta \rvert \ln j}$, $\lvert \theta \rvert < 1$ ve $\lvert \theta \rvert > j$ için $0$'dır. Kutupsal koordinatlarda şu geçerlidir:
$$ r(\pi_j, X) - r(\pi_j) \le 4 \int_1^j \frac{2 \pi r}{r^2 (\ln j)^2} \, dr = \frac{8 \pi}{\ln j} \to 0 . $$
Bu, @thm:dcsn-blyth teoreminin 3. özelliğidir. $X$'in riski $2$ ve $\pi_j$'nin kütlesi sonlu olduğundan 1. özellik geçerlidir. Sabit $\theta$ için $h_j(\theta)$ sayısı $j$ ile artar ve $1$'e yakınsar. $U$ boş olmayan açık bir küme olsun. O zaman bir $j_0$ için $\pi_{j_0}(U) > 0$'dır ve $j \ge j_0$ için $\pi_j(U) \ge \pi_{j_0}(U)$'dur. Bu, 2. özelliktir.

Geriye sonlu risk fonksiyonlarının sürekli olduğunu görmek kalır. @thm:dcsn-mean-admissible teoreminin ispatı yine iş görür. Bir karedeki $\theta$'lar için dışbükey $\theta \mapsto e^{\langle \theta, x \rangle}$ fonksiyonu, en çok dört köşedeki değerlerinin toplamı kadardır. Demek ki riskin $\theta$ noktasındaki integrandı, en çok köşelerdeki integrandların toplamının bir sabit katı artı integrallenebilir bir fonksiyondur. Baskın yakınsaklık sürekliliği verir ve $X$ kabul edilebilirdir.
:::

::: solution exr:dcsn-three-points
`ThreePoints(1.5)` fonksiyonu $w$'yi, riskleri `MeanRisk`'ten alarak ikiye bölme yöntemiyle bulur. Sonuç $w = 0.3117$'dir. O zaman $0$ ve $\pm 1.5$ noktalarındaki risklerin ikisi de $0.5562$'dir. $[0, 1.5]$ aralığının $601$ noktalı bir ızgarasında hiçbir risk daha büyük değildir ve simetri gereğince aynısı $[-1.5, 0]$ üzerinde de geçerlidir.

Demek ki risk hiçbir yerde $0.5562$ Bayes riskinin üstünde değildir. Bir ızgara üzerindeki hesabın gösterebildiği ölçüde, @thm:dcsn-minimax gereğince kural minimaks, önsel en elverişsizdir. En iyi $cX$ kuralının en büyük riski $0.6923$'tür.
:::

::: solution exr:dcsn-lean
Önselin toplamı $1$ olduğundan `hd`'nin sol tarafı $c$'dir. Sağ taraf `e`'nin risklerinin bir ortalamasıdır, dolayısıyla en çok en büyük risk kadardır.

```lean
example {Θ D : Type*} [Fintype Θ] [Nonempty Θ] (R : Θ → D → ℝ) (p : Θ → ℝ)
    (hp : ∀ t, 0 ≤ p t) (hsum : ∑ t, p t = 1) (d : D) (c : ℝ) (hc : ∀ t, R t d = c)
    (hd : ∀ e, ∑ t, p t * R t d ≤ ∑ t, p t * R t e) (e : D) :
    ⨆ t, R t d ≤ ⨆ t, R t e := by
  have h1 : ∑ t, p t * R t d = c := by simp [hc, ← Finset.sum_mul, hsum]
  have h2 : ∀ t, R t e ≤ ⨆ t, R t e := le_ciSup (Set.finite_range _).bddAbove
  have h3 : ∑ t, p t * R t e ≤ ⨆ t, R t e := by
    calc ∑ t, p t * R t e ≤ ∑ t, p t * ⨆ t, R t e :=
          Finset.sum_le_sum fun t _ ↦ mul_le_mul_of_nonneg_left (h2 t) (hp t)
      _ = _ := by rw [← Finset.sum_mul, hsum, one_mul]
  calc ⨆ t, R t d = c := by simp [hc]
    _ ≤ _ := h1 ▸ (hd e).trans h3
```
:::
