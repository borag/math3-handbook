---
title: "Temsiller ve grup cebiri üzerinde modüller"
source: content/A8-representations-of-finite-groups/01-representations-modules/index.md
source_hash: "3409664a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eşkenar bir üçgenin altı simetrisi vardır: üç dönme ve üç yansıma. Her biri düzlemin bir doğrusal dönüşümüdür, bu yüzden her birinin $2 \times 2$ bir matrisi vardır ve iki simetrinin çarpımının matrisi, matrislerinin çarpımıdır. @fig:rgal-opening altı matrisi gösterir. Aynı altı simetri üç köşeyi de permüte eder ve böylece $\mathbb{R}^3$ üzerinde $3 \times 3$ permütasyon matrisleriyle etki eder. Bir grup kaç farklı yolla matrislerle etki edebilir ve bu etkiler bize grup hakkında ne söyler?

::: figure fig:rgal-opening {fig=a8-rgal-opening width=0.95}
Köşeleri $1, 2, 3$ olan üçgenin altı simetrisi. Her panel, simetrinin etiketli köşeleri nereye gönderdiğini ve simetrinin standart tabandaki $2 \times 2$ matrisini gösterir. Üst satırda $1, r, r^2$ dönmeleri, alt satırda $s_1, s_2, s_3$ yansımaları vardır; $s_i$, $i$ köşesini sabit bırakır.
:::

Bu bölüm kitabın dilini kurar. Bir $G$ grubunun temsili, $G$'den bir vektör uzayının tersinir doğrusal dönüşümlerine giden bir homomorfizmadır. Birçok örnek göreceğiz: permütasyon matrisleri, düzenli temsil, devirli gruplar için birim kökleri, kare, kuaterniyonlar, bir dörtyüzlünün ve bir küpün dönmeleri. Örgüleyen dönüşümler iki temsili karşılaştırır; indirgenemez temsiller ise daha küçük parçası olmayan temsillerdir. Sonra bir temsilin, grup cebiri üzerinde bir modülle aynı şey olduğunu göstereceğiz; böylece A6'nın sonuçları kullanılabilir. Eski temsillerden yenilerini kuracağız, grubun sabit bıraktığı vektörleri bulacağız ve birkaç küçük grubun bütün indirgenemez temsillerini elle bulacağız. Bir Go paketi bir grubu üreteçlerinden kurar ve verilen matrislerin bir temsil tanımlayıp tanımlamadığını kontrol eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük bir grubun bir temsilini matrislerle yazmak, onu kontrol etmek ve tabanı değiştirmek;
- aşikâr temsili, işaret temsilini, permütasyon temsillerini, düzenli ve standart temsilleri ve $C_n$, $D_4$, $Q_8$, $A_4$ ve $S_4$'ün bu bölümdeki temsillerini vermek;
- bir dönüşümün örgüleyen dönüşüm olup olmadığına ve bir alt uzayın alt temsil olup olmadığına karar vermek ve bir temsilin indirgenemez olduğunu ispatlamak;
- $G$'nin $k$ üzerindeki temsilleri ile $k[G]$ üzerindeki modüller arasında geçiş yapmak ve Schur lemmasını kullanmak;
- duali, tensör çarpımını ve $\operatorname{Hom}(V, W)$ üzerindeki temsili kurmak, değişmez vektörleri ve doğrusal karakterleri bulmak;
- $C_n$, $C_2 \times C_2$, $S_3$ ve $D_4$'ün $\mathbb{C}$ üzerindeki bütün indirgenemez temsillerini listelemek.

## Ön koşullar

A6'dan $k[G]$ [[group-algebra|grup cebiri]] ve modülleri (Bölüm 1), [[dual-module|dual modül]] (Bölüm 6) ve [[schur-lemma|Schur lemmasıyla]] birlikte [[simple-module|basit modüller]] (Bölüm 10) gerekir. A3'ten [[group-action|grup etkileri]], yörüngeler ve sabitleyenler (Bölüm 4), [[dihedral-group|dihedral gruplar]] (Bölüm 1), [[quaternion-group|kuaterniyon grubu]] (Bölüm 2) ve [[commutator-subgroup|komütatör alt grubu]] (Bölüm 3) gerekir. A2'den [[dual-space|dual uzaylar]] (Bölüm 3) ve [[kronecker-product|Kronecker çarpımıyla]] birlikte [[tensor-product|tensör çarpımı]] (Bölüm 11) gerekir.
