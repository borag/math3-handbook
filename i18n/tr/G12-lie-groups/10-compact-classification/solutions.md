---
title: "Çözümler"
source: content/G12-lie-groups/10-compact-classification/solutions.md
source_hash: "f85eeccd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:ccls-opening
1. $SU(2) \times SO(3)$. Çarpanların yer değiştirmesiyle $SO(3) \times SU(2)$'ye izomorftur.
2. $(\tfrac{1}{2}, \tfrac{1}{2})$ ya da $(\tfrac{1}{2}, \tfrac{1}{2}) + \mathbb{Z}^2$'nin başka her noktası.
3. $(d(\pi), d(0)) = (-1, 1)$'dir. Bu eleman $SO(3) \times SU(2)$'de $e$ olur.
:::

::: answer chk:ccls-structure
1. $A = \{I\}$, $\widetilde S = SU(2) \times SU(2)$ ve $\Gamma = \{(1, 1), (-1, -1)\}$'dir.
2. Kompaktlık, görüntüleri $M$'yi örten sonlu sayıda komşuluk verir. Bir örnek $M = \mathbb{C} \setminus \mathbb{Z}$ yüzeyidir. Bir ilmek sınırlıdır, dolayısıyla sonlu sayıda tam sayı dışında bütün tam sayılar çevresindeki dolanım sayısı $0$'dır. Tam sayılar çevresindeki dolanım sayıları, $\pi_1(M)$'den $\mathbb{Z}$'nin sonsuz sayıda kopyasının toplamı üzerine bir homomorfizma verir ve bu toplam sonlu üreteçli değildir.
3. @thm:ccls-structure ve @ex:ccls-unitary-structure gereğince $p(\widetilde S) = SU(n)$'dir.
:::

::: answer chk:ccls-pi1
1. Kökler $\pm1$, eş kökler $\pm2$'dir. Demek ki $\mathbb{Z}\Phi^\vee = 2\mathbb{Z}$ ve $\pi_1(SO(3)) \cong \mathbb{Z}/2$'dir.
2. $G$'de ilmek, basit bağlantılı olan $SU(2)$'deki bir ilmeğin $\varphi_\alpha$ altındaki görüntüsüdür. $T$'de ilmek sınıfları $X_*(T)$'nin elemanlarına karşılık gelir ve $\alpha^\vee \ne 0$'dır.
3. Burada $\Phi = \varnothing$'dir. Demek ki $Z(G) \cong \operatorname{Hom}(X^*(T), U(1)) \cong T$'dir ve $P^\vee = i\mathfrak{t}$, $Z(G) \cong i\mathfrak{t}/X_*(T) \cong T$ verir. İkisi de grubun değişmeli olduğunu söyler.
:::

::: answer chk:ccls-compact-form
1. İki kez kullanıyoruz. İndirgenemez bir kök sisteminin tam olarak bir en yüksek kökü vardır, dolayısıyla $\theta' = \varphi(\theta)$'dır. Ayrıca basit $L$ ve $L'$ için $L \oplus L'$'nün idealleri yalnızca $0$, $L$, $L'$ ve $L \oplus L'$'dür.
2. $ih$, $e - f$ ve $i(e + f)$. Örneğin $\sigma(e - f) = -f + e$ ve $\sigma(i(e + f)) = -i(-f - e) = i(e + f)$'dir.
3. $\dim_{\mathbb{C}}L = 2 + 12 = 14$'tür.
:::

::: answer chk:ccls-root-datum
1. $SU(2)$'nin kökleri $\pm2$, eş kökleri $\pm1$'dir. $SO(3)$'ün kökleri $\pm1$, eş kökleri $\pm2$'dir. Demek ki birbirlerinin dualidirler.
2. $(\mathbb{Z}^r, \varnothing, \mathbb{Z}^r, \varnothing)$.
3. 3\. koşul, çünkü $2$, $1$'in rasyonel bir katıdır ve $\pm1$ değildir. $\pm1$ için $\pm2$, $\pm2$ için $\pm1$ eş kökleriyle 1. ve 2. koşullar geçerlidir.
4. Her çarpan için 1. maddeye göre $SU(2) \times SU(2)$.
:::

::: answer chk:ccls-theorem
1. Hayır. Bir simit değişmelidir, dolayısıyla yalnız bir iç otomorfizması vardır, o da birim dönüşümdür. Kök olmadığından $\operatorname{Aut}(R)$, $X^\vee \cong \mathbb{Z}^2$'nin bütün otomorfizmalarının $GL(2, \mathbb{Z})$ grubudur.
2. Bir kök verisinin tanımı gereği $\Phi^\vee$, $X^\vee$ grubunun bir alt kümesidir.
3. Kökleri $\pm\mathbf{e}_1, \pm\mathbf{e}_2$ ve eş kökleri $\pm2\mathbf{e}_1, \pm2\mathbf{e}_2$ olan $X = X^\vee = \mathbb{Z}^2$. $\{\mathbf{e}_1, \mathbf{e}_2\}$ tabanını koruyan bir otomorfizma birim dönüşüm ya da yer değiştirmedir. Demek ki $\operatorname{Aut}(G)/\operatorname{Inn}(G)$'nin mertebesi $2$'dir.
4. Evet. @pit:ccls-coroots-needed gereğince $U(2)$ ve $SO(3) \times U(1)$ bir örnektir. Aynı ranklı bütün kafesler izomorftur, dolayısıyla köklerin ve eş köklerin konumları önemlidir.
:::

::: answer chk:ccls-table
1. Altı; $12$'nin $1, 2, 3, 4, 6, 12$ bölenlerinin her biri için bir tane.
2. $6 \cdot 13 = 78$ olduğundan $B_6$ ve $C_6$, bir de $E_6$. $A_n$ ve $D_n$ için boyutlar $78$'in üzerinden atlar: $63$ ve $80$ ya da $66$ ve $91$. Üç tipin her birinin iki grubu vardır.
3. $SO(4)$ basit değildir, çünkü Lie cebiri $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$'dir. $SO(3)$ basittir ve tipi $A_1$'dir.
4. $B_1$, $A_1$ tipidir. $D_2$'nin kökleri ise iki ortogonal çifte ayrılan $\pm\mathbf{e}_1 \pm \mathbf{e}_2$'dir. Demek ki o $A_1 \times A_1$'dir ve indirgenemez değildir.
:::

::: answer chk:ccls-g2
1. $(2, 5, 7)$ ve $(3, 4, 7)$ doğrularına göre $(e_2e_5)e_3 = e_7e_3 = e_4$'tür. $(3, 6, 5)$ ve $(2, 4, 6)$'ya göre ise $e_2(e_5e_3) = e_2e_6 = -e_4$'tür.
2. $\mathbb{H}$'nin bir otomorfizmasını $i, j$'nin $u, v$ görüntüleri belirler ve $(u, v)$, ortonormal sanal kuaterniyonların her çifti olabilir. Sütunları $u, v, uv$ olan matris bir dönmedir ve her dönme ortaya çıkar. Demek ki grup, bağlantılı olan $SO(3)$'tür.
3. $e_1$'i sabit bırakır, dolayısıyla $SU(3)$'ün $\mathbb{C}^3$ üzerinde etki eden bir alt grubudur. Bir birim vektörü sabit bırakan alt gruptur, dolayısıyla $SU(2)$'dir.
4. İki. $T$'nin $\mathbb{R}^7$'de sabit bıraktığı vektörler $u$'nun katlarıdır, dolayısıyla $S^6$ üzerindeki sabit noktalar $\pm u$'dur.
:::

::: answer chk:ccls-computing
1. $(2\ 0)$ matrisinin köşegen elemanı $2$'dir, dolayısıyla $\pi_1 \cong \mathbb{Z}/2 \times \mathbb{Z}$'dir. $(1\ 1)$ matrisinin elemanı $1$'dir, dolayısıyla $Z(G) \cong U(1)$'dir. Kök, hiçbir $m \ge 2$ için kafesinin bir elemanının $m$ katı değildir, eş kök ise $(1, 0)$'ın iki katıdır. Demek ki bu $SO(3) \times U(1)$'dir.
2. Satır yoktur. Demek ki $\pi_1 \cong \mathbb{Z}^r$ ve $Z(G) \cong U(1)^r$ verir.
3. $e_1$'i ve $e_2$'yi sabit bırakan alt grup $SU(2)$'dir, dolayısıyla boyut $3$'tür.
:::

## Alıştırmalar

::: solution exr:ccls-su6
$SU(6)$'nın merkezi, mertebesi $6$ olan devirli gruptur. $6$'nın her $d$ böleni için yalnız bir $\Gamma_d$ alt grubu vardır ve $SU(6)$'nın bir otomorfizması bunların her birini korur. Demek ki dört $SU(6)/\Gamma_d$ grubu vardır. @cor:ccls-semisimple gereğince bu grupların hepsi kompakttır.

| $d$ | Grup | $\pi_1$ | Merkez |
| --- | --- | --- | --- |
| $1$ | $SU(6)$ | $0$ | $\mathbb{Z}/6$ |
| $2$ | $SU(6)/\{\pm I\}$ | $\mathbb{Z}/2$ | $\mathbb{Z}/3$ |
| $3$ | $SU(6)/\Gamma_3$ | $\mathbb{Z}/3$ | $\mathbb{Z}/2$ |
| $6$ | $PSU(6)$ | $\mathbb{Z}/6$ | $0$ |

Merkezler, @thm:ccls-center içindeki $|Z(G)| \cdot |\pi_1(G)| = 6$'dan çıkar.
:::

::: solution exr:ccls-so3-u1
İki çarpanın koordinatlarıyla $X_*(T) = \mathbb{Z}^2$'dir. Eş kökler $(\pm2, 0)$'dır. Demek ki resim $\mathbb{Z}^2$'nin bütün noktalarını ve başlangıç noktasından birinci eksen boyunca giden, her biri iki adım uzunluğunda iki ok gösterir. @thm:ccls-fundamental-group gereğince $\pi_1 \cong \mathbb{Z}^2/\mathbb{Z}(2, 0) \cong \mathbb{Z}/2 \times \mathbb{Z}$'dir.
:::

::: solution exr:ccls-spin-centers
$\mathrm{Spin}(5)$'in tipi $B_2$, $\mathrm{Spin}(7)$'nin tipi $B_3$'tür. Demek ki iki merkezin de mertebesi $2$'dir. $\mathrm{Spin}(6) \cong SU(4)$'ün tipi $A_3$'tür ve merkezi, mertebesi $4$ olan devirli gruptur. Merkezlerle alınan bölüm grupları $SO(5)$, $SO(7)$ ve $PSU(4)$'tür. $SO(6)$ grubu $\mathrm{Spin}(6)$ ile $PSU(4)$ arasındadır.
:::

::: solution exr:ccls-octonion-product
$1 \cdot e_2 = e_2$, $1 \cdot e_4 = e_4$, $e_1e_2 = e_3$ ve $e_1e_4 = e_5$'tir. Demek ki çarpım $e_2 + e_3 + e_4 + e_5$'tir. Normlar $N(1 + e_1) = 2$ ve $N(e_2 + e_4) = 2$'dir, çarpımın normu ise $4 = 2 \cdot 2$'dir.
:::

::: solution exr:ccls-u3-dual
Veri, standart eşleştirmeyle $X = X^\vee = \mathbb{Z}^3$'tür. Kökler, $j \ne k$ olan altı $\mathbf{e}_j - \mathbf{e}_k$ vektörüdür ve her birinin eş kökü kendisidir. Dual verinin kafesleri aynı ve kümeleri aynıdır. Demek ki $\mathbb{Z}^3$'ün birim dönüşümü bir izomorfizmadır.

@prop:ccls-dual-invariants, $Z(U(3)) \cong \operatorname{Hom}(\pi_1(U(3)), U(1))$ olduğunu söyler. Gerçekten $\pi_1(U(3)) \cong \mathbb{Z}$ ve $\operatorname{Hom}(\mathbb{Z}, U(1)) \cong U(1)$'dir ve merkez skalerlerden oluşur.
:::

::: solution exr:ccls-psu3-dual
$\Phi$, bir $E$ düzleminde, bütün kökler için $(\alpha, \alpha) = 2$ olan iç çarpımla $A_2$ kök sistemi olsun. $E$'yi bu iç çarpımla dualiyle özdeşleştiririz. O zaman $\alpha^\vee = 2\alpha/(\alpha, \alpha) = \alpha$'dır. Demek ki $\mathbb{Z}\Phi^\vee = \mathbb{Z}\Phi$ ve $P^\vee = P$'dir.

$SU(3)$ basit bağlantılıdır. Demek ki verisi $(P, \Phi, \mathbb{Z}\Phi^\vee, \Phi^\vee) = (P, \Phi, \mathbb{Z}\Phi, \Phi)$'dir. $PSU(3)$'ün merkezi aşikârdır, dolayısıyla verisi $(\mathbb{Z}\Phi, \Phi, P^\vee, \Phi^\vee) = (\mathbb{Z}\Phi, \Phi, P, \Phi)$'dir. Bu ikisi birbirinin dualidir.
:::

::: solution exr:ccls-small
Yarı basit bir grubun $\ell + |\Phi|$ boyutu, @prop:ccls-table içindeki sayıların bir toplamıdır. En küçükleri $A_1$ için $3$, $A_2$ için $8$ ve $B_2$ için $10$'dur. Demek ki $6$ boyutuna kadar $\mathfrak{s}$ cebiri $0$, $\mathfrak{su}(2)$ ya da $\mathfrak{su}(2) \oplus \mathfrak{su}(2)$'dir. $\mathfrak{s} = \mathfrak{su}(2)$ için $k = \dim G - 3$ ile @prop:ccls-one-root önermesini, üçüncü durum için @prop:ccls-four-groups önermesini kullanırız.

| $\dim G$ | Gruplar | Sayı |
| --- | --- | --- |
| $0$ | $\{e\}$ | $1$ |
| $1$ | $U(1)$ | $1$ |
| $2$ | $U(1)^2$ | $1$ |
| $3$ | $U(1)^3$, $SU(2)$, $SO(3)$ | $3$ |
| $4$ | $U(1)^4$, $SU(2) \times U(1)$, $SO(3) \times U(1)$, $U(2)$ | $4$ |
| $5$ | $U(1)^5$, $SU(2) \times U(1)^2$, $SO(3) \times U(1)^2$, $U(2) \times U(1)$ | $4$ |
| $6$ | $U(1)^6$, $\mathfrak{s} = \mathfrak{su}(2)$ ve $k = 3$ olan üç grup ve @prop:ccls-four-groups önermesinin dört grubu | $8$ |

Boyutu en çok $8$ olan basit grupların tipleri $A_1$ ve $A_2$'dir. Bunlar $SU(2)$, $SO(3)$, $SU(3)$ ve $PSU(3)$'tür, çünkü $2$ ve $3$'ün ikişer böleni vardır.
:::

::: solution exr:ccls-su2-cubed
Bir merkezî eleman $z = (\pm1, \pm1, \pm1)$'dir ve $\{e, z\}$'yi üretir. $SU(2)^3$'ün bir otomorfizması üç çarpanı permüte eder, çünkü üç basit ideali permüte eder. Bir çarpanın $-1$ elemanını bu permütasyon farkıyla sabit bırakır. Bütün permütasyonlar ortaya çıkar. Demek ki bölüm grubu yalnızca $z$'deki $-1$ işaretlerinin $m$ sayısına bağlıdır ve farklı $m$'ler izomorf olmayan gruplar verir (@cor:lcor-equivalence).

- $m = 0$: $SU(2)^3$.
- $m = 1$: $SO(3) \times SU(2)^2$.
- $m = 2$: $SO(4) \times SU(2)$, çünkü $(SU(2) \times SU(2))/\{\pm(1, 1)\} \cong SO(4)$'tür.
- $m = 3$: daha küçük grupların bir çarpımı olmayan $SU(2)^3/\{\pm(1, 1, 1)\}$. Bu cebirli, aşikâr olmayan iki bağlantılı grubun bir çarpımında bir çarpanın cebiri $\mathfrak{su}(2)$ olurdu. Çekirdek, bu $SU(2)$ çarpanının merkezinin bir alt grubu ile öteki ikisinin merkezinin bir alt grubunun çarpımı olurdu. Ama $\{e, (-1, -1, -1)\}$ böyle bir çarpım değildir.
:::

::: solution exr:ccls-outer-sun
@cor:ccls-automorphisms gereğince tabanı koruyan $f \in \operatorname{Aut}(R)$'leri ararız. Böyle bir $f$, $A_{n-1}$ Dynkin diyagramının bir simetrisini verir. Basit kökler $X \otimes \mathbb{R}$'yi gerer, dolayısıyla simetri $f$'yi belirler. Tersine, bir simetri, kökleri permüte eden ve $\beta(\alpha^\vee)$ tam sayılarını koruyan doğrusal bir dönüşüm verir. Demek ki $P$'yi korur ve $SU(n)$ için $X^*(T) = P$'dir. Demek ki grup, diyagramın simetrilerinin grubudur. $n \ge 3$ için bu diyagram $n - 1 \ge 2$ köşeli bir doğrudur ve birim dönüşüm dışındaki biricik simetrisi yansımadır. Demek ki mertebe $2$'dir.

$x \mapsto \bar x$ dönüşümü, $\zeta = e^{2\pi i/n}$ olan $\zeta I$ merkezî elemanını $\bar\zeta I$'ya götürür. $n \ge 3$ için $\bar\zeta \ne \zeta$'dır. Bir iç otomorfizma merkezi sabit bırakır, dolayısıyla karmaşık eşlenik alma iç değildir.

$n = 2$ için diyagramın tek bir köşesi vardır ve bütün otomorfizmalar içtir. Burada @eq:mtor-j içindeki $J$ matrisiyle $\bar x = JxJ^{-1}$'dir.
:::

::: solution exr:ccls-not-a-group
$N(x) = N(y) = 1$ ise @lem:ccls-octonion-rules gereğince $N(xy) = 1$'dir. $N(x) = 1$ için $\bar xx = x\bar x = 1$ ve $\bar x(xy) = y$, $(yx)\bar x = y$'dir. Demek ki $\bar x$ iki yandan da bir terstir. @pit:ccls-not-associative gereğince $(e_1e_2)e_4 = e_7$ ve $e_1(e_2e_4) = -e_7$'dir. Demek ki birleşme yasası birim oktonyonlar için geçersizdir ve bunlar bir grup değildir.

Bir $G$ Lie grubunun $S^7$'ye homeomorf olduğunu varsayalım. O zaman kompakt, bağlantılı ve basit bağlantılıdır ve boyutu $7$'dir. Demek ki @cor:ccls-semisimple gereğince yarı basittir. Yarı basit bir grubun boyutu, @prop:ccls-table içindeki boyutların bir toplamıdır. Bunlar $3$, $8$ ve $10$'dan başlayan sayılardır. Bunların hiçbir toplamı $7$ değildir. Bu bir çelişkidir.
:::

::: solution exr:ccls-spin7-s7
*Madde 1.* $u, w \in S^6$ ortogonal olsun. @lem:ccls-octonion-rules gereğince $L_u$ ortogonaldir, $L_u^2 = -1$ ve $L_uL_w = -L_wL_u$'dur. Demek ki $L_uL_wL_u^{-1} = -L_w$ ve $L_uL_uL_u^{-1} = L_u$'dur. $r_uw = w$ ve $r_uu = -u$ olduğundan bu iki durum için formül budur. İki taraf da $w \in \mathbb{R}^7$'de doğrusaldır, dolayısıyla formül bütün $w$'ler için geçerlidir.

$h \in O(8)$ bütün $L_w$'lerle değişmeli olsun ve $a = h(1)$ olsun. O zaman sanal $w$ için $h(w) = hL_w1 = L_wh(1) = wa$'dır. Bu $w = 1$ için de geçerlidir, dolayısıyla bütün $x$'ler için $h(x) = xa$'dır. $h(ww') = w\,h(w')$'den bütün sanal $w, w'$ için $(ww')a = w(w'a)$ elde ederiz. $r, s$ gerçek ve $b$ bir sanal birim olmak üzere $a = r + sb$ yazın. $s \ne 0$ ise bütün sanal $w, w'$ için $(ww')b = w(w'b)$'dir. @lem:ccls-basic-triples gereğince bir otomorfizma $b$'yi $e_4$'e götürür, dolayısıyla bütün $w, w'$ için $(ww')e_4 = w(w'e_4)$ de geçerlidir. Bu, $w = e_1$ ve $w' = e_2$ için yanlıştır. Demek ki $s = 0$ ve $h = r$'dir; $h$ ortogonal olduğundan da $r = \pm1$'dir.

*Madde 2.* $D = \{L_uL_v : u, v \in S^6\}$ olsun. Kompakt ve bağlantılıdır, $L_uL_{-u} = 1$'i ve $L_uL_u = -1$'i içerir ve $D^{-1} = D$ ve $-D = D$'dir. 1. maddeye göre
$$ (L_uL_v)L_w(L_uL_v)^{-1} = L_{r_ur_vw} . $$
Demek ki her $h \in H$'nin, $hL_wh^{-1} = L_{\rho(h)w}$ olan bir $\rho(h) \in SO(7)$ dönmesi vardır ve $\rho \colon H \to SO(7)$ bir homomorfizmadır. $\mathbb{R}^7$'nin her dönmesi en çok üç yansıma çiftinin bir çarpımıdır. Demek ki $\rho(D \cdot D \cdot D) = SO(7)$'dir. $\rho$'nun çekirdeği 1. maddeye göre $\{\pm1\}$'dir. Demek ki $H = \pm D \cdot D \cdot D = D \cdot D \cdot D$'dir ve $H$ kompakt ve bağlantılıdır. @thm:gsub-closed-subgroup gereğince $H$ bir Lie grubudur ve $\rho$ iki yapraklı bir örtü dönüşümüdür. $\pi_1(SO(7))$'nin mertebesi $2$ olduğundan iki yapraklı bağlantılı bir örtü evrensel örtüdür. Demek ki $H \cong \mathrm{Spin}(7)$'dir.

$h \in H$, $h(1) = 1$ olsun. O zaman sanal $w$ için $h(w) = hL_w1 = L_{\rho(h)w}h(1) = \rho(h)w$'dir. Demek ki bütün $x$'ler için $h(wx) = hL_wx = L_{\rho(h)w}h(x) = h(w)h(x)$'tir ve $h$, $\mathbb{O}$'nun bir otomorfizmasıdır. Şimdi $g \in \operatorname{Aut}(\mathbb{O})$ olsun. Grup bağlantılıdır, dolayısıyla $g$, $\mathbb{R}^7$ üzerinde $1$ determinantıyla etki eder. Sanal $w$ için $\rho(h)w = g(w)$ olan bir $h \in H$ vardır. $gL_wg^{-1} = L_{g(w)}$ olduğundan $h^{-1}g$ dönüşümü bütün $L_w$'lerle değişmelidir. Demek ki $g = \pm h \in H$'dir. Demek ki $1$'i sabit bırakan alt grup $\operatorname{Aut}(\mathbb{O}) = G_2$'dir.

$1$'in yörüngesi $H/G_2$'ye difeomorftur (@prop:gsub-orbit). Boyutu $21 - 14 = 7$'dir. Demek ki $S^7$'de açıktır ve kompakttır. $S^7$ bağlantılı olduğundan yörünge $S^7$'dir.
:::

::: solution exr:ccls-trivial-center
$Z(G) = \{e\}$ olsun. O zaman $G$ @cor:ccls-semisimple gereğince yarı basittir ve @thm:ccls-classification gereğince $X^*(T) = \mathbb{Z}\Phi$'dir. $\Phi_1, \dots, \Phi_m$, $\Phi$'nin indirgenemez parçaları olsun. $S_j$, $\Phi_j$'nin basit bağlantılı grubu olmak üzere $G_j = S_j/Z(S_j)$ olsun. O zaman $G_j$ bir basit kompakt Lie grubudur ve karakter kafesi $\mathbb{Z}\Phi_j$'dir. $G_1 \times \dots \times G_m$ çarpımının kök sistemi $\Phi$, karakter kafesi $\bigoplus_j\mathbb{Z}\Phi_j = \mathbb{Z}\Phi$'dir. Grup yarı basit olduğundan eş kökleri kökler belirler. Demek ki kök verileri izomorftur ve @cor:ccls-isomorphic gereğince $G \cong G_1 \times \dots \times G_m$'dir.
:::

::: solution exr:ccls-weights
$G$ basit bağlantılı ve $\lambda \in P$ baskın olsun. $\mathfrak{g}_{\mathbb{C}}$'nin, en yüksek ağırlığı $\lambda$ olan sonlu boyutlu indirgenemez bir modülü vardır (@cor:hwm-finite-classification). @thm:lcor-integrate gereğince bu modül $G$'nin bir temsilinin türevidir. Bu temsil indirgenemezdir, çünkü $G$ bağlantılıdır, dolayısıyla değişmez alt uzaylar aynıdır.

Şimdi $P$'nin her baskın ağırlığı ortaya çıksın. O zaman her $\omega_i$ temel ağırlığı $G$'nin bir temsilinin bir ağırlığıdır. Demek ki $e^{\omega_i}$ bir $T \to U(1)$ homomorfizmasıdır ve $\omega_i \in X^*(T)$'dir. $\omega_i$'ler $P$'nin bir tabanıdır, dolayısıyla $P \subseteq X^*(T)$'dir. @lem:ccls-center-bound ile $X^*(T) = P$ elde ederiz. $G$ yarı basit olduğundan @cor:ccls-simply-connected gereğince basit bağlantılıdır.
:::

::: solution exr:ccls-aut-group
Bağlantılı $G$ grubunun bir $\phi$ otomorfizmasını türevi belirler. Demek ki $\operatorname{Aut}(G)$, $\operatorname{Aut}(\mathfrak{g})$'nin bir alt grubudur.

*$\operatorname{Aut}(\mathfrak{g})$.* Bu, $GL(\mathfrak{g})$'nin kapalı bir alt grubudur. Negatif tanımlı olan Killing formunu korur. Demek ki kompakttır. Lie cebiri $\mathfrak{g}$'nin türetmelerinden oluşur ve bunlar $\operatorname{ad}X$ dönüşümleridir (@thm:kill-derivations-inner). Demek ki birim bileşeni, Lie cebiri $\operatorname{ad}\mathfrak{g}$ olan bağlantılı gruptur. Bu, $\operatorname{Ad}(G) \cong G/Z(G)$'dir. Grup kompakt olduğundan sonlu sayıda bileşeni vardır.

*$\operatorname{Aut}(G)$.* $q \colon \widetilde G \to G$ evrensel örtü olsun. Her $\psi \in \operatorname{Aut}(\mathfrak{g})$, $\widetilde G$'nin bir $\Psi$ otomorfizmasının türevidir ve $\psi$ ancak ve ancak $\Psi(\ker q) = \ker q$ ise $\operatorname{Aut}(G)$'dedir. $\operatorname{Aut}(\mathfrak{g})$ grubu bu yolla sonlu $Z(\widetilde G)$ grubunun elemanlarını permüte eder. $\operatorname{Ad}(G)$'nin elemanları, merkezi sabit bırakan iç otomorfizmalar verir. Demek ki $\operatorname{Aut}(G)$, $\operatorname{Ad}(G)$ birim bileşenini içerir ve onun sonlu sayıda yan kümesinin bir birleşimidir. Demek ki kapalıdır, kompakttır ve birim bileşeni $\operatorname{Ad}(G) \cong G/Z(G)$'dir.

$U(1)^r$ simidi için grup, ayrık olan $GL(r, \mathbb{Z})$'dir. $r \ge 2$ için sonsuzdur. Demek ki sonsuz sayıda bileşeni vardır ve iddia yanlıştır. $r = 1$ için grup $\{\pm1\}$'dir ve iddia doğrudur.
:::

::: solution exr:ccls-commuting
Plan şudur. $x = \exp(2\pi iH)$ yazar ve $Z_G(x) \cap N(T)$'nin elemanlarını, $H$'yi sabit bırakan afin dönüşümlere çeviririz. Böyle dönüşümlerin yansımaların çarpımları olduğunu ve her yansımanın $Z_G(x)$'in birim bileşeninden geldiğini gösteririz. $G$ aşikâr ise gösterilecek bir şey yoktur.

*Afin grup.* $T$, $x$'i içeren bir maksimal simit olsun; $W$'nin koruduğu bir iç çarpımla $V = i\mathfrak{t}$ ve $H \in V$ ile $x = \exp(2\pi iH)$ olsun. $\alpha \in \Phi$ ve $k \in \mathbb{Z}$ için $s_{\alpha,k}v = v - (\alpha(v) - k)\alpha^\vee$ olsun. Bu, duvar dediğimiz $M_{\alpha,k} = \{v : \alpha(v) = k\}$ hiperdüzlemine göre ortogonal yansımadır. $\mathcal{A}$, $w \in W$ ve $c \in \mathbb{Z}\Phi^\vee$ olan $v \mapsto wv + c$ dönüşümlerinin grubu olsun. $s_{\alpha,k}s_{\alpha,0}$, $k\alpha^\vee$ ile öteleme olduğundan $\mathcal{A}$ grubunu $s_{\alpha,k}$'ler üretir. Duvarları permüte eder, çünkü bütün kökler için $\alpha(\beta^\vee) \in \mathbb{Z}$'dir. Her sınırlı küme yalnızca sonlu sayıda duvarla kesişir. Bütün duvarların tümleyeninin bağlantılı bileşenlerine alkov denir. $\mathcal{A}$ bunları permüte eder.

*İki nokta arasında bir duvar.* $p$'den $q$'ya doğru parçasının bir $s$ yansımasının duvarını kestiğini ve iki noktadan hiçbirinin duvarın üzerinde olmadığını varsayalım. O zaman $|sq - p| < |q - p|$'dir, çünkü $sq$, $p$ ile aynı yandadır. $C$ bir alkov, $\mathcal{A}'$ de $C$'nin duvarlarına göre yansımaların ürettiği grup olsun. $C'$ başka bir alkov, $p \in C$ ve $q \in C'$ olsun. $\mathcal{A}'q$ yörüngesi ayrıktır, dolayısıyla $p$'ye uzaklığı en küçük olan bir $aq$ noktası vardır. $aq \notin C$ ise $C$'nin bir duvarı $p$ ile $aq$'yu ayırır ve ona göre yansıma daha küçük bir uzaklık verir. Demek ki $aC' = C$'dir ve $\mathcal{A}'$ alkovlar üzerinde geçişlidir. Her duvar, $a \in \mathcal{A}'$ olan bir $aC$ alkovunun bir duvarıdır, dolayısıyla yansıması, $C$'nin bir duvarına göre bir $s$ yansımasıyla $as a^{-1}$'dir. Demek ki $\mathcal{A}' = \mathcal{A}$'dır.

*$\mathcal{A}$'nın bir alkovu koruyan bir elemanı $1$'dir.* $b \ne 1$, $bC = C$ olsun. $b = s_1 \cdots s_m$ yazın; burada $s_i$'ler $C$'nin $M_i$ duvarlarına göre yansımalardır ve $m$ olabilecek en küçük sayıdır. $C, s_1C, s_1s_2C, \dots, bC = C$ listesinde $i$ ve $i + 1$ numaralı alkovları yalnız bir duvar ayırır: $s_1 \cdots s_{i-1}M_i$. Birincisi $M_1$'dir. Liste $C$'ye döndüğünden $M_1$'i yeniden geçer. Demek ki bir $i \ge 2$ için $s_1 \cdots s_{i-1}M_i = M_1$'dir. Yansımalar için bu, $(s_1 \cdots s_{i-1})s_i(s_1 \cdots s_{i-1})^{-1} = s_1$ demektir. Demek ki $s_1 \cdots s_i = s_1(s_1 \cdots s_{i-1}) = s_2 \cdots s_{i-1}$'dir ve $b$, $m - 2$ yansımanın bir çarpımıdır. Bu bir çelişkidir.

*$H$'yi sabit bırakan dönüşümler.* $a \in \mathcal{A}$, $aH = H$ olsun. $a$'nın, $\alpha(H) = k$ olan $s_{\alpha,k}$ yansımalarının bir çarpımı olduğunu iddia ediyoruz. $B$, $H$ çevresinde, yalnızca $H$'den geçen duvarlarla kesişen küçük bir yuvar, $C$ de kapanışında $H$ bulunan bir alkov olsun. O zaman $aC$'nin kapanışında da $H$ bulunur. $p \in C \cap B$ ve $q \in aC \cap B$ alın. $H$'den geçen duvarlara göre yansımaların ürettiği grup $B$'yi korur. Yukarıdaki gibi, bu grubun öyle bir $a'$ elemanını buluruz ki $H$'den geçen hiçbir duvar $p$ ile $a'q$'yu ayırmaz. O zaman onları hiçbir duvar ayırmaz, dolayısıyla $a'aC = C$ ve $a'a = 1$'dir. Bu, iddiayı ispatlar.

*$Z_G(x)$ bağlantılıdır.* $K$ onun birim bileşeni olsun ve $g \in Z_G(x)$ olsun. $T$ ve $gTg^{-1}$ simitleri $K$'nin maksimal simitleridir, dolayısıyla bir $c \in K$ için $cgTg^{-1}c^{-1} = T$'dir. Demek ki $g \in N(T)$ olduğunu varsayabiliriz. $w \in W$, $g$'nin sınıfı olsun. $gxg^{-1} = x$'ten $H - wH \in X_*(T)$ elde ederiz ve $G$ basit bağlantılı olduğundan $X_*(T) = \mathbb{Z}\Phi^\vee$'dir. Demek ki $v \mapsto wv + (H - wH)$, $\mathcal{A}$'nın $H$'yi sabit bırakan bir elemanıdır. İddiaya göre $w$, $\alpha(H) \in \mathbb{Z}$ olan $s_\alpha$ yansımalarının bir çarpımıdır. Böyle bir $\alpha$ için $e^\alpha(x) = 1$'dir, dolayısıyla $x$, $\mathfrak{g}_{\pm\alpha}$ ile değişmelidir ve $\varphi_\alpha(SU(2)) \subseteq K$'dir. Demek ki $n_\alpha \in K$, $s_\alpha$'yı temsil eder. Demek ki $w$'nin $K$'de bir temsilcisi vardır ve $g \in KT = K$'dir.

*Simit.* $y$, kompakt bağlantılı $K = Z_G(x)$ grubundadır. Demek ki $y$, $K$'nin bir $S$ maksimal simidindedir. $x$ elemanı $K$'nin merkezindedir, dolayısıyla @cor:mtor-center gereğince $x \in S$'dir. $S$ ise $G$'nin bir maksimal simidinin içindedir.

*$SO(3)$.* İddia orada yanlıştır. $\operatorname{diag}(1, -1, -1)$ ve $\operatorname{diag}(-1, -1, 1)$ matrisleri birbiriyle değişmelidir. Bir maksimal simit bir çemberdir ve mertebesi $2$ olan yalnızca bir elemanı vardır, dolayısıyla ikisini birden içeremez.
:::

::: solution exr:ccls-triality
*Otomorfizma.* $G = \mathrm{Spin}(8)$ ve, $\sigma$ eşlenik almasıyla, $L = \mathfrak{g}_{\mathbb{C}}$ olsun. $\alpha_1, \alpha_2, \alpha_3, \alpha_4$ bir taban olsun; burada $\alpha_2$, $D_4$ Dynkin diyagramının merkezidir. @thm:ccls-uniqueness teoreminin ispatındaki gibi $[e_i, f_i] = \alpha_i^\vee$ olan $e_i \in \mathfrak{g}_{\alpha_i}$ ve $f_i = -\sigma e_i$ seçin. $1 \mapsto 3 \mapsto 4 \mapsto 1$ ve $2 \mapsto 2$ olan $\pi$ permütasyonu diyagramın bir simetrisidir. @thm:ccls-isomorphism gereğince $L$'nin $\tau e_i = e_{\pi(i)}$ ve $\tau f_i = f_{\pi(i)}$ olan bir $\tau$ otomorfizması vardır. $\tau^3$ ve $\sigma\tau\sigma^{-1}\tau^{-1}$ dönüşümleri bütün $e_i$'leri ve $f_i$'leri sabit bırakır. Demek ki $\tau^3 = 1$'dir ve $\tau$, $\sigma$ ile değişmelidir ve $\mathfrak{g}$'yi kendisine götürür. $G$ basit bağlantılı olduğundan $\tau$, $G$'nin, mertebesi $3$ olan ve yine $\tau$ dediğimiz bir otomorfizmasının türevidir.

*Sabit kalan cebir.* $\mathfrak{k} = \{X \in \mathfrak{g} : \tau X = X\}$ olsun. $12$ pozitif kök şunlardır: $\alpha_2$, üç $\alpha_i$, üç $\alpha_2 + \alpha_i$, üç $\alpha_2 + \alpha_i + \alpha_j$, $\beta = \alpha_1 + \alpha_2 + \alpha_3 + \alpha_4$ ve $\beta + \alpha_2$; burada $i, j \in \{1, 3, 4\}$ farklıdır. Demek ki $\tau$'nun sabit bıraktığı üç pozitif kök ve uzunluğu $3$ olan üç yörüngesi vardır. Uzunluğu $3$ olan bir yörünge için, üç kök uzayının toplamında sabit kalan vektörlerin boyutu $1$'dir.

Sabit kalan kökler için $\tau$, kök uzayı üzerinde birim dönüşümdür. $\alpha_2$ için bu, $\tau e_2 = e_2$ olduğundan geçerlidir. $y = [e_1, [e_3, [e_4, e_2]]]$ olsun. $0$ değildir, çünkü $\alpha_2 + \alpha_4$, $\alpha_2 + \alpha_4 + \alpha_3$ ve $\beta$ köktür. $\operatorname{ad}e_1$, $\operatorname{ad}e_3$ ve $\operatorname{ad}e_4$ dönüşümleri birbiriyle değişmelidir, dolayısıyla $\tau y = y$'dir. $[e_2, y] \ne 0$ da sabit kalır. Negatif kökler için $\sigma$'yı uygularız.

$i\mathfrak{t}$ üzerinde sabit kalan vektörler, $\alpha_2^\vee$ ile $\alpha_1^\vee + \alpha_3^\vee + \alpha_4^\vee$'nin bileşimleridir. Demek ki $\dim\mathfrak{k} = 2 + 2 \cdot (3 + 3) = 14$'tür.

*Tip.* $K_0$, sabit kalan elemanların $K$ grubunun birim bileşeni olsun. Lie cebiri $\mathfrak{k}$'dir. $R \in i\mathfrak{t}$, bütün $i$'ler için $\alpha_i(R) = 1$ olan eleman olsun. $\tau$ onu sabit bırakır ve hiçbir kök $R$'de $0$ değildir. Demek ki $R$'nin $\mathfrak{g}$'deki merkezleyeni $\mathfrak{t}$'dir, $\mathfrak{k}$'deki ise $\mathfrak{t}$'nin sabit kalan elemanlarının $\mathfrak{t}^\tau$ uzayıdır. Demek ki $\mathfrak{t}^\tau$, $\mathfrak{k}$'nin maksimal değişmeli bir alt cebiridir ve $K_0$'ın rankı $2$'dir ve $14 - 2 = 12$ kökü vardır. Kökler yalnızca bir doğruyu gerseydi en çok iki tane olurdu. Demek ki rankı $2$ olan, $12$ köklü bir kök sistemi oluştururlar ve bunun tipi $G_2$'dir (@thm:rsys-rank-two). Bu tipte bir kompakt bağlantılı grup biriciktir, çünkü $\mathbb{Z}\Phi = P$'dir. Demek ki $K_0 \cong G_2$'dir.

*$K$ bağlantılıdır.* $S$, $K_0$'ın Lie cebiri $\mathfrak{t}^\tau$ olan maksimal simidi olsun ve $g \in K$ olsun. $K_0$'ın bir elemanıyla çarptıktan sonra $gSg^{-1} = S$'dir. $g$ ile eşleme $K_0$'ın köklerini permüte eder ve doğrusaldır. $G_2$ kök sistemini korur, dolayısıyla açıları korur ve bir düzgün altıgen oluşturan altı kısa kökü permüte eder. Demek ki bu altıgenin en çok $12$ simetrisinden biridir. $G_2$'nin Weyl grubunun mertebesi $12$'dir, dolayısıyla bunların hepsini içerir. Demek ki $K_0$'ın bir elemanıyla ikinci bir çarpmadan sonra $g$ elemanı $S$ ile değişmelidir. $R \in i\mathfrak{t}^\tau$ olduğundan $Z_G(S)$ merkezleyeninin Lie cebiri $\mathfrak{t}$'dir. Bağlantılıdır (@thm:mtor-centralizer), dolayısıyla $T$'dir ve $g$, $T$'nin sabit kalan bir elemanıdır.

@lem:ccls-simply-connected-lattice gereğince $\alpha_1^\vee, \dots, \alpha_4^\vee$ eş kökleri $X_*(T)$'nin bir tabanıdır. Demek ki $T \cong U(1)^4$'tür ve $\tau$ koordinatları $\pi$ ile permüte eder. Sabit kalan elemanlar $(t_1, t_2, t_1, t_1)$'lerdir. Bunlar, Lie cebiri $\mathfrak{t}^\tau$ olan bağlantılı bir grup oluşturur, dolayısıyla bu grup $S$'dir. Demek ki $g \in S \subseteq K_0$ ve $K = K_0 \cong G_2$'dir.
:::

::: solution exr:ccls-lattices
`examples/G12/rootdata`'nın `TestBetween` testi bunu `Between` fonksiyonuyla yapar. Basit eş köklerin tabanında çalışır ve Cartan matrisinin satırları ile $\mathbb{Z}^\ell$ arasındaki bütün kafesleri bulur.

| Tip | $\pi_1$ | Merkez | Kafes sayısı |
| --- | --- | --- | --- |
| $A_5$ | $0$ | $\mathbb{Z}/6$ | $1$ |
| $A_5$ | $\mathbb{Z}/2$ | $\mathbb{Z}/3$ | $1$ |
| $A_5$ | $\mathbb{Z}/3$ | $\mathbb{Z}/2$ | $1$ |
| $A_5$ | $\mathbb{Z}/6$ | $0$ | $1$ |
| $D_4$ | $0$ | $(\mathbb{Z}/2)^2$ | $1$ |
| $D_4$ | $\mathbb{Z}/2$ | $\mathbb{Z}/2$ | $3$ |
| $D_4$ | $(\mathbb{Z}/2)^2$ | $0$ | $1$ |
| $D_5$ | $0$ | $\mathbb{Z}/4$ | $1$ |
| $D_5$ | $\mathbb{Z}/2$ | $\mathbb{Z}/2$ | $1$ |
| $D_5$ | $\mathbb{Z}/4$ | $0$ | $1$ |

$D_4$ için ortadaki üç kafesin hepsi @ex:ccls-so8 gereğince $SO(8)$'e aittir. Her satırda $|\pi_1| \cdot |Z|$, Cartan matrisinin determinantıdır, dolayısıyla $6$, $4$ ve $4$'tür.
:::

::: solution exr:ccls-lean
$a$ ve $b$ kuaterniyonları için $\overline{ab} = \bar b\bar a$'dır. Demek ki $|ab|^2 = ab\,\bar b\bar a = a|b|^2\bar a = |a|^2|b|^2$'dir, çünkü $|b|^2$ gerçek sayısı $a$ ile değişmelidir. $a_n$'leri tam sayı olan $a = a_1 + a_2i + a_3j + a_4k$ için $|a|^2$ sayısı $a_1^2 + a_2^2 + a_3^2 + a_4^2$'dir. $b$'nin koordinatları da tam sayı ise $ab$'ninkiler de öyledir. Demek ki iki toplamın çarpımı, $ab$'nin dört koordinatının karelerinin toplamıdır.

Lean'de normu dört karenin bir toplamı olarak yazarız ve `ring` polinomların özdeşliğini kontrol eder.

```lean
import Mathlib.Algebra.Quaternion
import Mathlib.Basic.Real.Basic

open Quaternion

example (a b : ℍ[ℝ]) : normSq (a * b) = normSq a * normSq b := by
  simp only [normSq_def', re_mul, imI_mul, imJ_mul, imK_mul]
  ring
```

Mathlib `normSq`'yu çarpımsal bir dönüşüm olarak tanımlar, dolayısıyla `map_mul normSq a b` de bir ispattır.
:::
