---
title: "Seyrek gösterimler"
source: content/C6-signal-processing/09-sparse-representations/index.md
source_hash: "44f884a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

256 örneklik bir sinyal $0$'dan $2.4$'e yükselir, $-2$'ye düşer ve $3$'e sıçrar (@fig:sprs-coefficients). Bir ortonormal tabandaki en büyük 20 katsayısını tutup öteki 236 katsayıyı atıyoruz. Örneklerin tabanında hata, sinyalin normunun $\%92$'sidir. Fourier tabanında $\%20$'si, Haar tabanında ise $\%2.9$'udur.

::: figure fig:sprs-coefficients {fig=c6-sprs-coefficients width=0.95}
Solda: sinyal. Sağda: üç ortonormal tabandaki en büyük 60 katsayısının büyüklükleri, azalan sırada, logaritmik ölçekte.
:::

Demek ki bir sinyal bir tabanda az sayıda, başka bir tabanda çok sayıda terim gerektirebilir. Önce $k$ terimin ne kadar iyi olabileceğini ölçüyor ve küçük katsayıları atarak gürültüyü gideriyoruz. Sonra ortonormal tabanlardan ayrılıyoruz. Daha büyük bir vektör ailesi bir sinyali yazmanın daha çok yolunu verir ve biz terim sayısı en az olan yolu arıyoruz. Bu arayış genel olarak zordur. Vektörler paralel olmaktan yeterince uzak olduğunda iki yöntem onu çözer: açgözlü bir yöntem ve bir doğrusal program. Sonunda aileyi verilerden öğreniyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir vektörün $k$ terimli en iyi yaklaşımını bulmak ve hatasını sınırlamak;
- Haar tabanını ve Fourier tabanını sıçramaları olan sinyallerde karşılaştırmak;
- gürültülü bir kaydı eşiklemeyle temizlemek ve düzeyin seçimini açıklamak;
- bir matrisin sparkını ve eşevreliliğini hesaplamak ve seyrek bir gösterimin biricik olup olmadığına karar vermek;
- dik eşleme takibini elle ve programla çalıştırmak;
- taban takibini bir doğrusal program olarak yazmak ve bir vektörün onu çözdüğünü bir sertifikayla ispatlamak;
- verilerden bir sözlük öğrenmek ve yöntemin neyi garanti ettiğini söylemek.

## Ön koşullar

A1'den en küçük kareler (@thm:least-squares-unique) ve sıfır uzayları (@def:null-space) gerekir. N7'den dik izdüşümler (@thm:hilb-decomposition), Parseval özdeşliği (@thm:hilb-parseval) ve Haar sistemi (@prop:hilb-haar-complete) gerekir. P1'den normal dağılım (@def:normal-law) ve olayların bir birleşimi için sınır (@thm:union-bound) gerekir. C4'ten yumuşak eşikleme (@def:prox-soft-thresholding) ve doğrusal programlar (@def:lpsx-linear-program) gerekir. @sec:sprs-uncertainty kısmı Donoho-Stark eşitsizliğini (@thm:uncp-donoho-stark) sürdürür.

Burada $\mathbb{K}$, $\mathbb{R}$ ya da $\mathbb{C}$'dir ve $\langle u, v \rangle = \sum_i \overline{u_i} v_i$'dir. Alt indissiz $\lVert x \rVert$ normu Öklid normudur. Bir $A$ matrisinin $m$ satırı ve $a_1, \dots, a_N$ olmak üzere $N$ sütunu vardır. Bir $S$ indis kümesi için $A_S$, $j \in S$ olan $a_j$ sütunlarının matrisidir; $x_S$ ise $x$'in bu indislere sahip elemanlarını içerir.
