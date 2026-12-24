---
title: "Sınıflandırma teoremi"
source: content/G12-lie-groups/10-compact-classification/06-ccls-theorem.md
source_hash: "6b99ccf0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki soru kalır. Bir kompakt bağlantılı grubu kök verisi belirler mi? Ve her kök verisi bir gruba ait midir? Simitler için cevaplar kolaydır: veri, kökü olmayan bir kafestir ve bir $X^\vee$ kafesi, $V = X^\vee \otimes \mathbb{R}$ ile $iV/2\pi iX^\vee$ simidini verir. Şimdi kökleri ekleriz.

## Teklik

::: theorem thm:ccls-uniqueness (Kök verisi grubu belirler) {lean="none: the proof is long and is left to a later pass"}
$G$ ve $G_1$, maksimal simitleri $T$ ve $T_1$ olan kompakt bağlantılı Lie grupları, $f \colon X_*(T) \to X_*(T_1)$ de kök verilerinin bir izomorfizması olsun.

1. $\phi(T) = T_1$ olan ve $i\mathfrak{t}$ üzerindeki türevi $f$ olan bir $\phi \colon G \to G_1$ izomorfizması vardır.
2. $\phi'$ böyle başka bir izomorfizma ise öyle bir $t \in T$ vardır ki her $x \in G$ için $\phi'(x) = \phi(txt^{-1})$'dir.
:::

::: proof
Plan şudur. İzomorfizma teoremi karmaşık Lie cebirlerinin bir izomorfizmasını verir. Kök vektörlerini, bu izomorfizma $\mathfrak{g}$'yi $\mathfrak{g}_1$'e götürecek biçimde seçeriz. Sonra kafesler, izomorfizmanın evrensel örtü gruplarından $G$ ve $G_1$'e indiğini gösterir.

*Madde 1, Lie cebirleri.* $f$'yi doğrusal bir $i\mathfrak{t} \to i\mathfrak{t}_1$ izomorfizmasına genişletiriz. $G$'nin eş köklerini $G_1$'inkilere götürür. $i\mathfrak{z}$'yi de $i\mathfrak{z}_1$'e götürür, çünkü bunlar bütün köklerin ortak sıfırlarının kümeleridir. $\{\alpha_1, \dots, \alpha_\ell\}$, $\Phi$'nin bir tabanı olsun. $\beta_i = f_*\alpha_i$ elemanları $G_1$'in köklerinin bir tabanıdır ve $f_*$ kök sistemlerinin bir izomorfizmasını verir. @thm:mtor-su2-root gereğince öyle $E_i \in \mathfrak{g}_{\alpha_i}$'ler vardır ki $F_i = -\sigma E_i$, $[E_i, F_i] = \alpha_i^\vee$'yi sağlar. $\sigma_1$, $(\mathfrak{g}_1)_{\mathbb{C}}$'nin eşlenik alması olmak üzere, $\beta_i$ için $E'_i$ ve $F'_i = -\sigma_1E'_i$'yi aynı biçimde seçin. @thm:ccls-isomorphism gereğince $E_i \mapsto E'_i$ ve $F_i \mapsto F'_i$ olan bir $g \colon \mathfrak{s}_{\mathbb{C}} \to (\mathfrak{s}_1)_{\mathbb{C}}$ izomorfizması vardır. $\Phi = \varnothing$ için iki cebir de $0$'dır.

$g\sigma$ ve $\sigma_1g$ dönüşümleri eşlenik doğrusaldır, parantezleri korur ve $E_i$'ler ile $F_i$'ler üzerinde aynıdır. Bunlar $\mathfrak{s}_{\mathbb{C}}$'yi üretir, dolayısıyla $g\sigma = \sigma_1g$ ve $g(\mathfrak{s}) = \mathfrak{s}_1$'dir. Ayrıca $g(\alpha_i^\vee) = \beta_i^\vee = f(\alpha_i^\vee)$'dir, dolayısıyla $i\mathfrak{t}_{\mathfrak{s}}$ üzerinde $g = f$'dir. $i\mathfrak{z}$ üzerindeki $f$ ile birlikte, karmaşık doğrusal genişlemesi $i\mathfrak{t}$ üzerinde $f$ olan bir $\psi \colon \mathfrak{g} \to \mathfrak{g}_1$ Lie cebiri izomorfizması elde ederiz.

*Madde 1, gruplar.* $q \colon \widehat G \to G$ ve $q_1 \colon \widehat G_1 \to G_1$ evrensel örtüler olsun. @thm:lcor-integrate gereğince $\psi$, bir $\Psi \colon \widehat G \to \widehat G_1$ izomorfizmasının türevidir. @thm:ccls-fundamental-group teoreminin ispatı şunu gösterir:
$$ \ker q = \{ \widehat{\exp}(2\pi iH) : H \in X_*(T) \} , $$ {#eq:ccls-kernel}
Aynısı $q_1$ için de geçerlidir. $f$, $X_*(T)$'yi $X_*(T_1)$ üzerine götürdüğünden $\Psi(\ker q) = \ker q_1$ elde ederiz. Demek ki $\Psi$, türevi $\psi$ olan bir $\phi \colon G \to G_1$ izomorfizması verir. $\phi(T) = \exp(\psi(\mathfrak{t})) = T_1$'dir.

*Madde 2.* $G$'nin $\chi = \phi^{-1} \circ \phi'$ otomorfizması $T$ üzerinde birim dönüşümdür. Demek ki $d\chi$ her kök uzayını kendisine götürür ve bir $c_i \in \mathbb{C}$ ile $d\chi(E_i) = c_iE_i$'dir. $d\chi$, $\sigma$ ile değişmeli olduğundan $d\chi(F_i) = \bar c_iF_i$'dir. $\alpha_i^\vee$ parantezi sabit kalır, dolayısıyla $|c_i| = 1$'dir. $\alpha_i$'ler $i\mathfrak{t}$ üzerinde doğrusal bağımsızdır, dolayısıyla bütün $i$'ler için $e^{i\alpha_i(H)} = c_i$ olan bir $H \in i\mathfrak{t}$ vardır. $t = \exp(iH)$ için $\operatorname{Ad}(t)$ ve $d\chi$ dönüşümleri $\mathfrak{t}$ üzerinde, $E_i$'ler üzerinde ve $F_i$'ler üzerinde aynıdır. Bunlar $\mathfrak{g}_{\mathbb{C}}$'yi üretir, dolayısıyla $\chi(x) = txt^{-1}$'dir.
:::

::: corollary cor:ccls-isomorphic (İzomorf gruplar) {lean="none: the proof needs the uniqueness and existence theorems for root data, which this library has not stated yet"}
İki kompakt bağlantılı Lie grubu ancak ve ancak kök verileri izomorf ise izomorftur.
:::

::: proof
$\phi \colon G \to G_1$ bir izomorfizma ise $\phi(T)$, $G_1$'in bir maksimal simididir ve @prop:ccls-datum-of-group uygulanır. Karşıtı @thm:ccls-uniqueness teoremidir.
:::

Teorem $G$'nin otomorfizmalarını da betimler. $\operatorname{Inn}(G)$, $x \mapsto gxg^{-1}$ iç otomorfizmalarının grubu, $\operatorname{Aut}(R)$ ise $G$'nin $R$ kök verisinin otomorfizmalarının grubu olsun. $\operatorname{Aut}(R)$, $W$'yi içerir.

::: corollary cor:ccls-automorphisms (Dış otomorfizmalar) {lean="none: the proof needs the uniqueness theorem for root data, which this library has not stated yet"}
$G$, kök verisi $R$ olan bir kompakt bağlantılı Lie grubu, $B$ de köklerin bir tabanı olsun. O zaman
$$ \operatorname{Aut}(G)/\operatorname{Inn}(G) \cong \operatorname{Aut}(R)/W \cong \{ f \in \operatorname{Aut}(R) : f_*(B) = B \} . $$ {#eq:ccls-outer}
:::

::: proof
$f \in \operatorname{Aut}(R)$ için $\phi_f$, $G$'nin, $i\mathfrak{t}$ üzerindeki türevi $f$ olan bir otomorfizması olsun. Bir iç otomorfizma farkıyla biriciktir, dolayısıyla $f \mapsto \phi_f$ bir $\operatorname{Aut}(R) \to \operatorname{Aut}(G)/\operatorname{Inn}(G)$ homomorfizması verir. Bu homomorfizma örtendir: $G$'nin bir otomorfizması $T$'yi $T$'nin bir eşleniğine götürür, dolayısıyla bir iç otomorfizmadan sonra $T$'yi $T$'ye götürür. $\phi_f$, $g$ ile eşleme ise $g \in N(T)$'dir ve $f$, $g$'nin $W$'deki sınıfının etkisidir. Demek ki çekirdek $W$'dir. İkinci izomorfizma için, tabanların odalara karşılık geldiğini ve iki taban için $W$'nin tam olarak bir elemanının birincisini ikincisine götürdüğünü kullanırız (@thm:mtor-weyl-roots). Demek ki $W$'nin $\operatorname{Aut}(R)$'deki her yan kümesi, $B$'yi koruyan tam olarak bir $f$ içerir.
:::

## Varlık

İlk adım yarı basit bir karmaşık Lie cebirini kompakt bir gruba götürür.

::: corollary cor:ccls-compact-group (Her cebir için kompakt bir grup) {lean="none: the proof needs the compact real form of a complex Lie algebra, which this library has not stated yet"}
$L$, $H$, $\mathfrak{u}$ ve $\mathfrak{t}$'si @thm:ccls-compact-form teoremindeki gibi olan yarı basit bir karmaşık Lie cebiri olsun. Lie cebiri $\mathfrak{u}$ olan, dolayısıyla $\mathfrak{g}_{\mathbb{C}} \cong L$ olan kompakt, basit bağlantılı bir $G$ Lie grubu vardır. $G$'nin, Lie cebiri $\mathfrak{t}$ olan simide göre kökleri, $L$'nin $H$'ye göre kökleridir.
:::

::: proof
@thm:lhaa-compact-algebra gereğince Lie cebiri $\mathfrak{u}$ olan bir kompakt Lie grubu vardır; $\mathfrak{u}$'nun merkezi $0$'dır. Birim bileşeninin kompakt bir $G$ evrensel örtü grubu vardır (@thm:ccls-weyl-finite). Kökler @prop:mtor-roots-a9 gereğince aynıdır.
:::

::: theorem thm:ccls-existence (Her kök verisi bir gruba aittir) {lean="none: the proof is long and is left to a later pass"}
Her $(X, \Phi, X^\vee, \Phi^\vee)$ kök verisi için, kök verisi ona izomorf olan bir kompakt bağlantılı Lie grubu vardır. ($\Phi$'nin $E_6$, $E_7$, $E_8$ ya da $F_4$ tipinde bir parçası varsa ispat, A9'un ispatsız verdiği Serre teoremini kullanır.)
:::

::: proof
$\Phi = \emptyset$ ise $\Phi^\vee = \emptyset$'dir ve $V = X^\vee \otimes \mathbb{R}$ olmak üzere $iV/2\pi iX^\vee$ simidinin verisi budur. $\Phi \ne \emptyset$ olsun.

*Lie cebiri.* @lem:ccls-datum-space gereğince $\Phi$, kendi gerçek germesi olan $E$'de bir kök sistemidir. İndirgenemez kök sistemlerinin ortogonal birleşimidir (@prop:rsys-decomposition) ve bunların her birinin tipi @thm:dynk-root-systems teoreminin tiplerinden biridir. $A_n$'den $D_n$'ye kadar olan tipler için $\mathfrak{sl}(n + 1, \mathbb{C})$, $\mathfrak{so}(2n + 1, \mathbb{C})$, $\mathfrak{sp}(2n, \mathbb{C})$ ve $\mathfrak{so}(2n, \mathbb{C})$ Lie cebirlerinin kök sistemleri bunlardır. İstisnai tipler için A9'un ispatsız verdiği Serre teoremini kullanırız (@thm:dynk-serre). $G_2$ için onun yerine @thm:ccls-g2 teoreminin cebirini kullanabiliriz; o teoremin ispatı bu kısmı gerektirmez. Bu cebirlerin direkt toplamı, kök sistemi $\Phi$ olan yarı basit bir Lie cebiridir.

*Örtü grubu.* @cor:ccls-compact-group gereğince karmaşıklaştırılmış Lie cebiri bu olan kompakt, basit bağlantılı bir $\widetilde S$ grubu vardır. $T_S$, onun kökleri $\Phi$ olan maksimal simidi olsun. @lem:ccls-datum-space lemmasındaki gibi $V = X^\vee \otimes \mathbb{R} = V_0 \oplus V_1$ olsun. $V_1$ uzayı $E$'nin dualidir, dolayısıyla onu, $\alpha^\vee \in \Phi^\vee$ elemanları eş kökler olacak biçimde $i\mathfrak{t}_S$ ile özdeşleştirebiliriz. O zaman $\widehat G = iV_0 \times \widetilde S$, Lie cebiri $iV_0 \oplus \mathfrak{s}$ olan bir Lie grubudur ve $iV$ bu cebirin maksimal değişmeli bir alt cebiridir. $\Gamma = \{ \widehat{\exp}(2\pi iv) : v \in X^\vee \}$ olsun.

*$\Gamma$ merkezîdir ve ayrıktır.* $v = v_0 + v_1 \in X^\vee$ ve $\alpha \in \Phi$ için $\alpha(v_1) = \alpha(v) \in \mathbb{Z}$'dir, dolayısıyla @thm:ccls-center gereğince $\exp(2\pi iv_1) \in Z(\widetilde S)$'dir. Demek ki $\Gamma$ merkezîdir. $V$'den kapalı $iV_0 \times T_S$ alt grubu üzerine $v \mapsto \widehat{\exp}(2\pi iv)$ dönüşümü, çekirdeği $\{0\} \times X_*(T_S)$ olan bir örtüdür. Bu çekirdek @lem:ccls-simply-connected-lattice gereğince $\mathbb{Z}\Phi^\vee$'dir. $X^\vee$ kafesi $\mathbb{Z}\Phi^\vee$'yi içerir ve $V$'de ayrıktır. Demek ki görüntüsü olan $\Gamma$ ayrıktır.

*Grup.* $G = \widehat G/\Gamma$ olsun. Bu, Lie cebiri $iV_0 \oplus \mathfrak{s}$ olan bağlantılı bir Lie grubudur. $iV$'nin görüntüsü olan $T$, $iV/2\pi iX^\vee$'ye izomorftur, dolayısıyla bir simittir. $G$, ikisi de kompakt olan $T$ ile $\widetilde S$'nin görüntüsünün çarpımıdır. Demek ki $G$ kompakttır ve $T$ bir maksimal simittir. $H \in V$ için $G$'de $\exp(2\pi iH) = e$ ancak ve ancak $\widehat{\exp}(2\pi iH) \in \Gamma$ ise geçerlidir. Bu, $H \in X^\vee + \mathbb{Z}\Phi^\vee = X^\vee$ demektir. Demek ki $X_*(T) = X^\vee$ ve $X^*(T) = X$'tir. $G$'nin kökleri $\widetilde S$'ninkilerdir, $V_0$ üzerinde $0$ olarak genişletilmiştir. Bunlar $\Phi$'nin elemanlarıdır ve eş kökler $\Phi^\vee$'ninkilerdir.
:::

::: theorem thm:ccls-classification (Kompakt bağlantılı Lie gruplarının sınıflandırılması) {lean="none: the proof needs the uniqueness and existence theorems for root data, which this library has not stated yet"}
Kök verisi, kompakt bağlantılı Lie gruplarının izomorfizma sınıflarından kök verilerinin izomorfizma sınıflarına birebir örten bir dönüşüm verir. $G$'nin kök verisi $(X, \Phi, X^\vee, \Phi^\vee)$ olsun. O zaman:

1. $\dim G$, $X$'in rankı artı $|\Phi|$'dir.
2. $G$ ancak ve ancak $\Phi$ boş ise bir simittir. Ancak ve ancak $\Phi$, $X \otimes \mathbb{R}$'yi geriyorsa yarı basittir.
3. $\pi_1(G) \cong X^\vee/\mathbb{Z}\Phi^\vee$ ve $Z(G) \cong \operatorname{Hom}(X/\mathbb{Z}\Phi, U(1))$'dir. Demek ki $G$ ancak ve ancak $X^\vee = \mathbb{Z}\Phi^\vee$ ise basit bağlantılıdır ve merkezi ancak ve ancak $X = \mathbb{Z}\Phi$ ise aşikârdır.
:::

::: proof
Dönüşüm @cor:ccls-isomorphic gereğince iyi tanımlı ve birebirdir, @thm:ccls-existence gereğince de örtendir. 1. iddia @prop:mtor-roots-a9 önermesinin bir parçasıdır, 2. iddianın birinci yarısı da öyledir. Kökler ancak ve ancak $\ne 0$ olan ortak bir sıfırları yoksa, yani ancak ve ancak $\mathfrak{z} = 0$ ise $i\mathfrak{t}^*$'ı gerer. 3. iddia @thm:ccls-fundamental-group ve @thm:ccls-center teoremlerini bir araya getirir.
:::

Tek bir adım, bu el kitabının ispatlamadığı bir teoreme dayanır. $E_6$, $E_7$, $E_8$ ve $F_4$ tipleri için Lie cebirinin varlığı Serre teoreminden gelir. $G_2$ için Kısım 10.8 bu teoremi gerektirmeyen bir kuruluş verir. Bu kısmın öteki bütün iddialarının tam ispatları vardır.

## Tek bir kök çifti olan gruplar

Örnek olarak $\mathfrak{s} \cong \mathfrak{su}(2)$ olan bütün kompakt bağlantılı grupları buluruz. Demek ki $\Phi = \{\pm\alpha\}$'dır.

::: proposition prop:ccls-one-root (Tek bir kök çifti) {lean="none: the proof needs the classification by root data, which this library has not stated yet"}
$k \ge 1$ olsun. Lie cebiri $\mathfrak{su}(2) \oplus \mathbb{R}^k$ olan bir kompakt bağlantılı grup şunlardan tam olarak birine izomorftur:
$$ SU(2) \times U(1)^k , \qquad SO(3) \times U(1)^k , \qquad U(2) \times U(1)^{k - 1} . $$
:::

::: proof
$\langle\alpha, \alpha^\vee\rangle = 2$ olan $\alpha \in X$, $\alpha^\vee \in X^\vee$ çiftlerini sınıflandırırız. $a, b \ge 1$ tam sayılarıyla ve hiçbir $m \ge 2$ tam sayısı için kendi kafeslerinin bir elemanının $m$ katı olmayan $\alpha_0$, $\beta_0$ elemanlarıyla $\alpha = a\alpha_0$ ve $\alpha^\vee = b\beta_0$ yazın. O zaman $ab\langle\alpha_0, \beta_0\rangle = 2$'dir. Demek ki $(a, b)$, $(2, 1)$, $(1, 2)$ ya da $(1, 1)$'dir. Bir izomorfizma $a$ ve $b$'yi korur, dolayısıyla üç durum birbirini dışlar.

$K \subset X^\vee$, $\alpha_0$'ın, rankı $k$ olan çekirdeği olsun. İlk iki durumda $\alpha_0(\beta_0) = 1$'dir, dolayısıyla $X^\vee = \mathbb{Z}\beta_0 \oplus K$'dır. $\beta_0$ ile $K$'nin bir tabanından oluşan tabanda $\alpha = (2, 0)$ ve $\alpha^\vee = (1, 0)$ ya da $\alpha = (1, 0)$ ve $\alpha^\vee = (2, 0)$'dır. Bunlar $SU(2) \times U(1)^k$'nin ve $SO(3) \times U(1)^k$'nin verileridir.

Üçüncü durumda $\alpha(v) = 1$ olan bir $v \in X^\vee$ vardır, çünkü $\alpha = \alpha_0$, hiçbir $m \ge 2$ için $X$'in bir elemanının $m$ katı değildir. O zaman $X^\vee = \mathbb{Z}v \oplus K$ ve $u \in K$ ile $\alpha^\vee = 2v + u$'dur. $\alpha^\vee$ bir elemanın iki katı olmadığından $u \notin 2K$'dır. $w \in K$ ile $v$'nin yerine $v + w$ koyarsak $u$, $u - 2w$ olur. Demek ki $u$'nun $K$'nin bir tabanındaki koordinatlarının yalnızca $0$ ve $1$ olmasını sağlayabiliriz ve bunların en az biri $0$'dan farklıdır. Böyle bir $u$, $K$'nin bir tabanının parçasıdır. Demek ki üçüncü durumun bütün verileri izomorftur. $U(2) \times U(1)^{k - 1}$ grubu bu duruma aittir, çünkü $U(2)$'nin $\alpha$'sının ve $\alpha^\vee$'sinin ikisi de $(1, -1)$'dir.
:::

$k = 1$ için bunlar, Lie cebiri $\mathfrak{u}(2)$ olan üç kompakt bağlantılı gruptur. $k = 0$ için iki grup vardır: $SU(2)$ ve $SO(3)$.

::: check chk:ccls-theorem
1. Boyutu $2$ olan bir simidin her otomorfizması iç midir? Burada $\operatorname{Aut}(R)$ nedir?
2. @thm:ccls-existence teoreminin ispatında $X^\vee$ neden $\mathbb{Z}\Phi^\vee$'yi içerir?
3. $SO(3) \times SO(3)$'e hangi kök verisi aittir? Bu grup için $\operatorname{Aut}(G)/\operatorname{Inn}(G)$'yi bulun.
4. $X$ kafesleri izomorf ve $\Phi$ kök sistemleri izomorf olan iki kompakt bağlantılı grup farklı olabilir mi?
:::
