---
title: "Yan küme uzayları"
source: content/G12-lie-groups/03-closed-subgroups/04-gsub-quotients.md
source_hash: "9081ac02"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H$, bir $G$ Lie grubunun bir alt grubu olsun ve $\pi \colon G \to G/H$, $\pi(g) = gH$, [[coset|yan kümelerin]] kümesine giden dönüşüm olsun. $G/H$'ye bölüm topolojisini veriyoruz: bir $V \subseteq G/H$ kümesi, ancak ve ancak $\pi^{-1}(V)$ açık ise açıktır. O zaman $\pi$ açık bir dönüşümdür. Gerçekten de $U \subseteq G$ açık ise $\pi^{-1}(\pi(U)) = UH$, $Uh$ açık kümelerinin bir birleşimidir.

::: example ex:gsub-rq (Hausdorff uzayı olmayan bir bölüm uzayı)
$G = \mathbb{R}$ ve $H = \mathbb{Q}$ olsun. $\mathbb{R}/\mathbb{Q}$'nun boş olmayan bir $V$ açık kümesinin ters görüntüsü bir aralık içerir. Bu ters görüntü $x + \mathbb{Q}$ yan kümelerinin bir birleşimidir ve her yan küme bu aralıkla kesişir. Demek ki $V$ uzayın tamamıdır. Farklı iki noktanın ayrık komşulukları yoktur ve $\mathbb{R}/\mathbb{Q}$ bir Hausdorff uzayı değildir. Nokta sayısı $\mathbb{R}$'ninki kadardır.
:::

## Teorem

::: theorem thm:gsub-quotient (Bölüm manifoldu) {lean="none: Mathlib has no smooth structure on the quotient G/H"}
$H$, bir $G$ Lie grubunun kapalı bir alt grubu olsun.

1. $G/H$ bir Hausdorff uzayıdır ve $\pi \colon G \to G/H$'yi bir [[submersion|batırma]] yapan yalnız bir pürüzsüz yapısı vardır. Boyutu $\dim G - \dim H$'dir.
2. $G \times G/H \to G/H$, $(g, xH) \mapsto gxH$ etkisi pürüzsüz ve geçişlidir.
3. $d\pi_e$ örtendir ve çekirdeği $\mathfrak{h}$'dir. Demek ki $T_{eH}(G/H) = \mathfrak{g}/\mathfrak{h}$'dir.
:::

::: proof
*Topoloji.* $\pi$ açık olduğundan, $G$'nin sayılabilir bir tabanının görüntüleri $G/H$'nin sayılabilir bir tabanını oluşturur. $xH \ne yH$ olsun. $\{ (a, b) \in G \times G : a^{-1}b \in H \}$ kümesi, $H$ kapalı olduğundan kapalıdır ve $(x, y)$ bu kümede değildir. Demek ki öyle $A \ni x$ ve $B \ni y$ açık kümeleri vardır ki $a \in A$, $b \in B$ için $a^{-1}b \notin H$'dir. O zaman $\pi(A)$ ve $\pi(B)$ açık ve ayrıktır.

*Bir dilim.* $\mathfrak{m}$, $\Phi$ ve $W$'yi @thm:gsub-closed-subgroup ispatından alın. Demek ki $\Phi(Y, X) = \exp Y\exp X$, $U_{\mathfrak{m}} \times U_{\mathfrak{h}}$'den $W$ üzerine bir difeomorfizmadır ve $H \cap W = \exp U_{\mathfrak{h}}$'dir. $V \subseteq U_{\mathfrak{m}}$, $0$ merkezli ve $Y, Y' \in V$ için $\exp(-Y')\exp Y \in W$ olacak kadar küçük bir yuvar olsun. Şu dönüşümün
$$ \Psi \colon V \times H \to G , \qquad \Psi(Y, h) = (\exp Y)h $$ {#eq:gsub-tube}
$G$'nin açık bir kümesi üzerine bir difeomorfizma olduğunu iddia ediyoruz.

Bu dönüşüm birebirdir. $(\exp Y)h = (\exp Y')h'$ olsun. O zaman $\exp(-Y')\exp Y = h'h^{-1}$, $H \cap W$ içindedir, dolayısıyla $X \in U_{\mathfrak{h}}$ olmak üzere $\exp X$'tir. Buradan $\Phi(Y, 0) = \exp Y = \exp Y'\exp X = \Phi(Y', X)$ çıkar. $\Phi$ birebir olduğundan $Y = Y'$ ve $X = 0$'dır, o zaman da $h = h'$ olur. $\Psi$'nin diferansiyeli $(Y, e)$ noktalarında tersinirdir, çünkü orada $\Psi$, $h = \exp X$ koordinatlarında $\Phi$'dir. $\Psi(Y, hh') = \Psi(Y, h)h'$ olduğundan diferansiyel bütün noktalarda tersinirdir. Diferansiyelleri tersinir olan birebir bir dönüşüm, açık bir küme üzerine bir difeomorfizmadır.

*Haritalar.* $g \in G$ için $\varphi_g \colon V \to G/H$, $\varphi_g(Y) = g(\exp Y)H$ olsun. Bu dönüşüm süreklidir. $\Psi$ birebir olduğundan bu da birebirdir. $V' \subseteq V$ açık ise $\varphi_g(V') = \pi(g\Psi(V' \times H))$ açıktır. Demek ki $\varphi_g$, $gH$'yi içeren açık bir $N_g$ kümesi üzerine bir homeomorfizmadır. $x \in \pi^{-1}(N_g) = g\Psi(V \times H)$ için $\sigma_g(x) \in V$, $\Psi^{-1}(g^{-1}x)$'in birinci bileşeni olsun. Bu pürüzsüz bir dönüşümdür ve
$$ \varphi_g^{-1}(xH) = \sigma_g(x) . $$ {#eq:gsub-chart}
Demek ki harita değişimi $\varphi_{g'}^{-1}\varphi_g(Y) = \sigma_{g'}(g\exp Y)$'dir ve bu pürüzsüzdür. $\varphi_g^{-1}$ haritaları, boyutu $\dim \mathfrak{m} = \dim G - \dim H$ olan pürüzsüz bir atlas oluşturur. Bu haritalarda $\pi$, $\sigma_g$'dir, yani bir difeomorfizma ve ardından bir izdüşümdür. Demek ki $\pi$ bir batırmadır.

*Teklik.* $\pi$'nin iki pürüzsüz yapı için de bir batırma olduğunu varsayın. Birinciden ikinciye giden birim dönüşümün $\pi$ ile bileşkesi $\pi$'dir ve bu pürüzsüzdür. Demek ki @cor:sie-characteristic gereğince birim dönüşüm pürüzsüzdür. Aynısı tersi için de geçerlidir.

*Madde 2 ve 3.* $\mathrm{id} \times \pi \colon G \times G \to G \times G/H$ dönüşümü örten bir batırmadır. Etkinin onunla bileşkesi $(g, x) \mapsto \pi(gx)$'tir ve bu pürüzsüzdür. Demek ki @cor:sie-characteristic gereğince etki pürüzsüzdür. $g(eH) = gH$ olduğundan etki geçişlidir. Son olarak $d\pi_e$ örtendir ve $\pi$, $H$ üzerinde sabit olduğundan $\mathfrak{h}$ üzerinde $0$'dır. Boyutlar çekirdeğin $\mathfrak{h}$ olduğunu gösterir.
:::

$G/H$ manifolduna **Lie grubunun yan küme uzayı** (coset space of a Lie group) denir. $\exp V$ kümesi, yan kümelere enine bir dilimdir (@fig:gsub-slice). Bu dilim küçük olmalıdır. Resimde $H$'ye enine olan ve $1/\sqrt{13}$'ten uzun bir doğru parçası bir yan kümeyle iki kez kesişir. @cor:sie-characteristic gereğince, $G/H$'den bir manifolda giden bir $f$ dönüşümü ancak ve ancak $f \circ \pi$, $G$ üzerinde pürüzsüz ise pürüzsüzdür.

::: figure fig:gsub-slice {fig=g12-gsub-slice width=1.0}
$G = T^2$ ve $H = L_{2/3}$ için bir dilim. (a) $\exp V$ dilimi kalın doğru parçasıdır. $H$'nin yakınındaki her yan kümeyi bir kez keser, dolayısıyla $V \times H$ simit üzerinde bir şerittir. (b) Bir çember olan $G/H$'de her yan küme tek bir noktadır ve dilim bir yaydır. Bu yay $eH$ noktasının çevresinde bir haritadır.
:::

## Bölüm grupları

::: corollary cor:gsub-quotient-group (Bölüm grupları ve homomorfizmalar) {lean="none: the proof needs the smooth structure on the quotient G/H, which Mathlib does not have"}
$G$ bir Lie grubu ve $N$ kapalı bir normal alt grup olsun.

1. $G/N$ bir Lie grubudur. $N$'nin $\mathfrak{n}$ Lie cebiri $\mathfrak{g}$'nin bir idealidir ve $G/N$'nin Lie cebiri $\mathfrak{g}/\mathfrak{n}$'dir.
2. $F \colon G \to G'$ bir Lie grubu homomorfizması olsun. O zaman $G/\ker F$, $G'$'nün bir Lie alt grubu olan $F(G)$ görüntüsüne izomorftur. $F$ örten ise ve $G$'nin sayılabilir bir tabanı varsa $G/\ker F \cong G'$ olur.
3. $H$, sayılabilir bir tabanı olan kapalı bir alt grup olsun ve $HN$ kapalı olsun. O zaman $H/(H \cap N) \cong HN/N$'dir.
4. $G$'nin sayılabilir bir tabanı olsun ve $M \supseteq N$, $G$'nin kapalı bir normal alt grubu olsun. O zaman $(G/N)/(M/N) \cong G/M$'dir.
:::

::: proof
1\. $G/N$'nin çarpımının, örten $\pi \times \pi$ batırmasıyla bileşkesi $(x, y) \mapsto \pi(xy)$'dir ve bu pürüzsüzdür. Demek ki @cor:sie-characteristic gereğince çarpım pürüzsüzdür, aynı biçimde ters alma da öyledir. Şimdi $\pi$ bir Lie grubu homomorfizmasıdır ve $d\pi_e$ bir Lie cebiri homomorfizmasıdır. Bu örtendir ve çekirdeği $\mathfrak{n}$'dir, dolayısıyla $\mathfrak{n}$ bir idealdir ve $\mathfrak{g}/\mathfrak{n}$, $G/N$'nin Lie cebiridir.

2\. $N = \ker F$ olsun; bu kapalıdır. $\bar F \colon G/N \to G'$, $gN \mapsto F(g)$ dönüşümü iyi tanımlı ve birebirdir, $\bar F \circ \pi = F$ de pürüzsüzdür. Demek ki $\bar F$, Lie gruplarının birebir bir homomorfizmasıdır ve görüntüsü bir Lie alt grubudur. $F$ örten ise $\bar F$ birebir örtendir ve @cor:gliea-bijective uygulanır.

3\. $HN$ grubu kapalıdır, dolayısıyla $N$ kapalı normal alt grubunu içeren bir Lie grubudur. $HN/N$'deki her yan küme $hN$ biçimindedir. Demek ki $H \to HN/N$, $h \mapsto hN$ homomorfizması örtendir. Çekirdeği $H \cap N$'dir. 2. maddeyi kullanın.

4\. $G/N \to G/M$, $gN \mapsto gM$ homomorfizması pürüzsüz ve örtendir, çekirdeği de $M/N$'dir. 2. maddeyi kullanın.
:::

::: example ex:gsub-quotients (Üç bölüm grubu)
$t \mapsto e^{2\pi it}$ homomorfizması $\mathbb{R}/\mathbb{Z} \cong U(1)$ verir. $U(n) \to U(1)$ determinantı $U(n)/SU(n) \cong U(1)$ verir. @thm:lgp-su2-so3 teoremindeki, $SU(2)$'den $SO(3)$ üzerine giden homomorfizma $SU(2)/\{\pm I\} \cong SO(3)$ verir.
:::

::: pitfall pit:gsub-hn
3\. maddede $HN$ kümesi kapalı olmayabilir. $\mathbb{R}$ içinde $H = \mathbb{Z}$ ve $N = \sqrt 2 \, \mathbb{Z}$ olsun. İkisi de kapalıdır, ama $H + N$ yoğun ve sayılabilirdir. $H$ ile $N$'den biri kompakt ise $HN$ kapalıdır.
:::

::: check chk:gsub-quotients
1. $GL(n, \mathbb{R})/SL(n, \mathbb{R})$'nin noktaları ve boyutu nedir? Grubun adını söyleyin.
2. $H$, $G$ içinde açık olsun. $G/H$ manifoldunu betimleyin.
3. $\mathbb{C}^*/\{ z : |z| = 1 \}$'in $\mathbb{R}_{>0}$'a izomorf olduğunu hangi homomorfizma gösterir?
:::
