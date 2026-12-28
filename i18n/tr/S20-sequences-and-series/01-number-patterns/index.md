---
title: "Sayı örüntüleri ve kuralları"
source: content/S20-sequences-and-series/01-number-patterns/index.md
source_hash: "2a3841b6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kare karolar @fig:npt-opening içindeki şekilleri oluşturur. 1. şekil tek bir karodur. Her yeni şekil, kendinden önceki şeklin çevresine bir karo halkası ekler. İlk dört şekil 1, 5, 13 ve 25 karo kullanır. 100. şekil kaç karo kullanır?

::: figure fig:npt-opening {fig=s20-npt-opening width=0.9}
Bir karo örüntüsü. Her şekil, kendinden önceki şeklin çevresine daha koyu karolardan yeni bir halka eklenmiş hâlidir. Şekiller 1, 5, 13 ve 25 karo kullanır.
:::

Şeklin numarasından karo sayısını veren bir kural daha hızlıdır. Sayılar önce 4, sonra 8, sonra 12 artıyor. Adımlar büyüyor, bu yüzden kural “her seferinde aynı sayıyı ekleyin” değildir. “Her seferinde aynı sayıyla çarpın” da değildir, çünkü $\frac51 = 5$ ama $\frac{13}{5} = 2.6$. Bu bölümde bu türden kuralları bulmayı ve denemeyi öğreneceksiniz. Bir uyarıyı da öğreneceksiniz: birkaç sayı bir kuralı asla ispatlamaz. @sec:npt-differences kısmında 100. şekil için karo sayısı birkaç satırda bulunur.

::: note {for=teachers}
@sec:npt-lists bir diziyi ve terimlerini tanımlar ve diziyi $1, 2, 3, \dots$ pozitif tam sayıları üzerinde bir fonksiyon olarak ele alır. @sec:npt-formulas $n$. terim için bir formül kullanır: terimleri hesaplar, bir sayının terim olup olmadığına karar verir ve bir diziyi noktalarla çizer. @sec:npt-differences sabit farkların birinci dereceden bir formül, sabit ikinci farkların ikinci dereceden bir formül verdiğini ispatlar. @sec:npt-many-rules bir dizinin ilk terimlerinin sonraki terimi asla belirlemediğini, ana örnek olarak bir dairenin bölgelerini kullanarak ispatlar. @sec:npt-behaviour artan ve azalan dizileri tanımlar ve onları farklarla ve oranlarla kontrol eder. Bölüm bir dizinin limitini tanımlamaz. Bölüm 10, sonsuz sayıda terimin toplamına bir anlam verir ve N1 Analiz limitleri tanımlar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir dizinin terimlerini bir formülden, bir adım kuralından ya da bir örüntüden yazmak ve $a_n$ gösterimini kullanmak;
2. verilen bir sayının bir dizinin terimi olup olmadığına karar vermek;
3. farklar dizisini ve ikinci farkları hesaplamak ve bunlardan birinci dereceden ya da ikinci dereceden bir formül bulmak;
4. bir dizinin ilk terimlerinin sonraki terimleri neden belirlemediğini bir örnekle açıklamak;
5. bir dizinin artan ya da azalan olduğunu ispatlamak.

## Başlamadan önce

S8, Bölüm 1-3'ten adım kurallarını, büyüyen örüntüleri ve bir örüntünün genel kuralını bilmeniz gerekir. S17, Bölüm 1'den fonksiyonları ve $f(n)$ gösterimini bilmeniz gerekir (@def:dom-function). S17, Bölüm 8'den interpolasyon polinomunu bilmeniz gerekir (@thm:rft-interpolation). S15, Bölüm 6 ve 8'den ikinci dereceden denklemleri çözmeyi bilmeniz gerekir (@thm:zp-zero-product, @thm:qf-formula).
