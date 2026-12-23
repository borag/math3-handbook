---
title: "Temel grup ve merkez"
source: content/G12-lie-groups/10-compact-classification/03-ccls-pi1-center.md
source_hash: "52376010"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt bir grupta hangi ilmekler bir noktaya büzülebilir? Bir eksen çevresindeki dönmelerin bir $T$ maksimal simidi oluşturduğu $SO(3)$'e bakın. Bir tam tur, $I$'dan $I$'ya dönmelerden oluşan bir yol olarak, büzemediğimiz bir ilmektir. Ama iki tam tur, büzebildiğimiz bir ilmek oluşturur. Bunun nedeni, çift turun $SU(2)$'deki bir ilmeğin görüntüsü olması ve $SU(2)$'nin basit bağlantılı olmasıdır. Çift tur bir eş köke aittir. Şimdi eş köklerin $T$'deki ilmekler arasındaki bütün bağıntıları verdiğini gösteririz.

$H \in X_*(T)$ için $\ell_H$, $0 \le s \le 2\pi$ olmak üzere $\ell_H(s) = \exp(isH)$ ilmeği olsun. Bir eş kök için @eq:mtor-phi-torus gereğince $\ell_{\alpha^\vee}(s) = \varphi_\alpha(d(s))$'dir. Bu, $SU(2)$'deki bir ilmeğin görüntüsüdür, dolayısıyla $G$'de bir noktaya büzülür (@fig:ccls-loop).

::: figure fig:ccls-loop {fig=g12-ccls-loop width=1.0}
Bir eş kökün ilmeği neden büzülür. Solda: $i\mathfrak{t}$'de $0$'dan $\alpha^\vee$'ye giden yol, $T$'de kapalı bir eğri verir. Ortada: $T$'deki eğri, $d(s)$ matrislerinin $SU(2)$ küresindeki büyük çemberinin görüntüsüdür. Sağda: kürede çember, $I$'dan geçen çemberler boyunca bir noktaya büzülür.
:::

## Basit bağlantılı bir grubun eş kök kafesi

::: lemma lem:ccls-simply-connected-lattice (Basit bağlantılı bir grubun eş karakterleri) {lean="none: the statement uses the coroots of a compact Lie group, which this library has not defined yet"}
$\widetilde S$, $T$ maksimal simidi olan kompakt, basit bağlantılı bir Lie grubu, $\{\alpha_1, \dots, \alpha_\ell\}$ de $\Phi$'nin bir tabanı olsun. O zaman $X_*(T) = \mathbb{Z}\Phi^\vee$'dir ve $\alpha_1^\vee, \dots, \alpha_\ell^\vee$ bu kafesin bir tabanıdır.
:::

::: proof
$\mathfrak{s}$, $\widetilde S$'nin Lie cebiri olsun. Grup @cor:ccls-semisimple gereğince yarı basittir. Demek ki $\alpha_1^\vee, \dots, \alpha_\ell^\vee$, $i\mathfrak{t}$'nin bir tabanıdır. Bütün eş kökler @thm:mtor-su2-root gereğince $X_*(T)$'dedir. $H \in X_*(T)$ olsun. $\omega_1, \dots, \omega_\ell$ [[fundamental-weight|temel ağırlıkları]] $\omega_i(\alpha_j^\vee) = \delta_{ij}$'yi sağlar, dolayısıyla $H = \sum_i \omega_i(H)\alpha_i^\vee$'dir. $\omega_i(H)$'nin bir tam sayı olduğunu gösteririz. $\omega_i$ ağırlığı baskındır, dolayısıyla $\mathfrak{s}_{\mathbb{C}}$'nin, en yüksek ağırlığı $\omega_i$ olan sonlu boyutlu indirgenemez bir modülü vardır (@cor:hwm-finite-classification). $\widetilde S$ basit bağlantılı olduğundan bu modül, $\widetilde S$'nin bir $\rho$ temsilinin türevidir (@thm:lcor-integrate). Ağırlığı $\omega_i$ olan bir $v \ne 0$ vektörü için $v = \rho(e)v = \rho(\exp(2\pi iH))v = e^{2\pi i\omega_i(H)}v$ elde ederiz. Demek ki $\omega_i(H) \in \mathbb{Z}$'dir.
:::

## Temel grup

::: theorem thm:ccls-fundamental-group (Eş köklerden temel grup) {lean="none: the statement uses the coroots of a compact Lie group, which this library has not defined yet"}
$T$, bir $G$ kompakt bağlantılı Lie grubunun maksimal simidi olsun. $H \mapsto [\ell_H]$ dönüşümü $X_*(T)$'den $\pi_1(G, e)$ üzerine bir homomorfizmadır ve çekirdeği $\mathbb{Z}\Phi^\vee$'dir. Demek ki
$$ \pi_1(G) \cong X_*(T)/\mathbb{Z}\Phi^\vee . $$ {#eq:ccls-pi1}
:::

::: proof
$\mathfrak{g} = \mathfrak{z} \oplus \mathfrak{s}$ olsun ve $p \colon \widetilde S \to G$, @thm:ccls-structure teoremindeki gibi olsun. $\widehat G = \mathfrak{z} \times \widetilde S$ grubu basit bağlantılıdır ve $q(Z, k) = \exp(Z)p(k)$, $G$'ye, türevi birebir örten olan bir homomorfizmadır. Demek ki $q$, $G$'nin evrensel örtüsüdür ve $\widehat G$ için $\mathfrak{g}$ Lie cebirini kullanabiliriz. $\widehat{\exp}$, $\widehat G$'nin üstel dönüşümü olsun. $\mathfrak{t}_{\mathfrak{s}} = \mathfrak{t} \cap \mathfrak{s}$ olsun ve $T_S$, $\widetilde S$'nin Lie cebiri bu olan maksimal simidi olsun.

*$\ell_H$'nin yükseltmesi.* $s \mapsto \widehat{\exp}(isH)$ yolu, $\ell_H$'nin $e$'de başlayan yükseltmesidir. @thm:lcor-universal-cover-group gereğince, bir ilmek sınıfını yükseltmenin ucuna götüren dönüşüm $\pi_1(G, e)$'den $\ker q$'ya bir izomorfizmadır. Demek ki $X_*(T)$'den $\ker q$'ya $H \mapsto \widehat{\exp}(2\pi iH)$ dönüşümünü incelemeliyiz. Bu bir homomorfizmadır, çünkü $\mathfrak{t}$ değişmelidir.

*Çekirdek.* $H_1 \in i\mathfrak{z}$ ve $H_2 \in i\mathfrak{t}_{\mathfrak{s}}$ ile $H = H_1 + H_2$ yazın. O zaman $\widehat{\exp}(2\pi iH)$, $2\pi iH_1$ ile $\exp(2\pi iH_2) \in \widetilde S$'nin çiftidir. Bu, ancak ve ancak $H_1 = 0$ ve $H_2 \in X_*(T_S)$ ise birim elemandır. @lem:ccls-simply-connected-lattice gereğince bu, $H \in \mathbb{Z}\Phi^\vee$ demektir.

*Örtenlik.* $\ker q$'nun bir elemanı $\widehat G$'de merkezîdir. $\widehat G$'nin merkezi $\mathfrak{z} \times Z(\widetilde S)$'dir ve @cor:mtor-center gereğince $Z(\widetilde S) \subseteq T_S$'dir. Demek ki $\ker q$'nun her elemanı, bir $H \in i\mathfrak{t}$ ile $\widehat{\exp}(2\pi iH)$'dir. $q$ onu $e$'ye götürdüğünden $G$'de $\exp(2\pi iH) = e$'dir, dolayısıyla $H \in X_*(T)$'dir.
:::

::: corollary cor:ccls-simply-connected (Basit bağlantılı gruplar) {lean="none: the statement uses the coroots of a compact Lie group, which this library has not defined yet"}
Bir $G$ kompakt bağlantılı Lie grubu, ancak ve ancak $X_*(T) = \mathbb{Z}\Phi^\vee$ ise basit bağlantılıdır; ayrıca ancak ve ancak $G$ yarı basit ve $X^*(T) = P$ ise basit bağlantılıdır.
:::

::: proof
Birinci iddia @eq:ccls-pi1 eşitliğidir. $X_*(T) = \mathbb{Z}\Phi^\vee$ ise eş kökler $i\mathfrak{t}$'yi gerer, dolayısıyla $i\mathfrak{t}$'deki hiçbir $H \ne 0$ bütün köklerin sıfırı değildir ve $\mathfrak{z} = 0$'dır. Yarı basit bir $G$ için $P$ kafesi @eq:ccls-weight-lattice gereğince $\mathbb{Z}\Phi^\vee$'nin dualidir ve $X^*(T)$, $X_*(T)$'nin dualidir. Demek ki iki eşitlik denktir.
:::

::: example ex:ccls-classical-pi1 (Klasik gruplar)
@ex:mtor-classical-tori örneğinin koordinatlarını kullanırız, dolayısıyla $U(n)$, $SO(2n)$, $SO(2n + 1)$ ve $Sp(n)$ için $X_*(T) = \mathbb{Z}^n$'dir. $\mathbf{e}_1, \dots, \mathbf{e}_n$ standart taban olsun. Bir kök dual koordinatlarda $\alpha$ ise, $W$'nin koruduğu standart iç çarpım için $\alpha^\vee = 2\alpha/(\alpha, \alpha)$'dır.

- $U(n)$: eş kökler $\mathbf{e}_j - \mathbf{e}_k$'lerdir. Toplamı $0$ olan tam sayı vektörlerini üretirler. Demek ki, koordinatların toplamıyla, $\pi_1(U(n)) \cong \mathbb{Z}$'dir.
- $SU(n)$: burada $X_*(T)$, toplamı $0$ olan tam sayı vektörlerinden oluşur. Demek ki $\pi_1(SU(n)) = 0$'dır.
- $SO(2n + 1)$: $\pm\mathbf{e}_j \pm \mathbf{e}_k$ köklerinin eş kökleri kendileridir, $\pm\mathbf{e}_j$'nin eş kökü ise $\pm2\mathbf{e}_j$'dir. Bunlar toplamı çift sayı olan tam sayı vektörlerini üretir. Demek ki $\pi_1 \cong \mathbb{Z}/2$'dir.
- $n \ge 2$ için $SO(2n)$: $\pm\mathbf{e}_j \pm \mathbf{e}_k$ eş kökleri aynı kafesi üretir ve $\pi_1 \cong \mathbb{Z}/2$'dir. $n = 1$ için eş kök yoktur ve $\pi_1(SO(2)) \cong \mathbb{Z}$'dir.
- $Sp(n)$: $\pm2\mathbf{e}_j$ kökünün eş kökü $\pm\mathbf{e}_j$'dir. Demek ki $\mathbb{Z}\Phi^\vee = \mathbb{Z}^n$ ve $\pi_1(Sp(n)) = 0$'dır.

Bunlar, @thm:gsub-pi1-classical teoreminin, kürelerden ve tam dizilerden gelen gruplarıdır.
:::

## Merkez

$P^\vee = \{H \in i\mathfrak{t} : \alpha(H) \in \mathbb{Z} \text{ şunların her biri için: } \alpha \in \Phi\}$ olsun. $G$ yarı basit ise bu, $\mathbb{Z}\Phi$'nin dual kafesidir.

::: theorem thm:ccls-center (Köklerden merkez) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
$T$, bir $G$ kompakt bağlantılı Lie grubunun maksimal simidi olsun.

1. $Z(G) \cong \operatorname{Hom}(X^*(T)/\mathbb{Z}\Phi, U(1))$'dir ve $H \mapsto \exp(2\pi iH)$ bir $P^\vee/X_*(T) \cong Z(G)$ izomorfizması verir.
2. $G$ yarı basit ise $|Z(G)| \cdot |\pi_1(G)| = [P : \mathbb{Z}\Phi]$'dir. Bu sayı Cartan matrisinin determinantıdır.
3. $\widetilde S$ kompakt ve basit bağlantılı, kafesleri $\mathbb{Z}\Phi \subseteq P$ olsun. $\mathbb{Z}\Phi \subseteq L \subseteq P$ olan her $L$ kafesi için $Z(\widetilde S)$'nin tam olarak bir $\Gamma$ alt grubu, $\widetilde S/\Gamma$'nın maksimal simidinin karakter kafesinin $L$ olmasını sağlar. Demek ki bu bölüm grupları $P/\mathbb{Z}\Phi$'nin alt gruplarına karşılık gelir.
:::

::: proof
*Madde 1.* Birinci iddia @lem:ccls-center-bound lemmasıdır. $t = \exp(2\pi iH)$ için $e^\alpha(t) = e^{2\pi i\alpha(H)}$'dir. Demek ki $t$ ancak ve ancak $H \in P^\vee$ ise merkezîdir, ancak ve ancak $H \in X_*(T)$ ise de $t = e$'dir.

*Madde 2.* Aynı ranklı iki $M \subseteq N$ kafesi için $N$'nin öyle bir $n_1, \dots, n_r$ tabanı ve öyle $d_j \ge 1$ tam sayıları vardır ki $d_1n_1, \dots, d_rn_r$, $M$'nin bir tabanıdır (@prop:snf-stacked). Demek ki $N/M$ ve dual kafeslerin $M^*/N^*$ bölüm grubunun ikisi de $\bigoplus_j \mathbb{Z}/d_j$'ye izomorftur. $M = \mathbb{Z}\Phi^\vee$ ve $N = X_*(T)$ ile $|\pi_1(G)| = [P : X^*(T)]$ elde ederiz. $|Z(G)| = [X^*(T) : \mathbb{Z}\Phi]$ olduğundan çarpım $[P : \mathbb{Z}\Phi]$'dir. Bu indeks @prop:hwm-index gereğince determinanttır.

*Madde 3.* 1. maddeye ve @lem:ccls-simply-connected-lattice lemmasına göre $Z(\widetilde S) \cong P^\vee/\mathbb{Z}\Phi^\vee$'dir. Demek ki $\Gamma$ alt grupları, $\mathbb{Z}\Phi^\vee \subseteq L' \subseteq P^\vee$ olan $L'$ kafeslerine karşılık gelir ve $L'$, $\widetilde S/\Gamma$'nın eş karakter kafesidir. Duali olan $L$, karakter kafesidir ve $L' \mapsto L$, $\mathbb{Z}\Phi$ ile $P$ arasındaki kafeslere birebir örten bir dönüşümdür.
:::

En büyük kafes olan $L = P$, $\widetilde S$'yi, en küçük kafes olan $L = \mathbb{Z}\Phi$ ise merkezi aşikâr olan $\widetilde S/Z(\widetilde S)$'yi verir. @prop:ccls-four-groups önermesinin gösterdiği gibi, farklı kafesler izomorf gruplar verebilir.

::: proposition prop:ccls-centers (Basit bağlantılı grupların merkezleri) {lean="none: the proof is long and is left to a later pass"}
$\Phi$ indirgenemez olsun. $P/\mathbb{Z}\Phi$ grubu $A_n$ tipi için mertebesi $n + 1$ olan devirli gruptur, $B_n$ ve $C_n$ için mertebesi $2$'dir. $D_n$ için, $n$ tek sayı ise $\mathbb{Z}/4$, $n$ çift sayı ise $\mathbb{Z}/2 \times \mathbb{Z}/2$'dir. Mertebesi $E_6$ için $3$, $E_7$ için $2$'dir; $E_8$, $F_4$ ve $G_2$ için grup aşikârdır.
:::

::: proof
Mertebeler @prop:dynk-det önermesindeki determinantlardır. Mertebesi $1$, $2$ ya da $3$ olan bir grup devirlidir. $A_n$ için grup, $SU(n + 1)$'in devirli olan merkezine dualdir (@prop:mtor-classical). Tip, $n \ge 4$ ile $D_n$ olsun. $\mathbb{Z}\Phi$ kafesi, toplamı çift sayı olan $m \in \mathbb{Z}^n$'lerden oluşur. Bir $\lambda$ vektörü ancak ve ancak $j \ne k$ olan bütün $\lambda_j \pm \lambda_k$'ler tam sayı ise $P$'dedir. Demek ki ya bütün $\lambda_j$'ler tam sayıdır ya da hepsi $\tfrac{1}{2} + \mathbb{Z}$'dedir. $\mathbf{s} = \tfrac{1}{2}(1, \dots, 1)$ ile dört sınıf, $0$, $\mathbf{e}_1$, $\mathbf{s}$ ve $\mathbf{s} + \mathbf{e}_1$'in sınıflarıdır. Burada $2\mathbf{e}_1 \in \mathbb{Z}\Phi$'dir. $2\mathbf{s} = (1, \dots, 1)$ vektörünün toplamı $n$'dir, dolayısıyla bu vektör ancak ve ancak $n$ çift sayı ise $\mathbb{Z}\Phi$'dedir. $n$ tek sayı ise $\mathbf{s}$'nin sınıfının mertebesi $4$'tür. $n$ çift sayı ise bütün sınıfların mertebesi en çok $2$'dir.
:::

::: example ex:ccls-su4 ($\mathfrak{su}(4)$'ün üç grubu)
Burada $P/\mathbb{Z}\Phi$, mertebesi $4$ olan devirli gruptur, dolayısıyla üç alt grubu vardır. Bunlar $\pi_1 = 0$ olan $SU(4)$'ü, $\pi_1 \cong \mathbb{Z}/2$ olan $SU(4)/\{\pm I\}$'yı ve $\pi_1 \cong \mathbb{Z}/4$ olan $PSU(4) = SU(4)/Z(SU(4))$'ü verir. Üç temel grup farklıdır, dolayısıyla üç gruptan herhangi ikisi izomorf değildir. İkincisi $SO(6)$'dır: @thm:lcor-low-rank gereğince cebiri $\mathfrak{su}(4)$'tür ve temel grubunun mertebesi $2$'dir.
:::

::: check chk:ccls-pi1
1. $SO(3)$ için, $X_*(T) = \mathbb{Z}$ olan koordinatta, eş kökler ve $X_*(T)$ nedir?
2. $T$'deki bir eş kökün ilmeği neden $G$'de bir noktaya büzülebilir, ama $T$'de büzülemez?
3. $G$ bir simit ise @thm:ccls-center $Z(G)$ hakkında ne söyler?
:::
