---
title: Çözümler
source: content/P3-probability-theory/13-brownian-motion/solutions.md
source_hash: "fdd6778e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:brown-scaling-walks
1. $n = 100$ için değer $\min(25, 75)/100 = 0.25$'tir. $n = 10$ için değer $\min(\lfloor 2.5 \rfloor, \lfloor 7.5 \rfloor)/10 = 0.2$'dir.
2. $\frac12$ ve $1$ zamanlarına uygulanan @prop:brown-walk-fdd ispatı gereğince, iki artımın vektörü, bağımsız $N(0, \frac12)$ koordinatlı bir $D$ vektörüne yakınsar.
3. Evet: vektör, bağımsız normal adımların doğrusal bir görüntüsüdür, bu yüzden her $n$ için Gauss'tur. Kovaryansı $\min(\lfloor nt_i \rfloor, \lfloor nt_j \rfloor)/n$'dir. Bu, $nt_i$ sayıları tam sayı olduğunda $\min(t_i, t_j)$'ye eşittir.
:::

::: answer chk:brown-definition
1. $B_3 - B_1 \sim N(0, 2)$ ve $\operatorname{Cov}(B_1, B_3 - B_1) = 1 - 1 = 0$'dır.
2. Hayır: $c(1, 1) - 2c(1, 2) + c(2, 2) = 1 - 4 + 2 = -1 < 0$.
3. Evet, her $(t_i Z)_i$ vektörü $Z$'nin doğrusal bir görüntüsüdür. Kovaryans $st$'dir. Bu bir Brown hareketi değildir: $\operatorname{Var} X_2 = 4 \ne 2$ ve $X_1 = Z$ ile $X_2 - X_1 = Z$ artımları bağımsız değildir.
:::

::: answer chk:brown-levy
1. $s_{1,1}(\frac14) = \frac14$ olduğundan $P_1(\frac12) = \frac12 Z_0 + \frac12 Z_{1,1}$ ve $P_1(\frac14) = \frac14 Z_0 + \frac14 Z_{1,1}$'dir.
2. $\operatorname{Var} P_1(\frac14) = \frac1{16} + \frac1{16} = \frac18$. Eksik olan $\frac18 = s_{2,1}(\frac14)^2$ terimi $2$ düzeyinden gelir. Daha yüksek düzeyler $\frac14$ noktasında sıfırdır.
3. $\lvert F_n \rvert$'nin supremumu, $n$ düzeyindeki $2^{n-1}$ teriminin en büyüğüdür. Hepsinin aynı anda küçük olması gerekir. Birleşim sınırı $2^{n-1}$ çarpanı kadar kayba yol açar, ama Gauss kuyruğu bunu yener.
:::

::: answer chk:brown-invariance
1. $2 B_{t/4}$, $c = \frac14$ ile yapılan ölçeklemedir, bu yüzden dağılımı $N(0, t)$'dir. Ayrıca $B_9 - B_5 \sim N(0, 4)$.
2. $\mathbb{P}(M_4 \ge 2) = \mathbb{P}(M_1 \ge 2/\sqrt{4}) = \mathbb{P}(M_1 \ge 1)$. İkisi eşittir.
3. Varyans $2t - 2t + t = t$'dir. $s < t$ için kovaryans $2s - \min(2s, t) - s + s = 2s - \min(2s, t)$'dir. Bu, $t \ge 2s$ için $0$'dır ve $\min(s, t) = s$ değildir. Bu yüzden bir Brown hareketi değildir.
:::

::: answer chk:brown-paths
1. $Q = n \cdot n^{-2} = 1/n$, limiti $0$'dır.
2. $\mathbb{E} Q = 1$ ve $\operatorname{Var} Q = 2\big(\frac1{16} + \frac9{16}\big) = \frac54$.
3. $B_t / t \sim N(0, 1/t)$ ve $\mathbb{P}(\lvert B_t / t \rvert > 1) = \mathbb{P}(\lvert Z \rvert > \sqrt{t}) \to 1$. $B$'nin, olasılığı $p > 0$ olan bir olayda $0$ noktasında türevi olduğunu varsayın. O zaman bir $K$ ve bir $\delta > 0$ için, her $t \in (0, \delta]$ için $\lvert B_t / t \rvert \le K$ olması olayının olasılığı en az $p/2$'dir. Yani her $t \le \delta$ için $\mathbb{P}(\lvert B_t / t \rvert \le K) \ge p/2$ olur. Ama $\mathbb{P}(\lvert B_t / t \rvert \le K) = \mathbb{P}(\lvert Z \rvert \le K\sqrt{t}) \to 0$ olur; bu bir çelişkidir. Demek ki $B$'nin $0$ noktasında türevi olma olasılığı $0$'dır.
:::

::: answer chk:brown-martingales
1. $a = 1$ ve $b = 3$ ile: $\mathbb{P}(B_\tau = 3) = \frac{a}{a + b} = \frac14$ ve $\mathbb{E}[\tau] = 3$.
2. $\mathbb{P}(M_4 = 1) = \mathbb{P}(S_4 = 1) + \mathbb{P}(S_4 = 2) = 0 + \frac{4}{16} = \frac14$. Dört yol $+-+-$, $+--+$, $+---$ ve $-++-$'dir.
3. $2\,\mathbb{P}(B_4 \ge 2) = 2\big(1 - \Phi(1)\big) \approx 0.3173$.
:::

::: answer chk:brown-simulation
1. @eq:brown-bridge gereğince $B_{1/4} \sim N\big(\frac14, \frac{(1/4)(3/4)}{1}\big) = N(\frac14, \frac3{16})$.
2. $0.25/\sqrt{n} < 0.001$ olmalı, yani $n > 62\,500$: $65\,536$ adımlı $16$ düzeyi.
3. Izgara değerlerinden biri $1$'e ulaşırsa $[0, 1]$ üzerindeki maksimum $1$'e ulaşır. $B_1$ değeri kendisi bir ızgara değeridir ve kesin dağılımı $N(0, 1)$'dir, bu yüzden gösterge fonksiyonunun beklenen değeri kesindir.
:::

::: answer chk:brown-next
1. Evet, $\lvert w(1) - v(1) \rvert \le \sup_t \lvert w(t) - v(t) \rvert$. Donsker teoremi $\widetilde{W}_n(1) = S_n / \sqrt{n} \Rightarrow N(0, 1)$ sonucunu, yani merkezî limit teoremini verir.
2. $X_t \ge 1$ eşitsizliği ancak ve ancak $B_t \ge t/2$ ise sağlanır, bu yüzden $\mathbb{P}(X_t \ge 1) = 1 - \Phi(\sqrt{t}/2) \to 0$ olur.
3. Evet, $\lvert \int_0^1 w - \int_0^1 v \rvert \le \sup_t \lvert w(t) - v(t) \rvert$. Limit dağılımı $\int_0^1 B_t \, dt$'nin dağılımıdır ve bu, @exr:brown-wiener1923 alıştırması gereğince $N(0, \frac13)$'tür.
:::

## Alıştırmalar

::: solution exr:brown-covariance
$\operatorname{Cov}(B_2, B_5) = 2$. Sonra $\operatorname{Cov}(B_2 + B_5, B_5 - B_2) = \operatorname{Var} B_5 - \operatorname{Var} B_2 = 3$. Son olarak $\operatorname{Var}(B_1 + B_2 + B_3) = 1 + 2 + 3 + 2(1 + 1 + 2) = 14$.
:::

::: solution exr:brown-increment-law
$B_2 - B_1 \sim N(0, 1)$ ve $\mathbb{P}(B_2 - B_1 > 1) = 1 - \Phi(1) \approx 0.1587$. $\{B_2 > B_1 > 0\}$ olayı, olasılıkları $\frac12$ olan iki bağımsız olayın kesişimi $\{B_1 > 0\} \cap \{B_2 - B_1 > 0\}$'dır, bu yüzden olasılığı $\frac14$'tür.
:::

::: solution exr:brown-bridge-variance
1. $\operatorname{Var} X_t = t - 2t \cdot t + t^2 = t(1 - t)$. $s \le t$ için $\operatorname{Cov}(X_s, X_t) = s - st - ts + st = s(1 - t)$.
2. $\operatorname{Cov}(X_t, B_1) = t - t \cdot 1 = 0$.
:::

::: solution exr:brown-sum-law
$B_1 + B_2 = 2 B_1 + (B_2 - B_1)$, varyansları $4$ ve $1$ olan bağımsız normal değişkenlerin toplamıdır, bu yüzden dağılımı $N(0, 5)$'tir. Sonra $\mathbb{P}(B_1 + B_2 > \sqrt{5}) = 1 - \Phi(1) \approx 0.1587$.
:::

::: solution exr:brown-exit-numbers
$a = 2$ ve $b = 3$ ile @prop:brown-exit gereğince: yol $-2$'den $\frac35$ olasılıkla, $3$'ten $\frac25$ olasılıkla çıkar ve $\mathbb{E}[\tau] = 6$.
:::

::: solution exr:brown-scaling-covariance
1. Süreç, her $a$ için ortalaması $0$ ve yolları sürekli olan bir Gauss sürecidir. Kovaryansı $c^{-2a} \min(cs, ct) = c^{1 - 2a} \min(s, t)$'dir. Bu, her $c$ için $\min(s, t)$'ye yalnızca $a = \frac12$ iken eşittir.
2. @thm:brown-invariance teoreminin 2. maddesi gereğince $\widetilde{B}_u = \frac12 B_{4u}$ bir Brown hareketidir ve $\max_{s \le 4} B_s = \max_{u \le 1} B_{4u} = 2 \max_{u \le 1} \widetilde{B}_u$. Yani @prop:brown-maximum gereğince $\mathbb{P}(\max_{s \le 4} B_s \ge 2) = \mathbb{P}(\max_{u \le 1} \widetilde{B}_u \ge 1) = 2(1 - \Phi(1)) \approx 0.3173$.
:::

::: solution exr:brown-time-inversion
$0 < s < t$ için $1/t < 1/s$ olduğundan
$$ \operatorname{Var}(X_t - X_s) = t^2 \cdot \frac1t + s^2 \cdot \frac1s - 2ts \cdot \frac1t = t - s . $$
$0 < u \le s < t$ için $\operatorname{Cov}(X_u, X_t - X_s) = ut \cdot \frac1t - us \cdot \frac1s = 0$ ve $u = 0$ için $X_0 = 0$ olduğundan kovaryans $0$'dır. $0 = t_0 < t_1 < \cdots < t_m$ için $X$'in artımları, $B$'nin $1/t_i$ zamanlarındaki değerlerinin doğrusal birleşimleridir, bu yüzden bir Gauss vektörü oluştururlar. $[t_{j-1}, t_j]$ üzerindeki bir artım, $i < j$ için $X_{t_i}$ ve $X_{t_{i-1}}$ ile, yani önceki artımlarla korelasyonsuzdur. @prop:lind-uncorrelated-independent gereğince artımlar bağımsızdır ve dağılımları $N(0, t_i - t_{i-1})$'dir. @prop:brown-increments, @def:brown-brownian tanımının 1. maddesini verir.
:::

::: solution exr:brown-qv-moments
1. @thm:brown-quadratic-variation ispatındaki gibi: $\mathbb{E}\, \Delta_k^2 = h_k$ ve $\operatorname{Var} \Delta_k^2 = 2h_k^2$, ve terimler bağımsızdır.
2. Cauchy-Schwarz eşitsizliği gereğince $t^2 = (\sum_k h_k)^2 \le n \sum_k h_k^2$ ve eşitlik yalnızca $h_k = t/n$ için olur. Yani $\operatorname{Var} Q \ge 2t^2/n$ olur.
3. $2/64 = 0.03125$. Neredeyse normal olan $20\,000$ değerin örneklem varyansının göreli standart hatası yaklaşık $\sqrt{2/20\,000} = \%1$'dir. $0.03171 - 0.03125$ farkı $\%1.5$'tir, yani iki standart hata içindedir.
:::

::: solution exr:brown-reflection-ten
1. $S_{10}$ çifttir, bu yüzden $\mathbb{P}(S_{10} \ge 3) = \mathbb{P}(S_{10} > 3) = \mathbb{P}(S_{10} \ge 4) = (120 + 45 + 10 + 1)/1024 = 176/1024$. Yani $\mathbb{P}(M_{10} \ge 3) = 352/1024 = 0.34375$ olur. Sayımlar, maksimumu en az $3$ olan $120 + 120 + 45 + 45 + 10 + 10 + 1 + 1 = 352$ yol verir.
2. $a = 3$ ve $b = 0$ ile: $\mathbb{P}(S_{10} = 6) = \binom{10}{8}/1024 = 45/1024$.
:::

::: solution exr:brown-bridge-psd
$t_i \le 1$ olduğundan $\sum_{i,j} a_i a_j \min(t_i, t_j) = \int_0^1 f^2$ ve $\sum_i a_i t_i = \int_0^1 f$ olur. Bu yüzden şu eşitsizlik bulunur:
$$ \sum_{i,j} a_i a_j \big(\min(t_i, t_j) - t_i t_j\big) = \int_0^1 f^2 - \Big(\int_0^1 f\Big)^2 \ge 0 , $$
bu, Cauchy-Schwarz eşitsizliğinden, yani $\big(\int_0^1 f \cdot 1\big)^2 \le \int_0^1 f^2 \cdot \int_0^1 1$ eşitsizliğinden gelir.
:::

::: solution exr:brown-levy-route
1. Markov eşitsizliği gereğince $\mathbb{P}(\lvert Z \rvert > x) \le 3/x^4$ olur. $n$ düzeyindeki $2^{n-1}$ değişken üzerinden birleşim, $\mathbb{P}(M_n > 2^{n/3}) \le 2^{n-1} \cdot 3 \cdot 2^{-4n/3} = \frac32 2^{-n/3}$ verir. Bu sınırların toplamı sonludur, bu yüzden Borel ve Cantelli lemması gereğince hemen hemen kesin olarak yeterince büyük $n$ için $M_n \le 2^{n/3}$ olur. O zaman $\sup \lvert F_n \rvert \le 2^{-(n+1)/2} 2^{n/3} = 2^{-1/2} 2^{-n/6}$ olur; bu toplanabilir bir sınırdır ve M-testi uygulanır.
2. Desteğin sol yarısında $\int_0^t h_{n,k}$, $2^{(n-1)/2}$ eğimiyle doğrusal olarak $0$'dan merkezde $2^{(n-1)/2} 2^{-n} = 2^{-(n+1)/2}$ değerine çıkar. Sağ yarıda tekrar $0$'a iner ve destekten sonra $0$ kalır. Bu, $s_{n,k}$'dir. Ayrıca $\int h_{n,k}^2 = 2^{n-1} \cdot 2 \cdot 2^{-n} = 1$ ve $s_0(t) = \int_0^t h_0$ olur.
3. Her Schauder fonksiyonu, kendi Haar fonksiyonu $h$ için $e(t) = \langle \mathbf{1}_{[0, t]}, h \rangle$'dir. Parseval özdeşliği $\min(s, t) = \langle \mathbf{1}_{[0, s]}, \mathbf{1}_{[0, t]} \rangle = \sum_h \langle \mathbf{1}_{[0, s]}, h \rangle \langle \mathbf{1}_{[0, t]}, h \rangle = \sum_e e(s) \, e(t)$ verir.
:::

::: solution exr:brown-qv-route
1. $\mathbb{E} Z^2 = 1$, $\mathbb{E} Z^4 = 3$, $\mathbb{E} Z^6 = 15$ ve $\mathbb{E} Z^8 = 105$ ile: $\mathbb{E}(Z^2 - 1)^4 = 105 - 60 + 18 - 4 + 1 = 60$.
2. $h = t/n$ olsun. O zaman $Q(B, \pi_n) - t = \sum_k Y_k$ olur; burada $Y_k = h(Z_k^2 - 1)$ değişkenleri bağımsızdır ve ortalamaları $0$'dır. $(\sum_k Y_k)^4$ açılımında, bir indisi tek kez geçen her terimin ortalaması $0$'dır. Bu yüzden şunu buluruz:
$$ \mathbb{E}\Big(\sum_k Y_k\Big)^4 = n \, \mathbb{E} Y_1^4 + 3n(n - 1) (\mathbb{E} Y_1^2)^2 = 60 n h^4 + 12 n(n - 1) h^4 \le 72 n^2 h^4 = \frac{72 t^4}{n^2} . $$
3. Markov eşitsizliği $\mathbb{P}(\lvert Q(B, \pi_n) - t \rvert > \varepsilon) \le 72 t^4 / (n^2 \varepsilon^4)$ verir, bu toplanabilir bir sınırdır. Borel ve Cantelli lemması hemen hemen kesin limiti verir.
:::

::: solution exr:brown-nowhere-route
1. $M$ ve $m$'yi sabitleyin ve $A$, bir $\delta \ge (K + 1)/m$ için böyle bir $t$ noktası olan yolların kümesi olsun. $n \ge m$ ve $(k - 1)/n \le t < k/n$ olsun. $j = k + 1, \ldots, k + K$ için $[(j - 1)/n, j/n]$ aralığının iki ucu da $[t, t + (K + 1)/n]$ içindedir. Yani bu $K$ artımın her birinin mutlak değeri en çok $c_n = 2M (K + 1)^\alpha n^{-\alpha}$ olur. Artımlar bağımsız $N(0, 1/n)$ olduğundan
$$ \mathbb{P}(A) \le n \Big( \frac{2 c_n \sqrt{n}}{\sqrt{2\pi}} \Big)^K = C n^{1 - K(\alpha - 1/2)} \to 0 . $$
$M$ ve $m$ üzerinden sayılabilir bir birleşim iddiayı verir.
2. $t$ noktasında bir türev, $s \in [t, t + \delta]$ için $\lvert B_s - B_t \rvert \le M(s - t)$ verir. Bu, $\alpha = 1$ ve $K = 3$ için 1. maddedir. Kaydırmalar sonucu $[0, 1)$ aralığından $[0, \infty)$ aralığına genişletir.
:::

::: solution exr:brown-reflection-route
1. $\xi_1$ üzerinde koşullayın. $S_{k+1} - S_1$, $k \le n - 1$ yürüyüşü $n - 1$ adımlıdır ve $\xi_1$'den bağımsızdır. $a \ge 1$ için $M_n \ge a$ olması, $S_k \ge a$ olan bir $k \ge 1$ zamanı gerektirir. $\xi_1 = 1$ ise yeni yürüyüşün $a - 1$'e, $\xi_1 = -1$ ise $a + 1$'e ulaşması gerekir. $M_{n-1} \ge 0$ her zaman doğru olduğundan $p_{n-1}(0) = 1$ olur.
2. Her tam sayı $a$ için $\xi_1$ üzerinde koşullamak $\mathbb{P}(S_n \ge a) = \frac12 \mathbb{P}(S_{n-1} \ge a - 1) + \frac12 \mathbb{P}(S_{n-1} \ge a + 1)$ verir ve $>$ ile de aynısı geçerlidir. İkisini toplayın. Simetri gereğince $\mathbb{P}(S_n > 0) = \mathbb{P}(S_n < 0)$ olur, bu yüzden $r_n(0) = \mathbb{P}(S_n \ge 0) + \mathbb{P}(S_n < 0) = 1$ olur. $n = 0$ için, $a \ge 1$ iken $p_0(a) = r_0(a) = 0$ ve ikisi de $a = 0$ için $1$'dir.
3. $n$ üzerinden tümevarımla, $p_n$ ve $r_n$ aynı değerlerden aynı özyinelemeyle gelir, bu yüzden eşittir. Limit dağılımı @eq:brown-walk-max-limit eşitliğindeki gibi çıkar.
:::

::: solution exr:brown-wiener1923
1. Her $n$ için $(t, \omega) \mapsto B_{\lceil nt \rceil / n}(\omega)$ ölçülebilirdir, çünkü her parçada $t$'ye göre sabittir. Yolların sürekliliği nedeniyle $B_t(\omega)$'ye yakınsar, bu yüzden limit ölçülebilirdir. Tonelli teoremi (N6, @thm:fub-tonelli) gereğince $\mathbb{E} \int_0^1 B_t^2 \, dt = \int_0^1 t \, dt = \frac12$ olur.
2. $\mathbb{E} \int\!\!\int \lvert B_s B_t \rvert \le \int\!\!\int \sqrt{st} < \infty$ olduğundan Fubini teoremi $\mathbb{E}(\int_0^1 B_t \, dt)^2 = \int_0^1\!\int_0^1 \min(s, t) \, ds \, dt = \int_0^1 (t - t^2/2) \, dt = \frac13$ eşitliğini verir. $R_n = \frac1n \sum_{k=1}^{n} B_{k/n}$ Riemann toplamlarının dağılımı $N(0, v_n)$'dir; burada $v_n = n^{-2} \sum_{j,k} \min(j, k)/n \to \frac13$ olur. Süreklilik gereğince her yol için $R_n \to \int_0^1 B_t \, dt$ olur. Karakteristik fonksiyonların baskın yakınsaması $e^{-v_n u^2/2} \to \mathbb{E} e^{iu \int B}$ verir, yani dağılım $N(0, \frac13)$'tür.
:::

::: solution exr:brown-levy1948
@thm:brown-levy-construction ispatının 2. adımı gereğince, her $n \ge N$ için $\lvert Z_{n,k} \rvert \le 2\sqrt{n}$ olan rastgele bir $N$ vardır. $n \ge 1$ için $F_n$ parçalı doğrusaldır, eğimleri en çok $2^{(n-1)/2} \max_k \lvert Z_{n,k} \rvert$'dir ve $\lvert F_n \rvert \le 2^{-(n+1)/2} \max_k \lvert Z_{n,k} \rvert$. Bu yüzden $n \ge N$ ve $\lvert t - s \rvert \le h$ için
$$ \lvert F_n(t) - F_n(s) \rvert \le \min\big(2\sqrt{n} \, 2^{(n-1)/2} h, \; 4\sqrt{n} \, 2^{-(n+1)/2}\big) . $$
$2^{-m-1} < h \le 2^{-m}$ olsun; o zaman $m \le \log_2(1/h)$ olur. $N \le n \le m$ için eğim sınırının toplamı, terimler geometrik olarak büyüdüğünden, en çok $C_1 h \sqrt{m} \, 2^{m/2} \le C_1 \sqrt{m h}$'dir. $n > m$ için yükseklik sınırının toplamı en çok $C_2 \sqrt{m} \, 2^{-m/2} \le C_2 \sqrt{2 m h}$'dir. $n < N$ olan sonlu sayıda $F_n$, rastgele bir $L$ sabitiyle Lipschitz'tir ve $h \le \frac12$ için $L h \le L \sqrt{h \log(1/h)}$ olur. $m \le \log(1/h) / \log 2$ olduğundan iddia çıkar. Lévy'nin kesin sonucu, hemen hemen kesin olarak $\limsup_{h \downarrow 0} \sup_{\lvert t - s \rvert \le h} \lvert B_t - B_s \rvert / \sqrt{2h \log(1/h)} = 1$'dir.
:::

::: solution exr:brown-grid-max
Go fonksiyonu `GridHit`, $7$ tohumuyla ve $100\,000$ yolla şu sonuçları verir:

| $n$ | kestirim | hata | hata $\times \sqrt{n}$ | $2(1 - \Phi(1 + 0.5826/\sqrt{n}))$ |
| --- | --- | --- | --- | --- |
| $10$ | $0.2407$ | $0.0766$ | $0.242$ | $0.2363$ |
| $100$ | $0.2885$ | $0.0288$ | $0.288$ | $0.2899$ |
| $1000$ | $0.3098$ | $0.0075$ | $0.238$ | $0.3085$ |

1. Hata çarpı $\sqrt{n}$ değerleri $0.24$ ile $0.29$ arasındadır, yani @sec:brown-simulation kısmındaki Lévy yolları için $0.25$ değerine yakındır. Rastgele hatanın standart sapması $0.0015$'tir. Bu, $\sqrt{100}$ çarpanından sonra $0.015$, $\sqrt{1000}$ çarpanından sonra $0.047$ olur. Kaydırılmış düzey, büyük $n$ için $2\varphi(1) \cdot 0.5826 \approx 0.28$ öngörür.
2. Kaydırılmış düzey kestirimlerle $n = 10$ için en çok $0.005$, $n = 100$ ve $1000$ için en çok $0.0015$ farkla, yani yaklaşık bir standart sapma içinde uyuşur. Sabit $0.5826 = -\zeta(\frac12)/\sqrt{2\pi}$'dir ve $\zeta$ Riemann zeta fonksiyonudur.
:::

::: solution exr:brown-lean-increment
`hasLaw_sub`, $B_t - B_s$ farkının dağılımının $N(0, \operatorname{nndist}(t, s))$ olduğunu söyler. Varyansını `variance_id_gaussianReal` ile yeniden yazın ve $s \le t$ ile uzaklığı $t - s$ biçimine çevirin.

```lean
open MeasureTheory ProbabilityTheory
open scoped NNReal

#check @ProbabilityTheory.IsPreBrownianReal.hasIndepIncrements

example {Ω : Type*} [MeasurableSpace Ω] {P : Measure Ω} {B : ℝ≥0 → Ω → ℝ}
    (hB : IsPreBrownianReal B P) (s t : ℝ≥0) (hst : s ≤ t) :
    Var[B t - B s; P] = (t : ℝ) - s := by
  rw [(hB.hasLaw_sub t s).variance_eq, variance_id_gaussianReal, coe_nndist, Real.dist_eq,
    abs_of_nonneg (sub_nonneg.mpr (by exact_mod_cast hst))]
  rfl
```

`#check`, `IsPreBrownianReal` ifadesinin `HasIndepIncrements` verdiğini, yani @prop:brown-increments içindeki artımların bağımsızlığını gösterir.
:::
