---
title: Liquid Tensor Experiment
source: content/F4-formal-mathematics/10-large-projects/03-blue-lte.md
source_hash: "117a4399"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Lean'deki ilk büyük proje eski bir teoremi kontrol etmedi. Yazarının kendisinin de emin olmadığı yeni bir teoremi kontrol etti.

## Meydan okuma

Dustin Clausen ile Peter Scholze, cebiri topolojiyle karıştıran matematik alanları için yeni bir temel olan yoğunlaştırılmış matematiği kurdular. Merkezî teoremlerinden biri sıvı gerçek vektör uzayları hakkındadır. İspatı uzun ve inceydi ve onu baştan sona okuyan çok az kişi vardı. 5 Aralık 2020'de Scholze, Kevin Buzzard'ın bloguna bir meydan okuma yazdı: bu teoremi bir ispat asistanında kontrol edin [@scholze2022]. Ayrıntılara bakmaya kimsenin cesaret edemediğini ve kendisinin hâlâ küçük şüpheleri olduğunu yazdı. Bu şüpheleri bir makinenin gidermesini istedi. Bu meydan okumaya Liquid Tensor Experiment (Sıvı Tensör Deneyi) adını verdi.

Lean topluluğu işi üstlendi. Çalışmayı Johan Commelin yönetti, ikinci ana yazar Adam Topaz'dı. Scholze'nin ders notlarından yola çıkarak ispatın bir blueprint'ini yazdılar ve onu düğümlere böldüler. Projenin iki yarısı vardı. İlk hedef, notlardaki Teorem 9.4'tü. Bu, ana teoremden başka nesneler hakkında teknik bir önermedir ve Scholze onu yeterince güçlü bir basamak olarak görüyordu. İkinci yarının, Teorem 9.4'ün ana teoremi gerektirdiğini göstermesi gerekiyordu. Ekip Teorem 9.4'ü 28 Mayıs 2021'de ispatladı [@leanliquid2022].

## İspat ne öğretti

5 Haziran 2021'de Scholze ilk yarım yıl hakkında yazdı [@scholze2021]. En zor kısım artık kontrol edilmişti ve o, biçimsel çalışmadan bir şeyler öğrenmişti. Kâğıttaki ispat, kurmadığı bir nesneyi kullanıyordu: Breen ile Deligne'in bir çözümlemesini. Commelin onu atlamanın bir yolunu buldu ve bu, argümanın geri kalanını daha açık ve daha temel hâle getirdi. Scholze ayrıca Lean'in bir asistan gibi çalıştığını söyledi: ayrıntıları o takip ediyordu, böylece insanlar fikirler üzerinde düşünebiliyordu.

İkinci yarı, bütün teoremin ifade edilip ispatlanabilmesi için yoğunlaştırılmış değişmeli grupları ve onların homolojik cebirini kurdu. 14 Temmuz 2022'de proje, meydan okumadan bir buçuk yıl sonra tamamlandı [@commelin2022]. @fig:blue-lte-growth içindeki resim çalışma sırasında deponun boyutunu gösterir.

::: figure fig:blue-lte-growth {fig=f4-blue-lte-growth width=1.0}
Liquid Tensor Experiment'in Lean dosyalarındaki satır sayısı, Aralık 2020'den Ağustos 2022'ye kadar her ayın sonunda, bin satır biriminde. İşaretler, 28 Mayıs 2021'deki Teorem 9.4 ispatını ve 14 Temmuz 2022'deki projenin sonunu gösterir. Veriler deponun geçmişinden alınmıştır.
:::

Eğri yalnızca yukarı gitmez. Haziran 2021'de, ilk hedeften sonra dosyalar yaklaşık 4000 satır kaybetti. Sonra boyut, kâğıttaki ispatı birkaç düzine sayfa olan bir teorem için neredeyse 100 000 satıra çıktı. Bu satırların çoğu, ispatın ihtiyaç duyduğu ve Mathlib'de henüz bulunmayan genel teoridir.

## Neyi değiştirdi

Commelin ile Topaz yöntemlerini sonradan anlattılar [@commelin2024]. Ana teoremi Lean'de erkenden ifade ettiler ve her büyük parçayı ispatından önce ifade ettiler. Tam bir biçimsel önermesi olan bir parça bir soyutlama sınırıdır: insanlar onu nasıl kullanıldığını bilmeden ispatlayabilir, başkaları da ispatlanmadan önce onu kullanabilir. Önerme, bir parçanın ne vermesi gerektiğini, bir programın belirtimi gibi belirler ve sınırın iki yanındaki insanlar aynı anda çalışabilir. Blueprint bu sınırları görünür kıldı.

Proje birçok matematikçinin bakışını da değiştirdi. Ondan önce, bir ispat asistanının bir alanın en ön saflarındaki araştırmayı ele alabileceğini düşünen azdı. Haziran 2021'deki haberler projeyi Lean topluluğunun çok dışında duyurdu ve bu bölümün sonraki projeleri onun yöntemleri üzerine kuruldu.

::: check chk:blue-lte
1. Scholze kendi teoreminin biçimsel bir ispatını neden istedi?
2. Teorem 9.4 neden iyi bir ilk hedefti?
3. Bu kısmın sözleriyle, soyutlama sınırı nedir?
:::
