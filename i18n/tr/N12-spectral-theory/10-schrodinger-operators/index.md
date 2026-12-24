---
title: "Schrödinger operatörleri: harmonik salınıcı ve hidrojen atomu"
source: content/N12-spectral-theory/10-schrodinger-operators/index.md
source_hash: "3fe7e0dd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2(\mathbb{R}^n)$ üzerindeki, gerçek bir $V$ fonksiyonuyla, yani potansiyelle, kurulan bir $-\Delta + V$ operatörüne **Schrödinger operatörü** (Schrödinger operator) denir. Bunlardan ikisi kesin olarak çözülebilir: özdeğerleri $1, 3, 5, \ldots$ olan $-\frac{d^2}{dx^2} + x^2$ salınıcısı ve $L^2(\mathbb{R}^3)$ üzerinde, $[0, \infty)$ esas spektrumunun altında $n^2$ katlılıklı $-1/(4n^2)$ özdeğerleri olan $-\Delta - 1/|x|$ hidrojeni (@fig:schr-opening). Bu bölüm ikisini de Bölüm 4-9'un araçlarıyla ispatlar ve bunlardan salınıcının ısı çekirdeğini, virial teoremini ve atomların alt sınırlarını çıkarır.

::: figure fig:schr-opening {fig=n12-schr-opening width=0.95}
(a) Hidrojenin $n = 1, \ldots, 8$ için, $[0, \infty)$ esas spektrumunun (boyalı) altındaki $-1/(4n^2)$ özdeğerleri; $n = 3, 4, 5, 6$'dan $n = 2$'ye inen dört Balmer geçişi oklarla gösterilmiştir. (b) $\frac14 - \frac1{n^2}$ frekanslarındaki Balmer çizgileri, birincisi birim alınarak; bu birimlerle $\frac14$ frekansı olan $\frac95$ limitine (kesikli) doğru sıklaşırlar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- salınıcıyı merdiven operatörleriyle çözmek ve ısı çekirdeğini Mehler formülüyle hesaplamak;
- kanonik komütasyon bağıntılarını Weyl biçiminde ifade etmek ve salınıcıyı $n$ boyutta çözmek;
- $\mathbb{R}^3$'teki radyal bir Schrödinger operatörünü küresel harmoniklerle yarı doğru üzerindeki operatörlere indirgemek;
- hidrojenin spektrumunun, $n^2$ katlılığıyla, $\{ -1/(4n^2) : n \ge 1 \} \cup [0, \infty)$ olduğunu ispatlamak;
- virial teoremini ve $-\Delta - Z/|x| \ge -Z^2/4$ sınırını kullanmak ve radyal özdeğerleri hesaplamak.

## Ön koşullar

Bölüm 4 ve 5'ten: salınıcı (@prop:spub-oscillator) ve genleşme grubu (@prop:ston-dilation). Bölüm 7'den: Kato teoremi (@thm:krel-kato) ve sınırları. Bölüm 8 ve 9'dan: hidrojenin esas spektrumu (@ex:essp-hydrogen) ve sonsuz sayıdaki özdeğeri (@thm:mmax-coulomb-infinite). N8'den: Hermite fonksiyonları (@def:plch-hermite) ve Heisenberg eşitsizliği. N7, N6 ve N3'ten: iz sınıfı operatörler, kutupsal koordinatlar, Stone-Weierstrass teoremi ve Picard-Lindelöf teoremi.

Bölüm 8'in uzlaşımları geçerlidir: $\langle x, y \rangle$, $y$'ye göre doğrusaldır ve $H_0 = -\Delta$'dır. Bu bölümde salınıcı $-\frac{d^2}{dx^2} + x^2$'dir ve $\mathbb{R}^3$'te $r = |x|$'tir.
