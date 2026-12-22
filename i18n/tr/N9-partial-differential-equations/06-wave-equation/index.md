---
title: "Dalga denklemi: d'Alembert, Kirchhoff ve Poisson formülleri"
source: content/N9-partial-differential-equations/06-wave-equation/index.md
source_hash: "07d57278"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir gitar telini bir noktasından yana çekin ve bırakın. Bir an sonra telin biçimi nedir? Birçok kişi, yukarı aşağı salınan pürüzsüz bir yay çizer. Cevap @fig:pwv-opening içindedir: tel her anda doğru parçalarından oluşur ve birbirinden uzaklaşan iki köşe arasında yeni bir doğru parçası büyür.

::: figure fig:pwv-opening {fig=n9-pwv-opening width=0.9}
$[0, 1]$ üzerinde, uçları sabit ve dalga hızı $c = 1$ olan bir tel. $t = 0$'da $x = \frac14$'te $1$ yüksekliğine çekilmiştir ve durgun hâlden başlar. Yükseklikler olduklarından büyük çizilmiştir ve kesikli çizgi $t = 0$'daki biçimdir. Dört andaki biçimler @prop:pwv-reflection önermesinden gelir.
:::

Bu bölüm $u_{tt} = c^2 \Delta u$ [[wave-equation|dalga denklemini]] formüllerle çözer. Bir doğru üzerinde çözüm, sola ve sağa ilerleyen iki dalganın toplamıdır. $\mathbb{R}^3$'te $u$'nun küreler üzerindeki ortalamalarının yarıçapla çarpımı bir telin denklemine uyar ve bu, $u$'nun her noktadaki değerini verir. $\mathbb{R}^2$ için formül $\mathbb{R}^3$ için olandan gelir.

İki olgunun ısıda benzeri yoktur. Sinyallerin sonlu bir hızı vardır: $(x, t)$'deki değer yalnızca $x$'e uzaklığı en çok $ct$ olan yerlerdeki verilere bağlıdır. Üç boyuttaki dalgalar ise geçer ve arkalarında sessizlik bırakır. Ellerinizi çırpın; uzaktaki bir kişi tek bir kısa ses duyar. İki boyutlu bir dünyada sesin sonu olmazdı.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- dalga denklemini bir doğru, bir yarı doğru ve bir aralık üzerinde çözmek;
- bir noktadaki değerin bağlı olduğu verileri ve bir bozulmanın ulaşabileceği noktaları bulmak;
- $\mathbb{R}^3$'teki dalga denklemini küresel ortalamalarla bir telin denklemine dönüştürmek;
- dalga denklemini pürüzsüz veriler için $\mathbb{R}^3$'te ve $\mathbb{R}^2$'de çözmek ve çözümün biricik olduğunu ispatlamak;
- $\mathbb{R}^3$'teki bir sesin neden keskin bir sonu, $\mathbb{R}^2$'deki bir dalganın ise neden bir kuyruğu olduğunu açıklamak;
- bir dalganın bir odakta nasıl büyüyebildiğini göstermek ve $\mathbb{R}^3$'te $\frac1t$ gibi azaldığını ispatlamak;
- denkleme bir kaynak eklemek;
- dalgaları sıçramalı şemayla hesaplamak ve şemanın ne zaman kararlı olduğunu söylemek.

## Ön koşullar

Bölüm 1 ve 2'den bir telin denklemi (@eq:pcl-wave) ve taşıma denklemi (@prop:pfo-source) gerekir. Bölüm 3'ten küresel ortalamalar (@def:plp-spherical-mean, @lem:plp-mean-derivative), Bölüm 5'ten Duhamel ilkesi (@def:pht-duhamel) gerekir. Sıçramalı şema üzerine olan kısım Courant sayısını (@def:pfo-upwind) kullanır. N6'dan kutupsal koordinatlar, baskın yakınsaklık ve parametreli integraller (@thm:cvar-polar, @thm:mct-dominated, @thm:mct-parameter-continuity, @thm:mct-parameter-derivative), N8'den Parseval özdeşliği (@thm:ltwo-parseval-fejer) gerekir.

$x$, $\mathbb{R}^n$'nin bir noktası, $t$ zamandır ve $\Delta$ ile $\nabla$ yalnızca $x$'e etki eder. Bu bölümde $g$ başlangıç değeri, $h$ başlangıç hızıdır, dolayısıyla $u(x, 0) = g(x)$ ve $u_t(x, 0) = h(x)$'tir. N8 bunlar için $f$ ve $g$ yazar. Dalgaların hızı $c > 0$'dır. “$\mathbb{R}^n \times [0, \infty)$ üzerinde $C^2$ sınıfından” sözü şu demektir: $u$'nun $2$. mertebeye kadar bütün türevleri $t > 0$ için vardır ve $t \ge 0$ için sürekli fonksiyonlara genişler. $B(x, r)$ açık yuvar, $\partial B(x, r)$ onun küresi, $M_u(x, r)$ ise $u$'nun bu küre üzerindeki ortalamasıdır. Fonksiyonlar gerçek değerlidir.
