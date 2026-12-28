---
title: Tekil değer ayrışımı
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/index.md
source_hash: "24d38734"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:svdc-opening içindeki resim, 64 mertebeli bir bulanıklaştırma matrisinin tekil değerlerini gösterir. Bu değerler 1'den $10^{-16}$'nın altına düşer ve son değerler gürültüdür.

::: figure fig:svdc-opening {fig=c3-svdc-opening width=0.9}
@sec:svdc-opening kısmındaki 64 mertebeli Gauss bulanıklaştırma matrisinin çift duyarlıkla hesaplanmış tekil değerleri, logaritmik ölçekte (renkli noktalar). Gri daireler, her eleman $(-1, 1)$ aralığından rastgele bir $r$ için $1 + 2^{-53} r$ ile çarpıldıktan sonra aynı matrisin tekil değerleridir. İki küme $\sigma_{60}$'a kadar $\%2$ içinde uyuşur. Bundan sonra değerlerin bazıları arasındaki fark yüzde birkaç ya da daha fazladır. Kesikli çizgi $64 \varepsilon_{\mathrm{mach}} \sigma_1 \approx 1.4 \cdot 10^{-14}$ değerindedir ve 57 değer onun üstündedir.
:::

A1, her matrisin $A = U \Sigma V^{\mathsf T}$ biçiminde bir tekil değer ayrışımı olduğunu ispatladı ve bundan rankı, normları ve daha düşük ranklı en iyi yaklaşımları okudu. Çarpanları tek taraflı Jacobi yöntemiyle hesapladı. Bu bölüm onları kütüphanelerin yaptığı gibi hesaplar ve hesaplanan sayıların ne anlama geldiğini sorar.

Cevap, pertürbasyon teorisiyle başlar: matristeki bir $E$ değişimi her tekil değeri en çok $\lVert E \rVert_2$ kadar oynatır. Golub, Kahan ve Reinsch algoritması matrisi iki köşegenli biçime indirger, sonra $A^{\mathsf T} A$'yı hiç oluşturmayan bir QR yinelemesi çalıştırır. Bölümün ikinci yarısı tekil değer ayrışımını bir araç olarak kullanır. Sayısal rankı bulur, düşük ranklı yaklaşım yapar, kötü konulmuş problemleri düzenlileştirir ve tüm değişkenlerinde hata olan verilere model uydurur.

Programlar `examples/C3/svd/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir pertürbasyon altında tekil değerlerin değişimini sınırlamak ve tekil vektörlerin ne zaman duyarlı olduğunu söylemek;
- bir matrisi yansımalarla iki köşegenli biçime indirgemek ve maliyeti saymak;
- iki köşegenli bir matriste kapalı QR adımını uygulamak, kaydırmasını seçmek ve deflasyona ne zaman geçileceğine karar vermek;
- bir tolerans için sayısal rankı tanımlamak ve bir matrisi kesik tekil değer ayrışımıyla yaklaşıklamak;
- kesik tekil değer ayrışımını ve Tikhonov düzenlileştirmesini birer filtre olarak yazmak, ayrık Picard koşulunu test etmek ve $\lambda$'yı L-eğrisiyle seçmek;
- bir toplam en küçük kareler problemini $[A, b]$ matrisinin son sağ tekil vektöründen çözmek.

## Ön koşullar

A1'den [[svd|tekil değer ayrışımını]] (@thm:svd, @def:svd), [[singular-vectors|tekil vektörleri]] (@def:singular-vectors), tekil değerlerden elde edilen normları (@thm:norm-sigma), [[pseudoinverse|sözde tersi]] (@thm:pseudoinverse), Eckart ve Young teoremini (@thm:eckart-young) ve Weyl eşitsizliğini (@lem:weyl-singular) bilmeniz gerekir. A2'den simetrik matrisler için Weyl teoremini (@cor:man-weyl) ve rastgele görüntü bulucuyu (@prop:nla-range-exact) bilmeniz gerekir. C1'den [[wilkinson-shift|Wilkinson kaydırmalı]] QR algoritmasını (@def:evc-wilkinson-shift) bilmeniz gerekir. Bu ciltten Householder QR'yi (@alg:qrl-householder-qr) ve [[givens-rotation|Givens dönmelerini]] (@def:qrl-givens) bilmeniz gerekir.
