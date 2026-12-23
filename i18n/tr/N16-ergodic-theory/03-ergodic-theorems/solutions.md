---
title: "Çözümler"
source: content/N16-ergodic-theory/03-ergodic-theorems/solutions.md
source_hash: "0ed5fe31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bkh-opening
1. $\frac15 = \frac{3}{15}$ sayısının basamakları $0011$'in yinelenmesidir, dolayısıyla oran $\frac12$'ye yakınsar.
2. Her küme değişmezdir, dolayısıyla $\mathcal{I} = \mathcal{B}$ ve $\mathbb{E}[f \mid \mathcal{I}] = f$'dir. Gerçekten de her $N$ için $A_N f = f$'dir.
3. Değişmez kümeler, $\frac12$'ye göre simetrik olan ölçülebilir kümelerdir. Demek ki $\mathbb{E}[f \mid \mathcal{I}](x) = \frac{f(x) + f(1 - x)}{2} = \frac{x^2 + (1 - x)^2}{2}$'dir. Bu fonksiyon simetriktir ve her simetrik küme üzerindeki integrali $f$'ninkiyle aynıdır.
:::

::: answer chk:bkh-mean
1. $Uf = f$ ise $f_0 = 0$ ve $f_{n+1} = f_n$, dolayısıyla $f = 0$ olur. Buradan $H^U = \{0\}$ çıkar ve her $f \in \ell^2$ için $A_N f \to 0$ olur.
2. $\lVert U^*f \rVert \le \lVert f \rVert$ olduğunu kullanır. Matris $(1, 0)$'ı kendisine gönderir. Eşlenik operatörünün satırları $(1, 0)$ ve $(1, 1)$'dir ve bu operatör $(1, 0)$'ı $(1, 1)$'e gönderir. Matris bir büzülme değildir, çünkü $(0, 1)$'i $(1, 1)$'e gönderir.
3. Evet. $e_k(x + \alpha) = e^{2 \pi i k \alpha} e_k(x)$'tir ve $\alpha$ irrasyonel olduğundan $e^{2 \pi i k \alpha} \ne 1$'dir. Demek ki $h = \frac{1}{e^{2 \pi i k \alpha} - 1} e_k$, $h \circ R_\alpha - h = e_k$ eşitliğini sağlar.
:::

::: answer chk:bkh-khinchin
1. $\mu(A) = \frac12$'dir ve $\mu(A \cap T^{-n}A)$, $n$ çift sayı ise $\frac12$, tek sayı ise $0$'dır. Sınır $\frac14 - \frac18 = \frac18$'dir, dolayısıyla koşul çift $n$ sayıları için sağlanır. Ortalama $\frac14$'tür. Burada $\mu(A)^2$'ye eşittir ve $T$, $[0, 1)$ üzerinde ergodik değildir, ama $A$ ile tümleyeninin yerlerini değiştirir.
2. Bu, ilk $N$ tam sayı arasında bir iyi $n$ verir. Sınırlı boşluklar için, bütün $M$'ler için aynı $N$ ile, her $[M, M + N)$ bloğunda bir iyi $n$'ye ihtiyacımız var.
:::

::: answer chk:bkh-maximal
1. Olanaklıdır. İrrasyonel bir $\alpha \in (0, 1)$ kadar $R_\alpha$ dönmesini ve $f = \alpha - 1_{[1 - \alpha, 1)}$ fonksiyonunu alın; böylece $\int f \, d\mu = 0$ olur. @ex:bkh-interval gereğince $x \in [0, 1)$ için $S_N f(x) = R_\alpha^N x - x$'tir. $x$'in yörüngesi yoğundur, dolayısıyla $x$'ten büyük bir noktası vardır. Demek ki bir $N$ için $S_N f(x) > 0$'dır ve $E = X$ olur. $f = 0$ fonksiyonu bir örnek değildir, çünkü o zaman $E$ boştur.
2. $M_N \circ T$ fonksiyonu negatif değildir, dolayısıyla $E_N$ üzerindeki integrali en çok $X$ üzerindeki integralidir. $T$, $\mu$'yü koruduğundan bu, $\int_X M_N \, d\mu$'dür.
3. $\lambda \le \lVert f \rVert_1$ için, çünkü o zaman sağ taraf en az $1$'dir.
:::

::: answer chk:bkh-pointwise
1. Bir döngü boyunca ortalamalar $f$'nin döngü üzerindeki ortalamasına yakınsar. $\mathcal{I}$'deki kümeler döngülerin birleşimleridir.
2. Hayır. Maksimal ergodik teoremi kullanır ve $L^1$ içindeki limiti, $L^2$ içindeki limit olmadan verir.
3. Koşullu beklenen değerin $X \in \mathcal{I}$ kümesiyle tanımından $\int f \, d\mu = \int \mathbb{E}[f \mid \mathcal{I}] \, d\mu = 0$ olur. $f \ge 0$ varsayımı kullanılmaz.
:::

::: answer chk:bkh-ergodic
1. $11$ kelimesinin sıklığı $\frac14$'tür. Çift numaralı yerlerde $\sigma^2$ dönüşümünü kullanırız. Bu, sembol çiftleri üzerindeki Bernoulli kaydırmasıdır, dolayısıyla ergodiktir. Çift numaralı yerler arasındaki sıklık da $\frac14$'tür ve bütün yerler arasında $\frac18$'dir.
2. Oran $\int_0^{1/4} \rho \, dm = \frac2\pi \arcsin \sqrt{\tfrac14} = \frac13$'tür.
3. Hayır. $4$ tabanında basamaklar $1, 1, 1, \dots$'dir. Sayı $\frac13$'tür ve rasyonel bir sayı hiçbir tabanda normal değildir.
:::

::: answer chk:bkh-kingman
1. Evet, çünkü $\sqrt{m + n} \le \sqrt m + \sqrt n$'dir. Limit $0$'dır ve infimumdur, ama hiçbir $n$ için $\frac{a_n}{n} = 0$ değildir.
2. Herhangi bir sistemi ve $g_n = n - n^2$ sabitlerini alın. O zaman $g_1 = 0$ ve $g_{m+n} = g_m + g_n - 2mn \le g_m + g_n$ olur. Ayrıca $\frac{g_n}{n} = 1 - n \to -\infty$'dur.
3. $\lambda = \lim_n \frac1n \log \lVert A^n \rVert$'dir. @thm:man-gelfand gereğince bu, $A$'nın $r$ spektral yarıçapı için $\log r$'dir. $A$ nilpotent ise $r = 0$ ve $\lambda = -\infty$ olur.
:::

::: answer chk:bkh-speed
1. En çok $\frac1N$ gibi. İki dalga da $L^2$ içinde eş sınırdır (@chk:bkh-mean), dolayısıyla $\lVert A_N f \rVert_2 \le \frac CN$ olur. @prop:bkh-best-rate gereğince $N \lVert A_N f \rVert_2$, $0$'a yakınsamaz.
2. Burada $f = e_1 \circ T - e_1$ ve $S_N f = e_{2^N} - e_1$'dir. Bu iki dalga ortogonaldir, dolayısıyla $\lVert A_N f \rVert_2 = \frac{\sqrt2}{N}$ olur.
3. Çok az şey. $N = 10^6$ için $\lvert S_N f \rvert \le 10^3$ olmasından ve $\lvert f \rvert \le 1$'den yalnızca $\lvert A_{10^7} f \rvert \le \frac{10^3 + 9 \cdot 10^6}{10^7} = 0.9001$ elde ederiz.
:::

::: answer chk:bkh-computing
1. Hayır. Bütün kısmi toplamlar, mutlak değeri en çok $10^{15} < 2^{53}$ olan tam sayılardır ve $64$ bitlik kayan noktalı sayılar bunları kesin olarak gösterir.
2. Her $W$ ortogonaldir ve $\lVert W \rVert = 1$'dir, dolayısıyla her $r = 1$ olur ve çıktı, yuvarlama farkıyla $0$'dır.
3. $c > 0$ ile $c \lVert W \rVert \le \lVert W \rVert' \le C \lVert W \rVert$ ise iki çıktı arasındaki fark en çok $\frac1N \max(\lvert \log c \rvert, \lvert \log C \rvert)$'dir. Bir matrisler uzayı üzerindeki bütün normlar denktir.
:::

## Çözümler

::: solution exr:bkh-permutation
$p$, $x$'i içeren döngünün uzunluğu olsun ve $c = \sum_{n=0}^{p-1} f(T^n x)$ döngü üzerindeki toplam olsun. $0 \le r < p$ olmak üzere $N = qp + r$ için $\lvert S_N f(x) - qc \rvert \le p \max \lvert f \rvert$ olur. $N$'ye bölün. $\frac qN \to \frac1p$ olduğundan limit $\frac cp$, yani $f$'nin döngü üzerindeki ortalamasıdır.
:::

::: solution exr:bkh-axis
$\varphi \in (0, 2\pi)$ kadar bir dönme yalnızca eksenin noktalarını sabit bırakır. Demek ki $H^U = \mathbb{R}u$ ve $Pf = \langle u, f \rangle u$'dur. $h = f - Pf$ vektörü $u$'ya dik düzlemdedir. Bu düzlemi, $U$ dönmesi $e^{i\varphi}$ ile çarpma olacak biçimde $\mathbb{C}$ ile özdeşleştirin. O zaman
$$ \lVert A_N f - Pf \rVert = \lVert A_N h \rVert = \frac{\lVert h \rVert}{N} \Big\lvert \frac{e^{iN\varphi} - 1}{e^{i\varphi} - 1} \Big\rvert = \frac{\lvert \sin (N\varphi/2) \rvert}{N \lvert \sin (\varphi/2) \rvert} \, \lVert f - Pf \rVert . $$
$N\varphi$, $2\pi$'nin bir katı ise hata $0$'dır. Her durumda en çok $\frac{\lVert f - Pf \rVert}{N \lvert \sin (\varphi/2) \rvert}$'dir.
:::

::: solution exr:bkh-no-limit
$n$ numaralı basamak, bir $j \ge 1$ için $(2j)! \le n < (2j + 1)!$ ise $1$, değilse $0$ olsun. Bu dizi bir yerden sonra yalnızca birlerden oluşmaz, dolayısıyla bunlar bir sayının basamaklarıdır.

İlk $N = (2j + 1)! - 1$ basamağın en az $(2j + 1)! - (2j)!$ tanesi birdir. Demek ki oran en az $1 - \frac{1}{2j + 1}$'dir ve bu $1$'e yakınsar. İlk $N = (2j)! - 1$ basamak arasında bütün birler $(2j - 1)!$'den önceki yerlerdedir. Demek ki oran en çok $\frac{(2j - 1)!}{(2j)! - 1}$'dir ve bu $0$'a yakınsar.
:::

::: solution exr:bkh-third
Bir $A$ kümesi ancak ve ancak çember üzerinde $A + \frac13 = A$ ise değişmezdir: $R_{1/3}^{-1}A = A - \frac13$'tür. Demek ki $\mathcal{I}$, periyodu $\frac13$ olan Borel kümelerinden oluşur. Şunu ileri sürüyoruz:
$$ \mathbb{E}[f \mid \mathcal{I}](x) = \frac{f(x) + f(x + \frac13) + f(x + \frac23)}{3} . $$
Sağ taraf değişmezdir, dolayısıyla @lem:bkh-invariant gereğince $\mathcal{I}$-ölçülebilirdir. $A \in \mathcal{I}$ için üç terimin her birinin $A$ üzerindeki integrali $\int_A f \, dm$'dir, çünkü dönme $m$'yi ve $A$'yı korur.

$f = e_k$ için, $\omega = e^{2 \pi i / 3}$ olmak üzere, toplam $\frac13 (1 + \omega^k + \omega^{2k}) e_k$'dir. Bu, $k$ sayısı $3$'e bölünüyorsa $e_k$, bölünmüyorsa $0$'dır.
:::

::: solution exr:bkh-lp
$K > 0$ için, $\lvert f \rvert \le K$ olan yerde $f_K = f$, diğer yerlerde $f_K = 0$ olsun. Baskın yakınsaklıktan $K \to \infty$ için $\lVert f - f_K \rVert_p \to 0$ olur. Minkowski eşitsizliği gereğince ve $T$ integralleri koruduğundan $\lVert A_N(f - f_K) \rVert_p \le \lVert f - f_K \rVert_p$'dir. Koşullu beklenen değer $L^p$'nin de bir büzülmesidir: gerçek fonksiyonlar için bu @prop:cexp-contraction önermesidir; karmaşık fonksiyonlar için onu iki kısma da uygular ve en çok $2$ çarpanını elde ederiz. Demek ki
$$ \lVert A_N f - \mathbb{E}[f \mid \mathcal{I}] \rVert_p \le 3 \lVert f - f_K \rVert_p + \lVert D_N \rVert_p , \qquad D_N = A_N f_K - \mathbb{E}[f_K \mid \mathcal{I}] . $$
$K$'yi sabit tutalım. $f_K$ fonksiyonu sınırlıdır, dolayısıyla @thm:bkh-von-neumann gereğince $\lVert D_N \rVert_2 \to 0$ olur. $p \le 2$ ise bir olasılık uzayı üzerinde $\lVert D_N \rVert_p \le \lVert D_N \rVert_2$'dir. $p > 2$ ise $\lvert D_N \rvert \le 4K$ sınırını kullanır ve $\int \lvert D_N \rvert^p \, d\mu \le (4K)^{p-2} \int \lvert D_N \rvert^2 \, d\mu \to 0$ elde ederiz. Demek ki sol tarafın üst limiti her $K$ için en çok $3 \lVert f - f_K \rVert_p$'dir ve bu üst limit $0$'dır. Ergodik bir sistemde @lem:bkh-invariant lemmasının 4. maddesi $\int f \, d\mu$ limitini verir.
:::

::: solution exr:bkh-zero
@thm:bkh-birkhoff gereğince hemen her yerde $\mathbb{E}[f \mid \mathcal{I}] = 0$'dır. Demek ki $\int f \, d\mu = 0$'dır ve $f \ge 0$, hemen her yerde $f = 0$ verir.

$f$'nin integrallenebilir olması gerekli değildir. $f \ge 0$ ölçülebilir olsun ve $f_1 = \min(f, 1)$ olsun. Bu fonksiyon integrallenebilirdir ve $0 \le A_N f_1 \le A_N f \to 0$ olur. Demek ki hemen her yerde $f_1 = 0$ ve o zaman hemen her yerde $f = 0$'dır.
:::

::: solution exr:bkh-next-term
$f(T^n x) = S_{n+1} f(x) - S_n f(x)$'tir. Demek ki
$$ \frac{f(T^n x)}{n} = \frac{n + 1}{n} A_{n+1} f(x) - A_n f(x) . $$
@thm:bkh-birkhoff gereğince hemen hemen her $x$ için iki terimin de sonlu limiti aynıdır ve fark $0$'a yakınsar.
:::

::: solution exr:bkh-infinite
$K \ge 1$ bir tam sayı ve $f_K = \min(f, K)$ olsun. Bu fonksiyon sınırlıdır ve sistem ergodiktir. Demek ki bir $Z_K$ sıfır ölçülü kümesi dışında $A_N f \ge A_N f_K \to \int f_K \, d\mu$ olur. $\bigcup_K Z_K$ sıfır ölçülü kümesi dışında, bütün $K$ için $\liminf_N A_N f \ge \int f_K \, d\mu$ elde ederiz. Monoton yakınsaklıktan sağ taraf $\int f \, d\mu = \infty$'a gider.
:::

::: solution exr:bkh-every-base
@cor:bkh-normal gereğince her $b \ge 2$ için $b$ tabanında normal olmayan sayılar bir $Z_b$ sıfır ölçülü kümesi oluşturur. Sayılabilir çoklukta taban vardır, dolayısıyla $\bigcup_{b \ge 2} Z_b$ bir sıfır ölçülü kümedir. Onun dışındaki her sayı bütün tabanlarda normaldir.
:::

::: solution exr:bkh-past
$T^{-1}$ dönüşümü $\mu$'yü korur, çünkü $\mu(TA) = \mu(T^{-1}(TA)) = \mu(A)$'dır. Onun değişmez σ-cebiri $\{ A : TA = A \}$'dır. $TA = A$ ise $A = T^{-1}(TA) = T^{-1}A$, $T^{-1}A = A$ ise $TA = A$ olur. Demek ki iki dönüşümün değişmez σ-cebiri aynı $\mathcal{I}$'dir. $T$ için ve $T^{-1}$ için @thm:bkh-birkhoff gereğince iki limit de hemen her yerde $\mathbb{E}[f \mid \mathcal{I}]$'dir.
:::

::: solution exr:bkh-transfer
$f^* = \mathbb{E}[f \mid \mathcal{I}]$ olsun. Toplam teleskopiktir, dolayısıyla hemen her yerde $A_N f = \frac1N (g \circ T^N - g)$'dir ve @thm:bkh-birkhoff gereğince bu, hemen her yerde $f^*$'ye yakınsar. $\varepsilon > 0$ olsun. $T^N$, $\mu$'yü koruduğundan
$$ \mu \{ \lvert g \circ T^N \rvert > \varepsilon N \} = \mu \{ \lvert g \rvert > \varepsilon N \} \to 0 , $$
çünkü $\lvert g \rvert$ her yerde sonludur. Demek ki $\mu \{ \lvert A_N f \rvert > 2 \varepsilon \} \to 0$ olur. @prop:lsp-modes gereğince hemen her yerdeki bir limit, ölçüde de limittir; dolayısıyla $\mu \{ \lvert f^* \rvert > 3 \varepsilon \} \le \mu \{ \lvert f^* - A_N f \rvert > \varepsilon \} + \mu \{ \lvert A_N f \rvert > 2 \varepsilon \} \to 0$ olur. Buradan hemen her yerde $f^* = 0$ ve $\int f \, d\mu = \int f^* \, d\mu = 0$ çıkar.
:::

::: solution exr:bkh-differences
$h_k = \frac1k \sum_{i=1}^{k} 1_{T^{-n_i}A}$ olsun. O zaman $\int h_k \, d\mu = \mu(A)$'dır ve Cauchy-Schwarz eşitsizliği gereğince $\int h_k^2 \, d\mu \ge \mu(A)^2$ olur. $i < j$ için
$$ \mu(T^{-n_i}A \cap T^{-n_j}A) = \mu \big( T^{-n_i}(A \cap T^{-(n_j - n_i)}A) \big) = \mu(A \cap T^{-(n_j - n_i)}A) . $$
Bütün bu sayıların en çok $c = \mu(A)^2 - \varepsilon$ olduğunu varsayalım. O zaman $c \ge 0$'dır. $k^2 \int h_k^2 \, d\mu$ için olan çift toplamda $i = j$ olan $k$ terim en çok $1$'dir, dolayısıyla
$$ \mu(A)^2 \le \int h_k^2 \, d\mu \le \frac1k + c = \frac1k + \mu(A)^2 - \varepsilon . $$
Bu, $k > \frac1\varepsilon$ için yanlıştır.

Şimdi $R$, @eq:bkh-khinchin koşulunu sağlayan $n \ge 1$ sayılarının kümesi olsun ve $R$'nin sindetik olmadığını varsayalım. O zaman her $L$ için $R$'nin dışında $L$ ardışık pozitif tam sayıdan oluşan bir blok vardır. $n_1 = 1$ olsun. $n_1 < \dots < n_j$ seçilmişse, $M, M + 1, \dots, M + n_j$ sayıları $R$'nin dışında olacak biçimde bir $M \ge 1$ alın ve $n_{j+1} = M + n_j$ olsun. $i \le j$ olmak üzere $n_{j+1} - n_i$ farkları bu bloktadır. Demek ki $i < j$ olan hiçbir $n_j - n_i$ farkı $R$'de değildir. Bu, birinci kısımla çelişir.
:::

::: solution exr:bkh-return-to-zero
$A = \{ x : S_n f(x) \ne 0 \text{, şu değerlerin her biri için: } n \ge 1 \}$ olsun. $x \in X$ olsun ve $i < j$, $T^i x \in A$ ve $T^j x \in A$ olan iki an olsun. @eq:bkh-cocycle gereğince $S_j f(x) - S_i f(x) = S_{j-i} f(T^i x) \ne 0$'dır. Demek ki $T^i x \in A$ olan $i < N$ anları için $S_i f(x)$ tam sayılarının hepsi birbirinden farklıdır. Bunlar $m_N = \max_{n \le N} \lvert S_n f(x) \rvert$ olmak üzere $-m_N$ ile $m_N$ arasındadır. Demek ki
$$ S_N 1_A(x) \le 2 m_N + 1 . $$
@thm:bkh-birkhoff ve ergodiklik gereğince hemen hemen her $x$ için $\frac{S_n f(x)}{n} \to 0$ olur. Böyle bir $x$ için $\frac{m_N}{N} \to 0$ da olur: $\varepsilon > 0$ verildiğinde bütün $n \ge n_0$ için $\lvert S_n f(x) \rvert \le \varepsilon n$, dolayısıyla $m_N \le \varepsilon N + m_{n_0}$'dır. Buradan hemen her yerde $A_N 1_A \to 0$ çıkar. Limit $\mu(A)$'dır, dolayısıyla $\mu(A) = 0$'dır.

O zaman $\bigcup_{k \ge 0} T^{-k}A$ bir sıfır ölçülü kümedir. $x$ onun dışında olsun. $S_{n_1} f(x) = 0$ olan bir $n_1 \ge 1$ vardır. $T^{n_1}x \notin A$ olduğundan $S_m f(T^{n_1}x) = 0$ olan bir $m \ge 1$ vardır ve $S_{n_1 + m} f(x) = S_{n_1} f(x) + S_m f(T^{n_1}x) = 0$ olur. Bu yolla sonsuz çoklukta sıfır buluruz. Ergodiklik yalnızca $\frac{S_n f}{n} \to 0$ için kullanılır.
:::

::: solution exr:bkh-zero-exponent
Birinci matrise $D$, ikincisine $J$ deyin. O zaman $J^2$ birim matristir ve $D J = J D^{-1}$'dir. $M_1, \dots, M_{k-1}$ arasındaki $J$ çarpanlarının sayısı çift ise $\eta_k = 1$, tek ise $\eta_k = -1$ olsun. $B_k$, $M_k = D$ olayı olsun. $n$ üzerinden tümevarımla
$$ M_n \cdots M_1 = J^{s_n} D^{W_n} , \qquad W_n = \sum_{k=1}^{n} \eta_k 1_{B_k} , $$
burada $s_n$, $J$ çarpanlarının sayısıdır: yeni bir $D$ çarpanı, işareti $\eta_{n+1}$ olmak üzere $D J^{s_n} D^{W_n} = J^{s_n} D^{W_n \pm 1}$ verir. $J$ matrisi normu korur ve $D^w$'nin köşegenindeki elemanlar $2^w$ ve $2^{-w}$'dir. Demek ki $\log \lVert M_n \cdots M_1 \rVert = \lvert W_n \rvert \log 2$ olur.

$\mathbb{E}[W_n^2]$'yi hesaplarız. $k = l$ olan terimlerin toplamı $\frac n2$'dir. $k < l$ olsun; $M_i = J$ ise $\tau_i = -1$, $M_i = D$ ise $\tau_i = 1$ olsun. O zaman $\eta_l = \eta_k \tau_k \tau_{k+1} \cdots \tau_{l-1}$'dir ve $B_k$ üzerinde $\tau_k = 1$'dir. Demek ki
$$ \mathbb{E}[\eta_k 1_{B_k} \eta_l 1_{B_l}] = \mathbb{E}[1_{B_k} \tau_{k+1} \cdots \tau_{l-1} 1_{B_l}] = \tfrac12 \cdot \mathbb{E}[\tau_{k+1}] \cdots \mathbb{E}[\tau_{l-1}] \cdot \tfrac12 . $$
$\mathbb{E}[\tau_i] = 0$ olduğundan bu, $l = k + 1$ için $\frac14$ ve $l > k + 1$ için $0$'dır. Demek ki $\mathbb{E}[W_n^2] = \frac n2 + 2 (n - 1) \frac14 = n - \frac12$ olur.

@eq:bkh-exponent-inf ve Cauchy-Schwarz eşitsizliği gereğince her $n$ için şu sağlanır:
$$ \lambda \le \frac1n \, \mathbb{E}\big[ \log \lVert M_n \cdots M_1 \rVert \big] = \frac{\log 2}{n} \, \mathbb{E}[\lvert W_n \rvert] \le \frac{\log 2}{\sqrt n} $$
Demek ki $\lambda \le 0$'dır. Bütün normlar en az $1$'dir, dolayısıyla $\lambda \ge 0$'dır. Tek başına $D$ matrisinin üssü $\log 2$'dir.
:::

::: solution exr:bkh-no-rate
$c_j = 20^{-j}$ olsun. $k_1, k_2, \dots \ge 1$ tam sayılarını ve $N_1 < N_2 < \dots$ anlarını seçer ve şunu koyarız:
$$ f = \sum_{j=1}^{\infty} c_j e_{k_j} . $$
Seri her seçim için düzgün yakınsar. Demek ki $f$ süreklidir, $\int f \, dm = 0$'dır ve $A_N f = \sum_j c_j A_N e_{k_j}$'dir.

$i < j$ için $k_i$ ve $N_i$'nin seçildiğini varsayalım. $k \ne 0$ için geometrik toplam, bütün $x$ için $\lvert A_N e_k(x) \rvert \le \frac{1}{N \lvert \sin \pi k \alpha \rvert}$ verir. Demek ki şunları sağlayan bir $N_j > N_{j-1}$ seçebiliriz:
$$ a_{N_j} \le \frac{c_j}{j} , \qquad \sum_{i < j} c_i \, \lvert A_{N_j} e_{k_i}(x) \rvert \le \frac{c_j}{10} \quad \text{şu noktaların her biri için: } x . $$
@thm:dirichlet-approximation gereğince, $k_j \alpha$'nın en yakın tam sayıya $\delta$ uzaklığının $2 \pi N_j \delta \le \frac{1}{10}$ eşitsizliğini sağladığı bir $k_j \ge 1$ vardır. $0 \le n < N_j$ için $\lvert e_{k_j}(x + n\alpha) - e_{k_j}(x) \rvert \le 2 \pi n \delta \le \frac{1}{10}$ olur. Demek ki bütün $x$ için $\lvert A_{N_j} e_{k_j}(x) \rvert \ge \frac{9}{10}$'dur.

Sonraki terimler küçüktür: $\sum_{i > j} c_i = \frac{c_j}{19}$. Birlikte, her $x$ ve her $j$ için
$$ \lvert A_{N_j} f(x) \rvert \ge \Big( \frac{9}{10} - \frac{1}{10} - \frac{1}{19} \Big) c_j \ge \frac{c_j}{2} \ge \frac j2 \, a_{N_j} . $$
Demek ki üst limit her $x$'te $\infty$'dur. Her $x$ için aynısı, $f$'nin gerçek kısmı ya da sanal kısmı için geçerlidir. @thm:bkh-krengel hemen hemen bütün $x$ için tek bir gerçek fonksiyon verir ve aralığın $m$'yi koruyan her tersinir ergodik dönüşümü için geçerlidir.
:::

::: solution exr:bkh-wiener-wintner
*Eşitsizlik.* $n < 0$ ve $n \ge N$ için $u_n = 0$ koyun ve $s = \sum_n u_n$ olsun. Her $u_n$, $\sum_m \sum_{h=0}^{H-1} u_{m-h}$ içinde $H$ kez görünür ve iç toplam, $0 \le m \le N + H - 2$ dışında $0$'dır. Cauchy-Schwarz eşitsizliği gereğince
$$ H^2 \lvert s \rvert^2 \le (N + H) \sum_m \Big\lvert \sum_{h=0}^{H-1} u_{m-h} \Big\rvert^2 \le (N + H) \bigg( H \sum_n \lvert u_n \rvert^2 + 2 \sum_{h=1}^{H-1} (H - h) \Big\lvert \sum_n u_{n+h} \overline{u_n} \Big\rvert \bigg) , $$
çünkü farkı $h$ olan bir indis çifti iç toplamların $H - h$ tanesinde görünür. $\sum_n \lvert u_n \rvert^2 \le N$ ve $H - h \le H$ eşitsizliklerini kullanın ve $N^2 H^2$'ye bölün.

*Dalgalar.* $T$ ikiye katlama dönüşümü, $k \ne 0$ ve $u_n = e^{2 \pi i n \theta} e_k(T^n x)$ olsun. O zaman $u_{n+h} \overline{u_n} = e^{2 \pi i h \theta} \, e_{k(2^h - 1)}(T^n x)$ olur. $\sum_n u_{n+h} \overline{u_n}$'nin mutlak değeri $\theta$'ya bağlı değildir. @thm:bkh-birkhoff gereğince her $h \ge 1$ için $e_{k(2^h - 1)}$'in ortalamaları, bir $Z_{k,h}$ sıfır ölçülü kümesi dışında $0$'a yakınsar. $\bigcup_h Z_{k,h}$ dışındaki $x$ için eşitsizlik şunu verir:
$$ \limsup_{N \to \infty} \ \sup_{\theta \in \mathbb{R}} \Big\lvert \frac1N \sum_{n=0}^{N-1} e^{2 \pi i n \theta} e_k(T^n x) \Big\rvert^2 \le \frac1H \quad \text{şu değerlerin her biri için: } H , $$
dolayısıyla ortalamalar bütün $\theta$ için $0$'a yakınsar. $k = 0$ için $e^{2 \pi i n \theta}$'nın ortalamaları, tam sayı olan bir $\theta$ için $1$'e, diğer her $\theta$ için $0$'a yakınsar. Demek ki öyle bir $Z$ sıfır ölçülü kümesi vardır ki bütün $x \notin Z$, bütün $\theta$ ve bütün trigonometrik polinomlar için ortalamalar yakınsar.

*Bütün integrallenebilir fonksiyonlar.* Trigonometrik polinomlar $L^2(\mathbb{T})$ içinde yoğundur (@thm:hilb-trig-complete) ve sınırlı fonksiyonlar $L^1(\mathbb{T})$ içinde yoğundur. $\lVert \cdot \rVert_1 \le \lVert \cdot \rVert_2$ olduğundan $\lVert f - p_j \rVert_1 \le 4^{-j}$ olan $p_j$ trigonometrik polinomları vardır. $\lvert f - p_j \rvert$ için @cor:bkh-weak-bound gereğince
$$ m \Big\{ \sup_{N \ge 1} A_N \lvert f - p_j \rvert > 2^{-j} \Big\} \le 2^{-j} . $$
@prop:mct-borel-cantelli gereğince hemen hemen her $x$ bu kümelerin yalnızca sonlu tanesindedir. $x \notin Z$ böyle bir nokta ve $\theta \in \mathbb{R}$ olsun. Bütün büyük $j$'ler ve bütün $N$ için $e^{2 \pi i n \theta} f(T^n x)$ ile $e^{2 \pi i n \theta} p_j(T^n x)$'in ortalamaları arasındaki fark en çok $2^{-j}$'dir. İkinciler $N \to \infty$ için yakınsar. Demek ki birinciler bir Cauchy dizisidir ve yakınsarlar. İstisna olan $x$'lerin kümesi $\theta$'ya bağlı değildir.
:::

::: solution exr:bkh-fibonacci-run
`averages` paketinin `TopExponent` fonksiyonunu, tek bir rastgele üreteçle (tohumu $(4, 16)$ olan PCG) $10^5$ adımlık $100$ blok için çağırın. $l_1, \dots, l_{100}$ sonuçlar olsun. Ortalamaları $0.12395$'tir. $l_i$'lerin standart sapmasının $\sqrt{100}$'e bölümü standart hatadır, yani $0.000116$'dır. Demek ki $\lambda$, iki standart hatalık aralık olan $0.12372$ ile $0.12418$ arasında olmalıdır.

Bilinen $0.12398$ değeri bu aralıktadır, ortalamanın $0.2$ standart hata üstündedir. Buna güvenemeyiz. İki standart hatalık bir aralık yaklaşık yirmi çalıştırmanın birinde yanlıştır. @sec:bkh-computing kısmındaki $1$ tohumu için yanlıştır. Bir hata daha vardır, çünkü her blok birim matrisle başlar. @eq:bkh-exponent-inf gereğince, operatör normu için bir bloğun beklenen değeri en az $\lambda$'dır. @ex:bkh-fibonacci örneğindeki sınırlar $n$ adım için $\lambda$'nın yaklaşık $\frac{0.7}{n}$ üstündedir. Demek ki bu yanlılık yaklaşık $10^{-5}$'tir. Program operatör normunun yerine en büyük elemanı alır. Bu, bir bloğu en çok $\frac{\log 2}{10^5} < 10^{-5}$ kadar düşürür. İki hata da standart hatanın yanında küçüktür.
:::

::: solution exr:bkh-lean
```lean
import Mathlib.Analysis.Subadditive

open Filter Topology

theorem fekete (a : ℕ → ℝ) (h0 : ∀ n, 0 ≤ a n)
    (h : ∀ m n, a (m + n) ≤ a m + a n) :
    ∃ l, Tendsto (fun n => a n / n) atTop (𝓝 l) := by
  have hs : Subadditive a := h
  have hb : BddBelow (Set.range fun n => a n / n) := by
    refine ⟨0, ?_⟩
    rintro _ ⟨n, rfl⟩
    exact div_nonneg (h0 n) n.cast_nonneg
  exact ⟨hs.lim, hs.tendsto_lim hb⟩
```

`Subadditive a`, bütün $m, n$ için eşitsizliktir. Mathlib'in `Subadditive.tendsto_lim` teoremi $\frac{a_n}{n}$ sayılarının alttan sınırlı olmasını gerektirir ve burada $0$ bir sınırdır. Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
