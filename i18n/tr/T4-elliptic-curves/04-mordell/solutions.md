---
title: Çözümler
source: content/T4-elliptic-curves/04-mordell/solutions.md
source_hash: "076193ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mord-statement
1. $E(\mathbb{Q}) \cong \mathbb{Z}^r \times E(\mathbb{Q})_{\mathrm{tors}}$ içinde $P$ noktasının $\mathbb{Z}^r$ bileşeni sıfırdan farklıdır, çünkü aksi hâlde $P$ sonlu mertebeli olurdu. Yani $\mathbb{Z}^r \neq 0$ ve $r \geq 1$. 2. $E(\mathbb{Q})/2E(\mathbb{Q}) \cong (\mathbb{Z}/2\mathbb{Z})^2 \times \mathbb{Z}/2\mathbb{Z}$ ve bunun 8 elemanı vardır. 3. Üçüncüsü: $h(2x) \leq h(x) + \log 2$ olduğundan, büyük $h(x)$ için $h(2x) \geq 4h(x) - \kappa$ sağlanmaz.
:::

::: answer chk:mord-heights
1. İkisi de 5'tir, çünkü $-\tfrac{10}{4}$ en sade biçimde $-\tfrac52$ olur. 2. $-1$, $0$ ve $1$. 3. $x = 0$, $1$, $-1$ olan $P$, $2P$ ve $3P$. Birinci özellik, yüksekliği 0 olan noktaların sonlu sayıda olmasına izin verir ve bunlar sonlu sayıdadır.
:::

::: answer chk:mord-descent
1. Burada $\kappa = 0$ ve $\kappa' = 2$ olduğundan $B = 2$ olur. Sonra $13 = 1 + 2 \cdot 6$, $6 = 0 + 2 \cdot 3$, $3 = 1 + 2 \cdot 1$ ve $h(1) = 1 \leq 2$ olduğundan süreç durur. Yani $13 = 1 + 2 \cdot 0 + 4 \cdot 1 + 8 \cdot 1$. 2. $2n^2 + 2Q^2 - (n + Q)^2 = (n - Q)^2 \geq 0$ olduğundan $(n + Q)^2 \leq 2n^2 + 2Q^2$. Ayrıca $h(2n) = 4n^2 = 4h(n)$. 3. $\tfrac12 h(P_j) + \tfrac14 B$ ifadesinden $\tfrac34 h(P_j)$ ifadesine geçiş, $\tfrac14 B < \tfrac14 h(P_j)$ eşitsizliğini kullanır.
:::

::: answer chk:mord-height-lemmas
1. Burada $a = b = 0$, $c = -2$ ve $(x_0, y_0) = (3, 5)$ olduğundan $x(P + Q) = (-10y + 3x^2 + 9x - 4)/(x - 3)^2$ olur. 2. $\Psi$, $Z$ çarpanına sahiptir ve $\Phi(1, 0) = 1$ olması $Z$'nin $\Phi$'yi bölmediğini gösterir. 3. Mertebesi 2 olan bir $T$ noktası için $h(2T) = h(O) = 0$ olduğundan, $h(2T) \geq 4h(T) - \kappa$ eşitsizliği $\kappa \geq 4h(T)$ ister.
:::

::: answer chk:mord-weak
1. $b = -2$ ile: $\phi(-1, 1) = (1/1, 1 \cdot (1 + 2)/1) = (1, 3)$ ve $\bar{E} : y^2 = x^3 + 8x$ üzerinde $1 + 8 = 9 = 3^2$. 2. $\pm 1$, $\pm 2$, $\pm 3$, $\pm 6$. 3. $y = -x$ doğrusu eğriyle $T$, $(-1, 1)$ ve $(2, -2)$ noktalarında kesişir, yani $(2, 2) = (-1, 1) + T$. $\alpha$ bir homomorfizma olduğundan ve sınıfların mertebesi en çok 2 olduğundan, $\alpha(2, 2)\,\alpha(-1, 1) = \alpha(T)\,\alpha(-1, 1)^2 = \alpha(T)$. Gerçekten de $2 \cdot (-1) = -2 = b$.
:::

::: answer chk:mord-general
1. 6. Kökler $\zeta^3 = 1$ olmak üzere $\sqrt[3]{2}\,\zeta$ sayılarıdır ve $K = \mathbb{Q}(\sqrt[3]{2}, \zeta_3)$ cisminin derecesi $3 \cdot 2$'dir. 2. $K/\mathbb{Q}$ Galois olduğundan $\sigma(K) = K$ olur ve katsayılar rasyonel olduğundan $\sigma$ eğri denklemini korur. 3. $(iy)^2 = -y^2 = -x^3 + 2x = (-x)^3 - 2(-x)$.
:::

::: answer chk:mord-canonical
1. $\hat{h}(2P) = 4\hat{h}(P) = 0.2044$ ve $\hat{h}(3P) = 9\hat{h}(P) = 0.4600$. 2. $O$ için dizi tamamen 0'dır, yani $\hat{h}(O) = 0$. Sonra $4\hat{h}(T) = \hat{h}(2T) = \hat{h}(O) = 0$. 3. Her değer yarıya iner, bu yüzden limit $0.0256$ olur.
:::

## Alıştırmalar

::: solution exr:mord-two-heights
$H(-\tfrac32) = 3$ ve $h = \log 3 = 1.0986$. $129 = 3 \cdot 43$ olduğundan $\tfrac{129}{100}$ kesri en sade biçimdedir. Yani $H = 129$ ve $h = \log 129 = 4.8598$.
:::

::: solution exr:mord-count-three
Bunlar $0$, $\pm 1$, $\pm 2$, $\pm 3$, $\pm \tfrac12$, $\pm \tfrac13$, $\pm \tfrac32$, $\pm \tfrac23$ sayılarıdır, yani toplam 15 tanedir. $M = 3$ için $(2M + 1)M$ sınırı 21'dir. Bu sınır, $(2, 2)$ gibi en sade biçimde olmayan çiftleri de sayar.
:::

::: solution exr:mord-rank-x3-plus-1
$E(\mathbb{Q}) \cong \mathbb{Z}/6\mathbb{Z}$ sonludur, bu yüzden $r = 0$ olur ve burulma alt grubu $E(\mathbb{Q})$'nun tamamıdır. Üreteç $P = (2, 3)$ olsun. O zaman $2E(\mathbb{Q}) = \{O, 2P, 4P\}$ ve indeks $6/3 = 2$ olur. Mertebesi 2 olan tek nokta $3P = (-1, 0)$ olduğundan $|E(\mathbb{Q})[2]| = 2 = 2^0 \cdot 2$.
:::

::: solution exr:mord-model-heights
$5P$ için: $H(\tfrac14) = 4$ ve $X = 1$, $H = 1$. $7P$ için: $H(-\tfrac59) = 9$ ve $X = -\tfrac{20}{9}$, $H = 20$. İkisi de sınırları sağlar: $1 \leq 1 \leq 16$ ve $\tfrac94 \leq 20 \leq 36$.

Genel olarak $x = p/q$ en sade biçimde olsun ve $g = \gcd(4, q) \in \{1, 2, 4\}$ olsun. O zaman $4x = (4p/g)/(q/g)$ en sade biçimdedir, dolayısıyla $H(4x) = \max(4|p|, q)/g$ olur. Bu değer en çok $4\max(|p|, q)$ ve en az $\max(|p|, q)/4$'tür.
:::

::: solution exr:mord-torsion-height-zero
$x(P) = 2$, $x(2P) = 0$, $x(4P) = 0$ ve $8P = 2P$ olduğundan $x(8P) = 0$. Değerler $\log 2 = 0.6931$, sonra 0, 0, 0'dır. Limit 0'dır; mertebesi 6 olan $P$ için @prop:mord-canonical-quadratic önermesinin (c) maddesi bunu gerektirir.
:::

::: solution exr:mord-lean-doubling
Her özdeşlik $\mathbb{Q}$ içinde bir hesaplamadır ve `norm_num` iki tarafı da değerlendirir.

```lean
import Mathlib.Tactic.NormNum

/-- The tangent slope at (3, 5) on y^2 = x^3 - 2 is 3x^2/(2y) = 27/10. -/
example : ((3 : ℚ) * 3 ^ 2) / (2 * 5) = 27 / 10 := by norm_num

/-- Then x(2P) = slope^2 - 2x = 129/100. -/
example : ((27 : ℚ) / 10) ^ 2 - 2 * 3 = 129 / 100 := by norm_num

/-- The point (129/100, -383/1000) lies on y^2 = x^3 - 2. -/
example : ((-383 : ℚ) / 1000) ^ 2 = ((129 : ℚ) / 100) ^ 3 - 2 := by norm_num
```
:::

::: solution exr:mord-alpha-x3-minus-x
Burada $a = 0$ ve $b = -1$ olduğundan adaylar $1$ ve $-1$'dir. İkisi de ortaya çıkar: $\alpha(O) = \alpha(1, 0) = 1$ ve $\alpha(T) = \alpha(-1, 0) = -1$. Yani $\alpha(\Gamma) = \{1, -1\}$, yani bütün adaylar.
:::

::: solution exr:mord-double-three-five
$h(P) = \log 3$ ve $h(2P) = \log 129$, yani $h(2P) - 4h(P) = \log(129/81) = 0.4654$. Sonra $\Phi(129, 100) = 129^4 + 16 \cdot 129 \cdot 100^3 = 2\,340\,922\,881$ ve $\Psi(129, 100) = 4 \cdot 129^3 \cdot 100 - 8 \cdot 100^4 = 58\,675\,600$ ve en büyük ortak bölenleri 1'dir. Böylece $h(4P) = \log 2\,340\,922\,881 = 21.5738$ ve $h(4P) - 4h(2P) = 21.5738 - 19.4392 = 2.1346$. İki fark da ($0.4654$ ve $2.1346$), (c) maddesinin gerektirdiği gibi, $\log 17 \approx 2.8332$ değerinin altındadır.
:::

::: solution exr:mord-x3-plus-1-mod-2
(a) $x \mapsto x - 1$ yazın: $y^2 = (x - 1)^3 + 1 = x^3 - 3x^2 + 3x$, yani $a = -3$, $b = 3$. Noktalar $T = (0, 0)$, $(1, \pm 1)$ ve $(3, \pm 3)$'tür. Eş eğri $\bar{E} : y^2 = x^3 + 6x^2 - 3x$'tir.

(b) Adaylar $\pm 1$, $\pm 3$'tür. $x < 0$ için $x^2 - 3x + 3 > 0$ olduğundan $x(x^2 - 3x + 3) < 0$ bir kare değildir, bu yüzden negatif sınıflar elde edilmez. $\alpha(O) = 1$ ve $\alpha(T) = 3$. Yani $\alpha(\Gamma) = \{1, 3\}$.

(c) $\bar{\alpha}(\bar{T}) = \bar{b} = -3$. $d = -1$ için @eq:mord-quartic denklemi $N^2 = -M^4 + 6M^2e^2 + 3e^4$ olur ve $\gcd(m, e) = 1$ olduğundan $\gcd(M, e) = 1$'dir. 3 modülünde bu $N^2 \equiv -M^4$ olur. $3 \nmid M$ ise $-M^4 \equiv 2$ olur ve bu, 3 modülünde bir kare değildir. $3 \mid M$ ise $3 \mid N$ olur ve $3e^4 = N^2 + M^4 - 6M^2e^2$ sayısı 9'a bölünür, yani $3 \mid e$ olur ve bu bir çelişkidir. Demek ki $-1$ elde edilmez. Görüntü, $-3$'ü içeren ama $-1$'i içermeyen bir gruptur, bu yüzden $3 = (-1)(-3)$ de elde edilmez. Dolayısıyla $\bar{\alpha}(\bar{\Gamma}) = \{1, -3\}$.

(d) $a^2 - 4b = -3$ bir kare değildir, bu yüzden $\varepsilon = 2$ ve $[\Gamma : 2\Gamma] = 2 \cdot 2/2 = 2$. Ayrıca $2^r = 4/4 = 1$, yani $r = 0$ ve bu Euler teoremiyle uyumludur.
:::

::: solution exr:mord-x3-minus-x-rank
@exr:mord-alpha-x3-minus-x gereğince $|\alpha(\Gamma)| = 2$. Eş eğri $\bar{E} : y^2 = x^3 + 4x$'tir ve adayları $\pm 1$, $\pm 2$'dir. $\bar{x} < 0$ için $\bar{x}(\bar{x}^2 + 4) < 0$ olduğundan negatif sınıflar elde edilmez. $\bar{\alpha}(\bar{T}) = 4 = 1$ ve $8 + 8 = 16$ olduğundan $(2, 4)$ noktası $\bar{E}$ üzerindedir, yani 2 elde edilir. Böylece $|\bar{\alpha}(\bar{\Gamma})| = 2$ ve $2^r = 2 \cdot 2/4 = 1$, yani $r = 0$. Burada $a^2 - 4b = 4$ bir kare olduğundan $\varepsilon = 1$ ve $[\Gamma : 2\Gamma] = 4$.
:::

::: solution exr:mord-x3-plus-x-rank
Burada $a = 0$, $b = 1$ ve adaylar $\pm 1$'dir. $x < 0$ için $x(x^2 + 1) < 0$ olduğundan $\alpha(\Gamma) = \{1\}$ ve $\alpha(T) = 1$. Eş eğri $\bar{E} : y^2 = x^3 - 4x$'tir ve adayları $\pm 1$, $\pm 2$'dir. $\bar{\alpha}(\bar{T}) = -4 = -1$ ve $(2, 0)$ noktası $\bar{E}$ üzerindedir ve bu noktada $\bar{\alpha} = 2$'dir. Görüntü bir gruptur, bu yüzden $\{\pm 1, \pm 2\}$'nin tamamıdır. Sonra $2^r = 1 \cdot 4/4 = 1$ ve $r = 0$.
:::

::: solution exr:mord-canonical-37a
$n = 0, \dots, 12$ için değerler $0$, $0$, $0.0433217$, $0.0502949$, $0.0511006$, $0.0511008$, $0.0511014$, $0.0511034$, $0.0511106$ ve $n = 9$'dan 12'ye kadar $0.0511114$'tür. Yani dört basamağa kadar $\hat{h}(P) = 0.05111$. İlk dört basamak $n = 8$'den itibaren 5111'dir. $x(2^{12}P)$ sayısının payı yaklaşık 372 000 basamaklıdır.
:::

::: solution exr:mord-descent-m
$Q_1, \dots, Q_k$, $m\Gamma$ yan kümelerini temsil etsin, $\kappa' = \max_i \kappa_{-Q_i}$ ve $B = \kappa + \kappa'$ olsun. $P_j = Q_{i_j} + mP_{j+1}$ yazın. O zaman
$$ m^2h(P_{j+1}) \leq h(mP_{j+1}) + \kappa = h(P_j - Q_{i_j}) + \kappa \leq 2h(P_j) + B . $$
$h(P_j) > B$ ise bu, $h(P_{j+1}) < 3h(P_j)/m^2 \leq \tfrac34 h(P_j)$ verir. Yani yükseklikler kesin olarak azalır ve $P_j$ noktaları, (a) gereğince sonlu olan $\{R : h(R) \leq h(P)\}$ kümesinin farklı noktalarıdır. Böylece süreç, $h(P_n) \leq B$ olan bir $P_n$ noktasında durur. O zaman $P = Q_{i_0} + mQ_{i_1} + \dots + m^{n-1}Q_{i_{n-1}} + m^nP_n$. Demek ki $Q_i$ noktaları ve yüksekliği en çok $B$ olan noktaların sonlu kümesi $\Gamma$'yı üretir.
:::

::: solution exr:mord-second-lemma
(a) $f_1$ içinde $X^3$ terimi olmadığından ve $Z$, $\Psi$'yi böldüğünden $X^7$'nin katsayısı 0'dır. $X^6Z$'nin katsayısı $-12 + 3 \cdot 4 = 0$'dır. $X^5Z^2$'den $XZ^6$'ya kadar olan katsayılar da açılımda birbirini götürür. $Z^7$'nin katsayısı
$$ (4a^2 - 16b)(b^2 - 4ac) + 4c(2ab - 27c) = 4(a^2b^2 - 4a^3c - 4b^3 + 18abc - 27c^2) = 4D . $$

(b) $g$ en büyük ortak bölen olsun. (a) gereğince $g$, $4De^{14}$'ü böler. Bir $p$ asalı hem $g$'yi hem $e$'yi bölerse $p$ modülünde $\Phi(m, e^2) \equiv m^4$ olur, yani $p \mid m$ olur ve bu $\gcd(m, e) = 1$ ile çelişir. Dolayısıyla $g$, $e$ ile aralarında asaldır ve $4D$'yi böler.

(c) $A = 2(1 + 2|b| + 8|c| + |b^2 - 4ac|)$ ve $S = s(f_1) + s(g_1)$ olsun. $2P \neq O$ olan $P = (m/e^2, n/e^3)$ için $H = H(P)$ olsun. O zaman $H(2P) = \max(|\Phi|, |\Psi|)/g$ olur; $\Phi$ ve $\Psi$, $(m, e^2)$ noktasında alınır.

$|m| \geq Ae^2$ ise $H = |m|$ olur. $2|b|m^2e^4$, $8|c||m|e^6$, $|b^2 - 4ac|e^8$ terimlerinin her biri en çok katsayısı çarpı $m^4/A^2$ kadardır. Toplamları en çok $m^4/2$'dir, bu yüzden $|\Phi| \geq m^4/2$ ve $H(2P) \geq H^4/(8|D|)$.

$|m| < Ae^2$ ise $H \leq Ae^2$ olur ve (a) maddesi $4|D|e^{14} \leq SH^3\max(|\Phi|, |\Psi|)$ verir. $e^{14} \geq H^7/A^7$ ve $g \leq 4|D|$ ile bu, $H(2P) \geq H^4/(A^7S)$ sonucunu verir.

Böylece $C = \max(8|D|, A^7S)$ ile $h(2P) \geq 4h(P) - \log C$ olur.
:::

::: solution exr:mord-alpha-hom
$\bar{E}$, $\bar{a}$ ve $\bar{b}$ ile @eq:mord-two-torsion biçimindedir, bu yüzden @prop:mord-alpha-hom önermesi ona uygulanır. Eşi $y^2 = x^3 + 4ax^2 + 16bx$ eğrisidir ve onun $\psi$ dönüşümünün $E$'den gelen $(x, y) \mapsto (4x, 8y)$ ile bileşkesi $\phi$'dir:
$$ \frac{(8y)^2}{4(4x)^2} = \frac{y^2}{x^2} , \qquad \frac{8y\,(16x^2 - 16b)}{8 \cdot 16x^2} = \frac{y(x^2 - b)}{x^2} . $$
Yani $\bar{\alpha}$, çekirdeği $\phi(\Gamma)$ olan bir homomorfizmadır.

Şimdi ters görüntüye gelelim. $u = w^2 - a$ ve $s = \bar{y}/w$ olsun. $\bar{E}$ denkleminin $\bar{x} = w^2$ noktasındaki hâli $s^2 = u^2 - 4b$ verir. $x = (u + s)/2$ ile bu, $b/x = (u - s)/2$ demektir. Yani $x + a + b/x = u + a = w^2$ olur ve bu, $y = wx$ için $y^2 = x^3 + ax^2 + bx$ eşitliğidir. Ayrıca $\phi(x, y) = (w^2, w(x - b/x)) = (w^2, ws) = (\bar{x}, \bar{y})$. Son olarak $x \neq 0$ çünkü $u + s = 0$ olsaydı $4b = u^2 - s^2 = 0$ olurdu.
:::

::: solution exr:mord-index-formula
(a) $P_1, \dots, P_r \in \Gamma$ bağımsız olsun. $\sum n_i\phi(P_i) = \bar{O}$ ise $\sum n_iP_i \in \ker \phi$ olur, yani $2\sum n_iP_i = O$ ve bütün $n_i = 0$ olur. Böylece $\bar{\Gamma}$'nın rankı en az $r$'dir. $\psi$ ile simetriden dolayı ranklar eşittir.

(b) $(x, y) \mapsto (4x, 8y)$ değişken dönüşümü $E$'yi $y^2 = x^3 + 4ax^2 + 16bx$ üzerine gönderir. $4x$'in sınıfı $x$'in sınıfıdır ve $16b$, $b$'nin sınıfındadır, bu yüzden iki $\alpha$ dönüşümünün görüntüsü aynıdır. $\bar{E}$ için formül $2^{\bar{r}} = |\bar{\alpha}(\bar{\Gamma})|\,|\alpha(\Gamma)|/4$ verir, yani aynı değeri.

(c) $\bar{E}$ için $a^2 - 4b$'nin rolünü $\bar{a}^2 - 4\bar{b} = 16b$ oynar ve bu, ancak ve ancak $b$ kareyse bir karedir. Böylece hem $\varepsilon[\Gamma : 2\Gamma]$ hem de $\bar{\varepsilon}[\bar{\Gamma} : 2\bar{\Gamma}]$, $|\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|$'ya eşittir.
:::

::: solution exr:mord-mordell1922
(a) $2Q = P$ ise $y(Q) \neq 0$ olur ve @eq:mord-phi-psi gereğince $X = x(Q)$ için $x(2Q) = \Phi(X, 1)/\Psi(X, 1)$ olur. Yani $X$, baş katsayısı 1 olan dördüncü dereceden $\Phi(X, 1) - x_1\Psi(X, 1)$ polinomunun bir köküdür.

(b) Bu dördüncü dereceden polinomun karmaşık bir $X_0$ kökü vardır. O zaman $f(X_0) \neq 0$: $f$'nin bir $e_i$ kökünde $\Psi(e_i, 1) = 0$ ve $\Phi(e_i, 1) = f'(e_i)^2 \neq 0$ olur. $x(Q) = X_0$ olan bir $Q$ noktası için $x(2Q) = x_1$ olur, yani $2Q = \pm P$ ve $Q$ yerine $-Q$ alınırsa $2Q = P$ elde edilir. Çözümler, dört $T \in E[2]$ için $Q + T$ noktalarıdır. $T \neq T'$ için $x(Q + T) = x(Q + T')$ olsaydı $Q + T = -(Q + T')$ olurdu, yani $P = 2Q \in E[2]$ olurdu ve bu dışlanmıştır.

(c) Burada $\Phi = X^4 + 16X$ ve $\Psi = 4X^3 - 8$. 100 ile çarpılmış hâliyle dördüncü dereceden polinom şudur:
$$ 100X^4 - 516X^3 + 1600X + 1032 = (X - 3)(100X^3 - 216X^2 - 648X - 344) . $$
Üçüncü dereceden çarpan $4(25X^3 - 54X^2 - 162X - 86)$'dır ve $\pm 1, \pm 2, \pm 43, \pm 86$ adaylarının 1'e, 5'e ya da 25'e bölünmesiyle elde edilen sayıların hiçbiri kök değildir. Yani tek rasyonel kök $X = 3$'tür ve noktalar $(3, \pm 5)$'tir. $2(3, -5) = -P$ olduğundan, tek rasyonel yarı $Q = (3, 5)$'tir.
:::

::: solution exr:mord-weil1929
(a) $[i]$, $u = i$ ile $x = u^2x'$, $y = u^3y'$ değişken dönüşümüdür. $u^4 = 1$ olduğundan $a_4 = -2$'yi korur. Yani $E$'yi kendisine gönderir ve @def:glaw-change gereğince grubun bir otomorfizmasıdır. Sonra $[i]^2(x, y) = [i](-x, iy) = (x, -y) = -(x, y)$.

(b) $P$ noktasında eğim $(3 - 2)/2 = \tfrac12$ olduğundan $x(2P) = \tfrac14 + 2 = \tfrac94$ olur. @thm:tors-nagell-lutz gösteriminde eğri $a = -2$, $b = 0$ ile $y^2 = x^3 + ax + b$ biçimindedir ve $D = 4a^3 + 27b^2 = -32 \neq 0$. $2P$ noktasının bir koordinatı tam sayı değildir. @thm:tors-nagell-lutz gereğince $2P$ sonsuz mertebelidir, dolayısıyla $P$ de öyledir.

(c) $mP + n[i]P = O$ olsun. $[i]$ uygulanırsa $m[i]P - nP = O$ olur. O zaman $m(mP + n[i]P) - n(m[i]P - nP) = (m^2 + n^2)P = O$, yani $m = n = 0$. Demek ki $P$ ve $[i]P$ bağımsızdır ve @thm:mord-weil gereğince sonlu üreteçli olan $E(K)$'nin rankı en az 2'dir.
:::
