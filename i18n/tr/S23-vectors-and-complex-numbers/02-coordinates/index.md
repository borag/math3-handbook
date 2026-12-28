---
title: Koordinatlarla vektörler
source: content/S23-vectors-and-complex-numbers/02-coordinates/index.md
source_hash: "d1cb3d2a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir robot, bir deponun zemininde kutuları taşıyor. Zeminde birbirinden bir metre uzaklıkta çizgilerden oluşan bir ızgara var ve robot emirlerini iki sayı olarak okuyor. “4, 3” emri şu anlama gelir: satırlar boyunca 4 m, sütunlar boyunca 3 m gidilecek. @fig:coord-opening içindeki resim böyle iki emri gösteriyor. Robot ilk emri $P$ park yerinden, ikinci emri ise durduğu yerden yapıyor.

::: figure fig:coord-opening {fig=s23-coord-opening width=0.7}
Robot önce $(4, 3)$ emrini, sonra $(2, -2)$ emrini yapar. $R$ noktasında durur. Tek başına $(6, 1)$ emri onu $P$ noktasından $R$ noktasına tek seferde götürür.
:::

İki emir birer vektördür ve robot onları toplar. Paralelkenar çizmez. İlk sayıları toplar, $4 + 2 = 6$, ikinci sayıları toplar, $3 + (-2) = 1$. Bölüm 1'de okları resimlerle topladık. Bu bölümde her vektör bir sayı çiftine dönüşür ve resimler, bir hesap makinesinin ya da bir robotun yapabileceği hesaplara dönüşür.

Fikir eskidir. René Descartes ve Pierre de Fermat 1630'larda düzlemin noktalarını sayı çiftleriyle adlandırdılar. Burada aynısını düzlemin hareketleri için yapıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir vektörü bileşenleriyle yazmak, vektörleri bileşenleriyle toplamak ve sayılarla çarpmak;
2. iki noktanın koordinatlarından bir noktadan diğerine giden vektörü bulmak;
3. bir vektörün uzunluğunu ve iki nokta arasındaki uzaklığı hesaplamak;
4. bir doğru parçasını verilen bir oranda bölen noktayı ve bir üçgenin ağırlık merkezini bulmak;
5. ikisi de bir sayı çifti olarak yazıldığında bir noktayı bir vektörden ayırt etmek.

## Başlamadan önce

Bölüm 1'i bilmeniz gerekir: vektörlerin toplamları ve katları ile @thm:two-directions teoremi. Önceki ciltlerden düzlemdeki noktaların koordinatlarını, Pisagor bağıntısını ve bir dik üçgendeki bir açının sinüsünü ve kosinüsünü bilmeniz gerekir.

::: note {for=teachers}
Bu bölüm, Bölüm 1'deki geometriyi hesaba dönüştürür. Bileşenler için her kural Bölüm 1'deki bir kuraldan ispatlanır, böylece okur hesabın neden doğru olduğunu görür. En sık görülen güçlük, $(3, 4)$ çiftinin hem bir noktayı hem de bir vektörü adlandırabilmesidir. @pit:coord-point-or-vector ve @exr:coord-point-or-vector bunun üzerinde çalışır ve yer vektörü bağlantıyı kesinleştirir. İkinci bir güçlük, bölen nokta formülündeki ağırlıkların sırasıdır (@pit:coord-ratio-order). Kısım 1 ve 2'nin her biri bir derse sığar. Sınıf kenarortaylar ve paralelkenar üzerine alıştırmaları yaparsa Kısım 4 iki ders sürebilir.
:::
