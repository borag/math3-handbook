---
title: "Notlar"
source: content/G5-algebraic-topology/06-singular-homology/notes.md
source_hash: "9902c0fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Euler 1758'de dışbükey çokyüzlüler için $V - E + F = 2$'yi ifade etti [@euler1758]. Riemann 1857'de bir yüzeyi basit bağlantılı yapan kesimleri saydı [@riemann1857] ve bu bağlantılılık mertebesi ilk homolojik değişmezdi. Betti 1871'de bu sayımı herhangi bir boyuttaki uzaylara genişletti [@betti1871]. Her boyuttaki bağlantılılık mertebesini, birlikte hiçbir şeyi sınırlamayan kapalı altmanifoldların sayısı olarak tanımladı.

Poincaré konuyu 1895 tarihli Analysis situs incelemesinde kurdu [@poincare1895]. Kapalı altmanifoldlar arasındaki homolojileri tam sayı katsayılarla, Betti sayılarını da bunların rankları olarak tanımladı. Heegaard dualite ispatında bir kusura işaret etti ve Poincaré 1899 tarihli birinci ekte cevap verdi [@poincare1899b]. Orada bir manifoldu hücrelere böldü ve Betti sayılarını, @sec:shom-simplicial kısmındakine çok benzer biçimde, elemanları $0$ ve $\pm 1$ olan geliş matrislerinden hesapladı. 1900 tarihli ikinci ekte [@poincare1900], @thm:shom-snf-homology teoremindeki gibi, burulma katsayılarını bu matrislerin $1$'den büyük değişmez çarpanları olarak buldu. Projektif düzlem ve Klein şişesi örnekleri arasındaydı.

Poincaré için sayılar, seçilmiş bir hücrelere bölünüşten geliyordu. Bölünüşten bağımsız oldukları açık bir soruydu. Alexander 1915'te bir simpleksel kompleksin Betti sayılarının ve burulma katsayılarının yalnızca uzayına bağlı olduğunu ispatladı [@alexander1915]. İspatı simpleksel yaklaşımı ve altbölüntüyü kullandı. Noether 1925'te bu sayıların grupların, yani homoloji gruplarının değişmezleri olduğunu belirtti [@noether1925]. Bakış açısı öğrencileri aracılığıyla ve Hopf ile Alexandroff aracılığıyla yayıldı. Birkaç yıl içinde Betti sayıları grupların rankları, burulma katsayıları da devirli toplam terimlerinin mertebeleri olmuştu.

Tekil homoloji bölmeyi tanımdan çıkarır. Lefschetz 1930'larda tekil zincirlerle çalıştı ve Eilenberg 1944'te, sıralı simpleksler ve alterne sınırla, @def:shom-singular tanımını verdi [@eilenberg1944]. Poincaré daha 1895'te, ilmekler arasındaki homolojilerin, değişmeli yapılan temel gruptan geldiğini görmüştü. Hurewicz @def:shom-hurewicz tanımındaki dönüşümü, yüksek homotopi grupları üzerine çalışmasının bir parçası olarak, 1935'te bütün derecelerde tanımladı. Dieudonné bu fikirlerin 1900'den 1960'a kadarki tarihini kitabında anlatır [@dieudonne1989].

## Buradan nereye

@thm:shom-simplicial-singular karşılaştırması burada ifade edildi ve Kısım 7.3'te eksizyonla ve bir çiftin uzun tam dizisiyle ispatlanır. Bölüm 7, bu bölümün yalnızca $0$ ve $1$ derecelerinde bulabildiği kürelerin homolojisini de hesaplar. Bölüm 8, bir CW kompleksinin her hücresi için bir üreteçle hücresel homolojiyi kurar. Orada projektif uzayların, mercek uzaylarının ve kapalı yüzeylerin homolojisi az sayıda hücreyle tam olarak bulunur ve Euler karakteristiği her sonlu CW kompleksinin bir değişmezi olur. Bölüm 9, aynı sınır matrislerinin devrikleriyle, zincir kompleksinin dualini alarak kozincirlere geçer ve @exr:shom-poincare1900 alıştırmasındaki $2$ modülündeki Betti sayıları orada yeniden ortaya çıkar.

Mathlib'de [@mathlib2026] bir zincir kompleksi bir `HomologicalComplex`'tir ve `HomologicalComplex.homology` onun homolojisidir. Bir zincir homotopisi bir `Homotopy`'dir ve `Homotopy.homologyMap_eq`, @prop:shom-chain-homotopy önermesidir. `SSet`'in simpleksel kümeleri Delta komplekslerini genelleştirir ve `AlgebraicTopology.alternatingFaceMapComplex`, @eq:shom-boundary eşitliğindeki alterne sınırla zincir kompleksini kurar. Bir vektör uzayındaki simpleksel kompleksler `Geometry.SimplicialComplex`'tir. Tekil homoloji, `AlgebraicTopology.singularChainComplexFunctor` ve ardından homolojidir; `AlgebraicTopology.singularHomologyFunctor` olarak paketlenmiştir. @sec:shom-singular kısmındaki tekil simpleksel küme olan `TopCat.toSSet`'i kullanır; ters yönde `SSet.toTop` ve `SimplexCategory.toTop` vardır. @thm:shom-h0, @thm:shom-point ve @thm:shom-homotopy-invariance teoremlerindeki olgular `TopCat.singularHomology₀Iso`, `AlgebraicTopology.isZero_singularHomologyFunctor_of_totallyDisconnectedSpace` ve `TopCat.Homotopy.congr_homologyMap_singularChainComplexFunctor`'dır. @thm:shom-snf-homology teoreminin cebiri `Submodule.smithNormalForm` ve `Module.equiv_free_prod_directSum`'dır. Hurewicz teoremi henüz Mathlib'de yoktur.

## Başka kitaplar

Hatcher [@hatcher2002, Kısım 2.1] simpleksel ve tekil homolojiyi, bu bölümün yaptığı gibi, Delta komplekslerinden kurar ve homotopi değişmezliğini aynı prizmayla ispatlar. Kısım 2.A'sı, $H_1$ için Hurewicz teoremini ispatlar. Eilenberg ve Steenrod [@eilenbergsteenrod1952] homolojiyi aksiyomlarla nitelendirir ve kitapları simpleksel kompleksleri ve simpleksel homolojiden tekil homolojiye geçişi özenle ele alır. Dieudonné [@dieudonne1989] tarihi, özgün kaynaklarla, ayrıntılı olarak verir.
