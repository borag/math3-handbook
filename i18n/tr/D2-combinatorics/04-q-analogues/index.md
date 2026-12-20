---
title: q-analoglar ve Gauss binom katsayıları
source: content/D2-combinatorics/04-q-analogues/index.md
source_hash: "eba6fefc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki sıfırdan ve iki birden oluşan altı kelime vardır. @fig:qan-opening içindeki resim her kelimeyi yukarı ve sağa doğru adımlardan oluşan bir yol olarak çizer ve karenin yolun üstünde kalan hücrelerini boyar. Alanlar $0, 1, 2, 2, 3, 4$ olur. Bunları tek bir polinomda bir araya getirirseniz $1 + q + 2q^2 + q^3 + q^4$ elde edersiniz. $q = 1$ için bu $6 = \binom{4}{2}$ eder. Polinom, sayıdan daha ince bir sayımdır: her yolun alanını hatırlar.

::: figure fig:qan-opening {fig=d2-qan-opening width=1.0}
$2 \times 2$ boyutlu bir karenin sol alt köşesinden sağ üst köşesine giden altı kafes yolu, üstlerinde kalan boyalı hücrelerin sayısına göre sıralanmıştır. Her yolun altında kelimesi vardır: 1 için sağa, 0 için yukarı bir adım atılır. Alanlar $0, 1, 2, 2, 3, 4$ olur.
:::

Aynı polinom iki şeyi daha sayar. $q = 2$ için $1 + 2 + 8 + 8 + 16 = 35$ verir. $35$, elemanları 0 ve 1 olan ve 2 modülünde toplanan 4 uzunluğundaki vektörlerin uzayında orijinden geçen düzlemlerin sayısıdır. $q = 3$ için $130$ verir: 3 modülündeki tam sayılar üzerinde böyle düzlemlerin sayısı. Bu bölüm, aynı polinomun neden hem yolları alanlarına göre hem de sonlu bir cisim üzerindeki bir uzayın alt uzaylarını saydığını açıklar.

Bu polinomlar Gauss binom katsayılarıdır. Her biri bir binom katsayısının bir $q$-analogudur: $q = 1$ için binom katsayısına dönüşen, $q$ cinsinden bir polinom. Bunları $1 + q + \dots + q^{n-1}$ biçimindeki $q$-tam sayılardan ve Bölüm 3'te permütasyonların inversiyonlarının polinomu olarak karşılaştığımız $q$-faktöriyellerden kurarız. Bu polinomlar Pascal türünden iki kuralı sağlar, bir kutudaki bölüntüleri sayar ve Cauchy'nin $q$-binom teoreminde bir çarpımı açar. $\mathbb{F}_p$ cismi üzerinde alt uzayları sayarlar, $q$-faktöriyel de alt uzay zincirlerini sayar. Son kısım bu bilgileri bir sözlükte toplar. Bu sözlük, kümeler hakkındaki ifadeleri vektör uzayları hakkındaki ifadelere çevirir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $q$-tam sayıları, $q$-faktöriyelleri ve Gauss binom katsayılarını oran biçimleriyle ve $q$-Pascal kurallarıyla hesaplamak;
- sıfır ve birlerden oluşan kelimelerin inversiyonlarını, bir kutudaki bölüntüleri ve kafes yollarını alanlarına göre Gauss binom katsayılarıyla saymak;
- bir yolu keserek $q$-Vandermonde özdeşliğini ispatlamak;
- $\mathbb{F}_p^n$ uzayının sıralı tabanlarını, tersinir matrislerini ve her boyuttaki alt uzaylarını saymak ve alt uzayları indirgenmiş basamak biçimiyle bölüntülerle eşlemek;
- $q$-binom teoremini iki yolla ispatlamak ve Euler'in iki sonsuz çarpımını türetmek;
- alt uzayların maksimal zincirlerini saymak ve kümeler hakkındaki ifadelerle alt uzaylar hakkındaki ifadeler arasında geçiş yapmak.

## Ön koşullar

F1'den [[binomial-coefficient|binom katsayılarını]] ve [[pascal-triangle|Pascal üçgenini]] (Bölüm 7) ve bir kısmi sıralamanın [[hasse-diagram|Hasse diyagramını]] (Bölüm 6) bilmeniz gerekir. D1'den [[lattice-path|kafes yollarını]] ve [[vandermonde-identity|Vandermonde özdeşliğini]] (Bölüm 3), [[integer-partition|tam sayı bölüntülerini]] ve [[formal-power-series|formal kuvvet serilerini]] (Bölüm 7) ve [[conjugate-partition|eşlenik bölüntüleri]] (Bölüm 8) bilmeniz gerekir. A1'den [[reduced-echelon-form|indirgenmiş basamak biçimini]] (Bölüm 2), [[field|cisimleri]] (Bölüm 4) ve [[basis|tabanları]] ile [[dimension|boyutu]] (Bölüm 5) bilmeniz gerekir. Bölüm 3'ten bir permütasyonun [[inversion-of-permutation|inversiyonlarını]] ve onların üreteç polinomunu bilmeniz gerekir.
