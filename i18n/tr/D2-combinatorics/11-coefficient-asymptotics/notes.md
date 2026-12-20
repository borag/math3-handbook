---
title: Notlar
source: content/D2-combinatorics/11-coefficient-asymptotics/notes.md
source_hash: "6777a321"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

A. L. Cauchy, bir kuvvet serisinin yakınsaklık yarıçapını 1821 tarihli dersinde $1/\limsup \lvert a_n \rvert^{1/n}$ olarak buldu [@cauchy1821]. J. Hadamard bunu 1892'de yeniden buldu [@hadamard1892] ve yarıçap ile fonksiyonun tekillikleri arasındaki bağı da ortaya koydu. G. Vivanti ve A. Pringsheim 1890'larda, katsayıları negatif olmayan bir serinin pozitif gerçek eksen üzerinde bir tekilliği olduğunu ispatladılar. J. Stirling, $n!$ için formülünü 1730'da yayımladı [@stirling1730]. A. de Moivre'ın açık bıraktığı $\sqrt{2\pi}$ sabiti bu formülde yer alır.

Eyer noktası yöntemi, onu 1909'da Bessel fonksiyonları için kullanan P. Debye'ye ve ondan önce B. Riemann'a dayanır. W. K. Hayman, kuvvet serilerinin katsayıları için genel teoremi 1956'da “A generalisation of Stirling's formula” başlığıyla verdi [@hayman1956]. L. Moser ve M. Wyman, Bell sayılarının asimptotiğini 1955'te buldular [@moserwyman1955]. N. G. de Bruijn'in 1958 tarihli kitabı [@debruijn1958] yöntemi standart bir araç hâline getirdi.

G. Pólya, köklü ağaçların ve alkanların büyümesini 1937'de [@polya1937] bir karekök tekilliğinden buldu. R. Otter sabitleri 1948'de hesapladı [@otter1948]. P. Flajolet ve A. Odlyzko transfer teoremlerini 1990'da ispatladılar [@flajoletodlyzko1990]. Onların tekillik analizi yöntemi, bugün ağaçların ve genel olarak kombinatoryal sınıfların sayımı için başlıca araçtır.

G. H. Hardy ve S. Ramanujan, $p(n)$ için asimptotik seriyi 1918'de buldular [@hardyramanujan1918]. P. A. MacMahon onlar için $p(n)$ değerini $n = 200$'e kadar hesapladı. Serilerinin sekiz terimi, yaklaşık $0.004$ hatayla $p(200) = 3\,972\,999\,029\,388$ verdi. H. Rademacher, onların serisini 1937'de yakınsak bir seriye dönüştürdü. P. Erdős, $\log p(n) \sim \pi\sqrt{2n/3}$ sonucunu 1942'de temel yöntemlerle ispatladı [@erdos1942].

## Buradan nereye

Bölüm 12, $T = x \, \phi(T)$ gibi denklemleri çözen serilerin katsayılarını bulur. Bu bölümdeki karekök tekilliği orada genel durumdur. D6, eyer noktası yöntemini çarpımların katsayıları ve bölüntülerin limit şekilleri için kullanır. N5 Karmaşık Analiz, bu bölümün Bağlantı kısımlarındaki olguları ispatlar: analitik fonksiyonlar, Cauchy formülü ve transfer teoremi için kontur. P1, eyer noktası yöntemindeki Gauss eğrisinin yansıttığı merkezî limit teoremini ispatlar. Büyük rastgele yapıların sayıları, örneğin rastgele bir permütasyonun devir sayısı, aynı mekanizmayla normal dağılır.

## Başka kitaplar

P. Flajolet ve R. Sedgewick [@flajolet2009, Bölüm IV ile VIII arası], bütün bölüm için standart kaynaktır. Çok daha fazla örnek, transfer teoremlerinin ve Hayman teoreminin tam ispatları burada yer alır. H. S. Wilf [@wilf2006, Bölüm 5], katsayıların asimptotiğine kısa ve okunaklı bir giriştir. N. G. de Bruijn [@debruijn1958], eyer noktası yöntemini ve ona yakın yöntemleri derinlemesine ele alır.
