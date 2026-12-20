---
title: Birimin ayrışımları, Sard ve Whitney gömme teoremi
source: content/G4-manifolds/04-partitions-whitney/index.md
source_hash: "89bf3234"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Üç açık yay $S^1$ çemberini örter. Her yayın üzerine, yayın içinde pozitif, dışında $0$ olan pürüzsüz bir fonksiyon koyabiliriz. Üç fonksiyonun her noktada toplamının $1$ olmasını sağlayabiliriz. @fig:pou-opening bunu gösteriyor. Böyle bir aileye pürüzsüz birimin ayrışımı denir. Bu aile sayesinde her yay üzerinde, bir haritada, bir nesne kurabilir ve parçaları toplayarak bütün çember üzerinde tek bir nesne elde edebiliriz. Aynı yöntem, yayların yerine haritalarla her pürüzsüz manifoldda işe yarar.

::: figure fig:pou-opening {fig=g4-pou-opening width=1.0}
(a) Üç yarıçapta çizilen $U_1$, $U_2$ ve $U_3$ açık yaylarıyla örtülen $S^1$ çemberi. (b) Üç yay örtüsüne bağlı bir pürüzsüz birimin ayrışımı $\psi_1, \psi_2, \psi_3$, $\theta \in [0, 2\pi]$ açısı üzerinde çizilmiştir. Üç grafik üst üste yığılmıştır, bu yüzden en üstteki eğri $\psi_1 + \psi_2 + \psi_3 = 1$ eğrisidir. Her $\psi_k$, kendi yayının dışında $0$'dır.
:::

Bu bölümde tümsek fonksiyonları ve pürüzsüz birimin ayrışımlarını kurar, onları parçaları yapıştırmak için kullanırız. İkinci araç ölçümdür: Sard teoremi, pürüzsüz bir dönüşümün kritik değerlerinin sıfır ölçülü bir küme oluşturduğunu söyler. Bu iki araçla, Whitney'nin yaptığı gibi, $n$ boyutlu her kompakt manifoldu $\mathbb{R}^{2n+1}$ içine gömeriz. Bu, Bölüm 1'deki şu soruyu cevaplar: haritalarla tanımlanan bir manifold sonuçta bir $\mathbb{R}^N$ uzayının alt kümesi midir? Sard teoremi ayrıca transversalliği ve bir dönüşümün mod $2$ derecesini, onunla da Brouwer sabit nokta teoremini verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{R}^n$ üzerinde ve bir manifold üzerinde pürüzsüz tümsek fonksiyonları kurmak ve hiçbir analitik fonksiyonun onların işini yapamayacağını açıklamak;
- her pürüzsüz manifoldun üzerinde pürüzsüz birimin ayrışımları bulunduğunu ispatlamak ve bunları kesme fonksiyonları, genişletmeler ve tüketme fonksiyonları için kullanmak;
- bir manifoldda sıfır ölçülü kümeleri tanımlamak, daha küçük boyutlu bir manifoldun görüntüsünün sıfır ölçülü olduğunu ispatlamak ve Sard teoremini ifade edip kullanmak;
- $n$ boyutlu kompakt bir manifoldu $\mathbb{R}^{2n+1}$ içine gömmek, $\mathbb{R}^{2n}$ içine daldırmak ve $\mathbb{R}P^2$ uzayını $\mathbb{R}^4$ içine gömmek;
- bir dönüşümün bir altmanifolda transversal olup olmadığına karar vermek ve transversal bir dönüşümün altında bir altmanifoldun ters görüntüsünü kullanmak;
- bir dönüşümün mod $2$ derecesini hesaplamak ve onunla Brouwer sabit nokta teoremini ispatlamak;
- $S^1$ üzerinde bir birimin ayrışımını ve bir $S^1$ dönüşümünün derecesini bir programla hesaplamak.

## Ön koşullar

Bölüm 1'den pürüzsüz manifoldları, sınırı olan manifoldları ve $S^n$ küresini bilmeniz gerekir (@def:smf-smooth-manifold, @def:smf-manifold-with-boundary, @thm:smf-sphere). Bölüm 2'den pürüzsüz dönüşümleri, teğet uzayı, diferansiyeli ve bir noktadaki tümsek fonksiyonunu bilmeniz gerekir (@def:tgt-smooth-map, @def:tgt-tangent-space, @def:tgt-differential, @lem:tgt-bump). Ayrıca manifoldlarda ters fonksiyon teoremini bilmeniz gerekir (@thm:tgt-inverse-function). Bölüm 3'ten [[immersion|daldırmaları]], [[smooth-embedding|pürüzsüz gömmeleri]], [[embedded-submanifold|gömülü altmanifoldları]] ve [[regular-value-smooth-map|regüler değerleri]] bilmeniz gerekir (@def:sie-immersion, @def:sie-smooth-embedding, @def:sie-embedded-submanifold, @def:sie-regular-value). Bunlarla birlikte regüler seviye kümesi teoremini de bilmeniz gerekir (@thm:sie-regular-level-set). G1'den bir fonksiyonun [[function-support|desteğini]] (@def:ury-support), [[partition-of-unity|birimin ayrışımlarını]] (@def:ury-partition-of-unity, @thm:metz-partition), [[proper-map|has dönüşümleri]] (@def:tcpt-proper) ve [[homotopy|homotopileri]] (@def:fsp-homotopy) bilmeniz gerekir. N2 ve N3'ten [[measure-zero|sıfır ölçülü]] kümeleri (@rem:mult-measure-zero, @def:leb-measure-zero), Taylor formülünü (@thm:taylor-higher-order-rn) ve ortalama değer eşitsizliğini (@thm:mean-value-inequality) bilmeniz gerekir.
