---
title: "Düzlem eğrileri ve tekillikleri"
source: content/G7-algebraic-varieties/06-plane-curves/index.md
source_hash: "dec04719"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:pcrv-opening içinde, derecesi $3$ ve $4$ olan altı eğri, her birinde işaretli bir noktayla, çizilmiştir. Birinci noktada eğri kendisiyle kesişir, üçüncüde bir köşesi vardır, dördüncüde ise eğrinin iki parçası birbirine değer. Son eğri pürüzsüz görünür, ama denkleminin iki kısmi türevi de işaretli noktada sıfırdır. Bu tür noktaları resim olmadan, herhangi bir cisim üzerinde birbirinden nasıl ayırabiliriz?

::: figure fig:pcrv-opening {fig=g7-pcrv-opening width=0.95}
Altı eğrinin gerçek noktaları. Her biri işaretli noktada, yani orijinde tekildir. Denklemleri birinci satırda $y^2 = x^3 + x^2$, $y^2 = x^3 - x^2$ ve $y^2 = x^3$, ikinci satırda $y^2 - y^3 = x^4$, $(x^2 + y^2)^2 + 3x^2y = y^3$ ve $y^3 = x^4$'tür.
:::

İlk araç basittir. Noktayı orijine taşıyın ve yalnızca en düşük dereceli terimleri tutun. $y^2 = x^3 + x^2$ için bu terimler $y^2 - x^2 = (y - x)(y + x)$'tir. $2$ derecesi noktanın katlılığıdır, iki çarpan da onun teğet doğrularıdır.

En düşük dereceli terimler üçüncü eğriyi dördüncüden ayıramaz: ikisinin de terimi $y^2$'dir. Orada, ikinci dereceden bir denklemdeki gibi, ama katsayılar olarak kuvvet serileriyle tam kareye tamamlarız. Karakteristik $2$ değilse, her çift katlı nokta tek bir $n$ için $y^2 = x^{n + 1}$ üzerindeki orijin gibi görünür ya da iki kez sayılan bir bileşenin üzerindedir.

İkinci türevlerin determinantı, teğet doğrunun fazla iyi oturduğu noktaları bulur. Karakteristik $2$ ya da $3$ değilse, böyle bir noktayla her pürüzsüz kübiği $y^2 = x^3 + ax + b$ biçimine getiririz. En sonda, verilen noktalarda verilen katlılıkları olan, derecesi $d$ olan eğrileri sayarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir düzlem eğrisinin bir noktadaki katlılığını ve teğet doğrularını, sonsuzda da, bulmak;
- bir fonksiyonun, bir eğrinin pürüzsüz bir noktasındaki mertebesini hesaplamak;
- kuvvet serileriyle tam kareye tamamlayarak bir çift katlı noktanın $A_n$ tipine karar vermek;
- bir eğrinin büküm noktalarını Hesse determinantıyla bulmak ve yöntemin ne zaman başarısız olduğunu söylemek;
- indirgenemez bir kübiği normal forma getirmek ve pürüzsüz mü, düğümlü mü, yoksa sivri noktalı mı olduğunu okumak;
- katlılıklarıyla verilen noktaların, derecesi $d$ olan eğrilere getirdiği koşulları saymak.

## Ön koşullar

Bu kitaptan koordinat değişiklikleriyle birlikte projektif uzay (Bölüm 2), bir noktanın yerel halkası ve rasyonel varyeteler (Bölüm 3), boyut (Bölüm 4) ve pürüzsüz noktalar (Bölüm 5) gerekir.

A7'den Hensel lemmasıyla birlikte bir halkanın [[adic-completion|tamlaması]] (Bölüm 8), [[discrete-valuation-ring|ayrık değerleme halkaları]] (Bölüm 10) ve [[regular-local-ring|düzenli yerel halkalar]] (Bölüm 11) gerekir. İkinci bir ispat için [[local-multiplicity|yerel halkanın katlılığı]] (Bölüm 9) gerekir.
