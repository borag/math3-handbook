---
title: "Bootstrap"
source: content/P2-statistics/09-bootstrap/index.md
source_hash: "693bc06e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Student'in uyku verileri, uyku saatlerindeki on farktır: 1.2, 2.4, 1.3, 1.3, 0.0, 1.0, 1.8, 0.8, 4.6 ve 1.4 (@ex:desc-sleep-data). Bunların aritmetik ortalaması 1.58, ortancası 1.3'tür. Ortalama için Bölüm 2, $s/\sqrt{n} = 0.389$ standart hatasını verir. Ortanca için böyle bir formül yoktur. @prop:sdist-quantile-asymptotic içindeki büyük örneklem formülü, dağılımın ortancadaki yoğunluğunu gerektirir ve on sayı bu yoğunluğu bize söylemez.

Bootstrap bu soruya bir hesapla yanıt verir. Verilerden geri koyarak on değer çekin. Bu durumda bazı değerler iki kez gelir, bazıları hiç gelmez. Sonra istatistiği hesaplayın. Bunu defalarca yineleyin. Sonuçların yayılımı, istatistiğin yayılımını kestirir. @fig:boot-opening bu tür üç yeniden örneklemi ve böyle 2000 yeniden örneklemin ortalamalarını gösteriyor. Bunların standart sapması 0.371'dir ve formülün sonucuna yakındır. Aynı hesap, ortalama yerine ortanca ile yapıldığında ortanca için yaklaşık 0.23 standart hata verir.

::: figure fig:boot-opening {fig=p2-boot-opening width=0.82}
(a) Uyku verileri (üst satır) ve her biri verilerden geri koyarak yapılmış on çekilişten oluşan üç bootstrap örneklemi. İki ya da daha fazla kez çekilen değer, üst üste dizilmiş noktalarla gösterilir. (b) 2000 bootstrap örnekleminin ortalamalarının histogramı ve veri ortalaması 1.58. Histogramın sağ kuyruğu daha uzundur ve bu durum 4.6 değerinden gelir.
:::

Buradaki fikir, verileri evren gibi ele almaktır. Veriler, her değere $\frac1n$ kütle veren ampirik dağılım $F_n$'yi tanımlar. Bilinmeyen $F$ dağılımından yeni örneklemler çekemeyiz, ama $F_n$'den istediğimiz kadar örneklem çekebiliriz. $F_n$, $F$'ye yakınsa bir istatistiğin $F_n$ altındaki davranışı, $F$ altındaki davranışına yakın olmalıdır. Bölüm 1'deki Glivenko-Cantelli teoremi, büyük $n$ için $F_n$'nin $F$'ye yakın olduğunu söyler.

Bölüm yerine koyma ilkesiyle başlar: birçok parametre, dağılımın bir $T(F)$ fonksiyonelidir ve $T(F_n)$ bunları kestirir. Bootstrap aynı ilkeyi bir istatistiğin örnekleme dağılımına uygular. Yeniden örneklemlerden standart hataları, yanlılıkları ve dört tür aralığı hesaplarız. Bootstrap'in ortalama için doğru, maksimum için yanlış sonuç verdiğini ispatlarız. Ardından parametrik bootstrap, daha eski bir yöntem olan jackknife ve yeniden örnekleme ile testler gelir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir parametreyi $T(F)$ fonksiyoneli olarak yazmak ve yerine koyma kestirimini bulmak;
- bir istatistiğin bootstrap dağılımını tanımlamak, küçük örneklemler için kesin olarak, büyük örneklemler için Monte Carlo ile hesaplamak ve istatistiksel hatayı Monte Carlo hatasından ayırmak;
- bootstrap standart hatalarını, yanlılıklarını ve aralıklarını hesaplamak ve yeniden örneklem sayısını seçmek;
- ortalamanın bootstrap'inin tutarlı, maksimumun bootstrap'inin tutarsız olduğunu ispatlamak;
- parametrik bootstrap'i, jackknife'ı ve bootstrap testlerini kullanmak;
- bu yöntemleri Go dilinde, tohumlu bir üreteçle yazmak.

## Ön koşullar

P1'den koşullu varyans formülünü (@thm:total-variance), güçlü büyük sayılar yasasını (@thm:strong-law) ve Berry-Esseen sınırıyla birlikte merkezî limit teoremini (@thm:clt, @prop:berry-esseen, @prop:clt-polya) bilmeniz gerekir. Ayrıca $(1 + c_n/n)^n \to e^c$ limitini (@lem:clt-exp-limit), güven aralıklarını (@def:confidence-interval) ve Monte Carlo yöntemini (@def:monte-carlo-estimator, @thm:monte-carlo-error) bilmelisiniz. Bölüm 1'den ampirik dağılım fonksiyonunu, sıra istatistiklerini, örneklem kantillerini ve Glivenko-Cantelli teoremini (@def:desc-ecdf, @def:desc-order-statistics, @def:desc-sample-quantile, @thm:desc-glivenko-cantelli) bilmeniz gerekir. Bölüm 2'den örnekleme dağılımlarını, delta yöntemini ve Slutsky teoremini (@def:sdist-sampling-distribution, @prop:sdist-delta-method, @thm:sdist-slutsky) bilmelisiniz. Bölüm 3 ve Bölüm 4'ten yanlılığı, hata kareler ortalamasını ve en çok olabilirlik kestiricisini (@def:pest-bias, @def:pest-mse, @def:mle-mle) bilmeniz gerekir.
