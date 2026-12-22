---
title: "Pürüzsüz çözümler"
source: content/N9-partial-differential-equations/11-fourier-fundamental/06-pfs-regularity.md
source_hash: "d9c4f3d7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Her çözüm ne zaman pürüzsüzdür

Weyl lemması (@thm:plp-weyl), $\Delta u = 0$'ı zayıf anlamda çözen yerel integrallenebilir bir fonksiyonun pürüzsüz olduğunu söyler. $u_{tt} = u_{xx}$ dalga denkleminin ise, yerel integrallenebilir her $F$ için, bütün sıçramalarıyla birlikte $F(x - t)$ zayıf çözümü vardır. Temel çözüm bu farkı gösterir.

::: definition def:pfs-hypoelliptic (Hipoeliptik operatör) {lean="none: Mathlib has distributions but no operator P(D) on distributions with constant coefficients and no notion of a smooth distribution"}
$\mathbb{R}^n$ üzerindeki $P(\partial)$ operatörüne, şu sağlanıyorsa, bir **hipoeliptik operatör** (hypoelliptic operator) denir. $U \subseteq \mathbb{R}^n$ açık ve $u \in \mathcal{D}'(U)$ olsun. $P(\partial)u$, $U$ üzerinde pürüzsüz bir fonksiyonsa $u$ da $U$ üzerinde pürüzsüz bir fonksiyondur.
:::

::: theorem thm:pfs-hypoelliptic (Pürüzsüz bir temel çözüm bütün çözümleri pürüzsüz yapar) {lean="none: Mathlib has no hypoelliptic operators and no convolution of distributions"}
$P(\partial)$'nin, $\mathbb{R}^n \setminus \{ 0 \}$ üzerinde pürüzsüz bir fonksiyon olan bir $E$ temel çözümünün olduğunu varsayın. O zaman $P(\partial)$ hipoeliptiktir.

Tersine, $P(\partial)$ hipoeliptikse temel çözümlerinin her biri $\mathbb{R}^n \setminus \{ 0 \}$ üzerinde pürüzsüzdür.
:::

::: proof
Ters yön, $P(\partial)E = 0$ olan $U = \mathbb{R}^n \setminus \{ 0 \}$ ile, tanımın kendisidir.

Birinci iddia için $u \in \mathcal{D}'(U)$ ve $f \in C^\infty(U)$ ile $P(\partial)u = f$ olsun. $x_0 \in U$'yu sabit tutun. $E$'yi, $0$ yakınında, denklemi pürüzsüz bir hata farkıyla çözen bir $Q$ distribüsyonuna keseriz ve $u$'yu $x_0$ yakınında ikisiyle birlikte yazarız.

*Adım 1: $E$'yi kesmek.* $x_0$ çevresindeki $3\rho$ yarıçaplı kapalı yuvar $U$'nun içinde kalacak biçimde $\rho > 0$ seçin. $\theta \in C_c^\infty(\mathbb{R}^n)$, $|x| \le \frac\rho2$ için $1$, $|x| \ge \rho$ için $0$ olsun ve $Q = \theta E$ olsun. Çarpım kuralı gereğince $P(\partial)Q - \theta P(\partial)E$, $\theta$'nın mertebesi en az $1$ olan bir türevini içeren terimlerin bir toplamıdır. Bu türevler $|x| < \frac\rho2$ ve $|x| > \rho$ için $0$'dır, arada ise $E$ pürüzsüzdür. $\theta\delta = \delta$ olduğundan şu elde edilir:
$$ P(\partial)Q = \delta - R , \qquad R \in C_c^\infty(\mathbb{R}^n) , \quad R(x) = 0 \text{ şunun için: } |x| \ge \rho . $$ {#eq:pfs-parametrix}

*Adım 2: $u$'yu test etmek.* $\varphi$, desteği açık $B(x_0, \rho)$ yuvarında olan bir test fonksiyonu olsun. $\psi(y) = \langle Q, \varphi(y + \cdot) \rangle$ ve $\varphi_R(y) = \int R(z) \varphi(y + z) \, dz$ koyun. @lem:pfs-testing gereğince $\psi$ pürüzsüzdür ve $P(-\partial)\psi = \varphi - \varphi_R$'dir. $\psi$ ve $\varphi_R$'nin destekleri, $x_0$ çevresindeki $2\rho$ yarıçaplı kapalı $B$ yuvarının içindedir. Demek ki ikisi de $U$ üzerinde test fonksiyonudur ve $\langle u, \varphi \rangle = \langle u, P(-\partial)\psi \rangle + \langle u, \varphi_R \rangle = \langle f, \psi \rangle + \langle u, \varphi_R \rangle$ olur.

*Adım 3: işlemleri $\varphi$'den uzaklaştırmak.* $\chi \in C_c^\infty(U)$, $B$'nin bir komşuluğu üzerinde $1$ olsun. O zaman $f_1 = \chi f \in C_c^\infty(\mathbb{R}^n)$'dir ve $u_1 = \chi u$, $\mathbb{R}^n$ üzerinde kompakt destekli bir distribüsyondur. Adım 2'de $f$ yerine $f_1$, $u$ yerine $u_1$ koyabiliriz. $Q$ da $u_1$ de kompakt desteklidir, dolayısıyla ılımlıdır. Ilımlı $T$ ve $g, \varphi \in C_c^\infty(\mathbb{R}^n)$ için @prop:tdis-convolution-smooth, $T * g$'nin $\int (T * g) \, \varphi \, dx = \langle T, \tilde g * \varphi \rangle$ olan pürüzsüz bir fonksiyon olduğunu söyler. Burada $\tilde g(z) = g(-z)$'dir, dolayısıyla $(\tilde g * \varphi)(y) = \int g(z) \varphi(y + z) \, dz$'dir. $T = u_1$ ve $g = R$ ile bu, $\langle u, \varphi_R \rangle = \int (u_1 * R) \varphi \, dx$'tir. $T = Q$ ve $g = f_1$ ile şunu verir:
$$ \langle f, \psi \rangle = \int f_1(y) \langle Q, \varphi(y + \cdot) \rangle \, dy = \Big\langle Q, \int f_1(y) \varphi(y + \cdot) \, dy \Big\rangle = \int (Q * f_1) \, \varphi \, dx . $$
Ortadaki yer değiştirme, $Q$'nun yansıtılmış distribüsyonu için aynı önermedir.

*Adım 4: son.* $B(x_0, \rho)$ yuvarı üzerinde $u = Q * f_1 + u_1 * R$ olduğunu bulduk. İki terim de pürüzsüz fonksiyondur. $x_0 \in U$ keyfî olduğundan ve bu fonksiyonlar yuvarlarının kesiştiği yerde uyuştuğundan $u$, $U$ üzerinde pürüzsüz bir fonksiyondur.
:::

@eq:pfs-parametrix eşitliğini sağlayan bir $Q$ distribüsyonuna *parametriks* denir. Operatörü pürüzsüz bir hata farkıyla tersine çevirir.

## Üç operatör

*Laplace operatörü.* $n \ge 2$ için $\Phi$ fonksiyonu $0$'dan uzakta pürüzsüzdür. Demek ki $\Delta$ hipoeliptiktir. Özel olarak, $U$ üzerinde $\Delta u = 0$ olan bir $u$ distribüsyonu bir harmonik fonksiyondur. Bu, yine Weyl lemmasıdır, ama şimdi bütün distribüsyonlar için.

*Isı operatörü.* @eq:pfs-heat içindeki $E$ fonksiyonu $t \ne 0$ için pürüzsüzdür. $x_0 \ne 0$ olan bir $(x_0, 0)$ noktasının yakınında, küçük $t > 0$ için, $K_t(x)$'in her türevi, bir $C$ ve bir $N$ ile, en çok $Ct^{-N} e^{-|x|^2/(4t)}$'dir. Bu, $t \to 0$ iken, $|x| \ge \frac{|x_0|}{2}$ için düzgün olarak, $0$'a yakınsar. Demek ki $E$'nin bütün türevleri $0$ ile sürekli biçimde birleşir ve $E$ orijinden uzakta pürüzsüzdür. $\mathbb{R}^n \times \mathbb{R}$'nin bir açık kümesi üzerinde ısı denklemini çözen her distribüsyon orada pürüzsüz bir fonksiyondur.

*Dalga operatörü.* $W$'nin desteği $|x| = t$ yüzeyini içerir ve $W$ orada pürüzsüz değildir. @thm:pfs-hypoelliptic teoremindeki ters yön gereğince $\Box$ hipoeliptik değildir.

::: example ex:pfs-cauchy-riemann (Cauchy-Riemann operatörü)
$\mathbb{R}^2$ üzerinde $L = \partial_x + i\partial_y$ olsun. $C^1$ sınıfından bir $u$ fonksiyonu $Lu = 0$'ı ancak ve ancak $z = x + iy$'ye göre holomorfsa sağlar. $L(\partial_x - i\partial_y) = \Delta$'dır ve @thm:lcvx-fundamental-laplace gereğince $\Delta\big( \frac{1}{2\pi} \log|z| \big) = \delta$'dır. Demek ki $E = (\partial_x - i\partial_y) \, \frac{1}{2\pi} \log|z| = \frac{x - iy}{2\pi(x^2 + y^2)} = \frac{1}{2\pi(x + iy)}$, $LE = \delta$'yı sağlar. $\log|z|$ ve birinci türevleri yerel integrallenebilir olduğundan, türevler, Bölüm 4'teki gibi, fonksiyonun türevleridir. $E$, $0$'dan uzakta pürüzsüzdür. Demek ki $L$ hipoeliptiktir ve Cauchy-Riemann denklemlerini sağlayan her distribüsyon bir holomorf fonksiyondur. $\partial_x + \partial_y$ taşıma operatörünün mertebesi aynıdır, ama bu operatör hipoeliptik değildir: $x - y$'nin her fonksiyonu bir çözümdür.
:::

::: check chk:pfs-regularity
1. $\frac{d^2}{dx^2} + 1$, $\mathbb{R}$ üzerinde hipoeliptik midir? $H(x) \sin x$'e bakın.
2. $n = 3$ ve $k > 0$ olsun. Bir açık küme üzerinde $\Delta u + k^2 u = 0$ olan her distribüsyon pürüzsüz bir fonksiyon mudur?
3. $t > 0$ için $u = 1$ ve $t < 0$ için $u = 0$ olan fonksiyon $t \ne 0$ için $u_t = \Delta u$'yu sağlar. Bu, teoremle çelişir mi?
:::
