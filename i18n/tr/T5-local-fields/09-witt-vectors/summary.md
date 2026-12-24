---
title: "Özet"
source: content/T5-local-fields/09-witt-vectors/summary.md
source_hash: "f61e0ebc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $[a] + [b]$'nin eldesi, $a$ ve $b$'nin $p$-inci köklerinin bir polinomudur (@prop:lwit-carry). $x = \sum [x_i^{1/p^i}]p^i$ ile kökler ortadan kalkar ve bir toplamın bileşenleri polinomların değerleridir.
- Her $\Phi \in \mathbb{Z}[X, Y]$ için $w_n(\Phi_0, \dots, \Phi_n) = \Phi(w_n(X), w_n(Y))$ olan, $\mathbb{Z}$ üzerinde biricik $\Phi_n$ polinomları vardır (@thm:lwit-integral). Bunun nedeni Dwork ölçütüdür (@lem:lwit-dwork).
- $W(A)$ her $A$ halkası için bir halkadır ve her $w_n: W(A) \to A$ bir homomorfizmadır (@thm:lwit-ring). Özdeşlikler, hayalet dönüşümün birebir olduğu, $\mathbb{Z}$ üzerindeki polinom halkalarında ispatlanır.
- $FV = p$, $V(F(x)y) = xV(y)$ ve $[ab] = [a][b]$ her zaman geçerlidir. $pA = 0$ ise $F$, bileşenlerin $p$-inci kuvvetini alır ve $VF = p$'dir (@prop:lwit-frobenius).
- Karakteristiği $p$ olan mükemmel bir $A$ halkası için $W(A)$, kalan sınıfı halkası $A$ olan biricik kesin $p$-halkasıdır ve dönüşümler biricik biçimde yükselir (@thm:lwit-perfect, @thm:lwit-universal). Özel olarak $W(\mathbb{F}_p) = \mathbb{Z}_p$'dir (@cor:lwit-unramified). Mükemmel bir $k$ cismi için $W(k)$, yerel üreteci $p$ olan bir tam ayrık değerleme halkasıdır (@cor:lwit-dvr).
- Kalan sınıfı cismi mükemmel bir $k$ cismi olan karma karakteristikte $\mathcal{O}_K = W(k)[\Pi]$'dir; burada $\Pi$, derecesi $e_K$ olan bir Eisenstein polinomunun köküdür (@thm:lwit-mixed).
- $S_n$'nin terimlerinin sayısı hızla büyür. Sonlu bir cisim için @alg:lwit-add toplamları Teichmüller basamaklarıyla hesaplar.
- $p$ karakteristiğinde derecesi $p^n$ olan devirli genişlemeler, $a_0 \notin \wp(K)$ ile $F(y) - y = a$'dan gelir (@thm:lwit-artin-schreier).
- $\mathbb{C}_p$'deki $p$-inci köklerin dizileri, karakteristiği $p$ olan mükemmel bir $R$ halkası oluşturur (@prop:lwit-tilt) ve $W(R)$, $\mathbb{C}_p$'nin değerleme halkasının üzerine gider.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $w_n$ | $n$-inci Witt polinomu ve bir Witt vektörünün $n$-inci hayalet bileşeni | @sec:lwit-polynomials |
| $S_n$ | bir toplamın $n$-inci bileşeninin polinomu | @sec:lwit-polynomials |
| $P_n$ | bir çarpımın $n$-inci bileşeninin polinomu | @sec:lwit-polynomials |
| $I_n$ | toplamaya göre tersin $n$-inci bileşeninin polinomu | @sec:lwit-polynomials |
| $W(A)$ | $A$ halkası üzerindeki Witt vektörlerinin halkası | @sec:lwit-ring |
| $W_n(A)$ | uzunluğu $n$ olan kesilmiş Witt vektörlerinin halkası | @sec:lwit-ring |
| $V$ | Verschiebung, bileşenlerin sağa kaydırılması | @sec:lwit-frobenius |
| $F$ | Witt vektörleri halkasının Frobenius'u | @sec:lwit-frobenius |
| $[a]$ | bileşenleri $a$, 0, 0 ve böyle devam eden Witt vektörü | @sec:lwit-frobenius |
| $\wp$ | Witt vektörleri üzerinde $y \mapsto F(y) - y$ dönüşümü | @sec:lwit-artin-schreier |
| $\theta$ | Fontaine'in, $W(R)$'den $\mathbb{C}_p$'nin değerleme halkasına giden dönüşümü | @sec:lwit-view |
| $K^\flat$ | perfektoid bir $K$ cisminin eğmesi | @sec:lwit-view |
