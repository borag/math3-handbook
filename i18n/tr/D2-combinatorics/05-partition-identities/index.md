---
title: "Bölüntü özdeşlikleri: Euler'in beşgen sayı teoremi ve Jacobi üçlü çarpımı"
source: content/D2-combinatorics/05-partition-identities/index.md
source_hash: "c51117de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

8 sayısının 22 bölüntüsü vardır. @fig:ptid-opening bunları, parça sayısına göre sıralanmış Ferrers diyagramları olarak çiziyor. Bir bölüntünün bir parçası vardır, dört bölüntünün iki parçası vardır ve $1, 2, \dots, 8$ parçalı bölüntülerin sayıları $1, 4, 5, 5, 3, 2, 1, 1$'dir. Diyagramları satırlar yerine sütunlar hâlinde okuyun; aynı sayılar bölüntüleri en büyük parçalarına göre sayar.

::: figure fig:ptid-opening {fig=d2-ptid-opening width=1.0}
8'in 22 bölüntüsü Ferrers diyagramları olarak, her parça için bir hücre satırıyla. Bölüntüler parça sayısına göre sıralanmıştır: üst satırın solunda 1 parçalı olandan başlar, 8 parçalı olanda biter. Parça sayısı arttıkça renk koyulaşır.
:::

D1 Bölüm 7, bölüntüleri $\prod_j 1/(1 - q^j)$ sonsuz çarpımıyla saydı ve Bölüm 4 bu çarpımı parça sayısına göre sıraladı. Bu bölüm, bu tür çarpımlarla toplamlar arasındaki özdeşlikleri inceler. İlki Euler'in beşgen sayı teoremidir. Teorem, $(1 - q)(1 - q^2)(1 - q^3) \cdots$ çarpımının katsayılarının çoğunun 0 olduğunu, geri kalanların ise $1, 2, 5, 7, 12, 15, \dots$ beşgen sayılarında $\pm 1$ olduğunu söyler. İspat, Bölüm 1 tarzında, parçaları birbirinden farklı olan bölüntüler üzerinde Franklin'in bir involüsyonudur. Teorem, $p(n)$ sayıları için hızlı bir indirgeme bağıntısı ve bölenler toplamı için tuhaf bir indirgeme bağıntısı verir.

Beşgen sayı teoremi, ikinci bir değişkeni olan Jacobi üçlü çarpımının özel bir hâlidir. Bunu, her Ferrers diyagramını bir dikdörtgenle kesen Wright eşlemesiyle ispatlarız. Glaisher ve Sylvester eşlemeleri, bazı bölüntü sınıflarının neden aynı büyüklükte olduğunu açıklar; Durfee karesi ise bir diyagramı üç bölgeye böler. Bölüm, Rogers-Ramanujan özdeşlikleriyle sona erer. Bunların ifadesi diğerleri kadar kolaydır ama ispatları bu bölümün ötesinde araçlar ister. Bu yüzden onları yalnızca ifade eder ve makineyle kontrol ederiz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bölüntü sınıflarının üreteç fonksiyonlarını $q$-Pochhammer sembolleriyle yazmak ve Ferrers diyagramlarını Durfee karesinde keserek özdeşlikleri ispatlamak;
- Glaisher ve Sylvester eşlemelerini çalıştırmak ve bunların birer eşleme olduğunu ispatlamak;
- Euler'in beşgen sayı teoremini Franklin involüsyonuyla ispatlamak;
- $p(n)$'yi Euler'in indirgeme bağıntısıyla yaklaşık $n^{3/2}$ adımda hesaplamak ve bölenler toplamını aynı biçimde bir indirgeme bağıntısıyla hesaplamak;
- Jacobi üçlü çarpımını Wright eşlemesiyle ispatlamak, ondan beşgen sayı teoremini ve Gauss özdeşliklerini türetmek;
- Rogers-Ramanujan özdeşliklerini seri biçiminde ve bölüntü biçiminde ifade etmek ve makineyle kontrol etmek.

## Ön koşullar

D1'den [[integer-partition|tam sayı bölüntülerini]], [[formal-power-series|formal kuvvet serilerini]] ve [[ordinary-generating-function|üreteç fonksiyonlarını]] (Bölüm 7), ayrıca [[conjugate-partition|eşlenik bölüntüleri]] (Bölüm 8) bilmeniz gerekir. Bölüm 1'den [[sign-reversing-involution|işaret değiştiren involüsyonları]] ve [[involution-principle|involüsyon ilkesini]] bilmeniz gerekir. Bölüm 4'ten [[q-factorial|q-faktöriyelleri]] ve [[q-binomial-theorem|q-binom teoreminde]] Euler'in iki çarpımını bilmeniz gerekir.
