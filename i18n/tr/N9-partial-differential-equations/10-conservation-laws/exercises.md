---
title: "Alıştırmalar"
source: content/N9-partial-differential-equations/10-conservation-laws/exercises.md
source_hash: "92ad4609"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:pcs-first-shock {level=1}
Burgers denklemini $x < 0$ için $g = 3$ ve $x > 0$ için $g = 1$ ile çözün. $u(1.9, 1)$ nedir?
:::

::: exercise exr:pcs-first-fan {level=1}
Burgers denklemini $x < 0$ için $g = 0$ ve $x > 0$ için $g = 2$ ile çözün. Bütün $t > 0$ için $u(1, t)$'yi bulun.
:::

::: exercise exr:pcs-queue {level=1}
Hız sınırı $60$ km/sa olan bir yolda km başına $30$ araba vardır. Bir ışık kırmızıya dönüyor. Kuyrukta km başına $150$ araba vardır. Trafik modelinde kuyruğun sonu ne kadar hızlı hareket eder? Bir dakika sonra kuyruk ne kadar uzundur ve içinde kaç araba durur?
:::

::: exercise exr:pcs-two-fluxes {level=1}
$x < 0$ için $g = 0$ ve $x > 0$ için $g = 1$ olsun. $f(u) = \frac12 u^2$ için ve $f(u) = u(1 - u)$ için entropi çözümünü bulun. İkincisi arabalar için ne anlama gelir?
:::

::: exercise exr:pcs-standing {level=2}
Bütün zamanlarda $x < 0$ için $u = u_-$ ve $x > 0$ için $u = u_+$ olsun. $u$'nun ancak ve ancak $f(u_-) = f(u_+)$ ise bir integral çözümü olduğunu, @thm:pcs-rankine-hugoniot olmadan, doğrudan @eq:pcs-integral ile gösterin.
:::

::: exercise exr:pcs-other-law {level=2}
@pit:pcs-multiply içindeki $(\frac12 u^2)_t + (\frac13 u^3)_x = 0$ yasası için bir sıçramanın hızını bulun. $1$'den $0$'a sıçrama için Burgers denklemiyle karşılaştırın.
:::

::: exercise exr:pcs-green-light {level=2}
$t = 0$'da $x = 0$'daki bir ışık yeşile dönüyor. Yol $x < 0$ için dolu, $x > 0$ için boştur. Trafik modelinde yoğunluğu ve $x = -d$'de duran arabanın yolunu bulun. Araba ışığı ne zaman geçer?
:::

::: exercise exr:pcs-join {level=2}
$u_1 > u_2 > u_3$ olsun. Burgers denklemini $x < 0$ için $g = u_1$, $0 < x < d$ için $g = u_2$ ve $x > d$ için $g = u_3$ ile çözün. Şoklar ne zaman ve nerede birleşir? Zaman $u_2$'ye nasıl bağlıdır?
:::

::: exercise exr:pcs-four-pieces {level=2}
$a > 0$ olsun. $t > 0$ için, $-\frac{at}{2} < x < 0$ iken $u = -a$, $0 < x < \frac{at}{2}$ iken $u = a$ ve başka yerlerde $u = 0$ olsun. $u$'nun, $g = 0$ verileriyle Burgers denkleminin bir integral çözümü olduğunu gösterin. Hangi sıçramaya izin verilmez?
:::

::: exercise exr:pcs-energy {level=3}
$u$, Burgers denkleminin bir entropi çözümü olsun.

1. @eq:pcs-entropy eşitsizliğinin $k$ üzerinden integralini alın ve $t > 0$ üzerindeki her $\psi \ge 0$ test fonksiyonu için $\iint (\frac12 u^2\psi_t + \frac13 u^3\psi_x) \, dx \, dt \ge 0$ olduğunu gösterin.
2. Bir şokun, $\int \frac12 u^2 \, dx$'ten birim zamanda $\frac{1}{12} |[u]|^3$ miktarını yok ettiğini gösterin. Bunu $t > 2$ ile @ex:pcs-box için kontrol edin.
:::

::: exercise exr:pcs-decay-proof {level=3}
@prop:pcs-decay önermesini ispatlayın.
:::

::: exercise exr:pcs-cole-hopf-proof {level=3}
@prop:pcs-cole-hopf önermesini ispatlayın. Sınır ve veriler için önce $u^\varepsilon(x, t)$'nin $g$'nin değerlerinin bir ortalaması olduğunu gösterin.
:::

::: exercise exr:pcs-cubic {level=3}
$f(u) = u^3$ olsun. $u_- = 1$ ve $u_+ = -1$ için entropi çözümünü bulun. $1$'den bir $w$ değerine giden ve hızı $f'(w)$ olan bir şokla başlayın.
:::

::: exercise exr:pcs-l1-scheme {level=3}
$f$ kesin dışbükey olsun; $U_j^k$ ve $V_j^k$, $|U_j^0|, |V_j^0| \le B$ olan verilerden ve $\frac\tau h M \le 1$ ile Godunov şemasıyla hesaplansın. $\sum_j |U_j^0 - V_j^0| < \infty$ olsun. $\sum_j |U_j^k - V_j^k|$'nin $k$ ile büyümediğini gösterin. $U_j^k$ ve $V_j^k$'yi, $\max(U_j^k, V_j^k)$'den yapılan bir adımla karşılaştırın.
:::

::: exercise exr:pcs-lax1957 {level=4 source=lax1957}
Lax, bir çözümün uzun bir zaman sonraki biçimini buldu. $u$, $[-R, R]$'nin dışında $0$ olan sınırlı bir $g$ için Burgers denkleminin entropi çözümü olsun. $P = -\min_y \int_{-\infty}^y g \, dx$ ve $Q = \max_y \int_y^\infty g \, dx$ olsun. $-\sqrt{2Pt} < x < \sqrt{2Qt}$ için $N(x, t) = \frac xt$, başka yerlerde $N = 0$ olsun.

1. $g$'nin yerine $u(\cdot, t)$ konursa $P$ ve $Q$'nun değişmediğini gösterin.
2. $t \ge 1$ için $\int |u(x, t) - N(x, t)| \, dx \le \frac{C}{\sqrt t}$ olduğunu gösterin. Büyük $t$ için $u(\cdot, t)$'den $g$'nin ne kadarı geri kazanılabilir?
3. Lax, genel bir dışbükey akı için sonucu nasıl ifade eder?
:::

::: exercise exr:pcs-oleinik1957 {level=4 source=oleinik1957}
Oleinik, Kruzkov'un teoreminden önce, tekliği tek yanlı bir sınırla ispatladı. $f \in C^2(\mathbb{R})$, $f'' \ge \theta > 0$ ile verilsin. $u$, verilerini @eq:pcs-data içindeki gibi alan bir integral çözümü olsun ve öyle bir $E$ sabiti bulunsun ki hemen her $t$, her $z > 0$ ve hemen her $x$ için $u(x + z, t) - u(x, t) \le \frac{Ez}{t}$ olsun.

1. $u$'nun entropi çözümü olduğunu gösterin.
2. Oleinik'in böyle en çok bir $u$ olduğunu nasıl ispatladığını bulun. Hangi doğrusal denklemi çözer?
:::

::: exercise exr:pcs-order {level=2 compute=true}
@ex:pcs-box örneğinin çözümünü $t = 1$ ve $t = 4$'te, $\frac\tau h = 0.8$ ve $h = \frac{1}{20}, \frac{1}{40}, \dots, \frac{1}{320}$ için Godunov şemasıyla hesaplayın. $\bar u_j$ hücre üzerindeki kesin ortalama olmak üzere, $h\sum_j |U_j - \bar u_j|$'yi ölçün. Hata ne kadar hızlı düşer?
:::

::: exercise exr:pcs-lean {level=2 lean=true}
Mathlib ile Lean'de, $u_- \ne u_+$ ise $f(u) = \frac12 u^2$ için @eq:pcs-speed şok hızının $\frac12 (u_- + u_+)$ olduğunu ispatlayın.
:::

## Konuşalım

- Bir trafik ışığındaki bir kuyruğu izleyin. Yoğunluk nerede sıçrar, nerede yavaşça değişir? Sıçrama bir arabayla birlikte mi hareket eder, yoksa araba onun içinden mi geçer?
- Viskozitesiz denklem daha basittir, ama yine de viskoziteli denklemden gelen bir kurala ihtiyaç duyar. $\varepsilon$ yerine $0$ konduğunda hangi bilgi kaybolur?
- İki arkadaş aynı şoku iki şemayla hesaplıyor. İki sonuç da keskin, ama şoklar farklı yerlerde. Kimin haklı olduğunu kesin çözüm olmadan nasıl anlayabilirler?
- Proje: yeşil ışıkta arabaları bir köprüden filme alın. Yollarını $(x, t)$ düzleminde çizin ve @exr:pcs-green-light ile karşılaştırın.
