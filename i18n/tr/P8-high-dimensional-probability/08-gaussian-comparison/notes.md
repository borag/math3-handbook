---
title: Notlar
source: content/P8-high-dimensional-probability/08-gaussian-comparison/notes.md
source_hash: "43c5c991"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

David Slepian, eşit varyanslı iki Gauss vektörünü 1962'de, bir gürültünün bir düzeyin altında kaldığı süre üzerine bir makalede karşılaştırdı [@slepian1962]. Vladimir Sudakov kovaryansların yerine $L^2$ içindeki uzaklıkları kullandı ve supremumu ayrılmış noktaların sayısıyla alttan sınırladı [@sudakov1971]. Xavier Fernique'in 1974 tarihli dersleri, beklenen değerlerin varyanslar üzerine bir varsayım olmadan karşılaştırılmasını içerir [@fernique1975].

Simone Chevet iki Banach uzayı arasındaki rastgele operatörleri inceledi [@chevet1978]. Yehoram Gordon maksimumların minimumları için olan eşitsizliği 1985'te ispatladı ve Dvoretzky teoremini ondan elde etti [@gordon1985]. Bir kümeyi ıskalayan rastgele alt uzaylar üzerine teorem, Gordon'un 1988 tarihli makalesindedir [@gordon1988]. $\sqrt u \, X + \sqrt{1-u} \; Y$ yolu, Slepian ve Gordon eşitsizlikleri için Jean-Pierre Kahane'a ait kısa bir ispat verir [@kahane1986]. @lem:gcp-maurey Bernard Maurey'ye aittir ve onu Gilles Pisier yazıya geçirmiştir [@pisier1981].

## Buradan nereye

Bölüm 10, supremumları bütün ölçeklerdeki örtme sayılarıyla üstten sınırlar ve sonucu @thm:gcp-sudakov ile karşılaştırır. Bölüm 11 ve 12, genişliği seyrek sinyaller için ve bir küme üzerindeki rastgele matrisler için kullanır.

## Başka kitaplar

Vershynin'in kitabında Bölüm 7'deki konuların sırası aynıdır [@vershynin2018]. Michel Ledoux ve Michel Talagrand'ın kitabında Bölüm 3, Banach uzaylarındaki Gauss değişkenleri için karşılaştırmayı ele alır [@ledouxtalagrand1991]. Robert Adler ve Jonathan Taylor'ın kitabında, Bölüm 2'de Gauss süreçlerinin supremumları için karşılaştırma eşitsizlikleri vardır [@adlertaylor2007].

## Lean

Mathlib'de Gauss süreçleri `ProbabilityTheory.IsGaussianProcess` olarak vardır [@mathlib2026]. Karşılaştırma eşitsizliklerinin hiçbiri Mathlib'de yoktur. Pürüzsüz maksimum için sınırlar @exr:gcp-lean-smooth içindedir.
