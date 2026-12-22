---
title: "Notlar"
source: content/G7-algebraic-varieties/09-blowing-up/notes.md
source_hash: "34cd1a97"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Max Noether 1871 tarihli bir notta, bir düzlem eğrisinin, yalnızca adi katlı noktaları olan bir eğriye nasıl taşındığını açıkladı [@noether1871]. @exr:blw-noether-ordinary alıştırmasındaki gibi, kötü noktalarda tekrar tekrar uygulanan kuadratik dönüşümü kullandı. 1874'te Alexander Brill ve Noether, başka eğrilerin verilen bir eğri üzerinde kestiği nokta gruplarını inceledi [@brillnoether1874].

Patrick Du Val 1934'te, yüzeylerin, adjonksiyon koşullarını değiştirmeyen yalıtılmış tekil noktalarını betimledi [@duval1934]. @exr:blw-double-points alıştırmasındaki yüzeyler bunlardandır. Oscar Zariski 1939'da, karakteristik $0$'da her projektif yüzeyin bir çözülmesi olduğunun cebirsel bir ispatını verdi [@zariski1939]. Heisuke Hironaka 1964'te çözülmeyi, yine karakteristik $0$'da, her boyutta ispatladı [@hironaka1964].

## Buradan nereye

Bölüm 11'de pürüzsüz bir kübik yüzey, altı noktada patlatılmış düzlemdir. O zaman Kısım 9.8'deki sınıflar onun doğrularını betimler. Bölüm 12 afin varyeteleri, çevreleyen bir uzay olmadan yapıştırır ve $B$'nin iki haritası bunun bir örneğidir.

Şemaların dilinde, bir afin varyetenin, $A$ koordinat halkasının $I$ ideali boyunca patlatması, dereceli $A \oplus I \oplus I^2 \oplus \cdots$ halkasının $\operatorname{Proj}$'udur. Bir noktanın maksimal ideali için bu, @def:blw-variety tanımındaki patlatmadır. Cilt G13 şemalar hakkındadır. Cilt G29 daha yüksek boyutta çözülmeyi ele alır. Karakteristik $0$'daki eğriler için kesirli üslü kuvvet serilerini de kullanır.

Mathlib'de [@mathlib2026] `reesAlgebra` yukarıdaki dereceli halkadır. Henüz ne bir varyetenin patlatması ne de bir eğrinin çözülmesi vardır. Mathlib'de bir şemanın başka bir şema içindeki normalleştirmesi vardır.

## Başka kitaplar

Fulton düzlem eğrilerini Bölüm 7'de patlatmalarla ve kuadratik dönüşümlerle çözer [@fulton1969]. Harris'te patlatma Ders 7'de, teğet koniler Ders 20'dedir [@harris1992]. Shafarevich patlatmaları Bölüm II, Kısım 4'te, kesişim sayılarını ise yüzeylerin birasyonel dönüşümleriyle birlikte Bölüm IV'te ele alır [@shafarevich2013]. Kollár'ın kitabı yalnızca çözülme hakkındadır. İlk bölümü eğriler için birçok ispat verir [@kollar2007].
