---
title: "Çekirdekler ve normal alt gruplar"
source: content/A8-representations-of-finite-groups/04-character-tables/03-ctab-kernels.md
source_hash: "52eb4f73"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir karakterin çekirdeği

Bir $\rho$ temsilinin bir $\ker\rho$ çekirdeği vardır; bu, $G$'nin bir normal alt grubudur. Karakter bu çekirdeği matrisler olmadan bulur.

::: definition def:ctab-kernel (Bir karakterin çekirdeği)
$G$'nin bir $\chi$ karakteri verilsin. $\ker\chi = \{g \in G : \chi(g) = \chi(1)\}$ kümesine **karakterin çekirdeği** (kernel of a character) denir. Çekirdeği $\{1\}$ olan bir karakter sadıktır.
:::

::: lean def:ctab-kernel
:::

::: proposition prop:ctab-kernel (Çekirdek satırdan okunur)
$\chi$, bir $\rho$ temsilinin karakteri olsun.

1. $\ker\chi = \ker\rho$ olur. Özel olarak $\ker\chi$ bir normal alt gruptur ve sınıfların bir birleşimidir.
2. $\chi_i$ indirgenemez karakterleri ve $a_i > 0$ tam sayılarıyla $\chi = \sum_i a_i\chi_i$ ise $\ker\chi = \bigcap_i \ker\chi_i$ olur.
:::

::: proof
1. $\rho(g) = I$ ise $\chi(g) = \operatorname{tr} I = \chi(1)$'dir. Tersine, $\chi(g) = \chi(1)$ olsun. O zaman $|\chi(g)| = \chi(1)$'dir, dolayısıyla @prop:chor-basic önermesinin 4. maddesi gereğince bir $c$ skaleri için $\rho(g) = cI$ olur. İz almak $c\chi(1) = \chi(1)$ verir, dolayısıyla $c = 1$ ve $\rho(g) = I$'dır. Bu madde aynı zamanda @exr:chor-kernel alıştırmasıdır.
2. Maschke teoremi gereğince $\rho$, her $i$ için, karakteri $\chi_i$ olan bir $\rho_i$ temsilinin $a_i$ kopyasının direkt toplamına denktir. Blok köşegen bir matris ancak ve ancak her bloğu $I$ ise $I$'dır. Demek ki $\ker\rho = \bigcap_i \ker\rho_i$ olur ve 1. madde bunu iddiaya dönüştürür.
:::

::: lean prop:ctab-kernel
:::

$\chi$'nin tablodaki satırı, $\chi$'nin $\chi(1)$ değerini aldığı sınıfları gösterir. Bunların birleşimi $\ker\chi$, büyüklüklerinin toplamı $|\ker\chi|$'dir. $S_4$ için $\chi_2 = 2, 0, 2, -1, 0$ satırı $1$'in ve $(1\ 2)(3\ 4)$'ün sınıflarında $2$ değerini alır. Demek ki $\ker\chi_2$'nin $1 + 3 = 4$ elemanı vardır. Bu, $V_4$ Klein dörtlü grubudur.

## Yükseltilmiş karakterler

$N$, $G$'nin bir normal alt grubu ve $\pi: G \to G/N$ bölüm dönüşümü olsun. $G/N$'nin bir $\sigma$ temsili, $G$'nin $\sigma \circ \pi$ temsilini verir.

::: definition def:ctab-lift (Bir karakterin yükseltmesi)
Bir **karakterin yükseltmesi** (lift of a character) şöyle tanımlanır: $G/N$'nin bir $\psi$ karakterinin $G$'ye yükseltmesi, $\tilde{\chi}(g) = \psi(gN)$ olan $\tilde{\chi} = \psi \circ \pi$ karakteridir.
:::

::: lean def:ctab-lift
:::

::: proposition prop:ctab-lift (Yükseltme birebir örten bir dönüşümdür) {lean="none: the proof needs that a representation of G/N is irreducible exactly when its lift to G is, which is left to a later pass"}
$\psi \mapsto \psi \circ \pi$ dönüşümü, $\operatorname{Irr}(G/N)$'den, $N \subseteq \ker\chi$ olan $\chi \in \operatorname{Irr}(G)$ karakterlerinin kümesi üzerine birebir örten bir dönüşümdür. Dereceleri korur.
:::

::: proof
$G/N$'nin $\psi, \psi'$ sınıf fonksiyonları için, $N$'nin her yan kümesinin $|N|$ elemanı vardır, dolayısıyla
$$ \langle \psi \circ \pi, \psi' \circ \pi \rangle_G = \frac{1}{|G|}\sum_{g \in G}\psi(gN)\overline{\psi'(gN)} = \frac{|N|}{|G|}\sum_{gN \in G/N}\psi(gN)\overline{\psi'(gN)} = \langle \psi, \psi' \rangle_{G/N} . $$
Demek ki $G/N$'nin indirgenemez karakterlerinin yükseltmeleri ortonormaldir. @thm:chor-irreducibility gereğince indirgenemezdirler ve birbirinden farklıdırlar. Bir yükseltme $N$ üzerinde $\psi(N) = \psi(1)$ değerini alır, dolayısıyla çekirdeği $N$'yi içerir. Tersine, $\chi \in \operatorname{Irr}(G)$, $N \subseteq \ker\chi = \ker\rho$ olmak üzere $\rho$ temsilinin karakteri olsun. O zaman $\sigma(gN) = \rho(g)$ iyi tanımlıdır ve $G/N$'nin, $\sigma \circ \pi = \rho$ olan bir temsilidir. Karakteri $\psi$'nin yükseltmesi $\chi$'dir ve $\langle \psi, \psi \rangle = \langle \chi, \chi \rangle = 1$'dir, dolayısıyla $\psi$ indirgenemezdir.
:::

Demek ki $G/N$'nin tablosu $G$'nin tablosunun içinde durur. Satırları, çekirdeği $N$'yi içeren satırlardır. $G$'nin iki sınıfı ancak ve ancak bu satırlar onların üzerinde aynı değerleri alıyorsa $G/N$'nin aynı sınıfında bulunur, çünkü $G/N$'nin farklı sınıflarının sütunları farklıdır (Kısım 4.2). @exr:rgal-lift-s4, $S_3$'ün düzlemini $S_4$'e yükseltmişti ve bu yükseltme $\chi_2$'dir.

## Tablodan normal alt gruplar

::: theorem thm:ctab-normal-subgroups (Tablodan normal alt gruplar) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
$G$'nin normal alt grupları tam olarak, $S \subseteq \operatorname{Irr}(G)$ alt kümeleri için $\bigcap_{\chi \in S}\ker\chi$ kesişimleridir; boş kesişim $G$'ye eşit alınır.
:::

::: proof
Her $\ker\chi$ normaldir ve normal alt grupların bir kesişimi normaldir. Tersine, $N$ normal olsun. $G/N$'nin düzenli temsili sadıktır, çünkü $gN = N$ olmadıkça $gN$, $N$'nin taban vektörünü yerinden oynatır. Bunun $G$'ye yükseltmesinin çekirdeği $N$'dir. Maschke teoremi gereğince bu yükseltmenin karakteri, $G$'nin indirgenemez karakterlerinin pozitif katsayılı bir toplamıdır. @prop:ctab-kernel gereğince $N$, bunların çekirdeklerinin kesişimidir.
:::

Tablo her çekirdeği sınıfların bir birleşimi olarak verir, böylece her normal alt grubu ve mertebesini de verir. Hangi normal alt grupların hangilerini içerdiğini de verir. @fig:ctab-kernels bunu $S_4$ için yapar.

::: figure fig:ctab-kernels {fig=a8-ctab-kernels width=0.95}
$S_4$'ün tablodan normal alt grupları. Her karakterden çekirdeğine bir ok gider: $1$'den $S_4$'e, $\operatorname{sgn}$'den $A_4$'e, $\chi_2$'den $V_4$'e, sadık olan $\chi_3$ ve $\chi_3'$ karakterlerinden $1$'e. Kesişimler yeni bir şey vermez; bu yüzden bütün normal alt gruplar $1 \subset V_4 \subset A_4 \subset S_4$'tür ve mertebeleri $1, 4, 12, 24$'tür.
:::

::: corollary cor:ctab-simple (Tablodan basitlik) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
Bir $G \ne 1$ grubu ancak ve ancak $1$ dışındaki her indirgenemez karakteri sadık ise, yani her $\chi \ne 1$ ve her $g \ne 1$ için $\chi(g) \ne \chi(1)$ ise basittir.
:::

::: proof
Her $\chi \ne 1$ sadık ise çekirdeklerin her kesişimi $1$ ya da $G$'dir ve @thm:ctab-normal-subgroups yalnızca bu iki normal alt grubu bırakır. Bir $\chi \ne 1$ için $\ker\chi \ne 1$ ise $\ker\chi$, $1$'den farklı bir normal alt gruptur. $G$ de değildir, çünkü $\chi \ne 1$ ve $\langle \chi, 1 \rangle = 0$'dır.
:::

## Merkez ve komütatör alt grubu

Tablodan iki alt grup daha okunur. Birincisi sütunları kullanır.

::: proposition prop:ctab-centre (Tablodan merkez) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
Bir $g$ elemanı ancak ve ancak her $\chi \in \operatorname{Irr}(G)$ için $|\chi(g)| = \chi(1)$ ise $Z(G)$ içindedir.
:::

::: proof
@prop:chor-basic önermesinin 4. maddesi gereğince her $\chi$ için $|\chi(g)|^2 \le \chi(1)^2$ olur. $\chi$ üzerinden toplayalım ve iki taraf için @thm:ctab-column-orthogonality teoremini kullanalım:
$$ |C_G(g)| = \sum_\chi |\chi(g)|^2 \le \sum_\chi \chi(1)^2 = |G| . $$
Eşitlik ancak ve ancak her $\chi$ için $|\chi(g)| = \chi(1)$ ise geçerlidir. Eşitlik ayrıca ancak ve ancak $C_G(g) = G$, yani $g \in Z(G)$ ise geçerlidir.
:::

Merkez aynı zamanda büyüklüğü $1$ olan sınıfların birleşimidir ve sınıf büyüklükleri sütunlardan gelir. Önerme daha fazlasını söyler: $g$ merkezî ise her indirgenemez $\rho$ için $\rho(g)$ bir skalerdir; bu, @cor:rgal-center-scalar sonucudur.

::: proposition prop:ctab-derived (Tablodan komütatör alt grubu) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
Komütatör alt grubu $G' = \bigcap_{\chi(1) = 1}\ker\chi$, yani doğrusal karakterler üzerinden kesişimdir. $|G : G'|$ indeksi, doğrusal karakterlerin sayısıdır.
:::

::: proof
@prop:rgal-linear-abelianization gereğince her doğrusal karakterin çekirdeği $G'$'yü içerir ve yükseltme, $G/G'$'nün doğrusal karakterlerinden $G$'ninkilere birebir örten bir dönüşümdür. $G/G'$ grubu değişmelidir, bu yüzden @thm:rgal-abelian-degree-one gereğince bütün indirgenemez karakterleri doğrusaldır ve @cor:chor-sum-squares gereğince bunların sayısı $|G/G'|$'dür. Bu, sayımı ispatlar. $G/G'$ grubu ve onun $1$ normal alt grubu için @thm:ctab-normal-subgroups gereğince $G/G'$'nün $\psi$ karakterlerinin çekirdeklerinin kesişimi $1$'dir (hepsinin kesişimi $1$'dir). $\chi = \psi \circ \pi$ ise $\ker\chi = \pi^{-1}(\ker\psi)$ olur. Demek ki $G$'nin doğrusal karakterlerinin çekirdeklerinin kesişimi $\pi^{-1}(1) = G'$'dür.
:::

$S_4$ için doğrusal karakterler $1$ ve $\operatorname{sgn}$'dir, dolayısıyla $S_4' = A_4$ ve $|S_4 : S_4'| = 2$ olur. $\chi_3$ satırında yalnızca $g = 1$'de $|\chi_3(g)| = 3$'tür, dolayısıyla $Z(S_4) = 1$'dir.

::: check chk:ctab-kernels
1. $S_4$'te $\operatorname{sgn} \cdot \chi_2$'nin çekirdeğini tablodan okuyun.
2. $S_4$ tablosunun hangi satırları $S_4/V_4 \cong S_3$'ten yükseltmelerdir?
3. Sadık indirgenemez bir karakteri olan bir grubun merkezinin devirli olduğunu gösterin.
:::
