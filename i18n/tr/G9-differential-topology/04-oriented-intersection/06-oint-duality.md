---
title: İntegral olarak kesişimler
source: content/G9-differential-topology/04-oriented-intersection/06-oint-duality.md
source_hash: "fcea0b11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G4 bir dönüşümün derecesini bir integralle hesaplar. Aynısı her kesişim sayısı için de yapılabilir. Bir altmanifoldun yerine, onun yakınında yaşayan kapalı bir form koyarız.

## Tüp üzerinde bir form

$S$, $M$'nin koboyutu $k$ olan ve normal demeti $\nu$ yönlendirilmiş olan kompakt bir altmanifoldu olsun; ikisi de sınırsız olsun. Bölüm 2'deki gibi, $M$ bir $\mathbb{R}^K$ içinde bulunur ve $\nu_z$, $T_zS$'nin $T_zM$ içindeki ortogonal tümleyenidir. Bir yüzeydeki bir $S$ eğrisi için, her normal yön $v$ boyunca $\rho(v) \, dv$ formunu alırız; burada $\rho \geq 0$, integrali $1$ olan bir tümsek fonksiyonudur. @fig:oint-thom-form bunu gösterir. $k = 1$ için bu form kapalıdır, çünkü $v$ bütün tüp üzerinde bir fonksiyondur. $k \geq 2$ ise normal uzaylar dönebilir ve global $v^1, \dots, v^k$ koordinatları yoktur. O zaman yapı bir fikre daha ihtiyaç duyar.

::: figure fig:oint-thom-form {fig=g9-oint-thom-form width=0.95}
(a) Bir yüzeydeki kapalı bir $S$ eğrisinin tüpü, bazı lifleriyle birlikte. Form $S$ yakınında büyüktür ve tüpün kenarı yakınında $0$'dır. (b) Yarıçapı $c$ olan bir $D_z$ lifi boyunca form $\rho(v) \, dv$'dir ve $\rho$'nun altındaki alan $1$'dir.
:::

::: lemma lem:oint-thom-form (Thom formu) {lean="none: Mathlib has no differential forms on manifolds and no tubular neighbourhoods"}
$S$ ve $\nu$ yukarıdaki gibi, $k \geq 1$ ve $c > 0$ olsun. Kapalı bir $k$-form $\tau$ vardır ki $\nu$'nün toplam uzayı üzerinde tanımlıdır, $|v| \geq c$ olan bütün $v \in \nu$ noktalarında $0$'dır ve şunu sağlar:
$$ \int_{\nu_z} \tau = 1 \qquad \text{her bir nokta için: } z \in S . $$ {#eq:oint-thom-fibre}
:::

::: proof
*Yapı.* $\nu_z'$, $\nu_z$'nin $\mathbb{R}^K$ içindeki ortogonal tümleyeni olsun, $l = K - k$ olsun ve onu $\nu_z \oplus \nu'_z = \mathbb{R}^K$ ile yönlendirelim. $\Omega = \rho \, dy^1 \wedge \dots \wedge dy^K$, $\mathbb{R}^K$ üzerinde, integrali $1$ olan ve $|y| \geq c$ için $\rho(y) = 0$ koşulunu sağlayan bir form olsun. $P$, $z \in S$, $v \in \nu_z$ ve $w \in \nu'_z$ olmak üzere bütün $(z, v, w)$ üçlülerinin manifoldu olsun ve $\alpha$, $\Omega$'nın $(z, v, w) \mapsto v + w$ altındaki geri çekmesi olsun. Bu form kapalıdır. $(z, v) \in \nu$ noktasında ve $X_1, \dots, X_k \in T_{(z, v)}\nu$ için şöyle tanımlayalım:
$$ \tau(X_1, \dots, X_k) = \int_{w \in \nu'_z} \alpha(\tilde{X}_1, \dots, \tilde{X}_k, \cdot) , $$ {#eq:oint-fibre-integral}
burada $\tilde{X}_i$, $P$'nin $(z, v, w)$ noktasındaki, izdüşümü $X_i$ olan bir teğet vektörüdür. Başka bir $\tilde{X}_i$ seçimi onu $\nu'_z$'ye teğet bir vektör kadar değiştirir. Bunun bir etkisi yoktur: o zaman $\alpha$, $\nu_z'$ uzayını geren $l$ vektöre ve $\nu'_z$'nin bir vektörüne daha uygulanır.

*Form kapalıdır.* $S$'nin küçük bir açık kümesi üzerinde $\nu'$ için bir çatı seçelim. Böylece $P$ yerel olarak $Q \times \mathbb{R}^l$'dir; burada $Q \subseteq \nu$ açıktır ve $w^1, \dots, w^l$ lifin koordinatlarıdır. $\alpha = \beta_w \wedge dw^1 \wedge \dots \wedge dw^l + \gamma$ olur; burada $\beta_w$, $Q$ üzerinde $w$'ye bağlı bir $k$-formdur ve $\gamma$'nın her terimi $l$'den az sayıda $dw^i$ çarpanı içerir. O zaman $\tau = \int \beta_w \, dw$ olur. $d\alpha = 0$ eşitliğinde $l$ tane $dw^i$ çarpanının hepsini içeren terimlere bakalım. Bunlar $d_Q \beta_w \wedge dw^1 \wedge \dots \wedge dw^l$ ile $d\gamma$'dan gelen terimlerdir; bu sonuncuların katsayıları, $w$'ye göre kompakt destekli fonksiyonların $\partial/\partial w^i$ türevleridir. Bu türevlerin $\mathbb{R}^l$ üzerindeki integralleri $0$'dır. Böylece $d\tau = \int d_Q \beta_w \, dw = 0$ olur.

*Diğer özellikler.* $|v + w|^2 = |v|^2 + |w|^2$ olduğundan $|v| \geq c$ ise $\alpha = 0$'dır. Fubini teoremi ve $\nu_z \oplus \nu'_z$ sırası gereğince, $\tau$'nun $\nu_z$ üzerindeki integrali $\Omega$'nın $\mathbb{R}^K$ üzerindeki integralidir ve bu da $1$'dir.
:::

Böyle bir forma $\nu$'nün bir **Thom formu** (Thom form) denir. @lem:trnv-compact-tube gereğince, küçük $c$ için, uzunluğu $c$'den küçük vektörlerden $M$ içinde $S$'nin çevresindeki bir tüp üzerine bir $e$ difeomorfizması vardır. $\tau$'yu, $|v| \geq c'$ için $\tau = 0$ olacak şekilde seçelim; burada $c' < c$'dir. O zaman
$$ \eta_S = (e^{-1})^* \tau \text{ (tüp üzerinde)}, \qquad \eta_S = 0 \text{ (dışarıda)} $$ {#eq:oint-dual-form}
$M$ üzerinde pürüzsüz ve kapalı bir $k$-formdur. Buna bir **altmanifoldun dual formu** (dual form of a submanifold) denir; burada altmanifold $S$'dir. $k = 0$ ise $S$ hem açık hem kapalıdır ve $\eta_S$, $S$ üzerinde $\pm 1$, başka yerlerde $0$ olan fonksiyondur; işaretler $\nu$'nün yönlendirmesinin işaretleridir.

::: proposition prop:oint-dual-form (Bir altmanifoldun dual formu) {lean="none: Mathlib has no integration of differential forms on manifolds"}
$M$ yönlendirilmiş bir manifold ve $S \subseteq M$, boyutu $s$ olan kompakt, yönlendirilmiş bir altmanifold olsun; ikisi de sınırsız olsun. $\nu$'nün yönlendirmesi $\nu \oplus TS = TM$ ile verilsin. O zaman $M$ üzerindeki her kapalı $s$-form $\omega$ için şu geçerlidir:
$$ \int_S \omega = \int_M \eta_S \wedge \omega . $$ {#eq:oint-dual-rule}
$M$ kompakt ve bağlantılı ise bu kural $\eta_S$'nin $H^k(M)$ içindeki sınıfını belirler.
:::

::: proof
$k \geq 1$ olsun. $k = 0$ durumu açıktır. $\nu$'nün toplam uzayını önce lif gelecek şekilde yönlendirelim. $de$, sıfır kesitinde $\nu_z \oplus T_zS$ üzerinde özdeşlik olduğundan, $e$ orada yönlendirmeyi korur ve süreklilik gereğince her lif diski üzerinde de korur. Böylece sağ taraf $\int_\nu \tau \wedge e^*\omega$ olur. $\pi \colon \nu \to S$ izdüşüm olsun. $r \in [0, 1]$ için $v \mapsto rv$ dönüşümleri, $\pi$ ile ardından gelen sıfır kesitinin bileşkesinden özdeşliğe bir homotopidir. Böylece @thm:drc-homotopy-invariance ispatı gereğince, uzunluğu $c$'den küçük vektörler üzerindeki bir $\beta$ formu için $e^*\omega - \pi^*(\omega|_S) = d\beta$ olur. Şimdi $\tau \wedge d\beta = (-1)^k d(\tau \wedge \beta)$'dır ve $\tau \wedge \beta$ kompakt desteklidir. Böylece @thm:stk-stokes gereğince $\tau \wedge d\beta$'nın integrali $0$'dır. Önce lifin geldiği yerel bir çarpımda, $\tau \wedge \pi^*(\omega|_S)$ içinde $\tau$'nun yalnızca $k$ lif yönünün hepsini içeren kısmı katkı verir. Fubini teoremi ve @eq:oint-thom-fibre gereğince şunu buluruz:
$$ \int_\nu \tau \wedge \pi^*(\omega|_S) = \int_S \Bigl( \int_{\nu_z} \tau \Bigr) \omega = \int_S \omega . $$
Son iddia, @eq:drc-poincare-pairing eşlemesi dejenere olmadığı için elde edilir.
:::

*Başka kitaplar.* Bott ve Tu [@bott1982, Kısım 5 ve 6] $\int_S \omega = \int_M \omega \wedge \eta'$ kuralını kullanır ve lifi sona koyar. $\omega$ ve $\eta_S$'nin dereceleri $s$ ve $k$ olduğundan, bu $\eta' = (-1)^{ks} \eta_S$ verir.

::: example ex:oint-torus-forms (Simit)
$T^2$ üzerinde $S_{(a, b)}$, sınıfı $(a, b)$ olan ve $\gcd(a, b) = 1$ koşulunu sağlayan kapalı bir eğri olsun. O zaman $\int_S dx = a$ ve $\int_S dy = b$'dir. $b \, dx - a \, dy$ formu @eq:oint-dual-rule kuralını sağlar:
$$ \int_{T^2} (b \, dx - a \, dy) \wedge dx = a , \qquad \int_{T^2} (b \, dx - a \, dy) \wedge dy = b . $$
Böylece bu form, $S$'nin yakınında yaşamadığı hâlde $\eta_S$'nin sınıfındadır. İki sınıf için şu geçerlidir:
$$ \int_{T^2} (b \, dx - a \, dy) \wedge (d \, dx - c \, dy) = ad - bc . $$
Bu, @eq:oint-torus ile verilen kesişim sayısıdır. Sonraki teorem bunun bir rastlantı olmadığını söyler.
:::

## Bir integral olarak kesişim sayısı

::: theorem thm:oint-intersection-form (İntegral olarak kesişim sayıları) {lean="none: Mathlib has no integration of differential forms on manifolds"}
$M$ yönlendirilmiş bir manifold ve $T \subseteq M$, koboyutu $k \geq 1$ olan kompakt, yönlendirilmiş bir altmanifold olsun; ikisi de sınırsız olsun.

1. $X$, boyutu $k$ olan kompakt, yönlendirilmiş ve sınırsız bir manifold ve $f \colon X \to M$ pürüzsüz ise $I(f, T) = \int_X f^* \eta_T$ olur.
2. $S \subseteq M$, boyutu $k$ olan kompakt, yönlendirilmiş ve sınırsız bir altmanifold ise şu geçerlidir:
$$ S \cdot T = \int_S \eta_T = \int_M \eta_S \wedge \eta_T . $$ {#eq:oint-intersection-form}
:::

::: proof
Madde 2, $S$'nin içerme dönüşümü için madde 1'den ve $\omega = \eta_T$ için @prop:oint-dual-form önermesinden elde edilir. Madde 1'de her iki taraf yalnızca $f$'nin homotopi sınıfına bağlıdır: sağ taraf için bu, @thm:drc-homotopy-invariance ve Stokes teoremi gereğincedir. Bu yüzden $f \pitchfork T$ ve $f^{-1}(T) = \{x_1, \dots, x_m\}$ olsun.

*İnce bir tüp alabiliriz.* $r \in (0, 1]$ için $\tau_r$, $\tau$'nun $v \mapsto v/r$ altındaki geri çekmesi olsun. Bu, $|v| \geq rc'$ için $0$ olan bir Thom formudur. $1 \leq t \leq 1/r$ için $v \mapsto tv$ dönüşümleri bir homotopidir ve $\tau$'nun bunlar altındaki geri çekmeleri $|v| \geq c'$ için $0$'dır. Böylece $\tau_r - \tau = d\beta$ olur; burada $\beta$ da $|v| \geq c'$ için $0$'dır. Dolayısıyla $\eta_T$'nin sınıfı ve $f^*\eta_T$'nin integrali $r$'ye bağlı değildir.

*Bir noktanın yakınında.* $z = f(x_i)$ olsun. $z$'nin $T$ içindeki, bir yuvara difeomorf olan bir $O$ komşuluğu üzerinde $\nu$ için pozitif bir ortonormal çatı seçelim. Böylece $x_i$ yakınında $e^{-1} \circ f$ dönüşümü, $b(x) \in O$ ve $a(x) \in \mathbb{R}^k$ olan bir $(b, a)$ ikilisidir. $f \pitchfork T$ olduğundan $a$'nın $x_i$ noktasındaki türevi tersinirdir ve ters görüntü yönlendirmesinin tanımı gereğince determinantının işareti $\operatorname{sign}(x_i)$'dir. Böylece $a$, $x_i$'nin küçük bir $B_i$ komşuluğundan $\mathbf{0}$ çevresindeki bir yuvar üzerine bir difeomorfizmadır. $B_i$ kümeleri ayrıktır. Küçük $r$ için, $rc'$ yarıçaplı yuvar her $i$ için $a(B_i)$ içindedir ve $f$, kompakt $X \setminus \bigcup_i B_i$ kümesini $rc'$ yarıçaplı tüpün dışına gönderir. Böylece $\int_X f^*\eta_T$, $B_i$ kümeleri üzerindeki integrallerin toplamıdır.

*Değer.* $O$'yu $z$'ye büzelim ve $a$'yı değiştirmeyelim. Bu, $B_i$ üzerinde $(b, a)$'dan $(z, a)$'ya bir homotopidir. $\tau_r$'nin geri çekmesi bütün homotopi boyunca $|a(x)| \geq rc'$ için $0$'dır, bu yüzden Stokes teoremi gereğince integral değişmez. Sonunda bu, $a^*(\tau_r|_{\nu_z})$'nin integralidir. @eq:oint-thom-fibre gereğince ve $a$ bir difeomorfizma olduğundan, bu integral $\operatorname{sign}(x_i)$'dir.
:::

Demek ki formların kama çarpımı kesişimlerin arkasındaki cebirdir ve kohomolojideki kup çarpımına karşılık gelir (@thm:drc-de-rham). $M$ kompakt ise $S \cdot T$ yalnızca $\eta_S$ ve $\eta_T$'nin sınıflarına bağlıdır.

## Bir demetin Euler sayısı

$\pi \colon E \to S$, rankı $k$ olan yönlendirilmiş bir vektör demeti olsun; tabanı $S$, aynı $k$ boyutunda, kompakt, yönlendirilmiş ve sınırsız bir manifold olsun. Sıfır kesiti, boyutu $2k$ olan $E$ manifoldu içinde $S$'nin bir kopyasıdır.

::: definition def:oint-euler-number (Euler sayısı) {lean="none: Mathlib has no intersection numbers of submanifolds"}
Toplam uzay $E$'yi önce lif, sonra taban gelecek şekilde yönlendirelim. Sıfır kesitinin öz kesişimine bir **vektör demetinin Euler sayısı** (Euler number of a vector bundle), burada $E$'nin Euler sayısı, denir:
$$ e(E) = S \cdot S \quad \text{uzay: } E . $$ {#eq:oint-euler-number}
:::

Bir $\sigma$ kesiti, $t\sigma$ ile sıfır kesitine homotoptur. Böylece $e(E) = I(\sigma, S)$ olur. $\sigma$'nın yalnızca yozlaşmamış sıfırları olsun ve $A$, $\sigma$'nın bir $p$ sıfırındaki türevinin pozitif çatılarda $T_pS \to E_p$ dönüşümü olarak yazılışı olsun. $p$'nin işareti şunun işaretidir:
$$ \det \begin{pmatrix} A & 0 \\ I & I \end{pmatrix} = \det A , \qquad \text{dolayısıyla} \qquad e(E) = \sum_{\sigma(p) = 0} \operatorname{sign} \det A_p . $$ {#eq:oint-euler-zeros}
$e(E) \neq 0$ olan bir demetin sıfırsız bir kesiti yoktur. $E$'nin yönlendirmesinde önce taban gelirse sayı $(-1)^{k^2}$ çarpanıyla değişir. Bu bir fark yaratmaz, çünkü tek $k$ için sayı, @prop:oint-symmetry önermesinin 4 numaralı maddesi gereğince $0$'dır. Liflerin ya da $S$'nin yeni bir yönlendirmesi $e(E)$'nin işaretini değiştirir. Teğet demet $E = TS$ için ikisi birlikte değişir, bu yüzden $e(TS)$ yönlendirmeye bağlı değildir. @eq:oint-euler-zeros gereğince bu sayı, $S$ üzerindeki bir alanın indislerinin toplamıdır. $S$, boyutu $2k$ olan yönlendirilmiş bir manifoldun altmanifoldu ise tüp $S \cdot S = e(\nu_S)$ verir.

::: example ex:oint-clutching (Küre üzerindeki demetler)
$E_{R_m}$, @def:vbd-clutching tanımındaki, $S^2$ üzerinde yapıştırma fonksiyonu $R_m(\theta)$, yani $m\theta$ kadar dönme olan demet olsun. Geçiş matrislerinin determinantları pozitiftir, bu yüzden iki aşikârlaştırma onu yönlendirir. $S^2$'nin yönlendirmesi, yuvarın sınırı olarak aldığı yönlendirme olsun. O zaman güney kutbundan izdüşüm olan $\varphi_S$ haritası yönlendirmeyi korur, $\varphi_N$ ise ters çevirir.

Kürenin alt yarısı olan $|\varphi_N| \leq 1$ diski üzerinde sabit $\mathbf{e}_1$ kesitini alalım. Ekvator üzerinde öbür aşikârlaştırma bu kesiti $R_m(\theta)\mathbf{e}_1$ olarak gösterir; bu da $e^{im\theta}$ karmaşık sayısıdır. Orada iki haritanın $\theta$ açısı aynıdır. Karmaşık sayı olarak $v = \varphi_S(p)$ olsun. $m \geq 0$ için $v^m$ fonksiyonu, $m < 0$ için $\bar{v}^{|m|}$ fonksiyonu kesiti $|v| \leq 1$ diski üzerinde devam ettirir. $m = 0$ için sıfır yoktur ve sayı $0$'dır. $m \neq 0$ için tek sıfır kuzey kutbudur ve küçük bir çember üzerinde derecesi $m$'dir. Onu yozlaşmamış sıfırlara ayırırsak @lem:oint-direction şunu verir:
$$ e(E_{R_m}) = m . $$ {#eq:oint-clutching}
*Teğet demet.* @eq:vbd-ts2-clutching gereğince koordinat çatıları, determinantı $-1$ olan bir matrisle yapıştırılır, çünkü $\varphi_N$ yönlendirmeyi ters çevirir. $\varphi_N$'nin ikinci çatı vektörünü yansıtalım. Bu, ikinci sütunu $-1$ ile çarpar ve sonuç $-R_2(\theta)$, yani $2\theta + \pi$ kadar dönmedir. Dolanım sayısı $2$'dir, bu yüzden $e(TS^2) = 2$ olur. Bu, yükseklik alanının indislerinin toplamıdır.
:::

$\mathbb{C}P^2$ içinde $L$ doğrusu $L \cdot L = 1$ eşitliğini sağlar, bu yüzden normal demetinin Euler sayısı $1$'dir. Bu demet, izomorfizma farkıyla $E_{R_1}$ demetidir: $L$ bir küre olduğu hâlde $L$'nin tüpü bir çarpım değildir.

::: check chk:oint-duality
1. $S$, boyutu $n$ olan yönlendirilmiş bir $M$ manifoldunda bir nokta olsun. @eq:oint-dual-rule, $\eta_S$ hakkında ne söyler?
2. $S^1 \times S^2$ içinde $S = S^1 \times \{q\}$ ve $T = \{p\} \times S^2$ olsun. $\eta_S$ ve $\eta_T$'nin sınıflarında kapalı formlar verin ve $S \cdot T$'yi işaret farkıyla hesaplayın.
3. Hangi $E_{R_m}$ demetlerinin sıfırsız bir kesiti vardır?
:::
