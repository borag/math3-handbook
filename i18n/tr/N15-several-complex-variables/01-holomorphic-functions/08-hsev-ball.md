---
title: "Yuvar bidisk değildir"
source: content/N15-several-complex-variables/01-holomorphic-functions/08-hsev-ball.md
source_hash: "c99f7e58"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$0 \mapsto 0$ ile $z \mapsto \frac{\lvert z \rvert}{\lvert z \rvert_\infty} z$ dönüşümü, $B_n$'den $\Delta^n$ üzerine bir homeomorfizmadır. Demek ki topoloji ikisini ayırmaz. $n = 1$ için Riemann dönüşüm teoremi, $\mathbb{C}$ dışındaki bütün basit bağlantılı bölgelerin biholomorf olduğunu söyler. $n \ge 2$ için bu, en basit iki bölgede bile geçerli değildir.

## Cartan teklik teoremi

$F(x) = x + x^2$'nin $m$. yinelemesi $x + m x^2 + \cdots$'dir. @fig:hsev-iterates, $x > 0$ için yinelemelerin her sınırlı aralığı nasıl terk ettiğini gösterir.

::: figure fig:hsev-iterates {fig=n15-hsev-iterates width=0.72}
$F(x) = x + x^2$'nin $m = 1, 2, 4, 8$ için $F^m$ yinelemeleri. Bütün grafikler, 0 sabit noktasında köşegene teğettir. 0'daki ikinci türev $2m$'dir. Her $x > 0$, yeterince adımdan sonra 1 sınırını geçer, çünkü her adım en az $x^2$ ekler.
:::

::: theorem thm:hsev-cartan (Cartan teklik teoremi) {lean="none: not in Mathlib"}
$\Omega \subset \mathbb{C}^n$ sınırlı bir bölge ve $a \in \Omega$ olsun. $F \colon \Omega \to \Omega$, $F(a) = a$ ve $F'(a) = I$ ile holomorf olsun. O zaman bütün $z \in \Omega$ için $F(z) = z$'dir.
:::

Bu teoreme **Cartan teklik teoremi** (Cartan's uniqueness theorem) denir. Teorem sınırlı bir bölge ister: $\mathbb{C}^2$'nin $(z, w) \mapsto (z, w + z^2)$ dönüşümü 0'ı sabit bırakır, oradaki türevi $I$'dır ve birim dönüşüm değildir.

::: proof
Plan: $F$'nin $z$'den sonraki ilk terimi $m$. yinelemede $m$ ile çarpılır ve Cauchy kestirimi buna bütün $m$'ler için izin vermez.

$a = 0$ alabiliriz. $P(0, r) \subseteq \Omega$ olsun ve bütün $z \in \Omega$ ve bütün $i$'ler için $\lvert z_i \rvert \le R$ olsun. 0 yakınında $F$'nin bileşenlerinin serilerinin terimlerini derecelerine göre toplayın. $F$'nin birim dönüşüm olmadığını varsayın. @thm:hsev-identity gereğince derecesi en az 2 olan bir terim vardır. $k \ge 2$ bu derecelerin en küçüğü olsun. O zaman $F(z) = z + F_k(z) + O(\lvert z \rvert^{k+1})$'dir; burada $F_k \ne 0$'dır ve $F_k$'nin bileşenleri $k$. dereceden homojen polinomlardır. $F^m = F \circ \cdots \circ F$ yinelemesinin şunu sağladığını iddia ediyoruz:
$$ F^m(z) = z + m F_k(z) + O(\lvert z \rvert^{k+1}) \qquad \text{bütün şu değerler için: } m \ge 1 . $$ {#eq:hsev-iterates}
Bunun $m$ için geçerli olduğunu varsayın ve $y = F^m(z)$ koyun. O zaman $y = z + O(\lvert z \rvert^k)$'dir. $F_k$, $k$. dereceden homojen bir polinom olduğundan $F_k(y) - F_k(z) = O(\lvert z \rvert^{k-1} \lvert y - z \rvert) = O(\lvert z \rvert^{2k-1})$ ve $2k - 1 \ge k + 1$'dir. Demek ki
$$ F^{m+1}(z) = F(y) = y + F_k(y) + O(\lvert y \rvert^{k+1}) = z + (m + 1) F_k(z) + O(\lvert z \rvert^{k+1}) . $$

$\lvert \nu \rvert = k$ olan $c_\nu z^\nu$, $F_k$'nin $i$ numaralı bileşeninin bir terimi olsun. @eq:hsev-iterates gereğince $F^m$'nin $i$ numaralı bileşeninde $z^\nu$'nün katsayısı $m c_\nu$'dür. Gerçekten, $O(\lvert z \rvert^{k+1})$ olan holomorf bir fonksiyonun, küçük polidiskler üzerindeki @eq:hsev-estimate gereğince, derecesi en çok $k$ olan terimi yoktur. Ama $F^m$, $P(0, r)$'yi $\Omega$'nın içine gönderir. Demek ki @eq:hsev-estimate, bütün $m$'ler için $m \lvert c_\nu \rvert \le R / r^\nu$ verir. Dolayısıyla böyle her $\nu$ için $c_\nu = 0$ ve $F_k = 0$'dır; bu, $k$'nin seçimiyle çelişir.
:::

Bütün $z \in \Omega$ ve bütün gerçek $\theta$'lar için $e^{i\theta} z \in \Omega$ ise bir $\Omega \subseteq \mathbb{C}^n$ bölgesine **çembersel simetrik bölge** (circular domain) denir. 0 merkezli yuvarlar ve polidiskler çembersel simetriktir.

::: corollary cor:hsev-circular (Çembersel simetrik bölgelerin dönüşümleri) {lean="none: not in Mathlib"}
$\Omega, D \subset \mathbb{C}^n$, 0'ı içeren sınırlı çembersel simetrik bölgeler ve $F \colon \Omega \to D$, $F(0) = 0$ ile biholomorf olsun. O zaman bütün $z \in \Omega$ için $F(z) = F'(0) z$'dir.
:::

::: proof
$\theta$'yı sabitleyin ve $G(z) = F^{-1}\bigl( e^{-i\theta} F(e^{i\theta} z) \bigr)$ koyun. Bu, $G(0) = 0$ ve $G'(0) = F'(0)^{-1} e^{-i\theta} F'(0) e^{i\theta} = I$ olan, $\Omega$'dan $\Omega$'ya holomorf bir dönüşümdür. @thm:hsev-cartan gereğince $G(z) = z$'dir, dolayısıyla bütün $\theta$'lar için $F(e^{i\theta} z) = e^{i\theta} F(z)$'dir. @thm:hsev-taylor gereğince iki yanın 0'daki serilerinin katsayıları aynıdır. Demek ki $F$'nin her bileşeni için, bütün $\theta$'larda, $e^{i \lvert \nu \rvert \theta} c_\nu = e^{i\theta} c_\nu$ elde ederiz. Dolayısıyla $\lvert \nu \rvert \ne 1$ ise $c_\nu = 0$'dır ve $F$, 0 yakınında doğrusaldır. @thm:hsev-identity gereğince $\Omega$ üzerinde doğrusaldır.
:::

## Otomorfizmalar

$a \in B_n$, $a \ne 0$ için $P_a z = \frac{\langle z, a \rangle}{\lvert a \rvert^2} a$, $a$'nın doğrusu üzerine ortogonal izdüşüm olsun; $Q_a z = z - P_a z$ ve $s_a = \sqrt{1 - \lvert a \rvert^2}$ olsun. Şunu koyun:
$$ \varphi_a(z) = \frac{a - P_a z - s_a Q_a z}{1 - \langle z, a \rangle} , \qquad \varphi_0(z) = -z . $$ {#eq:hsev-phi}

::: proposition prop:hsev-automorphisms (Bir noktayı 0'a taşıyan otomorfizmalar) {lean="none: not in Mathlib"}
1. Her $a \in B_n$ için $\varphi_a$ dönüşümü, $\varphi_a(a) = 0$, $\varphi_a(0) = a$ ve $\varphi_a \circ \varphi_a = \mathrm{id}$ olan, $B_n$'nin bir otomorfizmasıdır. $z \in B_n$ için
$$ 1 - \lvert \varphi_a(z) \rvert^2 = \frac{(1 - \lvert a \rvert^2)(1 - \lvert z \rvert^2)}{\lvert 1 - \langle z, a \rangle \rvert^2} . $$ {#eq:hsev-phi-norm}
2. Her $a \in \Delta^n$ için $\psi_a(z) = \Bigl( \frac{a_1 - z_1}{1 - \bar a_1 z_1} , \ldots, \frac{a_n - z_n}{1 - \bar a_n z_n} \Bigr)$ dönüşümü, $\psi_a(a) = 0$ ve $\psi_a \circ \psi_a = \mathrm{id}$ olan, $\Delta^n$'nin bir otomorfizmasıdır.
:::

::: proof
*Madde 1.* $a = 0$ durumu formülden çıkar, dolayısıyla $a \ne 0$ olsun. $z \in B_n$ için @thm:cip-cauchy-schwarz gereğince $\lvert \langle z, a \rangle \rvert \le \lvert z \rvert \lvert a \rvert < 1$'dir, dolayısıyla $\varphi_a$, $B_n$ üzerinde holomorftur. $t = \langle z, a \rangle$ ve $c = 1 - t$ yazın. $a - P_a z = (1 - t / \lvert a \rvert^2) a$ vektörü $Q_a z$'ye diktir ve $\lvert Q_a z \rvert^2 = \lvert z \rvert^2 - \lvert t \rvert^2 / \lvert a \rvert^2$'dir. Demek ki @eq:hsev-phi içindeki $N$ payı şunu sağlar:
$$ \lvert N \rvert^2 = \lvert a \rvert^2 - 2 \operatorname{Re} t + \frac{\lvert t \rvert^2}{\lvert a \rvert^2} + (1 - \lvert a \rvert^2) \Bigl( \lvert z \rvert^2 - \frac{\lvert t \rvert^2}{\lvert a \rvert^2} \Bigr) = \lvert a \rvert^2 - 2 \operatorname{Re} t + \lvert t \rvert^2 + (1 - \lvert a \rvert^2) \lvert z \rvert^2 . $$
Bunu $\lvert c \rvert^2 = 1 - 2 \operatorname{Re} t + \lvert t \rvert^2$'den çıkarın. Sonuç $(1 - \lvert a \rvert^2)(1 - \lvert z \rvert^2)$'dir ve bu @eq:hsev-phi-norm eşitliğidir. Bu ifade pozitiftir, dolayısıyla $\varphi_a$, $B_n$'yi $B_n$'nin içine gönderir.

Şimdi $y = \varphi_a(z)$ olsun. O zaman $P_a y = (a - P_a z) / c$ ve $Q_a y = -s_a Q_a z / c$'dir. $t a = \lvert a \rvert^2 P_a z$ olduğundan
$$ 1 - \langle y, a \rangle = \frac{c - \lvert a \rvert^2 + t}{c} = \frac{s_a^2}{c} , \qquad a - P_a y = \frac{c a - a + P_a z}{c} = \frac{s_a^2}{c} P_a z , \qquad - s_a Q_a y = \frac{s_a^2}{c} Q_a z . $$
Demek ki $\varphi_a(y) = P_a z + Q_a z = z$'dir. Dolayısıyla $\varphi_a$ kendi kendisinin tersidir. $a$'daki ve 0'daki değerler formülden çıkar.

*Madde 2.* Her bileşen, N5'te geçen, $\Delta$'nın kendi kendisinin tersi olan otomorfizmasıdır, @thm:conf-disc-automorphisms.
:::

::: example ex:hsev-phi (Koordinatlarla bir otomorfizma)
$n = 2$ ve $a = (\frac12, 0)$ olsun. O zaman $P_a(z, w) = (z, 0)$, $Q_a(z, w) = (0, w)$, $s_a = \frac{\sqrt3}{2}$ ve
$$ \varphi_a(z, w) = \Bigl( \frac{1 - 2z}{2 - z} , \; \frac{-\sqrt3 \, w}{2 - z} \Bigr) . $$
$(0, \frac12)$ noktası $(\frac12, -\frac{\sqrt3}{4})$'e gider. Burada $1 - \lvert \varphi_a \rvert^2 = 1 - \frac14 - \frac{3}{16} = \frac{9}{16}$'dır. @eq:hsev-phi-norm eşitliğinin sağ yanı da $\frac34 \cdot \frac34 = \frac{9}{16}$'dır.
:::

## Poincaré teoremi

::: theorem thm:hsev-poincare (Poincaré) {lean="none: not in Mathlib"}
$n \ge 2$ için $B_n$ birim yuvarı ve $\Delta^n$ birim polidiski biholomorf değildir.
:::

::: proof
Biholomorf bir dönüşümü doğrusal hâle getiririz. Sonra sınırları karşılaştırırız.

$F \colon \Delta^n \to B_n$'nin biholomorf olduğunu varsayın ve $b = F(0)$ olsun. O zaman $\varphi_b \circ F$, $\Delta^n$'den $B_n$ üzerine biholomorftur ve 0'ı 0'a gönderir. @cor:hsev-circular gereğince bu dönüşüm, tersinir bir $L$ doğrusal dönüşümünün kısıtlamasıdır ve $L(\Delta^n) = B_n$'dir. $\mathbb{C}^n$'yi kendi üzerine gönderen bir dönüşüm olarak $L$ bir homeomorfizmadır. Demek ki $\Delta^n$'nin kapanışını $B_n$'nin kapanışı üzerine, sınırı da sınır üzerine gönderir.

$\lvert \tau \rvert \le 1$ için $(1, \tau, 0, \ldots, 0)$ noktası $\Delta^n$'nin sınırındadır. $u = L e_1$ ve $v = L e_2$ koyun. O zaman bütün bu $\tau$'lar için $\lvert u + \tau v \rvert = 1$'dir. $\tau = 0$, $1$ ve $-1$ alın:
$$ 1 = \tfrac12 \bigl( \lvert u + v \rvert^2 + \lvert u - v \rvert^2 \bigr) = \lvert u \rvert^2 + \lvert v \rvert^2 = 1 + \lvert v \rvert^2 . $$
Demek ki $L e_2 = 0$'dır ve $L$ tersinir değildir. Bu bir çelişkidir.
:::

İspat, bölgeleri neyin ayırdığını gösterir. Bidiskin sınırı $\{ (e^{i\alpha}, \tau) : \lvert \tau \rvert < 1 \}$ düz disklerini içerir. Yuvar kesin dışbükeydir, dolayısıyla sınırı hiçbir doğru parçası ve bir karmaşık doğrunun hiçbir diskini içermez. Bkz. @fig:hsev-boundary.

::: figure fig:hsev-boundary {fig=n15-hsev-boundary width=0.95 panels=2}
Solda: $\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde bidiskin sınırı. Sağdaki kalın kenar, $z = e^{i\alpha}$, $\lvert w \rvert < 1$ düz disklerini temsil eder. Sağda: yuvarın sınırının düz parçası yoktur.
:::

Demek ki $n \ge 2$ için bütün durumlara yeten bir model bölge yoktur. Bölüm 11, sınırlı bölgelerin her biholomorf dönüşümünün koruduğu bir metrik bulur.

::: check chk:hsev-ball
1. @thm:hsev-cartan ispatı, $\Omega$'nın sınırlı olduğunu nerede kullanır?
2. $\{ (z, w) : \lvert z + 1 \rvert < 2, \lvert w \rvert < 1 \}$ çembersel simetrik bir bölge midir? $\mathbb{C}$ içindeki $\{ 1 < \lvert z \rvert < 2 \}$ öyle midir?
3. $B_2$'nin, $(0, \frac12)$'yi $(\frac12, 0)$'a taşıyan bir otomorfizmasını bulun.
4. @thm:hsev-poincare ispatının hangi adımı $n = 1$ için geçersizdir?
:::
