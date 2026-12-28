---
title: Devirler
source: content/A3-groups/06-symmetric-alternating/01-alt-cycles.md
source_hash: "efab4653"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1'de permütasyonları devirlerin çarpımı olarak bir yürüyüşle yazdık: bir noktadan başlayın, yürüyüş geri dönene kadar okları izleyin ve henüz kullanılmamış bir noktadan yeniden başlayın. Bu kısım yürüyüşü Bölüm 4'teki yörüngelerle kesinleştirir ve sonucun tek olduğunu ispatlar. Devirler bir permütasyonun biçimidir ve bölümün geri kalanı bir permütasyonun özelliklerini onlardan okur.

## Devirler

::: definition def:alt-cycle (Devir)
$X$ sonlu bir küme olsun ve $a_1, \dots, a_k$, $X$'in $k \geq 2$ farklı noktası olsun. $i < k$ için $a_i$'yi $a_{i+1}$'e, $a_k$'yi $a_1$'e gönderen ve diğer her noktayı sabit bırakan $X$ kümesi permütasyonuna **devir** (cycle) denir ve bu permütasyon $(a_1\ a_2\ \dots\ a_k)$ ile gösterilir. Uzunluğu $k$'dir ve uzunluğu $k$ olan bir devre [$k$-devir]{.idx} denir. $\{a_1, \dots, a_k\}$ kümesi devrin [destek]{.idx} kümesidir. İki devrin destekleri ayrıksa bu devirlere [ayrık]{.idx} denir.
:::

::: lean def:alt-cycle
:::

Aynı devrin, her başlangıç noktası için bir tane olmak üzere $k$ adı vardır: $(1\ 5\ 9\ 4) = (5\ 9\ 4\ 1) = (9\ 4\ 1\ 5) = (4\ 1\ 5\ 9)$. Bir devrin desteği, onun yerinden oynattığı noktaların kümesidir. Bir $k$-devrin mertebesi $k$'dir ve tersi öbür yönde döner: $(a_1\ a_2\ \dots\ a_k)^{-1} = (a_k\ \dots\ a_2\ a_1)$. Ayrık devirler, @sec:grp-order kısmında gördüğümüz gibi, değişmelidir.

$\{1, \dots, 9\}$ kümesinin, iki satırlı yazımda alt satırı $5\ 7\ 2\ 1\ 9\ 8\ 3\ 6\ 4$ olan $\sigma$ permütasyonunu alın. @fig:alt-cycle-arrows içindeki sol panel, her noktadan görüntüsüne bir ok çizer. Oklar sağ panelde üç halka olarak kapanır:
$$ \sigma = (1\ 5\ 9\ 4)(2\ 7\ 3)(6\ 8) . $$

::: figure fig:alt-cycle-arrows {fig=a3-alt-cycle-arrows width=0.95}
Alt satırı $5\ 7\ 2\ 1\ 9\ 8\ 3\ 6\ 4$ olan dokuz noktalı $\sigma$ permütasyonu. Solda: her noktadan görüntüsüne bir ok. Sağda: aynı oklar $(1\ 5\ 9\ 4)$, $(2\ 7\ 3)$ ve $(6\ 8)$ devirlerine ayrılmış. $\sigma$'nın mertebesi $\operatorname{lcm}(4, 3, 2) = 12$'dir.
:::

## Devirler yörüngelerdir

$\langle \sigma \rangle$ devirli grubu $X$ üzerinde etki eder ve yörüngeleri resimdeki halkalardır. Bir $a$ noktasının yörüngesi $\{a, \sigma(a), \sigma^2(a), \dots\}$ olup $a$'dan başlayan yürüyüşün uğradığı noktaların kümesidir. @prop:act-orbits-partition gereğince yörüngeler $X$'in bir bölüntüsünü oluşturur. Yürüyüşün, daha önce çizdiği bir halkaya hiç çarpmamasının nedeni budur.

::: theorem thm:alt-cycle-decomposition (Devir ayrışımı)
$X$ sonlu bir küme olsun. $X$'in her $\sigma \neq e$ permütasyonu ayrık devirlerin çarpımıdır. Bu devirler, $\langle \sigma \rangle$'nın en az iki noktalı bir yörüngesinde $\sigma$ ile uyuşan ve diğer bütün noktaları sabit bırakan permütasyonlardır. Dolayısıyla çarpım, çarpanların sırası farkıyla tektir.
:::

::: proof
$O$, $\langle \sigma \rangle$'nın bir yörüngesi, $a \in O$ ve $k$, $\sigma^j(a) = a$ olacak şekildeki en küçük $j \geq 1$ olsun. $\sigma$'nın mertebesi sonlu olduğu için $k$ vardır (@prop:grp-finite-order). $a, \sigma(a), \dots, \sigma^{k-1}(a)$ noktaları farklıdır: $0 \leq i < j < k$ için $\sigma^i(a) = \sigma^j(a)$ olsaydı, $0 < j - i < k$ için $\sigma^{j - i}(a) = a$ olurdu. Her $\sigma^m(a)$ kuvveti bunlardan biridir, çünkü $m$'nin $k$'ye bölümünden kalan $r$ için $\sigma^m(a) = \sigma^r(a)$ olur. Böylece $O = \{a, \sigma(a), \dots, \sigma^{k-1}(a)\}$ kümesinin $k$ noktası vardır ve $k \geq 2$ olduğunda $O$ üzerinde $\sigma$,
$$ c_O = (a\ \ \sigma(a)\ \ \sigma^2(a)\ \dots\ \sigma^{k-1}(a)) $$
devriyle uyuşur.

$O_1, \dots, O_r$, en az iki noktası olan yörüngeler olsun. $c_{O_1}, \dots, c_{O_r}$ devirleri ayrıktır, bu yüzden değişmelidir. Çarpımları, $O_i$'nin bir $x$ noktasını $c_{O_i}(x) = \sigma(x)$'e gönderir, çünkü diğer devirler $x$'i ve $c_{O_i}(x)$'i sabit bırakır. Hiçbir $O_i$'de olmayan bir noktayı sabit bırakır ve $\sigma$ da öyle yapar. Dolayısıyla $\sigma = c_{O_1} \cdots c_{O_r}$.

Teklik için $\sigma = d_1 \cdots d_s$ olsun ve $d_j$ ayrık devirler olsun. $d_j$'nin $D_j$ desteği üzerinde diğer devirler birim dönüşüm gibi davranır, bu yüzden $\sigma$, $D_j$ üzerinde $d_j$ ile uyuşur. Böylece $D_j$, $\sigma$ altında kapalıdır ve $d_j$'nin bir halkasıdır, yani $\langle \sigma \rangle$'nın bir yörüngesidir ve $d_j = c_{D_j}$ olur. $\sigma$'nın yerinden oynattığı her nokta bir $D_j$'dedir, bu yüzden iki ya da daha fazla noktalı her yörünge bir $D_j$'dir. Dolayısıyla $d_j$'ler, bir sırayla, $c_{O_i}$'lerdir.
:::

::: lean thm:alt-cycle-decomposition
:::

Teorem, Bölüm 1'de vaat edilen ayrışımdır. Büyüklüğü 1 olan yörüngeler $\sigma$'nın sabit noktalarıdır. Onları çarpımın dışında bırakırız ama @sec:alt-conjugacy kısmında $\sigma$'nın biçimini anlatırken onları sayarız. Bölüm 1'deki program, yani `perm` paketindeki `Cycles`, ispattaki yürüyüştür. Ayrışımla birlikte @prop:grp-permutation-order mertebeyi verir: yukarıdaki $\sigma$'nın mertebesi $\operatorname{lcm}(4, 3, 2) = 12$'dir.

## Bir devrin kuvvetleri

Bir devrin kuvveti devir olmak zorunda değildir. $c = (1\ 2\ 3\ 4\ 5\ 6)$ olsun. O zaman $c^2$ her noktayı halka boyunca iki adım ilerletir ve şunlar elde edilir:
$$ c^2 = (1\ 3\ 5)(2\ 4\ 6), \qquad c^3 = (1\ 4)(2\ 5)(3\ 6), \qquad c^4 = (1\ 5\ 3)(2\ 6\ 4) . $$
Bir 6-devrin karesi iki 3-devre, küpü üç transpozisyona ayrılır. Genel olarak, $c$ bir $k$-devir ve $d = \gcd(k, m)$ ise $c^m$, uzunluğu $k/d$ olan $d$ tane ayrık devrin çarpımıdır (@exr:alt-cycle-powers).

::: example ex:alt-cycles (Devir ayrışımları)
1. $S_6$ içinde $\sigma$'nın alt satırı $3\ 6\ 1\ 5\ 4\ 2$ olsun. 1'den başlayan yürüyüş $1 \mapsto 3 \mapsto 1$ verir, sonra $2 \mapsto 6 \mapsto 2$, sonra $4 \mapsto 5 \mapsto 4$. Böylece $\sigma = (1\ 3)(2\ 6)(4\ 5)$ olur ve mertebesi 2'dir.
2. $(1\ 2\ 3)(3\ 4\ 5)$ çarpımı, yazıldığı biçimiyle ayrık devirlerin çarpımı değildir. Her noktayı sağdan sola izleyin: $1 \mapsto 2$, $2 \mapsto 3$, $3 \mapsto 4$, $4 \mapsto 5$ ve $5 \mapsto 3 \mapsto 1$. Böylece bu, mertebesi 5 olan $(1\ 2\ 3\ 4\ 5)$ 5-devridir.
3. $(1\ 2)(3\ 4\ 5)$ permütasyonunun mertebesi 6'dır. Karesi $(3\ 5\ 4)$, küpü $(1\ 2)$'dir.
:::

::: check chk:alt-cycles
1. $\{1, \dots, 8\}$ kümesinin alt satırı $4\ 8\ 6\ 1\ 3\ 5\ 7\ 2$ olan permütasyonunu ayrık devirlerin çarpımı olarak yazın ve mertebesini bulun.
2. $(1\ 3\ 5\ 7)^2$ ve $(1\ 2\ 3\ 4\ 5\ 6\ 7\ 8)^6$ permütasyonlarını hesaplayın.
3. $\langle (1\ 2)(3\ 4\ 5) \rangle$ grubunun $\{1, \dots, 7\}$ üzerinde kaç yörüngesi vardır?
:::
