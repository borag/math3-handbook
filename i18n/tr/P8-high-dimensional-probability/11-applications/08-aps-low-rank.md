---
title: Düşük ranklı matrisler
source: content/P8-high-dimensional-probability/11-applications/08-aps-low-rank.md
source_hash: "e1ba92bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aynı yöntem bir matrisi az sayıda sayıdan geri kazanır. $X$, rankı $r$ olan bir $n_1 \times n_2$ matris olsun. Matrisler için $\langle X, Y \rangle = \operatorname{tr}(X^{\mathsf T} Y)$ iç çarpımını ve $\lVert X \rVert_F$ uzunluğunu kullanırız, yani matrisler $\mathbb{R}^{n_1 n_2}$ uzayının vektörleridir. Ölçümler $b_i = \langle A_i, X \rangle$ sayılarıdır; burada $m$ tane bağımsız $A_i$ matrisinin elemanları bağımsız $N(0, 1)$ değişkenleridir. Rankı $r$ olan bir matrisin sıfırdan farklı az sayıda tekil değeri vardır, bu yüzden $\lVert \cdot \rVert_1$ yerine bunların toplamını alırız. Bu, nükleer normdur:
$$ \lVert X \rVert_* = \sum_k \sigma_k(X) = \max_{\lVert Y \rVert \le 1} \langle X, Y \rangle . $$ {#eq:aps-nuclear}

Maksimum, $X = U \operatorname{diag}(\sigma_k) V^{\mathsf T}$ tekil değer ayrışımından çıkar. Burada $U$ ve $V$ matrislerinin $r$ ortonormal sütunu vardır ve $\langle X, Y \rangle = \sum_k \sigma_k \langle u_k, Y v_k \rangle \le \lVert Y \rVert \sum_k \sigma_k$ olur; $Y = UV^{\mathsf T}$ için eşitlik vardır. Demek ki nükleer norm bir normdur. Rankı $r$ olan matrisler yaklaşık $r(n_1 + n_2 - r)$ parametreye bağlıdır. Genişliğin karesi için bu sayının üç katı yeterlidir.

::: proposition prop:aps-low-rank (Düşük ranklı matrisler için genişlik) {lean="none: not in Mathlib"}
$X$, rankı $r \ge 1$ olan bir $n_1 \times n_2$ matris olsun ve $T$, $\lVert \cdot \rVert_*$ normunun $X$ noktasındaki iniş konisinin kapanışında bulunan ve $\lVert H \rVert_F = 1$ olan $H$ matrislerinin kümesi olsun. O zaman
$$ w(T)^2 \le 3 r ( n_1 + n_2 - r ) . $$ {#eq:aps-low-rank}
Buna göre $t \ge 0$ ve $m \ge \big( \sqrt{3r(n_1 + n_2 - r)} + t \big)^2 + 1$ için $X$ matrisi, en az $1 - e^{-t^2/2}$ olasılıkla, en küçük nükleer norm probleminin biricik çözümüdür.
:::

İniş konisi kapalı değildir, örneğin $X = \operatorname{diag}(1, 0)$ noktasında; ama @thm:aps-escape-recovery için gereken, kapanıştır. Bu teorem ikinci kısmı verir. $r = 0$ için iniş konisi $\{0\}$ olur ve $X = 0$ her $A$ ile geri kazanılır. @eq:aps-low-rank eşitsizliğinin ispatı @exr:aps-low-rank alıştırmasıdır. Seyrek vektörlerde olduğu gibi, $G$'ye yakın olan ve bütün $H \in T$ için $\langle Z, H \rangle \le 0$ koşulunu sağlayan bir $Z$ matrisi aranır. $\tau \ge 0$, $\lVert W \rVert \le 1$, $U^{\mathsf T} W = 0$ ve $WV = 0$ olmak üzere $\tau (UV^{\mathsf T} + W)$ katları bu özelliği taşır.

::: example ex:aps-rank-one (Rankı bir olan bir tablo)
$n_1 = n_2 = 100$ ve $r = 1$ olsun. Tablonun $10\,000$ elemanı vardır. Sınır $3 \cdot 199 = 597$ olur ve $t = 3$ için $m = 754$ sayısı, $0.988$'den büyük bir olasılıkla yeterlidir. @sec:mci-uses kısmında veriler bir tablonun tek tek elemanlarıdır. O problem $X$ üzerinde bir koşul gerektirir, çünkü elemanların çoğu, bir büyük elemanı olan bir tablo hakkında hiçbir şey söylemez. Gauss ölçümleri aynı ranklı bütün matrislere aynı biçimde davranır.
:::

Kaçış teoremi kaç ölçümün yeterli olduğunu söyler. Gauss matrisleri için neredeyse o kadar ölçüm gereklidir de. Doğru sayının ifadesinde kare, beklenen değerin içindedir.

::: definition def:aps-statistical-dimension (İstatistiksel boyut) {lean="none: not in Mathlib"}
$D \subseteq \mathbb{R}^n$ kapalı bir dışbükey koni olsun ve $\Pi_D y$, $D$'nin $y$'ye en yakın noktası olsun. $\operatorname{sd}(D) = \mathbb{E} \lvert \Pi_D g \rvert^2$ sayısına $D$'nin **istatistiksel boyut**u (statistical dimension) denir.
:::

Bir doğrusal alt uzay için bu, boyuttur. $T$, $D$ içindeki birim vektörlerin kümesiyse ve $T \ne \emptyset$ ise $w(T)^2 \le \operatorname{sd}(D) \le w(T)^2 + 1$ olur [@amelunxen2014]. @eq:aps-width-tau için verilen ispat istatistiksel boyutu da sınırlar, çünkü $D$ üzerinde $\langle z, h \rangle \le 0$ koşulunu sağlayan her $z$ için $\lvert \Pi_D g \rvert \le \lvert g - z \rvert$ olur. Seyrek vektörler için $\tau$ üzerinden en küçük sınır, aynı makaleye göre, olması gerekenden en çok $2\sqrt{n/s}$ kadar büyüktür.

::: theorem thm:aps-sharp (Keskin değişim) {lean="none: not in Mathlib"}
$f$, $\mathbb{R}^n$ üzerinde bir norm, $x \in \mathbb{R}^n$ ve $A$, elemanları bağımsız $N(0, 1)$ değişkenleri olan bir $m \times n$ matris olsun. $\operatorname{sd}$, $D_x$'in kapanışının istatistiksel boyutu olsun. $0 < q < 1$ için $u = \sqrt{8 \log(4/q)} \, \sqrt n$ koyalım.

1. $m \le \operatorname{sd} - u$ ise $x$ en çok $q$ olasılıkla geri kazanılır.
2. $m \ge \operatorname{sd} + u$ ise $x$ en az $1 - q$ olasılıkla geri kazanılır.
:::

Amelunxen, Lotz, McCoy ve Tropp'un bu teoremini ispatsız veriyoruz [@amelunxen2014]. Teorem yalnızca genişliği değil, konilerin geometrisini de kullanır. Başarısızlıktan başarıya geçiş, uzunluğu en çok $\sqrt n$ mertebesinde olan bir aralıkta gerçekleşir. @fig:aps-low-rank içinde bu geçiş iki rank için görülür.

::: figure fig:aps-low-rank {fig=p8-aps-low-rank width=0.8}
$40$ rastgele $12 \times 12$ matristen, $m$ Gauss ölçümünden en küçük nükleer normla geri kazanılanların oranı; rank $1$ (düz çizgi) ve rank $2$ (kesikli çizgi) için. Düşey doğru parçaları $r(24 - r)$ değerlerinde, yani $23$ ve $44$ parametre sayılarındadır. @eq:aps-low-rank ile verilen sınırlar $69$ ve $132$'dir. Yatay eksen $10$'dan başlar ve bir çalıştırma en çok $1000$ adımdan oluşur. Son noktanın $X$'e uzaklığı en çok $0.001 \lVert X \rVert_F$ ise matris geri kazanılmış sayılır. Art arda üç kez $1$ oranı çıktıktan sonra $1$ oranı, çalıştırma yapılmadan çizilir.
:::

::: check chk:aps-low-rank
1. $X = I_n$ için $\lVert X \rVert_*$, $\lVert X \rVert_F$ ve $\lVert X \rVert$ değerlerini hesaplayın.
2. $\mathbb{R}^n$ içinde bir yarı doğrunun istatistiksel boyutu nedir?
3. @eq:aps-low-rank, $n_1 = n_2 = r$ için yararlı mıdır?
:::
