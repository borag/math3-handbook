---
title: "Kökler"
source: content/G12-lie-groups/08-maximal-tori/06-mtor-roots.md
source_hash: "40c3ef3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $T$ maksimal simidi, $G$'nin Lie cebirine $\operatorname{Ad}$ ile etki eder. Bu etkinin ağırlıkları köklerdir. A9 onları cebirle bulur, burada ise gruptan gelirler.

::: definition def:mtor-roots (Kök) {lean="none: the definition uses the adjoint representation of a Lie group, which Mathlib does not have"}
$T$, kompakt bağlantılı bir $G$ Lie grubunun bir maksimal simidi olsun. $\lambda \in X^*(T)$ için $\mathfrak{g}_\lambda$, bütün $t \in T$ için $\operatorname{Ad}(t)Z = e^\lambda(t)Z$ olan $Z \in \mathfrak{g}_{\mathbb{C}}$'lerin uzayı olsun. $\mathfrak{g}_\alpha \ne 0$ olan bir $\alpha \ne 0$ ağırlığına, $T$'ye göre bir **kompakt Lie grubunun kökü** (root of a compact Lie group) denir; buradaki grup $G$'dir. Köklerin kümesi $\Phi$'dir.
:::

$\operatorname{Ad}(t)$ operatörleri, $\mathfrak{g}_{\mathbb{C}}$ üzerindeki Hermitsel bir iç çarpım için üniterdir (@thm:lhaa-averaging) ve birbiriyle değişmelidir. @thm:spec-commuting gereğince ortak özvektörlerden oluşan bir taban vardır. Bunların her biri için özdeğer sürekli bir $T \to U(1)$ homomorfizmasıdır, dolayısıyla bir $e^\lambda$'dır. $\lambda = 0$ için uzay, $[\mathfrak{t}, Z] = 0$ olan $Z$'lerden oluşur. Bunların gerçek ve sanal kısımları $\mathfrak{t}$ ile değişmelidir ve $\mathfrak{t}$ maksimal değişmelidir. Demek ki bu uzay $\mathfrak{t}_{\mathbb{C}}$'dir ve
$$ \mathfrak{g}_{\mathbb{C}} = \mathfrak{t}_{\mathbb{C}} \oplus \bigoplus_{\alpha \in \Phi} \mathfrak{g}_\alpha , \qquad [H, Z] = \alpha(H)Z \;\; \text{şunlar için: } H \in \mathfrak{t}_{\mathbb{C}} , \; Z \in \mathfrak{g}_\alpha . $$ {#eq:mtor-root-spaces}
Kökler $i\mathfrak{t}$ üzerinde gerçek değerler alır. $X, Y \in \mathfrak{g}$ için $\sigma(X + iY) = X - iY$ olsun. $\operatorname{Ad}(t)$ dönüşümü $\sigma$ ile değişmelidir ve $\overline{e^\alpha(t)} = e^{-\alpha}(t)$'dir. Demek ki $\sigma\mathfrak{g}_\alpha = \mathfrak{g}_{-\alpha}$'dır ve $\alpha$ ile birlikte $-\alpha$ da bir köktür.

Bir $t \in T$ elemanı, ancak ve ancak $\operatorname{Ad}(t) = 1$ ise merkezdedir (@cor:gliea-center). @cor:mtor-center gereğince $Z(G) \subseteq T$ olduğundan kökler merkezi belirler:
$$ Z(G) = \{ t \in T : e^\alpha(t) = 1 \text{, şu köklerin her biri için: } \alpha \in \Phi \} . $$ {#eq:mtor-center-roots}

::: example ex:mtor-su3-roots (Üniter gruplar)
$G = U(n)$ olsun; o zaman $\mathfrak{g}_{\mathbb{C}} = M(n, \mathbb{C})$'dir (@eq:gliea-skew-hermitian). $E_{jk}$, $(j, k)$ yerinde bir $1$ elemanı, başka yerlerde sıfırlar olan matris olsun. $t = \operatorname{diag}(e^{i\theta_1}, \dots, e^{i\theta_n})$ için $tE_{jk}t^{-1} = e^{i(\theta_j - \theta_k)}E_{jk}$'dir. Demek ki kökler $j \ne k$ olan $\theta_j - \theta_k$'lerdir. Bunlardan $n(n - 1)$ tane vardır. Aynısı, $\mathfrak{g}_{\mathbb{C}}$'nin izi $0$ olan matrislerden oluştuğu $SU(n)$ için geçerlidir. $SU(3)$ için altı kök vardır (@fig:mtor-roots) ve $\dim SU(3) = 2 + 6$'dır.
:::

::: figure fig:mtor-roots {fig=g12-mtor-roots width=1.0}
$SU(3)$, $Sp(2)$ ve $SO(4)$'ün kökleri. Her $\pm\alpha$ çifti, $SU(2)$'nin bir görüntüsü olan bir alt gruba aittir. Demek ki böyle üç, dört ve iki alt grup vardır. $SO(4)$'ün iki çifti ortogonaldir ve alt grupları birbiriyle değişmelidir.
:::

## A9'un kökleri

A9 yarı basit karmaşık Lie cebirlerini inceler. Kompakt bir grubun, $U(n)$'deki gibi, pozitif boyutlu bir merkezi olabilir. Bu yüzden onu ayırırız. @thm:lhaa-compact-algebra gereğince
$$ \mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s} , \qquad \mathfrak{s} = [\mathfrak{g}, \mathfrak{g}] , $$ {#eq:mtor-split}
burada $\mathfrak{z}$, $\mathfrak{g}$'nin merkezidir ve $\mathfrak{s}$ idealinin Killing formu negatif tanımlıdır.

::: proposition prop:mtor-roots-a9 (A9'un kökleriyle karşılaştırma) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
$G$, $\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$ @eq:mtor-split içindeki gibi olmak üzere, kompakt bağlantılı bir Lie grubu olsun.

1. $G$, ancak ve ancak $\mathfrak{s} = 0$ ise ve ancak ve ancak $\Phi$ boş ise bir simittir.
2. $\mathfrak{s} \ne 0$ olsun. O zaman $\mathfrak{s}_{\mathbb{C}}$ yarı basittir, $\mathfrak{t}_{\mathfrak{s}} = \mathfrak{t} \cap \mathfrak{s}$ ile $\mathfrak{t} = \mathfrak{z} \oplus \mathfrak{t}_{\mathfrak{s}}$'dir ve $(\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$, $\mathfrak{s}_{\mathbb{C}}$'nin maksimal bir [[toral-subalgebra|toral alt cebiridir]]. $G$'nin her kökü $\mathfrak{z}$ üzerinde $0$'dır. $(\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$'ye kısıtlama, $\Phi$'den $\mathfrak{s}_{\mathbb{C}}$'nin @def:rtsp-root anlamındaki köklerine birebir örten bir dönüşümdür ve kök uzayları aynıdır.
3. Her $\mathfrak{g}_\alpha$'nın boyutu $1$'dir, $\alpha$'nın $\Phi$'deki katları yalnızca $\pm\alpha$'dır ve $\dim G = \dim T + |\Phi|$'dir.
:::

::: proof
*Madde 1.* $\mathfrak{s} = 0$ ise $\mathfrak{g}$ değişmelidir, dolayısıyla @cor:gliea-center gereğince $G$ değişmelidir ve bir simittir. $G$ bir simit ise $T = G$'dir ve @eq:mtor-root-spaces gereğince $\Phi$ boştur. $\Phi$ boş ise $\mathfrak{g} = \mathfrak{t}$ değişmelidir ve $\mathfrak{s} = 0$'dır.

*Madde 2.* $\mathfrak{s}_{\mathbb{C}}$'nin Killing formu, $\mathfrak{s}$'ninkinin karmaşık çift doğrusal genişletmesidir, dolayısıyla dejenere değildir. @thm:kill-cartan-semisimple gereğince $\mathfrak{s}_{\mathbb{C}}$ yarı basittir. $\mathfrak{t} + \mathfrak{z}$ alt cebiri değişmelidir, dolayısıyla $\mathfrak{z} \subseteq \mathfrak{t}$'dir. $Z \in \mathfrak{z}$ ve $S \in \mathfrak{s}$ ile $H = Z + S \in \mathfrak{t}$ ise $S = H - Z \in \mathfrak{t}$'dir. Demek ki $\mathfrak{t} = \mathfrak{z} \oplus \mathfrak{t}_{\mathfrak{s}}$'dir.

@eq:mtor-root-spaces gereğince $\mathfrak{t}_{\mathfrak{s}}$'nin elemanları $\mathfrak{s}_{\mathbb{C}}$'ye köşegenleştirilebilir operatörlerle etki eder ve birbiriyle değişmelidir. Demek ki $(\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$ toraldir (@prop:rtsp-commuting-toral). Daha büyük bir toral alt cebir değişmelidir (@prop:rtsp-toral-abelian), dolayısıyla $\mathfrak{t}_{\mathfrak{s}}$ ile, ayrıca $\mathfrak{z}$ ile değişmelidir. @eq:mtor-root-spaces gereğince $\mathfrak{t}_{\mathbb{C}} \cap \mathfrak{s}_{\mathbb{C}} = (\mathfrak{t}_{\mathfrak{s}})_{\mathbb{C}}$'nin içindedir. Demek ki bu sonuncusu maksimaldir.

$\alpha \in \Phi$ ile $Z \in \mathfrak{g}_\alpha$ olsun. $[\mathfrak{z}, Z] = 0$ olduğundan $\alpha$ kökü $\mathfrak{z}$ üzerinde $0$'dır. Demek ki $\mathfrak{t}_{\mathfrak{s}}$ üzerinde özdeş olarak $0$ değildir ve farklı köklerin kısıtlamaları farklıdır. $\alpha(H) \ne 0$ olan bir $H \in \mathfrak{t}$ seçin. O zaman $Z = \alpha(H)^{-1}[H, Z] \in \mathfrak{s}_{\mathbb{C}}$'dir. Demek ki @eq:mtor-root-spaces ayrışımı, $\mathfrak{s}_{\mathbb{C}}$'ye kısıtlandığında, @prop:rtsp-decomposition önermesinin ayrışımıdır.

*Madde 3.* Bu, @thm:rtsp-dim-one teoremi ve @eq:mtor-root-spaces içindeki boyutların sayımıdır.
:::

## Bir kökün $SU(2)$ grubu

$\mathfrak{g}$ üzerinde $\operatorname{Ad}(G)$'nin koruduğu bir iç çarpımı sabit tutun ve $B$, onun $\mathfrak{g}_{\mathbb{C}}$'ye karmaşık çift doğrusal genişletmesi olsun. Demek ki $B([X, Y], Z) = -B(Y, [X, Z])$'dir. $i\mathfrak{t}$ üzerinde $B$ formu negatif tanımlıdır. Bu yüzden orada
$$ (H, H') = -B(H, H') , $$ {#eq:mtor-form}
kullanırız; bu bir iç çarpımdır ve $W$ onu korur. $\alpha \in \Phi$ için $H_\alpha \in i\mathfrak{t}$, bütün $H \in i\mathfrak{t}$ için $(H_\alpha, H) = \alpha(H)$ olan eleman olsun. $\alpha$'nın [eş kök]{.idx}ü ve $\alpha$'nın yansıması şunlardır:
$$ \alpha^\vee = \frac{2H_\alpha}{(H_\alpha, H_\alpha)} , \qquad s_\alpha(H) = H - \alpha(H)\alpha^\vee . $$ {#eq:mtor-coroot}
Demek ki $\alpha(\alpha^\vee) = 2$'dir ve $s_\alpha$, $\alpha = 0$ hiperdüzlemine göre ortogonal yansımadır.

::: theorem thm:mtor-su2-root (Bir kökün $SU(2) \to G$ homomorfizması) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
$\alpha \in \Phi$ olsun.

1. Öyle bir $E \in \mathfrak{g}_\alpha$ vardır ki $F = -\sigma E$, $[E, F] = \alpha^\vee$ eşitliğini sağlar. Demek ki $[\alpha^\vee, E] = 2E$ ve $[\alpha^\vee, F] = -2F$'dir.
2. $\mathfrak{sl}(2, \mathbb{C})$'ye genişletilen türevi @eq:lgp-sl2-brackets içindeki $H, E, F$ matrislerini $\alpha^\vee, E, F$'ye götüren bir $\varphi_\alpha \colon SU(2) \to G$ Lie grubu homomorfizması vardır. Bu homomorfizma şunu sağlar:
$$ \varphi_\alpha(d(t)) = \exp(it\alpha^\vee) . $$ {#eq:mtor-phi-torus}
   Demek ki $\alpha^\vee \in X_*(T)$'dir.
3. @eq:mtor-j içindeki $J$ için $n_\alpha = \varphi_\alpha(J)$ elemanı $N(T)$'dedir ve $W$'deki sınıfı $i\mathfrak{t}$'ye $s_\alpha$ olarak etki eder.
4. $\beta \in \Phi$ için $\beta(\alpha^\vee)$ sayısı bir tam sayıdır ve $s_\alpha\beta = \beta - \beta(\alpha^\vee)\alpha$ bir köktür.
:::

::: proof
*Madde 1.* $Y, Z \in \mathfrak{g}$ ile $E = Y + iZ \ne 0$, $\mathfrak{g}_\alpha$'da olsun. O zaman $\sigma E = Y - iZ \in \mathfrak{g}_{-\alpha}$ ve $c = B(E, \sigma E) = \langle Y, Y \rangle + \langle Z, Z \rangle > 0$'dır. $D = [E, \sigma E]$ elemanı $\mathfrak{t}$ ile değişmelidir, dolayısıyla $\mathfrak{t}_{\mathbb{C}}$'dedir. Ayrıca $\sigma D = [\sigma E, E] = -D$'dir, dolayısıyla $D \in i\mathfrak{t}$'dir. $H \in i\mathfrak{t}$ için
$$ B(H, [E, \sigma E]) = -B([E, H], \sigma E) = \alpha(H)B(E, \sigma E) = c\,\alpha(H) . $$
Demek ki $(H, D) = -c\,\alpha(H)$'dir; bu, $D = -cH_\alpha$ demektir. $F = -\sigma E$ ile $[E, F] = cH_\alpha$ ve $c > 0$ elde ederiz. $E$'yi gerçek bir $r$ sayısıyla çarparsak $c$, $r^2$ ile çarpılır. Demek ki $c = 2/(H_\alpha, H_\alpha)$'ya ulaşabiliriz. Öteki iki parantez, $\pm\alpha(\alpha^\vee) = \pm2$ olduğundan geçerlidir.

*Madde 2.* 1\. madde gereğince, bu değerleri alan, karmaşık Lie cebirlerinin bir $\psi \colon \mathfrak{sl}(2, \mathbb{C}) \to \mathfrak{g}_{\mathbb{C}}$ homomorfizması vardır. Standart matrislerle $\mathfrak{su}(2)$'nin bir tabanı $iH$, $E - F$, $i(E + F)$'dir. Görüntüleri şunlardır:
$$ i\alpha^\vee \in \mathfrak{t} , \qquad E + \sigma E = 2Y \in \mathfrak{g} , \qquad i(E - \sigma E) = -2Z \in \mathfrak{g} . $$
Demek ki $\psi$, $\mathfrak{su}(2)$'yi $\mathfrak{g}$'ye götürür. $SU(2) \cong S^3$ basit bağlantılı olduğundan @thm:lcor-integrate $\varphi_\alpha$'yı verir. Şimdi $d(t) = \exp(itH)$, $\exp(it\alpha^\vee)$'ye gider. $t = 2\pi$ için bu $\varphi_\alpha(I) = e$'dir, dolayısıyla $\alpha^\vee \in X_*(T)$'dir.

*Madde 3.* $J$ matrisinin kuvvetleri $J^2 = -I$, $J^3 = -J$'dir, dolayısıyla $\exp(sJ) = \cos s\,I + \sin s\,J$ ve $J = \exp(\frac\pi2J)$'dir. Ayrıca $J = E - F$'dir. Buradan $G$'de $n_\alpha = \exp\big( \frac\pi2(E - F) \big)$'dir. $\alpha(H) = 0$ olan bir $H \in i\mathfrak{t}$ alın. O zaman $H$, $E$ ve $F$ ile değişmelidir, dolayısıyla $\operatorname{Ad}(n_\alpha)H = H$'dir. $SU(2)$'de $J\operatorname{diag}(1, -1)J^{-1} = -\operatorname{diag}(1, -1)$'dir, dolayısıyla $\operatorname{Ad}(n_\alpha)\alpha^\vee = -\alpha^\vee$'dir. Bu $H$'ler ve $\alpha^\vee$, $i\mathfrak{t}$'yi gerer ve $s_\alpha$ onlar üzerinde aynı değerleri alır. Demek ki $i\mathfrak{t}$ üzerinde $\operatorname{Ad}(n_\alpha) = s_\alpha$'dır. Özel olarak $\operatorname{Ad}(n_\alpha)\mathfrak{t} = \mathfrak{t}$ ve $n_\alpha \in N(T)$'dir.

*Madde 4.* $\beta \in X^*(T)$ ve $\alpha^\vee \in X_*(T)$'dir, dolayısıyla $\beta(\alpha^\vee)$ bir tam sayıdır. Sınıfı $w$ olan $n \in N(T)$ için $\operatorname{Ad}(n)$ dönüşümü $\mathfrak{g}_\beta$'yı $\mathfrak{g}_{w\beta}$'ya götürür. Demek ki $W$ kökleri permüte eder. Son olarak $(s_\alpha\beta)(H) = \beta(s_\alpha H) = \beta(H) - \alpha(H)\beta(\alpha^\vee)$'dir.
:::

Eş kök iç çarpıma bağlı değildir: $[\mathfrak{g}_\alpha, \mathfrak{g}_{-\alpha}]$ doğrusundadır ve $\alpha(\alpha^\vee) = 2$'dir. Demek ki A9'un $h_\alpha$ elemanıdır.

4\. maddeyi görmenin ikinci bir yolu vardır. $SU(2)$ grubu $\mathfrak{g}_{\mathbb{C}}$'ye $\operatorname{Ad} \circ \varphi_\alpha$ ile etki eder ve $d(t)$, $\mathfrak{g}_\beta$'ya $e^{i\beta(\alpha^\vee)t}$ ile etki eder. Demek ki $\beta(\alpha^\vee)$, bir $V_m$'nin bir ağırlığıdır (@thm:sutw-irreducible). $V_m$'nin ağırlıkları tam sayıdır ve $0$'a göre simetrik durur. Bu, A9'un kök dizilerini verir.

::: example ex:mtor-coroots (Çarpanın iki testi)
*$U(n)$.* $\alpha = \theta_j - \theta_k$ için $E = E_{jk}$ alın. O zaman $\sigma Z = -Z^*$ olduğundan $\sigma E = -E_{kj}$'dir. Demek ki $F = E_{kj}$ ve $\alpha^\vee = E_{jj} - E_{kk}$'dir. $\varphi_\alpha$ dönüşümü, $SU(2)$'nin bir matrisini $j, k$ satırlarına ve sütunlarına koyar. Birebirdir ve $n_\alpha$, $T$'nin elemanlarının $j$ ve $k$ elemanlarının yerlerini değiştirir.

*$SO(3)$.* $X_1, X_2, X_3$, $[X_1, X_2] = X_3$ ve onun devirli görüntüleri geçerli olmak üzere $\mathfrak{so}(3)$'ün tabanı olsun; demek ki $\exp(sX_3)$, $z$ ekseni çevresinde $s$ kadar dönmedir. O zaman $H_1 = -iX_3$, $X_*(T)$'nin bir tabanıdır, çünkü $\exp(2\pi iH_1) = \exp(2\pi X_3) = e$'dir. $E = X_1 - iX_2$ elemanı $[X_3, E] = X_2 + iX_1 = iE$ eşitliğini sağlar, dolayısıyla $[H_1, E] = E$'dir. Buradan $\alpha$ kökü için $\alpha(H_1) = 1$ ve $\alpha^\vee = 2H_1$'dir. Demek ki $\varphi_\alpha(d(t)) = \exp(2tX_3)$, $2t$ kadar dönmedir. $\varphi_\alpha$ dönüşümü, çekirdeği $\{\pm I\}$ olan, @thm:lgp-su2-so3 teoremindeki çift örtüdür. Eş kök $X_*(T)$'nin bir tabanı değil, bir taban elemanının iki katıdır.
:::

::: check chk:mtor-roots
1. $\Phi$'nin, ancak ve ancak $G$'nin merkezi sonlu ise $i\mathfrak{t}^*$'ı gerdiğini gösterin.
2. $SU(2)$ ve $SO(3)$ gruplarının Lie cebiri aynıdır. İkisi için de $\alpha$ kökünü $X^*(T)$'nin bir taban elemanıyla karşılaştırın.
3. $U(2)$ ve $SO(3)$ için $n_\alpha^2$'yi bulun.
:::
