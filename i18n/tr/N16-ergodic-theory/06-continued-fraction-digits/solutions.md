---
title: "Çözümler"
source: content/N16-ergodic-theory/06-continued-fraction-digits/solutions.md
source_hash: "5a2d2560"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gkm-opening
1. $\frac{13}{5} = 2 + \frac35$, $\frac53 = 1 + \frac23$, $\frac32 = 1 + \frac12$ ve $\frac21 = 2 + 0$'dır. Basamaklar $2, 1, 1, 2$'dir. Sonra yörünge $0$'dadır ve basamaklar durur.
2. $\lfloor \frac1x \rfloor = 3$, $3 \le \frac1x < 4$ der. Demek ki $\frac14 < x \le \frac13$'tür.
3. Koşul $\frac1x - 1 = x$, yani $x^2 + x - 1 = 0$'dır. Demek ki bütün basamakları $1$'e eşit olan $x = \frac{\sqrt 5 - 1}{2} = 0.6180$'dir.
:::

::: answer chk:gkm-convergents
1. $p_1, p_2, p_3$ payları $1, 15, 16$, $q_1, q_2, q_3$ paydaları $7, 106, 113$'tür. $3$ eklenince $3 + \frac{16}{113} = \frac{355}{113}$ elde ederiz.
2. Burada $p_1 = 1$, $q_1 = 2$, $p_2 = 1$ ve $q_2 = 3$'tür. Uçlar $\frac13$ ve $\frac{1 + 1}{3 + 2} = \frac25$, uzunluk da $\frac{1}{3 \cdot 5} = \frac{1}{15}$'tir. $a_2 = 1$ olduğundan hiçbir uç $I(2, 1) = (\frac13, \frac25)$'e ait değildir. $\frac13$ sayısının yalnızca $3$ basamağı, $\frac25$'in ise $2, 2$ basamakları vardır.
:::

::: answer chk:gkm-gauss-measure
1. Aralığın uçları $\frac{1}{k + 1}$ ve $\frac1k$'dir. Demek ki $\mu(I(k)) = \log_2 \frac{1 + 1/k}{1 + 1/(k + 1)} = \log_2 \frac{(k + 1)^2}{k (k + 2)}$'dir.
2. @ex:gkm-interval gereğince bu, $\log_2 \frac{1 + 3/4}{1 + 2/3} = \log_2 \frac{21}{20} = 0.0704$'tür. Uzunluk $\frac{1}{12} = 0.0833$'tür. $\mu$'nün yoğunluğu bu aralıkta $1$'in altındadır.
3. Birinci koordinat $1$ basamağıyla $Gx = x$'i sağlamalıdır, dolayısıyla $x = \frac{\sqrt 5 - 1}{2}$'dir. İkincisi $y = \frac{1}{1 + y}$'yi sağlamalıdır; bu, aynı denklemdir. Nokta $\big( \frac{\sqrt 5 - 1}{2}, \frac{\sqrt 5 - 1}{2} \big)$'dir.
:::

::: answer chk:gkm-ergodic
1. $q_0 = q_1 = 1$'dir, dolayısıyla $r = 1$ ve $h(t) = \frac{2}{(1 + t)^2}$ olur. İntegrali $2 \big( 1 - \frac12 \big) = 1$'dir.
2. Paydalar $5, 26, 135$'tir, dolayısıyla aralığın uzunluğu $\frac{1}{135 \cdot 161} = \frac{1}{21735}$'tir. $a_1 = 1$ olan noktaların uzunluğu $\frac12$'dir. Demek ki alt sınır $\frac12 \cdot \frac12 \cdot \frac{1}{21735} = \frac{1}{86940}$, yani yaklaşık $1.15 \cdot 10^{-5}$'tir.
:::

::: answer chk:gkm-statistics
1. $c_1 + c_2 = \log_2 \big( \frac43 \cdot \frac98 \big) = \log_2 \frac32 = 0.585$.
2. @thm:gkm-lochs gereğince yaklaşık $\frac{1000}{0.9703} \approx 1031$ ondalık basamak gerekir.
:::

::: answer chk:gkm-kuzmin
1. $x = 0$ için ağırlıklar $\frac{1}{k(k + 1)}$, değerler $f(\frac1k) = \frac{k}{k + 1}$'dir. Demek ki $Pf(0) = \sum_k \frac{1}{(k + 1)^2} = \zeta(2) - 1 = 0.6449$'dur.
2. $\theta^n \log 2 < 10^{-3}$, yani $n > \frac{\log(1000 \log 2)}{-\log \theta} = 23.7$ gerekir. Demek ki sınıra göre $24$ adım yeter. Tabloda hata daha $n = 4$ için $10^{-3}$'ün altındadır.
:::

::: answer chk:gkm-borel-bernstein
1. Hayır: $\sum \frac{1}{n^2}$ yakınsar, dolayısıyla bu yalnızca sonlu kez olur. Sabit $10^6$ sınırı için seri ıraksar, dolayısıyla $a_n \ge 10^6$ hemen hemen her $x$ için sonsuz kez olur.
2. @eq:gkm-large eşitsizliğini, mertebesi $9$ olan bütün aralıklar üzerinden toplayın. Olasılık $\frac{1}{400}$ ile $\frac{2}{100}$ arasındadır.
3. $s \le 2$ için. O zaman $q^{-s} \ge q^{-2}$'dir ve @eq:gkm-error gereğince yakınsayanlar, üstelik her irrasyonel $x$ için, sonsuz çoklukta böyle kesirdir. $s > 2$ için @thm:gkm-khinchin-approx içinde $\psi(q) = q^{1 - s}$ kullanın. Seri yakınsar, dolayısıyla hemen hemen her $x$'in yalnızca sonlu sayıda böyle kesri vardır.
:::

::: answer chk:gkm-exceptions
1. Burada $q_n = F_{n+1}$'dir ve bu, $\varphi = \frac{1 + \sqrt 5}{2}$ ile $\varphi^n$ gibi büyür. Limit $\log \varphi = 0.4812$'dir.
2. $\sqrt 3$ ve $\frac{1 + \sqrt 5}{2}$ sayıları karesel irrasyoneldir, dolayısıyla basamakları sınırlıdır ve kötü yaklaşılabilirdirler. $e$'nin basamakları sınırlı değildir, dolayısıyla $e$ kötü yaklaşılabilir değildir.
3. $j \ge 1$ için $2^j$ yerindeki basamak $j + 1$, öbür bütün basamaklar $1$ olsun. Basamaklar sınırsızdır. İlk $n$ yer arasında en çok $\log_2 n$ yerin basamağı $1$'den farklıdır ve $\frac{\log_2 n}{n} \to 0$'dır.
:::

::: answer chk:gkm-computing
1. Başlangıç $\frac uv = \frac{25}{100}$ ve $\frac wz = \frac{26}{100}$'dür. O zaman $k = \lfloor \frac{100}{26} \rfloor = 3$ ve $l = \lfloor \frac{99}{25} \rfloor = 3$'tür, dolayısıyla ilk basamak $3$'tür. Yeni uçlar $\frac{22}{26}$ ve $\frac{25}{25}$'tir. Şimdi $k = 1$ ve $l = \lfloor \frac{25}{22} \rfloor = 1$'dir, dolayısıyla ikinci basamak $1$'dir. Yeni alt ucun payı $25 - 25 = 0$'dır ve algoritma durur. $3, 1$ basamakları kesindir.
2. $\frac1x < \frac vu$'dur, $\frac1x = \frac vu$ değildir. $\frac vu$ bir tam sayıysa ilk basamak en çok $\frac vu - 1$'dir ve bu $\lfloor \frac{v - 1}{u} \rfloor$'dur. $\frac vu$ bir tam sayı değilse iki yuvarlama aynıdır.
3. Rasyonel noktalar farkıyla, $G^{n+1}x < t$, ancak ve ancak $G^n x$, $(\frac{1}{k + t}, \frac1k)$ aralıklarından birindeyse geçerlidir. Bunlar ayrıktır ve $G^n x$'i $k$ numaralı aralıkta olan $x$'lerin kümesinin uzunluğu $\Phi_n(\frac1k) - \Phi_n(\frac{1}{k + t})$'dir. $k$ üzerinden toplayın.
:::

## Çözümler

::: solution exr:gkm-sqrt2
$x = \sqrt 2 - 1$ olsun. O zaman $\frac1x = \sqrt 2 + 1 = 2 + x$'tir. Demek ki $a_1 = 2$ ve $Gx = x$'tir ve bütün basamaklar $2$'dir. İlk dördü $2, 2, 2, 2$'dir.

$2$ basamağının sıklığı $1$, öbür bütün basamakların sıklığı $0$'dır. Yasa $2$ basamağı için $c_2 = 0.1699$ verir. Bu bir çelişki değildir, çünkü @cor:gkm-frequencies hemen hemen her $x$ hakkında konuşur. $\sqrt 2 - 1$ sayısı, onun dışarıda bıraktığı sıfır ölçülü kümeye aittir.
:::

::: solution exr:gkm-interval-111
$p_1, p_2, p_3$ payları $1, 1, 2$, paydalar $1, 2, 3$'tür. @prop:gkm-cylinder gereğince uçlar $\frac23$ ve $\frac{2 + 1}{3 + 2} = \frac35$'tir. Mertebe tek sayıdır, dolayısıyla $\frac23$ sağ uçtur ve $a_3 = 1$ olduğundan aralığa ait değildir. Demek ki $I(1, 1, 1) = (\frac35, \frac23)$'tür.

Uzunluk $\frac{1}{3 \cdot 5} = \frac{1}{15}$'tir. Gauss ölçüsü $\log_2 \frac{5/3}{8/5} = \log_2 \frac{25}{24} = 0.0589$'dur.

$[0, \frac12]$'nin Gauss ölçüsü $\log_2 \frac32 = 0.5850$'dir ve $\frac12$ uzunluğundan büyüktür: yoğunluk $0$'ın yakınında daha büyüktür.
:::

::: solution exr:gkm-ten
$a_1(x) \ge 10$, ancak ve ancak $0 < x \le \frac{1}{10}$ ise olur. @cor:bkh-time-space ve @thm:gkm-ergodic gereğince en az $10$ olan basamakların oranı, hemen hemen her $x$ için $\mu((0, \frac{1}{10}]) = \log_2 \frac{11}{10} = 0.1375$'e yakınsar. Bu kümenin uzunluğu yalnızca $0.1$'dir. Gauss ölçüsünün $0$'ın yakınındaki ağırlığı daha çoktur, dolayısıyla büyük basamaklar uzunlukların düşündürdüğünden daha sıktır.
:::

::: solution exr:gkm-pair
@cor:gkm-frequencies gereğince sıklık $\mu(I(1, 1))$'dir. @ex:gkm-interval gereğince $I(1, 1) = (\frac12, \frac23)$'tür. Demek ki sıklık $\log_2 \frac{5/3}{3/2} = \log_2 \frac{10}{9} = 0.1520$'dir.

Yerlerin $c_1 = 0.4150$ oranındaki bir kısmında $1$ basamağı vardır. Bu yerler arasında, bir sonraki yerinde $1$ olanların oranı $\frac{0.1520}{0.4150} = 0.3662$'dir. Bu, $0.4150$'den küçüktür. Demek ki bir $1$'den sonra bir $1$'in gelme olasılığı daha azdır.
:::

::: solution exr:gkm-arithmetic
$K$ pozitif bir tam sayı olsun. $f_K = \min(a_1, K)$ fonksiyonu sınırlıdır, dolayısıyla integrallenebilirdir. @cor:bkh-time-space ve @thm:gkm-ergodic gereğince öyle bir sıfır ölçülü $Z_K$ kümesi vardır ki $x \notin Z_K$ için $f_K$'nin yörünge boyunca ortalamaları şu değere yakınsar:
$$ \int f_K \, d\mu \ge \sum_{k = 1}^K k \, c_k \ge \sum_{k=1}^K \frac{1}{k + 2} . $$
Son adım, $0 \le u \le 1$ için $\log_2(1 + u) \ge u$ olmasını kullanır. Logaritma içbükey olduğundan ve iki taraf $0$'da ve $1$'de aynı olduğundan bu geçerlidir.

$x$, sıfır ölçülü bir küme olan bütün $Z_K$'lerin birleşiminin dışında olsun. $a_j \ge \min(a_j, K)$ olduğundan her $K$ için
$$ \liminf_{n \to \infty} \frac1n (a_1 + \dots + a_n) \ge \sum_{k=1}^K \frac{1}{k + 2} $$
olur. $K \to \infty$ iken sağ taraf $\infty$'a ıraksar.
:::

::: solution exr:gkm-harmonic
Harmonik ortalamanın tersi $\frac1n \sum_{j \le n} \frac{1}{a_j}$'dir. Bu, $f(x) = \frac{1}{a_1(x)}$'in yörünge boyunca ortalamasıdır. $0 < f \le 1$'dir, dolayısıyla $f$ integrallenebilirdir. @cor:bkh-time-space ve @thm:gkm-ergodic gereğince ortalamalar hemen hemen her $x$ için şu değere yakınsar:
$$ \frac1H = \int f \, d\mu = \sum_{k=1}^\infty \frac{c_k}{k} = \sum_{k=1}^\infty \frac1k \log_2 \Big( 1 + \frac{1}{k(k + 2)} \Big) . $$
Toplam $0.5729$'dur ve $H = 1.7454$'tür.
:::

::: solution exr:gkm-error-rate
@eq:gkm-error ve $q_n \le q_{n+1}$ gereğince
$$ \frac{1}{2 q_{n+1}^2} \le \frac{1}{q_n (q_n + q_{n+1})} < \Big\lvert x - \frac{p_n}{q_n} \Big\rvert < \frac{1}{q_n q_{n+1}} \le \frac{1}{q_n^2} . $$
Demek ki $\frac1n \log \lvert x - \frac{p_n}{q_n} \rvert$, $-\frac{\log 2}{n} - \frac2n \log q_{n+1}$ ile $-\frac2n \log q_n$ arasındadır. @thm:gkm-levy gereğince hemen hemen her $x$ için hem $\frac1n \log q_n$ hem de $\frac1n \log q_{n+1} = \frac{n+1}{n} \cdot \frac{1}{n+1} \log q_{n+1}$, $\frac{\pi^2}{12 \log 2}$'ye yakınsar. Demek ki her iki sınır da $-\frac{\pi^2}{6 \log 2}$'ye yakınsar.
:::

::: solution exr:gkm-pair-law
$(x, y)$'nin dağılımı $\widehat\mu$ olsun. @prop:gkm-extension gereğince $x$'in dağılımı $\mu$'dür ve her $n$ için $\widehat{G}^n(x, y) = (G^n x, y_n)$ noktasının dağılımı $\widehat\mu$'dür. Demek ki $f(G^n x, y_n)$'nin ortalaması her $n$ için $\int f \, d\widehat\mu$'dür.

$n \ge 1$ olsun. @eq:gkm-extension gereğince $y_n = [0; a_n, \dots, a_2, a_1 + y]$'dir. $y$ yerine $0$ ile başlarsak, @eq:gkm-reverse gereğince $\frac{q_{n-1}}{q_n} = [0; a_n, \dots, a_1]$ elde ederiz. İki sayı da, $w = (a_n, \dots, a_1)$ kelimesi için $\psi_w$'nin $[0, 1]$ üzerindeki değerleridir. Demek ki ikisi de uçları $I(w)$'nin uçları olan kapalı aralıktadır; @eq:gkm-length ve @prop:gkm-convergents gereğince bunun uzunluğu en çok $F_{n+1}^{-2}$'dir.

$f$ fonksiyonu $[0, 1]^2$ üzerinde düzgün süreklidir. Demek ki $\lvert f(u, v) - f(u, v') \rvert$'nin $\lvert v - v' \rvert \le F_{n+1}^{-2}$ üzerinden $\varepsilon_n$ maksimumu $0$'a yakınsar. $f \big( G^n x, \frac{q_{n-1}}{q_n} \big)$'nin ortalaması $\int f \, d\widehat\mu$'den en çok $\varepsilon_n$ farklıdır ve bu, iddiayı ispatlar.

Yalnızca ikinci koordinata bağlı olan bir $f$ alın. $\widehat\mu$'nün yoğunluğu simetriktir, dolayısıyla $\frac{q_{n-1}}{q_n}$'nin limit dağılımı da $\mu$'dür.
:::

::: solution exr:gkm-quadratic
*Yinelenen basamaklar.* Bir $r \ge 1$ ile bütün $n > s$ için $a_{n+r} = a_n$ olsun. O zaman $y = G^s x$ ile $G^r y$'nin basamakları aynıdır, dolayısıyla @prop:gkm-expansion gereğince $G^r y = y$'dir. $p_r$, $q_r$, $a_{s+1}, \dots, a_{s+r}$ basamaklarına ait olsun. @prop:gkm-convergents önermesinin 2. maddesi $y = \frac{p_r + p_{r-1} y}{q_r + q_{r-1} y}$, yani şunu verir:
$$ q_{r-1} y^2 + (q_r - p_{r-1}) y - p_r = 0 . $$
Burada $p_r \ge 1$'dir, dolayısıyla $y$'ye göre bu polinom $0$ değildir.

$x$ sayısı, ilk $s$ basamağın $w$ kelimesi için $\psi_w(y)$'dir. $\psi_w$'nin matrisinin elemanları tam sayı, determinantı $\pm 1$'dir. Demek ki $\alpha, \beta, \gamma, \delta$ tam sayılarıyla $y = \frac{\alpha x + \beta}{\gamma x + \delta}$'dır. Bunu denklemde yerine koyun ve $(\gamma x + \delta)^2$ ile çarpın. Sonuç, $A$, $B$, $C$ tam sayılarıyla $A x^2 + B x + C = 0$'dır. Bunların en az biri $0$'dan farklıdır: yoksa $y$'nin denkleminin sonsuz çoklukta çözümü olurdu. $A$, $0$ olsaydı $x$ rasyonel olurdu. Demek ki $A \ne 0$'dır ve $x$ bir karesel irrasyoneldir.

*Karesel irrasyoneller.* Tam sayılarla ve $A \ne 0$ ile $A x^2 + B x + C = 0$ olsun. $f(s, t) = A s^2 + B s t + C t^2$ ve $y_n = G^n x$ deyin. @prop:gkm-convergents önermesinin 2. maddesi gereğince $x$, $p_n + p_{n-1} y_n$'nin $q_n + q_{n-1} y_n$'ye oranıdır. Demek ki $f$ bu ikilide $0$'dır ve bu, bir $B_n$ tam sayısıyla
$$ A_n y_n^2 + B_n y_n + C_n = 0 , \qquad A_n = f(p_{n-1}, q_{n-1}) , \quad C_n = f(p_n, q_n) , $$
demektir. @eq:gkm-matrix içindeki matrisin determinantı $\pm 1$'dir, dolayısıyla diskriminant değişmez: $B_n^2 - 4 A_n C_n = B^2 - 4AC$. Bu sayı $0$ değildir, çünkü yoksa $x = -\frac{B}{2A}$ rasyonel olurdu. Demek ki $A_n$, $B_n$, $C_n$'nin en az biri $0$'dan farklıdır.

@eq:gkm-error gereğince $\lvert \varepsilon \rvert < 1$ ile $p_n = q_n x + \frac{\varepsilon}{q_n}$'dir. Demek ki
$$ C_n = q_n^2 (A x^2 + B x + C) + 2 A x \varepsilon + B \varepsilon + \frac{A \varepsilon^2}{q_n^2} , \qquad \lvert C_n \rvert \le 3 \lvert A \rvert + \lvert B \rvert . $$
$n \ge 1$ için $A_n = C_{n-1}$'dir, dolayısıyla $A_n$'nin sınırı da aynıdır. O zaman $B_n^2 = B^2 - 4AC + 4 A_n C_n$ de sınırlıdır. Demek ki yalnızca sonlu sayıda $(A_n, B_n, C_n)$ üçlüsü vardır. Her birinin en çok iki kökü vardır, dolayısıyla $y_n$'ler yalnızca sonlu sayıda değer alır. Demek ki bir $j \ge 1$ ve $l \ge 1$ için $G^j x = G^{j+l} x$ olur. Bu, bütün $n > j$ için $a_{n+l} = a_n$ demektir.
:::

::: solution exr:gkm-periodic
$B = b_1 b_2 \cdots b_r$ olsun ve periyot $s$ yerinden sonra başlasın. $n > s$ için ilk $n$ basamak $\lfloor \frac{n - s}{r} \rfloor$ tam periyot içerir. Öbür basamakların sayısı en çok $s + r$'dir ve hepsi sonlu bir kümeden gelir. Demek ki $\log(a_1 \cdots a_n) = \frac{n - s}{r} \log B + O(1)$'dir. $n$'ye bölün: geometrik ortalama, periyodun geometrik ortalaması olan $B^{1/r}$'ye yakınsar.

*$M$'den büyük.* $b > M$ olan bir tam sayı alın ve bütün basamaklar $b$ olsun. @exr:gkm-quadratic gereğince sayı bir karesel irrasyoneldir. Limit $b > M$'dir.

*$K_0$'a yakın.* $u$ tane $2$ basamağı ve $v$ tane $3$ basamağı olan bir periyot alın. Limitin logaritması, $t = \frac{v}{u + v}$ ile $\frac{u \log 2 + v \log 3}{u + v} = (1 - t) \log 2 + t \log 3$'tür. Burada $t$, $[0, 1]$'deki herhangi bir rasyonel sayı olabilir. $2 < K_0 < 3$ olduğundan $\log K_0$'ı veren gerçek bir $t_0 \in (0, 1)$ vardır. Üstel fonksiyon süreklidir. Demek ki $t_0$'a yeterince yakın rasyonel bir $t$, $K_0$'a en çok $10^{-6}$ uzaklıkta bir limit verir.
:::

::: solution exr:gkm-even
Çift sayı olan basamakların $x$ noktaları kümesi $\bigcup_j I(2j)$'dir, dolayısıyla @cor:bkh-time-space gereğince oran şu değere yakınsar:
$$ \sum_{j \ge 1} c_{2j} = \log_2 \prod_{j=1}^\infty \frac{(2j + 1)^2}{2j (2j + 2)} = \log_2 \prod_{j=1}^\infty \frac{(j + \frac12)^2}{j (j + 1)} . $$
$\Gamma(s + 1) = s \, \Gamma(s)$ gereğince ilk $N$ çarpanın çarpımı şudur:
$$ \frac{\Gamma(N + \frac32)^2}{\Gamma(\frac32)^2} \cdot \frac{1}{\Gamma(N + 1) \, \Gamma(N + 2)} . $$
$n = N + 1$ deyin. O zaman $\Gamma(N + 2) = n \, \Gamma(n)$'dir. Demek ki çarpım, $\Gamma(\frac32)^{-2}$ çarpı, $1$'e yakınsayan $\frac{\Gamma(n + 1/2)}{\Gamma(n)} n^{-1/2}$'nin karesidir. $\Gamma(\frac32) = \frac12 \Gamma(\frac12) = \frac{\sqrt \pi}{2}$ olduğundan (@ex:tech-gamma-half) sonsuz çarpım $\frac4\pi$'dir.

Çift sayı olan basamakların oranı $\log_2 \frac4\pi = 0.3485$'tir. Basamakların yaklaşık $\%65$'i tek sayıdır.
:::

::: solution exr:gkm-bounded
Bir tam sayı kadar kaydırma hiçbir şeyi değiştirmez, dolayısıyla $x \in X$ olsun. $\delta(q) = \min_p \lvert x - \frac pq \rvert$ deyin. Basamaklar tam sayıdır, dolayısıyla bir $n_0$'dan itibaren bütün $n$'ler için $a_n \le M$, sonsuz çoklukta $n$ için ise $a_n = M$'dir.

*Üst sınır.* $a_{n+1} = M$ olan her $n$ için @eq:gkm-error gereğince $q_n^2 \, \delta(q_n) < \frac1M$'dir. Böyle sonsuz çoklukta $q_n$ vardır ve $q_n \to \infty$'dur.

*Alt sınır.* $Q > q_{n_0}$ bir tam sayı olsun. $x$'in, paydası $Q$'dan küçük olan kesirlere uzaklığının bir $\delta > 0$ minimumu vardır. $\frac pq$, $q^2 \delta \ge 1$ olan bir kesir ve $\frac{p'}{q'}$ aynı sayının en sade biçimi olsun, dolayısıyla $q' \le q$'dur.

- $q' < Q$ ise $q^2 \lvert x - \frac pq \rvert \ge q^2 \delta \ge 1$'dir.
- $q' \ge Q$ ise ve kesir bir $\frac{p_n}{q_n}$ yakınsayanıysa $n > n_0$ ve $a_{n+1} \le M$'dir. Demek ki @eq:gkm-error gereğince $q^2 \lvert x - \frac pq \rvert \ge q_n^2 \lvert x - \frac{p_n}{q_n} \rvert \ge \frac{1}{M + 2}$'dir.
- $q' \ge Q$ ise ve kesir bir yakınsayan değilse @lem:gkm-legendre gereğince $q^2 \lvert x - \frac pq \rvert \ge \frac12$'dir.

$M \ge 1$ olduğundan $\frac{1}{M + 2} < \frac12$'dir. Demek ki bütün büyük $q$'lar için $q^2 \delta(q) \ge \frac{1}{M + 2}$ olur.

Bütün $n \ge 1$ için $a_n \le M$ ise son iki durum, $Q$ olmadan, bütün kesirleri kapsar. Demek ki $\frac{1}{(M + 2) q^2}$ sınırı hepsi için geçerlidir.
:::

::: solution exr:gkm-log
$b_1 = 1$ ve $n \ge 1$ için $b_{n+1} = n \log 4$ olsun. Bütün bu sayılar en az $1$'dir ve $\sum \frac{1}{b_n} = \infty$'dur. @thm:gkm-borel-bernstein gereğince hemen hemen her $x$ için $a_{n+1} \ge n \log 4$ sonsuz çoklukta $n$ için olur.

@thm:gkm-levy gereğince hemen hemen her $x$ için $\frac1n \log q_n \to 1.18657$'dir ve bu, $\log 4 = 1.386$'dan küçüktür. Demek ki bütün büyük $n$'ler için $\log q_n \le n \log 4$'tür. Her iki özelliği de taşıyan $n$'ler için @eq:gkm-error şunu verir:
$$ \Big\lvert x - \frac{p_n}{q_n} \Big\rvert < \frac{1}{a_{n+1} q_n^2} \le \frac{1}{n \log 4 \cdot q_n^2} \le \frac{1}{q_n^2 \log q_n} . $$
Bunlar sonsuz çoklukta farklı kesirdir.
:::

::: solution exr:gkm-monotone
$f$, $[0, 1]$ üzerinde azalmayan bir fonksiyon olsun. Sınırlıdır. $0 \le x < x' \le 1$ ve $u_k = f(\frac{1}{k + x})$ olsun. O zaman $f(\frac{1}{k + x'}) \le u_k$'dir, dolayısıyla $Pf(x') \le \sum_k \pi_k(x') \, u_k$'dir. $u_k$'ler $k$'ye göre artmaz. $u$ bunların limiti olsun. $s_k = \pi_1 + \dots + \pi_k \to 1$ ile kısmi toplama şunu verir:
$$ \sum_k \pi_k(x') \, u_k = u + \sum_k s_k(x') (u_k - u_{k+1}) \le u + \sum_k s_k(x) (u_k - u_{k+1}) = Pf(x) . $$
$u_k - u_{k+1} \ge 0$ olduğundan ve $s_k = \frac{k}{k + 1 + x}$, $x$'e göre azaldığından (@eq:gkm-weights) eşitsizlik geçerlidir. Demek ki $Pf$ artmaz. $f$ yerine $-f$ ile, $f$ artmıyorsa $Pf$'nin azalmadığını görürüz.

$m$'nin $\mu$'ye göre yoğunluğu $f_0(x) = (1 + x) \log 2$'dir ve bu artar. Demek ki $f_n = P^n f_0$, $n$ çift sayıysa azalmaz, $n$ tek sayıysa artmaz. @thm:gkm-kuzmin ispatı gereğince
$$ D_n(t) = m \{ G^n x < t \} - \log_2(1 + t) = \int_0^t (f_n - 1) \, d\mu , \qquad D_n(0) = D_n(1) = 0 . $$
$n$ çift sayı olsun. O zaman $f_n - 1$ azalmaz. Demek ki bir noktaya kadar en çok $0$, ondan sonra en az $0$'dır. Demek ki $D_n$ önce artmaz, sonra azalmaz. İki uç değer de $0$'dır, dolayısıyla $D_n \le 0$'dır. $n$ tek sayıysa işaretler terstir ve $D_n \ge 0$'dır. Demek ki $D_n(t)$'nin işareti $(-1)^{n+1}$ ya da değeri $0$'dır.
:::

::: solution exr:gkm-largest
*Aralarında boşluk olan basamaklar.* $I = I(w)$'nin mertebesi $r$ olsun. @cor:gkm-mixing ispatı gereğince, $I$'ya kısıtlanan ve $\mu(I)$'ya bölünen $\mu$'nün $G^r$ altındaki görüntüsünün $\mu$'ye göre bir $f$ yoğunluğu vardır. Oradaki formül ve @eq:gkm-derivative gereğince bu, bir sabit çarpı şudur:
$$ \frac{1 + t}{(1 + \psi_w(t)) (q_r + q_{r-1} t)^2} = \frac{1 + t}{\big( (q_r + p_r) + (q_{r-1} + p_{r-1}) t \big) (q_r + q_{r-1} t)} . $$
$\log f$'nin türevi, $\frac{1}{1 + t}$ eksi iki terimdir. $q_{r-1} \le q_r$ ve $q_{r-1} + p_{r-1} \le q_r + p_r$ olduğundan bu iki terimin her biri $0$ ile $1$ arasındadır. Demek ki $\lvert (\log f)' \rvert \le 2$'dir. $f$'nin integrali $1$'dir, dolayısıyla bir noktada $f = 1$ olur. Bu, $f \le e^2$ ve $\lvert f' \rvert \le 2 e^2 < 15$ verir. @thm:gkm-kuzmin gereğince her $g \ge 0$ ve her $B$ Borel kümesi için, $A = I$ iken
$$ \lvert \mu(A \cap G^{-(r + g)}B) - \mu(A) \mu(B) \rvert \le 15 \, \theta^g \mu(A) \mu(B) \qquad (*) $$
olur. Böyle eşitsizlikleri toplarız. Demek ki $(*)$, mertebesi $r$ olan aralıkların bir birleşimi olan her $A$ için geçerlidir.

*Olaylar.* $s > 0$'ı sabit tutun ve $N = \lfloor \frac{s n}{\log 2} \rfloor + 1$ olsun. $A_j = \{ a_j \ge N \}$ ve $p = \mu(A_j) = \log_2(1 + \frac1N)$ olsun. O zaman $n p \to \frac1s$'dir. $j \le n$ olan hiçbir $A_j$'nin gerçekleşmediği $V = \{ L_n < N \}$'nin ölçüsünün limitine ihtiyacımız var. $g = 0$ ile $(*)$ gereğince $i < j$ için $\mu(A_i \cap A_j) \le 16 p^2$'dir.

*Bloklar.* $k$'yi sabit tutun ve $l = \lfloor \frac nk \rfloor$ ile $g = \lfloor \sqrt n \rfloor$ olsun. $i = 1, \dots, k$ için $V_i$, $(i - 1) l < j \le i l - g$ için hiçbir $A_j$'nin gerçekleşmediği olay olsun. $V_1 \cap \dots \cap V_i$ kümesi, rasyonel noktalar farkıyla, mertebesi $i l - g$ olan aralıkların bir birleşimidir ve $V_{i+1} = G^{-i l} V_1$'dir. Demek ki $(*)$'ı $k - 1$ adımda kullanır ve şunu elde ederiz:
$$ \lvert \mu(V_1 \cap \dots \cap V_k) - \mu(V_1)^k \rvert \le 15 k \, \theta^g \to 0 \qquad (n \to \infty) . $$
Blokların dışında en çok $k g + k$ yer vardır ve $(k g + k) p \to 0$'dır. Demek ki $\mu(V) - \mu(V_1)^k \to 0$ olur.

*Tek bir blok.* İlk bloktaki $A_j$'lerden en az birinin gerçekleşme olasılığı en çok $l p$'dir. En az $(l - g) p - \sum_{i < j \le l} \mu(A_i \cap A_j) \ge (l - g) p - 8 l^2 p^2$'dir. $l p \to \frac{1}{k s}$ ve $g p \to 0$ olduğundan $\mu(V_1)$'in bütün limit noktaları $1 - \frac{1}{k s}$ ile $1 - \frac{1}{k s} + \frac{8}{k^2 s^2}$ arasındadır. Demek ki $k > \frac1s$ için $\mu(V)$'nin bütün limit noktaları şu ikisinin arasındadır:
$$ \Big( 1 - \frac{1}{k s} \Big)^k \qquad \text{ve} \qquad \Big( 1 - \frac{1}{k s} + \frac{8}{k^2 s^2} \Big)^k . $$
Bu, böyle her $k$ için geçerlidir. $k \to \infty$ iken her iki sınır da $e^{-1/s}$'ye yakınsar. Demek ki $\mu(V) \to e^{-1/s}$'dir. Son olarak, $L_n$ bir tam sayı olduğundan $L_n \le \frac{s n}{\log 2}$, $L_n < N$ ile aynı şeyi söyler.
:::

::: solution exr:gkm-nearest
$h(x) = \frac{1}{\varphi + x} + \frac{1}{\varphi^2 - x}$ olsun. $\lvert T'(x) \rvert = x^{-2}$ olduğundan, @prop:mps-transfer gereğince, hemen hemen her $y$ için $x^2 h(x)$'in $y$'nin $x$ ters görüntüleri üzerinden toplamının $h(y)$ olduğunu göstermemiz gerekir.

*Ters görüntüler.* $0 < y < \frac12$ olsun. $Tx = y$, ancak ve ancak bir $k$ tam sayısı için $\frac1x = k + y$ ya da $\frac1x = k - y$ ise olur. $x \le \frac12$ olduğundan $\frac1x \ge 2$ olmalıdır. Demek ki birinci durumda $k \ge 2$, ikincisinde $k \ge 3$'tür.

*Tek bir terim.* $x = \frac1s$ olsun. $\varphi^2 = \varphi + 1$ ile
$$ \frac{1}{s^2} \cdot \frac{1}{\varphi + \frac1s} = \frac{1}{s (\varphi s + 1)} = \frac1s - \frac{1}{s + \varphi^{-1}} , \qquad \frac{1}{s^2} \cdot \frac{1}{\varphi^2 - \frac1s} = \frac{1}{s (\varphi^2 s - 1)} = \frac{1}{s - \varphi^{-2}} - \frac1s . $$
$u(s) = \frac{1}{s - \varphi^{-2}}$ deyin. $\varphi^{-1} + \varphi^{-2} = 1$'dir. Demek ki iki terimin toplamı $\frac{1}{s - \varphi^{-2}} - \frac{1}{s + \varphi^{-1}} = u(s) - u(s + 1)$'dir.

*Toplam.* Her iki seri de teleskopiktir ve $u(s) \to 0$'dır. $\varphi^{-2} = 2 - \varphi$ olduğundan şunu verirler:
$$ u(2 + y) + u(3 - y) = \frac{1}{\varphi + y} + \frac{1}{1 + \varphi - y} = h(y) . $$
Demek ki yoğunluk değişmezdir.

*Sabit.* $h$'nin $[0, \frac12]$ üzerindeki integrali $\log \frac{\varphi + 1/2}{\varphi} + \log \frac{\varphi^2}{\varphi^2 - 1/2}$'dir. $\varphi^2 - \frac12 = \varphi + \frac12$ olduğundan bu $\log \varphi$'dir. Demek ki alıştırmadaki yoğunluk bir olasılık ölçüsüne aittir.
:::

::: solution exr:gkm-cube-root
Ondalık basamakları `examples/N16/gauss/gauss.go` içindeki `CubeRootFraction` fonksiyonu bulur. $2 \cdot 10^{3n}$'nin küpkökünün tam kısmı, $1$ ve ardından $\sqrt[3]{2}$'nin ilk $n$ ondalık basamağıdır. $1$'i atın ve geri kalanı $d = 10^n$ ile `Digits` fonksiyonuna verin. $n = 10^4$ için sonucun ilk $1$'den sonra $9782$ basamağı vardır. Demek ki bir ondalık basamak $0.9782$ basamak belirler, Lochs sayısı ise $0.9703$'tür.

| $k$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| oran | 0.4173 | 0.1676 | 0.0951 | 0.0636 | 0.0420 |
| $c_k$ | 0.4150 | 0.1699 | 0.0931 | 0.0589 | 0.0406 |

Geometrik ortalama $2.6534$'tür; buna karşılık $K_0 = 2.6855$'tir. $\frac1n \log q_n$'nin değeri $1.1767$'dir; buna karşılık limit değeri $1.1866$'dır. En büyük basamak, $1990$ numaralı yerdeki $12\,737$'dir. Bütün değerler limitlerin yakınındadır. Bu basamaklar için istatistikler rastgele bir sayıdan hiçbir fark göstermez. Bu, limitler hakkında hiçbir şey ispatlamaz.
:::

::: solution exr:gkm-lean
```lean
import Mathlib.Tactic

/-- `num a n` is `p (n - 1)`: it starts with `p (-1) = 1` and `p 0 = 0`. -/
def num (a : ℕ → ℤ) : ℕ → ℤ
  | 0 => 1
  | 1 => 0
  | n + 2 => a (n + 1) * num a (n + 1) + num a n

/-- `den a n` is `q (n - 1)`: it starts with `q (-1) = 0` and `q 0 = 1`. -/
def den (a : ℕ → ℤ) : ℕ → ℤ
  | 0 => 0
  | 1 => 1
  | n + 2 => a (n + 1) * den a (n + 1) + den a n

theorem num_den_det (a : ℕ → ℤ) (n : ℕ) :
    num a n * den a (n + 1) - num a (n + 1) * den a n = (-1) ^ n := by
  induction n with
  | zero => simp [num, den]
  | succ n ih =>
    rw [pow_succ, ← ih]
    simp only [num, den]
    ring
```

Lean $0$'dan sayar, dolayısıyla `num a n` $p_{n-1}$, `den a n` ise $q_{n-1}$'dir. Her tanımın ilk iki satırı $n = -1$ ve $n = 0$ için değerlerdir, üçüncü satır @eq:gkm-recurrence bağıntısıdır. İspat bir tümevarımdır. Başlangıç $1 \cdot 1 - 0 \cdot 0 = 1$'dir. Adımda indirgeme bağıntısı, $a_{n+1}$'li terimler birbirini götürdüğünden, $p_n q_{n+1} - p_{n+1} q_n = p_n q_{n-1} - p_{n-1} q_n$ verir. Bunu `ring` taktiği yapar. Bu özdeşlik için basamakların pozitif olması gerekmez.

Kod Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
