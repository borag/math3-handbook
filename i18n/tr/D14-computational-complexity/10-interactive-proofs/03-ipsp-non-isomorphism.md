---
title: Çizgelerin izomorf olmaması
source: content/D14-computational-complexity/10-interactive-proofs/03-ipsp-non-isomorphism.md
source_hash: "04fd2a37"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Problem ve protokol

Bu kısımdaki çizgeler basittir ve $n \geq 1$ olmak üzere köşeleri $1, \dots, n$'dir. $\{1, \dots, n\}$'nin bir $\pi$ permütasyonu için $\pi(G)$, $G$'nin bütün $\{u, v\}$ ayrıtları için $\{\pi(u), \pi(v)\}$ ayrıtları olan çizge olsun. Demek ki $G \cong H$ olması, ancak ve ancak bir $\pi$ için $H = \pi(G)$ ise doğrudur.

İzomorf olmayan çizgelerden oluşan bütün $\langle G_0, G_1 \rangle$ ikililerinin $\mathrm{GNI}$ kümesine **çizgelerin izomorf olmaması problemi** (graph non-isomorphism problem) denir. İzomorf çizge ikililerinin kümesi $\mathrm{GI}$'dır. Bu küme, sertifika olarak bir permütasyonla $\mathrm{NP}$ içindedir. Demek ki $\mathrm{GNI} \in \mathrm{coNP}$ olur. (Bir çizge ikilisi olmayan bir kelime iki kümenin hiçbirinde değildir ve bir makine bunu polinom zamanda anlar.)

::: theorem thm:ipsp-gni (Goldreich, Micali, Wigderson) {lean="none: Mathlib has isomorphisms of graphs, but no interactive proofs"}
$\mathrm{GNI} \in \mathrm{IP}$ olur. En çok iki turlu öyle bir doğrulayıcı vardır ki her elemanı bir ispatlayıcı için $1$ olasılıkla kabul eder ve eleman olmayan her kelimeyi her ispatlayıcı için en çok $\frac13$ olasılıkla kabul eder.
:::

Protokol [@gmw1991] kaynağındandır.

::: proof
*Doğrulayıcı.* Bir çizge ikilisi olmayan bir kelimeyi reddeder. Köşe sayıları farklıysa soru sormadan kabul eder. Değilse iki çizgenin de köşeleri $1, \dots, n$'dir. İki turun her birinde $b \in \{0, 1\}$'i ve bir $\pi$ permütasyonunu, önceki her şeyden bağımsız olarak rastgele seçer. $H = \pi(G_b)$'yi gönderir. İki cevap da doğru $b$ ise kabul eder.

Düzgün dağılımlı bir permütasyon, $j \leq n$ için $\{1, \dots, j\}$ üzerinde düzgün dağılan sayılar gerektirir. Hilesiz paralar bunları kesin olarak vermez. Önce doğrulayıcının böyle sayıları olduğunu varsayarız ve sonunda paralara geri döneriz.

*Tamlık.* $G_0 \not\cong G_1$ olsun. O zaman $H \cong G_b$ ve $H \not\cong G_{1-b}$ olur. Dürüst ispatlayıcı bütün permütasyonlara bakar ve $H \cong G_i$ olan tek $i$ indisiyle cevap verir. Bu $b$'dir. Köşe sayıları farklı olan ikililer kümenin elemanlarıdır ve kabul edilirler.

*Sağlamlık.* $G_0 \cong G_1$ olsun, dolayısıyla bir $\sigma$ için $G_1 = \sigma(G_0)$ olur. $H$'nin $b$'den bağımsız olduğunu iddia ediyoruz. Her $K$ çizgesi için
$$ \Pr[\pi(G_1) = K] = \Pr[(\pi \circ \sigma)(G_0) = K] = \Pr[\pi(G_0) = K] , $$
olur, çünkü $\pi$ düzgün dağılıyorsa $\pi \circ \sigma$ da düzgün dağılır. Demek ki $H$'nin dağılımı $b = 0$ için ve $b = 1$ için aynıdır ve $H = K$ bilindikten sonra $b$ hâlâ, her biri $\frac12$ olasılıkla, $0$ ya da $1$'dir.

Bir ispatlayıcıyı ve birinci turun bütün seçimlerini sabitleyin. İkinci turda cevap, birinci mesajın ve $H$'nin bir fonksiyonudur. Birinci mesaj sabittir ve $H$, $b$'den bağımsızdır, dolayısıyla cevap $\frac12$ olasılıkla doğrudur. Aynısı birinci turda da geçerlidir. Sonuç olarak iki cevap birden $\frac14$ olasılıkla doğrudur.

*Paralar.* Doğrulayıcı permütasyonu yer değiştirmelerle yapar: $j = n, \dots, 2$ için $j$ yerindeki elemanla rastgele bir $i \leq j$ yerindeki elemanın yerlerini değiştirir. $i$'yi, sayı olarak okunan ve $j$ modülüne göre kalanı $i - 1$ olan, $\ell = 2 \lceil \log n \rceil + 5$ paralık bir bloktan alır. Kalanlar yalnızca son $2^\ell \bmod j$ blok yüzünden düzgün dağılmaz. Bunlar $n$'den az bloktur ve $2^\ell \geq 32 n^2$ olur. Böyle bir blok gelirse doğrulayıcı hemen kabul eder. İki turda $2n$'den az sayıya ihtiyacı vardır, dolayısıyla bunun olasılığı en çok $2n \cdot \frac{n}{32 n^2} = \frac{1}{16}$'dır. Böyle bir blok gelmezse bütün sayılar düzgün dağılır ve yukarıdaki ispat geçerlidir. Demek ki tamlık hâlâ $1$'dir ve sağlamlık hatası en çok $\frac14 + \frac1{16} = \frac{5}{16} < \frac13$'tür.
:::

## İspatlayıcının görmemesi gereken

Sağlamlık ispatı, ispatlayıcı hakkında tek bir olgu kullanır: cevabı, $b$'den bağımsız mesajların bir fonksiyonudur. İspatlayıcı bütün paraları görürse $b$'yi okur ve her zaman kazanır. Ama @sec:ipsp-set-size kısmında, aynı küme için açık paralı bir protokol vardır.

Teorem $\mathrm{coNP}$ içindeki öbür kümeler hakkında hiçbir şey söylemez, çünkü $H$ kopyası yalnızca simetrisi olan problemler için vardır. Tam kümeler başka bir yöntem gerektirir (@sec:ipsp-sum-check). Teorem sabit bir küme hakkındadır ve her kâhinle geçerlidir, çünkü doğrulayıcının kâhine ihtiyacı yoktur.

::: check chk:ipsp-non-isomorphism
1. İspat, $G_0$ ve $G_1$'in aynı $1, \dots, n$ köşeleri olmasını nerede kullanır?
2. Doğrulayıcı iki soruyu da bir mesaja koyuyor ve iki cevabı birden alıyor. Düzgün dağılımlı permütasyonlarla, eleman olmayan bir kelimenin hatası hâlâ $\frac14$ müdür?
3. Doğrulayıcı $b = 1$'i $\frac34$ olasılıkla seçiyor. Düzgün dağılımlı permütasyonlarla bir turun hatası nedir?
:::
