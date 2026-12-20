---
title: Notlar
source: content/D3-graph-theory/06-edge-coloring/notes.md
source_hash: "0f60ec22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

P. G. Tait, 1880'de kübik çizgelerin ayrıt boyamalarını dört renk problemiyle ilişkilendirdi [@tait1880]. J. Petersen, 1898'de kendi çizgesini, köprüsü olmayan ve 1-faktörizasyonu bulunmayan bir kübik çizge olarak verdi [@petersen1898]. D. Kőnig, 1916'da iki parçalı çizgeler için ayrıt boyama teoremini, düzenli iki parçalı çizgeler yoluyla ispatladı [@konig1916]. C. E. Shannon, 1949'da çoklu çizgeler için kendi sınırını, kabloların boyanması için ispatladı [@shannon1949].

V. G. Vizing, 1964'te iki sınırını da ispatladı [@vizing1964]. Yelpazelerle yapılan ispatın $O(mn)$ çalışma süresine sahip bir algoritma olarak verilmesi, 1992'de J. Misra ve D. Gries'e aittir [@misra1992]. I. Holyer, 1981'de iki sınıf arasındaki karar probleminin, kübik çizgeler için bile NP-tam olduğunu ispatladı [@holyer1981]. R. Isaacs, 1975'te snarkların ilk sonsuz ailelerini kurdu [@isaacs1975]. K. Appel ve W. Haken, 1977'de dört renk teoremini ispatladı [@appel1977]. N. Robertson, D. Sanders, P. Seymour ve R. Thomas ise 1997'de daha kısa bir ispat verdi [@robertson1997]. İki ispat da bilgisayar kullanır.

## Buradan nereye

Bölüm 7, her ayrıta kendi renk listesini verir ve Galvin teoremini ispatlar. Bu teorem, Kőnig teoremini listelere genişletir. Bölüm 12, dört renk teoremine ve düzlem çizgelerinin Tait boyamalarına geri döner. D19 Tasarımlar ve Ayrışımlar, tam çizgelerin 1-faktörizasyonlarını inceler. Bunlar, $K_{2n}$ çizgesinin $2n - 1$ renkle yapılan ayrıt boyamalarıdır.

## Başka kitaplar

[@west2001, Kısım 7.1], ayrıt çizgelerini, Kőnig teoremini, Vizing teoremini ve Shannon sınırını birçok alıştırmayla ele alır. [@diestel2017, Kısım 5.3], Kőnig ve Vizing teoremlerini kısa biçimde ispatlar. [@bondy2008, Bölüm 17], ayrıt boyamalarını işler ve Vizing teoremini yelpazelerle ispatlar.
