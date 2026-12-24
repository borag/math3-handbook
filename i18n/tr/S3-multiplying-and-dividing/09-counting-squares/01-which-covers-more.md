---
title: Hangisi daha çok yer kaplıyor?
source: content/S3-multiplying-and-dividing/09-counting-squares/01-which-covers-more.md
source_hash: "8a9cef0f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim, @fig:csq-cover içindeki gibi aynı büyüklükte kare karolarla iki şekil yapıyor. (a) şekli uzun ve incedir, (b) şekli ise L biçimindedir. Hangi şekil masanın daha çok yerini kaplıyor? Görmek için karoları sayın. (a) şeklinde 9 karo, (b) şeklinde 10 karo var. Demek ki (b) şekli daha çok yer kaplıyor.

::: figure fig:csq-cover {fig=s3-csq-cover width=0.9}
Aynı büyüklükte karolardan yapılmış iki şekil: (a) 9 karo; (b) 10 karo.
:::

İki şekli karşılaştırmak için her zaman birini ötekinin üstüne koyamazsınız. Ama her şekli aynı büyüklükte karelerle kaplayabilir ve kareleri sayabilirsiniz.

::: proposition prop:csq-compare (Aynı büyüklükteki kareleri sayın)
İki şekli karşılaştırmak için her şekli, boşluk ve üst üste binme olmadan, aynı büyüklükte karelerle kaplayın. Daha çok kareye ihtiyaç duyan şekil daha çok yer kaplar.
:::

::: proof (Neden işe yarar)
Her kare masanın aynı miktarını kaplar. Daha çok karesi olan şeklin bu aynı miktarlardan daha çoğu vardır, bu yüzden daha çok yer kaplar. Bir boşluk, şeklin bir parçasını sayımın dışında bırakır. Üst üste binme ise bir parçayı iki kez sayar.
:::

::: example ex:csq-floors (İki zemin)
Mutfağın zemininde 30 kare karo, banyonun zemininde aynı büyüklükte 24 karo var. Mutfak zemini daha büyüktür, çünkü 6 karo daha fazla gerekir.
:::

::: pitfall pit:csq-two-sizes (İki büyüklükte kareler)
Eren bir kitabı büyük karelerle, başka bir kitabı küçük karelerle kaplıyor. 8 büyük kare ve 20 küçük kare sayıyor ve ikinci kitabın daha büyük olduğunu söylüyor. Bu doğru bir karşılaştırma değildir. Küçük kare, büyük kareden daha az yer kaplar. İki kitap için de aynı büyüklükte kareler kullanın.
:::

::: check chk:csq-cover
1. Bir şekilde 12 kare, başka bir şekilde aynı büyüklükte 15 kare var. Hangi şekil daha çok yer kaplar?
2. Kareli kâğıda 5 kareden oluşan iki farklı şekil çizin. Biri ötekinden daha çok yer kaplıyor mu?
3. Karelerin arasında neden boşluk olmamalıdır?
:::
