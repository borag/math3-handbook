---
title: "Notlar"
source: content/G7-algebraic-varieties/10-grassmannians/notes.md
source_hash: "f5111d17"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hermann Grassmann, 1844 tarihli kitabında her boyuttan uzaylarda vektörlerin çarpımlarıyla hesap yaptı [@grassmann1844]. Julius Plücker uzaydaki bir doğruyu, aralarında tek bir kuadratik denklem olan altı koordinatla betimledi ve elemanları doğrular olan bir geometri kurdu [@plucker1865]. Öğrencisi Felix Klein, 1870'te bu koordinatlarda derecesi bir ve iki olan denklemlerle verilen doğru ailelerini inceledi [@klein1870]. Hermann Schubert'in 1879 tarihli kitabı, geometrik koşullarla toplamlar ve çarpımlar yoluyla hesap yapar [@schubert1879].

@thm:grsm-schubert teoreminin 1. maddesindeki, Steven Kleiman'a ait teorem 1974'tendir [@kleiman1974]. Karakteristiğin $0$ olmasını gerektirir. Ravi Vakil, pozitif karakteristikte Schubert varyeteleri için onun yerine geçen bir teorem ispatladı [@vakil2006].

## Buradan nereye

Bölüm 11, @thm:grsm-lines-surfaces ile başlar: pürüzsüz bir kübik yüzeyin bir doğrusunu alır ve ötekileri bulur. Gerçek sayılar üzerinde Grassmann varyetesi pürüzsüz bir manifolddur ve G4 onu aynı haritalarla kurar (@def:smf-grassmannian). A11, cebirsel grupları incelemek için Grassmann varyetelerini ve bayrak varyetelerini kullanır. A30'da tümüyle pozitiflik ve Grassmann varyeteleri üzerine bir bölüm vardır, G38 ise bütün Grassmann varyeteleri üzerinde Schubert hesabıyla başlar.

Mathlib'de [@mathlib2026] $w_1 \wedge \dots \wedge w_r$ kama çarpımı `exteriorPower.ιMulti`'dir. `Module.Grassmannian` yapısının başka bir uzlaşımı vardır. Bir $K$ cismi için, bir $m$ sayısı ve bir $V$ vektör uzayına ait elemanları, $V/W$ *bölüm uzayının* boyutu $m$ olan $W \subseteq V$ alt uzaylarıdır. Demek ki bizim $\mathrm{Gr}(r, n)$ kümemiz, onun $V = K^n$ ve $m = n - r$ için Grassmann varyetesidir. Dosyada henüz haritalar ve Plücker gömmesi yoktur. Mathlib'de @thm:grsm-four-lines teoreminin hiçbir biçimini bulamadık.

## Başka kitaplar

Harris, Grassmann varyetelerini Ders 6'da, doğrusal alt uzayların varyetelerinin boyutunu ise Ders 12'de ele alır [@harris1992]. Shafarevich'te Grassmann varyetesi Bölüm I, Kısım 4'te, yüzeyler üzerindeki doğrular Kısım 6'dadır [@shafarevich2013]. Kleiman ve Laksov'un makalesi, bütün Grassmann varyetelerinde Schubert hesabına kısa bir giriştir [@kleimanlaksov1972]. Eisenbud ve Harris, Bölüm 3'te $\mathbb{P}^3$'ün doğrularıyla başlar ve hesap kurallarını kesişim teorisiyle ispatlar [@eisenbudharris2016].
