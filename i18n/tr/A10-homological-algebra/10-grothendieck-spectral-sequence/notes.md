---
title: "Notlar"
source: content/A10-homological-algebra/10-grothendieck-spectral-sequence/notes.md
source_hash: "8e715b2b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bu bölümün parçaları ana teoreminden daha eskidir. Schur, sonlu bir grubun $H_2(G, \mathbb{Z})$ grubunu 1904'te, projektif temsiller için çarpan kümeleri biçiminde inceledi [@schur1904]. 1942'de Hopf bir uzayın ikinci homoloji grubuna baktı. Temel grubun onun hangi parçasını belirlediğini sordu ve @eq:grss-hopf formülünü buldu [@hopf1942a]. O sırada bir grubun homolojisinin tanımı yoktu. Daha yüksek grupları da verecek bir tanım arayışı grup kohomolojisine götürdü [@weibel1999].

Leray 1946'da demetleri ve sürekli bir dönüşüm için spektral dizisini, ilki [@leray1946] olan bir dizi notta duyurdu. İki yıl sonra Lyndon, bir grup genişlemesinin kohomolojisi üzerine incelemesini yayımladı [@lyndon1948]. Hochschild ve Serre bir normal alt grup üzerine teoreme bir spektral dizi biçimini verdi [@hochschildserre1953]. Cartan ve Eilenberg kitaplarında bütün bir kompleksi çözdü ve sonuca hiperhomoloji adını verdi [@cartaneilenberg1956]. Grothendieck 1957'de bütün bu spektral dizilerin, iki funktörün bileşkesi üzerine tek bir teoremden geldiğini ispatladı [@grothendieck1957]. Aynı makalede demetler için yeterince injektif nesne bulunduğunu gösterdi, böylece teorem uzaylara uygulanır.

Evens, sonlu bir grubun kohomoloji halkasının sonlu üretilmiş olduğunu ispatlamak için merkezî bir alt grubun spektral dizisini kullandı [@evens1961]. @exr:grss-evens onun yolunu izler.

## Buradan nereye

Bölüm 13'te teorem kısa bir biçim alır. Bir kompleksin $\mathbf{R}F$ türetilmiş funktörü yine bir komplekstir ve teorem $\mathbf{R}(GF)$'nin $\mathbf{R}G$ ve $\mathbf{R}F$'nin bileşkesi olduğunu söyler. Spektral dizi, kohomoloji alındığında bu ifadeden kalandır.

Planlanan T6 cildi (Sınıf Cisimleri Teorisi) şişirme-kısıtlama dizisini sayı cisimlerinin kuleleri için kullanır. Planlanan G14 cildi (Şemaların Kohomolojisi) @cor:grss-leray-cover sonucunu, koşulun sağlandığı, afin açık kümelerle örtüler için kullanır. Planlanan G10 cildi (Homotopi Teorisi) bir fibrasyonun spektral dizisini ele alır. O, bir fibrasyon için, @eq:grss-lhs dizisinin bir grup için oynadığı rolü oynar.

Mathlib'de [@mathlib2026] $1$ derecesindeki şişirme-kısıtlama dizisi, tam olduğunun ispatıyla birlikte, `groupCohomology.H1InfRes` olarak vardır. Bir kategorideki nesnelerin bir ailesinin Čech kompleksi `cechComplexFunctor` olarak vardır. Grup kohomolojisi dosyasındaki bir yorum, bir normal alt grubun spektral dizisini yapılacak iş olarak anar. Orada Grothendieck'in teoremini bulamadık.

## Başka kitaplar

[@weibel1994], hipertüretilmiş funktörleri, Grothendieck'in teoremini ve bir normal alt grubun spektral dizisini üç kısımda, çok sayıda alıştırmayla ele alır. [@brown1982] kaynağında uzaylar üzerinde etki eden gruplar için spektral diziler üzerine bir bölüm vardır; bir normal alt grubunki bunların içindedir. [@godement1958], Čech kohomolojisinin demet kohomolojisiyle karşılaştırılması için klasik kaynaktır.
