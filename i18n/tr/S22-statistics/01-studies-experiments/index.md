---
title: "Kime soruldu? Çalışmalar ve deneyler"
source: content/S22-statistics/01-studies-experiments/index.md
source_hash: "4392b474"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1936'da Amerikan dergisi Literary Digest, Amerika Birleşik Devletleri'nin seçmenlerine başkan olarak kimi seçeceklerini sordu: Franklin Roosevelt'i mi, Alf Landon'ı mı. Dergi yaklaşık 10 milyon kart postaladı ve yaklaşık 2.4 milyonu geri döndü [@lusinchi2012]. Bundan önce de sonra da hiçbir anket bu kadar çok cevap almadı. Dergi, Landon'ın oyların %54'ünü alarak kazanacağını tahmin etti. Roosevelt ise oyların yaklaşık %61'ini alarak kazandı [@lusinchi2012]. @fig:sty-opening anketi ve sonucu gösteriyor.

::: figure fig:sty-opening {fig=s22-sty-opening width=1}
Literary Digest anketinde ve 1936 seçiminde her adayın oy payı, yüzde olarak. Her sütunun beyaz kısmı diğer adaylardır.
:::

Birkaç bin kişilik bir anket çoğu zaman doğru kazananı verirken, 2.4 milyon cevap nasıl yanlış kazananı verebilir? Cevap aritmetikte değildir. Cevap, insanların nasıl seçildiğinde ve kimlerin cevap vermeyi seçtiğindedir. Bu bölümde, herhangi bir hesaptan önce, verinin nereden geldiğini soruyoruz. Yalnızca iyi tasarlanmış bir örneklemin verisi bir evreni anlatabilir ve yalnızca rastgele atama yapılan bir deney, bir şeyin başka bir şeye neden olduğunu gösterebilir.

::: note {for=teachers}
Bu bölümde cebir azdır, akıl yürütme çoktur, ama her ifadenin yine de bir ispatı vardır. İspatlarda kombinasyonlar (Kısım 2), ağırlıklı ortalamalar (Kısım 3 ve 4) ve beklenen değerin doğrusallığı (Kısım 5) kullanılır. Sık görülen hatalar, büyük ama yanlı bir örnekleme güvenmek ve gözlemsel bir çalışmadan nedensellik sonucu çıkarmaktır. Her veri karşınıza çıktığında “kime soruldu?” ve “uygulamayı kim seçti?” diye sorun.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir çalışmanın evrenini, parametresini, örneklemini ve istatistiğini adlandırmak;
2. basit rastgele örneklemi ve tabakalı örneklemi anlatmak ve evrenin her üyesinin neden seçilme şansının aynı olduğunu açıklamak;
3. bir anketin örnekleme çerçevesini ve onu bozabilecek seçim yanlılığını, yanıtsızlık yanlılığını ya da ifade yanlılığını bulmak;
4. gözlemsel bir çalışmayı bir deneyden ayırmak ve bir farkı açıklayabilecek karıştırıcı bir değişkeni adlandırmak;
5. rastgele kontrollü çift kör bir deneyi anlatmak ve yalnızca rastgeleleştirmenin neden bir uygulamanın bir etkiye yol açtığı sonucuna varmamızı sağladığını açıklamak.

## Başlamadan önce

S13'ten [[population|evreni]], [[sample-of-population|örneklemi]], [[biased-sample|yanlı örneklemi]] ve [[random-sample|rastgele örneklemi]] (@def:smp-population, @def:smp-biased, @def:smp-random) ve iki parçadan oluşan bir evrenin ortalamasını (@prop:smp-parts) bilmeniz gerekir. S21'den $\binom{N}{n}$ kombinasyon sayısını, [[expected-value|beklenen değeri]] ve beklenen değerin doğrusallığını bilmeniz gerekir. S20'den $\Sigma$ işaretiyle yazılan toplamları bilmeniz gerekir.
