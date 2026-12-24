---
title: "Birch ve Swinnerton-Dyer sanısı ve modülerlik teoremi"
source: content/T4-elliptic-curves/12-bsd-modularity/index.md
source_hash: "f04a3353"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

1960 dolaylarında Birch ve Swinnerton-Dyer, eliptik eğrilerin birçok asal modülündeki noktalarını Cambridge'deki EDSAC bilgisayarında saydı. $N_p$, $\mathbb{F}_p$ üzerindeki nokta sayısı olmak üzere, $X$'e kadar olan iyi asallar üzerinden $N_p/p$ çarpımını oluşturdular. Eğrinin daha çok rasyonel noktası olduğunda çarpım daha hızlı büyüyordu. $\log\log X$'e karşı çizildiğinde logaritması, eğimi rank olan bir doğruyu izliyordu (@fig:bsdm-opening).

::: figure fig:bsdm-opening {fig=t4-bsdm-opening width=0.95}
İyi indirgemeli asallar üzerinden $\prod_{p \le X} N_p/p$ çarpımının logaritması, $10$ ile $10^6$ arasındaki 21 sınır $X = 10^{k/4}$ için, $\log\log X$'e karşı. Dört eğrinin kondüktörleri 11, 37, 389 ve 5077, rankları 0, 1, 2 ve 3'tür. Eğimleri 0, 1, 2 ve 3 olan kesikli doğrular her eğrinin son noktasından geçirilmiştir.
:::

Çarpım, biçimsel olarak, eğrinin L-fonksiyonunun $s = 1$ noktasındaki değeridir. Birch ve Swinnerton-Dyer, $L(E, s)$ fonksiyonunun $s = 1$ noktasındaki sıfırının mertebesinin rank olduğunu sanı olarak ileri sürdü ve baş katsayıyı öngördü. Sanı genel olarak ispatlanmamıştır ve Clay Enstitüsü'nün Milenyum Problemlerinden biridir.

L-fonksiyonunun $s = 1$ noktasında bir anlamı vardır, çünkü $\mathbb{Q}$ üzerindeki eliptik eğriler modülerdir: L-fonksiyonları, ağırlığı 2 olan sivri formların L-fonksiyonlarıdır. Wiles, Taylor, Breuil, Conrad ve Diamond bunu 1995 ile 2001 arasında ispatladı ve yarı kararlı durum Fermat'nın son teoremini ispatladı. Bu bölüm iki sonucu da ifade eder, onları kondüktörü 11 ve 37 olan eğriler üzerinde kontrol eder ve Fermat'nın son teoreminin ispatını ana hatlarıyla verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iyi ve kötü asallarda $a_p$ değerini, küçük kondüktörleri ve Birch ve Swinnerton-Dyer çarpımlarını hesaplamak;
- $L(E, s)$ için Euler çarpımını yazmak ve $\operatorname{Re} s > 3/2$ için yakınsadığını ispatlamak;
- $L(E, 1)$ ve $L'(E, 1)$ değerlerini hesaplamak ve güçlü biçimi $y^2 + y = x^3 - x$ üzerinde kontrol etmek;
- $\Gamma_0(N)$ için ağırlığı 2 olan sivri formları tanımlamak ve düzeyi 11 olan formu bir eğriyle eşleştirmek;
- Frey eğrisinin ve Ribet teoreminin Fermat'nın son teoremini nasıl ispatladığını açıklamak;
- sanının hangi durumlarının ispatlandığını söylemek.

## Ön koşullar

Bölüm 3'ten [[good-reduction|iyi indirgeme]] (@def:tors-good-reduction) ve [[minimal-weierstrass-equation|minimal Weierstrass denklemleri]] (@sec:tors-reduction) gerekir. Bölüm 4'ten [[rank-of-elliptic-curve|rank]] (@def:mord-rank) ve [[canonical-height|kanonik yükseklik]] (@def:mord-canonical), ondan sonra tanımlanan regülatörle birlikte, gerekir. Bölüm 5'ten [[selmer-group|Selmer grupları]] ve [[tate-shafarevich-group|Tate-Shafarevich grubunun]] 2-kısmı (@def:tdsc-sha) gerekir. Bölüm 6'dan [[trace-of-frobenius|Frobenius izi]] $a_p$ (@def:ecff-trace) ve Hasse sınırı (@thm:ecff-hasse) gerekir. Bölüm 8'den [[real-period|gerçek periyot]] (@def:ctor-real-period) gerekir. Bölüm 9, Tate modülü üzerindeki Galois etkisini verir (@prop:isog-galois-gl2); bunun $p$ modülünde indirgemesi $E[p]$ üzerindeki etkidir.

N5, Bölüm 12'den $\zeta$ fonksiyonunun [[euler-product|Euler çarpımı]] (@thm:gz-euler-product) ve [[analytic-continuation|analitik devam]] gerekir. Ayrıca [[gamma-function|gama fonksiyonu]] (@thm:gz-gamma-continuation) ve $\zeta$ fonksiyonunun fonksiyonel denklemi (@thm:gz-functional-equation) gerekir. N5, Bölüm 13'ten [[modular-group|modüler grup]] (@def:ell-modular-group) ve temel bölgesi (@prop:ell-fundamental-domain) gerekir. T1, Bölüm 9'dan [[fermat-last-theorem|Fermat'nın son teoremi]] (@def:dio-flt) ve onun $n = 4$ durumu (@prop:dio-flt4) gerekir.
