---
title: Sunumlar
source: content/A3-groups/11-free-groups/03-pres-presentations.md
source_hash: "0d1da98a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$D_4$ içinde $r$ dönmesi ve $s$ yansıması $r^4 = e$, $s^2 = e$ ve $(sr)^2 = e$ eşitliklerini sağlar. Cayley çizgesinde bu kuralların her biri kapalı bir yürüyüştür. Herhangi bir köşeden $r r r r$ okuyan yürüyüş bir kareyi bir kez dolanır, $s r s r$ okuyan yürüyüş ise @fig:pres-dihedral-relations içindeki gibi bir dörtgeni dolanır. Bu üç kuralın $D_4$ hakkında her şeyi söylediğini göstereceğiz: bütün öbür kurallar bunlardan çıkar.

::: figure fig:pres-dihedral-relations {fig=a3-pres-dihedral-relations width=0.55}
$D_4$ grubunun $r$ (oklar) ve $s$ (kesikli) için Cayley çizgesi. Gölgeli kare, $e$ noktasından başlayan $r^4$ kapalı yürüyüşüdür. $e$, $s$, $r^3 s$ ve $r^3$ köşelerinden geçen gölgeli dörtgen ise $(sr)^2$ kapalı yürüyüşüdür. $s^2 = e$ kuralı, kesikli bir çizgi boyunca gidip geri dönen yürüyüştür.
:::

## Normal kapanışlar

$G$, $T$ ile üretilen bir grup olsun ve $\varphi : F(T) \to G$, @prop:pres-every-group içindeki homomorfizma olsun. $\varphi(w) = e$ olan bir $w$ kelimesi, $G$ içinde geçerli olan bir kuraldır. Bu kelimeler çekirdeği, yani bir normal alt grubu oluşturur. Çekirdeği birkaç elemanıyla anlatmak için, bu elemanları içeren en küçük normal alt gruba ihtiyacımız var.

::: definition def:pres-normal-closure (Normal kapanış)
$R$, bir $F$ grubunun alt kümesi olsun. $R$ kümesinin $F$ içindeki **normal kapanış**ı (normal closure), $g \in F$ ve $r \in R$ için bütün $g r g^{-1}$ eşleniklerinin ürettiği alt gruptur. Bunu $\langle\langle R \rangle\rangle$ ile yazarız.
:::

::: lean def:pres-normal-closure
:::

::: proposition prop:pres-normal-closure (En küçük normal alt grup)
$\langle\langle R \rangle\rangle$, $F$ grubunun $R$ kümesini içeren bir normal alt grubudur ve $F$ grubunun $R$ kümesini içeren her normal alt grubunun içinde yer alır.
:::

::: proof
$\langle\langle R \rangle\rangle$ grubunun bir elemanı, $c_i = g_i r_i^{\pm 1} g_i^{-1}$ eşleniklerinin $c_1 \cdots c_m$ çarpımıdır. $h \in F$ için $h c_1 \cdots c_m h^{-1}$ elemanı $(h c_1 h^{-1}) \cdots (h c_m h^{-1})$ çarpımına eşittir ve her $h c_i h^{-1} = (h g_i) r_i^{\pm 1} (h g_i)^{-1}$ yine bir eşleniktir. Demek ki $\langle\langle R \rangle\rangle$ normaldir. Her $r = e r e^{-1}$ elemanını içerir. $R$ kümesini içeren bir $N$ normal alt grubu her $g r g^{-1}$ elemanını içerir, dolayısıyla bunların ürettiği alt grubu da içerir.
:::

::: lean prop:pres-normal-closure
:::

## Sunumlar

::: definition def:pres-presentation (Sunum)
$S$ bir küme ve $R$, $F(S)$ grubunun bir alt kümesi olsun. $\langle S \mid R \rangle$ **sunum**uyla (presentation) verilen grup şu bölüm grubudur:
$$ \langle S \mid R \rangle = F(S) / \langle\langle R \rangle\rangle . $$
$G \cong \langle S \mid R \rangle$ olduğunda $G$ grubunun sunumu $\langle S \mid R \rangle$'dir. $S$ ve $R$ sonlu ise sunum sonludur.
:::

::: lean def:pres-presentation
:::

::: definition def:pres-relator (Bağıntı sözcükleri ve bağıntılar)
$\langle S \mid R \rangle$ sunumunda $R$ kümesinin elemanlarına **bağıntı sözcüğü** (relator) denir. İki kelime arasındaki $u = v$ bağıntısı, $u v^{-1}$ bağıntı sözcüğü anlamına gelir. Hangisi daha kısaysa sunumu bağıntılarla ya da bağıntı sözcükleriyle yazarız.
:::

::: lean def:pres-relator
:::

Yani $\langle r, s \mid r^4, s^2, (sr)^2 \rangle$ ile $\langle r, s \mid r^4 = s^2 = e, srs = r^{-1} \rangle$ aynı sunumdur, çünkü $srsr = e$ ve $srs = r^{-1}$ aynı şeyi söyler. $s \in S$ elemanlarının $\langle S \mid R \rangle$ içindeki görüntülerini aynı harflerle yazarız. $\langle S \mid R \rangle$ içinde her bağıntı sözcüğü $e$'ye eşittir ve bir kelime ancak ve ancak $F(S)$ içinde bağıntı sözcüklerinin ve terslerinin eşleniklerinin çarpımıysa $e$'ye eşittir.

*Örnekler.* $F_1 \cong \mathbb{Z}$ değişmeli olduğundan ve $a^n$ elemanının normal kapanışı $n\mathbb{Z}$ alt grubu olduğundan $\langle a \mid a^n \rangle = F_1 / \langle a^n \rangle \cong \mathbb{Z}/n$ olur. Serbest grup, bağıntı sözcüğü olmayan $F(S) = \langle S \mid \ \rangle$ grubudur.

## Von Dyck teoremi

Sıradaki teorem, sunumla verilen bir grubu başka bir gruba nasıl göndereceğinizi söyler: üreteçleri istediğiniz yere gönderin, yeter ki her bağıntı sözcüğü $e$ elemanına gitsin.

::: theorem thm:pres-dyck (Von Dyck teoremi)
$P = \langle S \mid R \rangle$ olsun, $G$ bir grup olsun ve $f : S \to G$ bir fonksiyon olsun. $\varphi : F(S) \to G$, $\varphi(s) = f(s)$ olan homomorfizma olsun. Her $r \in R$ için $\varphi(r) = e$ ise, öyle tek bir $\bar\varphi : P \to G$ homomorfizması vardır ki her $s \in S$ için $\bar\varphi(s) = f(s)$ olur. $f(S)$, $G$ grubunu üretiyorsa $\bar\varphi$ örtendir ve $|P| \geq |G|$ olur.
:::

::: proof
$\varphi$ dönüşümünün çekirdeği $R$ kümesini içeren bir normal alt gruptur, bu yüzden @prop:pres-normal-closure gereğince $\langle\langle R \rangle\rangle$ grubunu içerir. @prop:hom-universal gereğince $\varphi$, tek bir $\bar\varphi : P \to G$ homomorfizması üzerinden çarpanlara ayrılır. $\bar\varphi$ dönüşümünün görüntüsü, $\varphi$ dönüşümünün görüntüsüdür, yani $f(S)$ ile üretilen alt gruptur.
:::

::: lean thm:pres-dyck
:::

Bir $G$ grubunun $\langle S \mid R \rangle$ sunumuna sahip olduğunu göstermek için genellikle iki şey yaparsınız. Önce $G$ grubunun üreteçlerinin bağıntı sözcüklerini sağladığını kontrol edersiniz. Böylece von Dyck, $P \to G$ örten dönüşümünü verir ve $|P| \geq |G|$ olur. Sonra bağıntı sözcüklerini kullanarak $P$ grubunun her elemanının $|G|$ biçimden birine sahip olduğunu gösterirsiniz. Böylece $|P| \leq |G|$ olur. Sonlu $G$ için örten dönüşüm bu durumda birebir örtendir.

::: proposition prop:pres-dihedral (Dihedral grubun bir sunumu) {lean="none: Lean shows only that the group with this presentation maps onto D_n. That this map is an isomorphism is not proved"}
$n \geq 3$ için
$$ D_n \cong \langle r, s \mid r^n, s^2, (sr)^2 \rangle . $$ {#eq:pres-dihedral}
:::

::: proof
$P$ sunumla verilen grup olsun ve $r$ ile $s$ elemanlarının $P$ içindeki görüntülerini $\rho$ ve $\sigma$ ile yazalım. $D_n$ içinde $r$ dönmesi ve bir $s$ yansıması $r^n = s^2 = e$ ve $srs = r^{-1}$ eşitliklerini sağlar (@prop:grp-dihedral-relations), dolayısıyla $(sr)^2 = (srs) r = e$ olur. @thm:pres-dyck gereğince örten bir $P \to D_n$ homomorfizması vardır ve $|P| \geq 2n$ olur.

$P$ içinde $\sigma^{-1} = \sigma$ ve $\rho^{-1} = \rho^{n-1}$ eşitlikleri vardır. $(\sigma\rho)^2 = e$ eşitliği $\sigma \rho \sigma = \rho^{-1}$ verir, yani $\sigma \rho = \rho^{-1} \sigma$ olur. $X = \{\rho^i \sigma^j : 0 \leq i < n,\ 0 \leq j \leq 1\}$ olsun. $X$ kümesi $e$ elemanını içerir. $\rho$ ile sağdan çarpmaya göre kapalıdır, çünkü $\rho^i \rho = \rho^{i+1}$ ve $\rho^i \sigma \rho = \rho^{i-1} \sigma$ olur; üsler $n$ modülünde alınır. $\sigma$ ile sağdan çarpmaya göre de kapalıdır. $\rho^{-1}$ ve $\sigma^{-1}$ elemanları $\rho$ ile $\sigma$ elemanlarının çarpımı olduğundan, üreteçlerdeki her kelime $X$ kümesindedir. Böylece $P = X$ ve $|P| \leq 2n$ olur.
:::

$n = 4$ için bu, @fig:pres-dihedral-relations ile gösterilen iddiadır. İki yansımayı üreteç alan ikinci bir sunum $D_n \cong \langle a, b \mid a^2, b^2, (ab)^n \rangle$ sunumudur (@exr:pres-two-reflections).

## Izgara ve bölüm grupları

$\mathbb{Z}^2$ grubu, değişmeli olan $(1, 0)$ ve $(0, 1)$ elemanlarıyla üretilir. Cayley çizgesinde $a b a^{-1} b^{-1}$ okuyan yürüyüş, @fig:pres-z2-cells içindeki gibi ızgaranın bir karesini dolanır.

::: figure fig:pres-z2-cells {fig=a3-pres-z2-cells width=0.7}
$\mathbb{Z}^2$ grubunun $a = (1, 0)$ (yatay oklar) ve $b = (0, 1)$ (düşey oklar) için Cayley çizgesi. $(i, j)$ köşesi $a^i b^j$ elemanıdır. Her karenin sınırı, $e$ noktasındaki gölgeli karede olduğu gibi $a b a^{-1} b^{-1}$ okur.
:::

::: proposition prop:pres-z2 (Izgaranın bir sunumu)
$\mathbb{Z}^2 \cong \langle a, b \mid a b a^{-1} b^{-1} \rangle$.
:::

::: proof
$P$ sunumla verilen grup olsun. $(1, 0)$ ve $(0, 1)$ değişmeli olduğundan von Dyck, $a \mapsto (1, 0)$ ve $b \mapsto (0, 1)$ olan örten bir $\bar\varphi : P \to \mathbb{Z}^2$ homomorfizması verir. $P$ içinde üreteçler değişmelidir, bu yüzden her eleman $i, j \in \mathbb{Z}$ için $a^i b^j$ biçiminde yazılabilir. O zaman $\bar\varphi(a^i b^j) = (i, j)$ olur ve $\bar\varphi$ birebirdir.
:::

::: lean prop:pres-z2
:::

Bağıntı sözcükleri eklemek bölüm grupları verir. $\langle a, b \mid a^3, b^3, a b a^{-1} b^{-1} \rangle$ grubu, $(3, 0)$ ve $(0, 3)$ elemanları aşikâr yapılmış $\mathbb{Z}^2$ grubudur, yani $\mathbb{Z}/3 \times \mathbb{Z}/3$ grubudur. Cayley çizgesi katlanmış ızgaradır: $(i, j)$ köşesi $(i \bmod 3, j \bmod 3)$ olur, @fig:pres-cayley-quotient içindeki gibi. $a^3$ okuyan bir yürüyüş katlanmayı bir kez dolanır.

::: figure fig:pres-cayley-quotient {fig=a3-pres-cayley-quotient width=0.95}
(a) Her köşesi, 3 modülünde koordinatlarıyla etiketlenmiş $\mathbb{Z}^2$ ızgarası. Gölgeli blok her etiketten bir köşe içerir. (b) $a = (1, 0)$ ve $b = (0, 1)$ için $\mathbb{Z}/3 \times \mathbb{Z}/3$ grubunun Cayley çizgesi. Bloğun sağından çıkan kesikli oklar solundan geri gelir, üstünden çıkanlar altından geri gelir.
:::

## Kuaterniyon grubu ve bir sürpriz

Kuaterniyon grubunun sunumu şudur:
$$ Q_8 \cong \langle i, j \mid i^4, \ i^2 = j^2, \ j i j^{-1} = i^{-1} \rangle , $$
Bunu @exr:pres-quaternion alıştırmasında yukarıdaki yöntemle ispatlarsınız. Biçimler, $0 \leq m < 4$ ve $0 \leq n < 2$ için $i^m j^n$ elemanlarıdır.

Bir sunum grubunu iyi gizleyebilir. Şunu alın:
$$ P = \langle a, b \mid a b a^{-1} = b^2, \ b a b^{-1} = a^2 \rangle . $$
Bağıntılarda aşikâr görünen bir şey yoktur, ama $P = \{e\}$ olur. Bağıntılar $ab = b^2 a$ ve $ba = a^2 b$ der. Buradan şu çıkar:
$$ ab = b (ba) = b a^2 b = (ba)(ab) = a^2 b a b . $$
Soldan $a$ ve sağdan $b$ sadeleştirin: $e = a b a$, yani $ba = a^{-1}$ olur. O zaman $a^{-1} = ba = a^2 b$ eşitliği $b = a^{-3}$ verir ve $e = a b a = a \cdot a^{-3} \cdot a = a^{-1}$ olur. Yani $a = e$ ve sonra $b = a^{-3} = e$ olur. Bir sunumun aşikâr grubu verip vermediğine karar vermek genel olarak zordur ve @sec:pres-word-problem buna geri döner.

::: check chk:pres-presentations
1. $\langle a \mid a^4, a^6 \rangle$ grubu neden mertebesi 2 olan devirli bir gruptur?
2. $\langle r, s \mid r^n, s^2, (sr)^2 \rangle$ grubundan $\mathbb{Z}/2$ grubuna örten bir homomorfizma bulun. $n$ çiftken $\mathbb{Z}/2 \times \mathbb{Z}/2$ grubuna örten bir homomorfizma da bulun.
3. $\langle a, b \mid a b a^{-1} b^{-1} \rangle$ grubundan, değişmeli iki elemanla üretilen her gruba örten bir homomorfizma olduğunu gösterin.
:::
