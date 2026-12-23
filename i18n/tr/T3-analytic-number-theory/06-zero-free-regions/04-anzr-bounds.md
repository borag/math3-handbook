---
title: "Bölgede sınırlar"
source: content/T3-analytic-number-theory/06-zero-free-regions/04-anzr-bounds.md
source_hash: "208eb38e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sıfırsız bir bölge, ancak içinde $\frac{\zeta'}{\zeta}$ ve $\frac1\zeta$ için sınırlarla birlikte işe yarar. Bölüm 7, $\frac{\zeta'}{\zeta}$'yı bu bölgedeki bir doğru boyunca integre eder. $\sigma = 1$ doğrusu üzerinde büyüklükler küçüktür. Tabloda, adımı $0.02$ olan bir ızgara üzerinde $2 \le t \le T$ için en büyük değerler vardır.

| $T$ | $10$ | $100$ | $1000$ |
|---|---|---|---|
| $\lvert \frac{\zeta'}{\zeta}(1 + it) \rvert$ | $0.471$ | $1.626$ | $1.889$ |
| $\lvert \zeta(1 + it) \rvert^{-1}$ | $1.568$ | $3.067$ | $3.205$ |
| $\log(T + 2)$ | $2.485$ | $4.625$ | $6.910$ |

Sayılar $\log T$'nin altında kalır. $\log|t|$ mertebesini ispatlıyoruz, doğrunun biraz solunda da. Bunun için bölgenin kenarına giden yolun yalnızca yarısına kadar ineriz, çünkü $\frac{\zeta'}{\zeta}$ bir sıfırın yakınında sınırsızdır.

::: proposition prop:anzr-bounds (Klasik bölgede sınırlar)
$0 < c \le \frac1{16}$, @thm:anzr-zeta teoreminin geçerli olduğu bir sabit olsun. $|t| \ge 2$ ve $\sigma \ge 1 - \frac{c}{2 \log(|t| + 2)}$ için
$$ \frac{\zeta'}{\zeta}(s) = O(\log|t|) , \qquad \frac{1}{\zeta(s)} = O(\log|t|) . $$ {#eq:anzr-bounds}
Sabitler yalnızca $c$'ye bağlıdır.
:::

::: proof
Fikir, $s$'yi aynı yükseklikteki ve $\sigma = 1$'in sağındaki bir $s'$ noktasıyla karşılaştırmaktır. Orada sınırları Euler çarpımı verir. $\ell = \log(|t| + 2)$, $\eta = \frac c\ell$ ve $s' = 1 + \eta + it$ olsun. $\ell \ge \log 4$ olduğundan $\eta < \frac{1}{16}$'dır.

*$s'$'nün sağında.* $\sigma \ge 1 + \eta$ olsun. @eq:anzr-pole gereğince $\sigma \le 2$ için $\big| \frac{\zeta'}{\zeta}(s) \big| \le -\frac{\zeta'}{\zeta}(\sigma) \le \frac1\eta$'dır ve daha büyük $\sigma$ için $2$'deki değer bir sınırdır. Ayrıca $\frac{1}{|\zeta(s)|} \le \zeta(\sigma) \le 1 + \frac1\eta$'dır. İkisi de $O(\ell)$'dir.

*Yakın sıfırlar.* Şimdi $1 - \frac\eta2 \le \sigma \le 1 + \eta$ olsun. @lem:anzr-local lemmasını @eq:anzr-center seçimiyle kullanın. Disk kutuptan uzak durur, çünkü yüksekliklerinin mutlak değeri en az $\frac32$'dir. @cor:anzf-polynomial-growth gereğince $M = O(\ell)$'dir. $\rho$, $|\rho - s_0| \le \frac14$ olan bir sıfır olsun. Yüksekliğinin mutlak değeri en çok $|t| + \frac14$'tür ve $\log(|t| + \frac94) < \frac{\ell}{0.9}$'dur. Demek ki @thm:anzr-zeta gereğince $\beta \le 1 - 0.9 \eta$'dır. Bu $\sigma - \beta \ge 0.4 \eta$ verir; öte yandan $|s' - s| \le 1.5 \eta$'dır. Buradan $|s' - \rho| \le |s - \rho| + 1.5 \eta \le 5 |s - \rho|$ ve
$$ \Big| \frac{1}{s - \rho} - \frac{1}{s' - \rho} \Big| = \frac{|s' - s|}{|s - \rho| |s' - \rho|} \le \frac{7.5 \, \eta}{|s' - \rho|^2} \le 7.5 \operatorname{Re} \frac{1}{s' - \rho} , $$ {#eq:anzr-compare}
çünkü $s' - \rho$'nun gerçek kısmı en az $\eta$'dır.

*Logaritmik türev.* $s'$'deki yerel formül sağdaki terimlerin toplamını sınırlar: $\sum_\rho \operatorname{Re} \frac{1}{s' - \rho} \le \big| \frac{\zeta'}{\zeta}(s') \big| + 32M = O(\ell)$. $s$ ve $s'$'deki yerel formülleri birbirinden çıkarın ve @eq:anzr-compare eşitsizliğini kullanın:
$$ \Big| \frac{\zeta'}{\zeta}(s) \Big| \le \Big| \frac{\zeta'}{\zeta}(s') \Big| + 7.5 \sum_\rho \operatorname{Re} \frac{1}{s' - \rho} + 64 M = O(\ell) . $$

*Çarpmaya göre ters.* $s$'den $s'$'ye giden doğru parçası bölgededir ve uzunluğu en çok $1.5 \eta$'dır. Demek ki
$$ \log \frac{1}{|\zeta(s)|} = \log \frac{1}{|\zeta(s')|} + \int_\sigma^{1 + \eta} \operatorname{Re} \frac{\zeta'}{\zeta}(x + it) \, dx \le \log \Big( 1 + \frac1\eta \Big) + 1.5 \, \eta \cdot O(\ell) . $$
Son terim $O(1)$'dir ve $\frac{1}{|\zeta(s)|} = O(\ell)$'dir. Son olarak $|t| \ge 2$ için $\ell \le 2 \log|t|$'dir.
:::

$|t| \ge 2$ koşulunun nedeni $1$'deki kutuptur. $|t| \le 2$ için $\frac{\zeta'}{\zeta}(s) + \frac{1}{s - 1}$ ve $\frac{1}{\zeta(s)}$ fonksiyonları aynı bölgede sınırlıdır: $\sigma \le 3$ olan kompakt parça üzerinde süreklidirler, onun sağında da Dirichlet serileri sınır verir. Aynı yolla $\log \zeta(s) = O(\log\log(|t| + 2))$'dir (@exr:anzr-log-zeta).

::: check chk:anzr-bounds
1. Bölgenin $\sigma = 1 - \eta$ kenarına gidersek ispat nerede bozulur?
2. $\frac{\zeta'}{\zeta}$, $\log|t|$ kadar büyük olabildiği hâlde $[\sigma, 1 + \eta]$ üzerindeki integral neden sınırlıdır?
:::
