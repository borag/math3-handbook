---
title: Notlar
source: content/G4-manifolds/12-lie-groups/notes.md
source_hash: "609228f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hamilton kuaterniyonları 16 Ekim 1843'te buldu ve ertesi yıl yayımladı [@hamilton1844]. Rodrigues, dönmelerin bileşkesini yarım açılarla 1840'ta zaten vermişti [@rodrigues1840]. Bu, kuaterniyon kullanmadan elde edilen @exr:lgp-rodrigues1840 içindeki formüldür. $v \mapsto q v \bar{q}$ dönüşümünü kısa süre sonra Cayley ve Hamilton fark etti. Bu dönüşüm, @thm:lgp-su2-so3 ile verilen çift örtüyü sağlar.

Lie, diferansiyel denklemlerin simetrilerinden yola çıktı. Engel ile birlikte yazdığı üç ciltlik eserin ilki [@lie1888], dönüşüm gruplarını infinitezimal üreteçleri aracılığıyla inceler. Bu üreteçler @eq:lgp-generator içindeki alanlardır. Eser, üreteçlerin parantez altında kapalı bir uzay gerdiğini ispatlar. Lie için grup yerel bir nesneydi ve birim eleman yakınındaki fonksiyonlarla verilirdi. Killing, $\mathbb{C}$ üzerindeki basit Lie cebirlerini bir dizi makalede sınıflandırdı [@killing1888]. Cartan ise sınıflandırmayı 1894 tarihli tezinde tamamladı ve düzeltti. Hawkins bu yılların hikâyesini anlatır [@hawkins2000].

Global bakış daha sonra geldi. Cartan'ın 1930 tarihli derlemesi [@cartan1930] Lie gruplarını manifoldlar olarak ele alır ve bir Lie grubunun her kapalı alt grubunun bir Lie grubu olduğunu ispatlar. Bu, @sec:lgp-closed-subgroups kısmındaki teoremdir. Von Neumann matris gruplarının durumunu bir yıl önce ispatlamıştı [@vonneumann1929]. Bunu logaritma ve Adım 2'deki argümanla yapmıştı. Cartan, kompakt grupların Betti sayılarını değişmez formlarına indirgedi [@cartan1929] ve de Rham'ın 1931'de ispatladığı teoremi tahmin etti. Chevalley'nin 1946 tarihli kitabı [@chevalley1946], Lie gruplarının pürüzsüz manifoldlar olarak ilk tam anlatımını, bu bölümdeki tanımlarla verdi.

## Buradan nereye

Lie cebiri grubu birim eleman yakınında belirler ama global olarak belirlemez: $SU(2)$ ve $SO(3)$ aynı Lie cebirine sahiptir ve aralarındaki fark $\{\pm 1\}$ çekirdeğidir. G5, bu farkı ölçen temel grubu ve @lem:lgp-lifting içindeki yükseltmeyi genel bir araç hâline getiren örtü uzaylarını kurar. G12, Lie gruplarının yapısını inceler: kompakt Lie gruplarının ve yarı basit Lie cebirlerinin sınıflandırması, kök sistemleri ve temsiller. G8'deki Riemann geometrisi her kompakt Lie grubuna bir değişmez metrik verir. Bu metriğin $e$'den geçen jeodezikleri tek parametreli alt gruplardır. G8 ayrıca kompakt bağlantılı gruplar için $\exp$ dönüşümünün örten olduğunu ispatlar.

## Başka kitaplar

Stillwell [@stillwell2008], matris grupları ve kuaterniyonlar üzerinden, bu bölümün düzeyinde ve tarihçeyle birlikte kısa bir giriş sunar. Hall [@hall2015], matris Lie gruplarını kapalı alt grup teoremi, Lie çarpım formülü ve $\mathfrak{sl}(2, \mathbb{C})$ teorisiyle birlikte tam olarak ele alır. [@lee2013, Bölüm 7, 8, 19, 20 ve 21], Lie gruplarını manifoldlar olarak, üstel dönüşümü, kapalı alt grupları ve homojen uzayları kapsar. @thm:lgp-homogeneous ve @prop:lgp-subalgebra içindeki ispat taslaklarının tam ispatlarını verir. [@tu2011, Bölüm 15 ve 16], matris gruplarının Lie cebirlerini hesaplar. Mathlib'de [@mathlib2026] bir Lie grubu `LieGroup` sınıfıdır; çember ve normlu bir cebirin tersinir elemanları bu sınıfın örnekleridir. @prop:lgp-det-exp içindeki $\det e^A = e^{\operatorname{tr} A}$ özdeşliği orada hâlâ bir TODO olarak işaretlidir.
