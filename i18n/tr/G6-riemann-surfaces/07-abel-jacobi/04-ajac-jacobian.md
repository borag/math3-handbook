---
title: "Jacobi varyetesi"
source: content/G6-riemann-surfaces/07-abel-jacobi/04-ajac-jacobian.md
source_hash: "b598b2c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım periyot vektörlerinin bir kafes oluşturduğunu gösterir ve yüzeyi $\mathbb{C}^g$'nin bu kafese göre bölüm grubuna gönderir.

## Periyot kafesi

$X$, cinsi $g$ olan kompakt bir Riemann yüzeyi ve $\omega_1, \dots, \omega_g$, $\Omega(X)$'in bir tabanı olsun. Bir $c \in H_1(X, \mathbb{Z})$ sınıfı için $\Pi(c) = \big( \int_c \omega_1, \dots, \int_c \omega_g \big) \in \mathbb{C}^g$ olsun. $\Lambda = \{ \Pi(c) : c \in H_1(X, \mathbb{Z}) \}$ kümesi $\mathbb{C}^g$'nin bir alt grubudur. $\mathbb{C}^g$'de bir *kafes*, $v_1, \dots, v_{2g}$'nin $\mathbb{R}$ üzerinde doğrusal bağımsız olduğu bir $\mathbb{Z} v_1 + \dots + \mathbb{Z} v_{2g}$ alt grubudur.

::: theorem thm:ajac-lattice (Periyot kafesi) {lean="none: the proof uses the period matrix and the bilinear relations of Riemann, which Mathlib does not have"}
$\Lambda$ kümesi $\mathbb{C}^g$'de bir kafestir ve $\Pi \colon H_1(X, \mathbb{Z}) \to \Lambda$ bir izomorfizmadır. $\omega_1, \dots, \omega_g$, periyot matrisi $Z$ olan bir kanonik homoloji tabanının normalleştirilmiş tabanı ise $\Lambda = \mathbb{Z}^g + Z \mathbb{Z}^g$'dir.
:::

::: proof
$c_1, \dots, c_{2g}$, $H_1(X, \mathbb{Z})$'nin bir tabanı olsun. $\Pi(c_i)$ vektörleri $\Lambda$'yı üretir. $r_i \in \mathbb{R}$ ile $\sum_i r_i \Pi(c_i) = 0$ olduğunu varsayın. O zaman bütün $\omega \in \Omega(X)$ için $\sum_i r_i \int_{c_i} \omega = 0$'dır. $r_i$'ler gerçektir, dolayısıyla aynısı $\bar\omega$ için ve böylece $\alpha, \beta \in \Omega(X)$ olan her $\alpha + \bar\beta$ toplamı için de geçerlidir. @thm:hodg-dimension teoreminin 3. maddesi gereğince, bütün $i$'ler için $\int_{c_i} (\alpha + \bar\beta) = r_i$ olan böyle bir toplam vardır. Demek ki $\sum_i r_i^2 = 0$'dır ve bütün $r_i$'ler $0$'dır.

Normalleştirilmiş tabanda $\Pi(a_k) = (\delta_{k1}, \dots, \delta_{kg})$ bir birim vektördür ve $\Pi(b_k) = (Z_{k1}, \dots, Z_{kg})$, $Z$'nin $k$. satırıdır. @prop:ajac-symmetric gereğince bu aynı zamanda $k$. sütundur.
:::

## Jacobi varyetesi ve ona giden dönüşüm

::: definition def:ajac-jacobian (Jacobi varyetesi) {lean="none: the definition uses the lattice of the periods of holomorphic differentials, which Mathlib does not have"}
Kompakt bir $X$ Riemann yüzeyi için **kompakt Riemann yüzeyinin Jacobi varyetesi** (Jacobian of a compact Riemann surface), $\operatorname{Jac} X = \mathbb{C}^g / \Lambda$ bölüm grubudur. Buna $X$'in Jacobi varyetesi (Jacobian variety) de denir.
:::

Gerçek bir Lie grubu olarak $\operatorname{Jac} X \cong \mathbb{R}^{2g}/\mathbb{Z}^{2g}$ kompakt ve bağlantılıdır. $\mathbb{C}^g$'deki küçük yuvarlar $\operatorname{Jac} X$'e birebir olarak gider ve ters dönüşümleri, geçiş dönüşümleri $\Lambda$'nın elemanlarıyla ötelemeler olan haritalardır. Demek ki $\operatorname{Jac} X$, boyutu $g$ olan karmaşık bir manifolddur ve grup işlemleri holomorftur. $\mathbb{C}^g \to \operatorname{Jac} X$ bölüm dönüşümü bir örtü dönüşümüdür. $\Omega(X)$'in başka bir tabanı $\mathbb{C}^g$'yi, eski kafesi yenisine götüren tersinir bir doğrusal dönüşümle değiştirir, dolayısıyla iki taban için Jacobi varyeteleri karmaşık Lie grupları olarak izomorftur. $g = 0$ için Jacobi varyetesi tek bir noktadır.

::: definition def:ajac-abel-jacobi (Abel-Jacobi dönüşümü) {lean="none: the definition integrates holomorphic differentials along paths on the surface, and Mathlib has no differential forms on a manifold"}
$p_0 \in X$ olsun. Bir $X$ yüzeyi için, $p_0$ başlangıç noktalı **Riemann yüzeyinin Abel-Jacobi dönüşümü** (Abel-Jacobi map of a Riemann surface)
$$ A \colon X \to \operatorname{Jac} X , \qquad A(p) = \Big( \int_{p_0}^p \omega_1 , \dots , \int_{p_0}^p \omega_g \Big) \bmod \Lambda , $$ {#eq:ajac-abel-jacobi}
dönüşümüdür; burada $g$ integralin hepsi aynı yolu kullanır. $X$ üzerindeki bir $D = \sum_p n_p \, p$ böleni için $A(D) = \sum_p n_p A(p)$ olsun.
:::

$A(p)$ değeri yola bağlı değildir, çünkü $p_0$'dan $p$'ye iki yolun farkı, vektörü $\Lambda$'da olan kapalı bir yoldur. $D \mapsto A(D)$ dönüşümü bir $\operatorname{Div}(X) \to \operatorname{Jac} X$ homomorfizmasıdır. $p_0$'ın yerine $p_1$'i koyarsak $A(p)$, $-A(p_1)$ sabiti kadar, $A(D)$ ise $- \deg(D) \, A(p_1)$ kadar değişir. Demek ki derecesi $0$ olan bölenler üzerinde $A$ dönüşümü başlangıç noktasına bağlı değildir.

$D$'nin derecesi $0$ ise, tekrarlanabilen noktalarla $D = \sum_k (p_k - q_k)$ yazabilir ve $q_k$'den $p_k$'ye $\gamma_k$ yolları seçebiliriz. O zaman
$$ A(D) = \sum_k \Pi(\gamma_k) \bmod \Lambda , \qquad \Pi(\gamma) = \Big( \int_\gamma \omega_1, \dots, \int_\gamma \omega_g \Big) . $$ {#eq:ajac-chain}

$p$ çevresindeki bir disk üzerinde bir $z$ haritasında $\omega_j = h_j(z) \, dz$ olsun ve $H_j$, $h_j$'nin bir ilkeli olsun. Orada $A$, $\Lambda$ modülünde, $z \mapsto (H_1(z), \dots, H_g(z))$ dönüşümü artı bir sabittir. Demek ki $A$ holomorftur ve $p$'deki türevi şu vektördür:
$$ \big( h_1(p), \dots, h_g(p) \big) . $$ {#eq:ajac-derivative}
$g \geq 1$ ise $p$'de $0$ olmayan bir holomorf diferansiyel vardır (@prop:rroc-canonical), dolayısıyla bu vektör $0$ değildir. Bir Riemann yüzeyinden karmaşık bir manifolda giden holomorf bir dönüşüme, türevi hiçbir yerde $0$ değilse *daldırma* denir. Demek ki $g \geq 1$ için Abel-Jacobi dönüşümü bir daldırmadır.

::: proposition prop:ajac-torus-period (Simit) {lean="none: the statement uses a canonical homology basis and the Abel-Jacobi map, which Mathlib does not have"}
$\operatorname{Im} \tau > 0$ olsun, $X = \mathbb{C}/(\mathbb{Z} + \tau\mathbb{Z})$ olsun ve $a$ ile $b$, $0 \leq t \leq 1$ olan $t \mapsto [t]$ ve $t \mapsto [t\tau]$ yollarının sınıfları olsun. O zaman $a, b$ bir kanonik homoloji tabanıdır, $dz$, $\Omega(X)$'in normalleştirilmiş tabanıdır ve $Z = (\tau)$'dur. $X$'in Jacobi varyetesi $X$'tir ve $A(p) = p - p_0$'dır.
:::

::: proof
$s, t \in \mathbb{R}$ ile $z = s + t \tau$ yazın. $ds$ ve $dt$ formları $X$ üzerinde kapalıdır ve $\operatorname{Im} \tau > 0$ olduğundan $\int_X ds \wedge dt = 1$'dir. $\eta_a = - dt$ ve $\eta_b = ds$ için $\int_X \eta_a \wedge ds = 1 = \int_a ds$ ve $\int_X \eta_a \wedge dt = 0 = \int_a dt$'dir ve aynı biçimde $\theta = ds, dt$ için $\int_X \eta_b \wedge \theta = \int_b \theta$'dır. Her kapalı form $ds$, $dt$ ve tam bir formun bir bileşimidir, dolayısıyla bunlar @eq:ajac-dual-form içindeki formlardır. Buradan $a \cdot b = \int_a \eta_b = \int_a ds = 1$ çıkar. @prop:ajac-intersection önermesinin 2. maddesi gereğince $a, b$ bir tabandır ve kanoniktir. Şimdi $\int_a dz = 1$ ve $\int_b dz = \tau$'dur. Periyotların kafesi $\mathbb{Z} + \tau\mathbb{Z}$'dir ve son ifade @eq:ajac-torus-map eşitliğidir.
:::

@fig:ajac-lattice, cins $1$'deki kafesi ve $\mathbb{C}^2$'de iki simidin çarpımının kafesini gösterir. $\mathbb{C}^g$'deki hangi kafeslerin yüzeylerin periyot kafesleri olduğunu burada incelemiyoruz.

::: figure fig:ajac-lattice {fig=g6-ajac-lattice width=0.95}
Periyot kafesleri. (a) $\mathbb{C}$'de bir simidin $\mathbb{Z} + \tau\mathbb{Z}$ kafesi. (b) Köşegen elemanları $\tau_1, \tau_2$ olan $Z$ köşegen matrisi için, $\mathbb{C}^2$'deki $\mathbb{Z}^2 + Z\mathbb{Z}^2$ kafesinin bir noktası, biri $\mathbb{Z} + \tau_1\mathbb{Z}$'den, biri $\mathbb{Z} + \tau_2\mathbb{Z}$'den olan bir nokta ikilisidir (çember içine alınmış).
:::

::: example ex:ajac-two-torsion (Mertebesi 2 olan noktalar)
$X$, başlangıç noktası $p_0 = \infty$ olan $y^2 = x^5 - 1$ yüzeyi olsun ve $\sigma(x, y) = (x, -y)$ olsun. $\sigma^* \omega_j = - \omega_j$ ve $\sigma(\infty) = \infty$ olduğundan $A(\sigma(p)) = - A(p)$'dir. Bir $w_k = (\zeta^k, 0)$ dallanma noktası $\sigma$ altında sabittir, dolayısıyla $\operatorname{Jac} X$'te $2 A(w_k) = 0$'dır. @ex:ajac-half-periods gereğince $A(w_1) - A(w_0)$, kafesin bir $\Pi(\pm c_1)$ vektörünün yarısının sınıfıdır. $c_1$, $H_1(X, \mathbb{Z})$'nin bir tabanının elemanı olduğundan, vektörünün yarısı $\Lambda$'da değildir ve $A(w_1) \neq A(w_0)$'dır.
:::

::: check chk:ajac-jacobian
1. @thm:ajac-lattice teoreminin ispatı, $r_i$ katsayılarının gerçek olduğunu nerede kullanır?
2. $X$'in cinsi $g \geq 1$ olsun. Kaç $x \in \operatorname{Jac} X$ noktası için $2x = 0$'dır?
3. Cinsi $1$ olan bir yüzey üzerinde $D = p + q$ olsun. Başlangıç noktası $p_0$'dan $p_1$'e değişirse $A(D)$ nasıl değişir?
:::
