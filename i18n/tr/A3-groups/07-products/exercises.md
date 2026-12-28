---
title: Alıştırmalar
source: content/A3-groups/07-products/exercises.md
source_hash: "2af1b7df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sdp-orders {level=1}
1. $\mathbb{Z}/4 \times \mathbb{Z}/6$ içinde $(1, 1)$, $(2, 3)$ ve $(3, 2)$ elemanlarının mertebelerini bulun. Elemanların mertebelerinin en büyüğü kaçtır?
2. $\mathbb{Z}/2 \times \mathbb{Z}/4$ devirli midir? $\mathbb{Z}/4 \times \mathbb{Z}/9$ devirli midir?
3. $S_3 \times \mathbb{Z}/2$ içinde mertebesi 6 olan bir eleman bulun.
:::

::: exercise exr:sdp-recognise {level=1}
$G$'nin, $H$ ve $K$'nin iç direkt çarpımı olup olmadığına karar verin. Değilse, @def:sdp-internal-direct tanımındaki hangi koşulun sağlanmadığını söyleyin.

1. $G = \mathbb{Z}/10$, $H = \langle 2 \rangle$, $K = \langle 5 \rangle$.
2. $G = \mathbb{Z}/8$, $H = \langle 2 \rangle$, $K = \langle 4 \rangle$.
3. $G = S_3$, $H = A_3$, $K = \langle (1\ 2) \rangle$.
4. $G = V_4$, $\{1, 2, 3, 4\}$ kümesinin permütasyonlarından oluşan bir grup olarak, $H = \langle (1\ 2)(3\ 4) \rangle$, $K = \langle (1\ 3)(2\ 4) \rangle$.
:::

::: exercise exr:sdp-small-semidirect {level=1}
$2$ tersinir elemanı $U(5)$ içinde 4 mertebelidir, bu yüzden $\varphi_h = \mu_{2^h}$, $\mathbb{Z}/4$'ün $\mathbb{Z}/5$ üzerindeki bir etkisidir. $G = \mathbb{Z}/5 \rtimes_\varphi \mathbb{Z}/4$ içinde:

1. $(1, 1)(2, 1)$ ve $(2, 1)(1, 1)$ çarpımlarını hesaplayın;
2. $(0, 1)$ ve $(1, 1)$ elemanlarının mertebelerini bulun;
3. $(1, 1)$ elemanının tersini bulun.
:::

::: exercise exr:sdp-split-or-not {level=1}
Genişlemenin parçalanıp parçalanmadığına karar verin ve parçalanıyorsa bir tümleyen verin.

1. $\langle 2 \rangle$ üzerinde $\mathbb{Z}/6$.
2. $\langle (1, 0) \rangle$ üzerinde $\mathbb{Z}/4 \times \mathbb{Z}/2$.
3. $\langle (2, 0) \rangle$ üzerinde $\mathbb{Z}/4 \times \mathbb{Z}/2$.
4. $\langle 4 \rangle$ üzerinde $\mathbb{Z}/8$.
:::

::: exercise exr:sdp-units-16 {level=2}
1. $U(16) = \langle -1 \rangle \times \langle 5 \rangle$ eşitliğinin bir iç direkt çarpım olduğunu gösterin. Böylece $U(16) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$ olur.
2. @cor:sdp-units-crt sonucunu kullanarak $U(20) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$ olduğunu da gösterin.
3. $U(16) \cong U(15)$ midir?
:::

::: exercise exr:sdp-dihedral-product {level=2}
$n = 2m$ olsun ve $m \geq 3$ tek sayı olsun. $D_n$ içinde $H = \langle r^2, s \rangle$ ve $K = \{e, r^m\}$ alın.

1. $H$'nin mertebesinin $2m$ olduğunu ve $D_m$'ye izomorf olduğunu gösterin.
2. $H$ ve $K$'nin normal olduğunu ve $H \cap K = \{e\}$ olduğunu gösterin.
3. $D_n \cong D_m \times \mathbb{Z}/2$ sonucunu çıkarın. $m$ çift olduğunda bu akıl yürütme neden başarısız olur?
:::

::: exercise exr:sdp-compute {level=2 compute=true}
`products` paketini kullanarak $G = \mathbb{Z}/3 \rtimes \mathbb{Z}/4$ grubunu kurun. $\mathbb{Z}/4$'ün üreteci $\mathbb{Z}/3$ üzerinde $x \mapsto -x$ ile etki etsin. Etki `Power(3, 4, 2)` ile verilir.

1. $G$ içinde her mertebeden kaç eleman olduğunu ve merkezin mertebesini bulun.
2. Bu sayıları kullanarak $G$'nin $\mathbb{Z}/12$, $\mathbb{Z}/6 \times \mathbb{Z}/2$, $D_6$ ya da $A_4$ ile izomorf olmadığını gösterin.
3. $(0, 1)$ elemanının mertebesinin 4 olduğunu ve $(0, 2)$ elemanının merkezde olduğunu elle gösterin.
:::

::: exercise exr:sdp-aut-v4 {level=2}
1. $V_4 = \{e, a, b, c\}$ grubunun her otomorfizmasının $a$, $b$ ve $c$ elemanlarını permüte ettiğini ve $a$, $b$, $c$ üzerindeki her permütasyonun bir otomorfizma verdiğini gösterin. $\operatorname{Aut}(V_4) \cong S_3$ olduğunu çıkarın.
2. @chk:sdp-extensions içindeki sonucu kullanarak $S_4 \cong V_4 \rtimes_\varphi S_3$ olduğunu gösterin. Burada $\varphi$ bu izomorfizmadır.
:::

::: exercise exr:sdp-wreath-action {level=2}
$G$ bir $X$ kümesi üzerinde etki etsin ve $H \leq S_n$ olsun. $(g, \sigma) \in G \wr H$ için ve $X$'in $i$ numaralı kopyasındaki bir $x$ noktası için şunu tanımlayın:
$$ (g, \sigma) \cdot (i, x) = (\sigma(i), \ g_{\sigma(i)} \cdot x) . $$

1. Bunun, $G \wr H$'nin $\{1, \dots, n\} \times X$ kümesi üzerindeki bir etki olduğunu gösterin.
2. $G$'nin $X$ üzerindeki etkisi sadık ise bu etkinin de sadık olduğunu gösterin.
3. $\mathbb{Z}/2 \wr S_n$ grubunun $S_{2n}$ içine gömüldüğünü çıkarın ve bunu `TestHyperoctahedral` testiyle karşılaştırın.
:::

::: exercise exr:sdp-normal-sylow {level=2}
$P$, sonlu bir $G$ grubunun normal bir Sylow $p$-alt grubu olsun ve $q \neq p$ bir asal için $[G : P] = q^b$ olsun. $G$'nin her Sylow $q$-alt grubunun $P$'nin bir tümleyeni olduğunu gösterin. Bunu, Sylow $p$-alt grubu normal olan $p^a q$ mertebeli bir gruba uygulayın.
:::

::: exercise exr:sdp-cube-rotations {level=2}
$R$, $B_3$ içindeki determinantı 1 olan matrislerin alt grubu, yani küpün dönmeleri olsun.

1. $-I$ matrisinin $B_3$'ün merkezinde olduğunu ve $\det(-I) = -1$ olduğunu gösterin.
2. $B_3$'ün, $R$ ile $\{I, -I\}$'nin iç direkt çarpımı olduğunu gösterin.
3. Küpün dönme grubu $S_4$'e izomorftur. $B_3 \cong S_4 \times \mathbb{Z}/2$ olduğunu çıkarın.
:::

::: exercise exr:sdp-rubik-positions {level=2}
@sec:sdp-wreath kısmındaki $G = K$ sonucunu kullanarak Rubik küpünün hangi konumlarına çözülmüş küpten ulaşılabileceğine karar verin. Her durumda adı geçmeyen her küçük küp kendi yerinde ve çevrilmemiş durumdadır.

1. Bir köşe $1$ kadar, başka bir köşe $2$ kadar bükülmüş.
2. On iki kenarın hepsi ters çevrilmiş.
3. İki köşe yer değiştirmiş.
4. İki köşe ve iki kenar yer değiştirmiş.
:::

::: exercise exr:sdp-coprime-split {level=3}
$G$, mertebesi $mn$ olan bir değişmeli grup olsun ve $\gcd(m, n) = 1$ olsun. $H = \{g \in G : g^m = e\}$ ve $K = \{g \in G : g^n = e\}$ alın.

1. $H$ ve $K$'nin alt grup olduğunu ve $H \cap K = \{e\}$ olduğunu gösterin.
2. $1 = um + vn$ yazın, burada $u$ ve $v$ tam sayıdır. $g = g^{um} g^{vn}$ olduğunu ve $g^{um} \in K$, $g^{vn} \in H$ olduğunu gösterin. Böylece $G = HK$ olur.
3. Cauchy teoremini kullanarak $|H| = m$ ve $|K| = n$ olduğunu gösterin.
:::

::: exercise exr:sdp-projection {level=3}
$G = N \rtimes_\varphi H$ olsun. Aşağıdakilerin denk olduğunu gösterin.

1. $\varphi$ etkisi aşikârdır: her $h$ için $\varphi_h$ birim dönüşümdür.
2. $\{(e, h) : h \in H\}$ alt grubu $G$ içinde normaldir.
3. $(n, h) \mapsto n$ dönüşümü $G$'den $N$'ye bir homomorfizmadır.

$G$'nin ancak ve ancak $\varphi$ aşikâr ise $N$ ve $H$ kopyalarının iç direkt çarpımı olduğu sonucunu çıkarın.
:::

::: exercise exr:sdp-eight-by-two {level=3}
$a \in U(8)$ için $G_a = \mathbb{Z}/8 \rtimes \mathbb{Z}/2$ olsun ve çarpım $(n, h)(n', h') = (n + a^h n', h + h')$ ile verilsin.

1. $(n, 1)^2 = ((1 + a) n, 0)$ olduğunu gösterin.
2. $a = 1, 3, 5, 7$ için $G_a$ içindeki 2 mertebeli elemanları sayın.
3. $a = 1, 3, 5, 7$ için $G_a$'nın merkezini bulun.
4. Bu dört grubun hiçbir ikisinin izomorf olmadığını çıkarın.
:::

::: exercise exr:sdp-many-factors {level=3}
$H_1, \dots, H_k$, $G$'nin normal alt grupları olsun ve $G = H_1 H_2 \cdots H_k$ olsun. Her $i$ için şu eşitliğin sağlandığını varsayın:
$$ H_i \cap H_1 \cdots H_{i-1} H_{i+1} \cdots H_k = \{e\} . $$
$(h_1, \dots, h_k) \mapsto h_1 h_2 \cdots h_k$ dönüşümünün $H_1 \times \dots \times H_k$'dan $G$'ye bir izomorfizma olduğunu gösterin. Her $i \neq j$ için $H_i \cap H_j = \{e\}$ koşulunun yeterli olmadığını $V_4$ içinde bir örnekle gösterin.
:::

::: exercise exr:sdp-sylow-symmetric {level=3}
$S_9$ içinde $a = (1\ 2\ 3)$, $b = (4\ 5\ 6)$, $c = (7\ 8\ 9)$ ve $d = (1\ 4\ 7)(2\ 5\ 8)(3\ 6\ 9)$ olsun ve $P = \langle a, b, c, d \rangle$ alın.

1. $d a d^{-1} = b$ ve $d b d^{-1} = c$ olduğunu ve $P \cong \mathbb{Z}/3 \wr \mathbb{Z}/3$ olduğunu gösterin.
2. $|P| = 81$ olduğunu ve $P$'nin $S_9$'un bir Sylow 3-alt grubu olduğunu gösterin.
3. $ad$ elemanının 9-devir olduğunu gösterin.
4. $P$'nin merkezinin mertebesi 3 olan $\langle abc \rangle$ olduğunu gösterin.
:::

::: exercise exr:sdp-order-eight {level=3}
$G$, mertebesi 8 olan bir grup olsun. $G$'nin $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$, $(\mathbb{Z}/2)^3$, $D_4$ ve $Q_8$ gruplarından birine izomorf olduğunu aşağıdaki gibi gösterin.

1. $G$ içinde mertebesi 8 olan bir eleman varsa $G$ devirlidir. $e$ dışındaki her elemanın mertebesi 2 ise $G$'nin değişmeli olduğunu ve $G \cong (\mathbb{Z}/2)^3$ olduğunu gösterin.
2. Aksi hâlde $a$'nın mertebesi 4 olsun ve $b \notin \langle a \rangle$ alın. $b a b^{-1} \in \{a, a^{-1}\}$ ve $b^2 \in \{e, a^2\}$ olduğunu gösterin.
3. Dört durumun her birinde $G$'yi belirleyin. $b a b^{-1} = a$ ve $b^2 = a^2$ durumunda $b$ yerine $ab$ alın.
:::

::: exercise exr:sdp-schur-zassenhaus-abelian {level=4 source=rotman1995}
$N$ değişmeli olduğunda Schur-Zassenhaus teoremini ispatlayın. $|N| = m$ ve $[G : N] = k$ olsun ve $\gcd(m, k) = 1$ olsun. Bir transversal, $N$'nin her $Q$ yan kümesinde tek bir $s_Q$ elemanı bulunan bir $S$ kümesidir. $S$ ve $T$ transversalleri için $d(S, T) = \prod_Q s_Q t_Q^{-1}$ alın; bu, $N$ içinde bir çarpımdır.

1. $d(S, T) \, d(T, U) = d(S, U)$ olduğunu ve $n \in N$ için $d(nS, S) = n^k$ olduğunu gösterin.
2. $d(S, T) = e$ olduğunda $S$ ile $T$'ye denk deyin. $d(gS, gT) = g \, d(S, T) \, g^{-1}$ eşitliğini kullanarak $G$'nin bu sınıflar üzerinde soldan çarpmayla etki ettiğini gösterin.
3. $\gcd(m, k) = 1$ koşulunu kullanarak $N$'nin sınıflar üzerinde serbest ve geçişli olarak etki ettiğini gösterin.
4. Bir sınıfın sabitleyeninin $N$'nin bir tümleyeni olduğunu gösterin.
:::

::: exercise exr:sdp-order-twelve {level=4 source=dummitfoote2004}
İzomorfizma farkıyla mertebesi 12 olan tam olarak beş grup olduğunu gösterin.

1. Sylow 3-alt grubu normal ise @ex:sdp-order-12 örneğini kullanın ve orada bulunan dört grubun farklı olduğunu gösterin.
2. Normal değilse dört Sylow 3-alt grubu olduğunu, bunların dışındaki elemanların normal bir Sylow 2-alt grubu $V$ oluşturduğunu, aşikâr olmayan bir etkiyle $G \cong V \rtimes \mathbb{Z}/3$ olduğunu ve $V \cong V_4$ olduğunu gösterin.
3. $\mathbb{Z}/3$'ün $V_4$ üzerindeki aşikâr olmayan bütün etkilerinin izomorf gruplar verdiğini ve $A_4$'ün bunlardan biri olduğunu gösterin.
:::

::: exercise exr:sdp-sylow-iterated {level=4 source=kaloujnine1948}
$p$ bir asal olsun. $P_1 = \langle (1\ 2\ \cdots\ p) \rangle \leq S_p$ alın ve $P_k = P_{k-1} \wr \mathbb{Z}/p$ grubu, @exr:sdp-wreath-action alıştırmasındaki gibi, her biri $p^{k-1}$ noktalı $p$ blok üzerinde etki etsin.

1. $|P_k| = p^{1 + p + \dots + p^{k-1}}$ olduğunu gösterin.
2. $(p^k)!$ sayısını bölen en büyük $p$ kuvvetinin $p^{1 + p + \dots + p^{k-1}}$ olduğunu gösterin ve $P_k$'nin $S_{p^k}$'nın bir Sylow $p$-alt grubu olduğunu çıkarın.
3. $n = a_0 + a_1 p + \dots + a_r p^r$ sayısını $p$ tabanında yazın. Ayrık nokta kümeleri üzerinde, her $i$ için $P_i$'nin $a_i$ kopyasının çarpımının $S_n$'nin bir Sylow $p$-alt grubu olduğunu gösterin. Burada $P_0$, tek nokta üzerindeki aşikâr gruptur.
:::
