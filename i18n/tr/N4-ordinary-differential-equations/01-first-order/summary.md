---
title: Özet
source: content/N4-ordinary-differential-equations/01-first-order/summary.md
source_hash: "5e10ac22"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Soğuma, karışım, direnç altında düşme ve nüfus artışı, $y' = f(t, y)$ biçiminde birinci mertebeden denklemlere götürür (@sec:foe-models). Tek sabitli bir genel çözüm bazı çözümleri kaçırabilir ve her çözüm tek bir aralıkta yaşar (@pit:foe-general-solution).
- $c$ eğimli izoklin, $f = c$ olan noktaların kümesidir (@def:foe-isocline). Bir alt ve bir üst çit çözümleri hapseder (@prop:foe-fences). Bir hunide çözümler birbirine yaklaşır, ters hunide ise en az bir çözüm her zaman için kalır (@ex:foe-funnel, @ex:foe-antifunnel).
- $M + N y' = 0$ denklemi, $(M, N)$ bir $F$ potansiyelinin gradyanı olduğunda tamdır ve çözümleri $F$'nin düzey eğrileri üzerinde yer alır (@def:foe-exact, @prop:foe-exact-levels). Yıldız biçimli bir kümede $M_y = N_t$ testi karar verir, dikdörtgende ise @eq:foe-rectangle-potential ile $F$ bulunur (@thm:foe-exact-test). Yalnızca $t$'ye ya da yalnızca $y$'ye bağlı bir integrasyon çarpanı tek bir integralle bulunur (@prop:foe-integrating-factor).
- $v = y/t$ yerine koyması homojen bir denklemi değişkenlerine ayrılabilir yapar (@prop:foe-homogeneous), $w = y^{1 - n}$ yerine koyması ise bir Bernoulli denklemini doğrusal yapar (@prop:foe-bernoulli). Bir Riccati denkleminin bilinen bir çözümü, diğer bütün çözümleri birinci mertebeden bir doğrusal denklemle verir; $y = -u'/(q_2 u)$ yerine koyması ise onu ikinci mertebeden bir doğrusal denkleme çevirir (@thm:foe-riccati-linear). $y' = y^2 - t$ için bu denklem Airy denklemidir ve ayırıcı çözüm $-\mathrm{Ai}'/\mathrm{Ai}$'dir (@ex:foe-airy).
- $y' = f(y)$ otonom denkleminin çözümleri denge noktalarında sabittir, başka yerlerde kesin monotondur ve iki denge noktası arasında birinden diğerine gider (@def:foe-autonomous, @def:foe-equilibrium, @thm:foe-phase-line). $f'(c)$ sıfır değilse, işareti $c$'nin bir çukur mu yoksa bir kaynak mı olduğuna karar verir (@prop:foe-sign-test). Avlanma modeli, av miktarı $\tfrac14$'ü aştığında denge noktalarını kaybeder (@eq:foe-harvest).
- Bir çatallanma, bir parametre bir değerden geçerken faz doğrusunu değiştirir ve $f = f_y = 0$ ister (@def:foe-bifurcation, @lem:foe-no-bifurcation). $f_{yy} \ne 0$ ve $f_r \ne 0$ ise bu bir eyer-düğüm çatallanmasıdır (@prop:foe-saddle-node). Bir simetri dirgen verir (@eq:foe-pitchfork), iki katlanma ise histerezis verir (@eq:foe-hysteresis).
- Klasik Runge-Kutta yöntemi bir adımda dört eğim alır ve mertebesi $4$'tür (@alg:foe-rk4). $y' = y$ üzerinde Euler, Heun ve Runge-Kutta yöntemlerinin hataları sırasıyla $h$, $h^2$ ve $h^4$ gibi azalır (@fig:foe-rk-errors). Bir program patlamanın ötesinde de sonlu değerler verir, bu yüzden bir sonuç, yarım adımla yapılan bir çalıştırmayla karşılaştırılmalıdır (@pit:foe-blow-up-numerics).
