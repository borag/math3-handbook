---
title: Polinom yöntemi ve cap kümesi problemi
source: content/D7-extremal-combinatorics/09-polynomial-method/index.md
source_hash: "73bb34f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir destede 81 kart var. Her kart üç şekilden birini, üç renkten birinde, üç dolgudan biriyle, bir, iki ya da üç kez gösterir. Bütün bileşimler birer kez bulunur. Üç kart, dört özelliğin her birinde ya hepsi eşit ya da hepsi farklıysa bir doğru oluşturur. Aralarında bir doğru olmadan masada kaç kart durabilir?

@fig:capm-opening kartları noktalar olarak ve doğru içermeyen 20 kartlık bir seçimi gösterir. 21 kartta her zaman bir doğru vardır. Daha çok özellik için kesin cevap yalnızca altı özelliğe kadar bilinmektedir.

::: figure fig:capm-opening {fig=d7-capm-opening width=1}
Koordinatları 3 modülünde $0, 1, 2$ olan 81 nokta $(x_1, x_2, x_3, x_4)$. Kareyi $x_1$ ve $x_2$, karedeki yeri ise $x_3$ (sağa doğru) ve $x_4$ (yukarı doğru) belirler. Her eksende sıra $2, 0, 1$ biçimindedir. 20 büyük nokta, $x_1^2 + x_2^2 + x_3^2 = x_4^2$ denkleminin orijin dışındaki çözümleridir. Bunların hiçbir üçü bir doğru oluşturmaz.
:::

$n$ özellik için $3^n$ kart vardır. Uzun yıllar boyunca hiç kimse, doğru içermeyen bir kümede en çok $2.99^n$ kart olduğunu gösteremedi. Mayıs 2016'da birkaç gün arayla iki ispat geldi; ikisi de kısaydı ve ikisi de polinomlarla yapılmıştı. Bu ispatlar, E. Croot, V. Lev ve P. Pach'ın aynı ayın daha önceki günlerinde herkese duyurduğu bir fikri kullanır. Sınır $2.7552^n$'dir.

Bu bölüm, polinomları kullanmanın bu yolunu öğretir. Sonlu kümeler üzerine bir soruyu düşük dereceli bir polinom üzerine bir önermeye çeviririz, sonra da polinomun tek terimlilerini sayarız. Yöntem, hiperdüzlemler, çizgeler ve ayçiçekleri üzerine olguların da kısa ispatlarını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Kombinatorik Nullstellensatz'ı iki koşuluyla birlikte ifade etmek ve onu bir koşullar sisteminin bir çözümü olduğunu göstermek için kullanmak;
- ortalama derecesi 4'ten büyük ve en büyük derecesi 5 olan bir çizgede, 3 modülünde denklemlerle 3-düzenli bir alt çizge bulmak;
- üç değişkenli bir fonksiyonu dilimlerin toplamı olarak yazmak ve köşegen bir fonksiyonun dilim rankını hesaplamak;
- $\mathbb{F}_3^n$ içinde doğru içermeyen bir kümenin en çok $2.7552^n$ noktası olduğunu ve $[n]$'nin alt kümelerinden oluşan, üç taç yapraklı bir ayçiçeği içermeyen bir ailenin en çok $(1.89 + o(1))^n$ üyesi olduğunu ispatlamak;
- küçük kümelerden doğru içermeyen büyük kümeler kurmak ve hangi büyüme oranlarının ispatlandığını, hangilerinin yalnızca iddia edildiğini söylemek;
- 1, 2 ve 3 boyutlarındaki en büyük kümeleri bir programla bulmak ve 9 değerini elle ispatlamak.

## Ön koşullar

Bir $p$ asalı modülünde tam sayıların [[field|cismi]] olan $\mathbb{F}_p$ üzerinde doğrusal cebire (@sec:other-fields) ihtiyacınız var: alt uzaylar, boyut ve [[rank-of-matrix|rank]]. Çok değişkenli polinomlara da ihtiyacınız var. @sec:capm-sunflowers kısmı [[sunflower|ayçiçeği]] tanımını (@def:kkc-sunflower) kullanır ve @sec:sunf-cube kısmının açık bıraktığı bir boşluğu kapatır. Bölüm 8'den hiçbir şey gerekmez; oysa her iki bölüm de kombinatoriği doğrusal cebire dönüştürür.

$p$ harfi bir asaldır, $F$ ise bir cisimdir. $n$ harfi, $\mathbb{F}_p^n$ uzayının boyutu ya da $[n]$ temel kümesinin büyüklüğüdür. $\log$ fonksiyonu doğal logaritmadır.
