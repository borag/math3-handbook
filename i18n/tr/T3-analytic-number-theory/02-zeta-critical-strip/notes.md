---
title: "Notlar"
source: content/T3-analytic-number-theory/02-zeta-critical-strip/notes.md
source_hash: "1cf17368"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann'ın 1859 tarihli yazısı $\zeta(s)$'yi karmaşık $s$ için ortaya koydu [@riemann1859]. Orada fonksiyonel denklem, $\xi$ fonksiyonu, onun sıfırlar üzerinden çarpımı ve sıfırlar hakkındaki hipotez vardır. Çarpım için pek az ispat verir. Hadamard onu 1893'te, tam fonksiyonlar teorisiyle ispatladı [@hadamard1893]. Von Mangoldt, Riemann'ın asalların sayısı için verdiği, içinde sıfırlar bulunan formülün bir ispatını 1895'te verdi [@vonmangoldt1895].

Phragmén ve Lindelöf, maksimum ilkesine getirdikleri genişletmeyi 1908'de yayımladı [@phragmenlindelof1908]. Aynı yıl Lindelöf onu, $\zeta$'yı kritik şeritte sınırlamak için kullandı [@lindelof1908]. Gram 1903'te Euler ve Maclaurin formülüyle on beş sıfır hesapladı [@gram1903]. 1932'de Siegel, Riemann'ın Göttingen'deki kâğıtlarında bulduklarını @eq:anzf-riemann-siegel formülüyle birlikte yayımladı [@siegel1932]. Apéry'nin $\zeta(3)$ üzerine makalesi 1979'da çıktı [@apery1979].

## Buradan nereye

Bölüm 3'e bu bölümün yalnızca küçük bir parçası gerekir: $\zeta$'nın $\sigma = 1$ üzerinde sıfırı olmadığı ve bu doğrunun yakınındaki büyüklüğü. Bölüm 6, @cor:anzf-log-derivative ile @cor:anzf-gamma-size sonuçlarını birleştirir ve $\sigma = 1$'in solunda sıfırsız bir bölge bulur. Bölüm 7 sıfırları sayar ve $\psi(x)$'i onlar üzerinden bir toplam olarak yazar. Bölüm 4, Kısım 2.2 ve 2.4'ü karakterlerin L-fonksiyonları için yineler. Kısım 10.6'da kritik doğru üzerindeki kareler ortalaması vardır. Bölüm 12, Riemann hipotezi ve Lindelöf hipotezi hakkındadır.

## Başka kitaplar

Titchmarsh'ın kitabı bu bölümün standart eseridir [@titchmarsh1986]: fonksiyonel denklem için Bölüm 2, yaklaşım ve büyüme için Bölüm 4 ve 5, ortalama değerler için Bölüm 7. Davenport'un kitabı daha kısadır ve doğrudan asallara gider [@davenport2000, Bölüm 8-12]. Edwards, Riemann'ın yazısını izler [@edwards1974] ve hesaplama hakkında en çok şeyi o içerir.

Mathlib'de bu bölümün bir parçası vardır [@mathlib2026]. Sönüm varsayımlı Poisson formülü `Real.tsum_eq_tsum_fourier_of_rpow_decay`, @thm:anzf-phragmen-lindelof ise `PhragmenLindelof.vertical_strip` adını taşır. Aşikâr sıfırlar `riemannZeta_eq_zero_iff_of_re_nonpos` içindedir. Bütün sıfırların kümesi `riemannZetaZeros`'tur ve `isDiscrete_riemannZetaZeros` bunun ayrık olduğunu söyler. $Z(t)$ fonksiyonu `hardyZ`'dir. Karmaşık $z$ için Stirling formülü, dışbükeylik sınırı ve sıfırlar üzerinden çarpım için hâlâ biçimsel ispat gerekir. Bu bölüm için bir Lean modülü `Math3/T3/Ch02ZetaStrip.lean` olurdu.
