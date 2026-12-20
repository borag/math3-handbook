---
title: "Yükseklikler ve uzaklıklar"
source: content/S19-trigonometry/03-heights-distances/index.md
source_hash: "be18e364"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir nehrin karşı kıyısında bir kule duruyor (@fig:hgt-opening). Nehri geçemezsiniz ve kuleye tırmanamazsınız. Yüksekliğini bulabilir misiniz? Şerit metre yetişmez. Ama bulunduğunuz yerden açıları ölçebilirsiniz ve kendi kıyınız boyunca uzaklıkları ölçebilirsiniz. Sinüs, kosinüs ve tanjant ile bu ölçümler kulenin yüksekliğini ve nehrin genişliğini verir.

::: figure fig:hgt-opening {fig=s19-hgt-opening width=0.9}
Bir nehrin karşı kıyısında bir kule. Bu kıyıdaki $A$ noktasından kulenin tepesi, yerden $\alpha$ açısıyla yukarıda görülür. $h$ yüksekliği ve nehrin genişliği bilinmiyor.
:::

Bu, trigonometrinin en eski kullanımıdır. Haritacılar dağların yüksekliklerini ve nehirlerin genişliklerini bu yolla bulur, denizciler denizde konumlarını bulur ve gökbilimciler Dünya'nın büyüklüğünü bir dağın tepesinden ölçmüştür. Bu bölümde bütün problemler dik üçgenlere indirgenir ve bunları çözmeyi Bölüm 1'de öğrendiniz. Yeni beceriler şunlardır: sözle verilen bir problemden açık bir şekil çizmek, şekildeki dik üçgenleri bulmak ve hangi uzunlukları ve açıları ölçebileceğinize karar vermek.

::: note {for=teachers}
Kısım 1 yükselme açısını ve alçalma açısını tanımlar ve bunların bir açıölçer ile bir iplikle nasıl ölçüleceğini gösterir. Ayrıca $B$ noktasından $A$ noktasına yükselme açısının, $A$ noktasından $B$ noktasına alçalma açısına eşit olduğunu ispatlar. Kısım 2, ayağına ulaşamadığımız bir yüksekliği iki açıdan ve bir uzaklıktan bulur ve açılardaki hataların cevabı nasıl etkilediğini tartışır. Kısım 3 yön açılarını ve doğuya ve kuzeye yapılan bir yolculuğun parçalarını tanıtır. Kısım 4, farklı düzlemlerdeki dik üçgenlerle uzayda problemler çözer ve Dünya'nın büyüklüğüyle biter. Bölümün tamamı yalnızca dar açılarla çalışır. Bölüm 4'teki sinüs teoremi, bu problemlerin çoğuna ikinci bir çözüm verir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. sözle verilen bir problemden bir şekil çizmek, dik açıları işaretlemek ve şekildeki dik üçgenleri bulmak;
2. yükselme açılarını ve alçalma açılarını kullanmak ve bunları basit bir araçla ölçmek;
3. ayağına ulaşamadığınız bir yüksekliği iki açıdan ve bir uzaklıktan bulmak;
4. yönleri tarif etmek için yön açılarını kullanmak ve iki parçalı bir yolculuğun sonundaki uzaklığı ve yön açısını bulmak;
5. iki düzlemdeki dik üçgenlerle uzayda problemler çözmek.

## Başlamadan önce

Bölüm 1'den üç oranı (@def:rtt-trig) ve dik üçgenlerin çözümünü (@sec:rtt-solve) bilmeniz gerekir. Bölüm 2'den özel açıların tam değerlerini (@prop:spa-values) bilmeniz gerekir. S16'dan paralel doğrularda iç ters açıları (@thm:pll-parallel-alternate), Pisagor bağıntısını (@thm:pyt-similar) ve bir çembere çizilen teğetin yarıçapa dik olduğunu (@thm:cir-tangent-radius) bilmeniz gerekir. Derece kipinde bir hesap makinesine ihtiyacınız var.
