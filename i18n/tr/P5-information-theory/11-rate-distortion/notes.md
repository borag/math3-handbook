---
title: Notlar
source: content/P5-information-theory/11-rate-distortion/notes.md
source_hash: "dee9a587"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Claude Shannon bu konuyu 1948'de başlattı. Makalesinin son bölümü, mesajın yalnızca belli bir ölçüde aslına uygun geri gelmesini istersek hangi oranın gerekli olduğunu sorar [@shannon1948]. Beyaz gürültü olan bir kaynağın karesel hata için oranını verir ve bir kaynağın oranını bir kanalın kapasitesiyle karşılaştırır. Yury Polyanskiy ve Yihong Wu, onun oran-bozulma teorisini 1959'da ortaya koyduğunu söyler ve ana teoremin ispatı için o yılki makalesini gösterir [@shannon1959; @polyanskiywu2025].

Stuart Lloyd yöntemini 1957'de Bell Laboratuvarları'nda buldu ve makale ancak 1982'de çıktı [@lloyd1982]. Polyanskiy ve Wu, ideal kodlu ince bir ızgaranın yaklaşık bir çeyrek bit kaybettiği sonucu için V. Koshelev'i, 1963 yılıyla, anar. H. Gish ve J. Pierce 1968'de asimptotik olarak verimli niceleyiciler üzerine yazdı [@gishpierce1968].

$R(D)$ için yineleme, Richard Blahut'un 1972 tarihli makalesindendir [@blahut1972]. I. Csiszár'ın 1974 tarihli kısa bir makalesi de oran-bozulma fonksiyonlarının hesaplanması üzerinedir [@csiszar1974].

## Buradan nereye

Bölüm 12'de, yine rastgele tablolar olan kodlarla, birkaç gönderici ya da alıcı vardır. C6'da (Sinyal İşleme) niceleyiciler, resim ve ses için gerçek programların parçaları olur. @prop:ratd-cover önermesinin sorusu, yani bütün kelimeleri en az kaç yuvarın örttüğü, D5'teki kodlama teorisine aittir.

## Başka kitaplar

Cover ve Thomas oran-bozulma teorisini Bölüm 10'da ele alır [@coverthomas2006]. Polyanskiy ve Wu bunu Bölüm 24-27'de yapar; niceleyiciler Bölüm 24'te, ayrım Bölüm 26'dadır [@polyanskiywu2025].

## Lean

Mathlib'de ikili entropi `Real.binEntropy` adıyla ve `Real.add_one_le_exp` eşitsizliği vardır [@mathlib2026]. Orada bir oran-bozulma fonksiyonu bulamadık. @exr:ratd-lean, @lem:ratd-many-trials içindeki eşitsizliği ispatlar.
