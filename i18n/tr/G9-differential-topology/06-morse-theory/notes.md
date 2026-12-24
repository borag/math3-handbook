---
title: Notlar
source: content/G9-differential-topology/06-morse-theory/notes.md
source_hash: "99c176ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Marston Morse, $n$ değişkenli fonksiyonlar için eşitsizlikleri 1925'te yayımladı [@morse1925]. 1934 tarihli kitabı teoriyi, kritik noktalar olarak jeodeziklerle, varyasyonlar hesabına uygular [@morse1934]. Bu çalışmalarda önerme sayılar hakkındadır: her indeksteki kritik noktalar, uzayın bağlantılılık sayılarıyla karşılaştırılır.

Reeb, iki kritik nokta hakkındaki teoremi 1946'da buldu [@reeb1946]; yapraklanmalar üzerine kitabına da bakın [@reeb1952]. 1949'da Thom her kritik noktaya bir hücre karşılık getirdi: bir gradyan boyunca o noktaya akan noktalar [@thom1949]. Bunlar metnimizdeki açık inen disklerdir. Hücrelerin homotopi farkıyla yapıştırılması, @thm:mrse-cell ispatındaki $F$ gibi bir fonksiyonla, Milnor'un derslerinin teoriyi yaydığı biçimdir [@milnor1963]. Bott bunu, klasik grupların homotopi gruplarının periyodikliğini bulmak için yol uzayları üzerinde kullandı [@bott1959]. Aynı yıl Andreotti ve Frankel, Lefschetz'in teoremini uzaklığın karesiyle ispatladı [@andreottifrankel1959]. Bott, bu ispata itici gücü Thom'un derslerinin verdiğini aktarır [@bott1988].

Smale eşitsizlikleri, bir fonksiyondan gelmesi gerekmeyen akışlara genişletti [@smale1960]. Diskler üzerine ve çıkan disklerle inen disklerin kesişme biçimleri üzerine incelemesi, Bölüm 9'daki teoreme götürür. Bott bu hikâyeyi, Witten'ın çalışmasına kadar, 1988 tarihli bir dersinde anlatır [@bott1988]. Forman teoriyi hücre komplekslerine taşıdı [@forman1998]. @alg:mrse-discrete-gradient içinde alt yıldızların birbiri ardına ele alınması, Robins, Wood ve Sheppard'ın sayısal görüntüler için yöntemine yakındır [@robinswoodsheppard2011].

## Buradan nereye

Bölüm 7 hücreleri kalınlaştırır. O zaman $\lambda$ indeksli bir kritik nokta bir $D^\lambda \times D^{n-\lambda}$ kulbu yapıştırır ve sonuç, difeomorfizma farkıyla geçerli bir önermedir. Orada sınır dönüşümünün matrisi, bir seviyedeki $S_-(p)$ ve $S_+(q)$ kürelerinden bulunur. Bölüm 9 kritik nokta çiftlerini yok eder, Bölüm 10 ise @thm:mrse-reeb sonucunu $S^7$'ye difeomorf olmayan manifoldlar için kullanır.

T17 Topolojik Veri Analizi de bir fonksiyonun alt düzey kümelerinden başlar. Her homoloji sınıfını, ortaya çıktığı değerden öldüğü değere kadar izler ve bu, bu bölümdeki sayılardan daha fazlasını verir. Sonsuz boyutta, kritik noktalarının indeksi sonsuz olan fonksiyonlar başka bir teori gerektirir. Floer bu teoriyi @eq:mrse-flow-complex kompleksi üzerine kurdu.

Mathlib'de [@mathlib2026] kuadratik formlar için eylemsizlik yasası, Taylor formülü ve CW kompleksleri vardır. Morse fonksiyonları, gradyan benzeri alanlar ve Morse eşitsizlikleri yoktur. @exr:mrse-lean alıştırmasının çözümü tek değişkenli durumu ispatlar.

## Başka kitaplar

Milnor'un kitabındaki Kesim I [@milnor1963] klasik kaynaktır ve Kısım 6.4, 6.5 ve 6.8 çoğu noktada onun ispatlarını izler. Matsumoto [@matsumoto2002] yavaş ilerler, birçok resim kullanır ve baştan itibaren kulplarla çalışır. Nicolaescu [@nicolaescu2011] akışları, akış çizgilerinin kompleksini ve geometriden gelen birçok fonksiyonu ele alır. Hirsch [@hirsch1976, Bölüm 6] ve Kosinski [@kosinski1993] teoriyi diferansiyel topolojinin bir parçası olarak verir.
