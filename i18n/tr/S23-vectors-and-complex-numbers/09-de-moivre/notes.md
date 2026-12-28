---
title: Notlar
source: content/S23-vectors-and-complex-numbers/09-de-moivre/notes.md
source_hash: "5b9a4f53"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

$\cos n\theta$ ve $\sin n\theta$ için formüller, düzlemdeki karmaşık sayılardan daha eskidir. 1593'te Flaman matematikçi Adriaan van Roomen bir meydan okuma yaptı: 45. dereceden bir denklem. François Viète, denklemin $\sin 45\theta$ ifadesini $\sin\theta$ cinsinden yazmaktan geldiğini gördü ve denklemi bu bağıntıyla çözdü. Çözümü 1595'te yayımladı [@oconnor2000a]. @exr:moivre-viete alıştırması bu fikri $\sin 5\theta$ için gösteriyor.

Abraham de Moivre, Londra'da yaşayan Fransız bir matematikçiydi. İlgili bir formülü 1707 tarihli bir makalede verdi ve @thm:moivre-formula teoremindeki formül 1722 tarihli bir makalede yer alır [@oconnor2004m]. Bölüm 8'deki resim onda yoktu: karmaşık sayıların geometrik görünümü ancak 1797'de ortaya çıktı.

Leonhard Euler, $e^{ix} = \cos x + i\sin x$ eşitliğini 1748 tarihli Introductio in analysin infinitorum adlı kitabında yazdı [@nahin2010].

## Buradan nereye

Bölüm 10, $z^n = w$ denklemini çözer. De Moivre formülü, çözümlerin bir çember üzerinde, düzgün bir çokgenin köşelerinde duran $n$ nokta olduğunu gösterir. Bölüm 11, derecesi en az 1 olan her polinomun bir kökü olduğunu ispatlamak için büyük bir çember üzerindeki $z^n$ kuvvetlerini kullanır.

@thm:moivre-cos-sum teoremindeki toplamlar, periyodik bir sinyali kosinüs ve sinüslerin toplamı olarak yazan Fourier toplamlarının ilk örnekleridir. $e^{i\theta}$ ile bu toplamlar geometrik seri olur. Analizde, @ex:moivre-cos-cubed örneğindeki formüller $\cos\theta$ kuvvetlerinin integralini almaya yardım eder ve $a < 0$ olmak üzere $e^{(a + bi)t}$ fonksiyonu yavaş yavaş sönen bir titreşimi anlatır.

Mathlib'de De Moivre formülü `Complex.cos_add_sin_mul_I_pow` adıyla yer alır. Karmaşık üstel fonksiyonun tanımı bir kuvvet serisi kullanır ve `Complex.exp_mul_I`, @eq:moivre-euler eşitliğidir.

## Başka kitaplar

Needham [@needham2023, Bölüm 1] en baştan $e^{i\theta}$ kullanır ve onu @rem:moivre-derivative açıklamasındaki hızla açıklar. Andreescu ve Andrica [@andreescu2005], kuvvetler, katlı açılar ve kosinüs toplamları üzerine birçok problem verir. Nahin [@nahin2010], De Moivre formülünün ve Euler formülünün tarihçesini anlatır ve birçok uygulama verir. Stillwell [@stillwell2010], bu formülleri cebirin ve trigonometrinin tarihi içinde konumlandırır.
