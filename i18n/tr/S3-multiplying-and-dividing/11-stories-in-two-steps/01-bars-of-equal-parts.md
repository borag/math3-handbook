---
title: Eşit parçalardan oluşan bir şerit
source: content/S3-multiplying-and-dividing/11-stories-in-two-steps/01-bars-of-equal-parts.md
source_hash: "27f66e7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kim 4 paket çıkartma alıyor. Her pakette 6 çıkartma var. Kim kaç çıkartma alıyor? Bütün çıkartmalar için tek bir şerit çizin. Şeridi, her paket için bir parça olacak biçimde, aynı uzunlukta 4 parçaya bölün ve her parçanın içine 6 yazın. Bütün bilinmiyor, bu yüzden @fig:tws-equal (a) içindeki gibi şeridin üstüne bir soru işareti yazın. Şerit 6'şar olan 4 grubu gösterir, bu yüzden bütün $4 \times 6 = 24$ çıkartmadır.

::: figure fig:tws-equal {fig=s3-tws-equal width=1}
Eşit parçalardan oluşan iki şerit. (a) 6'şar çıkartmalı 4 paket: bütün bilinmiyor. (b) 5 eşit parçaya bölünen 30 cm'lik bir kurdele: bir parça bilinmiyor.
:::

Eşit parçalardan oluşan bir şerit ters yönde de işe yarar. Eren'in 30 cm uzunluğunda bir kurdelesi var. Onu aynı uzunlukta 5 parçaya kesiyor. Şimdi bütün biliniyor ama @fig:tws-equal (b) içindeki gibi bir parçanın büyüklüğü bilinmiyor. 5 parça 30 cm'yi adil biçimde paylaşır, bu yüzden her parça $30 \div 5 = 6$ cm uzunluğundadır.

::: proposition prop:tws-equal-parts (Eşit parçalardan oluşan bir şerit)
Bir şerit eşit parçalara bölündüğünde bütün, parça sayısı ile bir parçanın büyüklüğünün çarpımıdır. Bütünü ve parça sayısını biliyorsanız bir parçanın büyüklüğü, bütünün parça sayısına bölünmesiyle bulunur.
:::

::: proof (Neden işe yarar)
Şeridin eşit parçaları eşit gruplardır, her parça için bir grup. Bu yüzden bütün, grup sayısı ile her grubun büyüklüğünün çarpımıdır (@prop:eqg-times-meaning). Bölme, çarpmayı geri alır (@prop:shr-tables), bu yüzden bütünü parça sayısına bölmek bir parçanın büyüklüğünü verir.
:::

::: example ex:tws-bottles (Kaç parça?)
Bir sürahide 12 litre meyve suyu var. Canan onu 2'şer litrelik şişelere dolduruyor. Kaç şişe dolduruyor? Burada bütün 12, bir parçanın büyüklüğü 2'dir ama parça sayısı bilinmiyor. Şunu sorun: 2'şer olan kaç grup 12 eder? $12 \div 2 = 6$ şişe. Şeritle kontrol edin: 2'şer olan 6 parça $6 \times 2 = 12$ eder.
:::

::: pitfall pit:tws-cuts (Kesikleri değil, parçaları sayın)
Eren, 4 eşit parçalı bir şerit istiyor. Şeridin üzerine 4 çizgi çiziyor ve 5 parça elde ediyor. Bir şeridi 4 parçaya bölmek için içine 3 çizgi çizin. Şeridin iki ucu zaten vardır. Çizgileri çizdikten sonra parçaları sayın.
:::

::: check chk:tws-equal
1. Bir dükkânda 7'şer kalemli 5 kutu var. Bir şerit çizin ve kalem sayısını bulun.
2. Bir çiftçi 24 kg pirinci kütleleri aynı olan 3 torbaya koyuyor. Bir şerit çizin ve bir torbanın kütlesini bulun.
3. Bir şeridi 6 eşit parçaya bölmek için içine kaç çizgi çizersiniz?
:::
