---
title: Kurallar bilgisayarda
source: content/P7-mathematical-statistics/09-multiple-testing/10-mltp-computing.md
source_hash: "9c6a3a43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzeltilmiş p-değerleri, bir kuralın bütün düzeyler için sonuçlarını içerir.

## Düzeltilmiş p-değerleri

Bir hipotezin bir kural altında *düzeltilmiş p-değeri*, kuralın onu reddettiği en küçük düzeydir; $1$'in altında böyle bir düzey yoksa $1$'dir. Bu bölümün yukarı adımlı kuralları $w_k \, p_{(k)}$'yi düzeyle karşılaştırır; burada $w_k$ çarpanı $k$'ye göre artmaz. Bu çarpan Bonferroni için $m$, Hochberg için $m - k + 1$, Benjamini ve Hochberg için $\frac mk$'dir. Benjamini ve Yekutieli için $\frac{m s_m}{k}$, Storey için $\frac{\hat\pi m}{k}$'dir.

::: algorithm alg:mltp-adjusted (Yukarı adımlı bir kuralın düzeltilmiş p-değerleri)
Girdi: $p_1, \ldots, p_m$ p-değerleri ve $w_1 \ge \cdots \ge w_m$ çarpanları. Çıktı: düzeltilmiş p-değerleri.

1. p-değerlerini sıralayın ve $a = 1$ koyun.
2. $k = m, m - 1, \ldots, 1$ için $a$'nın yerine $\min(a, \, w_k \, p_{(k)})$ koyun ve bu değeri $p_{(k)}$'nin hipotezine verin.
:::

Kural $k$'ninci hipotezi ancak ve ancak bir $j \ge k$ için $w_j \, p_{(j)}$ en çok düzey kadarsa reddeder ve $a$, bu çarpımların ve $1$'in minimumudur. Holm yöntemi için yön değişir: düzeltilmiş değer, $1$ ile $j \le k$ olan $(m - j + 1) \, p_{(j)}$'lerin en büyüğünün minimumudur.

```go file=examples/P7/manytests/manytests.go region=adjusted
// Adjusted returns the adjusted p-values of the step-up rule that compares
// factor(k) times the k-th smallest p-value with the level.
func Adjusted(p []float64, factor func(k int) float64) []float64 {
    idx, least := Order(p), 1.0
    adj := make([]float64, len(p))
    for k := len(p); k > 0; k-- {
        i := idx[k-1]
        least = math.Min(least, factor(k)*p[i])
        adj[i] = least
    }
    return adj
}
```

@eq:mltp-fifteen içindeki on beş p-değerinin beşi için, $\lambda = \frac12$ ile düzeltilmiş değerler şöyledir:

| p-değeri | Holm | Hochberg | Benjamini-Hochberg | Benjamini-Yekutieli | Storey |
| --- | --- | --- | --- | --- | --- |
| 0.0001 | 0.0015 | 0.0015 | 0.0015 | 0.0050 | 0.0010 |
| 0.0095 | 0.1140 | 0.1140 | 0.0356 | 0.1182 | 0.0238 |
| 0.0278 | 0.2780 | 0.2682 | 0.0639 | 0.2119 | 0.0426 |
| 0.0298 | 0.2780 | 0.2682 | 0.0639 | 0.2119 | 0.0426 |
| 0.0459 | 0.3213 | 0.3213 | 0.0765 | 0.2538 | 0.0510 |

$q = 0.05$ ile beş kural $3$, $3$, $4$, $3$ ve $8$ sonuç verir. Düzeltilmiş bir değer bir listenin düzeyidir, bu hipotezin doğru olma olasılığı değildir.

## Bir karşılaştırma

$0.05$ düzeyi ve $\lambda = \frac12$ için, $80$'i doğru hipotez ve $20$'si üç standart hatalık etki olan $100$ tek yönlü normal testle $10\,000$ çalışma simüle ederiz. İstatistikler bağımsızdır ya da her çiftin korelasyonu $\rho = 0.5$'tir. Tablo $P(V \ge 1)$ olasılığını, yanlış keşif oranını ve etkilerden bulunanların ortalama payını gösterir.

| Kural | $V \ge 1$, $\rho = 0$ | oran | bulunan | $V \ge 1$, $\rho = 0.5$ | oran | bulunan |
| --- | --- | --- | --- | --- | --- | --- |
| Bonferroni | 0.041 | 0.005 | 0.387 | 0.023 | 0.002 | 0.386 |
| Hochberg | 0.044 | 0.006 | 0.396 | 0.027 | 0.002 | 0.395 |
| Benjamini-Hochberg | 0.452 | 0.039 | 0.716 | 0.209 | 0.034 | 0.677 |
| Benjamini-Yekutieli | 0.077 | 0.008 | 0.455 | 0.061 | 0.007 | 0.443 |
| Storey | 0.536 | 0.049 | 0.748 | 0.314 | 0.121 | 0.677 |

Standart hata her oran için en çok $0.0025$, öteki her sayı için en çok $0.005$'tir. Bağımsız istatistikler için Benjamini ve Hochberg'in oranı $\frac{q m_0}{m} = 0.04$ ile uyuşur ve kuralları Bonferroni kuralının neredeyse iki katı kadar etki bulur. $\rho = 0.5$ için @prop:mltp-gaussian-prds önermesinin koşulu sağlanır ve yalnızca Storey yöntemi sınırını yitirir (@pit:mltp-storey).

## Program çalışmadan önce

- p-değerlerini görmeden önce aileye, kurala ve düzeye karar verin. Teoremlerin hiçbiri sonradan seçtiğiniz bir kuralı kapsamaz.
- Yalnızca sonuçları değil, $m$'yi ve bütün p-değerlerini bildirin.
- Bir [[permutation-test|permütasyon testinde]] grupları bütün testler için birlikte permüte edin; böylece testlerin bağımlılığı korunur.

::: check chk:mltp-computing
1. $0.01$, $0.03$, $0.04$ için @alg:mltp-bh yönteminin düzeltilmiş p-değerlerini hesaplayın.
2. Tablodaki iki hipotezin düzeltilmiş değerleri aynı, $0.0639$'dur, ama p-değerleri farklıdır. Bu nasıl olur?
3. Benjamini-Hochberg için simüle edilen $P(V \ge 1)$ olasılığı neden @thm:mltp-bh ile çelişmez?
:::
