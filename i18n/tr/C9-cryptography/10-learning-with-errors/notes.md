---
title: Notlar
source: content/C9-cryptography/10-learning-with-errors/notes.md
source_hash: "09a1c184"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Minkowski, sayıların geometrisini, ilk parçası 1896'da yayımlanan ve ana aracı dışbükey cisim teoremi olan bir kitapta kurdu [@minkowski1896]. Blichfeldt, parçaları tek bir hücreye taşıma ilkesini 1914'te buldu [@blichfeldt1914]. Yirminci yüzyılın büyük bölümünde kafesler sayı teorisine hizmet etti ve algoritmaları küçük boyutlar içindi.

1982 tarihli LLL algoritması bunu değiştirdi. Lenstra, Lenstra ve Lovász onu, rasyonel katsayılı polinomları çarpanlarına ayırmak için tasarladı ve algoritma her boyutta bir tabanı polinom zamanda indirger [@lenstralenstralovasz1982]. Babai 1986'da en yakın düzlem algoritmasını ekledi [@babai1986]. Sonraki yıllarda LLL bir saldırı aracı oldu, önce sırt çantası şifrelerine, sonra zayıf nonce'lu imzalara karşı. Howgrave-Graham ve Smart, Kısım 10.3'ün saldırısını 2001'de DSA için verdi [@howgravegraham2001].

Dönüm noktası 1996'da geldi: Ajtai, SIS'in rastgele örneklerde, en kötü durumdaki bir kafes problemi kadar zor olduğunu ispatladı [@ajtai1996]. Ajtai ve Dwork bu tür bir ispatın üzerine bir şifre kurdu; Hoffstein, Pipher ve Silverman ise böyle bir ispatı olmayan özel kafesler üzerinde hızlı bir şifre olan NTRU'yu önerdi. Peikert'in derlemesi iki hikâyeyi de anlatır [@peikert2016, Kısım 3.1 ve 3.2]. Micciancio ve Regev düzleştirme parametresini tanıttı ve onu indirgemeleri daha sıkı hâle getirmek için kullandı [@micciancioregev2007].

Regev 2005'te hatalarla öğrenmeyi tanımladı ve zorluğunu bir kuantum indirgemesiyle ispatladı; dergi sürümü 2009'da çıktı [@regev2009]. Onun şifresi Kısım 10.6'daki şifre, ispatı da Kısım 10.8'deki ispattır. Peikert 2009'da GapSVP için, modülü boyuta göre üstel olan klasik bir indirgeme verdi [@peikert2009]. Shor algoritmasına [@shor1997] karşı ayakta kalan bir şifre arayışı sonra LWE'yi pratik hâle getirdi. NIST 2024'te, güvenliği LWE'nin modüller üzerindeki bir biçimine dayanan bir standart olan ML-KEM'i yayımladı [@fips203].

## Buradan nereye

Bölüm 11, Regev şemasını standartlara dönüştürür. $A$ matrisinin yerine $\mathbb{Z}_q[x]/(x^{256} + 1)$ halkası üzerinde matrisler koyar, böylece bir anahtar megabaytlar değil kilobaytlar tutar. Bir polinomun her katsayısında bir bit olmak üzere her defasında 256 bit şifreler; bu, @exr:latw-many-bits alıştırmasındaki sırlar matrisine yakın bir düşüncedir. Ayrıca @pit:latw-regev-malleable içinde betimlenen değişiklikler nedeniyle, seçilmiş şifreli metinlere karşı bir dönüşüm ekler. Bölüm 11'in imzaları aynı halkalar üzerindeki SIS ve LWE'ye dayanır.

Peikert derlemesini yazdığında iki soru açıktı [@peikert2016, Kısım 7.1]. Kuantum indirgemesinin yaptığı her şeyi yapan klasik bir indirgeme var mıdır? Peikert'inki yalnızca GapSVP için işler ve büyük bir modül gerektirir. Halkaların ve modüllerin fazladan yapısı yeni saldırılara kapı açar mı? En kötü durum teoremleri $n/\alpha$ mertebesinde bir çarpandan söz eder; standartların parametreleri ise teoremlerden değil, LLL'nin daha güçlü akrabaları olan, bilinen en iyi saldırılardan gelir.

## Başka kitaplar

[@peikert2016, Kısım 2, 4 ve 5] kafesleri, SIS'i, LWE'yi ve yapıları, indirgemeleri bu bölümden daha ayrıntılı vererek ele alır. [@miccianciogoldwasser2002, Bölüm 1 ve 2] kafesler hakkındaki temel olguları ve LLL algoritmasını özenle ispatlar, sonraki bölümler zorluk sonuçlarını ispatlar. [@katzlindell2020, Kısım 14.3] kuantum bilgisayarların olduğu bir dünya için açık anahtarlı şifrelemeyi, Bölüm 1'in oyunlarının diliyle ele alır. [@bonehshoup2023, Bölüm 17] kafeslerden elde edilen kriptografi üzerine daha uzun bir derstir. [@cassels1997] sayıların geometrisi üzerine klasik metindir.
