---
title: "Notlar"
source: content/N15-several-complex-variables/12-ohsawa-takegoshi/notes.md
source_hash: "b3fb3dc1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Ohsawa ve Takegoshi'nin ilk ispatı Kähler geometrisini kullandı. Siu ve Berndtsson onu basitleştirdi, Chen de Hörmander teoreminden kısa bir ispat buldu [@blocki2014a].

Suita, dairesel halkalar için @eq:otex-suita içinde kesin eşitsizliği ispatladı [@suita1972]. Ohsawa genişletme teoremiyle ilişkiyi gördü ve $c_D^2 \le 750 \, \pi K_D$'yi ispatladı. Sonraki ispatlar 2 ve 1.954 çarpanlarını verdi ve Błocki 2013'te 1'e ulaştı [@blocki2013]. Onun ikinci bir ispatı Green fonksiyonunun alt düzey kümelerinden geçer [@blocki2014] ve @exr:otex-sublevel buna yakındır.

Siu'nun kendi teoremi için verdiği ilk ispat uzundu. Yaklaşımla yapılan ispat Demailly'nindir [@blocki2014a].

## Buradan nereye

Nadel, çarpan ideali demetlerinde değer alan kohomoloji için bir sıfırlanma teoremi ispatladı. G15'in projektif manifoldlar için böyle teoremlere ihtiyacı vardır. $n \ge 2$ için Green fonksiyonunun benzeri, N50'nin bir konusu olan bir Monge-Ampère denklemini çözer.

## Bağlantı: Riemann yüzeyleri

G6, bir Riemann yüzeyi üzerinde Green fonksiyonunu Perron yöntemiyle kurar ve ters işareti kullanır. Suita'nın sorusu orada da anlamlıdır ve Guan ve Zhou'nun eşitlik üzerine teoremi böyle yüzeyler hakkındadır [@guanzhou2015].

## Başka kitaplar

Demailly'nin kitabında [@demailly2012] Lelong sayıları ve $L^2$'de kestirimler üzerine bölümler vardır. Błocki'nin derleme makalesi [@blocki2014a] genişletme teoremini bir sabitle ispatlar ve en iyi sabite giden yolu açıklar.

## Lean

Mathlib'de Jensen eşitsizliği olan `ConvexOn.map_integral_le` vardır [@mathlib2026]. Çoklu alt harmonik fonksiyonları ya da formlar üzerindeki $\bar\partial$ operatörünü orada bulamadık, dolayısıyla yalnızca @lem:otex-ode içindeki özdeşliğin Lean'de bir ispatı vardır.
