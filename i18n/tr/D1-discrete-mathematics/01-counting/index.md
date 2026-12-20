---
title: Sayma ilkeleri
source: content/D1-discrete-mathematics/01-counting/index.md
source_hash: "c01f49a4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç gömleğiniz ve iki pantolonunuz var. Kaç farklı kombin yapabilirsiniz? Seçimleri @fig:product-tree içindeki gibi bir ağaç olarak çizin. İlk adım bir gömlek seçer, bu yüzden kökten üç dal çıkar. İkinci adım pantolonu seçer, bu yüzden her gömlekten iki dal çıkar. Her kombin, kökten bir yaprağa giden tek bir yoldur ve yapraklar ikişerli üç grup oluşturur. Böylece $3 \cdot 2 = 6$ kombin vardır ve bunu hepsini sıralamadan bilirsiniz.

::: figure fig:product-tree {fig=d1-product-tree width=0.8}
Bir kombin için seçimlerin ağacı: üç gömlek, sonra iki pantolon. Kökten bir yaprağa giden her yol bir kombindir. Her gömleğin dal sayısı aynıdır, bu yüzden altı yaprak üç eşit grup oluşturur.
:::

Bu bölüm bu resmi, güvenebileceğiniz kurallara dönüştürür. Sayma bir bire bir eşlemeyle başlar: bir kümenin 12 elemanı olduğunu söylemek, elemanlarını 1'den 12'ye kadar olan sayılarla eşlemektir. Bu tek fikirden, ortak elemanı olmayan kümeler için toplama ilkesi ve art arda yapılan seçimler için çarpma ilkesi çıkar. Bunlarla fonksiyonları, alt kümeleri ve kelimeleri sayarsınız; cildin geri kalanı bu nesneleri tekrar tekrar sayar. Son iki kısım, bu kesimin her bölümünde kullanacağınız iki ispat yöntemini verir. Birincisi, sayımı zor bir kümeden kolay bir kümeye taşıyan bir bire bir eşlemedir. İkincisi, bir kümeyi iki yoldan sayıp iki cevabı eşitleyen iki yoldan saymadır. Sondaki el sıkışma sayımı, Bölüm 9'dan önce çizgeler hakkındaki ilk teoremdir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kümeyi $\{1, \dots, n\}$ ile bire bir eşleyerek saymak ve ardışık sayıları sayarken yapılan bir fazla ya da bir eksik hatasından kaçınmak;
- bir sayımı durumlara bölmek ve durumları toplama ilkesiyle toplamak;
- seçim listelerini çarpma ilkesiyle saymak ve her adımdaki seçim sayısının önceki seçimlere bağlı olmadığını kontrol etmek;
- iki sonlu küme arasındaki fonksiyonları, bir kümenin alt kümelerini ve bir alfabe üzerindeki kelimeleri saymak ve bunları bir programla listelemek;
- iki kümenin aynı büyüklükte olduğunu bir eşlemeyle ispatlamak ve bir özdeşliği bir kümeyi iki yoldan sayarak ispatlamak;
- sayıları verilen bir davetin, bir ağın ya da bir çokyüzlünün var olup olamayacağına karar vermek için el sıkışma sayımını kullanmak.

## Ön koşullar

F1 Bölüm 4'teki kümeleri bilmeniz gerekir: birleşimler, [[disjoint|ayrık]] kümeler, [[cartesian-product|Kartezyen çarpım]] ve [[power-set|kuvvet kümesi]]. F1 Bölüm 5'ten [[function|fonksiyonlar]], özellikle [[bijective|bire bir örten]] fonksiyonlar ve tersleri, ayrıca $\{1, \dots, n\}$ üzerinde fonksiyon olarak [[sequence|diziler]] gerekir. F1 Bölüm 6'dan $A \times B$'nin alt kümeleri olarak [[relation|bağıntılar]] gerekir. Ayrıca, F1 Bölüm 7'nin ayrıntılı işlediği $n$ üzerinden tümevarımla ispatı bilmeniz gerekir. Bu bölümde analiz kullanılmaz.
