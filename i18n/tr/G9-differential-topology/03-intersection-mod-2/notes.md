---
title: Notlar
source: content/G9-differential-topology/03-intersection-mod-2/notes.md
source_hash: "664e604c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Brouwer, manifoldlar arasındaki sürekli bir dönüşümün derecesini tanımladı [@brouwer1911] ve bunu kendi sabit nokta teoremi için kullandı. Dereceyi ayrıca $\mathbb{R}^n$'nin bir küre ile ayrılması için [@brouwer1911c] ve açık kümelerin değişmezliği için [@brouwer1912] kullandı. Lefschetz, bir manifold üzerindeki çevrimlerin kesişimini 1926'da tanımladı [@lefschetz1926]. Borsuk, @cor:mint-common-zero sonucunu 1933'te ispatladı [@borsuk1933] ve bunu Ulam'ın sanı olarak öne sürdüğünü yazdı. Aynı makale, @exr:mint-lusternik alıştırmasındaki kapalı kümeler teoremini de içerir. Bu teorem sık sık Lusternik ve Schnirelmann'ın adlarını taşır. Samelson'un notu [@samelson1969], $\mathbb{R}^n$'nin kapalı bir alt küme olan bir hiperyüzeyinin yönlendirilebilir olduğunu iki sayfada gösterir. Bu, @thm:mint-separation teoreminin bir durumudur.

## Buradan nereye

Bölüm 4, manifoldlar yönlendirilmişse her kesişme noktasına bir işaret verir. O zaman sayı bir tam sayıdır ve köşegen için yalnızca Euler karakteristiğinin paritesi değil, Euler karakteristiğinin kendisidir. Bölüm 9, ters işaretli iki kesişme noktasının altmanifoldun kendisini hareket ettirerek ne zaman kaldırılabileceğini sorar.

G5, Borsuk ve Ulam'ın teoremini @sec:cup-borsuk-ulam kısmında kup çarpımından ispatlar. Kup çarpımı aynı zamanda @def:mint-intersection-number tanımının cebirsel biçimidir: kapalı altmanifoldlar için bu sayı, Poincaré dual sınıflarının mod $2$ bir çarpımıdır. $\mathbb{C}$ üzerinde Bézout teoremi, noktaların kesin sayısını katlılıklarıyla birlikte verir. G7 bunu düzlem eğrileri için ispatlar (@thm:bzt-bezout).

Mathlib [@mathlib2026], @exr:mint-lean-parity alıştırmasındaki, bir çizgedeki tek dereceler hakkındaki lemmayı içerir. Ama transversalliği, pürüzsüz bir dönüşümün derecesini ve Borsuk ve Ulam'ın teoremini içermez.

## Başka kitaplar

Guillemin ve Pollack [@guillemin1974, Bölüm 2] aynı konuyu $\mathbb{R}^K$'nin altmanifoldları için, birçok alıştırmayla ele alır. Milnor [@milnor1965, Kısım 4] mod $2$ dereceyi birkaç sayfada verir. Bredon [@bredon1993, Bölüm II] pürüzsüz manifoldları homolojiden önce işler ve ikisini daha sonra birleştirir. Matoušek [@matousek2003], Borsuk ve Ulam'ın teoreminin kombinatorikte ve geometride neler yaptığını gösterir.
