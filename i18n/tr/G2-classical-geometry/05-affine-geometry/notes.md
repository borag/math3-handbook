---
title: Notlar
source: content/G2-classical-geometry/05-affine-geometry/notes.md
source_hash: "8f3ecd9c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

İskenderiyeli Menelaus, teoremini yaklaşık $100$ yılında, küre üzerindeki üçgenlere dair kitabında ispatladı. Bu kitapta düzlem durumunu bir lemma olarak kullandı [@heath1921]. Giovanni Ceva, teoremini 1678'de statik yoluyla, köşelere yerleştirdiği ağırlıklarla ispatladı [@ceva1678]. Pierre Varignon'un teoremi 1731'de yayımlandı [@varignon1731].

August Ferdinand Möbius, 1827'de ağırlıklar yöntemini bir hesaba dönüştürdü [@mobius1827]. Dönüşümleri neyi koruduklarına göre sınıflandırdı ve doğruları ile paralel doğru parçalarının oranlarını koruyan dönüşümlere afin dedi.

Constantin Carathéodory teoremini 1907'de ispatladı [@caratheodory1907]. Eduard Helly teoremini 1913'te buldu ve 1923'te yayımladı [@helly1923]. Bu teoremi basılı olarak ilk kez Johann Radon, 1921'de ispatladı [@radon1921].

## Buradan nereye

Bölüm 6, konikleri ve kuadrikleri afin dönüşümlere göre, kuadratik formun imzasıyla sınıflandırır. Bölüm 8, bir afin uzaya sonsuzdaki noktalar ekler ve böylece bir düzlemin iki doğrusunun her zaman kesiştiği bir projektif uzay elde eder. Cilt G26 dışbükey kümeleri daha ileri götürür, Cilt N2 ise dışbükey fonksiyonları inceler. Bilgisayar grafiğinde, bir üçgenin köşelerinde verilen bir değer, barisentrik koordinatlarla üçgenin üzerine yayılır.

## Başka kitaplar

[@berger1987, Bölüm 2, 3 ve 11], afin uzayları, barisentrik koordinatları ve dışbükey kümeleri ele alır ve en az üç elemanlı her cisim üzerinde temel teoremi ispatlar. [@coxeter1967], Ceva ve Menelaus teoremlerini aynı işaretli oranlarla ispatlar. Mathlib'de bir afin uzay, bir toplamsal grup $V$'nin `AddTorsor V P` torsorudur ve iki noktanın farkı `-ᵥ` ile gösterilir [@mathlib2026]. Afin dönüşümler `AffineMap` ve `AffineEquiv`, afin alt uzaylar ise `AffineSubspace` ile gösterilir. Afin bağımsızlık ve afin tabanlar `AffineIndependent` ve `AffineBasis` ile gösterilir. Dışbükey örtü `convexHull` ile gösterilir; Carathéodory teoremi `convexHull_eq_union`, Radon teoremi `radon_partition` ve Helly teoremi `helly_theorem` olarak yer alır. Mathlib'de afin geometrinin temel teoreminin bir ifadesini bulamadık.
