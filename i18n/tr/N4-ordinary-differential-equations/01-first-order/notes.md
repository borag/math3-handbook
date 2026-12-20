---
title: Notlar
source: content/N4-ordinary-differential-equations/01-first-order/notes.md
source_hash: "411a67ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Isaac Newton, 1701'de adını yazmadan bir sıcaklık ölçeği yayımladı. Bu yayında şu kuralı kullandı: sıcak bir cisim, ısısı ile çevresindeki havanın ısısı arasındaki farkla orantılı bir hızda ısı kaybeder [@newton1701]. Bu, @sec:foe-models kısmındaki soğuma yasasıdır. Yalnız Newton onu bir diferansiyel denklem olarak değil, sözle ve bir tabloyla ifade etti.

Jacob Bernoulli, Aralık 1695'te Acta Eruditorum okurlarından $a \, dy = yp \, dx + by^n q \, dx$ denklemini çözmelerini istedi. Bu istek, elastik eğri ve başka problemler üzerine yazdığı uzun bir makalenin sonundaydı [@bernoulli1695]. Gottfried Wilhelm Leibniz 1696'da denklemi doğrusal bir denkleme indirgeyebileceğini yanıtladı ama yerine koymayı göstermedi. $y^{1 - n}$ kuvvetiyle indirgemeyi Jacob kendisi verdi, kardeşi Johann ise 1697'de başka bir çözüm yayımladı. Adam Parker bu üç cevabı ve yöntemlerini izler [@parker2013]. @prop:foe-bernoulli içindeki yerine koyma Jacob'undur.

Jacopo Riccati 1724'te ikinci mertebeden bir diferansiyel denklemin mertebesinin nasıl düşürüleceğini inceledi ve bilinmeyenin karesini içeren birinci mertebeden bir denkleme ulaştı [@riccati1724]. @eq:foe-riccati genel denklemi bugün onun adını taşır. @thm:foe-riccati-linear ise bu denklemi ikinci mertebeden doğrusal denklemlere bağlar.

Leonhard Euler, 1768 tarihli Institutiones calculi integralis kitabının ilk cildinde, zamanının birinci mertebeden denklemler için yöntemlerini bir araya getirdi. Bu cildin bir bölümü denklemlerin integralini çarpanlarla alır [@euler1768]; bunlar @sec:foe-exact kısmındaki integrasyon çarpanlarıdır.

Carl Runge, 1895'te kareleme için orta nokta ve yamuk kurallarını diferansiyel denklemlere uyguladı [@runge1895]. Wilhelm Kutta, bir adımda dört eğim kullanan yöntemlerin koşullarını buldu. Bunların arasında @alg:foe-rk4 algoritmasındaki klasik yöntem de vardır [@kutta1901]. Ernst Hairer, Syvert Nørsett ve Gerhard Wanner bu hikâyeyi ve bu yöntemlerin sonraki teorisini anlatır [@hairer1993, Bölüm II].

@sec:foe-isoclines kısmındaki çitler, huniler ve ters huniler, birinci mertebeden denklemleri en başından resimlerle ve programlarla ele alan John Hubbard ile Beverly West'in kitabından gelir [@hubbard1991]. @sec:foe-phase-line ve @sec:foe-bifurcations kısımlarındaki faz doğrusu ve çatallanmalar, fizik ve biyolojiden modellerle Steven Strogatz'ın anlatımını izler [@strogatz2018, Bölüm 2 ve 3].

## Buradan nereye

Bölüm 2, daha yüksek mertebeden denklemleri birinci mertebeden sistemler olarak yazar ve sabit katsayılı doğrusal sistemleri çözer. Bölüm 3, sistemler için varlığı, tekliği ve maksimal çözümü ispatlar. Ayrıca faz doğrusunu $\mathbb{R}^n$ uzayına genelleyen akışı verir. Bölüm 4, çözümlerin verilerine pürüzsüz biçimde bağlı olduğunu ispatlar ve bunu @sec:foe-numerics kısmındaki yöntemlerin hatalarını sınırlamak için kullanır. Bölüm 5 ve 6, ikinci mertebeden doğrusal denklemleri inceler. Bunların arasında @ex:foe-airy örneğindeki Airy denklemi de vardır. Bölüm 9 ile 12 arası, düzlemde denge noktalarına ve kararlılıklarına döner. Orada faz doğrusu faz portresi olur. Eyer-düğüm ve dirgen çatallanmaları orada, iki boyut gerektiren Hopf çatallanmasıyla birlikte yeniden görünür. N10, çatallanma teorisini ve dinamiği daha ileri götürür. C1, sayısal yöntemleri adım denetimi ve katı problemlerle derinlemesine ele alır.

## Başka kitaplar

[@hubbard1991, Bölüm 1] önce yön alanını çizer ve niteliksel olguları ispatlamak için çitleri ve hunileri kullanır. Çok sayıda hesaplanmış resim verir. [@strogatz2018, Bölüm 2 ve 3] doğru üzerindeki akışları ve çatallanmalarını uygulamalarla birlikte verir. [@teschl2012, Bölüm 1] klasik çözüm yöntemlerini sıralar. Bunların arasında tam, Bernoulli ve Riccati denklemleri vardır. [@hirsch2013, Bölüm 1] avlanmalı lojistik denklemi ve onun çatallanmasını ele alır. [@hairer1993, Bölüm II] Runge-Kutta yöntemlerinin mertebe koşullarını ispatlar. Mathlib, bir fonksiyonun bir noktada türevi olduğunu `HasDerivAt` ile ifade eder. Bölümde kullanılan kurallar `HasDerivAt.mul`, `HasDerivAt.const_mul`, `HasDerivAt.exp` ve `Real.hasDerivAt_exp` kurallarıdır. Bir manifold üzerindeki otonom denklemin çözümü `IsIntegralCurve` ile ifade edilir. Lipschitz koşulu altında çözümlerin tekliği ise `ODE_solution_unique` ile verilir [@mathlib2026].
