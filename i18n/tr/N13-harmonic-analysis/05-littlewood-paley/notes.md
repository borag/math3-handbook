---
title: "Notlar"
source: content/N13-harmonic-analysis/05-littlewood-paley/notes.md
source_hash: "df88c14c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Rademacher fonksiyonlarını ortogonal seriler üzerine bir makalede tanıttı [@rademacher1922]. Khinchin kendi adını taşıyan eşitsizliği 1923'te, sayıların ikili basamaklarını incelerken ispatladı [@khinchin1923]. Szarek $p = 1$ için en iyi sabiti [@szarek1976], Haagerup bütün üsler için en iyi sabitleri buldu [@haagerup1981]. @exr:hlp-best-constant alıştırmasının çözümündeki, $p = 1$ için olan ispat Latała ve Oleszkiewicz'dendir [@latalaoleszkiewicz1994].

Littlewood ve Paley, Fourier serilerinin dyadik blokları üzerine olan teoremi 1931'de duyurdu [@littlewoodpaley1931]. İspatlar 1937 ve 1938'de iki makalede daha geldi [@littlewoodpaley1937; @littlewoodpaley1938]. Paley 1932'de dyadik bloklar üzerine olan teoremi, Rademacher fonksiyonlarının çarpımlarından oluşan seriler için ispatladı [@paley1932]. Marcinkiewicz ve Zygmund, bir doğrusal operatörün sınırlarını fonksiyon listelerine genişletti [@marcinkiewiczzygmund1939]. İlk ispatlar analitik fonksiyonlar kullanıyordu, bu yüzden tek değişkende kaldılar. Stein teoriyi 1958'de $\mathbb{R}^n$'ye taşıdı [@stein1958; @stein1961]. Maksimal fonksiyonların listeleri için olan sınırlar Fefferman ve Stein'dandır [@feffermanstein1971]. Rubio de Francia 1985'te, keyfî ayrık aralıkların kare fonksiyonunun $p \ge 2$ için sınırlı olduğunu ispatladı [@rubiodefrancia1985].

## Buradan nereye

Bölüm 6, bir $m$ fonksiyonunun her oktavda, oktavlara göre düzgün olarak, pürüzsüz olduğunda $L^p$ üzerinde bir çarpan olduğunu ispatlamak için parçaları kullanır. Bölüm 7'de $t \, \partial_t u$'nun karesi yarı uzay üzerinde, sınırlı ortalama salınımlı fonksiyonları betimleyen bir ölçü verir. Bölüm 8'de alan integrali, @thm:hlp-g-function teoreminde $L^1$'in yerini alan Hardy uzayını betimler. Haar fonksiyonları (@prop:hilb-haar-complete) da bir fonksiyonu ölçeklere ayırır, ama sıçramaları vardır. C6, kompakt destekli başka dalgacıkları, Daubechies'in dalgacıklarını kurar. N22 böyle sınırları zamanla değişen denklemler için kullanır.

## Başka kitaplar

[@stein1970, Bölüm IV] $g(f)$ ve $Af$ fonksiyonlarıyla başlar, [@duoandikoetxea2001, Bölüm 8] ve [@grafakos2014, Bölüm 6] parçalarla başlar.

Mathlib'de Schwartz fonksiyonlarının Fourier dönüşümü ve Plancherel teoremi vardır [@mathlib2026], ama Littlewood-Paley ayrışımı yoktur.
