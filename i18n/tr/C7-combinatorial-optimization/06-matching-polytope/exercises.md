---
title: "Alıştırmalar"
source: content/C7-combinatorial-optimization/06-matching-polytope/exercises.md
source_hash: "1866def7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mpol-quarter {level=1}
Bütün elemanları $\frac14$ olan $4 \times 4$ matrisi dört permütasyon matrisinin bir karışımı olarak yazın. Üç tanesi neden yetmez?
:::

::: exercise exr:mpol-fractional-triangle {level=1}
$P$, $\mathbb{R}^3$'te $x_1 + x_2 \le 1$, $x_1 + x_3 \le 1$ ve $x_2 + x_3 \le 1$ olan bütün $x \ge 0$'ların kümesi olsun. $P$'nin köşelerinin tam olarak @fig:mpol-triangle içindeki beş köşe olduğunu gösterin.
:::

::: exercise exr:mpol-five-cycle {level=1}
Beş köşeli bir döngünün bütün köşelerinin çiçek eşitsizliğini yazın. $x \ge 0$ ve $x(\delta(v)) \le 1$ olan programın hangi köşesi onu ihlal eder? Onun yüzünde hangi eşlemeler vardır ve bu yüz bir faset midir?
:::

::: exercise exr:mpol-square-slack {level=1}
Kenarı 1 olan bir karenin gevşeklik matrisini yazın. Rankının 3, negatif olmayan rankının 4 olduğunu gösterin.
:::

::: exercise exr:mpol-neighbors {level=2}
$G$ paralel ayrıtı olmayan bir çizge, $M$ ve $N$ de iki farklı mükemmel eşleme olsun. $\chi^M$'den $\chi^N$'ye giden doğru parçasının ancak ve ancak $M \cup N$ tam olarak bir döngü içeriyorsa $\operatorname{PM}(G)$'nin bir yüzü olduğunu gösterin.
:::

::: exercise exr:mpol-birkhoff-count {level=2}
Her çift stokastik $n \times n$ matrisin en çok $(n-1)^2 + 1$ permütasyon matrisinin bir karışımı olduğunu gösterin.
:::

::: exercise exr:mpol-regular {level=2}
$r \ge 1$ olsun; $G$, ilmeği olmayan ve her köşesinin $r$ ayrıtı olan bir çizge olsun; köşelerin sayısı da çift olsun. $\lvert U \rvert$'su tek sayı olan her $\delta(U)$ kesiminin en az $r$ ayrıtı olduğunu varsayın. $G$'nin her ayrıtının bir mükemmel eşlemede olduğunu gösterin.
:::

::: exercise exr:mpol-cubic {level=2}
$G$, ilmeği olmayan, her köşesinin üç ayrıtı olan bir çizge olsun ve hiçbir ayrıtı köprü olmasın. $x_e = \frac13$ noktasıyla, her ayrıtın bir mükemmel eşlemede olduğunu gösterin. Demek ki Petersen teoremi (@thm:match-petersen) Edmonds teoreminden çıkar.
:::

::: exercise exr:mpol-half-integral {level=2}
$G$ ilmeği olmayan bir çizge, $x$ de $\{x \in \mathbb{R}^E : x \ge 0, \ x(\delta(v)) = 1 \ (v \in V)\}$ kümesinin bir köşesi olsun. $x$'in bütün elemanlarının 0, $\frac12$ ya da 1 olduğunu ve değeri $\frac12$ olan ayrıtların, uzunluğu tek sayı olan ve ortak köşesi bulunmayan döngüler oluşturduğunu gösterin.
:::

::: exercise exr:mpol-two-forms {level=2}
1. Her $v$ köşesi için $x(\delta(v)) = 1$ olsun ve $U$ köşe sayısı tek olan bir küme olsun. $x(\delta(U)) \ge 1$ koşulunun ancak ve ancak $x(E[U]) \le \frac12(\lvert U \rvert - 1)$ ise geçerli olduğunu gösterin.
2. Şimdi yalnızca $x \ge 0$ ve $x(\delta(v)) \le 1$ olsun. İki eşitsizlikten hangisi öbürünü gerektirir? Öbür yön için bir karşıörnek verin.
:::

::: exercise exr:mpol-edge-cover {level=2}
$G$, ilmeği olmayan ve her köşesinin bir ayrıtı olan bir çizge olsun. *Ayrıt örtüsü politopu*, bütün $F$ [[edge-cover|ayrıt örtülerinin]] (@def:gmat-edge-cover) $\chi^F$ vektörlerinin örtüsüdür.

1. Onun her noktasının $0 \le x_e \le 1$ koşulunu ve köşe sayısı tek olan her $U$ kümesi için $x(E[U]) + x(\delta(U)) \ge \frac12 (\lvert U \rvert + 1)$ koşulunu sağladığını gösterin.
2. $G$ iki parçalı olsun. $0 \le x_e \le 1$ ve her $v$ için $x(\delta(v)) \ge 1$ koşullarının politopu betimlediğini gösterin.
3. Bir üçgen için 1. maddedeki sistemin politopu betimlediğini gösterin. Köşe sayısı tek olan $V$ kümesi politopun hangi köşesini kesip atar?

(1. maddedeki sistem her çizge için doğrudur [@schrijver2003, Bölüm 27].)
:::

::: exercise exr:mpol-rank-side {level=2}
$S$, $p$ satırlı ve $q$ sütunlu, negatif olmayan bir matris olsun. $\operatorname{rank}(S) \le \operatorname{rk}_+(S) \le \min(p, q)$ olduğunu gösterin. İkinci eşitsizlik $\operatorname{xc}(P)$ için hangi iki sınırı verir?
:::

::: exercise exr:mpol-isolation {level=3}
Kısım 6.9'un yalıtma lemmasını ispatlayın. Bir $e$ elemanı için bütün öbür elemanların ağırlıklarını sabit tutun ve $w_e$'yi büyütün. $w_e$'nin, hem $e$'yi içeren bir en hafif kümenin hem de $e$'yi içermeyen bir en hafif kümenin var olduğu en çok bir $\alpha_e$ değeri bulunduğunu gösterin. İki küme birden en hafifse ne çıkar?
:::

::: exercise exr:mpol-join-from-matching {level=3}
@thm:mpol-t-join teoremini @thm:mpol-edmonds teoreminden türetin. $x$, @eq:mpol-join-system sistemini sağlasın ve $N \ge 4$, her $e$ için $x_e \le N/16$ olan bir çift sayı olsun. Her $uv$ ayrıtının yerine, yeni köşeler arasında, hiçbirinin ortak ucu olmayan $N$ ayrıt koyun. $G$'nin her $v$ köşesi için $C_v$, $v$'deki yeni uçların kümesi olsun; $v \in T$ ise buna bir $v^*$ köşesi daha ekleyin. $C_v$'nin bütün köşe çiftlerini birer ayrıtla birleştirin. Yeni çizgeye $G'$ deyin.

1. $G'$'nün her mükemmel eşlemesinin $G$'nin öyle bir $J$ $T$-bağını verdiğini gösterin ki $J$'nin her ayrıtının $N$ kopyasından en az biri eşlemede olsun.
2. $e$'nin her kopyasına $x_e / N$ değerini verin. $C_v$'nin içindeki ayrıtlar için, $G'$'nün her köşesindeki toplam 1 olacak biçimde pozitif değerler bulun. ($pq$ ayrıtı için $\alpha + \beta_p + \beta_q$'yu deneyin.)
3. Yeni noktanın $G'$'nün bütün tek pariteli kesim eşitsizliklerini sağladığını gösterin ve ispatı bitirin.
:::

::: exercise exr:mpol-tree-extension {level=3}
$G = (V, E)$, $n$ köşeli, bağlantılı, ilmeği ve paralel ayrıtı olmayan bir çizge olsun. Her $k$ köşesi ve her $ij$ ayrıtı için iki $\lambda_{kij} \ge 0$ ve $\lambda_{kji} \ge 0$ bilinmeyeni ile şu denklemleri alın:
$$ x_{ij} = \lambda_{kij} + \lambda_{kji}, \qquad \sum_{j} \lambda_{kij} = 1 \ (i \ne k), \qquad \sum_j \lambda_{kkj} = 0 . $$
Toplamlar $i$'nin ve $k$'nin $j$ komşuları üzerindendir. Bunun, kapsayan ağaç politopunun $O(n^3)$ eşitsizlikli bir genişletilmiş formülasyonu olduğunu gösterin.
:::

::: exercise exr:mpol-general-facets {level=4 source=pulleyblankedmonds1974}
@thm:mpol-general-facets teoremini, ilmeği ve paralel ayrıtı olmayan bir $G$ çizgesi için ispatlayın. $\operatorname{M}(G)$'nin boyutunun $\lvert E \rvert$ olduğunu kullanın. Demek ki bir fasetin bir çarpan farkıyla yalnızca bir eşitsizliği vardır ve onun katları olmayan iki geçerli eşitsizliğin toplamı faset vermez.

1. $x_e \ge 0$'ın her zaman bir faset verdiğini gösterin.
2. $x(\delta(v)) \le 1$'in tam olarak teoremin 2. maddesindeki köşeler ve ayrıtlar için bir faset verdiğini gösterin.
3. $\lvert U \rvert \ge 3$ olan $U$'nun çiçek eşitsizliği, bir köşenin vermediği bir faset versin. $G[U]$'nun faktör-kritik olduğunu ve herhangi bir köşesi olmadan bağlantılı kaldığını gösterin.
4. Şimdi $H = G[U]$'nun iki özelliği de olsun ve yüzdeki bütün eşlemeler için $ax = \beta$ geçerli olsun. Her $f \notin E[U]$ için $a_f = 0$ olduğunu gösterin. $px$, $H$'nin bir ayrıtı olmak üzere, $H$'de $\frac12(\lvert U \rvert - 1)$ ayrıtı olan bir eşleme $x$'i örtmüyor ve $pz$'yi içeriyorsa $a_{px} = a_{pz}$ olduğunu gösterin.
5. $H$'nin $p$'deki ayrıtlarının hepsinin $a$ değerinin aynı olmadığını varsayın. $p$'yi iki köşeye bölün; birinde bir değerin ayrıtları, öbüründe geri kalanlar olsun. Tutte-Berge formülünü kullanarak bir çelişki bulun ve ispatı bitirin.
:::

::: exercise exr:mpol-forty-points {level=2 compute=true}
Kenarı 1000 olan bir karede 40 rastgele nokta seçin ve maliyet olarak yukarı yuvarlanmış uzaklıkları alın. Kısım 6.9'un döngüsünü çalıştırın. Kaç tura ihtiyacı var, kaç eşitsizlik ekliyor ve ilk değer sonuncudan ne kadar uzak? Bunu birkaç nokta kümesi için yineleyin. İlk turda değeri $\frac12$ olan ayrıtlara bakın.
:::

::: exercise exr:mpol-lean-birkhoff {level=3 lean=true}
Mathlib'de Birkhoff-von Neumann teoremi vardır. Lean'de onu kullanarak şunu ispatlayın: $M$ bir çift stokastik $n \times n$ matris ve $c$ herhangi bir maliyet tablosu ise en az bir $\sigma$ permütasyonu için $\sum_i c_{i \sigma(i)} \le \sum_{i,j} c_{ij} M_{ij}$'dir.
:::

## Konuşalım

- *Öğretin.* Kâğıda iki üçgen çizin ve bir arkadaşınıza altı yarım çift verin. Altı oyuncunun neden böyle oynayamayacağını sorun ve eksik eşitsizliği birlikte bulun.
- Çift stokastik bir matris, bir hafta için adil bir plandır. Onu günlere böldüğünüzde insanların hangi istekleri kaybolur?
- Proje: Küçük bir kulübün programında her oyuncu çifti, sezonun verilen bir bölümü boyunca karşılaşıyor. Bunun, turların bir karışımı olup olmadığını öğrenin ya da onu yasaklayan, eleman sayısı tek olan bir küme bulun.
