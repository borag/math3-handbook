---
title: "Notlar"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/notes.md
source_hash: "349d76a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Weyl 1912'de, karelerle kıskaca alarak, bir zarın özdeğerlerinin alanını saydığını ispatladı [@weyl1912]; bu, fizikçilerin bir boşluktaki ışınım hakkındaki bir sorusunu cevapladı. Carleman ilk Tauber türü ispatı 1934'te Green fonksiyonu yoluyla verdi [@carleman1934]; @sec:trid-weyl kısmının yolu bu fikri Karamata'nın 1931 tarihli teoremiyle birleştirir [@karamata1931]. Kac'ın 1966 tarihli makalesi [@kac1966], @sec:trid-opening kısmının sorusunu ünlü yaptı. Gordon, Webb ve Wolpert onu 1992'de, eş olmayan ve aynı özdeğerlere sahip iki düzlem bölgesiyle cevapladı [@gordonwebbwolpert1992].

Ky Fan eşitsizliğini 1951'de ispatladı [@fan1951]. Birman ve Schwinger ilkelerini 1961'de birbirinden bağımsız olarak buldu [@birman1961; @schwinger1961]. $\int |V|^{3/2}$ ile verilen sınırı 1972'de Rozenblum, 1976'da Lieb ve 1977'de Cwikel, üç farklı yöntemle ispatladı [@rozenblum1972; @lieb1976; @cwikel1977]. Berezin $\sum_k (\lambda - \lambda_k)_+$ için sınırı 1972'de ispatladı [@berezin1972], Li ve Yau ise Fourier dönüşümüyle yapılan kısa ispatı 1983'te buldu [@liyau1983]. Ivrii, Weyl yasasının ikinci terimini 1980'de buldu [@ivrii1980]. Pólya sanısını 1954'te ortaya attı ve onu, düzlemi döşeyen bölgeler için 1961'de ispatladı [@polya1961]. Filonov, Levitin, Polterovich ve Sher onu 2023'te disk için, düzlemsel dilimler için ve her boyuttaki yuvarlarda Dirichlet problemi için, kısmen bilgisayarla denetlenen bir adımla ispatladı [@filonovlevitinpolterovichsher2023].

## Buradan nereye

N13, @thm:trid-kss teoreminin arkasındaki araç olan karmaşık interpolasyonu ve Schatten sınıflarının interpolasyonunu geliştirir. T11, Selberg iz formülünde başka türden izlerle karşılaşır; bu formül, kompakt bir hiperbolik yüzeyin ısı izini kapalı jeodeziklerinin uzunluklarıyla ifade eder.

## Başka kitaplar

Simon [@simon2005], Bölüm 1-4'te Schatten sınıflarını, izi ve $f(x) g(-i\nabla)$ operatörlerini eksiksiz olarak işler. Reed ve Simon [@reedsimon1978], Weyl yasasını Kısım XIII.15'te, Birman-Schwinger sınırını Kısım XIII.3'te verir. Frank, Laptev ve Weidl [@franklaptevweidl2022], Bölüm 3 ve 4'te Berezin-Li-Yau eşitsizliğini ve Cwikel-Lieb-Rozenblum sınırını açık sabitlerle işler. Lieb ve Loss [@liebloss2001], Bölüm 12'de Birman-Schwinger ilkesini kullanır.

## Mathlib

Mathlib'de [@mathlib2026] sonlu boyutlu bir uzay üzerindeki doğrusal bir dönüşümün izi, @exr:trid-lean-trace alıştırmasında kullanılan `LinearMap.IsSymmetric.trace_eq_sum_eigenvalues` ve sonlu boyutlu iç çarpım uzayları arasındaki doğrusal bir dönüşümün tekil değerleri, `LinearMap.singularValues`, vardır. Sonsuz boyutta Schatten sınıfları, Karamata teoremi ve Weyl yasası yoktur.
