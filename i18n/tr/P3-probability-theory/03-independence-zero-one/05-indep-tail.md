---
title: Kuyruk olayları ve Kolmogorov 0-1 yasası
source: content/P3-probability-theory/03-independence-zero-one/05-indep-tail.md
source_hash: "86af4752"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önceki kısımda her sorunun cevabı $0$ ya da $1$ idi: sonsuz sayıda serinin ortaya çıkması olasılık $1$ ile ya da olasılık $0$ ile gerçekleşir ve $L_n / \log_2 n$ olasılık $1$ ile $1$'e yakınsar. Bu olaylardan hiçbiri ilk birkaç atış değişince değişmez. Bu kısım, böyle olayların olasılığının her zaman $0$ ya da $1$ olduğunu gösterir.

::: example ex:indep-change-start (İlk atışları değiştirin)
Tohum $3$ ile adil atışlardan oluşan bir dizi alın. İlk $8$ atışının her birini değiştirerek, yani yazıyı tura, turayı yazı yaparak ondan ikinci bir dizi yapın. $8$ numaralı yerden sonra iki dizi aynıdır. İlk $n$ atıştaki tura sayıları en çok $8$ kadar farklıdır, bu yüzden tura sıklıkları en çok $8/n$ kadar farklıdır. Dolayısıyla birinci dizinin sıklığı, ancak ve ancak ikincinin sıklığı $\frac12$'ye yakınsıyorsa $\frac12$'ye yakınsar.

Dizinin uzak ucu hakkındaki her soru için aynısı geçerlidir. Sonsuz sayıda $10$ turalık seri var mı? Atışlara göre $X_n = \pm 1$ olmak üzere $\sum_n X_n / n$ yakınsıyor mu? En uzun seri $L_n$ için $L_n / \log_2 n \to 1$ oluyor mu? İki dizi için her cevap aynıdır. “İlk atış tura mı?” ya da “ilk $100$ atıştaki tura sayısı çift mi?” gibi bir sorunun cevabı farklı olabilir.
:::

@fig:indep-tail içindeki resim, yalnızca ilk $8$ atışı farklı olan iki diziyi ve onların tura sıklıklarını gösterir.

::: figure fig:indep-tail {fig=p3-indep-tail width=1.0 panels=2}
(a) Tohum $3$ ile yapılan iki atış dizisinin ilk $40$ yeri. İkinci satırın ilk $8$ atışı değiştirilmiştir ve $8$ numaralı yerden sonra birinci satırla aynıdır. (b) Her iki dizinin ilk $n$ atışındaki tura sıklığı, $n \le 2000$ için. İki eğri en çok $8/n$ kadar farklıdır ve birleşir.
:::

## Kuyruk σ-cebiri

$X_1, X_2, \ldots$ rastgele değişkenler olsun. $\sigma(X_{n+1}, X_{n+2}, \ldots)$ σ-cebiri, $X_1, \ldots, X_n$'ye bağlı olmayan olayları içerir. Bu σ-cebirlerin hepsinde bulunan bir olay, dizinin hiçbir sonlu parçasına bağlı değildir.

::: definition def:indep-tail (Kuyruk σ-cebiri)
$X_1, X_2, \ldots$ dizisinin **kuyruk σ-cebiri** (tail σ-algebra) şudur:
$$ \mathcal{T} = \bigcap_{n \ge 1} \sigma(X_{n+1}, X_{n+2}, \ldots) . $$
$\mathcal{T}$'nin bir olayına **kuyruk olayı** (tail event) denir. $\mathcal{T}$ için ölçülebilir ve değerleri $[-\infty, \infty]$ içinde olan bir rastgele değişkene kuyruk değişkeni denir. $\mathcal{F}_1, \mathcal{F}_2, \ldots$ σ-cebirleri dizisi için kuyruk σ-cebiri $\bigcap_n \sigma\big( \bigcup_{k > n} \mathcal{F}_k \big)$'dir.
:::

σ-cebirlerin kesişimi bir σ-cebirdir, bu yüzden $\mathcal{T}$ bir σ-cebirdir. Gerçek değerli rastgele değişkenlerden oluşan bir dizinin kuyruk olaylarından ve kuyruk değişkenlerinden bazıları şunlardır:

1. $\{\lim_n X_n \text{ var}\}$, ayrıca $\limsup_n X_n$ ve $\liminf_n X_n$. Her $n$ için $\limsup_k X_k = \limsup_k X_{n+k}$, $X_{n+1}, X_{n+2}, \ldots$ değişkenlerinin bir fonksiyonudur.
2. $\{\sum_n X_n \text{ yakınsar}\}$, çünkü yakınsama ilk $n$ terime bağlı değildir. Serinin toplamı bir kuyruk değişkeni değildir: $X_1$ değişince toplam da değişir.
3. $\{\frac1n (X_1 + \cdots + X_n) \to 0\}$ ve $\limsup_n \frac1n (X_1 + \cdots + X_n)$. İlk $k$ terim $\frac1n (X_1 + \cdots + X_k)$ kadar katkı yapar ve bu $0$'a yakınsar.
4. $A_n \in \sigma(X_n)$ olayları için $\limsup_n A_n = \{A_n \text{ sonsuz kez}\}$. Daha genel olarak, sabit bir $r$ için $A_n \in \sigma(X_n, \ldots, X_{n + r})$ olabilir.

@ex:indep-run-events örneğindeki $A_n$ seri olayları, $n$'de başlayan $[n, n + r_n - 1]$ pencerelerini kullanır. Bu yüzden $\bigcup_{k \ge n} A_k$, $\sigma(X_n, X_{n+1}, \ldots)$ içindedir ve $\limsup_k A_k = \bigcap_n \bigcup_{k \ge n} A_k$ atışların bir kuyruk olayıdır.

## Kolmogorov 0-1 yasası

Sıradaki teorem **Kolmogorov 0-1 yasası**dır (Kolmogorov's 0-1 law). Bu yasa, yukarıdaki seri olaylarının ve bağımsız değişkenlerin bütün kuyruk olaylarının kesin ya da imkânsız olduğunu söyler.

::: theorem thm:indep-kolmogorov-01 (Kolmogorov 0-1 yasası)
$X_1, X_2, \ldots$ bağımsız rastgele elemanlar olsun. O zaman her kuyruk olayı $A$ için $\mathbb{P}(A) = 0$ ya da $\mathbb{P}(A) = 1$ olur. Aynısı, bağımsız $\mathcal{F}_1, \mathcal{F}_2, \ldots$ σ-cebirlerinin kuyruk σ-cebiri için de geçerlidir.
:::

::: proof
Plan, $\mathcal{T}$'nin kendisinden bağımsız olduğunu göstermektir. O zaman bir kuyruk olayı $A$ için $\mathbb{P}(A) = \mathbb{P}(A \cap A) = \mathbb{P}(A)^2$ olur ve $\mathbb{P}(A)$ sayısı $0$ ya da $1$'dir.

1. $n$'yi sabitleyin. $\mathcal{G}_n = \sigma(X_1, \ldots, X_n)$ ve $\sigma(X_{n+1}, X_{n+2}, \ldots)$ σ-cebirleri, $\{1, \ldots, n\}$ ve $\{n + 1, n + 2, \ldots\}$ blokları için @thm:indep-grouping gereğince bağımsızdır. İkincisi $\mathcal{T}$'yi içerir, bu yüzden $\mathcal{G}_n$ ve $\mathcal{T}$ bağımsızdır.
2. $\mathcal{P} = \bigcup_n \mathcal{G}_n$ birleşimi bir π-sistemidir, çünkü $\mathcal{G}_n$ artar: $\mathcal{P}$'nin iki olayı aynı bir $\mathcal{G}_n$ içinde yer alır ve kesişimleri de öyledir. Adım 1 gereğince $\mathcal{P}$ ve $\mathcal{T}$ sınıfları bağımsızdır. @thm:indep-pi-system gereğince $\sigma(\mathcal{P}) = \sigma(X_1, X_2, \ldots)$ ve $\mathcal{T}$ bağımsızdır.
3. $\mathcal{T} \subseteq \sigma(X_1, X_2, \ldots)$. Bu yüzden her $A \in \mathcal{T}$ kendisinden bağımsızdır.

$\mathcal{F}_k$ σ-cebirleri için aynı ispat, $\mathcal{G}_n$ yerine $\sigma(\mathcal{F}_1 \cup \cdots \cup \mathcal{F}_n)$ alınarak işler.
:::

Böylece karşılıklı bağımsız olaylar için Borel ve Cantelli'nin ikinci lemması, hesap gerektirmeyen daha zayıf bir biçime sahip olur: $\mathbb{P}(\limsup A_n)$ sayısı $0$ ya da $1$'dir. 0-1 yasası hangisi olduğunu söylemez. Bu, lemmaların, güçlü yasanın ya da bir sonraki bölümün işidir.

::: proposition prop:indep-tail-constant (Kuyruk değişkenleri sabittir)
$Y$, bağımsız bir dizinin değerleri $[-\infty, \infty]$ içinde olan bir kuyruk değişkeni olsun. O zaman hemen hemen kesin olarak $Y = c$ olacak şekilde bir $c \in [-\infty, \infty]$ sabiti vardır.
:::

::: proof
Her $y \in \mathbb{R}$ için $\{Y \le y\}$ olayı bir kuyruk olayıdır, bu yüzden $F(y) = \mathbb{P}(Y \le y)$ sayısı $0$ ya da $1$'dir. $F$ fonksiyonu azalmayandır. $c = \inf\{y \in \mathbb{R} : F(y) = 1\}$ alın, $\inf \varnothing = \infty$ olsun. $c$ sonluysa $y < c$ için $F(y) = 0$ ve $y > c$ için $F(y) = 1$ olur. Böylece her $k$ için $\mathbb{P}(Y \le c - 1/k) = 0$ ve $\mathbb{P}(Y \le c + 1/k) = 1$ olur ve süreklilikle $\mathbb{P}(Y < c) = 0$ ve $\mathbb{P}(Y \le c) = 1$ bulunur. Yani hemen hemen kesin olarak $Y = c$. $c = \infty$ ise her $k$ için $\mathbb{P}(Y \le k) = 0$ olur ve hemen hemen kesin olarak $Y = \infty$ olur. $c = -\infty$ ise her $k$ için $\mathbb{P}(Y \le -k) = 1$ olur ve hemen hemen kesin olarak $Y = -\infty$ olur.
:::

Bağımsız bir dizi için $\limsup_n X_n$ ve $\limsup_n \frac1n (X_1 + \cdots + X_n)$ sabittir. Bunların her biri $\pm \infty$ olabilir. @prop:indep-longest-run önermesindeki en uzun seri, limitin var olduğu yerde $\lim_n L_n / \log_2 n$ kuyruk değişkenini verir ve önerme yalnızca bunun bir sabit olduğunu söyler. Lemmalar bu sabitin $1$ olduğunu söyler.

## Rastgele bir kuvvet serisinin yarıçapı

Bir $\sum_n a_n z^n$ kuvvet serisinin yakınsaklık yarıçapı, Cauchy ve Hadamard formülü gereğince $R = 1 / \limsup_n |a_n|^{1/n}$'dir ([[radius-of-convergence|yakınsaklık yarıçapı]]). Rastgele $X_n$ katsayıları için yarıçap, yukarıdaki listenin madde 1'indeki gibi dizinin bir kuyruk değişkenidir. Bu yüzden $X_n$ bağımsızsa bütün örnekler aynı yarıçapı verir. Bir simülasyon ve bir hesap hangisi olduğunu gösterir.

::: example ex:indep-radius (Normal katsayılar)
$X_1, X_2, \ldots$ bağımsız standart normal değişkenler olsun. Program yarıçapı, terimlerin son yarısının en büyüğü olan $R_N = 1 / \max_{N/2 < j \le N} |X_j|^{1/j}$ ile kestirir. $N = 10^4$ ve $101$ ile $120$ arasındaki yirmi tohum için kestirimler $0.9997$ ile $0.9998$ arasındadır. Resim, yirmi örnek için $R_N$ değerini $\log_{10} N$'ye karşı gösterir.
:::

```go file=examples/P3/zeroone/zeroone.go region=radius
best := 0.0
for j := 1; j <= nmax; j++ {
    x := math.Abs(rng.NormFloat64())
    if 2*j > nmax {
        best = max(best, math.Log(x)/float64(j)) // log |X_j|^{1/j}
    }
}
return math.Exp(-best)
```

@fig:indep-radius içindeki resim, yirmi örnek için $R_N$ kestirimini gösterir.

::: figure fig:indep-radius {fig=p3-indep-radius width=0.8}
Bağımsız standart normal katsayılı $\sum_n X_n z^n$ serisinin yakınsaklık yarıçapının $R_N$ kestirimi, yirmi örnek için $\log_{10} N$'ye karşı. Küçük $N$ için örnekler dağınıktır ve hepsi $1$ yarıçapına yakınsar.
:::

::: proposition prop:indep-radius (Rastgele bir kuvvet serisinin yarıçapı)
$X_1, X_2, \ldots$ ortak bir dağılıma sahip bağımsız değişkenler olsun ve hemen hemen kesin olarak $0$ olmasınlar. $R$, $\sum_n X_n z^n$ serisinin yakınsaklık yarıçapı olsun.

1. $\mathbb{E}[\log^+ |X_1|] < \infty$ ise hemen hemen kesin olarak $R = 1$.
2. $\mathbb{E}[\log^+ |X_1|] = \infty$ ise hemen hemen kesin olarak $R = 0$.

Burada $\log^+ t = \max(\log t, 0)$.
:::

::: proof
Madde 1 için hemen hemen kesin olarak $\limsup_n |X_n|^{1/n} = 1$ olduğunu gösteririz. $\varepsilon > 0$ sabitleyin ve $Z = \log^+ |X_1| / \varepsilon$ alın. $t \le n$ için $\mathbb{P}(Z > n) \le \mathbb{P}(Z > t)$ olur, bu yüzden beklenen değer için kuyruk formülü (@prop:fub-tail-formula, Bölüm 2'de kullanıldı) şunu verir:
$$ \sum_{n \ge 1} \mathbb{P}\big( |X_n| > e^{\varepsilon n} \big) = \sum_{n \ge 1} \mathbb{P}(Z > n) \le \int_0^\infty \mathbb{P}(Z > t) \, dt = \mathbb{E}[Z] < \infty . $$
Birinci lemma gereğince hemen hemen kesin olarak yeterince büyük bütün $n$ için $|X_n| \le e^{\varepsilon n}$ olur, yani $\limsup_n |X_n|^{1/n} \le e^{\varepsilon}$. Her $k$ için $\varepsilon = 1/k$ alın: limsup en çok $1$'dir. Öbür sınır için, $X_1$ hemen hemen kesin olarak $0$ olmadığından $p = \mathbb{P}(|X_1| > \delta) > 0$ olacak şekilde bir $\delta > 0$ vardır. $\{|X_n| > \delta\}$ olayları bağımsızdır ve olasılıklarının toplamı $\infty$'dur. İkinci lemma gereğince sonsuz sayıda $n$ için $|X_n| > \delta$ olur ve bu $n$ değerleri için $|X_n|^{1/n} > \delta^{1/n} \to 1$. Yani limsup en az $1$'dir.

Madde 2 için $K > 0$ sabitleyin ve $Z = \log^+ |X_1| / K$ alın. O zaman $\mathbb{E}[Z] = \infty$. Şimdi $t \ge n$ için $\mathbb{P}(Z > n) \ge \mathbb{P}(Z > t)$ olur, bu yüzden $\sum_{n \ge 0} \mathbb{P}(Z > n) \ge \int_0^\infty \mathbb{P}(Z > t) \, dt = \infty$. İkinci lemma gereğince hemen hemen kesin olarak sonsuz sayıda $n$ için $|X_n| > e^{K n}$ olur. Yani her $K$ için $\limsup_n |X_n|^{1/n} \ge e^K$ ve $R = 0$.
:::

Standart normal dağılım için $\mathbb{E}[\log^+ |X_1|] \le \mathbb{E}|X_1| < \infty$ olur, bu yüzden simülasyonun gösterdiği gibi $R = 1$. Cauchy dağılımı da beklenen değeri olmadığı hâlde $R = 1$ verir. $t \ge e$ için $\mathbb{P}(|X_1| > t) = 1 / \log t$ kuyruğuna sahip bir dağılım $R = 0$ verir (@exr:indep-radius-laws).

::: check chk:indep-tail
1. Bunlardan hangileri bir $X_1, X_2, \ldots$ dizisinin kuyruk olayıdır: $\{X_n > 0 \text{ şu değerlerin hepsi için: } n\}$; $\{X_n > 0 \text{ yeterince büyük şu değerlerin hepsi için: } n\}$; $\{\sup_n X_n < 1\}$; $\{\sum_n X_n^2 < \infty\}$?
2. Tek bir $X$ rastgele değişkeni için her $n$'de $X_n = X$ olsun. Kuyruk σ-cebiri nedir? Bu neden 0-1 yasasıyla çelişmez?
3. $A_n$ bağımsız olaylar olsun. 0-1 yasasıyla ve lemmaları kullanmadan, $\mathbb{P}(A_n \text{ sonsuz kez})$ sayısının $0$ ya da $1$ olduğunu gösterin.
:::
