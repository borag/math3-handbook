---
title: "Tutarlılık ve tip teorilerinin gücü"
source: content/F7-type-theory/13-strength/index.md
source_hash: "4c6d738f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3, basit tipli hesapta yanlışlığın kapalı bir ispatının olmadığını ispatladı. Bölüm 6 aynısını F sistemi için ispatladı. Bu bölüm tutarlılığı iki yolla ispatlar: normalleştirmeyle ve kümelerde bir modelle. Sonra Lean'in gücünü, erişilemez kardinaller içeren küme teorisiyle karşılaştırarak ölçer ve daha zayıf tip teorilerini onun altına yerleştirir. @fig:tstr-opening merdiveni gösteriyor.

::: figure fig:tstr-opening {fig=f7-tstr-opening width=1.0}
Teorilerin tutarlılık gücüne göre dizildiği bir merdiven. En alt basamakta Heyting ve Peano aritmetiği, en üstte $n$ erişilemez kardinalli ZFC yer alır. Her basamak, altındaki basamakların tutarlılığını ispatlar ama kendi tutarlılığını ispatlamaz. Tip teorileri, aynı güçteki teorilerin yanında durur: T sistemi Peano aritmetiğinin yanında, F sistemi ikinci mertebeden aritmetiğin yanında, $n + 2$ evrenli Lean de $n$ erişilemez kardinalli ZFC'nin üstünde.
:::

`examples/F7/tstr` Go paketi, basit tipli hesabın sonlu küme modelini hesaplar. Ayrıca `Nat` tipindeki kapalı bir terimin sayı terimini Bölüm 9'daki çekirdekte bulur ya da onu durduran aksiyomu bulur. Lean ile ilgili iddialar Lean 4.36.0 ve Mathlib ile kontrol edildi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tutarlılık ispatının neden daha güçlü bir teori gerektirdiğini açıklamak;
- tutarlılığı normalleştirmeden ispatlamak ve kanonikliği ispatlamak;
- basit tipli hesabın küme modelini kurmak ve onun sağlam olduğunu ispatlamak;
- Lean'in aksiyomlarının neyi bozduğunu ve neyi koruduğunu söylemek;
- Lean'i, erişilemez kardinalli ZFC'yi ve Martin-Löf tip teorisini tek bir merdivene yerleştirmek.

## Ön koşullar

F2'den Gödel'in ikinci eksiklik teoremini (@thm:inc-second), Bölüm 2, 6 ve 9'daki normalleşme teoremlerini, W-tiplerini (@def:indt-w-type) ve Lean'in üç aksiyomunu (@sec:lkern-axioms) bilmeniz gerekir.
