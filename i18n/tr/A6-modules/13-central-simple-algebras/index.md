---
title: Merkezî basit cebirler ve Brauer grubu
source: content/A6-modules/13-central-simple-algebras/index.md
source_hash: "e5d70537"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}$ üzerinde merkezî basit cebirler $M_n(\mathbb{R})$ ve $M_n(\mathbb{H})$ cebirleridir. Matrislerin boyu dikkate alınmazsa iki cebir vardır, $\mathbb{R}$ ve $\mathbb{H}$. Tensör çarpımı bunları $\mathbb{Z}/2$ grubu gibi çarpar ve $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{H} \cong M_4(\mathbb{R})$ olur (@fig:csa-opening). Bu bölüm, Skolem-Noether teoremini ve çift merkezleyen teoremini araç olarak kullanarak her cisim için bu grubu, yani Brauer grubunu kurar. Bölüm $(a, b)_k$ kuaterniyon cebirleriyle başlar.

::: figure fig:csa-opening {fig=a6-csa-opening width=0.8}
$\mathbb{R}$'nin Brauer grubu. Her nokta merkezî basit cebirlerin bir sınıfıdır: $[\mathbb{R}]$ sınıfı $M_n(\mathbb{R})$ halkalarını, $[\mathbb{H}]$ sınıfı ise $M_n(\mathbb{H})$ halkalarını içerir. Tablo $[A][B] = [A \otimes_{\mathbb{R}} B]$ çarpımını verir.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kuaterniyon cebirinde hesap yapmak ve bu cebirin bir bölme halkası mı yoksa $M_2(k)$ mi olduğuna karar vermek;
- merkezî basit bir cebirin her otomorfizmasının iç otomorfizma olduğunu göstermek ve $\mathbb{H}$'nin otomorfizmalarını dönmeler olarak yazmak;
- çift merkezleyen teoremiyle merkezleyenleri ve maksimal alt cisimleri bulmak;
- Brauer grubunda hesap yapmak ve $\operatorname{Br}(\mathbb{R})$, $\operatorname{Br}(\mathbb{C})$ ile $\operatorname{Br}(\mathbb{F}_q)$ gruplarını bulmak;
- sonlu bir bölme halkasının cisim olduğunu ispatlamak ve $\mathbb{F}_p$ üzerinde bir kuaterniyon cebirini bir algoritmayla parçalamak.

## Ön koşullar

Bölüm 11'den [[simple-ring|basit halkaları]] ve Wedderburn teoremini (@def:artw-simple-ring, @thm:artw-matrix-simple, @thm:artw-wedderburn, @cor:artw-closed), Bölüm 5'ten [[tensor-product-algebras|cebirlerin tensör çarpımını]] (@thm:tnsm-algebra, @thm:tnsm-free) ve Bölüm 8'den [[clifford-algebra|Clifford cebirlerini]] (@def:talg-clifford-algebra) bilmeniz gerekir. A4'ten kuaterniyonları (@sec:rng-examples), A3'ten [[class-equation|sınıf denklemini]] (@thm:act-class-equation) bilmeniz gerekir. Kısım 13.2, A5'ten $k$'nin bir cebirsel kapanışını kullanır (@thm:aclo-existence).
