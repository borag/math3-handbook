---
title: "Çözümler"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/solutions.md
source_hash: "f58c2568"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:otex-opening
1. Sabit genişleme $C = \lambda(D) = 4\pi$ verir. $F = f(z') g(z_n)$ için sabit $\lVert g \rVert^2$'dir ve en küçük değeri $1 / K_D(0, 0)$'dır. $A^2(D)$'deki bir fonksiyon 1 noktasına genişler. Demek ki $K_D$, $D(1, 2)$ diskinin çekirdeğidir ve $K_D(0, 0) = \frac{1}{\pi} \cdot \frac{4}{(4 - 1)^2} = \frac{4}{9\pi}$'dir. Bu, $C = \frac94 \pi$ verir. Daha küçük hiçbir $C$ yeterli değildir: hemen her $z'$ için $\lvert f(z') \rvert^2 \le K_D(0, 0) \int_D \lvert F(z', \cdot) \rvert^2 \, d\lambda$'dır ve $z'$ üzerinden integral alıyoruz.
2. $\lvert F \rvert^2$'nin integrali sonluysa hemen her $z'$ için $F(z', \cdot) \in A^2(\mathbb{C})$'dir. Büyük disklerde @eq:hsev-l2-mean gereğince bu uzay $\{0\}$'dır. Demek ki $f = F(\cdot, 0) = 0$'dır. $f \ne 0$ için hiçbir genişlemenin normu sonlu değildir.
:::

::: answer chk:otex-statement
1. $F(0) = 1$ ve $\int_D \lvert F \rvert^2 \, d\lambda \le \pi / c_D(0)^2$ olan bir $F \in \mathcal{O}(D)$ vardır.
2. $V$, $D \setminus \{0\}$ üzerinde verilen fonksiyon olsun. Orada alt harmoniktir. $v \le 0$ olduğundan $\frac12$'de $-\infty$'a gider. 0'da en çok bir sabit artı $\varepsilon \log \lvert z \rvert$'dir, dolayısıyla orada da $-\infty$'a gider. $\lvert z \rvert = 1$ çemberinde üst limitleri en çok 0'dır, çünkü $\lvert z - \frac12 \rvert \le \frac32$'dir. Demek ki maksimum ilkesi gereğince $V \le 0$'dır ve $\varepsilon \to 0$, $z \ne 0$ için $v \le \log \lvert z \rvert$ verir. 0'da, @prop:otex-green önermesinin 1. maddesindeki gibi, $v$'nin değeri $-\infty$'dur.
3. Genel olarak hayır. @ex:otex-ball içindeki yuvar üzerinde, küçük $\varepsilon$ için $1 + \varepsilon w$ fonksiyonlarının normunun karesi de $\pi^2$'den küçüktür. Üst sınır mümkün olan en küçük normsa $F$ tek türlü belirlidir, çünkü genişlemeler kapalı bir afin alt uzay oluşturur.
:::

::: answer chk:otex-functions
1. $s(2) = 1 + e^{-2} = 1.13534$'tür. Demek ki $h(2) = -0.1269$ ve $g(2) = -0.1269 + \log(1 - e^{-2}) = -0.2723$'tür.
2. $h(t) \to \infty$ ve $s'(t) \to 0$'dır. İspat yalnızca $t \ge t_0$ için olan değerleri kullanır ve orada bütün fonksiyonlar her sınırlı aralıkta sınırlıdır.
3. $h_T$, $t \ge T + 1$ için sabittir, dolayısıyla integrali alınan fonksiyon orada pozitif bir sabittir. $h$ için integrali alınan fonksiyon $s(t)$'dir ve $\infty$'a gider. Demek ki o integral de sonsuzdur.
:::

::: answer chk:otex-two-weights
1. $\lvert \alpha \rvert_\varphi^2 e^{-\varphi}$'nin integrali sonludur ve $L^2(\Omega, \varphi) = L^2(\Omega, \varphi - \psi)$'dir. Üçüncü bir yer $N < \infty$'dur; bu, $N$'yi çıkarmamıza izin verir.
2. O zaman $\lvert \alpha + u \, \bar\partial \psi \rvert_\varphi^2$ karesinde $2 \operatorname{Re} \langle \alpha, u \, \bar\partial \psi \rangle_\varphi$ karışık terimi vardır. Onu yalnızca bir kayıpla sınırlayabiliriz ve o zaman sabit keskin değildir.
3. $P$, $L^2(\Omega, \varphi)$'nin, holomorf fonksiyonlarının alt uzayı üzerine ortogonal izdüşümü olmak üzere $u = \chi - P \chi$'dir.
:::

::: answer chk:otex-proof
1. $S$ üzerinde $G = -\infty$ ve $t = \infty$'dur, dolayısıyla orada $\Phi = -\infty$'dur. @thm:otex-two-weight pürüzsüz bir ağırlık gerektirir.
2. $h_T$ büyük $t$ için sabittir. Demek ki @eq:otex-left içindeki ağırlık $e^t$ çarpanının tamamını içerir ve bu en az $C \lvert z_n \rvert^{-2}$'dir.
3. $E_T$'nin ikinci çarpanında: $\zeta$'dan $\omega$'ya değişken değiştirmesi $\lvert \zeta'(0) \rvert^2 = c_D(0)^{-2}$ verir.
4. En küçük sayı hacim olan $\pi^n$'dir. Sonuç $R \ge 2 \sqrt n$ gerektirir ve $(4 \pi n)^n$ verir. İspatının $D = \Delta$ ile adımları $\pi^n$ verir.
:::

::: answer chk:otex-suita
1. $G_D$'yi bir supremum olarak tanımladık. Teoremin ispatı $G \le 0$'ı ve kutuptaki davranışı kullanır, ama hiçbir sınır değeri kullanmaz.
2. Evet. $\Delta \setminus \{ \frac12 \}$ üzerine kontrol sorusundaki gibi, çıkardığımız nokta ne Green fonksiyonunu ne de çekirdeği değiştirir. Demek ki iki taraf da $\Delta$ için olanla aynıdır.
3. $T(z) = r/z$ olsun. Bu, $A$'nın kendi üzerine biholomorf bir dönüşümüdür ve $v \mapsto v \circ T$, $\mathcal{G}_{T(a)}$'yı $\mathcal{G}_a$ üzerine götürür. Demek ki $G_A(z, a) = G_A(T(z), T(a))$'dır ve $\lvert T'(a) \rvert = r / \lvert a \rvert^2$ ile $c_A(a) = \lvert T'(a) \rvert \, c_A(r/a)$'dır.
:::

::: answer chk:otex-siu
1. Sayı $\frac2m \lfloor \frac m2 \rfloor$'dir. Bu, $0, 1, \frac23, 1$ verir.
2. $\nu \ge 0$ olduğundan $E_0(\varphi) = \Omega$'dır. $\{ \nu(\varphi, x) > 0 \}$ kümesi analitik olmayabilir: @ex:otex-dense içinde bütün $a_j$'leri içerir, ama $\Delta$ değildir.
3. @eq:otex-siu-sets içinde. Lelong sayılarındaki kayıp $\frac{2n}{m}$'dir ve 0'a yaklaşmak zorundadır. @eq:otex-demailly içindeki sabitler bir Lelong sayısını değiştirmez, ama yuvarın $r$ yarıçapı $\frac{2n}{m}$ çarpanıyla girer.
:::

::: answer chk:otex-multiplier
1. $(z_1^2)$. $z_1$'e göre @ex:otex-phi-m içindeki integraller ve Tonelli teoremi gereğince $z_1^2$ idealdedir. $f$ idealdeyse 0 yakınındaki hemen her $z_2$ için, dolayısıyla hepsi için, $f(\cdot, z_2)$, $z_1^2$ ile bölünür.
2. $\log(\lvert z_1 \rvert^2 + \lvert z_2 \rvert^2)$ için $e^{-\varphi} = \lvert z \rvert^{-2}$ integrallenebilirdir. $2 \log \lvert z_1 \rvert$ için $e^{-\varphi} = \lvert z_1 \rvert^{-2}$ fonksiyonu integrallenebilir değildir.
3. $u$'nun $x$'teki filizinin $\mathfrak{m}_x^{k+1}$'de olmasını zorunlu kılar. Demek ki $F$ ve $f$'nin $x$'te derecesi $k$ olan Taylor polinomu aynıdır.
:::

::: answer chk:otex-variation
1. $C r^2$ ile $\log N$'nin ortalaması en çok $\log(C/\pi)$'dir. Bu sayı $r \to 0$ için 0'a yaklaşmaz ve ortalamalar için olan eşitsizlikte bir hata kalır.
2. $\Omega_t$, yarıçapı $e^{\operatorname{Re} t}$ olan disktir. Demek ki değer $-\log \pi - 2 \operatorname{Re} t$'dir ve bu harmonik bir fonksiyondur.
3. $-\log(\pi (1 + \lvert t \rvert^2))$'dir. @eq:plsh-levi-chi gereğince ya da elle, bunun $\partial_t \bar\partial_t$'si $-(1 + \lvert t \rvert^2)^{-2} < 0$'dır. Demek ki alt harmonik değildir ve @thm:otex-berndtsson gereğince $\Omega$ sözde dışbükey değildir.
:::

## Alıştırmalar

::: solution exr:otex-disc-two
Burada $D = D(0, 2)$'dir, dolayısıyla @ex:otex-disc gereğince $c_D(0) = \frac12$'dir ve sabit $4 \pi$'dir. $\Omega = \Delta^{n-1} \times D(0, 2)$ ve $f = 1$ olsun. @ex:otex-product gereğince her $F$ genişlemesi için $\int_\Omega \lvert F \rvert^2 \, d\lambda \ge 4 \pi \int_{\Omega'} \lvert f \rvert^2 \, d\lambda$'dır. Demek ki daha küçük hiçbir sayı yeterli değildir.
:::

::: solution exr:otex-capacity-disc
$T(z) = (z - b) / R$ dönüşümü $D$'yi $\Delta$ üzerine götürür. $\Delta$'nın $\mathcal{G}_{T(a)}$ kümesindeki $v$ fonksiyonları ile $D$'nin $\mathcal{G}_a$ kümesindeki $v \circ T$ fonksiyonları birbirine karşılık gelir. Demek ki $G_D(z, a) = G_\Delta(T(z), T(a))$'dır. $\lvert T(z) - T(a) \rvert = \lvert z - a \rvert / R$ olduğundan @eq:otex-disc-capacity şunu verir:
$$ c_D(a) = \frac1R \, c_\Delta \Bigl( \frac{a - b}{R} \Bigr) = \frac{1}{R} \cdot \frac{1}{1 - \lvert a - b \rvert^2 / R^2} = \frac{R}{R^2 - \lvert a - b \rvert^2} . $$
$b = \frac12$ ve $R = 1$ için $c_D(0) = \frac43$ ve $\pi / c_D(0)^2 = \frac{9}{16} \pi$ elde ederiz. Bu, $\lambda(D) = \pi$'den küçüktür. Demek ki burada sabit genişleme en iyisi değildir.
:::

::: solution exr:otex-lelong-three
@ex:otex-lelong gereğince birinci sayı, $z^2 w$'nin 0'daki mertebesidir ve 3'tür. İkinci fonksiyon için $r \le 1$ ile $\lvert z \rvert^2 + \lvert w \rvert^2 \le r^2$ olsun. $\lvert z \rvert^2 + \lvert w \rvert^4$'ün maksimumu $r^2$'dir, dolayısıyla $S(r) = 2 \log r$'dir ve sayı 2'dir. Üçüncü fonksiyonun 0'daki değeri 0'dır, dolayısıyla sayısı 0'dır.

$w \ne 0$ olan bir $(0, w)$ noktasında $z^2 w$'nin mertebesi 2'dir. $z \ne 0$ olan $(z, 0)$'da 1'dir. $z w \ne 0$ olan noktalarda 0'dır. Demek ki $E_1 = \{ z w = 0 \}$, $E_2 = \{ z = 0 \}$ ve $E_3 = \{ 0 \}$'dır. @thm:otex-siu teoreminin söylediği gibi üçü de analitiktir.
:::

::: solution exr:otex-three-log
$x \ne 0$ için $\lvert z \rvert^{-3}$ fonksiyonu $x$ yakınında sınırlıdır, dolayısıyla ideal $\mathcal{O}_x$'tir. 0'da, mertebesi $k$ olan bir $f \not\equiv 0$ filizi, $c > 0$ ile $c \lvert z \rvert^k \le \lvert f \rvert \le C \lvert z \rvert^k$'yi sağlar. Kutupsal koordinatlarda
$$ \int_{\lvert z \rvert < s} \lvert z \rvert^{2k - 3} \, d\lambda = 2 \pi \int_0^s \varrho^{2k - 2} \, d\varrho $$
integrali ancak ve ancak $k \ge 1$ ise sonludur. Demek ki $\mathcal{I}(3 \log \lvert z \rvert)_0 = (z)$'dir. Bu, Kısım 12.8'deki $\lfloor \frac32 \rfloor = 1$ sayısıyla uyuşur.
:::

::: solution exr:otex-conformal
$v$, $D'$'nün $\mathcal{G}_{\Phi(a)}$ kümesinde olsun. @prop:plsh-calculus önermesinin 5. maddesi gereğince $v \circ \Phi$ alt harmoniktir ve en çok 0'dır. $a$ yakınındaki $z \ne a$ için şu geçerlidir:
$$ v(\Phi(z)) - \log \lvert z - a \rvert = \bigl( v(\Phi(z)) - \log \lvert \Phi(z) - \Phi(a) \rvert \bigr) + \log \Bigl\lvert \frac{\Phi(z) - \Phi(a)}{z - a} \Bigr\rvert . $$
Birinci terim üstten sınırlıdır. İkincisi $\log \lvert \Phi'(a) \rvert$'ya yaklaşır ve $\Phi'(a) \ne 0$'dır. Demek ki $v \circ \Phi \in \mathcal{G}_a$'dır. Ters dönüşüm öteki yönü verir. O hâlde $G_D(z, a) = G_{D'}(\Phi(z), \Phi(a))$'dır. $\log \lvert z - a \rvert$'yı çıkarıyor ve $z \to a$ alıyoruz. Aynı ayrışım $c_D(a) = c_{D'}(\Phi(a)) \, \lvert \Phi'(a) \rvert$ verir.

@thm:berg-transform gereğince $K_D(a, a) = \lvert \Phi'(a) \rvert^2 \, K_{D'}(\Phi(a), \Phi(a))$'dır. Demek ki $c^2 / (\pi K)$ oranı $a$'da ve $\Phi(a)$'da aynıdır. $D$ basit bağlantılıysa @thm:rmt-riemann-mapping $D$'den $\Delta$ üzerine biholomorf bir dönüşüm verir. @ex:otex-disc-equality gereğince oran $\Delta$ üzerinde 1'dir.
:::

::: solution exr:otex-ellipsoid
$w = 0$ dilimi $\Delta$'dır. $\Omega$ kümesi ve 1 fonksiyonu $w \mapsto e^{i\theta} w$ dönmeleri altında değişmez. @ex:otex-ball içindeki gibi, bir genişlemenin bu dönmeler üzerinden ortalaması, normu daha büyük olmayan bir genişlemedir ve $w$'nin hiçbir kuvvetini içermez. Demek ki en iyi genişleme 1'dir ve normunun karesi $\lambda(\Omega)$'dır. Sabit $z$ için $w$ değişkeni, alanı $\pi (1 - \lvert z \rvert^2)^{1/m}$ olan bir diski tarar. $x = \lvert z \rvert^2$ ile şu geçerlidir:
$$ \lambda(\Omega) = \pi^2 \int_0^1 (1 - x)^{1/m} \, dx = \frac{m}{m + 1} \, \pi^2 . $$
$\Omega$ üzerinde $\lvert w \rvert < 1$'dir, dolayısıyla $D = \Delta$ alıyoruz. Teoremin üst sınırı $\pi \int_\Delta d\lambda = \pi^2$'dir. Oran $\frac{m}{m+1}$'dir ve $m \to \infty$ için 1'e yaklaşır. O zaman bölgeler $\Delta^2$'ye büyür ve orada üst sınır bir eşitliktir.
:::

::: solution exr:otex-ball-center
$B_n$'nin iki noktasının uzaklığı 2'den küçüktür ve 2, mümkün olan en küçük $R$'dir. Demek ki üst sınır $(4 \pi)^n$'dir. @ex:otex-centers gereğince mümkün olan en küçük sayı $\lambda(B_n) = \pi^n / n!$ hacmidir. Oran $4^n \, n!$'dir. $4^n$ çarpanı $R$'nin kaba seçiminden gelir, çünkü burada $D(0, 1)$ diskleri yeterlidir. $n!$ çarpanı biçimden gelir: yuvar, $\Delta^n$ polidiskinden çok daha küçüktür.
:::

::: solution exr:otex-codimension
*İfade.* $\Omega' = \{ x \in \mathbb{C}^{n-k} : (x, 0) \in \Omega \}$ ve $\varphi \in \operatorname{PSH}(\Omega)$ olsun. $f \in \mathcal{O}(\Omega')$ olsun ve $\lvert f \rvert^2 e^{-\varphi(x, 0)}$'ın $\Omega'$ üzerindeki integrali sonlu olsun. O zaman $F(x, 0) = f(x)$ olan ve şunu sağlayan bir $F \in \mathcal{O}(\Omega)$ vardır:
$$ \int_\Omega \lvert F \rvert^2 e^{-\varphi} \, d\lambda \le \prod_{j=1}^k \frac{\pi}{c_{D_j}(0)^2} \int_{\Omega'} \lvert f(x) \rvert^2 e^{-\varphi(x, 0)} \, d\lambda(x) . $$

*İspat.* $0 \le i \le k$ için $\Omega^{(i)}$, $(y, 0) \in \Omega$ olan bütün $y \in \mathbb{C}^{n-k+i}$'lerin kümesi ve $\varphi^{(i)}(y) = \varphi(y, 0)$ olsun. @prop:plsh-operations önermesinin 4. maddesi gereğince $\Omega^{(i)}$ sözde dışbükeydir ve @prop:plsh-calculus önermesinin 5. maddesi gereğince $\varphi^{(i)}$ çoklu alt harmoniktir. Ayrıca $\Omega^{(i)} \subseteq \mathbb{C}^{n-k+i-1} \times D_i$'dir ve $\Omega^{(i)}$'nin, son koordinatı 0 olan dilimi $\Omega^{(i-1)}$'dir. @thm:otex-extension teoremini $i = 1, \ldots, k$ için uyguluyoruz. $i$ numaralı adım $\pi / c_{D_i}(0)^2$ çarpanına mal olur.

*Sabit.* $D_j = D(0, R_j)$ diskleri için sabit $\prod \pi R_j^2$'dir ve bu en iyi sayıdır. $E = D_1 \times \cdots \times D_k$ ve $\Omega = \Delta^{n-k} \times E$ olsun. Normu sonlu olan bir $F$ genişlemesi için $E$ polidiski üzerinde @eq:hsev-l2-mean, hemen her $x$ için $\lvert f(x) \rvert^2 \prod \pi R_j^2 \le \int_E \lvert F(x, \cdot) \rvert^2 \, d\lambda$ verir. $x$ üzerinden integral alıyoruz.
:::

::: solution exr:otex-monomial
$f \in \mathcal{I}(\varphi)_0$ olsun ve 0 çevresinde, üzerinde $\lvert f \rvert^2 e^{-\varphi}$'nin integrallenebilir olduğu küçük bir $P$ bidiski üzerinde $f = \sum c_{ij} z^i w^j$ olsun. Ağırlık yalnızca $\lvert z \rvert$ ve $\lvert w \rvert$'ye bağlıdır. Farklı tek terimliler her simit üzerinde ortogonaldir, dolayısıyla açılara göre Parseval formülü gereğince şu geçerlidir:
$$ \int_P \lvert f \rvert^2 e^{-\varphi} \, d\lambda = \sum_{i,j} \lvert c_{ij} \rvert^2 \int_P \lvert z^i w^j \rvert^2 e^{-\varphi} \, d\lambda . $$
Demek ki $c_{ij} \ne 0$ olan her tek terimli idealdedir.

*Hangi tek terimliler?* $x = \lvert z \rvert^2$ ve $y = \lvert w \rvert^2$ ile, $x^i y^j / (x^a + y^b)$'nin çeyrek düzlemde 0 yakınındaki integralini soruyoruz. $Q = (0, 1)^2$ ve $\delta(x, y) = (2^{-1/a} x, 2^{-1/b} y)$ olsun. $\delta$ dönüşümü $x^a + y^b$'yi 2'ye böler. Demek ki $\delta^k(Q \setminus \delta(Q))$ üzerindeki integral şudur:
$$ 2^{-k \kappa} \int_{Q \setminus \delta(Q)} \frac{x^i y^j}{x^a + y^b} \, dx \, dy , \qquad \kappa = \frac{i + 1}{a} + \frac{j + 1}{b} - 1 . $$
$Q \setminus \delta(Q)$ üzerinde payda en az $\frac12$'dir, dolayısıyla son integral sonlu ve pozitiftir. $k \ge m$ için bu kümeler $\delta^m(Q)$'yu örter. O hâlde ancak ve ancak $\kappa > 0$ ise $z^i w^j \in \mathcal{I}(\varphi)_0$'dır.

*Üreteçler.* $N$, $\kappa > 0$ olan bütün $(i, j)$'lerin kümesi olsun. $(i, j) \in N$ ise $(i + 1, j)$ ve $(i, j + 1)$ de $N$'dedir. $(i_0, 0) \in N$ olan bir $i_0$ seçin ve $i < i_0$ için $j_i$, $(i, j) \in N$ olan en küçük $j$ olsun. $f$'nin terimlerini topluyoruz:
$$ f = \sum_{i < i_0} z^i w^{j_i} f_i(w) + z^{i_0} f_{i_0}(z, w) $$
burada $f_i$'ler yakınsak serilerdir. Demek ki $\kappa > 0$ olan tek terimliler ideali üretir. $a = 2$ ve $b = 3$ için $(0, 0)$ çiftinde $\frac12 + \frac13 < 1$'dir, ama $(1, 0)$ ve $(0, 1)$, $N$'dedir. Demek ki ideal $\mathfrak{m}_0$'dır.
:::

::: solution exr:otex-max-ideal
$\varphi \ge \varphi_j$ olduğundan $\lvert f \rvert^2 e^{-\varphi} \le \lvert f \rvert^2 e^{-\varphi_j}$'dir. Demek ki $j = 1, 2$ için $\mathcal{I}(\varphi_j) \subseteq \mathcal{I}(\varphi)$'dir ve iki idealin toplamı her $x$'te $\mathcal{I}(\varphi)_x$ idealinin içindedir.

Örnek için 0 noktasına bakıyoruz. $z$ filizi $\mathcal{I}(2 \log \lvert z \rvert)_0$'dadır. $f$, $z$ ile bölünmüyorsa $f(0, w) \not\equiv 0$'dır. Demek ki 0 yakınında $f(0, w) \ne 0$ olan $(0, w)$ noktaları vardır ve $\lvert f \rvert^2 / \lvert z \rvert^2$ bunların yakınında integrallenebilir değildir. O hâlde iki ideal $(z)$ ve $(w)$'dir ve toplamları $\mathfrak{m}_0$'dır. Ama maksimum için şu geçerlidir:
$$ e^{-\varphi} = \frac{1}{\max(\lvert z \rvert^2, \lvert w \rvert^2)} \le \frac{2}{\lvert z \rvert^2 + \lvert w \rvert^2} , $$
ve $\mathbb{C}^2$'nin kutupsal koordinatlarında sağ tarafın bir yuvar üzerindeki integrali sonlu $2 \int_0^s \varrho^{-2} \, 2 \pi^2 \varrho^3 \, d\varrho$ sayısıdır. Demek ki $\mathcal{I}(\varphi)_0 = \mathcal{O}_0$'dır ve eşitlik yoktur.
:::

::: solution exr:otex-product-integral
$a_j / A$ sayıları pozitiftir ve toplamları 1'dir. Ağırlıklı geometrik ve aritmetik ortalama arasındaki eşitsizlik gereğince şu geçerlidir:
$$ \prod_{j=1}^N \lvert z - z_j \rvert^{-a_j} = \prod_{j=1}^N \bigl( \lvert z - z_j \rvert^{-A} \bigr)^{a_j / A} \le \sum_{j=1}^N \frac{a_j}{A} \, \lvert z - z_j \rvert^{-A} . $$
Demek ki üst sınırı, $\zeta \in \mathbb{C}$ olmak üzere, bir $\lvert z - \zeta \rvert^{-A}$ çarpanı için göstermek yeterlidir. $\Delta$ ve $\Delta' = D(\zeta, 1)$ disklerinin alanları eşittir, dolayısıyla $\Delta \setminus \Delta'$ ve $\Delta' \setminus \Delta$'nın alanları da eşittir. Birinci küme üzerinde $\lvert z - \zeta \rvert^{-A} \le 1$'dir, ikinci küme üzerinde en az 1'dir. O hâlde şu geçerlidir:
$$ \int_\Delta \lvert z - \zeta \rvert^{-A} \, d\lambda \le \int_{\Delta'} \lvert z - \zeta \rvert^{-A} \, d\lambda = 2 \pi \int_0^1 \varrho^{1 - A} \, d\varrho = \frac{2 \pi}{2 - A} . $$
Bütün $z_j$'ler 0 ise iki taraf eşittir. Bu, @lem:otex-one lemmasının ispatındaki Jensen eşitsizliği adımıdır; burada ölçü sonlu sayıda noktadadır.
:::

::: solution exr:otex-line-restriction
$S(r)$ ve $S_L(r)$, $\varphi$'nin $\mathbb{C}^n$'de ve $L$'de $\lvert z - x \rvert \le r$ üzerindeki maksimumları olsun. O zaman $S_L(r) \le S(r)$'dir. $r < 1$ için $\log r$ sayısı negatiftir, dolayısıyla $S_L(r) / \log r \ge S(r) / \log r$'dir. $r \to 0$ limiti iddiayı verir.

$f = z^2 - w^3$ için 0'daki sayı 2'dir. $(\alpha, \beta) \ne 0$ ile bütün $(\alpha \tau, \beta \tau)$'ların doğrusu üzerinde $f = \alpha^2 \tau^2 - \beta^3 \tau^3$'tür. $\tau = 0$'daki mertebe $\alpha \ne 0$ için 2, $\alpha = 0$ için 3'tür. Demek ki eşitsizlik yalnızca, sivri noktalı eğrinin teğeti olan $z = 0$ doğrusu için kesindir.
:::

::: solution exr:otex-constants
*Madde 1.* @lem:otex-ode lemmasının ispatı son adımına kadar $s$ için hiçbir formül kullanmaz. Burada $h'' = ((s')^2 - s s'') / s^2 > 0$ ve $g' = s''/s' - s'/s = -h'' s / s'$'dir. Demek ki şunlar geçerlidir:
$$ 1 - \frac{(g')^2}{h''} = \frac{s s''}{(s')^2} , \qquad e^{2g - h + t} = \frac{(s')^2}{s^2} \cdot s \, e^t = \frac{(s')^2 e^t}{s} . $$
Çarpım $s'' e^t$'dir. Bu, ancak ve ancak $s'' = e^{-t}$ ise bütün $t$'ler için 1'dir ve bu, $s = e^{-t} + A t + B$ demektir. O zaman $s' = A - e^{-t}$ ve $s'' + s' = A$'dır.

*Madde 2.* @lem:otex-tail lemmasının ispatında integral en çok $1/q$'dur. $\eta \to 0$ için $q$'nun alt sınırı şuna yaklaşır:
$$ \lvert h'(T) \rvert \, e^{h(T) - 2 g(T)} = \frac{s'}{s} \cdot \frac1s \cdot \frac{s^2}{(s')^2} = \frac{1}{s'(T)} . $$
Demek ki her $\varepsilon > 0$ için, integrali en çok $s'(T) + \varepsilon = A - e^{-T} + \varepsilon$ olan fonksiyonlar vardır. $T \to \infty$ için üst sınır $A$ olur ve o zaman $A$, @eq:otex-extension içindeki sabitin bir çarpanıdır.

*Madde 3.* Bütün $t > 0$ için $s'(t) = A - e^{-t} > 0$ olmasından, $t \to 0$ için $A \ge 1$ elde ederiz. $A = 1$ olsun. $s$ pozitif olduğundan 0'daki $1 + B$ limiti en az 0'dır. Demek ki $B \ge -1$'dir. Ayrıca şu ifade
$$ (s')^2 - s s'' = (1 - e^{-t})^2 - (e^{-t} + t + B) \, e^{-t} = 1 - (2 + B + t) \, e^{-t} $$
bütün $t > 0$ için pozitiftir. $t \to 0$ için bu, $1 - (2 + B) \ge 0$ verir, dolayısıyla $B \le -1$'dir. O hâlde $B = -1$'dir. Bu, @eq:otex-hg içindeki $s$ fonksiyonudur.
:::

::: solution exr:otex-annulus-numbers
Program @eq:otex-annulus-capacity çarpımını ve $t = \lvert a \rvert^2$ ile @eq:berg-annulus serisini kullanır.

```go file=examples/N15/extension/extension.go region=annulus
// Capacity2 is the square of the logarithmic capacity of the annulus
// r < |z| < 1 with respect to a point with |a| = x.
func Capacity2(r, x float64) float64 {
    q, y := r*r, x*x
    num, den := 1.0, 1-y
    for p := q; p > 1e-18*y; p *= q {
        num *= (1 - p) * (1 - p)
        den *= (1 - p*y) * (1 - p/y)
    }
    c := math.Exp(math.Log(x)*math.Log(x)/-math.Log(r)) * num / den
    return c * c
}

// PiKernel is π times the Bergman kernel of the annulus at such a point.
func PiKernel(r, x float64) float64 {
    q, y := r*r, x*x
    sum := -1 / (2 * math.Log(r))
    for k := 1.0; ; k++ {
        term := k / (1 - math.Pow(q, k)) * (math.Pow(y, k) + math.Pow(q/y, k))
        if sum += term; term < 1e-17*sum {
            return sum / y
        }
    }
}
```

$r = 0.2$ ve $\lvert a \rvert = \sqrt r$ için $c_A(a)^2 = 4.76261$ ve $\pi K_A(a, a) = 4.76297$ verir, dolayısıyla oran $0.99992$'dir.

*Limit.* $\lvert a \rvert^2 = r$ ve $q = r^2$ olsun. @eq:otex-annulus-capacity içindeki üstel çarpan $\exp \bigl( \frac14 \log \frac1r \bigr) = r^{-1/4}$'tür ve paydaki çarpım en çok 1'dir. $P(r)$'nin çarpanları $1 - r$ ile $k \ge 1$ için $1 - r^{2k+1}$ ve $1 - r^{2k-1}$'dir, dolayısıyla şu geçerlidir:
$$ P(r) = \prod_{k=0}^\infty (1 - r^{2k+1})^2 \ge \Bigl( 1 - \sum_{k=0}^\infty r^{2k+1} \Bigr)^2 = \Bigl( 1 - \frac{r}{1 - r^2} \Bigr)^2 . $$
$r \le \frac14$ için bu en az $(\frac{11}{15})^2 > \frac12$'dir. Demek ki $c_A(a)^2 \le 4 r^{-1/2}$'dir. @eq:berg-annulus içinde bütün terimler pozitiftir ve birincisi $\pi K_A(a, a) \ge \frac{1}{2 r \log(1/r)}$ verir. Birlikte şunu elde ederiz:
$$ \frac{c_A(a)^2}{\pi K_A(a, a)} \le 8 \sqrt r \, \log \frac1r \to 0 \qquad \text{şunun için: } r \to 0 . $$
$r = 10^{-6}$ için program yaklaşık $0.0276$ oranını verir.
:::

::: solution exr:otex-lean
Lean'de `log` ve bölmenin bütün gerçek sayılar için değerleri vardır, dolayısıyla üç fonksiyon $\mathbb{R}$ üzerinde tanımlıdır. Özdeşlik $t > 0$ gerektirir. @lem:otex-ode lemmasının ispatını izliyoruz. `two_weights` lemması önce iki türevi, sonra üstel çarpanı hesaplar ve `deriv (deriv h) t` ile bölme nedeniyle $h'' > 0$'ı kullanır.

```lean
import Mathlib.Analysis.SpecialFunctions.Log.Deriv
import Mathlib.Analysis.SpecialFunctions.ExpDeriv

open Real

/-- The function `s`, with `s'' = exp (-t)`. -/
noncomputable def s (t : ℝ) : ℝ := t + exp (-t) - 1
noncomputable def h (t : ℝ) : ℝ := -log (s t)
noncomputable def g (t : ℝ) : ℝ := h t + log (1 - exp (-t))

theorem s_pos {t : ℝ} (ht : 0 < t) : 0 < s t := by
  have := add_one_lt_exp (neg_ne_zero.mpr ht.ne')
  unfold s; linarith

theorem one_sub_pos {t : ℝ} (ht : 0 < t) : 0 < 1 - exp (-t) := by
  have : exp (-t) < 1 := by simpa using ht
  linarith

theorem hasDerivAt_e (t : ℝ) : HasDerivAt (fun x => exp (-x)) (-exp (-t)) t := by
  simpa using (hasDerivAt_neg t).exp

theorem hasDerivAt_s (t : ℝ) : HasDerivAt s (1 - exp (-t)) t := by
  rw [sub_eq_add_neg]
  exact ((hasDerivAt_id' t).add (hasDerivAt_e t)).sub_const 1

theorem hasDerivAt_h {t : ℝ} (ht : 0 < t) : HasDerivAt h (-((1 - exp (-t)) / s t)) t :=
  ((hasDerivAt_s t).log (s_pos ht).ne').neg

theorem two_weights {t : ℝ} (ht : 0 < t) :
    (1 - deriv g t ^ 2 / deriv (deriv h) t) * exp (2 * g t - h t + t) = 1 := by
  have hs := s_pos ht
  have hu := one_sub_pos ht
  have hu' : HasDerivAt (fun x => 1 - exp (-x)) (exp (-t)) t := by
    simpa using (hasDerivAt_e t).const_sub 1
  -- the derivatives of `g` and of `h'`
  have hg : deriv g t = -((1 - exp (-t)) / s t) + exp (-t) / (1 - exp (-t)) :=
    ((hasDerivAt_h ht).add (hu'.log hu.ne')).deriv
  have hh : deriv (deriv h) t
      = -((exp (-t) * s t - (1 - exp (-t)) * (1 - exp (-t))) / s t ^ 2) := by
    have heq : deriv h =ᶠ[nhds t] fun x => -((1 - exp (-x)) / s x) := by
      filter_upwards [eventually_gt_nhds ht] with x hx using (hasDerivAt_h hx).deriv
    rw [heq.deriv_eq]
    exact ((hu'.div (hasDerivAt_s t) hs.ne').neg).deriv
  -- the exponential factor
  have he : exp (2 * g t - h t + t) = (1 - exp (-t)) ^ 2 / (s t * exp (-t)) := by
    have : 2 * g t - h t + t
        = log (1 - exp (-t)) + log (1 - exp (-t)) - log (s t) - (-t) := by
      unfold g h; ring
    rw [this, exp_sub, exp_sub, exp_add, exp_log hu, exp_log hs]
    field_simp
  -- `h'' > 0`, from `1 + t < exp t`
  have hn : 0 < (1 - exp (-t)) ^ 2 - exp (-t) * s t := by
    have h1 := add_one_lt_exp ht.ne'
    have h2 : exp t * exp (-t) = 1 := by rw [← exp_add]; simp
    have h3 := mul_lt_mul_of_pos_right h1 (exp_pos (-t))
    unfold s; nlinarith
  rw [hg, hh, he]
  have hpos := exp_pos (-t)
  generalize exp (-t) = e at *
  generalize s t = S at *
  rw [show -((1 - e) / S) + e / (1 - e) = -((1 - e) ^ 2 - e * S) / (S * (1 - e)) by
      field_simp; ring,
    show -((e * S - (1 - e) * (1 - e)) / S ^ 2) = ((1 - e) ^ 2 - e * S) / S ^ 2 by ring]
  generalize hD : (1 - e) ^ 2 - e * S = D at *
  have h1 := hs.ne'
  have h2 := hu.ne'
  have h3 := hpos.ne'
  have h4 := hn.ne'
  field_simp
  linear_combination hD
```

`heq.deriv_eq` adımı gereklidir, çünkü `deriv h` yalnızca pozitif sayılar için bilinir. Onun formülü $t$'nin bir komşuluğunda geçerlidir ve bu, ikinci türev için yeterlidir.
:::

::: solution exr:otex-prekopa
*Bölge.* $\Omega$, bütün $j$'ler için $z_j \ne 0$ ve $\operatorname{Re} \tau \in I$ olan bütün $(z, \tau) \in \mathbb{C}^n \times \mathbb{C}$'lerin kümesi olsun. Bu, düzlemdeki açık kümelerin koordinat fonksiyonları altındaki ters görüntülerinin bir kesişimidir, dolayısıyla @prop:plsh-operations gereğince sözde dışbükeydir. Şunu alalım:
$$ \Phi(z, \tau) = \varphi(\log \lvert z_1 \rvert, \ldots, \log \lvert z_n \rvert, \operatorname{Re} \tau) + 2 \sum_{j=1}^n \log \lvert z_j \rvert . $$
Dışbükey $\varphi$ fonksiyonu süreklidir ve altında kalan bütün afin fonksiyonların supremumudur. Afin bir fonksiyon için birinci terim $\sum p_j \log \lvert z_j \rvert + p_0 \operatorname{Re} \tau + C$'dir ve bu, yerel olarak holomorf bir fonksiyonun gerçek kısmıdır. Demek ki @prop:plsh-calculus önermesinin 2. maddesi gereğince $\Phi$ çoklu alt harmoniktir.

*Dilimler.* Bütün dilimler $\Omega_\tau = (\mathbb{C} \setminus \{0\})^n$'dir. $z_j = e^{x_j + i \theta_j}$ ile Lebesgue ölçüsü $\prod e^{2 x_j} \, dx_j \, d\theta_j$'dir. Bu çarpan ile $\Phi$'nin ikinci terimi birbirini götürür. Demek ki şu geçerlidir:
$$ \int_{\Omega_\tau} e^{-\Phi(z, \tau)} \, d\lambda(z) = (2\pi)^n J(\operatorname{Re} \tau) . $$

*Genişleme.* Değerleri $[-\infty, \infty)$'da olan $v(\tau) = - \log J(\operatorname{Re} \tau)$ fonksiyonunu alalım. @thm:mct-fatou gereğince $J$ alttan yarı süreklidir, dolayısıyla $v$ üstten yarı süreklidir. $\tau_0$'da @lem:otex-area-means eşitsizliğini gösteriyoruz. $v(\tau_0) = -\infty$ ise geçerlidir. Demek ki $J(\operatorname{Re} \tau_0) < \infty$ olsun ve $r > 0$, $\overline{D}(\tau_0, r)$ üzerinde $\operatorname{Re} \tau \in I$ olacak kadar küçük olsun. @thm:otex-extension teoremini, son koordinat $\tau - \tau_0$ ve $f = 1$ olmak üzere, $\Omega$'nın $D(\tau_0, r)$ üzerindeki parçasına uyguluyoruz. Sonuç, $F(z, \tau_0) = 1$ olan ve şunu sağlayan bir $F$'dir:
$$ \int \lvert F \rvert^2 e^{-\Phi} \, d\lambda \le \pi r^2 \, (2\pi)^n J(\operatorname{Re} \tau_0) . $$

*Dönmeler üzerinden bir ortalama.* Bölge ve $\Phi$, $z_j \mapsto e^{i\theta_j} z_j$ altında değişmez. Demek ki $F$'nin bütün bu dönmeler üzerinden ortalaması, Cauchy-Schwarz eşitsizliği gereğince, aynı üst sınırı sağlar ve dilim üzerinde 1'dir. Bu ortalama holomorftur ve yalnızca $\lvert z_1 \rvert, \ldots, \lvert z_n \rvert$'ye ve $\tau$'ya bağlıdır. Tek değişkenli, yalnızca mutlak değere bağlı olan holomorf bir fonksiyon sabittir. O hâlde ortalama, $F_0(\tau_0) = 1$ olan bir $F_0(\tau)$ fonksiyonudur ve şu geçerlidir:
$$ \frac{1}{\pi r^2} \int_{D(\tau_0, r)} \lvert F_0(\tau) \rvert^2 J(\operatorname{Re} \tau) \, d\lambda(\tau) \le J(\operatorname{Re} \tau_0) . $$

*Logaritmalar.* @thm:otex-berndtsson teoreminin ispatının 4. adımındaki gibi logaritma alıyor ve Jensen eşitsizliğini kullanıyoruz. $F_0$ fonksiyonu yalnızca açık disk üzerinde holomorftur, bu nedenle önce logaritmaların integrallenebilir olduğunu gösteriyoruz. $\varphi$ fonksiyonu süreklidir, dolayısıyla $x \in [0, 1]^n$ ve $\tau \in \overline{D}(\tau_0, r)$ için $\varphi(x, \operatorname{Re} \tau) \le C$'dir. O hâlde disk üzerinde $J(\operatorname{Re} \tau) \ge e^{-C}$'dir ve $\lvert F_0 \rvert^2$ integrallenebilirdir. 4. adımdaki gibi $\log \lvert F_0 \rvert^2$ integrallenebilirdir. $\log J$ de öyledir, çünkü şu geçerlidir:
$$ -C \le \log J \le \lvert F_0 \rvert^2 J - \log \lvert F_0 \rvert^2 . $$
Yine 4. adımdaki gibi $\log \lvert F_0 \rvert^2$'nin disk üzerindeki ortalaması en az $\log \lvert F_0(\tau_0) \rvert^2 = 0$'dır. Demek ki $\log J(\operatorname{Re} \tau)$'nun ortalaması en çok $\log J(\operatorname{Re} \tau_0)$'dır ve bu, $v$ için olan eşitsizliktir. @lem:otex-area-means gereğince $v$ alt harmoniktir.

*Dışbükeylik.* Her yerde $v = -\infty$ ise $I$ üzerinde $J = \infty$'dur. Aksi hâlde $v_\varepsilon$ yumuşatılmış fonksiyonları pürüzsüz ve alt harmoniktir ve yalnızca $t = \operatorname{Re} \tau$'ya bağlıdır. Böyle bir fonksiyon için $4 \, \partial \bar\partial v_\varepsilon$, $t$'ye göre ikinci türevdir. Demek ki $v_\varepsilon$, $t$'ye göre dışbükeydir ve @prop:plsh-subharmonic önermesinin 6. maddesi gereğince $v$'ye azalır. O hâlde $-\log J$, dışbükey fonksiyonların bir limitidir ve dışbükeydir. $I$'nın en az bir noktasında $-\infty$ değerini alsaydı dışbükeylik gereğince $I$'nın tamamında $-\infty$ olurdu. Demek ki $J$, $I$ üzerinde sonludur.
:::

::: solution exr:otex-openness
*Madde 1.* Merkezi çıkarılmış küçük bir disk üzerinde $\psi = \varphi - \nu \log \lvert z \rvert$ olsun. $\log \lvert z \rvert$ harmonik olduğundan bu fonksiyon orada alt harmoniktir. @lem:otex-lelong lemmasının 2. maddesi gereğince $\psi$, 0 yakınında üstten sınırlıdır. $\psi(0)$, $z \to 0$ için $\psi(z)$'nin üst limiti olsun. O zaman $\psi$ üstten yarı süreklidir.

$\overline{D}(0, s)$ küçük bir disk olsun. $h$ onun üzerinde sürekli, içeride harmonik ve çember üzerinde $h \ge \psi$ olsun. $\varepsilon > 0$ için $\psi - h + \varepsilon \log(\lvert z \rvert / s)$ fonksiyonu $0 < \lvert z \rvert < s$ için alt harmoniktir. 0'da $-\infty$'a gider ve çember üzerindeki üst limitleri en çok 0'dır. Demek ki en çok 0'dır ve $\varepsilon \to 0$, $z \ne 0$ için $\psi \le h$ verir. O zaman $\psi(0) \le h(0)$'dır ve $h(0)$, $h$'nin çember üzerindeki ortalamasıdır. @eq:plsh-regular gereğince $h$'yi çember üzerinde $\psi$'ye azaltabiliriz. Demek ki $\psi(0)$ en çok $\psi$'nin ortalamasıdır ve $\psi$, 0 yakınında alt harmoniktir.

Maksimum ilkesi gereğince $\varphi$'nin ya da $\psi$'nin $\lvert z \rvert \le r$ üzerindeki maksimumu, çember üzerindeki maksimumudur da. Demek ki $S_\psi(r) = S_\varphi(r) - \nu \log r$'dir ve $\log r$'ye bölüyoruz. Bu, $\nu(\psi, 0) = \nu - \nu = 0$ verir.

*Madde 2.* $0 \le \nu - 2k < 2$'dir. $p \, (\nu - 2k) < 2$ olan bir $p > 1$ seçin ve $\frac1p + \frac1{p'} = 1$ olsun. Küçük bir disk üzerinde Hölder eşitsizliği gereğince şu geçerlidir:
$$ \int \lvert z^k \rvert^2 e^{-\varphi} \, d\lambda = \int \lvert z \rvert^{-(\nu - 2k)} e^{-\psi} \, d\lambda \le \Bigl( \int \lvert z \rvert^{-p(\nu - 2k)} \, d\lambda \Bigr)^{1/p} \Bigl( \int e^{-p' \psi} \, d\lambda \Bigr)^{1/p'} . $$
Birinci integral $p$'nin seçimi gereğince sonludur. $p' \psi$ fonksiyonunun Lelong sayısı 0'dır, dolayısıyla ikincisi @lem:otex-one gereğince sonludur. O hâlde $z^k \in \mathcal{I}(\varphi)_0$'dır.

Şimdi $f$'nin 0'daki mertebesi $j < k$ olsun. 0 yakınında, $c > 0$ ile, $\lvert f \rvert^2 \ge c \lvert z \rvert^{2j}$ ve $e^{-\varphi} \ge c \lvert z \rvert^{-\nu}$'dür. $2j - \nu \le 2k - 2 - \nu \le -2$ olduğundan çarpım integrallenebilir değildir. Demek ki $\mathcal{I}(\varphi)_0$, mertebesi en az $k$ olan filizlerden oluşur ve $z^k$ onu üretir.

*Madde 3.* $(1 + \varepsilon) \varphi$ fonksiyonunun Lelong sayısı $(1 + \varepsilon) \nu$'dür. $\nu/2 < k + 1$ olduğundan küçük $\varepsilon$ için $(1 + \varepsilon) \nu / 2 < k + 1$'dir de. Demek ki $\lfloor (1 + \varepsilon) \nu / 2 \rfloor = k$'dir ve 2. madde gereğince iki ideal eşittir.
:::

::: solution exr:otex-sublevel
*Madde 1.* $\Omega \times \mathbb{C}$ kümesi sözde dışbükeydir ve $G(z) + \operatorname{Re} \tau$ onun üzerinde çoklu alt harmoniktir. @prop:plsh-operations önermesinin 5. maddesi gereğince $G(z) + \operatorname{Re} \tau < 0$ olan bütün $(z, \tau)$'ların $\hat\Omega$ kümesi sözde dışbükeydir. $\operatorname{Re} \tau = \sigma \ge 0$ için dilimi $\Omega_\sigma$, $\operatorname{Re} \tau < 0$ için $\Omega$'dır. $G$'nin $a$ yakınındaki üst sınırından $G(a) = -\infty$ elde ederiz, dolayısıyla bütün $\tau$'lar için $(a, \tau) \in \hat\Omega$'dır. 0 ağırlığı için @thm:otex-berndtsson gereğince dilimin $a$'daki çekirdeğinin logaritması, $\tau \in \mathbb{C}$'nin alt harmonik bir fonksiyonudur. Yalnızca $\operatorname{Re} \tau$'ya bağlıdır. $-\infty$ değildir, çünkü 1 sabitinin karesi sınırlı $\Omega$ kümesi üzerinde integrallenebilirdir. @exr:otex-prekopa içindeki gibi, $\operatorname{Re} \tau$'nun dışbükey bir fonksiyonudur ve $[0, \infty)$ üzerinde $\kappa$'dır.

*Madde 2.* $B(a, \varrho)$ üzerinde $G(z) \le \log \lvert z - a \rvert + C$ olsun. $e^{-C-\sigma} \le \varrho$ ise $\Omega_\sigma$, $B(a, e^{-C-\sigma})$ yuvarını içerir. @thm:berg-kernel teoreminin 5. maddesi gereğince $\Omega_\sigma$'nın $a$'daki çekirdeği en çok bu yuvarın merkezindeki çekirdeğidir ve bu, 1 bölü hacimdir. Demek ki şu geçerlidir:
$$ \kappa(\sigma) \le \log \frac{n!}{\pi^n} + 2n (C + \sigma) \qquad \text{yeterince büyük olan şu sayı için: } \sigma . $$
Her sınırlı aralıkta $\kappa$ üstten sınırlıdır, çünkü $\operatorname{Re} \tau$'nun bir fonksiyonu olarak $\mathbb{R}$ üzerinde dışbükeydir. Demek ki $\kappa(\sigma) - 2n\sigma$, $[0, \infty)$ üzerinde üstten sınırlıdır ve dışbükeydir. Dışbükey bir fonksiyon $\sigma_1$'den $\sigma_2 > \sigma_1$'e artarsa $\sigma_2$'den sonra bu iki noktadan geçen doğrunun üstünde kalır ve $\infty$'a gider. Demek ki bu fonksiyon artmaz.

*Madde 3.* $G < 0$ olduğundan $\Omega_0 = \Omega$'dır. 1 sabiti $K_{\Omega_\sigma}(a, a) \ge 1/\lambda(\Omega_\sigma)$ verir. 2. madde gereğince şu geçerlidir:
$$ \log K_\Omega(a, a) = \kappa(0) \ge \kappa(\sigma) - 2 n \sigma \ge - \log \lambda(\Omega_\sigma) - 2 n \sigma . $$

*Madde 4.* @prop:otex-green gereğince $G$ varsayımı sağlar ve $G \ge \log(\lvert z - a \rvert / R)$, $\Omega_\sigma \subseteq D(a, R e^{-\sigma})$ verir. $H$, bu önermenin 3. maddesindeki, $e^{H(a)} = c = c_\Omega(a)$ olan harmonik fonksiyon olsun. O zaman $\Omega_\sigma$, $\lvert z - a \rvert \, e^{H(z)} < e^{-\sigma}$ olan bütün $z$'lerin kümesidir ve büyük $\sigma$ için $H(z)$ bu küme üzerinde $H(a)$'ya yakındır. Demek ki her $\varepsilon > 0$ ve büyük $\sigma$ için $\Omega_\sigma$ kümesi, $a$ çevresindeki, yarıçapları $(1 \pm \varepsilon) e^{-\sigma} / c$ olan disklerin arasındadır. O hâlde $e^{2\sigma} \lambda(\Omega_\sigma) \to \pi / c^2$'dir. 3. madde $K_\Omega(a, a) \ge c^2 / \pi$ olur. Bu, yine @cor:otex-suita içindeki Suita eşitsizliğidir.
:::
