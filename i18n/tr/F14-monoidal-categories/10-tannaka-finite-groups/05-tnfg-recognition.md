---
title: Hangi kategoriler ortaya çıkar
source: content/F14-monoidal-categories/10-tannaka-finite-groups/05-tnfg-recognition.md
source_hash: "030db260"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\Gamma$ sonlu bir grup, $\mathcal{C}$ de sonlu boyutlu $\Gamma$-dereceli $V = \bigoplus_{a \in \Gamma} V_a$ uzaylarının kategorisi olsun. $\omega$ derecelenmeyi unutsun. $\mathcal{C}$ bir grubun temsillerinin kategorisi midir?

$\omega$'nın doğal bir endomorfizması, @sec:tnfg-opening kısmındaki gibi, her $V_a$'yı bir $\theta(a)$ sayısıyla çarpar. Demek ki $\operatorname{End}(\omega) = K^\Gamma$'dır. $V_a \otimes W_b$ parçasının derecesi $ab$'dir, dolayısıyla $\theta$ orada $\theta(ab)$ ile etki eder. Bu, $K^\Gamma$ Hopf cebirinin koçarpımıdır (@ex:hpfm-bialgebras) ve $\mathcal{C}$ onun modüllerinin kategorisidir. $\Gamma$ bir Abel grubu değilse $V \otimes W$ ve $W \otimes V$ izomorf olmayabilir ve $\mathcal{C}$ hiçbir $G$ için $\operatorname{Rep}_K(G)$'ye monoidal olarak denk değildir.

Genel olarak kategorinin ve $\omega$'nın özellikleri $\operatorname{End}(\omega)$ cebirinin özellikleri olur (@fig:tnfg-recognition).

::: figure fig:tnfg-recognition {fig=f14-tnfg-recognition width=0.95}
Kategoriden Hopf cebirine ve geriye. Her satırda $\mathcal{C}$ ve $\omega$ üzerinde bir yapı ve ona karşılık gelen, $H = \operatorname{End}(\omega)$ üzerindeki yapı vardır.
:::

::: theorem thm:tnfg-recognition (Bir Hopf cebirinin geri kurulması)
$K$ bir cisim ve $\mathcal{C}$, $K$ üzerinde, bir projektif üreteci olan doğrusal monoidal bir Abel kategorisi olsun. Her nesnenin bir sol duali olsun ve bütün $\operatorname{Hom}(X, Y)$ uzaylarının boyutu sonlu olsun. $(\omega, \varphi, \varphi_0) \colon \mathcal{C} \to \mathsf{Vect}_K$; $K$-doğrusal, iki yandan tam ve sadık olan güçlü bir monoidal funktör olsun. O zaman $H = \operatorname{End}(\omega)$, şu eşitliklerle sonlu boyutlu bir Hopf cebiridir:
$$ \theta_{X \otimes Y} \circ \varphi_{X, Y} = \varphi_{X, Y} \circ \sum (\theta_1)_X \otimes (\theta_2)_Y , \qquad \theta_I \circ \varphi_0 = \varepsilon(\theta) \, \varphi_0 , $$ {#eq:tnfg-coproduct}
burada $\Delta(\theta) = \sum \theta_1 \otimes \theta_2$'dir. $\theta$'nın $\theta_X$ ile etki ettiği ve yapısı $(\varphi, \varphi_0)$ olan $X \mapsto \omega(X)$ funktörü bir $\mathcal{C} \to \mathsf{mod}_H$ monoidal denkliğidir.
:::

Tersine, sonlu boyutlu bir $H$ Hopf cebiri için $\mathsf{mod}_H$ kategorisi, unutkan funktörle birlikte, bütün koşulları sağlar (@thm:rphf-bialgebra, @prop:rphf-dual) ve @cor:tnfg-end-algebra gereğince $\operatorname{End}(\omega) = H$ olur.

İspat için önce $\omega$'yı temsil eden bir nesne buluruz.

::: lemma lem:tnfg-representable (Modüller üzerinde soldan tam funktörler)
$A$, $K$ üzerinde sonlu boyutlu bir cebir, $F$ de $\mathsf{mod}_A$'dan sonlu boyutlu uzaylara giden, $K$-doğrusal, soldan tam bir funktör olsun. O zaman $\mathsf{mod}_A$'da bir $Q$ modülü ve $M$'ye göre doğal bir $F(M) \cong \operatorname{Hom}_A(Q, M)$ izomorfizması vardır.
:::

::: proof
$A^*$ dual uzayı $(af)(x) = f(xa)$ ile bir sol $A$-modülüdür. $\xi \in M^*$ için $c_\xi(m)(x) = \xi(xm)$ olan $c_\xi \colon M \to A^*$ dönüşümü, @eq:tnfg-coefficient içindeki gibi, bir modül dönüşümüdür ve $A^*$ üzerindeki $\operatorname{ev}_1(f) = f(1)$ formu için $c_{\operatorname{ev}_1} = 1$'dir. $\rho_a(f)(x) = f(ax)$ olan $\rho_a \colon A^* \to A^*$ dönüşümleri modül dönüşümleridir ve $\rho_b \rho_a = \rho_{ab}$ olur. Demek ki $Q = F(A^*)^*$, $(aq)(y) = q(F(\rho_a) y)$ ile bir sol $A$-modülüdür. $y \in F(M)$ ve $q \in Q$ için $\Phi_M(y)(q) \in M$, bütün $\xi \in M^*$ için $\xi(\Phi_M(y)(q)) = q(F(c_\xi) y)$ olan vektör olsun. Bu vektör vardır, çünkü sağ yan $\xi$'ye göre doğrusaldır.

*$\Phi_M(y)$ bir modül dönüşümüdür.* $\xi a \colon m \mapsto \xi(am)$ formu için $c_{\xi a} = \rho_a \circ c_\xi$ olur. Demek ki $\xi(a \, \Phi_M(y)(q)) = q(F(\rho_a) F(c_\xi) y) = \xi(\Phi_M(y)(aq))$ olur.

*$\Phi$ doğaldır*, çünkü her $f$ modül dönüşümü için $c_\zeta \circ f = c_{\zeta \circ f}$'dir.

*$\Phi_M$, $M = A^*$ için birebir örtendir.* Bir $f \colon Q \to A^*$ modül dönüşümü, $\xi = \operatorname{ev}_1 \circ f$ için $c_\xi$'dir, dolayısıyla $f \mapsto \operatorname{ev}_1 \circ f$ bir $\operatorname{Hom}_A(Q, A^*) \cong Q^*$ izomorfizmasıdır. $\Phi(y)$'yi $q \mapsto q(y)$'ye gönderir. Demek ki $\Phi$, $F(A^*)$'ın bidualiyle olan izomorfizmasına dönüşür. Toplamsallık gereğince $\Phi_M$, $M = (A^*)^n$ için de birebir örtendir.

*Bütün $M$'ler.* $M^*$'ın bir tabanı için $c_\xi$ dönüşümleri $M$'yi bir $(A^*)^m$'nin içine gömer. Aynısını koçekirdek için yapar ve bir $0 \to M \to (A^*)^m \to (A^*)^n$ tam dizisi elde ederiz. $F$ ve $\operatorname{Hom}_A(Q, -)$ soldan tam olduğundan $F(M)$ ve $\operatorname{Hom}_A(Q, M)$, $\Phi$'nin özdeşleştirdiği iki dönüşümün çekirdekleridir.
:::

*@thm:tnfg-recognition ispatı.* @prop:rgpv-functor-dual ve @thm:rgpv-dualizable-modules gereğince her $\omega(X)$'in boyutu sonludur.

*Adım 1: $\omega$ temsil edilir.* @lem:rgpv-generator gereğince sonlu boyutlu bir $A$ cebiri için bir $E \colon \mathsf{mod}_A \to \mathcal{C}$ denkliği vardır. @lem:tnfg-representable gereğince bir $Q$ için $\omega \circ E \cong \operatorname{Hom}_A(Q, -)$ olur. $P = E(Q)$ olsun. O zaman $\omega \cong \operatorname{Hom}(P, -)$ olur. $\omega$ iki yandan tam ve sadık olduğundan $P$ bir projektif üreteçtir.

*Adım 2: $H$ cebiri.* @lem:rgpv-generator lemmasını $P$'ye uygularız: $\operatorname{Hom}(P, -)$ funktörü, $\mathcal{C}$'den $\operatorname{End}(P)^{\mathrm{op}}$ üzerindeki sonlu boyutlu sol modüllere bir denkliktir. @thm:yon-lemma gereğince $\operatorname{Hom}(P, -)$'nin her doğal endomorfizması bir tek $b \in \operatorname{End}(P)$ için $f \mapsto f \circ b$'dir. Önce $b'$, sonra $b$, $f \circ b' \circ b$ verir, dolayısıyla bu $\operatorname{End}(P)^{\mathrm{op}}$ cebiridir. Buna göre $H \cong \operatorname{End}(P)^{\mathrm{op}}$'tur ve $X \mapsto \omega(X)$ bir $\hat{\omega} \colon \mathcal{C} \to \mathsf{mod}_H$ denkliğidir.

*Adım 3: koçarpım.* $\hat{\omega}$ denkliği ve @lem:tnfg-two-variables gereğince $\omega(X_1) \otimes \dots \otimes \omega(X_n)$'nin bütün $X_i$'lere göre doğal olan endomorfizmaları $H^{\otimes n}$'nin elemanlarıdır. $\varphi_{X, Y}^{-1} \circ \theta_{X \otimes Y} \circ \varphi_{X, Y}$ dönüşümleri $X$ ve $Y$'ye göre doğaldır. Demek ki $H \otimes H$'nin bir tek $\Delta(\theta)$ elemanının etkisidirler. @eq:tnfg-coproduct içindeki ikinci eşitlik $\varepsilon(\theta)$'yı tanımlar. Bileşkeler bileşkelere gider, dolayısıyla $\Delta$ ve $\varepsilon$ cebir homomorfizmalarıdır.

$\varphi_3 = \varphi_{X \otimes Y, Z} \circ (\varphi_{X, Y} \otimes 1)$ olsun. O zaman $(\Delta \otimes 1) \Delta(\theta)$, $\omega(X) \otimes \omega(Y) \otimes \omega(Z)$ üzerinde $\varphi_3^{-1} \circ \theta_{(X \otimes Y) \otimes Z} \circ \varphi_3$ olarak, $(1 \otimes \Delta) \Delta(\theta)$ ise öbür parantezle aynı biçimde etki eder. @eq:mnct-lax-assoc ve $\theta$'nın birleştirici için doğallığı gereğince ikisi eşittir, dolayısıyla $\Delta$ kobirleşmelidir.

Kobirim için $w = \varphi_0(1)$ olsun ve $X = I$ ile @eq:tnfg-coproduct eşitliğini $w \otimes y$'ye uygulayın. @eq:mnct-lax-unit gereğince $\varphi_{I, Y}(w \otimes -)$ dönüşümü $\omega(\lambda_Y)$'nin tersidir. Demek ki $\varphi_{I, Y}(w \otimes \theta_Y y) = \varphi_{I, Y}(w \otimes \sum \varepsilon(\theta_1) \theta_2 y)$, dolayısıyla $\theta = \sum \varepsilon(\theta_1) \theta_2$ elde ederiz. Öbür yasa $Y = I$ ile çıkar. Demek ki $H$ bir bicebirdir. @eq:tnfg-coproduct gereğince $\varphi$ ve $\varphi_0$ dönüşümleri @eq:rphf-tensor-action etkisi için $H$-modül dönüşümleridir. Demek ki $\hat{\omega}$ güçlü bir monoidal funktör ve bir denkliktir; @thm:mnct-equivalence gereğince kuazi tersi de monoidaldir.

*Adım 4: antipot.* @prop:rgpv-functor-dual gereğince $\omega(X^*)$ uzayı $\omega(X)$'in bir sol dualidir. $\operatorname{ev} \colon \omega(X^*) \otimes \omega(X) \to K$ ve $\operatorname{coev}$ dönüşümleri $\varphi$'nin, $\varphi_0$'ın ve $\mathcal{C}$'nin morfizmalarının görüntülerinin bileşkeleridir, dolayısıyla $H$-modül dönüşümleridir. $\theta \in H$ için $S(\theta)_X$'i şöyle tanımlayın:
$$ \operatorname{ev}(\theta_{X^*} f \otimes v) = \operatorname{ev}(f \otimes S(\theta)_X v) . $$ {#eq:tnfg-antipode}
Bu aile doğaldır: $j \colon X \to Y$ için @eq:rgpv-slide gereğince $j^*$ eşi $\operatorname{ev}(\omega(j^*) f \otimes v) = \operatorname{ev}(f \otimes \omega(j) v)$ eşitliğini sağlar ve $\theta$, $\omega(j^*)$ ile değişmelidir. Demek ki hem $\operatorname{ev}(f \otimes S(\theta)_Y \omega(j) v)$ hem $\operatorname{ev}(f \otimes \omega(j) S(\theta)_X v)$, $\operatorname{ev}(\omega(j^*) \theta_{Y^*} f \otimes v)$'ye eşittir. Buna göre $S(\theta) \in H$ olur.

$\operatorname{ev}$ bir $H$-modül dönüşümü olduğundan $\varepsilon(\theta) \operatorname{ev}(f \otimes v) = \sum \operatorname{ev}(\theta_1 f \otimes \theta_2 v) = \sum \operatorname{ev}(f \otimes S(\theta_1) \theta_2 v)$ olur. Demek ki $\sum S(\theta_1) \theta_2 = \varepsilon(\theta) 1$'dir. Şimdi $\operatorname{coev}(1) = \sum_i e_i \otimes e^i$ olsun. O zaman bütün $v$ için $\sum_i e_i \operatorname{ev}(e^i \otimes v) = v$ olur. $\operatorname{coev}$ bir $H$-modül dönüşümü olduğundan $\sum \sum_i \theta_1 e_i \otimes \theta_2 e^i = \varepsilon(\theta) \sum_i e_i \otimes e^i$ olur. İkinci çarpanların $v$ üzerindeki değerlerini alırız. @eq:tnfg-antipode gereğince sol yan $\sum \sum_i \theta_1 e_i \operatorname{ev}(e^i \otimes S(\theta_2) v) = \sum \theta_1 S(\theta_2) v$ olur, sağ yan ise $\varepsilon(\theta) v$'dir. Demek ki $S$, @eq:hpfm-antipode eşitliğini sağlar ve $H$ bir Hopf cebiridir.

## Simetrik kategoriler ve gruplar

$\mathcal{C}$'nin ayrıca bir $\sigma$ simetrisi olsun ve $\omega$, uzayların $\tau(v \otimes w) = w \otimes v$ takasıyla, onu korusun:
$$ \omega(\sigma_{X, Y}) \circ \varphi_{X, Y} = \varphi_{Y, X} \circ \tau . $$ {#eq:tnfg-symmetric}
Bu, örgülü bir funktörün koşuludur (@def:brcr-braided-functor). $\theta$, $\sigma_{X, Y}$ için doğal olduğundan takas, $\Delta(\theta)$'nın etkisiyle değişmelidir. Demek ki $\Delta(\theta) = \tau \Delta(\theta)$'dır ve $H$ kodeğişmelidir. Kodeğişmeli bir Hopf cebiri bir grup cebiri midir?

::: lemma lem:tnfg-primitive (İlkel eleman yoktur)
Karakteristiği 0 olan bir cisim üzerinde sonlu boyutlu bir $H$ bicebirinin $0$ dışında [[primitive-element-of-a-coalgebra|ilkel elemanı]] yoktur.
:::

::: proof
$x \neq 0$ ilkel olsun. Kobirim yasası $x = \varepsilon(x) 1 + x$ verir, dolayısıyla $\varepsilon(x) = 0$'dır. $a_i \in K$'ler için $x^n = \sum_{i < n} a_i x^i$ olan en küçük bir $n \geq 1$ vardır. $n = 1$ ise $x = a_0 1$ olur ve $\varepsilon$, $a_0 = 0$ ve $x = 0$ verir. Buna göre $n \geq 2$'dir ve $i, j < n$ olan $x^i \otimes x^j$ elemanları doğrusal bağımsızdır. $x \otimes 1$ ve $1 \otimes x$ değişmeli olduğundan
$$ \Delta(x^n) = x^n \otimes 1 + 1 \otimes x^n + \sum_{k = 1}^{n - 1} \binom{n}{k} x^k \otimes x^{n - k} . $$
İlk iki terimde $x^n$'nin yerine $\sum a_i x^i$ koyarız. O zaman $x \otimes x^{n - 1}$'in katsayısı $n$'dir. Ama $\Delta(x^n) = \sum_{i < n} a_i \Delta(x^i)$ yalnızca $k + l < n$ olan $x^k \otimes x^l$ terimlerini içerir, dolayısıyla katsayı $0$'dır. Karakteristik 0'da bu yanlıştır.
:::

::: theorem thm:tnfg-cocommutative (Kodeğişmeli Hopf cebirleri)
$K$, karakteristiği 0 olan cebirsel kapalı bir cisim, $H$ de sonlu boyutlu, kodeğişmeli bir Hopf cebiri olsun. O zaman $H$'nin grup benzeri elemanları sonlu bir $G$ grubu oluşturur ve $H = K[G]$ olur.
:::

::: proof
$A = H^*$ duali, birimi $\varepsilon$ ve çarpımı $bb'(x) = \sum b(x_1) b'(x_2)$ olan değişmeli bir Hopf cebiridir (@thm:hpfm-dual). Bir $g \in H$ elemanı $A$ üzerinde bir doğrusal formdur. Ancak ve ancak $\Delta(g) = g \otimes g$ ve $\varepsilon(g) = 1$ ise bir cebir homomorfizmasıdır. Demek ki grup benzeri elemanların $G$ kümesi, $A \to K$ homomorfizmalarının kümesidir. $1 \in H$ elemanı $\varepsilon_A(b) = b(1)$ kobirimidir. $I$ onun çekirdeği olsun.

*Adım 1: $I = I^2$.* $D$, $A$ üzerinde $D(1) = 0$ ve $D(I^2) = 0$ olan bir doğrusal form olsun. O zaman $D(b b') = D(b) \varepsilon_A(b') + \varepsilon_A(b) D(b')$ olur, çünkü bu, $b, b' \in I$ için ve $b$ ya da $b'$ 1 ise geçerlidir. $D$, $H$'nin bir elemanı olarak $\Delta(D) = D \otimes 1 + 1 \otimes D$ eşitliğini sağlar. Demek ki @lem:tnfg-primitive gereğince $D = 0$'dır ve $I = I^2$ olur.

*Adım 2: birim elemandaki bir çarpan.* $x_1, \dots, x_n$, $I$'nın bir tabanı olsun. $I = I \cdot I$ olduğundan $a_{ij} \in I$ olmak üzere $x_i = \sum_j a_{ij} x_j$ olur. $1 - (a_{ij})$ matrisini ek matrisiyle çarpın: $1 - (a_{ij})$'nin $u$ determinantı bütün $j$ için $u x_j = 0$ eşitliğini sağlar ve $\varepsilon_A(u) = 1$'dir. $b - \varepsilon_A(b) 1 \in I$ olduğundan bütün $b \in A$ için $b u = \varepsilon_A(b) u$ elde ederiz.

*Adım 3: öteleme.* Grup benzeri elemanlar, $g^{-1} = S(g)$ ile bir grup oluşturur (@sec:hpfm-antipode). $g \in G$ için $T_g(b) = \sum b_1 g(b_2)$ dönüşümü, $\varepsilon_A \circ T_g = g$ olan bir $A \to A$ cebir homomorfizmasıdır ve tersi $T_{g^{-1}}$'dir. $u_g = T_g^{-1}(u)$ olsun. O zaman
$$ b u_g = T_g^{-1} \bigl( T_g(b) u \bigr) = g(b) u_g , \qquad g(u_g) = \varepsilon_A(u) = 1 . $$ {#eq:tnfg-points-idempotents}
Demek ki $u_g^2 = u_g$ olur. $g \neq h$ için $g(b) \neq h(b)$ olan bir $b$ seçin. O zaman $g(b) u_g u_h = b u_g u_h = h(b) u_g u_h$ olur, dolayısıyla $u_g u_h = 0$ ve $h(u_g) = h(u_g) h(u_h) = 0$'dır. Özel olarak $u_g$'ler doğrusal bağımsızdır ve $G$ sonludur.

*Adım 4: geriye bir şey kalmaz.* $e = 1 - \sum_g u_g$ olsun. Bu, her $h \in G$ için $h(e) = 1 - 1 = 0$ olan bir idempotenttir. $e \neq 0$ olduğunu varsayın. O zaman $eA$, birimi $e$ olan, sıfırdan farklı değişmeli bir cebirdir. Bir maksimal ideale göre bölümü $K$'nin sonlu bir cisim genişlemesidir, dolayısıyla $K$'dir. $b \mapsto eb$ ile kurulan $A \to eA \to K$ bileşkesi, $h(e) = 1$ olan bir $h$ homomorfizmasıdır; bu bir çelişkidir. Demek ki $\sum_g u_g = 1$'dir ve her $b \in A$ için $b = \sum_g g(b) u_g$ olur. Buna göre $\dim H = \dim A = \lvert G \rvert$ olur. $G$'nin elemanları $H$ içinde doğrusal bağımsızdır (@prop:hpfm-grouplike), dolayısıyla bir tabandır ve $H = K[G]$ olur.
:::

::: corollary cor:tnfg-finite-groups (Sonlu grupların temsil kategorileri)
$K$, karakteristiği 0 olan cebirsel kapalı bir cisim, $\mathcal{C}$ ve $\omega$ da @thm:tnfg-recognition içindeki gibi olsun. $\mathcal{C}$ simetrik ise ve $\omega$, @eq:tnfg-symmetric eşitliğini sağlıyorsa $G = \operatorname{Aut}^{\otimes}(\omega)$ sonlu bir gruptur ve $X \mapsto \omega(X)$, $\operatorname{Rep}_K(G)$ üzerindeki takas için, bir $\mathcal{C} \to \operatorname{Rep}_K(G)$ örgülü denkliğidir.
:::

::: proof
İki teorem gereğince $H = \operatorname{End}(\omega)$, grup benzeri elemanlarının $G$ grubu için $K[G]$'dir. @eq:tnfg-coproduct gereğince bunlar $\omega \Rightarrow \omega$ monoidal doğal dönüşümleridir. $G$ bir grup olduğundan tersinirdirler. Funktör, @eq:tnfg-symmetric gereğince simetriyi korur.
:::

::: example ex:tnfg-not-group (Cisimle ilgili iki koşul da gereklidir)
1. *Karakteristik $p$.* $y$ ilkel olmak üzere $H = K[y]/(y^p)$ olsun. Bu iyi tanımlıdır, çünkü $(y \otimes 1 + 1 \otimes y)^p = y^p \otimes 1 + 1 \otimes y^p = 0$'dır. Yalnızca bir grup benzeri elemanı vardır (@exr:tnfg-alpha-p), dolayısıyla bir grup cebiri değildir.
2. *Çok küçük bir cisim.* $H = \mathbb{Q}^{\mathbb{Z}/3}$ olsun. Kodeğişmelidir, çünkü $\mathbb{Z}/3$ bir Abel grubudur. Grup benzeri elemanları $\mathbb{Z}/3 \to \mathbb{Q}^\times$ homomorfizmalarıdır ve yalnızca aşikâr olanı vardır. $\mathbb{C}$ üzerinde üç tane vardır ve $\mathbb{C}^{\mathbb{Z}/3} \cong \mathbb{C}[\mathbb{Z}/3]$ olur (@prop:hpfm-fourier).
:::

Yine de her iki Hopf cebiri de bir *afin grup şeması*na karşılık gelir (Bölüm 11).

::: check chk:tnfg-recognition
1. $\mathcal{C}$ sonlu boyutlu uzayların kategorisi olsun. $\omega(V) = V \oplus V$ için $\operatorname{End}(\omega)$ nedir? Bu funktör güçlü monoidal olabilir mi?
2. @thm:tnfg-cocommutative ispatında $K$'nin cebirsel kapalı olmasını nerede, karakteristiğin 0 olmasını nerede kullandık?
:::
