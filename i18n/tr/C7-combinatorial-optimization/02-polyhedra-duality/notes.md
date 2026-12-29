---
title: Notlar
source: content/C7-combinatorial-optimization/02-polyhedra-duality/notes.md
source_hash: "e766eb83"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Minkowski 1896 tarihli kitabında [@minkowski1896] dışbükey cisimleri doğrusal eşitsizliklerle inceledi. Farkas 1902'de, homojen bir doğrusal eşitsizliğin başka eşitsizliklerden ancak ve ancak onların negatif olmayan bir bileşimiyse çıktığını ispatladı [@farkas1902]. Weyl 1935'te, sonlu sayıda üreteci olan bir koninin sonlu sayıda doğrusal eşitsizlikle belirlendiğini ve bunun karşıtını gösterdi [@weyl1935]. Hermite 1851'de tam sayılı matrisleri üçgensel bir biçime getirdi [@hermite1851] ve @exr:pldy-hermite alıştırmasının biçimi onun adını taşır.

Edmonds 1971'de bir matroidin politopunu betimledi [@edmonds1971]. Hoffman 1974'te “en büyük akış, en küçük kesim” türünden genel bir teorem verdi [@hoffman1974]. Edmonds ve Giles 1977'de, geniş bir doğrusal program sınıfı için, optimal çözümleri tam sayılı olan bir min-maks bağıntısı ispatladı [@edmondsgiles1977]. Kısım 2.6 ve 2.7'nin iki teoremi Schrijver'in kitabında yer alır [@schrijver1986, Bölüm 22].

Khachiyan 1979'da, elipsoit yöntemiyle, tam sayı verili doğrusal programların polinom zamanda çözülebildiğini gösterdi [@khachiyan1979]. Grötschel, Lovász ve Schrijver 1981'de bunun kombinatoryal problemler için ne anlama geldiğini gördü [@grotschellovaszschrijver1981]; 1988 tarihli kitaplarında teorinin tamamı vardır [@grotschellovaszschrijver1988].

## Buradan nereye

Bölüm 3 bu bölümü rotalara ve ağaçlara, Bölüm 6 ise eşlemelere uygular. Bölüm 7, $Ax \le b$'nin *her* tam sayılı $b$ için tam sayılı bir çokyüzlü verdiği $A$ matrislerini ve yeni eşitsizlikler bulmanın genel yollarını inceler. Bölüm 6 ve 8 eşlemeler ve matroidler için tümüyle dual tam sayılılığı ispatlar, Bölüm 9 ise altmodüler fonksiyonlara geçer. C33 Tam Sayılı Programlama cildi kesme düzlemlerini ve tam sayı zarfını genel olarak ele alır.

Elipsoit yönteminin adım sayısı, verilerdeki sayıların büyüklüğüne bağlıdır. Güçlü polinom zamanlı bir algoritmada (@def:gopt-strongly-polynomial) adım sayısı yalnızca $m$ ve $n$'ye göre bir polinomla sınırlıdır. Hakem incelemesinden geçmiş hiçbir makalede, doğrusal programlar için güçlü polinom zamanlı bir algoritma bilinmemektedir. 24 Kasım 2026 tarihli bir ön baskı böyle bir algoritma bulduğunu iddia ediyor [@openai2026stronglp]. Sayfası ayrıca rasyonel veriler için Lean ile bir ispat bildiriyor; bunu kontrol etmedik. Sayfasına 27 Aralık 2026'da baktık. İddia hakem incelemesinden geçmemiştir ve bu ciltte hiçbir şey onu kullanmaz.

## Başka kitaplar

Schrijver'in kitabı [@schrijver1986] bu bölüm için standart kaynaktır: Farkas ve yüzler için Bölüm 7 ve 8, elipsoit yöntemi ve ayırma için 13 ve 14, tümüyle dual tam sayılılık için 22. Korte ve Vygen [@kortevygen2018, Bölüm 3-5] aynı konuları kombinatoryal algoritmaları göz önünde tutarak işler. Bertsimas ve Tsitsiklis [@bertsimas1997], doğrusal programlara daha yavaş ilerleyen bir giriştir.

Mathlib'de [@mathlib2026] `IsExposed`, sürekli doğrusal bir fonksiyonla tanımlanan yüz kavramıdır ve `exposedPoints_subset_extremePoints`, böyle tek noktalı bir yüzün noktasının bir uç nokta olduğunu söyler. `Set.extremePoints` köşelerin kümesidir. Farkas lemması orada, kapalı dışbükey koniler için, `ProperCone.hyperplane_separation` biçiminde vardır.
