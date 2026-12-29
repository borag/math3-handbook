---
title: 0'dan 1'e ve sonsuza
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/05-hygf-connection.md
source_hash: "90e0e918"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## 0 ile 1 arasındaki bağlantı

$z = 0.99$'da $F$'nin serisi yakınsar, ama yüzlerce terim gerektirir. 1 yakınında $1 - z$'ye göre bir seri isteriz. Denklem böyle bir seri verir. Bu kısımda yine $D = \mathbb{C} \setminus \big( (-\infty, 0] \cup [1, \infty) \big)$ yazıyoruz. $z \in D$ ise $1 - z \in D$'dir.

$v = 1 - z$ değişkeniyle @eq:hygf-ode denklemi biçimini korur. $a$ ve $b$ parametreleri kalır, $c$ ise $c' = a + b - c + 1$ olur. Demek ki @prop:hygf-ode, 1'de basit bir davranışı olan iki çözüm verir:
$$ \begin{aligned} G_1(z) &= F(a, b; a + b - c + 1; 1 - z) , \\ G_2(z) &= (1 - z)^{c - a - b} F(c - a, c - b; c - a - b + 1; 1 - z) . \end{aligned} $$ {#eq:hygf-solutions-one}
@fig:hygf-connection, parametrelerin bir seçimi için dört çözümü gösteriyor. Çözüm uzayının boyutu 2'dir, dolayısıyla $F$, $G_1$ ile $G_2$'nin bir birleşimidir. Bir tekil noktaya ait bir çözümü, başka bir tekil noktaya ait çözümlerin birleşimi olarak yazan bir formüle **bağlantı formülü** (connection formula) denir.

::: figure fig:hygf-connection {fig=n23-hygf-connection width=1}
$a = \frac13$, $b = \frac14$, $c = \frac56$ için @eq:hygf-ode denkleminin $(0, 1)$ üzerindeki çözümleri. Solda: 0'da basit bir davranışı olan iki çözüm, $F$ ve $z^{1/6} F(\frac12, \frac{5}{12}; \frac76; z)$. Sağda: 1'de basit bir davranışı olan $G_1$ ve $G_2$. Kalın $F$ eğrisi iki resimde de vardır ve $C_1 = 1.5104$ ve $C_2 = -0.5697$ ile $C_1 G_1 + C_2 G_2$'dir.
:::

::: theorem thm:hygf-connection-one (0 ile 1 arasındaki bağlantı) {lean="none: Mathlib has no connection formulas"}
$c \notin \{0, -1, -2, \dots\}$ ve $c - a - b \notin \mathbb{Z}$ olsun. $z \in D$ için
$$ F(a, b; c; z) = C_1 \, F(a, b; a + b - c + 1; 1 - z) + C_2 \, (1 - z)^{c - a - b} F(c - a, c - b; c - a - b + 1; 1 - z) $$ {#eq:hygf-connection-one}
Burada
$$ C_1 = \frac{\Gamma(c) \, \Gamma(c - a - b)}{\Gamma(c - a) \, \Gamma(c - b)} , \qquad C_2 = \frac{\Gamma(c) \, \Gamma(a + b - c)}{\Gamma(a) \, \Gamma(b)} . $$ {#eq:hygf-connection-coefficients}
:::

::: proof
Katsayılar boyuttan dolayı vardır. $\operatorname{Re}(c - a - b) > 0$ ise $C_1$'i 1'deki limitten, $\operatorname{Re}(c - a - b) < 0$ ise $C_2$'yi 1'deki büyümeden buluruz. Sonra özdeşlik teoremi iki sonucu da genişletir.

*Varlık.* $c' = a + b - c + 1$ bir tam sayı olmadığından $G_1$ ve $G_2$, $D$ üzerindeki çözümlerin bir tabanını oluşturur ($z$ yerine $1 - z$ ile @prop:hygf-ode, madde 3). Demek ki $F = A_1 G_1 + A_2 G_2$ olan tek bir $A_1$, $A_2$ sayı çifti vardır.

*$\operatorname{Re}(c - a - b) > 0$ durumu.* $(0, 1)$ boyunca $z \to 1$ yaparız. O zaman $G_1(z) \to 1$ ve $G_2(z) \to 0$'dır ve $F(a, b; c; z)$, @thm:hygf-gauss içindeki değere yakınsar. Demek ki $A_1 = C_1$'dir.

*$\operatorname{Re}(c - a - b) < 0$ durumu.* 0'a yakınsayan $(1 - z)^{a + b - c}$ ile çarparız. O zaman $G_1$'li terim 0'a, $G_2$'li terim $A_2$'ye, sol taraf ise @eq:hygf-growth-one gereğince $C_2$'ye yakınsar. Demek ki $A_2 = C_2$'dir.

*Bütün parametreler.* $a$, $b$ ve bir $z_0 \in D$ noktasını sabit tutarız. $\Omega$, teoremin izin verdiği bütün $c$'lerin kümesi olsun. O, ayrık bir kümesi çıkarılmış düzlemdir, dolayısıyla bağlantılıdır. $c \in \Omega$ için $A_1(c)$ ve $A_2(c)$ sayıları şu iki doğrusal denklemi çözer:
$$ A_1 G_1(z_0) + A_2 G_2(z_0) = F(a, b; c; z_0) , \qquad A_1 G_1'(z_0) + A_2 G_2'(z_0) = F'(a, b; c; z_0) . $$
Determinant 0 değildir. Aksi hâlde $G_1$ ve $G_2$'nin, katsayılarının ikisi birden 0 olmayan bir birleşimi $z_0$'da türeviyle birlikte sıfır olur ve @prop:hygf-ode ispatı gereğince $D$ üzerinde 0'dır. Fonksiyonların $z_0$'daki değerleri @thm:hygf-continuation gereğince $c$'ye göre holomorftur. Türevler de $c$'ye göre holomorftur, çünkü @eq:hygf-neighbors gereğince $z F' = a F(a + 1) - a F$'dir. Demek ki $A_1$ ve $A_2$, $\Omega$ üzerinde holomorftur. $c$'nin $C_1$ ve $C_2$ fonksiyonları da $\Omega$ üzerinde holomorftur. $\Omega$'nın bir yarı düzlemdeki parçasında $A_1 = C_1$ olduğunu ve başka bir yarı düzlemdeki parçasında $A_2 = C_2$ olduğunu biliyoruz. Özdeşlik teoremi gereğince iki eşitlik de $\Omega$ üzerinde geçerlidir.
:::

$a$ ya da $b$, $\{0, -1, -2, \dots\}$ içindeyse, bir polinom için olması gerektiği gibi, $C_2 = 0$'dır.

::: example ex:hygf-arcsin-connection (Bir üçgenin iki açısı)
$a = b = \frac12$ ve $c = \frac32$ için katsayılar $C_1 = \frac{\Gamma(3/2) \Gamma(1/2)}{\Gamma(1)^2} = \frac\pi2$ ve $C_2 = \frac{\Gamma(3/2) \Gamma(-1/2)}{\Gamma(1/2)^2} = -1$'dir. Burada $G_1 = F(\frac12, \frac12; \frac12; 1 - z) = z^{-1/2}$'dir. Euler dönüşümü şunu verir:
$$ G_2 = (1 - z)^{1/2} F \big( 1, 1; \tfrac32; 1 - z \big) = (1 - z)^{1/2} z^{-1/2} F \big( \tfrac12, \tfrac12; \tfrac32; 1 - z \big) = z^{-1/2} \arcsin \sqrt{1 - z} . $$
$\sqrt z$ ile çarpar ve $\arcsin \sqrt z = \frac\pi2 - \arcsin \sqrt{1 - z}$ elde ederiz. $z = \sin^2 \alpha$ için bu, bir dik üçgenin iki dar açısının toplamının $\frac\pi2$ olduğunu söyler.
:::

## Sonsuzdaki nokta

::: theorem thm:hygf-connection-infinity (0 ile sonsuz arasındaki bağlantı) {lean="none: Mathlib has no connection formulas"}
$c \notin \{0, -1, -2, \dots\}$ ve $a - b \notin \mathbb{Z}$ olsun. $z \in \mathbb{C} \setminus [0, \infty)$ için
$$ \begin{aligned} F(a, b; c; z) = {} & \frac{\Gamma(c) \, \Gamma(b - a)}{\Gamma(b) \, \Gamma(c - a)} \, (-z)^{-a} \, F \Big( a, a - c + 1; a - b + 1; \frac1z \Big) \\ & + \frac{\Gamma(c) \, \Gamma(a - b)}{\Gamma(a) \, \Gamma(c - b)} \, (-z)^{-b} \, F \Big( b, b - c + 1; b - a + 1; \frac1z \Big) . \end{aligned} $$ {#eq:hygf-connection-infinity}
:::

::: proof
$w = \frac{z}{z - 1}$ ve $u = 1 - w = \frac{1}{1 - z}$ olsun. $z \notin [0, \infty)$ için $w \in D$'dir, çünkü $w \in (-\infty, 0]$ olsaydı $z \in [0, 1)$ olurdu. Pfaff dönüşümünü, sonra $w$'de $a$, $c - b$, $c$ parametreleriyle @thm:hygf-connection-one teoremini kullanırız. Oradaki koşul $c - a - (c - b) = b - a \notin \mathbb{Z}$'dir. Sonuç şudur:
$$ \begin{aligned} F(a, b; c; z) = {} & \frac{\Gamma(c) \, \Gamma(b - a)}{\Gamma(b) \, \Gamma(c - a)} \, (1 - z)^{-a} F(a, c - b; a - b + 1; u) \\ & + \frac{\Gamma(c) \, \Gamma(a - b)}{\Gamma(a) \, \Gamma(c - b)} \, (1 - z)^{-b} F(b, c - a; b - a + 1; u) . \end{aligned} $$ {#eq:hygf-connection-pfaff}
Şimdi Pfaff dönüşümünü birinci satırdaki, $u$'nun fonksiyonuna uygularız. $\frac{u}{u - 1} = \frac1z$ ve $1 - u = \frac{-z}{1 - z}$'dir, dolayısıyla
$$ F(a, c - b; a - b + 1; u) = (1 - u)^{-a} F \Big( a, a - c + 1; a - b + 1; \frac1z \Big) . $$
$\operatorname{Log}(1 - z) + \operatorname{Log} \frac{-z}{1 - z} - \operatorname{Log}(-z)$ fonksiyonu $\mathbb{C} \setminus [0, \infty)$ üzerinde holomorftur ve $z < 0$ için 0'dır. Demek ki 0'dır ve $(1 - z)^{-a} (1 - u)^{-a} = (-z)^{-a}$'dır. Bu, @eq:hygf-connection-infinity eşitliğinin birinci satırıdır. $a$ ile $b$'nin yerlerini değiştirirsek ikinci satır çıkar.
:::

@eq:hygf-connection-pfaff formülü kendi başına da yararlıdır: değişkeni $\frac{1}{1 - z}$'dir. $a = b$ için iki formülün de bir logaritma içeren bir limiti vardır. @ex:hygf-far-left içindeki $\ln u$ çarpanının nedeni budur.

::: example ex:hygf-arctan (Arktanjant)
$\arctan x$'in serisi $\arctan x = x \, F(\frac12, 1; \frac32; -x^2)$ verir. $x > 0$ için @eq:hygf-connection-infinity içindeki katsayılar $\frac\pi2$ ve $-1$'dir. Sağdaki birinci fonksiyon $F(\frac12, 0; \frac12; -x^{-2}) = 1$'dir. Demek ki teorem $\arctan x = \frac\pi2 - \frac1x F(\frac12, 1; \frac32; -\frac{1}{x^2}) = \frac\pi2 - \arctan \frac1x$ olduğunu söyler.
:::

## Logaritmik durum

$c = a + b$ ise $G_1$ ve $G_2$ çözümleri eşittir ve $C_1$ ile $C_2$ katsayıları sonsuzdur. Buna rağmen formülün bir limiti vardır.

::: proposition prop:hygf-logarithm (Logaritmik durum) {lean="none: Mathlib has no connection formulas"}
$a$, $b$, $a + b$'nin hiçbiri $\{0, -1, -2, \dots\}$ içinde olmasın. $|1 - z| < 1$ olan $z \in D$ için
$$ F(a, b; a + b; z) = \frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} \sum_{n=0}^{\infty} \frac{(a)_n (b)_n}{(n!)^2} \big( d_n - \operatorname{Log}(1 - z) \big) (1 - z)^n , $$ {#eq:hygf-logarithm}
Burada $d_n = 2 \psi(n + 1) - \psi(a + n) - \psi(b + n)$'dir. Özel olarak, yalnızca $a$ ve $b$'ye bağlı öyle bir $C$ sabiti vardır ki $\frac12 \le x < 1$ için
$$ F(a, b; a + b; x) = -\frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} \big( \ln(1 - x) + \psi(a) + \psi(b) + 2 \gamma \big) + R(x) , \quad |R(x)| \le C (1 - x) |\ln(1 - x)| . $$ {#eq:hygf-logarithm-leading}
:::

::: proof
@thm:hygf-connection-one içinde $c = a + b + \varepsilon$ alır ve $\varepsilon \to 0$ yaparız. İki sonsuz terim birleşip bir fark bölümü oluşturur.

*$\varepsilon \ne 0$ için toplam.* $s = 1 - z$ olsun. $0 < \rho < 1$ olan $\rho$'yu o kadar küçük seçeriz ki $|\varepsilon| \le \rho$ için $a + \varepsilon$, $b + \varepsilon$ ve $a + b + \varepsilon$'un hiçbiri $\{0, -1, -2, \dots\}$ içinde olmaz. Yansıma formülü şunu verir:
$$ \frac{\Gamma(\varepsilon)}{(1 - \varepsilon)_n} = \frac{\Gamma(\varepsilon) \Gamma(1 - \varepsilon)}{\Gamma(n + 1 - \varepsilon)} = \frac{\pi}{\sin \pi \varepsilon} \cdot \frac{1}{\Gamma(n + 1 - \varepsilon)} , \qquad \frac{\Gamma(-\varepsilon)}{(1 + \varepsilon)_n} = -\frac{\pi}{\sin \pi \varepsilon} \cdot \frac{1}{\Gamma(n + 1 + \varepsilon)} . $$
Bunları @eq:hygf-connection-one içindeki iki seriye koyar ve bütün Pochhammer sembollerini $\Gamma$ ile yazarız. $0 < |\varepsilon| \le \rho$ için bu şunu verir:
$$ F(a, b; a + b + \varepsilon; z) = \frac{\Gamma(a + b + \varepsilon)}{\Gamma(a) \Gamma(b) \Gamma(a + \varepsilon) \Gamma(b + \varepsilon)} \cdot \frac{\pi}{\sin \pi \varepsilon} \, S(\varepsilon) , \qquad S(\varepsilon) = \sum_{n=0}^{\infty} \frac{h_n(\varepsilon)}{n!} \, s^n , $$
$$ h_n(\varepsilon) = \frac{\Gamma(a + n) \, \Gamma(b + n)}{\Gamma(n + 1 - \varepsilon)} - s^{\varepsilon} \, \frac{\Gamma(a + \varepsilon + n) \, \Gamma(b + \varepsilon + n)}{\Gamma(n + 1 + \varepsilon)} . $$

*$S$ serisi holomorftur.* $|\varepsilon| \le \rho$ için $|(a + \varepsilon)_n| \le (|a| + \rho)_n$ ve $|(1 \pm \varepsilon)_n| \ge (1 - \rho)_n$'dir. Demek ki şunu sağlayan bir $C'$ sabiti vardır:
$$ \frac{|h_n(\varepsilon)|}{n!} \, |s|^n \le C' \, \frac{(|a| + \rho)_n (|b| + \rho)_n}{(1 - \rho)_n \, n!} \, |s|^n . $$
Bu sınırların toplamı yakınsar, çünkü $|s| < 1$'dir. @thm:cif-weierstrass gereğince $S$, $|\varepsilon| < \rho$ için holomorftur ve her terimin türevini alabiliriz.

*Limit.* $h_n(0) = 0$'dır, dolayısıyla $S(0) = 0$'dır. $\Gamma$'nın logaritmik türevi $\psi$'dir ve bu şunu verir:
$$ h_n'(0) = \frac{\Gamma(a + n) \Gamma(b + n)}{n!} \big( \psi(n + 1) - \operatorname{Log} s - \psi(a + n) - \psi(b + n) + \psi(n + 1) \big) . $$
$\varepsilon \to 0$ iken $\frac{\pi}{\sin \pi \varepsilon} S(\varepsilon) \to S'(0) = \sum_n \frac{h_n'(0)}{n!} s^n$'dir. @thm:hygf-continuation gereğince sol taraf $F(a, b; a + b; z)$'ye yakınsar. Bu, @eq:hygf-logarithm eşitliğidir.

*Hata.* $\psi(1) = -\gamma$ olduğundan, $n = 0$ terimi @eq:hygf-logarithm-leading içindeki ana terimdir. $\frac12 \le x < 1$ ve $s = 1 - x \le \frac12$ olsun. O zaman $|\ln s| \ge \ln 2$'dir, dolayısıyla $|d_n - \ln s| \le \big( \frac{|d_n|}{\ln 2} + 1 \big) |\ln s|$'dir. $\psi(w + 1) = \psi(w) + \frac1w$'den $|d_n| \le C'' (n + 1)$ olduğunu görürüz. Demek ki $n \ge 1$ olan terimlerin toplamının mutlak değeri en çok şudur:
$$ s \, |\ln s| \, \bigg| \frac{\Gamma(a + b)}{\Gamma(a) \Gamma(b)} \bigg| \sum_{n=1}^{\infty} \frac{|(a)_n (b)_n|}{(n!)^2} \Big( \frac{C'' (n + 1)}{\ln 2} + 1 \Big) 2^{1-n} , $$
ve bu seri yakınsar.
:::

$a = b = \frac12$ için $\frac{\Gamma(1)}{\Gamma(1/2)^2} = \frac1\pi$ ve $\psi(\frac12) = -\gamma - 2 \ln 2$'dir. $x = k^2$ ve $k' = \sqrt{1 - k^2}$ ile $n = 0$ ve $n = 1$ terimleri şunu verir:
$$ K(k) = \ln \frac{4}{k'} + \frac{k'^2}{4} \Big( \ln \frac{4}{k'} - 1 \Big) + O \big( k'^4 |\ln k'| \big) \qquad (k \to 1^-) . $$ {#eq:hygf-k-logarithm}
@fig:hygf-logarithm, $K$'yi birinci terimle karşılaştırır.

::: figure fig:hygf-logarithm {fig=n23-hygf-logarithm width=0.85}
$K(k)$ fonksiyonu (kalın), birinci terim $\ln \frac{4}{k'}$ ve @eq:hygf-k-series serisinin altı teriminin toplamı. Yatay eksendeki ölçek $-\log_{10}(1 - k)$'dir, dolayısıyla $k$, $0.5$'ten $0.99999$'a kadar gider. Bu ölçekte $K$, 1'e yakın $k$ için neredeyse bir doğrudur.
:::

::: example ex:hygf-k-near-one (1 yakınında K integrali)
$k = 0.999$ olsun. O zaman $k'^2 = 0.001999$ ve $\ln \frac{4}{k'} = 4.4938485$'tir. Değer $K(0.999) = 4.4955964$'tür, dolayısıyla birinci terimin hatası $-0.00175$'tir. İkinci terimle hata $-1.9 \cdot 10^{-6}$'dır. $k^2$'ye göre seri, aynı doğruluk için 5000'den çok terim gerektirir.

@sec:hygf-opening kısmındaki sarkaç için $k' = \cos \frac{\theta_0}{2}$'dir. $\theta_0 = 175^\circ$'de birinci terim $T/T_0 \approx \frac2\pi \ln \frac{4}{k'} = 2.8766$ verir, değer ise $2.8777$'dir. $179^\circ$'de periyot $3.9 \, T_0$'dır. Genlik $180^\circ$'ye yaklaşırken periyot sonsuza ıraksar, ama yalnızca bir logaritma gibi. @fig:hygf-logarithm bu büyümeyi gösteriyor.
:::

$c - a - b$, 0'dan farklı bir tam sayıysa aynı yöntem işler. Sonuçta sonlu sayıda ek terim ve sonra logaritmalı bir seri vardır.

::: check chk:hygf-connection
1. $\int_0^{\pi/2} \sqrt{1 - k^2 \sin^2 \varphi} \, d\varphi$ integrali $\frac\pi2 F(-\frac12, \frac12; 1; k^2)$'dir. Gauss teoremine göre $k = 1$'deki değeri nedir ve @thm:hygf-connection-one uygulanır mı?
2. $x \to \infty$ iken $F(\frac13, 1; 2; -x)$ nasıl davranır? Baş terimi verin.
3. $x \to 1^-$ iken $F(1, 1; 2; x) + \ln(1 - x)$'in sabit terimini @eq:hygf-logarithm-leading ile bulun ve kapalı biçimle karşılaştırın.
:::
