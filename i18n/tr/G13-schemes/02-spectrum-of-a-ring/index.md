---
title: "Bir halkanın spektrumu"
source: content/G13-schemes/02-spectrum-of-a-ring/index.md
source_hash: "819ec849"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$t^2(t - 1)$ polinomu bir doğru üzerinde bir fonksiyondur. $1$'de sıfırdır, $0$'da iki kez sıfırdır ve $2$'deki değeri $4$'tür. Noktalar olarak asal sayıları alırsanız $90 = 2 \cdot 3^2 \cdot 5$ sayısı da aynı biçimde davranır. $2$'de ve $5$'te sıfırdır, $3$'te iki kez sıfırdır ve $7$'deki değeri, kalanı olan $6$'dır (@fig:aff-opening). Peki $90$ sayısı hangi uzay üzerinde bir fonksiyondur?

::: figure fig:aff-opening {fig=g13-aff-opening width=0.95}
Asal sayılar üzerinde bir fonksiyon olarak $90$ sayısı. $p$'deki değer $90$'ın $p$ modülündeki sınıfıdır ve $p$'deki sıfırın mertebesi, $p$'nin $90$'daki üssüdür. Asalların arasında nokta yoktur, dolayısıyla eğri yalnızca bir çizimdir. Doğruyu $2$ ve $5$'te keser, $3$'te ona değer.
:::

Bu uzay $\operatorname{Spec}\mathbb{Z}$'dir ve aynı kuruluş her değişmeli $A$ halkası için çalışır. A7'de $\operatorname{Spec} A$ spektrumu bir topolojik uzaydı. Şimdi onun fonksiyonlarını ekliyoruz. $f$'nin sıfırının olmadığı $D(f)$ kümesi üzerinde fonksiyonlar $a/f^n$ kesirleridir. Bu kesirler yapışır. Bu, $\operatorname{Spec} A$'yı bir yerel halkalı uzay yapar ve bu biçimdeki uzaylar afin şemalardır.

O zaman hiçbir şey kaybolmaz. Halka, uzay üzerindeki fonksiyonların halkası olarak yeniden bulunabilir ve afin şemalar arasındaki dönüşümler, karşıt yöndeki halka homomorfizmalarıdır. Bu, G7'nin afin varyeteler ile halkaları arasındaki sözlüğüdür, ama şimdi bütün değişmeli halkalar için.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{Z}$, $\mathbb{R}[x]$, $\mathbb{Z}[x]$ ve $\mathbb{Z}/n$'nin $\operatorname{Spec}$'inin noktalarını kalan sınıfı cisimleriyle listelemek;
- ortak kısımlarda uyuşan kesirlerin yapıştığını ispatlamak ve yapıştırılmış elemanı hesaplamak;
- bir yerel halkalı uzaydan bir afin şemaya giden bütün morfizmaları halka homomorfizmalarıyla betimlemek;
- noktaları aynı olan iki kapalı alt şemayı birbirinden ayırt etmek ve bir kesişimi iki idealin toplamıyla hesaplamak;
- spektrumların bir dönüşümünün lifini halkasıyla birlikte bulmak;
- orijini çıkarılmış düzlemin bir afin şema olmadığını göstermek.

## Ön koşullar

Bu kitabın 1. bölümü gerekir. A7'den Bölüm 1 ve 2 gerekir: topolojisiyle birlikte spektrum ve [[ring-localization|yerelleştirme]]. A6'dan cebirlerin [[tensor-product-algebras|tensör çarpımı]], F6'dan [[equivalence-of-categories|kategorilerin denkliği]] gerekir. @sec:g13-recall bu olguları etiketleriyle listeler. @sec:aff-fibres, bir cisim üzerindeki sonlu boyutlu bir cebirin [[local-ring|yerel halkaların]] bir çarpımı olduğunu kullanır.
