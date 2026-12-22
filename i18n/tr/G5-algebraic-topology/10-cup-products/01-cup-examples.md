---
title: "Gruplardan daha ince bir halka"
source: content/G5-algebraic-topology/10-cup-products/01-cup-examples.md
source_hash: "7c966894"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kozincirler fonksiyonlardır ve fonksiyonlar çarpılabilir. Bu kısım, grupları aynı olan ve çarpımın birbirinden ayırdığı iki uzay gösterir.

## Grupları aynı olan iki uzay

$T^2 = S^1 \times S^1$ simit ve $W = S^1 \vee S^1 \vee S^2$, iki çember ile bir kürenin kama toplamı olsun (@fig:cup-opening). İkisi de bir $0$-hücresi, iki $1$-hücresi ve bir $2$-hücresi olan CW kompleksleridir. Simit, $a b a^{-1} b^{-1}$ kelimesiyle karedir ve $2$-hücresi $a$ ve $b$ boyunca her yönde bir kez gider. $W$'de $2$-hücre, taban noktasına giden sabit dönüşümle yapıştırılır.

İki komplekste de her hücresel sınır dönüşümü $0$'dır. Simit için, her harf her işaretle bir kez geçtiğinden, @prop:cell-surfaces $d_2 = 0$ verir. $W$ için $2$-hücrenin yapıştırma dönüşümü sabittir, dolayısıyla her çember üzerindeki derecesi $0$'dır. $1$-hücreler ilmektir, dolayısıyla ikisinde de $d_1 = 0$'dır. Demek ki iki uzay için de
$$ H_0 \cong \mathbb{Z} , \qquad H_1 \cong \mathbb{Z}^2 , \qquad H_2 \cong \mathbb{Z} $$
olur ve $n \ge 3$ için $H_n = 0$'dır. Bu gruplar serbesttir, dolayısıyla @prop:coh-free-case ikisi için de aynı $\mathbb{Z}$, $\mathbb{Z}^2$, $\mathbb{Z}$ kohomoloji gruplarını verir.

Temel grup onları birbirinden ayırır. $\pi_1(T^2) \cong \mathbb{Z}^2$ grubu değişmelidir (@cor:fgrp-torus). $\pi_1(W)$ grubu, @prop:svk-wedge ve $S^2$'nin basit bağlantılı olması gereğince, iki üreteç üzerinde serbesttir. Rankı $2$ olan bir serbest grup değişmeli değildir, dolayısıyla iki uzay homotopi denk değildir.

## Fonksiyonlar çarpılır

$X$ üzerinde, değerleri bir $R$ halkasında olan bir $0$-kozincir, $X$'in noktalarından $R$'ye giden bir fonksiyondur ve böyle iki fonksiyonun bir noktasal çarpımı vardır. Bir $1$-kozincir, yollar, yani tekil $1$-simpleksler üzerinde bir fonksiyondur. İki $1$-kozinciri çarpmak için bir $2$-kozincire, yani tekil $2$-simpleksler üzerinde bir fonksiyona ihtiyacımız vardır. Bir $\sigma$ $2$-simpleksinin köşeleri sırayla $v_0$, $v_1$, $v_2$'dir. $[v_0, v_1]$ ayrıtı birinci, $[v_1, v_2]$ ayrıtı ikinci gelir. Kısım 10.2'nin kuralı, $\varphi$'nin birinci ayrıt üzerindeki değerini $\psi$'nin ikinci ayrıt üzerindeki değeriyle çarpar.

Simit üzerinde bu çarpımın bir resmi vardır. $A'$ ve $B'$, @fig:cup-torus-delta içindeki düşey ve yatay kapalı eğri olsun. $\alpha$ koçevrimi bir yolun $A'$ ile işaretli kesişmelerini, $\beta$ ise $B'$ ile işaretli kesişmelerini sayar. Kısım 10.3, $\alpha \smile \beta$'nın simit üzerindeki değerinin $\pm 1$, yani $A'$ ile $B'$'nün kesiştiği noktaların sayısı olduğunu gösterir.

Kısım 10.3'ün ispatladığı gibi, $W$'de $1$ dereceli iki sınıfın her çarpımı $0$'dır. Demek ki çarpımlar iki uzayı birbirinden ayırır.

::: check chk:cup-examples
1. $T^2$ ve $W$'nin hücresel zincir komplekslerini yazın ve yukarıdaki grupları kontrol edin.
2. Cinsi $2$ olan $M_2$ yüzeyi ile dört çember ve bir kürenin kama toplamının homoloji gruplarının aynı olduğunu gösterin.
3. $\varphi$ ve $\psi$ $0$-kozincirler, yani noktalar üzerinde fonksiyonlar olsun. Bu kısmın kuralının, $p = q = 0$ ile, noktasal çarpımı verdiğini gösterin.
:::
