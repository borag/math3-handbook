---
title: Grup olarak geometri
source: content/G2-classical-geometry/12-erlangen/01-erl-program.md
source_hash: "d312b352"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cildin her bölümü bir nokta kümesini ve bu küme üzerindeki bir dönüşüm grubunu sabitledi. Teoremler de yalnızca dönüşümlerin koruduğu özelliklerden söz etti: Bölüm 2'de uzunluklar, Bölüm 5'te bir doğru üzerindeki oranlar, Bölüm 9'da çapraz oran. Klein bu alışkanlığı bir tanıma dönüştürdü.

::: definition def:erl-klein-geometry (Klein geometrisi)
Bir $X$ kümesi ile $X$ üzerinde geçişli (@def:act-fixed-points) etki eden (@def:act-action) bir $G$ grubundan oluşan $(X, G)$ ikilisine **Klein geometrisi** (Klein geometry) denir. $X$'in elemanları onun noktalarıdır, bir şekil de $X$'in bir alt kümesidir. $G$ içindeki bir $g$ için $F' = g \cdot F$ ise $F$ ve $F'$ şekilleri eştir.
:::

$G$ bir grup olduğu için eşlik bir denklik bağıntısıdır: birim eleman $F = 1 \cdot F$ verir, ters eleman $F' = g \cdot F$ eşitliğini tersine çevirir, çarpımlar da iki eşliği zincirler. Denklik sınıfları, $G$'nin şekiller kümesi üzerindeki yörüngeleridir. $G$'nin her noktayı her noktaya götürmesini isteriz, böylece hiçbir nokta özel olmaz. $0$ etrafındaki dönmelerle birlikte düzlem gibi özel bir noktası olan bir geometri, homojen bir geometrinin içindeki daha küçük bir geometridir.

::: definition def:erl-invariant (Değişmez)
$(X, G)$ bir Klein geometrisi olsun ve $\mathcal{F}$, her $F \in \mathcal{F}$ ve $g \in G$ için $g \cdot F$'nin $\mathcal{F}$ içinde olduğu bir şekil kümesi ya da nokta listeleri kümesi olsun. Her $g$ ve $F$ için $f(g \cdot F) = f(F)$ olan, $\mathcal{F}$'den bir kümeye giden bir $f$ dönüşümüne $\mathcal{F}$ üzerinde bir **değişmez** (invariant) denir. $f(F) = f(F')$ olması $F$ ile $F'$'nin eş olmasını gerektiriyorsa $f$'ye bir **tam değişmez** (complete invariant) denir. Şekillerin bir özelliğinin tanımladığı, $\{\text{doğru}, \text{yanlış}\}$ kümesine giden dönüşüm bir değişmezse, bu özellik değişmezdir.
:::

Tam bir değişmez şekilleri sınıflandırır: her yörüngede sabittir ve farklı yörüngelerde farklı değerler alır. Geometrinin bir teoremi, değişmez özellikler hakkında bir önermedir.

::: example ex:erl-triangles (Dört geometride üçgenler)
$\mathcal{F}$, düzlemde bir doğru üzerinde olmayan $(A, B, C)$ noktaları üçlülerinin kümesi olsun.

1. $\mathrm{E}(2)$ için üç kenar uzunluğu, @cor:ipl-triangles gereğince bir tam değişmezdir.
2. @def:ipl-similarity tanımındaki benzerlikler için üç açı bir tam değişmezdir: açılar aynıysa, oranı $|A'B'| / |AB|$ olan bir benzerlik $ABC$'yi kenarları $A'B'C'$'ninkiler olan bir üçgene götürür.
3. $\mathrm{AGL}_2(\mathbb{R})$ afin grubu için, @thm:afg-maps-basis gereğince, her iki üçgen eştir. $\mathcal{F}$ üzerinde yalnızca sabit dönüşümler değişmezdir.
4. $\mathbb{RP}^2$ üzerinde etki eden $\mathrm{PGL}_3(\mathbb{R})$ için, @thm:pmap-frame gereğince, hiçbir üçü bir doğru üzerinde olmayan dört noktadan oluşan her iki liste bile eştir.
:::

Grup ne kadar büyükse değişmezler o kadar azdır. Tablo bu cildin geometrilerini bir araya getirir. Her grup kendi kümesi üzerinde geçişli etki eder: küre için bu @thm:sph-isometries teoremidir, $\mathbf{H}^2$ için de @lem:hyb-transitive lemmasıdır.

| Geometri | Noktalar $X$ | Grup $G$ | Bazı değişmezler |
| --- | --- | --- | --- |
| Öklid | $\mathbb{R}^2$ | $\mathrm{E}(2)$ | uzaklık, açı, alan |
| benzerlik | $\mathbb{R}^2$ | $\mathrm{Sim}(2)$ | açı, iki uzaklığın oranı |
| afin | $\mathbb{R}^2$ | $\mathrm{AGL}_2(\mathbb{R})$ | paralellik, bir doğru üzerindeki oran, iki alanın oranı |
| projektif | $\mathbb{RP}^2$ | $\mathrm{PGL}_3(\mathbb{R})$ | geliş, çapraz oran |
| küresel | $S^2$ | $\mathrm{O}(3)$ | küresel uzaklık, açı, alan |
| eliptik | $\mathbb{RP}^2$ | $\mathrm{O}(3) / \{\pm I\}$ | eliptik uzaklık, açı |
| hiperbolik | $\mathbf{H}^2$ | $\mathrm{O}^+(2,1)$ | hiperbolik uzaklık, açı, alan |

Burada $\mathrm{Sim}(2)$, düzlemin benzerlik dönüşümleri grubudur. Bir değişmez geometrileri birbirinden ayırmaya da yarayabilir. Üç metrik düzlemin her birinde bir üçgenin açı toplamı bir değişmezdir, çünkü izometriler açıları korur. $\mathrm{E}^2$ içinde bu toplam her üçgen için $\pi$'dir, $S^2$ üzerinde $\pi$'den büyüktür (@thm:sph-girard), $\mathbf{H}^2$ içinde ise $\pi$'den küçüktür (@thm:hyb-angle-sum). @fig:erl-three-geometries içindeki resim üç durumu gösterir.

::: figure fig:erl-three-geometries {fig=g2-erl-three-geometries width=1.0}
Kenar uzunlukları $1$, $1$ ve $1.2$ olan üç üçgen. Solda: birim küre üzerinde açı toplamı $3.70 > \pi$'dir. Ortada: düzlemde $\pi$'dir. Sağda: @sec:erl-cayley-klein kısmındaki Klein modelinde çizilmiş $\mathbf{H}^2$ içinde $2.72 < \pi$'dir.
:::

Klein programı 1872'de Erlangen'deki fakülteye girişi için ortaya koydu [@klein1872] ve program **Erlangen programı** (Erlangen program) olarak bilinir. Bu bölümün diliyle onun problemi şöyledir: bir küme ve onun üzerinde etki eden bir grup verildiğinde, şekillerin grubun koruduğu özelliklerini inceleyin. Klein ayrıca iki geometriyi gruplarını karşılaştırarak karşılaştırmayı önerdi. Sonraki iki kısım bu planı izler: @sec:erl-hierarchy birbirini içeren grupları karşılaştırır, @sec:erl-homogeneous ise $X$ kümesini gruptan yeniden kurar.

::: check chk:erl-program
1. Bir doğru parçasının uzunluğu benzerlik geometrisinin bir değişmezi midir? Bir doğru parçasının orta noktası afin dönüşümlerle korunur mu?
2. Bir çember ile bir elips afin geometride eş midir? Öklid geometrisinde?
3. $S^2$'nin hiçbir izometrisinin, açıları $\pi/2$, $\pi/2$, $\pi/2$ olan bir üçgeni daha küçük açılı bir üçgene götürmediğini gösteren bir değişmez söyleyin.
:::
