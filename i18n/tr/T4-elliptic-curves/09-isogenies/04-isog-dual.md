---
title: Dual izojeni
source: content/T4-elliptic-curves/09-isogenies/04-isog-dual.md
source_hash: "6bb136cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 4'teki 2-izojeninin, $\psi\phi = [2]$ eşitliğini sağlayan bir eşi $\psi$ vardı. Her izojeninin böyle bir eşi vardır.

## Ayrılabilir bir izojeni üzerinden çarpanlama

::: lemma lem:isog-factor (Bir izojeniyi çarpanlama)
$\phi : E \to E'$ ayrılabilir bir izojeni ve $\psi : E \to E''$, $\ker \phi \subseteq \ker \psi$ olan bir izojeni olsun. O zaman $\psi = \lambda\phi$ olacak şekilde tek bir $\lambda : E' \to E''$ izojenisi vardır.
:::

::: proof
$m = \deg \phi$ olsun. @thm:isog-kernel-degree gereğince $\#\ker \phi = m$ olur. $T \in \ker \phi$ için $\tau_T(P) = P + T$ ötelemesi rasyonel bir dönüşümdür ve rasyonel tersi $\tau_{-T}$'dir. Bu yüzden $h \mapsto h \circ \tau_T$, $\overline{K}(E)$'nin bir otomorfizmasıdır. $T \neq O$ için bu otomorfizma $x$'i değiştirir, çünkü $x(P + T) = x(P)$ eşitliği her $P$ için $2P = -T$ olmasını gerektirirdi. Böylece bu otomorfizmalar mertebesi $m$ olan bir $H$ grubu oluşturur.

$\phi\tau_T = \phi$ olduğundan $H$ grubu $\phi^*\overline{K}(E')$ cismini sabit tutar. Artin teoremi (@thm:ftgt-artin) gereğince $H$'nin sabit cismi $F$ için $[\overline{K}(E) : F] = m$ olur. $F$, $\phi^*\overline{K}(E')$ cismini içerir. @lem:isog-field-degree gereğince bu cismin indeksi de $m$'dir, dolayısıyla iki cisim eşittir. $\ker \phi \subseteq \ker \psi$ olduğundan $\psi\tau_T = \psi$ olur. Böylece $H$ aynı zamanda $\psi^*\overline{K}(E'')$ cismini de sabit tutar ve $\psi^*\overline{K}(E'') \subseteq \phi^*\overline{K}(E')$ olur.

Demek ki $\phi^*a = \psi^*x$ ve $\phi^*b = \psi^*y$ olacak şekilde $a, b \in \overline{K}(E')$ vardır. $\phi^*$ birebir olduğundan bunlar $E''$ denklemini sağlar. Böylece $\lambda = (a, b)$, $\lambda\phi = \psi$ olan bir rasyonel dönüşümdür. $\psi$ bir izojeni olduğundan $\lambda$ da bir izojenidir. Eğer $\lambda'\phi = \psi$ de doğruysa $(\lambda - \lambda')\phi = 0$ olur ve $\phi$ örten olduğundan $\lambda = \lambda'$ elde edilir.
:::

Aynı çekirdeğe sahip iki ayrılabilir izojeni $\phi_1, \phi_2$ için $\phi_2 = \lambda\phi_1$ ve $\phi_1 = \lambda'\phi_2$ olur. Teklik, $\lambda'\lambda$ ve $\lambda\lambda'$ dönüşümlerini birim dönüşüm yapar. Dolayısıyla Vélu formüllerindeki $E/G$ eğrisi, izomorfizma farkıyla $G$ tarafından belirlenir.

## Dual

::: definition def:isog-dual (Dual izojeni)
$\phi : E \to E'$ derecesi $m$ olan bir izojeni olsun. $\hat{\phi}\phi = [m]$ olan bir $\hat{\phi} : E' \to E$ izojenisine $\phi$ için bir **dual izojeni** (dual isogeny) denir. $0$'ın duali $0$'dır.
:::

::: theorem thm:isog-dual (Dual izojeni)
$\phi : E \to E'$ derecesi $m$ olan bir izojeni olsun.

1. $\phi$'nin tek bir duali $\hat{\phi}$ vardır ve $E'$ üzerinde $\phi\hat{\phi} = [m]$ olur.
2. $\deg \hat{\phi} = m$ ve $\hat{\hat{\phi}} = \phi$.
3. $\psi : E' \to E''$ bir izojeni ise $\widehat{\psi\phi} = \hat{\phi}\hat{\psi}$.
4. $\phi, \psi \in \operatorname{Hom}(E, E')$ için $\widehat{\phi + \psi} = \hat{\phi} + \hat{\psi}$.
5. Her $n$ tam sayısı için $\widehat{[n]} = [n]$.
:::

::: proof
*Teklik.* $\lambda\phi = \lambda'\phi$ ise $(\lambda - \lambda')\phi = 0$ olur. @thm:isog-kernel-degree gereğince $\phi$ örten olduğundan $\lambda = \lambda'$ bulunur.

*Ayrılabilir $\phi$ için varlık.* Bu durumda $\ker \phi$ kümesinin $m$ noktası vardır, dolayısıyla $E[m]$ içinde yer alır. $\psi = [m]$ ile @lem:isog-factor, $\hat{\phi}$'yi verir.

*Alıntıladığımız sonuçlar.* Ayrılamaz $\phi$ için varlığı ve genel durumda 4. maddeyi [@silverman2009, Teorem III.6.1 ve III.6.2] kaynağından alıyoruz. Özetle, ayrılamaz bir izojeni $(x, y) \mapsto (x^p, y^p)$ dönüşümü üzerinden çarpanlanır [@silverman2009, Sonuç II.2.12] ve 4. maddedeki toplam kuralı için bölen sınıf grubu gerekir.

*Geri kalanlar.* 1. madde için $(\phi\hat{\phi})\phi = \phi[m] = [m]\phi$ olur ve $\phi$ örten olduğundan $\phi\hat{\phi} = [m]$ bulunur. 3. madde için $(\hat{\phi}\hat{\psi})(\psi\phi) = \hat{\phi}[\deg \psi]\phi = [\deg \psi \deg \phi]$ olur ve @lem:isog-field-degree gereğince $\deg \psi\phi = \deg \psi \deg \phi$ eşitliği geçerlidir. Teklik 3. maddeyi verir. 5. madde için $[\pm1]$ dönüşümlerinin derecesi 1'dir ve kareleri $[1]$'dir; 4. madde geri kalanını tümevarımla verir. 2. madde aşağıdaki @prop:isog-deg-n önermesinden çıkar. Bu önermenin ispatı yalnızca 1, 3, 4 ve 5. maddeleri kullanır: $\hat{\phi}\phi = [m]$ eşitliğinden $\deg \hat{\phi} \cdot m = m^2$ buluruz, yani $\deg \hat{\phi} = m$ olur. Sonra $\phi\hat{\phi} = [\deg \hat{\phi}]$ eşitliği, $\phi$'nin $\hat{\phi}$'nin duali olduğunu söyler.
:::

Bölüm 4'teki 2-izojeni için @prop:mord-two-isogeny gereğince $\psi\phi = [2]$ olur, dolayısıyla $\psi = \hat{\phi}$ eşitliği geçerlidir. @fig:isog-dual, derecesi 3 olan bir izojeni için örüntüyü gösteriyor.

::: figure fig:isog-dual {fig=t4-isog-dual width=0.8}
Derecesi 3 olan bir $\phi : E \to E'$ izojenisi ve duali $\hat{\phi} : E' \to E$. Burada $E$, $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisidir, $E'$ eğrisi $y^2 = x^3 + x + 4$'tür ve $\ker \phi = \{O, (2, 1), (2, 4)\}$ olur. İki dönüşümün her birinin çekirdeğinin mertebesi 3'tür. İki ilmek, $E$ üzerinde $[3] = \hat{\phi}\phi$ ve $E'$ üzerinde $[3] = \phi\hat{\phi}$ dönüşümleridir ve her birinin çekirdeğinin mertebesi 9'dur.
:::

## n ile çarpma

::: proposition prop:isog-deg-n ([n] dönüşümü)
$n \neq 0$ bir tam sayı olsun.

1. $\deg[n] = n^2$.
2. $p \nmid n$ ise $\#E[n] = n^2$ ve $E[n] \cong \mathbb{Z}/n \times \mathbb{Z}/n$.
3. $p > 0$ ise $E[p]$ ya aşikâr ya da mertebesi $p$ olan devirli bir gruptur.
:::

::: proof
1. @thm:isog-dual teoreminin 5. maddesi gereğince $[n][n] = \widehat{[n]}[n] = [\deg[n]]$ olur, yani $[n^2 - \deg[n]] = 0$ elde edilir. $k \neq 0$ için $[k] \neq 0$ olduğundan $\deg[n] = n^2$ bulunur.

2. $|n| = 1$ için ispatlanacak bir şey yoktur, o hâlde $|n| \geq 2$ olsun. @sec:isog-degree gereğince $p \nmid n$ iken $[n]$ ayrılabilirdir, dolayısıyla @thm:isog-kernel-degree gereğince $\#E[n] = n^2$ olur. @thm:fab-structure gereğince $d_1 \mid \dots \mid d_t$ ve $d_t \mid n$ olmak üzere $E[n] \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ yazılır. $\ell$, $d_1$'in bir asal çarpanı olsun. $\ell$ tarafından yok edilen elemanlar $E[\ell]$ içinde bir $(\mathbb{Z}/\ell)^t$ grubu oluşturur. $p \nmid \ell$ olduğundan $E[\ell]$'nin $\ell^2$ noktası vardır. Böylece $t \leq 2$ olur. Sonra $n^2 = d_1 \cdots d_t \leq |n|^t$ eşitsizliği $t = 2$ ve $d_1 = d_2 = |n|$ olmasını gerektirir.

3. $[p]$ dönüşümü ayrılamazdır, dolayısıyla $\#E[p] < p^2$ olur. $E[p]$'nin sıfırdan farklı her elemanının mertebesi $p$'dir. Bu yüzden $p^t < p^2$ olmak üzere $E[p] \cong (\mathbb{Z}/p)^t$ yazılır ve $t \leq 1$ bulunur.
:::

$\mathbb{C}$ üzerinde 2. madde yine @thm:ctor-torsion teoremidir, bu kez cebirsel bir ispatla.

## Bir kuadratik form olarak derece

Bölüm 6, $\mathbb{F}_q$ üzerinde derecenin endomorfizmalar üzerinde bir kuadratik form olduğunu buldu (@lem:ecff-quadratic). Aynısı herhangi bir izojeniler grubunda da geçerlidir.

::: proposition prop:isog-deg-quadratic (Derece bir kuadratik formdur)
$E$ ve $E'$, $K$ üzerinde eliptik eğriler olsun. $\phi, \psi \in \operatorname{Hom}(E, E')$ için $B(\phi, \psi) = \deg(\phi + \psi) - \deg \phi - \deg \psi$ olsun. O zaman $B$ simetrik ve çift doğrusaldır, $B(\phi, \phi) = 2\deg \phi$ olur ve $\phi \neq 0$ için $\deg \phi > 0$ olur. Özellikle $B(\phi, \psi)^2 \leq 4\deg \phi \deg \psi$ olur.
:::

İspat, ispatsız kabul edilen olguların yerine @thm:isog-dual kullanılarak @lem:ecff-quadratic ispatını izler. Bu ispat @exr:isog-deg-quadratic alıştırmasıdır.

## Frobenius'un duali ile Hasse sınırı

Bölüm 6, Hasse sınırını (@thm:ecff-hasse) @prop:ecff-degree önermesinden ispatladı. O önermenin maddeleri artık şöyle çıkar: (a) @lem:isog-field-degree ve @prop:isog-deg-n ile, (b) @thm:isog-kernel-degree ve @lem:isog-differential ile, (c) @thm:isog-dual ile ve (d) @prop:isog-deg-n ile. $\varphi$ ayrılamaz olduğundan, alıntılanan [@silverman2009, Teorem III.6.1] gereğince duali vardır. Sonra @lem:ecff-char-poly, $a$ iz olmak üzere $\hat{\varphi} = a - \varphi$ verir. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ için, $a = -3$ ile bu $\hat{\varphi} = -3 - \varphi$ olur. Gerçekten $\varphi^2 + 3\varphi + 5 = 0$ eşitliği $(-3 - \varphi)\varphi = 5$ verir.

Bu ispatlar alıntılanan üç olguya dayanır. Bunlar ayrılamaz $\varphi$'nin duali, dualler için toplam kuralı ve $c_\phi$'nin sabitliği ile toplam kuralıdır. Dualler için toplam kuralı $\deg[n] = n^2$ eşitliğini ve $B$'nin çift doğrusallığını verir. Kısım 9.1, 9.2 ve 9.3 ayrıca rasyonel dönüşümlerin genişletilmesini, @thm:isog-homomorphism teoremini ve Vélu formüllerini alıntılar. Bu yüzden bu bölüm, $|a| \leq 2\sqrt{q}$ Hasse sınırını alıntılanan olgular verildiğinde tamamlar; temel ilkelerden yola çıkarak tamamlamaz.

::: check chk:isog-dual
1. $y^2 = x^3 - x$ üzerinde $[i]$ dönüşümünün duali nedir?
2. $\phi$'nin derecesi 5 olsun. $\hat{\phi}\phi\hat{\phi}$ nedir?
3. $\mathbb{F}_7$ üzerinde $E[7]$, $\mathbb{Z}/7 \times \mathbb{Z}/7$ grubuna hiç izomorf olur mu?
:::
