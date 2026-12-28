---
title: Minimal normal alt gruplar
source: content/A15-finite-group-theory/01-permutation-groups/06-prim-minimal-normal.md
source_hash: "01b5a90a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:prim-normal-transitive gereğince ilkel bir grubun her $N \ne 1$ normal alt grubu geçişlidir. Demek ki $N$ büyüktür ve böyle en küçük $N$ bile grup hakkında çok şey söyler. Bu kısım, herhangi bir sonlu grubun en küçük normal alt gruplarını betimler ve ilkel bir grubun bunlardan en çok iki tanesinin olduğunu gösterir.

## Karakteristik alt gruplar

Normal bir alt grubun normal bir alt grubu normal olmayabilir. $D_4$'te bir $\sigma$ yansıması, normal olan $\langle \sigma, \rho^2 \rangle$ Klein dörtlü grubunun içindedir ve $\langle \sigma \rangle$ bu grupta normaldir. Ama $\langle \sigma \rangle$, $D_4$'te normal değildir. Sıradaki kavram bunu onarır.

::: definition def:prim-characteristic (Karakteristik alt grup) {lean="none: Mathlib has this notion, and the tie is not made yet"}
$G$'nin bir $H$ alt grubunda, $G$'nin her $\alpha$ otomorfizması için $\alpha(H) = H$ oluyorsa $H$'ye **karakteristik alt grup** (characteristic subgroup) denir.
:::

Hiçbir seçim yapmadan betimlenen bir alt grup karakteristiktir. $Z(G)$ merkezi, $G'$ komütatör alt grubu ve, mertebesi kendi mertebesine eşit olan tek alt grup olduğu için, normal bir Sylow alt grubu buna örnektir. Karakteristik bir alt grup normaldir, çünkü eşlemeler otomorfizmadır.

::: lemma lem:prim-characteristic (Normal içinde karakteristik olan normaldir) {lean="none: Mathlib has it as an instance, and the tie is not made yet"}
$H \le N \trianglelefteq G$ olsun. $H$, $N$'de karakteristikse $H \trianglelefteq G$ olur. $H$, $N$'de karakteristik ve $N$, $G$'de karakteristikse $H$, $G$'de karakteristiktir.
:::

::: proof
$g \in G$ için $c_g$ eşlemesi $N$'yi $N$'ye gönderir. Demek ki $N$'ye kısıtlanışı $N$'nin, belki iç olmayan, bir otomorfizmasıdır ve $H$'yi $H$'ye gönderir. İkinci ifade de, $c_g$'nin yerine herhangi bir $\alpha \in \operatorname{Aut}(G)$ konularak aynı biçimde ispatlanır.
:::

## Minimal normal bir alt grubun yapısı

::: definition def:prim-minimal-normal (Minimal normal alt grup) {lean="none: a notion without a name in Mathlib"}
$N \ne 1$, $G$'nin normal bir alt grubu olsun. $G$'nin $N$ içindeki normal alt grupları yalnızca $1$ ve $N$ ise $N$'ye $G$ içinde bir **minimal normal alt grup** (minimal normal subgroup) denir.
:::

Her $G \ne 1$ grubunun böyle bir alt grubu vardır: $1$'den farklı normal alt gruplardan mertebesi en küçük olan biri. $S_4$'te tek minimal normal alt grup $V_4$ Klein dörtlü grubudur. $\mathbb{Z}/6$'da, mertebeleri 2 ve 3 olan iki tane vardır.

Klein dörtlü grubu, $\mathbb{Z}/2$'nin iki kopyasının çarpımıdır. Böyle grupların bir adı vardır.

::: definition def:prim-elementary-abelian (Elemanter değişmeli grup) {lean="none: Mathlib uses modules over the field with p elements"}
$p$ bir asal olsun. Her $x$ elemanı için $x^p = 1$ olan değişmeli bir gruba **elemanter değişmeli grup** (elementary abelian group) ya da *elemanter değişmeli $p$-grubu* denir.
:::

Toplamsal yazılışla böyle bir $V$ grubu $pv = 0$ koşulunu sağlar. Demek ki $p$ modülündeki tam sayılar onun üzerinde etki eder ve $V$, $\mathbb{F}_p$ üzerinde bir vektör uzayıdır. $V$'nin boyutu $n$ ise $V \cong (\mathbb{Z}/p)^n$ olur. $V$ grubunun otomorfizmaları tersinir doğrusal dönüşümlerdir, çünkü toplamları koruyan bir dönüşüm katları da korur. Demek ki $\operatorname{Aut}(V) = \mathrm{GL}(V) \cong \mathrm{GL}_n(p)$ olur. Burada ve daha sonra $\mathrm{GL}_n(p)$, $\mathrm{GL}_n(\mathbb{F}_p)$ yerine kullanılır.

::: theorem thm:prim-minimal-normal (Minimal normal alt gruplar basit grupların çarpımıdır) {lean="none: not in Mathlib"}
$N$, $G$'nin minimal normal bir alt grubu olsun. O zaman $N = T_1 \times \dots \times T_k$, birbirine izomorf basit grupların bir iç direkt çarpımıdır. Daha kesin olarak:

1. $N$ değişmeliyse $N$, bir $p$ asalı için elemanter değişmeli bir $p$-grubudur.
2. $N$ değişmeli değilse $N$'nin minimal normal alt grupları yalnızca $T_1, \dots, T_k$'dir. $N$'nin her normal alt grubu $T_i$'lerin bazılarının çarpımıdır ve $G$, $T_1, \dots, T_k$'yi eşlemeyle geçişli olarak permüte eder.
:::

::: proof
Plan, $G$'nin değil $N$'nin minimal normal bir $T$ alt grubunu almak ve çarpımları $N$'nin tamamı olana kadar bunun $G$ altındaki eşleniklerini toplamaktır.

*Çarpım.* $g \in G$ için $c_g$ eşlemesinin kısıtlanışı $N$'nin bir otomorfizmasıdır. Demek ki her $gTg^{-1}$ eşleniği yine $N$'nin minimal normal bir alt grubudur. Bu eşleniklerden, $M = T_1 T_2 \cdots T_k$ çarpımları direkt olacak biçimde, olabildiğince çok sayıda $T_1 = T, T_2, \dots, T_k$ seçin. $S$, $T$'nin herhangi bir eşleniği olsun. O zaman $S \cap M$, $N$'de normaldir ve $S$'nin içindedir, bu yüzden $S$ ya da $1$'dir. $1$ olsaydı @lem:sdp-commute gereğince $S$ ile $M$ birbiriyle değişmeli olurdu ve $SM$ bir çarpanı fazla olan bir direkt çarpım olurdu. Bu, seçimle çelişir. Demek ki $S \le M$ olur. Dolayısıyla $M$, $T$'nin bütün eşlenikleri tarafından üretilen alt gruptur. Bu, $M$'yi $G$'de normal yapar ve $N$ minimal olduğundan $M = N$ olur.

*Çarpanlar basittir.* $R$, $T_1$'in normal bir alt grubu olsun. $T_2, \dots, T_k$ çarpanları $T_1$ ile değişmelidir, bu yüzden $R$'yi normaller; $T_1$ de $R$'yi normaller. Demek ki $R$, $N$'de normaldir. $T_1$, $N$'nin minimal normal bir alt grubu olduğundan $R = 1$ ya da $R = T_1$ olur. Öbür çarpanlar $T_1$'in eşlenikleridir, bu yüzden ona izomorfturlar ve onlar da basittir.

*Değişmeli durum.* $N$ değişmeliyse $T_1$ basit grubu değişmelidir, bu yüzden mertebesi bir $p$ asalıdır. O zaman $N \cong (\mathbb{Z}/p)^k$ olur.

*Değişmeli olmayan durum.* $N$ değişmeli değilse hiçbir $T_i$ değişmeli değildir. $T_i$'nin merkezi normal bir alt gruptur ve $T_i$ değildir, bu yüzden $1$'dir. $N$ direkt çarpımının merkezi merkezlerin çarpımıdır, dolayısıyla $Z(N) = 1$ olur. $R$, $N$'nin normal bir alt grubu olsun ve $I$, $T_i \le R$ olan $i$'lerin kümesi olsun. $i \notin I$ için $T_i$ basit olduğundan $R \cap T_i = 1$ olur. Demek ki @lem:sdp-commute gereğince $R$, $T_i$ ile değişmelidir. $R$'nin bir elemanı, $t_i \in T_i$ olmak üzere bir $t_1 \cdots t_k$ çarpımıdır. $i \notin I$ için $T_i$ ile değişmelidir, bu yüzden bu $i$'ler için $t_i \in Z(T_i) = 1$ olur. Dolayısıyla $R$, $i \in I$ olan $T_i$'lerin çarpımıdır. Özellikle $N$'nin minimal normal alt grupları $T_1, \dots, T_k$'dir. $g \in G$ ile eşleme $N$'nin minimal normal alt gruplarını permüte eder. Bütün $T_i$'ler $T$'nin eşlenikleridir, bu yüzden bu etki geçişlidir.
:::

Madde 2, değişmeli $N$ için geçerli değildir. $V_4 = \mathbb{Z}/2 \times \mathbb{Z}/2$ grubunun mertebesi 2 olan üç alt grubu vardır ve bunların herhangi ikisi bir ayrışım verir. Değişmeli olmayan basit çarpanlar için ise ayrışım, bir alt gruplar kümesi olarak tektir.

## Kaide

::: definition def:prim-socle (Kaide) {lean="none: Mathlib has the socle of a module only"}
$G$ bir grup olsun. $G$'nin bütün minimal normal alt gruplarının birlikte ürettiği $\operatorname{Soc}(G)$ alt grubuna bu **grubun kaidesi** (socle of a group) denir.
:::

Kaide normal, hatta karakteristik bir alt gruptur. $G \ne 1$ ise kaide $1$ değildir. A6 bir modülün [[socle|kaidesini]] aynı fikirle, basit alt modüllerinin toplamı olarak tanımlar. Farklı iki minimal normal alt grup $1$'de kesişir, bu yüzden birbiriyle değişmelidir. Son ispattaki gibi, kaide minimal normal alt grupların bazılarının direkt çarpımıdır. Örneğin $\operatorname{Soc}(S_4) = V_4$'tür ve @cor:alt-normal-sn gereğince $n \ge 5$ için $\operatorname{Soc}(S_n) = A_n$'dir.

## İlkel gruplarda en çok iki tane vardır

$G$, $X$ üzerinde ilkel bir permütasyon grubu olsun ve $M$ ile $N$, $G$'nin farklı iki minimal normal alt grubu olsun. İkisi de geçişlidir ve birbiriyle değişmelidir. Demek ki @thm:prim-centralizer bunlara uygulanır.

::: theorem thm:prim-two-minimal (İlkel bir grubun minimal normal alt grupları) {lean="none: not in Mathlib"}
$G \le \operatorname{Sym}(X)$ ilkel olsun, $N$, $G$'nin minimal normal bir alt grubu olsun ve $C = C_G(N)$ olsun. Şu durumlardan tam olarak biri geçerlidir.

1. $C = 1$. O zaman $N$ değişmeli değildir ve $G$'nin tek minimal normal alt grubudur.
2. $C = N$. O zaman $N$ elemanter değişmeli ve düzenli bir gruptur ve $G$'nin tek minimal normal alt grubudur.
3. $C \cap N = 1$ ve $C \ne 1$. O zaman $G$'nin minimal normal alt grupları yalnızca $N$ ve $C$'dir. Bunlar düzenlidir, değişmeli değildir ve birbirine izomorftur; ayrıca $C_G(C) = N$'dir.
:::

::: proof
$M \ne N$ başka bir minimal normal alt grup olsun. O zaman $M \cap N = 1$'dir ve @lem:sdp-commute gereğince $M \le C$ olur. Demek ki $N$'den farklı her minimal normal alt grup $C$'nin içindedir. $N$, $G$'de normal olduğundan $C$ grubu da normaldir.

$C = 1$ ise başka minimal normal alt grup yoktur ve $N$ değişmeli değildir, çünkü değişmeli bir $N$, $C$'nin içinde olurdu. Bu, 1. durumdur.

$C \ne 1$ olsun. @thm:prim-normal-transitive gereğince hem $N$ hem $C$, $X$ üzerinde geçişlidir. @thm:prim-centralizer gereğince geçişli $C$ grubunun $\operatorname{Sym}(X)$ içindeki merkezleyeni yarı düzenlidir ve $N$'yi içerir. Demek ki $N$ yarı düzenli ve geçişlidir, dolayısıyla düzenlidir. $N$ ile $C$'nin rollerini değiştirince $C$'nin de düzenli olduğunu görürüz. Böylece $|N| = |C| = |X|$ olur.

$N$ değişmeliyse $N \le C$'dir ve mertebeler $N = C$ verir. @thm:prim-minimal-normal gereğince $N$ elemanter değişmelidir. Başka her minimal normal alt grup $C = N$'nin içinde olurdu ve $N$'ye eşit olurdu. Bu, 2. durumdur.

$N$ değişmeli değilse $N \cap C = Z(N)$, $N$'nin karakteristik bir alt grubudur, dolayısıyla $G$'de normaldir. $N$ değildir, bu yüzden $1$'dir. Düzenli $N$ grubunun nokta sabitleyenleri aşikârdır, bu yüzden @thm:prim-centralizer gereğince $N$'nin $\operatorname{Sym}(X)$ içindeki merkezleyeni $N$'ye izomorftur. Bu merkezleyen, mertebesi aynı $|X| = |N|$ olan $C$'yi içerir. Demek ki $C \cong N$ olur. $G$'nin $M \le C$ olan minimal normal bir $M$ alt grubu geçişlidir, bu yüzden $|M| \ge |X| = |C|$ ve $M = C$ olur. Dolayısıyla $C$ minimal normal bir alt gruptur ve $N$ ile $C$'den başkası yoktur. Son olarak, $N$'nin yerine $C$ konularak, önceki akıl yürütmeyle $C_G(C)$ düzenlidir ve $N$'yi içerir. Demek ki $N$'dir. Bu, 3. durumdur.
:::

::: example ex:prim-two-minimal (3. durum: iki düzenli normal alt grup)
$G = A_5 \times A_5$, $A_5$'in 60 elemanı üzerinde $(a, b) \cdot x = axb^{-1}$ ile etki etsin. Bunlar, hepsi bir arada, @eq:prim-translations içindeki ötelemelerdir. 1 noktasının sabitleyeni $D = \{(a, a) : a \in A_5\}$ köşegenidir. Etki sadıktır: her $x$ için $axb^{-1} = x$ ise $x = 1$ için $a = b$ olur, o zaman $a$ her $x$ ile değişmelidir, dolayısıyla $a = 1$'dir.

$D$ maksimal midir? $D \le H \le G$ olsun. $K = \{a : (a, 1) \in H\}$ kümesi $A_5$'in bir alt grubudur. Normaldir, çünkü $H$, $(c, c)$'yi içerir ve $(c, c)(a, 1)(c, c)^{-1} = (cac^{-1}, 1)$ olur. @thm:alt-a5-simple gereğince $K$, $1$ ya da $A_5$'tir. Her $(a, b) \in H$, $ab^{-1} \in K$ olmak üzere $(ab^{-1}, 1)(b, b)$'dir. Demek ki $H = D$ ya da $H = G$ olur ve etki ilkeldir.

$A_5 \times 1$ ve $1 \times A_5$ çarpanları minimal normal alt gruplardır. İkisi de 60 nokta üzerinde düzenlidir ve her biri öbürünün merkezleyenidir, bkz. @fig:prim-two-minimal.
:::

::: figure fig:prim-two-minimal {fig=a15-prim-two-minimal width=0.95}
$A_5$'in 60 elemanı, mertebesi 5 olan devirli bir $P$ alt grubu için, 12 satırlı ve 5 sütunlu bir tablodaki noktalar olarak. Solda: her satır bir $xP$ yan kümesidir ve $P$ ile sağ ötelemeler noktaları satırlar boyunca hareket ettirir. Sağda: aynı tabloda, beş $x$ elemanı için, her biri kendi işaretiyle gösterilen $Px$ kümeleri. $P$ ile sol ötelemeler böyle bir kümenin noktalarını hareket ettirir. Beş kümeden biri bütün bir satırdır.
:::

## Değişmeli bir minimal normal alt grup

İkinci durum tam olarak betimlenebilir. Noktalar, $\mathbb{F}_p$ üzerindeki bir uzayın vektörleri olur.

$V$, $\mathbb{F}_p$ üzerinde boyutu $n \ge 1$ olan bir vektör uzayı olsun. $V$'nin bir *afin dönüşümü*, $A \in \mathrm{GL}(V)$ ve $b \in V$ olmak üzere bir $v \mapsto Av + b$ dönüşümüdür. Bu dönüşümler $\mathrm{AGL}(V)$ *afin grubunu* oluşturur. $\operatorname{Aut}(V) = \mathrm{GL}(V)$ olduğundan bu, $V$ grubunun holomorfudur. $H \le \mathrm{GL}(V)$ için, $A \in H$ olan afin dönüşümlerin grubuna $V \rtimes H$ yazın. Her $A \in H$ için $AW = W$ olan $W$ alt uzayları yalnızca $0$ ve $V$ ise $H$ grubu $V$ üzerinde *indirgenemez* olarak etki eder.

::: theorem thm:prim-affine (Değişmeli bir minimal normal alt grubu olan ilkel gruplar) {lean="none: not in Mathlib"}
$G \le \operatorname{Sym}(X)$, değişmeli bir $V$ minimal normal alt grubu olan ilkel bir grup olsun ve $x_0 \in X$ olsun. O zaman bir $p$ asalı için $|X| = |V| = p^n$ olur. Birebir örten $V \to X$, $v \mapsto vx_0$ fonksiyonu $G$'yi $V \rtimes G_0$'a çevirir; burada $V$ ötelemelerle etki eder ve $x_0$'ın sabitleyeni olan $G_0$, $\mathrm{GL}(V)$'nin indirgenemez bir alt grubudur. Tersine, $\mathrm{GL}(V)$'nin her indirgenemez $H$ alt grubu için $V \rtimes H$ grubu $V$ üzerinde ilkeldir.
:::

::: proof
@thm:prim-two-minimal gereğince $V$ grubu elemanter değişmeli ve düzenlidir. Demek ki bir $\mathbb{F}_p$ üzerinde bir vektör uzayıdır ve $v \mapsto vx_0$ birebir örtendir. $V$'yi toplamsal yazalım ve $vx_0$ noktasına $v$ adını verelim. $w \in V$ elemanı $vx_0$'ı $(w + v)x_0$'a gönderir, bu yüzden $w$ ile öteleme olarak etki eder. Bir $g \in G_0$ elemanı $vx_0$'ı $gvx_0 = (gvg^{-1})gx_0 = (gvg^{-1})x_0$'a gönderir. Demek ki $g$ adlar üzerinde $v \mapsto gvg^{-1}$ eşlemesi olarak etki eder ve bu $V$'nin bir otomorfizmasıdır, dolayısıyla doğrusaldır. $G_0$'ın farklı elemanları farklı permütasyonlardır, bu yüzden $G_0$, $\mathrm{GL}(V)$'nin bir alt grubu olur. $V$ geçişli olduğundan @lem:prim-transitive gereğince $G = VG_0$ olur ve $V$ düzenli olduğundan $V \cap G_0 = 1$'dir. Demek ki $G$, $A \in G_0$ ve $b \in V$ olan $v \mapsto Av + b$ dönüşümlerinden oluşur.

$W$, $V$'nin, her $A \in G_0$ için $AW = W$ olan bir alt uzayı olsun. O zaman $G_0$, $W$ alt grubunu normaller, değişmeli $V$ grubu da öyle. Demek ki $W$, $G = VG_0$'da normaldir. $V$ minimal normal bir alt grup olduğundan $W = 0$ ya da $W = V$ olur.

Tersine, $H \le \mathrm{GL}(V)$ indirgenemez olsun ve $G = V \rtimes H$ olsun. Ötelemeler $G$'yi geçişli yapar ve $H$, $0$'ın sabitleyenidir. $H \le M \le G$ olsun. $W = M \cap V$ grubu bir alt uzaydır ve $H$ onu normaller, bu yüzden $W = 0$ ya da $W = V$ olur. $M$'nin her elemanı, $v \in V$ ve $h \in H \le M$ olmak üzere bir $vh$ çarpımıdır ve dolayısıyla $v \in W$'dir. Bu yüzden $M = WH$, $H$ ya da $G$'dir. Demek ki $H$ maksimaldir ve @cor:prim-maximal gereğince $G$ ilkeldir.
:::

::: example ex:prim-affine-plane (İki eleman üzerindeki düzlem)
$V = \mathbb{F}_2^2$ için $\mathrm{GL}_2(2)$ grubunun 6 elemanı vardır, çünkü sıfırdan farklı üç vektörü olanaklı her biçimde permüte eder. Demek ki $\mathrm{AGL}(V)$'nin $4 \cdot 6 = 24$ elemanı vardır ve bu grup dört vektör üzerindeki $S_4$ grubudur. Ötelemeleri $V_4$'ü oluşturur. $\mathrm{GL}_2(2)$'nin indirgenemez alt grupları mertebeleri 3 ve 6 olanlardır. Bunlar derecesi 4 olan iki ilkel grubu, $A_4$'ü ve $S_4$'ü verir. Mertebesi 2 olan bir alt grup sıfırdan farklı bir vektörü sabit bırakır ve o zaman $V \rtimes H$, aşikâr olmayan blokları olan, karenin $D_4$ grubudur.
:::

::: corollary cor:prim-solvable (Çözülebilir ilkel gruplar) {lean="none: not in Mathlib"}
Çözülebilir ve ilkel bir permütasyon grubunun derecesi bir asalın kuvvetidir.
:::

::: proof
$N$, çözülebilir ve ilkel $G$ grubunun minimal normal bir alt grubu olsun. @thm:prim-minimal-normal gereğince $N$, birbirine izomorf basit grupların çarpımıdır. Bunlar $G$'nin alt gruplarıdır, bu yüzden çözülebilirdirler (@thm:solv-closure) ve çözülebilir basit bir grubun mertebesi asaldır (@lem:solv-simple). Demek ki $N$ değişmelidir ve @thm:prim-affine $|X| = p^n$ verir.
:::

Bu olguyu Galois buldu. Onun diliyle: bir denklem köklerle çözülebiliyorsa ve grubu ilkelse derecesi bir asal kuvvetidir. Örneğin $S_4$, $\{1, 2, 3, 4\}$'ün 6 nokta çifti üzerinde geçişli olarak etki eder. $S_4$ çözülebilirdir ve 6 bir asal kuvveti değildir. Demek ki etki ilkel olamaz.

::: check chk:prim-minimal-normal
1. $D_6$'nın minimal normal alt gruplarını ve kaidesini bulun. $D_6$'nın sadık ve ilkel bir etkisi var mıdır?
2. $T$, değişmeli olmayan basit bir grup olsun. $T \times T \times T$'nin kaç normal alt grubu vardır?
3. @thm:prim-two-minimal teoreminin üç durumundan hangisi, beş nokta üzerindeki $S_5$ için, üç nokta üzerindeki $S_3$ için ve yine ilkel olduğu on çift üzerindeki $S_5$ için geçerlidir?
:::
