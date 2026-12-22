---
title: Alıştırmalar
source: content/T4-elliptic-curves/06-curves-finite-fields/exercises.md
source_hash: "d9cb20b5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:ecff-x3-plus-1-f7 {level=1}
$\mathbb{F}_7$ içindeki küpleri listeleyerek $y^2 = x^3 + 1$ eğrisinin $\mathbb{F}_7$ üzerindeki noktalarını sayın. $a_7$ değerini bulun.
:::

::: exercise exr:ecff-a5 {level=1}
$y^2 = x^3 + x + 1$ eğrisinin $\mathbb{F}_5$ üzerindeki noktalarını listeleyin ve $a_5$ değerini bulun. Cevabı @eq:ecff-legendre-count ile kontrol edin.
:::

::: exercise exr:ecff-x3-minus-x-f7 {level=1}
$y^2 = x^3 - x$ eğrisinin $\mathbb{F}_7$ üzerindeki 8 noktasını listeleyin. Eğri $\mathbb{F}_7$ üzerinde süpertekil midir?
:::

::: exercise exr:ecff-lean-nine {level=1 lean=true}
Lean'de, $y^2 = x^3 + x + 1$ koşulunu sağlayan $(x, y) \in \mathbb{Z}/5 \times \mathbb{Z}/5$ ikililerinin kümesinin 8 elemanı olduğunu `decide` ile ispatlayın. $O$ ile birlikte eğrinin $\mathbb{F}_5$ üzerinde 9 noktası vardır.
:::

::: exercise exr:ecff-no-twenty {level=1}
$\mathbb{F}_{11}$ üzerinde 20 noktalı bir eliptik eğri olmadığını gösterin. Hasse sınırı hangi sayılara izin verir?
:::

::: exercise exr:ecff-char-two {level=1}
$y^2 + y = x^3$ eğrisinin diskriminantı $-27$'dir, bu yüzden bu eğri $\mathbb{F}_2$ üzerinde bir eliptik eğridir. Eğrinin $\mathbb{F}_2$ üzerindeki noktalarını sayın, süpertekil olup olmadığına karar verin ve @thm:ecff-extension-count ile $\#E(\mathbb{F}_4)$ değerini bulun.
:::

::: exercise exr:ecff-group-x3-plus-2 {level=2}
$\mathbb{F}_7$ üzerinde $y^2 = x^3 + 2$ eğrisinde $P = (0, 3)$ olsun. (a) $2P$ noktasını teğet formülüyle hesaplayın ve $3P = O$ olduğunu çıkarın. (b) $Q = (3, 1)$ noktasının da $3Q = O$ koşulunu sağladığını ve $Q$'nun $P$'nin bir katı olmadığını gösterin. (c) Diğer noktaların mertebelerini hesaplamadan $E(\mathbb{F}_7) \cong \mathbb{Z}/3 \times \mathbb{Z}/3$ olduğunu çıkarın.
:::

::: exercise exr:ecff-extension-2x-plus-1 {level=2}
$y^2 = x^3 + 2x + 1$ eğrisinin $\mathbb{F}_5$ üzerinde 7 noktası vardır. Eğrinin izini, $\alpha$ ve $\bar{\alpha}$ köklerini, $\#E(\mathbb{F}_{25})$ ve $\#E(\mathbb{F}_{125})$ değerlerini bulun.
:::

::: exercise exr:ecff-order-0-1 {level=2}
$\mathbb{F}_{101}$ üzerinde $y^2 = x^3 + x + 1$ eğrisinde $P = (0, 1)$ için @alg:ecff-order algoritmasını çalıştırın. $2P = (76, 62)$, $3P = (72, 5)$, $7P = (28, 8)$, $21P = O$ ve $82P = -2P$ değerlerini kullanabilirsiniz. 5. adımdan sonra $M$ değerini, 7. adımdaki kontrolleri ve $P$'nin mertebesini yazın.
:::

::: exercise exr:ecff-all-f5 {level=2}
25 $(a, b)$ ikilisinin hepsi için $y^2 = x^3 + ax + b$ eğrisinin $\mathbb{F}_5$ üzerindeki noktalarını sayın. Hangi ikililer eliptik eğri vermez? Hangi sayılar ortaya çıkar ve @thm:ecff-deuring teoreminin öngördüğü gibi Hasse sınırının izin verdiği her sayı ortaya çıkar mı?
:::

::: exercise exr:ecff-37a-compute {level=2 compute=true}
37 dışındaki her $p < 10^5$ asalı için `examples/T4/ecfp` içindeki `Traces` programını $y^2 + y = x^3 - x$ eğrisinde çalıştırın. Her $p$ için $|a_p| \le 2\sqrt{p}$ eşitsizliğini kontrol edin. $a_p/(2\sqrt{p})$ değerinin en büyük ve en küçük değerini, $a_p = 0$ olan $p$ sayısını ve $[-1, 1]$ aralığında genişliği $0.2$ olan on sınıftaki sayıları yazın. Bu sayıları @fig:ecff-sato-tate içindeki yarım daire ile karşılaştırın.
:::

::: exercise exr:ecff-degree-form {level=3}
$E$, $\mathbb{F}_q$ üzerinde izi $a$ olan bir eliptik eğri olsun. (a) Bütün $r$ ve $s$ tam sayıları için $\deg(r\varphi - s) = qr^2 - ars + s^2$ olduğunu gösterin. (b) Bütün gerçek $x$ ve $y$ için $qx^2 - axy + y^2 \ge 0$ olduğunu çıkarın. (c) (b)'den, @eq:ecff-cauchy-schwarz kullanmadan Hasse sınırını çıkarın.
:::

::: exercise exr:ecff-families {level=3}
(a) $p \equiv 3 \pmod 4$ ve $A \in \mathbb{F}_p$, $A \ne 0$ olsun. $y^2 = x^3 + Ax$ eğrisinin $\mathbb{F}_p$ üzerinde $p + 1$ noktası olduğunu gösterin. (b) $p \equiv 2 \pmod 3$, $p \ge 5$ ve $B \in \mathbb{F}_p$, $B \ne 0$ olsun. $y^2 = x^3 + B$ eğrisinin $\mathbb{F}_p$ üzerinde $p + 1$ noktası olduğunu gösterin.
:::

::: exercise exr:ecff-fp2-torsion {level=3}
$p \equiv 3 \pmod 4$ olsun ve $\mathbb{F}_p$ üzerinde $E : y^2 = x^3 - x$ alın. $\varphi^2 = -p$ olduğunu, $E(\mathbb{F}_{p^2}) = E[p + 1]$ eşitliğini ve $E(\mathbb{F}_{p^2}) \cong \mathbb{Z}/(p + 1) \times \mathbb{Z}/(p + 1)$ olduğunu gösterin. Sayıyı $p = 7$ için kontrol edin.
:::

::: exercise exr:ecff-fp-structure {level=3}
$p \equiv 3 \pmod 4$ olsun ve $\mathbb{F}_p$ üzerinde $E : y^2 = x^3 - x$ alın. $E(\mathbb{F}_p) \cong \mathbb{Z}/2 \times \mathbb{Z}/\tfrac{p + 1}{2}$ olduğunu gösterin. @thm:ecff-structure teoremini ve mertebesi 2 olan noktaları kullanın.
:::

::: exercise exr:ecff-supersingular-counts {level=3}
$p \ge 5$ olsun ve $E$, $\mathbb{F}_p$ üzerinde süpertekil bir eğri olsun. $n$ tek sayı iken ve $n$ çift sayı iken $\#E(\mathbb{F}_{p^n})$ değerini bulun. $E(\mathbb{F}_{p^n})$ için $\mathbb{F}_{p^n}$ üzerindeki Hasse sınırının eşitlikle sağlanmasının ancak ve ancak $n$ çift sayı ise olduğunu gösterin.
:::

::: exercise exr:ecff-hasse1936 {level=4 source=hasse1936}
Hasse, teoremini zeta fonksiyonu için Riemann hipotezi olarak ifade etti [@hasse1936]. Bu alıştırma, bütün genişlemeler üzerinde zayıf bir sınırın tam sınırı verdiğini gösterir. $E$, $\mathbb{F}_q$ üzerinde izi $a$ olan bir eliptik eğri olsun ve $\alpha$, $\beta$, Hasse sınırını kullanmadan $T^2 - aT + q$ polinomunun kökleri olsun. Bir $C$ sabiti için bütün $n \ge 1$ değerlerinde $|\#E(\mathbb{F}_{q^n}) - q^n - 1| \le Cq^{n/2}$ olsun. (a) $\sum_{n \ge 1} (\alpha^n + \beta^n) T^n$ serisinin $|T| < q^{-1/2}$ koşulunu sağlayan karmaşık $T$ için yakınsadığını gösterin. (b) Serinin orada $\alpha T/(1 - \alpha T) + \beta T/(1 - \beta T)$ ifadesine eşit olduğunu gösterin ve $|\alpha|, |\beta| \le \sqrt{q}$ olduğunu çıkarın. (c) $|\alpha| = |\beta| = \sqrt{q}$ ve $a^2 \le 4q$ olduğunu çıkarın.
:::

::: exercise exr:ecff-deuring1941 {level=4 source=deuring1941}
Deuring'in makalesi [@deuring1941] süpertekil eğrileri ayrıntılı biçimde inceler. Bu alıştırma, bu eğriler için sayma gerektirmeyen bir test verir. $p \ge 5$ olsun, $\mathbb{F}_p$ üzerinde $f = x^3 + ax + b$ için $E : y^2 = f(x)$ alın ve $c$, $f^{(p-1)/2}$ içindeki $x^{p-1}$ teriminin katsayısı olsun. (a) $\sum_{x \in \mathbb{F}_p} x^k$ toplamının, $k \ge 1$ ve $(p - 1) \mid k$ ise $-1$, diğer $k \ge 1$ için 0 olduğunu gösterin. (b) $a_p \equiv c \pmod p$ olduğunu gösterin, böylece $E$ ancak ve ancak $c = 0$ ise süpertekildir. (c) (b)'yi kullanarak @prop:ecff-x3-minus-x önermesini yeniden ispatlayın ve $y^2 = x^3 - x$ için $a_{13}$ değerini mod 13 bulun.
:::
