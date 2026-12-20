---
title: Notlar
source: content/A1-linear-algebra/05-dimension/notes.md
source_hash: "f9d0bea5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Hermann Grassmann, 1844 tarihli kitabında herhangi bir sayıda boyuta sahip uzaylar için ilk teoriyi kurdu [@grassmann1844]. Bir birim listesinden toplamlar ve katlar yoluyla nicelikler oluşturdu, bir niceliğin ne zaman başkalarından kurulabileceğini sordu ve bir nicelik sisteminin gereksindiği birimleri saydı. @thm:dimension-of-sum içindeki formül çoğu zaman onun adıyla anılır. Okurları kitabı zor buldu ve fikirleri, Bölüm 4'ün notlarında anlatıldığı gibi, yavaş yayıldı.

Değişim lemması, onu 1913'te ispatlayan Ernst Steinitz'in adını taşır [@steinitz1913]. Konusu doğrusal cebir değildi. Riemann, gerçek sayılardan oluşan koşullu yakınsak bir serinin terimlerinin, herhangi bir toplamı verecek bir sıraya konabileceğini göstermişti. Steinitz aynı soruyu $\mathbb{R}^n$ içindeki vektör serileri için sordu ve geren bir listenin vektörlerini, bağımsız bir listenin vektörleriyle birer birer değiştiren bir lemmaya ihtiyaç duydu. @sec:exchange kısmındaki, homojen bir doğrusal denklem sistemine dayanan ispat, çoğu modern kitabın ispatıdır.

Paul Halmos, 1942'de sonlu boyutlu vektör uzayları üzerine bir kitap yazdı. Kitap, John von Neumann'ın kuantum mekaniğinin uzayları için kullandığı soyut üslupla yazılmıştı. 1958 tarihli ikinci basımı bir kuşak boyunca derslere örnek oldu [@halmos1958, Kısım 5 ile 8 arası]. Bu bölümün sırası, yani bağımsızlık, tabanlar, boyut ve koordinatlar, bu örneği izler. @sec:four-subspaces kısmındaki dört alt uzay, matristen yola çıkan öbür geleneğe aittir. Gilbert Strang bunlara ilişkin olguları doğrusal cebirin temel teoremi olarak adlandırır ve @fig:four-subspaces içindeki resmi 1993 tarihli bir makalesinde çizdi [@strang1993].

@exr:oddtown içindeki Oddtown teoremi, kombinatorikte “doğrusal cebir yöntemi”nin klasik bir örneğidir. Burada bir sayıma ilişkin sınır, bir uzayın boyutundan gelir. László Babai ve Péter Frankl bu tür pek çok ispatı bir araya topladı [@babai1992].

## Buradan nereye

Bölüm 6, sonlu boyutlu uzaylar arasındaki her doğrusal dönüşümü bir matris olarak yazmak için tabanları kullanır. @eq:dim-column-null denklemini dönüşümler için rank-sıfırlık teoremine çevirir: uzayın boyutu, çekirdeğin boyutu ile görüntünün boyutunun toplamıdır. @sec:coordinate-vectors kısmındaki taban değiştirme, orada bir dönüşümün matrisleri arasındaki bir bağıntıya dönüşür. Bölüm 10, satır uzayı ile sıfır uzayının birbirinin ortogonal tümleyeni olduğunu gösterir ve vektörleri ortogonal birim vektörler olan tabanlar kurar. Bölüm 13 her $A$ matrisi için, $A$'nın birbirine eşlediği bir satır uzayı tabanı ve bir sütun uzayı tabanı bulur. Matris, ilk tabanın her vektörünü ikinci tabanın bir vektörünün katına gönderir. Bu, tekil değer ayrışımıdır. A2, sonlu tabanı olmayan uzayları ele alır. Orada bir tabanın varlığı seçim aksiyomunu gerektirir.

## Başka kitaplar

[@axler2024, Bölüm 2], değişim lemmasını Steinitz'in yöntemiyle ispatlar ve boyutu hiç matris kullanmadan geliştirir. [@hefferon2020, Bölüm İki], aynı sonuçları çok sayıda çözülmüş örnekle ispatlar ve @exr:equal-sum-squares içindeki karelere ilişkin bir konu içerir. [@strang2023, Bölüm 3], dört alt uzayı merkeze alır ve her şeyi indirgenmiş biçimden hesaplar. [@halmos1958], soyut bakışı seven bir okur için kısa ve açık bir anlatım olmayı sürdürür.
