---
title: Borel ve Cantelli lemmaları
source: content/P3-probability-theory/03-independence-zero-one/04-indep-borel-cantelli.md
source_hash: "2404f155"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Borel ve Cantelli'nin P1'deki iki lemması, bir olay dizisinden sonsuz çoklukta olayın gerçekleşip gerçekleşmediğine karar verir. Birinci lemma için bağımsızlık gerekmez. İkinci lemma P1'de karşılıklı bağımsızlık ister. Bu kısım ise ikişerli bağımsızlığın yeterli olduğunu, hatta daha azının da yettiğini gösterir. Örnek, açılıştaki örnektir: uzun tura serileri.

::: example ex:indep-run-events ($n$'de başlayan seriler)
Hilesiz bir madenî parayı sonsuza kadar atın. $c > 0$ ve $n \ge 2$ için $r_n = \lceil c \log_2 n \rceil$ alın ve $A_n$ olayını, $n, n + 1, \ldots, n + r_n - 1$ numaralı atışların hepsinin tura gelmesi olarak tanımlayın: $n$'de en az $r_n$ turalık bir seri başlar. $A_1 = \varnothing$ alın. O zaman $\mathbb{P}(A_n) = 2^{-r_n}$ olur ve şu eşitsizlikler geçerlidir:
$$ n^{-c} / 2 \le 2^{-r_n} \le n^{-c} . $$
Böylece $\sum_n \mathbb{P}(A_n)$ toplamı $c > 1$ için sonludur, $c \le 1$ için sonsuzdur.

Program, tohumu $5$ olan tek bir atış dizisinde $[2, N]$ aralığında $A_n$'nin gerçekleştiği $n$ sayısını sayar ve bu sayıyı ortalaması olan $\sum_{n \le N} 2^{-r_n}$ ile karşılaştırır.

| $N$ | sayı, $c = 0.8$ | ortalama, $c = 0.8$ | sayı, $c = 1.2$ | ortalama, $c = 1.2$ |
| --- | --- | --- | --- | --- |
| $10^2$ | $5$ | $5.19$ | $2$ | $1.88$ |
| $10^3$ | $18$ | $10.62$ | $6$ | $2.40$ |
| $10^4$ | $30$ | $18.81$ | $6$ | $2.74$ |
| $10^5$ | $34$ | $32.15$ | $6$ | $2.95$ |
| $10^6$ | $43$ | $53.69$ | $6$ | $3.08$ |
| $10^7$ | $82$ | $86.33$ | $6$ | $3.16$ |

$c = 1.2$ için sayı $N = 1000$'den sonra $6$'da durur ve ortalama yakınsar. $c = 0.8$ için sayı büyümeye devam eder ve $N^{0.2}$ gibi büyüyen ortalamasına yakın kalır.
:::

@fig:indep-runs içindeki resim, iki sayıyı ortalamalarıyla birlikte $\log_2 N$'ye karşı gösterir.

::: figure fig:indep-runs {fig=p3-indep-runs width=0.8}
$n$'de $r_n = \lceil c \log_2 n \rceil$ turalık bir serinin başladığı $n \le N$ sayısı, $c = 0.8$ ve $c = 1.2$ için $\log_2 N$'ye karşı. Atışlar Python üretecinden tohum $5$ ile gelir, bu yüzden tablodaki atışlardan farklıdır. Kesikli eğriler $\sum_{n \le N} 2^{-r_n}$ ortalamalarıdır. $c = 0.8$ için sayı ortalamasını izleyerek yükselir. $c = 1.2$ için sayı birkaç olaydan sonra durur.
:::

$c > 1$ için birinci lemma tabloyu açıklar. P1 bunu ispatladı (@thm:borel-cantelli-first), N6'da da her ölçü için vardır (@prop:mct-borel-cantelli): $\sum_n \mathbb{P}(A_n) < \infty$ ise $\mathbb{P}(\limsup_n A_n) = 0$ olur. İspat tek satırdır. Gerçekleşen olayların sayısı $N_\infty = \sum_n \mathbf{1}_{A_n}$'dir ve monoton yakınsaklıkla $\mathbb{E}[N_\infty] = \sum_n \mathbb{P}(A_n) < \infty$ olur, yani hemen hemen kesin olarak $N_\infty < \infty$ olur.

$c \le 1$ için seri ıraksar ama P1'in ikinci lemması uygulanamaz: $A_n$ ve $A_{n+1}$ olayları çakışan atışları kullanır ve bağımsız değildir. @pit:indep-overlap kutusundaki iki olay da aynı biçimde çakışır.

## Daha az bağımsızlıkla ikinci lemma

P1'deki ikinci lemmanın ispatı, sonsuz çoklukta olay için çarpım kuralını kullanır. Sıradaki ispat yalnızca ortalamaları ve varyansları, Chebyshev eşitsizliği aracılığıyla kullanır. $N_n = \sum_{k \le n} \mathbf{1}_{A_k}$, $A_1, \ldots, A_n$ olaylarından gerçekleşenlerin sayısı olsun ve $m_n = \mathbb{E}[N_n] = \sum_{k \le n} \mathbb{P}(A_k)$ olsun.

::: theorem thm:indep-borel-cantelli-pairwise (İkişerli bağımsız olaylar için ikinci lemma)
1. $m_n \to \infty$ ve $\operatorname{Var}(N_n) / m_n^2 \to 0$ olsun. O zaman $N_n / m_n$ olasılıkta $1$'e yakınsar ve $\mathbb{P}(\limsup_n A_n) = 1$ olur.
2. $A_n$ olayları ikişerli bağımsızsa ve $\sum_n \mathbb{P}(A_n) = \infty$ ise $\operatorname{Var}(N_n) \le m_n$ olur ve dolayısıyla $\mathbb{P}(\limsup_n A_n) = 1$ olur.
:::

::: proof
Madde 1 için Chebyshev eşitsizliği (@thm:chebyshev-inequality) her $\varepsilon > 0$ için şunu verir:
$$ \mathbb{P}\big( |N_n - m_n| \ge \varepsilon m_n \big) \le \frac{\operatorname{Var}(N_n)}{\varepsilon^2 m_n^2} \to 0 , $$
bu da $N_n / m_n$'nin olasılıkta $1$'e yakınsaması demektir. $N_\infty = \lim_n N_n$, gerçekleşen bütün olayların sayısı olsun; yani $\limsup_n A_n = \{N_\infty = \infty\}$ olur. $K$'yi sabitleyin. $m_n \ge 2K$ olan her $n$ için $\{N_n \ge m_n / 2\}$ olayı $\{N_\infty \ge K\}$ içinde kalır. Böylece şu eşitsizlik geçerlidir:
$$ \mathbb{P}(N_\infty \ge K) \ge \mathbb{P}(N_n \ge m_n / 2) \ge 1 - \frac{4 \operatorname{Var}(N_n)}{m_n^2} \to 1 , $$
dolayısıyla her $K$ için $\mathbb{P}(N_\infty \ge K) = 1$ olur. $\{N_\infty \ge K\}$ olayları $K \to \infty$ iken azalarak $\{N_\infty = \infty\}$ olayına yakınsar, dolayısıyla bu olayın olasılığı $1$'dir.

Madde 2 için $\mathbf{1}_{A_k}$ göstergeleri ikişerli bağımsızdır, bu yüzden @prop:indep-variance-pairwise gereğince şu eşitsizlik geçerlidir:
$$ \operatorname{Var}(N_n) = \sum_{k \le n} \mathbb{P}(A_k) \big(1 - \mathbb{P}(A_k)\big) \le m_n . $$
Böylece $\operatorname{Var}(N_n) / m_n^2 \le 1 / m_n \to 0$ olur ve madde 1 uygulanır.
:::

::: lean thm:indep-borel-cantelli-pairwise
:::

Madde 1 hiçbir bağımsızlık istemez; yalnızca $N_n$ sayısının ortalamasına yakın olmasını ister. @ex:indep-run-events örneğinde program, $c = 0.8$ için sayının kesin varyansını hesaplar. $\operatorname{Var}(N_n) / m_n^2$ oranı $n = 10^3$'te $0.228$, $n = 10^4$'te $0.141$ ve $n = 10^5$'te $0.087$'dir ve $0$'a düşer. Sıradaki önerme bunu ispatlar.

::: proposition prop:indep-runs-io (Uzunluğu $c \log_2 n$ olan seriler)
$A_n$, @ex:indep-run-events örneğindeki olaylar olsun. Olasılık $1$ ile, $c < 1$ için sonsuz çoklukta $A_n$ gerçekleşir, $c > 1$ için yalnızca sonlu çoklukta gerçekleşir.
:::

::: proof
$c > 1$ için $\sum_n \mathbb{P}(A_n) \le \sum_n n^{-c} < \infty$ olur ve @thm:borel-cantelli-first uygulanır.

$c < 1$ olsun. $A_k$ olayı $[k, k + r_k - 1]$ penceresindeki atışlara bağlıdır. $j, k \le n$ için uzunluklar en çok $r_n$'dir, bu yüzden $|j - k| \ge r_n$ olan iki pencere ayrıktır. O zaman $A_j$ ve $A_k$, @thm:indep-grouping gereğince bağımsızdır ve $\operatorname{Cov}(\mathbf{1}_{A_j}, \mathbf{1}_{A_k}) = 0$ olur. Öbür ikililer için $\operatorname{Cov}(\mathbf{1}_{A_j}, \mathbf{1}_{A_k}) \le \mathbb{P}(A_j \cap A_k) \le \mathbb{P}(A_k)$ olur. Her $k$ için $|j - k| < r_n$ olan en çok $2 r_n - 1$ indis $j$ vardır, bu yüzden şu eşitsizlik geçerlidir:
$$ \operatorname{Var}(N_n) = \sum_{j, k \le n} \operatorname{Cov}(\mathbf{1}_{A_j}, \mathbf{1}_{A_k}) \le (2 r_n - 1) \, m_n . $$
Ortalama $n$'nin bir kuvveti gibi büyür: $m_n \ge \frac12 \sum_{k=2}^{n} k^{-c} \ge \frac12 \int_2^{n} t^{-c} \, dt$ ve bu, büyük $n$ için en az $n^{1-c}$'nin bir sabitle çarpımı kadardır. Ayrıca $r_n \le c \log_2 n + 1$'dir. Böylece $\operatorname{Var}(N_n) / m_n^2 \le (2 r_n - 1) / m_n \to 0$ olur ve @thm:indep-borel-cantelli-pairwise teoreminin madde 1'i uygulanır.
:::

::: lean prop:indep-runs-io
:::

## En uzun seri

$L_n$, ilk $n$ atıştaki en uzun tura serisinin uzunluğu olsun. Açılıştaki resim, $L_n$'nin $\log_2 n$'ye yakın olduğunu düşündürür. İki lemma bunu ispatlar.

::: proposition prop:indep-longest-run (En uzun tura serisi)
Hilesiz atışlar için hemen hemen kesin olarak $L_n / \log_2 n \to 1$ olur.
:::

::: proof
$\varepsilon \in (0, 1)$ sabitleyin.

Üst sınır. Sonsuz çoklukta $n$ için $L_n \ge (1 + \varepsilon) \log_2 n$ olduğunu varsayın. Böyle her $n$ için, bir $k_n \le n$ yerinde en az $\lceil (1 + \varepsilon) \log_2 n \rceil$ turalık bir seri başlar. $\log_2 k_n \le \log_2 n$ olduğundan, @ex:indep-run-events örneğindeki $A_{k_n}$ olayı $c = 1 + \varepsilon$ için gerçekleşir. $n$ büyüdükçe seriler uzar ve sabit bir yerde başlayan bir seri olasılık $1$ ile sonludur. Bu yüzden sonsuz çoklukta farklı $k_n$ yeri ortaya çıkar ve sonsuz çoklukta $A_k$ gerçekleşir. @prop:indep-runs-io gereğince bunun olasılığı $0$'dır. Böylece hemen hemen kesin olarak $\limsup_n L_n / \log_2 n \le 1 + \varepsilon$ olur.

Alt sınır. $\ell = \lceil (1 - \varepsilon) \log_2 n \rceil$ olsun ve ilk $n$ atışı uzunluğu $\ell$ olan $\lfloor n / \ell \rfloor$ ayrık bloğa bölün. $L_n < \ell$ ise hiçbir blok tamamen tura değildir. Bloklar @thm:indep-grouping gereğince bağımsızdır, bu yüzden şu eşitsizlik geçerlidir:
$$ \mathbb{P}(L_n < \ell) \le (1 - 2^{-\ell})^{\lfloor n/\ell \rfloor} \le \exp\big( - 2^{-\ell} \lfloor n/\ell \rfloor \big) . $$
Büyük $n$ için $2^{-\ell} \ge n^{-(1 - \varepsilon)} / 2$ ve $\lfloor n/\ell \rfloor \ge n / (2\ell)$ olur, yani üs en çok $-n^{\varepsilon} / (4\ell)$'dir. $\ell \le \log_2 n + 1$ olduğundan bu sınırların $n$ üzerinden toplamı sonludur. @thm:borel-cantelli-first gereğince, hemen hemen kesin olarak yeterince büyük bütün $n$ için $L_n \ge (1 - \varepsilon) \log_2 n$ olur.

$j = 2, 3, \ldots$ için $\varepsilon = 1/j$ alın; olasılığı $1$ olan olayların sayılabilir kesişiminin olasılığı $1$'dir.
:::

::: lean prop:indep-longest-run
:::

::: algorithm alg:indep-longest-run (En uzun tura serisi) {lean="none: checked by the Go tests"}
Girdi: her biri tura ya da yazı olan $x_1, \ldots, x_n$ atışları.

1. $\mathit{best} = 0$ ve $\mathit{cur} = 0$ alın.
2. $1$'den $n$'ye kadar her $i$ için: $x_i$ tura ise $\mathit{cur}$'a $1$ ekleyin ve $\mathit{best} = \max(\mathit{best}, \mathit{cur})$ alın; değilse $\mathit{cur} = 0$ alın.
3. $\mathit{best}$ değerini döndürün.

$L_n$'nin kesin dağılımı ilk yazının yerinden gelir. $q_n = \mathbb{P}(L_n < m)$ olsun. O zaman $n < m$ için $q_n = 1$ olur ve $n \ge m$ için $q_n = \sum_{j=1}^{m} 2^{-j} q_{n-j}$ olur: ilk yazı, $j - 1$ turadan sonra $j \le m$ yerindedir ve bunun olasılığı $2^{-j}$'dir.
:::

```go file=examples/P3/zeroone/zeroone.go region=longest
best, cur := 0, 0
for _, h := range xs {
    if h {
        cur++ // the run that ends here grows by one
        best = max(best, cur)
    } else {
        cur = 0 // a tail ends the run
    }
}
return best
```

```go file=examples/P3/zeroone/zeroone.go region=norun
if m <= 0 {
    return 0
}
q := make([]float64, n+1)
for i := 0; i <= n; i++ {
    if i < m {
        q[i] = 1 // too short for a run of m heads
        continue
    }
    s, w := 0.0, 0.5
    for j := 1; j <= m; j++ {
        s += w * q[i-j] // j-1 heads, then the first tail at place j
        w /= 2
    }
    q[i] = s
}
return q[n]
```

::: example ex:indep-longest-run-numbers (Sayılarla en uzun seri)
Program, özyinelemeyi $n \le 16$ için bütün $2^n$ dizinin sayımıyla kontrol eder. $n = 100$ için kesin ortalama $\mathbb{E}[L_{100}] = 5.9918$'dir ve tohumu $1$ olan $20\,000$ simüle edilmiş dizi $5.9989$ ortalamasını verir. $n = 10, 100, 1000$ için kesin ortalamalar $2.80$, $5.99$ ve $9.30$'dur, $\log_2 n$ ise $3.32$, $6.64$ ve $9.97$'dir. $n = 2^{20}$ için ortalama $19.33$'tür, $\mathbb{P}(L_n \ge 23) = 0.061$ ve $\mathbb{P}(L_n \le 17) = 0.135$'tir. Ortalama $\log_2 n - \frac23$'e yakındır ve yayılım $n$ ile büyümez.

Üç uzun dizide program $L_n$ için şu değerleri bulur:

| $n$ | tohum $2$ | tohum $3$ | tohum $4$ | $\log_2 n$ |
| --- | --- | --- | --- | --- |
| $10^3$ | $10$ | $8$ | $9$ | $9.97$ |
| $10^4$ | $11$ | $12$ | $10$ | $13.29$ |
| $10^5$ | $17$ | $18$ | $18$ | $16.61$ |
| $10^6$ | $20$ | $18$ | $19$ | $19.93$ |
| $10^7$ | $32$ | $23$ | $22$ | $23.25$ |

Tohumu $2$ olan dizide $4\,506\,908$ numaralı atışta biten $32$ turalık bir seri vardır. Birleşim sınırıyla $\mathbb{P}(L_{10^7} \ge 32) \le 10^7 \cdot 2^{-32} \approx 0.002$ olur, yani bu nadir bir olaydır ve önermeyle çelişmez. $L_n / \log_2 n$ oranı $1$'e yakınsar, $L_n - \log_2 n$ ise her $n$ için birkaç birimlik bir yayılımı korur.
:::

::: check chk:indep-borel-cantelli
1. $A_n$ olayları bağımsız olsun ve $n \ge 2$ için $\mathbb{P}(A_n) = 1/(n \log n)$ olsun. Sonsuz çoklukta olay gerçekleşir mi?
2. @thm:indep-borel-cantelli-pairwise teoreminin madde 1'inde, her $n$ için $A_n = A$ alın ve $\mathbb{P}(A) = \frac12$ olsun. $m_n$ ve $\operatorname{Var}(N_n) / m_n^2$ değerlerini hesaplayın. Hangi varsayım sağlanmaz?
3. $10^9$ hilesiz atışta en uzun tura serisi yaklaşık ne kadar uzundur?
:::
