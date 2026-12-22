---
title: "Notlar"
source: content/G6-riemann-surfaces/01-riemann-surfaces/notes.md
source_hash: "ab2e8ab8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Riemann, 1851 tarihli tezinde çok değerli bir fonksiyonu düzlemin üzerine yaydı [@riemann1851]. Onun yüzeyi, dal noktalarında buluşan yapraklarla $z$-düzleminin üzerinde durur. Abel fonksiyonları üzerine 1857 tarihli incelemesinde [@riemann1857] cebirsel fonksiyonların yüzeylerini bu yolla kurdu. Her birini basit bağlantılı yapan kesimleri saydı; cins bu sayımdan gelir. Riemann için yüzey, düzlemin üzerinde bir resimdi. Weyl, haritalarla yapılan soyut tanımı 1913 tarihli kitabında, sayılabilir tabanı aksiyomlar arasına koyarak verdi [@weyl1913]. Radó 1925'te sayılabilir tabanın ötekilerden çıktığını, her yüzeyi üçgenlediği makalede ispatladı [@rado1925].

Klein, Kısım 1.7'deki kuartiği 1879'da eliptik fonksiyonların $7$ mertebeli dönüşümünü incelerken buldu [@klein1879]. $168$ otomorfizması olduğunu gösterdi ve açıları $\pi/2$, $\pi/3$ ve $\pi/7$ olan üçgenlerle döşemesini çizdi. Euler, homojen fonksiyonlar için @eq:rsurf-euler özdeşliğini diferansiyel hesap üzerine kitabında ispatladı [@euler1755].

## Buradan nereye

Bölüm 2 holomorf bir dönüşümün dal noktalarını sayar, Riemann-Hurwitz formülünü ispatlar ve öteki ana örnek yüzeylerin cinsini bulur. İndirgenemez herhangi bir $F(x, y)$ polinomunun kompakt Riemann yüzeyini de kurar ve pürüzsüz bir projektif eğrinin bağlantılı olduğunu gösterir. Bölüm 8 karşıtını ispatlar: her kompakt Riemann yüzeyi bir polinomun yüzeyidir ve bir $\mathbb{P}^n$ içinde pürüzsüz bir eğridir. Kısım 1.3'ün simitleri Bölüm 7'de geri gelir; orada cinsi $1$ olan her yüzeyin bir simit olduğu gösterilir. Bölüm 9 uniformizasyon teoremini, yani basit bağlantılı her Riemann yüzeyinin $\mathbb{P}^1$, $\mathbb{C}$ ya da $\mathbb{D}$ olduğunu ispatlar.

Mathlib'de [@mathlib2026] bir Riemann yüzeyi, `ChartedSpace ℂ M` ve `IsManifold 𝓘(ℂ) 1 M` ile verilen, geçiş dönüşümleri karmaşık türevlenebilir olan bağlantılı bir `M` uzayıdır. Holomorf bir dönüşüm `MDifferentiable 𝓘(ℂ) 𝓘(ℂ) f`'dir. Kompakt ve bağlantılı bir karmaşık manifold üzerinde böyle bir fonksiyon, @exr:rsurf-lean alıştırmasının kullandığı `MDifferentiable.exists_eq_const_of_compactSpace` ve `MDifferentiable.apply_eq_of_compactSpace` gereğince sabittir. Maksimum ilkesi `MDifferentiableOn.eqOn_of_isPreconnected_of_isMaxOn_norm`'dur. Üst yarı düzlem `UpperHalfPlane`'dir; bu, üzerinde içermenin holomorf olduğu bir karmaşık manifolddur, `UpperHalfPlane.mdifferentiable_coe`. Projektif düzlem `Projectivization`'ın bir durumudur. `OnePoint ℂ` küresinin Mathlib'de henüz bir karmaşık yapısı yoktur; yerel normal biçim ile Kısım 1.6 ve 1.7'nin düzlem eğrileri üzerine teoremleri de orada değildir.

## Başka kitaplar

Forster [@forster1981], Kısım 1.1'in yaptığı gibi analitik devamın yüzeylerinden başlar ve Radó teoremini kendi kitabının Kısım 23'ünde ispatlar. Miranda [@miranda1995], Kısım 1.6 ve 1.7'nin yaptığı gibi, örneklerinin çoğunu düzlem eğrilerinden ve bunların haritalarından kurar. Donaldson [@donaldson2011] uniformizasyon teoremine, bu kitabın Kesim IV'ünün yolu boyunca, analizle ulaşır.
