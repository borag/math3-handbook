---
title: Rank istatistikleri
source: content/P7-mathematical-statistics/06-delta-method/05-dlth-rank.md
source_hash: "810b722b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ranklar bağımlıdır, çünkü toplamları sabittir. Ama eşit dağılımlar altında rankların bir istatistiği neredeyse bağımsız terimlerin bir toplamıdır.

## Doğrusal rank istatistikleri

$X_1, \ldots, X_n$ bağımsız olsun, dağılım fonksiyonları aynı sürekli $F$ olsun ve $R_i$, $X_i$'nin rankı olsun. $1$ olasılıkla eşitlik yoktur. $c_i$ ve $a(i)$, $n$'ye bağlı olabilen sabit sayılar olsun; $a(i)$'lere *skorlar* denir. O zaman $T_n = \sum_i c_i \, a(R_i)$ bir **doğrusal rank istatistiği**dir (linear rank statistic). İki örneklem için, ikinci örneklemde $c_i = 1$, birincide $c_i = 0$ olsun. O zaman $a(i) = i$, Wilcoxon'ın [[rank-sum-test|rank toplamını]] verir.

$U_i = F(X_i)$ değişkenleri $(0, 1)$ üzerinde düzgündür ve rankları aynıdır. $U_{(1)} < \cdots < U_{(n)}$ sıralanmış değerler olsun. Skorları $(0, 1)$ üzerindeki bir $\varphi$ fonksiyonundan alırız.

::: theorem thm:dlth-rank (Eşit dağılımlar altında doğrusal rank istatistikleri) {lean="none: not in Mathlib"}
$\varphi$'nin karesi $(0, 1)$ üzerinde integrallenebilir olsun; $\varphi$, hemen hemen her yerde sabit olmasın; düzgün dağılım altındaki ortalaması $\bar\varphi$ ve varyansı $\sigma_\varphi^2$ olsun. $\bar c$, $c_i$'lerin ortalaması ve $C_n^2 = \sum_i (c_i - \bar c)^2 > 0$ olsun ve şu sağlansın:
$$ \max_i \, (c_i - \bar c)^2 / C_n^2 \to 0 . $$ {#eq:dlth-noether}
$a(i) = E \varphi(U_{(i)})$ skorları için $E T_n = n \bar c \, \bar\varphi$'dir ve şu sağlanır:
$$ \frac{T_n - E T_n}{C_n} = \frac{1}{C_n} \sum_{i=1}^n (c_i - \bar c) \, \varphi(U_i) + o_P(1) \Rightarrow N(0, \sigma_\varphi^2) . $$ {#eq:dlth-rank}
@eq:dlth-rank bağıntıları, $\varphi$, $[0, 1]$ üzerinde sürekli ya da monotonsa $\varphi \big( \frac{i}{n + 1} \big)$ skorları için de sağlanır.
:::

::: proof
$d_i = c_i - \bar c$ olsun, dolayısıyla $\sum_i d_i = 0$'dır. Herhangi $b$ skorları için $\sum_i b(R_i)$ toplamı sabittir, dolayısıyla bu skorlarla kurulan istatistik için $T_n - E T_n = \sum_i d_i \, b(R_i)$'dir. $b = a$ için bütün skorların toplamı $E \sum_i \varphi(U_i) = n \bar\varphi$'dir ve bu $E T_n$'yi verir.

*Bir sınır.* $D_i = \varphi(U_i) - b(R_i)$ olsun. $(D_1, \ldots, D_n)$'nin dağılımı indislerin permütasyonları altında değişmez. $i \ne j$ üzerinden $d_i d_j$'lerin toplamı $-C_n^2$'dir ve $E(\sum_i D_i)^2 \ge 0$ eşitsizliği $- E D_1 D_2 \le E D_1^2/(n - 1)$ verir. Demek ki $E (\sum_i d_i D_i)^2 = C_n^2 \, (E D_1^2 - E D_1 D_2) \le \frac{n}{n - 1} C_n^2 \, E D_1^2$'dir. Geriye, teoremin skorları için $E D_1^2 \to 0$ olduğunu göstermek kalır.

*$a$ skorları.* Simetriden, sıralanmış değerler ranklardan bağımsızdır. Demek ki $a(R_1) = E(\varphi(U_1) \mid R_1, \ldots, R_n)$'dir ve bu, $\varphi(U_1)$'in, rankların bir fonksiyonuyla en iyi yaklaşımıdır. $\varepsilon > 0$ olsun ve $\psi$, $[0, 1]$ üzerinde sürekli ve $\int_0^1 (\varphi - \psi)^2 < \varepsilon$ olsun (@thm:lsp-dense). $V = \frac{R_1}{n + 1}$ ile $E D_1^2 \le E(\varphi(U_1) - \psi(V))^2 \le 2 \varepsilon + 2 E(\psi(U_1) - \psi(V))^2$ elde ederiz. $R_1 = i$ verildiğinde $U_1 = U_{(i)}$ değişkeninin ortalaması $\frac{i}{n + 1}$, varyansı en çok $\frac{1}{4(n + 2)}$'dir. $\psi$ sınırlı ve düzgün sürekli olduğundan son ortalama $0$'a gider. Bu, her $\varepsilon$ için geçerlidir.

*$\varphi(\frac{i}{n+1})$ skorları.* $\varphi$, $[0, 1]$ üzerinde sürekliyse $\psi = \varphi$ alın. Şimdi $\varphi$ azalmayan olsun; artmayan bir $\varphi$ için $-\varphi$'yi kullanın. Bir $g$ fonksiyonu için $M_i(g)$, $g$'nin $\frac{i - 1}{n + 1}$'den $\frac{i}{n + 1}$'e olan aralık üzerindeki ortalaması olsun. O zaman $1 \le i \le n$ için $M_i(\varphi) \le \varphi(\frac{i}{n + 1}) \le M_{i+1}(\varphi)$'dir. Demek ki $M_i(\varphi)$ ve $M_{i+1}(\varphi)$ skorları için $E D_1^2 \to 0$ olması yeterlidir. Sürekli $\psi$ için bu, önceki gibi sağlanır. $\psi$'den $\varphi$'ye geçişin bedeli küçüktür, çünkü $1 \le i \le n + 1$ üzerinden $\frac1n \sum_i M_i(\varphi - \psi)^2 \le \frac{n + 1}{n} \varepsilon$'dur.

*Limit.* $Y_i = (\varphi(U_i) - \bar\varphi)/\sigma_\varphi$ olsun. $d_i Y_i/C_n$ değişkenleri bağımsızdır ve varyanslarının toplamı $1$'dir. $m_n = \max_i \lvert d_i \rvert / C_n$ olsun. Lindeberg toplamı en çok $E \, Y_1^2 \mathbf{1}\{ m_n \lvert Y_1 \rvert > \varepsilon \}$'dir. $m_n \to 0$ olduğundan bu $0$'a gider. Demek ki @thm:lind-lindeberg-feller uygulanabilir.
:::

::: example ex:dlth-two-scores (İki örneklem için iki skor)
Örneklemlerin büyüklükleri $m$ ve $n$ olsun ve $N = m + n$ olsun. O zaman $C_N^2 = mn/N$'dir ve @eq:dlth-noether içindeki maksimum en çok $1/\min(m, n)$'dir. Demek ki iki örneklem büyüklüğünün de sonsuza gitmesi yeterlidir.

*Wilcoxon.* $\varphi(u) = u$ olsun, dolayısıyla $\sigma_\varphi^2 = \frac1{12}$'dir. Teorem, $N + 1$'e bölünmüş rank toplamı için $\frac{mn}{12N}$ varyansını verir. Kesin değer $\frac{mn}{12(N + 1)}$'dir (@prop:perm-rank-sum-moments).

*Normal skorlar.* $\varphi = \Phi^{-1}$ olsun, dolayısıyla $\sigma_\varphi^2 = 1$'dir. Bu fonksiyon monotondur ve karesi integrallenebilirdir. Demek ki $\Phi^{-1}(\frac{R_j}{N + 1})$'in ikinci örneklem üzerinden toplamının $\sqrt{mn/N}$'ye bölümünün limit dağılımı $N(0, 1)$'dir.
:::

## Herhangi iki dağılım için Wilcoxon istatistiği

Farklı iki dağılım altında ranklar simetrilerini yitirir, ama izdüşüm yine işe yarar. $X_1, \ldots, X_m$'nin dağılımı $P$, $Y_1, \ldots, Y_n$'nin dağılımı $Q$ olsun ve hepsi bağımsız olsun. Eşitlikler ortaya çıkabilir. $k(x, y)$, $x < y$ için $1$, $x = y$ için $\frac12$ ve $x > y$ için $0$ olsun. $\theta = E \, k(X_1, Y_1)$ olsun ve $\hat\theta$, $mn$ tane $k(X_i, Y_j)$ sayısının ortalaması olsun. Eşitlik yoksa $mn \hat\theta$, Mann ve Whitney'in istatistiğidir (@prop:perm-u-pairs). $P^\circ(y) = E \, k(X_1, y)$ ve $Q^\circ(x) = E \, k(Y_1, x)$ olsun. Sürekli dağılımlar için bunlar iki dağılım fonksiyonudur.

::: proposition prop:dlth-wilcoxon-projection (Wilcoxon istatistiğinin izdüşümü) {lean="none: not in Mathlib"}
1. Herhangi iki dağılım için şu sağlanır:
$$ \begin{aligned} \hat\theta - \theta &= \frac1n \sum_{j=1}^n \big( P^\circ(Y_j) - \theta \big) \\ &\quad - \frac1m \sum_{i=1}^m \big( Q^\circ(X_i) - (1 - \theta) \big) + \rho_{mn} , \end{aligned} $$ {#eq:dlth-wilcoxon}
burada $E \rho_{mn} = 0$ ve $E \rho_{mn}^2 \le \frac{1}{4mn}$'dir.
2. $m/N \to \lambda \in (0, 1)$ olmak üzere $N = m + n \to \infty$ olsun. O zaman şu sağlanır:
$$ \sqrt N \, (\hat\theta - \theta) \Rightarrow N \Big( 0, \, \frac{\operatorname{Var} Q^\circ(X_1)}{\lambda} + \frac{\operatorname{Var} P^\circ(Y_1)}{1 - \lambda} \Big) . $$
3. Bu varyans yalnızca $\hat\theta$ hemen hemen kesin olarak sabitse $0$'dır: hemen hemen kesin olarak $X_1 < Y_1$'dir ya da hemen hemen kesin olarak $X_1 > Y_1$'dir ya da iki dağılım aynı nokta kütlesidir.
:::

::: proof
1. $k(x, y) + k(y, x) = 1$'dir, dolayısıyla $E(k(X_1, Y_1) \mid X_1) = 1 - Q^\circ(X_1)$ olur. @eq:dlth-wilcoxon içindeki toplam, $\hat\theta$'nın $\hat T$ izdüşümü için $\hat T - \theta$'dır. Kalan $\rho_{mn}$, $w(x, y) = k(x, y) - P^\circ(y) + Q^\circ(x) - 1 + \theta$ olmak üzere, $mn$ tane $w(X_i, Y_j)$ değişkeninin ortalamasıdır. Burada $E(w \mid X_i) = 0 = E(w \mid Y_j)$'dir, dolayısıyla farklı iki terimin kovaryansı $0$'dır. $k(X_1, Y_1) \in [0, 1]$ için @eq:dlth-pythagoras gereğince $w(X_1, Y_1)$'in varyansı en çok $\operatorname{Var} k(X_1, Y_1) \le \frac14$'tür.
2. $N E \rho_{mn}^2 \to 0$ olur. İki toplam bağımsızdır ve merkezî limit teoremi her biri için geçerlidir.
3. İki varyans da $0$ olsun, dolayısıyla hemen hemen kesin olarak $P^\circ(Y_1) = \theta$ ve $Q^\circ(X_1) = 1 - \theta$'dır. $\theta = 0$ ya da $\theta = 1$ için ilk iki durumdayız. $0 < \theta < 1$ olsun ve $A$, $Q^\circ(x) = 1 - \theta$ olan bütün $x$'lerin kümesi olsun, dolayısıyla $P(A) = 1$'dir. $x < x'$, $A$'da ise $Q([x, x']) = 0$'dır. $A$'nın iki noktası olduğunu varsayın. O zaman $Y_1$, hemen hemen kesin olarak, $A$'nın bütün noktalarının altında ya da hepsinin üstündedir. Demek ki $P^\circ(Y_1)$, $0$ ya da $1$'dir ve bu $P^\circ(Y_1) = \theta$ ile çelişir. Dolayısıyla $P$ bir nokta kütlesidir ve simetriden $Q$ da öyledir. Şimdi $0 < \theta < 1$ aynı noktayı verir.
:::

Eşit sürekli dağılımlar için iki varyans da $\frac{1}{12}$'dir ve limitin varyansı, @thm:dlth-rank teoreminde olduğu gibi, $\frac{1}{12 \lambda (1 - \lambda)}$'dır. Eşit olmayan dağılımlar için başka bir sayı olabilir. Demek ki $\theta = \frac12$ hipotezinin bir testi iki varyansı kestirmelidir.

::: check chk:dlth-rank
1. $0$ ($m$ kez) ve $1$ ($n$ kez) katsayıları için $C_N^2$'yi hesaplayın.
2. $c_1 = 1$ ve bütün öteki $c_i = 0$ olsun. $a(i) = i/(n + 1)$ için $T_n$'nin dağılımı nedir? Hangi koşul sağlanmaz?
3. Değerleri $0$ ve $1$ olan veriler için $\rho_{mn}$ ne kadar büyüktür? $k(x, y) = \frac12 (1 + y - x)$'i kullanın.
:::
