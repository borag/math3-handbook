---
title: "Notlar"
source: content/T3-analytic-number-theory/12-riemann-hypothesis/notes.md
source_hash: "963d21ba"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Littlewood 1912'de, $M(x)$ için bir sınırla denkliği ispatladı [@littlewood1912]. 1914'ün iki sonucu sıfırların kendileriyle ilgilidir. Hardy bunlardan sonsuz sayıda olanının doğrunun üzerinde bulunduğunu ispatladı [@hardy1914]; Bohr ve Landau hemen hemen hepsinin doğruya yakın olduğunu ispatladı [@bohrlandau1914]. Hardy'nin kendi ispatı teta fonksiyonunu kullanır (@exr:anrh-hardy-theta). Bizim ispatımız, [@titchmarsh1986, Bölüm 10] içindeki birkaç ispattan biridir.

Lindelöf'ün sorusunun sıfırlarla bağlantısını Backlund buldu [@backlund1919]. $T$'nin bir kuvvetini kazanan ilk kişi, 1921'de Carlson'dı [@carlson1921]; Hoheisel böyle bir sınırı 1930'da asallara uyguladı [@hoheisel1930]. Turing, eksik sıfırlar için testini 1953'te yayımladı [@turing1953]. Huxley'nin $\frac{12}{5}$ üssü [@huxley1972], yarım yüzyıl boyunca kısa aralıklardaki asallar için en iyisiydi. Guth ve Maynard onu 2026'da iyileştirdi [@guthmaynard2026].

## Buradan nereye

Bu, cildin son bölümüdür. Planlanan T18 (Riemann Zeta Fonksiyonu) cildi, doğrunun üzerindeki sıfırlar, momentler ve büyük değerlerle sürer (@sec:anrh-t18-link).

## Başka kitaplar

[@titchmarsh1986] standart kitaptır. Bölüm 9, 10, 13 ve 14 buradaki konulara aittir. [@edwards1974, Bölüm 6-9] hesapları ve $S(T)$'nin büyüklüğünü açıklar. [@iwanieckowalski2004, Bölüm 10] daha keskin yoğunluk teoremleri ispatlar; Bölüm 24 doğrunun üzerindeki sıfırları ele alır. [@montgomery1971] Dirichlet polinomlarının büyük değerlerini içerir.

Mathlib'de [@mathlib2026] `RiemannHypothesis` ifadesi vardır, ama onun bir ispatı ya da çürütmesi yoktur. Bütün sıfırların kümesi `riemannZetaZeros`'tur. `hardyZ` fonksiyonu $Z(t)$'dir ve onunla ilgili `hardyZ_eq_zero_iff` teoremi vardır. Orada Hardy teoremini, Littlewood lemmasını ya da bir yoğunluk kestirimini bulamadık. Bu bölüm için bir Lean modülü `Math3/T3/Ch12RiemannHypothesis.lean` olurdu. Onda yeni olan @thm:anrh-mobius, @thm:anrh-hardy ve @lem:anrh-littlewood olurdu.
