---
title: "Çizge Laplasyenleri ve spektral kümeleme"
source: content/C5-data-analysis/09-spectral-clustering/index.md
source_hash: "3c55c47e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:spc-opening, bir üniversite karate kulübünün 34 üyesini ve aralarındaki 78 bağı, W. Zachary'nin kulüp ikiye bölünmeden önce kaydettiği biçimiyle gösterir [@zachary1977]. Her üyenin şekli, üyenin bölünmeden sonra katıldığı kulübü gösterir. Renk ise çizgenin Laplace matrisinin bir özvektörünün işaretini gösterir.

::: figure fig:spc-opening {fig=c5-spc-opening width=0.95}
Zachary'nin karate kulübü: 34 üye ve 78 bağ. Disk, eğitmenin, yani üye 1'in kulübüne katılan bir üyeyi; kare, yöneticinin, yani üye 34'ün kulübüne katılan bir üyeyi gösterir. Vurgu rengi, $L$ Laplasyeninin Fiedler vektörünün negatif bir elemanını, gri ise pozitif bir elemanını gösterir. İşaret, 34 üyenin 32'sini katıldıkları tarafa koyar. İki halka, eğitmenin kulübüne katılan ve elemanları pozitif olan üye 3 ile üye 9'u gösterir.
:::

Özvektör kulüpleri hiç görmedi. Bağları gördü ve elemanlarının işareti kulübü neredeyse üyelerin böldüğü gibi böler. Bu bölüm bu gözlemi bir yönteme dönüştürür. Yakın komşulardan oluşan bir çizge noktaların, bir Laplasyenin özvektörleri koordinatların yerini alır ve işi Bölüm 7'nin k-ortalamaları bitirir.

Bu yönteme spektral kümeleme denir. @fig:kmc-rings içindeki, k-ortalamaların bulamadığı iki halkayı bulur ve Bölüm 1'in 1797 görüntüsündeki on rakamın çoğunu bulur. Teorisinin üç parçası vardır. Bir çizgenin kesimleri özdeğer problemlerine gevşetilir, pertürbasyon teorisi özvektörlerin ne kadar hareket ettiğini sınırlar ve Cheeger eşitsizliği ikinci özdeğeri en iyi kesime bağlar.

Programlar `examples/C5/spectral/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir veri kümesinin epsilon, en yakın komşu ve Gauss benzerlik çizgelerini kurmak ve parametrelerini seçmek;
- $L$ Laplasyenini, $L_{\mathrm{sym}}$ normalleştirilmiş Laplasyenini ve $L_{\mathrm{rw}}$ rastgele yürüyüş Laplasyenini tanımlamak, temel özelliklerini ispatlamak ve bileşenlerin sayısını spektrumlarından okumak;
- spektral kümelemeyi oran kesiminin ve normalleştirilmiş kesimin bir gevşetmesi olarak türetmek;
- Ng, Jordan ve Weiss'ın algoritmasını çalıştırmak, bir çizgenin bileşenlerini kesin olarak bulduğunu ispatlamak ve hatasını Davis ve Kahan teoremiyle sınırlamak;
- Cheeger eşitsizliğinin iki yarısını da ispatlamak ve tek bir özvektör üzerinde bir taramayla, güvencesi olan bir kesim bulmak.

## Ön koşullar

A1'den, kuadratik formu ve sıfır uzayıyla birlikte bir çizgenin [[graph-laplacian|Laplace matrisi]] (@def:graph-laplacian, @prop:laplacian-form, @thm:laplacian-components), [[rayleigh-quotient|Rayleigh bölümü]] (@thm:rayleigh) ve [[positive-semidefinite|pozitif yarı tanımlı]] matrisler gerekir. D3'ten [[algebraic-connectivity|cebirsel bağlantılılık]] ve [[fiedler-vector|Fiedler vektörü]] (@def:gmx-algebraic-connectivity, @thm:gmx-cheeger) gerekir. C3'ten [[canonical-angles|kanonik açılar]] ve Davis ve Kahan teoremi (@def:ept-canonical-angles, @thm:ept-davis-kahan) ile [[lanczos-iteration|Lanczos süreci]] (@alg:arn-lanczos) gerekir. Bu cildin Bölüm 7'sinden [[k-means-problem|k-ortalamalar problemi]], [[lloyds-algorithm|Lloyd algoritması]] ve [[k-means-plus-plus|k-ortalamalar++]] tohumlaması (@alg:kmc-lloyd, @alg:kmc-plusplus) ve [[adjusted-rand-index|düzeltilmiş Rand indeksi]] (@def:kmc-ari) gerekir.
