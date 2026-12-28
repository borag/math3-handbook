---
title: Notlar
source: content/C7-combinatorial-optimization/08-matroids/notes.md
source_hash: "c7ff1ecf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Whitney matroidleri 1935'te ortaya koydu [@whitney1935]. Örnekleri bir matrisin sütunları ve bir çizgenin ayrıtlarıydı ve bağımsız kümeler, tabanlar, devreler ve rank için aksiyomları verdi. Rado, bağımsız temsilciler üzerine teoremini 1942'de ispatladı [@rado1942]. 1961'de Tutte ve Nash-Williams, ayrık kapsayan ağaçlar üzerine teoremi birbirinden bağımsız olarak ve bir derginin aynı cildinde buldu [@tutte1961a; @nashwilliams1961]. Orman sayısı için formül 1964'te geldi [@nashwilliams1964].

Edmonds bu sonuçların bir bütün oluşturduğunu gördü. 1970 tarihli makalesi, sağ tarafları alt modüler olan çokyüzlüleri ve bunların ikisinin kesişimini inceler. Biz 2003'teki yeniden basımı anıyoruz [@edmonds1970]. 1971'de matroid politopunu ve açgözlü algoritmayı betimledi [@edmonds1971] ve 1979 tarihli bir makale iki matroidin kesişimi üzerinedir [@edmonds1979]. Lawler 1975'te en büyük ve en ağır ortak bağımsız kümeler için algoritmalar verdi [@lawler1975]. Ağırlıkların bölünmesi Frank'ın 1981 tarihli makalesindendir [@frank1981].

@exr:mati-shannon alıştırmasındaki oyun Shannon'ın adını taşır. Lehman 1964'te onu kimin kazandığını belirledi ve bunu matroidler için yaptı [@lehman1964]. Lovász 1980'de matroid paritesini inceledi [@lovasz1980].

## Buradan nereye

Bu cildin Bölüm 9'u, @thm:mati-rank-axioms teoreminin üçüncü özelliğini taşıyan bütün fonksiyonları inceler. Rank fonksiyonu bir durumdur ve iki matroid üzerine teorem, iki alt modüler fonksiyon üzerine bir teoreme dönüşür. Matroidlerin yapısı D13'ün bir konusudur. Örneğin hangi matroidlerin çizgelerden ya da verilen bir cisim üzerindeki vektörlerden geldiğini sorar.

## Başka kitaplar

[@schrijver2003, Bölüm 39-42] matroidleri, kesişimlerini ve birleşimlerini kapsar; Bölüm 51 ağaçlarla ve ormanlarla paketleme ve örtme üzerinedir. [@kortevygen2018, Bölüm 13] aynı sonuçları daha kısa bir biçimde, algoritmalarla birlikte içerir. Matroidlerin kendileri üzerine standart kitap [@oxley2011] kitabıdır. Bölüm 1-3'ü rankı, devreleri, dualiteyi ve minörleri kapsar; Bölüm 11'inde kesişim ve birleşim teoremleri vardır.

Mathlib'de sonlu ve sonsuz kümeler üzerindeki matroidler `Matroid` olarak vardır [@mathlib2026]. Tabanların değiştirilmesi `Matroid.IsBase.exchange`, bir kümenin rankı `Matroid.eRk`, @lem:mati-unique-circuit lemmasının devresi `Matroid.fundCircuit`, dualler ve daraltmalar da `Matroid.dual` ve `Matroid.contract` olarak vardır. Bulabildiğimiz kadarıyla matroidlerin kesişimi ve birleşimi üzerine teoremler yoktur.
