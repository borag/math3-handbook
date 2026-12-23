---
title: "Özfonksiyonlar"
source: content/N16-ergodic-theory/04-mixing/05-wmx-eigenfunctions.md
source_hash: "5ee9770e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir dönme, dalgaları yüzünden zayıf karıştırıcı değildir: $e_1 \circ R_\alpha = e^{2 \pi i \alpha} e_1$. Zayıf karıştırmanın önündeki tek engel böyle fonksiyonlardır.

::: definition def:wmx-eigenfunction (Özfonksiyon)
Bir **sistemin özfonksiyonu** (eigenfunction of a system), bir $\lambda \in \mathbb{C}$ sayısı için hemen her yerde $f \circ T = \lambda f$ olan bir $f \in L^2(\mu)$ fonksiyonudur; $f$'nin hemen her yerde $0$'a eşit olmasına izin verilmez. $\lambda$ sayısı sistemin bir özdeğeridir.
:::

Sabit fonksiyonlar $\lambda = 1$ ile özfonksiyonlardır. Her özdeğer için $\lvert \lambda \rvert = 1$'dir, çünkü $\lVert f \circ T \rVert = \lVert f \rVert$'dir. Farklı $\lambda, \kappa$ özdeğerlerinin $f, g$ özfonksiyonları ortogonaldir: $\langle f, g \rangle = \langle Uf, Ug \rangle = \lambda \overline{\kappa} \langle f, g \rangle$ ve $\lambda \overline{\kappa} \ne 1$.

::: proposition prop:wmx-eigenvalue-group (Ergodik bir sistemin özdeğerleri)
Sistem, tersinir olsun ya da olmasın, ergodik olsun.

1. Her özfonksiyonun modülü hemen her yerde sabittir.
2. Her özdeğer basittir: $\lambda$'nın iki özfonksiyonu orantılıdır.
3. Özdeğerler, $\{ \lambda \in \mathbb{C} : \lvert \lambda \rvert = 1 \}$ çember grubunun bir alt grubunu oluşturur.
:::

::: proof
1\. ve 2. maddeler @exr:wmx-simple alıştırmasıdır. 3. madde için $f \circ T = \lambda f$ ve $g \circ T = \kappa g$ olsun. 1. madde gereğince iki fonksiyon da sınırlıdır ve hemen her yerde $0$'dan farklıdır, dolayısıyla $f \overline{g}$ bir özfonksiyondur ve özdeğeri $\lambda \overline{\kappa} = \lambda \kappa^{-1}$'dir.
:::

İrrasyonel bir dönme için dalgalar, özfonksiyonlardan oluşan bir ortonormal tabandır, dolayısıyla ortogonallikten özdeğerleri $n \in \mathbb{Z}$ olmak üzere $e^{2 \pi i n \alpha}$ sayılarıdır. Bölüm 7, standart bir uzay üzerinde böyle bir tabanı olan ergodik bir sistemin bu grupla belirlendiğini gösterir.

::: theorem thm:wmx-eigenfunctions (Zayıf karıştırma ve özfonksiyonlar)
Tersinir olsun ya da olmasın, standart olsun ya da olmasın, bir sistem ancak ve ancak özfonksiyonlarının her biri hemen her yerde sabit ise zayıf karıştırıcıdır.
:::

::: proof
$T$ zayıf karıştırıcı olsun ve $f \ne 0$ ile $f \circ T = \lambda f$ olsun. $F(x, y) = f(x) \overline{f(y)}$ fonksiyonu $L^2(\mu \times \mu)$'dedir ve $F \circ (T \times T) = \lvert \lambda \rvert^2 F = F$'dir. @thm:wmx-forms gereğince $T \times T$ ergodiktir, dolayısıyla $F$ hemen her yerde bir $c$ sabitidir. @thm:fub-fubini gereğince, $f(y) \ne 0$ olan ve hemen hemen her $x$ için $f(x) = c / \overline{f(y)}$ olan bir $y$ noktası vardır.

Şimdi $T$ zayıf karıştırıcı olmasın. Sabit olmayan bir özfonksiyonu dört adımda buluruz.

*Değişmez bir çekirdek.* @thm:wmx-forms gereğince, ölçüsü $0$ ile $1$'in kesin olarak arasında olan ve $(T \times T)^{-1}E = E$ olan bir $E \subseteq X \times X$ kümesi vardır. $F = 1_E$, $k_1(x, y) = F(x, y) + F(y, x)$ ve $k_2(x, y) = i ( F(x, y) - F(y, x) )$ olsun. $F = \frac12 (k_1 - i k_2)$, hemen her yerde bir sabite eşit bir fonksiyon olmadığından, $k_1$ ile $k_2$'den en az biri de böyle bir sabite eşit değildir; ona $k_0$ diyelim. $k_0(y, x) = \overline{k_0(x, y)}$ sağlanır, dolayısıyla integrali gerçektir. $k = k_0 - \int k_0 \, d(\mu \times \mu)$ olsun. O zaman $k$ sınırlıdır, hemen her yerde $0$'a eşit bir fonksiyon değildir ve bütün $x, y$ için
$$ k(y, x) = \overline{k(x, y)} , \qquad k(Tx, Ty) = k(x, y) , \qquad \int k \, d(\mu \times \mu) = 0 . $$ {#eq:wmx-kernel}

*Kompakt bir operatör.* $f \in L^2(\mu)$ için $Kf(x) = \int k(x, y) f(y) \, d\mu(y)$ olsun. Cauchy-Schwarz eşitsizliği, $k$'nin normu $L^2(\mu \times \mu)$ içinde olmak üzere, $\lVert Kf \rVert \le \lVert k \rVert \lVert f \rVert$ verir. Fubini teoremi ve @eq:wmx-kernel gereğince $K$ öz eşleniktir. @lem:wmx-pi-dense gereğince, dikdörtgenlerin gösterge fonksiyonlarının $\lVert k - k^{(j)} \rVert \to 0$ olan $k^{(j)}$ doğrusal bileşimleri vardır. Bunların operatörlerinin rankı sonludur ve operatörler normda $K$'ye yakınsar, dolayısıyla @prop:fred-ideal gereğince $K$ kompakttır. $K$, $0$ değildir: yoksa bütün dikdörtgenler için $\int_{A \times B} k \, d(\mu \times \mu) = \langle K 1_B, 1_A \rangle = 0$ olurdu ve $k$ hemen her yerde $0$ olurdu.

*$U$ ile değişmelidir.* $T$, $\mu$'yü koruduğundan ve $k$ değişmez olduğundan
$$ (UKf)(x) = \int k(Tx, y) f(y) \, d\mu(y) = \int k(Tx, Ty) f(Ty) \, d\mu(y) = \int k(x, y) f(Ty) \, d\mu(y) = (KUf)(x) . $$ {#eq:wmx-commute}

*Bir özfonksiyon.* @thm:cst-spectral gereğince $K$ operatörünün bir $\kappa \ne 0$ özdeğeri vardır ve $V = \{ f : Kf = \kappa f \}$ özuzayının boyutu sonludur. $f \in V$ ise $K(Uf) = U(Kf) = \kappa \, Uf$'dir, dolayısıyla $U$, $V$'yi $V$'nin içine gönderir. Orada normları korur. Boyutu sonlu olan bir uzayın doğrusal bir izometrisi örtendir, dolayısıyla $U$, $L^2$ üzerinde üniter olmayabildiği hâlde $V$ üzerinde üniterdir. Demek ki $U$'nun bir $f \in V$ özvektörü vardır ve bu, sistemin bir özfonksiyonudur. $f$ sabit olsaydı $K1 = \kappa 1$ ve $\int k \, d(\mu \times \mu) = \langle K1, 1 \rangle = \kappa \ne 0$ olurdu; bu, @eq:wmx-kernel ile çelişir.
:::

$R_\alpha \times R_\alpha$ için $\cos(2 \pi (x - y))$ çekirdeği değişmezdir. Operatörünün özdeğeri $\frac12$'dir ve özuzay, $e_1$ ile $e_{-1}$'in germesidir.

::: check chk:wmx-eigenfunctions
1. $T$ ikiye katlama dönüşümü için $f \circ T = \lambda f$ olsun. $f$'nin sabit olduğunu Fourier katsayılarıyla gösterin.
2. $T$ zayıf karıştırıcı olsun ve $f$, değerleri çemberde olan ölçülebilir bir fonksiyon ve $f \circ T = \lambda f$ olsun. $\lambda$ nedir?
3. $\{0, \dots, q - 1\}$ üzerinde, $\frac1q$ eşit ağırlıklarıyla, $x \mapsto x + 1$ devirli sisteminin bütün özdeğerlerini bulun.
:::
