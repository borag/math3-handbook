---
title: Notlar
source: content/P8-high-dimensional-probability/10-chaining/notes.md
source_hash: "e7c3e3aa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Paul Lévy, Brown hareketinin süreklilik modülünü buldu [@levy1937] ve daha sonra hareketi dyadik noktalardan kurdu [@levy1948]. Andrei Kolmogorov ve Vladimir Tikhomirov, birçok fonksiyon sınıfı için bir ağın yuvarlarını saydılar ve bu sayının logaritmasına $\varepsilon$-entropi adını verdiler [@kolmogorovtikhomirov1959]. Richard Dudley, bir Hilbert uzayındaki bir kümenin entropi integralini tanımladı ve sonlu bir integralin sürekli Gauss yolları verdiğini gösterdi [@dudley1967]. Vladimir Sudakov, bir Gauss sürecinin supremumu ile indis kümesinin entropisi arasında bağ kurdu [@sudakov1969]. Dudley daha sonra @eq:chn-dudley için hakkı Sudakov'a teslim etti [@dudley2016].

Xavier Fernique, durağan süreçler için integralin aynı zamanda bir alt sınır olduğunu ispatladı (@exr:chn-stationary) [@fernique1975]. David Pollard, zincirlemeyi ampirik süreçler için, sınıfın örneklem üzerindeki entropisiyle kullandı [@pollard1990].

## Buradan nereye

Bölüm 11, seyrek vektörler için entropi sınırlarını kullanır. Bölüm 12, ağların yerine bölüntü dizilerini koyar.

## Başka kitaplar

Vershynin'in kitabında Bölüm 8 aynı konuları ele alır [@vershynin2018]. Talagrand'ın kitabında Bölüm 2, entropi integralinin nerede kayba uğradığını açıklar [@talagrand2021]. Ledoux ve Talagrand'ın kitabında, Bölüm 11'de, @exr:chn-psi1 alıştırmasındaki gibi, Orlicz normları için zincirleme vardır [@ledouxtalagrand1991].

## Lean

Mathlib'de `Metric.coveringNumber` vardır, Kolmogorov'un moment koşulu da `ProbabilityTheory.IsKolmogorovProcess` adıyla bulunur [@mathlib2026]. Ayrılabilir versiyonlar ve entropi integrali ise yoktur.
