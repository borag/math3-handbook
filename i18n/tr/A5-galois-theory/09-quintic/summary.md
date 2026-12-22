---
title: Özet
source: content/A5-galois-theory/09-quintic/summary.md
source_hash: "e097e8d7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Genel polinom $\prod_i (x - t_i)$, $E = K(e_1, \dots, e_n)$ içinde $\pm e_i$ katsayılarına sahiptir. Parçalanma cismi $F = K(t_1, \dots, t_n)$'dir ve Artin teoremine göre $\operatorname{Gal}(F/E) = S_n$'dir (@thm:quin-general-group). $e_i$ ifadeleri bağımsız harfler gibi davranır, bu yüzden katsayıları harf olan polinomun grubu da aynıdır (@def:quin-general-polynomial).
- $n \ge 5$ için $S_n$ grubu çözülebilir değildir, bu yüzden $n$. dereceden genel polinom köklerle çözülebilir değildir: Abel-Ruffini teoremi (@thm:quin-abel-ruffini). Bu teorem sayısal katsayılı tek bir polinom hakkında bir şey söylemez ve birçok beşinci dereceden polinom çözülebilirdir (@pit:quin-one-polynomial).
- $x^5 - 4x + 2$ beşinci dereceden polinomu 2 asalına göre bir Eisenstein polinomudur ve üç gerçek kökü vardır (@prop:quin-real-roots). Karmaşık eşlenik alma bir transpozisyon verir (@prop:quin-conjugation) ve 5, grubun mertebesini böler. Bir $p$-devir ile bir transpozisyon $S_p$ grubunu üretir (@prop:quin-cycle-transposition). Böylece grup $S_5$'tir (@thm:quin-example). Sturm dizileri gerçek kökleri kesin olarak sayar (@alg:quin-sturm).
- Derecesi $p$ asal olan ve gerçek olmayan tam iki kökü bulunan bir indirgenemez polinomun grubu $S_p$'dir (@thm:quin-prime-two-nonreal). $g = (x^2 + 2)\,x \prod (x^2 - (2n)^2)$ için $N g - 2$ polinomları her asal derecede bir örnek verir (@prop:quin-build-prime).
- $S_5$ grubunun eşleniklik farkıyla geçişli alt grupları $C_5$, $D_5$, $F_{20}$, $A_5$ ve $S_5$'tir (@thm:quin-transitive-s5). İndirgenemez bir beşinci dereceden polinom, ancak ve ancak grubu $F_{20}$ içinde yer alıyorsa köklerle çözülebilir (@prop:quin-f20-solvable) ve bu durumda her kök, herhangi iki kökün rasyonel fonksiyonudur (@thm:quin-galois-prime). $x^5 - 2$, $x^5 - 5x + 12$ ve $2\cos(2\pi/11)$ sayısının minimal polinomu olan beşinci dereceden polinomların grupları sırasıyla $F_{20}$, $D_5$ ve $C_5$'tir.
- Bir $y = g(x)$ yerine koyması parçalanma cismini korur (@prop:quin-bring) ve her beşinci dereceden polinomu karekök, küpkök ve dördüncü dereceden köklerle $x^5 + x + a$ Bring biçimine getirir (@def:quin-bring-form). Hermite bu biçimi modüler fonksiyonlarla çözdü, Klein ise çözümü, dönme grubu $A_5$ olan ikosahedronla açıkladı.
