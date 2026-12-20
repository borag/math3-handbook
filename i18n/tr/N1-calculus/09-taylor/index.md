---
title: Taylor teoremi
source: content/N1-calculus/09-taylor/index.md
source_hash: "2562e724"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hesap makinesi $\sqrt{1.1}$ ya da $\sin 0.5$ değerini vermek zorundadır, ama donanımı yalnızca toplama ve çarpma yapabilir. Bu yüzden fonksiyonun yerine, bir noktanın yakınında ona yakın olan bir polinom kullanır ve hata için bir sınıra ihtiyaç duyar. Bölüm 7'deki teğet doğru, 1. dereceden böyle bir polinomdur. Bu bölüm, fonksiyonla ve onun ilk $n$ türeviyle o noktada aynı değerleri alan, daha yüksek dereceli polinomları ele alır. @fig:tay-polys-exp üstel fonksiyon için bu polinomları gösteriyor: derece büyüdükçe polinomlar grafiği daha geniş bir aralıkta izler.

::: figure fig:tay-polys-exp {fig=n1-taylor-polys-exp width=0.8}
$\exp$ fonksiyonunun $[-3, 2.5]$ üzerindeki grafiği mürekkeple, 0 noktasındaki Taylor polinomları $T_1, \dots, T_5$ renkle çizilmiştir. 0'ın yakınında hepsi $\exp$ fonksiyonuna yakındır. Daha yüksek dereceli polinomlar daha uzun bir aralıkta yakın kalır.
:::

Taylor teoremi, polinomun fonksiyondan ne kadar uzak olduğunu söyler. Hata, polinomun bir sonraki teriminin biçimindedir; yalnızca türev, arada bulunan bilinmeyen bir noktada alınır. Bu sınır, birkaç terimle $e$ sayısını çok sayıda ondalık basamağa kadar hesaplar ve maksimum ile minimum için ikinci türev testini verir. Bölüm sonra, bir noktanın yakınında hatanın büyüklüğünü anlatmak için $o$ ve $O$ gösterimini tanıtır ve Taylor polinomlarıyla hiç verilmeyen pürüzsüz bir fonksiyonla sona erer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun bir noktadaki Taylor polinomunu türevlerden ya da bilinen polinomlardan hesaplamak;
- Taylor teoremini Lagrange ve Cauchy kalanıyla ifade etmek ve ispatlamak, bir yaklaşımın hatasını sınırlamak;
- ikinci türevle ve daha yüksek mertebeden türevlerle bir kritik noktanın yerel maksimum mu yoksa yerel minimum mu olduğuna karar vermek;
- bir noktanın yakınında $o$ ve $O$ ile hesap yapmak ve limitler için kalanın Peano biçimini kullanmak;
- pürüzsüz bir fonksiyonun neden Taylor serisinin toplamı olmak zorunda olmadığını açıklamak.

## Ön koşullar

Bölüm 7'deki yüksek mertebeden türevlere (@def:higher-derivative ve @def:class-ck), doğrusal yaklaşıma (@prop:linear-approximation) ve Bölüm 8'den ortalama değer teoremine (@thm:mean-value), Cauchy biçimine (@thm:cauchy-mean-value) ve türevin işaretine (@prop:derivative-sign-monotone) ihtiyacınız var. Euler sayısı $e$, Bölüm 3'te tanımlanmıştır (@def:euler-number). Örneklerde, Bölüm 16'nın ispatladığı ve @sec:tay-polynomial içinde sıralanan olgularla birlikte $\exp$, $\sin$ ve $\cos$ fonksiyonları kullanılır.
