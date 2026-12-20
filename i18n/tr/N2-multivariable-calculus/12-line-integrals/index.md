---
title: Eğrisel integraller ve vektör alanları
source: content/N2-multivariable-calculus/12-line-integrals/index.md
source_hash: "15a85257"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tekne nehri eğri bir rota boyunca geçiyor ve akıntı onu itiyor. Tekne akıntıyla birlikte giderken akıntı yardım eder. Akıntıya dik ya da ters giderken akıntı yardım etmez ya da tekneyi frenler. Akıntının toplam yardımını bulmak için rotayı kısa parçalara bölün. Her parçada, parçanın uzunluğunu akıntının o parça boyunca olan bileşeniyle çarpın ve hepsini toplayın. Limitte bu toplam bir eğrisel integral olur: bir vektör alanının bir eğri boyunca integrali. @fig:li-work-along-curve içinde alan sağa ve yukarı itiyor, eğri ise bir sinüs dalgasıdır. Düz çizilen parçalarda alan hareketi destekler, kesikli parçada ise hareketi frenler.

::: figure fig:li-work-along-curve {fig=n2-work-along-curve width=1}
$\mathbf{F}(x, y) = (y + 0.4, \, 0.6)$ alanı (gri oklar) ve $0 \le t \le 2\pi$ için $\boldsymbol{\gamma}(t) = (t, \sin t)$ eğrisi. Beş noktada hız vektörü $\boldsymbol{\gamma}'(t)$ (siyah) ve alan $\mathbf{F}(\boldsymbol{\gamma}(t))$ (renkli) eğrinin noktasından başlar. Aralarındaki açının dik açıdan küçük olduğu yerlerde $\mathbf{F} \cdot \boldsymbol{\gamma}' > 0$ olur ve eğri düz çizilir. Kesikli parçada $\mathbf{F} \cdot \boldsymbol{\gamma}' < 0$ olur. $\int_0^{2\pi} \mathbf{F}(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) \, dt$ eğrisel integrali $0.8\pi$'dir.
:::

Fizikte bir kuvvet alanı, bir eğri boyunca hareket eden bir parçacık üzerinde iş yapar ve bu iş, kuvvetin eğrisel integralidir. Aynı integral, bir akışkanın kapalı bir eğri boyunca akışını ve iki nokta arasındaki bir potansiyelin değişimini de verir. Bu bölümde vektör alanlarını ve onların eğrisel integrallerini tanımlıyoruz ve eğrisel integralin eğrinin parametrizasyonuna bağlı olmadığını gösteriyoruz. Sonra bölümün en yararlı olgusuyla, gradyan teoremiyle karşılaşıyoruz: alan bir $f$ fonksiyonunun gradyanı ise eğrisel integral, iki nokta arasındaki her eğri için $f(\text{son}) - f(\text{baş})$ olur. Bu türden alanlar korunumludur. Bu alanlar için bir test buluyoruz, $\partial P / \partial y = \partial Q / \partial x$, ve testin dışbükey ve yıldız biçimli kümelerde yeterli olduğunu ispatlıyoruz. Son olarak, $(-y, x) / (x^2 + y^2)$ açı alanı orijini çıkarılmış düzlemde testi geçer ama orada bir gradyan değildir. Eğrisel integrali, kapalı bir eğrinin orijin etrafında kaç kez döndüğünü sayar. Bu dolanım sayısı, alıştırmalarda cebirin temel teoreminin bir ispatını verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- düzlemin bir vektör alanını çizmek ve basit durumlarda akış çizgilerini bulmak;
- parçalı pürüzsüz eğriler boyunca, fonksiyonların yay uzunluğuna göre eğrisel integrallerini ve vektör alanlarının eğrisel integrallerini hesaplamak;
- bir eğrisel integralin yeniden parametrizasyonla neden değişmediğini ve yön değişince işaretini neden değiştirdiğini açıklamak;
- gradyan teoremini ifade etmek ve ispatlamak, ve işi parametrizasyon kullanmadan hesaplamak için kullanmak;
- bir alanın korunumlu olup olmadığına karar vermek, bir potansiyel bulmak ve $\partial P / \partial y = \partial Q / \partial x$ testini yıldız biçimli kümelerde ispatlamak;
- kapalı bir eğrinin bir nokta etrafındaki dolanım sayısını hesaplamak ve açı alanının neden kapalı olduğunu ama bir gradyan olmadığını açıklamak.

## Ön koşullar

Bölüm 3'ten parametrize eğrilere, hız vektörlerine, yeniden parametrizasyona ve yay uzunluğuna ihtiyacınız var (@def:parametrized-curve, @def:cur-velocity, @def:reparametrization, @thm:arc-length-integral). Bölüm 4'ten kısmi türevlere, gradyana ve $C^1$ sınıfına (@def:partial-derivative, @def:gradient, @def:class-c1-rn), Bölüm 5'ten zincir kuralına (@thm:chain-rule-rn), Bölüm 6'dan da karışık kısmi türevler için Schwarz teoremine (@thm:schwarz) ihtiyacınız var. Bölüm 2'den açık kümelere, yol bağlantılı kümelere ve dışbükey kümelere (@def:open-set, @def:path-connected) ve düzgün süreklilik için Heine ve Cantor teoremine (@thm:uniform-continuity-rn) ihtiyacınız var. N1'den analizin temel teoreminin iki biçimine (@thm:ftc-first, @thm:ftc-second) ve değişken değiştirme kuralına (@thm:substitution) ihtiyacınız var.
