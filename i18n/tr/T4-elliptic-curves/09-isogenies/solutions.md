---
title: Çözümler
source: content/T4-elliptic-curves/09-isogenies/solutions.md
source_hash: "f3a0393e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:isog-isogenies
1. Evet. $y^2 = x^3 - x$ ise $(X, Y) = (x + 1, y)$ görüntüsü $Y^2 = (X - 1)^3 - (X - 1)$ denklemini sağlar ve $O$, $O$'ya gider. Dönüşümün derecesi 1'dir ve tersi $(x - 1, y)$'dir. Dolayısıyla bir izomorfizmadır, yani izin verilebilir bir koordinat değişimidir. 2. $[-1](x, y) = (x, -y)$ için $r = x$ ve $s = -1$'dir. $[i](x, y) = (-x, iy)$ için $r = -x$ ve $s = i$'dir. 3. Tanım, sabit olmayan bir dönüşüm ister. Sabit dönüşüm, $\operatorname{Hom}(E, E')$ kümesinin 0 elemanıdır ve izojenilere elle eklenir.
:::

::: answer chk:isog-degree
1. İkisinde de $r = \pm x$ olduğundan derece 1'dir ve $r' = \pm1 \neq 0$ olduğundan ikisi de ayrılabilirdir. 2. Hayır: $\mathbb{F}_3$ içinde $c_{[3]} = 3 = 0$'dır. Bu yüzden @thm:isog-kernel-degree gereğince $\#E[3] < 9$'dur ve @prop:isog-deg-n gereğince aslında $\#E[3]$, 1 ya da 3'tür. 3. Bileşkenin derecesi @lem:isog-field-degree gereğince 15'tir ve $c_{\psi\phi} = c_\psi c_\phi \neq 0$ olduğundan ayrılabilirdir. Dolayısıyla $\#\ker(\psi\phi) = 15$'tir.
:::

::: answer chk:isog-velu
1. Burada $f = x^3 + x$'tir, $x_Q = 0$ noktasının mertebesi 2'dir, $v = f'(0) = 1$ ve $w = 0$'dır. Dolayısıyla $E'$, $y^2 = x^3 - 4x$ eğrisidir. 2. $\deg \phi = \#E[2] = 4$'tür. $\phi$ ve $[2]$'nin ikisinin de çekirdeği $E[2]$ olduğundan @lem:isog-factor gereğince $\phi = \lambda[2]$'dir ve $\lambda$ bir izomorfizmadır, yani $E/E[2] \cong E$'dir. 3. Böyle bir izojeninin çekirdeği $\{O, (e, 0)\}$'dır ve $e \in \mathbb{F}_p$'dir. $(e, 0)$, $E(\mathbb{F}_p)$ içinde mertebesi 2 olan bir noktadır. O zaman Lagrange teoremi gereğince $2 \mid \#E(\mathbb{F}_p)$'dir.
:::

::: answer chk:isog-dual
1. $\deg[i] = 1$ ve $(-[i])[i] = -[-1] = 1$'dir, dolayısıyla $\widehat{[i]} = -[i] = [-i]$'dir. 2. $\hat{\phi}\phi = 5$'tir, dolayısıyla $\hat{\phi}\phi\hat{\phi} = 5\hat{\phi}$'dir. 3. Hayır. @prop:isog-deg-n önermesinin 3. maddesi gereğince karakteristik 7'de $E[7]$ ya aşikârdır ya da mertebesi 7 olan devirli bir gruptur.
:::

::: answer chk:isog-endomorphisms
1. $\hat{\alpha} = 1 - [i]$'dir, dolayısıyla $t = 2$ ve $\deg \alpha = 2$'dir. Denklem $\alpha^2 - 2\alpha + 2 = 0$'dır; gerçekten $(1 + [i])^2 = 1 + 2[i] - 1 = 2[i]$'dir. 2. @lem:ecff-char-poly gereğince $\deg(1 - \varphi) = 1 + 3 + 5 = 9$'dur. $1 - \varphi$ ayrılabilir olduğundan bu sayı, $E(\mathbb{F}_5)$'in nokta sayısıdır. 3. $p \equiv 1 \pmod 4$ için $i \in \mathbb{F}_p$'dir, dolayısıyla $i^p = i$ ve $\varphi[i] = [i]\varphi$'dir. O zaman @sec:ecff-supersingular gereğince $a_p = 2A \neq 0$ ve $|a_p| \leq 2\sqrt{p} < p$ olduğundan $E$ sıradan bir eğridir. Dolayısıyla endomorfizma halkası değişmelidir.
:::

::: answer chk:isog-weil
1. $e_3(2P, Q) = 4^2 = 2$'dir. $P + Q$ ve $P - Q$ için $ad - bc = -1 - 1 = -2 \equiv 1$'dir, dolayısıyla değer 4'tür. 2. $\mathbb{F}_{13}$ üzerinde olabilir, çünkü $4 \mid 12$'dir. Örneğin $y^2 = x^3 + 5$ eğrisinin $\mathbb{F}_{13}$ üzerinde 16 noktası vardır ve hepsi 4 ile sıfırlanır. $\mathbb{F}_{11}$ üzerinde olamaz, çünkü $4 \nmid 10$'dur. 3. Her birim kök için $c(\zeta) = \zeta^{-1}$'dir, dolayısıyla $\det \rho_\ell(c) = \chi_\ell(c) = -1$'dir.
:::

::: answer chk:isog-link-a6
1. $\det \varphi_\ell = \deg \varphi = 5$ ve $\operatorname{tr} \varphi_\ell = a = -3$'tür. Kontrol olarak $\det(I - \varphi_\ell) = 1 + 3 + 5 = 9 = \#E(\mathbb{F}_5)$'tir. 2. $[2]$, $2I$ olarak etki eder ve @eq:isog-tate-rep dönüşümü birebirdir.
:::

## Alıştırmalar

::: solution exr:isog-two-kernel
(a) Burada $r = (x^2 - 1)/x$'in paydası $x$'tir. Dolayısıyla $\phi(P) = O'$ olması ancak ve ancak $x(P) = 0$ ya da $P = O$ ise geçerlidir ve $\ker \phi = \{O, (0, 0)\}$'dır. (b) $x = \pm1$ için $x - 1/x = 0$ ve $y = 0$ buluruz, dolayısıyla iki nokta da $(0, 0)$'a gider. (c) @thm:isog-homomorphism gereğince $\phi(Q) = \phi(P)$ olması ancak ve ancak $Q - P \in \ker \phi$ ise geçerlidir, yani $Q \in \{P, P + (0, 0)\}$'dır.
:::

::: solution exr:isog-deg-three
Bölüm 3, $x([3]P) = (x\psi_3^2 - \psi_2\psi_4)/\psi_3^2$ eşitliğini yalnızca karakteristik 0 için verir (@prop:tors-division-recursion). Formül, 2'den farklı her karakteristikte geçerlidir ve pay ile payda aralarında asaldır [@washington2008, Kısım 3.2]. Önermenin 1. maddesine göre $\psi_3^2$'nin baş terimi $9x^8$'dir. Ayrıca $\psi_2\psi_4 = 8y^2(x^6 + \dots) = 8x^9 + \dots$ olduğundan payın baş terimi $x^9$'dur ve $\deg[3] = 9$'dur. $p \neq 3$ için $c_{[3]} = 3 \neq 0$ olduğundan $[3]$ ayrılabilirdir ve @thm:isog-kernel-degree gereğince $\#E[3] = 9$'dur. Mertebesi 3 olan 8 noktada $y \neq 0$'dır, çünkü mertebeleri 2 değildir. Bu noktalar, $\psi_3$'ün her kökü için bir tane olmak üzere 4 tane $\pm P$ çifti oluşturur, dolayısıyla $\psi_3$'ün 4 farklı kökü vardır.
:::

::: solution exr:isog-negation
Grup işlemine göre $-(x, y) = (x, -y)$'dir, dolayısıyla dönüşüm $[-1]$'dir. Bu dönüşümde $r = x$ ve $s = -1$'dir, yani derece 1'dir ve $c_{[-1]} = r'/s = -1$'dir. @thm:isog-dual teoreminin 5. maddesi gereğince $\widehat{[-1]} = [-1]$'dir. Doğrudan: $[-1][-1] = 1 = [\deg[-1]]$.
:::

::: solution exr:isog-frobenius-degrees
(a) @lem:ecff-char-poly gereğince $\deg(r + s\varphi) = r^2 - 3rs + 5s^2$'dir. Bu, $1 + 3 + 5 = 9$, $1 - 3 + 5 = 3$ ve $9 - 9 + 5 = 5$ verir. (b) $\varphi$ için $r(x) = x^5$ olduğundan $r' = 0$ ve $c_\varphi = 0$'dır. @lem:isog-differential gereğince $c_{r + \varphi} = r$'dir ve bu değer $-1$, $1$ ya da $3$'tür, hepsi $\mathbb{F}_5$ içinde sıfırdan farklıdır. Dolayısıyla üçü de ayrılabilirdir ve çekirdekleri 9, 3 ve 5 noktalıdır. (c) $E(\mathbb{F}_5)$ üzerinde $\varphi$ birim dönüşümdür, dolayısıyla $\varphi + 3$, $4$ olarak etki eder. Grubun mertebesi 9'dur ve $\gcd(4, 9) = 1$'dir, dolayısıyla $4P = O$ ise $P = O$'dır.
:::

::: solution exr:isog-lean-partner
$a'^2 - 4b' = 4a^2 - 4a^2 + 16b = 16b$'dir. Görüntü eğrisi $y^2 = x(x^2 + a'x + b')$'dir. Kübiğinin kökleri ancak ve ancak $b' \neq 0$ ve $a'^2 - 4b' \neq 0$ ise farklıdır. Burada $b' = a^2 - 4b \neq 0$ ve $b \neq 0$'dır, çünkü $E$ tekil değildir, ve $p \neq 2$ olduğundan $16 \neq 0$'dır.

```lean
import Mathlib.Tactic.Ring

example (a b : ℤ) : (-2 * a) ^ 2 - 4 * (a ^ 2 - 4 * b) = 16 * b := by
  ring
```
:::

::: solution exr:isog-image-x3-x2-x
(a) $a = b = 1$ ile @prop:isog-two-isogeny, $y^2 = x^3 - 2x^2 - 3x = x(x - 3)(x + 1)$ verir. $x_Q = 0$ ile Vélu formülleri $v = f'(0) = 1$ ve $w = 0$ verir, dolayısıyla $y^2 = x^3 + x^2 - 4x - 4 = (x + 1)(x^2 - 4)$ olur. $x \mapsto x - 1$ dönüşümü $-1, 2, -2$ köklerini $0, 3, -1$ köklerine çevirir, dolayısıyla iki cevap aynıdır. (b) $y^2 = x^3 + ax^2 + bx$ için $j = 256(a^2 - 3b)^3/(b^2(a^2 - 4b))$'dir. Dolayısıyla $j(E) = 256 \cdot (-8)/(-3) = 2048/3$ ve $j(E') = 256 \cdot 13^3/(9 \cdot 16) = 35152/9$'dur. j-değişmezleri farklıdır, dolayısıyla eğriler $\overline{\mathbb{Q}}$ üzerinde izomorf değildir.
:::

::: solution exr:isog-i-squared
(a) $y^2 = x^3 - x$ ise $(iy)^2 = -y^2 = (-x)^3 - (-x)$'dir ve $O$, $O$'ya gider. Sonra $[i]^2(x, y) = [i](-x, iy) = (x, i^2y) = (x, -y) = [-1](x, y)$'dir. (b) $r = -x$ ve $s = i$'dir, dolayısıyla $\deg[i] = 1$ ve $c_{[i]} = -1/i = i$'dir. (c) $(-[i])[i] = -[-1] = 1 = [\deg[i]]$'dir, dolayısıyla @thm:isog-dual teoreminin 1. maddesi gereğince $\widehat{[i]} = -[i]$'dir. Ayrıca $-[i](x, y) = (-x, -iy) = [-i](x, y)$ ve $[i]^3 = [-1][i] = -[i]$'dir.
:::

::: solution exr:isog-three-isogenous
(a) $\psi_3 = 3x(x^3 + 4)$'tür, dolayısıyla diğer köklerde $x_0^3 = -4$'tür. $-4$, $\mathbb{Q}$ içinde bir küp olmadığından $x_0 \notin \mathbb{Q}$'dur ve üç alt grup Galois tarafından permüte edilir. Dolayısıyla hiçbiri $\mathbb{Q}$ üzerinde tanımlı değildir. (b) Burada $g = 3x_0^2$, $v = 6x_0^2$, $u = 4(x_0^3 + 1) = -12$ ve $w = -12 + 6x_0^3 = -36$'dır. Dolayısıyla $a_4 = -30x_0^2$ ve $a_6 = 1 + 252 = 253$'tür. (c) $4a_4^3 = -4 \cdot 27000 \cdot 16 = -1728000$ ve $27 \cdot 253^2 = 1728243$'tür, toplamları 243'tür. Dolayısıyla her $x_0$ için $j = 1728 \cdot (-1728000)/243 = -12288000$'dir.
:::

::: solution exr:isog-weil-two
(a) $f_{2,T_i} = \ell_{T_i,T_i}/v_O$'dur. $2T_i = O$ olduğundan $T_i$ noktasındaki teğet düşeydir, dolayısıyla $\ell_{T_i,T_i} = x - e_i$ ve $v_O = 1$'dir. (b) $e_2(T_i, T_j) = (e_j - e_i)/(e_i - e_j) = -1$'dir. (c) $T_1 + T_2 = T_3$'tür, dolayısıyla sol taraf $e_2(T_3, T_1) = -1$'dir. Sağ taraf $1 \cdot (-1) = -1$'dir.
:::

::: solution exr:isog-velu-compute
(a) Kökler 17 ve 28'dir. (b) 28 kökü $j = 15$ olan $y^2 = x^3 + 4x + 84$ eğrisini, 17 kökü ise $j = 82$ olan $y^2 = x^3 + 7x + 62$ eğrisini verir. @exr:isog-isogenous-count alıştırmasının öngördüğü gibi ikisinin de 105 noktası vardır. (c) $f(28)$, $\mathbb{F}_{101}$ içinde bir karedir, dolayısıyla çekirdeğin 3 rasyonel noktası vardır ve $E(\mathbb{F}_{101})$'in görüntüsü 35 noktalıdır. $f(17)$ kare değildir, dolayısıyla çekirdek $E(\mathbb{F}_{101})$ ile yalnızca $O$'da kesişir ve dönüşüm bir $E(\mathbb{F}_{101}) \to E'(\mathbb{F}_{101})$ birebir örten dönüşümüdür. `TestThreeIsogenyFp` testi eğrileri, j-değişmezlerini, çekirdek sayılarını ve görüntü büyüklüklerini kontrol eder. (d) Eğri için $j = 74$'tür ve bileşeni 12 köşelidir. 28, 30 ve 65 j-değişmezleri bir üçgen oluşturur. Her birinin bir komşusu daha vardır: 27, 98 ve 60. Bunların her birinin iki yaprağı vardır: 45 ve 68, 22 ve 74, 39 ve 62. $y^2 = x^3 + 2x + 3$ eğrisinin 96 noktası vardır, yani izi 6'dır. `TestVolcano101` testi bu şekli kontrol eder.
:::

::: solution exr:isog-isogenous-count
(a) $\phi = (R_1, R_2)$ yazalım ve katsayıları $\mathbb{F}_q$ içinde olsun. O zaman $R_i(x, y)^q = R_i(x^q, y^q)$'dur, dolayısıyla $\varphi_{E'}\phi = \phi\varphi_E$'dir. $\phi$ bir homomorfizma olduğundan $(\varphi_{E'} - 1)\phi = \phi(\varphi_E - 1)$'dir. Dereceleri alırsak $\deg(\varphi_{E'} - 1) = \deg(\varphi_E - 1)$ olur. İki dönüşüm de ayrılabilirdir, dolayısıyla dereceler $\#E'(\mathbb{F}_q)$ ve $\#E(\mathbb{F}_q)$'dur. (b) Burada $e = 100 = -1$ ve $v = f'(-1) = 5$'tir. Dolayısıyla $a_4 = 2 - 25 = 78$ ve $a_6 = 3 - 7 \cdot (-1) \cdot 5 = 38$'dir ve $E'$, $y^2 = x^3 + 78x + 38$ eğrisidir. Sayım, her eğride 96 nokta verir.
:::

::: solution exr:isog-homomorphism-tori
(a) @thm:ctor-maps gereğince simitler arasındaki dönüşüm $c\Lambda \subseteq \Lambda'$ olmak üzere $z \mapsto cz$'dir. Düzgünleştirmeler grup izomorfizmalarıdır ve $z \mapsto cz$ toplamsaldır, dolayısıyla $\phi$ bir homomorfizmadır. (b) $z + \Lambda$ ancak ve ancak $cz \in \Lambda'$ ise çekirdekte yer alır. Dolayısıyla $\ker \phi = c^{-1}\Lambda'/\Lambda$'dır ve $c$ ile çarpma, bunu $\Lambda'/c\Lambda$ üzerine izomorfik olarak götürür. (c) $[n]$ için $c = n$'dir ve $\ker[n] = \tfrac1n\Lambda/\Lambda$'nın $n^2$ elemanı vardır.
:::

::: solution exr:isog-deg-quadratic
@thm:isog-dual teoreminin 1. ve 4. maddeleri gereğince $\deg(\phi + \psi) = (\hat{\phi} + \hat{\psi})(\phi + \psi) = \deg \phi + \hat{\phi}\psi + \hat{\psi}\phi + \deg \psi$'dir. Bu, $\phi + \psi = 0$ olduğunda da geçerlidir. Dolayısıyla $B(\phi, \psi) = \hat{\phi}\psi + \hat{\psi}\phi$'dir ve diğer terimler tam sayı olduğundan bir tam sayıdır. Simetriktir ve $\psi$'de doğrusaldır, çünkü bileşke toplam üzerine dağılır ve dual toplamsaldır. Ayrıca $B(\phi, \phi) = 2\hat{\phi}\phi = 2\deg \phi$'dir. Sıfırdan farklı bir $\phi$ sabit olmayan bir dönüşümdür, dolayısıyla $\deg \phi \geq 1$'dir. Eşitsizlik @lem:ecff-quadratic ispatındaki gibi çıkar: $r^2\deg \phi - rsB(\phi, \psi) + s^2\deg \psi = \deg(r\phi - s\psi)$ formu $\mathbb{Z}^2$ üzerinde, dolayısıyla $\mathbb{R}^2$ üzerinde negatif değildir ve bu yüzden diskriminantı en çok 0'dır.
:::

::: solution exr:isog-roots-of-unity
(a) $P, Q \in E[n] \subseteq E(K)$ için $\zeta = e_n(P, Q)$ olsun. $\overline{K}$'nin $K$ üzerindeki her $\sigma$ otomorfizması $P$ ve $Q$'yu sabit tutar, dolayısıyla 4. madde gereğince $\sigma(\zeta) = \zeta$'dir. $p \nmid n$ olduğundan $\zeta$, $K$ üzerinde ayrılabilirdir, dolayısıyla $\zeta \in K$'dır. 3. madde gereğince $\mu_n$'nin her elemanı böyle bir değerdir. (b) $\mathbb{Q}$ içindeki birim kökler yalnızca $\pm1$'dir, dolayısıyla $\mu_n \subseteq \mathbb{Q}$ olması $n \leq 2$ olmasını gerektirir. (c) $x^n - 1$ ile türevi $nx^{n - 1}$'in ortak kökü yoktur, dolayısıyla $\mu_n$'nin $n$ elemanı vardır. Bu grup $\mathbb{F}_q^{\times}$ grubunun bir alt grubudur, dolayısıyla $n \mid q - 1$'dir. (d) Hayır, çünkü $5 \nmid 18$'dir.
:::

::: solution exr:isog-no-zero-divisors
(a) $\alpha\beta = 0$ ise @lem:isog-field-degree gereğince $\deg \alpha \deg \beta = 0$'dır, dolayısıyla $\alpha = 0$ ya da $\beta = 0$'dır. (b) @prop:isog-deg-n gereğince $\deg(n\phi) = \deg[n]\deg \phi = n^2\deg \phi$'dir. $n\phi = 0$ ise bu 0'dır, dolayısıyla $\phi = 0$'dır. (c) $\alpha\beta = 1$ ise $\deg \alpha \deg \beta = 1$'dir, dolayısıyla $\deg \alpha = 1$'dir. $\deg \alpha = 1$ ise @thm:isog-dual gereğince $\hat{\alpha}\alpha = 1$ ve $\alpha\hat{\alpha} = 1$'dir, dolayısıyla $\alpha$ tersinir elemandır. $y^2 = x^3 - x$ için $\pm1$ ve $\pm[i]$ dönüşümlerinin derecesi 1'dir; bunlar dört tersinir elemandır.
:::

::: solution exr:isog-dual-frobenius
(a) @lem:ecff-char-poly gereğince $\hat{\varphi} = a - \varphi$'dir. @lem:isog-differential gereğince $c_{\hat{\varphi}} = c_{[a]} - c_\varphi = a - 0 = a$'dır. (b) $x \mapsto x^p$, $\overline{\mathbb{F}}_p$'nin bir birebir örten dönüşümü olduğundan $\varphi$, $E(\overline{\mathbb{F}}_p)$ üzerinde birebir örtendir. Dolayısıyla $\#E[p] = \#\ker \hat{\varphi}$'dir ve $\deg \hat{\varphi} = p$'dir. $p \nmid a$ ise $\hat{\varphi}$ ayrılabilirdir ve @thm:isog-kernel-degree gereğince $\#E[p] = p$'dir. $p \mid a$ ise $\hat{\varphi}$ ayrılamazdır ve $\#E[p] < p$'dir. @prop:isog-deg-n gereğince $E[p]$ aşikârdır. (c) Eğri ancak ve ancak $p \mid a$ ise süpertekildir. Dolayısıyla $\mathbb{F}_p$ üzerindeki süpertekil eğrilerin mertebesi $p$ olan noktası yoktur ve sıradan eğrilerde $O$ dahil $p$ tane vardır.
:::

::: solution exr:isog-velu1971
(a) $f(x) = (x - e)g(x)$ yazalım, dolayısıyla $g(e) = f'(e)$'dir ve $g(x) - g(e) = (x - e)(x + 2e + a_2)$'dir. $P$ ve $T$'den geçen kirişin eğimi $\lambda = y/(x - e)$'dir, dolayısıyla $\lambda^2 = g(x)/(x - e) = f'(e)/(x - e) + x + 2e + a_2$'dir. O zaman $x(P + T) = \lambda^2 - a_2 - x - e = e + f'(e)/(x - e)$'dir. (b) $S = \{T\}$ ile $v_T = f'(e)$ ve $u_T = 4f(e) = 0$'dır, dolayısıyla @eq:isog-velu-map, $X = x + f'(e)/(x - e)$ olur ve bu $x(P) + x(P + T) - e$'dir. (c) $2T = O$ olduğundan $X(P + T) = x(P + T) + x(P) - e = X(P)$'dir. (d) Burada $v = b$ ve $w = 0$'dır, dolayısıyla $E'$, $y^2 = x^3 + ax^2 - 4bx - 4ab = (x + a)(x^2 - 4b)$ eğrisidir. $x$ yerine $x - a$ yazmak $x(x^2 - 2ax + a^2 - 4b)$ verir, yani $y^2 = x^3 - 2ax^2 + (a^2 - 4b)x$ eğrisini.
:::

::: solution exr:isog-deuring1941
(a) @exr:isog-i-squared gereğince $\hat{\beta} = -\beta$'dır. $a_p = 0$ olduğundan $\hat{\gamma} = -\gamma$'dır ve $\widehat{\beta\gamma} = \hat{\gamma}\hat{\beta} = \gamma\beta = -\beta\gamma$'dır. Dolayısıyla $\hat{\alpha} = a - b\beta - c\gamma - d\beta\gamma$'dır. (b) $X = b\beta + c\gamma + d\beta\gamma$ alalım, dolayısıyla $\deg \alpha = (a - X)(a + X) = a^2 - X^2$'dir. $\beta^2 = -1$, $\gamma^2 = -p$ ve $(\beta\gamma)^2 = -\beta^2\gamma^2 = -p$'dir. Çapraz terimler birbirini götürür: $\beta\gamma + \gamma\beta = 0$, $\beta(\beta\gamma) + (\beta\gamma)\beta = -\gamma + \gamma = 0$ ve $\gamma(\beta\gamma) + (\beta\gamma)\gamma = -\beta\gamma^2 + \beta\gamma^2 = 0$'dır. Dolayısıyla $X^2 = -b^2 - pc^2 - pd^2$'dir ve $\deg \alpha = a^2 + b^2 + p(c^2 + d^2)$'dir. (c) $\alpha = 0$ ise $\deg \alpha = 0$'dır ve bu, $a = b = c = d = 0$ olmasını gerektirir. (d) $\beta\gamma$ için $t = \beta\gamma - \beta\gamma = 0$ ve $\deg = p$'dir, dolayısıyla $(\beta\gamma)^2 + p = 0$'dır. $1 + \gamma$ için $t = 2$ ve $\deg = 1 + p$'dir ve $(1 + \gamma)^2 - 2(1 + \gamma) + 1 + p = \gamma^2 + p = 0$'dır.
:::
