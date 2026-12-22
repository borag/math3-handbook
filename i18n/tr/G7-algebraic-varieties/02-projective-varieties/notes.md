---
title: "Notlar"
source: content/G7-algebraic-varieties/02-projective-varieties/notes.md
source_hash: "d5dd81f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Jean-Victor Poncelet 1822 tarihli eserinde, şekillerin merkezî izdüşümün koruduğu özelliklerini inceledi [@poncelet1822]. Sonsuzdaki noktaları ve sanal noktaları, sanki alışılmış noktalarmış gibi kullandı. August Ferdinand Möbius 1827'de düzlemin her noktasını, bir üçgenin köşelerindeki üç ağırlıkla betimledi [@mobius1827]. Yalnızca ağırlıkların oranları önemlidir, dolayısıyla bunlar homojen koordinatlardır ve @fig:pvar-five resminin (b) kısmı onları gösterir. Julius Plücker 1835 tarihli kitabında üç doğrusal fonksiyonun değerlerini koordinat olarak kullandı ve bunları derecesi $3$ olan eğrilere uyguladı [@plucker1835]. 1865'te uzayda bir doğruyu altı homojen koordinatla betimledi [@plucker1865].

## Buradan nereye

Bölüm 3, projektif varyeteler arasındaki dönüşümleri tanımlar ve $xz = y^2$ koniğinin bir doğruya izomorf olduğunu gösterir. Bölüm 6 düzlem eğrilerinin tekil noktalarını inceler; sivri noktalar bunların arasındadır. Bölüm 7, @prop:pvar-line-hypersurface önermesini tamamlar: dereceleri $d$ ve $e$ olan, ortak bileşeni bulunmayan iki düzlem eğrisi, katlılıklarıyla sayıldığında, $de$ noktada kesişir. Bölüm 10, $\mathbb{P}^3$'ün doğrularından bir projektif varyete yapar ve @exr:pvar-transversals alıştırmasının üç aykırı doğrusu orada geri gelir.

G2 Klasik Geometri projektif düzlemi resimlerle ve aksiyomlarla ele alır ve onun Bölüm 8'i @exr:pvar-pappus alıştırmasının teoremini ispatlar. Onun Bölüm 6 ve 9'undaki konikler, bu kitabın varyetelerinin ilk örnekleridir. T4 Eliptik Eğriler, projektif düzlemi, sonsuzdaki $[0 : 1 : 0]$ noktası grup yasasının sıfırı olan kübik eğriler için kullanır.

Mathlib'de [@mathlib2026] projektif uzay `Projectivization`, formlar ise `MvPolynomial.IsHomogeneous`'tur. @lem:pvar-radical, `Ideal.IsHomogeneous.radical`'dir. @thm:pvar-nullstellensatz bu biçimiyle kütüphanede yoktur.

## Başka kitaplar

Reid düzlem konikleriyle ve beş noktadan geçen konikle başlar ve Kısım 5'te projektif varyetelere geçer [@reid1988]. Shafarevich projektif varyeteleri, açık alt kümeleriyle birlikte, Bölüm I, Kısım 4'te ele alır [@shafarevich2013]. [@harris1992] kitabının 1. dersi, burulmuş kübiği ve @exr:pvar-rational-normal-curve alıştırmasının teoremini içerir. Hartshorne'un küçük kitabı [@hartshorne1967] projektif düzlemi aksiyomlardan kurar ve @exr:pvar-pappus alıştırmasının teoremini ispatlar. Fulton, projektif varyeteleri Bölüm 4'te, projektif düzlem eğrileri için Bézout teoremini Bölüm 5'te ele alır ve birkaç yüz problem verir [@fulton1969].
