---
title: Notlar
source: content/D7-extremal-combinatorics/06-set-systems/notes.md
source_hash: "dd905a31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

E. Sperner teoremini 1928'de ispatladı [@sperner1928]. Bunun arkasındaki eşitsizlik birkaç kez bulundu: 1954'te K. Yamamoto [@yamamoto1954], 1963'te L. D. Meshalkin [@meshalkin1963] ve 1966'da, bizim yaptığımız gibi zincirleri sayan D. Lubell [@lubell1966] tarafından. B. Bollobás 1965'te küme ikilileri için daha genel bir eşitsizlik elde etmişti [@bollobas1965] ve @sec:sset-sperner kısmı ikinci ispat için bu eşitsizliği kullanır.

N. G. de Bruijn, C. van Ebbenhorst Tengbergen ve D. Kruyswijk simetrik zincirleri 1951'de, bir sayının bölenleri için buldu [@debruijntengbergen1951]. C. Greene ve D. J. Kleitman, bir kümenin zincirini doğrudan bulan, parantezli bir kural verdi [@greenekleitman1976]. Erdős, Sperner teoremini 1945'te Littlewood ve Offord'un problemi için kullandı [@erdos1945]. Kleitman teoremi bütün boyutlardaki vektörler için 1970'te ispatladı [@kleitman1970].

P. Erdős, Chao Ko ve R. Rado'nun makalesi 1961'de yayımlandı [@ekr1961]. Bu makale kaydırmaları ortaya koydu. Çemberli ispat 1972 tarihlidir [@katona1972]. A. J. W. Hilton ve E. C. Milner, ortak bir elemanı olmayan en iyi aileleri 1967'de buldu [@hiltonmilner1967] ve bizim ispatımız P. Frankl ile Z. Füredi'nin kısa ispatını izler [@franklfuredi1986]. R. M. Wilson, ortak bir $t$-kümenin en iyi olduğu aralığı özdeğerlerle belirledi [@wilson1984]. R. Ahlswede ve L. H. Khachatrian problemi bütün $n$, $k$ ve $t$ için çözdü [@ahlswedekhachatrian1997].

Gölgeler üzerine teorem J. B. Kruskal'a [@kruskal1963] ve G. O. H. Katona'ya [@katona1968] aittir. @sec:sset-kruskal-katona kısmındaki ispat, Frankl'ın 1984 tarihli bir notunu izler [@frankl1984]. D. E. Daykin 1974'te Erdős-Ko-Rado teoremini bu teoremden çıkardı [@daykin1974]. Eşitliğin sağlandığı aileleri M. Mörs [@mors1985] ile Füredi ve J. R. Griggs [@furedigriggs1986] inceledi.

Parçalanan kümeler üzerine teorem 1970 dolaylarında üç kez bulundu: N. Sauer [@sauer1972], model teorisinde S. Shelah [@shelah1972] ve olasılıkta V. N. Vapnik ile A. Ya. Chervonenkis [@vapnik1971] tarafından. L. H. Harper 1964'te küpün bir köşe kümesinin içindeki ayrıtların sayısını sınırladı [@harper1964] ve S. Hart daha sonra bir ispat verdi [@hart1976]. Köşeler için sınır, Harper'ın ikinci bir makalesindedir [@harper1966].

## Buradan nereye

Bölüm 7 ayçiçeklerini inceler ve onları, herhangi iki üyesinin en az $t$ ortak elemanı olan aileler için kullanır. Bölüm 8, kesişimlerinin büyüklükleri verilmiş olan aileleri vektör uzayları ve polinomlarla sınırlar. Küme ailelerinin tek bir sıralamayla, kapsama sıralamasıyla incelenmesi, D2'nin ele aldığı sıralı kümeler teorisinin bir parçasıdır. Parçalanan kümeler, olasılığın ve öğrenme teorisinin temel bir kavramıdır. P8 Bölüm 9, Sauer ve Shelah lemmasının başka bir ispatını verir ve onu düzgün büyük sayılar yasaları için kullanır. Öğrenme teorisinde bir fonksiyon sınıfı, @sec:sset-traces kısmındaki anlamda boyutu sonluysa örneklerden öğrenilebilir.

## Başka kitaplar

Bollobás'ın kitabı [@bollobas1986] bu bölümün büyük kısmını kapsar ve daha ileri gider. S. Jukna kesişen aileleri, zincirleri ve parçalanan kümeleri [@jukna2011] kitabının 7, 8 ve 10 numaralı bölümlerinde, birçok uygulamayla ele alır. M. Aigner ve G. M. Ziegler, Sperner teoremini ve Katona'nın çemberini [@aigner2018] kitabının 30 numaralı bölümünde verir. K. Engel'in kitabı [@engel1997] genel sıralı kümelerde Sperner teoremi hakkındadır.

Mathlib, sonuçların çoğunu `Mathlib/Combinatorics/SetFamily` klasöründe içerir [@mathlib2026]. Orada `lubell_yamamoto_meshalkin_inequality_sum_card_div_choose` ve `IsAntichain.sperner` teoremlerini, `kruskal_katona` teoremini ve onun `kruskal_katona_lovasz_form` biçimini, ayrıca eşitlik durumu olmadan sınırı içeren `erdos_ko_rado` teoremini bulursunuz. @thm:sset-sauer-shelah teoreminin ilk önermesi `card_le_card_shatterer` adını taşır. @exr:sset-lean-sperner alıştırması bu teoremlerin ikincisini kullanır.
