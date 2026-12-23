---
title: "Düzlemin altı noktası"
source: content/G7-algebraic-varieties/11-cubic-surfaces/06-cubs-six-points.md
source_hash: "18af780c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir kuadriğin beş noktası

$S$'nin iki aykırı $l$ ve $m$ doğrusunu, @sec:cubs-rational kısmındaki koordinatları ve $P$ ve $R$ formlarını koruyoruz. $\varphi : S \to \mathbb{P}^1 \times \mathbb{P}^1$ morfizması, $l$ ile $m$'nin her $n_i$ transversalini tek bir $q_i$ noktasına gönderir. Başka hiçbir şey büzülmez.

::: proposition prop:cubs-contraction (Kuadriğe dönüşüm bir patlatmadır) {lean="none: Mathlib has no blow-up of P^1 x P^1 at points, so the map from the cubic surface to the quadric has no statement there"}
1. $q_1, \dots, q_5$ noktaları $P$ ve $R$'nin ortak sıfırlarıdır. Bunların hiçbir ikisinin birinci bileşeni ya da ikinci bileşeni aynı değildir.
2. Her $q_i$'nin yakınında, iki çarpanın afin koordinatlarında, $P$ ve $R$, $q_i$'de yerel parametrelerdir.
3. $\varphi$, $\mathbb{P}^1 \times \mathbb{P}^1$'in $q_1, \dots, q_5$'te patlatılmasıdır; istisnai eğrileri $n_1, \dots, n_5$'tir.
:::

::: proof
*Madde 1.* $q$ bir ortak sıfır olsun. @eq:cubs-third-point gereğince $q$'nun doğrusu $S$ içindedir. $l$ ve $m$'yi keser, dolayısıyla $n_i$'lerden biridir. Tersine, $F$, $n_i$ doğrusu üzerinde $0$'dır, dolayısıyla $P$ ve $R$, $q_i$'de $0$'dır. $q_i$ ve $q_j$'nin birinci bileşeni aynı ise $n_i$ ve $n_j$, $l$'yi aynı noktada keser. Bu, @prop:cubs-transversals ile çelişir. İkinci bileşen için de benzerdir.

*Madde 2.* $x$ ile $y$'nin ve $z$ ile $w$'nin yerlerini değiştirerek $q_i = ([1 : y_0], [1 : w_0])$ alabiliriz. Şöyle olsun:
$$ \hat{P}(y, w) = P(1, y, 1, w) = P_1(1, y) + wP_2(1, y) , \qquad \hat{R}(y, w) = R(1, y, 1, w) . $$
$P_1(1, y_0) + w_0P_2(1, y_0) = 0$ olduğundan ve $P_1$, $P_2$'nin ortak sıfırı olmadığından $q_i$'de $\partial \hat{P}/\partial w = P_2(1, y_0) \ne 0$'dır. Demek ki $\hat{P}$'nin $q_i$'deki doğrusal kısmı $0$ değildir. Aynısı $\hat{R}$ için de geçerlidir. İki doğrusal kısmın bağımlı olduğunu varsayalım. O zaman bazı $\sigma, \tau \ne 0$ için $\sigma\hat{P} + \tau\hat{R}$'nin $q_i$'de doğrusal kısmı yoktur. Şu eşitlikte
$$ F(\sigma, \sigma y, \tau, \tau w) = \sigma\tau(\sigma\hat{P} + \tau\hat{R}) $$ {#eq:cubs-chart}
$y$ ve $w$'ye göre, sonra $\sigma$ ve $\tau$'ya göre türevleri alalım. Bu noktada dördü de $0$'dır. Demek ki $F$'nin bütün türevleri $[\sigma : \sigma y_0 : \tau : \tau w_0]$'da $0$'dır. $F$ pürüzsüz olduğundan bu olanaksızdır.

*Madde 3.* $U = \mathbb{A}^2$, koordinatları $y, w$ olan harita olsun ve şunu koyalım:
$$ T = \{ (q, [\sigma : \tau]) \in U \times \mathbb{P}^1 : \sigma\hat{P}(q) + \tau\hat{R}(q) = 0 \} . $$
$\varphi^{-1}(U)$'nun $U$ üzerinde $T$'ye izomorf olduğunu öne sürüyoruz. @eq:cubs-chart gereğince bir $T \to S$, $(y, w, [\sigma : \tau]) \mapsto [\sigma : \sigma y : \tau : \tau w]$ morfizması vardır. Öbür yönde $p = [x : y : z : w]$'yi $(\varphi(p), [x : z])$'ye gönderelim. Bu, $\varphi^{-1}(U)$ üzerinde tanımlıdır: $l$ üzerinde $x \ne 0$, $m$ üzerinde $z \ne 0$'dır, başka yerlerde ise ikisi de $0$ değildir. $T$'nin içine gider ve birinci dönüşümün bir sağ tersidir, çünkü iki iddia da $l$ ve $m$'nin dışında sağlanan kapalı koşullardır. Geriye $T$'nin bir $(q, [\sigma : \tau])$ noktasının kendisine geri geldiğini görmek kalır. $\sigma, \tau \ne 0$ için bu, formüllerden açıktır. $\tau = 0$ için $\hat{P}(q) = 0$'dır, dolayısıyla $P_1(1, y) = -wP_2(1, y)$ ve $P_2(1, y) \ne 0$ olur. Görüntü $l$'nin $[1 : y : 0 : 0]$ noktasıdır ve $\varphi$ onu $([1 : y], [-P_2 : P_1]) = ([1 : y], [1 : w])$'ye gönderir. $\sigma = 0$ durumu benzerdir.

$q_i$'lerden farklı $q$ noktalarında $T \to U$ dönüşümü, tersi $q \mapsto (q, [\hat{R}(q) : -\hat{P}(q)])$ olan bir izomorfizmadır. $q_i$'nin yakınında, $s = \hat{P}$ ve $t = -\hat{R}$ yerel parametreleriyle @prop:blw-local önermesini kullanırız. $[a : b] = [\tau : \sigma]$ ile $sb = ta$ kümesi $T$'dir. Demek ki $T$ orada $q_i$'nin patlatılmasıdır. Bu türden dört harita $\mathbb{P}^1 \times \mathbb{P}^1$'i örter.
:::

## Kuadrikten düzleme

::: definition def:cubs-general (Genel konumda altı nokta)
$\mathbb{P}^2$'nin altı farklı noktasının hiçbir üçü bir doğru üzerinde değilse ve altısı birden bir konik üzerinde değilse, bu altı noktaya **kübikler için genel konumda noktalar** (points in general position for cubics) deriz.
:::

::: lean def:cubs-general
:::

@fig:cubs-six-points bir örnek gösterir. $u_0, u_1, u_2$'deki kübik formların $10$ katsayısı vardır. Her nokta tek bir doğrusal koşul verir.

::: lemma lem:cubs-dimension (Altı noktadan geçen kübikler) {lean="none: Mathlib does not count the conditions that six points in general position put on cubic forms, which needs the linear algebra of the space of cubic forms in three variables"}
$p_1, \dots, p_6$ kübikler için genel konumda altı nokta olsun. Altı noktanın hepsinde sıfır olan kübik formlar, boyutu $4$ olan bir $W$ vektör uzayı oluşturur.
:::

::: proof
$i \ne j$ olan beş $p_i$ noktasından geçen konik $p_j$'yi içermez (@prop:pvar-five-points). Denklemini, $p_j$'de $0$ olmayan bir doğrusal formla çarpın. Çarpım, beş noktada sıfır olan, ama $p_j$'de sıfır olmayan bir kübik formdur. Demek ki altı koşulun hiçbiri ötekilerden çıkmaz ve $\dim W = 10 - 6 = 4$'tür.
:::

$W$'nin bir $G_0, \dots, G_3$ tabanı bir $\mathbb{P}^2 \dashrightarrow \mathbb{P}^3$, $u \mapsto [G_0(u) : \dots : G_3(u)]$ rasyonel dönüşümü verir. Başka bir taban onu $\mathbb{P}^3$'ün bir projektif dönüşümüyle değiştirir.

::: theorem thm:cubs-six-points (Kübik yüzeyler ve altı nokta) {lean="none: Mathlib has no blow-up of P^2 at six points and no rational maps given by cubics, so this theorem has no statement there"}
1. $S$ pürüzsüz bir kübik yüzey olsun. $\mathbb{P}^2$'nin kübikler için genel konumda öyle altı noktası vardır ki $S$, $\mathbb{P}^2$'nin bu noktalarda patlatılmasına izomorftur. $\mathbb{P}^2 \dashrightarrow S$ rasyonel dönüşümü, bunlardan geçen kübiklerin $W$ uzayının bir tabanıyla verilir.
2. Tersine, $p_1, \dots, p_6$ kübikler için genel konumda altı nokta olsun. O zaman $W$'nin bir tabanı, $\mathbb{P}^2$'nin $p_1, \dots, p_6$'da patlatılmasından pürüzsüz bir kübik yüzeye bir izomorfizma tanımlar.
3. $27$ doğru üç tür eğrinin görüntüleridir. $p_i$'lerin üzerindeki $6$ istisnai eğri $a_i$ ve $p_i$ ile $p_j$'den geçen $15$ doğrunun öz dönüşükleri $c_{ij}$ vardır. Bir de $i \ne j$ olan beş $p_i$ noktasından geçen $6$ koniğin öz dönüşükleri $b_j$ vardır.
:::

::: proof
*Madde 1, altı nokta.* Koordinatları $q_1 = ([0 : 1], [0 : 1])$ olacak biçimde seçelim. Şu birasyonel dönüşüm
$$ \chi : \mathbb{P}^2 \dashrightarrow \mathbb{P}^1 \times \mathbb{P}^1 , \qquad [u_0 : u_1 : u_2] \mapsto ([u_0 : u_1], [u_0 : u_2]) $$ {#eq:cubs-chi}
$p_1 = [0 : 0 : 1]$ ve $p_2 = [0 : 1 : 0]$'da tanımlı değildir. $[X : Y : Z] = [u_0 : u_2 : u_1]$ ile @prop:blw-quadric gereğince, $\mathbb{P}^1 \times \mathbb{P}^1$'in $q_1$'de patlatılması, $\mathbb{P}^2$'nin $p_1$ ve $p_2$'de patlatılmasıdır. $\chi$ dönüşümü, $u_0 \ne 0$ parçasından $x \ne 0$, $z \ne 0$ parçasına bir izomorfizmadır. Bu parça, @prop:cubs-contraction önermesinin 1. maddesi gereğince, $q_2, \dots, q_5$'i içerir. $p_3, \dots, p_6$, düzlemin bunlara karşılık gelen noktaları olsun. O zaman @prop:cubs-contraction gereğince $S$, $\mathbb{P}^2$'nin $p_1, \dots, p_6$'da patlatılmasıdır.

*Madde 1, denklemler.* $P$ ve $R$, $q_1$'de sıfır olduğundan bunların $y^2w$ ve $yw^2$ terimleri yoktur. $P(u_0, u_1, u_0, u_2)$ ve $R(u_0, u_1, u_0, u_2)$'nin öteki terimleri $u_0$ içerir. Demek ki, $C$ ve $D$, $2$ dereceli formlar olmak üzere, şudur:
$$ P(u_0, u_1, u_0, u_2) = u_0C , \qquad R(u_0, u_1, u_0, u_2) = u_0D $$ {#eq:cubs-two-conics}
$\chi$'yi @eq:cubs-psi içinde yerine koyalım ve ortak $u_0$ çarpanına bölelim. Bu şunu verir:
$$ \psi \circ \chi : \ [u_0 : u_1 : u_2] \mapsto [u_0D : u_1D : -u_0C : -u_2C] . $$ {#eq:cubs-four-cubics}
$\chi$'yi yerine koymak, $u_0$'a böldükten sonra, $P$ ve $R$'nin terimlerini şöyle değiştirir:
$$ \begin{array}{c|ccccc} P & x^2z & xyz & y^2z & x^2w & xyw \\ \hline C & u_0^2 & u_0u_1 & u_1^2 & u_0u_2 & u_1u_2 \end{array} \qquad \begin{array}{c|ccccc} R & xz^2 & xzw & xw^2 & yz^2 & yzw \\ \hline D & u_0^2 & u_0u_2 & u_2^2 & u_0u_1 & u_1u_2 \end{array} $$ {#eq:cubs-table}
$C$'de $u_2^2$, $D$'de $u_1^2$ yoktur, dolayısıyla $C(p_1) = 0$ ve $D(p_2) = 0$'dır. Ayrıca $C$ ve $D$; $p_3, \dots, p_6$'da sıfır olur. Demek ki @eq:cubs-four-cubics içindeki dört kübik altı noktanın hepsinde sıfır olur. $S$ bir düzlemde bulunmadığından bunlar doğrusal bağımsızdır.

*Madde 1, ortak çarpan yoktur.* İndirgenemez bir $g$ formunun dört kübiğin hepsini böldüğünü varsayalım. O zaman $g$, $C$ ve $D$'yi böler. @prop:cubs-contraction önermesinin 1. maddesi gereğince $C$ ve $D$'nin $u_0 \ne 0$ olan yalnızca sonlu sayıda ortak sıfırı vardır. Demek ki, bir sabit çarpan farkıyla, $g = u_0$'dır. O zaman @eq:cubs-table gereğince $P$'de $xyw$ ve $y^2z$ terimleri, $R$'de $xw^2$ ve $yzw$ terimleri yoktur. $y = w = 1$ ile $P$ ve $R$ formlarının $q_1$'de doğrusal kısmı yoktur. Bu, @prop:cubs-contraction önermesinin 2. maddesiyle çelişir.

*Madde 1, genel konum.* $V$ dört kübiğin uzayı olsun. $C'$'nün noktaların üçünden geçen bir doğru olduğunu ya da hiçbir üç noktanın bir doğru üzerinde olmadığını ve $C'$'nün altısından da geçen bir konik olduğunu varsayalım. İkinci durumda $C'$ indirgenemezdir. $u \in C'$, altı noktadan biri olmayan ve $V$'nin formlarının hepsinin birden $0$ olmadığı bir nokta olsun. Böyle sonsuz çoklukta nokta vardır. $V$'nin $u$'da sıfır olan formları, boyutu $3$ olan bir $V_u$ alt uzayıdır. Bunların her birinin $C'$ ile en az $3 \deg C' + 1$ ortak sıfırı vardır. Demek ki Bézout teoremi (@thm:bzt-bezout) gereğince her biri $C'$ üzerinde $0$'dır. $u'$ böyle başka bir nokta ise $V_u \subseteq V_{u'}$'dür ve iki uzay eşittir. Demek ki $u$ ve $u'$'nün $S$ içindeki görüntüsü aynıdır. Ama $S \to \mathbb{P}^2$ dönüşümü $u$'nun görüntüsünü yine $u$'ya gönderir. Bu bir çelişkidir. Demek ki altı nokta kübikler için genel konumdadır. @lem:cubs-dimension gereğince $V$, $W$ uzayıdır.

*Madde 2, denklem.* Koordinatları $p_1 = [0 : 0 : 1]$ ve $p_2 = [0 : 1 : 0]$ olacak biçimde seçelim. O zaman $u_0 = 0$, $p_1$ ve $p_2$'den geçen doğrudur ve öteki noktalarda $u_0 \ne 0$'dır. $C$, $p_2$ dışındaki bütün noktalardan, $D$ de $p_1$ dışındaki bütün noktalardan geçen konik olsun. @prop:pvar-five-points gereğince bunlar vardır ve indirgenemezdir. Altı nokta bir konik üzerinde olmadığından $C(p_2) \ne 0$ ve $D(p_1) \ne 0$'dır. $C(p_1) = 0$ ve $D(p_2) = 0$ olduğundan @eq:cubs-table tablosunu aşağıdan yukarıya okuyabiliriz. Demek ki @eq:cubs-two-conics eşitliklerini sağlayan $P$ ve $R$ formları vardır. $F = P + R$ koyalım ve $F$'nin pürüzsüz olduğunu öne sürelim.

*Madde 2, $P$ ve $R$'nin ortak sıfırları.* $\mathbb{P}^1 \times \mathbb{P}^1$ içindeki her $q$ ortak sıfırında $P$ ve $R$'nin doğrusal kısımlarının bağımsız olduğunu gösterelim. $x \ne 0$ ve $z \ne 0$ ise $u_0 = 1$ olmak üzere $q = \chi(u)$'dur ve $q$'nun yakınında $P$ ve $R$ fonksiyonları $C(1, u_1, u_2)$ ve $D(1, u_1, u_2)$ polinomlarıdır. $C$ ve $D$ koniklerinin dört ortak noktası, $p_3, \dots, p_6$ vardır. @thm:bzt-bezout gereğince başkası yoktur ve kesişim sayıları $1$'dir. Demek ki teğet doğrular farklıdır (@prop:bzt-multiplicities). Şimdi $x = 0$ olsun. O zaman $\beta$, $C$'deki $u_1^2$'nin katsayısı olmak üzere $P = \beta y^2z$'dir. Bu katsayı $C(p_2) \ne 0$'dır. Demek ki $z = 0$ olur. Aynı biçimde, $D(p_1) \ne 0$ olduğundan, $z = 0$ da $x = 0$ verir. Demek ki başka yalnız bir ortak sıfır vardır: $q_1 = ([0 : 1], [0 : 1])$. $y = w = 1$ için oradaki doğrusal kısımlar $\alpha x + \beta z$ ve $\gamma x + \delta z$'dir ve @eq:cubs-table gereğince
$$ C(0, u_1, u_2) = u_1(\beta u_1 + \alpha u_2) , \qquad D(0, u_1, u_2) = u_2(\gamma u_2 + \delta u_1) . $$
Doğrusal kısımlar bağımlı ise $\alpha\delta = \beta\gamma$'dır ve $[0 : -\alpha : \beta]$, $C$ ve $D$'nin bir ortak sıfırıdır. Bu olanaksızdır, çünkü $p_3, \dots, p_6$, $u_0 = 0$ doğrusu üzerinde değildir.

*Madde 2, $F$ pürüzsüzdür.* $F$ ve türevlerinin $p = [x : y : z : w]$'de $0$ olduğunu varsayalım. Önce $p$, $z = w = 0$ doğrusu olan $l$'nin bir noktası olsun. O zaman $P_1$ ve $P_2$, $[x : y]$'de $0$'dır, dolayısıyla $g$, $x, y$'de bir doğrusal form ve $B$, derecesi $x, y$'ye göre $1$ ve $z, w$'ye göre $1$ olan bir form olmak üzere $P = gB$ olur. $u_0C = g(u_0, u_1) \, B(u_0, u_1, u_0, u_2)$ içinde indirgenemez $C$ formu ikinci çarpanı böler. Demek ki $C(p_2)$, $B(0, 1, 0, 0) = 0$'ın bir katıdır; bu bir çelişkidir. $x = y = 0$ doğrusu durumu, $R$, $D$ ve $p_1$ alınarak, aynı biçimde ele alınır. Şimdi $p$ bu iki doğrunun dışında olsun. O zaman $p$'de
$$ 0 = xF_x + yF_y = 2P + R , \qquad 0 = zF_z + wF_w = P + 2R , \qquad 0 = F = P + R $$
olur. Demek ki $p$'de $P = R = 0$'dır ve $q = ([x : y], [z : w])$ bir ortak sıfırdır. $p$'yi $x$ ve $y$ koordinatlarından sıfırdan farklı olan birine bölelim, öteki ikisini ölçekleyelim ve @eq:cubs-chart eşitliğini kullanalım. $F$'nin türevleri $0$'dır, dolayısıyla $\sigma, \tau \ne 0$ olan bir $\sigma\hat{P} + \tau\hat{R}$'nin $q$'da doğrusal kısmı yoktur. Bu, önceki adımla çelişir.

*Madde 2, son.* Demek ki $S = V(F)$ pürüzsüz bir kübik yüzeydir ve @eq:cubs-pr içindeki gibi $F = P + R$'dir. $q_1$ noktası $P$ ve $R$'nin bir ortak sıfırıdır, ötekiler ise $\chi(p_3), \dots, \chi(p_6)$'dır. 1. maddenin ispatı gereğince $S$, $\mathbb{P}^2$'nin $p_1, \dots, p_6$'da patlatılmasıdır ve $S$'ye dönüşüm $W$'nin bir tabanıyla verilir.

*Madde 3.* Bu kuruluşta $a_3, \dots, a_6$, $n_2, \dots, n_5$ transversalleridir ve $u_0 = 0$'ın öz dönüşüğü olan $c_{12}$, $n_1$'dir. $C = 0$ koniğinin $D = 0$ dışındaki bir noktasında @eq:cubs-four-cubics dönüşümünün değeri $z = w = 0$ üzerindedir. Demek ki $b_2 = l$'dir ve aynı biçimde $b_1 = m$'dir. Bunların hepsi $S$'nin doğrularıdır. $W$ uzayı noktaların sırasına bağlı değildir, dolayısıyla $S$ de, bir projektif dönüşüm farkıyla, buna bağlı değildir. Bu nedenle başka bir sırayla bütün $a_i$, $b_j$ ve $c_{ij}$'lerin doğrular olduğunu görürüz. Bunlar $6 + 6 + 15 = 27$ farklı eğridir, dolayısıyla $S$'nin bütün doğrularıdır.
:::

::: figure fig:cubs-six-points {fig=g7-cubs-six-points width=0.85}
Kübikler için genel konumda altı nokta; burada düzgün bir beşgenin köşeleri ve merkezi. Solda: noktaların ikisinden geçen $15$ doğru. Sağda: beşinden geçen $6$ konik. Patlatılmış düzlem üzerinde bu eğriler ve altı istisnai eğri, bir kübik yüzeyin $27$ doğrusuna dönüşür.
:::

$S$'nin bir düzlem kesiti, altı noktadan geçen bir kübik eğriye aittir. Üç teğetli bir düzlem için bu kübik, bir $c_{ij}$ doğrusu ile bir konikten ya da üç doğrudan oluşur.

::: check chk:cubs-six-points
1. Altı nokta bir konik üzerinde, hiçbir üçü bir doğru üzerinde değil. Bunlardan geçen kübiklerin verdiği dönüşüm hangi eğriyi tek bir noktaya gönderir?
2. $u$, altı noktanın dışında bir nokta olsun. $u$ üzerindeki hangi koşul, onun $S$ üzerindeki görüntüsünün $27$ doğrunun hiçbiri üzerinde olmadığını söyler?
3. Bir düzlemdeki $a_1$, $b_2$ ve $c_{12}$ doğrularına altı noktadan geçen hangi kübik eğri karşılık gelir?
:::
