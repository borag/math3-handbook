---
title: Dirichlet yaklaşım teoremi
source: content/T8-diophantine-approximation/01-dirichlet/index.md
source_hash: "c72393d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\frac{58}{41}$ ve $\frac{71}{41}$ kesirleri $\sqrt2$ ve $\sqrt3$ sayılarına yakındır ve paydaları aynıdır. $1000$'den küçük bir paydayla daha iyisini yapabilir miyiz? @fig:dgeo-two-numbers, $(\sqrt2, \sqrt3)$ noktasının katlarını tam kısımları olmadan gösteriyor. İyi bir ortak payda, karenin bir köşesine yakın olan bir kattır. $1183$'ten küçük hiçbir $q$, $41$'den daha yakına gelmez.

::: figure fig:dgeo-two-numbers {fig=t8-dgeo-two-numbers width=0.62}
$q = 1, \dots, 300$ için modulo $1$ alınan $q(\sqrt2, \sqrt3)$ noktaları. Büyük noktalar $q = 1, 3, 7, 22, 34, 41$ değerleridir. Uzaklık iki hatanın büyüğü olarak alınırsa, bunların her biri bir köşeye kendinden önceki bütün noktalardan daha yakındır.
:::

Bir sayının sürekli kesri, o sayının bütün en iyi yaklaşımlarını bulur. Birden fazla sayı için böyle bir kural yoktur. Bunun yerine, paydalar hatalarıyla birlikte bir kafes oluşturur ve iyi bir payda bu kafesin kısa bir vektörüdür. Minkowski teoremi, ne kadar kısa bir vektörün var olması gerektiğini söyler. Minkowski'nin ikinci teoremi ve dual kafes, $n$ sayının yaklaşımlarını bir doğrusal formun küçük değerleriyle karşılaştırır. LLL algoritması bu vektörleri bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir doğrusal form sistemi için Dirichlet teoremini ispatlamak;
- bazı sayıların kötü yaklaşılabilir olduğunu bir normla göstermek;
- ardışık minimumları hesaplamak ve Minkowski'nin ikinci teoremini elipsoitler için ispatlamak;
- bir ortak payda ile bir doğrusal formun küçük değerleri arasında geçiş yapmak;
- bir noktanın katlarının modulo $1$ hangi noktalara yaklaştığına karar vermek;
- LLL algoritmasını çalıştırmak ve onu bir ortak payda ya da bir tam sayı bağıntısı bulmak için kullanmak.

## Ön koşullar

T2'den kafesler, kafeslerin eş hacimleri ve Minkowski dışbükey cisim teoremi (Bölüm 5) gerekir. Bir sayı cisminin gömmeleri ve normları da (Bölüm 1 ve 2) gerekir. T1'den sürekli kesirler (Bölüm 7) gerekir. N2'den ekstremum değer teoremi (Bölüm 2) ve hacimler (Bölüm 11) gerekir. A1'den determinantlar ve Gram-Schmidt yöntemi gerekir. Bir ispat, A4'teki uyumlu tabanları kullanır. @sec:dgeo-opening kısmının sonu, cildin harflerini belirler.
