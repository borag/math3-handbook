---
title: Notlar
source: content/D1-discrete-mathematics/08-partitions-stirling/notes.md
source_hash: "e6694d79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

J. Stirling, 1730'da seriler ve sonlu farklar üzerine yazdığı kitapta her iki türden sayıların tablolarını verdi [@stirling1730]. Bu sayıları, @eq:ptn-powers ve @prop:ptn-rising-expansion içinde olduğu gibi, $x^n$ kuvvetleri ile $x(x - 1) \cdots (x - k + 1)$ çarpımları arasında dönüşüm yapmak için kullandı. Sayıların bölüntüleri ve devirleri saymak anlamına geldiği çok daha sonra anlaşıldı. A. L. Cauchy, on dokuzuncu yüzyılın başında permütasyonları devirlerin çarpımı olarak yazdı ve @thm:cycle-decomposition-unique içinde olduğu gibi, her permütasyonun tek bir devir ayrışımı olduğunu ispatladı.

G. Dobiński, 1877'de küçük $n$ değerleri için $\sum_m m^n/m!$ serisini topladı [@dobinski1877] ve $1, 2, 5, 15, 52$ sayılarının $e$ katlarını buldu. Bu, @exr:ptn-dobinski içindeki formüldür. C. S. Peirce, 1880'de mantık cebiri üzerine çalışırken @fig:ptn-bell-triangle içindeki üçgeni buldu. E. T. Bell, 1934'te $B_n$ sayılarını ve onların üstel serisini inceledi [@bell1934]. Sayılar o günden beri onun adını taşır. Çok daha önce, 1700 dolaylarından beri beş çeşit tütsüyle oynanan Japon salon oyunu genji-kō, beş elemanlı bir kümenin 52 bölüntüsünü örüntü olarak kullanıyordu.

Tam sayı bölüntülerinin diyagramları N. M. Ferrers'a dayanır. J. J. Sylvester, 1850'lerde bunları, @thm:conjugate-partition içinde olduğu gibi, eşlenik alarak özdeşlikleri ispatlamak için kullandı. P. A. MacMahon, 1915 tarihli Combinatory Analysis kitabında parça sayısı verilmiş bölüntüleri inceledi. G.-C. Rota, Kısım 5'teki tabloya derslerinde “on iki katlı yol” adını verdi ve R. P. Stanley onu yaygın hâle getirdi [@stanley2012].

## Buradan nereye

Stirling sayıları, D2 Kombinatorik'te üstel üreteç fonksiyonlarıyla ve bir permütasyon grubunun devir indeksiyle birlikte geri gelir. Bir permütasyonun devir tipi, simetrik grubun eşlenik sınıflarına giden ilk adımdır ve bu sınıfları A3 Soyut Cebir inceler. @exr:ptn-lean içinde olduğu gibi, iki permütasyon ancak ve ancak devir tipleri aynıysa eşleniktir. @exr:ptn-cycle-types içindeki formül her sınıfın eleman sayısını verir. $n$'nin tam sayı bölüntüleri bu grubun indirgenemez temsillerini de adlandırır. P1 Olasılık'ta, @exr:ptn-dobinski içinde olduğu gibi, Bell sayıları bir Poisson dağılımının momentleridir ve rastgele bir permütasyonun devir sayısı klasik bir örnektir. Algoritma analizinde bir permütasyonun devirleri, yerinde sıralamanın işini ölçer. Mathlib'de Lean alıştırmasının kullandığı `Nat.stirlingFirst`, `Nat.stirlingSecond`, `Nat.bell`, `Equiv.Perm.cycleType` ve `Nat.Partition` vardır.

## Başka kitaplar

[@graham1994, Kısım 6.1], her iki türden Stirling sayılarını indirgeme bağıntıları, birçok özdeşlik ve kuvvetlerle faktöriyel kuvvetler arasındaki dönüşümle birlikte ele alır. [@stanley2012, Kısım 1.3 ve 1.9], permütasyonları devirlerine göre sayar ve on iki katlı yolu on iki hücrenin hepsiyle birlikte verir. [@knuth2011, Kısım 7.2.1.4 ve 7.2.1.5], tüm tam sayı bölüntülerini ve tüm küme bölüntülerini bilgisayarla üretir ve ikisinin tarihçesini de anlatır. [@andrews1976], tam sayı bölüntüleri üzerine standart ders kitabıdır; eşlenik bölüntüleri ve $k$ parçalı bölüntüleri içerir. [@wilf2006], Stirling ve Bell sayılarının üreteç fonksiyonlarını verir.
