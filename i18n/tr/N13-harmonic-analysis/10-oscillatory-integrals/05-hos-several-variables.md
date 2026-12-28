---
title: "Birden çok değişken"
source: content/N13-harmonic-analysis/10-oscillatory-integrals/05-hos-several-variables.md
source_hash: "26b07125"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karelerle faz

$\mathbb{R}^n$'de model faz, karelerin işaretli bir toplamıdır. $0 \le p \le n$ için $Q$ şöyle tanımlansın:
$$ Q(y) = y_1^2 + \dots + y_p^2 - y_{p+1}^2 - \dots - y_n^2 . $$ {#eq:hos-model}
$s = p - (n - p)$ sayısı $Q$'nun *imzasıdır*: artı işaretlerinin sayısından eksi işaretlerinin sayısı çıkarılarak bulunur.

::: lemma lem:hos-quadratic ($Q$ fazı) {lean="none: new; Mathlib has the Gaussian integrals but not this expansion"}
$b$, $\mathbb{R}^n$ üzerinde bir Schwartz fonksiyonu olsun. O zaman öyle bir $C$ sabiti vardır ki
$$ \Big| \int e^{i\lambda Q(y)} \, b(y) \, dy - \Big( \frac\pi\lambda \Big)^{n/2} e^{i\pi s/4} \, b(0) \Big| \le C \lambda^{-n/2 - 1} \qquad (\lambda \ge 1) . $$ {#eq:hos-quadratic}
$b$, $C_c^\infty(\mathbb{R}^n)$'de, destekleri ortak bir yuvarın içinde olan ve her mertebeden türevlerinin ortak bir sınırı olan fonksiyonların bir kümesini dolaşıyorsa tek bir $C$ sabiti bunların hepsi için geçerlidir.
:::

::: proof
İspatın adımları @lem:hos-quadratic-line lemmasınınkilerdir. $e^{i\lambda Q(y) - |y|^2}$'nin integrali, @eq:hos-gauss integrallerinin ve eşleniklerinin $n$ tanesinin çarpımıdır. Demek ki bu, $(\frac\pi\lambda)^{n/2} \, e^{i\pi s/4} \, (1 + O(\frac1\lambda))$'dır.

*Bir ayrışım.* $f$, $f(0) = 0$ olan bir Schwartz fonksiyonu olsun. $g_j$'ler Schwartz fonksiyonları olmak üzere $f = \sum_j y_j g_j$ olduğunu iddia ediyoruz. Şunlar geçerlidir:
$$ f(y) = \int_0^1 \frac{d}{dt} f(ty) \, dt = \sum_{j=1}^n y_j \int_0^1 \partial_j f(ty) \, dt , \qquad f(y) = \sum_{j=1}^n y_j \, \frac{y_j \, f(y)}{|y|^2} \quad (y \ne 0) . $$
Birinci formülün çarpanları pürüzsüzdür, ama yavaş azalır. İkincisi $0$'dan uzakta iyidir. Bu yüzden $0$'ın yakınında $\eta = 1$ olan bir $\eta \in C_c^\infty(\mathbb{R}^n)$ alır, birinci formülü $\eta$ ile, ikincisini $1 - \eta$ ile çarpar ve toplarız.

*Tek bir adım.* Bunu $f(y) = b(y) - b(0) e^{-|y|^2}$'ye uygularız. $\partial_j Q = \pm 2 y_j$ olduğundan $y_j$ değişkeninde kısmi integrasyon $\int e^{i\lambda Q} \, y_j \, g_j \, dy = \mp \frac{1}{2i\lambda} \int e^{i\lambda Q} \, \partial_j g_j \, dy$ verir. Demek ki $e^{i\lambda Q} b$'nin integrali, $O(\lambda^{-n/2-1})$ hatasıyla ana terim, artı $\partial_j g_j$ Schwartz fonksiyonlarıyla aynı türden integrallerin $\frac1\lambda$ katıdır. Bu integrallerin $O(\lambda^{-n/2})$ olduğunu göstermek kalıyor. Adımı $b$ yerine $\partial_j g_j$ ile, toplamda $N \ge \frac n2$ kez yineleriz. Gauss terimlerinin mertebeleri $\lambda^{-n/2}, \lambda^{-n/2 - 1}, \dots$'dir; son integrallerin çarpanı $\lambda^{-N}$'dir ve bunlar genliklerinin $L^1$ normlarıyla sınırlanır. Bu, @eq:hos-quadratic eşitsizliğini ispatlar.

*Düzgün sabitler.* $g_j$ fonksiyonları $b$'ye doğrusal olarak bağlıdır. $1 + |y|$'nin kuvvetleriyle çarpılmış türevlerini, $b$'nin sonlu sayıda türevi ve yuvarın yarıçapı sınırlar. Aynısı her adımdan sonra da geçerlidir. Demek ki sabit yalnızca sonlu sayıda türev için ortak sınırlara ve yuvara bağlıdır.
:::

## Morse lemması

$\varphi$'nin bir $x_0$ kritik noktası, $D^2 \varphi(x_0)$ Hesse matrisi tersinirse *dejenere olmayan* bir kritik noktadır. Tersinir simetrik bir $H$ matrisinin $\operatorname{sgn} H$ imzası, pozitif özdeğerlerinin sayısından negatif özdeğerlerinin sayısı çıkarılarak bulunur. Böyle bir noktanın yakınında bir değişken değiştirme $\varphi$'yi modele dönüştürür. Sonraki kısımda faz bir yöne bağlıdır, dolayısıyla parametrelere ihtiyacımız vardır.

::: lemma lem:hos-morse (Parametreli Morse lemması) {lean="none: new; Mathlib has no lemma of Morse"}
$\varphi(x, z)$, $(x_0, z_0) \in \mathbb{R}^n \times \mathbb{R}^m$'nin yakınında gerçek ve pürüzsüz olsun; $\nabla_x \varphi(x_0, z_0) = 0$ olsun ve $H = D_x^2 \varphi(x_0, z_0)$ Hesse matrisi tersinir olsun. O zaman açık $V \ni x_0$ ve $Z \ni z_0$ yuvarları ve pürüzsüz $x_c \colon Z \to V$ ve $y \colon V \times Z \to \mathbb{R}^n$ dönüşümleri vardır ki her $z \in Z$ için şu özellikler geçerlidir.

1. $x_c(z)$ noktası, $\varphi(\cdot, z)$'nin $V$'deki biricik kritik noktasıdır ve $x_c(z_0) = x_0$'dır.
2. $y(\cdot, z)$ dönüşümü $V$ üzerinde birebirdir ve tersi, açık $\{(y(x, z), z) : x \in V, z \in Z\}$ kümesi üzerinde her iki değişkende de pürüzsüzdür.
3. @eq:hos-model içinde $H$'nin işaretleriyle, $x \in V$ için $\varphi(x, z) = \varphi(x_c(z), z) + Q(y(x, z))$'dir. Özel olarak $y(x_c(z), z) = 0$'dır.
4. $x = x_c(z)$'de $|{\det D_x y}| = 2^{-n/2} \, |{\det D_x^2 \varphi}|^{1/2}$'dir.
:::

İspat @exr:hos-morse içindedir ve çözümü eksiksizdir. Ana adım bir matrisin köküdür. Taylor formülü, pürüzsüz olan simetrik bir $B(x, z)$ matrisiyle $\varphi = \varphi(x_c) + (x - x_c) \cdot B (x - x_c)$ verir. $B_0 = B(x_0, z_0) = \frac12 H$ olsun. $B_0$'a yakın $B$ için kökün kuvvet serisi pürüzsüz bir matris verir:
$$ R = (B_0^{-1} B)^{1/2} = \sum_{k \ge 0} \binom{1/2}{k} (B_0^{-1} B - 1)^k , \qquad R^{\mathsf T} B_0 R = B . $$ {#eq:hos-root}
Demek ki $R (x - x_c)$, içinde $\varphi - \varphi(x_c)$'nin $B_0$'ın değişmeyen kuadratik formu olduğu koordinatlardır. Tek bir doğrusal dönüşüm bu formu $Q$'ya dönüştürür.

## Ana terim

::: theorem thm:hos-stationary-phase (Birden çok değişkende durağan faz) {lean="none: new; Mathlib has no method of stationary phase"}
1. $\varphi$, açık bir $U \subseteq \mathbb{R}^n$ kümesi üzerinde gerçek ve pürüzsüz olsun ve $a \in C_c^\infty(U)$ olsun. $x_0$, $\varphi$'nin $\operatorname{supp} a$'daki biricik kritik noktası olsun ve $H = D^2 \varphi(x_0)$ Hesse matrisi tersinir olsun. O zaman öyle bir $C$ sabiti vardır ki
$$ \Big| I(\lambda) - e^{i\lambda\varphi(x_0)} \, e^{i\pi \operatorname{sgn}(H)/4} \Big( \frac{2\pi}{\lambda} \Big)^{n/2} \frac{a(x_0)}{|{\det H}|^{1/2}} \Big| \le C \lambda^{-n/2 - 1} \qquad (\lambda \ge 1) . $$ {#eq:hos-stationary-phase}
2. $\varphi(x, z)$, @lem:hos-morse içindeki gibi olsun. O zaman öyle açık $V \ni x_0$ ve $Z \ni z_0$ yuvarları vardır ki her $a \in C_c^\infty(V)$ için @eq:hos-stationary-phase içindeki tek bir $C$ sabiti, $z \in Z$ olan bütün $\varphi(\cdot, z)$ fazları ve onların $x_c(z)$ kritik noktaları için geçerlidir. Özel olarak, bütün $z \in Z$ ve $\lambda \ge 1$ için
$$ \Big| \int e^{i\lambda\varphi(x, z)} \, a(x) \, dx \Big| \le C \lambda^{-n/2} . $$ {#eq:hos-uniform}
:::

Faz çarpanındaki işaret $e^{+i\lambda\varphi}$'ye aittir. $e^{-i\lambda\varphi}$ için çarpan $e^{-i\pi \operatorname{sgn}(H)/4}$'tür. $n = 1$ için imza, @thm:hos-one-variable içindeki $s$ sayısıdır.

::: proof
*Madde 2.* $V'$ ve $Z'$, @lem:hos-morse lemmasının yuvarları, $V$ ve $Z$ ise merkezleri bunlarla aynı, yarıçapları bunların yarısı olan yuvarlar olsun. $a \in C_c^\infty(V)$ ve $z \in Z$ için $y = y(x, z)$ koyarız. $x(y, z)$ ters dönüşümüyle
$$ \int e^{i\lambda\varphi(x, z)} \, a(x) \, dx = e^{i\lambda\varphi(x_c(z), z)} \int e^{i\lambda Q(y)} \, b_z(y) \, dy , \qquad b_z(y) = a(x(y, z)) \, |{\det D_y x(y, z)}| . $$
$b_z$ fonksiyonu, $0$ ile genişletilince, $C_c^\infty(\mathbb{R}^n)$'dedir. $x \in \operatorname{supp} a$ ve $z \in \bar Z$ olan $(y(x, z), z)$ noktalarının kümesi kompakttır. Demek ki $b_z$'lerin destekleri ortak bir yuvarın içindedir ve $y$'ye göre her mertebeden türevlerinin $z \in Z$ için ortak bir sınırı vardır. @lem:hos-quadratic gereğince tek bir sabit bütün $z$'ler için geçerlidir. Ana terim şunu içerir:
$$ \Big( \frac\pi\lambda \Big)^{n/2} b_z(0) = \Big( \frac\pi\lambda \Big)^{n/2} \frac{a(x_c(z))}{|{\det D_x y(x_c(z), z)}|} = \Big( \frac{2\pi}{\lambda} \Big)^{n/2} \frac{a(x_c(z))}{|{\det D_x^2 \varphi(x_c(z), z)}|^{1/2}} $$
ve bu, @lem:hos-morse lemmasının 4. maddesinden çıkar. Bu, 2. maddeyi ispatlar, çünkü ana terim $C\lambda^{-n/2}$ ile sınırlıdır.

*Madde 1.* 2. maddeyi parametresiz kullanırız. $\eta \in C_c^\infty(V)$, $x_0$'ın yakınında $1$ olsun. $\eta a$ genliği, 2. madde gereğince, ana terimi verir. $(1 - \eta) a$'nın desteğinde kritik nokta yoktur ve $N \ge \frac n2 + 1$ ile @thm:hos-nonstationary onun integralini $C\lambda^{-n/2-1}$ ile sınırlar.
:::

::: remark rem:hos-series (Tam seri)
Teoremin 1. maddesinde öyle $c_0, c_1, \dots$ sayıları vardır ki her $N$ için
$$ I(\lambda) = e^{i\lambda\varphi(x_0)} \, \lambda^{-n/2} \Big( \sum_{j=0}^{N-1} c_j \lambda^{-j} + O(\lambda^{-N}) \Big) \qquad (\lambda \ge 1) . $$
$c_j$ sayısı, $a$'nın $x_0$'daki, mertebesi en çok $2j$ olan türevlerine doğrusal olarak bağlıdır; çarpanlar $\varphi$'nin türevlerinden gelir [@hormander1983, Teorem 7.7.5]. Bu seriyi kullanmayız.
:::

Hesse matrisi tersinir değilse integral daha büyük mertebeden olabilir. $\varphi(x) = x_1^2 + x_2^4$ ve $a(0) \ne 0$ olan $a(x) = a_1(x_1) \, a_2(x_2)$ için integral bir çarpımdır ve mertebesi $\lambda^{-1}$ yerine $\lambda^{-1/2 - 1/4}$'tür.

::: check chk:hos-several-variables
1. $\mathbb{R}^n$ üzerinde $\varphi(x) = |x|^2$ ve $\varphi(x) = -|x|^2$ için ana terimi hesaplayın.
2. @eq:hos-root içinde $R^{\mathsf T} B_0 = B_0 R$ olduğunu kontrol edin. Buradan $R^{\mathsf T} B_0 R = B$ nasıl çıkar?
3. Teoremin 2. maddesinde, $x_c(z)$ hareket ettiği hâlde sabit neden $z$'ye bağlı değildir?
:::
