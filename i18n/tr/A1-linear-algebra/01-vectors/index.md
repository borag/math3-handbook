---
title: Vektörler
source: content/A1-linear-algebra/01-vectors/index.md
source_hash: "c9f4894f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: figure fig:vectors-opening {fig=a1-vectors-opening width=0.85}
Tek bir vektör, iki görünüm. Ok “3 doğu, 2 kuzey” der ve sağdaki sütun aynı iki sayıyı taşır. Gri oklar aynı uzunluğa ve yöne sahiptir, bu yüzden başka başlangıç noktalarından çizilmiş aynı vektördür.
:::

Bir ızgara üzerindeki robot iki tür hareket yapabilir. $\mathbf{u}$ hareketi onu 2 kare doğuya ve 1 kare kuzeye götürür. $\mathbf{v}$ hareketi onu 1 kare doğuya ve 3 kare kuzeye götürür. Robot geriye doğru bir hareket de yapabilir, bir hareketin bir parçasını da yapabilir. Robot orijinden $(8, 9)$ noktasına gidebilir mi? Tam hareketlerle hangi noktalara, hareketlerin parçalarıyla hangi noktalara ulaşabilir? Bu soru aynı anda iki fikir ister: çizebileceğiniz bir ok ve hesap yapabileceğiniz bir sayı listesi. Vektör ikisidir de.

Bu bölüm iki görünümü yan yana kurar. Düzlemde ve uzayda her fikri ispatlamadan önce çizebilirsiniz. İki okun toplamı bir paralelkenarın köşegenidir. İç çarpım, bir uzunlukla bir gölgenin çarpımıdır. Bir düzlem, ona dik duran tek bir okla belirlenir. Cebir ise resimlerin bittiği yerde, istediğiniz sayıda elemanla çalışır ve doğrusal cebir işinin çoğunu orada yapar. @sec:linear-combinations robot sorusunu yanıtlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- vektörlerin toplamlarını, skaler katlarını, doğrusal bileşimlerini, iç çarpımlarını, uzunluklarını, açılarını ve vektörel çarpımlarını hesaplamak;
- bir vektörün $\mathbb{R}^2$ ve $\mathbb{R}^3$ içinde diğer vektörlerin germesinde olup olmadığına karar vermek ve germeyi bir doğru, bir düzlem ya da bütün uzay olarak betimlemek;
- Cauchy-Schwarz eşitsizliğini ve üçgen eşitsizliğini ispatlamak ve bunları bir resimle açıklamak;
- doğruların ve düzlemlerin denklemlerini yazmak ve bir noktanın bir düzleme uzaklığını bulmak;
- vektörler hakkındaki hangi olguların her $n$ için $\mathbb{R}^n$ içinde geçerli olduğunu, hangilerinin yalnızca $\mathbb{R}^3$ içinde geçerli olduğunu açıklamak.

## Ön koşullar

Düzlemde koordinatlarla yapılan okul cebirini, Pisagor teoremini, bir üçgen için kosinüs teoremini ve iki bilinmeyenli iki [[linear-equation>|birinci dereceden denklemin]] çözümünü bilmeniz gerekir. Bu bölüm, bu cilde eşlik eden ispat cildinden [[set>|kümelerin]] dilini, örneğin $\{\, x \mid \dots \,\}$ yazımını kullanır; ayrıca $n$ elemanlı bir vektör bir kez $\{1, \dots, n\}$ üzerinde bir [[function>]] olarak okunur.
