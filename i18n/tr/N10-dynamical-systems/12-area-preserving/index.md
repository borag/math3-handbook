---
title: Hamilton sistemleri ve alan koruyan dönüşümler
source: content/N10-dynamical-systems/12-area-preserving/index.md
source_hash: "f0975802"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürtünmesiz dönen ve her tam sayı anında bir tekme alan bir rotor, hareketi düzenli olmayan en basit mekanik sistemdir. $\theta$ rotorun açısı ve $r$ bir tekmeden sonraki hızı ise, bir periyot $(\theta, r)$ noktasını $(\theta + r + K \sin\theta, \ r + K \sin\theta)$ noktasına götürür. Burada $K$ tekmelerin şiddetini ölçer. @fig:apm-opening, bu dönüşümün yörüngelerini $K = 0.97$ için gösteriyor.

::: figure fig:apm-opening {fig=n10-apm-opening panels=1 width=1.0}
$(\theta, r) \mapsto (\theta + r + K\sin\theta, \ r + K\sin\theta)$ dönüşümü, $K = 0.97$ için $[0, 2\pi)^2$ karesinde, iki koordinat da $2\pi$ modülüne göre alınarak. $\theta = 0$ ve $\theta = \pi$ doğruları üzerinden başlatılan, her biri $800$ adımlık $30$ yörüngeden düzenli kalan $18$ tanesi koyu renklidir. Bunlar $(\pi, 0)$ çevresinde kapalı halkalar, ada zincirleri ve kareyi boydan boya geçen birkaç eğri oluşturur. Açık renkli hücreler, $(0.001, 0.001)$ noktasından başlayan $10^5$ adımlık tek bir yörüngenin uğradığı yerlerdir. Vurgulu eğri, $\theta = \pi$ noktasından geçen $377/610$ tipinde bir periyodik yörüngedir. Bu yörünge, dönüşümün noktaları tam turun $(\sqrt5 - 1)/2$ katı kadar döndürdüğü bir eğriye yakındır.
:::

Resimde üç tür yörünge var. Bazıları karenin çevresini bir kez dolanan kapalı eğrileri doldurur ve dönüşüm noktaları bu eğriler boyunca bir çember dönmesi gibi hareket ettirir. Bazıları ada zincirlerindeki küçük halkaları doldurur. Geri kalanlar, hiçbir eğrinin kendilerini tutmadığı bir denizde dolaşır. Başlangıç noktalarından oluşan hiçbir daire bir sabit noktaya çekilmez, çünkü dönüşüm alanı korur. Sürtünmesiz bir mekanik sistemden gelen her dönüşüm de böyledir. Bu bölüm, bu tür dönüşümlerin alanı neden koruduğunu, bunun neyi yasakladığını ve neye izin verdiğini açıklar.

Bölüm, simplektik matrisleri ve tekrarlamayı ele aldıktan sonra burulma dönüşümlerini ve değişmez çemberlerini, ardından bilardoları işler ve sonunda kaotik denize döner.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Hamilton sisteminin zaman dönüşümlerinin ve Poincaré dönüşümlerinin alanı neden koruduğunu açıklamak ve bunu iki serbestlik dereceli bir sistemin kesiti için ispatlamak;
- bir matrisi simplektik koşul için test etmek, özdeğerlerini eşlemek ve alan koruyan bir dönüşümün sabit noktasını izine göre sınıflandırmak;
- Poincaré tekrarlama teoremini Jordan içeriğiyle ispatlamak ve alan koruyan bir dönüşümün çeken sabit noktası olmadığını çıkarmak;
- bir burulma dönüşümünü üreteç fonksiyonla yazmak, periyodik yörüngelerini bir toplamın kritik noktaları olarak bulmak ve Greene rezidüsünü hesaplamak;
- Poincaré-Birkhoff teoremini ve Kolmogorov, Arnold ve Moser teoremini Diofant koşuluyla ifade etmek;
- dışbükey bir masanın bilardo dönüşümünü hesaplamak, alanı koruduğunu ispatlamak, periyodu $2$ olan yörüngelerini bulmak ve elipsin kostiklerini bulmak.

## Ön koşullar

N4, Bölüm 4 Liouville formülünü ve hacmi koruyan akışları (@thm:dep-liouville, @prop:dep-volume), N4, Bölüm 10 ise Hamilton sistemlerini (@def:lyap-hamiltonian) verir. N2, Bölüm 10 ve 11 Jordan içeriğini ve değişken değiştirmeyi (@def:jordan-measurable, @prop:volume-additive, @thm:change-of-variables) verir. A2, Bölüm 10 alterne formları ve simplektik tabanları (@thm:form-symplectic-basis) verir. Bu ciltten Poincaré dönüşümlerini (@thm:orb-poincare-map), hiperbolik sabit noktaları (@def:hgr-hyperbolic-fixed-point), homoklinik noktaları ve Melnikov teoremini (@def:stm-homoclinic-point, @thm:stm-melnikov), dönme sayılarını (@def:rotn-rotation-number) ve Smale ile Birkhoff at nalını (@thm:hors-smale-birkhoff) bilmeniz gerekir.
