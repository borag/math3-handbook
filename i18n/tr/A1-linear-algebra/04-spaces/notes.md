---
title: Notlar
source: content/A1-linear-algebra/04-spaces/notes.md
source_hash: "34cde006"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hermann Grassmann 1840'larda soyut büyüklüklerin toplamları ve katlarıyla çalıştı ama kitapları zor okunuyordu ve az okuyucu buldu. Giuseppe Peano onları okudu ve 1888'de doğrusal sistem adını verdiği yapı için ilk aksiyom listesini verdi [@peano2000]. Doğrusal sistem, toplamayla ve gerçek sayılarla çarpmayla birlikte verilen ve @def:vector-space içindeki kurallara uyan bir kümedir. Örnek olarak bir küme üzerindeki fonksiyonları ve polinomları verdi, tıpkı @sec:examples kısmında yaptığımız gibi. Peano'nun aksiyomlarını onlarca yıl az sayıda matematikçi kullandı. Salvatore Pincherle bunları 1900 dolaylarında fonksiyon uzayları için kullandı, Hermann Weyl 1918'de ve Stefan Banach 1922'de bunları standart dilin bir parçası yaptı. Gregory Moore, Peano'dan ders kitaplarındaki tanıma uzanan bu yavaş yolun izini sürer [@moore1995].

Gerçek sayılardan başka cisimler on dokuzuncu yüzyılda cebirden ve sayılar kuramından geldi. Sonlu $\mathbb{F}_2$ cismi ise bilgisayarla birlikte mühendisliğe girdi. 1950'de Bell Laboratuvarları'nda Richard Hamming, hafta sonları her hatada çalışmasını durduran bir röle bilgisayarından bıkmıştı. @sec:other-fields kısmındaki kodu tasarladı. Denetim bitleri 1, 2 ve 4. yerlerdedir, böylece sendrom hatanın yerini ikilik tabanda yazar [@hamming1950]. Bu türden kodlar bugün de bilgisayarların belleğini korur.

## Buradan nereye

Bölüm 5, bir germe listesi için bir alt uzayın kaç vektöre ihtiyaç duyduğunu sorar. Cevap olan boyut, bu bölümdeki alt uzayların büyüklüklerini verir: bir doğrunun boyutu 1'dir, $A$ matrisinin sıfır uzayının boyutu $n - \operatorname{rank} A$'dır ve $\dim(U + W) = \dim U + \dim W - \dim(U \cap W)$ olur. Bölüm 6, bir matrisin sütun uzayını ve sıfır uzayını, herhangi iki vektör uzayı arasındaki bir doğrusal dönüşümün görüntüsüne ve çekirdeğine dönüştürür. Bölüm 10, bu bölümün aksiyomlarının bilerek dışarıda bıraktığı uzunlukları ve açıları vektör uzayına ekler. $\mathbb{C}$ üzerindeki vektör uzayları, Bölüm 8'in özdeğerleriyle birlikte geri gelir. A2, bölüm uzaylarıyla, dual uzaylarla ve sonsuz tabanlarla birlikte herhangi bir cisim üzerindeki vektör uzaylarını işler.

## Başka kitaplar

[@axler2024, Bölüm 1], vektör uzaylarını $\mathbb{R}$ ve $\mathbb{C}$ üzerinde aynı anda tanımlar ve çok sayıda alt uzayın toplamlarını ve direkt toplamlarını özenle işler. [@hefferon2020, Bölüm İki], uzaylardan ve alt uzaylardan birçok örnek verir ve doğrusal yineleme bağıntıları üzerine bir konuda @exr:fibonacci-space içindeki dizilere geri döner. [@strang2023, Bölüm 3], $\mathbb{R}^n$ içinde kalır ve konunun merkezi olarak sütun uzayını ve sıfır uzayını öne alır. [@roman2008, Bölüm 1], genel kuramı isteyen okuyucu için en baştan herhangi bir cisim üzerinde çalışır.
