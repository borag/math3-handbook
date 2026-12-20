---
title: Notlar
source: content/S23-vectors-and-complex-numbers/04-lines/notes.md
source_hash: "e89bcdd5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

$x$ ve $y$ cinsinden birinci dereceden bir denklemin bir doğruyu betimlediği, koordinat geometrisinin ilk sonuçlarından biriydi. Pierre de Fermat bunu 1636 dolaylarında yazdığı kısa bir eserde ispatladı ve René Descartes 1637'de *Géométrie* adlı kitabını yayımladı [@stillwell2010, Bölüm 7]. İki kitap da noktaları sayılarla adlandırdı ama hiçbiri vektör kullanmadı. @prop:line-normal-equation önermesindeki gibi bir doğru, sayıları bir denklemi sağlayan noktaların kümesiydi.

$\mathbf{r} = \mathbf{a} + t\mathbf{d}$ vektör biçimi iki yüzyıl sonra, vektör hesabıyla birlikte geldi. Hermann Grassmann 1844 tarihli kitabında noktalarla ve yönlü doğru parçalarıyla hesap yaptı [@crowe1967]. Josiah Willard Gibbs, bizim yaptığımız gibi, iç çarpımı bir noktayla yazdı. *Elements of Vector Analysis* adlı eserini Yale'deki öğrencileri için 1881 ve 1884'te özel olarak bastırdı [@crowe1967]. Bu bölümdeki gösterim oradan fizik ve mühendislik ders kitaplarına geçti.

## Buradan nereye

Bölüm 5'te bir doğrunun vektör denklemi uzayda değişmeden çalışır: vektörlere üçüncü bir bileşen eklenir. $n_1 x + n_2 y = c$ denklemi uzayda doğru olarak kalmaz. Üçüncü bir terimle, $n_1 x + n_2 y + n_3 z = c$ bir düzlemi betimler ve @thm:distance-point-line teoreminin ispatı, bir noktanın bir düzleme uzaklığını verir.

Fizikte $\mathbf{r} = \mathbf{a} + t\mathbf{d}$, gemide olduğu gibi, $\mathbf{d}$ sabit hızıyla bir harekettir. Analizde $\mathbf{r}(t)$ konumu $t$'ye başka biçimlerde bağlı olabilir ve nokta bu durumda bir eğri üzerinde hareket eder. Bilgisayar grafiği, gözden $t \ge 0$ olmak üzere $\mathbf{a} + t\mathbf{d}$ doğruları boyunca ışık ışınları gönderir ve her ışının bir nesneyle ilk nerede karşılaştığını bulur. A1 Doğrusal Cebir'de orijinden geçen doğrular ve düzlemler alt uzayların ilk örnekleri olur, dikme ayağı da bir alt uzay üzerine izdüşüm olur.

## Başka kitaplar

Gelfand, Glagoleva ve Kirillov [@gelfand1990], düzlemdeki ve uzaydaki koordinatları okul öğrencilerine birçok problemle öğretir. Strang ve Herman [@strang2016, Kısım 2.5], doğruları ve düzlemleri hem düzlemde hem uzayda vektör biçiminde ele alır. Rusczyk'in kitabı [@rusczyk2009], matematik yarışmaları düzeyinde doğrular ve vektörler üzerine problemler içerir. Coxeter ve Greitzer [@coxeter1967], bir üçgenin doğrularına ilişkin bilgileri koordinatsız ispatlar. @exr:bisectors-meet alıştırması bunlardan birini vektörlerle ispatlar.
