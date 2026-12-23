---
title: "Notlar"
source: content/N11-elliptic-equations/04-l2-regularity/notes.md
source_hash: "08d80aa4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1900'de Hilbert, ünlü listesinin 19. probleminde [@hilbert1902b], düzenli varyasyon problemlerinin çözümlerinin her zaman analitik olup olmadığını sordu. Bu, düzenliliği kendi başına bir konu yaptı. Laplace operatörü için zayıf çözümler üzerine ilk iddiayı 1940'ta Weyl verdi [@weyl1940]. Friedrichs, değişken katsayılı bir denklemin bir zayıf çözümünün, küçük bir çekirdek üzerindeki ortalamalarla nasıl yumuşatılacağını gösterdi [@friedrichs1944].

Ortalamaların yerine fark bölümlerini koymak ispatları kısalttı. Nirenberg onları 1955'te, mertebesi herhangi bir çift sayı olan denklemler için, içeride ve sınırda kullandı [@nirenberg1955]. Onun ispatı bugün de standart ispattır ve bu bölüm onu izler. @prop:edq-caccioppoli önermesindeki eşitsizlik adını Caccioppoli'nin 1951 tarihli bir makalesinden alır [@caccioppoli1951].

Kadlec, dışbükey bölgeler üzerine teoremi 1964'te ispatladı [@kadlec1964]. Kondratiev 1967'de köşeleri ve konileri, herhangi bir mertebeden denklemler için ele aldı [@kondratiev1967]. Çözümü, bir adi diferansiyel denklemin çözümünün bir tekil noktada açıldığı gibi, köşeye uzaklığın kuvvetlerine göre açtı. Grisvard'ın kitabı çokgenler için teorinin tamamını içerir [@grisvard1985].

Aubin ve Nitsche, sonlu elemanlar için dualite akıl yürütmesini birbirlerinden bağımsız olarak buldular [@aubin1967; @nitsche1968]. Nitsche'nin makalesi üç sayfadır.

## Buradan nereye

Düzenlilik üzerine sonraki her bölüm, bu bölümün tek bir sözcüğünü değiştirir. Bölüm 6, $L^2$'nin yerine Hölder uzaylarını, Bölüm 7 ise $L^p$'yi koyar. Bölüm 9, $A$'nın pürüzsüzlüğünden vazgeçer ve yeniden Caccioppoli eşitsizliğinden başlar. Bölüm 8, pürüzsüz bir bölgenin özfonksiyonları için @cor:edq-smooth sonucunu kullanır. Bölüm 12'de yöntem denklem sistemleri için de işler, ama De Giorgi teoremi işlemez.

@thm:edq-convex teoreminin sınırı ve dualite akıl yürütmesi, sonlu elemanlar için hata kestirimlerinin çoğunda kullanılır. Ağı kendileri seçen programlar, köşelerdeki küçük üçgenleri bir formül olmadan, $\nabla u_\mathcal{T}$'nin kenarlardan geçerken yaptığı sıçramaların büyüklüğünden bulur.

## Başka kitaplar

[@evans2010, Kısım 6.3] iç düzenliliği ve sınır düzenliliğini aynı yöntemle, bütün alt mertebeli terimleri tek bir hesapta toplayarak ispatlar. [@gilbargtrudinger2001, Kısım 7.11, 8.3 ve 8.4] fark bölümlerini ve teoremleri, $0$ olmayan sınır değerleriyle de, içerir. [@grisvard1985, Bölüm 3] başka sınır koşullarıyla dışbükey bölgeleri ele alır; aynı kitapta Bölüm 4 çokgenleri ele alır.

Mathlib'de bütün uzay üzerinde, Fourier dönüşümüyle tanımlanmış Sobolev uzayları vardır [@mathlib2026]. Orada $\Delta u \in L^2$'den $u \in H^2$'ye giden adım, $1 + |\xi|^2$ çarpanı üzerine bir iddiadır. Bu satırlar yazılırken orada zayıf türevlerin fark bölümlerini ve açık kümeler üzerinde bir düzenlilik teoremi bulamadık. Tam sayılar üzerinde @eq:edq-parts kuralı ilk bir alıştırmadır (@exr:edq-lean-parts).
