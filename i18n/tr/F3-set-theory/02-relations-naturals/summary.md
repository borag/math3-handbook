---
title: Özet
source: content/F3-set-theory/02-relations-naturals/summary.md
source_hash: "ef3659ec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Kuratowski ikilisi $(a, b) = \{\{a\}, \{a, b\}\}$ kümesidir (@def:zrel-kuratowski-pair). Bu ikili için $(a, b) = (c, d)$ ancak ve ancak $a = c$ ve $b = d$ ise doğrudur (@thm:zrel-pair). Koordinatlar kümeden geri alınır: $\bigcap p = \{a\}$ ve $\bigcup p = \{a, b\}$.
- $A \times B$ çarpımı bir kümedir ve ayırma ile $\mathcal{P}(\mathcal{P}(A \cup B))$ kümesinden ayrılır (@prop:zrel-product-set, @def:zrel-product). Bağıntı, sıralı ikililerden oluşan bir kümedir. Tanım kümesi ve görüntü kümesi $\bigcup \bigcup R$ içindedir. Tersi, bileşkeleri, kısıtlamaları ve görüntüleri de kümedir.
- Fonksiyon, tanım kümesinin her elemanının tek bir değere sahip olduğu bir bağıntıdır (@def:zrel-function). $A$'dan $B$'ye giden fonksiyonlar $B^A \subseteq \mathcal{P}(A \times B)$ kümesini oluşturur (@prop:zrel-functions-set). Aileler, bunların birleşimleri ve çarpımları da kümedir.
- Ardıl $S(x) = x \cup \{x\}$ kümesidir (@def:zrel-successor). Elemanları kendisinin alt kümesi olan kümeye geçişken denir (@def:zrel-transitive). von Neumann doğal sayıları $0 = \emptyset$, $1 = \{0\}$, $2 = \{0, 1\}$ biçimindedir ve $\omega$ en küçük tümevarımsal kümedir (@def:zrel-omega). Her doğal sayı ve $\omega$ geçişkendir (@prop:zrel-nat-transitive).
- $\omega$ üzerindeki tümevarım, $\omega$ tanımından çıkar (@thm:zrel-omega-induction). $(\omega, 0, s)$ bir Peano sistemidir (@thm:zrel-omega-peano). Özyineleme teoremi ZF içinde geçerlidir (@thm:zrel-recursion). Değerler verilen bir kümenin içinde kalmadığında değiştirme kullanılır.
- $\omega$ üzerinde toplama ve çarpma özyinelemeyle tanımlanır ve F1'in kuralları geçerlidir. Sıralama elemanlık bağıntısıdır: $m < n$ ancak ve ancak $m \in n$ ise ve bu durumda $m \subsetneq n$ olur (@prop:zrel-order-membership). Doğal sayılardan oluşan boş olmayan her kümenin bir en küçük elemanı vardır (@prop:zrel-omega-well-ordered).
- $\mathbb{Z}$ ve $\mathbb{Q}$ ikili kümelerinin bölüm kümeleridir, $\mathbb{R}$ ise $\mathcal{P}(\mathbb{Q})$ içindeki kesimlerin kümesidir. Her sayı sistemi ZF'nin bir kümesidir ve her biri kendinden öncekinin bir kopyasını içerir.
- @alg:zrel-pair ve @alg:zrel-nat, ikililerin ve doğal sayıların Ackermann kodlarını hesaplar. $S(n)$ sayısının kodu $c(n) + 2^{c(n)}$ olur.
- Mathlib'de `ZFSet.pair` Kuratowski ikilisidir, `ZFSet.prod` ve `ZFSet.funs` sırasıyla $A \times B$ ve $B^A$ kümeleridir, `Ordinal.toZFSet` ise her doğal sayıyı kendi von Neumann kümesine gönderir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(a, b)$ | Kuratowski ikilisi $\{\{a\}, \{a, b\}\}$ | @sec:zrel-pairs |
| $A \times B$ | $a \in A$ ve $b \in B$ olan $(a, b)$ ikililerinin kümesi | @sec:zrel-relations |
| $\operatorname{dom} R$ | $R$ bağıntısının tanım kümesi | @sec:zrel-relations |
| $\operatorname{ran} R$ | $R$ bağıntısının görüntü kümesi | @sec:zrel-relations |
| $R^{-1}$ | $R$ bağıntısının tersi | @sec:zrel-relations |
| $S \circ R$ | $R$ ve $S$ bağıntılarının bileşkesi | @sec:zrel-relations |
| $R \restriction C$ | $R$'nin $C$ kümesine kısıtlaması | @sec:zrel-relations |
| $R[C]$ | $C$ kümesinin $R$ altındaki görüntüsü | @sec:zrel-relations |
| $A/E$ | $A$ üzerindeki $E$ denklik bağıntısının sınıflarının kümesi | @sec:zrel-relations |
| $B^A$ | $A$'dan $B$'ye giden fonksiyonların kümesi | @sec:zrel-functions |
| $\prod_{i \in I} A_i$ | $(A_i)_{i \in I}$ ailesinin çarpımı | @sec:zrel-functions |
| $S(x)$ | ardıl, yani $x \cup \{x\}$ | @sec:zrel-von-neumann |
| $\omega$ | en küçük tümevarımsal küme, ZF'nin doğal sayılar kümesi | @sec:zrel-von-neumann |
| $s$ | $\omega$ üzerinde $n \mapsto S(n)$ ardıl fonksiyonu | @sec:zrel-recursion |
