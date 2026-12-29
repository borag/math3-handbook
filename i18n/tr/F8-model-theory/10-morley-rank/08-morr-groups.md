---
title: "Rankı olan gruplar"
source: content/F8-model-theory/10-morley-rank/08-morr-groups.md
source_hash: "e97dd101"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$K$'nin bir $H$ alt grubu $K$'yi yan kümelere böler ve bütün yan kümeler $H$'ye benzer. Bu kısım rankı olan gruplar için bundan üç sonuç çıkarır: zincirler durur, indeksi sonlu olan en küçük bir tanımlanabilir alt grup vardır ve bunun derecesi $1$'dir.

$\mathfrak{M}$ içinde *tanımlanabilir* bir grup, tanımlanabilir bir çarpması olan tanımlanabilir bir $G \subseteq M^n$ kümesidir. O zaman ters alma da tanımlanabilirdir. Bir cismin toplamsal ve çarpımsal grupları ve onun üzerindeki matris grupları örneklerdir. @thm:morr-totally-transcendental gereğince ω-kararlı bir teorinin bir modelindeki bütün tanımlanabilir kümelerin rankları vardır. Rankları ve dereceleri $\aleph_0$-doygun bir elemanter genişlemede alırız.

## Zincirler

::: theorem thm:morr-chains (Tanımlanabilir alt grup zincirleri)
$G$, ω-kararlı bir teorinin bir modelinde tanımlanabilir bir grup olsun.

1. $H \subsetneq K$, $G$'nin tanımlanabilir alt grupları olsun. $H$'nin $K$ içindeki indeksi sonsuzsa $\operatorname{MR}(H) < \operatorname{MR}(K)$ olur. İndeks sonlu bir $m$ sayısıysa $\operatorname{MR}(H) = \operatorname{MR}(K)$ ve $\operatorname{MD}(K) = m \operatorname{MD}(H)$ olur.
2. Tanımlanabilir alt grupların sonsuz bir $H_0 \supsetneq H_1 \supsetneq H_2 \supsetneq \cdots$ zinciri yoktur.
3. Tanımlanabilir alt grupların herhangi bir ailesinin kesişimi, bunlardan sonlu sayıda uygun alt grubun kesişimidir, dolayısıyla tanımlanabilirdir.
4. Birebir ve tanımlanabilir her $f \colon G \to G$ homomorfizması örtendir.
:::

::: proof
*Madde 1.* $x \mapsto gx$ dönüşümü $H$'den $gH$'ye tanımlanabilir, birebir örten bir dönüşümdür. Demek ki bütün yan kümelerin rankı $H$'nin $\alpha$ rankı, derecesi de $H$'nin derecesidir. Sonsuz sayıda yan küme varsa $\operatorname{MR}(K) \geq \alpha + 1$ olur. Bunlardan $m$ tane varsa $K$, rankı $\alpha$ ve derecesi $\operatorname{MD}(H)$ olan $m$ kümenin ayrık birleşimidir ve Kısım 10.3'ün kuralları uygulanır.

*Madde 2.* Madde 1 gereğince her adım ya rankı düşürür ya da rankı korur ve dereceyi düşürür. Ordinallerin sonsuz bir azalan dizisi olmadığından rank sonlu kez düşebilir. Son düşüşten sonra derece sonlu kez düşer.

*Madde 3.* Hiçbir sonlu alt ailenin kesişimi ailenin kesişimiyle aynı değilse, ailede $H_1, H_2, \dots$'yi, her $k$ için $H_1 \cap \dots \cap H_{k+1}$, $H_1 \cap \dots \cap H_k$'nin has alt grubu olacak biçimde seçebiliriz. Bu, madde 2 ile çelişir.

*Madde 4.* $f$, $f(G)$ üzerine tanımlanabilir, birebir örten bir dönüşüm olduğundan $f(G)$ alt grubunun rankı ve derecesi $G$'ninkilerdir. Madde 1 gereğince has alt grup değildir.
:::

@fig:morr-groups duran bir zinciri gösterir. 4. madde gereğince $(\mathbb{Z}, +)$ grubu ω-kararlı değildir, çünkü $x \mapsto 2x$ birebirdir ve örten değildir.

::: figure fig:morr-groups {fig=f8-morr-groups width=0.8}
Rank ve derece ikilileriyle birlikte $\mathbb{C}^* \times \mathbb{C}^* \supsetneq \mathbb{C}^* \times \mu_6 \supsetneq \mathbb{C}^* \times \mu_3 \supsetneq \mathbb{C}^* \times 1 \supsetneq 1 \times 1$ zinciri. Her adım ya rankı düşürür ya da rankı korur ve dereceyi düşürür. Alanların bir anlamı yoktur.
:::

## Bağlantılı bileşen

::: definition def:morr-connected (Bağlantılı bileşen)
$G$, ω-kararlı bir teorinin bir modelinde tanımlanabilir bir grup olsun. $G$'nin indeksi sonlu olan bütün tanımlanabilir alt gruplarının $G^\circ$ kesişimine **tanımlanabilir grubun bağlantılı bileşeni** (connected component of a definable group) denir. $G = G^\circ$ ise $G$ grubu *bağlantılı*dır.
:::

@thm:morr-chains teoreminin 3. maddesi gereğince $G^\circ$, indeksi sonlu olan sonlu sayıda alt grubun kesişimidir. Demek ki tanımlanabilirdir ve indeksi sonludur; indeksi sonlu olan en küçük tanımlanabilir alt gruptur. $G$'nin tanımlanabilir bir otomorfizması, indeksi sonlu olan tanımlanabilir alt grupları kendi aralarında permüte eder, dolayısıyla $G^\circ$'yi kendisine götürür. Özel olarak $G^\circ$ normal bir alt gruptur. $G^\circ$'nin formülü her $\mathfrak{N}$ elemanter genişlemesinde de bağlantılı bileşeni tanımlar. $b$, $N$ içinde olmak üzere bir $\psi(x, b)$ formülü, indeksi $m$ olan ve onu içermeyen bir alt grup tanımlasaydı, $M$ içindeki bir $b'$ aynısını $\mathfrak{M}$ içinde yapardı.

::: corollary cor:morr-finite-kernel (Sonlu çekirdekler)
$G$ bağlantılı ve $f \colon G \to G$, çekirdeği sonlu olan tanımlanabilir bir homomorfizma olsun. O zaman $f$ örtendir.
:::

::: proof
$f$'nin lifleri çekirdeğin yan kümeleridir. Demek ki @prop:morr-rank-rules gereğince $\operatorname{MR}(f(G)) = \operatorname{MR}(G)$ olur. @thm:morr-chains teoreminin 1. maddesi gereğince $f(G)$'nin $G$ içindeki indeksi sonludur, dolayısıyla $f(G) = G$ olur.
:::

::: example ex:morr-components (İki grup)

1. *$\mathbb{C}^* \times \mu_3$.* $\mathbb{C}$ cisminde $G = \mathbb{C}^* \times \mu_3$ olsun; burada $\mu_3$, üçüncü dereceden birim köklerin grubudur. $\mathbb{C}^*$'ın indeksi sonlu olan tanımlanabilir bir alt grubu sonsuzdur, dolayısıyla sonlu tümleyenlidir ve iki yan kümesi olsaydı bunlar kesişirdi. Demek ki $\mathbb{C}^*$ bağlantılıdır. $H = \mathbb{C}^* \times \{1\}$ alt grubunun indeksi $3$'tür. $G$'nin indeksi sonlu olan tanımlanabilir bir alt grubu $H$ ile, $H$'nin indeksi sonlu olan bir alt grubunda kesişir, dolayısıyla $H$'yi içerir. Demek ki $G^\circ = H$ olur. $G$'nin rankı $1$, derecesi $3$, yani yan kümelerin sayısıdır.
2. *$G = (\mathbb{Z}/4)^{(\omega)}$,* grup dilinde, $\mathbb{Z}/4$ içindeki, sıfırdan farklı terimleri sonlu sayıda olan dizilerin grubu. $G_2$, $2x = 0$ olan $x$ elemanlarının alt grubu olsun. O zaman $G_2 = 2G$'dir ve $x \mapsto 2x$, $G/G_2 \cong G_2$ verir.

   $\mathfrak{N}$ bir elemanter genişleme olsun. $4x = 0$'ı sağlar ve onda yalnızca $x \in 2N$ için $2x = 0$'dır. $N / 2N$'nin bir $\mathbb{F}_2$-tabanını $N$'ye kaldırın. Kaldırma, $N$'nin $\mathbb{Z}/4$ üzerinde bir modül olarak bir tabanıdır, dolayısıyla $2N$ dışındaki her eleman bir tabanın içindedir. $A \subseteq N$ sonlu olsun. O zaman $N = W \oplus W'$ olur; burada $A \subseteq W$, $W$ sonlu ve iki parça da serbesttir. $w, w' \in W$ ve $u, u' \in W'$ olmak üzere $c = w + u$ ve $c' = w' + u'$ olsun.

   *Sonlu sayıda yan kümenin dışında.* $u, u' \notin 2W'$ olsun. $W'$'nün $u$'yu ve $u'$'yü içeren tabanlarını alın. $W$ üzerinde birim dönüşüm olan, $u$'yu $u' + w' - w$'ye götüren ve birinci tabanın öbür elemanlarını ikincininkilere götüren bir otomorfizma vardır. Bu, $c$'yi $c'$'ye götürür. Demek ki yan kümelerin sonlu birleşimi olan $W + G_2$ dışındaki bütün elemanların $A$ üzerindeki tipi aynıdır.

   *$G_2$ içinde.* $c, c' \in G_2 \setminus W$ olsun. O zaman $u = 2v$ ve $u' = 2v'$ $0$ değildir ve $w' - w \in W \cap G_2 = 2W$'dir; diyelim $w' - w = 2t$. Önceki gibi, $W$ üzerinde birim dönüşüm olan ve $v$'yi $v' + t$'ye götüren bir otomorfizma vardır. Bu, $c$'yi $c'$'ye götürür. Demek ki $G_2$'nin tanımlanabilir bir alt kümesi, her $\mathfrak{N}$ içinde, sonludur ya da $G_2$ içinde sonlu tümleyenlidir. O hâlde $G_2$ güçlü minimaldir ve her yan kümenin rankı da $1$'dir.

   *Sonuç.* $G_2$'nin sonsuz sayıda yan kümesi vardır, dolayısıyla $\operatorname{MR}(G) \geq 2$ olur. Ayrık iki tanımlanabilir kümeden biri sonlu sayıda yan kümenin içindedir, dolayısıyla rankı en çok $1$'dir. Demek ki $\operatorname{MR}(G) = 2$ ve $\operatorname{MD}(G) = 1$ olur. Sayılabilir bir küme sayılabilir bir $W$ modelinin içindedir ve $W$'nin bir tabanı, her elemanter genişlemenin bir tabanının parçasıdır. Aynı otomorfizmalar $S_1(W)$'nin sayılabilir olduğunu gösterir: her $w \in W$ için bir tip, her $w + G_2$ yan kümesi için bir tip ve bir tip daha vardır. Demek ki $G$ ω-kararlıdır ve @thm:morr-chains teoreminin 1. maddesi gereğince bağlantılıdır.
:::

## Bir model üzerindeki tipler tanımlanabilirdir

Bağlantılı bir grubun derecesi $1$'dir. İspat, grubu tipler üzerinde etki ettirir ve bir model üzerindeki tipler hakkında bir lemmaya ihtiyaç duyar.

::: lemma lem:morr-type-definable (Tipler tanımlanabilirdir)
$\mathfrak{M}$, ω-kararlı bir teorinin bir modeli, $p \in S_n(M)$ ve $\varphi(x, y)$ bir $\mathcal{L}$-formülü olsun. O zaman $\{b : \varphi(x, b) \in p\}$ kümesi $\mathfrak{M}$ içinde tanımlanabilirdir.
:::

::: proof
$\varphi$ yerine $\varphi^0$, $\neg \varphi$ yerine $\varphi^1$ yazın. $\theta(x)$, $M$ üzerinde bir formül olsun. Uzunluğu $h$'den küçük olan $s$ ikili kelimeleri için $M$ içinde şu özelliği taşıyan $b_s$ sıralıları varsa $\theta$'nın *yüksekliği $h$ olan bir ağacı vardır* deriz. Her $t = t_0 t_1 \cdots t_{h-1}$ ikili kelimesi için
$$ \theta(x) \wedge \bigwedge_{i < h} \varphi^{t_i}(x, b_{t_0 \cdots t_{i-1}}) $$
formülünün bir çözümü vardır. Bu, $\theta$'nın parametreleri üzerinde birinci mertebeden bir koşuldur. Yükseklik $0$, $\theta$'nın bir çözümü olduğu anlamına gelir.

*Yükseklikler sınırlıdır.* $x = x$ formülünün her yükseklikte bir ağacı olduğunu varsayalım. Kompaktlık (@thm:lsk-compactness) gereğince bir elemanter genişleme, bütün sonlu $s$ ikili kelimeleri için, koşul her $h$ için geçerli olacak biçimde $b_s$ sıralıları içerir. $A$, bunların bileşenlerinin sayılabilir kümesi olsun. Her sonsuz $f$ ikili dizisi için $f$ boyunca olan formüller $A$ üzerinde bir kısmi tip oluşturur. Farklı iki dizi, farklı oldukları ilk yerde çelişen formüller verir. Demek ki $S_n(A)$'nın en az $2^{\aleph_0}$ elemanı vardır; bu, @lem:morr-stable-tuples lemmasına aykırıdır.

Demek ki her $\theta \in p$'nin en büyük bir $R(\theta)$ yüksekliği vardır. $h = R(\theta)$ olabildiğince küçük olacak biçimde $\theta \in p$ seçin. Şunu öne sürüyoruz:
$$ \varphi(x, b) \in p \iff \theta \wedge \varphi(x, b) \text{ için bir ağaç vardır, yüksekliği } h . $$
Sağ yan, parametreleri $\theta$'nınkiler olan, $b$ hakkında bir formüldür, dolayısıyla iddia lemmayı ispatlar. $\varphi(x, b) \in p$ ise $\theta \wedge \varphi(x, b)$, $p$ içindedir, dolayısıyla $R(\theta \wedge \varphi(x, b)) \geq h$ olur. $\varphi(x, b) \notin p$ ise $\theta \wedge \neg \varphi(x, b)$, $p$ içindedir ve yüksekliği $h$ olan bir ağacı vardır. $\theta \wedge \varphi(x, b)$'nin de böyle bir ağacı olsaydı, kökte $b$ olmak üzere iki ağaç, $\theta$ için yüksekliği $h + 1$ olan bir ağaç oluştururdu; bu bir çelişkidir.
:::

::: proposition prop:morr-connected-degree (Bağlantılı grupların derecesi 1'dir)
$G$, ω-kararlı bir teorinin bir modelinde tanımlanabilir anlamda bağlantılı bir grup olsun. O zaman $\operatorname{MD}(G) = 1$ olur. Demek ki her tanımlanabilir $G$ grubu için $\operatorname{MD}(G)$ derecesi, $\operatorname{MD}(G^\circ)$ ile $G^\circ$'nin indeksinin çarpımıdır; bu da o indekstir.
:::

::: proof
$\mathfrak{M}$ modelini $\aleph_0$-doygun alabiliriz. $\alpha = \operatorname{MR}(G)$ olsun. @prop:morr-type-formula önermesinin 3. maddesi gereğince $S_n(M)$ içindeki sonlu sayıda tip $G$'nin formülünü içerir ve rankı $\alpha$'dır; bunların sayısı $\operatorname{MD}(G)$'dir.

*Grup bu tipleri sabit bırakır.* $g \in G$ ve böyle bir $p$ tipi için $gp$, $\psi(gx) \in p$ olan $\psi(x)$ formüllerinin kümesi olsun. $a$, $p$'yi gerçeklerse $ga$, $gp$'yi gerçekler. $x \mapsto gx$ dönüşümü $G$'nin tanımlanabilir, birebir örten bir dönüşümüdür, dolayısıyla $gp$ yine bu tiplerden biridir. Demek ki $G$ sonlu bir küme üzerinde etki eder ve $\operatorname{Stab}(p) = \{g : gp = p\}$ sabitleyeninin $G$ içindeki indeksi sonludur. Bir $\varphi(x, y)$ $\mathcal{L}$-formülü için $S_\varphi$, aşağıdaki denkliğin bütün $h$ ve $b$ için geçerli olduğu $g$'lerden oluşsun:
$$ S_\varphi = \{g \in G : \varphi(hx, b) \in p \iff \varphi(hgx, b) \in p \text{, bütün } h \in G \text{ ve bütün } b\} . $$
$(z, y)$ parametreleriyle $\varphi(zx, y)$ formülüne uygulanan @lem:morr-type-definable gereğince $S_\varphi$ kümesi tanımlanabilirdir. Bir alt gruptur: bir $gg'$ çarpımı için $g'$'nün koşulunu $hg$'de, $g^{-1}$ için $g$'nin koşulunu $hg^{-1}$'de kullanın. Bütün $S_\varphi$'lerin kesişimi $\operatorname{Stab}(p)$'dir. @thm:morr-chains teoreminin 3. maddesi gereğince $\operatorname{Stab}(p)$ tanımlanabilirdir. $G$ bağlantılı olduğundan $\operatorname{Stab}(p) = G$ olur. Aynı yolla bütün $g \in G$ için $pg = p$ olur; burada $\psi(x)$, ancak ve ancak $\psi(xg) \in p$ ise $pg$ içindedir.

*Bir sıralama.* Böyle iki $p \neq q$ tipi olduğunu varsayalım. $X \subseteq G$, $M$ üzerinde tanımlanabilir olsun; formülü $p$ içinde olsun ve $q$ içinde olmasın. $G$ içinde $a_0, b_0, a_1, b_1, \dots$'i art arda, şu geçerli olacak biçimde seçeriz:
$$ b_j a_i \in X \iff j < i . $$
$b_0, \dots, b_{i-1}$ verilmiş olsun. $b_j p = p$ olduğundan her $j < i$ için $b_j x \in X$ formülü $p$ içindedir. Bu formüllerin tümel evetlemesinin $G$ içinde bir $a_i$ çözümü vardır. Sonra $a_0, \dots, a_j$ verilmiş olsun. $q a_i = q$ olduğundan $i \leq j$ için $x a_i \in X$ formülü $q$ içinde değildir. Demek ki $x a_i \notin X$ formüllerinin tümel evetlemesi $q$ içindedir ve bir $b_j$ çözümü vardır.

*Çok fazla tip.* Kompaktlık gereğince bir elemanter genişleme, $r \in \mathbb{Q}$ için, ancak ve ancak $s < r$ ise $b_s a_r \in X$ olan $a_r, b_r$ elemanlarını içerir. $A$, bütün $b_s$'lerden ve $X$'in parametrelerinden oluşsun. Her $t \notin \mathbb{Q}$ gerçek sayısı için, $s < t$ için $b_s x \in X$ ve $s > t$ için $b_s x \notin X$ formülleri bir kısmi tip oluşturur: bunlardan alınan herhangi sonlu sayıda formülü, $t$'ye yeterince yakın rasyonel bir $r$ için $a_r$ sağlar. $t < t'$ için aralarında rasyonel bir $s$ vardır ve iki tip $b_s x \in X$ üzerinde uyuşmaz. Demek ki sayılabilir $A$ kümesi üzerinde $2^{\aleph_0}$ tip vardır; bu bir çelişkidir. O hâlde $\operatorname{MD}(G) = 1$ olur. Son ifade @thm:morr-chains teoreminin 1. maddesinden çıkar.
:::

Bölüm 12, kararlı bir teoride sonsuz bir diziyi bu yolla sıralayan hiçbir formül olmadığını gösterir.

::: check chk:morr-groups

1. $V$, grup dilinde, $\mathbb{F}_2$ üzerinde sonsuz bir vektör uzayı olsun. İndeksi $2$ olan birçok alt grubu olmasına karşın $V$'nin bağlantılı olduğunu gösterin.
2. $G = \{(x, y) \in \mathbb{C}^* \times \mathbb{C}^* : x^2 = y^2\}$'nin $G^\circ$'sini, rankını ve derecesini bulun.
3. @prop:morr-connected-degree ispatı, hem soldan hem sağdan ötelemelerin tipleri sabit bıraktığını nerede kullanır?
:::
