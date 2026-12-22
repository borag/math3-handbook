---
title: $\mathbb{R}^n$ uzayı
source: content/N2-multivariable-calculus/01-rn/index.md
source_hash: "e3708e15"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dron bir tarlanın üzerinde uçuyor. Yeri üç sayıyla verilir, $(x, y, z)$, ve o yerdeki sıcaklık tek bir sayıdır, $T(x, y, z)$. Bir kimyasal tepkimenin hızı sıcaklığa, basınca ve dört maddenin miktarlarına bağlıdır: girdi olarak altı sayı, çıktı olarak bir sayı. Çok değişkenli analiz, girdisi $\mathbb{R}^n$'nin bir noktası, çıktısı bir sayı ya da $\mathbb{R}^m$'nin bir noktası olan bu tür fonksiyonları inceler. Bu fonksiyonların limitlerinden, türevlerinden ve integrallerinden söz edebilmek için önce $\mathbb{R}^n$'nin iki noktasının ne zaman yakın olduğunu söylemeliyiz. N1 bunu doğru üzerinde $|x - y|$ ile yaptı. $\mathbb{R}^n$'de bunun birkaç doğal yolu vardır; @fig:rn-unit-balls içindeki resim bunlardan üçünü gösteriyor.

::: figure fig:rn-unit-balls {fig=n2-unit-balls width=0.95}
Düzlemde orijine uzaklığı en çok 1 olan noktalar, üç ölçme yolu için: (a) $|x| + |y|$ toplamı, (b) $\sqrt{x^2 + y^2}$ Öklid uzunluğu, (c) $\max(|x|, |y|)$ maksimumu. Üç küme birbirinden farklıdır, ama her biri öbürlerinin her birinin ölçeklenmiş bir kopyasının içinde kalır. Bu yüzden üç yol hangi noktaların yakın olduğunda uyuşur ve aynı limitleri verir.
:::

Bu bölüm $\mathbb{R}^n$ uzayını cildin geri kalanının uzayı olarak kurar. A1'den noktaları ve vektörleri hatırlatır, sonra iç çarpımı, Öklid normunu ve uzaklığı, Cauchy-Schwarz ve üçgen eşitsizlikleriyle birlikte ele alır. Ardından Öklid normunu maksimum normu ve 1-normu ile karşılaştırır ve $\mathbb{R}^n$ üzerindeki bütün normların aynı yakınlık kavramını verdiğini ispatlar. Doğrusal dönüşümler de kendilerine ait bir büyüklük alır: bir dönüşümün bir vektörü ne kadar uzatabileceğini sınırlayan operatör normu. Bölüm 4 bunu, kendisi bir doğrusal dönüşüm olan türev için kullanır. Bölüm, sonraki bölümlerin teğet doğrular ve teğet düzlemler olarak kullandığı düz nesneler olan doğrular, düzlemler ve hiperdüzlemlerle biter.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{R}^n$ içindeki noktaların Öklid normunu, maksimum normunu, 1-normunu ve uzaklığını hesaplamak, Cauchy-Schwarz ve üçgen eşitsizliklerini ispatlamak;
- bu normlar arasındaki eşitsizlikleri ispatlamak ve $\mathbb{R}^n$ üzerindeki bütün normların neden aynı limitleri verdiğini açıklamak;
- bir doğrusal dönüşümün operatör normunu matrisinden hesaplamak ya da sınırlamak ve bunu doğrusal dönüşümlerin sürekli olduğunu ispatlamak için kullanmak;
- doğruları, düzlemleri ve hiperdüzlemleri parametrik ve normal denklemlerle yazmak, bir noktanın bir hiperdüzleme uzaklığını hesaplamak.

## Ön koşullar

A1'den $\mathbb{R}^n$ içindeki vektörleri ve bunların toplamlarını ve katlarını (@def:vector, @def:sum-and-multiple), iç çarpımı ve uzunluğu (@def:dot-product, @def:length) bilmeniz gerekir. Ayrıca doğruları ve düzlemleri (@def:line, @def:plane), doğrusal dönüşümleri ve matrislerini (@def:linear-map, @thm:matrix-of-map) ve spektral normu (@def:spectral-norm) bilmeniz gerekir. N1'den doğru üzerinde mutlak değeri ve üçgen eşitsizliğini (@def:reals-absolute-value, @thm:reals-triangle), supremumu (@def:reals-supremum), dizilerin limitlerini (@def:sequence-limit) ve Bolzano-Weierstrass teoremini (@thm:bolzano-weierstrass) bilmeniz gerekir.
