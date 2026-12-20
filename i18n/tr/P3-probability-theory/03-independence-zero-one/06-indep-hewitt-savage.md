---
title: Değiştirilebilir olaylar ve Hewitt-Savage yasası
source: content/P3-probability-theory/03-independence-zero-one/06-indep-hewitt-savage.md
source_hash: "5dd10c25"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kolmogorov'un yasası, bir dizinin ilk terimlerini görmeyen olayları kapsar. Bazı olaylar her terimi görür ve yine de olasılıkları $0$ ya da $1$ olur. $S_n = X_1 + \cdots + X_n$ rastgele yürüyüşü bunun başlıca örneğidir: yürüyüşün sonsuz kez $0$'a dönüp dönmediği her adıma bağlıdır, ama ilk adımların sırasına bağlı değildir.

::: example ex:indep-walk-returns (Bir rastgele yürüyüşün dönüşleri)
Adımlar $X_n$ bağımsız olsun ve olasılığı $p$ ile $+1$, olasılığı $1 - p$ ile $-1$ olsun. Program her biri $10^4$ adımlı $10000$ yürüyüş çalıştırır. Her yürüyüşün bir zamanda $0$'a dönüp dönmediğini ve $1000$ numaralı adımda ya da sonrasında bir zamanda dönüp dönmediğini kaydeder.

$p = 0.6$ ve tohum $6$ için, en az bir kez $0$'a dönen yürüyüşlerin oranı $0.7955$'tir. Bu oran, sonsuz yürüyüş için kesin değer olan $1 - |2p - 1| = 0.8$'e yakındır. $1000$ numaralı adımda ya da sonrasında dönenlerin oranı $0$'dır ve ortalama dönüş sayısı $3.91$'dir. Bu da kesin değer olan $1/|2p - 1| - 1 = 4$'e yakındır. $p = \frac12$ ve tohum $7$ için, en az bir kez dönenlerin oranı $0.9918$, $1000$ numaralı adımda ya da sonrasında dönenlerin oranı $0.7978$ ve ortalama dönüş sayısı $77.96$'dır. $10^4$ adım için kesin ortalama $\sum_{k \le 5000} \mathbb{P}(S_{2k} = 0) = 78.79$'dur ve $\sqrt{n}$ gibi büyür.

“Yürüyüş sonsuz kez $0$'a döner” olayı, $p = 0.6$ için olasılığı $0$, $p = \frac12$ için olasılığı $1$ olan bir olay gibi görünür. Bu olay, adımların bir kuyruk olayı değildir: $X_1$'i $+1$'den $-1$'e değiştirin, sonraki bütün toplamlar $2$ kayar. Yürüyüş sonsuz kez $0$'ı ziyaret ediyorsa, yeni yürüyüş sonsuz kez $-2$'yi ziyaret eder ve $0$'ı hiç ziyaret etmeyebilir. Bu yüzden Kolmogorov'un yasası uygulanmaz.
:::

```go file=examples/P3/zeroone/zeroone.go region=walk
var e, l, r int
for range m {
    s, first, last := 0, 0, 0
    for t := 1; t <= n; t++ {
        if rng.Float64() < p {
            s++
        } else {
            s--
        }
        if s == 0 {
            r++
            last = t
            if first == 0 {
                first = t
            }
        }
    }
    if first > 0 {
        e++
    }
    if last >= k {
        l++
    }
}
return float64(e) / float64(m), float64(l) / float64(m), float64(r) / float64(m)
```

İlk $n$ adımın bir permütasyonu, $m \ge n$ için $S_m$'yi değiştirmez. Dolayısıyla $\{S_m = 0 \text{ olacak biçimde sonsuz çoklukta } m\}$ olayını da değiştirmez. Doğru olay sınıfı, bu tür permütasyonlar altında değişmeyen olaylar sınıfıdır.

@fig:indep-exchange içindeki resim böyle bir permütasyonu ve onun altındaki toplamları gösterir.

::: figure fig:indep-exchange {fig=p3-indep-exchange width=1.0}
Bir dizinin sonlu bir permütasyonu. Üstte, tohum $2$ ile bir yürüyüşün $X_1, \ldots, X_{12}$ adımları ve altlarındaki $S_n$ toplamları. Altta, $1$ ile $5$ arasındaki yerleri tersine çeviren permütasyondan sonra aynı adımlar. $n \ge 5$ için $S_n$ toplamları değişmez, bu yüzden $\{S_n = 0 \text{ sonsuz kez}\}$ gibi olaylar değişmez.
:::

## Değiştirilebilir olaylar

$\mathbb{N} = \{1, 2, \ldots\}$ kümesinin sonlu bir permütasyonu, bir sonlu küme dışındaki bütün $i$ için $\pi(i) = i$ olan bir $\pi$ birebir örten dönüşümüdür. Dizilere $(x \circ \pi)_i = x_{\pi(i)}$ ile etki eder.

::: definition def:indep-exchangeable (Değiştirilebilir σ-cebir)
$X = (X_1, X_2, \ldots)$ gerçek değerli rastgele değişkenlerin bir dizisi, yani çarpım σ-cebiriyle donatılmış $\mathbb{R}^{\mathbb{N}}$ içinde bir rastgele eleman olsun. Çarpım σ-cebirinin bir $B$ kümesi, her sonlu $\pi$ permütasyonu ve her $x \in \mathbb{R}^{\mathbb{N}}$ için $x \circ \pi \in B$ olması ile $x \in B$ olması denk ise simetriktir. Simetrik bir $B$ kümesiyle yazılan $\{X \in B\}$ olayı değiştirilebilir bir olaydır. Bu olaylar $X$'in **değiştirilebilir σ-cebir**ini (exchangeable σ-algebra) oluşturur.
:::

Koşullar tümleyenler ve sayılabilir birleşimler altında korunduğu için simetrik kümeler bir σ-cebir oluşturur. Dolayısıyla değiştirilebilir olaylar bir σ-cebir oluşturur. Her kuyruk olayı değiştirilebilirdir. Gerçekten, her $n$ için bir $A$ kuyruk olayı, $n$'den sonraki koordinatların σ-cebiri olan $\sigma(x_{n+1}, x_{n+2}, \ldots)$ içinde bir $B_n$ ile $\{X \in B_n\}$ biçimindedir. $B_n$ kümesi $n$ ile değişebilir, bu yüzden $B = \limsup_n B_n$ alın. O zaman $A = \limsup_n \{X \in B_n\} = \{X \in B\}$ olur ve her $m$ için $B = \limsup_{n \ge m} B_n$ kümesi $\sigma(x_{m+1}, x_{m+2}, \ldots)$ içindedir. Sonlu bir $\pi$ permütasyonu, bir $m$'den sonraki bütün yerleri sabit tutar ve $B$ yalnızca bu yerlere bağlıdır. Dolayısıyla $x \circ \pi \in B$ olması ile $x \in B$ olması denktir.

Değiştirilebilir σ-cebir daha büyüktür. Kuyruk olayı olmayan değiştirilebilir olaylar şunlardır:

1. $\{S_n = 0 \text{ olacak biçimde sonsuz çoklukta } n\}$ ve $\{S_n > 0 \text{ olacak biçimde sonsuz çoklukta } n\}$;
2. $\{\limsup_n S_n > 0\}$ ve $\limsup_n S_n$ değişkeni;
3. $[-1, 1]$ gibi sınırlı bir Borel kümesi $C$ için $\{S_n \in C \text{ olacak biçimde sonsuz çoklukta } n\}$.

Her durumda, ilk $k$ yerin bir permütasyonu $n \ge k$ için $S_n$'yi değiştirmez.

## Hewitt-Savage 0-1 yasası

İspat, değiştirilebilir bir olayı ilk $n$ adımın bir olayıyla yaklaşık olarak ifade eder. Sonraki lemma, $\sigma(X_1, X_2, \ldots)$ içindeki her olayın böyle yaklaşımlarının olduğunu söyler.

::: lemma lem:indep-approximation (Sonlu bir parçayla yaklaşım)
$\mathcal{F}_1 \subseteq \mathcal{F}_2 \subseteq \cdots$ σ-cebirler olsun ve $A \in \sigma\big(\bigcup_n \mathcal{F}_n\big)$ olsun. Her $\varepsilon > 0$ için $\mathbb{P}(A \mathbin{\triangle} A_n) < \varepsilon$ olacak biçimde $n$ ve $A_n \in \mathcal{F}_n$ vardır.
:::

::: proof
$\mathcal{G}$, bu özelliği taşıyan $A$ olaylarının sınıfı olsun. $\mathcal{G}$, $A_n = A$ alınarak her $\mathcal{F}_n$'yi içerir. $\mathcal{G}$'nin bir σ-cebir olduğunu göstereceğiz, böylece $\mathcal{G}$, $\sigma\big(\bigcup_n \mathcal{F}_n\big)$'yi içerir.

$\mathcal{G}$, $\Omega$'yı içerir. Tümleyenler altında kapalıdır, çünkü $A^c \mathbin{\triangle} A_n^c = A \mathbin{\triangle} A_n$. $A^{(1)}, A^{(2)}, \ldots$ kümeleri $\mathcal{G}$ içinde olsun ve birleşimleri $A$ olsun. Süreklilikten, $\mathbb{P}\big(A \setminus \bigcup_{k \le K} A^{(k)}\big) < \varepsilon / 2$ olacak biçimde bir $K$ vardır. Her $k \le K$ için $\mathbb{P}(A^{(k)} \mathbin{\triangle} B_k) < \varepsilon / (2K)$ olacak biçimde $n_k$ ve $B_k \in \mathcal{F}_{n_k}$ alın. $n = \max_k n_k$ ve $B = \bigcup_{k \le K} B_k \in \mathcal{F}_n$ koyun. $A \mathbin{\triangle} B$ içindeki bir nokta ya $A \setminus \bigcup_{k \le K} A^{(k)}$ içindedir ya da bir $A^{(k)} \mathbin{\triangle} B_k$ içindedir, bu yüzden $\mathbb{P}(A \mathbin{\triangle} B) < \varepsilon / 2 + K \cdot \varepsilon / (2K) = \varepsilon$.
:::

Şimdi değiştirilebilir olaylar için 0-1 yasası olan **Hewitt-Savage 0-1 yasası**nı (Hewitt-Savage 0-1 law) ispatlayabiliriz.

::: theorem thm:indep-hewitt-savage (Hewitt-Savage 0-1 yasası)
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun. O zaman her değiştirilebilir olayın olasılığı $0$ ya da $1$'dir.
:::

::: proof
$B$ simetrik bir küme olmak üzere $A = \{X \in B\}$ olsun. $A$'nın, $0$'a giden bir hata farkıyla kendisinden bağımsız olduğunu göstereceğiz.

1. $\mathcal{F}_n = \sigma(X_1, \ldots, X_n)$ ile @lem:indep-approximation gereğince, $A_n = \{(X_1, \ldots, X_n) \in C_n\}$ olayları $\varepsilon_n = \mathbb{P}(A \mathbin{\triangle} A_n) \to 0$ koşulunu sağlayacak biçimde $C_n \subseteq \mathbb{R}^n$ Borel kümeleri vardır.
2. $\pi_n$, $1, \ldots, n$ yerlerini $n + 1, \ldots, 2n$ yerleriyle değiştiren sonlu permütasyon olsun: $i \le n$ için $\pi_n(i) = i + n$ ve $\pi_n(i + n) = i$. $A'_n = \{(X_{n+1}, \ldots, X_{2n}) \in C_n\}$ koyun. $X$ ve $X \circ \pi_n$ dizilerinin dağılımı aynıdır, çünkü ikisi de her terimin dağılımı aynı olan bağımsız ve aynı dağılımlı dizilerdir (@thm:pspace-law-unique). $B$ kümesi simetriktir, bu yüzden $\{X \circ \pi_n \in B\} = A$. Böylece şu eşitlik geçerlidir:
$$ \mathbb{P}(A \mathbin{\triangle} A'_n) = \mathbb{P}\big( \{X \circ \pi_n \in B\} \mathbin{\triangle} \{(X \circ \pi_n)_{1..n} \in C_n\} \big) = \mathbb{P}\big( \{X \in B\} \mathbin{\triangle} \{X_{1..n} \in C_n\} \big) = \varepsilon_n , $$
Burada ortadaki adım, soldaki olayın $X \circ \pi_n$'nin, sağdaki olayın $X$'in fonksiyonu olduğu biçimle aynı fonksiyonu olduğunu kullanır.
3. $A_n$ ve $A'_n$ olayları $\{1, \ldots, n\}$ ve $\{n + 1, \ldots, 2n\}$ ayrık bloklarını kullanır, bu yüzden @thm:indep-grouping gereğince bağımsızdırlar ve olasılıkları aynıdır. Dolayısıyla $\mathbb{P}(A_n \cap A'_n) = \mathbb{P}(A_n)^2$.
4. Şimdi $|\mathbb{P}(A) - \mathbb{P}(A_n)| \le \varepsilon_n$ ve $|\mathbb{P}(A) - \mathbb{P}(A_n \cap A'_n)| \le \mathbb{P}(A \mathbin{\triangle} A_n) + \mathbb{P}(A \mathbin{\triangle} A'_n) = 2 \varepsilon_n$ olur. Adım 3'te $n \to \infty$ alın: $\mathbb{P}(A) = \mathbb{P}(A)^2$.
:::

Yasa, bütün terimler için tek bir dağılıma ihtiyaç duyar. Adım 2'de permütasyon, dizinin dağılımını değiştirmemelidir. @exr:indep-hewitt-savage-iid, dağılımları farklı bağımsız terimler ve olasılığı $\frac12$ olan değiştirilebilir bir olay verir.

## Rastgele yürüyüş

::: proposition prop:indep-walk-return-01 (Bir rastgele yürüyüş için sıfır-bir yasaları)
$X_n$ bağımsız ve aynı dağılımlı gerçek adımlar olmak üzere $S_n = X_1 + \cdots + X_n$ olsun.

1. $\mathbb{P}(S_n = 0 \text{ olacak biçimde sonsuz çoklukta } n)$, $0$ ya da $1$'dir.
2. $\limsup_n S_n$ hemen hemen kesin olarak bir $c \in [-\infty, \infty]$ sabitidir. $X_1$ hemen hemen kesin olarak $0$ değilse, $c = +\infty$ ya da $c = -\infty$ olur.
3. $X_1$'in dağılımı simetrikse, yani $X_1$ ve $-X_1$ aynı dağılımlıysa, ve $X_1$ hemen hemen kesin olarak $0$ değilse, hemen hemen kesin olarak $\limsup_n S_n = +\infty$ ve $\liminf_n S_n = -\infty$ olur.
:::

::: proof
Madde 1 ve madde 2'nin ilk iddiası, kuyruk σ-cebiri yerine değiştirilebilir σ-cebir için kullanılan @prop:indep-tail-constant ile birlikte @thm:indep-hewitt-savage teoremidir. Bunun ispatı yalnızca her $\{Y \le y\}$ olayının olasılığının $0$ ya da $1$ olmasını kullanır.

Madde 2'nin ikinci iddiası için $S_n = X_1 + S'_n$ yazın, burada $S'_n = X_2 + \cdots + X_n$. $(X_2, X_3, \ldots)$ dizisi $(X_1, X_2, \ldots)$ ile aynı dağılıma sahiptir, bu yüzden hemen hemen kesin olarak $\limsup_n S'_n = c$ olur. $c$ sonluysa $c = \limsup_n S_n = X_1 + c$ olur ve hemen hemen kesin olarak $X_1 = 0$ çıkar. Dolayısıyla $c$ sonlu değildir.

Madde 3 için, $-S_n$ yürüyüşünün adımları aynı dağılıma sahiptir, bu yüzden $\limsup_n (-S_n) = -\liminf_n S_n$ aynı $c$ sabit değerine sahiptir. $c = -\infty$ ise $\liminf_n S_n = +\infty$ olur ve bu $\limsup_n S_n = -\infty$'dan büyüktür. Bu imkânsızdır, dolayısıyla $c = +\infty$ ve $\liminf_n S_n = -c = -\infty$ olur.
:::

$\pm 1$ adımlı [[simple-random-walk|basit rastgele yürüyüş]] için madde 3, yürüyüşün her düzeyin üstüne ve altına sonsuz kez çıktığını söyler. $\pm 1$ adımlı bir yürüyüş $0$'ın üzerinden atlayamaz, bu yüzden olasılık $1$ ile $0$'ı sonsuz kez ziyaret eder. Bu, P1, Bölüm 12'deki yürüyüşün yinelenmesidir ve ispatı yolları saymaz. $p = 0.6$ için güçlü yasa $S_n / n \to 0.2$ verir, bu yüzden $S_n \to \infty$ olur ve yürüyüş $0$'ı yalnızca sonlu çoklukta ziyaret eder.

::: pitfall pit:indep-ever-returns (Bir yürüyüş hakkındaki her sorunun cevabı 0 ya da 1 değildir)
“Yürüyüş en az bir kez $0$'a döner” olayının olasılığı, @ex:indep-walk-returns örneğinde olduğu gibi, $p = 0.6$ için $0.8$'dir. Bu olay değiştirilebilir değildir. $3$ numaralı yerden itibaren $+1$ olan $+1, -1, +1, +1, +1, \ldots$ adımları, $2$ anında $0$'a dönmüş bir yürüyüş verir. $2$ ve $3$ numaralı yerleri değiştirin: $+1, +1, -1, +1, +1, \ldots$ adımları $1, 2, 1, 2, 3, \ldots$ toplamlarını verir ve yürüyüş hiç geri dönmez. 0-1 yasaları bu olay hakkında bir şey söylemez.
:::

::: check chk:indep-hewitt-savage
1. $\{S_n = 0 \text{ olacak biçimde bir } n \ge 100\}$ değiştirilebilir bir olay mıdır? $\{S_n = 0 \text{ olacak biçimde sonsuz çoklukta } n\}$ değiştirilebilir bir olay mıdır?
2. Adımlar $\{-1, 0, 1\}$ üzerinde düzgün olsun. @prop:indep-walk-return-01, $\limsup_n S_n$ hakkında ne söyler?
3. @thm:indep-hewitt-savage ispatının Adım 2'sinde permütasyon neden yalnızca $1$ numaralı yeri $n + 1$ numaralı yere taşımakla kalmayıp bütün blokları değiş tokuş etmelidir?
:::
