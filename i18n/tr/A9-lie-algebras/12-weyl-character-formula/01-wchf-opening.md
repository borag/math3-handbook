---
title: "Ağırlıkları saymak"
source: content/A9-lie-algebras/12-weyl-character-formula/01-wchf-opening.md
source_hash: "a20541cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İndirgenemez $L(\lambda)$ modülünün doğrusal bağımsız kaç vektörü vardır? $\mathfrak{sl}_2$ için cevap, $m$ en yüksek ağırlığı için $m + 1$'dir. $\mathfrak{sl}_3$ ile başlarız.

## Bir boyut tablosu

En yüksek ağırlığı $a\omega_1 + b\omega_2$ olan indirgenemez $\mathfrak{sl}_3$-modülü için $L(a, b)$ yazın. Bazı boyutlar Bölüm 11'den bilinmektedir. $L(a, 0)$ modülü, $S^a\mathbb{C}^3$ [[symmetric-power|simetrik kuvvetidir]]. Tabanı, üç değişkenli $a$ dereceli tek terimlilerdir, dolayısıyla boyutu $\tfrac12(a + 1)(a + 2)$'dir. Adjoint modül, boyutu $8$ olan $L(1, 1)$'dir ve @ex:hwm-27 örneği $\dim L(2, 2) = 27$ bulmuştu.

Bu değerler, @sec:wchf-dimension kısmında ispatlayacağımız ortak bir formülle uyuşur:
$$ \dim L(a, b) = \tfrac12(a + 1)(b + 1)(a + b + 2) . $$ {#eq:wchf-sl3-dimension}

| | $b = 0$ | $b = 1$ | $b = 2$ | $b = 3$ |
|---|---|---|---|---|
| $a = 0$ | $1$ | $3$ | $6$ | $10$ |
| $a = 1$ | $3$ | $8$ | $15$ | $24$ |
| $a = 2$ | $6$ | $15$ | $27$ | $42$ |
| $a = 3$ | $10$ | $24$ | $42$ | $64$ |

$a + 1$, $b + 1$ ve $a + b + 2$ çarpanlarının üçü, $\alpha_1$, $\alpha_2$ ve $\alpha_1 + \alpha_2$ pozitif köklerine aittir. Her biri, $\rho = \omega_1 + \omega_2$ olmak üzere, $\lambda + \rho$'nun bir eş kök üzerindeki değeridir. $\tfrac12$ çarpanı, $\lambda = 0$'daki değeri $1$'e eşit yapar.

## Saymak neden zordur

$L(\lambda)$'nın ağırlıklarının kümesi @prop:hwm-weight-set önermesinden bilinmektedir. Bu küme, $\mu \leq \lambda$ baskın ağırlıklarının yörüngelerinin birleşimidir. Boyut bu ağırlıkların sayısı değildir, çünkü bir ağırlığın katlılığı $1$'den büyük olabilir. $L(2, 2)$ modülünün $19$ ağırlığı vardır, boyutu ise $27$'dir. Burada üç kabuk üzerindeki katlılıklar $1$, $2$ ve $3$'tür.

Katlılıklar için şimdiye kadar yalnızca bir üst sınırımız var. $M(\lambda)$ Verma modülü $L(\lambda)$'nın üzerine gider, dolayısıyla şu eşitsizlik geçerlidir:
$$ \dim L(\lambda)_\mu \leq p(\lambda - \mu) $$
Bu, @cor:hwm-verma-dims sonucundan çıkar. $L(2, 2)$ ve $\mu = 0$ için sınır $p(2\alpha_1 + 2\alpha_2) = 3$'tür ve ona ulaşılır. $\mu = -2\alpha_1 - 2\alpha_2$ için sınır $5$'tir, ama katlılık $1$'dir.

## İki soru

1. Her basit Lie cebiri için @eq:wchf-sl3-dimension gibi bir çarpım formülü var mıdır?
2. Her ağırlığın katlılığı için bir formül var mıdır?

İki cevap da evettir. Düşünceyi $\mathfrak{sl}_2$ için görebiliriz. $V(m)$'nin ağırlıklarını, her ağırlık için bir kuvvet olmak üzere, bir $x$ değişkeninin kuvvetlerinin toplamında bir araya getiririz. Bu bir geometrik toplamdır:
$$ x^m + x^{m-2} + \dots + x^{-m} = \frac{x^{m+1} - x^{-(m+1)}}{x - x^{-1}} . $$ {#eq:wchf-sl2-quotient}
Sol tarafın $m + 1$ terimi, sağdaki payın ise iki terimi vardır. $m + 1$ ve $-(m + 1)$ üslerinin yerlerini $\mathfrak{sl}_2$'nin yansıması değiştirir; $+$ ve $-$ işaretleri de onun determinantlarıdır. Genel olarak payın, $W$'nin her elemanı için bir terimi vardır. Demek ki Weyl grubu küçük olan bir cebir üzerindeki, boyutu $10^{10}$ olan bir modülün payı kısadır.

İspat, önceki bölümlerden üç araç kullanır: $W$ altındaki simetri, Verma modüllerinin karakterleri ve Casimir elemanının bir en yüksek ağırlık modülü üzerindeki değeri.

::: check chk:wchf-opening
1. $\dim L(4, 0)$'ı ve $\dim L(1, 4)$'ü bulmak için @eq:wchf-sl3-dimension formülünü kullanın.
2. $L(1, 1)$'in ağırlıkları altı kök ve $0$'dır. $0$'ın katlılığını $8$ boyutundan bulun.
3. @eq:wchf-sl2-quotient eşitliğinde $m = 3$ koyun ve eşitliği çarparak kontrol edin.
:::
