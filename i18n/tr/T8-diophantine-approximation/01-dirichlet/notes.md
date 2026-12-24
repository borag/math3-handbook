---
title: Notlar
source: content/T8-diophantine-approximation/01-dirichlet/notes.md
source_hash: "eac6c1be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dirichlet makalesini Nisan 1842'de Berlin Akademisi'nde okudu [@dirichlet1842]. Bir doğrusal formu güvercin yuvası ilkesiyle ele alır, sonra da aynı düşüncelerin form sistemleri için de işe yaradığını söyler.

Kronecker'in 1884 tarihli makalesi, bir hedefi olan doğrusal form sistemlerini ele alır ve sayılar arasındaki olası bağıntıları betimler [@kronecker1884]. Minkowski'nin kitabı dışbükey cisimler üzerine her iki teoremi de içerir [@minkowski1896]. Khinchin aktarım eşitsizliklerini 1926'da buldu [@khinchin1926b] ve Jarník iki makalede bunların keskin olduğunu ispatladı [@jarnik1936]. Mahler, bir cismin minimumları ile kutupsal cisminin minimumları arasındaki eşitsizlikleri $(n!)^2$ sabitiyle ispatladı ve Khinchin'in teoremini bunlardan türetti [@mahler1939].

1982 tarihli LLL algoritması, polinomları çarpanlarına ayıran bir yöntemin bir adımıydı [@lenstralenstralovasz1982].

## Buradan nereye

Bölüm 2 bir sayıyı ayrıntılı olarak inceler. Bölüm 9, bir parametreyle değişen bir cismin minimumlarını izler ve dual kafesi kullanır. Bölüm 11, kötü yaklaşılabilir noktaların kümesinin ne kadar büyük olduğunu sorar. C9 Kriptografi, zayıf anahtarlı sistemlere saldırmak için LLL'yi kullanır.

Mathlib [@mathlib2026], bir sayı için Dirichlet teoremini `Real.exists_int_int_abs_mul_sub_le` adıyla, Minkowski'nin birinci teoremini de `MeasureTheory.exists_ne_zero_mem_lattice_of_measure_mul_two_pow_lt_measure` adıyla içerir.

## Başka kitaplar

Cassels'in kısa kitabı [@cassels1957] konuya kısa bir giriştir. Sayıların geometrisi üzerine kitabı, ikinci teoremi keskin sabitle ispatlar [@cassels1997, Bölüm VIII]. [@schmidt1980, Bölüm 2 ve 4] eşzamanlı yaklaşımı ve paralelyüzlerdeki tam sayı noktalarını ele alır. [@hardy2008, Bölüm XXIII] Kronecker teoremini ispatlar. [@miccianciogoldwasser2002] kafesler üzerindeki zor problemleri inceler.
