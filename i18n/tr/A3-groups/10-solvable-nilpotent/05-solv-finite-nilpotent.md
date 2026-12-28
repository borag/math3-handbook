---
title: Sonlu nilpotent gruplar
source: content/A3-groups/10-solvable-nilpotent/05-solv-finite-nilpotent.md
source_hash: "dfce58a7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$G = Q_8 \times (\mathbb{Z}/3)^2$ grubunu alın. Mertebesi $72 = 8 \cdot 9$'dur. Mertebesi 2'nin bir kuvveti olan elemanları $(q, 0)$ biçimindeki sekiz ikilidir. Mertebesi 3'ün bir kuvveti olan elemanları ise $(1, v)$ biçimindeki dokuz ikilidir. Bu yüzden her Sylow alt grubu tektir ve dolayısıyla normaldir. @fig:solv-sylow-product içindeki ızgaranın gösterdiği gibi, her eleman bunların her birinden alınan birer elemanın çarpımıdır. İki çarpan da nilpotenttir ve $G$ de nilpotenttir. Bu kısım, sonlu nilpotent grupların tam olarak bu biçimde kurulan gruplar olduğunu ispatlar.

::: figure fig:solv-sylow-product {fig=a3-solv-sylow-product width=0.85}
$Q_8 \times (\mathbb{Z}/3)^2$ grubunun 72 elemanı, 8 satırlı ve 9 sütunlu bir ızgarada. Gölgeli sütun Sylow 2-alt grubu $P_2 = Q_8 \times \{0\}$, gölgeli satır ise Sylow 3-alt grubu $P_3$'tür. Her eleman, kendi satırındaki gölgeli elemanla kendi sütunundaki gölgeli elemanın çarpımıdır.
:::

## Normalleyenler büyür

Bir değişmeli grupta her alt grup normaldir, bu yüzden normalleyeni grubun tamamıdır. Nilpotent gruplar bunun zayıf bir biçimini korur.

::: proposition prop:solv-normalizers-grow (Normalleyenler büyür)
$G$ nilpotent bir grup olsun ve $H$, $G$'nin $H \neq G$ olan bir alt grubu olsun. O zaman $H \subsetneq N_G(H)$ olur.
:::

::: proof
$Z_0 \subseteq Z_1 \subseteq \dots \subseteq Z_c = G$ üst merkezî seri olsun. $Z_0 = \{e\} \subseteq H$ ve $Z_c = G \not\subseteq H$ olduğundan, $Z_i \subseteq H$ olacak şekilde en büyük bir $i < c$ vardır. $x \notin H$ olacak şekilde $x \in Z_{i+1}$ seçin. Her $h \in H$ için $[x, h] \in Z_i \subseteq H$ olur, dolayısıyla $x h x^{-1} = [x, h] \, h \in H$ bulunur. Böylece $x$, $H$'yi normalleştirir (@def:act-centralizer). Yani $x \in N_G(H)$ ama $x \notin H$.
:::

::: lean prop:solv-normalizers-grow
:::

## Bir nilpotent grubun Sylow alt grupları

::: theorem thm:solv-finite-nilpotent (Sonlu nilpotent gruplar)
$G$ sonlu bir grup olsun ve $p_1, \dots, p_k$, $|G|$'yi bölen farklı asallar olsun. Aşağıdakiler denktir.

1. $G$ nilpotenttir.
2. $H \neq G$ olan her alt grup için $H \subsetneq N_G(H)$ olur.
3. $G$'nin her Sylow alt grubu normaldir.
4. $G$, $P_1 \times \dots \times P_k$ grubuna izomorftur. Burada $P_j$, $G$'nin bir Sylow $p_j$-alt grubudur.
:::

::: proof
*1'den 2'ye.* Bu, @prop:solv-normalizers-grow önermesidir.

*2'den 3'e.* $P$ bir Sylow alt grubu ve $N = N_G(P)$ olsun. @prop:syl-normalizer-self gereğince $N_G(N) = N$ olur. 2. koşula göre $N$ has alt grup olamaz, bu yüzden $N = G$ olur ve $P$, $G$'de normaldir.

*3'ten 4'e.* Her $P_j$ normaldir, dolayısıyla tek Sylow $p_j$-alt grubudur (@cor:syl-normal-iff-unique). $M_j = P_1 P_2 \cdots P_j$ olsun. $j$ üzerinden tümevarımla, $M_j$'nin mertebesi $|P_1| \cdots |P_j|$ olan bir normal alt grup olduğunu ve $M_j \cong P_1 \times \dots \times P_j$ olduğunu gösteririz. $j = 1$ için bu açıktır. $j > 1$ olsun. $M_{j-1}$'in mertebesi $p_j$ ile aralarında asaldır, bu yüzden Lagrange teoremi gereğince $M_{j-1} \cap P_j = \{e\}$ olur. İkisi de normaldir, dolayısıyla $M_j = M_{j-1} P_j$, $M_{j-1}$ ile $P_j$'nin iç direkt çarpımıdır (@def:sdp-internal-direct) ve @thm:sdp-internal-direct gereğince $M_j \cong M_{j-1} \times P_j$ olur. $M_j$, normal alt grupların çarpımı olarak normaldir. $j = k$ için $M_k$'nin mertebesi $|G|$'dir, yani $M_k = G$ olur.

*4'ten 1'e.* Her $P_j$, @prop:solv-p-group-nilpotent gereğince nilpotenttir. Geriye, nilpotent grupların $H \times K$ direkt çarpımının nilpotent olduğunu göstermek kalır. $H \times K$ içindeki komütatörler her koordinatta ayrı hesaplanır: $[(h, k), (h', k')] = ([h, h'], [k, k'])$. $i$ üzerinden tümevarımla bu, $\gamma_i(H \times K) \subseteq \gamma_i(H) \times \gamma_i(K)$ verir. $\gamma_{c+1}(H)$ ve $\gamma_{c+1}(K)$ aşikâr ise $\gamma_{c+1}(H \times K)$ de aşikârdır.
:::

::: lean thm:solv-finite-nilpotent
:::

::: corollary cor:solv-coprime-commute (Aralarında asal mertebeli elemanlar)
Sonlu bir nilpotent grupta mertebeleri aralarında asal olan iki eleman birbiriyle değişmelidir.
:::

::: proof
@thm:solv-finite-nilpotent teoremindeki gibi $G = P_1 \times \dots \times P_k$ yazın. $x$'in mertebesi $m$ olsun. $x$'in $P_j$ içindeki koordinatının mertebesi $m$'yi böler ve $p_j$'nin bir kuvvetidir, bu yüzden $p_j$, $m$'yi bölmedikçe o koordinat $e$'dir. $y$'nin mertebesi $m$ ile aralarında asal ise, $x$ ve $y$'nin $e$'den farklı olduğu koordinatlar farklı çarpanlarda bulunur. Farklı çarpanların elemanları birbiriyle değişmelidir, dolayısıyla $xy = yx$ olur.
:::

::: lean cor:solv-coprime-commute
:::

Teorem hızlı bir test verir. $S_3$ içinde üç Sylow 2-alt grubu vardır, bu yüzden $S_3$ nilpotent değildir. Mertebesi 12 olan $D_6$ içinde, $j = 0, 1, 2$ için $\{e, r^3, r^j s, r^{j+3} s\}$ alt grupları üç farklı Sylow 2-alt grubudur. Bu yüzden $D_6$ nilpotent değildir. Bunu @ex:solv-dihedral içinde de bulmuştuk. $A_4$ içinde mertebesi 2 olan $(1\ 2)(3\ 4)$ elemanı ile mertebesi 3 olan $(1\ 2\ 3)$ elemanı birbiriyle değişmeli değildir, bu yüzden $A_4$ de nilpotent değildir. Bu bölümde karşılaştığımız dört grup sınıfı, @fig:solv-nested-classes ile gösterildiği gibi iç içedir.

::: figure fig:solv-nested-classes {fig=a3-solv-nested-classes width=0.85}
Her biri bir sonrakinin içinde olan dört sonlu grup sınıfı: değişmeli, nilpotent, çözülebilir, bütün sonlu gruplar. $\mathbb{Z}/6$ grubu değişmelidir, $Q_8$ nilpotenttir ve değişmeli değildir, $S_3$ çözülebilirdir ve nilpotent değildir, $A_5$ ise çözülebilir değildir.
:::

::: check chk:solv-finite-nilpotent
1. $\mathbb{Z}/4 \times S_3$ nilpotent midir? Sylow alt gruplarını kullanın.
2. Mertebesi 45 olan sonlu bir nilpotent grubun değişmeli olduğunu gösterin.
3. $S_4$ içinde mertebeleri aralarında asal olan ve birbiriyle değişmeli olmayan iki eleman bulun.
:::
