---
title: Çözümler
source: content/P3-probability-theory/03-independence-zero-one/solutions.md
source_hash: "bec9e6cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:indep-generators
1. Evet. $\mathbb{P}(X \text{ çift}) = \frac12$ ve $\mathbb{P}(X + Y = 7) = \frac16$ olur. $(2, 5)$, $(4, 3)$, $(6, 1)$ üç sonucu $\mathbb{P}(\text{ikisi}) = \frac{3}{36} = \frac12 \cdot \frac16$ verir. σ-cebirler de bağımsızdır. $D = \{X + Y = 7\}$ olsun. Her $E = \{X \in B\}$ olayı için, her $x \in B$ değeri için $D$'nin tek bir sonucunda $X = x$ olur, dolayısıyla $\mathbb{P}(E \cap D) = \lvert B \rvert / 36 = \mathbb{P}(E) \cdot \frac16$ bulunur. $D^c$, $\varnothing$ ve $\Omega$ için çarpım kuralı bundan çıkar.
2. İspat, çarpım kuralını $\mathcal{P}_i$ sınıfından $\sigma(\mathcal{P}_i)$ sınıfına π-λ teoremiyle genişletir. Bu teorem bir π-sistemi ister. @ex:indep-xor örneğindeki olaylarla $\{E_1, E_2\}$ ve $\{E_3\}$ sınıfları bağımsızdır, çünkü $\mathbb{P}(E_1 \cap E_3) = \mathbb{P}(E_2 \cap E_3) = \frac14$. Ama $E_1 \cap E_2$ kümesi $\sigma(\{E_1, E_2\})$ içindedir ve $\mathbb{P}(E_1 \cap E_2 \cap E_3) = 0 \ne \frac14 \cdot \frac12$. $\{E_1, E_2\}$ sınıfı bir π-sistemi değildir.
3. Evet. @thm:indep-grouping gereğince $\sigma(X_2, X_4, \ldots)$ ve $\sigma(X_1, X_3, \ldots)$ bağımsızdır. İlk toplam, $X_2, X_4, \ldots$ değişkenlerinin ölçülebilir fonksiyonlarının limitidir. Bu yüzden ilk σ-cebire göre ölçülebilirdir. İkinci toplam da ikinci σ-cebire göre ölçülebilirdir.
:::

::: answer chk:indep-products
1. @prop:indep-product-law ve Tonelli teoremi gereğince $\mathbb{P}(X \le Y) = \int_0^\infty \int_x^\infty e^{-x} e^{-y} \, dy \, dx = \int_0^\infty e^{-2x} \, dx = \frac12$. Bu sonuç, $(X, Y)$ ikilisinin simetrisinden ve $\mathbb{P}(X = Y) = 0$ olmasından da çıkar.
2. $XY = X^3 = X$ olduğundan $\mathbb{E}[XY] = \mathbb{E}[X] = 0 = \mathbb{E}[X] \, \mathbb{E}[Y]$ olur. Ama $\mathbb{P}(X = 0, Y = 1) = 0$ iken $\mathbb{P}(X = 0) \, \mathbb{P}(Y = 1) = \frac13 \cdot \frac23$ olur.
3. Evet. Köşegen üzerindeki bir noktanın ilk koordinatı $\nu_2$ altında $[0, 1]$ üzerinde düzgündür, dolayısıyla $\nu_2$'nin bu koordinat altındaki görüntüsü $\nu_1$'dir. Dizi, $[0, 1]$ üzerinde düzgün $X_1$ ile ve $X_2 = X_1$ ile başlar.
:::

::: answer chk:indep-pairwise
1. Burada $B_1 = 1$, $B_2 = 0$ ve $B_3 = 1$ olur. Bitler $Y_{\{1\}} = 1$, $Y_{\{2\}} = 0$, $Y_{\{1, 2\}} = 1$, $Y_{\{3\}} = 1$, $Y_{\{1, 3\}} = 0$, $Y_{\{2, 3\}} = 1$ ve $Y_{\{1, 2, 3\}} = 0$ olur. Bunlardan dördü $1$'dir.
2. @prop:indep-variance-pairwise gereğince $\operatorname{Var}(\bar X_n) = \sigma^2 / n$ olur ve Chebyshev eşitsizliği $\mathbb{P}(\lvert \bar X_n - \mu \rvert \ge \varepsilon) \le \sigma^2 / (n \varepsilon^2)$ verir.
3. Aynı maskeye sahip iki köşe her zaman aynı rengi alır. Aralarındaki bir ayrıt hiçbir zaman kesilmez ve kesimin ortalaması $m / 2$'nin altında kalır. $m / 2$ ispatı, bir ayrıtın iki bitinin bağımsız olmasını kullanır ve bunun için iki farklı küme gerekir.
:::

::: answer chk:indep-borel-cantelli
1. Evet. İntegral testi gereğince $\sum_{n \ge 2} 1/(n \log n)$ toplamı $\log \log N$ gibi ıraksar. Olaylar bağımsızdır, dolayısıyla @thm:borel-cantelli-second gereğince olasılık $1$ ile sonsuz sayıda olay gerçekleşir.
2. $N_n = n \mathbf{1}_A$ olduğundan $m_n = n/2$ ve $\operatorname{Var}(N_n) = n^2 / 4$ olur. $\operatorname{Var}(N_n) / m_n^2$ oranı her $n$ için $1$'dir, dolayısıyla $\operatorname{Var}(N_n) / m_n^2 \to 0$ koşulu sağlanmaz. Gerçekten de $\mathbb{P}(\limsup_n A_n) = \mathbb{P}(A) = \frac12$ olur.
3. $\log_2 10^9 \approx 29.9$ olduğundan en uzun seri yaklaşık $30$ turadır. Beklenen değer $\log_2 n - \frac23 \approx 29.2$ değerine yakındır.
:::

::: answer chk:indep-tail
1. $\{X_n > 0 \text{ her } n \text{ için}\}$ bir kuyruk olayı değildir, çünkü $X_1$'e bağlıdır. $\{X_n > 0 \text{ yeterince büyük her } n \text{ için}\}$ bir kuyruk olayıdır. $\{\sup_n X_n < 1\}$ bir kuyruk olayı değildir, çünkü $X_1 = 2$ olduğunda olay gerçekleşmez. $\{\sum_n X_n^2 < \infty\}$ bir kuyruk olayıdır, çünkü sonlu sayıda terim yakınsaklığı değiştirmez.
2. Her $\{X \in B\}$ olayı $\{X_{n+1} \in B\}$ olayıdır, dolayısıyla her $n$ için $\sigma(X_{n+1}, X_{n+2}, \ldots) = \sigma(X)$ içindedir. Böylece $\mathcal{T} = \sigma(X)$ olur. $X$ hemen hemen kesin sabit değilse $X_n$ değişkenleri bağımsız değildir, bu yüzden bir çelişki yoktur.
3. Her $k$ için $\limsup_n A_n = \bigcap_{m \ge k} \bigcup_{n \ge m} A_n$ olur, çünkü birleşimler $m$ arttıkça küçülür. Bu olay $\sigma(\mathbf{1}_{A_k}, \mathbf{1}_{A_{k+1}}, \ldots)$ içindedir, dolayısıyla bağımsız göstergelerin bir kuyruk olayıdır. @thm:indep-kolmogorov-01 gereğince olasılığı $0$ ya da $1$'dir.
:::

::: answer chk:indep-hewitt-savage
1. İlk olay için hayır. $100 \le n \le 149$ için $S_n > 0$, $S_{149} = 1$, $x_{150} = -1$, $x_{151} = +1$ olan ve ondan sonra adımları $+1$ olan adımları alın. $100$ numaralı yerden sonraki tek sıfır $n = 150$'dedir. $150$ ve $151$ numaralı yerlerin değiştirilmesi $S_{150} = 2$ verir ve olay gerçekleşmez. İkinci olay için evet: sonlu bir permütasyon, oynattığı en büyük yerin ötesindeki her $n$ için $S_n$ değerini değiştirmez.
2. Dağılım simetriktir ve $0$'da toplanmamıştır, dolayısıyla madde 3 gereğince hemen hemen kesin olarak $\limsup_n S_n = +\infty$ ve $\liminf_n S_n = -\infty$ olur.
3. $A_n$ olayı $1, \ldots, n$ yerlerine bağlıdır. İspat, bu yerlerden ayrık bir bloğa bağlı bir $A'_n$ olayı ister. Böylece $A_n$ ve $A'_n$ bağımsız olur. $1, \ldots, n$ bloğunun $n + 1, \ldots, 2n$ bloğuyla tümüyle değiştirilmesi bunu sağlar. Yalnızca $1$ numaralı yeri taşıyan bir permütasyon $A'_n$ olayını $2, \ldots, n$ yerlerine bağımlı bırakır.
:::

::: answer chk:indep-uses
1. Bu bir kuyruk olayı değildir: $\varepsilon_1$'in değişmesi toplamı $2$ kadar değiştirir. $Z = \sum_n \varepsilon_n / n$ olsun. Dağılımı simetriktir, dolayısıyla $\mathbb{P}(Z \le 1) \ge \mathbb{P}(Z \le 0) \ge \frac12$ olur. $\sum_{n \le k} 1/n > 2$ olacak şekilde $k$ seçin. İlk $k$ işaretin hepsinin $+$ olma olasılığı $2^{-k}$'dır. Geri kalan $R_k = \sum_{n > k} \varepsilon_n / n$ bunlardan bağımsız ve simetriktir, dolayısıyla $\mathbb{P}(R_k \ge 0) \ge \frac12$ olur. İki olayın birlikte gerçekleştiği durumda $Z > 2$ olur, dolayısıyla $\mathbb{P}(Z > 1) \ge 2^{-k-1} > 0$ olur.
2. $0$'daki dört ayrıt kapalıysa, diğer ayrıtlar ne olursa olsun olay gerçekleşmez. Şimdi, $k \ge 1$ için $(k, 0)$ ile $(k + 1, 0)$ arasındaki ayrıtların açık, diğer bütün ayrıtların kapalı olduğu konfigürasyonu alın. Olay gerçekleşmez, ama $0$ ile $(1, 0)$ arasındaki tek ayrıt açılırsa gerçekleşir. Demek ki tek bir ayrıtın değişmesi olayı değiştirir ve bu bir kuyruk olayı değildir. Ayrıca $p_c < p < 1$ için olasılığı $\theta(p)$, $0$'dan büyük ve $1$'den küçüktür ve bir kuyruk olayı bunu yapamaz. “Sonsuz bir açık öbek vardır” olayı bir kuyruk olayıdır.
3. $U$ sayısının $D_1, D_2, \ldots$ ikili basamaklarının kuyruk σ-cebiri. Normallik sonlu sayıda basamağa bağlı değildir ve basamaklar bağımsız hilesiz bitlerdir, dolayısıyla olasılığı $0$ ya da $1$'dir. Borel teoremi bunun $1$ olduğunu söyler.
:::

## Alıştırmalar

::: solution exr:indep-two-events
1. İki olaydan biri $\varnothing$ ya da $\Omega$ ise çarpım kuralı açıktır. Diğerleri için $\mathbb{P}(A \cap B^c) = \mathbb{P}(A) - \mathbb{P}(A \cap B) = \mathbb{P}(A)(1 - \mathbb{P}(B)) = \mathbb{P}(A) \, \mathbb{P}(B^c)$ olur. $A^c \cap B$ için bunu $B$ ve $A$ üzerinde uygulayın. $A^c \cap B^c$ için iki kez uygulayın.
2. Olaylardan herhangi ikisi için $\mathbb{P}(E_i \cap E_j) = \frac14 = \mathbb{P}(E_i) \, \mathbb{P}(E_j)$ olur, dolayısıyla madde 1 üç ikiliyi verir. Üç σ-cebir bağımsız değildir, çünkü $\mathbb{P}(E_1 \cap E_2 \cap E_3) = 0 \ne \frac18$ olur.
:::

::: solution exr:indep-xor-family
1. $(B_1, B_2) = (0, 0), (1, 0), (0, 1), (1, 1)$ tohumları $(Y_{\{1\}}, Y_{\{2\}}, Y_{\{1,2\}}) = (0, 0, 0), (1, 0, 1), (0, 1, 1), (1, 1, 0)$ verir. Herhangi iki sütunda, dört değer ikilisinin her biri bir kez görünür.
2. Kümeleri $1$'den $7$'ye maske olarak kodlayın. Kümeler $\{S, T, S \mathbin{\triangle} T\}$ biçimindedir ve üçüncünün maskesi $s \oplus t$'dir. $7 \cdot 6$ sıralı $(S, T)$ ikilisi vardır ve her üçlü bunlardan $6$ tanesinden gelir, dolayısıyla $7$ küme vardır. Bunlar $\{1, 2, 3\}$, $\{1, 4, 5\}$, $\{1, 6, 7\}$, $\{2, 4, 6\}$, $\{2, 5, 7\}$, $\{3, 4, 7\}$ ve $\{3, 5, 6\}$ maskeleridir, yani Fano düzleminin yedi doğrusu.
3. Maskeleri, toplaması mod $2$ yapılan $\{0, 1\}^k$ vektörleri olarak görün. $u \ne s \oplus t$ olan üç farklı sıfırdan farklı maske doğrusal bağımsızdır. $x \mapsto (Y_S, Y_T, Y_U)$ dönüşümü doğrusaldır ve rankı $3$'tür, dolayısıyla $\{0, 1\}^3$ üzerine örtendir ve her değerin $2^{k-3}$ tohumu vardır. Böylece üç bit $\{0, 1\}^3$ üzerinde düzgündür ve karşılıklı bağımsızdır.
:::

::: solution exr:indep-tail-examples
1. Her $\sigma(X_{n+1}, X_{n+2}, \ldots)$ σ-cebiri $\{\varnothing, \Omega\}$ olur, dolayısıyla kuyruk σ-cebiri aşikârdır.
2. @chk:indep-tail kutusundaki gibi $\mathcal{T} = \sigma(X)$ olur.
3. $\sigma(X_{n+1}, X_{n+2}, \ldots)$ σ-cebiri, $m > n$ için $\{X > m\}$ olaylarıyla üretilir. Olaylarının her biri ya $\{X \le n + 1\}$ kümesini içerir ya da onunla kesişmez. $A$ bir kuyruk olayı olsun. $A$ bir $n$ için $\{X \le n\}$ ile kesişirse, her $n' \ge n$ için $A$, $\{X \le n'\}$ kümesini içerir. $X$ sonlu olduğundan $A = \Omega$ olur. Aksi durumda $A = \varnothing$ olur. Böylece kuyruk σ-cebiri aşikârdır.

Madde 1'deki sabitler bağımsızdır. Madde 2'de $X_n$ değişkenleri yalnızca $X$ hemen hemen kesin olarak sabit olduğunda bağımsızdır. Madde 3'te genel olarak bağımsız değildir. $\mathbb{P}(X \le 1) > 0$ ve $\mathbb{P}(X > 2) > 0$ ise $\mathbb{P}(X_1 = 0, X_2 = 1) = \mathbb{P}(X \le 1, X > 2) = 0$ iken $\mathbb{P}(X_1 = 0) \, \mathbb{P}(X_2 = 1) > 0$ olur. Demek ki aşikâr bir kuyruk σ-cebiri bağımsızlık vermez: 0-1 yasasının karşıtı yanlıştır.
:::

::: hint exr:indep-tail-examples
Madde 3'te $\sigma(X_{n+1}, \ldots)$ içindeki bir olay, $B$ kümesi $(0, n + 1]$, $(n + 1, n + 2]$, $(n + 2, n + 3]$ ve benzeri kümelerin bazılarının birleşimi olmak üzere $\{X \in B\}$ biçimindedir.
:::

::: solution exr:indep-joint-cdf
1. $\mathcal{P}_X = \{\{X \le x\} : x \in \mathbb{R}\} \cup \{\Omega\}$ sınıfı bir π-sistemidir, çünkü $\{X \le x\} \cap \{X \le x'\} = \{X \le \min(x, x')\}$ olur ve $\sigma(X)$ σ-cebirini üretir. Aynısı $Y$ için de geçerlidir. $\Omega$ ile çarpım kuralı açıktır, diğer olaylarla ise varsayımdır. Böylece @thm:indep-pi-system bağımsızlığı verir. Karşıtı, iki olay için çarpım kuralıdır.
2. $X$ ve $Y$ bağımsızsa, @prop:indep-product-law gereğince ortak dağılımları $\mu_X \otimes \mu_Y$ olur. Tonelli teoremi (@thm:fub-tonelli) gereğince bu dağılımın yoğunluğu $g(x) h(y)$ olur ve bir dağılımın iki yoğunluğu hemen hemen her yerde eşittir. Tersine, hemen hemen her yerde $f = g h$ ise Tonelli teoremi $\mathbb{P}(X \le x, Y \le y) = \int_{-\infty}^x g \cdot \int_{-\infty}^y h$ verir ve madde 1 uygulanır.
3. Hayır. $F(x, y) = \min(x, y)$, $[0, 1]$ üzerinde düzgün $U$ için $(U, U)$ ikilisinin dağılım fonksiyonudur, çünkü $\mathbb{P}(U \le x, U \le y) = \min(x, y)$ olur. Bir çarpım değildir: $F(\frac12, \frac12) = \frac12 \ne \frac14$.
:::

::: solution exr:indep-pairwise-variance
1. $\mathbb{E}[Z] = 1023 / 2 = 511.5$ ve $\operatorname{Var}(Z) = 1023 / 4 = 255.75$ olur, ikincisi varyansların toplamıdır.
2. Olay $\lvert Z - 511.5 \rvert \ge 102.3$ olayıdır, dolayısıyla Chebyshev en çok $255.75 / 102.3^2 \approx 0.0244$ verir.
3. @ex:indep-sum-pairwise örneğindeki gibi, $x = 0$ tohumu için $Z = 0$ olur ve diğer $1023$ tohumun her biri için $Z = 2^{k-1} = 512$ olur. Böylece $\mathbb{P}(Z = 0) = 2^{-10}$ ve $\mathbb{P}(Z = 512) = 1 - 2^{-10}$ olur. $512 / 1023 \approx 0.5005$ olduğundan olayın içinde yalnızca $Z = 0$ vardır ve kesin olasılığı $2^{-10} \approx 0.000977$ olur. Sınır bunun $25$ katıdır. $1023$ karşılıklı bağımsız hilesiz bit için binom dağılımı yaklaşık $1.6 \cdot 10^{-10}$ verir.
:::

::: solution exr:indep-positive-io
1. $\pi$ sonlu bir permütasyon olsun ve $N$ onun oynattığı en büyük yer olsun. $x \circ \pi$ ile $x$ dizilerinin kısmi toplamları $n \ge N$ için eşittir, dolayısıyla $S_n > 0$ koşulu, ya ikisinde de sonsuz sayıda $n$ için sağlanır ya da hiçbirinde sağlanmaz.
2. $x = (-1, +1, -1, +1, \ldots)$ dizisini alın, kısmi toplamları $-1, 0, -1, 0, \ldots$ olur ve hiçbir zaman pozitif değildir. Yalnızca ilk adımı değiştirin: $x' = (+1, +1, -1, +1, -1, \ldots)$ dizisinin kısmi toplamları $1, 2, 1, 2, \ldots$ olur ve her zaman pozitiftir. Bir kuyruk olayı $\sigma(X_2, X_3, \ldots)$ içindedir, yani bir $B$ kümesi için $\{(X_2, X_3, \ldots) \in B\}$ biçimindedir ve $x$ ile $x'$ dizilerini ayıramaz.
3. Adımların dağılımı simetriktir ve adımlar $0$ değildir, dolayısıyla @prop:indep-walk-return-01 önermesinin madde 3'ü hemen hemen kesin olarak $\limsup_n S_n = +\infty$ verir. Böylece olasılık $1$'dir.
:::

::: solution exr:indep-limsup-tail
1. Her $m$ için $\limsup_n X_n = \limsup_{n \ge m} X_n$ ifadesi $\sigma(X_m, X_{m+1}, \ldots)$ için ölçülebilirdir. Ortalamalar için $S_n / n = S_{m-1} / n + (S_n - S_{m-1}) / n$ olur ve $S_{m-1}$ sonlu olduğundan ilk terim $0$'a yakınsar. Böylece $\limsup_n S_n / n = \limsup_n (S_n - S_{m-1}) / n$ olur ve bu, $\sigma(X_m, X_{m+1}, \ldots)$ için ölçülebilirdir.
2. $S_{m-1} / \sqrt{n} \to 0$ olduğundan aynı ispat çalışır.
3. $X_1$ hilesiz bir bit olsun ve $n \ge 2$ için $X_n = 0$ olsun. Bu durumda $\limsup_n S_n = X_1$ olur, oysa kuyruk σ-cebiri aşikârdır, dolayısıyla $X_1$ bir kuyruk değişkeni değildir. Genel olarak, sonlu bir permütasyon büyük $n$ için $S_n$ değerini değiştirmez. Bu yüzden her $\{\limsup_n S_n > a\}$ olayı, simetrik bir $B$ kümesiyle $\{X \in B\}$ biçimindedir ve değiştirilebilirdir.
4. Bağımsız ve aynı dağılımlı adımlar için @prop:indep-tail-constant, madde 1 ve 2'deki değişkenleri hemen hemen kesin olarak sabit yapar. @thm:indep-hewitt-savage, @prop:indep-walk-return-01 önermesindeki gibi $\limsup_n S_n$ değişkenini hemen hemen kesin olarak sabit yapar.
:::

::: solution exr:indep-max-cut
1. $\{a, b\}$ bir ayrıt olsun. $a + 1$ ve $b + 1$ maskeleri farklıdır ve $1$ ile $2^k - 1$ arasındadır, dolayısıyla @prop:indep-xor gereğince iki bit bağımsız hilesiz bitlerdir ve $\frac12$ olasılıkla farklı olurlar. Kesim, $m$ ayrıtın göstergelerinin toplamıdır, dolayısıyla düzgün tohum üzerindeki beklenen değeri $m / 2$ olur. Tohum $2^k$ tohum üzerinde düzgündür, dolayısıyla bu, tohumlar üzerindeki kesin ortalamadır.
2. Köşeler $0, \ldots, 4$ ve ayrıtlar $\{j, j + 1 \bmod 5\}$ olsun. $0, \ldots, 7$ tohumları $0, 4, 2, 2, 2, 4, 2, 4$ kesimlerini verir. Ortalamaları $20 / 8 = 2.5 = 5/2$ olur. En iyisi $4$'tür. Uzunluğu tek sayı olan bir döngünün $5$ ayrıtın hepsini kesen bir kesimi yoktur, çünkü renkler döngü boyunca dönüşümlü olurdu. Demek ki $4$ en büyük kesimdir.
:::

::: solution exr:indep-radius-laws
1. Kuyruk formülü (@prop:fub-tail-formula) gereğince $\mathbb{E}[\log^+ \lvert X_1 \rvert] = \int_0^\infty \mathbb{P}(\lvert X_1 \rvert > e^u) \, du$ olur. Cauchy dağılımı için $\mathbb{P}(\lvert X_1 \rvert > t) \le 2 / (\pi t)$ olduğundan integral sonludur ve hemen hemen kesin olarak $R = 1$ olur.
2. $\mathbb{E}[\log^+ \lvert X_1 \rvert] \ge \int_1^\infty \mathbb{P}(\lvert X_1 \rvert > e^u) \, du = \int_1^\infty \frac{du}{u} = \infty$ olur, dolayısıyla hemen hemen kesin olarak $R = 0$ olur.
3. $\log^+ \lvert X_1 \rvert = 0$ olur ve $X_1$'in $0$ olması hemen hemen kesin değildir, dolayısıyla hemen hemen kesin olarak $R = 1$ olur. Katsayıların çoğu $0$'dır ama sonsuz sayıda katsayı $1$'dir.
:::

::: solution exr:indep-infinite-mean
1. $Y \ge 0$ için $\mathbb{E}[Y] \le \sum_{n \ge 0} \mathbb{P}(Y > n)$ olur, çünkü $Y \le \sum_{n \ge 0} \mathbf{1}\{Y > n\}$ olur. $Y = \lvert X_1 \rvert / K$ alın. Bu durumda $\sum_{n \ge 0} \mathbb{P}(\lvert X_1 \rvert > Kn) = \infty$ olur ve $X_n$ değişkenlerinin dağılımı aynı olduğundan $\sum_{n \ge 1} \mathbb{P}(\lvert X_n \rvert > Kn) = \infty$ olur.
2. $\{\lvert X_n \rvert > Kn\}$ olayları bağımsızdır, dolayısıyla @thm:borel-cantelli-second gereğince olasılık $1$ ile sonsuz sayıda olay gerçekleşir. O zaman hemen hemen kesin olarak $\limsup_n \lvert X_n \rvert / n \ge K$ olur. $K = 1, 2, \ldots$ alın ve sayılabilir çoklukta olayın kesişimini alın.
3. $S_n / n \to c$ olan ve $c$ sonlu olan olayda, ipucu $X_n / n \to c - c = 0$ verir. Madde 2 gereğince bu olayın olasılığı $0$'dır.
:::

::: solution exr:indep-grouping-proof
1. $\mathcal{P}_k$, $I_k$ içindeki farklı $i_j$ indisleri ve $A_{i_j} \in \mathcal{F}_{i_j}$ olayları için $A_{i_1} \cap \cdots \cap A_{i_r}$ sonlu kesişimlerinin sınıfı olsun. Böyle iki kümenin kesişimi yine böyle bir kümedir, çünkü bir $\mathcal{F}_i$ içindeki iki olay, $\mathcal{F}_i$ içinde bir olayda kesişir. Dolayısıyla $\mathcal{P}_k$ bir π-sistemidir. $I_k$ içindeki her $i$ için $\mathcal{F}_i$ sınıfını içerir ve $\mathcal{G}_k$ içindedir, dolayısıyla $\mathcal{G}_k$ σ-cebirini üretir. Farklı $k_1, \ldots, k_s$ ve $C_j \in \mathcal{P}_{k_j}$ için, $I_k$ kümeleri ayrık olduğundan $C_j$ kümelerinin indis kümeleri ayrıktır. $\mathcal{F}_i$ σ-cebirlerinin bağımsızlığı, $\mathbb{P}(C_1 \cap \cdots \cap C_s)$ değerini $C_j$ içindeki bütün $A_i$ olaylarının olasılıklarının çarpımı olarak verir ve bu çarpım $\mathbb{P}(C_1) \cdots \mathbb{P}(C_s)$ olur. Şimdi @thm:indep-pi-system uygulanır.
2. $\{1, 2\}$, $\{3, 4, 5\}$ ve $\{6, 7, \ldots\}$ bloklarını alın. $\omega \mapsto (X_6(\omega), X_7(\omega), \ldots)$ dönüşümü, $\sigma(X_6, X_7, \ldots)$ σ-cebirinden çarpım σ-cebirine ölçülebilirdir, dolayısıyla $h(X_6, X_7, \ldots)$ ifadesi $\mathcal{G}_3$ için ölçülebilirdir. Aynı biçimde $f(X_1, X_2)$ ifadesi $\mathcal{G}_1$ için, $g(X_3, X_4, X_5)$ ifadesi $\mathcal{G}_2$ için ölçülebilirdir. Madde 1 bağımsızlığı verir.
3. @ex:indep-xor örneğindeki, ikişerli bağımsız olan $B_1$, $B_2$ ve $B_3 = B_1 \oplus B_2$ bitlerini alın. $\{1, 2\}$ ve $\{3\}$ blokları ayrıktır, ama $B_3$ değişkeni $(B_1, B_2)$ ikilisinin bir fonksiyonudur ve sabit değildir. Dolayısıyla $\sigma(B_1, B_2)$ ve $\sigma(B_3)$ bağımsız değildir.
:::

::: solution exr:indep-kochen-stone
1. Cauchy-Schwarz eşitsizliği gereğince $\mathbb{E}[Z]^2 = \mathbb{E}[Z \mathbf{1}\{Z > 0\}]^2 \le \mathbb{E}[Z^2] \, \mathbb{P}(Z > 0)$ olur.
2. $k$ sabit olsun ve $Z = N_n - N_{k-1}$ alın, yani $k \le j \le n$ için gerçekleşen $A_j$ olaylarının sayısı. Bu durumda $\{Z > 0\} = \bigcup_{j=k}^n A_j$ olur, $\mathbb{E}[Z] = m_n - m_{k-1}$ olur ve $0 \le Z \le N_n$ olduğundan $\mathbb{E}[Z^2] \le \mathbb{E}[N_n^2]$ olur. Böylece her $n \ge k$ için şu eşitsizlik geçerlidir:
$$ \mathbb{P}\Big( \bigcup_{j \ge k} A_j \Big) \ge \frac{(m_n - m_{k-1})^2}{\mathbb{E}[N_n^2]} = \Big(1 - \frac{m_{k-1}}{m_n}\Big)^2 \frac{m_n^2}{\mathbb{E}[N_n^2]} $$
$m_n \to \infty$ olduğundan ilk çarpan $1$'e yakınsar, dolayısıyla sol taraf en az $\limsup_n m_n^2 / \mathbb{E}[N_n^2]$ kadardır. $k \to \infty$ olsun: birleşimler azalarak $\limsup_n A_n$ kümesine yakınsar.
3. $\mathbb{E}[N_n^2] = \operatorname{Var}(N_n) + m_n^2$ olduğundan $m_n^2 / \mathbb{E}[N_n^2] = 1 / (1 + \operatorname{Var}(N_n) / m_n^2) \to 1$ olur. Madde 2, $\mathbb{P}(\limsup_n A_n) = 1$ verir.
:::

::: solution exr:indep-hewitt-savage-iid
1. Sabit değişkenler birbirinden ve $X_1$ değişkeninden bağımsızdır. $B = \{x : x_n = 1 \text{ olacak biçimde bir } n\}$ kümesi simetriktir, dolayısıyla $\{X \in B\} = \{X_1 = 1\}$ olayı değiştirilebilirdir ve olasılığı $\frac12$'dir. Değişkenlerin dağılımı aynı değildir.
2. İspat, blokları değiştiren $\pi$ permütasyonunun dizinin dağılımını değiştirmediğini kullanır. Bu, $\mathbb{P}(A \mathbin{\triangle} A'_n) = \mathbb{P}(A \mathbin{\triangle} A_n)$ ve $\mathbb{P}(A'_n) = \mathbb{P}(A_n)$ verir. Burada değiştirme $X_1$ değişkenini $n + 1$ numaralı yere taşır ve dağılım değişir.
3. Sonlu bir permütasyon, oynattığı en büyük yerin ötesindeki $n$ için $S_n$ değerini değiştirmez, dolayısıyla olay değiştirilebilirdir. @thm:indep-hewitt-savage gereğince olasılığı $0$ ya da $1$'dir.
:::

::: solution exr:indep-longest-run-biased
$\ell(n) = \log_{1/p} n$ alın, böylece $p^{\ell(n)} = 1/n$ olur. $\varepsilon \in (0, 1)$ sabit olsun.

Üst sınır. $A_k$, $k, \ldots, k + r_k - 1$ atışlarının hepsinin tura olduğu olay olsun, $r_k = \lceil (1 + \varepsilon) \ell(k) \rceil$. Bu durumda $\mathbb{P}(A_k) = p^{r_k} \le k^{-(1 + \varepsilon)}$ olur ve bunun toplamı sonludur, dolayısıyla @thm:borel-cantelli-first gereğince yalnızca sonlu sayıda $A_k$ gerçekleşir. @prop:indep-longest-run ispatındaki gibi, sonsuz sayıda $n$ için $L_n \ge (1 + \varepsilon) \ell(n)$ olması sonsuz sayıda $A_k$ verirdi.

Alt sınır. $m = \lceil (1 - \varepsilon) \ell(n) \rceil$ alın ve ilk $n$ atışı $m$ uzunluğunda $\lfloor n/m \rfloor$ bloğa bölün. Bu durumda $p^m \ge p \, n^{-(1 - \varepsilon)}$ olur ve büyük $n$ için şu eşitsizlik geçerlidir:
$$ \mathbb{P}(L_n < m) \le (1 - p^m)^{\lfloor n/m \rfloor} \le \exp\big( - p \, n^{-(1 - \varepsilon)} \lfloor n/m \rfloor \big) \le \exp\Big( - \frac{p \, n^{\varepsilon}}{2m} \Big) $$
$m$ değeri $\log n$ gibi büyüdüğünden bu sınırların toplamı sonludur. @thm:borel-cantelli-first gereğince hemen hemen kesin olarak, yeterince büyük bütün $n$ için $L_n \ge (1 - \varepsilon) \ell(n)$ olur. $j = 2, 3, \ldots$ için $\varepsilon = 1/j$ alın.
:::

::: solution exr:indep-grundbegriffe
Ek, yasayı bağımsız değişkenlerin şu koşulu sağlayan bir $f(x_1, x_2, \ldots)$ fonksiyonu için ifade eder: $f$ hakkındaki bir olayın, $x_1, \ldots, x_n$ verildiğinde koşullu olasılığı, her $n$ için kendi olasılığına eşittir. Bu bölümün diliyle olay, her $n$ için $\sigma(X_1, \ldots, X_n)$ σ-cebirinden bağımsızdır ve sonuç, olasılığının $0$ ya da $1$ olmasıdır. Bir kuyruk olayı bu özelliğe @thm:indep-grouping gereğince sahiptir, dolayısıyla @thm:indep-kolmogorov-01 bunun bir özel hâlidir. İki akıl yürütme de aynı biçimde biter: olay, sonlu sayıda değişkene bağlı her olaydan bağımsızdır. Bu yüzden, yaklaşıklama ya da @thm:indep-pi-system ile kendisinden bağımsızdır ve $\mathbb{P}(A) = \mathbb{P}(A)^2$ olur.

$\sum_n X_n$ toplamının yakınsak olduğu olay, sonlu sayıda terim değiştiğinde değişmez, dolayısıyla her $m$ için $\sigma(X_{m+1}, X_{m+2}, \ldots)$ içindedir. Bu bir kuyruk olayıdır ve olasılığı $0$ ya da $1$'dir.
:::

::: solution exr:indep-hewitt-savage-1955
@thm:indep-hewitt-savage ispatı, olayı sonlu sayıda yerin bir olayıyla yaklaşıklar ve iki bloğu değiştirir. Bu kısa ispat, sonraki ders kitaplarındaki ispattır, örneğin [@durrett2019, Kısım 4.1]. Hewitt ve Savage başka bir yoldan, ölçülerin dışbükey kümeleri üzerinden ilerler. Çarpım uzayı üzerindeki simetrik dağılımlar dışbükey bir küme oluşturur ve uç noktaları tam olarak $\nu^{\mathbb{N}}$ çarpım dağılımlarıdır. $A$, $0 < \nu^{\mathbb{N}}(A) < 1$ olan simetrik bir küme olsun. Bu durumda $X$ değişkeninin $A$ ve $A^c$ verildiğindeki dağılımları simetriktir ve $\nu^{\mathbb{N}}$, bunların $\nu^{\mathbb{N}}(A)$ ve $\nu^{\mathbb{N}}(A^c)$ ağırlıklı bir karışımıdır. Bu iki dağılım farklıdır, dolayısıyla $\nu^{\mathbb{N}}$ uç nokta değildir ve bu yanlıştır. Böylece 0-1 yasası yapı teoreminden çıkar, yaklaşıklama ispatı ise yalnızca bağımsızlığı ve bütün terimlerin aynı dağılımlı olmasını kullanır.

Bitler için, Hewitt ve Savage'ın genişlettiği de Finetti teoremi şöyledir. $X_1, X_2, \ldots$ değiştirilebilir bir bit dizisi ise $[0, 1]$ üzerinde, her $n$ ve her $x \in \{0, 1\}^n$ için şu eşitliği sağlayan bir $\mu$ dağılımı vardır:
$$ \mathbb{P}(X_1 = x_1, \ldots, X_n = x_n) = \int_0^1 \theta^{s} (1 - \theta)^{n - s} \, \mu(d\theta), \quad s = x_1 + \cdots + x_n , $$
Yani dizi, $\mu$ dağılımlı rastgele bir $\Theta$ parametresi verildiğinde bağımsız ve aynı dağılımlıdır.

$X_n = B$ için, tek bir hilesiz bit $B$ ile dizi değiştirilebilirdir ve $\mu$, $0$'a $\frac12$, $1$'e $\frac12$ koyar. $\{x : x_n = 1 \text{ her } n \text{ için}\}$ kümesi simetriktir ve $\{B = 1\}$ olayının olasılığı $\frac12$'dir. Bir kırmızı ve bir siyah topla başlayan ve çekilen renkten bir top ekleyen Pólya torbası için $\mu$ düzgün dağılımdır. Kırmızı çekilişlerin oranının limitinin en çok $\frac12$ olduğu olay değiştirilebilirdir ve olasılığı $\frac12$'dir. Demek ki bağımsız ve aynı dağılımlı olmayan değiştirilebilir bir dizinin, olasılığı $0$'dan büyük ve $1$'den küçük olan değiştirilebilir olayları olabilir.
:::

::: solution exr:indep-longest-run-compute
`TestLongestRunCompute` testi, $2, \ldots, 11$ tohumları için $L_n - \log_2 n$ değerlerini şöyle verir.

| $n$ | en küçük | en büyük |
|---|---|---|
| $10^3$ | $-1.97$ | $1.03$ |
| $10^4$ | $-3.29$ | $3.71$ |
| $10^5$ | $-2.61$ | $3.39$ |
| $10^6$ | $-2.93$ | $5.07$ |
| $10^7$ | $-3.25$ | $8.75$ |

$10^7$ için en büyük değer, @ex:indep-longest-run-numbers örneğindeki $2$ tohumunun $32$ uzunluğundaki serisidir. Onsuz en büyük değer $1.75$ olur. Kesin beklenen değerler $\mathbb{E}[L_{1000}] = 9.3001$, $\mathbb{E}[L_{10^4}] = 12.6206$ ve $\mathbb{E}[L_{10^5}] = 15.9424$ olur ve $\log_2 n - \frac23$ değerinden en çok $0.001$ kadar farklıdır.

Yayılım $n$ ile büyümez: $L_n - \log_2 n$ dağılımı, seyrek uzun seriler dışında, birkaç birimlik aynı genişlikte kalır. Bu yüzden $L_n / \log_2 n - 1$ ifadesi $1 / \log_2 n$ mertebesindedir ve yakınsama yavaştır. $n = 10^7$ için $2$ farkı, oranda hâlâ $0.09$ eder.
:::

::: solution exr:indep-lean
```lean
open MeasureTheory ProbabilityTheory Filter

example {Ω : Type*} {m0 : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    {m : ℕ → MeasurableSpace Ω} (h_le : ∀ n, m n ≤ m0) (h_indep : iIndep m μ)
    {t : Set Ω} (ht : MeasurableSet[limsup m atTop] t) :
    μ t = 0 ∨ μ t = 1 :=
  measure_eq_zero_or_one_of_indepSet_self
    ((indep_limsup_atTop_self h_le h_indep).indepSet_of_measurableSet ht ht)

example {Ω : Type*} {m0 : MeasurableSpace Ω} (μ : Measure Ω) [IsProbabilityMeasure μ]
    {s : ℕ → Set Ω} (hs : ∀ n, MeasurableSet (s n)) (h : iIndepSet s μ) :
    μ (limsup s atTop) = 0 ∨ μ (limsup s atTop) = 1 := by
  by_cases hsum : ∑' n, μ (s n) = ⊤
  · exact Or.inr (measure_limsup_eq_one hs h hsum)
  · exact Or.inl (measure_limsup_atTop_eq_zero hsum)
```

İlk ispat, @thm:indep-kolmogorov-01 ispatıdır: `indep_limsup_atTop_self`, kuyruk σ-cebirinin kendisinden bağımsız olduğunu söyler ve `measure_eq_zero_or_one_of_indepSet_self`, $\mathbb{P}(A) = \mathbb{P}(A)^2$ eşitliğini iki değere çevirir. Mathlib bütün ifadeyi `measure_zero_or_one_of_measurableSet_limsup_atTop` olarak içerir. İkinci ispat, Borel ve Cantelli'nin iki lemmasını, `measure_limsup_atTop_eq_zero` ve `measure_limsup_eq_one` lemmalarını kullanır ve olasılıkların toplamına göre ikiye ayrılır. İlk örnek üzerinden bir ispat, @chk:indep-tail kutusundaki gibi, $\limsup_n A_n$ kümesinin olayların kuyruk σ-cebiri için ölçülebilir olduğu bilgisini gerektirir.
:::
