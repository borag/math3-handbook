---
title: Eğriler
source: content/N2-multivariable-calculus/03-curves/index.md
source_hash: "c34b7c6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir uydu yörüngesinde, bir kalem sayfanın üzerinde, bir alandaki parçacık da uzayda hareket eder. Her $t$ anında hareket eden noktanın $\mathbb{R}^2$ ya da $\mathbb{R}^3$ içinde bir yeri vardır: $\boldsymbol{\gamma}(t)$. $t \mapsto \boldsymbol{\gamma}(t)$ dönüşümü bir eğridir ve türevi noktanın hız vektörüdür. Hız vektöründen yolun uzunluğunu, yönün değişiminden de yolun ne kadar büküldüğünü elde ederiz. @fig:cur-curve-velocity içindeki resim bir eğriyi ve birkaç andaki hız vektörünü gösteriyor.

::: figure fig:cur-curve-velocity {fig=n2-curve-velocity width=0.7}
$-1.4 \le t \le 1.4$ için $\boldsymbol{\gamma}(t) = (t^2, t^3 - t)$ eğrisi ve beş anda ok olarak çizilen hız vektörü $\boldsymbol{\gamma}'(t) = (2t, 3t^2 - 1)$. Eğri $(1, 0)$ noktasından iki kez geçer: $t = -1$ ve $t = 1$ anlarında, iki farklı hız vektörüyle.
:::

Bu bölüm, değerlerini $\mathbb{R}^n$ içinden alan tek değişkenli fonksiyonlarla ilgilidir. İşin büyük kısmı N1'in kalkülüsüyle koordinat koordinat yapılır ve Bölüm 1'deki norm koordinatları bir araya getirir. Bir eğrinin uzunluğunu, içine çizilen çokgenlerin uzunluklarının supremumu olarak tanımlarız. Türevi sürekli olan bir eğri için uzunluğun hızın integrali olduğunu ispatlarız. Sonra bir eğrinin ne kadar büküldüğünü eğriliğiyle, bir uzay eğrisinin ne kadar burulduğunu burulmasıyla ölçeriz. Son kısım N1 ile bir döngüyü kapatır. $(\cos t, \sin t)$ noktasının $t$ parametresi, $(1, 0)$ noktasından başlayan yayın uzunluğudur. Bu yüzden N1'deki $\pi$ sayısı, birim çemberin çevre uzunluğunun yarısıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- parametrize bir eğrinin hız vektörünü, hızını ve teğet doğrusunu hesaplamak ve eğrinin regüler olup olmadığına karar vermek;
- bir eğrinin uzunluğunu hızının integraliyle hesaplamak ve içine çizilen çokgenlerle yapılan tanımın neden bu integrali verdiğini açıklamak;
- regüler bir eğriyi yay uzunluğuyla yeniden parametrize etmek;
- düzlem ve uzay eğrilerinin eğriliğini, oskülatör çemberi, Frenet çatısını ve burulmayı hesaplamak.

## Ön koşullar

N1'den türevi ve zincir kuralını (@def:derivative, @thm:chain-rule), ters fonksiyonun türevini (@thm:inverse-derivative), Riemann integralini ve toplamlarını (@def:riemann-integral, @thm:riemann-sums-converge) ve analizin temel teoremini (@thm:ftc-first, @thm:ftc-second) bilmeniz gerekir. Son kısım N1'deki sinüsü, kosinüsü ve $\pi$ sayısını kullanır (@def:sin, @def:cos, @def:pi).

A1'den vektörel çarpımı (@def:cross-product) bilmeniz gerekir. Bölüm 1'den normu ve Cauchy-Schwarz eşitsizliğini (@def:euclidean-norm, @eq:rn-cauchy-schwarz), Bölüm 2'den de kapalı bir aralıkta sürekli fonksiyonların düzgün sürekliliğini (@thm:uniform-continuity-rn) bilmeniz gerekir.
