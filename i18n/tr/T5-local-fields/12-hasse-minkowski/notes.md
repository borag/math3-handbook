---
title: "Notlar"
source: content/T5-local-fields/12-hasse-minkowski/notes.md
source_hash: "fa3d0ecb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Legendre, $ax^2 + by^2 + cz^2 = 0$ için koşulları buldu ve bunları inişle yapılan bir ispatla yayımladı [@legendre1798]. Üç yıl sonra Gauss, karşılıklılık yasasını ve üç kare üzerine teoremi, üçlü formlar teorisiyle birlikte bastırdı [@gauss1801]. Meyer 1884'te beş değişkeni ele aldı [@meyer1884]. Katsayıların hepsinin işareti aynı değilse bir sıfırın var olduğunu ispatladı.

Minkowski 1890'da, katsayıları rasyonel olan iki formun ne zaman birbirine dönüştürülebileceğini sordu. Cevabı her asal için bir işaretle verdi [@minkowski1890]. $p$-adik sayılar henüz yoktu, bu yüzden asal kuvvetleri modülünde denkliklerle çalıştı. Hilbert çarpım formülünü 1897 tarihli raporunda verdi [@hilbert1897]. Hasse bu düşünceleri, hocası Hensel'in cisimleriyle birleştirdi. 1923'te bütün yerlerdeki sıfırların rasyonel bir sıfır verdiğini ispatladı [@hasse1923], bir yıl sonra ise teoremi bütün sayı cisimleri için elde etti [@hasse1924].

Rasyonel çözümlerden tam sayı çözümlere adım, Davenport ve Cassels'in adlarını taşır. Weil, L. Aubry'nin onu 1912'de üç kare için kullanmış olduğuna dikkat çeker [@weil1984].

İlkenin geçersiz olduğu ilk denklemler, birbirinden haberi olmayan iki yazardan geldi. Lind bunları 1940'ta Uppsala'daki tezinde yazdı [@lind1940], Reichardt'ın makalesi ise 1942'de çıktı [@reichardt1942]. Selmer 1951'de $ax^3 + by^3 + cz^3 = 0$ kübik denklemlerini inceledi [@selmer1951]. Onun örneği en çok bilinen örnek olmuştur.

Değişken sayısı sorusu başka cisimler için hâlâ incelenmektedir. $F$, $p \neq 2$ ile $\mathbb{Q}_p$ üzerindeki bir eğrinin fonksiyon cismi olsun. Parimala ve Suresh, $F$ üzerinde en az $9$ değişkenli her kuadratik formun aşikâr olmayan bir sıfırı olduğunu ispatladı [@parimalasuresh2010].

## Buradan nereye

T6, çarpım formülünü bütün sayı cisimleri için, onunla da Hasse'nin teoremini genel olarak ispatlar. Orada formül, Brauer grubu üzerine bir önerme olur: bir sayı cismi üzerindeki bir cebirin değişmezlerinin toplamı $0$'dır. T4, cinsi $1$ olan ve bütün yerlerdeki sıfırların yetmediği eğrileri inceler. T13 daha yüksek boyutlara bakar. Orada bir çarpım formülü, bütün yerlerde noktalar olduğu hâlde rasyonel bir noktanın var olmadığını gösterebilir. Bu, Brauer ve Manin'in engelidir.

Mathlib'de Dirichlet teoremi (`Nat.forall_exists_prime_gt_and_eq_mod`), karşılıklılık yasası (`legendreSym.quadratic_reciprocity`) ve Lagrange'ın dört kare üzerine teoremi (`Nat.sum_four_squares`) vardır [@mathlib2026]. Orada sembol için bir çarpım formülü, Davenport ve Cassels'in lemmasını ve Hasse ve Minkowski'nin teoremini bulamadık. Bunlar, bu el kitabının Lean metni için açık görevlerdir.

## Başka kitaplar

[@serre1973, Bölüm III ve IV], üç kare üzerine kısım için ve @thm:lhmk-given-symbols ile @thm:lhmk-hasse-minkowski teoremlerinin ispatları için örnek alınmıştır. [@cassels1978, Bölüm 6] teoremi farklı bir yolla ispatlar ve sonraki bölümleri $\mathbb{Z}$ üzerindeki formları, onların cinslerini ve sınıf sayısını ele alır. [@cassels1991] ilkeyi ve cinsi $1$ olan eğriler için geçersizliğini kısa derslerde açıklar.
