---
title: Notlar
source: content/P1-probability/06-continuous-distributions/notes.md
source_hash: "c10cdaaf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Normal eğri önce bir yaklaşım olarak ortaya çıktı. 1733'te Abraham de Moivre, hilesiz bir madenî paranın çok sayıda atışı için binom olasılıklarının $e^{-x^2/2}$ biçimindeki bir eğriye yakın durduğunu gösterdi. Sonucu, şans üzerine yazdığı kitabın sonraki baskılarında yayımladı [@demoivre1756]. Bölüm 11, onun sonucunu merkezî limit teoreminin bir özel durumu olarak ispatlar. 1809'da Carl Friedrich Gauss aynı eğriyi ölçüm hatalarının dağılımı olarak aldı ve bundan, gezegen yörüngeleri için en küçük kareler yöntemini türetti [@gauss1809]. Stephen Stigler (1986) bu tarihi ayrıntılı olarak anlatır [@stigler1986].

1860'ta James Clerk Maxwell bu dağılımı bir gazın moleküllerine uyguladı [@maxwell1860]. @exr:cl-maxwell onun akıl yürütmesini izler.

Karl Pearson, ki-kare dağılımını 1900'de, gözlenen ve beklenen sayılar arasındaki uyum ölçüsünün dağılımı olarak buldu [@pearson1900]. 1908'de Student takma adıyla yazan William Gosset, küçük örneklemler için t istatistiğinin dağılımını buldu [@student1908]. Cauchy dağılımı, adından daha eskidir. Stephen Stigler (1974), Siméon Denis Poisson'un ona 1824'te rastladığını gösterir [@stigler1974]. Augustin Cauchy onu 1853'te inceledi; aynı makale bunu gösterir [@stigler1974].

Simülasyon için George Box ve Mervin Muller (1958), iki düzgün sayıyı iki normal sayıya dönüştüren dönüşümü verdi [@box1958]. Luc Devroye (1986), verilen dağılımlardan örnek çekme yöntemleri üzerine standart eseri yazdı [@devroye1986].

## Buradan nereye

Bölüm 7, bağımsız üstel değişkenlerin toplamlarının gama, bağımsız normal değişkenlerin toplamlarının normal olduğunu ve @eq:cl-beta-gamma bağıntısını ispatlar. Bölüm 11, normal dağılımın neden her yerde olduğunu açıklayan merkezî limit teoremini ispatlar. Bölüm 13, @sec:cl-sampling kısmındaki yöntemleri ispatlar.

## Başka kitaplar

William Feller (1968), normal yaklaşımı ve normal kuyruk için sınırları ilk cildinin Bölüm VII'sinde ele alır [@feller1968]. Geoffrey Grimmett ve David Stirzaker (2020), bu bölümdeki bütün dağılımları çok sayıda problemle ele alır [@grimmett2020]. Joseph Blitzstein ve Jessica Hwang (2019), her dağılım için bir hikâye anlatır [@blitzstein2019]. Charles Grinstead ve Laurie Snell (1997), dağılımları simüle eder [@grinstead1997].

## Lean

Mathlib, bu bölümdeki her dağılımı $\mathbb{R}$ üzerinde bir ölçü olarak tanımlar. Normal dağılım `ProbabilityTheory.gaussianReal μ v` ile gösterilir, yoğunluğu `gaussianPDFReal μ v` ile gösterilir ve burada `v` varyanstır (@pit:cl-variance-or-sd). `integral_gaussianPDFReal_eq_one` teoremi @thm:normal-density-integrates ile aynıdır (@exr:cl-lean-normal-integrates). Diğer dağılımlar `expMeasure r`, `gammaMeasure a r` (ikisi de `r` hızıyla), `betaMeasure α β` ve `cauchyMeasure x₀ γ` ile gösterilir.
