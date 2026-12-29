---
title: "n karmaşık değişkenin uzayı"
source: content/N15-several-complex-variables/01-holomorphic-functions/02-hsev-space.md
source_hash: "dc733941"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}^n$'nin bir noktası, $z_j = x_j + i y_j$ olmak üzere $z = (z_1, \ldots, z_n)$'dir. $x_j$ ve $y_j$ gerçek sayıları $\mathbb{C}^n$'yi $\mathbb{R}^{2n}$ ile aynı yapar. Açık kümeler, limitler ve gerçek türevler $\mathbb{R}^{2n}$'ninkilerdir ve $\lambda$, $\mathbb{R}^{2n}$'nin Lebesgue ölçüsüdür.

$z$'ye göre doğrusal olan $\langle z, w \rangle = \sum_j z_j \bar w_j$ iç çarpımını kullanırız. A2 eşleniği öteki vektöre koyar ve oradaki teoremler burada iki yerin değiş tokuşuyla geçerlidir. İki norm vardır:
$$ \lvert z \rvert = \langle z, z \rangle^{1/2} = \Bigl( \sum_j \lvert z_j \rvert^2 \Bigr)^{1/2} , \qquad \lvert z \rvert_\infty = \max_j \lvert z_j \rvert , \qquad \lvert z \rvert_\infty \le \lvert z \rvert \le \sqrt n \, \lvert z \rvert_\infty . $$ {#eq:hsev-norms}
Demek ki ikisi de aynı açık kümeleri verir.

## Yuvarlar ve polidiskler

Merkezi $a$ ve yarıçapı $r > 0$ olan *yuvar* $B(a, r) = \{ z : \lvert z - a \rvert < r \}$'dir. *Birim yuvar* $B_n = B(0, 1)$'dir ve $\Delta = B_1$ birim disktir.

::: definition def:hsev-polydisc (Polidisk ve simit) {lean="none: Mathlib has it only as a product of balls and as the map torusMap"}
$a \in \mathbb{C}^n$ ve $0 < r_j < \infty$ olmak üzere $r = (r_1, \ldots, r_n)$ olsun. Merkezi $a$ ve yarıçapları $r$ olan **polidisk** (polydisc) şudur:
$$ P(a, r) = \{ z \in \mathbb{C}^n : \lvert z_j - a_j \rvert < r_j \text{ şunlar için: } j = 1, \ldots, n \} . $$
Polidiskin alışılmış sınırının bir parçası olan **ayrıcalıklı sınır**ı (distinguished boundary), yani simidi, şudur:
$$ \mathbb{T}(a, r) = \{ z \in \mathbb{C}^n : \lvert z_j - a_j \rvert = r_j \text{ şunlar için: } j = 1, \ldots, n \} . $$
:::

Polidisk $n$ diskin çarpımıdır ve $\Delta^n = P(0, (1, \ldots, 1))$ birim polidisktir. $n = 2$ için *bidisk* de deriz. Bütün yarıçaplar $\delta$'ya eşitse $P(a, r)$, $\lvert \cdot \rvert_\infty$ normunun açık yuvarıdır. Yarıçaplar için, her $j$ için $s_j < r_j$ ise $s < r$ yazarız.

$\overline{P}(a, r)$ kapanışının bir noktası, en az bir $j$ için $\lvert z_j - a_j \rvert = r_j$ ise $P(a, r)$'nin sınırındadır. Simit üzerinde bu, bütün $j$'ler için geçerlidir. Sınırın gerçek boyutu $2n - 1$, simidin boyutu $n$'dir. $n = 1$ için iki küme eşittir.

$n = 2$ için $\lvert z \rvert$ ve $\lvert w \rvert$ düzlemini çizebilirsiniz. Bu resimde koordinatları pozitif olan bir $(\rho_1, \rho_2)$ noktası, bütün $(\rho_1 e^{i\alpha}, \rho_2 e^{i\beta})$ noktalarının simidini temsil eder. @fig:hsev-polydisc bir bidiski bu biçimde gösterir.

::: figure fig:hsev-polydisc {fig=n15-hsev-polydisc width=0.95 panels=2}
$\lvert z \rvert$ ve $\lvert w \rvert$ düzleminde, 0 merkezli bir bidisk. Solda: bidisk bir dikdörtgendir. İki kalın kenar sınırdır, köşe ise ayrıcalıklı sınırdır. Sağda: birim yuvar bir diskin dörtte biridir ve sınırı, özel noktası olmayan bir yaydır.
:::

Resim hacimleri de verir. $E \subseteq \mathbb{C}^n$ bir Borel kümesi olsun, yalnızca $\rho_j = \lvert z_j \rvert$ sayılarına bağlı olsun ve görüntüsü $E'$ olsun. @thm:fub-tonelli ve her değişkende kutupsal koordinatlar, @thm:cvar-polar, gereğince
$$ \lambda(E) = (2\pi)^n \int_{E'} \rho_1 \cdots \rho_n \, d\rho_1 \cdots d\rho_n . $$ {#eq:hsev-volume}

::: example ex:hsev-volumes (İki hacim)
$P(0, r)$ için görüntü bir kutudur ve her integral $2\pi \int_0^{r_j} \rho \, d\rho = \pi r_j^2$'dir. Demek ki hacim $\pi^n r_1^2 \cdots r_n^2$ ve $\lambda(\Delta^n) = \pi^n$'dir.

$\mathbb{C}^n$ içindeki birim yuvar $\mathbb{R}^{2n}$ içindeki birim yuvardır, dolayısıyla @thm:volume-ball gereğince $\lambda(B_n) = \frac{\pi^n}{n!}$'dir. Demek ki yuvar bidiskin yarısını doldurur, $n = 5$ için ise polidiskin yalnızca $\frac{1}{120}$'sini doldurur.
:::

## Çoklu indisler

Bir çoklu indis, @def:multi-index içindeki gibi, $\nu_j \ge 0$ tam sayılarıyla $\nu = (\nu_1, \ldots, \nu_n)$'dir. $\lvert \nu \rvert = \nu_1 + \cdots + \nu_n$, $\nu! = \nu_1! \cdots \nu_n!$ ve $z^\nu = z_1^{\nu_1} \cdots z_n^{\nu_n}$ yazarız; $r$ yarıçapları için de $r^\nu$'yü aynı biçimde yazarız. $j$ numaralı yerinde 1, öteki yerlerinde 0 olan çoklu indis $e_j$'dir; $e_j$ aynı zamanda $\mathbb{C}^n$'nin $j$ numaralı standart vektörüdür. $\nu + 1$ ise her $\nu_j$'ye 1 eklendiği anlamına gelir.

Her $j$ için $0 \le q_j < 1$ ise bütün çoklu indisler üzerinden bir toplam, geometrik serilerin bir çarpımıdır:
$$ \sum_\nu q^\nu = \prod_{j=1}^n \frac{1}{1 - q_j} . $$ {#eq:hsev-geometric}
Bütün terimler en az 0'dır, dolayısıyla toplama sırası önemli değildir. $\lvert q_j \rvert < 1$ olan karmaşık $q_j$'ler için toplam mutlak yakınsar ve aynı formül geçerlidir.

## Gerçek doğrusal dönüşümler

Karmaşık bir fonksiyonun türevi ilk başta yalnızca $\mathbb{R}$ üzerinde doğrusaldır. Böyle her dönüşümün bir normal biçimi vardır.

::: lemma lem:hsev-real-linear (Gerçek sayılar üzerinde doğrusal dönüşümler) {lean="none: not in Mathlib in this form"}
$L \colon \mathbb{C}^n \to \mathbb{C}$, $\mathbb{R}$ üzerinde doğrusal olsun. Şu eşitliği sağlayan $a_j, b_j \in \mathbb{C}$ sayıları vardır ve tek türlü belirlidir:
$$ L(z) = \sum_{j=1}^n a_j z_j + \sum_{j=1}^n b_j \bar z_j \qquad \text{bütün şu noktalar için: } z \in \mathbb{C}^n . $$ {#eq:hsev-normal-form}
$L$ dönüşümü ancak ve ancak bütün $b_j$'ler 0 ise $\mathbb{C}$ üzerinde doğrusaldır.
:::

::: proof
$L(z) = \sum_j \bigl( x_j L(e_j) + y_j L(i e_j) \bigr)$'dir. $x_j = \frac12 (z_j + \bar z_j)$ ve $y_j = \frac{1}{2i} (z_j - \bar z_j)$ yazın. Bu, biçimi şu katsayılarla verir:
$$ a_j = \tfrac12 \bigl( L(e_j) - i L(i e_j) \bigr) , \qquad b_j = \tfrac12 \bigl( L(e_j) + i L(i e_j) \bigr) . $$ {#eq:hsev-coefficients}
Tersine, biçim $L(e_j) = a_j + b_j$ ve $L(i e_j) = i a_j - i b_j$ verir. Bu iki denklemin @eq:hsev-coefficients dışında çözümü yoktur, dolayısıyla sayılar tek türlü belirlidir.

Bütün $b_j$'ler 0 ise $L$, $\mathbb{C}$ üzerinde doğrusaldır. $L$, $\mathbb{C}$ üzerinde doğrusal ise $L(i e_j) = i L(e_j)$ ve $b_j = \frac12 (L(e_j) - L(e_j)) = 0$'dır.
:::

Şimdi $\Omega \subseteq \mathbb{C}^n$ açık olsun ve $f \colon \Omega \to \mathbb{C}$, $a$ noktasında gerçek anlamda türevlenebilir olsun. $df_a$ türevi gerçek doğrusal bir dönüşümdür. Katsayılarının adları vardır:
$$ df_a = \sum_{j=1}^n \partial_j f(a) \, dz_j + \sum_{j=1}^n \bar\partial_j f(a) \, d\bar z_j , $$ {#eq:hsev-df}
burada $dz_j(v) = v_j$ ve $d\bar z_j(v) = \bar v_j$'dir. @eq:hsev-coefficients gereğince
$$ \partial_j f = \frac12 \left( \frac{\partial f}{\partial x_j} - i \frac{\partial f}{\partial y_j} \right) , \qquad \bar\partial_j f = \frac12 \left( \frac{\partial f}{\partial x_j} + i \frac{\partial f}{\partial y_j} \right) . $$ {#eq:hsev-wirtinger}
Bunlar N5'in Wirtinger türevleridir, @def:hol-wirtinger; her değişken için bir çift vardır. Gerçek türevler çarpım kuralına uyduğu için bunlar da uyar. Ayrıca @eq:hsev-wirtinger gereğince $\overline{\partial_j f} = \bar\partial_j \bar f$'dir. $f$, $C^2$ sınıfından ise bütün bu türevler birbirleriyle değişmelidir.

::: example ex:hsev-wirtinger (Türevleri formülden okuyun)
$f(z, w) = z^2 \bar w + w \bar w$ olsun. $\partial_1$ ve $\partial_2$ için $\bar w$'yi, $\bar\partial_2$ için $z$ ve $w$'yi sabit gibi ele alın:
$$ \partial_1 f = 2 z \bar w , \qquad \bar\partial_1 f = 0 , \qquad \partial_2 f = \bar w , \qquad \bar\partial_2 f = z^2 + w . $$
Buna çarpım kuralı ile $\partial_j z_j = \bar\partial_j \bar z_j = 1$ ve $\bar\partial_j z_j = \partial_j \bar z_j = 0$ eşitlikleri izin verir.
:::

::: check chk:hsev-space
1. $\lvert z \rvert$ ve $\lvert w \rvert$ resminde $\Delta^2$ bidiskinin hangi noktaları bir çemberi, hangisi bir noktayı temsil eder?
2. Hangi $\delta$ yarıçapları için $P(0, (\delta, \delta)) \subseteq B_2$'dir?
3. $L(z, w) = \operatorname{Re} z + i \operatorname{Im} w$ dönüşümünü @eq:hsev-normal-form biçiminde yazın.
:::
