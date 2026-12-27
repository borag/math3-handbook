---
title: "Kaydırma ve kesme"
source: content/A10-homological-algebra/01-chain-complexes/06-chcx-shift.md
source_hash: "c3fdf333"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kaydırma

::: definition def:chcx-shift (Bir kompleksin kaydırılması)
$C$ bir kompleks ve $n \in \mathbb{Z}$ olsun. $C$'nin $n$ kadar kaydırılmışı, yani **kompleksin kaydırılması** (shift of a complex), şu $C[n]$ kompleksidir:
$$ C[n]^i = C^{i+n}, \qquad d_{C[n]} = (-1)^n d_C . $$ {#eq:chcx-shift}
Bir $f\colon A \to B$ morfizması için $f[n]\colon A[n] \to B[n]$ morfizması $i$ derecesinde, işaretsiz olarak, $f^{i+n}$'dir.
:::

::: lean def:chcx-shift
:::

Demek ki $C[1]$, @fig:chcx-shift içindeki gibi, diferansiyeli ters işaretli olan ve bir yer sola taşınmış $C$'dir. $0$ derecesindeki bir $M$ nesnesi, $-n$ derecesinde $M$ olan $M[n]$'ye dönüşür. İşaret çekirdekleri ve görüntüleri değiştirmez, dolayısıyla
$$ H^i(C[n]) = H^{i+n}(C), \qquad H^i(f[n]) = H^{i+n}(f) . $$
olur. Kaydırma, $C[n][m] = C[n+m]$ olan bir $\mathsf{Ch}(\mathcal{A})$ otomorfizmasıdır. $f - g = ds + sd$ ise $s' = (-1)^n s$ olmak üzere $f[n] - g[n]$, $d_{B[n]}s' + s'd_{A[n]}$'dir. Demek ki kaydırma $\mathsf{K}(\mathcal{A})$'nın da bir otomorfizmasıdır.

::: figure fig:chcx-shift {fig=a10-chcx-shift width=0.95}
Bir kompleks ve kaydırılmışı. $C^i$ terimi $C[1]$'de $i - 1$ derecesinde durur ve her diferansiyelin işareti değişmiştir.
:::

İşaret olmasaydı, $i$ derecesinde $(-1)^i$ ile $C[1]$'e izomorf olan bir $C'$ kompleksi elde ederdik. İşaret yine de doğru seçimdir. @sec:chcx-hom-tensor kısmının işaret kuralı onu üretir. Ayrıca Bölüm 2'de $A[1]$ kompleksi, $-d_A$ diferansiyeliyle, bir $A \to B$ morfizmasının konisinin bir bölüm kompleksidir.

## Kesme

Bir kompleksi $n$ derecesinde keseriz ve bir taraftaki kohomolojisini korumak isteriz. Demek ki kesim yerindeki terim değişmelidir.

::: definition def:chcx-truncation (Kesme) {lean="none: Mathlib has no the truncations of a complex"}
$C$ bir Abel kategorisinde bir kompleks ve $n \in \mathbb{Z}$ olsun. $C$ için $n$'de **kompleksin kesilmesi** (truncation of a complex) iki biçimdedir:
$$ \tau^{\le n} C\colon \ \cdots \to C^{n-2} \to C^{n-1} \to Z^n(C) \to 0 \to \cdots $$
$$ \tau^{\ge n} C\colon \ \cdots \to 0 \to C^n/B^n(C) \to C^{n+1} \to C^{n+2} \to \cdots $$
:::

$\tau^{\le n}C \to C \to \tau^{\ge n}C$ kanonik morfizmaları vardır. Birincisi $i \leq n$ için $H^i$ üzerinde bir izomorfizmadır ve $i > n$ için $H^i(\tau^{\le n}C) = 0$'dır. İkincisi $i \geq n$ için $H^i$ üzerinde bir izomorfizmadır ve $i < n$ için $H^i(\tau^{\ge n}C) = 0$'dır. @fig:chcx-truncation ikisini de gösterir.

::: figure fig:chcx-truncation {fig=a10-chcx-truncation width=0.95}
Bir kompleks ve $n = 1$'deki kesilmişleri. Renkli noktalar, kohomolojinin sıfırdan farklı olabileceği dereceleri işaretler. $\tau^{\le 1}C$'de son terim $Z^1$, $\tau^{\ge 1}C$'de ilk terim $C^1/B^1$'dir. İkisi de $H^1$'i korur.
:::

::: proposition prop:chcx-truncation (Kesmeler ve bölüm kompleksi) {lean="none: the statement uses the truncations of a complex, which Mathlib does not have"}
$C$ bir Abel kategorisinde bir kompleks olsun.

1. $0 \to \tau^{\le n}C \to C \to C/\tau^{\le n}C \to 0$ dizisi tamdır ve $C/\tau^{\le n}C \to \tau^{\ge n+1}C$ kanonik morfizması bir kuazi izomorfizmadır.
2. $f$ ile $g$ homotop ise $\tau^{\le n}f$ ile $\tau^{\le n}g$ ve $\tau^{\ge n}f$ ile $\tau^{\ge n}g$ de homotoptur.
3. Her $i \neq n$ için $H^i(C) = 0$ ise $H^n(C)[-n] \leftarrow \tau^{\le n}C \to C$ kuazi izomorfizmalardır.
:::

::: proof
Madde 1 için, $Q = C/\tau^{\le n}C$ bölüm kompleksi şudur:
$$ \cdots \to 0 \to C^n/Z^n(C) \to C^{n+1} \to C^{n+2} \to \cdots . $$
İlk diferansiyeli monodur ve bu diferansiyelin görüntüsü $B^{n+1}(C)$'dir. $\tau^{\ge n+1}C$'ye giden morfizma, $n+1$ derecesinde $C^{n+1} \to C^{n+1}/B^{n+1}(C)$ bölüm dönüşümü, daha yüksek derecelerde birim morfizmadır. Demek ki $H^n(Q) = 0$'dır ve $i \geq n + 1$ derecelerinde iki kompleksin de kohomolojisi $H^i(C)$'dir.

Madde 2 için $f - g = ds + sd$ olsun. $i \leq n$ derecelerinde $s^i$'lerin kısıtlamalarının değerleri $i - 1 \leq n - 1$ derecelerindedir ve kesilmiş kompleks orada terimin tamamını içerir. Demek ki bunlar kesilmiş morfizmaların bir homotopisini oluşturur. $\tau^{\ge n}$ için olan iddia bunun dualidir.

Madde 3 için, $n$'nin üstündeki kohomoloji $0$ olduğundan içerme bir kuazi izomorfizmadır. Öteki morfizma, $n$ derecesinde $Z^n(C) \to H^n(C)$ bölüm dönüşümüdür.
:::

*Kaba kesmeler* özen göstermeden keser: $\sigma^{\ge n}C$'nin terimleri $i \geq n$ için $C^i$, $i < n$ için $0$'dır; $\sigma^{\le n}C$'nin terimleri ise $i \leq n$ için $C^i$'dir. Bir $0 \to \sigma^{\ge n+1}C \to C \to \sigma^{\le n}C \to 0$ tam dizisi vardır. Kaba kesmeler her toplamsal kategoride yapılabilir, ama kesim yerinde kohomoloji yaratırlar: $H^n(\sigma^{\ge n}C) = Z^n(C)$. $\mathsf{K}(\mathcal{A})$ üzerinde de etki etmezler. $0$ ve $1$ derecelerindeki $\mathbb{Z} \xrightarrow{1} \mathbb{Z}$ kompleksi büzülebilirdir; onun $\sigma^{\ge 1}$'i ise $\mathbb{Z}[-1]$'dir ve bu büzülebilir değildir.

::: check chk:chcx-shift
1. Bir zincir kompleksi $C^i = C_{-i}$ ile okunur. $C[1]$'in $n$ zincir derecesinde onun hangi terimi durur?
2. $0$ ve $1$ derecelerindeki $\mathbb{Z} \xrightarrow{2} \mathbb{Z}$ kompleksinin $\tau^{\le 0}$ ve $\tau^{\ge 0}$ kesilmişlerini hesaplayın.
3. @eq:chcx-periodic kompleksinin $\tau^{\le n}$ kesilmişini hesaplayın. $n$ derecesindeki kohomolojisi nedir?
:::
