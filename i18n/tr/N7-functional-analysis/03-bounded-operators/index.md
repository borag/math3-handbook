---
title: "Sınırlı operatörler ve dual uzaylar"
source: content/N7-functional-analysis/03-bounded-operators/index.md
source_hash: "bf91bcfc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$[0, 1]$ üzerinde $f(x) = x$ alın ve bu kitabın fonksiyonlar üzerinde etkiyen üç operatörünü uygulayın. Volterra operatörü $Vf = x^2/2$, çarpma operatörü $Mf = x^2$, telin operatörü ise $Kf = (x - x^3)/6$ verir. @fig:bop-opening içindeki resim bu dört fonksiyonu gösteriyor. $L^2[0, 1]$ içinde $f$ fonksiyonunun normu $1/\sqrt3$'tür; üç görüntünün normları ise $1/(2\sqrt5)$, $1/\sqrt5$ ve $\sqrt{2/945} \approx 0.0460$'tır.

::: figure fig:bop-opening {fig=n7-bop-opening width=0.7}
$[0, 1]$ üzerinde $f(x) = x$ fonksiyonu ve görüntüleri $Vf = x^2/2$, $Mf = x^2$ ve $Kf = (x - x^3)/6$. Her operatör $f$'yi $L^2[0, 1]$ normunda küçültür ve en küçük yapan $K$'dir.
:::

Demek ki $V$ bu $f$'yi $0.387$ çarpanıyla, $M$ $0.775$ çarpanıyla, $K$ ise $0.0797$ çarpanıyla uzatır. Operatör normu, bütün $f \ne 0$ fonksiyonları üzerinden böyle çarpanların en büyüğüdür. Bu bölüm onu bulur: $V$ için $2/\pi \approx 0.637$, $M$ için $1$ ve $K$ için $1/\pi^2 \approx 0.101$'dir. Hiçbir fonksiyonda $M$'nin normuna ulaşılmaz. $\cos(\pi x/2)$ fonksiyonunda $V$'nin normuna, $\sin(\pi x)$ fonksiyonunda $K$'nin normuna ulaşılır.

Bölümün iki yarısı vardır. İlk yarı, sınırlı operatörlerin $B(X, Y)$ uzayını, onun normunu ve sınırlı tersi olan operatörleri inceler. İkinci yarı, sınırlı doğrusal fonksiyonelleri, yani $Y = \mathbb{R}$ durumunu inceler. Bunlar $X^*$ dual uzayını oluşturur ve bu uzayı $\ell^p$, $c_0$ ve $C[0, 1]$ için buluruz. Sonunda iki uzayı, normu koruyan dönüşümlerle karşılaştırırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir matrisin, bir kaydırmanın ve bir çarpma operatörünün normunu hesaplamak ve bir integral operatörünün normunu Schur testiyle sınırlamak;
- Hilbert eşitsizliğini ispatlamak ve Volterra operatörünün $2/\pi$ normunu bulmak;
- $I - \lambda V$'nin tersini Neumann serisiyle almak ve bir Volterra integral denklemini çözmek;
- $\ell^1$, $\ell^p$ ve $c_0$ uzaylarının duallerini belirlemek ve $C[0, 1]$ üzerindeki bir fonksiyonelin normunu ölçüsünden hesaplamak;
- bir operatörün görüntü kümesinin kapalı olup olmadığına karar vermek ve alttan sınırlı bir operatörün görüntü kümesinin kapalı olduğunu göstermek;
- $\ell^2$'den $L^2[0, 1]$ üzerine izometrik bir izomorfizma kurmak.

## Ön koşullar

N3'ten sınırlı doğrusal dönüşümler ve operatör normu (@def:nsp-bounded-operator, @def:nsp-operator-norm, @thm:nsp-bounded-continuous), Neumann serisi (@prop:cmap-neumann) ve $C[a, b]$ üzerindeki Riesz temsil teoremi (@thm:bv-riesz) gerekir. N6'dan Hölder eşitsizliği (@thm:lsp-holder), Tonelli teoremi (@thm:fub-tonelli), $C_0(X)$'in duali (@thm:rmk-dual) ve Lebesgue integrali için analizin temel teoremi (@thm:ldiff-ftc) gerekir. A2'den dual uzaylar (@def:dual-space) ve üniter operatörler (@def:cip-unitary) gerekir. Bölüm 1'den $\ell^p$ ve $c_0$, Bölüm 2'den bir Hilbert uzayının ortonormal tabanları gerekir.

Bölüm 1'deki gibi bu bölümün bütün uzaylarında skalerler gerçektir. $L^2[0, 1]$, $[0, 1]$ üzerindeki Lebesgue ölçüsünün $L^2$ uzayıdır ve başka bir norm belirtilmedikçe $\lVert f \rVert$ onun normudur.
