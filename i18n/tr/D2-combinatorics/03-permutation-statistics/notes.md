---
title: Notlar
source: content/D2-combinatorics/03-permutation-statistics/notes.md
source_hash: "85cbe2d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Euler, Euleryen sayılarla 1755'te, $\sum_m m^n x^m$ serisinin payları olarak karşılaştı [@euler1755]. J. Worpitzky özdeşliğini 1883'te ispatladı [@worpitzky1883]; inişlerle bağlantı ise çok daha sonra kuruldu. P. A. MacMahon, kendisinin indeks dediği majör indeksi tanımladı ve 1913'te onun herhangi bir kelimenin yeniden dizilişleri üzerindeki üreteç polinomunu buldu [@macmahon1913]. 1917'de inversiyon sayısının polinomunun da aynı olduğunu gösterdi [@macmahon1917]. İspatları iki polinomu da hesaplıyordu. D. Foata ilk eşleme yoluyla ispatı, yani @alg:pst-foata algoritmasının dönüşümünü, 1968'de buldu [@foata1968]. 1970'te Foata ile M.-P. Schützenberger, temel eşlemeyi ve inişlerle aşımların aynı dağılımlı olduğunu ortaya koyan, Euleryen polinomlar üzerine kitabı yazdı [@foata1970]. Knuth, bir yığının hangi permütasyonları sıralayabildiğini 1968'de dizisinin birinci cildinde sordu [@knuth1968]; cevabı, örüntüden kaçınma üzerine ilk teoremdir. R. Simion ve F. W. Schmidt, uzunluğu 3 olan örüntülerin bütün kümelerinden kaçınanları 1985'te saydı [@simion1985]. M. Bóna, $1342$ örüntüsünden kaçınanları 1997'de saydı [@bona1997]. A. Marcus ve G. Tardos, Stanley ve Wilf'in sanısını 2004'te, Füredi ve Hajnal'ın 0-1 matrisleri üzerine sanısı aracılığıyla ispatladı [@marcus2004].

## Buradan nereye

Bölüm 4, inversiyon polinomunu $[n]_q!$ $q$-faktöriyeli olarak yazar ve 0 ve 1'lerden oluşan kelimelerin inversiyonlarını Gauss binom katsayılarıyla sayar; bu, @exr:pst-maj-q-binomial alıştırmasını tamamlar. D6 Bölüm 5, permütasyonları iniş kümelerine göre sınıflara ayırır ve bunlardan yarı simetrik fonksiyonları kurar. D12 Algoritmalar, komşuların yer değiştirmesiyle sıralamanın işini sınırlamak için inversiyonları, permütasyonlara sıra numarası vermek ve sıra numarasından permütasyonu geri bulmak için de Lehmer kodunu kullanır.

## Başka kitaplar

[@stanley2012, Bölüm 1], MacMahon teoremini, temel eşlemeyi ve inişler ile aşımlar üzerine daha pek çok sonucu bu bölümden daha yüksek bir düzeyde ispatlar. [@bona2012], permütasyonların kombinatoriği üzerine, inversiyonlara, inişlere ve örüntüden kaçınmaya ayrılmış tam bölümleri olan bir ders kitabıdır. [@petersen2015], Euleryen sayılar üzerine bir kitaptır ve bu sayıların geometri ve cebirle bağlantılarını ele alır. [@knuth1998, Kısım 5.1], inversiyonları, Euleryen sayıları ve majör indeksi bir programcının gözüyle ele alır ve çok sayıda alıştırma içerir.
