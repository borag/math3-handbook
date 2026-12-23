---
title: "Demetler ve tam dizi"
source: content/G12-lie-groups/03-closed-subgroups/06-gsub-bundles.md
source_hash: "bf8c8927"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@eq:gsub-tube ile verilen $\Psi$ dönüşümü, $G/H$'nin bir manifold olduğundan fazlasını söyler. Yan kümelerin küçük bir kümesi üzerinde $G$ grubu, bu küme ile $H$'nin bir çarpımıdır.

::: definition def:gsub-principal-bundle (Asli demet) {lean="none: Mathlib has fiber bundles, but not principal bundles"}
$H$ bir Lie grubu olsun. $H$ gruplu bir **asli demet** (principal bundle), $H$'nin $P$ üzerinde pürüzsüz bir sağ etkisiyle birlikte pürüzsüz bir $p \colon P \to M$ dönüşümüdür; burada $M$, üzerlerinde şu difeomorfizmaların bulunduğu $N$ açık kümeleriyle örtülür:
$$ \Psi \colon N \times H \to p^{-1}(N) , \qquad p(\Psi(m, h)) = m , \quad \Psi(m, h)h' = \Psi(m, hh') . $$ {#eq:gsub-local-trivial}
:::

Demek ki her $p^{-1}(m)$ lifi $H$'nin bir tek yörüngesidir ve $P$ üzerinde yalnızca $e \in H$'nin bir sabit noktası vardır. Tanımdaki gibi bir $\Psi$ dönüşümü bir [[local-trivialization|yerel aşikârlaştırmadır]].

::: theorem thm:gsub-bundle (Bölüm uzayı üzerinde bir demet olarak grup) {lean="none: the statement uses principal bundles, which Mathlib does not have"}
$H$, bir $G$ Lie grubunun kapalı bir alt grubu olsun. O zaman $\pi \colon G \to G/H$, $G$ üzerinde $(g, h) \mapsto gh$ ile etki eden $H$ gruplu bir asli demettir.
:::

::: proof
$g \in G$ için $N_g$ ve $\sigma_g$, @thm:gsub-quotient ispatındaki gibi olsun ve $N_g$'yi $\varphi_g$ haritasıyla $V$ ile özdeşleştirin. $(Y, h) \mapsto g\Psi(Y, h) = g(\exp Y)h$ dönüşümü, $V \times H$'den $\pi^{-1}(N_g)$ üzerine bir difeomorfizmadır. Değeri $\varphi_g(Y)$ yan kümesindedir ve $h'$ ile sağdan çarpım $h$'yi $hh'$'ye dönüştürür.
:::

::: example ex:gsub-frames (Kürenin çatıları)
$\pi \colon SO(3) \to S^2$, $\pi(A) = Ae_3$ olsun. $p$ üzerindeki lif, $v, w$, $p$'deki teğet düzlemin yönlü bir ortonormal tabanı olmak üzere $(v, w, p)$ matrislerinin kümesidir ve bir çemberdir. Bir enlem çemberi üzerinde çatılar bir simit oluşturur (@fig:gsub-bundle). Ama $SO(3)$, $S^2 \times SO(2)$ çarpımı değildir (@exr:gsub-frames).
:::

::: figure fig:gsub-bundle {fig=g12-gsub-bundle width=1.0}
Bir enlem çemberi üzerinde $SO(3) \to S^2$ demeti. (a) Çemberin her $p$ noktasında teğet düzlemin bir $(v, w)$ çatısı; $v$ çember boyuncadır. (b) Çember üzerindeki bütün çatılar bir simit oluşturur. Koordinatları, $p$'nin konumu ile çatının döndürüldüğü açıdır. Yatay eğri (a)'daki seçimdir ve düşey çember bir liftir.
:::

## Yükseltme

$I = [0, 1]$ olsun ve $\Pi_n = (I^n \times \{0\}) \cup (\partial I^n \times I)$, $I^{n+1}$ küpünün tabanı ile yan yüzleri olsun. $n = 0$ için bu, $I$'nın $0$ noktasıdır.

::: lemma lem:gsub-homotopy-lifting (Homotopilerin yükseltilmesi) {lean="none: Mathlib has the lifting of homotopies only for covering maps"}
$p \colon P \to M$ bir asli demet olsun. $F \colon I^n \times I \to M$ sürekli olsun ve $f \colon \Pi_n \to P$, $\Pi_n$ üzerinde $p \circ f = F$ olan sürekli bir dönüşüm olsun. O zaman $p \circ \tilde F = F$ olan ve $\Pi_n$ üzerinde $\tilde F = f$ olan sürekli bir $\tilde F \colon I^n \times I \to P$ vardır.
:::

::: proof
Önce $P = N \times H$ olsun. O zaman $f_2 \colon \Pi_n \to H$ olmak üzere $f = (F, f_2)$'dir. Küpün, üst yüzünün merkezinin yukarısındaki bir noktadan izdüşümü bir $r \colon I^n \times I \to \Pi_n$ retraksiyonudur. $\tilde F = (F, f_2 \circ r)$ dönüşümü bir yükseltmedir.

Genel durumda @thm:cpt-lebesgue-number gereğince öyle bir $m$ vardır ki $F$, $I^n \times I$ içindeki ızgaranın, kenarı $1/m$ olan her küpünü yerel aşikârlaştırması olan bir $N$ açık kümesinin içine götürür. $\tilde F$'yi, tabandan başlayarak, $I^n \times [i/m, (i+1)/m]$ katmanları üzerinde birbiri ardına kuruyoruz. Bir katmanın içinde $I^n$ ızgarasının $D$ yüzlerini boyutlarının sırasıyla, noktalardan yukarı doğru ele alıyoruz. $D$, $\partial I^n$ içindeyse $f$, $D \times [i/m, (i+1)/m]$ üzerinde $\tilde F$'yi verir. Değilse $\tilde F$ bu kutunun tabanında ve yan yüzlerinde biliniyordur; yan yüzler boyutu daha küçük yüzlerin üzerindedir. Birinci durum onu kutuya genişletir. Parçalar buluştukları yerlerde uyuşur, dolayısıyla sürekli bir dönüşüm oluşturur.
:::

$n = 0$ için lemma yolları yükseltir. $\dim H > 0$ ise yükseltme biricik değildir.

## Tam dizi

$e \in G$ ve $e \in H$ taban noktalarını ve $o = eH \in G/H$'yi sabitleyin. $i \colon H \to G$ içerme dönüşümü olsun. Bir $G$ Lie grubu için $\pi_0(G)$, bileşenlerinin kümesi olsun. Bu, $G/G_0$ grubudur. $\pi_0(G/H)$ kümesinin genel olarak bir çarpımı yoktur, yalnızca taban noktası, yani $o$'nun bileşeni vardır. Aşağıdaki dizi, gelen dönüşümün görüntüsü sonraki dönüşümün çekirdeği ise o yerde *tamdır*. Çekirdek, birim elemana ya da taban noktasına giden elemanların kümesidir. Gruplar arasında bu, bir [[exact-sequence|tam dizinin]] olağan anlamıdır.

$\gamma$, $G/H$ içinde $o$'da bir ilmek olsun. $n = 0$ için @lem:gsub-homotopy-lifting gereğince $G$ içinde $g(0) = e$ ve $\pi \circ g = \gamma$ olan bir $g$ yolu vardır. O zaman $g(1) \in H$'dir ve şunu tanımlarız:
$$ \partial \colon \pi_1(G/H, o) \to \pi_0(H) , \qquad \partial[\gamma] = \text{şu elemanın bileşeni: } g(1)^{-1} . $$ {#eq:gsub-boundary}

::: theorem thm:gsub-exact-sequence (Bir bölüm uzayının tam dizisi) {lean="none: Mathlib has homotopy groups, but not the long exact sequence of a fibration"}
$H$, bir $G$ Lie grubunun kapalı bir alt grubu olsun. $G$'nin ya da $H$'nin bağlantılı olmasını istemiyoruz. Şu dizi
$$ \pi_1(H) \xrightarrow{i_*} \pi_1(G) \xrightarrow{\pi_*} \pi_1(G/H) \xrightarrow{\partial} \pi_0(H) \xrightarrow{i_*} \pi_0(G) \xrightarrow{\pi_*} \pi_0(G/H) $$ {#eq:gsub-sequence}
tamdır ve son dönüşüm örtendir. İlk dört dönüşüm grup homomorfizmasıdır. Her sürekli $S^2 \to G/H$ dönüşümü bir sabit dönüşüme homotop ise $i_* \colon \pi_1(H) \to \pi_1(G)$ birebirdir.
:::

::: proof
*$\partial$ dönüşümü.* $F$, $o$'daki ilmeklerin $\gamma$'dan $\gamma'$'ye bir homotopisi olsun ve $g, g'$, $e$'den başlayan yükseltmeler olsun. $t$ ilmekler boyunca olmak üzere $F(s, t)$ yazın. $F$'yi, $n = 1$ için lemma ile yükseltiyoruz; burada roller şöyledir: taban, $e$ sabit yükseltmesiyle $t = 0$'dır ve yan kenarlar, $g$ ve $g'$ ile $s = 0$ ve $s = 1$'dir. Üst kenar $t = 1$'de yükseltme, $H$ içinde $g(1)$'den $g'(1)$'e bir yoldur. Demek ki $\partial$ iyi tanımlıdır. $g_1, g_2$, $\gamma_1, \gamma_2$'nin yükseltmeleri ve $h_1 = g_1(1)$ olsun. $t \mapsto g_2(t)h_1$ yolu $\gamma_2$'yi yükseltir ve $h_1$'de başlar. Demek ki önce $g_1$ ve sonra bu yol, $\gamma_1 \cdot \gamma_2$'yi yükseltir. Bitiş noktası $g_2(1)g_1(1)$'dir ve bunun tersi $g_1(1)^{-1}g_2(1)^{-1}$'dir. Dolayısıyla $\partial$ bir homomorfizmadır.

*$\pi_1(G)$'de.* $H$ içindeki bir ilmek sabit bir ilmeğe gider. $g$, $G$ içinde $e$'de bir ilmek olsun ve $\pi \circ g$, ilmeklerin bir $F(t, s)$ homotopisiyle sabit ilmeğe homotop olsun. $F$'yi, $s = 0$ tabanında $g$ ve yan kenarlarda $e$ ile yükseltin. $s = 1$ üst kenarında yükseltme $H$ içinde bir ilmektir. Demek ki $[g] \in i_*\pi_1(H)$'dir.

*$\pi_1(G/H)$'de.* $g$, $G$ içinde bir ilmek ise $\pi \circ g$'yi yükseltir ve $\partial[\pi \circ g]$, $e$'nin bileşenidir. Tersine, $g$, $\gamma$'nın $g(1) \in H_0$ olan bir yükseltmesi olsun. $c$, $H_0$ içinde $g(1)$'den $e$'ye bir yol olsun. O zaman $g \cdot c$, $G$ içinde bir ilmektir ve $\pi \circ (g \cdot c)$, $\gamma$ ve ardından bir sabit yoldur. Demek ki $[\gamma] = \pi_*[g \cdot c]$'dir.

*$\pi_0(H)$'de.* $G$ içinde, $\gamma$'nın $g$ yükseltmesi $e$'yi $g(1)$'e bağlar, dolayısıyla $g(1)^{-1} \in G_0$'dır. Tersine, $h \in H \cap G_0$ olsun ve $g$, $G$ içinde $e$'den $h^{-1}$'e bir yol olsun. O zaman $\pi \circ g$, $o$'da bir ilmektir ve $\partial$ onun sınıfını $h$'nin bileşenine götürür.

*$\pi_0(G)$'de.* $g \in G$, bir $h \in H$ içeren bir bileşendeyse $gH$, $hH = o$'nun bileşenindedir. Tersine, $\gamma$, $G/H$ içinde $gH$'den $o$'ya bir yol olsun. $g$'de başlayan bir yükseltme $H$'de biter. Demek ki $g$'nin bileşeni $H$'nin bir elemanını içerir. $\pi$ örten olduğundan son dönüşüm örtendir.

*Birebirlik.* $c$, $H$ içinde, $G$ içinde sabit ilmeğe homotop olan bir ilmek olsun. Homotopi, tabanda $c$ ve diğer üç kenarda $e$ olan bir $F \colon I^2 \to G$ dönüşümüdür. Demek ki $\pi \circ F$, $\partial I^2$ üzerinde sabittir ve $q \colon I^2 \to I^2/\partial I^2 = S^2$ bölüm dönüşümü ve sürekli bir $\hat f \colon S^2 \to G/H$ için $\hat f \circ q$'dur. $\hat f$ bir sabit dönüşüme homotop ise $D^3$ yuvarının sürekli bir $\hat F$ dönüşümüne genişler: yarıçapı $r$ olan küre üzerinde homotopinin $1 - r$ anındaki hâlini kullanırız. $b = q(\partial I^2)$ olsun. Şu dönüşüm
$$ I^2 \times I \to G/H , \qquad (x, s) \mapsto \hat F((1 - s)q(x) + sb) $$
$s = 0$ için $\pi \circ F$'dir. $s = 1$ için ve $x \in \partial I^2$ için $o$'dur. Onu $n = 2$ için lemma ile yükseltin; burada yükseltme $s = 0$ için $F(x)$'tir ve yan yüzlerde bütün $s$ için $F(x)$'tir. $s = 1$ için yükseltme, $\partial I^2$ üzerinde $F$ ile aynı değerleri alan bir $I^2 \to H$ dönüşümüdür. Demek ki $c$, $H$ içinde sabit ilmeğe homotoptur.
:::

::: example ex:gsub-sequence-so3 ($S^2$ neden önemlidir)
$H = SO(2)$ ile $SO(3) \to S^2$ için dizi $\mathbb{Z} \to \pi_1(SO(3)) \to 1$ ile başlar. Demek ki $e_3$ çevresindeki tam tur, iki elemanlı bir grup olan $\pi_1(SO(3))$'ü üretir ve $i_*$ birebir değildir. $S^2$'nin birim dönüşümü bir sabit dönüşüme homotop değildir (@cor:pou-sphere-identity; bu da sürekli bir dönüşüme yakın pürüzsüz bir dönüşüm kullanır).
:::

::: check chk:gsub-bundles
1. $G = SU(2)$ içinde $H = \{\pm I\}$ olsun. Tam diziyi yazın ve ondan $\pi_1(SO(3))$'ü bulun.
2. $G/H$ basit bağlantılı ve $G$ bağlantılı olsun. $H$'nin bağlantılı olduğunu gösterin.
3. Bir $\pi \colon G \to G/H$ asli demetinin pürüzsüz bir $s$ kesiti, yani $\pi \circ s = \mathrm{id}$ olan bir dönüşümü vardır. $G$'nin $G/H \times H$'ye difeomorf olduğunu gösterin.
:::
