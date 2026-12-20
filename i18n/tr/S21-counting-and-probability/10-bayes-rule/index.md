---
title: "Bayes kuralı ve tıbbi test"
source: content/S21-counting-and-probability/10-bayes-rule/index.md
source_hash: "16ceca97"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir hastalık 100 kişiden 1'ini etkiliyor. Bu hastalık için yapılan bir test, hastalığı olan kişilerin $\%90$'ını buluyor ve hastalığı olmayan kişilerin $\%5$'i için yanlış alarm veriyor. Testiniz pozitif çıktı. Hasta olma olasılığınız nedir? $\%90$ cevabı doğal görünür. Gerçek cevap yaklaşık $\%15$'tir.

::: figure fig:bay-opening {fig=s21-bay-opening width=0.9}
Test edilen 10 000 kişi arasındaki 585 pozitif sonuç. Bunların yalnızca 90'ı hastalığı olan kişilerden gelir. Diğer 495'i sağlıklı kişilerden gelir.
:::

@fig:bay-opening bunun nedenini gösterir. 10 000 kişilik bir grupta 100 kişi hastadır ve test bunların 90'ını bulur. Ama 9900 kişi sağlıklıdır ve bunların $\%5$'i 495 kişi eder. Yani sağlıklı kişiler, hasta kişilerden beş kattan fazla pozitif sonuç verir. Bu bölüm sayımı kesin hâle getirir, onu bir formüle, yani Bayes kuralına dönüştürür ve kuralı kanıttan öğrenmek için kullanır.

::: note {for=teachers}
@sec:bay-test, herhangi bir formülden önce, 10 000 kişilik bir tabloyla ve doğal sayılarla bütün hesabı yapar. Öğrenciler bir kişi sayımını, iki koşullu olasılığın oranından daha kolay izleyebilir ve sayım, temel oranın rolünü gösterir. @sec:bay-rule sayımı Bayes kuralı olarak yazar ve cevabın temel orana nasıl bağlı olduğunu gösterir. @sec:bay-causes, üç kapı problemiyle birlikte birkaç nedeni ele alır. @sec:bay-update kuralı ikinci bir test için yineler ve bahis oranını tanıtır. Sık yapılan hata, @pit:cnd-prosecutor kutusundaki gibi $P(\text{pozitif} \mid \text{hasta})$ ile $P(\text{hasta} \mid \text{pozitif})$ değerlerini karıştırmaktır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir testi duyarlılığı ve özgüllüğüyle, bir grubu da temel oranıyla tanımlamak;
2. bir test için 10 000 kişilik bir tabloyu doldurmak ve sonuç bilindiğinde hastalığın olasılığını tablodan okumak;
3. Bayes kuralını ifade etmek ve ispatlamak, kuralı iki ya da daha çok nedenle kullanmak;
4. nadir bir hastalık için pozitif bir sonucun neden çoğu zaman yanlış pozitif olduğunu açıklamak;
5. her yeni sonuçtan sonra bir olasılığı güncellemek ve aynısını bahis oranıyla yapmak.

## Başlamadan önce

Bölüm 8'den [[conditional-probability-school|koşullu olasılığı]], [[multiplication-rule-probability|çarpma kuralını]], [[total-probability-school|toplam olasılık]] kuralını (@thm:cnd-total) ve @thm:cnd-swap teoremindeki yer değiştirmeyi bilmeniz gerekir. Bölüm 9'dan [[independent-events-school|bağımsız]] olayları bilmeniz gerekir.
