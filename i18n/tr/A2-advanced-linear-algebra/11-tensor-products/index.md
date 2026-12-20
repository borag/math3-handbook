---
title: Tensör çarpımları
source: content/A2-advanced-linear-algebra/11-tensor-products/index.md
source_hash: "4828c683"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İç çarpım, iki matrisin çarpımı ve iki polinomun çarpımı, diğer çarpan sabit tutulduğunda her çarpanda doğrusaldır. Böyle bir dönüşüm çift doğrusaldır ve ikililer üzerinde bir doğrusal dönüşüm değildir: iki çarpanı da iki katına çıkarırsanız çarpım dört katına çıkar.

Tensör çarpımı bunu düzeltir. $V$ ve $W$ gibi iki uzay için yeni bir $V \otimes W$ uzayı ve şu özelliği taşıyan bir $(v, w) \mapsto v \otimes w$ çift doğrusal dönüşümü verir: $V \times W$ üzerindeki her çift doğrusal dönüşüm, $V \otimes W$ üzerinde bir doğrusal dönüşüme dönüşür. $V$'nin bir $e_1, \dots, e_m$ tabanı ve $W$'nin bir $f_1, \dots, f_n$ tabanı varsa, $mn$ tane $e_i \otimes f_j$ tensörü $V \otimes W$'nin bir tabanını oluşturur ve $V \otimes W$'nin bir elemanı $mn$ sayıdan oluşan bir tablodur. @fig:tp-opening içindeki resim, $m = n = 3$ için dokuz taban tensörünü ve bir $v \otimes w$ tensörünün tablosunu gösteriyor.

::: figure fig:tp-opening {fig=a2-tp-opening width=0.95}
(a) $F^3 \otimes F^3$ uzayının dokuz taban tensörü $e_i \otimes f_j$: $i$ satırı $e_i$'ye, $j$ sütunu $f_j$'ye aittir. (b) $v = (1, 2, -1)$ ve $w = (2, 0, 3)$ için $v \otimes w$ tensörünün katsayıları: $(i, j)$ hücresi $v_i w_j$ değerini tutar. Her satır $w$'nin bir katıdır ve her sütun $v$'nin bir katıdır, bu yüzden tablo rankı 1 olan bir matristir. Daha koyu hücreler daha büyük sayılar tutar.
:::

Bölümün ilk teması bir tensörün rankıdır: tensörü toplam olarak veren $v \otimes w$ terimlerinin en küçük sayısı. İki indisli tablolar için bu, bir matrisin rankıdır. Üç indisli tablolar için bu daha zor bir sayıdır ve bir çift doğrusal dönüşümün maliyetini ölçer. İki $2 \times 2$ matrisin çarpımının tensörünün rankı 8 değil 7'dir ve Strassen 1969'da $n \times n$ matrisleri bu yolla yaklaşık $n^{2.81}$ işlemle çarptı.

İkinci tema, tensör çarpımının bu kitabın yapılarını birleştirmesidir. $V$'den $W$'ye bir doğrusal dönüşüm, $V^{*} \otimes W$ içinde bir tensördür ve iki matrisin Kronecker çarpımı, dönüşümlerin bir tensör çarpımının matrisidir. $\mathbb{C}$ ile alınan bir tensör çarpımı, gerçek bir uzayı karmaşık bir uzaya dönüştürür.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- tensör çarpımının evrensel özelliğini ifade etmek, $V \otimes W$'yi serbest bir uzayın bölüm uzayı olarak kurmak ve tek bir izomorfizma farkıyla tek olduğunu ispatlamak;
- $e_i \otimes f_j$ tabanıyla hesap yapmak, $V \otimes W$ içindeki bir tensörü matris olarak okumak ve rankını bulmak;
- iki matrisin Kronecker çarpımını oluşturmak ve determinantını, izini, tersini ve özdeğerlerini çarpanlarınınkilerden hesaplamak;
- $AXB = C$ ya da $AX + XB = C$ denklemini bir Kronecker matrisiyle doğrusal denklem sistemi olarak yazmak;
- $V^{*} \otimes W$ uzayını $\operatorname{Hom}(V, W)$ ile özdeşleştirmek ve izi bir daralma olarak hesaplamak;
- gerçek bir uzayın ve gerçek bir operatörün karmaşıklaştırmasını oluşturmak ve karmaşık özdeğerlerinin verdiği gerçek değişmez düzlemleri bulmak;
- iki $2 \times 2$ matrisin çarpımını yedi çarpmayla yazmak ve bir tensörün rankının $\omega$ üssünü nasıl sınırladığını açıklamak.

## Ön koşullar

Bölüm 1'den bir [[field|cisim]] üzerinde [[vector-space|vektör uzaylarını]], [[basis|tabanları]] ve [[dimension|boyutu]], $\operatorname{Hom}(V, W)$ [[linear-map|doğrusal dönüşümler]] uzayını ve boyutunu (@prop:fld-dim-hom) ve bir doğrusal dönüşümün bir tabanda istenen değerleri alabileceği gerçeğini (@thm:fld-free-on-basis) bilmeniz gerekir. @sec:tp-construction, tensör çarpımını, Bölüm 2'deki bölüm uzayının evrensel özelliğiyle (@def:quo-quotient-space, @thm:quo-universal) bir bölüm uzayı olarak kurar. @sec:tp-bases ve @sec:tp-hom, Bölüm 3'teki dual uzayı ve dual tabanı (@def:dual-space, @thm:dual-basis) kullanır. Bölüm 4'ten bir karmaşık matrisin üçgen biçimini (@thm:inv-triangularization) ve gerçek bir operatörün değişmez düzlemlerini (@prop:inv-real-invariant) bilmeniz gerekir.

A1'den [[matrix-product|matris çarpımını]] ve bloklarla çarpımı (@prop:block-product), bir matrisin [[rank-of-matrix|rankını]], çarpım kuralıyla [[determinant|determinantları]] (@thm:det-product), [[trace|izi]], [[permutation-matrix|permütasyon matrislerini]] ve gerçek bir matrisin karmaşık özdeğerlerini (@prop:eig-conjugate) bilmeniz gerekir. @sec:tp-rank, işlemleri D1'deki büyük O gösterimiyle sayar ve böl ve yönet yönteminin verdiği türden bir indirgeme bağıntısını çözer.
