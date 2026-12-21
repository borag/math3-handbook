---
title: "Green fonksiyonu"
source: content/N4-ordinary-differential-equations/07-boundary-value/03-bvp-green.md
source_hash: "1519b0ad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alternatifin ilk durumunda her $g$ sağ tarafının tek bir $y$ çözümü vardır ve $y$, $g$'ye doğrusal olarak bağlıdır. Bu kısım o doğrusal dönüşümü, homojen denklemin iki çözümünden kurulan bir çekirdekle, bir integral operatörü olarak yazar.

## Kuruluş

$Ly = y'' + p y' + q y$ olsun. Burada $p$, $q$ fonksiyonları $[a, b]$ üzerinde sürekli olsun ve koşullar ayrık ve homojen olsun:
$$ B_a y = \alpha_0 \, y(a) + \alpha_1 \, y'(a) = 0 , \qquad B_b y = \beta_0 \, y(b) + \beta_1 \, y'(b) = 0 . $$ {#eq:bvp-homogeneous-conditions}
Sıfırdan farklı $\gamma_a$, $\gamma_b$ verileri genelliği bozmaz: $w$, $B_a w = \gamma_a$ ve $B_b w = \gamma_b$ koşullarını sağlayan herhangi bir $C^2$ fonksiyonuysa, $y - w$ fonksiyonu sağ tarafı $g - L w$ ve koşulları homojen olan bir problemi çözer.

::: definition def:bvp-green (Green fonksiyonu)
$Ly = 0$ homojen probleminin @eq:bvp-homogeneous-conditions koşullarıyla yalnızca $y = 0$ çözümünün olduğunu varsayın. $G$, $[a, b] \times [a, b]$ karesi üzerinde sürekli bir fonksiyon olsun. Her sürekli $g$ için $Ly = g$ probleminin @eq:bvp-homogeneous-conditions koşullarıyla çözümü şu ise, $G$'ye problemin bir **Green fonksiyonu** (Green's function) denir:
$$ y(t) = \int_a^b G(t, s) \, g(s) \, ds . $$ {#eq:bvp-green-integral}
:::

::: lean def:bvp-green
:::

Böyle bir $G$ en çok bir tanedir. $G_1$ ve $G_2$ ikisi de bu özelliğe sahipse, sabit bir $t$ için $H(s) = G_1(t, s) - G_2(t, s)$ sürekli fonksiyonu her sürekli $g$ için $\int_a^b H g \, ds = 0$ sağlar. $g = H$ alınca $\int_a^b H^2 \, ds = 0$ olur, yani $H = 0$.

$G$'yi kurmak için $u$, $Lu = 0$, $u(a) = \alpha_1$, $u'(a) = -\alpha_0$ problemini çözsün. $v$ de $Lv = 0$, $v(b) = \beta_1$, $v'(b) = -\beta_0$ problemini çözsün. O zaman $u \ne 0$ fonksiyonu $a$ noktasındaki koşulu, $v \ne 0$ fonksiyonu $b$ noktasındaki koşulu sağlar. $u$ ve $v$ doğrusal bağımlı olsaydı, $u$ iki koşulu da sağlar ve homojen problemi çözerdi. Bu ise dışlanmıştır. Bu yüzden $W = u v' - u' v$ Wronskiyeni, @def:lvar-wronskian ve @thm:lvar-abel gereğince, $[a, b]$ üzerinde sıfır olmaz.

::: theorem thm:bvp-green (Ayrık bir problemin Green fonksiyonu)
@def:bvp-green varsayımı altında, $u$, $v$ ve $W$ yukarıdaki gibi olmak üzere, Green fonksiyonu vardır ve şudur:
$$ G(t, s) = \begin{cases} \dfrac{u(t) \, v(s)}{W(s)} , & a \le t \le s \le b , \\[2ex] \dfrac{u(s) \, v(t)}{W(s)} , & a \le s \le t \le b . \end{cases} $$ {#eq:bvp-green-formula}
Her $s \in (a, b)$ için $t \mapsto G(t, s)$ fonksiyonu $[a, s]$ ve $[s, b]$ üzerinde $Ly = 0$ denklemini çözer, iki koşulu da sağlar, $t = s$ noktasında süreklidir ve türevi orada $1$ kadar sıçrar:
$$ \partial_t G(s^+, s) - \partial_t G(s^-, s) = 1 . $$ {#eq:bvp-green-jump}
:::

::: proof
İki formül köşegen üzerinde aynı değeri verir, bu yüzden $G$ kare üzerinde süreklidir. Sürekli bir $g$ için @eq:bvp-green-integral integrali şudur:
$$ y(t) = v(t) A(t) + u(t) B(t) , \qquad A(t) = \int_a^t \frac{u g}{W} \, ds , \qquad B(t) = \int_t^b \frac{v g}{W} \, ds . $$
Analizin temel teoremine göre $A' = u g / W$ ve $B' = -v g / W$ olur, dolayısıyla şu bulunur:
$$ y' = v' A + u' B + \frac{v u g - u v g}{W} = v' A + u' B . $$
$u v' - u' v = W$ olduğundan, yeniden türev alınca şu bulunur:
$$ y'' = v'' A + u'' B + \frac{v' u g - u' v g}{W} = v'' A + u'' B + g , $$
$Lu = Lv = 0$ olduğundan bu, $Ly = A \, Lv + B \, Lu + g = g$ verir. $t = a$ için $A(a) = 0$ olduğundan $y(a) = B(a) u(a)$ ve $y'(a) = B(a) u'(a)$ olur, böylece $B_a y = B(a) \, B_a u = 0$ bulunur. Aynı biçimde $B(b) = 0$ olduğundan $B_b y = A(b) \, B_b v = 0$ olur. Demek ki $y$ bir çözümdür ve @thm:bvp-alternative gereğince tek çözümdür.

Sabit bir $s$ için $t \mapsto G(t, s)$ fonksiyonu $[a, s]$ üzerinde $u$'nun, $[s, b]$ üzerinde $v$'nin bir katıdır. Bu, denklemi ve koşulları verir. Türevin $t = s$ noktasındaki sıçraması $\frac{u(s) v'(s) - u'(s) v(s)}{W(s)} = 1$ olur.
:::

@eq:lvar-green formülündeki sabitlerin değişimi çekirdeği $s > t$ için sıfırdır: $t$ anındaki bir başlangıç değer probleminin çözümü yalnızca $t$'den önceki kuvvete bağlıdır. Bir sınır değer probleminin Green fonksiyonu ise köşegenin hiçbir yanında sıfır değildir. Çubuğun herhangi bir noktasındaki bir kaynak, her noktadaki sıcaklığı değiştirir.

Teoremin son cümlesi fiziksel bir yorum verir. $g$, $s$ civarında yoğunlaşmışsa ve $\int g = 1$ ise $y$, $G(\cdot, s)$'ye yakındır. Demek ki $G(\cdot, s)$, $s$ noktasındaki birim kaynağa verilen tepkidir: $s$'nin iki yanında homojen denklemin bir çözümüdür ve eğimi $s$ noktasında $1$ kadar sıçrar. Bu, 1828'de Green'in bir iletkenin yakınındaki birim yükün elektrik potansiyeli için ortaya attığı düşünceydi [@green1828].

## Tel ve çubuk

Fizikten gelen problemler genellikle $-y'' + q y = g$ biçiminde yazılır, böylece pozitif bir kaynak pozitif bir çözüm verir. Bu biçimdeki bir problem için, çözümü @eq:bvp-green-integral ile veren $G$ fonksiyonuna da Green fonksiyonu deriz. Bu fonksiyon, @thm:bvp-green teoreminin $y'' - q y$ için verdiği Green fonksiyonunun $-1$ katıdır ve @eq:bvp-green-jump eşitliğindeki sıçrama $-1$ olur.

::: example ex:bvp-green-tent ($-y''$ için Green fonksiyonu)
$[0, 1]$ üzerinde $y(0) = y(1) = 0$ koşullarıyla $-y'' = g$ olsun. $Ly = y''$ için kuruluş $u = -t$ ve $v = 1 - t$ verir. $u$ ve $v$ içindeki sabit çarpanlar @eq:bvp-green-formula formülünü değiştirmez, bu yüzden $u = t$ ve $v = t - 1$ alabiliriz. O zaman Wronskiyen $W = t \cdot 1 - 1 \cdot (t - 1) = 1$ olur. $-y''$ için Green fonksiyonu, @eq:bvp-green-formula formülünün $-1$ katıdır:
$$ G_0(t, s) = \begin{cases} t (1 - s) , & t \le s , \\ s (1 - t) , & s \le t . \end{cases} $$ {#eq:bvp-green-tent}
$t$'nin fonksiyonu olarak $G_0$ bir çadırdır: $0$'dan $t = s$ noktasındaki $s(1 - s)$ değerine $1 - s$ eğimiyle çıkar, sonra $-s$ eğimiyle $t = 1$ noktasında $0$'a iner. $g = 1$ için şu bulunur:
$$ \int_0^1 G_0(t, s) \, ds = (1 - t) \int_0^t s \, ds + t \int_t^1 (1 - s) \, ds = \frac{t (1 - t)}{2} , $$
Bu, @ex:bvp-rod örneğindeki sıcaklıktır. $[a, b]$ aralığında $-y''$ için Green fonksiyonu, $t \le s$ için $G_0(t, s) = \frac{(t - a)(b - s)}{b - a}$, $s \le t$ için $\frac{(s - a)(b - t)}{b - a}$'dır ve $\int_a^b G_0(t, s) \, ds = \frac12 (t - a)(b - t)$ olur.
:::

@fig:bvp-green içindeki resim üç çadırı, @fig:bvp-green-3d içindeki resim ise $G_0$'ı bütün kare üzerinde düzey eğrileriyle gösterir. Çubukta $G_0(t, s)$, $s$ noktasından bir birim ısı girdiğinde $t$ noktasındaki sıcaklıktır. Birim gerilim altındaki bir telde ise, $s$ noktasındaki birim noktasal yük altında telin biçimidir. Köşe bununla açıklanır.

::: figure fig:bvp-green {fig=n4-bvp-green width=1.0}
$[0, 1]$ üzerinde $y(0) = y(1) = 0$ koşullarıyla $-y''$ için $G_0(t, s)$ Green fonksiyonu, $s = 0.2$, $0.5$ ve $0.8$ için $t$'nin fonksiyonu olarak. Her grafik, köşesi $t = s$ noktasında olan bir çadırdır. Orada yüksekliği $s(1 - s)$'dir ve eğimi $1$ kadar düşer.
:::

::: figure fig:bvp-green-3d {fig=n4-bvp-green-3d width=0.6}
Birim kare üzerinde $c = 0.02$, $0.06$, $0.1$, $0.15$, $0.2$ ve $0.24$ için $G_0(t, s) = c$ düzey eğrileri. Her eğri, $t(1 - s) = c$ ve $s(1 - t) = c$ olan iki hiperbolden oluşur. Bunlar, $G_0$'ın sırtının bulunduğu $t = s$ köşegeninde bir köşeyle birleşir. $G_0(t, s) = G_0(s, t)$ olduğundan resim köşegene göre simetriktir.
:::

## Simetri

$G_0$ çekirdeği $t$ ve $s$ bakımından simetriktir. Nedeni operatörün biçimidir. İkinci mertebeden bir denklem, şöyle yazıldığında öz-eşlenik biçimdedir:
$$ L y = (P y')' + Q y , $$ {#eq:bvp-self-adjoint}
burada $P$, $C^1$ sınıfından ve $[a, b]$ üzerinde $P \ne 0$, $Q$ süreklidir. Her $y'' + p y' + q y = g$ denklemi, $P = e^{\int p}$ ile çarpıldıktan sonra bu biçimi alır. $C^2$ sınıfından $y$ ve $z$ için çarpım kuralı Lagrange özdeşliğini verir:
$$ (L y) z - y (L z) = \big( P (y' z - y z') \big)' . $$ {#eq:bvp-lagrange}
$y$ ve $z$ ikisi de $a$ noktasındaki ayrık koşulu sağlıyorsa, @prop:bvp-kernel-dimension ispatındaki gibi $(y(a), y'(a))$ ve $(z(a), z'(a))$ vektörleri bağımlıdır, dolayısıyla $y'(a) z(a) - y(a) z'(a) = 0$ olur. Aynısı $b$ için de geçerlidir. @eq:bvp-lagrange eşitliğinin integrali alınınca şu bulunur:
$$ \int_a^b (L y) \, z \, dt = \int_a^b y \, (L z) \, dt $$ {#eq:bvp-green-identity}
Bu eşitlik, @eq:bvp-homogeneous-conditions koşullarını sağlayan her $y$, $z$ için geçerlidir. $\langle y, z \rangle = \int_a^b y z \, dt$ iç çarpımıyla bu, $L$'nin bu fonksiyon uzayında, bir [[symmetric-matrix|simetrik matris]] ya da bir [[self-adjoint-operator|öz-eşlenik operatör]] gibi simetrik olduğunu söyler.

::: proposition prop:bvp-green-symmetric (Green fonksiyonu simetriktir)
$L$, @eq:bvp-self-adjoint öz-eşlenik biçiminde, koşullar da @eq:bvp-homogeneous-conditions ayrık koşulları olsun ve homojen problemin yalnızca $y = 0$ çözümü olsun. $u$ ve $v$ yukarıdaki gibiyse $C = P (u v' - u' v)$ sıfırdan farklı bir sabittir ve @eq:bvp-homogeneous-conditions koşullarıyla $Ly = g$ probleminin çözümü, @eq:bvp-green-integral formülünde şu $G$ alınarak elde edilir:
$$ G(t, s) = \frac{u\big( \min(t, s) \big) \, v\big( \max(t, s) \big)}{C} . $$
Özellikle $G(t, s) = G(s, t)$ olur.
:::

::: proof
$y = u$ ve $z = v$ için @eq:bvp-lagrange gereğince $P (u' v - u v')$ fonksiyonunun türevi $(Lu) v - u (Lv) = 0$ olur, yani $C$ sabittir. $P \ne 0$ ve $W \ne 0$ olduğundan $C \ne 0$ olur. $P$'ye bölününce $Ly = g$ denklemi $y'' + \frac{P'}{P} y' + \frac{Q}{P} y = \frac{g}{P}$ olur ve bu denklemin $u$, $v$, $W$ fonksiyonları aynıdır. @thm:bvp-green gereğince çözümü şudur:
$$ y(t) = \int_a^b \frac{u(\min(t, s)) \, v(\max(t, s))}{W(s)} \, \frac{g(s)}{P(s)} \, ds , $$
Burada $W(s) P(s) = C$ olur.
:::

::: lean prop:bvp-green-symmetric
:::

$g \mapsto y$ dönüşümü, çekirdeği sürekli olan $\mathcal{G} g(t) = \int_a^b G(t, s) g(s) \, ds$ integral operatörüdür. @thm:asc-integral-operator gereğince $C[a, b]$ üzerinde bir kompakt operatördür ve önermeye göre simetriktir: $\langle \mathcal{G} f, g \rangle = \langle f, \mathcal{G} g \rangle$. Böylece $Ly = g$ sınır değer problemi $y = \mathcal{G} g$ ile denktir. $Ly + \lambda y = g$ problemi de @def:cmap-integral-equation tanımındaki türden bir [[integral-equation|integral denklemi]] olan $y + \lambda \mathcal{G} y = \mathcal{G} g$ olur. Bölüm 8, özdeğer teorisini bu operatör üzerine kurar.

::: check chk:bvp-green
1. @eq:bvp-green-tent kullanarak $[0, 1]$ üzerinde $y(0) = y(1) = 0$ koşullarıyla $-y'' = t$ denklemini çözün ve $y(\frac12)$ değerini bulun.
2. $[0, 2]$ üzerinde Dirichlet koşullarıyla $-y''$ için Green fonksiyonunu yazın ve sıçramasını kontrol edin.
3. $[0, 1]$ üzerinde $y(0) = y(1) = 0$ koşullarıyla $y'' + t y' = g$ probleminin Green fonksiyonu simetrik midir? $P$ nedir?
:::
