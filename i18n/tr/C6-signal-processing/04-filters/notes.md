---
title: "Notlar"
source: content/C6-signal-processing/04-filters/notes.md
source_hash: "d69de5f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Remez 1934'te, bir polinomla en iyi düzgün yaklaşıma götüren nokta değiş tokuşunu betimledi [@remez1934]. Parks ve McClellan 1972'de, bantların uçları önceden sabitlenmiş olarak, doğrusal fazlı filtreler tasarlamak için bir değiş tokuş yöntemi kullandı [@parksmcclellan1972]. Kaiser ve Schafer 1980'de Kaiser penceresini spektrumlar için ele aldı [@kaiserschafer1980].

Wiener, zaman serilerinin öngörülmesi ve yumuşatılması üzerine çalışmasını İkinci Dünya Savaşı sırasında yazdı. Çalışma 1949'da kitap olarak çıktı [@wiener1949]. Widrow ve Hoff, @alg:fltr-lms içindeki kuralı 1960'ta, desenleri sınıflandırmayı öğrenen bir makine için sundu [@widrowhoff1960].

## Buradan nereye

Bölüm 5 geri beslemeli filtreleri inceler. Bunlar aynı zayıflamaya çok daha az çarpmayla ulaşır, ama doğrusal fazları yoktur. Bölüm 5 ayrıca bir spektrumu çarpanlarına ayırır; bu, nedensel bir Wiener filtresinin gerektirdiği adımdır. Bölüm 7, bir sinyali hiçbir kayıp olmadan ayıran, biri alçak geçiren ve biri yüksek geçiren filtre çiftleri kullanır. Bölüm 8 Wiener filtresini bulanık resimler için kullanır, Bölüm 9 ise gürültüyü doğrusal olmayan bir kuralla giderir.

## Başka kitaplar

[@oppenheimschafer2010, Bölüm 7] içinde bu bölümün tasarım yöntemleri çözülmüş örneklerle vardır. [@golubvanloan2013, Kısım 4.7] içinde Toeplitz sistemleri için hızlı yöntemler vardır.

Mathlib'de ispatlarımızın araçları vardır, ama filtreler yoktur. `Polynomial.card_roots'` bir polinomun sıfırlarının sayısını sınırlar ve @thm:fltr-alternation teoremindeki biricikliği verir. `IsCompact.exists_isMinOn` en iyi bir yaklaşımın varlığını verir ve `Matrix.PosDef`, @prop:fltr-least-squares önermesindeki $Q$'nun özelliğidir [@mathlib2026]. Mathlib'de ne bir almaşma teoremi, ne @thm:fltr-causal-gap gibi bir ifade, ne de bir Wiener filtresi bulduk. Bu bölüm için bir Lean modülü `Math3/C6/Ch04Filters.lean` olurdu.
