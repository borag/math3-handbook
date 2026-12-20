---
title: Notlar
source: content/G3-curves-and-surfaces/01-space-curves/notes.md
source_hash: "4eab213c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

On sekizinci yüzyılda uzaydaki eğrilere çift eğrilikli eğriler deniyordu, çünkü bu eğriler aynı anda iki düzlemden uzaklaşarak bükülür. Michel-Ange Lancret bu eğriler üzerine bir tebliği 1802'de okudu, tebliğ 1806'da basıldı [@lancret1806]. Bu tebliğde, teğeti sabit bir doğrultuyla sabit bir açı yapan eğrileri anlattı. Bunlar @thm:scv-lancret teoremindeki genel helislerdir.

Hareketli çatı yarım yüzyıl sonra geldi. Jean Frédéric Frenet, 1847 tarihli tezinde teğetin, asal normalin ve binormalin kosinüslerinin türevlerini yazdı ve 1852'de bir özet yayımladı [@frenet1852]. Joseph Alfred Serret aynı formülleri bağımsız olarak buldu ve 1851'de yayımladı [@serret1851] (@exr:scv-frenet-paper, @exr:scv-serret-paper). Frenet'nin makalesi, @thm:scv-spherical teoremindeki oskülatör kürenin merkezini de içerir. Joseph Bertrand 1850'de hangi eğrilerin asal normallerini ikinci bir eğriyle paylaştığını sordu ve @exr:scv-bertrand alıştırmasındaki, eğrilikler arasındaki doğrusal bağıntıyı buldu [@bertrand1850].

Bu makalelerde eğrilik ve burulma bir eğriyi belirler, çünkü Frenet denklemleri çatıyı adım adım belirler. Bunun ispatı için diferansiyel denklemlerin çözümlerinin varlığı ve tekliği üzerine bir teoreme ihtiyaç vardır. Émile Picard, ardışık yaklaşımlar yöntemini 1890'da verdi [@picard1890]. Ernst Lindelöf, yöntemin yakınsadığı aralığı 1894'te genişletti [@lindelof1894]. @thm:scv-linear-ode için verdiğimiz ispat onlarındır ve doğrusal bir sisteme uygulanmıştır.

## Buradan sonrası

Bölüm 2 düzlemde kalır. Orada eğriliğin bir işareti vardır ve kapalı bir eğrinin dönme indeksi vardır. Bölüm 5, bir yüzeyin nasıl büküldüğünü, üzerindeki eğrilerin normal eğriliğiyle ölçer. Bölüm 7, yüzeyler için bir temel teoremin teklik iddiasını ispatlar. Bu, Bonnet teoremidir ve @thm:scv-fundamental teoreminin benzeridir. Verilerin sağlaması gereken koşul Gauss ve Codazzi denklemleridir. Bölüm 8, bir yüzey üzerindeki bir eğrinin eğriliğini geodezik bir kısma ve normal bir kısma ayırır, $\kappa^2 = \kappa_g^2 + \kappa_n^2$, ve geodezik denklemlerini @sec:scv-numeric kısmındaki yöntemle çözer. N4, doğrusal sistemleri ve onların sayısal çözümünü genel olarak ele alır. G8 ise Riemann geometrisinde hareketli çatıları kullanır.

## Başka kitaplar

[@docarmo2016, Kısım 1-5 ve 1-6] temel teoremi ifade eder ve kanonik formu verir. Bertrand eğrileri, involütler ve küresel eğriler üzerine alıştırmaları vardır. [@pressley2010, Bölüm 2] uzay eğrilerini birçok çözümlü örnekle ele alır. [@montiel2009, Bölüm 1] düzlem ve uzay eğrilerini, daha çok teorem isteyen bir okur için daha hızlı bir tempoyla ele alır. Mathlib'de `Fin 3 → R` vektörlerinin `crossProduct` vektörel çarpımı ve özdeşlikleri ile `Matrix.orthogonalGroup` ve `Matrix.specialOrthogonalGroup` ortogonal ve özel ortogonal grupları vardır [@mathlib2026].
