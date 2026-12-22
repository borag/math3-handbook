---
title: Tek türlü ergodiklik
source: content/N10-dynamical-systems/11-ergodic-basics/03-erg-unique.md
source_hash: "b27e7ff6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:erg-opening içindeki altın dönmenin ortalamaları her başlangıç noktasından $\int_0^1 \cos 2\pi x \, dx$ değerine yakınsar ve @eq:erg-rotation-sum hatayı her başlangıç noktası için aynı anda $1.0729/n$ ile sınırlar. İkiye katlama dönüşümünün bir sabit noktası ve bir $2$-çevrimi vardır, bu yüzden $\cos 2\pi x$ üzerinde farklı değerler alan iki değişmez integrali vardır ve ortalamaları başlangıç noktasına bağlıdır. Fark, değişmez integrallerin sayısıdır.

::: definition def:erg-uniquely-ergodic (Tek türlü ergodik dönüşüm)
Kompakt bir metrik uzayın sürekli bir $f$ dönüşümünün tek bir değişmez integrali varsa $f$'ye **tek türlü ergodik** (uniquely ergodic) denir.
:::

@thm:erg-krylov-bogolyubov gereğince her dönüşümün en az bir değişmez integrali vardır. İki periyodik yörüngesi olan bir dönüşüm, @prop:erg-periodic-integral gereğince hiçbir zaman tek türlü ergodik değildir. Dolayısıyla ikiye katlama dönüşümü, $L$ ve $S$ tek türlü ergodik değildir.

::: theorem thm:erg-unique-uniform (Ortalamaların düzgün yakınsaması)
$f$, değişmez integrali $J$ olan tek türlü ergodik bir dönüşüm olsun. O zaman her $\varphi \in C(X)$ için
$$ \max_{x \in X} \bigl| A_n \varphi(x) - J(\varphi) \bigr| \to 0 \qquad (n \to \infty) . $$
Tersine, her $\varphi \in C(X)$ için $A_n \varphi$ ortalamaları bir sabite düzgün yakınsıyorsa $f$ tek türlü ergodiktir.
:::

::: proof
Yakınsamanın bir $\varphi$ için bozulduğunu varsayalım. O zaman bir $\varepsilon > 0$, $x_i$ noktaları ve $n_i \to \infty$ vardır ve her $i$ için $|A_{n_i} \varphi(x_i) - J(\varphi)| \ge \varepsilon$ olur. @thm:erg-krylov-bogolyubov gereğince, $\psi \mapsto A_{n_i} \psi(x_i)$ fonksiyonellerinin bir alt dizisi bir değişmez $J'$ integraline yakınsar ve $|J'(\varphi) - J(\varphi)| \ge \varepsilon$ olur. Demek ki $J' \ne J$ olur, bu da varsayımla çelişir.

Karşıtı için, $A_n \varphi$ ortalamaları $c(\varphi)$ sabitine düzgün yakınsasın ve $J$ herhangi bir değişmez integral olsun. Doğrusallık ve değişmezlik gereğince $J(A_n \varphi) = \frac1n \sum_{k<n} J(\varphi \circ f^k) = J(\varphi)$ olur. Ayrıca $|J(A_n \varphi) - c(\varphi)| \le \|A_n \varphi - c(\varphi)\| \to 0$ olur. Böylece her $\varphi$ için $J(\varphi) = c(\varphi)$ olur ve $J$ belirlenmiş olur.
:::

Güçlü olan kısım düzgün yakınsamadır. Ortalamalar her noktada yakınsar, istisnai başlangıç noktası yoktur ve yakınsama hızı başlangıç noktasına bağlı değildir.

::: theorem thm:erg-rotation (İrrasyonel dönmeler tek türlü ergodiktir)
$\alpha$ irrasyonel olsun. $\mathbb{S}$ üzerindeki $R_\alpha$ dönmesi tek türlü ergodiktir ve değişmez integrali $\varphi \mapsto \int_0^1 \varphi(x) \, dx$ olur. Dolayısıyla her $\varphi \in C(\mathbb{S})$ için $A_n \varphi \to \int_0^1 \varphi \, dx$ yakınsaması düzgündür.
:::

::: proof
İntegralin değişmez olduğunu @def:erg-invariant-integral tanımından sonra belirtmiştik. $J$ herhangi bir değişmez integral olsun ve karmaşık fonksiyonlara $J(u + iv) = J(u) + i J(v)$ ile genişletilsin. $k \ne 0$ için $e_k \circ R_\alpha = e^{2\pi i k \alpha} e_k$ olduğundan değişmezlik $J(e_k) = e^{2\pi i k \alpha} J(e_k)$ verir. $k\alpha$ tam sayı olmadığı için $e^{2\pi i k \alpha} \ne 1$ ve $J(e_k) = 0$ olur. Ayrıca $J(e_0) = J(1) = 1$ olur. Böylece her $P = \sum_{|k| \le m} c_k e_k$ trigonometrik polinomu için $J(P) = \int_0^1 P \, dx$ olur.

Gerçek değerli bir $\varphi \in C(\mathbb{S})$, periyodu $1$ olan sürekli bir fonksiyondur. $\varphi(t/2\pi)$ üzerine uygulanan @cor:sw-trigonometric gereğince her $\varepsilon > 0$ için $\|\varphi - P\| < \varepsilon$ olan gerçek bir trigonometrik $P$ polinomu vardır. O zaman
$$ \Bigl| J(\varphi) - \int_0^1 \varphi \, dx \Bigr| \le \bigl| J(\varphi - P) \bigr| + \Bigl| \int_0^1 (P - \varphi) \, dx \Bigr| \le 2\varepsilon . $$
Demek ki $J$ integralin kendisidir. Gerisi @thm:erg-unique-uniform ile gelir.
:::

Bir trigonometrik polinom için hatanın @eq:erg-rotation-sum eşitliğinden gelen $\sum_{k \ne 0} |c_k| / (n |\sin \pi k \alpha|)$ açık sınırı vardır. Bu sınır, ortaya çıkan $k$ değerleri için $k\alpha$ tam sayılardan uzak kaldığında küçüktür. Genel bir $\varphi$ için teorem bir hız vermez.

$\alpha = p/q$ olduğunda her nokta $q$ periyotlu periyodiktir ve her yörünge kendi değişmez integralini verir. @chk:erg-averages içindeki $R_{1/4}$ dönmesinin $x = 0$ noktasında limiti $0$'dır, ama $\varphi(x) = \cos 8\pi x$ fonksiyonunun orada limiti $1$, integrali ise $0$'dır.

::: pitfall pit:erg-continuous
@thm:erg-rotation sürekli fonksiyonlar hakkındadır. $\varphi$, sayılabilir $\{k\alpha \bmod 1 : k \ge 0\}$ kümesinde $1$, başka yerde $0$ olsun. $0$'ın yörüngesi boyunca her ortalama $1$'dir, oysa $\varphi$'nin Riemann integrali, varsa, $0$ olurdu. Bu $\varphi$ Riemann integrallenebilir değildir ve hiçbir değişmez integral onu görmez. Aralıkların gösterge fonksiyonları daha iyi davranır ve @sec:erg-weyl bunları ele alır.
:::

Tek türlü ergodiklik için yoğun yörüngeler gerekmez. $[0, 1]$ üzerindeki $x \mapsto x/2$ dönüşümünde her yörünge $0$'a yakınsar ve tek değişmez integrali $\varphi \mapsto \varphi(0)$ olur (@exr:erg-unique-not-minimal).

::: check chk:erg-unique
1. Tek noktalı bir uzayın birim dönüşümü tek türlü ergodik midir? İki noktalı bir uzayınki?
2. Hangi $\alpha$ değerleri için $\varphi \mapsto \varphi(0)$, $R_\alpha$'nın bir değişmez integralidir?
3. $f$, $J$ integraliyle tek türlü ergodik olsun ve $\varphi \ge 0$, $J(\varphi) = 0$ olsun. $A_n \varphi \to 0$ yakınsamasının düzgün olduğunu gösterin.
:::
