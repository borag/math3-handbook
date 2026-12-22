---
title: Çözümler
source: content/P3-probability-theory/04-strong-law/solutions.md
source_hash: "236e476c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:slaw-random-series
1. $\operatorname{Var}(\varepsilon_k / k^a) = k^{-2a}$ ve $\sum_k k^{-2a}$ ancak ve ancak $2a > 1$ ise, yani $a > \frac12$ ise sonludur.
2. $\mathbb{E}[X_k] = 0$ ve $\operatorname{Var}(X_k) = \mathbb{E}[X_k^2] = 2^{2k} \cdot 2^{-k} = 2^k$ olur, bu yüzden varyanslar toplamı $\infty$ olur. Ama $\sum_k \mathbb{P}(X_k \ne 0) = \sum_k 2^{-k} = 1 < \infty$ olduğundan, @thm:borel-cantelli-first gereğince hemen hemen kesin olarak $X_k$'lerin yalnızca sonlu sayıda tanesi $0$'dan farklıdır. Seri hemen hemen kesin yakınsar, nitekim @ex:slaw-rare-terms de bunu doğrular.
3. Bir kuyruk değişkeni, sonlu sayıda terim değişince değişmez. $\varepsilon_1$ işaret değiştirince $S$ toplamı $2$ kadar değişir, bu yüzden $S$ bir kuyruk değişkeni değildir. Serinin yakınsaması olayı ise sonlu sayıda terim değişince değişmez. Ayrıca @thm:indep-kolmogorov-01 gereğince bir kuyruk değişkeni hemen hemen kesin sabittir ve $S$'nin varyansı $\pi^2/6$'dır.
:::

::: answer chk:slaw-maximal
1. İlk iki işaret $\frac12$ olasılıkla aynıdır ve bu durumda $|S_2| = 2$ olur. Aksi hâlde $S_2 = 0$ olur ve ancak ve ancak üçüncü ve dördüncü işaretler aynıysa $|S_4| = 2$ olur; bunun olasılığı $\frac12$'dir. Demek ki olasılık $\frac12 + \frac14 = \frac34$ olur. Kolmogorov sınırı $4 / 2^2 = 1$'dir.
2. Bağımsızlık, @thm:indep-grouping aracılığıyla $\mathbb{E}[S_k \mathbf{1}_{A_k} (S_n - S_k)] = \mathbb{E}[S_k \mathbf{1}_{A_k}] \, \mathbb{E}[S_n - S_k]$ verir. Ortalamanın $0$ olması ikinci çarpanı $0$ yapar ve sonunda $\mathbb{E}[S_n^2] = \operatorname{Var}(S_n)$ elde edilir.
3. Burada $|X_k| \le c = 1$, $\lambda = 4$ ve $\operatorname{Var}(S_{100}) = 100$ olduğundan sınır $(4 + 1)^2 / 100 = \frac14$ olur.
:::

::: answer chk:slaw-variance-series
1. Varyanslar $1/(n \log^2 n)$ ve $1/(n \log n)$'dir. İntegral testine göre birinci toplam sonlu, ikincisi sonsuzdur, çünkü $\int dx / (x \log^2 x) = -1/\log x$ ve $\int dx / (x \log x) = \log \log x$. @prop:slaw-rademacher gereğince birinci seri hemen hemen kesin yakınsar, ikincisi hemen hemen kesin ıraksar.
2. $\mathbb{P}(|S_n - S_m| > \varepsilon)$ için bir sınır her $n$'yi tek tek denetler. Bu, olasılıkta yakınsaklığı verir, hemen hemen her yolun yakınsamasını vermez: bir yol, sonsuza giden zamanlarda bandın dışına çıkabilir. Maksimal eşitsizlik $m$ ile $n$ arasındaki bütün $k$'leri aynı anda denetler ve yolun Cauchy özelliğini bu verir.
3. $X_n = 1/n + Z_n$ yazın, $Z_n = X_n - 1/n$ olsun. $Z_n$'ler bağımsızdır, ortalamaları $0$'dır ve $\sum_n \operatorname{Var}(Z_n) = \sum_n 1/n^2 < \infty$ olduğundan $\sum_n Z_n$ hemen hemen kesin yakınsar. $\sum_n 1/n = \infty$ olduğundan $\sum_n X_n$ serisi hemen hemen kesin olarak sonsuza ıraksar.
:::

::: answer chk:slaw-three-series
1. $c = 1$ alın. (i) $\sum_n \mathbb{P}(X_n > 1) = \sum_n e^{-n^2} < \infty$. (ii) $0 \le \mathbb{E}[Y_n] \le \mathbb{E}[X_n] = 1/n^2$. (iii) $\operatorname{Var}(Y_n) \le \mathbb{E}[X_n^2] = 2/n^4$. Üçü de yakınsar, bu yüzden $\sum_n X_n$ hemen hemen kesin yakınsar. Doğrudan: $X_n$'ler negatif değildir ve @prop:mct-series gereğince $\mathbb{E}[\sum_n X_n] = \sum_n 1/n^2 < \infty$ olduğundan hemen hemen kesin olarak $\sum_n X_n < \infty$ olur.
2. $\mathbb{P}(|X_n| > 2) \le \mathbb{P}(|X_n| > 1)$ olduğundan, $c = 2$ için (i) serisi en çok $c = 1$ için (i) serisi kadardır.
3. $c = \frac12$ alın. O zaman (i) $\sum_n 1/n^2 < \infty$ olur ve $Y_n = 0$ olduğundan (ii) ile (iii) $0$'dır. Seri hemen hemen kesin yakınsar. Lemma ile: $\sum_n \mathbb{P}(X_n \ne 0) < \infty$ olduğundan, @thm:borel-cantelli-first gereğince terimlerin yalnızca sonlu sayıda tanesi $0$'dan farklıdır.
:::

::: answer chk:slaw-kolmogorov
1. $\sum_n (-1)^n / n$ yakınsar, bu yüzden $\frac1n \sum_{k \le n} (-1)^k \to 0$ olur. Bunu doğrudan görmek kolaydır: toplam $0$ ya da $-1$'dir.
2. Evet. $\sum_n \operatorname{Var}(X_n) / n^2 = \sum_n n^{-3/2} < \infty$ olduğundan @thm:slaw-kolmogorov uygulanır.
3. Adım 2 sabit bir $c$ düzeyiyle yine çalışır: varyanslar en çok $c^2$'dir. Adım 1 bozulur. Hemen hemen kesin olarak $|X_1| \le c$ olmadıkça $\sum_n \mathbb{P}(|X_n| > c) = \infty$ olur, yani $X_n \ne Y_n$ sonsuz kez gerçekleşir. $X_k - Y_k$ ortalamaları $0$'a yakınsamaz ve limitlerini bulmak için sınırsız $X_k \mathbf{1}\{|X_k| > c\}$ değişkenleri için güçlü yasa gerekir, ki ispatlamak istediğimiz de budur. $n$ düzeyi ise $\sum_n \mathbb{P}(|X_n| > n) \le \mathbb{E}[|X_1|]$ toplamını sonlu yapar.
:::

::: answer chk:slaw-converse
1. $\mathbb{E}[X] = \sum_k 2^k \cdot 2^{-k} = \infty$ ve $X \ge 0$ olduğundan hemen hemen kesin olarak $S_n / n \to \infty$ olur.
2. $\mathbb{E}[|X|] = \int_0^\infty \mathbb{P}(|X| > x) \, dx = 1 + \int_1^\infty dx / x = \infty$. @thm:slaw-converse gereğince $\limsup_n |S_n| / n = \infty$ olur, yani $S_n / n$'nin sonlu bir limiti yoktur. Sonsuza ya da eksi sonsuza da ıraksamaz. $\{S_n / n \to \infty\}$ olayı sonlu sayıda terimin permütasyonuyla değişmez, bu yüzden olasılığı @thm:indep-hewitt-savage gereğince $0$ ya da $1$'dir. Simetri nedeniyle olasılığı $\{S_n / n \to -\infty\}$ olayınınkiyle aynıdır ve bu iki olay ayrıktır. Demek ki ikisinin de olasılığı $0$'dır.
3. @thm:borel-cantelli-second için $A_n = \{|X_n| > C n\}$ olaylarının bağımsız olması gerekir. Değişkenlerin aynı dağılımlı olması $\mathbb{P}(A_n) = \mathbb{P}(Y > n)$ verir.
:::

::: answer chk:slaw-uses
1. Ortalama aralık $10$ dakikadır ve $1000$ saat $60\,000$ dakikadır. @prop:slaw-renewal gereğince yaklaşık $60\,000 / 10 = 6000$ otobüs gelir.
2. Soldan limitler gereklidir. $0$'da bir atom varsa bir ızgara noktası $x_j$ $0$ olabilir ve $x_j$'nin biraz altındaki $x$ için sınır $F_n(x_j-)$ kullanır. $0$'a yakın $x < 0$ için $F_n(x)$ değerleri, atomu içeren $F_n(0)$ ile denetlenmez.
3. $H = \frac12 \log_2 2 + \frac14 \log_2 4 + \frac14 \log_2 4 = \frac12 + \frac12 + \frac12 = 1.5$ olur, yani harf başına $1.5$ bit.
:::

## Alıştırmalar

::: solution exr:slaw-two-variances
1. Terimler bağımsızdır ve ortalamaları $0$'dır, bu yüzden $\operatorname{Var}(S_n) = \sum_{k \le n} 1/k^2$ ve $\operatorname{Var}(T_n) = \sum_{k \le n} 1/k$ olur. $n = 100$ için bunlar $1.6350$ ve $5.1874$'tür.
2. $\operatorname{Var}(S_n) \to \pi^2/6 = 1.6449$ ve $\operatorname{Var}(T_n) \to \infty$ ($\log n$ gibi). @fig:slaw-opening içindeki resimde (a) panelindeki yollar sınırlı bir yayılım korur, (b) panelindekiler ise gitgide daha çok yayılır.
:::

::: solution exr:slaw-maximal-five
1. $\lambda = 2$ için: ilk iki işaret aynıysa $|S_2| = 2$ olur. Aksi hâlde $S_2 = 0$ olur ve üçüncü ile dördüncü işaretler aynıysa yol dördüncü adımda $\pm 2$'ye ulaşır. Farklıysa $S_4 = 0$ ve $|S_5| = 1$ olur. Demek ki olasılık $\frac12 + \frac14 = \frac34$'tür. $\lambda = 3$ için: $S_k$'nin paritesi $k$'nin paritesi olduğundan yol $\pm 3$'e ilk kez $k = 3$ ya da $k = 5$'te ulaşır. $k = 3$'te bunun için üç işaretin eşit olması gerekir, olasılığı $\frac14$'dir. Aksi hâlde yol $k = 4$'te $\pm 2$'de olmalı ve dışarı doğru adım atmalıdır. $|S_4| = 2$ olup $\pm 3$'e henüz ulaşmamış yollar, dört işaretin üçü eşit olup ilk üçü eşit olmayanlardır, yani $16$ yoldan $6$'sıdır. Bunların yarısı dışarı adım atar, dolayısıyla olasılık $\frac14 + \frac{6}{16} \cdot \frac12 = \frac{7}{16} = 0.4375$ olur.
2. Sınır $5/\lambda^2$'dir: $\lambda = 2$ için $\frac54$ (bu hiçbir şey söylemez), $\lambda = 3$ için $\frac59 = 0.556$, oysa gerçek değer $0.4375$'tir.
:::

::: solution exr:slaw-power-06
$\sum_n \operatorname{Var}(\varepsilon_n / n^{0.6}) = \sum_n n^{-1.2} < \infty$ olduğundan @thm:slaw-variance-series gereğince $\sum_n \varepsilon_n / n^{0.6}$ hemen hemen kesin yakınsar. $n^{0.4}$ için $\sum_n n^{-0.8} = \infty$ olduğundan seri @prop:slaw-rademacher gereğince hemen hemen kesin ıraksar.
:::

::: solution exr:slaw-uniform-power
Seri ancak ve ancak $a > \frac12$ ise hemen hemen kesin yakınsar. $c = 1$ alın. O zaman $|X_n| \le n^{-a} \le 1$ olur, yani $Y_n = X_n$ ve (i) $0$'dır. Dağılım simetriktir, bu yüzden (ii) $0$'dır. (iii) için $\operatorname{Var}(X_n) = \frac13 n^{-2a}$ olur ve $\sum_n n^{-2a}$ ancak ve ancak $a > \frac12$ ise yakınsar. @thm:slaw-three-series gereğince seri $a > \frac12$ için hemen hemen kesin yakınsar, $a \le \frac12$ için hemen hemen kesin ıraksar.
:::

::: solution exr:slaw-biased-signs
1. $\mathbb{E}[X_n] = n^{-a} \big( \frac12 (1 + n^{-b}) - \frac12 (1 - n^{-b}) \big) = n^{-a-b}$ ve $\operatorname{Var}(X_n) = n^{-2a} - n^{-2a-2b} = n^{-2a}(1 - n^{-2b})$.
2. $c = 1$ alın. $|X_n| \le 1$ olduğundan (i) $0$'dır ve $Y_n = X_n$ olur. (ii) serisi $\sum_n n^{-a-b}$'dir ve ancak ve ancak $a + b > 1$ ise yakınsar. $n \ge 2$ için $1 - 2^{-2b} \le 1 - n^{-2b} \le 1$ olduğundan (iii) ancak ve ancak $\sum_n n^{-2a}$ yakınsarsa, yani $a > \frac12$ ise yakınsar. @thm:slaw-three-series gereğince seri ancak ve ancak ikisi birden sağlanırsa hemen hemen kesin yakınsar.
3. $a = 0.6$ için seri ancak ve ancak $b > 0.4$ ise yakınsar.
:::

::: solution exr:slaw-kronecker-weights
1. @lem:slaw-kronecker içinde artarak sonsuza ıraksayan $b_n = n$ dizisini alın.
2. $1/\log(n+1) \to 0$ olduğundan ortalamalar, @lem:slaw-kronecker ispatının son adımındaki gibi $0$'a yakınsar. Ama $\sum_n 1/(n \log(n+1))$ integral testine göre ıraksar, çünkü $\int dx / (x \log x) = \log \log x$.
3. $x_1 = 1$ ve $n \ge 2$ için $x_n = 0$ alın. O zaman $\sum_n x_n / b_n = 1$ yakınsar ve her $n$ için $\sum_{k \le n} x_k = 1$ olur. İspat, ilk $K$ terimin $b_K / b_n$ ağırlığını küçültmek için $b_n \to \infty$ olmasını kullanır.
:::

::: solution exr:slaw-renewal-exponential
1. $N_t \ge n$, $n$'inci yenilemenin $t$ anına kadar gelmesi demektir, yani $T_1 + \cdots + T_n \le t$. Toplamın dağılımı şekil parametresi $n$ olan gama dağılımıdır ve kısmi integrasyon şunu verir:
$$ \mathbb{P}(T_1 + \cdots + T_n \le t) = 1 - \sum_{j < n} e^{-t} \frac{t^j}{j!} . $$
Böylece $\mathbb{P}(N_t = n) = \mathbb{P}(N_t \ge n) - \mathbb{P}(N_t \ge n + 1) = e^{-t} t^n / n!$ olur, bu da ortalaması $t$ olan Poisson dağılımıdır.
2. $\mathbb{E}[N_t / t] = 1$ ve $\operatorname{Var}(N_t / t) = t / t^2 = 1/t$. $t = 10^2, \ldots, 10^5$ için standart sapmalar $0.1$, $0.032$, $0.01$ ve $0.0032$'dir. Simülasyondaki $0.2$, $0.054$, $0.019$ ve $0.002$ sapmaları bu büyüklüktedir: yaklaşık $2$, $1.7$, $1.9$ ve $0.6$ standart sapma.
3. @prop:slaw-infinite-mean gereğince hemen hemen kesin olarak $S_n / n \to \infty$ olur. @prop:slaw-renewal ispatındaki gibi $S_{N_t} \le t$ olur, dolayısıyla $N_t \to \infty$ iken $t / N_t \ge S_{N_t} / N_t \to \infty$ olur. $N_t$ sınırlı kalırsa $N_t / t \to 0$ hemen görülür.
:::

::: solution exr:slaw-not-necessary
1. $\mathbb{E}[X_n] = n^2 \cdot \frac{1}{2n^2} - n^2 \cdot \frac{1}{2n^2} = 0$ ve $\operatorname{Var}(X_n) = n^4 \cdot \frac{1}{n^2} = n^2$. Dolayısıyla $\sum_n \operatorname{Var}(X_n) / n^2 = \sum_n 1 = \infty$.
2. $\sum_n \mathbb{P}(X_n \ne 0) = \sum_n 1/n^2 < \infty$ olduğundan @thm:borel-cantelli-first gereğince hemen hemen kesin olarak $X_n$'lerin yalnızca sonlu sayıda tanesi $0$'dan farklıdır. O zaman $S_n$ büyük $n$ için sabittir ve $S_n / n \to 0$ olur.
:::

::: solution exr:slaw-cauchy-median
1. $F$ Cauchy dağılım fonksiyonu olsun. Yoğunluğu $0$'da pozitiftir, bu yüzden $F(\varepsilon) > \frac12$ olur. Göstergeler için güçlü yasa gereğince, $k \le n$ için $X_k \le \varepsilon$ olan $X_k$'lerin oranı hemen hemen kesin olarak $F(\varepsilon)$'a yakınsar, yani büyük $n$ için $\frac12$'den fazladır. $M_n > \varepsilon$ ise değerlerin en az yarısı $M_n > \varepsilon$ değerinden büyük ya da ona eşittir ve yarıdan fazlası en çok $\varepsilon$'dur. Bu iki küme ayrık olduğundan bu imkânsızdır. Demek ki büyük $n$ için $M_n \le \varepsilon$.
2. Aynı biçimde $F(-\varepsilon) < \frac12$ olduğundan büyük $n$ için $M_n \ge -\varepsilon$ olur. $j = 1, 2, \ldots$ için $\varepsilon = 1/j$ alın. İspat yalnızca her $\varepsilon > 0$ için $F(-\varepsilon) < \frac12 < F(\varepsilon)$ olduğunu kullandı. Yoğunluk $0$ yakınında pozitif ve dağılım simetrik olduğundan bu sağlanır.
:::

::: solution exr:slaw-st-petersburg
1. $X \le 2^m$ iken $\min(X, 2^m) = X$, aksi hâlde $2^m$'dir. Bu yüzden şu geçerlidir:
$$ \mathbb{E}[\min(X, 2^m)] = \sum_{k \le m} 2^k \cdot 2^{-k} + 2^m \, \mathbb{P}(X > 2^m) = m + 2^m \cdot 2^{-m} = m + 1 . $$
2. @prop:slaw-infinite-mean ispatı $M = 2^m$ ile hemen hemen kesin olarak $\liminf_n S_n / n \ge \mathbb{E}[\min(X_1, 2^m)] = m + 1$ verir.
3. $n$ oyundan sonraki net kazanç $S_n - n f = n (S_n / n - f)$ olur. $m + 1 > f + 1$ olacak biçimde $m$ seçin. O zaman büyük $n$ için $S_n / n - f > 1$ olur, yani net kazanç büyük $n$ için en az $n$'dir.
:::

::: solution exr:slaw-hajek-renyi
1. $\sigma_k^2 = \operatorname{Var}(X_k)$ olsun, böylece $\mathbb{E}[S_k^2] = \sum_{i \le k} \sigma_i^2$ olur. Şunu tanımlayın:
$$ Z = \sum_{k=m}^{n-1} (c_k^2 - c_{k+1}^2) S_k^2 + c_n^2 S_n^2 \ge 0 . $$
$\mathbb{E}[Z]$ içinde $\sigma_i^2$'nin katsayısı, toplamlar teleskopik olduğundan, $i \le m$ için $c_m^2$ ve $m < i \le n$ için $c_i^2$'dir. Dolayısıyla $\mathbb{E}[Z]$, sağ tarafın $\lambda^2$ katıdır. $\tau$, $c_j |S_j| \ge \lambda$ olan ilk $j \in \{m, \ldots, n\}$ olsun ve $A_j = \{\tau = j\}$ alın. @thm:slaw-maximal ispatındaki gibi, $k \ge j$ için $\mathbb{E}[S_k^2 \mathbf{1}_{A_j}] \ge \mathbb{E}[S_j^2 \mathbf{1}_{A_j}]$ olur. $c_k^2 - c_{k+1}^2 \ge 0$ olduğundan şu geçerlidir:
$$ \mathbb{E}[Z \mathbf{1}_{A_j}] \ge \Big( \sum_{k=j}^{n-1} (c_k^2 - c_{k+1}^2) + c_n^2 \Big) \mathbb{E}[S_j^2 \mathbf{1}_{A_j}] = c_j^2 \, \mathbb{E}[S_j^2 \mathbf{1}_{A_j}] \ge \lambda^2 \, \mathbb{P}(A_j) . $$
$j$ üzerinden toplayın: $\mathbb{E}[Z] \ge \lambda^2 \, \mathbb{P}(\max_{m \le k \le n} c_k |S_k| \ge \lambda)$.
2. $c_k = 1$ ve $m = 1$ ile sağ taraf $\sum_{k \le n} \sigma_k^2 / \lambda^2 = \operatorname{Var}(S_n) / \lambda^2$ olur.
3. Bunu $c_k = 1/k$ ile $X_k - \mathbb{E}[X_k]$ değişkenlerine uygulayın ve $n \to \infty$ yapın:
$$ \mathbb{P}\Big( \sup_{k \ge m} \frac{|S_k|}{k} \ge \lambda \Big) \le \frac{1}{\lambda^2} \Big( \frac{1}{m^2} \sum_{k \le m} \sigma_k^2 + \sum_{k > m} \frac{\sigma_k^2}{k^2} \Big) . $$
İkinci terim $m \to \infty$ iken $0$'a yakınsar. Birincisi için $K < m$ sabitleyin. O zaman $\frac{1}{m^2} \sum_{k \le m} \sigma_k^2 \le \frac{1}{m^2} \sum_{k \le K} \sigma_k^2 + \sum_{k > K} \sigma_k^2 / k^2$ olur ve bu, büyük $K$ ve sonra büyük $m$ için küçüktür. Demek ki olasılık $m \to \infty$ iken $0$'a yakınsar. $\{\limsup_k |S_k| / k > \lambda\}$ olayı bu olayların her birinin içindedir, bu yüzden her $\lambda > 0$ için olasılığı $0$'dır.
:::

::: solution exr:slaw-levy-equivalence
1. $S$ olasılıkta limit olsun. Her $n \ge m_0$ için $\mathbb{P}(|S_n - S| \ge \varepsilon/2) \le \varepsilon/2$ olacak biçimde $m_0$ seçin. $m, n \ge m_0$ için $\mathbb{P}(|S_n - S_m| \ge \varepsilon) \le \mathbb{P}(|S_n - S| \ge \varepsilon/2) + \mathbb{P}(|S_m - S| \ge \varepsilon/2) \le \varepsilon$ olur.
2. $X_{m+1}, \ldots, X_n$ terimleri bağımsızdır ve simetriktir, kısmi toplamları $S_k - S_m$'dir. @prop:slaw-levy-inequality gereğince $\mathbb{P}(\max_{m < k \le n} |S_k - S_m| \ge \varepsilon) \le 2 \, \mathbb{P}(|S_n - S_m| \ge \varepsilon) \le 2 \varepsilon$.
3. $n \to \infty$ yapın. Olaylar artar, bu yüzden $\mathbb{P}(\sup_{k > m} |S_k - S_m| \ge \varepsilon) \le 2 \varepsilon$ olur. $W = \lim_m \sup_{k, l > m} |S_k - S_l|$ olsun. $|S_k - S_l| \le |S_k - S_m| + |S_l - S_m|$ olduğundan her $\varepsilon > 0$ için $\mathbb{P}(W \ge 2\varepsilon) \le 2\varepsilon$ çıkar. Demek ki hemen hemen kesin olarak $W = 0$ olur, yol bir Cauchy dizisidir ve $S_n$ hemen hemen kesin yakınsar.
:::

::: solution exr:slaw-marcinkiewicz
$b_n = n^{1/p}$ ve $Y_n = X_n \mathbf{1}\{|X_n| \le b_n\}$ olsun.

Adım 1. @prop:fub-tail-formula gereğince $\sum_n \mathbb{P}(|X_n| > b_n) = \sum_n \mathbb{P}(|X_1|^p > n) \le \mathbb{E}[|X_1|^p] < \infty$. Böylece büyük $n$ için $X_n = Y_n$ olur ve hemen hemen kesin olarak $\frac{1}{b_n} \sum_{k \le n} (X_k - Y_k) \to 0$ olur.

Adım 2. $y \ge 1$ için, $2/p > 1$ olduğundan, bir $C$ sabitiyle $\sum_{n \ge y} n^{-2/p} \le C y^{1 - 2/p}$ olur. Bu, $p < 2$ olmasını kullanır. Böylece $y = \max(|X_1|^p, 1)$ ile şu geçerlidir:
$$ \sum_n \frac{\operatorname{Var}(Y_n)}{b_n^2} \le \mathbb{E}\Big[ X_1^2 \sum_{n \ge y} n^{-2/p} \Big] \le C \, \mathbb{E}\big[ X_1^2 \, y^{1 - 2/p} \big] \le C \, \mathbb{E}[|X_1|^p] + C . $$
@thm:slaw-variance-series gereğince $\sum_n (Y_n - \mathbb{E}[Y_n]) / b_n$ hemen hemen kesin yakınsar.

Adım 3. $\mathbb{E}[X_1] = 0$ olduğundan $|\mathbb{E}[Y_n]| = |\mathbb{E}[X_1 \mathbf{1}\{|X_1| > b_n\}]| \le \mathbb{E}[|X_1| \mathbf{1}\{|X_1|^p > n\}]$ olur. $y > 0$ için, $1/p < 1$ olduğundan, $\sum_{n < y} n^{-1/p} \le y^{1 - 1/p} / (1 - 1/p)$ olur. Bu, $p > 1$ olmasını kullanır. Böylece şu geçerlidir:
$$ \sum_n \frac{|\mathbb{E}[Y_n]|}{b_n} \le \mathbb{E}\Big[ |X_1| \sum_{n < |X_1|^p} n^{-1/p} \Big] \le \frac{\mathbb{E}[|X_1|^p]}{1 - 1/p} < \infty . $$
Demek ki $\sum_n Y_n / b_n$ hemen hemen kesin yakınsar ve @lem:slaw-kronecker, $\frac{1}{b_n} \sum_{k \le n} Y_k \to 0$ verir. Adım 1 ile birlikte hemen hemen kesin olarak $S_n / n^{1/p} \to 0$ olur.
:::

::: solution exr:slaw-glivenko-free
1. $F^{-1}(u) = \inf\{x : F(x) \ge u\}$ olsun. $F$ artan ve sağdan sürekli olduğundan, $F^{-1}(u) \le x$ ancak ve ancak $u \le F(x)$ ise olur. Böylece $\mathbb{P}(X_k \le x) = \mathbb{P}(U_k \le F(x)) = F(x)$.
2. $G_n$, $U_1, \ldots, U_n$ için ampirik dağılım fonksiyonu olsun. 1. madde gereğince $F_n(x) = G_n(F(x))$, bu yüzden $D_n = \sup_x |G_n(F(x)) - F(x)|$ olur. $F$ sürekli olduğundan $F(\mathbb{R})$, $(0, 1)$'i içerir. Hemen hemen kesin olarak hiçbir $U_k$, $0$ ya da $1$ değildir ve o zaman $|G_n(u) - u|$'nun $(0, 1)$ üzerindeki supremumu $[0, 1]$ üzerindeki supremuma eşittir. Demek ki $D_n$, hemen hemen kesin olarak düzgün örneklem için olan uzaklığa eşittir ve dağılımı $F$'ye bağlı değildir.
3. Düzgün dağılım için $x \in [j/m, (j+1)/m]$ olsun. $G_n$ ve $x$ arttığından şu geçerlidir:
$$ G_n(j/m) - j/m - 1/m \le G_n(x) - x \le G_n((j+1)/m) - (j+1)/m + 1/m . $$
Böylece $D_n \le \max_{j \le m} |G_n(j/m) - j/m| + 1/m$ olur ve $m + 1$ sabit noktadaki maksimum, güçlü yasa gereğince hemen hemen kesin olarak $0$'a yakınsar. Demek ki her $m$ için $\limsup_n D_n \le 1/m$. 2. madde gereğince bu, her sürekli $F$ için sonucu ispatlar.
:::

::: solution exr:slaw-kolmogorov-1928
Makale, ortalaması $0$ ve varyansları sonlu bağımsız değişkenler için iki eşitsizliği ispatlar: @thm:slaw-maximal içindeki üst sınırı ve sınırlı terimler için @lem:slaw-lower-maximal içindeki alt sınırı. Bunlarla üç seri teoremini ispatlar: seri, ancak ve ancak @thm:slaw-three-series içindeki üç seri yakınsarsa hemen hemen kesin yakınsar, aksi hâlde hemen hemen kesin ıraksar. Yeterlilik, varyansları toplanabilir seriler için Khinchin ve Kolmogorov'un sonucu üzerinden [@khinchinkolmogorov1925] burada olduğu gibidir.

Bu bölüm seri teoremini @thm:slaw-three-series olarak ispatlar. Gereklilik için önce bağımsız bir kopyayla simetrileştirir, böylece (ii) serisinin rolü kalmaz ve alt maksimal eşitsizliği kullanarak (iii) serisinin yakınsadığını gösterir. (ii) serisi sonra @thm:slaw-variance-series gereğince elde edilir.

1930 tarihli not için [@kolmogorov1930] $Z_n = (X_n - \mathbb{E}[X_n]) / n$ alın. $Z_n$'ler bağımsızdır ve merkezlenmiştir, ayrıca $\sum_n \operatorname{Var}(Z_n) = \sum_n \operatorname{Var}(X_n) / n^2 < \infty$ olur. Bu yüzden $\sum_n Z_n$, seri teoreminin yeterlilik yarısı (@thm:slaw-variance-series) gereğince hemen hemen kesin yakınsar. Yakınsadığı her yolda, $b_n = n$ ile @lem:slaw-kronecker, $(S_n - \mathbb{E}[S_n]) / n \to 0$ verir. Bu, @thm:slaw-kolmogorov ile verilen sonuçtur.
:::

::: solution exr:slaw-khinchin-1924
Makale, başarı olasılığı $p$ olan Bernoulli denemeleri ve $n$ denemedeki başarı sayısı $m_n$ için hemen hemen kesin olarak $\limsup_n (m_n - np) / \sqrt{2 p (1 - p) n \log \log n} = 1$ olduğunu ispatlar. Hilesiz işaretler için $S_n = 2 m_n - n$ ve $p = \frac12$ olur, bu da $\sigma^2 = 1$ için @prop:slaw-lil ile verilen sonuçtur.

Üst yarı için $h(n) = \sqrt{2 n \log \log n}$ olsun, bu $n \ge 3$ için artar. Önce kuyruk sınırı: $\cosh t = \sum_j t^{2j}/(2j)! \le \sum_j t^{2j} / (2^j j!)$ olduğundan $\mathbb{E}[e^{t S_n}] = \cosh(t)^n \le e^{n t^2 / 2}$ olur. $t = x/n$ ile Markov eşitsizliği $\mathbb{P}(S_n \ge x) \le e^{-x^2/(2n)}$ verir.

$\varepsilon > 0$ ve $1 < \theta < (1 + \varepsilon)^2$ sabitleyin ve $n_k = \lfloor \theta^k \rfloor$ alın. @prop:slaw-levy-inequality gereğince şu geçerlidir:
$$ \mathbb{P}\Big( \max_{n \le n_{k+1}} S_n \ge (1 + \varepsilon) h(n_k) \Big) \le 2 \exp\Big( -\frac{(1 + \varepsilon)^2 n_k \log \log n_k}{n_{k+1}} \Big) . $$
$n_k / n_{k+1} \to 1/\theta$ olduğundan, $(1+\varepsilon)^2 > \theta'$ olan bir $\theta' > \theta$ için $\gamma = (1 + \varepsilon)^2 / \theta' > 1$ olmak üzere üs, büyük $k$ için en az $\gamma \log \log n_k$'dir. Böylece sınır en çok $2 (\log n_k)^{-\gamma}$ olur, bu da $k^{-\gamma}$ mertebesindedir ve toplanabilir. @thm:borel-cantelli-first gereğince büyük $k$ için $\max_{n \le n_{k+1}} S_n < (1 + \varepsilon) h(n_k)$ olur. $n_k \le n \le n_{k+1}$ için bu, $S_n < (1 + \varepsilon) h(n_k) \le (1 + \varepsilon) h(n)$ verir.
:::

::: solution exr:slaw-table-compute
1. Program, (i), (ii) ve (iii) serileri için şunu yazdırır:

| $b$ | $N$ | (i) | (ii) | (iii) |
| --- | --- | --- | --- | --- |
| $0.5$ | $10^3$ | $0.3220$ | $2.9906$ | $3.5838$ |
| $0.5$ | $10^6$ | $0.3225$ | $4.2404$ | $4.5241$ |
| $0.3$ | $10^3$ | $0.3220$ | $5.4560$ | $3.4937$ |
| $0.3$ | $10^6$ | $0.3225$ | $15.3845$ | $4.4328$ |

2. $n$ değeri $c = 1$'i yalnızca $n \ge 2$ için aşar, bu yüzden (i) $\sum_{n \ge 2} 1/(2n^2) = (\pi^2/6 - 1)/2 = 0.3225$ olur. $n \ge 2$ için $\mathbb{E}[Y_n] = (1 - q_n) n^{-0.6} \cdot \frac12 n^{-b}$ olur, bu da $\frac12 n^{-0.6-b}$ mertebesindedir. Bu yüzden (ii) $b = 0.5$ için yakınsar ve $N$'den sonraki kuyruk yaklaşık $\int_N^\infty \frac12 x^{-1.1} \, dx = 5 N^{-0.1}$ olur. Bu, $N = 10^3$'te $2.51$, $N = 10^6$'da $1.26$'dır ve iki hesap da $5.50$ limitini verir. $b = 0.3$ için terimler $\frac12 n^{-0.9}$ mertebesindedir ve (ii) $5 N^{0.1}$ gibi ıraksar; bu, $N = 10^3$'ten $N = 10^6$'ya $9.9$ artar, program $9.93$ gösterir. (iii) serisinin terimleri $n^{-1.2}$ mertebesindedir ve her iki $b$ için de yakınsar. Demek ki $\sum_n X_n$, $b = 0.5$ için hemen hemen kesin yakınsar, $b = 0.3$ için hemen hemen kesin ıraksar.
3. $n = 10, 10^2, \ldots, 10^6$ noktalarındaki yollar:

| $b$ | tohum | $10$ | $10^2$ | $10^3$ | $10^4$ | $10^5$ | $10^6$ |
| --- | --- | --- | --- | --- | --- | --- | --- |
| $0.5$ | $14$ | $1.350$ | $0.962$ | $2.314$ | $2.812$ | $3.550$ | $3.709$ |
| $0.5$ | $15$ | $3.116$ | $2.717$ | $4.906$ | $5.563$ | $5.572$ | $5.637$ |
| $0.5$ | $16$ | $0.801$ | $1.617$ | $2.129$ | $2.320$ | $2.632$ | $2.904$ |
| $0.3$ | $14$ | $2.220$ | $3.276$ | $6.098$ | $8.693$ | $12.206$ | $16.185$ |
| $0.3$ | $15$ | $3.877$ | $4.384$ | $7.840$ | $10.443$ | $13.282$ | $17.095$ |
| $0.3$ | $16$ | $2.120$ | $3.735$ | $5.503$ | $7.738$ | $10.801$ | $14.881$ |

$b = 0.5$ için adımlar küçülür ve kalan sürüklenme, (ii)'nin $1.26$'lık kuyruğudur. $b = 0.3$ için yollar sona doğru her $10$ katlık artışta yaklaşık $4$ artar ve $10^6$'da $15.38$ olan (ii) serisini izler. $X_n = n$ olan nadir değerler, @thm:borel-cantelli-first gereğince yalnızca birkaç kez görünür; bir yolu kaydırırlar ama eğilimini değiştirmezler.
:::

::: solution exr:slaw-lean
```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} {m : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    (X : ℕ → Ω → ℝ) (hint : Integrable (fun ω ↦ X 0 ω ^ 2) μ)
    (hindep : iIndepFun X μ) (hident : ∀ i, IdentDistrib (X i) (X 0) μ μ) :
    ∀ᵐ ω ∂μ, Tendsto (fun n : ℕ ↦ (n : ℝ)⁻¹ • ∑ i ∈ range n, X i ω ^ 2) atTop
      (𝓝 μ[fun ω ↦ X 0 ω ^ 2]) := by
  have hsq : iIndepFun (fun i ω ↦ X i ω ^ 2) μ :=
    hindep.comp (fun _ x ↦ x ^ 2) (fun _ ↦ measurable_id.pow_const 2)
  exact strong_law_ae (fun i ω ↦ X i ω ^ 2) hint
    (fun i j hij ↦ hsq.indepFun hij)
    (fun i ↦ (hident i).comp (measurable_id.pow_const 2))
```

Kareler, $X_i$'lerin $x \mapsto x^2$ ölçülebilir dönüşümüyle bileşkesidir. `iIndepFun.comp` karşılıklı bağımsızlığı korur ve `iIndepFun.indepFun`, `strong_law_ae`'nin istediği ikişerli bağımsızlığı verir. `IdentDistrib.comp`, her $X_i^2$'nin dağılımının $X_0^2$'nin dağılımıyla aynı olduğunu verir. Mathlib'deki güçlü yasa Etemadi biçimindedir (@thm:fub-strong-law) ve yalnızca ikişerli bağımsızlık ister.
:::
