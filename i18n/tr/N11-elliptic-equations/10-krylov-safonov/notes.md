---
title: "Notlar"
source: content/N11-elliptic-equations/10-krylov-safonov/notes.md
source_hash: "0a349c0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Alexandrov, Bakelman ve Pucci @sec:eks-abp kısmının maksimum ilkesini 1960 dolaylarında, her biri kendi yolundan buldu [@aleksandrov1963; @bakelman1961; @pucci1966]. Alexandrov dışbükey yüzeylerin geometrisinden geliyordu. Orada bir yüzeyin normallerinin kümesinin alanı, yüzeyin eğriliğinin bir ölçüsüdür ve @eq:eks-slopes bu fikrin bir grafik için biçimidir. Birçok yazar teorem için ABP baş harflerini kullanır.

Düzlem için, sınırlı ölçülebilir katsayılı kestirimler çok daha önce biliniyordu. Nirenberg onları 1953'te doğrusal olmayan denklemler için kullandı [@nirenberg1953b]. Cordes 1956'da, özdeğerler üzerine bir koşul altında, daha çok değişkeni ele aldı [@cordes1956] ve @exr:eks-plane onun yöntemini düzlemde gösterir. De Giorgi, Nash ve Moser diverjans biçimini çözdükten sonra öteki biçim yaklaşık yirmi yıl açık kaldı.

Krylov ve Safonov boşluğu 1979'da rastgele yollar üzerine bir teoremle kapattı: bir difüzyon, ölçüsü pozitif olan her kümeye pozitif bir olasılıkla uğrar [@krylovsafonov1979]. Bir yıl sonra Harnack eşitsizliğini ve Hölder kestirimini, parabolik denklemler için, analitik bir ispatla yayımladılar [@krylovsafonov1980]. 1982'de Evans ve Krylov bu sonuçları, birbirinden bağımsız olarak, dışbükey denklemlerdeki ikinci türevler için kullandı [@evans1982; @krylov1983]. Bu bölümdeki, bir engel, temas kümesi ve dyadik küplerle yapılan ispat, Caffarelli'nin ona verdiği biçimdedir. Cabré ile yazdığı kitap, bunun viskozite çözümleri için de işlediğini gösterir [@caffarellicabre1995].

Sınırları iki örnek çizer. Nadirashvili 1997'de, pürüzsüz matrislerle yaklaşımın iki farklı limite götürebileceğini gösterdi [@nadirashvili1997]. Vlăduţ ile birlikte $F(D^2 u) = 0$'ın beş değişkenli, $C^2$ sınıfından olmayan çözümlerini buldu [@nadirashvilivladut2013]. @sec:eks-computing kısmının şeması Motzkin ve Wasow'a uzanır [@motzkinwasow1952].

## Buradan nereye

Bölüm 11, @eq:eks-difference adımını yeniden kullanır: kuazi doğrusal bir denklemin iki çözümünün farkı doğrusal bir denklemi çözer. Oradaki denklemler diverjans biçimindedir, dolayısıyla gradyanın Hölder kestirimini Bölüm 9 verir. Bölüm 12, sistemler için böyle bir teorem olmadığını gösterir.

N17 viskozite çözümlerini inceler. N32, Evans ve Krylov teoremini ispatlar ve parabolik denklemleri ele alır. P6, $A$'ya ait difüzyonları kurar ve orada Alexandrov maksimum ilkesi, bir yolun bir kümede geçirdiği süre için bir kestirim olur.

## Başka kitaplar

[@gilbargtrudinger2001, Bölüm 9] alt mertebeli katsayıları sınırsız olan maksimum ilkesini, güçlü çözümleri ve Krylov ile Safonov'un kestirimlerini sınıra kadar içerir. Aynı kitapta Bölüm 17 tam doğrusal olmayan denklemleri ele alır. [@caffarellicabre1995], @sec:eks-nonlinear kısmı üzerine kısa bir kitaptır ve bu bölümün araçlarıyla başlar. [@hanlin2011] viskozite çözümleri üzerine, Harnack eşitsizliğinin bizimkine yakın bir ispatını veren bir bölüm içerir.

Mathlib, birebir dönüşümler için değişken değiştirmeyi ve geometrik ortalama ile aritmetik ortalama arasındaki eşitsizliği içerir [@mathlib2026]. Bu satırların yazıldığı sırada orada ne Alexandrov maksimum ilkesini ne de Krylov-Safonov teoremini bulduk. @eq:eks-det-trace adımının $2 \times 2$ matrisler için olanı @exr:eks-lean-means alıştırmasıdır.
