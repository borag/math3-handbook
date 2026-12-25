---
title: "Koşullu beklenen değer ve ergodik ayrışım"
source: content/N16-ergodic-theory/10-ergodic-decomposition/index.md
source_hash: "cc69b5ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ergodik olmayan bir sistemin, ölçüsü kesin olarak $0$ ile $1$ arasında olan ve hiçbir yörüngenin terk etmediği bir parçası vardır. Bu parça ergodik değilse yeniden kesebiliriz. Bu süreç biter mi ve ergodik sistemlerle mi biter? Simidin $(x, y) \mapsto (x, y + x)$ dönüşümü zorluğu gösterir. Bu dönüşüm @fig:edc-opening resmindeki her çemberi korur ve hemen hemen her biri üzerinde ergodiktir. Ama sayılamaz çoklukta çember vardır ve her birinin ölçüsü $0$'dır.

Bu bölümde koşullu beklenen değerlerden her parça üzerinde bir ölçü kuruyoruz. Standart bir uzay üzerindeki her sistem, ergodik sistemlerin bir ortalamasıdır ve bu yalnız bir biçimde olur. Her çarpan üzerinde bir sistem, liflerdeki ölçülerin bir ailesidir. Bu, bir çarpan üzerindeki birleştirmelere ve skalerleri çarpanın fonksiyonları olan bir doğrusal cebire götürür. Bölüm 11, Furstenberg teoremini bu araçlarla ispatlar.

::: figure fig:edc-opening {fig=n16-edc-opening width=0.95}
Dört çemberin her birinde, $(x, y) \mapsto (x, y + x)$ dönüşümünün bir yörüngesinin ilk $60$ noktası. $x = \frac13$ çemberinde yörüngenin üç noktası vardır. Öbür üç çemberde $x$ irrasyoneldir ve yörünge çemberi düzgün biçimde doldurur.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- değişmez bir σ-cebirden bir çarpan dönüşümüne geçmek ve geri dönmek;
- koşullu ölçüleri hesaplamak ve standart bir uzayda var olduklarını ispatlamak;
- bir sistemin ergodik parçalarını bulmak ve bunların ergodik ve biricik olduğunu ispatlamak;
- bir çarpan üzerindeki göreli bağımsız birleştirmeyi kurmak ve onu koşullu beklenen değerlerin çarpımlarının integralleri için kullanmak;
- iki sistemin ayrışık olduğunu, özfonksiyonlarını karşılaştırarak ispatlamak.

## Ön koşullar

Bu ciltten standart ve tersinir sistemlere ve çarpanlara (@def:mps-standard, @def:mps-invertible, @def:mps-factor), $\mathcal{I}$ σ-cebirine (@def:bkh-invariant-algebra, @lem:bkh-invariant) ve noktasal ergodik teoreme (@thm:bkh-birkhoff) ihtiyacınız var. @sec:edc-joinings ayrıca zayıf karıştırıcı sistemleri (@thm:wmx-eigenfunctions), ayrık spektrumu (@def:kpm-discrete) ve birleştirme tanımını (@def:orn-joining) kullanır. @sec:edc-unique uç noktaları (@thm:uqe-extreme) ve entropiyi (@def:kse-entropy) kullanır. P3'ten koşullu beklenen değerlere (@thm:cexp-existence-l1, @thm:cexp-properties), N6'dan ölçüler üzerine Riesz teoremine (@thm:rmk-riesz) ihtiyacınız var.

Bu bölümde $(X, \mathcal{B}, \mu, T)$ bir sistemdir, yani ölçüyü koruyan bir dönüşümle birlikte bir olasılık uzayıdır. Standart bir uzay, kompakt bir metrik uzayın, Borel kümeleri üzerinde bir olasılık ölçüsü olan bir Borel alt kümesidir. Her ifadede uzayın standart olmasının ve $T$'nin tersinir olmasının gerekip gerekmediğini söylüyoruz.
