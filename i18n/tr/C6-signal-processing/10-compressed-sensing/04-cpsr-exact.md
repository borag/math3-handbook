---
title: "Tam geri kazanma"
source: content/C6-signal-processing/10-compressed-sensing/04-cpsr-exact.md
source_hash: "a8928692"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi dönüm noktasını ispatlıyoruz. Varsayım seyrek vektörlerin uzunlukları hakkındadır, sonuç ise 1-normu hakkındadır. Sıfır uzayı özelliği ikisini birleştirir.

::: theorem thm:cpsr-exact-recovery (Taban takibiyle tam geri kazanma) {lean="none: the exact recovery from delta_2k needs the null space property from the isometry constant with a split of the null vector into blocks of k entries, which has no short proof from Mathlib"}
$A$, $\mathbb{K}$ üzerinde bir $m \times N$ matris ve $2k \le N$ olsun. $\delta_{2k} < \frac13$ ise her $k$-seyrek $x \in \mathbb{K}^N$ vektörü, $y = Ax$ için taban takibinin biricik çözümüdür.
:::

İspatın fikri şudur. Sıfır uzayının bir $h$ vektörü seyrek değildir, dolayısıyla $\delta_{2k}$ sabiti $h$'nin kendisi hakkında hiçbir şey söylemez. $h$'yi, elemanlarını büyüklük sırasına koyup $k$ elemanlık bloklara keseriz (@fig:cpsr-blocks). Her blok seyrektir ve iki blok birlikte $2k$-seyrektir. Blokların görüntülerinin toplamı $0$'dır. Birinci blok fazla büyük olsaydı görüntüsü ötekilerin görüntüleriyle götürülemezdi, çünkü bunlar ona neredeyse ortogonaldir.

::: figure fig:cpsr-blocks {fig=c6-cpsr-blocks width=0.85}
Bir $h$ vektörünün elemanlarının azalan sıradaki büyüklükleri, $k = 4$ elemanlık bloklara kesilmiş. Birinciden sonraki her blokta elemanlar en çok, kendinden önceki bloğun kesikli bir çizgiyle çizilen ortalaması kadardır.
:::

::: proof
$h \ne 0$ ile $Ah = 0$ olsun ve $\delta = \delta_{2k}$ yazın. $S_0$, $h$'nin en büyük $k$ elemanının indislerinin kümesi, $S_1$ sonraki en büyük $k$ elemanın indislerinin kümesi olsun ve böyle sürsün. Son küme daha küçük olabilir. @thm:cpsr-null-space gereğince şunu göstermek yeter:
$$ \lVert h_{S_0} \rVert_1 < \tfrac12 \lVert h \rVert_1 , $$
çünkü en çok $k$ indisli başka hiçbir kümenin toplamı daha büyük değildir.

*Sonraki bloklar.* $j \ge 1$ için $S_j$'deki her elemanın büyüklüğü en çok $S_{j-1}$'deki her elemanınki kadardır, dolayısıyla en çok onların $\frac1k \lVert h_{S_{j-1}} \rVert_1$ ortalaması kadardır. $S_j$'de en çok $k$ eleman vardır, dolayısıyla şunlar geçerlidir:
$$ \lVert h_{S_j} \rVert \le \frac{1}{\sqrt k} \lVert h_{S_{j-1}} \rVert_1 , \qquad \text{ve} \qquad \sum_{j \ge 1} \lVert h_{S_j} \rVert \le \frac{1}{\sqrt k} \lVert h \rVert_1 . $$ {#eq:cpsr-blocks}

*Birinci blok.* $Ah = 0$'dan $A h_{S_0} = - \sum_{j \ge 1} A h_{S_j}$ elde ederiz. $h_{S_0}$ vektörü $k$-seyrektir ve $\delta_k \le \delta$'dır, dolayısıyla @lem:cpsr-disjoint şunu verir:
$$ (1 - \delta) \lVert h_{S_0} \rVert^2 \le \lVert A h_{S_0} \rVert^2 = - \sum_{j \ge 1} \langle A h_{S_0}, A h_{S_j} \rangle \le \delta \, \lVert h_{S_0} \rVert \sum_{j \ge 1} \lVert h_{S_j} \rVert . $$
$0$ olmayan $\lVert h_{S_0} \rVert$'ye böler ve @eq:cpsr-blocks bağıntısını kullanırız:
$$ \lVert h_{S_0} \rVert \le \frac{\delta}{1 - \delta} \cdot \frac{\lVert h \rVert_1}{\sqrt k} . $$ {#eq:cpsr-first-block}

*1-normu.* Cauchy-Schwarz eşitsizliği $\lVert h_{S_0} \rVert_1 \le \sqrt k \, \lVert h_{S_0} \rVert \le \frac{\delta}{1 - \delta} \lVert h \rVert_1$ verir. $\delta < \frac13$ için $\frac{\delta}{1 - \delta}$ çarpanı $\frac12$'den küçüktür.
:::

Tek bir matris bütün sinyallere hizmet eder. $A$'yı bir kez kontrol ettikten ya da rastgele bir $A$'nın yüksek olasılıkla iyi olduğunu ispatladıktan sonra teorem her $k$-seyrek $x$ için geçerlidir. Doğrusal programı çözerken $k$'yi ya da desteği bilmemiz gerekmez.

## Eşevrelilikle karşılaştırma

@prop:cpsr-coherence, $\delta_{2k} \le (2k - 1) \mu$ der. Demek ki $\delta_{2k} < \frac13$, $k < \frac12 \big(1 + \frac{1}{3\mu}\big)$ için sağlanır. @thm:sprs-basis-pursuit teoreminin doğrudan ispatı daha iyi olan $\frac12 \big( 1 + \frac1\mu \big)$ sınırını verdi. Hakkında yalnızca eşevreliliği bildiğimiz bir matris için yeni teorem eskisinden zayıftır.

::: example ex:cpsr-simplex (Düzgün bir simpleks)
$a_1, \dots, a_{11}$, $\mathbb{R}^{10}$'da merkezi $0$ olan düzgün bir simpleksin, birim vektörlere ölçeklenmiş köşeleri olsun. Herhangi ikisinin çarpımı $-\frac{1}{10}$, toplamları $0$'dır. @ex:cpsr-tetrahedron örneğindeki gibi, $s \ge 2$ için $\delta_s = \frac{s - 1}{10}$'dur. Demek ki $\delta_4 = 0.3 < \frac13$ ve $\delta_6 = 0.5$'tir; dönüm noktası bütün $2$-seyrek vektörlerin geri kazanıldığını ispatlar.

Sıfır uzayını $(1, \dots, 1)$ gerer. $k$ elemanlık bir küme 1-normunun $\frac{k}{11}$'ini taşır, dolayısıyla sıfır uzayı özelliği ancak ve ancak $k \le 5$ ise geçerlidir. $\mu = \frac{1}{10}$ eşevreliliği $k < 5.5$ verir; burada bu, gerçeğin tamamıdır.
:::

Kazanç rastgele matrislerle gelir. Süregelen $64 \times 256$ matris için, sütunlar ölçeklendikten sonra hesaplanan eşevrelilik $0.568$'dir. O zaman $\frac12 \big( 1 + \frac1\mu \big) = 1.38$ olur ve eski teorem yalnızca sıfırdan farklı tek bir elemanı olan vektörleri kapsar. Welch sınırının izin verdiği en küçük eşevrelilik olan $\mu = 0.108$ bile yalnızca $k \le 5$ verir. Küçük bir izometri sabiti, $m$ ile neredeyse orantılı olan bir $k$ için sağlanabilir. Bunu @sec:cpsr-random kısmında ispatlıyoruz.

::: check chk:cpsr-exact
1. İspat, $S_0$'ın $h$'nin *en büyük* elemanlarını içerdiğini nerede kullanır?
2. $\delta_2 = 0.3$ ise teorem ne söyler?
3. $\delta_{2k} = \frac12$ olduğunu varsayın. İspat $\lVert h_{S_0} \rVert_1$ için hangi sınırı verir ve bu sınır neden yararsızdır?
:::
