---
title: Doğrusal sistemler için yinelemeli yöntemler
source: content/C1-numerical-analysis/08-iterative-methods/index.md
source_hash: "dab98095"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$64 \times 64$ noktalı bir ızgaraya ısıtılmış bir plaka koyun ve her noktadaki sıcaklığı sorun. Denklemler, 4096 mertebesinde bir doğrusal denklem sistemi oluşturur ve her satırda en çok beş sıfırdan farklı eleman vardır. @fig:itm-opening, matrisi hiç ayrıştırmayan dört çözüm yolunu gösterir. Her biri yalnızca matrisle çarpar ya da ızgara üzerinde süpürme yapar. 300 süpürmeden sonra Jacobi ve Gauss-Seidel yöntemleri tek bir basamak bile kazanamamıştır. Ardışık aşırı gevşetme 11 basamak kazanır, eşlenik gradyanlar ise yaklaşık 120 adımda 8 basamağa ulaşır. Dört yöntemin de adım başına maliyeti yaklaşık aynıdır. Aralarındaki fark, hatanın adımdan adıma nasıl azaldığındadır ve bu bölüm bunun nedenini açıklar.

::: figure fig:itm-opening {fig=c1-itm-opening width=0.9}
$64 \times 64$ bilinmeyenli ve $f = 1$ olan model problemde dört yöntemin bağıl artığı $\lVert b - A x_k \rVert_2 / \lVert b \rVert_2$, $k$ adımına karşı çizilmiştir. Jacobi (gri) ve Gauss-Seidel (siyah, ince) yöntemleri 300 adımdan sonra neredeyse hiç ilerlememiştir. En iyi parametreli SOR düzenli olarak azalır. Eşlenik gradyanlar (vurgu rengi) önce 1'in biraz üzerine çıkar, sonra en hızlı biçimde azalır.
:::

Bölüm 7, $Ax = b$ sistemini yok etme ile çözdü. İki ve üç boyutlu diferansiyel denklemlerden gelen büyük seyrek matrislerde yok etme sıfırları doldurur ve ayrışım çarpanları belleğe sığmaz. Bir yinelemeli yöntem, $x$'e yakınsayan bir $x_0, x_1, \dots$ dizisi kurar ve artık küçüldüğünde durur. Klasik yöntemleri (Jacobi, Gauss-Seidel ve SOR) matrisin parçalanışları olarak inceleriz. Sonra simetrik pozitif tanımlı bir $A$ için $Ax = b$ sistemini bir minimizasyon problemi olarak ele alırız. Bu bizi eşlenik gradyanlara ve ön koşullandırmaya götürür.

Programlar `examples/C1/iterative/` içinde, şekil programları ise `figs/C1/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir ve iki boyutta ayrık Laplasyeni kurmak, özdeğerlerini ve özvektörlerini bulmak ve koşul sayısını kestirmek;
- bir yinelemeli yöntemi matris parçalanışı olarak yazmak ve yakınsamasına ve hızına yinelemenin matrisinin spektral yarıçapından karar vermek;
- Jacobi, Gauss-Seidel ve SOR yöntemlerini çalıştırmak, ne zaman yakınsadıklarını ispatlamak ve model problem için gevşetme parametresini seçmek;
- en dik iniş yöntemini ve eşlenik gradyanları bir ikinci dereceden fonksiyonu minimize eden yöntemler olarak açıklamak ve hatalarını koşul sayısıyla sınırlamak;
- eşlenik gradyanları Jacobi ya da eksik Cholesky ön koşullandırıcısıyla ön koşullandırmak ve her yöntemin model problemdeki iş yükünü saymak.

## Ön koşullar

Bölüm 6'dan ikinci merkezi farkı ve hatasını (@prop:qdr-central-error) bilmeniz gerekir. Bölüm 7'den bant matrisleri (@def:dls-band), kesin olarak köşegen baskın matrisleri (@def:dls-diagonally-dominant) ve [[fill-in|dolgu]] kavramını (@def:dls-fill-in) bilmeniz gerekir. Bölüm 4'ten Chebyshev polinomlarını (@def:bap-chebyshev-t) ve $[-1, 1]$ dışındaki büyüklüklerini (@eq:bap-chebyshev-outside) bilmeniz gerekir. A2'den [[spectral-radius|spektral yarıçapı]] ve Gelfand formülünü (@thm:man-gelfand), ayrıca [[conjugate-gradient|eşlenik gradyan yöntemini]] ve en iyilik özelliğini (@thm:nla-cg-optimal) bilmeniz gerekir. A1'den [[positive-definite|pozitif tanımlı matrisleri]] ve [[condition-number|koşul sayısını]] bilmeniz gerekir. N2'den [[gradient-descent|gradyan inişini]] bilmeniz gerekir.
