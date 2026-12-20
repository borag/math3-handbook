---
title: QR algoritması
source: content/C3-numerical-linear-algebra/07-qr-algorithm/index.md
source_hash: "9998beb8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:qra-opening içindeki resim, QR algoritmasını 6 mertebeli ayrık Laplasyen üzerinde çalıştırır ve son alt köşegen elemanını izler. Kaydırma olmadan bu eleman her adımda sabit bir çarpanla küçülür. Wilkinson kaydırmasıyla dört adımda $10^{-17}$ değerine ulaşır.

::: figure fig:qra-opening {fig=c3-qra-opening width=0.9}
6 mertebeli ayrık Laplasyen üzerindeki QR yinelemesinde $a_{65}$ elemanının büyüklüğü. Gri: kaydırma yok, her adımda 0.263 çarpanı. Kesikli: Rayleigh kaydırması, 0.45'te takılır. Renkli: Wilkinson kaydırması, üç adımdan sonra $3.7 \cdot 10^{-6}$, dört adımdan sonra $4.6 \cdot 10^{-17}$.
:::

QR algoritması, yoğun bir matrisin bütün özdeğerlerini yaklaşık $10 n^{3}$ flopta bulur. Özünde, kılık değiştirmiş bir eş zamanlı yinelemedir. Algoritmayı üç fikir hızlı yapar: Hessenberg biçimi her adımın maliyetini $O(n^{2})$ yapar, kaydırmalar yakınsamayı karesel ya da daha hızlı kılar, Francis çift kaydırması da gerçek matrisleri gerçek tutar. Simetrik matrisler için böl ve fethet ikinci bir yöntemdir.

Programlar `examples/C3/hqr/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- QR algoritmasını eş zamanlı yineleme ve ters yineleme olarak açıklamak;
- bir matrisi Hessenberg biçimine indirgemek ve maliyetini saymak;
- bir QR adımını dönmelerle yapmak ve kapalı Q teoremini kullanarak adımı kapalı biçimde uygulamak;
- Rayleigh kaydırmasının karesel yakınsamasını ispatlamak ve Wilkinson kaydırmasını seçmek;
- Francis çift kaydırma adımını deflasyon ve istisnai kaydırmalarla uygulamak;
- özdeğerleri ve özvektörleri bir gerçek Schur biçiminden okumak ve polinom köklerini bulmak;
- simetrik üç köşegenli bir problemi QR, ikiye bölme ya da böl ve fethet ile çözmek.

## Ön koşullar

A2, Bölüm 14'ten [[hessenberg-matrix|Hessenberg matrislerini]] (@def:nla-hessenberg, @thm:nla-hessenberg) ve QR adımını (@thm:nla-qr-step) bilmeniz gerekir. C1, Bölüm 9'dan [[simultaneous-iteration|eş zamanlı yinelemeyi]] (@thm:evc-qr-simultaneous), [[wilkinson-shift|Wilkinson kaydırmasını]] (@def:evc-wilkinson-shift) ve [[sturm-sequence|Sturm dizilerini]] (@thm:evc-sturm-count) bilmeniz gerekir. Bölüm 4'ten [[householder-reflection|yansımaları]], [[givens-rotation|dönmeleri]] ve bunların geriye doğru kararlılığını (@thm:qrl-householder-stable) bilmeniz gerekir.
