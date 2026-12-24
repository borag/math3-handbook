---
title: Notlar
source: content/D7-extremal-combinatorics/04-regularity-lemma/notes.md
source_hash: "4e10653c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

E. Szemerédi, 1975'te üst yoğunluğu pozitif olan her pozitif tam sayılar kümesinin her uzunlukta aritmetik dizi içerdiğini ispatladı [@szemeredi1975]. Bu ispattaki, iki parçalı çizgeler üzerine bir lemma, düzenlilik lemmasının ilk biçimiydi. Bütün çizgeler için olan ve düzensiz ikililerin sayısını içeren biçim, 1978 tarihli, “Regular partitions of graphs” başlıklı kısa bir makalede yer aldı.

Kuazi rastgele çizgeler, onlara “jumbled” çizgeler adını veren ve hataları açıkça belirtilmiş sınırlar veren A. Thomason'a [@thomason1987] ve denk özelliklerin uzun listesini bulan F. Chung, R. Graham ve R. Wilson'a [@chunggrahamwilson1989] dayanır. @thm:szrl-quasirandom onların listesinin bir parçasıdır. N. Alon, R. Duke, H. Lefmann, V. Rödl ve R. Yuster, @sec:szrl-computing kısmındaki ortak komşular testiyle düzenlilik lemmasını bir algoritmaya dönüştürdü [@alonduke1994].

A. Frieze ve R. Kannan zayıf biçimi 1999'da yayımladı ve onu hızlı yaklaşık algoritmalar için, örneğin yoğun bir çizgenin en büyük kesimi için kullandı [@friezekannan1999]. @rem:szrl-lower-bounds içindeki alt sınırlar 1997 ve 2017 yıllarındandır. G. Moshkovitz ve A. Shapira da kule tipinde bir alt sınırın kısa bir ispatını verdi [@moshkovitzshapira2016].

## Buradan nereye

Bölüm 5 çıkarma lemmasını, Ruzsa ve Szemerédi'nin teoremini ve Roth'un üç uzunluğundaki aritmetik diziler üzerine teoremini ispatlar. Bölüm 11 lemmaya başka bir yoldan bakar: çizgelerin limitlerinin uzayı kompakttır ve zayıf düzenlilik lemması ispatın bir adımıdır. $\hom(H, G)$ sayıları orada ve Bölüm 10'da yoğunluklar olarak geri döner. D8 Toplamsal Kombinatorik cildinde lemmanın grupların alt kümeleri için biçimleri vardır; bunlarda parçalar alt gruplarla ya da karakterlerle verilir.

## Başka kitaplar

Zhao, düzenlilik lemmasını ve kuazi rastgele çizgeleri birçok uygulamayla ele alır ve ispatları bizimkilere yakındır [@zhao2023, Bölüm 2 ve 3]. Diestel lemmayı istisnai bir küme içeren biçimiyle ispatlar: küçük bir köşe kümesi bir kenara ayrılır ve diğer bütün parçaların büyüklüğü kesin olarak aynıdır [@diestel2017, Bölüm 7]. Lovász her iki biçimi de çizge limitleri açısından açıklar [@lovasz2012, Bölüm 9].

Mathlib'de düzenlilik lemmasının bir ispatı vardır: `szemeredi_regularity` [@mathlib2026]. Bu ispat, farklı parçalardan oluşan sıralı ikililerden en çok $\varepsilon k(k-1)$ tanesinin düzgün olmadığı dengeli bir bölüntü verir. Düzgün ikili, yani `SimpleGraph.IsUniform`, bizim düzenli ikilimizin $< \varepsilon$ kesin eşitsizliğiyle verilen hâlidir. `Finpartition.energy` enerjisi, farklı parçalardan oluşan her ikiliyi $\frac{1}{k^2}$ ağırlığıyla sayar ve `Finpartition.energy_le_one` onun sınırıdır. Zayıf lemma ve kuazi rastgele çizgeler üzerine teorem, bulabildiğimiz kadarıyla Mathlib'de yoktur.
