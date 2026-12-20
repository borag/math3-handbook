---
title: Notlar
source: content/S23-vectors-and-complex-numbers/05-space/notes.md
source_hash: "e7c12920"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Birçok kitap üç eksen için $\mathbf{e}_1$, $\mathbf{e}_2$ ve $\mathbf{e}_3$ yerine $\mathbf{i}$, $\mathbf{j}$ ve $\mathbf{k}$ harflerini kullanır. Bu harfler William Rowan Hamilton'ın kuaterniyonlarından gelir. Hamilton kuaterniyonların kurallarını 16 Ekim 1843'te Dublin'de bir kanal boyunca yürürken buldu ve onları bir köprünün taşına kazıdı [@crowe1967]. Bir kuaterniyonun bir sayı kısmı ve $i$, $j$ ile $k$ boyunca üç bileşenden oluşan bir kısmı vardır. Hamilton ikinci kısma vektör adını verdi [@crowe1967].

İki kuaterniyon vektörünün çarpımının bir sayı kısmı ve bir vektör kısmı vardır. 1880'lerde Josiah Willard Gibbs ve Oliver Heaviside bu iki kısmı birbirinden ayırdı ve her birinden ayrı bir çarpım yaptı [@crowe1967]. Birincisi, işareti farkıyla, bu bölümdeki iç çarpımdır. İkincisi, A1 Doğrusal Cebir'deki vektörel çarpımdır. 1890'ların dergilerinde kuaterniyon yanlıları ile vektör yanlıları arasında uzun bir tartışma yaşandı ve vektörler kazandı [@crowe1967].

Düzlemde koordinatlar önce geldi: 1630'larda Fermat ve Descartes ile [@stillwell2010, Bölüm 7]. Uzayda iki sayıdan üç sayıya geçmek kolaydır ama çizimler zorlaşır. Bu bölümün kutular çizmesinin nedeni budur.

## Buradan nereye

A1 Doğrusal Cebir vektörel çarpımı ekler. Vektörel çarpım, üç noktadan geçen bir düzlemin normal vektörünü tek adımda verir. A1 ayrıca üç düzlemin nerede kesiştiğini sorar. Bu, üç bilinmeyenli üç denklemden oluşan bir sistemdir ve @thm:space-two-lines teoremindeki durumlar oraya yeni bir biçimde döner.

Bu bölümün formüllerinden hiçbiri tam olarak üç bileşene ihtiyaç duymaz. Dört sayıdan oluşan bir listenin uzunluğu $\sqrt{x_1^2 + x_2^2 + x_3^2 + x_4^2}$'dir ve iç çarpımı dört terimlidir. A1'de bu listeler $\mathbb{R}^4$ uzayını oluşturur. Doğrular, düzlemler ve uzaklıklar orada da işler, ama kimse onları çizemez. Fizik dördüncü koordinatı zaman için kullanır, bilgisayar grafikleri ise resimleri taşımak ve yansıtmak için kullanır.

## Başka kitaplar

Gelfand, Glagoleva ve Kirillov [@gelfand1990], bir doğru üzerindeki koordinatlardan düzleme, uzaya ve sonra dört boyuta geçer ve okul öğrencileri için problemler sunar. Strang ve Herman [@strang2016, Kısım 2.2 ve 2.5], uzaydaki vektörleri, doğruları ve düzlemleri çok sayıda çözülmüş örnekle işler. Hefferon [@hefferon2020, Bölüm Bir, Kısım II], doğrusal cebirin ilk adımı olarak uzaydaki doğruları ve düzlemleri vektörlerle anlatır.
