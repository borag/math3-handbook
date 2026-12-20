---
title: Notlar
source: content/P3-probability-theory/10-martingales/notes.md
source_hash: "28fceed8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Martingal sözcüğü ilk olarak @sec:mart-fair-games içindeki iki katına çıkarma stratejisine ad oldu. Paul Lévy, 1937'de geçmişe göre koşullu ortalaması sıfır olan bağımlı terimlerin toplamlarını inceledi [@levy1937]. Jean Ville, 1939 tarihli tezinde sözcüğe bugünkü anlamını verdi [@ville1939]. Orada negatif olmayan martingaller için maksimal eşitsizliği ispatladı ve bahis sistemlerinin rastgeleliği von Mises'in seçim kurallarından daha iyi sınadığını gösterdi.

Joseph Doob ilk yakınsaklık teoremlerini 1940'ta ispatladı [@doob1940]. 1953 tarihli kitabı [@doob1953] teoriye biçimini verdi: isteğe bağlı durdurma, ayrışım, maksimal ve $L^p$ eşitsizlikleri ile Bölüm 11'deki yakınsaklık teoremleri bu kitapta yer alır. Abraham Wald, verilerin yeterince açık olduğu anda duran ardışık testler için özdeşliğini 1944'te buldu [@wald1944].

Wassily Hoeffding, bağımsız toplamlar için sınırlarını 1963'te ispatladı ve ispatın martingaller için de geçerli olduğunu belirtti [@hoeffding1963]. Kazuoki Azuma martingal biçimini 1967'de yayımladı [@azuma1967]. Eli Shamir ve Joel Spencer bunu 1987'de rastgele bir çizgenin kromatik sayısı için kullandı [@shamirspencer1987]. Bob Li, bir kelimenin bekleme süresi için kumarbazlar kumarhanesini 1980'de buldu [@li1980]. Leo Guibas ve Andrew Odlyzko aynı problemin üreten fonksiyonlarını 1981'de buldu [@guibasodlyzko1981].

## Buradan nereye

Bölüm 11, $L^1$ içinde sınırlı martingallerin hemen hemen kesin yakınsadığını ve isteğe bağlı durdurma için düzgün integrallenebilirliğin yeterli olduğunu ispatlar. Bunun ardından Pólya torbasının düzgün bir limiti vardır. Bölüm 12, bir Markov zincirinin harmonik fonksiyonlarından $f(X_n)$ martingallerini kurar. Bölüm 13, Brown hareketi için $B_t$ ve $B_t^2 - t$ süreçlerinin martingal olduğunu gösterir. Sürekli zamanda martingal dönüşümü, Itô'nun stokastik integraline dönüşür.

## Başka kitaplar

David Williams (1991), teoriyi bahis yorumundan başlayarak ve çok sayıda alıştırmayla kurar [@williams1991, Bölüm 10 ile 14 arası]. Rick Durrett (2019), teoriyi çok sayıda uygulamayla verir [@durrett2019, Bölüm 4]. Noga Alon ve Joel Spencer (2016), kombinatorikte sınırlı farkları kullanır [@alon2016, Bölüm 7].

## Lean

Mathlib, koşullu beklenen değerlerle birlikte `MeasureTheory.Filtration`, `MeasureTheory.Martingale`, `MeasureTheory.Submartingale` ve `MeasureTheory.Supermartingale` tanımlarını verir. Bir durma zamanı, değerleri `WithTop ℕ` içinde olan `MeasureTheory.IsStoppingTime` ile gösterilir. Onun σ-cebiri `MeasureTheory.IsStoppingTime.measurableSpace` ve durdurulmuş süreç `MeasureTheory.stoppedProcess` ile verilir. @thm:mart-optional-stopping teoreminin 1. maddesi `MeasureTheory.Submartingale.expected_stoppedValue_mono` ifadesidir ve @exr:mart-lean-optional alıştırmasında kullanılır. Doob ayrışımı, `MeasureTheory.martingalePart` artı `MeasureTheory.predictablePart` ile verilir. Negatif olmayan alt martingaller için Doob'un maksimal eşitsizliği `MeasureTheory.maximal_ineq` ile verilir. Azuma eşitsizliği `ProbabilityTheory.measure_sum_ge_le_of_hasCondSubgaussianMGF` ile verilir [@mathlib2026].
