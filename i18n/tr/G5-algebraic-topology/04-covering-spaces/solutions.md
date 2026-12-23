---
title: "Çözümler"
source: content/G5-algebraic-topology/04-covering-spaces/solutions.md
source_hash: "1c3afcc4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:covr-examples
1. $z^3 = -1$ olan $z$ noktaları $e^{\pi i / 3}$, $-1$ ve $e^{5 \pi i / 3}$'tür. $\omega_2$'nin $1$'den başlayan yükseltmesi $s \mapsto e^{4 \pi i s / 3}$'tür. $e^{4 \pi i / 3} \ne 1$ noktasında biter, bu yüzden bir ilmek değildir.
2. Yükseltme, $(3, -1)$'de biten $s \mapsto (3 s, -s)$ yoludur.
3. $a b b^{-1} a b$'nin yürüyüşü $b$ boyunca gidip geri döner, bu yüzden $a a b$'nin yürüyüşünün bittiği yerde biter. İndirgenmiş kelime $a^2 b$'dir.
:::

::: answer chk:covr-lifting
1. Evet. $U \subseteq X$, yaprakları $V_\alpha$ olan düzgün örtülen bir küme olsun. O zaman $U \cap A$, $A$ içinde açıktır ve $p^{-1}(A)$ içindeki ters görüntüsü, $p^{-1}(A)$ içinde açık olan ayrık $V_\alpha \cap p^{-1}(A)$ kümelerinin birleşimidir. $p$ dönüşümü bunların her birini homeomorfizmayla $U \cap A$ üzerine gönderir.
2. $1$'in üzerindeki lif, $\zeta = e^{2 \pi i / 3}$ olmak üzere $\{ 1, \zeta, \zeta^2 \}$'dir. $\omega_n$'nin $1$'den başlayan yükseltmesi $s \mapsto e^{2 \pi i n s / 3}$'tür, dolayısıyla $1 \cdot [\omega_1] = \zeta$, $1 \cdot [\omega_2] = \zeta^2$ ve $1 \cdot [\omega_3] = 1$ olur.
3. $\pi_1(X, x_0)$ grubu aşikârdır, bu yüzden $H$, indeksi $1$ olan bütün gruptur. Demek ki her lifin tek bir noktası vardır. O zaman $p$ birebir örtendir, açık ve süreklidir, dolayısıyla bir homeomorfizmadır.
:::

::: answer chk:covr-criterion
1. $f$'nin derecesi $d$ olsun. $z \mapsto z^4$ boyunca, lifin her noktasından başlayan bir yükseltme, ancak ve ancak $d \mathbb{Z} \subseteq 4 \mathbb{Z}$ ise vardır, çünkü $\pi_1(S^1)$ değişmelidir ve @lem:covr-conjugate gereğince lifin her noktasındaki alt grup $4 \mathbb{Z}$'dir. Demek ki aranan dönüşümler, derecesi $4$'e bölünenlerdir. $g$, $g(1) = 1$ olan yükseltme ise $i g$, $1$'deki değeri $i$ olan yükseltmedir.
2. $f_*$'ın görüntüsü $(2, 3)$'ün ürettiği alt gruptur. Bu aşikâr değildir, bu yüzden $f$, alt grubu $0$ olan $\mathbb{R}^2$'ye yükselmez. Sabit bir dönüşüm sabit bir dönüşüme yükselir.
3. $S^1 \times \{ 0, 1 \}$ uzayı bağlantılı değildir, çember ise bağlantılıdır. Bir homeomorfizma bağlantılılığı korur, bu yüzden iki örtü uzayı izomorf değildir.
:::

::: answer chk:covr-deck
1. $(2, -1)$ sınıfı, $(0, 0)$'dan başlayan yükseltmesi $(2, -1)$'de biten bir ilmeğin sınıfıdır. Demek ki $\varphi_g$, $(x, y) \mapsto (x + 2, y - 1)$ ötelemesidir.
2. Hayır: $0$ noktasını her eleman sabit bırakır, bu yüzden $\mathbb{R}$ üzerindeki etki serbest değildir. $(0, \infty)$ üzerinde bu bir örtü uzayı etkisidir: $x > 0$ için $V = (x / \sqrt{2}, x \sqrt{2})$ aralığı ve $2^n V$ görüntüleri ayrıktır. Yörünge uzayı bir çemberdir.
3. İlmeğin $(1, 0)$'dan başlayan yükseltmesi, $S^3$'teki $t \mapsto (e^{2 \pi i t / m}, 0)$ yoludur ve $(\zeta, 0) = 1 \cdot (1, 0)$'da biter. Demek ki ilmek $1 \in \mathbb{Z}/m$ elemanını verir.
:::

::: answer chk:covr-classification
1. Bu uzayın her yol bileşeni ya doğru parçasıdır ya da eğridir ve ikisi de büzülebilirdir. Bir ilmek tek bir yol bileşeni içindedir, bu yüzden her ilmek sıfıra homotoptur ve uzay yarı yerel basit bağlantılıdır. Doğru parçasının noktalarında yerel yol bağlantılı değildir.
2. $\mathbb{Z}/6$ grubu değişmelidir ve $1$, $2$, $3$ ve $6$ mertebelerinin her birinden tek bir alt grubu vardır. Demek ki sırasıyla $6$, $3$, $2$ ve $1$ yapraklı dört örtü uzayı vardır: $S^3$, $L(2, 1) = \mathbb{R}P^3$, $L(3, 1)$ ve $L(6, 1)$'in kendisi.
3. Şekilde $6 \mathbb{Z}$, $0$ ile $2 \mathbb{Z}$ arasında durur. Örtü uzayı $z \mapsto z^6$ ile çemberdir ve $2 \mathbb{Z}$'nin örtü uzayına dönüşümü $z \mapsto z^3$'tür, çünkü $(z^3)^2 = z^6$ olur.
:::

::: answer chk:covr-graphs
1. Köşeler $1$, $2$ ve $3$'tür. $a$ etiketli oklar $1 \to 2 \to 3 \to 1$ biçiminde, $b$ etiketli oklar $1 \to 2$, $2 \to 1$ ve $3$'ten kendisine gider. $a b a$'nın $1$'den başlayan yürüyüşü $1 \to 2 \to 1 \to 2$'dir. $2$'de biter, bu yüzden $a b a$ alt grupta değildir.
2. Taç yaprağı çizgesinin $0$ taban köşesi, etiketleri $a$ ve $b$ olan bir $0 \to 1 \to 0$ taç yaprağı ve etiketleri $b$ ve $a$ olan bir $0 \to 2 \to 0$ taç yaprağı vardır. $0$'da $a$ etiketli bir ok başlar ve bir ok biter, $b$ için de aynısı geçerlidir; öteki iki köşenin her birine bir ok girer ve her birinden bir ok çıkar. Demek ki çizge zaten katlanmıştır. $a^2$ kelimesi $0$'dan $1$'e gider, sonra $1$'de $a$ etiketli hiçbir ok başlamaz. Demek ki $a^2 \notin H$ olur ve @prop:covr-folding gereğince indeks sonsuzdur.
3. $t_4 = 3! \cdot s_4 = 6 \cdot 71 = 426$.
:::

::: answer chk:covr-link-g4
1. Hayır. Bir ilmeğin sınıfı, geçişlerin $2$ modülündeki sayısıdır ve beş tek sayıdır, bu yüzden ilmek mertebesi $2$ olan elemanı verir.
2. $\theta = \pi$ ile noktalar $\pm (\cos \frac{\pi}{2} + \sin \frac{\pi}{2} \, \mathbf{n}) = \pm \mathbf{n}$'dir.
:::

## Alıştırmalar

::: solution exr:covr-square-map
$U = S^1 \setminus \{ -w \}$'nin ters görüntüsü, $v^2 = w$ olmak üzere $-w$'nin iki karekökü $\pm i v$ çıkarılmış $S^1$'dir. Bu, $v$'nin çevresindeki $V_1$ ve $-v$'nin çevresindeki $V_2$ açık yarım çemberlerinin birleşimidir. $v = e^{i \alpha / 2}$ olmak üzere $w = e^{i \alpha}$ yazın. $U$'nun her noktası, tek bir $\theta \in (-\pi, \pi)$ için $e^{i (\alpha + \theta)}$'dır. $p_2$'nin $V_1$ üzerindeki tersi $e^{i (\alpha + \theta)} \mapsto e^{i (\alpha + \theta) / 2}$'dir ve $V_2$ üzerindeki tersi bunun eksi işaretlisidir. İkisi de süreklidir, bu yüzden $U$ düzgün örtülür. $\omega_1$'in $1$'den başlayan yükseltmesi $s \mapsto e^{\pi i s}$'dir ve $-1$'de biter, bu yüzden bir ilmek değildir. $\omega_2$'nin yükseltmesi $s \mapsto e^{2 \pi i s}$'dir ve bir ilmektir.
:::

::: solution exr:covr-deck-line
$p \circ \varphi = p$ olduğundan $p(\varphi(x)) = p(x)$ olur, dolayısıyla $\varphi(x) - x \in \mathbb{Z}$ olur. $x \mapsto \varphi(x) - x$ dönüşümü, bağlantılı $\mathbb{R}$ uzayından ayrık topolojili $\mathbb{Z}$ uzayına süreklidir. Bu yüzden sabit bir $n$'dir ve $\varphi(x) = x + n$ olur. Tersine, bir tam sayı kadar her öteleme bir güverte dönüşümüdür ve bileşke tam sayıları toplar. Demek ki $\operatorname{Deck}(\mathbb{R}) \cong \mathbb{Z}$ olur. $(1, 0)$'da derecesi $n$ olan bir $f$ ilmeğinin $0$'dan başlayan yükseltmesi $n$'de biter. Demek ki $0 \cdot [f] = n$ olur ve $\varphi_f$, $0$'ı $n$'ye gönderen güverte dönüşümü, yani $n$ kadar ötelemedir.
:::

::: solution exr:covr-torus-six
$(x, y)$ ile $(x', y')$ arasındaki fark $(m, n) \in \mathbb{Z}^2$ ise $(2 x, 3 y)$ ile $(2 x', 3 y')$ arasındaki fark $(2 m, 3 n)$'dir, bu yüzden $f$ iyi tanımlıdır. $(0, 0)$'ın sınıfının üzerindeki lif, $i \in \{ 0, 1 \}$ ve $j \in \{ 0, 1, 2 \}$ için $(i / 2, j / 3)$'ün sınıflarının kümesidir; bunlar altı noktadır. $q \colon \mathbb{R}^2 \to T^2$ bölüm dönüşümü ve $g(x, y) = (2 x, 3 y)$ olsun. $Q = (a, a + \frac12) \times (b, b + \frac13)$ olsun. O zaman $g(Q)$, üzerinde $q$'nun birebir olduğu bir açık birim karedir. Bu yüzden $U = q(g(Q))$ açıktır ve $f$, $q(Q)$'yu homeomorfizmayla $U$ üzerine gönderir. $U$'nun ters görüntüsü, ayrık olan altı $q(Q + (i / 2, j / 3))$ kümesinin birleşimidir ve $f$ bunların her birini homeomorfizmayla $U$ üzerine gönderir. Bu $U$ kümeleri $T^2$'yi örter. Demek ki $f$, $6$ yapraklı bir örtü dönüşümüdür. $s \mapsto q(s, 0)$ ilmeği $s \mapsto q(2 s, 0)$'a gider, bu yüzden $f_*(1, 0) = (2, 0)$ ve aynı biçimde $f_*(0, 1) = (0, 3)$ olur. $2 \mathbb{Z} \times 3 \mathbb{Z}$ görüntüsünün $\mathbb{Z}^2$ içindeki indeksi, @prop:covr-sheets önermesinin gerektirdiği gibi $6$'dır.
:::

::: solution exr:covr-lean-line
Mathlib, $c \mathbb{Z}$ alt grubu ayrık olan her $c$ periyodu için $\mathbb{R} \to \mathbb{R} / c \mathbb{Z}$ bölüm dönüşümünün bir örtü dönüşümü olduğunu ispatlar. İspat @thm:covr-orbit teoremini izler ve $c = 1$ için $\mathbb{Z}$'nin ayrık olduğunu bildiren örneği Lean kendisi bulur.

```lean
import Mathlib.Topology.Covering.AddCircle
import Mathlib.Topology.Instances.AddCircle.Real

example : IsCoveringMap ((↑) : ℝ → AddCircle (1 : ℝ)) :=
  AddCircle.isCoveringMap_coe 1
```
:::

::: solution exr:covr-simply-connected-trivial
$\tilde{X}$ uzayı yerel yol bağlantılıdır, bu yüzden yol bileşenleri açıktır (@thm:tcon-open-path-connected) ve aynı zamanda kapalıdır. $C$ bir yol bileşeni olsun. Düzgün örtülen yol bağlantılı bir $U$ açık kümesi için $U$'nun üzerindeki her yaprak yol bağlantılıdır, bu yüzden ya $C$ içindedir ya da $C$ ile kesişmez. Demek ki $p|_C \colon C \to X$ kısıtlaması, yaprakları $C$ içindeki yapraklar olan bir örtü dönüşümüdür. $\pi_1(X)$ aşikâr olduğundan @prop:covr-sheets gereğince $[\pi_1(X) : p_* \pi_1(C)] = 1$ yaprağı vardır. Demek ki $p|_C$ birebir örtendir, sürekli ve açıktır, dolayısıyla bir homeomorfizmadır. $D$, ayrık topolojiyle yol bileşenlerinin kümesi olsun. $X \times D \to \tilde{X}$, $(x, C) \mapsto (p|_C)^{-1}(x)$ dönüşümü, $X$'e giden dönüşümlerle uyumlu bir homeomorfizmadır.
:::

::: solution exr:covr-rpn-torus
$\mathbb{R}P^n$ uzayı yol bağlantılı ve yerel yol bağlantılıdır ve $\pi_1(\mathbb{R}P^n)$'nin mertebesi $2$'dir (@cor:covr-rpn). $\mathbb{Z}^2$'ye giden bir homomorfizma, mertebesi $2$ olan bir elemanı $2 v = 0$ olan bir $v$ elemanına gönderir, dolayısıyla $v = 0$ olur. @thm:covr-lifting-criterion gereğince bir $f \colon \mathbb{R}P^n \to T^2$ dönüşümü bir $\tilde{f} \colon \mathbb{R}P^n \to \mathbb{R}^2$ dönüşümüne yükselir ve $q \colon \mathbb{R}^2 \to T^2$ olmak üzere $(y, t) \mapsto q((1 - t) \tilde{f}(y))$, sabit bir dönüşüme giden bir homotopidir. İkinci kısım için $\ell \colon S^1 \to \mathbb{R}P^2$ yarım çemberin görüntüsü olsun: $p \colon S^2 \to \mathbb{R}P^2$ olmak üzere $\ell(e^{2 \pi i s}) = p(\cos \pi s, \sin \pi s, 0)$. Bu iyi tanımlıdır, çünkü $s = 0$ ve $s = 1$ karşıt noktalar verir. $g = \ell \circ \mathrm{pr}_1 \colon S^1 \times S^1 \to \mathbb{R}P^2$ olsun. $s \mapsto (e^{2 \pi i s}, 1)$ ilmeği, @cor:covr-rpn içindeki, $\mathbb{Z}/2$'yi üreten ilmeğe gider. Demek ki $g_*$ aşikâr değildir. $g$ bir $c$ sabit dönüşümüne homotop olsaydı @thm:fgrp-homotopy-invariance teoreminin 1. maddesi $c_* = \beta_h \circ g_*$ verirdi. Burada $c_*$ aşikârdır ve $\beta_h$ bir izomorfizmadır, bu yüzden $g_*$ aşikâr olurdu. Demek ki $g$ sıfıra homotop değildir.
:::

::: solution exr:covr-seven-covers
$S_3$'ün geçişli bir alt grubu $A_3$ ya da $S_3$'tür. $c = (1\ 2\ 3)$ olsun. $A_3$'ü üreten çiftler, $\{ 1, c, c^2 \}$ elemanlarından oluşan, $(1, 1)$ dışındaki sekiz çifttir. Bir transpozisyonla eşleme $c$ ile $c^2$'nin yerlerini değiştirir, bu yüzden bunlar dört sınıf oluşturur: $(c, 1)$, $(1, c)$, $(c, c)$ ve $(c, c^2)$. Bir örtü uzayının sınıfındaki alt gruplar, $3$ köşesindeki alt gruplardır ve sayıları $3$'ün güverte grubunun mertebesine oranıdır. Köşelerin bir permütasyonu, ancak ve ancak $\sigma$ ve $\tau$ ile değişmeli ise oklarla uyumludur. Bu dört örtü uzayı için mertebesi $3$ olan $A_3$ grubu çiftle değişmelidir, bu yüzden bunlar normaldir ve her sınıfta bir alt grup vardır. $S_3$'ü üreten çiftlerin sayısı $26 - 8 = 18$'dir, çünkü $t_3 = 2! \cdot 13 = 26$ olur. $S_3$ grubunun merkezi aşikâr olduğundan $S_3$ bunların üzerinde eşlemeyle serbest etki eder, bu yüzden bunlar $6$'şar çiftlik $3$ sınıf oluşturur. Temsilciler şunlardır: iki farklı transpozisyon, örneğin $((1\ 2), (2\ 3))$; bir transpozisyon ve bir $3$-devir, örneğin $((1\ 2), c)$; bir $3$-devir ve bir transpozisyon, örneğin $(c, (1\ 2))$. Bu üçü normal değildir, çünkü $S_3$'ü üreten bir çiftle yalnızca birim değişmelidir. Demek ki güverte grubu aşikârdır ve böyle her sınıfta $3$ alt grup vardır. Toplam $4 \cdot 1 + 3 \cdot 3 = 13$ olur.
:::

::: solution exr:covr-lens-higher
$k \cdot z = z$ ve $z_j \ne 0$ ise $\zeta^{k r_j} = 1$ olur, bu yüzden $m$, $k r_j$'yi, dolayısıyla $k$'yi böler. Demek ki etki serbesttir ve @lem:covr-finite-free gereğince bir örtü uzayı etkisidir. $n \ge 2$ için $S^{2 n - 1}$ küresi basit bağlantılıdır (@prop:fgrp-sphere), bu yüzden @thm:covr-orbit, $\mathbb{Z}/m$ grubunu verir. Mertebesi $m$ olan devirli bir grubun, $m$'nin her $d$ böleni için tek bir alt grubu vardır ve grup değişmelidir. @thm:covr-classification gereğince, izomorfizma farkıyla, $m$'nin her pozitif böleni için tek bir yol bağlantılı örtü uzayı vardır.
:::

::: solution exr:covr-torus-klein
@ex:covr-klein içindeki formül gereğince $a^m b^{2 k} (x, y) = (x + m, y + 2 k)$ olur. Bu dönüşümler $G_0 = \{ a^m b^n : n \text{ çift} \}$ alt grubunu oluşturur ve bu, $G \to \mathbb{Z}/2$, $a^m b^n \mapsto n \bmod 2$ homomorfizmasının çekirdeğidir. Demek ki $G_0$ normaldir ve indeksi $2$'dir. $\mathbb{R}^2 / G_0$ yörünge uzayı, $\mathbb{R}^2$'nin $(1, 0)$ ve $(0, 2)$'nin gerdiği kafese göre bölüm uzayıdır, yani bir simittir. $G / G_0 \cong \mathbb{Z}/2$ grubu bu simit üzerinde $b$'nin indüklediği $(x, y) \mapsto (-x, y + 1)$ dönüşümüyle etki eder ve bu dönüşümün sabit noktası yoktur, çünkü $y$'yi $1 \bmod 2$ kadar değiştirir. @lem:covr-finite-free ve @thm:covr-orbit gereğince $T^2 \to T^2 / (\mathbb{Z}/2) = \mathbb{R}^2 / G$ bölüm dönüşümü $2$ yapraklı bir örtü dönüşümüdür. Alt grubu, $\pi_1(K) \cong G$ içinde $G_0 = \langle a, b^2 \rangle$'dir.
:::

::: solution exr:covr-sheets-divide
$x \in X$ olsun. $p = p' \circ r$ olduğundan $p^{-1}(x)$ lifi, $x' \in p'^{-1}(x)$ için $r^{-1}(x')$ liflerinin ayrık birleşimidir. $r$ örten olduğundan bunların hiçbiri boş değildir, bu yüzden $p'^{-1}(x)$'in en çok $n$ noktası vardır ve $m$ sonludur. $\tilde{X}'$ uzayı bağlantılıdır, bu yüzden $r$'nin her lifinin nokta sayısı aynı $k$ sayısıdır (@lem:covr-sheets-constant). Böylece $n = m k$ olur ve $r$'nin $n / m$ yaprağı vardır. $p(z) = z^6$ ve $p'(z) = z^2$ için bir $r$ dönüşümü $r(z)^2 = z^6$ koşulunu sağlar, bu yüzden $r(z) / z^3$, $S^1$'den $\{ 1, -1 \}$'e sürekli bir dönüşümdür. Çember bağlantılıdır, bu yüzden bu dönüşüm sabittir ve $r(z) = z^3$ ya da $r(z) = -z^3$ olur. İkisinin de $3 = 6 / 2$ yaprağı vardır.
:::

::: solution exr:covr-warsaw
1. Yay, eğrinin $(1, \sin 1)$ ucunu doğru parçasına birleştirir. Bu yüzden her nokta $(0, -1)$'e giden bir yol üzerindedir ve $Y$ yol bağlantılıdır. $(0, y)$ doğru parçasının bir noktası olsun. Çevresindeki küçük bir disk $Y$ ile, eğrinin diskin içinde doğru parçasına birleşmeyen parçalarında kesişir. Demek ki $Y$ orada yerel yol bağlantılı değildir.
2. $h$, $Y$'de bir ilmek olsun. Kapalı sinüs eğrisindeki hiçbir yol eğriden doğru parçasına gitmez, bu yüzden $h$ eğriye yalnızca $(1, \sin 1)$'de girer ve eğriden yalnızca orada çıkar. $h$'nin eğriye yaptığı ve $x < \frac12$'ye ulaşan her ziyaret en az $\frac12$ uzunluğunda bir mesafe kateder, bu yüzden düzgün süreklilik gereğince böyle sonlu sayıda ziyaret vardır. Her ziyaretin eğri içindeki görüntüsü kompakttır. Demek ki bir $\varepsilon > 0$ için $h$; doğru parçasının, yayın ve eğrinin $x \ge \varepsilon$ olan kısmının $A$ birleşimi içindedir. Bu küme kapalı bir aralığa homeomorftur, bu yüzden $h$, $A$'da ve böylece $Y$'de sıfıra homotoptur.
3. Doğru parçasını bir $z_0$ noktasına çökertin. Bölüm uzayı, basit bir kapalı eğridir, bu yüzden bölüm dönüşümü bir $f \colon Y \to S^1$ dönüşümüdür. $\pi_1(Y)$ aşikâr olduğundan @eq:covr-criterion sağlanır. $f$'nin bir $\tilde{f}$ yükseltmesi olduğunu varsayın. Bu, bağlantılı doğru parçasını $z_0$'ın üzerindeki ayrık topolojili lifin içine gönderir, bu yüzden orada sabit bir $c$ değeri alır. $\gamma \colon [0, 1) \to Y$, $(0, -1)$'den yay boyunca, sonra $x \to 0$ olacak biçimde eğri boyunca gitsin. O zaman $f \circ \gamma$ çemberin çevresinde bir kez dolanır ve $z_0$'a yakınsar, bu yüzden $\tilde{f} \circ \gamma$, $c + 1$'e ya da $c - 1$'e yakınsar. Ama $\gamma$, doğru parçasının, $\tilde{f}$'nin yakınında $c$'ye yakın olduğu her noktasının yakınına gelir; bu bir çelişkidir. İspatın süreklilik adımı geçersizdir, çünkü doğru parçasının bir noktasının yol bağlantılı küçük bir komşuluğu yoktur.
:::

::: solution exr:covr-orbit-plane
$(x, y) \ne 0$ olsun, diyelim ki $x \ne 0$. $|u|$'su $|x| / \sqrt{2}$ ile $|x| \sqrt{2}$ arasında olan $(u, v)$ noktalarının $V$ kümesi açıktır ve $n \cdot V$, $|u|$'nun $2^n |x| / \sqrt{2}$ ile $2^n |x| \sqrt{2}$ arasında olduğu kümedir. Bu kümeler ayrıktır. $y \ne 0$ durumu $v$ ile aynıdır. Demek ki etki bir örtü uzayı etkisidir. $(1, 0)$'ın yörüngesinin her komşuluğu, küçük $\delta$ için $(1, \delta)$ noktalarının görüntülerini içerir. $\delta = 2^{-k}$ alın. $-k \cdot (1, \delta) = (2^{-k}, 1)$ noktası, büyük $k$ için $(0, 1)$'in yakınındadır. Demek ki $(1, 0)$'ın görüntüsünün her komşuluğu $(0, 1)$'in görüntüsünün her komşuluğuyla kesişir ve $Y / \mathbb{Z}$ Hausdorff değildir. $0$ noktası çıkarılmış düzlem yol bağlantılı ve yerel yol bağlantılıdır, bu yüzden @thm:covr-orbit gereğince $\pi_1(Y / \mathbb{Z}) / q_* \pi_1(Y) \cong \mathbb{Z}$ olur.
:::

::: solution exr:covr-earring-bouquet
Buket bir çizgedir ve bir çizgenin her noktasının büzülebilir bir açık komşuluğu vardır, bu yüzden $B$ yarı yerel basit bağlantılıdır. $m_n$, $n$-inci çember üzerinde köşenin karşısındaki nokta olsun. $\{ m_n \}$ kümesi her kapalı ayrıtla en çok bir noktada kesişir, bu yüzden her alt kümesi kapalıdır ve bu, sonsuz, kapalı ve ayrık topolojili bir alt kümedir. Kompakt bir uzayın böyle bir alt kümesi yoktur, bu yüzden $B$ kompakt değildir. $B \to W$ dönüşümü her çember üzerinde süreklidir, bu yüzden $B$ üzerinde süreklidir ve birebir örtendir. Küpe, düzlemin kapalı ve sınırlı bir alt kümesi olarak kompakttır. Bir homeomorfizma $B$'yi kompakt yapardı, bu yüzden dönüşüm bir homeomorfizma değildir. Ayrıca @prop:covr-hawaiian gereğince $W$ yarı yerel basit bağlantılı değildir.
:::

::: solution exr:covr-rank-covers
$X$'in, dönüşümü $\chi_e \colon I \to X$ olan her $e$ ayrıtı ve $e$'nin başlangıcının üzerindeki $n$ noktanın her $\tilde{v}$'si için, $\chi_e$ yolunun $\tilde{v}$'den başlayan bir yükseltmesi vardır (@cor:covr-path-lifting). Yükseltmelerin tekliği gereğince bu $n E$ yükseltme açık aralık üzerinde birebirdir, orada ayrıktır ve iç kısımları, açık ayrıtların $p^{-1}$ altındaki ters görüntüsünü örter. $\tilde{X}$'in köşeleri, $X$'in köşelerinin üzerindeki $n V$ noktadır. Yükseltilmiş her ayrıttaki ters görüntüsü açık olan bir küme $\tilde{X}$ içinde açıktır, çünkü $p$ yerel bir homeomorfizmadır ve $X$ bu özelliğe sahiptir. Demek ki $\tilde{X}$, $n V$ köşeli ve $n E$ ayrıtlı bir çizgedir ve @cor:svk-graph-rank gereğince grubunun rankı $n E - n V + 1 = n (E - V) + 1$'dir. Rankı $r$ olan serbest bir grup, $E - V = r - 1$ olan bir çizgenin $\pi_1$'idir, bu yüzden @thm:covr-classification gereğince $n$ indeksli bir alt grubun rankı $n (r - 1) + 1$'dir. $F_3$ için rank, $n \ge 1$ olmak üzere $2 n + 1$'dir, bu yüzden mümkün olan ranklar $s \ge 3$ tek sayılarıdır.
:::

::: solution exr:covr-hall-general
1. $\{ 1, \dots, n \}$ kümesinin permütasyonlarından oluşan $(n!)^k$ tane $k$-liyi, @prop:covr-hall-count içindeki gibi, $1$'in $j$ noktalı yörüngesine göre sayın: $(n!)^k = \sum_{j = 1}^{n} \binom{n - 1}{j - 1} t_j ((n - j)!)^k$; burada $t_j = (j - 1)! \, s_j(F_k)$ geçişli $k$-lileri sayar. $(n - 1)!$'e bölün. $k = 1$ için özyineleme $n = \sum_{j = 1}^{n} s_j(F_1)$ olur, bu yüzden tümevarımla $s_n(F_1) = 1$ elde edilir; bu, $n \mathbb{Z}$ alt grubudur.
2. Madde 1 gereğince $s_j(F_k) \le j (j!)^{k - 1}$ olur. Demek ki madde 1'deki toplam en çok $\sum_{j = 1}^{n - 1} j \, ((n - j)! \, j!)^{k - 1}$'dir. $n (n!)^{k - 1}$'e bölün. $j$ için olan terim, $k \ge 2$ için $(j / n) \binom{n}{j}^{-(k - 1)} \le \binom{n}{j}^{-1}$ olur. $j = 1$ ve $j = n - 1$ terimleri $2 / n$ verir ve öteki $n - 3$ terimin her biri en çok $\binom{n}{2}^{-1} = 2 / (n (n - 1))$'dir. Demek ki toplamın $n (n!)^{k - 1}$'e oranı $0$'a yakınsar ve iddia elde edilir.
:::

::: solution exr:covr-stallings-howson
1. $x$ etiketli iki ok $(u, v)$'de başlıyorsa birinci bileşenleri $\Gamma_H$ içinde $u$'dan başlayan $x$ etiketli oklardır, bu yüzden eşittir; aynı biçimde ikinci bileşenleri de eşittir. Aynısı okların bitişleri için de geçerlidir. Demek ki $\Gamma$ katlanmıştır. $\Gamma$ içinde taban çiftinden başlayan bir yürüyüş, her çizgede bir tane olmak üzere, aynı kelimeyi okuyan bir yürüyüş çiftidir. @prop:covr-folding gereğince indirgenmiş bir kelime $\Gamma$'da kapalı bir yürüyüşü, ancak ve ancak hem $H$'de hem $J$'de ise okur.
2. $\Gamma_0$, $\Gamma$'nın taban çiftini içeren bileşeni olsun; bu, bağlantılı bir sonlu çizgedir. Kapalı yürüyüşlerinin okuduğu elemanların kümesi, madde 1 gereğince $H \cap J$'dir. Bukete giden dönüşüm $\pi_1$ üzerinde birebir bir dönüşüm indükler, çünkü geri dönüşsüz bir kapalı yürüyüş $1$ olmayan indirgenmiş bir kelime okur. Demek ki $H \cap J \cong \pi_1(\Gamma_0)$ olur ve bu, @cor:svk-graph-rank gereğince sonlu rankta serbesttir.
3. $V$ köşeli katlanmış sonlu $\Gamma_H$ çizgesinde $x$ etiketli oklar, köşelerin bir alt kümesinden köşelere birebir bir dönüşüm tanımlar. Bu, köşelerin bir permütasyonuna genişler. Her etiket için eksik okları ekleyin. @prop:covr-schreier önermesinin ispatı gereğince yeni $\Gamma'$ çizgesi bir örtü çizgesidir, bu yüzden $H'$ alt grubunun indeksi $V$'dir. $\Gamma_H$'nin bir maksimal ağacı $V$ köşenin hepsini içerir, bu yüzden $\Gamma'$'nün de bir maksimal ağacıdır. @thm:svk-graph-free gereğince $H'$, $\Gamma_H$'nin ağacın dışındaki ayrıtları ve yeni ayrıtlar üzerinde serbesttir, $H$ ise birinci küme üzerinde serbesttir. Demek ki $H$, $H'$'nün bir serbest çarpanıdır.
:::

::: solution exr:covr-hall-compute
Program $n = 1, \dots, 10$ için $s_n = 1$, $3$, $13$, $71$, $461$, $3447$, $29\,093$, $273\,343$, $2\,829\,325$, $31\,998\,903$ ve $n \le 5$ için $t_n = 1, 3, 26, 426, 11\,064$ ile $c_n = 1, 3, 7, 26, 97$ verir. $(n - 1)! \, s_n$ çarpımları $t_n$ ile uyuşur. Her eşlenik sınıfında en az bir alt grup vardır, bu yüzden $c_n \le s_n$ olur. $n = 2$ için üç alt grubun hepsi normaldir ve $c_2 = s_2 = 3$ olur. $n = 3$ için @exr:covr-seven-covers alıştırmasındaki sınıflarda $1, 1, 1, 1, 3, 3, 3$ alt grup vardır. $n = 4$ için $26$ sınıfta $71$ alt grup vardır.
:::

::: solution exr:covr-fold-compute
$\langle a^2, b^2, a b \rangle$'nin katlanmış çizgesinin $2$ köşesi vardır ve hem $a$ hem $b$ bu köşelerin yerlerini değiştirir, bu yüzden indeks $2$'dir. Bu, uzunluğu çift olan kelimelerin alt grubudur ve $a b a b$ onun içindedir. $\langle a b a^{-1}, b \rangle$ alt grubu, ikinci köşesinde $a$ etiketli hiçbir ok başlamayan $2$ köşeli bir çizgeye katlanır, bu yüzden indeks sonsuzdur. $a b a b$ kelimesi kapalı bir yürüyüş okumaz, bu yüzden bu alt grupta değildir. $\langle a^3, b, a b a^{-1}, a^2 b a^{-2} \rangle$ alt grubu $3$ köşeli bir örtü çizgesine katlanır: $a$ etiketli okların bir üçgeni ve her köşede $b$ etiketli bir ilmek. İndeksi $3$'tür ve $a$'nın üs toplamı $3$'e bölünen kelimelerin kümesidir. $a b a b$ kelimesinde $a$'nın üs toplamı $2$'dir, bu yüzden bu alt grupta değildir.
:::
