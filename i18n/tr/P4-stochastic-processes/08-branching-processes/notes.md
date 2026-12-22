---
title: "Notlar"
source: content/P4-stochastic-processes/08-branching-processes/notes.md
source_hash: "08641ce9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

P1'in notları, Galton ve Watson'ın soyadlarını nasıl sorduğunu ve Watson'ın nasıl yanlış kökü aldığını anlatır [@watson1875]. Kendall'ın tarihi konuyu 1966'ya kadar izler [@kendall1966]. Lotka 1931'de, @sec:brp-opening içindeki tabloyla, soruya gerçek sayılar verdi [@lotka1931]. Kritik soylar için limit teoremleri Andrey Kolmogorov ve Akiva Yaglom'un adlarını taşır.

Harry Kesten ve Bernt Stigum teoremlerini 1966'da, baştan itibaren birkaç tip için, yayımladı [@kestenstigum1966]. Russell Lyons, Robin Pemantle ve Yuval Peres omurgalı ispatı 1995'te verdi [@lyonspemantleperes1995]. Meyer Dwass (1969) toplam soy ve onun rastgele yürüyüşü hakkında yazdı [@dwass1969].

William Kermack ve Anderson McKendrick salgın teorilerini 1927'de yayımladı [@kermack1927]. Kuşaklı zincir modeli Lowell Reed ve Wade Hampton Frost'un adlarını taşır.

## Buradan nereye

Bu kitabın sonraki bölümleri Gauss süreçlerine ve Brown hareketine döner. D18 rastgele bir çizgeyi bir köşeden başlayarak keşfeder. Bu keşif, @sec:brp-progeny içindeki gibi, bir yürüyüşü olan bir listedir ve dev bileşen 1 ortalamasında ortaya çıkar. C23, yapısı olan nüfuslardaki salgınlar için dallanma süreçlerini ve $R_0$ sayısını kullanır. D2 aynı ağaçlara sayarak bakar ve bu bölümün son kısmı iki bakışı karşılaştırır.

## Başka kitaplar

Theodore Harris (1963) konu hakkında erken bir kitap yazdı [@harris1963]. Krishna Athreya ve Peter Ney'in kitabı (1972) limit teoremlerini ele alır [@athreyaney1972]. Håkan Andersson ve Tom Britton (2000) rastgele salgınları ve onların son büyüklüğünü ele alır [@anderssonbritton2000].

## Lean

$W_n$ martingalinin yakınsaması Mathlib'de `MeasureTheory.Submartingale.ae_tendsto_limitProcess`'tir. Bir aralık üzerinde konvekslik, @exr:brp-lean-chord alıştırmasında kullanılan `ConvexOn`'dur. Mathlib'de bir dallanma süreci, tükenme olasılığı ya da toplam soy bilmiyoruz [@mathlib2026].
