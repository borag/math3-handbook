---
title: "Yerelleştirme"
source: content/A7-commutative-algebra/02-localization/index.md
source_hash: "f6923b48"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}/6$ içinde $2$ elemanı tersinir değildir. Onu tersinir yapabilir miyiz? $2$'nin bir tersi olsaydı $3 = \tfrac12 \cdot 2 \cdot 3 = \tfrac12 \cdot 0 = 0$ olurdu. Yani $2$'yi tersinir yapmanın bedeli $3$'ü sıfırlamaktır ve geriye kalan, içinde $2 \cdot 2 = 1$ olan $\mathbb{Z}/3$'tür (@fig:lclz-opening). Spektrum bir nokta kaybeder: $\operatorname{Spec}\mathbb{Z}/6$'nın $(2)$ ve $(3)$ olmak üzere iki noktası vardır, yeni halka ise yalnızca $(3)$'ü tutar.

::: figure fig:lclz-opening {fig=a7-lclz-opening width=0.95}
$\mathbb{Z}/6$ içinde $2$'yi tersinir yapmak. $\mathbb{Z}/6$'nın her elemanı $\mathbb{Z}/6[\tfrac12]$ içindeki görüntüsüne bağlanmıştır. $2 \cdot 3 = 0$ olduğundan $0$ ve $3$ elemanları buluşur. $\operatorname{Spec}\mathbb{Z}/6$'nın iki noktasından, $2$'nin sıfır olduğu $(2)$ noktası kesilip atılır.
:::

Yerelleştirme, seçilen bir kümenin elemanlarını en tutumlu biçimde tersinir elemanlar yapar. Bir halkanın sıfır bölenleri olabileceğinden, eşit kesirler için yeni bir kural gerekir. Bir $f$ elemanını tersinir yapmak, spektrumun $D(f)$ açık kümesini tutar. Bir $\mathfrak{p}$ asalının dışındaki her şeyi tersinir yapmak, $\mathfrak{p}$'nin içindeki asalları tutar ve yalnız bir maksimal ideali olan bir halka, $\mathfrak{p}$ noktasındaki yerel halkayı verir. Modüller hakkındaki birçok soru her seferinde bir noktada sorulabilir. Bir modülün yaşadığı noktalar onun desteğini, verilen bir asalın üstündeki noktalar ise bir lifi oluşturur. Bir noktanın yakınında Nakayama lemması, bir modülün ihtiyaç duyduğu üreteçleri sayar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- herhangi bir halkanın bir $S^{-1}A$ kesirler halkasında hesap yapmak ve onun evrensel özelliğini kullanmak;
- $\mathbb{Z}/n$'nin, $\mathbb{Z}$'nin ve $k[x, y]$'nin elemanlarda ve asallarda yerelleştirmelerini bulmak;
- $S^{-1}A$'nın asallarını $A$'nın $S$ ile kesişmeyen asallarıyla eşlemek ve $A_{\mathfrak{p}}$'nin, boyutu $\operatorname{ht}(\mathfrak{p})$ olan bir yerel halka olduğunu ispatlamak;
- bir modülün $0$ olduğunu ya da bir dizinin tam olduğunu her seferinde bir asalda kontrol etmek;
- bir modülün desteğini ve $\mathbb{Z} \to \mathbb{Z}[i]$ gibi bir halka homomorfizmasının liflerini hesaplamak;
- bir modülün bir asalın yakınındaki üreteç sayısını Fitting ideallerinden bulmak.

## Ön koşullar

Bölüm 1 gerekir: [[prime-spectrum|spektrum]], [[zariski-topology|Zariski topolojisinin]] $V(I)$ ve $D(f)$ kümeleri ve [[prime-height|yükseklik]] ile birlikte [[krull-dimension|Krull boyutu]]. A4'ten [[multiplicative-set|çarpımsal kümeler]] ve bir tamlık bölgesinin [[ring-of-fractions|kesirler halkası]] (Bölüm 3), bunlarla birlikte [[noetherian-ring|Noether halkaları]] (Bölüm 11) gerekir. A6'dan tamlığı koruma özelliğiyle birlikte [[localized-module|yerelleştirilmiş modül]] (Bölüm 7), [[extension-of-scalars|skalerlerin genişletilmesi]] ile birlikte [[tensor-product-modules|tensör çarpımı]] (Bölüm 5), [[fitting-ideal|Fitting idealleri]] (Bölüm 8), [[local-ring|yerel halkalar]] (Bölüm 9) ve [[nakayama-lemma|Nakayama lemması]] (Bölüm 12) gerekir.
