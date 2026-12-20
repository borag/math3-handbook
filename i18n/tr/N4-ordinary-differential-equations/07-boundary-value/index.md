---
title: "Sınır değer problemleri ve Green fonksiyonları"
source: content/N4-ordinary-differential-equations/07-boundary-value/index.md
source_hash: "459ac196"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir top sabit bir noktadan ateş eder ve verilen bir uzaklıktaki hedefi vurmalıdır. Topçu mermisinin nereden başladığını bilir ama açıyı bilmez. Açıyı deneyerek bulur: ateş eder, merminin nereye düştüğüne bakar ve düzeltir. @fig:bvp-opening içindeki resim aynı işi bir diferansiyel denklem için yapıyor. Her eğri aynı noktadan farklı bir eğimle başlar ve eğimlerden ikisi hedef noktayı vurur. Problem, çözümün bir noktadaki değerini ve eğimini değil, iki noktadaki değerini belirler ve iki çözümü vardır.

::: figure fig:bvp-opening {fig=n4-bvp-opening width=1.0}
$[0, 1]$ üzerinde $y(0) = 4$ ve $y(1) = 1$ ile $y'' = \frac32 y^2$ için atış. Her gri eğri, $y(0) = 4$ ve $y'(0) = m$ eğimli başlangıç değer probleminin çözümüdür. $m = -44$, $-40$ ve $-4$ eğimleri hedefin üstünde biter, $-30$, $-20$ ve $-12$ eğimleri hedefin altında biter. $m = -8$ eğimi $4/(1 + t)^2$ çözümünü (sürekli çizgi), $m = -35.86$ eğimi ise hedefe yükselmeden önce $-10.69$ değerine düşen ikinci bir çözümü (kesikli çizgi) verir.
:::

Bu bölüm, bir $[a, b]$ aralığının her ucunda bir koşul bulunan ikinci mertebeden denklemleri ele alır. Böyle problemler durağan durumlardan gelir: bir çubuktaki sıcaklık, yüklü bir telin ya da kablonun biçimi, titreşen bir telin modları. Bir başlangıç değer problemi için Bölüm 3 küçük bir aralıkta bir çözüm verdi, Bölüm 5 ise doğrusal denklemler için bütün aralıkta bir çözüm verdi. İki uçlu bir problem için bu önermelerin hiçbiri geçerli değildir: hiç çözüm olmayabilir, bir çözüm olabilir ya da çok sayıda çözüm olabilir ve cevap aralığın uzunluğuna bağlıdır.

Doğrusal denklemler için cevap bir alternatiftir: homojen problemin yalnızca sıfır çözümü varsa, problemin her veri için tek bir çözümü vardır. O zaman çözüm, sağ tarafın bir çekirdekle integralidir. Bu çekirdek, Green fonksiyonudur ve sistemin bir noktadaki birim kaynağa tepkisidir. Bir maksimum ilkesi bu çekirdeğin işaretini ve çözümler için sınırları verir. Homojen problemin sıfırdan farklı çözümlerinin bulunduğu parametre değerleri özdeğerlerdir ve onların $\sin n\pi t$ özfonksiyonları Fourier serilerine götürür. Doğrusal olmayan denklemlerde Green fonksiyonu problemi bir sabit nokta problemine dönüştürür ve bu problemin kısa aralıklarda bir çözümü vardır. Bölümü iki sayısal yöntem kapatır: @fig:bvp-opening içindeki resimdeki gibi atış yöntemi ve üç köşegenli bir doğrusal sistem veren sonlu farklar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki noktalı bir sınır değer problemini ve koşullarını yazmak, doğrusal bir problemin tek bir çözümü olup olmadığına $2 \times 2$ bir determinantla karar vermek;
- alternatifi ifade edip ispatlamak ve homojen problemin sıfırdan farklı bir çözümü olduğunda sağ taraf üzerindeki koşulu bulmak;
- iki çözümden Green fonksiyonunu kurmak, çözümü verdiğini ispatlamak ve öz-eşlenik biçimdeki bir denklem için simetrik olduğunu göstermek;
- maksimum ilkesini ispatlamak ve onu Green fonksiyonunun işaretini bulmak ve çözümleri karşılaştırmak için kullanmak;
- Dirichlet, Neumann ve periyodik koşullarla $y'' + \lambda y = 0$ denkleminin özdeğerlerini ve özfonksiyonlarını bulmak ve bir fonksiyonu özfonksiyonlarla açmak;
- $L(b - a)^2 < 8$ olduğunda $y'' = f(t, y)$ doğrusal olmayan probleminin tek bir çözümü olduğunu ispatlamak ve sınır değer problemlerini atışla ve hata sınırı veren sonlu farklarla çözmek.

## Ön koşullar

Bölüm 5'ten doğrusal denklemlerin global çözümlerine (@thm:lvar-global), Wronskiyene (@def:lvar-wronskian) ve @eq:lvar-green çekirdeğiyle birlikte sabitlerin değişimine ihtiyacınız var. Bölüm 3'ten başlangıç değer problemleri için teklik teoremine (@thm:exu-picard-lindelof), Bölüm 4'ten bir çözümün başlangıç değerine göre türevine (@thm:dep-differentiable), Bölüm 1'den Runge-Kutta yöntemine (@alg:foe-rk4) ihtiyacınız var. N3'ten Banach sabit nokta teoremine (@thm:cmap-banach) ve kompakt integral operatörlerine (@thm:asc-integral-operator) ihtiyacınız var. A1 ve A2'den özdeğerlere, iç çarpımlara ve Gauss yok etmesine ihtiyacınız var.
