---
title: Notlar
source: content/C1-numerical-analysis/11-multistep-methods/notes.md
source_hash: "cb1dd003"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

J. C. Adams, bugün adını taşıyan açık yöntemleri sıvı damlalarının biçimini hesaplamak için geliştirdi ve bu yöntemler 1883'te F. Bashforth'un bir kitabında yayımlandı [@bashforth1883]. F. R. Moulton 1926'da balistik problemleri için kapalı yöntemleri ekledi [@moulton1926] ve onları açık yöntemlerin düzeltici adımı olarak kullandı. W. E. Milne, öngörücü ve düzeltici çiftlerini yaygınlaştırdı; bunu @eq:lmm-milne hata kestirimi ve kendi adını ve Simpson'ın adını taşıyan 4. mertebeden yöntemle yaptı [@hairer1993, Kısım III.1]. C. F. Curtiss ve J. O. Hirschfelder 1952'de kimyasal kinetik denklemleri için geriye doğru türev formüllerini önerdi. Bu denklemlerin çözümlerinde, farklı büyüklük mertebelerindeki hızlarla sönen kısımlar vardır [@curtiss1952].

Genel teori 1956'da G. Dahlquist ile başladı [@dahlquist1956]. Dahlquist, tutarlı bir yöntemin ancak ve ancak sıfır kararlı olduğunda yakınsadığını ispatladı ve mertebe üzerindeki engeli buldu. P. Henrici, 1962 tarihli kitabında teoriyi standart biçimine kavuşturdu ve başlangıç değerleri ile yuvarlama için hata analizini verdi [@henrici1962]. C. W. Gear 1971'de, Adams ve BDF yöntemlerinin adımını ve mertebesini birlikte değiştiren, geniş ölçüde kullanılan ilk programı yazdı [@gear1971]. C. W. Cryer 1972'de BDF$k$ yönteminin yalnızca $k \le 6$ için sıfır kararlı olduğunu ispatladı [@cryer1972].

## Buradan nereye

Bölüm 12, bu bölümün yöntemlerini $y' = \lambda y$ denklemine uygular. Bunu $h \to 0$ yerine sabit bir $h \lambda$ ile yapar. Böylece mutlak kararlılık bölgeleri, ikinci Dahlquist engeli ve BDF yöntemlerinin neden katı problemlere uygun olduğu ortaya çıkar. N4 cildi, Adi Diferansiyel Denklemler, çözümlerin kendisini inceler. Adi diferansiyel denklemler için büyük programlar ve çizgiler yöntemiyle kısmi diferansiyel denklemler için pek çok program, katı olmayan problemlerde değişken mertebeli Adams yöntemlerini, katı problemlerde BDF yöntemlerini kullanır.

## Başka kitaplar

Hairer, Nørsett ve Wanner [@hairer1993, Bölüm III], çok adımlı yöntemleri değişken adımlar, Nordsieck biçimi ve engelin ispatıyla eksiksiz biçimde ele alır. Henrici [@henrici1962], hata analizinin klasik kaynağıdır. Iserles [@iserles2009] ile Süli ve Mayers [@suli2003] bu bölümün düzeyinde kısa girişler sunar. Butcher [@butcher2016] ise çok adımlı yöntemleri, genel doğrusal yöntemlerin daha geniş ailesi içinde Runge-Kutta yöntemlerinin yanına yerleştirir.
