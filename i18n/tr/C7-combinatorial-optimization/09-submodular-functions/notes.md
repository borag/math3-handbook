---
title: "Notlar"
source: content/C7-combinatorial-optimization/09-submodular-functions/notes.md
source_hash: "263b7db5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Edmonds 1970'te sağ yanları alt modüler olan çokyüzlüleri inceledi. Makalesinde bunlar için açgözlü algoritma ve iki fonksiyon üzerine teorem vardır; 2003 tarihli yeniden basımına atıf yapıyoruz [@edmonds1970]. Wolfe, bir politoptaki en yakın nokta için yöntemini 1976'da, genel politoplar için yayımladı [@wolfe1976]. Nemhauser, Wolsey ve Fisher 1978'de monoton bir fonksiyon için açgözlü seçimi çözümledi [@nemhauserwolseyfisher1978].

Grötschel, Lovász ve Schrijver 1981'de elipsoit yönteminin polinom zamanda bir en küçük kümeyi nasıl bulduğunu gösterdi [@grotschellovaszschrijver1981]. Lovász 1983 tarihli bir derlemede alt modüler fonksiyonlar ve dışbükeylik üzerine yazdı [@lovasz1983]. Bugün onun adını taşıyan genişleme bu yazıdadır. Ayrık ayırma teoremi Frank'ın 1982 tarihli bir makalesine dayanır [@frank1982]. Cunningham 1985'te alt modüler fonksiyon en küçüklemesi üzerine bir makale yayımladı [@cunningham1985]. Schrijver'in algoritması ile Iwata, Fleischer ve Fujishige'ninki 2000 ve 2001'de çıktı [@schrijver2000; @iwatafleischerfujishige2001]. Queyranne'ın simetrik fonksiyonlar için algoritması 1998'dendir [@queyranne1998].

## Buradan nereye

En küçük değer kaç soru gerektirir? Mutlak değeri en çok $M$ olan tam sayı değerler için yaklaşık $n M^3 \log n$ soru soran bir algoritma vardır [@chakrabarty2017]. Öbür yönde, her deterministik algoritma en az, bir sabit çarpı $n \log n$ soru gerektirir [@chakrabartygraur2022]. 27 Aralık 2026'da, her seferinde bir soru sorulan durum için daha büyük bir alt sınır bulamadık.

C34, değerleri alt modüler olan malları inceler: bir alıcı, elinde zaten daha çok şey varsa bir şey daha için daha az öder. D13 matroidlere kendi başlarına bakar. İstatistikte ve makine öğrenmesinde kapsama ve entropi, ölçümler için birkaç iyi yer seçmeye yardım eder; [@bach2013] bu türden başka kullanımlar gösterir.

## Başka kitaplar

[@schrijver2003, Bölüm 44-49] alt modüler fonksiyonları, en küçüklemelerini ve iki fonksiyonu ele alır. Oradaki Bölüm 60'ta yönlü çizgeler üzerinde alt modüler fonksiyonlar vardır. [@fujishige2005] kitabı bütün konu üzerinedir ve taban politopu ile onun en yakın noktası hakkında birçok olgu içerir. Elipsoit yöntemi için bkz. [@grotschellovaszschrijver1988, Bölüm 10]. [@bach2013] dışbükey analizden başlar ve en küçükleme için algoritmaları karşılaştırır.

Bulabildiğimiz kadarıyla Mathlib'de kümeler üzerinde alt modüler fonksiyonun genel bir tanımı yoktur [@mathlib2026]. İki kümenin eleman sayıları için eşitlik `Finset.card_union_add_card_inter`, bir matroidin rankı için alt modülerlik eşitsizliği ise `Matroid.eRk_inter_add_eRk_union_le` adıyla vardır.
