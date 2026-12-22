---
title: Matris analizi
source: content/A2-advanced-linear-algebra/13-matrix-analysis/index.md
source_hash: "dd338890"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki bölümler kesin sorular sordu: bir özvektör var mı, Jordan biçimi nedir? Bu bölüm ise şeylerin ne kadar büyük olduğunu ve ne kadar kaydığını soruyor. Bir matris bir vektörü en çok ne kadar uzatabilir? Kuvvetleri ne kadar hızlı büyür ya da küçülür? $A$'nın elemanları biraz değişirse $Ax = b$ denkleminin çözümü ya da $A$'nın bir özdeğeri ne kadar kayabilir? Bu sorulara çoğu zaman özdeğerleri hesaplamadan cevap verebilirsiniz. @fig:man-opening ana örneği gösteriyor: bir matrisin elemanlarından çizilmiş ve altı özdeğerini içeren altı disk.

::: figure fig:man-opening {fig=a2-man-opening width=0.95}
Karmaşık bir $6 \times 6$ matrisin Gershgorin diskleri. $D_i$ diskinin merkezi $a_{ii}$'dir ve yarıçapı, $i$. satırın öbür elemanlarının büyüklüklerinin toplamıdır. Altı özdeğer (noktalar) disklerin birleşiminde yer alır. Birleşim dört parçadan oluşur ve bu parçalar 2, 2, 1 ve 1 özdeğer içerir; parçanın her diski için bir özdeğer.
:::

Araçlar normlardır. Matrislerin bir normu bir matrisin uzatmasını ölçer; spektral yarıçap, yani özdeğerlerin büyüklüklerinin en büyüğü ise büyük $k$ için $A^k$ kuvvetlerini denetler. Bunlarla bir doğrusal denklem sisteminin hatasını koşul sayısıyla sınırlarız, özdeğerlerin yerini disklerle belirleriz ve Hermitsel matrislerin özdeğerlerini min-max ilkesiyle karşılaştırırız. Son iki kısım, A1'in Markov zincirleri için ispatsız kullandığı, negatif olmayan matrisler üzerine Perron ve Frobenius teoremini ispatlar ve bir zincirin durağan durumuna yaklaşma hızını bulur.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir matrisin $\lVert A \rVert_1$, $\lVert A \rVert_2$ ve $\lVert A \rVert_\infty$ normlarını hesaplamak ve bunlarla spektral yarıçapı sınırlamak;
- $\rho(A)$ değerine bakarak $A^k \to 0$ olup olmadığına karar vermek ve $I - A$ matrisinin tersini bir seriyle bulmak;
- $Ax = b$ sisteminin hesaplanmış bir çözümünün hatasını koşul sayısı ve artık ile sınırlamak;
- özdeğerlerin yerini Gershgorin diskleriyle belirlemek ve bir pertürbasyon altında ne kadar kaydıklarını sınırlamak;
- Hermitsel matrislerin özdeğerlerini karşılaştırmak için min-max ilkesini kullanmak;
- indirgenemez, negatif olmayan bir matrisin Perron kökünü ve Perron vektörünü, ayrıca bir Markov zincirinin yakınsama hızını bulmak.

## Ön koşullar

N1'den dizileri, limitleri ve serileri, geometrik seri ve karşılaştırma testiyle birlikte bilmeniz gerekir. A1'den [[spectral-norm|spektral norm]] ve [[frobenius-norm|Frobenius normu]] ile bunların tekil değerlerle yazılan formüllerini (@def:spectral-norm, @def:frobenius-norm, @thm:norm-sigma), [[condition-number|koşul sayısı]]nı (@def:condition-number), [[rayleigh-quotient|Rayleigh bölümü]]nü (@thm:rayleigh) ve Perron teoremiyle birlikte [[markov-chain|Markov zincirleri]]ni (@def:stochastic-matrix, @def:regular-chain, @thm:perron-positive) bilmeniz gerekir.

Bölüm 6'dan Jordan biçimini ve bir Jordan bloğunun kuvvetlerini (@prop:jor-power) bilmeniz gerekir. Bölüm 8 ve 9'dan eşlenik devriği $A^*$, Hermitsel matrisleri ve gerçek özdeğerlerini (@def:cip-self-adjoint, @thm:cip-self-adjoint-real), Schur biçimini (@thm:spec-schur) ve spektral teoremi (@thm:spec-complex) bilmeniz gerekir.
