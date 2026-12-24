---
title: "Gauss karşılaştırması: Slepian, Sudakov-Fernique ve Gordon"
source: content/P8-high-dimensional-probability/08-gaussian-comparison/index.md
source_hash: "65e104e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki noktalardan oluşan sonlu bir $T$ kümesi ve bir $g$ Gauss vektörü, $\langle g, t \rangle$, $t \in T$ rastgele değişkenlerini verir. Bunların en büyüğü ortalamada ne kadar büyüktür? Kümelerin çoğu için bu sayının bir formülü yoktur. Ama iki kümeyi karşılaştırabiliriz.

@fig:gcp-opening, aynı $g$ vektörüyle birlikte üçer noktalı iki kümeyi gösteriyor.

::: figure fig:gcp-opening {fig=p8-gcp-opening width=0.95 panels=2}
Kenarları eşit iki üçgen ve bir $g$ Gauss vektörü; vektör, üçgenin $0$ merkezinden başlayan bir oktur. $\langle g, t_i \rangle$ sayısı, $\lvert g \rvert$ ile $t_i$'den $g$'nin doğrusuna inen dikmenin ayağının konumunun çarpımıdır. En büyük sayının ortalaması (a) içindeki üçgen için $0.48$, (b) içindeki üçgen için $1.20$'dir.
:::

Noktalar birbirinden uzaklaşırsa en büyük değişkenin ortalaması büyür. İspat, iki değişken ailesini Gauss vektörlerinden oluşan bir yolla birleştirir ve bir türevin işaretini bulur. Sonuç, rastgele matrisleri $1$ sabitiyle sınırlar. Ayrıca bir kümenin bir büyüklük ölçüsüne, Gauss genişliğine götürür ve küçük boyutlu bir rastgele alt uzay, genişliği küçük olan bir kümeyi yüksek olasılıkla ıskalar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sonlu bir Gauss ailesini, kanonik metriğiyle birlikte bir nokta kümesi olarak yazmak;
- Gauss vektörlerini interpolasyon ve kısmi integrasyonla karşılaştırmak;
- Slepian, Sudakov ile Fernique ve Gordon eşitsizliklerini kullanmak;
- bir Gauss matrisinin uç tekil değerlerini $1$ sabitiyle sınırlamak;
- bir supremumu bir örtme sayısıyla alttan sınırlamak;
- rastgele bir alt uzayın bir kümeyi ıskaladığını Gauss genişliğiyle göstermek;
- sonlu bir kümenin genişliğini bir hata çubuğuyla birlikte kestirmek.

## Ön koşullar

Bölüm 1: @prop:sgv-maximum, @prop:sgv-gaussian-maximum. Bölüm 2: @eq:rvd-mean-length. Bölüm 5: @thm:lsi-herbst, @thm:lsi-poincare. Bölüm 6: @eq:rmn-extreme, @def:rmn-covering, @prop:rmn-packing, @prop:rmn-volume. P3: @def:lind-gaussian-vector, @prop:lind-gaussian-linear, @def:brown-gaussian-process. A1 ve A2: @lem:weyl-singular, @thm:spec-square-root. N1: @thm:mean-value. N6: @thm:mct-dominated, @thm:mct-monotone, @thm:mct-parameter-derivative, @thm:fub-fubini, @prop:fub-layer-cake, @thm:lsp-riesz-fischer. N7: @thm:hahn-norming.

Bu bölümde $T$ bir küme, $t$ de onun bir noktasıdır. Bir yolun parametresi $u$'dur ve $\tau$ bir rastgele değişken için bir düzeydir. $g$ ve $h$ vektörleri standart Gauss vektörleridir ve $\lVert X \rVert_{L^2} = (\mathbb{E} X^2)^{1/2}$ olur. $\mathbb{R}^k$ içindeki standart bir Gauss vektörünün ortalama uzunluğu için $a_k$ yazarız. $C$ ve $c$ harfleri pozitif evrensel sabitlerdir.

Programlar `examples/P8/comparison/` içindedir.
