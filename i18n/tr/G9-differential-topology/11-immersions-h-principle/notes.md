---
title: Notlar
source: content/G9-differential-topology/11-immersions-h-principle/notes.md
source_hash: "f7726115"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Whitney, @thm:hpri-whitney-graustein ile verilen teoremi 1937'de ispatladı [@whitney1937]. Orada teoremi ve dolaysız bir ispatını kendisine Graustein'ın önerdiğini söyler; bu da ikinci adı açıklar. Aynı makale bir eğrinin dönme sayısını eğrinin kendisiyle kesişmelerinden hesaplar.

Smale önce iki boyutlu kürenin daldırmalarını [@smale1959], sonra bütün kürelerin daha büyük boyutlu Öklid uzaylarındaki daldırmalarını sınıflandırdı [@smale1959b]. Her iki makale de 1959'da yayımlandı. $S^2$'nin $\mathbb{R}^3$ içindeki daldırmalarına ilişkin sonuç, kürenin içinin dışına çevrilebileceğini söyler, ama makale böyle bir çevirme göstermez. Aynı yıl Hirsch sınıflandırmayı, daha büyük boyutlu hedefler için, bütün manifoldlara genişletti [@hirsch1959].

Bir içini dışına çevirme göstermek ayrı bir problemdi. İlkleri elle tasarlandı. Arnold Shapiro, orta aşaması iki kez örtülen Boy yüzeyi olan bir çevirme buldu. Francis ve Morin bunu daha sonra betimledi [@francismorin1980]. Yüzeyin kendisi, projektif düzlemin 1903 tarihli bir daldırmasıdır [@boy1903]. Phillips 1966'da başka bir çevirmenin çizimlerini yayımladı [@phillips1966], Morin de orta aşaması dörtlü simetriye sahip olan bir çevirme buldu. @sec:hpri-computing kısmındaki formülün de bu simetriye sahip bir orta aşaması vardır ve formül, Bednorz ile Bednorz'un bir makalesini izler [@bednorz2019]. 1994'te Geometry Center'ın bir filmi, Thurston'ın bir fikrinden yola çıkarak, kıvrımlarla yapılan bir çevirme gösterdi. Sullivan'ın derlemesi [@sullivan1999] bu hikâyeyi resimlerle anlatır.

Phillips, açık manifoldların batırmaları üzerine teoremi 1967'de ispatladı [@phillips1967]. Nash'in 1954 tarihli makalesi [@nash1954] ve Kuiper'in 1955 tarihli makalesi [@kuiper1955] bunların hepsinden eskidir ve küçük, hızlı dalgaları daha o zaman kullanır. Ortak fikri Gromov gördü. Birinci mertebeden bağıntılar için dışbükey integrasyonu ortaya koydu [@gromov1973] ve 1986 tarihli kitabı standart kaynaktır [@gromov1986]. @prop:hpri-corrugation içindeki formül Theillière'e aittir [@theilliere2022]. Bu formül, Gromov'un ispatındaki bir koordinat çizgisi boyunca alınan integralin yerini alır.

## Buradan nereye

Düzlem eğrilerinin dönme sayısı G3'ün de konusudur; orada eğrilikle birlikte incelenir. G3, Bölüm 12'de yüzeylerin izometrik gömmelerini de ele alır. Orada pürüzsüz durum, @thm:hpri-nash-kuiper ile verilen $C^1$ durumunun esnek olduğu birçok durumda katıdır. G36, esnek ve katı problemler arasındaki sınırı ele alır; ana alanı simplektik manifoldlar ve kontakt manifoldlardır.

Bu kitapta bu bölüm bir uç noktadır: Bölüm 9 ve 10 onu kullanmaz. Eliashberg ve Mishachev'in kitabındaki, h-ilkesinin holonomik yaklaşımla ispatı, @sec:hpri-flexible kısmındaki teoremlere giden ikinci bir yoldur.

Van Doorn, Massot ve Nash, @thm:hpri-ample ile verilen teoremin yerel bir biçimini, vektör uzayları arasındaki dönüşümler için ve parametrelerle, Lean'de ispatladı ve kürenin içini dışına çevirmeyi bundan elde etti [@massotnashvandoorn2023]. Onların ispatı da bizimki gibi Theillière'in kıvrımını kullanır. 2026'da proje global teoremi de içerir. Bu teorem Mathlib'in bir parçası değildir [@mathlib2026]. Mathlib'de böyle bir ispatın ihtiyaç duyduğu dışbükey örtüler, birimin ayrışımları ve integraller vardır; manifoldların daldırmaları da vardır. Jetler, bağıntılar ve düzenli homotopiler ise yoktur.

## Başka kitaplar

Eliashberg ve Mishachev [@eliashberg2002] bundan sonra okunacak en iyi kitaptır: kısadır, birçok resim ve uygulama içerir. Gromov [@gromov1986] bir araştırma monografisidir ve okuması zordur. Hirsch [@hirsch1976], daldırmalarla yaklaşımı kitabında, Bölüm 2'de, h-ilkesi olmadan ispatlar.
