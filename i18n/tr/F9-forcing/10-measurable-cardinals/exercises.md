---
title: Alıştırmalar
source: content/F9-forcing/10-measurable-cardinals/exercises.md
source_hash: "b051221f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu alıştırmalarda, başka bir şey söylenmedikçe, $\kappa$ ölçülebilir bir kardinaldir. $U$, $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre ise $j : \mathbf{V} \to M$ onun Kısım 10.5'teki gömmesidir.

::: exercise exr:msbl-principal {level=1}
$S$ bir küme ve $a \in S$ olsun. $U = \{A \subseteq S : a \in A\}$ temel ultrafiltresinin her sonsuz $\mu$ kardinali için $\mu$-tam olduğunu gösterin. Karşıtını da gösterin: $S$ üzerinde, her sonsuz $\mu$ kardinali için $\mu$-tam olan bir ultrafiltre temeldir.
:::

::: exercise exr:msbl-small-unions {level=1}
$\mu$ sonsuz bir kardinal ve $U$, $S$ üzerinde bir ultrafiltre olsun. $U$'nun ancak ve ancak ölçüsü $0$ olan, sayısı $\mu$'den az kümelerin her birleşiminin ölçüsü $0$ ise $\mu$-tam olduğunu gösterin. Sonra şunu gösterin: $U$ $\mu$-tam ise ve $S$, sayısı $\mu$'den az parçaya bölünürse, parçalardan yalnız biri büyüktür.
:::

::: exercise exr:msbl-omega {level=1}
$\omega$'nın, “sayılamaz” sözcüğü dışında, ölçülebilir kardinal tanımını sağladığını gösterin. @thm:msbl-inaccessible ispatının iki kısmından hangileri $\omega$ için doğrudur? $\omega$ üzerinde, büyük bir küme üzerinde $f(n) < n$ olan her fonksiyonun büyük bir küme üzerinde sabit olmasını sağlayan temel olmayan bir ultrafiltre var mıdır?
:::

::: exercise exr:msbl-not-moved {level=1}
$f : \kappa \to \omega_5$ bir fonksiyon olsun. En az bir $\beta < \omega_5$ için $[f] = \beta$ olduğunu gösterin. $j(\omega)$, $j(\omega_5)$ ve $j(\{3, \omega\})$ nedir? Her $\alpha < \kappa$ için $j(\kappa + \alpha) = j(\kappa) + \alpha$ olduğunu gösterin.
:::

::: exercise exr:msbl-small-sets {level=2}
$U$, bir $S$ kümesi üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun. $|A| < \kappa$ olan her $A \subseteq S$ kümesinin ölçüsünün $0$ olduğunu gösterin. Buna göre $|S| = \kappa$ ise her büyük kümenin $\kappa$ elemanı vardır. $S = \kappa^+$ üzerinde, yalnızca $\kappa$ elemanı olan bir büyük kümesi bulunan böyle bir $U$ bulun.
:::

::: exercise exr:msbl-club {level=2}
$U$, $\kappa$ üzerinde normal bir ultrafiltre ve $C \subseteq \kappa$ bir club olsun. $C \in U$ olduğunu önce $\xi \mapsto \sup(C \cap \xi)$ fonksiyonuyla, sonra $j(C)$ ile gösterin.
:::

::: exercise exr:msbl-regular-cardinals {level=2}
$U$, $\kappa$ üzerinde normal bir ultrafiltre olsun. $\{\alpha < \kappa : \alpha \text{ düzenli bir kardinaldir}\} \in U$ olduğunu Kısım 10.3'ün yöntemleriyle gösterin. Büyük bir küme üzerinde $\operatorname{cf} \alpha < \alpha$ olduğunu varsayın. Böyle her $\alpha$ içinde kofinal bir fonksiyon seçin ve normalliği bir kez $\operatorname{cf}$ için, sonra da kofinal fonksiyonların her yeri için birer kez kullanın.
:::

::: exercise exr:msbl-gch {level=2}
Her sonsuz $\alpha < \kappa$ kardinali için $2^\alpha = \alpha^+$ olduğunu varsayın. $2^\kappa = \kappa^+$ olduğunu gösterin. Eşitliğin, bir normal ultrafiltrede bulunan bir küme üzerinde doğru olması yeterlidir.
:::

::: exercise exr:msbl-v-kappa {level=2}
$U$, $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun. $V_{\kappa + 1} \subseteq M$ ve $V_{\kappa + 2} \not\subseteq M$ olduğunu gösterin.
:::

::: exercise exr:msbl-principal-ult {level=2}
$U$, $S$ üzerinde, $a$ noktasını içeren kümelerin temel ultrafiltresi olsun. $\operatorname{Ult}(\mathbf{V}, U)$ yapısının çöküşünün $[f]$'yi $f(a)$'ya gönderdiğini gösterin. Buna göre $M = \mathbf{V}$'dir ve $j$ birim fonksiyondur.
:::

::: exercise exr:msbl-limits {level=2}
Erişilemez kardinallerin limiti olan $\kappa$ tane erişilemez $\alpha < \kappa$ kardinali bulunduğunu gösterin. Sonra aynısını, bu yeni türden kardinallerin erişilemez limitleri için gösterin.
:::

::: exercise exr:msbl-tree-property {level=2}
$T$, yüksekliği $\kappa$ olan ve her düzeyi boş olmayıp $\kappa$'dan az düğüm içeren bir ağaç olsun. $T$'nin her düzeyle kesişen bir dalı olduğunu gösterin. Buna göre $\kappa$ üzerinde, Aronszajn'ın $\omega_1$ üzerinde bulduğu türden bir ağaç yoktur (@thm:gchl-aronszajn).
:::

::: exercise exr:msbl-iterate {level=3}
$U$, $\kappa$ üzerinde temel olmayan $\kappa$-tam bir ultrafiltre olsun.

1. $M$ içinde $j(U)$ kümesinin, $j(\kappa)$ üzerinde temel olmayan $j(\kappa)$-tam bir ultrafiltre olduğunu gösterin. $k : M \to N$, $M$'nin $j(U)$'dan tanımladığı gömme olsun. Kritik noktası nedir?
2. Her $x$ kümesi için $k(j(x)) = j(j(x))$ olduğunu ve $j \restriction M$ kısıtlamasının $M$'den $N$'ye elemanter bir gömme olduğunu gösterin. Buna göre $k$ ve $j \restriction M$, $M$'den $N$'ye, bütün $j(x)$ kümeleri üzerinde aynı değeri alan iki gömmedir. Bunların farklı olduğunu gösterin.
3. $U^2$, $\{\alpha : \{\beta : (\alpha, \beta) \in X\} \in U\} \in U$ koşulunu sağlayan bütün $X \subseteq \kappa \times \kappa$ kümelerinin ailesi olsun. $U^2$'nin temel olmayan $\kappa$-tam bir ultrafiltre olduğunu ve gömmesinin $k \circ j : \mathbf{V} \to N$ olduğunu gösterin.
:::

::: exercise exr:msbl-l-of-u {level=3}
$U$, $\kappa$ üzerinde normal bir ultrafiltre ve $W = U \cap \mathbf{L}[U]$ olsun.

1. $W$ neden $\mathbf{L}[U]$ içindedir? “$W$, $\kappa$ üzerinde normal bir ultrafiltredir” önermesinin $\mathbf{L}[U]$ içinde doğru olduğunu gösterin. Buna göre $\kappa$ orada ölçülebilirdir.
2. $\mathbf{L}[U] = \mathbf{L}[W]$ olduğunu gösterin. Buna göre $\mathbf{L}[U]$, “en az bir normal $D$ ultrafiltresi için $\mathbf{V} = \mathbf{L}[D]$” cümlesini sağlar.
:::

::: exercise exr:msbl-real-valued {level=3 source=ulam1930}
$m : \mathcal{P}(S) \to [0, 1]$, Kısım 10.1'deki 1-3 numaralı özellikleri taşısın ve $m$'nin atomu olmasın.

1. $m(A) > 0$ ve $\varepsilon > 0$ olsun. $0 < m(B) < \varepsilon$ olan bir $B \subseteq A$ bulun.
2. $m(A) > 0$ olsun. $m(B) = m(A) / 2$ olan bir $B \subseteq A$ bulun. $A$'nın ayrık alt kümelerini adım adım toplayın. Her adımda, ölçüsü mümkün olanın en az yarısı olan bir küme alın.
3. $S$'yi yarılara, dörtte birlere ve böyle devam ederek parçalara bölün. Parçaların numaralarını ikilik basamaklar olarak kullanın ve bir $\varphi : S \to [0, 1]$ dönüşümü elde edin. $\nu(X) = m(\varphi^{-1}(X))$ ifadesinin, $[0, 1]$'in bütün alt kümeleri üzerinde, her $x$ noktası için $\nu(\{x\}) = 0$ olan bir ölçü olduğunu ve Lebesgue ölçüsünü genişlettiğini gösterin.
4. $\omega_1$ üzerinde 1-3 numaralı özellikleri taşıyan bir fonksiyon olmadığını gösterin. $\beta < \omega_1$ için $f_\beta : \beta \to \omega$ birebir fonksiyonlarını ve $A_{n, \xi} = \{\beta > \xi : f_\beta(\xi) = n\}$ kümelerini kullanın. Madde 3'teki gibi bir ölçü varsa CH için ne sonuç çıkar?
:::

::: exercise exr:msbl-kunen {level=4 source=kunen1971}
Bu alıştırma @thm:msbl-kunen ifadesini ispatlar. $j : \mathbf{V} \to \mathbf{V}$ aşikâr olmayan bir elemanter gömme olsun. Bu, $j$'den söz eden formüller için ayırma ve yerine koymanın doğru olduğu herhangi bir sınıftır. $\kappa_0 = \operatorname{crit}(j)$, $\kappa_{n + 1} = j(\kappa_n)$ ve $\lambda = \sup_n \kappa_n$ olsun.

1. $\lambda$'nın bir kardinal olduğunu, $j(\lambda) = \lambda$ ve $j(\lambda^+) = \lambda^+$ olduğunu gösterin.
2. $S = \{\beta < \lambda^+ : \operatorname{cf} \beta = \omega\}$ olsun. $S$'nin, $\alpha < \kappa_0$ için durağan $S_\alpha$ kümelerinin ayrık birleşimi olduğunu gösterin. $f_\beta : \beta \to \lambda$ birebir fonksiyonlarını ve $\xi < \lambda^+$ ile $\eta < \lambda$ için $\{\beta \in S : \beta > \xi, \ f_\beta(\xi) = \eta\}$ kümelerini kullanın. $\lambda^+$ içindeki en çok $\lambda$ tane club'ın kesişiminin bir club olduğunu kullanabilirsiniz.
3. $(T_\alpha)_{\alpha < \kappa_1}$, $(S_\alpha)_{\alpha < \kappa_0}$ dizisinin $j$ altındaki görüntüsü olsun. $T_\alpha$ kümelerinin durağan olduğunu ve $S$'yi ayrık parçalara böldüğünü, ayrıca $\alpha < \kappa_0$ için $T_\alpha = j(S_\alpha)$ olduğunu gösterin.
4. Öyle bir $C \subseteq \lambda^+$ club'ı bulunduğunu gösterin ki her $\beta \in C \cap S$ için $j(\beta) = \beta$ olsun.
5. Bir $\beta \in C \cap T_{\kappa_0}$ alıp inceleyin ve çelişkiyi bulun. Seçim aksiyomunu nerede kullandınız ve $j$'nin $\mathbf{V}$'nin tamamına gittiğini nerede kullandınız?
:::

::: exercise exr:msbl-sixty {level=2 compute=true}
`examples/F9/measurable` paketini kullanın. `Points(60)` kümesinin ikilileri üzerinde, $1, \dots, 20$ tohumları için 20 tane `Random(seed, 2)` boyamasını alın. `Homogeneous` fonksiyonunun bulduğu en büyük homojen küme nedir ve `Bound` neyi garanti eder? En büyük boyutlu bir homojen küme bulan `Largest` ile karşılaştırın.
:::

::: exercise exr:msbl-lean {level=2 lean=true}
@prop:msbl-least ifadesini Lean'de yazın ve ispatlayın. Sayılabilir tam bir ultrafiltre, `CountableInterFilter (U : Filter α)` örneği olan bir `U : Ultrafilter α` nesnesidir. “En küçük” sözü bir varsayıma dönüşür: böyle temel olmayan bir ultrafiltresi olan her tipin en az `#α` elemanı vardır. Sonuç `CardinalInterFilter (U : Filter α) #α` ifadesidir.
:::

## Konuşalım

- *Bir arkadaşınıza açıklayın.* Ölçülebilir bir kardinalin neden $\mathbf{V} = \mathbf{L}$ ile çeliştiğini @fig:msbl-scott yardımıyla açıklayın. “Ultrakuvvet” sözcüğünü kullanmayın.
- Büyük kardinallerin var olduğu ispatlanamaz ve tutarlı olduklarını da ispatlayamayız. Kümeleri inceleyen insanlar onlara neden inanıyor? Sizin fikrinizi ne değiştirirdi?
- *Öğretin.* Bir masada altı kişilik bir grup var ve herhangi ikisi birbirini ya tanıyor ya da tanımıyor. Hepsi birbirini tanıyan üç kişi ya da herhangi ikisi birbirini tanımayan üç kişi bulun. Sonra şunu sorun: $\kappa$ kişi varsa ispat ne yapar?
- Proje: paketi, bir renk seçmeden önce birkaç adım ileriye bakacak şekilde değiştirin. 100 nokta için bulduğu kümeler ne kadar daha iyidir?
