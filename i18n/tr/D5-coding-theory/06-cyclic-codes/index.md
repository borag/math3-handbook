---
title: "Devirli kodlar"
source: content/D5-coding-theory/06-cyclic-codes/index.md
source_hash: "6b493697"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[7, 4]$ Hamming kodunun bir kod kelimesinin yedi bitini, konumların uygun bir sırasıyla bir çemberin üzerine yazın. Çemberi bir adım döndürün (@fig:cycc-opening). Yeni kelime yine bir kod kelimesidir. Neden?

::: figure fig:cycc-opening {fig=d5-cycc-opening width=0.8}
7 konumlu bir çember üzerinde, tepeden başlayıp saat yönünde yazılmış $1101000$ kod kelimesi ve bir adım sonraki $0110100$ kelimesi. Dolu noktalar 1'lerdir. İki kelime de @ex:cycc-seven örneğindeki koddadır.
:::

Cevap, kelimeleri polinomlara çevirir. Döndürme altında kapalı olan bir kod, bir halkanın bir idealidir ve onu bir polinom betimler. Bu polinomdan bir denetim matrisini ve donanımda çalışan hızlı bir kodlayıcıyı okuruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- devirli bir kodu üreteç polinomuyla, denetim polinomuyla, sıfırlarıyla ya da idempotentiyle betimlemek ve birinden ötekine geçmek;
- $\gcd(n, q) = 1$ olduğunda $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan bütün devirli kodları listelemek;
- bir kaydırma yazmacıyla kodlamak ve sendrom hesaplamak;
- devirli bir kodun her kısa hata patlamasını saptadığını ispatlamak;
- ikili karesel kalan kodlarını kurmak ve karekök sınırını ispatlamak.

## Ön koşullar

A4'ten [[quotient-ring|bölüm halkası]], idealler, $F[x]$'te bölme (@thm:pring-division) ve halkalar için Çin kalan teoremi (@thm:rcrt-crt) gerekir. Bölüm 2'den dual kod ve sendrom, Bölüm 3'ten Hamming ve Golay kodları gerekir. Bölüm 5'ten siklotomik yan kümeler ile $x^n - 1$'in çarpanları (@thm:ffc-xn-factor) ve $V_j = v(\alpha^j)$ dönüşümü (@def:ffc-fourier) gerekir.
