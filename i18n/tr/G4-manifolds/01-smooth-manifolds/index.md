---
title: Pürüzsüz manifoldlar
source: content/G4-manifolds/01-smooth-manifolds/index.md
source_hash: "22af8ce7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:smf-opening içindeki dört uzay, bu kitabın test uzaylarıdır. $S^2$ küresi ve $T^2$ simidi $\mathbb{R}^3$ içinde durur ve onları görebiliriz. Diğer ikisini görmek daha zordur. Gerçek projektif düzlem $\mathbb{R}P^2$, $\mathbb{R}^3$ içinde $0$'dan geçen doğruların kümesidir; $SO(3)$ dönme grubu ise uzayın dönmelerinin kümesidir. Resim, $\mathbb{R}P^2$'yi karşıt sınır noktaları tek nokta sayılan bir daire olarak, $SO(3)$'ü de karşıt sınır noktaları tek nokta sayılan bir yuvar olarak çizer. Bu resimler $\mathbb{R}^3$ içinde doğal bir biçimde durmaz. Dört uzayın ortak bir özelliği vardır: her noktanın yakınında düzlemin ya da uzayın bir parçasına benzerler ve orada diferansiyel ve integral hesabı yapabiliriz.

::: figure fig:smf-opening {fig=g4-smf-opening width=1.0}
Dört test uzayı. (a) $S^2$ küresi. (b) $T^2$ simidi. (c) Gerçek projektif düzlem: $p$ ve $-p$ sınır noktaları, eşleşen okların gösterdiği gibi yapıştırılmış bir daire. (d) Dönme grubu: yarıçapı $\pi$ olan yuvarın $t\mathbf{n}$ vektörü, $\mathbf{n}$ ekseni etrafında $t$ açısı kadar dönmedir ve $\pi\mathbf{n}$ ile $-\pi\mathbf{n}$ sınır noktaları aynı dönmedir.
:::

Harita, bir uzayın bir parçasından $\mathbb{R}^n$'nin bir açık kümesine giden bir dönüşümdür. G1 topolojik manifoldu tanımlamak için haritaları kullandı. Diferansiyel ve integral hesabı yapmak için daha fazlasına ihtiyacımız var: iki haritanın örtüştüğü yerde birinden ötekine geçiş pürüzsüz olmalıdır. Böyle haritalardan oluşan bir aile pürüzsüz bir atlastır ve pürüzsüz manifold, pürüzsüz bir atlası olan bir uzaydır. Bu bölüm tanımları verir, onları dört test uzayında kontrol eder ve çok daha fazla örnek kurar: çarpımlar, projektif uzaylar, Grassmann manifoldları ve sınırı olan manifoldlar. Sonraki bölümler bu uzaylarda diferansiyel ve integral hesabı yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki orijinli doğruyu ve uzun doğruyu örnek alarak bir manifoldun neden Hausdorff ve ikinci sayılabilir olması gerektiğini açıklamak;
- iki haritanın geçiş dönüşümünü hesaplamak ve iki haritanın pürüzsüz uyumlu olup olmadığını test etmek;
- pürüzsüz bir atlasın maksimal atlasını betimlemek ve $\mathbb{R}$'nin $x$ ve $x^3$ haritalarının iki pürüzsüz yapı verdiğini göstermek;
- harita lemmasıyla bir kümeden ve bir dönüşüm ailesinden pürüzsüz bir manifold kurmak;
- açık kümeler, grafikler, çarpımlar, $S^n$ küreleri, $T^n$ simitleri, gerçek projektif uzaylar ve Grassmann manifoldları için pürüzsüz atlaslar vermek;
- $SO(3)$'ü eksen ve açıyla ve Cayley dönüşümüyle betimlemek ve onu $\mathbb{R}P^3$ ile ilişkilendirmek;
- sınırı olan manifoldu tanımlamak, sınırını ve içini bulmak;
- geçiş dönüşümlerini ve onların Jacobi matrislerini örnek noktalarda bir programla hesaplamak.

## Ön koşullar

G1'den [[topological-manifold|topolojik manifoldlar]] (@def:ury-manifold), [[hausdorff-space|Hausdorff uzayları]] (@def:tcpt-hausdorff), [[second-countable|ikinci sayılabilir uzaylar]] (@def:sax-second-countable), [[subspace-topology|alt uzay topolojisi]] ve [[product-topology|çarpım topolojisi]], [[quotient-topology|bölüm topolojisi]] (@def:spq-quotient) ve [[orbit-space|yörünge uzayları]] (@def:spq-orbit-space) ile [[top-homeomorphism|homeomorfizmalar]] (@def:tmap-homeomorphism) gerekir. N2'den $\mathbb{R}^n$'nin açık kümeleri arasındaki [[smooth-function|pürüzsüz dönüşümler]], [[jacobian-matrix|Jacobi matrisi]], açık kümelerin [[diffeomorphism|difeomorfizmaları]] ve ters fonksiyon teoremi (@thm:inverse-function) gerekir. A1'den [[orthogonal-matrix|ortogonal matrisler]] (@prop:orth-matrix-group) ve [[determinant|determinant]] gerekir.
