---
title: İzojeniler ve endomorfizmalar
source: content/T4-elliptic-curves/09-isogenies/index.md
source_hash: "1dff843a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\phi(x, y) = (x - 1/x, \ y(1 + 1/x^2))$ dönüşümü $y^2 = x^3 - x$ eğrisini $y^2 = x^3 + 4x$ eğrisine götürür ve grup işlemlerine uyar. Bu dönüşüm $T = (0, 0)$ noktasını $O'$ noktasına gönderir, bu yüzden $P$ ile $P + T$ aynı görüntüye sahiptir (@fig:isog-opening).

::: figure fig:isog-opening {fig=t4-isog-opening width=0.95}
Gerçek noktalar üzerinde $E : y^2 = x^3 - x$ eğrisinden (solda) $E' : y^2 = x^3 + 4x$ eğrisine (sağda) giden 2-izojeni $\phi$. $E$'nin dalı üzerindeki $P = (2, \sqrt6)$ noktası ile oval üzerindeki $P + T = (-1/2, \sqrt6/4)$ noktasının görüntüsü aynıdır: $\phi(P) = (3/2, 5\sqrt6/4)$. $T = (0, 0)$ noktasından çıkan kesikli ok $\phi(T) = O'$ olduğunu gösterir.
:::

Bölüm 4 ve 6, bu tür dönüşümler hakkındaki bazı olguları ispatsız kabul etti. Bu bölüm bu olguların çoğunu ispatlar. Ayrılabilir bir izojeninin derecesi, çekirdeğinin eleman sayısını verir. Vélu formülleri, verilen bir sonlu çekirdeğe sahip bir izojeni kurar ve her izojeninin bir duali vardır.

Kaynak gösterilen olgular kabul edilirse dual izojeni Hasse sınırının ispatını tamamlar. Bir eğrinin endomorfizma halkası $\mathbb{Z}$'dir, ya da sanal kuadratik bir cismin ya da bir kuaterniyon cebirinin içinde bir düzendir. Weil eşleşmesi, $E[n]$'yi içeren cisimlerde birim köklerin bulunmasını zorunlu kılar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir izojeninin derecesini, çekirdeğini ve ayrılabilirliğini formüllerinden hesaplamak;
- verilen bir sonlu çekirdeğe sahip izojeniyi Vélu formülleriyle $\mathbb{Q}$ üzerinde ve $\mathbb{F}_p$ üzerinde kurmak;
- dual izojeniyi kullanmak ve örneklerde $\operatorname{End}(E)$'nin değişmeli olup olmadığına karar vermek;
- Weil eşleşmesini Miller fonksiyonlarıyla hesaplamak ve Tate modülü üzerindeki Galois etkisini anlatmak.

## Ön koşullar

Bölüm 2'den [[weierstrass-equation|Weierstrass denklemleri]] (@def:glaw-weierstrass) ve [[group-law-elliptic|grup işlemi]] (@def:glaw-group) gerekir. Bölüm 3'ten [[torsion-point|burulma noktaları]] (@def:tors-torsion-point) ve [[division-polynomial|bölme polinomları]] (@def:tors-division-polynomial) gerekir. Bölüm 4'ten 2-izojeni (@prop:mord-two-isogeny) gerekir. Bölüm 6'dan [[frobenius-endomorphism|Frobenius endomorfizması]] (@def:ecff-frobenius), onun [[trace-of-frobenius|izi]] (@def:ecff-trace) ve [[supersingular-curve|süpertekil eğriler]] (@def:ecff-supersingular) gerekir. Bölüm 8'den simitler arasındaki dönüşümler (@thm:ctor-maps) gerekir. A5'ten Artin teoremi, [[inverse-limit|ters limitler]] (@def:igal-inverse-limit), [[krull-topology|Krull topolojisi]] (@def:igal-krull) ve [[absolute-galois-group|mutlak Galois grubu]] gerekir.
