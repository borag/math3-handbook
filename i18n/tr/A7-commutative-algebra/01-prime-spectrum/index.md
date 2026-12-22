---
title: "Asal idealler ve spektrum"
source: content/A7-commutative-algebra/01-prime-spectrum/index.md
source_hash: "42dd0801"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $f \in \mathbb{C}[x]$ polinomu $\mathbb{C}$ doğrusu üzerinde bir fonksiyondur ve $a$'daki değeri, $f$'nin $x - a$ ile bölümünden kalandır. Bir $n$ tam sayısının da aynı biçimde her $p$ asalında bir değeri vardır: $\mathbb{F}_p$ içindeki $n \bmod p$ kalanı. Yani $12$, $2$'de ve $3$'te sıfır olur ve başka hiçbir asalda sıfır olmaz. $\mathbb{Z}[x]$'teki bir polinomun aynı anda her iki türden değerleri vardır. $\mathbb{Z}[x]$ hangi noktalar üzerinde yaşar ve bu noktalar nasıl bir şekil oluşturur (@fig:prsp-opening)?

::: figure fig:prsp-opening {fig=a7-prsp-opening width=0.95}
Mumford'un $\operatorname{Spec}\mathbb{Z}[x]$ resmi. Alttaki doğrunun her $p$ asalının üstünde $V(p)$ lifi durur; bu, $\mathbb{F}_p$ üzerindeki doğrunun bir kopyasıdır. $V(x^2 + 1)$ eğrisi $5$ üzerindeki lifle iki noktada, $3$ ve $7$ üzerindeki liflerin her biriyle bir noktada, $2$ üzerindeki lifle ise ona teğet olduğu bir noktada kesişir.
:::

Bu bölümün cevabı asal spektrumdur. Noktaları halkanın asal idealleridir ve halkanın her elemanının her noktada, noktaya bağlı olan bir cisimde bir değeri vardır. Her noktada sıfır olan elemanlar nilpotent elemanlardır. Bazı elemanların sıfır olduğu noktaların kümeleri, bir topolojinin, Zariski topolojisinin kapalı kümeleridir. Radikal idealler kapalı kümelerle, asal idealler indirgenemez kapalı kümelerle, minimal asallar da indirgenemez bileşenlerle eşleşir. İndirgenemez kapalı kümelerin en uzun zincirleri boyutu ölçer. $\mathbb{Z}$'nin boyutunun $1$, $\mathbb{Z}[x]$'in boyutunun $2$ olduğunu buluruz; dolayısıyla @fig:prsp-opening bir yüzeydir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\mathbb{Z}/n$, $k[x]$ ve $\mathbb{Z}[x]$'in asallarını listelemek ve halka elemanlarını spektrum üzerinde fonksiyonlar olarak okumak;
- nilradikalin asal ideallerin kesişimi olduğunu ispatlamak ve bir idealin radikalini hesaplamak;
- bir spektrumun kapalı kümelerini ve temel açık kümelerini bulmak ve onun kuazi kompakt olduğunu ispatlamak;
- radikal idealler ile kapalı kümeler, asal idealler ile indirgenemez kapalı kümeler ve minimal asallar ile indirgenemez bileşenler arasında geçiş yapmak;
- bir tek terimli idealin minimal asallarını ve $\operatorname{Spec}\mathbb{Z}[x]$'in bir eğri üzerindeki kapalı noktalarını bulmak;
- küçük halkaların Krull boyutunu ve yüksekliklerini hesaplamak ve $\mathbb{Z}[x]$'in boyutunun $2$ olduğunu ispatlamak.

## Ön koşullar

A4'ten [[commutative-ring|değişmeli halkalar]], [[ideal|idealler]], [[nilpotent-element|nilpotent]] ve [[idempotent-element|idempotent elemanlar]] ve [[ring-homomorphism|halka homomorfizmaları]] (Bölüm 1) gerekir. Karşılık teoremiyle birlikte [[quotient-ring|bölüm halkaları]] ve [[prime-ideal|asal]] ve [[maximal-ideal|maksimal idealler]] (Bölüm 2) gerekir. [[principal-ideal-domain|Esas ideal bölgeleri]] (Bölüm 4), [[multivariate-polynomial-ring|çok değişkenli polinom halkaları]] ve [[gauss-lemma|Gauss lemması]] (Bölüm 5) gerekir. [[ring-chinese-remainder|Çin kalan teoremi]] ile birlikte [[product-ring|halkaların çarpımları]] (Bölüm 7) ve [[affine-variety|afin varyeteler]] ile birlikte [[noetherian-ring|Noether halkaları]] (Bölüm 11) gerekir. A2, Bölüm 1'den [[zorns-lemma|Zorn lemması]] gerekir.
