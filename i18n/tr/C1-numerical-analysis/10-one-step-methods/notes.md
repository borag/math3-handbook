---
title: Notlar
source: content/C1-numerical-analysis/10-one-step-methods/notes.md
source_hash: "cffead7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

L. Euler, 1768 tarihli integral hesabı ders kitabında diferansiyel denklemler için küçük adımlar yöntemini anlattı [@euler1768]. A. L. Cauchy daha sonra çözümlerin var olduğunu ispatlamak için Euler çokgenlerini kullandı. É. Picard, 1890'da ardışık yaklaşımla varlığı ispatladı [@picard1890], E. Lindelöf ise 1894'te Lipschitz koşullu biçimi verdi [@lindelof1894]. Koşul, 1864'te onu bir Fourier serisi çalışmasında kullanan R. Lipschitz'in adını taşır [@lipschitz1864]. T. H. Grönwall'ın eşitsizliği ise 1919 tarihlidir [@gronwall1919].

C. Runge, 1895'te kuadratürün orta nokta ve yamuk kurallarını diferansiyel denklemlere taşıdı. Bunu, adımın içindeki noktalarda alınan eğimlerle yaptı [@runge1895]. K. Heun 1900'de 3. mertebeden yöntemler verdi. W. Kutta ise 1901'de 4. mertebeye kadar olan koşulları ve klasik yöntemi türetti [@kutta1901; @hairer1993, Kısım II.1]. Altmış yıl boyunca daha yüksek mertebeli koşullar uzun hesaplarla bulundu. J. C. Butcher, 1963'te köklü ağaçlar ve bugün onun adını taşıyan tabloyla bunlara bir düzen getirdi [@butcher1963]. 1964'te de 5. mertebenin 6 aşama gerektirdiğini ispatladı [@butcher1964]. Hata kestirimi veren çiftler 1960'larda ortaya çıktı; J. R. Dormand ve P. J. Prince'in 1980 tarihli çifti [@dormand1980] bugün birçok programda varsayılan yöntemdir, MATLAB'ın `ode45` fonksiyonu ve SciPy'deki `solve_ivp` fonksiyonunun varsayılan yöntemi de bunlar arasındadır.

Taylor yöntemleri, Taylor katsayılarını $f$ için yazılmış programdan hesaplayan otomatik türev alma ile pratik hâle geldi [@griewank2008]. Uzun zamanlı davranışın yalnızca mertebeye değil, yapıya da bağlı olduğu kavrayışı, 1990'larda geometrik integrasyon alanına yol açtı [@hairer2006].

## Buradan nereye

Bölüm 11, aşamalar yerine daha önceki birkaç değeri kullanan çok adımlı yöntemleri kurar ve tutarlılıkla kararlılığın birlikte yakınsamayı verdiğini söyleyen Dahlquist teoremini ispatlar. Bölüm 12, @sec:osm-long-time kısmında karşımıza çıkan $R(z)$ kararlılık fonksiyonunu inceler, @eq:osm-stiff-example gibi katı problemleri açıklar ve hangi kapalı Runge-Kutta ve çok adımlı yöntemlerin bunlara uygun olduğunu gösterir. N4 cildi, Adi Diferansiyel Denklemler, çözümlerin kendisini inceler: varlıklarını, kararlılıklarını ve denge noktaları yakınındaki davranışlarını. Kısmi diferansiyel denklemler için sayısal yöntemler, çizgiler yöntemiyle bir kısmi diferansiyel denklemi büyük bir adi denklem sistemine dönüştürür, sonra bu bölümün ve sonraki iki bölümün yöntemlerini kullanır.

## Başka kitaplar

Hairer, Nørsett ve Wanner [@hairer1993], katı olmayan problemler için standart kaynaktır; mertebe koşullarını, ağaç teorisini ve adım uzunluğu kontrolünü eksiksiz işler. Butcher [@butcher2016], Runge-Kutta yöntemlerini, onların modern teorisinin kurucusunun kaleminden derinlemesine ele alır. Iserles [@iserles2009] ile Süli ve Mayers [@suli2003], bu bölümün düzeyinde kısa ve açık girişler sunar. Hairer, Lubich ve Wanner [@hairer2006], geometrik integrasyon ve simplektik yöntemler üzerine temel kitaptır.
