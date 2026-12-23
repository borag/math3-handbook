---
title: "En uzun eleman"
source: content/A9-lie-algebras/08-weyl-group/06-wgrp-longest.md
source_hash: "0a0d07b4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzunluk formülüne göre $W$'nin hiçbir elemanı $N = \lvert\Phi^+\rvert$'dan daha uzun değildir. Tam olarak bir elemanın uzunluğu budur.

::: proposition prop:wgrp-longest (En uzun eleman) {lean="none: the existence and uniqueness of the longest element need Weyl chambers, which Mathlib does not have"}

1. $w_0(\Phi^+) = \Phi^-$ olan tam olarak bir $w_0 \in W$ vardır.
2. $\ell(w_0) = N$'dir ve $W$'nin öteki her elemanı daha kısadır.
3. $w_0^2 = e$'dir ve her $w \in W$ için $\ell(ww_0) = \ell(w_0w) = N - \ell(w)$'dir.
:::

::: proof
1. $-\Delta$ kümesi bir tabandır ve pozitif köklerinin kümesi $\Phi^-$'dir. Bir taban ile pozitif köklerinin kümesi birbirini belirler (Kısım 7.5). Demek ki $w(\Phi^+) = \Phi^-$ ancak ve ancak $w\Delta = -\Delta$ ise geçerlidir. @thm:wgrp-regular gereğince böyle tam olarak bir $w$ vardır.

2. @prop:wgrp-length-inversions gereğince $\ell(w)$, görüntüsü negatif olan pozitif köklerin sayısıdır. Bu sayı ancak ve ancak bütün pozitif köklerin görüntüsü negatif ise $N$'dir, yani yalnızca $w = w_0$ için.

3. $w_0^2$ elemanı $\Phi^+$'yı $\Phi^+$'ya götürür, dolayısıyla $\Delta$'yı $\Delta$'ya götürür. @thm:wgrp-regular gereğince bu eleman $e$'dir. $w \in W$ olsun. $\beta \mapsto -w_0\beta$ dönüşümü $\Phi^+$'nın bir permütasyonudur. $ww_0\beta = -w(-w_0\beta)$ kökü ancak ve ancak $w(-w_0\beta)$ pozitif ise negatiftir. Demek ki $n(ww_0) = N - n(w)$'dir. Öteki taraf için $\ell(w_0w) = \ell(w^{-1}w_0) = N - \ell(w^{-1}) = N - \ell(w)$'dir.
:::

::: definition def:wgrp-longest (En uzun eleman)
@prop:wgrp-longest önermesindeki $w_0$ elemanına, $\Delta$'ya göre, **Weyl grubunun en uzun elemanı** (longest element of the Weyl group) denir.
:::

::: lean def:wgrp-longest
:::

Bu eleman $C$ temel odasını $-C$ karşı odasına gönderir. Demek ki $N$ aynanın hepsi $C$'yi $w_0C$'den ayırır ve $w_0$'ın en kısa bir kelimesinin galerisi her aynadan bir kez geçer.

## $-1$ midir?

$-1$ dönüşümü $\Phi^+$'yı $\Phi^-$'ye gönderir. Demek ki $w_0 = -1$ ancak ve ancak $-1 \in W$ ise geçerlidir. Öyle değilse $-w_0$ yine basit kökleri permüte eden bir doğrusal dönüşümdür.

::: example ex:wgrp-longest-plane ($A_2$, $B_2$ ve $G_2$)
$A_2$'de $N = 3$'tür ve $w_0 = s_1s_2s_1$ bir yansımadır, dolayısıyla $-1$ değildir. $\varepsilon_1$ ile $\varepsilon_3$'ün yerlerini değiştirir, dolayısıyla $w_0(\alpha_1) = -\alpha_2$ ve $w_0(\alpha_2) = -\alpha_1$'dir. $B_2$'de $90^\circ$ açılı $s_1s_2$ dönmesinin karesi $-1$'dir, dolayısıyla $w_0 = s_1s_2s_1s_2 = -1$'dir. $G_2$'de $s_1s_2$ dönmesinin bir yönde açısı $60^\circ$'dir, dolayısıyla $w_0 = (s_1s_2)^3 = -1$'dir. Kelimelerin uzunlukları $N = 4$ ve $N = 6$'dır. @fig:wgrp-longest ilk iki durumu gösterir.
:::

::: figure fig:wgrp-longest {fig=a9-wgrp-longest width=1}
En uzun eleman. (a) $A_2$'de $\alpha_1$ ile $-\alpha_2$'nin ve $\alpha_2$ ile $-\alpha_1$'in yerlerini değiştirir. (b) $B_2$'de $-1$'dir. $C$ ve $w_0C$ odaları gölgelidir.
:::

Klasik tiplerde soruyu @prop:wgrp-classical karara bağlar.

- $A_n$: pozitif kökler $i < j$ olan $\varepsilon_i - \varepsilon_j$'lerdir, dolayısıyla $w_0$, sırayı ters çeviren $i \mapsto n + 2 - i$ permütasyonudur. $\alpha_i$'yi $-\alpha_{n+1-i}$'ye gönderir ve yalnızca $n = 1$ için $-1$'dir.
- $B_n$ ve $C_n$: bütün işaretlerin değiştirilmesi $W$'dedir, dolayısıyla $w_0 = -1$'dir.
- $D_n$: $-1$ dönüşümünün $n$ işaret değişikliği vardır. Demek ki $w_0 = -1$ ancak ve ancak $n$ çift sayı ise geçerlidir.

Lie cebirleri için bunun, Bölüm 11'in açıkladığı bir anlamı vardır: $-w_0$, bir modül ile dualinin nasıl ilişkili olduğunu betimler.

## Uzunluğa göre sayma

Tablo, her uzunluktaki elemanların sayısını listeler.

| Tip | $N$ | Uzunluğu $0, 1, \dots, N$ olan elemanların sayıları |
| --- | --- | --- |
| $A_2$ | $3$ | $1, 2, 2, 1$ |
| $B_2$ | $4$ | $1, 2, 2, 2, 1$ |
| $G_2$ | $6$ | $1, 2, 2, 2, 2, 2, 1$ |
| $A_3$ | $6$ | $1, 3, 5, 6, 5, 3, 1$ |

İlk üç satır odaların şekillerinden okunabilir: orijinin çevresinde iki yol vardır ve bunlar $w_0C$'de buluşur. $w \mapsto ww_0$, $W$'nin uzunluğu $k$'den $N - k$'ye değiştiren birebir örten bir dönüşümü olduğundan her satır iki uçtan okununca aynıdır. @exr:wgrp-a3-counts son satırı, bir polinom çarpımının katsayıları olarak bulur.

::: check chk:wgrp-longest
1. $A_3$'ün $w_0$'ını bir $w(1)w(2)w(3)w(4)$ listesi olarak yazın, uzunluğunu bulun ve en kısa bir kelimesini verin.
2. $B_3$, $D_4$ ve $A_n$ için en uzun eleman ne kadar uzundur?
3. $\ell(w) = k$ olan $w \in W$'nin bir kelimesinin, $w$'nin en kısa bir kelimesi ise, sağdan $w_0$'ın en kısa bir kelimesine uzatılabileceğini gösterin.
:::
