---
title: Notlar
source: content/C1-numerical-analysis/12-stiffness/notes.md
source_hash: "4900f0f1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

C. F. Curtiss ve J. O. Hirschfelder, katılığı 1952'de kimyasal kinetik denklemlerinde fark etti [@curtiss1952]. Açık yöntemlerin pürüzsüz çözümlerde çok küçük adımlar attığını gördüler ve çare olarak geriye doğru türev formüllerini önerdiler. H. H. Robertson'ın 1966 tarihli tepkime sistemi [@robertson1966] standart test problemi oldu.

G. Dahlquist teoriyi 1963'te biçimlendirdi [@dahlquist1963]. A-kararlılığı tanımladı, yamuk yönteminin bu özelliğe sahip olduğunu gösterdi ve hata sabiti üzerindeki sınırla ikinci engeli ispatladı. 1964'te J. C. Butcher kapalı Runge-Kutta yöntemlerini ve $2 s$ mertebeli Gauss yöntemlerini inceledi [@butcher1964a] ve yüksek mertebeli A-kararlı yöntemler mümkün oldu. O. Widlund, engelin dışarıda bıraktığı çok adımlı yöntemler için 1967'de A($\alpha$)-kararlılığı ortaya koydu [@widlund1967]. C. W. Gear'ın 1971 tarihli kodu BDF yöntemlerinin mertebesini ve adımını değiştirdi ve onları katı problemler için standart araç yaptı [@gear1971].

1978'de G. Wanner, E. Hairer ve S. P. Nørsett mertebe yıldızlarını ortaya koydu [@wanner1978]. Bunlarla $e^{z}$ fonksiyonunun hangi Padé yaklaşımlarının A-kararlı olduğuna karar verdiler ve engeller için yeni ispatlar buldular. Hairer ve Wanner, teoriyi ve 5. mertebeden Radau IIA kodunu da içeren kodları kitaplarında bir araya getirdi [@hairer1996].

## Buradan nereye

N4 cildi, Adi Diferansiyel Denklemler, bu bölümün hesapladığı denklemlerin çözümlerini inceler. Büyük katı sistemlerin çoğu, @eq:stf-heat örneğinde olduğu gibi, çizgiler yöntemiyle kısmi diferansiyel denklemlerden gelir. C10 cildi, Sayısal KDD, bu yolu izler. Orada ayrık operatörün özdeğerleri ızgaranın inceliğiyle birlikte büyür ve bu bölümdeki bölgeler hangi zaman adımlarına izin verildiğine karar verir. Kapalı bir yöntemin her adımı büyük bir doğrusal denklem sistemi çözer ve C3 cildi, Sayısal Doğrusal Cebir, bu sistemler için, Bölüm 8'de başlanan yinelemeli yöntemleri ele alır.

## Başka kitaplar

Hairer ve Wanner [@hairer1996, Bölüm IV ve V], engellerin ispatları, mertebe yıldızları, kapalı Runge-Kutta yöntemleri teorisi ve üretim kodlarının ayrıntılarıyla standart başvuru kaynağıdır. Iserles [@iserles2009], mertebe yıldızları dâhil, bu bölümün düzeyinde açık bir anlatım sunar. Süli ve Mayers [@suli2003], başlangıç değer problemleri bölümlerinde kararlılık bölgelerini ele alır ve Butcher [@butcher2016], Runge-Kutta ve genel doğrusal yöntemlerin kararlılığını derinlemesine inceler.
