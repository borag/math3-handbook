---
title: "Notlar"
source: content/T2-algebraic-number-theory/08-quadratic-fields/notes.md
source_hash: "10205068"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Euler, $41 - x + xx$ üzerine sözünü Bernoulli'ye, 1772 cildinde basılan bir mektupta gönderdi [@euler1772]. Bu bölümün arkasındaki soruyu, bir formun hangi sayıları aldığını, Lagrange iki kısımlık bir incelemede ele aldı. Verilen bir diskriminantın formlarını olabilecek en az sayıda forma indirgedi ve bunların tablolarını bastı [@lagrange1775]. Legendre'ın 1798 tarihli kitabı, karşılıklılık yasasını onun adını taşıyan sembolle ifade eder [@legendre1798]. Weil, konunun bu noktaya kadarki tarihini anlatır [@weil1984].

Sınıfların bileşkesi ve cinsler teorisi, 1801 tarihli *Disquisitiones Arithmeticae* içinde, Gauss'a aittir [@gauss1801]. Onun formlarının orta katsayısı çift sayıdır, dolayısıyla sınıf sayımı tek sayı olan diskriminantlar için bizimkinden farklıdır. Formlar ideallerden daha eskidir. Dedekind'in idealleri yetmiş yıl sonra geldi ve @thm:qfld-forms iki dili birleştirir.

Rabinowitsch, tek türlü çarpanlamayı bir polinomun asal değerleriyle ilişkilendirdi [@rabinowitsch1913]. Heegner 1952'de, sınıf sayısı $1$ olan onuncu bir sanal cisim olmadığını ispatladı [@heegner1952]. İspatında bir boşluk olduğu düşünüldü. Baker [@baker1966] ve Stark [@stark1967] kabul gören ispatlar verdiler ve bundan sonra Heegner'in ispatı da kabul edildi. $\mathbb{Z}[\sqrt{14}]$'ün bir Öklid fonksiyonu olduğunu Harper ispatladı [@harper2004].

## Buradan nereye

Bölüm 6, her sayı cismi için sınıf grubunun sonlu olduğunu başka bir yöntemle ispatlar ve onunla sınıf grupları hesaplar. Bölüm 7 her sayı cisminin birimlerini betimler. @prop:qfld-units önermesinin temel birimi bunun ilk durumudur. Bölüm 10'da $\chi_d$ karakteri, $h(d)$ için bir formülde geri gelir. Bölüm 11, $\mathbb{Q}$'daki çözümleri bütün asal kuvvetleri modülündeki çözümlerle karşılaştırırken @thm:qfld-legendre teoremini kullanır.

Mathlib'de [@mathlib2026] temel diskriminantlar `Int.IsFundamentalDiscr`'dir ve `Int.isFundamentalDiscr_iff_squarefree`, @def:qfld-fundamental tanımının betimlemesidir. Jacobi sembolü `jacobiSym`'dir ve sonlu bir cismin, kareleri söyleyen karakteri `quadraticChar`'dır. $\mathbb{Z}[\sqrt m]$ halkası `Zsqrtd`'dir ve `QuadraticAlgebra`, tabanı $1, \omega$ olan genel halkadır. Bu bölümün form sınıfları ve cinsler üzerine teoremleri henüz Mathlib'de değildir.

## Başka kitaplar

[@cox2013, Bölüm 1] formları ve cinsleri tarih sırasıyla ele alır ve sonraki bölümleri $x^2 + ny^2$ sorusunu bütün $n$'ler için yanıtlar. [@marcus2018], kuadratik cisimler üzerine birçok alıştırma içerir. [@stewarttall2015], hangi sanal kuadratik cisimlerin norma göre Öklid olduğunu ispatlar ve sınıf gruplarını denklemlere uygular. [@cohen1993, Bölüm 5], formlarla olan algoritmaları, bizimkilerden çok daha büyük diskriminantlar için verir.
