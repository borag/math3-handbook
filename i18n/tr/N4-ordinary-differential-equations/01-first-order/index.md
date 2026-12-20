---
title: Birinci mertebeden denklemler ve çözüm yöntemleri
source: content/N4-ordinary-differential-equations/01-first-order/index.md
source_hash: "44332e5e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y' = f(t, y)$ biçimindeki birinci mertebeden bir denklem, bilinmeyen eğrinin düzlemin her noktasındaki eğimini verir. N1 bu tür denklemlerden iki sınıfı bir formülle çözdü: değişkenlerine ayrılabilir olanları ve doğrusal olanları. Geri kalanlar için eğim alanını çizdi. Çoğu denklemin çözümleri için bir formül yoktur. O zaman bile eğim alanı onlar hakkında çok şey söyler. @fig:foe-opening içindeki resimde $y' = y^2 - t$ denkleminin alanı çözümleri iki türe ayırır. Birinci türün çözümleri aşağı döner, sonra bütün zaman boyunca $t = y^2$ parabolünün alt yarısını izler. İkinci türün çözümleri yukarı döner ve sonlu zamanda resmin dışına çıkar. Vurgu renginde çizilen bir çözüm bu iki türü birbirinden ayırır.

::: figure fig:foe-opening {fig=n4-foe-opening width=0.8}
$y' = y^2 - t$ denkleminin yön alanı, eğimin $0$ olduğu $t = y^2$ parabolü (kesikli çizgi) ve yedi çözüm. Vurgulu eğrinin altındaki çözümler $y = -\sqrt{t}$ boyunca uzanan bölgeye düşer ve orada kalır. Eğrinin üstündeki çözümler sonlu zamanda sonsuza ıraksar. Vurgulu eğri $y(0) = 0.7290$ noktasından başlar ve $y = \sqrt{t}$ eğrisini izler.
:::

Bu bölüm birinci mertebeden denklemlerin yöntemlerini bir araya getirir. Bazıları formül verir. Bir tam diferansiyel denklem, bir fonksiyonun çözüm boyunca sabit olması koşuludur. Bu yüzden çözümleri, N2'deki gibi, bir potansiyelin düzey eğrileridir. Bir yerine koyma, homojen bir denklemi değişkenlerine ayrılabilir bir denkleme, bir Bernoulli denklemini doğrusal bir denkleme dönüştürür. $y' = y^2 - t$ gibi bir Riccati denklemi ikinci mertebeden doğrusal bir denkleme dönüşür. Bu, @fig:foe-opening içindeki ayırıcı çözümü açıklar. Bu çözüm Airy fonksiyonundan gelir.

Diğer yöntemler formül yerine bir resim verir. İzoklinler yön alanını düzenler. $y' = f(y)$ biçimindeki otonom bir denklemde çözümlerin bütün davranışı tek bir doğru üzerinde, faz doğrusunda durur ve denge noktaları bu doğrunun işaretli noktalarıdır. $f$ bir parametreye bağlı olduğunda denge noktaları ortaya çıkabilir, birleşebilir ve yok olabilir. Bunlar çatallanmalardır. Avlanma miktarı biraz arttığında bir balıkçılığın neden çökebileceğini de bunlar açıklar. Son kısım denklemleri bir programla, klasik Runge-Kutta yöntemiyle çözer. Sonraki bölümler bütün hesaplanmış resimleri için bu yöntemi kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- soğuma, karışım, düşme ya da büyüme modelinden birinci mertebeden bir denklem kurmak ve genel çözümü özel bir çözümden ayırmak;
- çözümleri izoklinlerden çizmek ve çözümleri çitler arasında hapsetmek;
- bir denklemin tam olup olmadığını test etmek, potansiyelini bulmak ve tek bir değişkene bağlı bir integrasyon çarpanı bulmak;
- homojen, Bernoulli ve Riccati denklemlerini bir yerine koymayla çözmek;
- otonom bir denklemin faz doğrusunu çizmek ve hangi denge noktalarının çektiğine karar vermek;
- bir ailenin eyer-düğüm, transkritik ve dirgen çatallanmalarını bulmak ve çatallanma diyagramını çizmek;
- bir denklemi Euler, Heun ve Runge-Kutta yöntemiyle çözmek ve hatalarını karşılaştırmak.

## Ön koşullar

N1, Bölüm 17'den yön alanını, değişkenlerine ayrılabilir ve doğrusal denklemleri, Picard ve Lindelöf teoremini, Euler ve Heun yöntemlerini bilmeniz gerekir (@def:ode-first-order, @def:solution-ivp, @prop:ode-separable, @thm:linear-first-order, @thm:picard-lindelof, @alg:euler-method, @alg:heun-method). N2'den kısmi türevleri, Schwarz teoremini, iki değişkenli kapalı fonksiyon teoremini ve Poincaré lemmasıyla birlikte korunumlu alanları bilmeniz gerekir (@thm:schwarz, @thm:implicit-function-two-variables, @def:conservative-field, @thm:poincare-lemma). N3'ten çözümün başlangıç değerine sürekli bağlılığını bilmeniz gerekir (@thm:cmap-dependence). Bölüm 3 bu bölümün varlık sonuçlarını sistemler için yeniden ispatlar. Bölüm 4 ise @sec:foe-numerics kısmındaki yöntemlerin hatalarını çözümler.
