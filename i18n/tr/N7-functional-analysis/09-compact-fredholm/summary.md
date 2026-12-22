---
title: "Özet"
source: content/N7-functional-analysis/09-compact-fredholm/summary.md
source_hash: "c85556a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Sonlu ranklı çekirdeği olan bir integral denklemi bir doğrusal sistemdir (@alg:fred-degenerate). $\det(I - \lambda B) = 0$ olmadıkça tek bir çözümü vardır (@sec:fred-examples).
- Sonlu ranklı operatörler kompakttır (@def:fred-finite-rank). Kompakt operatörler kapalı, iki yanlı bir ideal oluşturur (@prop:fred-ideal) ve zayıf yakınsak dizileri normda yakınsak dizilere gönderir (@prop:fred-weak-to-norm). $V$, $K$ ve $A$ kompakttır, $S$ ve $M$ değildir. Bir Hilbert uzayında her kompakt operatör, sonlu ranklı operatörlerin bir limitidir (@prop:fred-finite-rank-limit).
- $T$, ancak ve ancak $T'$ kompakt ise kompakttır (@thm:fred-schauder).
- $T$ kompakt ve $z \ne 0$ için $z - T$'nin çekirdeği sonlu boyutlu, görüntü kümesi kapalıdır (@thm:fred-riesz) ve kuvvetlerinin çekirdeklerinin ve görüntü kümelerinin zincirleri durur (@prop:fred-chains).
- $z - T$, ancak ve ancak örten ise birebirdir ve $\dim \ker(z - T) = \dim \ker(z - T')$'dür (@thm:fred-alternative). $(z - T) x = y$, ancak ve ancak $T' f = z f$ olan her $f$ için $f(y) = 0$ ise çözülebilir (@prop:fred-solvability). Nyström yöntemi denklemleri sayısal olarak çözer (@alg:fred-nystrom).
- Kompakt bir operatörün spektrumu sayılabilirdir, sıfırdan farklı noktaları özuzayları sonlu boyutlu özdeğerlerdir ve olabilecek tek yığılma noktası $0$'dır (@thm:fred-spectrum). $\sigma(A) = \{0, \frac13\}$ (@prop:fred-kernel-xy) ve $\sigma(V) = \{0\}$'dır; $K$'nin özdeğerleri $1/(n^2 \pi^2)$'dir.
- Bir Fredholm operatörünün çekirdeği ve koçekirdeği sonlu boyutludur (@def:fred-operator) ve indeksi bu boyutların farkıdır (@def:fred-index). $\operatorname{ind} S = -1$'dir (@prop:fred-shift-index). Bir çarpımın indeksi toplamdır (@prop:fred-index-product). Küçük pertürbasyonlar ve kompakt pertürbasyonlar indeksi korur (@prop:fred-open, @thm:fred-index-stable).
- Kompakt dışbükey bir kümenin kendi içine sürekli bir dönüşümünün bir sabit noktası vardır (@thm:fred-schauder-fixed-point). Bu, Peano teoremini (@cor:fred-peano) ve doğrusal olmayan integral denklemlerinin çözümlerini (@cor:fred-nonlinear) verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{coker} F$ | $F \in B(X, Y)$'nin $Y / \operatorname{ran} F$ koçekirdeği | @sec:fred-index |
| $\operatorname{ind} F$ | bir $F$ Fredholm operatörünün indeksi | @sec:fred-index |
