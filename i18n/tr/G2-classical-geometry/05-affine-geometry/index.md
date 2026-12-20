---
title: Afin geometri
source: content/G2-classical-geometry/05-affine-geometry/index.md
source_hash: "a333fafe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir üçgenin $A$ köşesine $1$, $B$ köşesine $1$ ve $C$ köşesine $2$ ağırlığında bir yük koyun. Üç yükün kütle merkezi, @fig:afg-opening içindeki $X = \tfrac14 A + \tfrac14 B + \tfrac12 C$ noktasıdır. $X$'in bu tarifinde hiçbir uzunluk ve hiçbir açı kullanılmaz. Üçgeni bir kaymayla hareket ettirirseniz aynı üç ağırlık yine $X$'in görüntüsünü tarif eder.

::: figure fig:afg-opening {fig=g2-afg-opening width=0.62}
$ABC$ üçgeninde barisentrik koordinatlar. Bir kenara paralel her doğru üzerinde bir ağırlık sabittir. $X$ noktasının ağırlıkları $(1/4, 1/4, 1/2)$'dir.
:::

Afin geometri uzaklığı ve açıyı bırakır; doğruları, paralellikleri ve paralel doğru parçalarının oranlarını korur. @sec:hax-finite-models içindeki sonlu afin düzlemler de birer modeldir. Araç doğrusal cebirdir: iki noktanın farkı bir vektördür ve ağırlıkların toplamı $1$ olduğunda noktaların ağırlıklı toplamı anlam kazanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- barisentrik koordinatları, afin germeleri ve bir birleşimin boyutunu bulmak;
- bir afin tabanı verilen noktalara gönderen afin dönüşümü bulmak;
- $\mathbb{R}$ üzerinde afin geometrinin temel teoremini ispatlamak;
- Ceva ve Menelaus teoremlerini ispatlamak;
- Radon ve Helly teoremlerini ispatlamak ve düzlemdeki noktaların dışbükey örtüsünü hesaplamak.

## Ön koşullar

A1'den vektör uzaylarını, doğrusal dönüşümleri, tabanları ve boyutu, ayrıca @sec:graphics içindeki afin matrisleri (@prop:affine-matrix) bilmeniz gerekir. A3'ten [[general-linear-group]] kavramını ve @sec:sdp-semidirect içindeki yarı direkt çarpımı bilmeniz gerekir.
