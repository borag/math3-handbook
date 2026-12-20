---
title: Birim kökler ve düzgün çokgenler
source: content/S23-vectors-and-complex-numbers/10-roots-of-unity/index.md
source_hash: "b7c4b6a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek sayılar üzerinde $x^6 = 1$ denkleminin iki çözümü vardır: $1$ ve $-1$. Karmaşık sayılar üzerinde ise altı çözümü vardır. Bu çözümler birim çember üzerinde eşit aralıklarla durur ve düzgün bir altıgenin köşeleridir (@fig:unity-opening).

::: figure fig:unity-opening {fig=s23-unity-opening width=0.5}
$z^6 = 1$ denkleminin altı çözümü. Her biri, kendinden öncekinin $0$ etrafında $60^\circ$ döndürülmüşüdür ve hep birlikte düzgün bir altıgenin köşeleridir. Yalnızca $1$ ve $-1$ gerçektir.
:::

Bölüm 9, kutupsal biçimdeki bir karmaşık sayının kuvvetleri için bir formül verdi. Bu bölüm o formülü tersine kullanır ve $z^n = w$ denklemini çözer. $z^n = 1$ denkleminin çözümleri $n$. dereceden birim köklerdir. Bunlar $n$ kenarlı düzgün bir çokgenin köşeleridir ve hepsi tek bir $\omega$ sayısının kuvvetleridir. Düzgün çokgenlerle ilgili sorular böylece $\omega$ ile yapılan hesaplara dönüşür. $\omega$ ile yapılan bazı hesaplar da $\cos 72^\circ$ gibi tam değerler verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. $z^n = 1$ denkleminin bütün çözümlerini bulmak ve onları düzgün bir çokgenin köşeleri olarak çizmek;
2. bir karmaşık sayının bütün $n$. dereceden köklerini kutupsal biçiminden, $a + bi$ sayısının kareköklerini ise gerçek ve sanal kısımlarından bulmak;
3. karmaşık katsayılı ikinci dereceden denklemleri çözmek;
4. birim köklerin toplamlarını ve çarpımlarını hesaplamak ve hangi birim köklerin ilkel olduğuna karar vermek;
5. düzgün bir çokgenin köşelerini merkezinden ve bir köşesinden hesaplamak ve bir üçgenin eşkenar olup olmadığını sınamak.

## Başlamadan önce

Bölüm 6 ile 9 arasını bilmeniz gerekir: bir karmaşık sayının [[modulus|modülü]] ve [[argument|argümanı]], [[polar-form|kutupsal biçim]] $r(\cos\theta + i\sin\theta)$, bir dönme ve bir uzatma olarak çarpma ve [[de-moivre-formula|De Moivre formülü]] $(\cos\theta + i\sin\theta)^n = \cos n\theta + i\sin n\theta$. Önceki ciltlerden kök formülünü, ikinci dereceden bir denklemin köklerinin toplamını ve çarpımını, bir de geometrik dizinin toplamını bilmeniz gerekir.

::: note {for=teachers}
Kısım 1 $z^n = 1$ denklemini De Moivre formülüyle çözer ve $\omega$ sayısını adlandırır. Kısım 2 aynı çokgeni herhangi bir sayının $n$. dereceden köklerine taşır, ayrıca $a + bi$ biçiminde karekökleri ve $\mathbb{C}$ üzerinde kök formülünü verir. Kısım 3 birim köklerin toplamının 0 olduğunu ispatlar ve bunu $\cos 72^\circ$ değerini hesaplamak için kullanır. Kısım 4 düzgün çokgenleri cebire dönüştürür. Olağan güçlük sayımdadır. Öğrenciler iki tarafın gerçek bir kökünü alıp çözümleri kaybeder (@pit:uni-real-root). Ya da $k = 0, 1, \dots, n$ değerlerini sıralayıp aynı noktayı iki kez bulur (@pit:uni-count). Sınıftan her cevabı bir çokgen olarak çizmesini isteyin: yanlış sayım hemen görünür. Bölüm 11, bir polinomun $z - c$ çarpanlarına ayrılmasını gerektirir ve @exr:uni-z4-real alıştırması buna hazırlar.
:::
