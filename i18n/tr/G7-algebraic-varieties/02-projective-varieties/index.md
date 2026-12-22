---
title: "Projektif varyeteler"
source: content/G7-algebraic-varieties/02-projective-varieties/index.md
source_hash: "ecd57629"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir el fenerini bir duvara tutun. Işığın kenarı bir elipstir ve feneri duvar boyunca çevirdiğinizde önce bir parabole, sonra bir hiperbolün bir koluna açılır. Işık her zaman aynı konidir, duvar ise onu kesen bir düzlemdir (@fig:pvar-opening). Okulda bu üç eğrinin üç adı ve üç denklemi vardır. Bunlar üç eğri midir, yoksa tek bir eğrinin üç görünüşü mü?

::: figure fig:pvar-opening {fig=g7-pvar-opening width=0.95}
$x^2 + y^2 = z^2$ konisi ve üç düzlem. (a)'daki düzlem onu bir elipste, (b)'deki düzlem bir parabolde, (c)'deki düzlem bir hiperbolde keser. Koninin her doğrusu her düzlemi en çok bir noktada keser.
:::

Duvarın bir noktası, lambadan geçen bir doğrudur. Öyleyse duvarı unutup doğruları tutalım. $k^{n+1}$'de $0$'dan geçen bütün doğruların kümesi, $n$ boyutlu projektif uzaydır. @def:avar-affine-space tanımındaki $\mathbb{A}^n$ afin uzayını içerir ve fazladan noktaları, paralel doğruların kesiştiği sonsuzdaki noktaları vardır. Bu uzayda elips, parabol ve hiperbol tek bir eğridir. Yalnızca, çizimin düzleminin göstermediği noktalarda farklıdırlar.

Bu bölüm projektif uzayı ve onun içindeki sıfır kümelerini kurar. @thm:avar-dictionary sözlüğünü buraya iki teorem taşır: homojen idealler için Nullstellensatz ve bir afin varyetenin sonsuzda ne kazandığının betimlemesi. Kazanç, istisnası olmayan bir önermeler topluluğudur. Bir düzlemde iki doğru her zaman kesişir, bir doğru bir koniği, iyi saydığımızda, iki noktada keser ve $\operatorname{char} k \ne 2$ ise, koordinat değişikliği farkıyla, rankı $3$ olan tek bir konik vardır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- homojen koordinatlarla hesap yapmak ve projektif uzay ile onun standart afin parçaları arasında geçiş yapmak;
- formların bir ortak sıfırı olup olmadığına karar vermek ve bir projektif varyetenin idealini bulmak için projektif Nullstellensatz'ı kullanmak;
- bir afin varyetenin projektif kapanışını ve sonsuzdaki noktalarını bulmak ve üreteçlerin denklemlerinin neden yetmeyebileceğini söylemek;
- $2$ dışındaki her karakteristikte kuadrikleri ranklarına göre sınıflandırmak;
- üç kuadriğin burulmuş kübiği kesip çıkardığını, bunların ikisinin ise çıkarmadığını göstermek;
- genel doğrusal konumda noktaları bir projektif dönüşümle taşımak ve beş noktadan geçen koniği bulmak;
- bir projektif varyetenin sonlu bir cisim üzerindeki noktalarını saymak.

## Ön koşullar

Bölüm 1'den, Zariski topolojisiyle birlikte afin uzay (@def:avar-affine-space, @def:avar-topology), bir varyetenin $I(X)$ ideali ve indirgenemez varyeteler (@def:avar-irreducible) gerekir. A4'ten Bölüm 11'in [[affine-variety|sıfır kümeleri]] ve bir [[multivariate-polynomial-ring|polinom halkasında]] tek türlü çarpanlara ayırma (Bölüm 5) gerekir. A7'den bir idealin [[radical-of-ideal|radikali]], [[noetherian-space|Noether uzayları]] ve [[irreducible-component|indirgenemez bileşenler]] (Bölüm 1) ile [[hilbert-nullstellensatz|Hilbert Nullstellensatz'ı]] (Bölüm 6) gerekir. A1'den [[subspace|alt uzayların]] bir toplamının boyutu (Bölüm 5), A2'den ise simetrik bir matrisin [[congruent-matrices|kongrüans]] farkıyla köşegen biçimi (Bölüm 10) gerekir. Sondaki sayımlar A5'in [[finite-field|sonlu cisimlerini]] (Bölüm 5) kullanır.
