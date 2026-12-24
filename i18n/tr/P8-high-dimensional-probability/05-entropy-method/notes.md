---
title: Notlar
source: content/P8-high-dimensional-probability/05-entropy-method/notes.md
source_hash: "2cc6e3fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bradley Efron ve Charles Stein, eşitsizliği simetrik fonksiyonlar için 1981'de, jackknife üzerine bir makalede ispatladı [@efronstein1981]. Michael Steele, genel fonksiyonlar için olan biçimi 1986'da verdi [@steele1986].

Leonard Gross, logaritmik Sobolev eşitsizliğini 1975'te ispatladı [@gross1975]. Onun ispatı, @sec:lsi-gross kısmında olduğu gibi, iki noktayla başlar ve küpten ve merkezî limit teoreminden geçer. Gross ayrıca böyle bir eşitsizliğin @exr:lsi-hypercontractive alıştırmasındaki gibi sınırlara denk olduğunu gösterdi. Aline Bonami, küp için bu türden sınırları 1970'te ispatlamıştı [@bonami1970].

Ira Herbst'in argümanı Gross'a yazılmış bir mektuptaydı. Basılı olarak ilk kez Brian Davies ve Barry Simon'ın 1984 tarihli bir makalesinde yer aldı [@daviessimon1984]. Michel Ledoux, Talagrand'ın eşitsizliklerinden bazılarını ispatlamak için onu çarpımların entropisiyle birlikte kullandı [@ledoux1997].

Katalin Marton, 1986'da yoğunlaşma için bağlaşımları ve göreli entropiyi kullandı [@marton1986; @marton1996]. Gauss değişkenlerinin maksimumunun varyansı, [@chatterjee2014] kitabının konusu olan süper yoğunlaşmanın bir örneğidir.

## Buradan nereye

Bölüm 8, Gauss süreçlerinin supremumları için @thm:lsi-herbst sonucunu kullanır. P5, kaynakların entropisi için @exr:lsi-subadditivity alıştırmasındaki eşitsizliği kullanır. Logaritmik Sobolev eşitsizlikleri, P14'ün konusu olan Markov zincirlerinin karışma zamanlarını da sınırlar. N21 taşıma maliyetini ele alır.

## Başka kitaplar

Stéphane Boucheron, Gábor Lugosi ve Pascal Massart, entropi yöntemini bütünüyle geliştirir [@boucheron2013]. @sec:lsi-self-bounding kısmındaki ispatlarımız onların kitabındaki Bölüm 6'yı izler. Michel Ledoux entropi, taşıma ve izoperimetri arasında bağlantı kurar [@ledoux2001]. Dominique Bakry, Ivan Gentil ve Ledoux, difüzyonlar için bu eşitsizlikleri inceler [@bakrygentilledoux2014].

## Lean

Mathlib'de göreli entropi, `InformationTheory.klDiv_eq_zero_iff` teoremiyle birlikte `InformationTheory.klDiv` olarak vardır [@mathlib2026]. Entropi fonksiyoneli ve bu bölümün eşitsizlikleri orada bulunamadı. @lem:lsi-two-points ve iki değişken için @thm:lsi-efron-stein yeni bağlantılar olarak planlanmaktadır.
