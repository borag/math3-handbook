---
title: "Eğimi taşıyan karakteristikler"
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/02-phj-characteristics.md
source_hash: "e5a25307"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi birinci mertebeden bir denklemi en genel biçimiyle ele alıyoruz:
$$ F(\nabla u, u, x) = 0 , $$ {#eq:phj-general}
burada $F(p, z, x)$, bir $W \subseteq \mathbb{R}^n \times \mathbb{R} \times \mathbb{R}^n$ açık kümesi üzerinde $C^2$ sınıfından gerçek bir fonksiyondur. Bir $u$ çözümünün $(\nabla u(x), u(x), x) \in W$'yi sağladığı anlaşılır. $C^2$ sınıfından bir $c$ hızıyla eikonal denklemi için $F = \frac12 \big( |p|^2 - c(x)^{-2} \big)$ alabiliriz.

Kuazi doğrusal bir denklemde katsayılar bir yön verir. Burada başta görünen bir yön yoktur, bu yüzden denklemin türevini alırız. $u$, $C^2$ sınıfından olsun. @eq:phj-general denkleminin $x_i$'ye göre türevi şudur:
$$ \sum_{j=1}^n F_{p_j} u_{x_j x_i} + F_z u_{x_i} + F_{x_i} = 0 . $$ {#eq:phj-differentiated}
Bu denklem ikinci türevlere göre doğrusaldır ve $u_{x_i}$ için, yönü $D_pF$ olan bir taşıma denklemidir. Bu yüzden bu yönü izleriz.

::: proposition prop:phj-characteristics (Karakteristik sistem) {lean="none: needs the symmetry of the second derivatives along a curve with the chain rule for F(Du, u, x), a long computation not done here"}
$u$, bir $N \subseteq \mathbb{R}^n$ açık kümesi üzerinde @eq:phj-general denkleminin bir $C^2$ çözümü, $x(s)$ de $N$'de $x' = D_pF(\nabla u(x), u(x), x)$'in bir çözümü olsun. O zaman $z(s) = u(x(s))$ ve $p(s) = \nabla u(x(s))$, $x(s)$ ile birlikte şunları sağlar:
$$ x' = D_pF , \qquad z' = p \cdot D_pF , \qquad p' = -D_xF - pF_z , $$ {#eq:phj-system}
burada $F$'nin türevleri $(p(s), z(s), x(s))$ noktasında alınır.
:::

::: proof
Birinci denklem varsayım gereğince sağlanır. Zincir kuralı $z' = \nabla u \cdot x' = p \cdot D_pF$ ve $p_i' = \sum_j u_{x_i x_j} x_j' = \sum_j u_{x_i x_j} F_{p_j}$ verir. İkinci türevlerin simetrisi ve @eq:phj-differentiated gereğince bu, $-F_{x_i} - F_z p_i$'dir.
:::

@eq:phj-system sisteminde $2n + 1$ fonksiyon için $2n + 1$ denklem vardır ve $u$ sistemde görünmez. Demek ki onu, $u$'yu bilmeden önce çözebiliriz. $F$ fonksiyonu her çözüm boyunca sabittir, çünkü
$$ \frac{d}{ds} F(p, z, x) = D_pF \cdot (-D_xF - pF_z) + F_z \, p \cdot D_pF + D_xF \cdot D_pF = 0 . $$ {#eq:phj-constant}

::: definition def:phj-strip (Karakteristik şerit)
@eq:phj-system sisteminin $F(p(s), z(s), x(s)) = 0$ olan bir $(x(s), z(s), p(s))$ çözümüne @eq:phj-general denkleminin bir **karakteristik şerit**i (characteristic strip) denir.
:::

::: lean def:phj-strip
:::

$(x(s), z(s))$ noktası $\mathbb{R}^{n+1}$'de bir eğri boyunca ilerler ve $p(s)$, bu noktadan geçen küçük bir düzlem parçasının eğimidir. $z' = p \cdot x'$ denklemi, eğrinin bu düzlemlere teğet olduğunu söyler. Demek ki parçalar, @fig:phj-strip içindeki resimde olduğu gibi, bir yüzeyin dar bir şeridi olacak biçimde birbirine uyar.

::: figure fig:phj-strip {fig=n9-phj-strip width=0.8}
$u(0, y) = y^2$ ile $u_x u_y = u$'nun karakteristik şeritleri. Kalın eğri, $y$ ekseninin üzerinde, $\frac12 \le y \le \frac32$ için $z = y^2$ başlangıç eğrisidir. Dört noktasından birer karakteristik başlar: $\eta = 0.6, 0.9, 1.2, 1.5$ ve $0 \le s \le 0.45$ ile $x = 2\eta(e^s - 1)$, $y = \frac{\eta}{2}(e^s + 1)$, $z = \eta^2 e^{2s}$. Her küçük düzlem parçasının eğimi $p(s)$'dir. $z$ ekseni $0.4$ çarpanıyla çizilmiştir.
:::

## Bir yüzey üzerindeki veriler

@sec:pfo-quasilinear kısmındaki gibi, veriler bir $x = \gamma(y)$, $y \in V \subseteq \mathbb{R}^{n-1}$ yüzeyi üzerinde $u(\gamma(y)) = g(y)$ ile verilir. Sistemi başlatmak için $q(y) = \nabla u(\gamma(y))$ eğimine de ihtiyacımız var. Veriler onu kısıtlar: $u(\gamma(y)) = g(y)$'nin $y_j$'ye göre türevi ve denklem şunları verir:
$$ q(y) \cdot \frac{\partial \gamma}{\partial y_j}(y) = \frac{\partial g}{\partial y_j}(y) \quad (1 \le j \le n - 1) , \qquad F(q(y), g(y), \gamma(y)) = 0 . $$ {#eq:phj-admissible}
$q(y)$'nin $n$ bileşeni için olan bu $n$ denklemin hiç çözümü olmayabilir ya da birkaç çözümü olabilir. $|\nabla u| = 1$ ve bir doğru üzerinde $u = 0$ için iki çözüm vardır, bunlar iki birim normaldir: cephe iki yandan birine doğru ilerleyebilir. Demek ki bir $y_0$ noktasındaki eğim verilere aittir.

::: theorem thm:phj-local (Yerel varlık ve teklik) {lean="none: Mathlib has no method of characteristics for a fully nonlinear first-order equation"}
$n \ge 2$ olsun; $F$, $W$ üzerinde $C^2$ sınıfından olsun; $\gamma \colon V \to \mathbb{R}^n$ ve $g \colon V \to \mathbb{R}$, $V \subseteq \mathbb{R}^{n-1}$ açık kümesi üzerinde $C^2$ sınıfından olsun. $y_0 \in V$ olsun ve $p_0 \in \mathbb{R}^n$, $(p_0, g(y_0), \gamma(y_0)) \in W$ olmak üzere, $y_0$'da $q(y_0)$'ın yerine konduğunda @eq:phj-admissible denklemlerini sağlasın. Sütunları aşağıdakiler olan $n \times n$ matrisin
$$ \frac{\partial \gamma}{\partial y_1}(y_0) , \; \dots , \; \frac{\partial \gamma}{\partial y_{n-1}}(y_0) , \; D_pF\big( p_0, g(y_0), \gamma(y_0) \big) $$ {#eq:phj-noncharacteristic}
tersinir olduğunu varsayın. O zaman, $y_0 \in V_0$ olan bir $V_0 \subseteq V$ açık kümesi ve $\gamma(V_0) \subseteq N$ olan bir $N \subseteq \mathbb{R}^n$ açık kümesi vardır ki tek bir $C^2$ $u \colon N \to \mathbb{R}$ fonksiyonu, $N$'de @eq:phj-general denklemini, $y \in V_0$ için $u(\gamma(y)) = g(y)$'yi ve $\nabla u(\gamma(y_0)) = p_0$'ı sağlar.
:::

::: proof
@thm:pfo-local ile karşılaştırıldığında yeni olan nokta Adım 3'tür.

Adım 1: $y_0$ yakınındaki eğimler. $G(q, y) \in \mathbb{R}^n$'nin bileşenleri, $j < n$ için $q \cdot \gamma_{y_j}(y) - g_{y_j}(y)$ ve $F(q, g(y), \gamma(y))$ olsun. $\gamma$ ve $g$, $C^2$ sınıfından olduğu için $G$, $C^1$ sınıfındandır ve $G(p_0, y_0) = 0$'dır. $G$'nin $q$'ya göre $(p_0, y_0)$'daki türevi @eq:phj-noncharacteristic matrisinin devriğidir, dolayısıyla tersinirdir. @thm:implicit-function gereğince, bir $V_1 \ni y_0$ açık yuvarı üzerinde $G(q(y), y) = 0$ ve $q(y_0) = p_0$ olan bir $C^1$ $q$ fonksiyonu vardır. $V_1$'i, $y$'de $q(y)$ ile kurulan @eq:phj-noncharacteristic matrisi bütün $y \in V_1$'ler için tersinir olacak kadar küçük alırız.

Adım 2: $u$ fonksiyonu ve bir $p$ alanı. $y \in V_1$ için $(X, Z, P)(y, s)$, @eq:phj-system sisteminin $s = 0$'daki değeri $(\gamma(y), g(y), q(y))$ olan çözümü olsun. $F$, $C^2$ sınıfından olduğundan sistemin sağ tarafı $C^1$ sınıfındandır. @cor:dep-ck gereğince $X, Z, P$, $V_1 \times \{0\}$ yakınında $(y, s)$'ye göre $C^1$ sınıfındandır. $X$'in $(y_0, 0)$'daki türevi @eq:phj-noncharacteristic matrisidir. @thm:inverse-function gereğince, $y_0$ çevresinde bir $V_0 \subseteq V_1$ açık yuvarı ve bir $\varepsilon > 0$ vardır ki $X$, $B = V_0 \times (-\varepsilon, \varepsilon)$'u birebir olarak bir $N$ açık kümesinin üzerine gönderir. Türev $B$'nin her noktasında tersinirdir ve ters $C^1$ sınıfındandır. $N$ üzerinde $u = Z \circ X^{-1}$ ve $p = P \circ X^{-1}$ olsun. İkisi de $C^1$ sınıfındandır ve @eq:phj-constant gereğince $B$ üzerinde $F(P, Z, X) = 0$'dır.

Adım 3: $p = \nabla u$. Sistem $Z_s = P \cdot X_s$'yi içerir. $j < n$ için $r_j = Z_{y_j} - P \cdot X_{y_j}$'nin de $B$ üzerinde $0$ olduğunu ileri sürüyoruz. $s = 0$'da bu, @eq:phj-admissible denklemlerinin birinci parçasıdır. Sistem gereğince $X_s$ ve $Z_s$ türevleri $(y, s)$'nin $C^1$ fonksiyonlarıdır. Demek ki $X_{y_j}(y, s) = \gamma_{y_j}(y) + \int_0^s (X_s)_{y_j} \, d\sigma$'dır (@lem:li-differentiate-under) ve $X_{y_j}$'nin $s$'ye göre türevi $(X_s)_{y_j}$'dir. Aynısı $Z$ için de geçerlidir. Demek ki $\partial_s r_j = (P \cdot X_s)_{y_j} - P_s \cdot X_{y_j} - P \cdot (X_s)_{y_j} = P_{y_j} \cdot X_s - P_s \cdot X_{y_j}$ olur. $X_s = D_pF$ ve $P_s = -D_xF - PF_z$'yi, sonra da $F(P, Z, X) = 0$'ın $y_j$'ye göre türevini yerine koyarız:
$$ \partial_s r_j = P_{y_j} \cdot D_pF + D_xF \cdot X_{y_j} + F_z P \cdot X_{y_j} = -F_z Z_{y_j} + F_z P \cdot X_{y_j} = -F_z r_j . $$
Bu, $s$'ye göre, başlangıç değeri $0$ olan doğrusal bir diferansiyel denklemdir, dolayısıyla $r_j = 0$'dır.

Şimdi $u(X(y, s)) = Z(y, s)$'nin türevini alın. $n$ parametrenin her biri için $\nabla u(X) \cdot \partial X = \partial Z = P \cdot \partial X$ elde ederiz. $n$ tane $\partial X$ vektörü $\mathbb{R}^n$'nin bir tabanıdır, dolayısıyla $\nabla u(X) = P$, yani $N$ üzerinde $\nabla u = p$'dir.

Adım 4: $u$ bir çözümdür. $p$, $C^1$ sınıfından olduğundan $u$, $C^2$ sınıfındandır. $x = X(y, s)$'de $F(\nabla u, u, x) = F(P, Z, X) = 0$'dır. Ayrıca $u(\gamma(y)) = Z(y, 0) = g(y)$ ve $\nabla u(\gamma(y_0)) = q(y_0) = p_0$'dır.

Adım 5: teklik. $v$, $N$ üzerinde bu özelliklere sahip başka bir $C^2$ çözüm olsun. $\tilde q(y) = \nabla v(\gamma(y))$ eğimleri $G(\tilde q(y), y) = 0$'ı sağlar ve $\tilde q(y_0) = p_0$'dır. $\tilde q(y) = q(y)$ olan $y \in V_0$'ların kümesi $V_0$'da kapalıdır ve boş değildir. Aynı zamanda açıktır: bu kümenin bir $y_1$ noktasının yakınında, $(q(y_1), y_1)$'deki kapalı fonksiyon teoremi, $G(\cdot, y) = 0$'ın $q(y_1)$ yakınında yalnızca bir çözümü olduğunu söyler. $V_0$ yuvarı bağlantılı olduğundan $\tilde q = q$'dur. Şimdi $x(s)$, $x(0) = \gamma(y)$ ile $x' = D_pF(\nabla v(x), v(x), x)$'i çözsün. @prop:phj-characteristics gereğince $(x, v(x), \nabla v(x))$, $(\gamma(y), g(y), q(y))$ başlangıç değeriyle @eq:phj-system sistemini çözer. Teklik gereğince (@lem:exu-uniqueness), var olduğu sürece $(X, Z, P)(y, s)$'dir. $|s| < \varepsilon$ için vardır, çünkü @thm:pfo-local ispatının Adım 4'ündeki gibi, $x(s)$ daha küçük her aralık üzerinde $N$'nin kompakt bir alt kümesinde kalır. Demek ki $B$ üzerinde $v(X(y, s)) = Z(y, s) = u(X(y, s))$ ve $v = u$ olur.
:::

::: example ex:phj-product (İki türevin çarpımı)
Düzlemde $u(0, y) = y^2$ ile $u_x u_y = u$'yu ele alın. Burada $F = p_1p_2 - z$'dir ve sistem şudur:
$$ x' = p_2 , \quad y' = p_1 , \quad z' = 2p_1p_2 , \quad p_1' = p_1 , \quad p_2' = p_2 . $$
$(0, \eta)$ noktasında veriler $p_2 = 2\eta$, denklem ise $p_1p_2 = \eta^2$ verir, dolayısıyla $\eta \ne 0$ için $p_1 = \frac{\eta}{2}$'dir. @eq:phj-noncharacteristic matrisinin sütunları $(0, 1)$ ve $(p_2, p_1)$, determinantı $-2\eta \ne 0$'dır. Sistemin çözümü şudur:
$$ x = 2\eta (e^s - 1) , \qquad y = \tfrac{\eta}{2} (e^s + 1) , \qquad z = \eta^2 e^{2s} . $$
$\frac x2 + 2y = 2\eta e^s$ olduğundan $u = z = \frac{1}{16} (x + 4y)^2$ elde ederiz. Kontrol: $u_x u_y = \frac{x + 4y}{8} \cdot \frac{x + 4y}{2} = u$.
:::

Kuazi doğrusal bir denklem için $F = a(x, z) \cdot p - c(x, z)$'dir. O zaman @eq:phj-system sisteminin ilk iki denklemi, $p$ olmadan, $x' = a$ ve $z' = c$'dir ve @def:pfo-characteristic-system tanımına geri dönmüş oluruz. Orada $C^1$ veriler yetiyordu. Burada eğim başlangıç değerinin bir parçasıdır ve $y$'ye göre $C^1$ sınıfından olmalıdır, dolayısıyla veriler $C^2$ sınıfından olmalıdır.

::: check chk:phj-characteristics
1. $u_{x_1} + (u_{x_2})^2 = 0$ için @eq:phj-system sistemini yazın.
2. @eq:phj-admissible, $u(x, 0) = x$ ile $u_x^2 + u_y^2 = 4$ için hangi $q$ eğimlerine izin verir? $u(x, 0) = 3x$ ile hangilerine?
:::
