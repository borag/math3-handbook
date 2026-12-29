---
title: "Gerçek hiperyüzeyler"
source: content/N15-several-complex-variables/11-bergman-kernel/06-berg-hypersurface.md
source_hash: "53cd570b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}^2$'deki $\lvert z \rvert^2 + \lvert w \rvert^2 = 1$ küresinin gerçek boyutu 3'tür. Onun yakınında holomorf olan bir fonksiyon $\partial f / \partial \bar z = \partial f / \partial \bar w = 0$'ı sağlar. Şu bileşim
$$ L f = w \, \frac{\partial f}{\partial \bar z} - z \, \frac{\partial f}{\partial \bar w} $$ {#eq:berg-sphere-field}
yalnızca küre boyunca alınan türevleri kullanır, çünkü $L(\lvert z \rvert^2 + \lvert w \rvert^2) = w z - z w = 0$'dır. Demek ki $L f = 0$, yalnızca küre üzerinde verilen fonksiyonlar için bir denklemdir. Bu kısımda $n \ge 2$ ve $\rho_j = \partial \rho / \partial z_j$, $\rho_{\bar j} = \partial \rho / \partial \bar z_j$, $\rho_{j \bar k} = \partial^2 \rho / \partial z_j \partial \bar z_k$'dir.

::: definition def:berg-hypersurface (Gerçek hiperyüzey, karmaşık teğet uzay) {lean="none: not in Mathlib"}
$\mathbb{C}^n$'de $C^k$ sınıfından bir gerçek hiperyüzey, her noktasının yakınında, $C^k$ sınıfından ve $d\rho \ne 0$ olan gerçek bir $\rho$ fonksiyonu için $\{ \rho = 0 \}$ olan bir $M$ kümesidir. $p \in M$'deki karmaşık teğet uzayı şudur:
$$ H_p = \Bigl\{ v \in \mathbb{C}^n : \sum_{j=1}^n \rho_j(p) \, v_j = 0 \Bigr\} . $$ {#eq:berg-complex-tangent}
$M$'ye, bütün $H_p$ uzaylarıyla birlikte, **CR yapısıyla gerçek hiperyüzey** (real hypersurface with its CR structure) diyoruz.
:::

$p$'deki gerçek teğet uzay $\{ v : \operatorname{Re} \sum_j \rho_j(p) v_j = 0 \}$'dır. Demek ki $H_p$, hem $v$'nin hem de $iv$'nin teğet olduğu bütün $v$'lerin kümesidir. Karmaşık boyutu $n - 1$'dir ve $\rho$'ya bağlı değildir.

::: definition def:berg-cr (Teğetsel denklemler, CR fonksiyonu) {lean="none: not in Mathlib"}
$M$, $C^2$ sınıfından bir gerçek hiperyüzey olsun. $M$'nin açık bir parçası üzerinde bir teğetsel Cauchy-Riemann alanı, şöyle bir operatördür:
$$ L = \sum_{j=1}^n a_j \, \frac{\partial}{\partial \bar z_j} \qquad \text{burada } a_j \text{, sınıfı: } C^1 \text{ ve } \sum_{j=1}^n a_j \, \rho_{\bar j} = 0 \text{, şu küme üzerinde: } M . $$ {#eq:berg-field}
$f \in C^1(M)$ için, $f$'nin yerel bir $C^1$ genişlemesi olan $\tilde f$ ile, $M$ üzerinde $L f = \sum_j a_j \, \partial \tilde f / \partial \bar z_j$ olsun. Bütün böyle $L$'ler için $L f = 0$ denklemlerine **teğetsel Cauchy-Riemann denklemleri** (tangential Cauchy-Riemann equations) denir. $M$ üzerinde bir **CR fonksiyonu** (CR function), bu denklemleri sağlayan bir $f \in C^1(M)$ fonksiyonudur.
:::

$L f$ değeri genişlemeye bağlı değildir. $M$ üzerinde $\tilde f = 0$ ise $M$'nin her noktasında bir $c$ sayısıyla $d\tilde f = c \, d\rho$'dur, dolayısıyla $\sum_j a_j \, \partial \tilde f / \partial \bar z_j = c \sum_j a_j \rho_{\bar j} = 0$'dır. @eq:berg-field koşulu, $\bar a$ vektörünün $H_p$'de olduğunu söyler. $p$'de bu özelliği taşıyan her $a$ vektörü bir alanın değeridir: $p$ yakınında $a$ sabit vektöründen $(\rho_1, \ldots, \rho_n)$'nin bir katını çıkarın.

Holomorf bir fonksiyonun $M$'ye kısıtlaması bir CR fonksiyonudur. CR fonksiyonlarının toplamları ve çarpımları CR fonksiyonlarıdır.

::: proposition prop:berg-cr (CR fonksiyonları ve genişlemeler) {lean="none: not in Mathlib"}
$M$, $C^2$ sınıfından bir gerçek hiperyüzey ve $f \in C^1(M)$ olsun; $\tilde f$, $f$'nin $M$'nin bir komşuluğuna bir $C^1$ genişlemesi olsun. O zaman $f$ ancak ve ancak $M$'nin noktalarında $\bar\partial \tilde f \wedge \bar\partial\rho = 0$ ise bir CR fonksiyonudur.

$M$ ve $f$, $C^\infty$ sınıfından olsun. O zaman $f$ ancak ve ancak $M$'nin bir komşuluğuna, $M$'nin bütün noktalarında $\bar\partial f_1 = 0$ olan bir $f_1$ $C^\infty$ genişlemesi varsa bir CR fonksiyonudur.
:::

::: proof
Bir noktada $\bar\partial\tilde f \wedge \bar\partial\rho = 0$ denklemi, $(\partial\tilde f / \partial\bar z_j)_j$ vektörünün $(\rho_{\bar j})_j$'nin bir katı olduğunu söyler. Bu, ancak ve ancak $\sum_j a_j \rho_{\bar j} = 0$ olan her $a$, $\sum_j a_j \, \partial\tilde f / \partial\bar z_j = 0$'ı sağlıyorsa geçerlidir.

İkinci iddia için önce $\tilde f$, bir $f$ CR fonksiyonunun yerel bir $C^\infty$ genişlemesi olsun. O zaman $M$ üzerinde, aşağıdaki $h$ ile, $\bar\partial\tilde f = h \, \bar\partial\rho$'dur:
$$ h = \Bigl( \sum_j \rho_j \frac{\partial \tilde f}{\partial \bar z_j} \Bigr) \Bigm/ \sum_j \lvert \rho_j \rvert^2 . $$ {#eq:berg-h}
Bu formül noktanın yakınında bir $C^\infty$ fonksiyonu tanımlar. $f_1 = \tilde f - h \rho$ alın. $M$ üzerinde $\bar\partial f_1 = \bar\partial\tilde f - h \, \bar\partial\rho = 0$'dır. Şimdi $(\chi_i)$, üzerlerinde böyle $f_{1,i}$ genişlemeleri olan kümelerden oluşan bir açık örtü için, $M$ yakınında bir birimin ayrışımı olsun. O zaman $\sum_i \chi_i f_{1,i}$ bir genişlemedir ve $M$ üzerinde $\bar\partial$'si $f \, \bar\partial \sum_i \chi_i = 0$'dır. Öteki yön birinci iddiadan çıkar.
:::

$h$ fonksiyonu $\tilde f$'nin birinci türevlerini içerir. Demek ki bu adım bir türev kaybeder. $C^k$ sınıfından $f$ ve $\rho$ için yeni genişleme yalnızca $C^{k-1}$ sınıfındandır.

## Komütatör ve Levi formu

@eq:berg-field içindeki gibi bir $L$ alanı için $\bar L = \sum_j \bar a_j \, \partial / \partial z_j$ olsun. Hem $L$ hem $\bar L$, $M$ üzerindeki fonksiyonlara etki eder, dolayısıyla $[L, \bar L] = L \bar L - \bar L L$ komütatörü de onlara etki eder. Bu da bir alandır, ama karmaşık teğet yönlerin dışına çıkabilir.

::: proposition prop:berg-commutator (Bir komütatör olarak Levi formu) {lean="none: not in Mathlib"}
$L$, $M$ üzerinde katsayıları $a_j$ olan bir teğetsel Cauchy-Riemann alanı ve $X_k = L(\bar a_k)$ olsun. O zaman şu geçerlidir:
$$ [L, \bar L] = \sum_{k=1}^n X_k \frac{\partial}{\partial z_k} - \sum_{k=1}^n \overline{X_k} \frac{\partial}{\partial \bar z_k} , \qquad \sum_{k=1}^n \rho_k(p) \, X_k(p) = - L_\rho(p; \bar a(p)) . $$ {#eq:berg-commutator}
Demek ki $X(p)$ vektörü ancak ve ancak Levi formu $\bar a(p)$ üzerinde 0 ise $H_p$'dedir.
:::

::: proof
$L \bar L - \bar L L$'de ikinci türevli terimler birbirini götürür ve geriye $L(\bar a_k) \, \partial / \partial z_k$ ile $-\bar L(a_k) \, \partial / \partial \bar z_k$ terimleri kalır. Burada $\bar L(a_k) = \overline{L(\bar a_k)}$'dir. $M$ üzerinde $\sum_k \rho_k \bar a_k = 0$'dır; bu, @eq:berg-field koşulunun karmaşık eşleniğidir. $L$ yalnızca $M$ boyunca alınan türevleri kullandığından onu bu denkleme uygulayabiliriz:
$$ \sum_{k} \rho_k \, L(\bar a_k) + \sum_{k, j} \rho_{k \bar j} \, a_j \bar a_k = 0 . $$
İkinci toplam $L_\rho(p; \bar a)$'dır.
:::

::: example ex:berg-heisenberg ($\operatorname{Im} w = \lvert z \rvert^2$ hiperyüzeyi)
$M = \{ (z, w) \in \mathbb{C}^2 : \operatorname{Im} w = \lvert z \rvert^2 \}$ ve $\rho = \lvert z \rvert^2 - \operatorname{Im} w$ olsun. O zaman $\rho_{\bar z} = z$ ve $\rho_{\bar w} = -\frac i2$'dir. Demek ki bir çarpan farkıyla yalnızca şu alan vardır:
$$ L = \frac{\partial}{\partial \bar z} - 2 i z \frac{\partial}{\partial \bar w} , \qquad \text{yani} \qquad L = \frac{\partial}{\partial \bar z} - i z \frac{\partial}{\partial u} $$ {#eq:berg-heisenberg}
İkinci biçim, $u = \operatorname{Re} w$ olmak üzere, $M$ üzerindeki $(z, u)$ koordinatlarındadır. $[L, \bar L] = 2i \, \partial / \partial u$ hesaplıyoruz. @eq:berg-commutator içinde bu, $X = (0, 2i)$ ve $\rho_w X_w = \frac i2 \cdot 2i = -1$ demektir; $\rho$'nun Levi formunun $\bar a = (1, 2i \bar z)$ üzerindeki değeri de $1$'dir.

$z$ ve $w = u + i \lvert z \rvert^2$ fonksiyonları $M$ üzerinde CR fonksiyonlarıdır, ama $L \bar z = 1$'dir. $a \in \mathbb{C}$ ve $\beta \in \mathbb{R}$ için şu dönüşüm
$$ (z, w) \mapsto (z + a, \; w + \beta + 2 i z \bar a + i \lvert a \rvert^2) $$ {#eq:berg-translations}
$\mathbb{C}^2$ üzerinde biholomorftur ve $M$'yi $M$ üzerine götürür, çünkü $\lvert z + a \rvert^2 = \lvert z \rvert^2 + 2 \operatorname{Re}(z \bar a) + \lvert a \rvert^2$'dir. Bu dönüşümler bir grup oluşturur ve bu grup $M$'nin her noktasını öteki her noktaya taşır. $\operatorname{Im}(a \bar b) \ne 0$ olan $a, b$ için bu dönüşümlerden ikisi birbiriyle değişmeli değildir.
:::

@fig:berg-tangent $H_p$ uzaylarının $M$ boyunca nasıl döndüğünü gösteriyor. $M$'deki hiçbir gerçek yüzeyin teğet düzlemleri bunlar değildir, çünkü o zaman $L$, $\bar L$ ve dolayısıyla $[L, \bar L]$ de yüzeye teğet olurdu.

::: figure fig:berg-tangent {fig=n15-berg-tangent width=0.65}
$z = x + iy$ ve $u = \operatorname{Re} w$ koordinatlarında $\operatorname{Im} w = \lvert z \rvert^2$ hiperyüzeyi. $x$ ekseninin beş noktasında $H_p$ düzleminin bir parçası çizilmiştir. $y$ yönünde eğimi $-2x$'tir.
:::

::: example ex:berg-sphere (Küre)
Şu dönüşüm
$$ z = \frac{\zeta_1}{1 - \zeta_2} , \qquad w = i \, \frac{1 + \zeta_2}{1 - \zeta_2} , \qquad \operatorname{Im} w = \frac{1 - \lvert \zeta_2 \rvert^2}{\lvert 1 - \zeta_2 \rvert^2} , $$ {#eq:berg-cayley}
$\zeta_2 \ne 1$ olan her noktanın yakınında biholomorftur. Birim küre üzerinde $\operatorname{Im} w = \lvert z \rvert^2$'dir. Demek ki $(0, 1)$'i çıkarılmış küre, @ex:berg-heisenberg içindeki hiperyüzeyin bir kopyasıdır.

$f(\zeta) = \sum_{k \ge 0} e^{-\sqrt k} \, \zeta_1^k$ fonksiyonu küre üzerinde $C^\infty$ sınıfındandır, çünkü bütün türevlerin serileri $\lvert \zeta_1 \rvert \le 1$ için düzgün yakınsar. Bu bir CR fonksiyonudur. Ama kuvvet serisinin yakınsaklık yarıçapı 1'dir, dolayısıyla $f$, kapalı yuvarın bir komşuluğu üzerinde holomorf olan bir fonksiyonun kısıtlaması değildir.
:::

Levi formu, bir hiperyüzeyin yerel biholomorf dönüşümler altındaki tek değişmezi değildir. Chern ve Moser [@chernmoser1974], Levi formu dejenere olmayan gerçek analitik bir hiperyüzeyin bütün yerel değişmezlerini buldu.

::: check chk:berg-hypersurface
1. $\mathbb{C}^2$'deki $\operatorname{Im} w = 0$ hiperyüzeyinin teğetsel Cauchy-Riemann alanını ve bunun karmaşık eşleniğiyle komütatörünü bulun.
2. $\bar z$, $w^2$, $\lvert z \rvert^2$ fonksiyonlarından hangileri $\operatorname{Im} w = \lvert z \rvert^2$ üzerinde CR fonksiyonudur?
:::
