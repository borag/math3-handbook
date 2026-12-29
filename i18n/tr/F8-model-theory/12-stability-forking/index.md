---
title: "Kararlılık ve çatallanma"
source: content/F8-model-theory/12-stability-forking/index.md
source_hash: "19093f5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1$'den $5$'e kadar olan sayılar üzerinde $a < b$ bağıntısı için, her $a$'ya bir satır ve her $b$'ye bir sütun düşen bir tablo yazın. $a < b$ olan yerlere $1$, öbür yerlere $0$ koyun. Birler bir merdiven oluşturur ve sayılar çoğaldıkça merdiven uzar. @fig:stbl-opening tabloyu ve yanında aynı bağıntıyı iki nokta sırası arasında bir çizge olarak gösterir.

::: figure fig:stbl-opening {fig=f8-stbl-opening width=0.95}
$1$'den $5$'e kadar olan sayılar üzerinde $a < b$ bağıntısı, bir tablo olarak ve $a$ için bir sırası, $b$ için bir sırası olan bir çizge olarak. Resim $5$'te durur; $\mathbb{N}$ üzerindeki bağıntı durmaz.
:::

Şimdi aynısını bir cisim üzerindeki bir düzlemde yapın. Satırlar için $n$ nokta, sütunlar için $n$ doğru seçin ve noktanın doğru üzerinde olduğu yerlere $1$ koyun. Noktaları ve doğruları seçmek size kalmıştır. Üç satırlı ve üç sütunlu bir merdiven yapabilirsiniz. Dört satırlı ve dört sütunlu bir merdiveni hiçbir zaman yapamazsınız. Kısım 12.1 bunu ispatlar ve her polinom denklemi için bir sınır ispatlar.

Merdivenlerinin bir sınırı olan bir formüle kararlı denir. Bir teori, formüllerinin her biri kararlıysa kararlıdır. Tablolar üzerindeki bu tek koşulun güçlü etkileri vardır. Tipler seyrekleşir, çünkü $A$ sonsuzsa kararlı bir formülün $A$ kümesi üzerinde en çok $\lvert A \rvert$ tipi vardır. Her tip bir tanım kazanır; bu, hangi koşulların o tipe ait olduğunu söyleyen bir formüldür. Ayrıca bir model üzerindeki her tip, daha büyük bir kümeye en iyi olan tek bir yolla genişler. Buradan, vektör uzaylarındaki doğrusal bağımsızlığı ve cisimlerdeki cebirsel bağımsızlığı kapsayan bir bağımsızlık kavramı çıkar.

Kısım 12.1 sınırı olan örnekleri toplar. Kısım 12.2, 12.3 ve 12.4 kararlılığı tanımlar ve birkaç koşulun ona denk olduğunu ispatlar. Kısım 12.5, 12.6 ve 12.7 tipleri genişletir, çatallanmayı tanımlar ve bağımsızlık kavramını kurar. Kısım 12.8 kararlı olmayan teorilerin bir haritasını çizer. Kısım 12.9 sınırı sonlu çizgeler için kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir formül için merdivenler bulmak ya da merdivenlerin uzunluğunu sınırlamak;
2. bir teorinin kararlı olduğunu, formülleriyle ya da tiplerinin sayısıyla göstermek;
3. kararlı bir teorinin bir modeli üzerindeki bir tipin tanımını yazmak;
4. bir tipin mirasçılarını ve komirasçılarını bulmak ve bir formülün bir küme üzerinde bölünüp bölünmediğine karar vermek;
5. bir model üzerinde bağımsızlıkla hesap yapmak ve onu rankla karşılaştırmak;
6. bir teoriyi sıralama özelliğine, bağımsızlık özelliğine ve kesin sıralama özelliğine göre haritaya yerleştirmek;
7. merdivenlerinin bir sınırı olan sonlu bir çizgeyi iyi kümelere bölmek.

## Ön koşullar

Bölüm 1'den parametreli [[definable-set|tanımlanabilir kümelere]] ve elemanter genişlemelere (@thm:mstr-elementary-chain, @thm:mstr-downward) ihtiyacınız var. Bölüm 2'den [[indiscernible-sequence|ayırt edilemez dizilere]] (@def:cpct-indiscernible, @thm:cpct-indiscernibles) ve Ramsey teoremine (@thm:cpct-infinite-ramsey) ihtiyacınız var. Bölüm 7'den [[complete-type|tam tiplere]] (@def:mtyp-type, @prop:mtyp-realize) ve Kısım 12.5'ten başlayarak [[big-model|büyük modele]] (@def:mtyp-big-model, @thm:mtyp-automorphisms) ihtiyacınız var. Bölüm 10'dan [[morley-rank|Morley rankına]] ve ω-kararlı teorilere (@prop:morr-type-formula, @thm:morr-totally-transcendental) ihtiyacınız var. Kompaktlık F2'deki @thm:lsk-compactness teoremidir, sonsuz kardinallerin kuralları da F3'ten gelir (@thm:crd-hessenberg, @prop:crd-power-laws).
