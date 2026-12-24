---
title: "Varyans analizi"
source: content/P2-statistics/11-analysis-of-variance/index.md
source_hash: "8d48d55d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Canan, 20 parselik bir tarlada dört gübreyi deniyor. Her gübre, rastgele seçilen 5 parsele veriliyor ve her parselin hasadı kilogram cinsinden tartılıyor. @fig:anova-opening Canan'ın verilerini gösteriyor. Dört grubun ortalaması birbirinden farklı: 21, 25, 22 ve 26 kg. Ama bir grubun içindeki parseller de birbirinden birkaç kilogram farklı. Ortalamalar arasındaki farklar, grupların içindeki saçılımın rastlantıyla yaratacağı farklardan daha büyük mü?

::: figure fig:anova-opening {fig=p2-anova-opening width=1}
Canan'ın A'dan D'ye gübreler için hasatları, kg cinsinden, her gübrede 5 parsel. Kısa çubuklar grup ortalamalarını, kesikli doğru ise genel ortalama olan 23.5'i gösterir. D grubunda işaretli parsel için $29 - 23.5 = 5.5$ sapması, gruplar arasındaki $26 - 23.5 = 2.5$ parçasına ve grubun içindeki $29 - 26 = 3$ parçasına ayrılır.
:::

Bölüm 6'da iki ortalamayı bir $t$ testiyle karşılaştırdık. Dört grupta altı çift vardır ve 0.05 düzeyindeki altı test, doğru bir hipotezi zamanın $\%5$'inden çok daha sık reddeder. Varyans analizi soruyu tek bir testle yanıtlar. Verinin değişimini gruplar arasındaki bir parçaya ve grupların içindeki bir parçaya ayırır, sonra bu ikisini Bölüm 2'deki $F$ dağılımıyla karşılaştırır. Aynı ayrıştırma, daha çok parçayla, iki faktörü birden ve bloklu tasarımları da çözer.

Bölüm önce tek yönlü modeli, kareler toplamlarının ayrışımını ve $F$ testini kurar. İspat ortogonal izdüşümlerle yapılır. Sonra her kareler ortalamasının beklenen değerini hesaplar, bu da testin gücünü açıklar. Kontrastlar ve çoklu karşılaştırmanın üç yöntemi hangi ortalamaların farklı olduğunu söyler. Ardından iki yönlü düzenler ve bloklar gelir, sonra varsayımların kontrolü, en sonda da varyans analizinin gösterge sütunları üzerinde bir regresyon olarak görülmesi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- tek yönlü modeli yazmak, toplam kareler toplamını gruplar arası ve gruplar içi parçalara ayırmak ve bir ANOVA tablosunu doldurmak;
- sıfır hipotezi altında $F$ istatistiğinin $F(k - 1, N - k)$ dağılımına sahip olduğunu ispatlamak ve alternatif altında kareler ortalamalarını hesaplamak;
- kontrastları kestirmek ve Bonferroni, Tukey ve Scheffé yöntemleriyle eşzamanlı aralıklar vermek;
- etkileşimli dengeli bir iki yönlü düzeni ve rastgele blok tasarımını çözümlemek;
- varsayımları artıklarla kontrol etmek ve varyans analizini iç içe iki doğrusal modelin karşılaştırması olarak görmek.

## Ön koşullar

Bölüm 2'den $F$ ve $t$ dağılımlarını (@def:sdist-f, @def:sdist-t) ve normal vektörlerin izdüşümlerinin dağılımlarını (@thm:sdist-projection-chi-squared, @cor:sdist-independent-projections) bilmeniz gerekir. Bölüm 5'ten Bonferroni aralıklarını (@prop:cint-bonferroni) ve eşleştirilmiş aralığı (@prop:cint-paired) bilmeniz gerekir. Bölüm 6'dan testleri, gücü ve iki örneklem $t$ testini (@def:hyt-power-function, @prop:hyt-two-sample, @def:hyt-fwer) bilmeniz gerekir. Bölüm 10'dan doğrusal modeli ve normal teorisini (@def:ols-linear-model, @def:ols-hat-matrix, @thm:ols-normal-inference) bilmeniz gerekir. A1'den Cauchy-Schwarz eşitsizliğini (@thm:cauchy-schwarz) bilmeniz gerekir. $t_{k,\alpha}$ ve $F_{m,n,\alpha}$ noktaları cildin sonundaki tablolardadır (@sec:p2-tables).
