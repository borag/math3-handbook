---
title: Fonksiyon uzayları ve kompakt-açık topoloji
source: content/G1-topology/12-function-spaces/index.md
source_hash: "69ec9c07"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir uzaydan başka bir uzaya giden sürekli dönüşümler bir küme oluşturur ve bu bölüm o kümeyi bir uzay yapar. İki dönüşümün birbirine yakın olduğunu söylemenin birçok yolu vardır: sonlu sayıda noktada, her yerde aynı anda ya da her kompakt kümede. Son yol kompakt-açık topolojiyi verir. Bu topolojinin temel kümeleri, bir dönüşümün grafiğinin kompakt kümeler üzerindeki pencerelerden geçmesini ister (@fig:fsp-opening). Bu topolojiyle iki dönüşüm arasındaki bir homotopi, bir dönüşüm uzayında bir yol olur.

::: figure fig:fsp-opening {fig=g1-fsp-opening width=0.8}
$C(\mathbb{R}, \mathbb{R})$ üzerindeki kompakt-açık topolojinin bir $V(K, U)$ alt taban açık kümesi. Pencere, $K \times U$ dikdörtgenidir. Burada $K = [a, b]$ kompakttır ve $U$ bir açık aralıktır. $f$ dönüşümü $V(K, U)$ içindedir, çünkü grafiği $K$ üzerinde pencerenin içinde kalır. $g$ dönüşümü pencereden çıkar, bu yüzden $V(K, U)$ içinde değildir.
:::

Kısım 1, bütün dönüşümlerin kümesine çarpım topolojisini, yani noktasal yakınsama topolojisini verir. Kısım 2 onu düzgün yakınsamayla ve kompakt kümelerde yakınsamayla karşılaştırır. Kısım 3, metrik gerektirmeyen kompakt-açık topolojiyi tanımlar. Kısım 4, değerlendirmenin sürekli olduğunu ve iki değişkenli dönüşümlerin bir dönüşüm uzayına giden dönüşümler olduğunu ispatlar. Bir homotopi de bu durumda bir yoldur. Kısım 5, dönüşümlerin kompakt kümelerini bulan Ascoli teoremini ispatlar. Kısım 6 cilde geriye bakar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- noktasal yakınsama, düzgün yakınsama ve kompakt yakınsama topolojilerinde bir dönüşümün komşuluklarını betimlemek ve bu topolojileri karşılaştırmak;
- kompakt-açık topolojiyi tanımlamak ve hedef bir metrik uzay olduğunda bunun kompakt yakınsama topolojisi olduğunu göstermek;
- yerel kompakt bir $X$ Hausdorff uzayı için değerlendirmenin $C(X, Y) \times X$ üzerinde sürekli olduğunu ispatlamak ve üstel yasayı kullanmak;
- bir homotopiyi dönüşüm uzayında bir yol olarak okumak;
- Ascoli teoremini ispatlamak ve $C(X, \mathbb{R}^n)$ içindeki kompakt kümeleri bulmak.

## Ön koşullar

N3'ten düzgün yakınsaklığı, eş sürekliliği ve Arzelà-Ascoli teoremini bilmeniz gerekir (@def:nsp-uniform-convergence, @thm:nsp-uniform-limit, @def:asc-equicontinuous-at, @def:asc-pointwise-bounded, @thm:asc-arzela-ascoli). Bu ciltten çarpım topolojisini, yolları, kompaktlığı, yerel kompaktlığı, ağları ve Tychonoff teoremini bilmeniz gerekir (@def:spq-product, @def:tcon-path-component, @thm:tcpt-tube, @def:tcpt-locally-compact, @lem:cplt-lch-closures, @def:fil-net-limit, @thm:tych-tychonoff).
