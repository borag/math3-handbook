---
title: Notlar
source: content/S20-sequences-and-series/06-sigma-notation/notes.md
source_hash: "ee0f7837"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Leonhard Euler, 1755 tarihli diferansiyel hesap ders kitabında bir toplam için $\Sigma$ işaretini ortaya koydu [@euler1755, Bölüm 1, Kısım 26]. O kısımda bir $y$ fonksiyonunun farkını zaten $\Delta y$ diye yazmıştır. Sonra toplamı $\Sigma$ işaretiyle yazacağını söyler, böylece $z = \Delta y$ ifadesi $y = \Sigma z$ olur [@euler1755bruce, Kısım 26]. Euler için toplam, farkın tersidir. @sec:sig-telescoping kısmında da böyledir.

Florian Cajori, matematik gösterimlerinin tarihini anlatan kitabında “summam indicabimus signo $\Sigma$” Latince sözlerini, yani “toplamı $\Sigma$ işaretiyle göstereceğiz” cümlesini aktarır [@cajori1928, Cilt 2, Kısım 438]. Lagrange'ın bu işareti kullandığını, ama işaretin on sekizinci yüzyılda başka yerde pek ilgi görmediğini bildirir. Birçok yazar bir serinin toplamı için S büyük harfini kullandı. Euler işaretine hiç sınır yazmadı. On dokuzuncu yüzyılda işaret, Joseph Fourier'nin Isı Teorisi kitabında (1822) ve Carl Jacobi'nin çalışmasında (1829) görünür. Cauchy, indisin sınırlarını işaretin yanına yazdı [@cajori1928, Cilt 2, Kısım 438].

N1 Analiz'deki $\int$ integral işareti de bir toplam işaretidir. Gottfried Wilhelm Leibniz bunu, Latince summa sözcüğünün baş harfi olan uzun bir S olarak, 29 Ekim 1675 tarihli bir el yazmasında yazdı [@cajori1928, Cilt 2, Kısım 570].

## Başka kitaplar

Graham, Knuth ve Patashnik toplamlara tam bir bölüm ayırır. Bölümde toplamları hesaplamanın birçok yolu ve sonlu farklar hesabı vardır [@graham1994, Bölüm 2]. Ücretsiz OpenStax kitabı serileri ve gösterimlerini çok sayıda çözümlü örnekle işler [@abramson2021, Kısım 11.4]. Gelfand ve Shen [@gelfand1993] ile Rusczyk ve Crawford [@rusczyk2008], bu kitabın düzeyinde toplam ve teleskopik toplam problemleri verir. Lean ispat yardımcısında Mathlib kütüphanesi bu toplamları `Finset.sum` diye yazar ve @thm:sig-telescope teoremindeki teleskopik kural da `Finset.sum_range_sub` lemmasıdır [@mathlib2026].

## Buradan nereye

Bölüm 8, toplam formüllerini tümevarımla ispatlar ve ispatlarında @sec:sig-counting kısmındaki $\sum_{k=1}^{n+1} a_k = \sum_{k=1}^{n} a_k + a_{n+1}$ adımını kullanır. Bölüm 9, $\sum k^2$ ve $\sum k^3$ toplamlarını bulur ve yöntemlerinden biri teleskopik bir toplamdır. Bölüm 10 ve 11, üst sınırın sınırsız büyümesine izin verir ve @ex:sig-unit-fractions örneğindeki toplam, toplamı olan ilk sonsuz seri olur. S21 Sayma ve Olasılık, olasılıkların toplamları için bu işareti kullanır, S22 İstatistik ise aritmetik ortalamayı $\frac1n \sum_{k=1}^{n} x_k$ diye yazar. N1 Analiz'de bir eğrinin altındaki alan, ince sütunların alanları toplamının limitidir. D1 Ayrık Matematik ve F1 İspatlar, iki indisli toplamları kullanır ve toplama sırasını değiştirir.
