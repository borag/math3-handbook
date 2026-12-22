---
title: "Notlar"
source: content/G5-algebraic-topology/07-exact-sequences-excision/notes.md
source_hash: "56027ed7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Jordan 1887'de, düzlemdeki, kendini kesmeyen kapalı bir eğrinin düzlemi iki parçaya kestiğini ifade etti [@jordan1887]. İspatı çokgenleri özenle, genel durumu ise daha az özenle ele aldı ve tam olarak kabul edilen ilk ispatı 1905'te Veblen verdi [@veblen1905]. Brouwer Kısım 7.4'ün ve Kısım 7.6'nın teoremlerini 1911 ve 1912'de, bir dönüşümün derecesi ve simpleksel yaklaşımla, hiç homoloji grubu kullanmadan ispatladı. $m \ne n$ için $\mathbb{R}^m$ ve $\mathbb{R}^n$'nin homeomorf olmadığını [@brouwer1911b], bütün boyutlarda ayırma teoremini [@brouwer1911c] ve bölgenin değişmezliğini [@brouwer1912] ispatladı. Alexander ayırma teoremini 1922'de homolojiyle yeniden ispatladı [@alexander1922]. Bir küre içindeki bir kümenin tümleyeninin homolojisini, @prop:exc-complements önermesinin yöntemiyle, kümeden hesapladı ve bu, Alexander dualitesi oldu.

Mayer 1929'da iki kompleksin, birleşimlerinin ve kesişimlerinin Betti sayıları arasındaki bağıntıyı buldu [@mayer1929]. Vietoris bunu 1930'da homoloji grupları için ifade etti [@vietoris1930]. İkisi de bir tam dizi değil, sayılar ve gruplar arasında eşitlikler yazdı. Bir çiftin uzun tam dizisi 1940'larda ortaya çıktı ve Kelley ile Pitcher 1947'de böyle dizilere tam adını verdi. Eilenberg ve Steenrod sonra, 1952'de, homotopi değişmezliğini, bir çiftin tam dizisini ve eksizyonu aksiyom olarak aldı [@eilenbergsteenrod1952]. Aksiyomların, bir noktanın homolojisiyle birlikte, her sonlu kompleksin homolojisini belirlediğini gösterdiler (@exr:exc-eilenberg-steenrod). McCord 1966'da sonlu uzayların çokyüzlülerin homolojisine sahip olduğunu ispatladı [@mccord1966].

## Buradan nereye

Bölüm 8, hücresel homolojiyi kurmak için, @thm:shom-simplicial-singular teoreminin ispatındaki gibi, bir CW kompleksinin iskeletlerinin $(X^k, X^{k-1})$ çiftlerini kullanır. Bir $S^n \to S^n$ dönüşümünün derecesini de Kısım 7.4'ün üreteciyle tanımlar. Bölüm 9 uzun tam dizilerin, eksizyonun ve Mayer-Vietoris dizisinin dualini alarak kohomolojiye geçer. Bölüm 11 manifoldların yönlendirmelerini tanımlamak için yerel homolojiyi kullanır ve Poincaré dualitesini, açık kümeler üzerinden tümevarımla, Mayer-Vietoris dizisiyle ispatlar. G4, Kısım 1.2 @cor:exc-invariance-dimension sonucunu, G4, Kısım 1.7 @cor:exc-boundary sonucunu, G4, Kısım 2.6 ise @thm:exc-invariance-domain teoremini kullanır. N3, Bölüm 6, @cor:exc-invariance-dimension ile ispatlanan boyutun değişmezliğini vaat etmişti.

Mathlib'de [@mathlib2026] komplekslerin bir kısa tam dizisinin bağlantı homomorfizması `ShortComplex.ShortExact.δ`'dır ve uzun dizinin tamlığı, `homology_exact₁`, `homology_exact₂` ve `homology_exact₃` ile `HomologicalComplex.HomologySequence`'tır. Beş lemması `CategoryTheory.Abelian.isIso_of_epi_of_isIso_of_isIso_of_mono`, yılan lemması ise `ShortComplex.SnakeInput.snake_lemma`'dır. Eilenberg ve Steenrod'un aksiyomları `TopPair.HomologyPretheory` ve `IsEilenbergSteenrod`'dur. Tekil homoloji için eksizyon, kürelerin homolojisi, Mayer-Vietoris dizisi, Jordan-Brouwer teoremi ve bölgenin değişmezliği Mathlib'de yoktur.

## Başka kitaplar

Hatcher [@hatcher2002, Kısım 2.1 ve Kısım 2.2] eksizyonu aynı biçimde barisentrik altbölüntüyle ispatlar ve birçok tam dizi diyagramı çizer. Kısım 2.B'si Jordan-Brouwer teoremini ve bölgenin değişmezliğini @prop:exc-complements ile ispatlar. Massey [@massey1991] önce Mayer-Vietoris dizisini geliştirir ve ondan birçok hesap türetir. Eilenberg ve Steenrod [@eilenbergsteenrod1952], aksiyomlar ve tam dizilerin rolü için kaynak olmayı sürdürür.
