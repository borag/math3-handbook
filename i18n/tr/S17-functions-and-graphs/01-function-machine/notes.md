---
title: Notlar
source: content/S17-functions-and-graphs/01-function-machine/notes.md
source_hash: "64018de6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

“Fonksiyon” sözcüğünün uzun bir tarihi vardır. Leibniz bu sözcüğü Ağustos 1673'te, henüz gündelik anlamıyla, bir çizimde “bir işlev gören” doğrular için kullandı. Johann Bernoulli, Leibniz'e yazdığı 2 Eylül 1694 tarihli bir mektupta fonksiyonu “belirsiz ve sabit niceliklerden bir biçimde oluşturulmuş bir nicelik” diye adlandırdı [@oconnor2005fn].

Euler, 1748 tarihli *Introductio in analysin infinitorum* kitabında fonksiyonu merkezî nesne yaptı. Şöyle yazdı: “Değişken bir niceliğin fonksiyonu, o değişken niceliğin ve sayıların ya da sabit niceliklerin herhangi bir biçimde bir araya getirilmesiyle oluşan analitik bir ifadedir” [@oconnor2005fn; @euler1748]. Demek ki Euler için fonksiyon bir formüldü.

Isı üzerine yapılan çalışmalar bu görüşü değiştirdi. Fourier 1822'de şöyle yazdı: “$f(x)$ fonksiyonu, her biri keyfî olan bir değerler ya da ordinatlar dizisini temsil eder.” Dirichlet 1837'de bu geniş anlayışı kabul etti. $[0, 1]$ üzerinde, rasyonel sayılarda 0, irrasyonel sayılarda 1 değerini alan bir fonksiyon verdi. Bu, ne formülü ne de çizimi olan bir kuraldı [@oconnor2005fn]. @exr:dom-dirichlet ile ele alınan fonksiyon budur. Bu bölümün tanımı, yani bir kümenin her girdisine bir çıktı veren kural, Fourier ve Dirichlet'nin görüşüne yakındır. Kleiner [@kleiner1989] bütün hikâyeyi anlatır.

Suppes 1960'ta fonksiyonu yalnızca kümelerle tanımladı. Fonksiyon, hiçbir iki çiftin aynı $x$'e ve farklı $y$'lere sahip olmadığı $(x, y)$ çiftlerinden oluşan bir kümedir [@oconnor2005fn]. Bu, @def:dom-graph ile verilen grafiktir ve koşul, @thm:dom-vertical-line ile verilen düşey doğru testidir.

## Buradan nereye

Bu kitabın her bölümü bu bölümün fikirlerini kullanır. Bölüm 2 grafikleri taşır, Bölüm 5 iki fonksiyonu tek fonksiyonda birleştirir, Bölüm 6 bir fonksiyonu tersine çalıştırır. Kısım 5'teki “$f(x) = y$ denklemini $x$ için çözün” yöntemi, Bölüm 6'da ters fonksiyonun yöntemi olarak geri döner. Bir görüntü kümesinin iki parçalı ispatı Bölüm 11'de geri döner. Orada bir rasyonel fonksiyonun eksik değerleri asimptot olur.

Kısım 2'deki $\frac{f(x + h) - f(x)}{h}$ fark bölümü, diferansiyel hesabın başlangıcıdır. N1, $h$ 0'a yaklaşırken bu fark bölümüne ne olduğunu inceler. Fonksiyonun kümelerle tanımı, kümeler ve fonksiyonlar üzerine olan F1 cildinin başlangıcıdır.

## Başka kitaplar

Gelfand, Glagoleva ve Shnol [@gelfand1990b] fonksiyonları grafikleri üzerinden öğretir. Okurdan grafik çizmesini ve grafik okumasını isteyen çok sayıda problem verir. Rusczyk ve Crawford [@rusczyk2008] fonksiyonları, tanım kümelerini ve görüntü kümelerini yarışma tarzı birçok problemle işler. 10. sınıf için yazılmış Japon kitabı [@kodaira1996] fonksiyonları ve grafiklerini, ikinci dereceden fonksiyonu ve bir aralıktaki en büyük ve en küçük değerlerini işler.
