---
title: Hacim formları ve sınır yönlendirmesi
source: content/G4-manifolds/09-integration-stokes/02-stk-volume-forms.md
source_hash: "a7990868"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$S^2$ küresinin $\omega_p(v, w) = \det(p, v, w)$ alan formu (@eq:dfm-area-form), $T_pS^2$ uzayının bir $(v, w)$ tabanı üzerinde ancak ve ancak taban dıştan bakıldığında saat yönünün tersine dönüyorsa pozitiftir. Yani hiçbir yerde $0$ olmayan tek bir form, dış yönlendirmeyi her noktada aynı anda kaydeder. Bu kısım, her yönlendirmenin böyle bir formdan geldiğini gösterir ve sonra bir manifoldun sınırını yönlendirir.

## Hacim formları

::: definition def:stk-volume-form (Hacim formu)
$n \ge 1$ boyutlu bir $M$ manifoldu üzerinde her $p$ noktasında $\mu_p \ne 0$ olan bir $\mu \in \Omega^n(M)$ $n$-formuna **hacim formu** (volume form) denir. Her $T_pM$ uzayının her pozitif tabanı için $\mu_p(v_1, \dots, v_n) > 0$ ise, $\mu$ formu $M$'nin bir yönlendirmesi için pozitiftir.
:::

::: lean def:stk-volume-form
:::

Bir haritada $\mu = f \, dx^1 \wedge \dots \wedge dx^n$ olur; burada $f = \mu(\partial_1, \dots, \partial_n)$ ve $f \ne 0$'dır. $S^2$ üzerinde alan formu, küresel koordinatlarda $\sin\varphi \, d\varphi \wedge d\theta$ biçimindedir (@eq:dfm-area-spherical) ve $\sin\varphi > 0$'dır. $\varphi_N$ haritasında ise $-4(1 + u^2 + v^2)^{-2} \, du \wedge dv$ biçimindedir (@eq:dfm-area-stereo). Dolayısıyla $(\varphi, \theta)$ küresel haritası dış yönlendirme için pozitiftir, $\varphi_N$ ise negatiftir.

::: theorem thm:stk-volume-form-orientable (Hacim formları ve yönlendirmeler) {lean="none: this library has orientations and volume forms, but not this result"}
$n \ge 1$ boyutlu bir $M$ manifoldu, sınırı olsun ya da olmasın, ancak ve ancak bir hacim formu varsa yönlendirilebilirdir. Her hacim formu tek bir yönlendirme için pozitiftir ve iki hacim formu ancak ve ancak oranları pozitif bir fonksiyon ise aynı yönlendirme için pozitiftir.
:::

::: proof
$\mu$ bir hacim formu olsun. Her $p$ noktasında, pozitif tabanlarında $\mu_p > 0$ olan $T_pM$ yönlendirmesini seçin. $(U, x)$, $U$ bağlantılı olacak biçimde bir harita olsun. O zaman $f = \mu(\partial_1, \dots, \partial_n)$ fonksiyonunun $U$ üzerinde sıfırı yoktur, dolayısıyla tek bir işareti vardır. Yani $f > 0$ ise harita pozitiftir, $f < 0$ ise negatiftir ve noktasal yönlendirme süreklidir. $\mu$'nün pozitif olduğu her diğer yönlendirme, her noktada bu yönlendirmeye eşittir. $\nu$ ikinci bir hacim formu ise $\nu = g \mu$ olur; burada $g = \nu(\partial_1, \dots, \partial_n) / f$ pürüzsüz bir fonksiyondur ve $\nu$ ancak ve ancak $g > 0$ ise aynı yönlendirme için pozitiftir.

Tersine, $M$ yönlendirilmiş olsun. $M$'yi tanım kümeleri bağlantılı olan $(U_\alpha, x_\alpha)$ haritalarıyla örtün. Her harita pozitif ya da negatiftir ve işareti $\epsilon_\alpha = \pm 1$'dir. $\{\rho_\alpha\}$, $\operatorname{supp} \rho_\alpha \subseteq U_\alpha$ olan bir birimin ayrışımı olsun (@thm:pou-partition-exists). Şunu yazın:
$$ \mu = \sum_\alpha \epsilon_\alpha \rho_\alpha \, dx_\alpha^1 \wedge \dots \wedge dx_\alpha^n , $$ {#eq:stk-volume-glue}
burada her terim $U_\alpha$ dışında $0$ ile genişletilmiştir. Toplam yerel sonludur, dolayısıyla $\mu$ pürüzsüzdür. $(v_1, \dots, v_n)$, $T_pM$ uzayının pozitif bir tabanı olsun. Her terim $\epsilon_\alpha \rho_\alpha(p) \det(dx_\alpha^i(v_j)) \ge 0$ verir ve $\rho_\alpha(p) > 0$ olan terimler pozitif bir değer verir. $\rho_\alpha(p)$ değerlerinin toplamı $1$ olduğundan en az bir böyle terim vardır. Böylece $\mu_p(v_1, \dots, v_n) > 0$ olur ve $\mu$ bir hacim formudur.
:::

$T^2$ simidi, açı haritalarının $d\theta \wedge d\varphi$ hacim formuna sahiptir. @prop:stk-mobius gereğince açık Möbius şeridinin hacim formu yoktur.

## Yönlendirmeyi koruyan dönüşümler

::: definition def:stk-orientation-preserving (Yönlendirmeyi koruyan dönüşümler)
$M$ ve $N$ aynı boyutlu yönlendirilmiş manifoldlar ve $F \colon M \to N$ yerel bir difeomorfizma olsun. Her $dF_p$, $T_pM$ uzayının pozitif tabanlarını $T_{F(p)}N$ uzayının pozitif tabanlarına götürüyorsa $F$'ye **yön koruyan** (orientation preserving) dönüşüm, pozitif tabanları negatif tabanlara götürüyorsa yönlendirmeyi tersine çeviren dönüşüm denir.
:::

::: lean def:stk-orientation-preserving
:::

$\mu$, $N$ üzerinde pozitif bir hacim formu ise geri çekmenin tanımı gereğince $F$ ancak ve ancak $F^*\mu$ formu $M$ üzerinde pozitif ise yönlendirmeyi korur. $\mathbb{R}^n$ içindeki açık kümeler arasındaki bir dönüşüm için bu, Jacobi determinantının işaretidir (@prop:dfm-top-pullback). Bir harita, $\mathbb{R}^n$'ye giden bir dönüşüm olarak ancak ve ancak yönlendirmeyi koruyorsa pozitiftir. $S^n$ küresinin antipodal dönüşümü, $n$ tek sayı ise dış yönlendirmeyi korur, $n$ çift sayı ise tersine çevirir. Bunu @sec:stk-orientation kısmında gördük.

## Yönlendirme çift örtüsü

Yönlendirilemeyen bir manifoldun, yönlendirilebilen iki yapraklı bir örtüsü vardır. Örtünün bir noktası, $M$'nin bir noktası ile onun teğet uzayının iki yönlendirmesinden biridir.

::: definition def:stk-orientation-cover (Yönlendirme çift örtüsü)
$M$, $n \ge 1$ boyutlu bir manifold olsun. $p \in M$ ve $o$, $T_pM$ uzayının bir yönlendirmesi olmak üzere $(p, o)$ ikililerinin $\widetilde{M}$ kümesine, $\pi(p, o) = p$ dönüşümüyle birlikte, $M$'nin **yönlendirme çift örtüsü** (orientation double cover) denir. $M$'nin her $(U, x)$ haritası için, $o_x(p)$ koordinat tabanının sınıfı olmak üzere $U^\pm = \{(p, \pm o_x(p)) : p \in U\}$ kümeleri, $\widetilde{M}$ üzerindeki $x \circ \pi$ haritalarının tanım kümeleridir.
:::

::: lean def:stk-orientation-cover
:::

::: proposition prop:stk-double-cover (Yönlendirme çift örtüsü) {lean="none: this library has the orientation double cover as a set, but not its smooth structure"}
@def:stk-orientation-cover içindeki haritalar, $\widetilde{M}$ üzerinde Hausdorff ve ikinci sayılabilir bir topolojinin pürüzsüz bir atlasını oluşturur. $\pi$ dönüşümü ikiye bir olan yerel bir difeomorfizmadır. $(p, o)$ noktasındaki teğet uzayın, $d\pi$ ile $o$'ya giden yönlendirmesi vardır ve bu, $\widetilde{M}$ üzerinde bir yönlendirmedir.
:::

::: proof
$U^+$ üzerindeki $x \circ \pi$ ile $V^+$ üzerindeki $y \circ \pi$ haritaları, $o_x(p) = o_y(p)$ olan $(p, o_x(p))$ noktalarının kümesinde kesişir. Bu küme, $y \circ x^{-1}$ geçişinin determinantının pozitif olduğu $U \cap V$ parçasıdır. Bu parça açıktır ve $\widetilde{M}$'nin iki haritasının geçişi orada $y \circ x^{-1}$'dir. Öbür durumlar aynıdır. Yani haritalar pürüzsüz bir atlas oluşturur ve bu haritalarda $\pi$ yerel bir difeomorfizmadır. $\widetilde{M}$'nin aynı $p$ üzerindeki iki farklı noktası ayrık $U^+$ ve $U^-$ kümelerinde yer alır. $M$'nin farklı noktaları üzerindeki noktalar ise $M$'nin açık kümelerinin ters görüntüleriyle ayrılır. $M$'nin sayılabilir bir atlası, $\widetilde{M}$'nin sayılabilir bir atlasını verir. Son olarak, $U^+$ üzerindeki $x \circ \pi$ haritası, $(p, o_x(p))$ noktasındaki verilen yönlendirmeyi $o_x(p)$ koordinat yönlendirmesine götürür, dolayısıyla pozitif bir haritadır. $U^-$ üzerinde harita, ilk koordinatının işareti değiştirildikten sonra pozitif olur.
:::

$M$ yönlendirilmişse $\widetilde{M}$, her yönlendirme için bir tane olmak üzere $M$'nin iki kopyasıdır. İlgi çekici olanlar öbür durumlardır.

::: example ex:stk-projective-cover ($\mathbb{R}P^2$'nin örtüsü)
$o_p$, $T_pS^2$ uzayının dış yönlendirmesi olmak üzere $p \mapsto (\pi(p), d\pi_p(o_p))$ dönüşümü, $S^2$'den $\mathbb{R}P^2$'nin yönlendirme çift örtüsü üzerine bir difeomorfizmadır. Bu dönüşüm birebirdir, çünkü $a$ yönlendirmeyi tersine çevirir: $p$ ve $-p$ noktaları $\pi(p)$ noktasında iki farklı yönlendirme verir. Haritalarda dönüşüm $\pi$'nin kendisidir, dolayısıyla yerel bir difeomorfizmadır. Yani @def:stk-orientation-cover içindeki örtü küredir ve antipodal dönüşüm iki yaprağının yerini değiştirir.
:::

$E_1$ Möbius şeridi için örtü $S^1 \times \mathbb{R}$ silindiridir ve @fig:stk-double-cover içindeki resmin gösterdiği gibi şeridin çevresinde iki kez dolanır. Şeridin $[t, v]$ noktası, $(t, v)$ noktasında $(\partial_t, \partial_v)$ ile gelen yönlendirmeyle birlikte, ters yönlendirmeli $[t + 2\pi, -v]$ ile aynıdır. Dolayısıyla örtü, düzlemin $(t, v) \sim (t + 4\pi, v)$ bağıntısıyla bölümüdür.

::: figure fig:stk-double-cover {fig=g4-stk-double-cover width=1.0}
Möbius şeridinin yönlendirme çift örtüsü. (a) Orta çemberi ve bir tur sonra ters dönerek geri gelen küçük bir dönen çemberiyle şerit. (b) Üzerindeki silindir, $t \in [0, 4\pi]$ açılarıyla. İşaretli $t \in [0, 2\pi]$ ve $t \in [2\pi, 4\pi]$ yaylarının her biri şeridin tamamını örter ve dönen çember silindir üzerinde yönünü korur.
:::

## Sınır yönlendirmesi

Kapalı birim diskte sınır çemberi genellikle disk solda kalacak biçimde saat yönünün tersine dolaşılır. $1 \le |x| \le 2$ dairesel halkasında dış çember saat yönünün tersine, iç çember saat yönünde dolaşılır. Tek bir kural ikisini de verir.

$M$'nin sınırı olsun ve $p \in \partial M$ olsun. Değerleri $\mathbb{H}^n = \{x^n \ge 0\}$ yarı uzayında olan bir sınır haritasında $dx^n(v) < 0$ ise $v \in T_pM$ vektörü dışa doğrudur (@def:smf-half-space). Bu, sınır haritasına bağlı değildir, çünkü bir geçiş $\partial \mathbb{H}^n$'yi kendi içine, iç kısmı iç kısma götürür. Dolayısıyla sınır üzerinde $\partial y^n / \partial x^n > 0$ olur.

::: definition def:stk-boundary-orientation (Sınır yönlendirmesi) {lean="none: the definition uses the smooth structure of the boundary, which Mathlib does not have"}
$M$, $n \ge 1$ boyutlu, sınırı olan, yönlendirilmiş bir manifold olsun. $\partial M$'nin **sınır yönlendirmesi** (boundary orientation) şöyledir: dışa doğru bir $N$ vektörü için $(N, v_1, \dots, v_{n-1})$, $T_pM$ uzayının pozitif bir tabanı ise $T_p\partial M$ uzayının $(v_1, \dots, v_{n-1})$ tabanı pozitiftir. $n = 1$ için, dışa doğru bir vektör $T_pM$ uzayının pozitif tabanı ise sınır noktası $+1$ işaretini alır, değilse $-1$ alır.
:::

Kısaca, dış normal önce gelir. Dışa doğru iki vektörden biri, öbürünün pozitif bir katı ile $\partial M$'nin bir teğet vektörünün toplamıdır, dolayısıyla kural $N$'ye bağlı değildir. $[a, b]$ aralığında $\partial_t$ yönlendirmesiyle $b$ noktası $+1$, $a$ noktası $-1$ alır. Kapalı disk için $p = (1, 0)$ noktasında dışa doğru vektör $e_1$'dir ve $(e_1, e_2)$ pozitiftir, dolayısıyla $e_2$ pozitiftir: çember saat yönünün tersine dolaşılır. Dairesel halkanın iç çemberinde $(1, 0)$ noktasında dışa doğru vektör $-e_1$'dir ve $(-e_1, -e_2)$ pozitiftir, dolayısıyla çember saat yönünde dolaşılır. @fig:stk-boundary bu kuralları çizer.

::: figure fig:stk-boundary {fig=g4-stk-boundary width=1.0}
Önce dış normal. (a) Kapalı disk: her sınır noktasında dış $N$ normali ile pozitif $v$ teğeti saat yönünün tersine bir ikili oluşturur. (b) Dairesel halka: dış çember saat yönünün tersine, iç çember saat yönünde dolaşılır ve her iki durumda da bölge solda kalır. (c) Dolu silindir: üstte sınır yönlendirmesi yukarıdan bakıldığında saat yönünün tersine, altta yukarıdan bakıldığında saat yönünde, yan yüzde dıştan bakıldığında saat yönünün tersine döner.
:::

Sınır yönlendirmesi süreklidir. $(U, x)$ pozitif bir sınır haritası olsun. Bir sınır noktasında $-\partial_n$ dışa doğrudur ve $(-\partial_n, \partial_1, \dots, \partial_{n-1})$, $(\partial_1, \dots, \partial_n)$ tabanından $n - 1$ yer değiştirme ve bir işaret değişikliğiyle elde edilir. Böylece $\partial M$'nin $(x^1, \dots, x^{n-1})$ haritası her noktada $(-1)^n$ işaretini taşır. Özel olarak,
$$ \partial \mathbb{H}^n = \mathbb{R}^{n-1} \text{ ve işareti } (-1)^n . $$ {#eq:stk-half-space-boundary}
Çarpım yönlendirmeli $M \times [0, 1]$ için, $\partial_t$ en sonda olmak üzere, dışa doğru vektör $t = 1$ noktasında $\partial_t$, $t = 0$ noktasında $-\partial_t$'dir. Dolayısıyla $\dim M = m$ için $\partial(M \times [0, 1]) = (-1)^{m} (M \times \{1\} - M \times \{0\})$ olur. $[0, 1] \times M$ için ise işaret olmadan $M \times \{1\}$ eksi $M \times \{0\}$ elde edilir.

::: proposition prop:stk-boundary-sphere (Sınır olarak küre) {lean="none: the statement uses the boundary orientation, which this library has not defined yet"}
Kapalı yuvarın standart yönlendirmesi için $S^{n-1} = \partial \bar B^n$ kümesinin sınır yönlendirmesi, @sec:stk-orientation kısmındaki dış normal ile $S^{n-1}$ yönlendirmesidir.
:::

::: proof
$p \in S^{n-1}$ noktasında $p$ vektörü yuvardan dışa doğrudur. $T_pS^{n-1}$ uzayının $(v_1, \dots, v_{n-1})$ tabanı, ancak ve ancak $(p, v_1, \dots, v_{n-1})$, $\mathbb{R}^n$ uzayının pozitif bir tabanı ise sınır yönlendirmesi için pozitiftir. Bu da dış yönlendirmenin tanımıdır.
:::

::: check chk:stk-volume-forms
1. $x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy$ ifadesi $\mathbb{R}^3$ üzerinde bir hacim formu mudur? Peki $S^2$ üzerinde, içerme dönüşümüyle geri çekildikten sonra?
2. $[0, 1] \times \mathbb{R}$ şeridini $(\partial_t, \partial_v)$ ile yönlendirin. İki sınır doğrusunun her biri hangi yöne doğru gider?
3. $S^2$ küresinin $(x, y, z) \mapsto (x, y, -z)$ dönüşümünün dış yönlendirmeyi tersine çevirdiğini gösterin.
:::
