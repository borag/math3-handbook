---
title: "Kodlardan tasarımlar: Assmus-Mattson teoremi"
source: content/D5-coding-theory/11-assmus-mattson/index.md
source_hash: "e2038c1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yedi kişi üçer kişilik takımlar kurmak istiyor. Herhangi ikisi tam olarak bir takımda birlikte olmalı. Bir plan var mıdır? Ve 24 kişi, herhangi beşi tam olarak bir takımda birlikte olacak biçimde sekizer kişilik takımlar kurabilir mi?

::: figure fig:asm-opening {fig=d5-asm-opening width=1}
$[7, 4]$ Hamming kodunun ağırlığı 3 olan yedi kod kelimesi ve sıfırdan farklı konumlarının, altı doğru parçası ve bir çember olarak çizilmiş kümeleri. Herhangi iki nokta tek bir kümededir. Harfler iki resimde de aynı kümeyi gösterir.
:::

Birinci plan @fig:asm-opening içindedir. İkincisi uzunluğu 24 olan Golay kodundadır. Bu bölümde, dual kodunun az sayıda farklı ağırlığı varsa bir kodun böyle planlar verdiğini ispatlıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tasarımın sayılarını hesaplamak ve bölünebilmeyle ve Fisher eşitsizliğiyle parametreleri dışlamak;
- bir kodun simetrilerinden oluşan bir gruptan tasarımlar bulmak;
- Assmus-Mattson teoremini ifade etmek, ispatlamak ve bir ağırlık dağılımına uygulamak;
- Golay kodlarının Steiner sistemlerini kurmak;
- mertebesi 10 olan bir projektif düzlem olmadığını göstermeye kodların nasıl yardım ettiğini açıklamak.

## Ön koşullar

Dual kod (@def:lcod-dual), Bölüm 3'ün Hamming ve Golay kodları, bunların ağırlıkları (@prop:macw-golay-weights) ve momentleriyle birlikte MacWilliams özdeşliği (@thm:macw-identity, @prop:macw-pless) gerekir. D1'den iki yoldan sayma (@thm:double-counting) ile içerme ve dışlama (@thm:inclusion-exclusion) gerekir. A1'den bir matrisin rankı, A3'ten bir grup etkisinin yörüngeleri gerekir.
