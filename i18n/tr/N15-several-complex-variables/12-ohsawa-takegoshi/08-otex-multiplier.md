---
title: "Çarpan idealleri"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/08-otex-multiplier.md
source_hash: "261b3e65"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$e^{-\varphi}$ bir noktanın yakınında ne zaman integrallenebilirdir? İntegrallenebilir değilse hangi holomorf $f$ fonksiyonları $\lvert f \rvert^2 e^{-\varphi}$'yi integrallenebilir yapar? Bu fonksiyonlar bir ideal oluşturur ve bu ideal, $\varphi$'nin tekilliğini Bölüm 9'un diliyle ölçer.

::: definition def:otex-multiplier (Çarpan ideali demeti) {lean="none: not in Mathlib"}
$\Omega \subseteq \mathbb{C}^n$ açık ve $\varphi \in \operatorname{PSH}(\Omega)$ olsun. $x \in \Omega$ için $\mathcal{I}(\varphi)_x$, $\lvert f \rvert^2 e^{-\varphi}$'nin $x$ yakınında integrallenebilir olduğu bütün $f \in \mathcal{O}_x$ filizlerinin kümesi olsun. Sapları bunlar olan $\mathcal{I}(\varphi) \subseteq \mathcal{O}$ demetine, $\varphi$'nin **çarpan ideali demeti** (multiplier ideal sheaf) denir.
:::

$\lvert f + g \rvert^2 \le 2 \lvert f \rvert^2 + 2 \lvert g \rvert^2$'den $\mathcal{I}(\varphi)_x$'in bir ideal olduğunu görürüz. $\Delta$ üzerinde $\varphi = c \log \lvert z \rvert$ için 0'daki ideali, @ex:otex-phi-m içindeki integraller gereğince, $k = \lfloor c/2 \rfloor$ olan $z^k$ üretir. Ad, Nadel'in sonraki teoremi ispatlayan makalesinden gelir [@nadel1990].

::: theorem thm:otex-nadel (Koherentlik) {lean="none: not in Mathlib"}
$\mathcal{I}(\varphi)$ demeti koherenttir. $\overline{B} \subset \Omega$ olan bir $B$ yuvarı üzerinde $\varphi \not\equiv -\infty$ ise her $x \in B$ için $\mathcal{I}(\varphi)_x$'i $A^2(B, \varphi)$'deki fonksiyonlar üretir.
:::

::: proof
$\Omega$'nın bir bileşeni üzerinde $\varphi = -\infty$ ise orada $\mathcal{I}(\varphi) = 0$'dır. Demek ki $B$ teoremdeki gibi bir yuvar olsun.

*Global fonksiyonlar üretir.* $x \in B$ olsun ve $\mathcal{J}_x \subseteq \mathcal{I}(\varphi)_x$, bütün $F \in A^2(B, \varphi)$'lerin filizlerinin ürettiği ideal olsun. $f \in \mathcal{I}(\varphi)_x$ ve $k \ge 0$ olsun. $\chi \in C^\infty_c(B)$, $x$ yakınında 1 olsun ve desteği, üzerinde $f$'nin tanımlı ve $\int \lvert f \rvert^2 e^{-\varphi} \, d\lambda < \infty$ olduğu küçük bir yuvarın içinde olsun. $\bar\partial(\chi f) = f \, \bar\partial \chi$ formu pürüzsüzdür ve $x$ yakınında 0'dır. Demek ki şu geçerlidir:
$$ \int_B \lvert f \, \bar\partial \chi \rvert^2 e^{-\varphi_k} \, d\lambda < \infty , \qquad \varphi_k(z) = \varphi(z) + 2 (n + k) \log \lvert z - x \rvert . $$
@thm:dbar-smooth teoreminin 3. maddesi gereğince, $B$ sınırlı olduğundan, $\bar\partial u = f \, \bar\partial \chi$ ve $\int_B \lvert u \rvert^2 e^{-\varphi_k} \, d\lambda < \infty$ olan bir $u \in C^\infty(B)$ vardır. $F = \chi f - u$ olsun. Bu, $A^2(B, \varphi)$'de holomorf bir fonksiyondur. $u$ fonksiyonu $x$ yakınında holomorftur ve $\varphi$ orada üstten sınırlıdır. Demek ki @lem:lvpb-jet, $u$'nun $x$'teki filizinin $\mathfrak{m}_x^{k+1}$'de olduğunu söyler. O hâlde her $k$ için $f \in \mathcal{J}_x + \mathfrak{m}_x^{k+1}$'dir. $\mathcal{O}_x$ halkası Noether halkasıdır (@thm:wprp-noetherian) ve @cor:acmp-embeds sonucunun 2. maddesi $f \in \mathcal{J}_x$ verir.

*Bir noktanın yakınında sonlu sayıda.* @cor:wprp-families gereğince her $a \in B$ için öyle bir $P \subseteq B$ polidiski ve öyle sonlu sayıda $G_1, \ldots, G_p \in A^2(B, \varphi)$ vardır ki her $F \in A^2(B, \varphi)$, $P$ üzerinde, $c_j \in \mathcal{O}(P)$ ile $\sum c_j G_j$'dir. Demek ki $G_1, \ldots, G_p$'nin filizleri bütün $x \in P$ için $\mathcal{I}(\varphi)_x$'i üretir ve $\mathcal{I}(\varphi)$ sonlu tiplidir. @cor:ochr-calculus sonucunun 1. maddesi gereğince koherenttir.
:::

Demek ki $e^{-\varphi}$'nin yakınında integrallenebilir olmadığı noktaların kümesi, yani $\mathcal{O} / \mathcal{I}(\varphi)$'nin desteği, analitiktir. Genişletme teoremi bir fonksiyonun idealleriyle kısıtlamasının ideallerini karşılaştırır.

::: corollary cor:otex-restriction (Kısıtlama) {lean="none: not in Mathlib"}
$\varphi \in \operatorname{PSH}(\Omega)$ ve $x = (x', 0) \in \Omega$ olsun ve $\varphi'(z') = \varphi(z', 0)$ olsun. O zaman $\mathcal{I}(\varphi')_{x'}$'deki her filiz, $\mathcal{I}(\varphi)_x$'deki bir filizin $\{ z_n = 0 \}$'a kısıtlamasıdır.
:::

::: proof
$f \in \mathcal{I}(\varphi')_{x'}$ olsun. $x$ çevresindeki küçük bir $B$ yuvarında $f$ fonksiyonu dilim üzerinde tanımlıdır ve @thm:otex-extension içindeki $I$ integrali sonludur. $F \in A^2(B, \varphi)$ genişlemesinin filizi $\mathcal{I}(\varphi)_x$'dedir.
:::

Demek ki kısıtlama ideali küçültür ya da değiştirmez. $\mathbb{C}^2$ üzerinde $\varphi = 2 \log \lvert z_1 - z_2 \rvert$ ve $z_2 = 0$ dilimi için 0'daki idealler $(z_1 - z_2)$ ve $(z_1)$'dir. $\varphi = \log \lvert z_1 - z_2^2 \rvert$ ve $z_1 = 0$ dilimi için 0'daki ideal $\mathcal{O}$'nun tamamıdır, ama dilim üzerinde $(z_2)$'dir.

## İntegrallenebilme ve Lelong sayıları

::: proposition prop:otex-skoda (İki sınır) {lean="none: not in Mathlib"}
$\varphi$, $x \in \mathbb{C}^n$ yakınında çoklu alt harmonik olsun ve $x$ yakınında özdeş olarak $-\infty$ olmasın.

1. $\nu(\varphi, x) \ge 2n$ ise $e^{-\varphi}$, $x$ yakınında integrallenebilir değildir.
2. $\nu(\varphi, x) < 2$ ise $e^{-\varphi}$, $x$ yakınında integrallenebilirdir, dolayısıyla $\mathcal{I}(\varphi)_x = \mathcal{O}_x$'tir.
:::

Bu sınırlar Skoda'nındır [@skoda1972a, Önerme 7.1]. 1. madde @lem:otex-lelong lemmasından çıkar: $x$ yakınında bir $c > 0$ ile $e^{-\varphi} \ge c \lvert z - x \rvert^{-2n}$'dir. 2. madde için iki lemmaya ihtiyacımız var. $x = 0$ alıyoruz; $\varphi$'nin $\lvert z \rvert = r$ küresi üzerindeki ortalaması için $M(r)$, $\lvert w \rvert = 1$ olmak üzere bütün $r e^{i \theta} w$'lerin çemberi üzerindeki ortalaması için $M_w(r)$ yazıyoruz. Kürenin, toplam kütlesi 1 olan değişmez bir $\sigma$ ölçüsü vardır. $\sigma$, $w \mapsto e^{i \theta} w$ altında değişmez olduğundan şu geçerlidir:
$$ M(r) = \int_{\lvert w \rvert = 1} M_w(r) \, d\sigma(w) . $$ {#eq:otex-circles}
$M_w$ fonksiyonları $r$ ile artar. Bunlar $\log r$'nin dışbükey fonksiyonlarıdır ya da sabit $-\infty$'dur: pürüzsüz $\varphi$ için bu @eq:plsh-derivative eşitliğidir ve genel olarak yumuşatılmış fonksiyonları kullanıyoruz. Demek ki $M$'nin de özellikleri aynıdır ve $\varphi$, 0 yakınında integrallenebilir olduğundan $M$ sonludur.

::: lemma lem:otex-means (Ortalamalar ve doğrular) {lean="none: not in Mathlib"}
1. $\lim_{r \to 0} M(r) / \log r = \nu(\varphi, 0)$'dır.
2. 0'dan geçen öyle bir $L$ karmaşık doğrusu vardır ki $\varphi$, 0 yakınında $L$ üzerinde özdeş olarak $-\infty$ değildir ve $\nu(\varphi|_L, 0) \le \nu(\varphi, 0)$'dır.
:::

::: proof
*Madde 1.* $S(r)$, $\lvert z \rvert \le r$ üzerindeki maksimum olsun. $M \le S$ ve $\log r < 0$ olduğundan $M(r) / \log r$'nin alt limiti en az $\nu = \nu(\varphi, 0)$'dır. Öteki yön için $\lvert z \rvert \le r$ olsun. $\varphi - S(4r)$ fonksiyonu $B(0, 4r)$ üzerinde en çok 0'dır ve $B(0, 2r) \subseteq B(z, 3r) \subseteq B(0, 4r)$'dir. Bir yuvar üzerindeki ortalama en az merkezdeki değerdir. $q = (2/3)^{2n}$ ile şu geçerlidir:
$$ \varphi(z) - S(4r) \le \frac{1}{\lambda(B(0, 3r))} \int_{B(0, 2r)} \bigl( \varphi - S(4r) \bigr) \, d\lambda \le q \, \bigl( M(2r) - S(4r) \bigr) , $$
çünkü $M$ artar. $z$ üzerinden maksimumu alın. Demek ki $q M(2r) \ge S(r) - (1 - q) S(4r)$'dir. $\log r < 0$'a bölüyoruz. Sağ taraf $\nu - (1 - q) \nu = q \nu$'ye yaklaşır, dolayısıyla $M(r) / \log r$'nin üst limiti en çok $\nu$'dür.

*Madde 2.* Küçük bir $r_0$'ı sabit tutun. $r < r_0$ için şunu alalım:
$$ Q_w(r) = \frac{M_w(r_0) - M_w(r)}{\log r_0 - \log r} \ge 0 . $$
$M(r_0)$ sonlu olduğundan bu, hemen her $w$ için anlamlıdır. Dışbükeylik gereğince $Q_w(r)$, $r \to 0$ için bir $\nu_w$ limitine azalır ve $\nu_w$, $n = 1$ için 1. madde gereğince, $\varphi$'nin $\mathbb{C} w$ doğrusu üzerindeki Lelong sayısıdır. $Q_w(r)$'nin küre üzerindeki integrali, $M$ için aynı orandır ve 1. madde gereğince $\nu$'ye yaklaşır. Baskın yakınsaklık gereğince $\int \nu_w \, d\sigma(w) = \nu$'dür. Demek ki en az bir $w$ için $\nu_w \le \nu$'dür.
:::

::: lemma lem:otex-one (Tek değişken) {lean="none: not in Mathlib"}
$n = 1$ ve $\nu(\varphi, 0) < 2$ olsun. O zaman $e^{-\varphi}$, 0 yakınında integrallenebilirdir.
:::

::: proof
*Küçük bir kütle.* $\nu(\varphi, 0) < a < 2$ olsun. @lem:otex-means ve dışbükeylik gereğince şunu sağlayan küçük $r_1 < r_2$ vardır:
$$ \frac{M(r_2) - M(r_1)}{\log r_2 - \log r_1} < a . $$
$v = \varphi_\varepsilon$ yumuşatılmış bir fonksiyon olsun. $\varepsilon \to 0$ için $v$'nin iki çember üzerindeki ortalamaları $M(r_1)$ ve $M(r_2)$'ye yaklaşır. Demek ki $\varepsilon < \varepsilon_0$ ise eşitsizlik $v$ için geçerlidir. $D = D(0, r_1)$ ve $\mu$, $D$ üzerindeki $\frac{2}{\pi} \, \partial\bar\partial v \, d\lambda$ ölçüsü olsun. $m(r)$, $v$'nin çember ortalamaları olsun. @eq:plsh-derivative gereğince şu geçerlidir:
$$ r \, m'(r) = \mu(D(0, r)) \qquad \text{şunlar için: } r \le r_1 . $$ {#eq:otex-mass}
Sol taraf, $\log r$'nin fonksiyonu olarak $m$'nin eğimidir ve artar. Demek ki $\mu(D) < a$'dır.

*Bir formül.* $w$, $\overline{D}$ üzerinde sürekli, içeride harmonik ve çember üzerinde $v$'ye eşit olan fonksiyon olsun. $b \in D$ için şunu iddia ediyoruz:
$$ v(b) = w(b) - \int_D \log \Bigl\lvert \frac{r_1^2 - \bar b z}{r_1 (z - b)} \Bigr\rvert \, d\mu(z) . $$ {#eq:otex-riesz}
$b = 0$ için, $r$'ye bölünmüş @eq:otex-mass eşitliğinin 0'dan $r_1$'e integralini alıyoruz. $m(0) = v(0)$ ve $m(r_1) = w(0)$ olduğundan Tonelli teoremi $w(0) - v(0) = \int_D \log(r_1 / \lvert z \rvert) \, d\mu$ verir. Öteki $b$'ler için bunu $v \circ T$'ye uyguluyoruz; burada $T$, $D$'nin $T(0) = b$ olan, kendi üzerine biholomorf bir dönüşümüdür. Burada $w \circ T$, $v \circ T$'ye aittir ve $\partial\bar\partial (v \circ T) = \lvert T' \rvert^2 \, (\partial\bar\partial v) \circ T$'dir. Demek ki $T$, $v \circ T$'nin ölçüsünü $\mu$'ye taşır.

*w için bir alt sınır.* $C_1$, $\varepsilon < \varepsilon_0$ olan bütün $\varphi_\varepsilon$'lar için $\overline{D}$ üzerinde bir üst sınır olsun. $C_1 - w \ge 0$ harmonik fonksiyonunun 0'daki değeri $C_1 - m(r_1) \le C_1 - M(r_1)$'dir. Harnack eşitsizliği (@thm:harm-harnack) gereğince $\lvert b \rvert \le r_1 / 2$ üzerinde en çok $3 (C_1 - M(r_1))$'dir. Demek ki orada, $\varepsilon$'dan bağımsız bir $C_2$ ile, $w \ge -C_2$'dir.

*Jensen eşitsizliği.* $\lvert b \rvert \le r_1/2$ ve $A = \mu(D)$ olsun. $A > 0$ ise $\mu / A$ bir olasılık ölçüsüdür. @eq:otex-riesz ve $\lvert r_1^2 - \bar b z \rvert \le 2 r_1^2$ gereğince şu geçerlidir:
$$ e^{-v(b)} \le e^{C_2} \exp \int_D A \log \frac{2 r_1}{\lvert z - b \rvert} \, \frac{d\mu(z)}{A} \le e^{C_2} \int_D \Bigl( \frac{2 r_1}{\lvert z - b \rvert} \Bigr)^{a} \, \frac{d\mu(z)}{A} . $$
Son adımda $A < a$ ve $\lvert z - b \rvert < 2 r_1$ eşitsizliklerini kullandık. $b$ üzerinden integral alıyoruz. Her $z$ için $\lvert b \rvert \le r_1/2$ diski $D(z, 2 r_1)$'in içindedir ve $z$ çevresindeki kutupsal koordinatlar şunu verir:
$$ \int_{\lvert b \rvert \le r_1/2} e^{-\varphi_\varepsilon} \, d\lambda \le e^{C_2} \, (2 r_1)^a \, 2\pi \int_0^{2 r_1} \varrho^{1 - a} \, d\varrho = e^{C_2} \, \frac{8 \pi r_1^2}{2 - a} . $$
$A = 0$ için de bu geçerlidir, çünkü $e^{-v} \le e^{C_2}$'dir. $\varepsilon \to 0$ için $e^{-\varphi_\varepsilon}$ fonksiyonları $e^{-\varphi}$'ye artar ve @thm:mct-monotone $\varphi$ için aynı üst sınırı verir.
:::

::: proof prop:otex-skoda (madde 2)
@lem:otex-means gereğince 0'dan geçen ve $\nu(\varphi|_L, 0) < 2$ olan bir $L$ doğrusu vardır. Üniter bir koordinat değişikliğinden sonra $L$, $z_1$ eksenidir. @lem:otex-one gereğince 0 çevresinde, $e^{-\varphi}$'nin $B \cap L$ üzerinde integrallenebilir olduğu küçük bir $B$ yuvarı vardır. @cor:otex-point sonucunun ispatındaki gibi, ama $B \cap L$ üzerindeki 1 fonksiyonuyla başlayarak, $n - 1$ kez genişletiyoruz. Bu, $F(0) = 1$ olan bir $F \in A^2(B, \varphi)$ verir. Demek ki $e^{-\varphi}$, 0 yakınında integrallenebilirdir.
:::

2 ile $2n$ arasında Lelong sayısı karar vermez.

::: example ex:otex-cusp (Sivri noktalı eğri)
$f = z^2 - w^3$ ve $c > 0$ ile $\varphi = c \log \lvert f \rvert$ olsun. Burada $\nu(\varphi, 0) = 2c$'dir. $0 < s < 1$ için $\delta_s(z, w) = (s^3 z, s^2 w)$ olsun. O zaman $f \circ \delta_s = s^6 f$'dir ve $\delta_s$ hacimleri $s^{10}$ ile çarpar. $\Delta^2$ bidiski, orijin dışında, $W_0 = \Delta^2 \setminus \delta_{1/2}(\Delta^2)$ olmak üzere $W_k = \delta_{2^{-k}}(W_0)$ kabuklarının birleşimidir. Demek ki şu geçerlidir:
$$ \int_{W_k} \lvert f \rvert^{-c} \, d\lambda = 2^{-k (10 - 6c)} \int_{W_0} \lvert f \rvert^{-c} \, d\lambda . $$ {#eq:otex-cusp}
$f$'nin türevi $\overline{W_0}$ üzerinde 0 değildir, dolayısıyla bir sıfırın yakınında $f$'yi koordinat olarak alabiliriz. $W_0$ üzerindeki integral ancak ve ancak $c < 2$ ise sonludur. $k$ üzerinden toplam ancak ve ancak $c < \frac53$ ise sonludur. O hâlde ancak ve ancak $c < \frac53$ ise $\mathcal{I}(\varphi)_0 = \mathcal{O}_0$'dır. $\frac53 \le c < 2$ için $\lvert z \rvert^2$ ya da $\lvert w \rvert^2$ çarpanı üsteki $10$'u $16$ ya da $14$ yapar ve 0'daki ideal $\mathfrak{m}_0$'dır. Birçok metin $\lvert f \rvert^{-2c}$ kullanır ve o zaman sayı $\frac56$'dır. @fig:otex-cusp integralleri gösteriyor.
:::

::: figure fig:otex-cusp {fig=n15-otex-cusp width=0.8}
$\lvert z^2 - w^3 \rvert^{-c}$'nin, $s = 2^{-k}$ için $\delta_s(\Delta^2)$ kümesi çıkarılmış bidisk üzerindeki integralinin $W_0$ üzerindeki integrale oranı, kabukların $k$ sayısına karşı. $c = 1$ için sınırlı kalır, $c = \frac53$ için doğrusal büyür ve $c = 1.8$ için üstel büyür.
:::

Bu örnekte $1 \in \mathcal{I}(c \log \lvert f \rvert)_0$ olan bütün $c > 0$'ların kümesi açıktır. Demailly, her çoklu alt harmonik $\psi$ ve $x$'teki her $g$ filizi için, $g \in \mathcal{I}(c \psi)_x$ olan bütün $c > 0$'ların kümesinin açık olup olmadığını sordu. Guan ve Zhou bu *güçlü açıklığı* ispatladı [@guanzhou2015a]: her $\Omega$ açık kümesi ve $\varphi \in \operatorname{PSH}(\Omega)$ için şu geçerlidir:
$$ \mathcal{I}(\varphi) = \bigcup_{\varepsilon > 0} \mathcal{I}((1 + \varepsilon) \varphi) . $$ {#eq:otex-openness}
Hiep, genişletme teoreminden $n$ üzerinden tümevarımla kısa bir ispat buldu [@hiep2014]. @exr:otex-openness $n = 1$ durumunu ele alır.

::: check chk:otex-multiplier
1. $\mathbb{C}^2$ üzerinde $\varphi = 4 \log \lvert z_1 \rvert$ için $\mathcal{I}(\varphi)_0$'ı bulun.
2. $\mathbb{C}^2$ üzerinde $\nu(\varphi, 0) = 2$ olan ve $e^{-\varphi}$'si 0 yakınında integrallenebilir olan bir $\varphi$, bir de integrallenebilir olmayan bir $\varphi$ verin.
3. @thm:otex-nadel teoreminin ispatı $2(n + k) \log \lvert z - x \rvert$ ağırlığını nerede kullanır?
:::
