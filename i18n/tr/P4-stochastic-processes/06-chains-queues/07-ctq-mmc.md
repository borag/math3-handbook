---
title: "Birçok sunucu"
source: content/P4-stochastic-processes/06-chains-queues/07-ctq-mmc.md
source_hash: "29d2b5d0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Müşteriler, hızı $\lambda$ olan bir Poisson süreci olarak gelir ve $c$ sunucu paralel çalışır. Hizmet süreleri bağımsızdır ve dağılımları $\operatorname{Exp}(\mu)$'dür. Müşteriler tek bir sırada bekler ve varış sırasına göre hizmet alır. Sistemdeki müşterilerin $X_t$ sayısına **M/M/c kuyruğu** (M/M/c queue) denir. P3'teki tek sunucuda olduğu gibi, belleksizlik özelliği onu $\{0, 1, 2, \ldots\}$ üzerinde bir [[birth-death-chain|doğum-ölüm zinciri]] yapar; hızları şunlardır:
$$ \lambda_k = \lambda \ (k \ge 0), \qquad \mu_k = \mu \min(k, c) \ (k \ge 1) . $$ {#eq:ctq-mmc-rates}
$c = \infty$ iken her müşteri için bir sunucu vardır ve bütün $k$'ler için $\mu_k = k \mu$'dür. $a = \lambda / \mu$ sayısı sunulan yüktür, yani tek bir hizmet süresi boyunca gelen müşterilerin ortalama sayısıdır. $c < \infty$ için bir sunucunun yükü $\rho = a / c$'dir.

## Durağan dağılımlar {#sec:ctq-mmc-law}

::: proposition prop:ctq-mmc (M/M/c kuyruğunun durağan dağılımı) {lean="none: this library has only the algebra of the balance equations, not the recurrence"}
Hızları @eq:ctq-mmc-rates ile verilen zincir patlamaz.

1. $c < \infty$ olsun. $\rho < 1$ ise zincir pozitif kalıcıdır ve durağan dağılımı şudur:
$$ \pi(k) = \pi(0) \frac{a^k}{k!} \ (k \le c), \qquad \pi(k) = \pi(c) \, \rho^{k - c} \ (k \ge c) , $$ {#eq:ctq-mmc-law}
burada $1/\pi(0) = \sum_{k=0}^{c-1} a^k/k! + \frac{a^c}{c! \, (1 - \rho)}$'dır. $\rho \ge 1$ ise zincir pozitif kalıcı değildir.
2. $c = \infty$ olsun. Her $a > 0$ için zincir pozitif kalıcıdır ve durağan dağılımı $\operatorname{Poisson}(a)$'dır.
:::

::: proof
$n$ sıçramadan sonra durum en çok $Y_0 + n$'dir, dolayısıyla $q(Y_n) \le \lambda + \mu (Y_0 + n)$ ve $R = \sum_n 1/q(Y_n) = \infty$'dur. @thm:ctq-explosion gereğince patlama yoktur. Zincir indirgenemezdir, dolayısıyla @thm:ctq-invariant gereğince ancak ve ancak $\pi Q = 0$ olan bir dağılım varsa pozitif kalıcıdır. @prop:mkv-birth-death-stationary gereğince böyle bir dağılım için $\pi(k) = \pi(0) \prod_{j=1}^{k} \lambda / \mu_j$'dir ve bu dağılım ancak ve ancak bu çarpımların toplamı sonluysa vardır.

$k \le c$ için çarpım $a^k / k!$'dir. $c < \infty$ için sonraki her çarpan $\lambda / (c \mu) = \rho$'dur, dolayısıyla $k = c$'den itibaren toplam $\frac{a^c}{c!} \sum_{i \ge 0} \rho^i$'dir. Bu toplam ancak ve ancak $\rho < 1$ ise sonludur ve o zaman $\frac{a^c}{c! (1 - \rho)}$'dır. $c = \infty$ için bütün $a^k/k!$'lerin toplamı $e^a$'dır, dolayısıyla $\pi(k) = e^{-a} a^k / k!$'dir.
:::

Destek hattı için $a = 2$, $c = 3$ ve $\rho = \frac23$'tür. Dolayısıyla $1/\pi(0) = 1 + 2 + 2 + \frac{8}{6} \cdot 3 = 9$ ve $\pi = \frac19 (1, 2, 2, \frac43, \frac89, \ldots)$'dir (@fig:ctq-mmc). $c = 1$ için önerme, @thm:mkv-mm1 teoreminin geometrik dağılımını verir.

::: figure fig:ctq-mmc {fig=p4-ctq-mmc width=1.0 panels=3}
Üç yük için M/M/3 kuyruğunun durağan dağılımı: (a) $\rho = 0.5$, (b) $\rho = \frac23$, destek hattı, (c) $\rho = 0.9$. Daha koyu sütunlar üç sunucunun da meşgul olduğu durumlardır; toplam olasılıkları da verilmiştir.
:::

## Bekleme olasılığı {#sec:ctq-erlang}

Bir müşteri, geldiği anda $c$ sunucunun hepsi meşgulse bekler (@fig:ctq-erlang).

::: proposition prop:ctq-erlang-c (Bekleme için Erlang formülü) {lean="none: this library has only part 3"}
$c < \infty$ ve $\rho = a / c < 1$ olsun. Şunu tanımlayın:
$$ C(c, a) = \sum_{k \ge c} \pi(k) = \frac{a^c}{c! \, (1 - \rho)} \, \pi(0) . $$ {#eq:ctq-erlang-c}

1. Her başlangıç dağılımından, bütün sunucuları meşgul bulan müşterilerin oranı hemen hemen kesin olarak $C(c, a)$'ya yakınsar.
2. Bir müşteri, sistemdeki sayının dağılımı $\pi$ iken gelirse, bu müşterinin $W$ bekleme süresi için $s \ge 0$ olduğunda $\mathbb{P}(W > s) = C(c, a) \, e^{-(c \mu - \lambda) s}$'dir. Dolayısıyla $\mathbb{E}[W] = C(c, a) / (c \mu - \lambda)$'dır.
3. $B_0 = 1$ ve $k \ge 1$ için $B_k = a B_{k-1} / (k + a B_{k-1})$ olsun. O zaman $C(c, a) = B_c / (1 - \rho (1 - B_c))$'dir.
:::

::: proof
@eq:ctq-erlang-c içindeki iki biçim, @eq:ctq-mmc-law gereğince uyuşur.

(1) Bütün sunucuları meşgul bulan müşteriler, $k \ge c$ olan $k \to k + 1$ sıçramalarıdır. @thm:ctq-ergodic gereğince bunlar $\lambda \sum_{k \ge c} \pi(k) = \lambda \, C(c, a)$ hızıyla gelir, bütün müşteriler ise $\lambda$ hızıyla gelir.

(2) Müşteri sistemde başka $k \ge c$ kişi bulsun. Bütün sunucular meşgulken hizmetler toplam $c \mu$ hızıyla biter ve aralarındaki boşluklar bağımsızdır, dağılımları $\operatorname{Exp}(c \mu)$'dür. Müşteri $k - c + 1$ hizmet bitene kadar bekler. Demek ki $W > s$, hızı $c \mu$ olan bir Poisson sürecinin $[0, s]$'de en çok $k - c$ noktasının olması demektir. $\pi(k) = C(c, a) (1 - \rho) \rho^{k - c}$ ve $i = k - c$ ile
$$ \mathbb{P}(W > s) = C(c, a) (1 - \rho) \sum_{i=0}^{\infty} \rho^i \sum_{j=0}^{i} e^{-c \mu s} \frac{(c \mu s)^j}{j!} = C(c, a) \sum_{j=0}^{\infty} e^{-c \mu s} \frac{(\rho c \mu s)^j}{j!} , $$
burada önce $i \ge j$ üzerinden topladık. Bu, $C(c, a) e^{-c \mu (1 - \rho) s}$'dir ve $c \mu (1 - \rho) = c \mu - \lambda$'dır. Ortalama için $s$ üzerinden integral alın.

(3) $G_k = \sum_{j \le k} a^j / j!$ ve $b_k = (a^k / k!) / G_k$ olsun. O zaman $b_0 = 1$ ve $1/b_k = 1 + G_{k-1} \, k! / a^k = 1 + k / (a \, b_{k-1})$'dir. Bu, $B_k$'nin indirgeme bağıntısıdır, dolayısıyla $B_k = b_k$'dir. @prop:ctq-mmc gereğince
$$ \frac{1}{C(c, a)} = 1 + (1 - \rho) \frac{G_{c-1}}{a^c / c!} = 1 + (1 - \rho) \Big( \frac{1}{B_c} - 1 \Big) , $$
ve bu, iddianın kendisidir.
:::

İndirgeme bağıntısında $B_k$, $(0, 1]$'de kalır. @eq:ctq-erlang-c içindeki kuvvetler ve faktöriyeller birkaç yüz sunucuda taşardı.

::: algorithm alg:ctq-erlang (Erlang formülü ve temsilcilerin sayısı)
```go file=examples/P4/queues/queues.go region=erlang
// ErlangC is the probability of waiting with c agents and the offered load a < c.
func ErlangC(c int, a float64) float64 {
    b := 1.0
    for k := 1; k <= c; k++ {
        b = a * b / (float64(k) + a*b)
    }
    rho := a / float64(c)
    return b / (1 - rho*(1-b))
}

// Agents is the smallest number of agents for which a caller waits with a probability below p.
func Agents(a, p float64) int {
    c := int(a) + 1
    for ErlangC(c, a) >= p {
        c++
    }
    return c
}
```
:::

::: lean alg:ctq-erlang
:::

Destek hattı için $B_1 = \frac23$, $B_2 = \frac25$ ve $B_3 = \frac{4}{19}$'dur, dolayısıyla $C(3, 2) = \frac{4/19}{9/19} = \frac49$'dur. Kısım 6.1'deki simülasyon $0.4441$ verdi. Ortalama bekleme $\frac49 / (1 - \frac23) = \frac43$ dakikadır ve uzun simülasyon $1.330$ verdi. $5$ dakikadan uzun bekleme olasılığı $\frac49 e^{-5/3} \approx 0.0839$'dur ve simülasyon $0.0834$ verdi.

::: figure fig:ctq-erlang {fig=p4-ctq-erlang width=1.0}
$a = 2$, $5$ ve $10$ sunulan yükleri için, $C(c, a)$ bekleme olasılığının temsilcilerin $c$ sayısına göre grafiği. Formül $c > a$ gerektirir. Halkayla işaretlenen noktalar, olasılığın $0.2$'nin altında olduğu en küçük temsilci sayılarıdır.
:::

Büyük temsilci grupları daha verimlidir. Tablo, $C(c, a) < 0.2$ olan en küçük temsilci sayısını ve bir temsilcinin yükünü gösterir.

| sunulan yük $a$ | $2$ | $5$ | $20$ | $100$ | $500$ |
| --- | --- | --- | --- | --- | --- |
| temsilci sayısı $c$ | $4$ | $8$ | $26$ | $111$ | $525$ |
| yük $\rho$ | $0.50$ | $0.63$ | $0.77$ | $0.90$ | $0.95$ |

$a = 500$ için $25$ temsilcilik bir yedek yeter. Bu, $\operatorname{Poisson}(a)$ dağılımının standart sapması olan $\sqrt{a} \approx 22$'ye yakındır.

::: check chk:ctq-mmc
1. $C(2, 1)$'i toplamdan ve indirgeme bağıntısından hesaplayın.
2. Destek hattı dördüncü bir temsilci ekler. Yeni yük, $C(4, 2)$ bekleme olasılığı ve ortalama bekleme nedir?
:::
