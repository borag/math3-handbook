---
title: "Sınır değer problemleri ve Green fonksiyonları"
source: content/N4-ordinary-differential-equations/07-boundary-value/index.md
source_hash: "c2bb2da6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mermisinin nereden başladığını bilen ama açıyı bilmeyen bir topçu, hedefi vuran açıyı deneyerek bulur: ateş eder, merminin nereye düştüğüne bakar ve düzeltir. @fig:bvp-opening içindeki resim aynı işi bir diferansiyel denklem için yapıyor. Her eğri aynı noktadan farklı bir eğimle başlar ve eğimlerden ikisi hedef noktayı vurur. Problem, çözümün iki noktadaki değerini belirler ve iki çözümü vardır.

::: figure fig:bvp-opening {fig=n4-bvp-opening width=1.0}
$[0, 1]$ üzerinde $y(0) = 4$ ve $y(1) = 1$ ile $y'' = \frac32 y^2$ için atış. Her gri eğri, $y(0) = 4$ ve $y'(0) = m$ eğimli başlangıç değer probleminin çözümüdür. $m = -44$, $-40$ ve $-4$ eğimleri hedefin üstünde biter, $-30$, $-20$ ve $-12$ eğimleri hedefin altında biter. $m = -8$ eğimi $4/(1 + t)^2$ çözümünü (sürekli çizgi), $m = -35.86$ eğimi ise hedefe yükselmeden önce $-10.69$ değerine düşen ikinci bir çözümü (kesikli çizgi) verir.
:::

Bu bölüm, bir $[a, b]$ aralığının her ucunda bir koşul bulunan ikinci mertebeden denklemleri ele alır. Böyle problemler durağan durumlardan gelir: bir çubuktaki sıcaklık, yüklü bir telin ya da kablonun biçimi, titreşen bir telin modları. Bir başlangıç değer probleminden farklı olarak, böyle bir problemin hiç çözümü olmayabilir, tek bir çözümü olabilir ya da çok sayıda çözümü olabilir ve cevap aralığın uzunluğuna bağlıdır.

Doğrusal denklemlerde, homojen problemin yalnızca sıfır çözümü varsa problemin her veri için tek bir çözümü vardır. O zaman çözüm, bir çekirdekle, yani Green fonksiyonuyla alınan bir integraldir. Bir maksimum ilkesi bu çekirdeğin işaretini verir, özdeğer problemi ise Fourier serilerine götürür. Doğrusal olmayan denklemlerde Green fonksiyonu bir sabit nokta problemi verir. Bölümü atış yöntemi ve sonlu farklar kapatır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki noktalı bir sınır değer problemini ve koşullarını yazmak, doğrusal bir problemin tek bir çözümü olup olmadığına $2 \times 2$ bir determinantla karar vermek;
- alternatifi ifade edip ispatlamak ve homojen problemin sıfırdan farklı bir çözümü olduğunda sağ taraf üzerindeki koşulu bulmak;
- iki çözümden Green fonksiyonunu kurmak, çözümü verdiğini ispatlamak ve öz-eşlenik biçimdeki bir denklem için simetrik olduğunu göstermek;
- maksimum ilkesini ispatlamak ve onu Green fonksiyonunun işaretini bulmak ve çözümleri karşılaştırmak için kullanmak;
- Dirichlet, Neumann ve periyodik koşullarla $y'' + \lambda y = 0$ denkleminin özdeğerlerini ve özfonksiyonlarını bulmak ve bir fonksiyonu özfonksiyonlarla açmak;
- $L(b - a)^2 < 8$ olduğunda $y'' = f(t, y)$ doğrusal olmayan probleminin tek bir çözümü olduğunu ispatlamak ve sınır değer problemlerini atışla ve bir hata sınırıyla birlikte sonlu farklarla çözmek.

## Ön koşullar

Bölüm 5'ten doğrusal denklemlerin global çözümlerine (@thm:lvar-global), Wronskiyene (@def:lvar-wronskian) ve @eq:lvar-green çekirdeğiyle birlikte sabitlerin değişimine ihtiyacınız var. Bölüm 3'ten başlangıç değer problemleri için teklik teoremine (@thm:exu-picard-lindelof), Bölüm 4'ten bir çözümün başlangıç değerine göre türevine (@thm:dep-differentiable), Bölüm 1'den Runge-Kutta yöntemine (@alg:foe-rk4) ihtiyacınız var. N3'ten Banach sabit nokta teoremine (@thm:cmap-banach) ve kompakt integral operatörlerine (@thm:asc-integral-operator) ihtiyacınız var. A1 ve A2'den özdeğerlere, iç çarpımlara ve Gauss yok etmesine ihtiyacınız var.
