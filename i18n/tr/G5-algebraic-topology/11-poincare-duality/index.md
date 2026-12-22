---
title: "Poincaré dualitesi"
source: content/G5-algebraic-topology/11-poincare-duality/index.md
source_hash: "95bc6e75"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simidi, $7$ köşesi ve $21$ ayrıtı olan $14$ üçgene kesin. Her üçgenin içine yeni bir köşe koyun, bir ayrıtı ortak olan iki üçgenin yeni köşelerini birleştirin ve yeni çizgenin yüzlerine bakın. Her eski köşenin çevresinde bir altıgen vardır (@fig:pdual-opening). $7, 21, 14$ sayıları $14, 21, 7$'ye, $k$ boyutu $2 - k$ boyutuna dönüşür. Poincaré, kapalı ve yönlendirilebilir bir manifoldun Betti sayılarının baştan ve sondan aynı okunmasının nedenini bu yer değiştirmede gördü.

::: figure fig:pdual-opening {fig=g5-pdual-opening width=0.8}
$7$ köşeli simit, düzlemde çizilmiş. Etiketi aynı olan noktalar simidin aynı noktasıdır. Dual çizgenin her üçgende bir köşesi ve her ayrıtı kesen bir ayrıtı vardır. Bu çizge simidi, her eski köşenin çevresinde bir tane olmak üzere $7$ altıgene keser. Gölgeli altıgen $0$ köşesinin dual hücresidir.
:::

Bu bölüm Poincaré dualitesini, dual hücreler yerine tekil homolojiyle, bütün kapalı manifoldlar için ispatlar. Bir yönlendirme, yerel homoloji gruplarının üreteçlerinin tutarlı bir seçimidir ve bir $[M] \in H_n(M)$ temel sınıfı verir. $[M]$ ile kap çarpımı $H^k(M)$'yi $H_{n-k}(M)$'ye gönderir ve ana teorem bu dönüşümün bir izomorfizma olduğunu söyler.

Kısım 11.1 üçgenlenmiş yüzeylerin dual hücrelerini hesaplar. Kısım 11.2 yönlendirmeleri tanımlar ve Kısım 11.3 temel sınıfı kurar. Kısım 11.4 kap çarpımını tanımlar ve Kısım 11.5 dualite teoremini açık kümeler üzerinde tümevarımla ispatlar. Kısım 11.6 sonuçları çıkarır: Betti sayıları, kesişim formu, $\mathbb{C}P^n$'nin halkası ve boyut tek sayı iken Euler karakteristiği. Kısım 11.7 teoriyi G4'ün pürüzsüz yönlendirmelerine ve de Rham kohomolojisine bağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- üçgenlenmiş bir yüzeyin dual hücrelerini kurmak ve sınır matrislerini devrik matrislerle karşılaştırmak;
- yerel yönlendirmeleri, yönlendirmeleri ve yönlendirme çift örtüsünü tanımlamak ve bir manifoldun ne zaman yönlendirilebilir olduğuna karar vermek;
- kapalı bir manifoldun temel sınıfını kurmak ve üçgenlenmiş bir yüzey için bulmak;
- kap çarpımlarını hesaplamak ve bunların sınır formülünü, doğallığını ve kup çarpımlarıyla ilişkisini kullanmak;
- yönlendirilebilir manifoldlar için Poincaré dualitesini, kompakt olmayan durumda kompakt desteklerle, ifade etmek ve ispatlamak;
- dualiteyi kullanarak Betti sayılarını, kesişim formlarını, $\mathbb{C}P^n$'nin halkasını ve boyutu tek sayı olan manifoldların Euler karakteristiğini hesaplamak.

## Ön koşullar

G1'den topolojik manifoldlara ve yönlendirilmiş kümelere (@def:ury-manifold ve [[directed-set|yönlendirilmiş kümeler]]) ihtiyacınız var. Bölüm 4'ten bir örtünün yaprak sayısına (@prop:covr-sheets) ihtiyacınız var. Bölüm 6, 7 ve 8'den simpleksel ve tekil homolojiye (@thm:shom-simplicial-singular), bağıl homolojiye, eksizyona ve Mayer-Vietoris dizisine (@def:exc-relative, @thm:exc-excision, @thm:exc-mayer-vietoris), yerel homolojiye (@def:exc-local-homology, @prop:exc-manifold-local) ve hücresel homolojiye (@thm:cell-cellular-singular) ihtiyacınız var. Bölüm 9'dan kohomolojiye ve evrensel katsayı teoremine (@def:coh-cohomology, @thm:coh-uct), Bölüm 10'dan kup çarpımına (@def:cup-cup, @thm:cup-properties) ihtiyacınız var. A2'den [[bilinear-form|çift doğrusal formlara]] ve bunların imzasına (@def:form-bilinear, @def:form-signature) ihtiyacınız var.
