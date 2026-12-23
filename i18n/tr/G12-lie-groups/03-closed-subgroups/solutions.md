---
title: "Cevaplar ve çözümler"
source: content/G12-lie-groups/03-closed-subgroups/solutions.md
source_hash: "1c775054"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gsub-opening
1. $(t, 3t/5)$ noktası ilk kez $t = 5$ için $\mathbb{Z}^2$ içindedir. Demek ki doğru birinci yönde $5$ kez, ikinci yönde $3$ kez dolanır.
2. $n = 12$; yüksekliği $-0.0294$'tür.
3. Kapalı değildir. Kapanışı, bütün $(t, 0)$'ların çemberidir.
:::

::: answer chk:gsub-closed
1. Son adımda. $\exp(m_kX_k)$ elemanları $H$ içindedir ve $H$ kapalı olduğundan $\exp(tX)$ limitleri de $H$ içindedir.
2. $\operatorname{Ad}(s)X = sXs^{-1} = X$, $X$'in $\operatorname{diag}(1, 1, 2)$ ile değişmeli olduğunu söyler. Demek ki $X$'in bir $2 \times 2$ bloğu ve bir $1 \times 1$ bloğu vardır ve boyut $5$'tir.
3. @eq:gsub-slice gereğince $H \cap W = \{e\}$'dir, dolayısıyla ötelemeyle $H$'nin her noktasının, $H$'nin başka hiçbir noktasını içermeyen bir komşuluğu vardır. Kompakt bir $C$ kümesi için $C \cap H$ kümesi, $H$ kapalı olduğundan kompakttır. Noktalarının her biri onun içinde açıktır, dolayısıyla bu küme sonludur.
:::

::: answer chk:gsub-lie-subgroups
1. Örneğin $\{ (t, \sqrt 2 \, t) : |t| < 1/2 \}$. Bu küme $(0, 0)$'ı içerir ve $T^2$'nin $(0, 0)$'ı içeren her açık kümesi, doğrunun $|t| \ge 1$ olan dönüşlerini içerir.
2. Evet. Sayılabilirdir, dolayısıyla ayrık bir uzay olarak, sayılabilir tabanı olan ve boyutu $0$ olan bir manifolddur. İçerme dönüşümü bir daldırmadır ve Lie cebiri $0$'dır.
3. $F(K)$ bir Lie alt grubudur ve $K$'nin sayılabilir bir tabanı vardır, çünkü onu sonlu sayıda harita örter. $F(K)$ kompakttır, dolayısıyla kapalıdır. @prop:gsub-embedded-closed gereğince gömülüdür.
:::

::: answer chk:gsub-quotients
1. Bir yan küme, determinantı aynı olan bütün matrislerden oluşur. Boyut $1$'dir ve grup, $\det$ ve @cor:gsub-quotient-group sonucunun 2. maddesi gereğince $\mathbb{R}^\times$'tir.
2. $\mathfrak{h} = \mathfrak{g}$'dir, dolayısıyla $G/H$'nin boyutu $0$'dır. Noktaların ayrık bir kümesidir.
3. $\mathbb{C}^*$'dan $\mathbb{R}_{>0}$ üzerine giden $z \mapsto |z|$ homomorfizması.
:::

::: answer chk:gsub-orbits
1. $e_1$'in sabitleyeni, birinci sütunu $e_1$ olan matrislerden oluşur. Boyutu $2$'dir ve $\mathbb{R}^2 \setminus \{0\}$ yörüngesinin boyutu $4 - 2 = 2$'dir. Doğrunun sabitleyeni üst üçgen matrislerden oluşur. Boyutu $3$'tür ve yörüngenin, yani projektif doğrunun boyutu $1$'dir.
2. İki bileşeni olan $O(n)$'dir.
3. $16 - 4 - 1 - 1 = 10$.
:::

::: answer chk:gsub-bundles
1. $\pi_1(SU(2)) \to \pi_1(SO(3)) \to \pi_0(H) \to \pi_0(SU(2))$ parçası $1 \to \pi_1(SO(3)) \to \{\pm I\} \to 1$'dir. Demek ki $\pi_1(SO(3))$'ün iki elemanı vardır.
2. $\pi_1(G/H) \to \pi_0(H) \to \pi_0(G)$ parçasının iki ucunda da aşikâr gruplar vardır. Demek ki $\pi_0(H)$ aşikârdır.
3. $(m, h) \mapsto s(m)h$ dönüşümü pürüzsüzdür. Tersi olan $g \mapsto \big( \pi(g), s(\pi(g))^{-1}g \big)$ de pürüzsüzdür.
:::

::: answer chk:gsub-pi1
1. Küre $S^2$'dir ve @lem:gsub-sphere-maps için $m \ge 3$ gerekir. Demek ki $\pi_1(SO(2)) \to \pi_1(SO(3))$ örtendir ama birebir değildir.
2. @prop:fgrp-product gereğince $\mathbb{Z} \times \mathbb{Z}/2$.
3. $V_2(\mathbb{C}^3) = SU(3)/SU(1) = SU(3)$.
:::

::: answer chk:gsub-polar
1. $A^*A = 4I$'dır, dolayısıyla $P = 2I$ ve $k = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$'dir. $ke^X$ biçiminde $X = (\ln 2)I$'dır.
2. Koşullar $\det A - 1$'in gerçek kısmı ile sanal kısmıdır ve $\det A^* = \overline{\det A}$'dır. Demek ki @thm:gsub-polar, @thm:gsub-pi1-classical gereğince basit bağlantılı olan $K = SU(n)$ ile uygulanır.
3. $K = U(1) \times U(1)$'dir, yani köşegen üniter matrislerdir. Demek ki $\pi_1(U(1, 1)) \cong \mathbb{Z}^2$'dir.
:::

::: answer chk:gsub-computing
1. $X_iv = e_i \times v$'dir. Bu vektörler $v^\perp$ düzlemini gerer, dolayısıyla boyut $2$'dir.
2. $(A^*)^{-1} = A$'dır, dolayısıyla $X_1 = A$ olur ve program bir adım sonra durur.
3. $X_1 = \frac12(a + 1/a)I$'dır ve hata $\frac12(a + 1/a) - 1 = (a - 1)^2/(2a)$'dır. Burada $\tau = |a - 1|/(a + 1)$ ve $2\tau^2/(1 - \tau^2) = 2(a - 1)^2/(4a)$'dır; bu da aynısıdır.
:::

## Alıştırmalar

::: solution exr:gsub-slopes
$(t, t/2)$ noktası ancak ve ancak $t$, $2$'nin bir katı ise $\mathbb{Z}^2$ içindedir. Demek ki eğimi $1/2$ olan doğru, uzunluğu $\sqrt{4 + 1} = \sqrt 5$ olan bir çemberdir ve kendi kapanışıdır. $\pi$ sayısı rasyonel değildir, dolayısıyla $1$ modülünde $n\pi$ yükseklikleri birbirinden farklıdır. @ex:gsub-closures içindeki argüman yalnızca bunu kullanmıştı, dolayısıyla eğimi $\pi$ olan doğrunun kapanışı $T^2$'dir.
:::

::: solution exr:gsub-stiefel-dimensions
$\dim O(4) - \dim O(2) = 6 - 1 = 5$ ve $\dim U(3) - \dim U(1) = 9 - 1 = 8$'dir. Sayarak: gerçek bir $4 \times 2$ matrisin $8$ elemanı vardır ve $A^{\mathsf{T}}A = I$, simetrik $A^{\mathsf{T}}A$ matrisi için $3$ denklem verir. Karmaşık bir $3 \times 2$ matrisin $12$ gerçek elemanı vardır. Hermitsel $A^*A$ matrisi $1 + 1 + 2 = 4$ gerçek denklem verir.
:::

::: solution exr:gsub-su3-so3
$SO(3)$, $SU(3)$ içinde kapalıdır, dolayısıyla $SU(3)/SO(3)$, boyutu $8 - 3 = 5$ olan bir manifolddur. Kompakt bir uzayın görüntüsüdür, dolayısıyla kompakttır. Teğet uzay $\mathfrak{su}(3)/\mathfrak{so}(3)$'tür. $A, B$ gerçek olmak üzere bir $X = A + iB$ matrisi, ancak ve ancak $A$ çarpık simetrik ve $B$, izi $0$ olan simetrik bir matris ise $\mathfrak{su}(3)$ içindedir. Demek ki teğet uzay, izi $0$ olan gerçek simetrik $B$ matrislerinin uzayına izomorftur.
:::

::: solution exr:gsub-stabilizers-so3
$Ae_3 = e_3$ ise $A$, $e_3^\perp$ düzlemini kendisine gönderir ve $B \in SO(2)$ olmak üzere $A = \operatorname{diag}(B, 1)$'dir. $SO(3)/SO(2)$ bölüm uzayı $S^2$ yörüngesidir. $A$ doğruyu kendisine gönderiyorsa $\varepsilon = \pm 1$, $B \in O(2)$ ve $\det B = \varepsilon$ olmak üzere $A = \operatorname{diag}(B, \varepsilon)$'dur. Demek ki sabitleyen $O(2)$'ye izomorftur. Bölüm uzayı, $0$'dan geçen doğruların kümesi, yani $\mathbb{R}P^2$ projektif düzlemidir.
:::

::: solution exr:gsub-hausdorff
$H$ kapalı ise @thm:gsub-quotient teoremini kullanın. $G/H$ bir Hausdorff uzayı ise $eH$ noktası kapalı bir kümedir. $\pi$ dönüşümü süreklidir, dolayısıyla $H = \pi^{-1}(eH)$ kapalıdır.
:::

::: solution exr:gsub-connected-quotient
$H$ ve $G/H$ bağlantılı olsun. @thm:gsub-exact-sequence teoreminin $\pi_0(H) \to \pi_0(G) \to \pi_0(G/H)$ dizisinde ilk ve son kümenin birer elemanı vardır. Demek ki $\pi_0(G)$'nin her elemanı taban noktasına gider ve $\pi_0(H)$'den gelir. Dolayısıyla $\pi_0(G)$'nin yalnız bir elemanı vardır. Karşıtı $H$ için yanlıştır: $\mathbb{Z} \subset \mathbb{R}$ bağlantılı değildir. $G/H$ için doğrudur, çünkü $G/H$, $G$'nin sürekli görüntüsüdür.
:::

::: solution exr:gsub-complex-structures
$J$, $J^2 = -I$ olan ortogonal bir dönüşüm olsun. O zaman $J^{\mathsf{T}} = J^{-1} = -J$'dir. Demek ki $u = Je_1$, $u \cdot e_1 = 0$ olan bir birim vektördür, yani $e_1^\perp = \mathbb{R}^3$ içindeki $S^2$ küresinin bir noktasıdır. $J$, $e_1$ ile $u$'nun $E$ düzlemini kendisine, dolayısıyla $E^\perp$'i kendisine gönderir. $E^\perp$ üzerinde, iki yönden birinde $90^\circ$'lik bir dönmedir. $w \in E^\perp$ olmak üzere $e_1, u, w, Jw$ tabanının yönlendirmesi, bu yönlerden yalnız biri için $\mathbb{R}^4$'ünkidir. Demek ki her $u \in S^2$ için doğru yönlendirmeli yalnız bir $J$ vardır.

$\mathcal{J}$ bu $J$'lerin kümesi olsun. $\mathbb{R}^4$'ün $e_1$'i sabit bırakan dönmelerinin $SO(3)$ grubu $\mathcal{J}$ üzerinde $AJA^{-1}$ ile etki eder ve $J \mapsto Je_1$ dönüşümü $AJA^{-1}e_1 = A(Je_1)$ eşitliğini sağlar. $SO(3)$, $S^2$ üzerinde geçişli ve dönüşüm birebir örten olduğundan $SO(3)$, $\mathcal{J}$ üzerinde de geçişlidir. $J$ ile $Je_1$'in sabitleyenleri eşittir. Demek ki @prop:gsub-orbit gereğince $\mathcal{J}$, kompakt bir yörünge olarak matrislerin uzayının gömülü bir altmanifoldudur ve $\mathcal{J} \cong SO(3)/SO(2) \cong S^2$'dir. $\mathbb{R}^4$'ün bir yansıması $\mathcal{J}$'yi öteki yönlendirmenin kümesine taşır. Bütün ortogonal $J$'lerin uzayı iki ayrık kürenin birleşimidir.
:::

::: solution exr:gsub-opq-compact
$\operatorname{diag}(B, C)$ matrislerinin $K = O(p) \times O(q)$ grubu kompakt bir alt gruptur. $L \supseteq K$ kompakt bir alt grup ve $A \in L$ olsun. $R = \operatorname{diag}(-I_p, I_q) = -I_{p,q}$, $K$ içindedir. $A^{\mathsf{T}}I_{p,q}A = I_{p,q}$'dan $A^{-1} = I_{p,q}A^{\mathsf{T}}I_{p,q}$ elde ederiz. Demek ki $B = RA^{-1}RA = A^{\mathsf{T}}A$, $L$ içindedir. Bu matris pozitif tanımlıdır. Bir $\lambda \ne 1$ özdeğeri olsaydı $m \in \mathbb{Z}$ olmak üzere $B^m \in L$ kuvvetleri sınırsız olurdu. Demek ki $A^{\mathsf{T}}A = I$'dır. O zaman $A$, $I_{p,q}$ ile değişmelidir ve @cor:gsub-components ispatındaki gibi $A \in K$'dir.
:::

::: solution exr:gsub-gl-pi1
@thm:gsub-polar gereğince $GL(n, \mathbb{R}) \cong O(n) \times \mathfrak{p}$'dir; burada $\mathfrak{p}$ simetrik matrislerin uzayıdır. Birim bileşen $SO(n) \times \mathfrak{p}$'dir. @thm:gsub-pi1-classical gereğince temel grubu $n = 1$ için aşikâr, $n = 2$ için $\mathbb{Z}$ ve $n \ge 3$ için $\mathbb{Z}/2$'dir.
:::

::: solution exr:gsub-frames
$T^1S^2$, $V_2(\mathbb{R}^3)$ Stiefel manifoldudur, yani ortonormal vektörlerin $(p, v)$ çiftlerinin kümesidir. $SO(3)$ grubu geçişli olarak etki eder. $A$, $p$ ve $v$'yi sabit bırakıyorsa $p \times v$'yi de sabit bırakır ve $A = I$'dır. Demek ki @prop:gsub-orbit gereğince $A \mapsto (Ae_1, Ae_2)$ bir $SO(3) \to T^1S^2$ difeomorfizmasıdır.

$(p, v) \mapsto p$ dönüşümü $A \mapsto Ae_1$'dir ve bu, $SO(2)$ gruplu bir asli demettir. $s$ sürekli bir sağ ters olsun. O zaman $(p, h) \mapsto s(p)h$, tersi $A \mapsto (Ae_1, s(Ae_1)^{-1}A)$ olan bir $S^2 \times SO(2) \to SO(3)$ homeomorfizmasıdır. Ama $\pi_1(S^2 \times SO(2)) \cong \mathbb{Z}$ ve $\pi_1(SO(3)) \cong \mathbb{Z}/2$'dir; bu bir çelişkidir. $S^2$ üzerinde sürekli bir $X$ vektör alanının hiç sıfırı olmasaydı $p \mapsto (p, X(p)/|X(p)|)$ böyle bir dönüşüm olurdu. Demek ki $S^2$ üzerindeki her sürekli vektör alanının bir sıfırı vardır.
:::

::: solution exr:gsub-so12
Grup $c = x_0^2 - x_1^2 - x_2^2$'yi korur. @thm:gsub-polar gereğince onu $K = S(O(1) \times O(2))$ ile $e^X$ boost dönüşümleri üretir. $D = \operatorname{diag}(-1, 1, -1)$ matrisi $SO(1, 2)$ içindedir. $(x_1, x_2)$'nin dönmeleri ve boost dönüşümleri her noktayı $x_2 = 0$ olan bir noktaya, sonra da $x_0, x_1$ düzleminin bir hiperbolü ya da bir ışını boyunca hareket ettirir. Demek ki şu yörüngeleri buluruz:

| yörünge | nokta | sabitleyen |
| --- | --- | --- |
| $\{0\}$ | $0$ | $SO(1, 2)$ |
| $c > 0$, iki yaprak birlikte | $(\sqrt c, 0, 0)$ | $SO(2)$ |
| $c = 0$, $0$ çıkarılmış koni | $(1, 1, 0)$ | $\mathbb{R}$ |
| $c < 0$, tek yapraklı | $(0, 0, \sqrt{-c})$ | $SO(1, 1)$ |

$D$ matrisi iki yaprağın yerini ve iki yarım koninin yerini değiştirir. $(\sqrt c, 0, 0)$'ı sabit bırakan bir matris $x_0 = 0$ düzlemini kendisine gönderir, dolayısıyla $B \in SO(2)$ olmak üzere $\operatorname{diag}(1, B)$'dir. $(0, 0, \sqrt{-c})$'yi sabit bırakan bir matris, $B \in SO(1, 1)$ olmak üzere $\operatorname{diag}(B, 1)$'dir. $A$, $v = (1, 1, 0)$'ı sabit bıraksın. O zaman $A$, $v$ ve $e_2$ ile gerilen $v^\perp$ düzlemini kendisine gönderir ve $\varepsilon = \pm 1$ olmak üzere $Ae_2 = \varepsilon e_2 + sv$'dir. $w = (1, -1, 0)$ olsun. $Aw$'nin kendisiyle, $v$ ile ve $Ae_2$ ile çarpımları $0$, $2$ ve $0$'dır. $Aw = \alpha v + \beta w + \gamma e_2$ için ikincisi $\beta = 1$, üçüncüsü $\gamma = 2\varepsilon s$ ve birincisi $4\alpha = \gamma^2$ verir. Demek ki $\alpha = s^2$'dir ve $\det A = \varepsilon$, $\varepsilon = 1$ verir. Bu matrisler, $s$ parametresiyle, $\mathbb{R}$'ye izomorf bir grup oluşturur.

Birim bileşen yaprakların yerini değiştirmez. Yörüngeleri $\{0\}$, $c > 0$ için tek tek yapraklar, iki yarım koni ve $c < 0$ olan hiperboloitlerdir. Bu sonuncular için sabitleyen, $SO(1, 1)$'in $\mathbb{R}$'ye izomorf olan birim bileşenidir. Tablodaki diğer sabitleyenler, $c = 0$ için $0$ noktasındaki dışında, birim bileşenin içindedir.
:::

::: solution exr:gsub-sp-u
$A \in Sp(2n, \mathbb{R}) \cap O(2n)$ olsun. $A^{\mathsf{T}}J_nA = J_n$ ve $A^{\mathsf{T}} = A^{-1}$ eşitliklerinden $J_nA = AJ_n$ elde ederiz. $\mathbb{R}^{2n}$'nin bir vektörünü $(x, y)$ olarak yazın ve onu $x + iy \in \mathbb{C}^n$ ile özdeşleştirin. O zaman $J_n(x, y) = (y, -x)$, $-i$ ile çarpımdır. Demek ki $J_n$ ile değişmeli olan ortogonal matrisler, $|x|^2 + |y|^2$'yi koruyan karmaşık doğrusal dönüşümlerdir, yani $U(n)$'dir. Tersine, böyle her dönüşüm $A^{\mathsf{T}}J_nA = J_n$ eşitliğini sağlar. $Sp(2n, \mathbb{R})$ grubu polinom denklemleriyle verilir ve $A \mapsto A^{\mathsf{T}}$ altında değişmez. Demek ki @thm:gsub-polar gereğince $K = U(n)$ maksimal bir kompakt alt gruptur ve $Sp(2n, \mathbb{R}) \cong U(n) \times \mathfrak{p}$'dir. Dolayısıyla bağlantılıdır ve temel grubu $\pi_1(U(n)) \cong \mathbb{Z}$'dir. Son olarak $\dim \mathfrak{p} = n(2n + 1) - n^2 = n^2 + n$'dir.
:::

::: solution exr:gsub-lagrangian
Bir $L$ Lagrange alt uzayı üzerinde $v^*w$ formu gerçektir. Demek ki $L$ gerçek uzayının bir ortonormal tabanı, $\mathbb{C}^n$'nin $\mathbb{C}$ üzerinde bir ortonormal tabanıdır ve $L = g\mathbb{R}^n$ olan bir $g \in U(n)$ vardır. Tersine her $g\mathbb{R}^n$ bir Lagrange alt uzayıdır. Demek ki $U(n)$ geçişli olarak etki eder. $\mathbb{R}^n$'yi kendisine gönderen bir üniter matris gerçektir, dolayısıyla $\mathbb{R}^n$'nin sabitleyeni $O(n)$'dir ve $\Lambda(n) = U(n)/O(n)$'dir.

$SU(n)$ basit bağlantılıdır ve $SO(n)$ bağlantılıdır. $\pi_1(SU(n)) \to \pi_1(SU(n)/SO(n)) \to \pi_0(SO(n))$ tam dizisi gereğince $SU(n)/SO(n)$ uzayı basit bağlantılıdır.

$h \in O(n)$ için $(\det h)^2 = 1$'dir. Demek ki $d(gO(n)) = (\det g)^2$ iyi tanımlı pürüzsüz bir $d \colon \Lambda(n) \to U(1)$ dönüşümüdür. $0 \le t \le 1$ olmak üzere $\operatorname{diag}(e^{i\pi t}, 1, \dots, 1)$ yolu $O(n)$ içinde biter. $\Lambda(n)$ içinde $d = e^{2\pi it}$ olan bir ilmek verir. Demek ki $d_* \colon \pi_1(\Lambda(n)) \to \mathbb{Z}$ örtendir.

Bu dönüşüm birebirdir. $\gamma$, taban noktasında $d_*[\gamma] = 0$ olan bir ilmek olsun ve $g$, $\gamma$'nın $U(n)$'ye $g(0) = I$ olan bir yükseltmesi olsun. O zaman sürekli bir $\varphi$ ile $(\det g(t))^2 = e^{i\varphi(t)}$ ve $\varphi(0) = \varphi(1) = 0$'dır. $\det g(0) = 1$ olduğundan $\det g(t) = e^{i\varphi(t)/2}$'dir. $g_s(t) = g(t)\operatorname{diag}(e^{-is\varphi(t)/2}, 1, \dots, 1)$ alın. $g_s(t)$'nin yan kümeleri, $\gamma$'dan $g_1$'in ilmeğine bir ilmek homotopisi oluşturur, ayrıca $g_1(t) \in SU(n)$ ve $g_1(1) = g(1) \in SO(n)$'dir. Demek ki $\gamma$, $SU(n)/SO(n)$'nin bir ilmeğinin görüntüsüne homotoptur ve bu ilmek bir noktaya büzülebilir. Dolayısıyla $\pi_1(\Lambda(n)) \cong \mathbb{Z}$'dir.
:::

::: solution exr:gsub-transitive-subgroup
$L$ kapalı bir alt gruptur, dolayısıyla bir Lie grubudur ve $G/H$ üzerinde pürüzsüz olarak etki eder. $g \in G$ için bir $l \in L \cap gH$ vardır ve o zaman $l \cdot eH = gH$'dir. Demek ki etki geçişlidir. $eH$'nin $L$ içindeki sabitleyeni $L \cap H$'dir. @prop:gsub-orbit önermesinin 3. maddesi gereğince $L/(L \cap H) \to G/H$ bir difeomorfizmadır. Bu ispat $G$'nin kompakt olduğunu kullanmadı.

$H$, bir $e$ birim vektörünün sabitleyeni olmak üzere @eq:gsub-stiefel ile verilen küreleri alın. Bir $L$ alt grubu, ancak ve ancak küre üzerinde geçişli ise $H$'nin her yan kümesiyle kesişir.

1. $n \ge 2$ için $G = SO(2n)$ ve $L = SU(n)$: $S^{2n-1} = SO(2n)/SO(2n - 1) = SU(n)/SU(n - 1)$.
2. $n \ge 1$ için $G = SO(4n)$ ve $L = Sp(n)$: $S^{4n-1} = SO(4n)/SO(4n - 1) = Sp(n)/Sp(n - 1)$.
3. $n \ge 2$ için $G = SU(2n)$ ve $L = Sp(n)$: $S^{4n-1} = SU(2n)/SU(2n - 1) = Sp(n)/Sp(n - 1)$.
:::

::: solution exr:gsub-sphere-groups
1\. $SO(n)$, $n \ge 2$ için $S^{n-1}$ üzerinde geçişlidir ve sabitleyen $SO(n - 1)$'dir. $SO(1)$ aşikârdır ve $S^0$'ın iki noktası vardır. $SU(n)$, $n \ge 2$ için $S^{2n-1}$ üzerinde geçişlidir ve sabitleyen $SU(n - 1)$'dir. $SU(1)$ aşikârdır ve $S^1$ bir nokta değildir. $Sp(n)$, bütün $n \ge 1$ için $S^{4n-1}$ üzerinde geçişlidir ve sabitleyen $Sp(n - 1)$'dir. Etkilerin geçişli olduğunun ispatı @sec:gsub-orbits kısmındadır: $v$'yi bir ortonormal tabana tamamlayın ve determinantın $1$ olması gerekiyorsa son vektörü değiştirin.

2\. $E$, $x \in \mathbb{R}$ ve $y \in \mathbb{H}$ olmak üzere $M = \begin{pmatrix} x & y \\ \bar y & -x \end{pmatrix}$ matrislerinin, boyutu $5$ olan gerçek uzayı olsun. O zaman $M^2 = (x^2 + |y|^2)I$'dır. Bir $v = (a, b) \in \mathbb{H}^2$ birim vektörü için
$$ 2vv^* - I = \begin{pmatrix} |a|^2 - |b|^2 & 2a\bar b \\ 2b\bar a & |b|^2 - |a|^2 \end{pmatrix} $$
matrisi, $x^2 + |y|^2 = (|a|^2 + |b|^2)^2 = 1$ olmak üzere $E$ içindedir. $E$'nin her $(x, y)$ birim vektörü bu biçimde ortaya çıkar. $x \ne -1$ için $a = \sqrt{(1 + x)/2}$ ve $b = \bar y/(2a)$ alın, $x = -1$ için $a = 0$ ve $b = 1$ alın. $g \in Sp(2)$ için $g(2vv^* - I)g^* = 2(gv)(gv)^* - I$'dır. Demek ki $Sp(2)$, $E$'nin $S^4$ birim küresi üzerinde etki eder ve $v$ birim vektörleri üzerinde geçişli olduğundan bu etki de geçişlidir. $2e_1e_1^* - I = \operatorname{diag}(1, -1)$'in sabitleyeni, bu matrisle değişmeli olan $g$'lerden, yani köşegen matrislerden oluşur. Bu, $Sp(1) \times Sp(1)$'dir ve $10 - 6 = 4$'tür.

3\. @prop:gsub-orbit gereğince $G/H \cong S^m$'dir. $m \ge 3$ için $\pi_1(S^m)$ grubu aşikârdır ve her $S^2 \to S^m$ dönüşümü bir sabit dönüşüme homotoptur (@lem:gsub-sphere-maps). Demek ki @thm:gsub-exact-sequence şu tam dizileri verir:
$$ 1 \to \pi_1(H) \to \pi_1(G) \to 1 , \qquad 1 \to \pi_0(H) \to \pi_0(G) = 1 . $$
Dolayısıyla $H$ bağlantılıdır ve $\pi_1(H) \cong \pi_1(G)$'dir. $G = T^n = \mathbb{R}^n/\mathbb{Z}^n$ olsun. $\mathfrak{h} \subseteq \mathbb{R}^n$, $H$'nin Lie cebiri olsun. $\exp \colon \mathfrak{h} \to H$ dönüşümü bir homomorfizmadır ve @thm:gexp-abelian gereğince örtendir. Demek ki $\Lambda = \mathfrak{h} \cap \mathbb{Z}^n$ olmak üzere $H \cong \mathfrak{h}/\Lambda$'dır. $\mathfrak{h}$ uzayı basit bağlantılıdır. Demek ki $\mathfrak{h} \to \mathfrak{h}/\Lambda$'nın tam dizisi $\Lambda \cong \pi_1(H) \cong \pi_1(T^n) \cong \mathbb{Z}^n$ verir. O zaman $\Lambda \subseteq \mathbb{Z}^n$'nin, $\mathbb{Z}$ üzerinde bağımsız $n$ elemanı vardır. Bunlar $\mathbb{R}$ üzerinde de bağımsızdır, çünkü determinantları $0$ değildir. Demek ki $\mathfrak{h} = \mathbb{R}^n$ ve $H = G$'dir, dolayısıyla $G/H$ bir noktadır ve $S^m$ değildir.
:::

::: solution exr:gsub-arcwise
Alıştırmadaki gibi bir $c$ eğrisine $H$-eğrisi deyin ve $\mathfrak{h}$ bütün $c'(0)$'ların kümesi olsun.

*$\mathfrak{h}$ bir alt cebirdir.* $c, d$ birer $H$-eğrisi ise $c(t)d(t)$ de öyledir ve $0$'daki türevi $c'(0) + d'(0)$'dır. $c(t)^{-1}$ eğrisi $-c'(0)$ verir. $\lambda > 0$ için $\varphi \colon [0, 1] \to [0, 1]$ pürüzsüz olsun ve $0$'ın yakınında $\varphi(t) = \lambda t$ olsun. O zaman $c(\varphi(t))$, $\lambda c'(0)$ verir. Demek ki $\mathfrak{h}$ bir vektör uzayıdır. $h \in H$ için $hd(t)h^{-1}$ eğrisi $\operatorname{Ad}(h)\mathfrak{h} \subseteq \mathfrak{h}$ verir. Demek ki $\operatorname{Ad}(c(s))d'(0)$, $\mathfrak{h}$ içinde bir eğridir. @thm:gliea-ad gereğince $s = 0$'daki türevi $[c'(0), d'(0)]$'dır, dolayısıyla bu da $\mathfrak{h}$ içindedir.

Bölüm 4'ün tam olarak ispatladığı @prop:lgp-subalgebra gereğince $G$'nin, Lie cebiri $\mathfrak{h}$ olan bağlantılı bir $H'$ Lie alt grubu vardır. $H = H'$ olduğunu gösteriyoruz.

*$H \subseteq H'$.* $c$ bir $H$-eğrisi olsun. $t < 1$ için $s \mapsto c(t)^{-1}c(t + s)$ eğrisinin değerleri $H$ içindedir ve eğri $e$'de başlar. Yukarıdaki gibi bir parametre değişiminden sonra bir $H$-eğrisidir. Demek ki $X(t) = d(L_{c(t)^{-1}})c'(t)$ vektörü $\mathfrak{h}$ içindedir. $t = 1$ için bu, süreklilikle geçerlidir. $H'$ Lie grubunda $u(0) = e$ ile $u'(t) = d(L_{u(t)})X(t)$ denklemini ele alın. Çözümleri, başlangıç noktasına bağlı olmayan süreler boyunca vardır, çünkü sol ötelemeler çözümleri çözümlere taşır ve $[0, 1]$ kompakttır. Demek ki $u$, $[0, 1]$ üzerinde vardır. $G$ içinde $u$ ve $c$ eğrileri aynı başlangıçla aynı denklemi çözer, dolayısıyla @lem:gexp-left-velocity lemmasının 3. maddesi gereğince $c = u$'dur. Buradan $c(1) \in H'$'dür ve $c$, $H'$ içinde bir eğri olarak pürüzsüzdür.

*$H' \subseteq H$.* $c_i'(0)$'lar $\mathfrak{h}$'nin bir tabanını oluşturacak biçimde $c_1, \dots, c_k$ $H$-eğrilerini seçin. Bir önceki adım gereğince bunlar $H'$ içinde pürüzsüz eğrilerdir. Bunları bir $(-\varepsilon, 1]$ aralığında $H'$ içinde pürüzsüz eğrilere genişletiyoruz. $H'$'nün içine giden $(t_1, \dots, t_k) \mapsto c_1(t_1) \cdots c_k(t_k)$ dönüşümünün $0$'daki diferansiyeli tersinirdir. Demek ki $0$'ın yakınında $H'$'nün açık bir kümesi üzerine bir difeomorfizmadır. Bütün $t_i > 0$ olan noktaların görüntüsü, $H'$'nün boş olmayan açık bir alt kümesidir ve $H$ içindedir. Demek ki $H$, $H'$'nün iç noktası olan bir alt grubudur. Ötelemeyle $H$, $H'$ içinde açıktır. $H'$ bağlantılı olduğundan @prop:gliea-components gereğince $H = H'$'dür.

Eğriler yalnızca sürekli ise ispat farklıdır. Notlar onun adını verir.
:::

::: solution exr:gsub-cubic-orbits
Lie cebiri, işaret farkıyla, $i \ne j$ olmak üzere $x_j\partial_i$ operatörleriyle ve $x\partial_x - y\partial_y$, $y\partial_y - z\partial_z$ ile etki eder. `examples/G12/subgroups` içindeki `FormOrbitDimension` fonksiyonu bu sekiz $10 \times 10$ matrisi kurar ve `OrbitDimension` fonksiyonunu çağırır.

| form | eğri | boyut |
| --- | --- | --- |
| $0$ | düzlemin tamamı | $0$ |
| $x^3$ | üç katlı bir doğru | $3$ |
| $x^2y$ | çift katlı bir doğru ve bir doğru | $5$ |
| $x^3 + y^3$ | bir noktadan geçen doğrular, ikisi karmaşık | $6$ |
| $xyz$ | bir üçgen | $6$ |
| $x(x^2 + yz)$ | bir konik ve onu kesen bir doğru | $7$ |
| $y(x^2 - yz)$ | bir konik ve bir teğet | $7$ |
| $y^2z - x^3 - x^2z$ | çift katlı noktası olan bir kübik | $8$ |
| $y^2z - x^3$ | sivri noktası olan bir kübik | $8$ |
| $x^3 + y^3 + z^3$ | pürüzsüz bir kübik | $8$ |

Bir yörüngenin boyutu en çok $\dim SL(3, \mathbb{R}) = 8$'dir. Demek ki boyutu $10$ olan uzayda hiçbir yörünge açık değildir.
:::

::: solution exr:gsub-lean
$H$'nin dışındaki her $g$ noktasının $\{ x : g^{-1}x \in H \}$ komşuluğu vardır. Böyle bir $x$, $H$ içinde olsaydı $g = x(g^{-1}x)^{-1}$ de $H$ içinde olurdu.

```lean
import Mathlib.Topology.Algebra.Group.Basic

example {G : Type*} [Group G] [TopologicalSpace G] [IsTopologicalGroup G]
    (H : Subgroup G) (h : IsOpen (H : Set G)) : IsClosed (H : Set G) := by
  rw [← isOpen_compl_iff, isOpen_iff_mem_nhds]
  intro g hg
  have h1 : (fun x => g⁻¹ * x) ⁻¹' (H : Set G) ∈ nhds g :=
    (h.preimage (by fun_prop)).mem_nhds (by simp [H.one_mem])
  filter_upwards [h1] with x hx hxH
  exact hg (by simpa using H.mul_mem hxH (H.inv_mem hx))
```
:::
