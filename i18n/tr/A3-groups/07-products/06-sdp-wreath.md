---
title: Çelenk çarpımlar
source: content/A3-groups/07-products/06-sdp-wreath.md
source_hash: "408653f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$G$ grubunun $n$ kopyasını alın ve kopyaları permütasyonlardan oluşan bir $H$ grubunun karıştırmasına bırakın. Sonuç, büyük bir $G^n$ normal alt grubu olan bir yarı direkt çarpımdır ve buna çelenk çarpım denir. Bu çarpım, her boyuttaki küpün simetrilerini, Rubik küpünün konumlarını ve simetrik grupların Sylow alt gruplarını anlatır.

## Tanım

$G$ bir grup olsun ve $H$, $S_n$'nin bir alt grubu olsun. $G^n = G \times \dots \times G$, $G$'nin $n$ kopyasının direkt çarpımı olsun ve elemanları $g = (g_1, \dots, g_n)$ olsun. $\sigma \in H$ için $\varphi_\sigma$, koordinatları $\sigma$ boyunca taşısın:
$$ \varphi_\sigma(g_1, \dots, g_n) = (g_{\sigma^{-1}(1)}, \dots, g_{\sigma^{-1}(n)}) . $$ {#eq:sdp-shuffle}
$i$ yerindeki bileşen $\sigma(i)$ yerine gider. $G^n$ içindeki çarpım bileşen bileşen alındığı için $\varphi_\sigma$ dönüşümü $G^n$'nin bir otomorfizmasıdır. $\sigma, \tau \in H$ için $\varphi_\sigma(\varphi_\tau(g))$ elemanının $i$ yerindeki bileşeni, $\varphi_\tau(g)$ elemanının $\sigma^{-1}(i)$ yerindeki bileşenidir. Bu bileşen $g_{\tau^{-1}(\sigma^{-1}(i))} = g_{(\sigma\tau)^{-1}(i)}$ olur. Yani $\varphi_\sigma \circ \varphi_\tau = \varphi_{\sigma\tau}$ ve $\varphi$, $H$'den $\operatorname{Aut}(G^n)$'ye bir homomorfizmadır.

::: definition def:sdp-wreath (Çelenk çarpım)
$G$ bir grup olsun ve $H \leq S_n$ olsun. $G$'nin $H$ ile **çelenk çarpım**ı (wreath product) şu yarı direkt çarpımdır:
$$ G \wr H = G^n \rtimes_\varphi H , $$
burada $\varphi$, @eq:sdp-shuffle ile verilir.
:::

::: lean def:sdp-wreath
:::

@thm:sdp-semidirect-group gereğince $G \wr H$, mertebesi $|G|^n \, |H|$ olan bir gruptur. $G^n$ bu grubun normal alt grubudur ve tümleyeni $H$'dir. Çarpımı şöyledir:
$$ (g, \sigma)(g', \tau) = (g \, \varphi_\sigma(g'), \ \sigma\tau) . $$
$(g, \sigma)$ elemanını bir tarif gibi okuyun: önce $n$ kopyayı $\sigma$ boyunca taşıyın, sonra $i$ yerindeki kopyaya $g_i$ ile etki edin. $G$ bir $X$ kümesi üzerinde etki ediyorsa $G \wr H$, $X$'in $n$ kopyası üzerinde bu biçimde etki eder. Bu kuralın bir etki olduğunu @exr:sdp-wreath-action ile kontrol edebilirsiniz.

## İşaretli permütasyonlar

İşaretli permütasyon matrisi, her satırında ve her sütununda tek bir $\pm 1$ elemanı bulunan, başka her yerde $0$ olan $n \times n$ boyutlu bir matristir. Böyle bir matris her $e_i$ birim vektörünü bir $\pm e_j$ vektörüne gönderir. İşaretli permütasyon matrisleri bir $B_n$ grubu oluşturur. Bu gruba **hiperoktahedral grup** (hyperoctahedral group) denir. $n = 2$ için 8 tane vardır ve @fig:sdp-signed-permutations ile gösterilmiştir.

::: figure fig:sdp-signed-permutations {fig=a3-sdp-signed-permutations width=0.95}
$n = 2$ için sekiz işaretli permütasyon matrisi. Her biri $e_1$'in görüntüsüyle (düz çizgi) ve $e_2$'nin görüntüsüyle (kesikli çizgi) çizilmiştir. Üst satır eksenleri korur ve işaretleri değiştirir. Alt satır eksenleri birbiriyle değiştirir. Bunlar karenin 8 simetrisidir.
:::

::: proposition prop:sdp-hyperoctahedral-order (Küpün simetrileri) {lean="none: Lean proves only the order 2^n n! of B_n, which is one step of the proposition. The symmetries of the cube and the wreath product are not formalized"}
$C = [-1, 1]^n$, $\mathbb{R}^n$ içindeki küp olsun.

1. Bir $A$ ortogonal matrisi için ancak ve ancak $A \in B_n$ ise $A(C) = C$ olur.
2. $B_n \cong \mathbb{Z}/2 \wr S_n$ ve dolayısıyla $|B_n| = 2^n \, n!$.
:::

::: proof
1. İşaretli bir permütasyon matrisi bir vektörün koordinatlarını permüte eder ve bazılarının işaretini değiştirir. Bu yüzden ortogonaldir ve $C$'yi $C$'nin üzerine götürür. Tersine, $A$ ortogonal olsun, $A(C) = C$ olsun ve $a = A e_i$, $A$'nın bir sütunu olsun. $A^{-1} = A^{\mathsf{T}}$ de $C$'yi $C$'nin üzerine götürdüğü için her $x \in C$ için şunu elde ederiz:
$$ |\langle a, x \rangle| = |\langle e_i, A^{\mathsf{T}} x \rangle| \leq 1 . $$
$a_j \geq 0$ iken $x_j = 1$, $a_j < 0$ iken $x_j = -1$ olacak biçimde bir $x$ alın. O zaman $\langle a, x \rangle = \sum_j |a_j| \leq 1$ olur. Böylece her $|a_j| \leq 1$ olur, dolayısıyla $a_j^2 \leq |a_j|$ olur ve şu elde edilir:
$$ 1 = \sum_j a_j^2 \leq \sum_j |a_j| \leq 1 . $$
Her yerde eşitlik vardır, bu yüzden her $j$ için $a_j^2 = |a_j|$ olur ve her $a_j$, $0$ ya da $\pm 1$ değerindedir. Bu biçimdeki bir birim vektör $\pm e_j$ vektörüdür. Yani $A$'nın her sütunu bir $j$ için $\pm e_j$ vektörüdür. $A$ tersinir olduğu için sütunlar birbirinden farklıdır. Dolayısıyla $A \in B_n$ olur.
2. $N$, köşegen elemanları $\pm 1$ olan köşegen matrislerin grubu olsun. Bu grup $(\mathbb{Z}/2)^n$ ile izomorftur. $P$ de $P_\sigma e_i = e_{\sigma(i)}$ olan permütasyon matrislerinin grubu olsun. Bu grup $S_n$ ile izomorftur. $B_n$ içindeki bir matris tek bir biçimde $D P_\sigma$ olarak yazılır: $\sigma$, $\pm 1$ elemanlarının nerede durduğunu, $D$ ise işaretlerini kaydeder. Yani $B_n = NP$ ve $N \cap P = \{I\}$ olur. $D = \operatorname{diag}(d_1, \dots, d_n)$ için
$$ P_\sigma D P_\sigma^{-1} e_{\sigma(i)} = P_\sigma D e_i = d_i \, e_{\sigma(i)} , $$
dolayısıyla $P_\sigma D P_\sigma^{-1}$, $j$ yerinde $d_{\sigma^{-1}(j)}$ bulunan köşegen matristir. Böylece $N$, $B_n$ içinde normaldir ve $P_\sigma$ ile eşleme @eq:sdp-shuffle karıştırmasıdır. @thm:sdp-internal-semidirect gereğince $B_n \cong (\mathbb{Z}/2)^n \rtimes_\varphi S_n = \mathbb{Z}/2 \wr S_n$ olur.
:::

$n = 2$ için $|B_2| = 8$ olur ve $B_2$, karenin dihedral grubu $D_4$'tür. $n = 3$ için küpün 48 simetrisini buluruz, dönmeler ve yansımalar birlikte. Dönmeler, $B_3$ içindeki determinantı 1 olan 24 matristir. Hiperoktahedral adı, $\pm e_i$ noktalarının dışbükey örtüsü olan çapraz politoptan gelir. Bu politop küple aynı simetrilere sahiptir. $n = 3$ için bu, sekizyüzlüdür.

`products` paketindeki `TestHyperoctahedral` testi, $B_n$ elemanlarını $\pm e_i$ biçimindeki $2n$ noktanın permütasyonları olarak yazar. Testin @sec:alt-schreier-sims kısmındaki Schreier-Sims programına verdiği üreteçler şunlardır: $i < n$ için $(e_i\ e_{i+1})(-e_i\ -e_{i+1})$ ve $(e_1\ -e_1)$ işaret değişimi. $n \leq 6$ için program $2^n n! = 2 \cdot 4 \cdot 6 \cdots 2n$ mertebesini bulur.

## Simetrik grupların Sylow alt grupları

$S_4$ grubunun mertebesi $24 = 2^3 \cdot 3$'tür, bu yüzden Sylow 2-alt gruplarının mertebesi 8'dir. $\{1, 2, 3, 4\}$ kümesini $\{1, 2\}$ ve $\{3, 4\}$ çiftlerine bölün. Bu bölünmeyi koruyan permütasyonlar, çiftlerin içinde etki eden $(1\ 2)$ ve $(3\ 4)$ ile, çiftleri birbiriyle değiştiren $(1\ 3)(2\ 4)$ tarafından üretilir. Bunlar şu grubu oluşturur:
$$ \langle (1\ 2), (3\ 4) \rangle \rtimes \langle (1\ 3)(2\ 4) \rangle \cong \mathbb{Z}/2 \wr \mathbb{Z}/2 , $$
burada $\mathbb{Z}/2 = S_2$ iki yer üzerinde etki eder. Mertebesi $2^2 \cdot 2 = 8$'dir, yani $S_4$'ün bir Sylow 2-alt grubudur ve $B_2 \cong D_4$ ile izomorftur. Bir karenin köşelerini kare boyunca sırayla $1, 3, 2, 4$ diye adlandırın: karenin simetrileri tam olarak bu 8 permütasyondur.

Aynı fikir $S_{p^2}$ için de işe yarar. $p^2$ noktayı her biri $p$ noktalı $p$ bloğa bölün. Blokların içindeki $p$-devirler ve blokların bir $p$-devri, mertebesi $p^p \cdot p = p^{p+1}$ olan $\mathbb{Z}/p \wr \mathbb{Z}/p$ grubunu üretir. $(p^2)!$ sayısını bölen en büyük $p$ kuvveti $p^{p+1}$'dir, çünkü $1, \dots, p^2$ arasında $p$ tane $p$ katı vardır ve bunlardan biri $p^2$'dir. Yani $\mathbb{Z}/p \wr \mathbb{Z}/p$, $S_{p^2}$'nin bir Sylow $p$-alt grubudur. Kaloujnine [@kaloujnine1948], $S_{p^k}$'nin Sylow $p$-alt gruplarını aynı biçimde yinelenmiş çelenk çarpımlar olarak betimledi. @exr:sdp-sylow-symmetric ile $S_9$'a, @exr:sdp-sylow-iterated ile $S_{p^k}$'ya bakabilirsiniz.

## Rubik küpü

@sec:alt-puzzles kısmında Rubik küpünün hamleleri 8 köşe küpünü ve 12 kenar küpünü permüte eder ve onları yerlerinde çevirir. Bir konumu dört veriyle kaydedin. Köşeler için permütasyonlarını $\sigma \in S_8$ ve yeni yerlerindeki bükülmelerini $t \in (\mathbb{Z}/3)^8$ alın. Kenarlar için permütasyonlarını $\tau \in S_{12}$ ve çevirmelerini $f \in (\mathbb{Z}/2)^{12}$ alın. Her küp üzerinde ve her yerde uygun bir başvuru yüzeyciği seçilirse, bir hamlenin ardından başka bir hamle yapmak bu verileri çelenk çarpımdaki gibi çarpar [@joyner2008]. Böylece küp grubu $G$, şu grubun bir alt grubudur:
$$ W = (\mathbb{Z}/3 \wr S_8) \times (\mathbb{Z}/2 \wr S_{12}) , \qquad |W| = 3^8 \, 8! \cdot 2^{12} \, 12! . $$
Başvuru yüzeyciklerinin seçimini burada kontrol etmiyoruz. @fig:sdp-rubik-twists, böyle bir seçimle iki hamle için köşe bükülmelerini gösteriyor. Üst yüzün bir çevirmesi hiçbir köşeyi bükmez. Ön yüzün bir çevirmesi ise dört ön köşeyi $1, 2, 1, 2$ üçte bir tur kadar büker.

::: figure fig:sdp-rubik-twists {fig=a3-sdp-rubik-twists width=0.8}
Bir yüzün çeyrek turunun yaptığı köşe bükülmeleri. Solda: üst yüz döner ve her köşe bükülmesi $0$'dır. Sağda: ön yüz döner ve dört ön köşe, sol üstten saat yönünde okunduğunda $1, 2, 1, 2$ bükülmelerini alır. Toplamları $6$'dır ve 3'e bölünür.
:::

Çelenk çarpım, @sec:alt-puzzles kısmındaki üç değişmezi açıklar. $(t, \sigma) \mapsto t_1 + \dots + t_8$ dönüşümü, $\mathbb{Z}/3 \wr S_8$'den $\mathbb{Z}/3$'e bir homomorfizmadır. $(t, \sigma)(t', \sigma') = (t + \varphi_\sigma(t'), \sigma\sigma')$ çarpımında $\varphi_\sigma$ karıştırması yalnızca $t'$ elemanının bileşenlerini taşır. Bu yüzden bileşenlerin toplamı, $t$ için toplam ile $t'$ için toplamın toplamıdır. Aynı biçimde çevirmelerin toplamı da $\mathbb{Z}/2 \wr S_{12}$'den $\mathbb{Z}/2$'ye bir homomorfizmadır. $\sigma$ ve $\tau$'nun işaretleriyle birlikte şu homomorfizmayı elde ederiz:
$$ \Theta \colon W \to \mathbb{Z}/3 \times \mathbb{Z}/2 \times \{\pm 1\}, \qquad \Theta(t, \sigma, f, \tau) = \Big(\sum_i t_i, \ \sum_j f_j, \ \operatorname{sgn} \sigma \operatorname{sgn} \tau\Big) . $$
Bu dönüşüm örtendir, çünkü tek bir bükülme, tek bir çevirme ve iki köşenin tek bir değişimi üç çarpana ulaşır. Birinci izomorfizma teoremi (@thm:hom-first-isomorphism) uyarınca çekirdeği $K$'nin $W$ içindeki indeksi 12'dir. Üç değişmezin söylediği tam olarak, $\Theta$'nın altı yüz çevirmesinde aşikâr olmasıdır, dolayısıyla $G \leq K$ olur. @sec:alt-schreier-sims kısmında bilgisayar $|G| = |W|/12 = |K|$ buldu. Dolayısıyla $G = K$ olur. Küpün bir konumuna ancak ve ancak bükülmelerin toplamı 3 modülünde $0$, çevirmelerin toplamı 2 modülünde $0$ ve iki permütasyonun işareti aynı ise ulaşılabilir. $W$ grubu, küpü parçalarına ayırıp yeniden bir araya getirdiğinizde elde ettiğiniz konumların grubudur. Bu yüzden bunların yalnızca 12'de 1'i yüzleri çevirerek çözülebilir.

::: check chk:sdp-wreath
1. $S_3 \wr S_2$ grubunun ve $\mathbb{Z}/3 \wr S_8$ grubunun mertebesi nedir?
2. $B_2$ içinde hangi işaretli permütasyon matrisi karenin çeyrek dönüşle dönmesidir ve hangisi $y = x$ doğrusuna göre yansımadır?
3. $\mathbb{Z}/2 \wr S_3$ içinde $\big((1, 0, 0), (1\ 2\ 3)\big)\big((1, 1, 0), e\big)$ çarpımını hesaplayın.
:::
