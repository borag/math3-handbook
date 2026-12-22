---
title: "Notlar"
source: content/G7-algebraic-varieties/03-morphisms-rational-maps/notes.md
source_hash: "adc344e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

1860 dolaylarında geometriciler, düzlemin, noktaların çoğunda birebir olan ve doğruları sabit tutulan üç noktadan geçen koniklere gönderen dönüşümlerini biliyordu. @prop:mrat-cremona önermesindeki $\kappa$ dönüşümü standart örnektir. Daha önceki iki yazarın çalışmalarından, bundan daha genel bir şey yokmuş gibi görünüyordu. 1863'te Luigi Cremona, böyle dönüşümlerin bir bileşkesinin yine noktaların çoğunda birebir olduğuna ve doğruları daha yüksek dereceli eğrilere gönderdiğine dikkat çekti [@cremona1863]. Derece ile bu eğrilerin ortak noktalarının sayıları arasında iki denklem buldu. Bugün düzlemin kendisine bütün birasyonel dönüşümleri onun adını taşır.

Giuseppe Veronese, herhangi bir boyuttaki uzayların geometrisini izdüşümler ve kesitlerle betimledi. Makalesi, 1881'de çıkan ve genellikle 1882 olarak anılan, Mathematische Annalen'ın 19. cildindedir [@veronese1882]. $\mathbb{P}^5$ içindeki koniklerin yüzeyi onun adını taşır. Corrado Segre 1891'de, noktaları iki projektif uzayın nokta ikililerini temsil eden varyeteleri inceledi [@segre1891]. Jacob Lüroth, @cor:mrat-luroth içinde kullandığımız teoremi 1876'da ispatladı [@luroth1876]. $\mathbb{C}$ üzerinde boyutu $3$ olan ünirasyonel varyetelerin rasyonel olup olmadığı uzun süre bilinmiyordu. Herbert Clemens ve Phillip Griffiths 1972'de pürüzsüz kübikler için olumsuz bir yanıt verdi [@clemensgriffiths1972].

## Buradan nereye

Bölüm 4 bir varyetenin boyutunu tanımlar. Bu, fonksiyon cisminin aşkınlık derecesidir, dolayısıyla birasyonel varyetelerin boyutu aynıdır. Ayrıca baskın bir morfizma altında noktaların ters görüntülerinin boyutlarını hesaplar. Bölüm 8, @exr:mrat-curve-extend alıştırmasındaki ifadeyi bütün pürüzsüz eğriler için ispatlar ve bunların üzerindeki rasyonel fonksiyonların sıfırlarını ve kutuplarını inceler. Bölüm 9 bir noktanın yerine ondan geçen doğruları koyar ve Cremona dönüşümünü bu türden adımlara ayırır. Bölüm 12 bir varyeteyi, çevreleyen bir uzay olmadan, regüler fonksiyonlarıyla betimler.

T4 Eliptik Eğriler, $y^2 = x^3 - x$'in $\mathbb{Q}$ üzerinde parametrizasyonu olmadığını eğrinin rasyonel noktalarıyla ispatlar (@thm:cubc-not-rational). Böyle bir eğrinin noktalarının bir grup oluşturduğunu da gösterir.

Mathlib'de [@mathlib2026] bu bölümün dönüşümleri, varyeteleri genelleştiren şemalar için vardır. Bir rasyonel dönüşüm `AlgebraicGeometry.Scheme.RationalMap`, tanım bölgesi ise `AlgebraicGeometry.Scheme.RationalMap.domain`'dir. Fonksiyon cismi `AlgebraicGeometry.Scheme.functionField`'dır. @thm:mrat-function-fields teoreminin arkasındaki teorem `AlgebraicGeometry.Scheme.RationalMap.equivFunctionField`'dır: $X$'ten $Y$'ye bir rasyonel dönüşüm, $X$'in fonksiyon cisminin spektrumundan $Y$'ye bir dönüşümle aynı şeydir. `Mathlib/AlgebraicGeometry/ProjectiveSpectrum/Proper.lean` dosyası, bir projektif spektrumun, derecesi $0$ olan kısmının spektrumu üzerinde has olduğunu ispatlar. Bu, @thm:mrat-complete teoreminin genel biçimidir.

## Başka kitaplar

Shafarevich aynı konuları Bölüm I, Kısım 3-5'te ele alır ve @thm:mrat-complete teoremini de ispatlar [@shafarevich2013]. Harris birçok örnek verir: Ders 2'de Veronese ve Segre dönüşümleri, Ders 3'te izdüşümler, Ders 7'de rasyonel dönüşümler vardır [@harris1992]. Reid'in kitabının Kısım 2'si @prop:mrat-cubic-not-rational önermesindeki inişi içerir, Kısım 4 ve 5'i ise fonksiyonları ve birasyonel dönüşümleri ele alır [@reid1988]. Mumford'ın ilk bölümü varyeteleri fonksiyon halkalarıyla tanımlar ve tamlığı, sonradan şemalara götüren dilde ispatlar [@mumford1999].
