---
title: "Reed-Solomon kodlarını çözme: Berlekamp-Welch algoritması"
source: content/D5-coding-theory/08-berlekamp-welch/index.md
source_hash: "632bb7a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

255 baytlık bir paket ulaşır ve baytların 16'sı yanlıştır. Hangileri olduğunu kimse söylemez. Kod, yalnızca bir kod kelimesinin bu kadar yakın olduğunu güvence altına alır. 16 konum yaklaşık $10^{25}$ yolla seçilebilirken alıcı onu nasıl hızla bulabilir?

::: figure fig:bwd-opening {fig=d5-bwd-opening width=0.62}
$\mathbb{F}_{13}$ üzerinde alınan dokuz değer. Bunların altısı, derecesi 2 olan bir polinomun grafiği üzerindedir. Öteki üçü yanlıştır ve içi boş noktalar orada ne gönderildiğini gösterir.
:::

@fig:bwd-opening küçük bir durumu gösterir. Bu bölümün fikri, yanlış konumları bilinmeyen bir polinomun sıfırları yapmaktır. O zaman bu polinom doğrusal denklemler sağlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Reed-Solomon kodunu, en küçük uzaklığının yarısına kadar, bir doğrusal sistemle çözmek ve cevabın doğru olduğunu ispatlamak;
- sendromlar için anahtar denklemi ifade etmek ve onu bir matrisle, Öklid algoritmasıyla ve bir kaydırma yazmacıyla çözmek;
- hata değerlerini Forney formülüyle hesaplamak;
- silintileri ve BCH kodlarını aynı çözücülerle ele almak.

## Ön koşullar

En küçük uzaklığın yarısına kadar çözme (@thm:chan-correct-detect), derecelerle Öklid algoritması (@prop:ffc-euclid-degrees) ve dönüşüm (@def:ffc-fourier) gerekir. Bölüm 7'den noktalarla ve sıfırlarla Reed-Solomon kodları (@def:rsb-rs, @thm:rsb-cyclic-rs) ve BCH kodları (@def:rsb-bch) gerekir. A5'ten formal türev (@def:sepn-formal-derivative) gerekir.

Bu bölümde 0 polinomunun derecesi $-\infty$'dur.
