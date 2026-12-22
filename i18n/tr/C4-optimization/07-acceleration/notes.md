---
title: Notlar
source: content/C4-optimization/07-acceleration/notes.md
source_hash: "26ae9f41"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

B. Polyak, ağır top yöntemini 1964'te ortaya koydu [@polyak1964]. Yöntemi, sürtünmeli bir cismin hareketinden türetti, hızını kuadratik fonksiyonlarda ispatladı ve aynı hızı, Hesse matrisi pozitif tanımlı olan pürüzsüz bir fonksiyonun bir minimumunun yakınında da ispatladı. Doğrusal sistemlerde C3'teki Chebyshev yinelemesi, her adımda değişen katsayılarla aynı çarpana birkaç yıl önce ulaşmıştı.

A. Nemirovski ve D. Yudin, 1979'da Rusça yayımlanan bir kitapta dışbükey problemlerin karmaşıklığı üzerine bir teori kurdu [@nemirovski1983]. Fonksiyon hakkında yalnızca değerleri ve gradyanları aracılığıyla bilgi edinen bir yöntem modeli belirlediler ve böyle her yöntem için geçerli olan alt sınırları ispatladılar. Pürüzsüz dışbükey fonksiyonlarda sınır $1/k^2$ mertebesindedir ve o dönemin hiçbir basit gradyan yöntemi ona ulaşamıyordu. Y. Nesterov, ona ulaşan bir yöntemi 1983'te buldu [@nesterov1983]. Yöntemi @sec:nest-method içindeki $t_k$ dizisini kullanır ve adımı yarıya bölerek bulur, bu yüzden $L$'ye ihtiyaç duymaz. Kitabı [@nesterov2018], @sec:nest-lower-bounds içindeki en kötü fonksiyonları, sabit momentumlu yöntemi ve ispatlarının arkasındaki kestirim dizilerini verir.

A. Beck ve M. Teboulle, yöntemi 2009'da proksimal bir adımla yazdı ve ona FISTA adını verdi [@beck2009]. $t_k$ dizisini ve kısa bir ispatı içeren bu biçim, yöntemi sinyal işlemede ve istatistikte standart bir araç hâline getirdi. B. O'Donoghue ve E. Candès, yöntemin kuvvetli dışbükey fonksiyonlardaki dalgalanmalarını, sürtünmesi çok az olan bir kütlenin salınımı olarak açıkladı ve değer yükseldiğinde yeniden başlatmayı önerdi [@odonoghue2015]. W. Su, S. Boyd ve E. Candès, adım sıfıra yakınsarken yöntemin $\ddot x + (3/t) \dot x + \nabla f(x) = 0$ diferansiyel denklemini izlediğini gösterdi [@su2016]. L. Lessard, B. Recht ve A. Packard, yöntemleri kontrol teorisinin geri beslemeli sistemleri olarak inceledi ve ağır topun üzerinde bir döngüye girdiği tek değişkenli fonksiyonu buldu [@lessard2016]. Araçları olan integral kuadratik kısıtlar, bir yöntemin hızını küçük bir yarı tanımlı programın çözümüyle bulur. O. Devolder, F. Glineur ve Y. Nesterov, hızlı yöntemlerin kesin olmayan bir gradyanın hatalarını biriktirdiğini, gradyan inişinin ise biriktirmediğini gösterdi [@devolder2014]. Hatalar varken en iyi yöntem, hız ile sağlamlık arasında bir denge kurar.

## Buradan nereye

Bölüm 8 ikinci türevleri kullanır. Newton yöntemi, bir minimumun yakınında $\kappa$'ya bağımlılığı ortadan kaldırır. Bölüm 10, Nesterov yöntemine bir proksimal adım ekler ve lasso için FISTA'yı, @prop:nest-lyapunov içindeki Lyapunov fonksiyonuyla ve uyarlamalı yeniden başlatmayla birlikte elde eder. Bölüm 11 gradyanı rastgele bir kestirimle değiştirir. Oradaki uyarlamalı yöntemler bir momentum terimi tutar ve @sec:nest-restart kısmının gradyandaki hatalar için söylediği gibi, gürültü hızlandırmanın kazandırabileceklerini sınırlar. Momentumlu yöntemler sinir ağlarının eğitiminde standart yöntemlerdir; bu problemler dışbükey olmadığından bu bölümün teorisi bu kullanımı kapsamaz.

## Başka kitaplar

Y. Nesterov [@nesterov2018, Bölüm 2], alt sınırları ve hızlandırılmış yöntemlerin hızlarını kestirim dizileriyle ispatlar. B. Polyak [@polyak1987], ağır topu ve onun yerel analizini ele alır. A. Beck [@beck2017], FISTA'nın ve çeşitlerinin hızını bütün ayrıntılarıyla ispatlar. J. Nocedal ve S. Wright [@nocedal2006, Bölüm 5], eşlenik gradyan yöntemini ve doğrusal olmayan çeşitlerini anlatır; @sec:nest-link-c1 bu yöntemleri momentumla karşılaştırır.
