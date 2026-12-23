---
title: "Yenileme süreçleri"
source: content/P4-stochastic-processes/07-renewal-theory/02-renw-process.md
source_hash: "39c8ba64"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:renw-process (Yenileme süreci)
$X_1, X_2, \ldots$, $\mathbb{P}(X_1 > 0) = 1$ olan ve ortalaması $\mu = \mathbb{E}[X_1] \in (0, \infty]$ olan bağımsız ve aynı dağılımlı rastgele değişkenler olsun. $S_0 = 0$ ve $S_n = X_1 + \cdots + X_n$ olsun. $(S_n)$ dizisi, boşlukları $X_n$ ve yenileme zamanları $S_1, S_2, \ldots$ olan bir **yenileme süreci**dir (renewal process). Sayma süreci şudur:
$$ N_t = \max\{n \ge 0 : S_n \le t\} \quad (t \ge 0) . $$ {#eq:renw-count}
:::

::: lean def:renw-process
:::

Bu bölümde $(S_n)$ her zaman böyle bir süreç, $X$ boşlukların dağılımına sahip bir değişken ve $1/\infty = 0$'dır. Zamanları ve sayıları şu eşitlik birbirine bağlar:
$$ \{N_t \ge n\} = \{S_n \le t\} . $$ {#eq:renw-inverse}
Güçlü yasa gereğince hemen hemen kesin olarak $S_n \to \infty$'dur, dolayısıyla $N_t$ bütün $t$'ler için aynı anda sonludur. Üstel boşluklar için sayma süreci Poisson sürecidir.

P3, sonlu bir $\mu$ için hemen hemen kesin olarak $N_t / t \to 1 / \mu$ olduğunu ispatladı. Oradaki ispat, sonlu ortalama için olan güçlü yasanın yerine @prop:slaw-infinite-mean konunca $\mu = \infty$ için de işler. Dolayısıyla
$$ \frac{N_t}{t} \to \frac1\mu \quad \text{hemen hemen kesin olarak, şunların her biri için: } \mu \in (0, \infty] . $$ {#eq:renw-rate}
@fig:renw-counting beş yol gösterir.

::: figure fig:renw-counting {fig=p4-renw-counting width=1.0}
Kısım 7.1'in gama ömürleriyle simüle edilmiş beş lamba için $N_t / t$ oranı. Bütün yollar $1/\mu = 0.5$ hızına yaklaşır. Kesikli eğriler $0.5 \pm 2 \cdot \sqrt{0.25/t}$'dir, yani sonraki kısmın merkezî limit teoremine göre iki standart sapmadır.
:::

## Yenileme fonksiyonu

::: definition def:renw-function (Yenileme fonksiyonu)
$t \ge 0$ için $U(t) = \mathbb{E}[N_t]$ fonksiyonuna **yenileme fonksiyonu** (renewal function) denir.
:::

::: lean def:renw-function
:::

$0$ anındaki başlangıç sayılmaz. Onu sayan kitaplarda fonksiyon $1 + U$'dur. @eq:renw-inverse ve kuyruk formülü gereğince
$$ U(t) = \sum_{n=1}^{\infty} \mathbb{P}(S_n \le t) . $$ {#eq:renw-series}

::: proposition prop:renw-finite (Yenileme fonksiyonu sonludur)
$q = \mathbb{E}[e^{-X}]$ olsun. O zaman $q < 1$'dir ve bütün $t \ge 0$ ve $n \ge 1$ için
$$ \mathbb{P}(N_t \ge n) \le e^t q^n , \qquad U(t) \le \frac{q \, e^t}{1 - q} < \infty . $$
Dolayısıyla $N_t$'nin bütün momentleri sonludur. $s, h \ge 0$ için
$$ U(s + h) - U(s) \le 1 + U(h) . $$ {#eq:renw-window}
:::

::: proof
Hemen hemen kesin olarak $X > 0$ olduğundan hemen hemen kesin olarak $e^{-X} < 1$ ve $q < 1$'dir. Markov eşitsizliği ve bağımsızlık gereğince $\mathbb{P}(N_t \ge n) = \mathbb{P}(e^{-S_n} \ge e^{-t}) \le e^t \, \mathbb{E}[e^{-S_n}] = e^t q^n$'dir. $U(t)$'yi sınırlamak için $n \ge 1$ üzerinden toplayın. $N_t$'nin kuyruğu geometriktir, dolayısıyla bütün momentler sonludur.

@eq:renw-window için $M = N_s + 1$ olsun; o zaman $S_M$, $s$'den sonraki ilk yenileme zamanıdır. $S_M > s + h$ ise $(s, s + h]$'de yenileme yoktur. $S_M \le s + h$ ise $(s, s + h]$'deki yenilemeler, $S_M$'nin kendisi ve $S_{M+k} - S_M \le h$ olan bazı $S_{M + k}$'lerdir. Her $m$ için $\{M = m\}$ olayını $X_1, \ldots, X_m$ belirler, dolayısıyla $M = m$ verildiğinde $X_{m+1}, X_{m+2}, \ldots$ boşlukları yine bağımsız ve aynı dağılımlıdır, dağılımları $X$'in dağılımıdır. Dolayısıyla bu $k \ge 1$'lerin ortalama sayısı $U(h)$'dir ve toplam en çok $1 + U(h)$'dir.
:::

::: lean prop:renw-finite
:::

@eq:renw-window gereğince, uzunluğu verilmiş hiçbir pencere, nerede olursa olsun, çok fazla yenileme bekleyemez. Kısım 7.4 bu sınıra ihtiyaç duyar.

## Bir sonraki yenilemede Wald özdeşliği

$\mathcal{F}_n$, $X_1, \ldots, X_n$'nin $\sigma$-cebiri olsun. İspat, $t$'den sonraki ilk yenilemenin indisi olan $N_t + 1$'in bir [[stopping-time|durma zamanı]] olduğunu kullandı, çünkü $\{N_t + 1 \le n\} = \{S_n > t\} \in \mathcal{F}_n$'dir. Bunun $U(t) + 1$ ortalaması sonludur. Dolayısıyla $\mu < \infty$ için Wald özdeşliği (@thm:mart-wald) şunu verir:
$$ \mathbb{E}[S_{N_t + 1}] = \mu \, (U(t) + 1) . $$ {#eq:renw-wald}

$S_{N_t + 1}$ zamanı, $t$ ile bir sonraki yenilemeye kadarki $R_t = S_{N_t + 1} - t$ beklemesinin toplamıdır. Dolayısıyla @eq:renw-wald şununla aynıdır:
$$ U(t) = \frac{t}{\mu} - 1 + \frac{\mathbb{E}[R_t]}{\mu} . $$ {#eq:renw-count-residual}
Ampuller için simüle edilen $1.501$ ortalama beklemesi $43.8 - 1 + 0.7505 = 43.55$ verir; bu, simüle edilen $43.56$ sayısına yakındır.

::: example ex:renw-gamma (Gama ömürleri)
Şekli $2$ ve hızı $1$ olan bir gama değişkeni, hızı $1$ olan bağımsız iki üstel değişkenin toplamıdır. Dolayısıyla lambanın yenileme zamanları, hızı $1$ olan bir Poisson sürecinin $2, 4, 6, \ldots$ numaralı varışlarıdır. $M$, onun $t$'ye kadarki sayısıysa, $N_t = \lfloor M / 2 \rfloor = \frac12 M - \frac12 \mathbf{1}_{\{M \text{ tek sayı}\}}$'dır. Ortalaması $t$ olan bir Poisson değişkeni $\frac12 (1 - e^{-2t})$ olasılıkla tek sayıdır, dolayısıyla
$$ U(t) = \frac t2 - \frac14 + \frac14 e^{-2t} . $$ {#eq:renw-gamma}
$t = 87.6$'da bu $43.55$'tir. @fig:renw-function $U$'yu ve $t/2$ doğrusunu gösterir.
:::

::: figure fig:renw-function {fig=p4-renw-function width=1.0 panels=2}
Lambanın yenileme fonksiyonu. (a)'da $U(t)$ düz çizgiyle, $t/\mu$ kesikli çizgiyle çizilmiştir. Noktalar, simüle edilmiş 20000 lamba üzerinden ortalamalardır. (b)'de $U(t) - t/\mu$ farkı $-\frac14$ limitine iner.
:::

::: check chk:renw-process
1. $\{N_t = n\} = \{S_n \le t < S_{n+1}\}$ olduğunu ve bu olayın $\mathcal{F}_{n+1}$'de olduğunu gösterin.
2. Boşluklar bir $c > 0$ sabitine eşittir. $N_t$, $U(t)$ ve $R_t$'yi bulun ve @eq:renw-count-residual eşitliğini kontrol edin.
3. Lamba için $\mathbb{E}[R_t]$'yi bulmak üzere @eq:renw-gamma ve @eq:renw-count-residual eşitliklerini kullanın. $t = 0$'da değeri nedir ve neden?
:::
