---
title: "Notlar"
source: content/C6-signal-processing/07-wavelets/notes.md
source_hash: "7b97f0d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Haar ortonormal sistemini 1910'da verdi. Her sürekli fonksiyonun açılımının düzgün yakınsadığı bir sistem arıyordu [@haar1910]. Meyer pürüzsüz dalgacıklarını 1980'lerin ortasında kurdu. Sonra Mallat ve Meyer çok çözünürlüklü analiz fikrini buldu. Mallat'nın 1989 tarihli makalesi onu mühendislerin filtre bankalarına ve görüntülere bağlar [@mallat1989]. @def:wvlt-conjugate-mirror tanımının filtreleri konuşma kodlamada birkaç yıl önce biliniyordu.

Daubechies filtrelerini 1988'de yayımladı [@daubechies1988]. Cohen $m_0$ üzerindeki kesin koşulu 1990'da buldu [@cohen1990]. Simetrik çiftler 1992'dendir [@cohendaubechiesfeauveau1992], kaldırma ise Sweldens'in 1996'daki çalışmasındandır [@sweldens1996].

## Buradan nereye

Bölüm 8 bir görüntünün dönüşümünü sıkıştırma için kullanır ve onu kosinüs dönüşümüyle karşılaştırır. Bölüm 9, az sayıda dalgacığın toplamlarının sıçramaları olan fonksiyonlar için neredeyse olanaklı en iyi toplamlar olduğunu ve katsayıları küçültmenin gürültüyü giderdiğini gösterir.

## Başka kitaplar

[@mallat2009, Bölüm 6 ve 7] katsayıların büyüklüğünü, çok çözünürlüklü analizleri, filtre bankalarını ve görüntüleri birçok resimle inceler. [@daubechies1992, Bölüm 5-8] burada ifade edilen, Cohen koşulu, pürüzsüzlük ve simetrik çiftler üzerine sonuçların tam ispatlarını içerir.

Mathlib'de tam ortonormal sistemler `HilbertBasis` olarak, Plancherel teoremi `MeasureTheory.Lp.norm_fourier_eq` olarak vardır [@mathlib2026].
