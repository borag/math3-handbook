---
title: "Morley kategoriklik teoremi"
source: content/F8-model-theory/11-morley-theorem/index.md
source_hash: "9c2e5181"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ üzerinde, ikisinin de $\aleph_1$ elemanı olan iki vektör uzayı alın. Her birinin bir tabanının $\aleph_1$ elemanı olmak zorundadır, dolayısıyla tabanlar arasında birebir örten bir dönüşüm bir izomorfizma verir. Böyle tam olarak bir uzay vardır ve aynısı daha büyük her büyüklükte doğrudur. Uç noktasız yoğun sıralamalarda sayım öbür yöne gider. Sayılabilir tek bir sıralama vardır ve her sayılamaz büyüklükte olabilecek en çok sayıda sıralama vardır. @fig:mcat-opening beş teorinin beş büyüklükteki modellerini sayar.

::: figure fig:mcat-opening {fig=f8-mcat-opening width=0.95}
Sayılabilir bir dildeki beş tam teori ve beş sonsuz büyüklük için, izomorfizma farkıyla modellerin sayısı. Satırlar şunlardır: sonsuz kümeler, $\mathbb{Q}$ üzerinde vektör uzayları, karakteristiği $0$ olan cebirsel kapalı cisimler, ikisi de sonsuz olan tam olarak iki sınıflı denklik bağıntıları ve uç noktasız yoğun sıralamalar. $\aleph_\omega$'nın üstündeki büyüklükler gösterilmemiştir.
:::

Her satırı ikinci sütundan başlayarak okuyun. Bir değer $1$ ise hepsi $1$'dir. Hiçbir satır $1, 1, 1$ ile başlayıp sonra bir $2$ içermez. Łoś 1954'te bunun bir yasa olup olmadığını sordu ve Morley bunu 1962 tarihli tezinde ispatladı. Sayılabilir bir dildeki tam bir teorinin *en az bir* sayılamaz büyüklükte tek modeli varsa *her* sayılamaz büyüklükte tek modeli vardır.

Teorem sayılardan söz eder, ama ispatı bir neden bulur. Böyle bir teorinin her modelinde, Bölüm 10'daki gibi tabanları ve bir boyutu olan güçlü minimal bir küme vardır. Modelin bütünü bu kümeden yalnızca tek bir yolla kurulur. Demek ki modeli, tanımlanabilir bir kümenin boyutu belirler. Bu bölümdeki ispat, Baldwin ile Lachlan'a ait olan bu yolu izler.

Kısım 11.1 tabloyu ve ispatın dört adımını açıklar. Kısım 11.2 az tipi olan büyük modeller kurar ve Kısım 11.3 bundan teorinin ω-kararlı olduğu sonucunu çıkarır. Kısım 11.4 kümeler üzerinde asal modeller kurar. Kısım 11.5 ve 11.6, model büyürken hiçbir sonsuz tanımlanabilir kümenin küçük kalamayacağını gösterir. Kısım 11.7 güçlü minimal bir küme bulur, Kısım 11.8 de parçaları birleştirir. Kısım 11.9 sayılabilir modelleri sayar ve Morley teoreminin ortaya çıkardığı sorulara bakar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. basit teorilerin modellerini büyüklük büyüklük saymak;
2. bir ayırt edilemez diziden bir model kurmak ve içindeki tipleri saymak;
3. bir küme üzerinde bir asal modeli adım adım kurmak ve dönüşümleri bu adımlar boyunca genişletmek;
4. bir Vaught çiftini tanımak ve ondan, sayılabilir sonsuz bir tanımlanabilir kümesi olan büyük bir model kurmak;
5. Vaught çifti olmayan bir teoride güçlü minimal bir formül bulmak;
6. Morley teoremini ispatlamak ve dört adımının her birinin neyi sağladığını açıklamak.

## Ön koşullar

F2'den [[compactness-theorem|kompaktlığa]] (@thm:lsk-compactness) ve Tarski ile Vaught'un testine (@thm:lsk-tarski-vaught) ihtiyacınız var. F3'ten özyinelemesiyle birlikte [[ordinal|ordinallere]] (@thm:tfr-recursion) ve sonsuz kardinallerin çarpımlarına (@thm:crd-hessenberg) ihtiyacınız var. Bölüm 1'den [[partial-elementary-map|kısmi elemanter dönüşümlere]] (@def:mstr-partial-elementary), elemanter zincirlere (@thm:mstr-elementary-chain) ve verilen bir büyüklükteki elemanter alt yapılara (@thm:mstr-downward) ihtiyacınız var. Bölüm 2'den [[indiscernible-sequence|ayırt edilemez dizilere]] (@thm:cpct-indiscernibles) ihtiyacınız var. Bölüm 7 ve 8'den [[complete-type|tiplere]] ve onların nasıl gerçeklendiğine (@prop:mtyp-realize), [[homogeneous-model|homojen modellere]] (@prop:mtyp-homogeneous-unique) ve [[isolated-type|yalıtılmış tiplere]] (@def:omty-isolated) ihtiyacınız var. Bölüm 10'dan [[morley-rank|Morley rankına]] ve derecesine, [[omega-stable-theory|ω-kararlı teorilere]] (@thm:morr-totally-transcendental) ve [[strongly-minimal-set|güçlü minimal bir kümenin]] boyutuna (@thm:morr-dimension-model) ihtiyacınız var.
