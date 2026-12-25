---
title: "Markov özelliği ve Blumenthal yasası"
source: content/P4-stochastic-processes/11-brownian-paths/02-bpth-blumenthal.md
source_hash: "cd6842c9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:brown-invariance gereğince bir $s$ anından sonraki hareket, $s$'ye kadarki yoldan bağımsız, yeni bir Brown hareketidir. Şimdi $s$'den sonraki ilk ana bir bakışa izin veriyoruz.

::: definition def:bpth-right-filtration (Filtrasyonun sağ limiti)
Bir $B$ Brown hareketi için $\mathcal{F}_t = \sigma(B_u : u \le t)$ ve şu olsun:
$$ \mathcal{F}_{t+} = \bigcap_{s > t} \mathcal{F}_s , \qquad t \ge 0 . $$
:::

::: lean def:bpth-right-filtration
:::

$\mathcal{F}_{0+}$, P3'ün filiz σ-cebiridir. Her $\varepsilon > 0$ için $t + \varepsilon$'a kadarki yol bir olaya karar veriyorsa bu olay $\mathcal{F}_{t+}$'dadır.

::: example ex:bpth-instant (Sonraki anı gerektiren bir olay)
$A$, $B$'nin her $(t, t + \varepsilon)$ aralığında $B_t$'nin üstünde bir değer alması olayı olsun. Sürekli yollarda her $m$ için $A = \bigcap_{n \ge m} A_n$'dir; burada $A_n$, rasyonel bir $q \in (t, t + \frac1n)$ için $B_q > B_t$ olduğunu söyler. $A_n$'ler azalır ve $A_n \in \mathcal{F}_{t + 1/n}$'dir, dolayısıyla $A \in \mathcal{F}_{t+}$'dır. Ama sürekli yollar uzayı üzerinde $A$, $\mathcal{F}_t$'de değildir: $\mathcal{F}_t$'nin bir olayı, $t$ anına kadar uyuşan iki yolu ayıramaz.
:::

Sıradaki önerme, ilk ana bakmanın, sonrasında ne geleceğini kestirmeye yardım etmediğini söyler.

::: proposition prop:bpth-markov (Sağ limitle Markov özelliği) {lean="none: this library has the law of the shifted path, but not the independence from the past"}
$B$ bir Brown hareketi ve $s \ge 0$ olsun. O zaman $W_t = B_{s+t} - B_s$, $t \ge 0$, bir Brown hareketidir ve $\mathcal{F}_{s+}$'dan bağımsızdır.
:::

::: proof
@thm:brown-invariance gereğince $W$ bir Brown hareketidir. Bağımsızlık için $A \in \mathcal{F}_{s+}$ ve $t_1, \ldots, t_m \ge 0$ olsun ve $f \colon \mathbb{R}^m \to \mathbb{R}$ sınırlı ve sürekli olsun. $s_n = s + \frac1n$ ve $W^n_t = B_{s_n + t} - B_{s_n}$ koyun. $W^n$ süreci $\mathcal{F}_{s_n}$'den bağımsız bir Brown hareketidir ve $A \in \mathcal{F}_{s_n}$'dir. Dolayısıyla
$$ \mathbb{E}\big[\mathbf{1}_A \, f(W^n_{t_1}, \ldots, W^n_{t_m})\big] = \mathbb{P}(A) \, \mathbb{E}\big[f(W^n_{t_1}, \ldots, W^n_{t_m})\big] = \mathbb{P}(A) \, \mathbb{E}\big[f(W_{t_1}, \ldots, W_{t_m})\big] , $$
çünkü $W^n$ ve $W$'nin dağılımı aynıdır. Hemen hemen kesin olarak yol süreklidir, dolayısıyla her $i$ için $W^n_{t_i} \to W_{t_i}$'dir. Baskın yakınsaklık gereğince
$$ \mathbb{E}\big[\mathbf{1}_A \, f(W_{t_1}, \ldots, W_{t_m})\big] = \mathbb{P}(A) \, \mathbb{E}\big[f(W_{t_1}, \ldots, W_{t_m})\big] . $$ {#eq:bpth-markov-test}

$F \subseteq \mathbb{R}^m$ kapalı olsun ve boş olmasın ve $f_k(x) = \max(0, 1 - k \operatorname{dist}(x, F))$ olsun. Bu fonksiyonlar sınırlı ve süreklidir ve $\mathbf{1}_F$'ye azalırlar. Dolayısıyla @eq:bpth-markov-test, yine baskın yakınsaklık gereğince, $f$'nin yerinde $\mathbf{1}_F$ ile geçerlidir. Bütün sonlu an aileleri ve bütün kapalı $F$ kümeleriyle $\{(W_{t_1}, \ldots, W_{t_m}) \in F\}$ olayları bir π-sistemi oluşturur ve $\sigma(W_t : t \ge 0)$'ı üretir. @thm:indep-pi-system gereğince $\mathcal{F}_{s+}$ ve $\sigma(W_t : t \ge 0)$ bağımsızdır.
:::

İspat, yolların sağdan sürekliliğini tek bir adımda kullanır: $s_n$'den sonraki artımlar $s$'den sonraki artımlara yakınsar. $s = 0$'da gelecek bütün yoldur ve $0+$'ya kadarki geçmiş onun bir parçasıdır. Dolayısıyla $\mathcal{F}_{0+}$ kendisinden bağımsızdır. Bu, P3'ün ispatsız ifade ettiği (@prop:brown-blumenthal) **Blumenthal 0-1 yasası**dır (Blumenthal's 0-1 law) [@blumenthal1957].

::: theorem thm:bpth-blumenthal (Blumenthal 0-1 yasası) {lean="none: the proof needs the Markov property of Brownian motion for the right-continuous filtration, and Lean has it only for the natural filtration"}
$B$ bir Brown hareketi olsun. $\mathcal{F}_{0+}$'daki her olayın olasılığı $0$ ya da $1$'dir. Değerleri $[-\infty, \infty]$'da olan ve $\mathcal{F}_{0+}$ için ölçülebilir olan her rastgele değişken hemen hemen kesin olarak sabittir.
:::

::: proof
$W_t = B_t - B_0$ ve $\mathcal{G} = \sigma(W_t : t \ge 0)$ olsun. $\mathbb{P}(A \mathbin{\triangle} A') = 0$ olan en az bir $A' \in \mathcal{G}$ bulunan $A$ olaylarının sınıfı bir σ-cebiridir. Bu sınıf, $F$ bir Borel kümesi olmak üzere, her $\{B_t \in F\}$ olayını içerir, çünkü hemen hemen kesin olarak $B_0 = 0$'dır. Dolayısıyla $\sigma(B_t : t \ge 0)$'ı ve özel olarak $\mathcal{F}_{0+}$'yı içerir.

$A \in \mathcal{F}_{0+}$ olsun ve $A' \in \mathcal{G}$ yukarıdaki gibi olsun. $s = 0$ ile @prop:bpth-markov gereğince $A$ ve $A'$ bağımsızdır. Dolayısıyla
$$ \mathbb{P}(A) = \mathbb{P}(A \cap A') = \mathbb{P}(A) \, \mathbb{P}(A') = \mathbb{P}(A)^2 , $$
ve $\mathbb{P}(A)$, $0$ ya da $1$'dir. $X$, $\mathcal{F}_{0+}$ için ölçülebilirse her $x \in [-\infty, \infty]$ için $\mathbb{P}(X \le x)$, $0$ ya da $1$'dir. Bu olasılık $x$'e göre artandır ve $x = \infty$'da $1$'e eşittir, dolayısıyla $c = \inf\{x : \mathbb{P}(X \le x) = 1\}$ ile hemen hemen kesin olarak $X = c$'dir.
:::

$\mathcal{F}_{0+}$'nın bir olayının hemen hemen kesin olduğunu göstermek için olasılığının pozitif olduğunu göstermek yeter.

::: corollary cor:bpth-zeros-near-zero (0 anı yakınındaki sıfırlar) {lean="none: the proof rests on the Blumenthal 0-1 law, which is not in Lean yet"}
Hemen hemen kesin olarak, her $\varepsilon > 0$ için yol $(0, \varepsilon)$'da pozitif bir değer, negatif bir değer ve $0$ değerini alır. Dolayısıyla her $(0, \varepsilon)$ aralığında sonsuz sayıda sıfırı vardır.
:::

::: proof
$A_n$, en az bir rasyonel $q \in (0, \frac1n)$ için $B_q > 0$ olması olayı olsun. $A_n$'ler azalır ve $A_n \in \mathcal{F}_{1/n}$'dir, dolayısıyla $A = \bigcap_n A_n \in \mathcal{F}_{0+}$'dır. $q \in (0, \frac1n)$ rasyonelse $\mathbb{P}(A_n) \ge \mathbb{P}(B_q > 0) = \frac12$'dir. Dolayısıyla $\mathbb{P}(A) = \lim_n \mathbb{P}(A_n) \ge \frac12$'dir ve @thm:bpth-blumenthal, $\mathbb{P}(A) = 1$ verir. $-B$ Brown hareketi aynısını negatif değerler için verir. Bu iki olayın ve yolların sürekli olması olayının kesişimi üzerinde her $(0, \varepsilon)$ aralığı, değeri pozitif olan ve değeri negatif olan anlar içerir ve bunların arasında bir sıfır bulunur.
:::

@fig:bpth-blumenthal içindeki resim bunu simüle edilmiş yollar için gösterir. Logaritmik bir zaman ekseninde $B_t / \sqrt t$ oranı, ölçekleme gereğince, her yerde aynı görünür ve $t = 0$'a giderken tekrar tekrar $0$'dan geçer.

::: figure fig:bpth-blumenthal {fig=p4-bpth-blumenthal width=1.0 panels=2}
$1$'den $3$'e kadar olan numpy tohumlarıyla simüle edilmiş, $k = 0, \ldots, 960$ için $2^{-k/16}$ anlarında örneklenmiş üç yol. (a) $[0, 1]$ üzerinde yollar. (b) $\log_2 t$'ye göre $B_t / \sqrt t$ oranı. Alttaki işaretler, komşu örnekleme anları arasındaki işaret değişimlerini gösterir. $t = 2^{-60}$ ile $t = 1$ arasında üç yolda bunlardan $46$, $98$ ve $46$ tane vardır.
:::

::: example ex:bpth-sqrt (Kareköke göre oran sınırsızdır)
$L$, $h \downarrow 0$ iken $B_h / \sqrt h$'nin üst limiti olsun. Sürekli yollar için rasyonel $h$'lere bakmak yeter, dolayısıyla $L$, $\mathcal{F}_{0+}$ için ölçülebilirdir ve hemen hemen kesin olarak bir sabittir. $c > 0$ olsun. Sonsuz sayıda $n$ için $B_{1/n} > c / \sqrt n$ ise $L \ge c$'dir. Bu olayın olasılığı, $Z \sim N(0, 1)$ için, en az $\limsup_n \mathbb{P}(B_{1/n} > c / \sqrt n) = \mathbb{P}(Z > c) > 0$'dır. Dolayısıyla her bir $c = 1, 2, \ldots$ için hemen hemen kesin olarak $L \ge c$'dir ve hemen hemen kesin olarak $L = \infty$'dur. Üst limit sonsuzdur, ama oranın ne kadar hızlı büyüdüğünü söylemez. @sec:bpth-lil bu hızı bulur.
:::

::: check chk:bpth-blumenthal
1. $\{B_1 > 0\}$ olayı $\mathcal{F}_{0+}$'da mıdır? $\{\int_0^{\varepsilon} B_t \, dt > 0 \text{, bütün küçük } \varepsilon > 0 \text{ için}\}$ olayı $\mathcal{F}_{0+}$'da mıdır?
2. @cor:bpth-zeros-near-zero neden yolun $0$'daki sürekliliğiyle çelişmez?
3. Her $\varepsilon > 0$ için $B$'nin $(1, 1 + \varepsilon)$'da bir sıfırı olması olayı $\mathcal{F}_{1+}$'dadır. Bunun olasılığı $0$ mıdır, $1$ midir? Teoremin ispatı $1$ anında neden işlemez?
:::
