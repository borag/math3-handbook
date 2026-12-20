---
title: "Permütasyon istatistikleri: inversiyonlar, inişler ve Euleryen sayılar"
source: content/D2-combinatorics/03-permutation-statistics/index.md
source_hash: "54166c72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:pst-opening içindeki resim, $[4]$ kümesinin 24 permütasyonunu inversiyon sayılarına, yani yanlış sırada duran eleman çiftlerinin sayısına göre dizer. Satırların büyüklükleri $1, 3, 5, 6, 5, 3, 1$'dir. Bunlar $(1 + q)(1 + q + q^2)(1 + q + q^2 + q^3)$ çarpımının katsayılarıdır. Neden bir çarpım ortaya çıkıyor? Ve inişlerin yerlerinin toplamı neden aynı satırları veriyor? Bu bölüm iki soruyu da önce polinomlarla, sonra eşlemelerle yanıtlar.

::: figure fig:pst-opening {fig=d2-pst-opening width=1.0}
$[4]$ kümesinin 24 permütasyonu, inversiyon sayısına göre satırlara dizilmiştir. En üstte 0, en altta 6 inversiyon vardır. Artan sırada duran iki komşunun yer değiştirmesi iki permütasyondan birini ötekine çeviriyorsa, bu ikisi bir çizgiyle birleştirilmiştir. Çizginin rengi ve kesik çizgi biçimi yer değiştirmenin yerini gösterir ve her yer değiştirme bir inversiyon ekler.
:::

Permütasyon istatistiği, her permütasyona bağlanan bir sayıdır: devir sayısı, inversiyon sayısı ya da iniş sayısı gibi. Bir istatistiğin dağılımı bir sayı satırıdır ve üreteç polinomu bu satırı taşır. Bölüm, inversiyonların ve majör indeksin aynı polinomu verdiğini, inişlerin ve aşımların da aynı polinomu, yani Euleryen polinomu verdiğini ispatlar. Euleryen sayılar Worpitzky özdeşliğine ve Euler'in kuvvetler serisine götürür. Son kısım örüntülere döner: uzunluğu 3 olan bir örüntüden kaçınan permütasyonları Catalan sayıları sayar ve $231$ örüntüsünden kaçınanlar, tek bir yığının sıralayabildiği permütasyonlardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir permütasyonun inversiyonlarını, inişlerini, majör indeksini, aşımlarını ve rekorlarını ve bunların $S_n$ üzerindeki üreteç polinomlarını hesaplamak;
- bir permütasyon ile Lehmer kodu arasında geçiş yapmak ve inversiyon polinomunun çarpım formülünü ispatlamak;
- MacMahon teoremini araya ekleme yoluyla ispatlamak, Foata eşlemesini ve tersini çalıştırmak;
- Euleryen sayıları indirgeme bağıntısıyla hesaplamak, Worpitzky özdeşliğini ve Euler serisini ispatlamak;
- temel eşlemeyi çalıştırmak ve onunla devirlerin ve rekorların, aşımların ve inişlerin aynı dağılımlı olduğunu göstermek;
- uzunluğu 3 olan örüntülerden kaçınanları saymak ve bir permütasyonun yığınla sıralanabilir olup olmadığına bir yığınla ya da $231$ örüntüsüyle karar vermek.

## Ön koşullar

D1'den [[permutation|permütasyonları]] (Bölüm 2), [[catalan-number|Catalan sayılarını]] (Bölüm 7) ve bir permütasyonun [[cycle-decomposition|devirlerini]] [[stirling-first-kind|birinci tür Stirling sayılarıyla]] birlikte (Bölüm 8) bilmeniz gerekir. A1'den [[permutation-sign|permütasyonun işaretini]] (Bölüm 7), Bölüm 1'den [[dyck-path|Dyck yollarını]] bilmeniz gerekir.
