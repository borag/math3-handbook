---
title: "Alanlar ve başka süreçler"
source: content/P4-stochastic-processes/10-brownian-construction/08-bmc-fields.md
source_hash: "77bc25ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zamanın yerine bir karenin ya da bir küpün bir noktası konabilir. $t \in [0, 1]^d$ ile indislenmiş bir $(X_t)$ ailesine çoğu zaman rastgele alan denir. O zaman bir yol, $[0, 1]^d$ üzerinde rastgele bir yüzeydir. Zincirleme aynıdır, ama inceliği $2^{-n}$ olan bir ızgaranın şimdi yaklaşık $2^{nd}$ adımı vardır ve moment koşulu bunların hepsinin bedelini ödemelidir.

::: theorem thm:bmc-chentsov-fields (Küp üzerinde Kolmogorov-Chentsov teoremi) {lean="none: the Kolmogorov-Chentsov theorem on the cube is not in Mathlib"}
$(X_t)_{t \in [0, 1]^d}$ gerçek rastgele değişkenlerin bir ailesi olsun ve şu koşulu sağlayan $\alpha, \beta, C > 0$ olduğunu varsayın:
$$ \mathbb{E} \lvert X_t - X_s \rvert^\alpha \le C \lvert t - s \rvert^{d + \beta} \qquad \text{şu değerlerin her biri için: } s, t \in [0, 1]^d . $$ {#eq:bmc-field-moment}
O zaman $X$'in öyle bir $\tilde X$ modifikasyonu vardır ki her $t \mapsto \tilde X_t$ yolu $[0, 1]^d$ üzerinde her $\gamma \in (0, \beta/\alpha)$ mertebesinden Hölder süreklidir.
:::

::: proof
$D_n$, $[0, 1]^d$'nin, koordinatları $2^{-n}$'nin katları olan noktalarının kümesi ve $D = \bigcup_n D_n$ olsun. $D_n$'nin iki noktasına, yalnızca bir koordinatta ve $2^{-n}$ kadar farklılarsa komşu deyin. En çok $d (2^n + 1)^d \le d \, 2^{d(n+1)}$ komşu ikilisi vardır. $M_n$, bu ikililer üzerinden en büyük $\lvert X_u - X_v \rvert$ olsun. @eq:bmc-max-step içindeki gibi
$$ \mathbb{E}[M_n^\alpha] \le d \, 2^{d(n+1)} \cdot C \, 2^{-n(d + \beta)} = d \, 2^d C \, 2^{-n \beta} . $$
Dolayısıyla $0 < \gamma < \beta/\alpha$ için $K = \sup_n 2^{n \gamma} M_n$ sayısı, @eq:bmc-steps içindeki gibi, hemen hemen kesin olarak sonludur.

*Zincirleme.* $K < \infty$ olsun, $s \ne t$, $D$'nin noktaları olsun ve $r = \max_i \lvert t_i - s_i \rvert$ olsun. $r < 1$ ise $2^{-(m+1)} \le r < 2^{-m}$ olan bir $m \ge 0$ seçin. $n \ge m$ için $s_n \in D_n$, koordinatları $s$'ninkilerin $2^{-n}$'nin katlarına aşağı yuvarlanmışı olan nokta olsun ve $t_n$, $t$ için aynısı olsun. $s_{n+1}$'in her koordinatı ya $s_n$'ninkidir ya da ondan $2^{-(n+1)}$ kadar büyüktür. Koordinatları birer birer değiştirin. Bu, $D_{n+1}$'in komşuları arasında en çok $d$ adımlık bir zincirdir ve $[0, 1]^d$'de kalır, dolayısıyla $\lvert X_{s_{n+1}} - X_{s_n} \rvert \le d M_{n+1}$'dir. $r < 2^{-m}$ olduğundan $s_m$ ve $t_m$'nin koordinatları en çok $2^{-m}$ farklıdır. Dolayısıyla $\lvert X_{t_m} - X_{s_m} \rvert \le d M_m$'dir. Büyük $n$ için $s_n = s$ ve $t_n = t$ olduğundan
$$ \lvert X_t - X_s \rvert \le d M_m + 2d \sum_{n > m} M_n \le \frac{2d K}{1 - 2^{-\gamma}} \, 2^{-m \gamma} \le \frac{2^{1 + \gamma} d K}{1 - 2^{-\gamma}} \, \lvert t - s \rvert^\gamma , $$
çünkü $2^{-m} \le 2r \le 2 \lvert t - s \rvert$'dir. $r = 1$ ise $s$ ve $t$'nin $D$'de bulunan orta noktasından geçin.

*Modifikasyon.* @thm:bmc-kolmogorov-chentsov ispatının 3. ve 4. adımları hiçbir değişiklik gerektirmez. $D$ kümesi sayılabilir ve yoğundur, $D$ üzerindeki yol $[0, 1]^d$'ye genişler ve $\tau_n(t)$, $t$ noktasının $D_n$'ye aşağı yuvarlanmışı olmak üzere, olasılıkta $X_{\tau_n(t)} \to X_t$'dir.
:::

Parametre uzayı yalnızca $d$ sayısıyla işe karışır. Büyük bir $d$ yüksek momentler ister. Gauss süreçlerinin bütün momentleri vardır ve onlar için artımların varyansı üzerindeki bir sınır yeter.

::: corollary cor:bmc-continuous-examples (Sürekli Gauss süreçleri) {lean="none: the proof rests on the Kolmogorov-Chentsov theorem on the cube, which is not in Lean yet"}
1. $(X_t)_{t \in [0, 1]^d}$, ortalaması $0$ olan bir Gauss süreci olsun ve $c > 0$ ve $H \in (0, 1]$ sabitleriyle, bütün $s, t$ için $\mathbb{E}(X_t - X_s)^2 \le c \, \lvert t - s \rvert^{2H}$ olduğunu varsayın. O zaman $X$'in, yolları $H$'nin altındaki her mertebeden Hölder sürekli olan bir modifikasyonu vardır.
2. Brown örtüsünün, yani $[0, 1]^d$ üzerinde ortalaması $0$ ve kovaryansı $\prod_i \min(s_i, t_i)$ olan Gauss sürecinin, yolları $\frac12$'nin altındaki her mertebeden Hölder sürekli olan bir modifikasyonu vardır.
3. Durağan Ornstein-Uhlenbeck sürecinin, yani $[0, \infty)$ üzerinde ortalaması $0$ ve kovaryansı $e^{-\lambda \lvert t - s \rvert}$, $\lambda > 0$, olan Gauss sürecinin, yolları her $[0, T]$ üzerinde $\frac12$'nin altındaki her mertebeden Hölder sürekli olan bir modifikasyonu vardır.
4. İndeksi $H \in (0, 1)$ olan kesirli Brown hareketinin, yani $[0, \infty)$ üzerinde ortalaması $0$ ve kovaryansı $\frac12 (s^{2H} + t^{2H} - \lvert t - s \rvert^{2H})$ olan Gauss sürecinin, yolları her $[0, T]$ üzerinde $H$'nin altındaki her mertebeden Hölder sürekli olan bir modifikasyonu vardır.
:::

::: proof
1. $X_t - X_s$ artımı normaldir ve ortalaması $0$'dır. Dolayısıyla @eq:bmc-double-factorial gereğince her $m \ge 1$ doğal sayısı için
$$ \mathbb{E} \lvert X_t - X_s \rvert^{2m} = (2m - 1)!! \, \big(\mathbb{E} (X_t - X_s)^2\big)^m \le (2m - 1)!! \, c^m \, \lvert t - s \rvert^{2mH} . $$ {#eq:bmc-gauss-moment}
$2mH > d$ için bu, $\alpha = 2m$ ve $\beta = 2mH - d$ ile @eq:bmc-field-moment koşuludur. Teorem $\beta/\alpha = H - \frac{d}{2m}$'nin altındaki mertebeleri verir ve $m \to \infty$ iken bu $H$'ye yakınsar. Farklı $m$'ler için modifikasyonlar süreklidir, dolayısıyla ayırt edilemezdirler. Tek bir sıfır ölçülü kümenin dışında hepsi uyuşur ve orada $H$'nin altındaki bütün mertebeler vardır. Sıfır ölçülü küme üzerinde yolu $0$'a eşit koyun.

2. $R_t = [0, t_1] \times \cdots \times [0, t_d]$ olsun ve $\lvert A \rvert$, $A$'nın hacmi olsun. Kovaryans $\lvert R_s \cap R_t \rvert = \int \mathbf{1}_{R_s} \mathbf{1}_{R_t}$'dir, dolayısıyla @eq:brown-min-psd içindeki gibi pozitif yarı tanımlıdır ve süreç @cor:kext-existence gereğince vardır. Artımları için
$$ \mathbb{E} (X_t - X_s)^2 = \lvert R_t \rvert + \lvert R_s \rvert - 2 \lvert R_s \cap R_t \rvert = \lvert R_s \setminus R_t \rvert + \lvert R_t \setminus R_s \rvert \le \sum_{i=1}^d \lvert t_i - s_i \rvert \le \sqrt d \, \lvert t - s \rvert . $$ {#eq:bmc-sheet-increment}
Gerçekten de iki kutunun birinde olup ötekinde olmayan bir $u$ noktasının, $s_i$ ile $t_i$ arasında olan bir $u_i$ koordinatı vardır ve $[0, 1]^d$'de bu noktaların diliminin hacmi $\lvert t_i - s_i \rvert$'dir. Dolayısıyla madde 1, $H = \frac12$ ile uygulanır.

3. Bir artımın varyansı $2 (1 - e^{-\lambda \lvert t - s \rvert}) \le 2 \lambda \lvert t - s \rvert$'dir. Dolayısıyla madde 1'deki gibi, @eq:bmc-moment moment koşulu bütün $[0, \infty)$ üzerinde $\alpha = 2m$ ve $\beta = m - 1$ ile geçerlidir. Şimdi @thm:bmc-kolmogorov-chentsov her $m \ge 2$ için uygulanır ve $m$'leri madde 1'deki gibi birleştiririz.

4. Bir artımın varyansı $s^{2H} + t^{2H} - (s^{2H} + t^{2H} - \lvert t - s \rvert^{2H}) = \lvert t - s \rvert^{2H}$'dir. Dolayısıyla @eq:bmc-moment, her $m > \frac{1}{2H}$ için $\alpha = 2m$ ve $\beta = 2mH - 1$ ile geçerlidir ve $\beta/\alpha = H - \frac{1}{2m} \to H$'dir.
:::

Bu cildin Bölüm 9'u, madde 3 ve 4'ün süreçlerini tanımlar ve kovaryanslarının pozitif yarı tanımlı olduğunu gösterir. Küçük bir $H$ indeksi için düşük bir moment yardımcı olmaz. $H = 0.1$ ile varyans sınırının üssü $0.2$'dir ve @eq:bmc-gauss-moment ancak $m = 6$'dan itibaren $1$'in üstünde bir üs verir.

$d = 2$ için Brown örtüsü, @fig:bmc-sheet içindeki gibi rastgele bir yüzeydir.

::: figure fig:bmc-sheet {fig=p4-bmc-sheet width=1.0}
$[0, 1]^2$ üzerinde simüle edilmiş bir $X_{(x, y)}$ Brown örtüsü, bir yüzey olarak, numpy tohumu $5$ ile, $32 \times 32$ hücrelik bir ızgara üzerinde. Alanı $a$ olan her hücre, hem yukarısında hem sağında bulunan bütün noktalara bağımsız bir $N(0, a)$ değişkeni ekler. Yüzey, $x = 0$ ve $y = 0$ kenarlarının ikisi boyunca da $0$'dır.
:::

::: example ex:bmc-sheet-sections (Örtünün kesitleri)
$d = 2$ olsun ve $x > 0$'ı sabitleyin. $y \mapsto X_{(x, y)}$ süreci, kovaryansı $x \min(y, y')$ olan bir Gauss sürecidir, dolayısıyla $x^{-1/2} X_{(x, y)}$, $y$'ye göre bir Brown hareketidir. Yüzeyin bir eksene paralel olan her kesiti ölçeklenmiş bir Brown yoludur. @prop:bmc-not-holder gereğince madde 2'deki $\frac12$ mertebesi iyileştirilemez.
:::

::: check chk:bmc-fields
1. $[0, 1]^3$ üzerindeki bir Gauss alanı için $\mathbb{E}(X_t - X_s)^2 \le \lvert t - s \rvert$'dir. @thm:bmc-chentsov-fields mertebesi çift sayı olan hangi momentten itibaren uygulanır?
2. $[0, 1]^2$ üzerindeki Brown örtüsü için $\operatorname{Var} X_{(1/2, 1/2)}$ ve $\operatorname{Cov}(X_{(1/2, 1)}, X_{(1, 1/2)})$ değerlerini bulun.
3. Zincirlemede $s_m$ ve $t_m$ neden her koordinatta en çok bir adım farklıdır?
:::
