---
title: Bir dağılım fonksiyonunun bütününe bağlı fonksiyonlar
source: content/P7-mathematical-statistics/07-empirical-processes/06-dnkc-functional-delta.md
source_hash: "3a51c520"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Ortanca, kırpılmış ortalama ve kantil fonksiyonunun bütünü, bir $F$ dağılım fonksiyonunun $\varphi$ dönüşümleridir. $\varphi$'nin $F$'de doğru anlamda bir türevi varsa $\varphi(F_n)$'nin limit dağılımı $F_n$'ninkinden çıkar.

## $n$ ile değişen dönüşümler

::: lemma lem:dnkc-extended-mapping (Genişletilmiş dönüşüm teoremi) {lean="none: only for Borel laws"}
$\mathbb{D}$ ve $\mathbb{E}$ metrik uzaylar olsun ve $g_n : \mathbb{D}_n \to \mathbb{E}$ ile $g : \mathbb{D}_0 \to \mathbb{E}$, $\mathbb{D}$'nin alt kümeleri üzerinde dönüşümler olsun. $n_1 < n_2 < \cdots$, $z_j \in \mathbb{D}_{n_j}$ ve $z_j \to z \in \mathbb{D}_0$ olduğunda her zaman $g_{n_j}(z_j) \to g(z)$ olduğunu varsayın. $X_n$'nin değerleri $\mathbb{D}_n$'de olsun, $X$'in bütün değerleri $\mathbb{D}_0$'da olmak üzere $X_n \Rightarrow X$ olsun ve $g(X)$ bir rastgele eleman olsun. O zaman $g_n(X_n) \Rightarrow g(X)$ olur.
:::

::: proof
$C \subseteq \mathbb{E}$ kapalı olsun ve $B_k$, $\bigcup_{m \ge k} g_m^{-1}(C)$'nin kapanışı olsun. $z \in \mathbb{D}_0$ bütün $B_k$'lerde olsun. O zaman $n_1 < n_2 < \cdots$ ve $z$'ye uzaklığı $\frac1j$'den küçük olan $z_j \in g_{n_j}^{-1}(C)$ buluruz. Demek ki $g(z) = \lim_j g_{n_j}(z_j) \in C$ olur. $n \ge k$ için $g_n(X_n) \in C$ olayı $X_n \in B_k$ verir. @lem:dnkc-portmanteau gereğince her $k$ için $\limsup_n P^*(g_n(X_n) \in C) \le P(X \in B_k)$ olur. $k \to \infty$ iken sağ taraf $P(X \in \bigcap_k B_k) \le P(g(X) \in C)$'ye gider. Lemma $g_n(X_n) \Rightarrow g(X)$ verir.
:::

::: definition def:dnkc-hadamard (Hadamard türevi) {lean="none: no Hadamard derivative"}
$\mathbb{D}$ ve $\mathbb{E}$ normlu uzaylar, $\varphi : \mathbb{D}_\varphi \to \mathbb{E}$, $\mathbb{D}$'nin bir alt kümesi üzerinde bir dönüşüm, $\theta \in \mathbb{D}_\varphi$ ve $\mathbb{D}_0$, $\mathbb{D}$'nin doğrusal bir alt uzayı olsun. Sürekli doğrusal bir $\varphi_\theta' : \mathbb{D} \to \mathbb{E}$ dönüşümüne, aşağıdaki koşul sağlanıyorsa, $\varphi$'nin $\theta$'da $\mathbb{D}_0$'a *teğet olarak* bir **Hadamard türevi** (Hadamard derivative) denir:
$$ \frac{\varphi(\theta + t_j h_j) - \varphi(\theta)}{t_j} \to \varphi_\theta'(h) $$ {#eq:dnkc-hadamard}
koşul, $t_j \to 0$ olan bütün $t_j > 0$'lar ve $\theta + t_j h_j \in \mathbb{D}_\varphi$ olan bütün $h_j \to h \in \mathbb{D}_0$'lar içindir.
:::

Yalnızca $h_j$ yönlerinin limiti $\mathbb{D}_0$'da olmalıdır. Bu, ampirik sürece uyar: yollarının sıçramaları vardır, ama limiti süreklidir.

::: theorem thm:dnkc-functional-delta (Fonksiyonel delta yöntemi) {lean="none: no such weak convergence"}
$\varphi$'nin $\theta$'da $\mathbb{D}_0$'a teğet olarak $\varphi_\theta'$ Hadamard türevi olsun. $T_n$'nin değerleri $\mathbb{D}_\varphi$'de olsun, $r_n \to \infty$ olsun ve $X$'in bütün değerleri $\mathbb{D}_0$'da olmak üzere $r_n (T_n - \theta) \Rightarrow X$ olsun. O zaman
$$ r_n \big( \varphi(T_n) - \varphi(\theta) \big) \Rightarrow \varphi_\theta'(X) , $$
ve dış olasılıkta $r_n ( \varphi(T_n) - \varphi(\theta) ) - \varphi_\theta' ( r_n(T_n - \theta) ) \to 0$ olur.
:::

::: proof
$\mathbb{D}_n = \{ h : \theta + h/r_n \in \mathbb{D}_\varphi \}$ ve $\mathbb{D}_n$ üzerinde $g_n(h) = r_n ( \varphi(\theta + h/r_n) - \varphi(\theta) )$ olsun. $t_j = 1/r_{n_j}$ ile @eq:dnkc-hadamard gereğince $h_j \to h \in \mathbb{D}_0$ için $g_{n_j}(h_j) \to \varphi_\theta'(h)$ olur. $\varphi_\theta'$ dönüşümü süreklidir, dolayısıyla $\varphi_\theta'(X)$ bir rastgele elemandır. $X_n = r_n (T_n - \theta)$ için @lem:dnkc-extended-mapping birinci iddiayı verir. $g_n - \varphi_\theta'$ dönüşümleri onun varsayımını $g = 0$ limitiyle sağlar. Demek ki $X_n$'deki değerleri zayıf olarak, @lem:dnkc-portmanteau gereğince de dış olasılıkta $0$'a yakınsar.
:::

$T_n$'den $\varphi(T_n)$'ye bu adıma **fonksiyonel delta yöntemi** (functional delta method) denir.

## Kantiller

Bir $G$ dağılım fonksiyonu ve $0 < u < 1$ için $G^{-1}(u) = \inf \{ y : G(y) \ge u \}$ olsun. O zaman $G^{-1}(u) \le y$ ancak ve ancak $G(y) \ge u$ ise sağlanır.

::: lemma lem:dnkc-quantile (Kantil dönüşümünün türevi) {lean="none: no quantile map"}
$0 < a < b < 1$ olsun. $F$, $[F^{-1}(a), F^{-1}(b)]$'yi içeren açık bir $I$ aralığı üzerinde sürekli ve pozitif bir $f$ türevi olan bir dağılım fonksiyonu olsun. $\mathbb{D}_\varphi \subset \ell^\infty(\mathbb{R})$ bütün dağılım fonksiyonlarının kümesi olsun ve $\varphi(G) \in \ell^\infty([a, b])$, $u \mapsto G^{-1}(u)$ fonksiyonu olsun. $\mathbb{D}_0$, $\ell^\infty(\mathbb{R})$'nin, $[F^{-1}(a), F^{-1}(b)]$'nin her noktasında sürekli olan fonksiyonlarından oluşsun. O zaman $\varphi$'nin $F$'de $\mathbb{D}_0$'a teğet olarak Hadamard türevi şudur:
$$ \varphi_F'(h)(u) = - \frac{h(F^{-1}(u))}{f(F^{-1}(u))} . $$ {#eq:dnkc-quantile-derivative}
:::

::: proof
$G_j = F + t_j h_j$, $t_j \to 0$, $t_j > 0$ ve $h_j \to h \in \mathbb{D}_0$ olan dağılım fonksiyonları olsun. $[a, b]$ üzerinde $q = F^{-1}$ ve $q_j = G_j^{-1}$ olsun ve $M > 0$ bütün $\lVert h_j \rVert$'ler için bir üst sınır olsun. $L = [q(a) - \eta, q(b) + \eta] \subset I$ olan bir $\eta > 0$ seçin ve $c > 0$, $f$'nin $L$ üzerindeki en küçük değeri olsun. O zaman $F(q(u)) = u$'dur.

*Hatanın mertebesi $t_j$'dir.* $s = 2 M t_j / c$ olsun ve $j$, $s \le \eta$ olacak kadar büyük olsun. O zaman şu sağlanır:
$$ G_j(q(u) - s) \le u - c s + M t_j < u , \qquad G_j(q(u) + s) \ge u + c s - M t_j \ge u . $$
Demek ki bütün $u \in [a, b]$ için $\lvert q_j(u) - q(u) \rvert \le 2 M t_j / c$'dir.

*Türev.* $q_j$'nin tanımı şunu verir:
$$ G_j \big( q_j(u) - t_j^2 \big) < u \le G_j \big( q_j(u) \big) . $$ {#eq:dnkc-squeeze}
$y$, $q_j(u)$ ya da $q_j(u) - t_j^2$ olsun. O zaman $u$'ya göre düzgün olarak $y - q(u) = O(t_j)$'dir. $f$, $L$ üzerinde düzgün sürekli olduğundan $F(y) = u + f(q(u)) (y - q(u)) + o(t_j)$ elde ederiz. $h$, kompakt $[q(a), q(b)]$ kümesinin her noktasında sürekli olduğundan ve düzgün olarak $h_j \to h$ olduğundan $h_j(y) = h(q(u)) + o(1)$'dir. İki hata da $u$'ya göre düzgündür. Demek ki
$$ G_j(y) = u + f(q(u)) \, (q_j(u) - q(u)) + t_j h(q(u)) + o(t_j) $$
eşitliği $y$'nin iki seçimi için de sağlanır. @eq:dnkc-squeeze gereğince bu, seçimlerin biri için en az $u$, öteki için $u$'dan küçüktür. Dolayısıyla $u$'ya göre düzgün olarak $f(q(u)) (q_j(u) - q(u)) / t_j + h(q(u)) \to 0$ olur. $f(q(u)) \ge c$'ye bölün.
:::

::: theorem thm:dnkc-quantile-process (Kantil süreci) {lean="none: no quantile map"}
$F$, $a$ ve $b$, @lem:dnkc-quantile içindeki gibi olsun ve $F_n$, dağılım fonksiyonu $F$ olan bağımsız verinin ampirik dağılım fonksiyonu olsun. O zaman $\ell^\infty([a, b])$'de şu sağlanır:
$$ \sqrt n \, \big( F_n^{-1}(u) - F^{-1}(u) \big) \Rightarrow - \frac{B(u)}{f(F^{-1}(u))} , $$ {#eq:dnkc-quantile-process}
burada $B$ bir Brown köprüsüdür. Limit, ortalaması $0$ ve kovaryansı $\frac{\min(s, t) - s t}{f(F^{-1}(s)) \, f(F^{-1}(t))}$ olan bir Gauss sürecidir.
:::

::: proof
@eq:dnkc-donsker-line gereğince $\sqrt n \, (F_n - F) \Rightarrow B \circ F$ olur. $F$ fonksiyonu $I$ üzerinde süreklidir, dolayısıyla $B \circ F$'nin bütün yolları $\mathbb{D}_0$'dadır. Şimdi @thm:dnkc-functional-delta ve @lem:dnkc-quantile, $\varphi_F'(B \circ F)$ limitini verir ve $F(F^{-1}(u)) = u$'dur.
:::

Soldaki sürece **kantil süreci** (quantile process) denir (@fig:dnkc-quantile-process).

::: figure fig:dnkc-quantile-process {fig=p7-dnkc-quantile-process width=0.85}
$N(0, 1)$'den $200$ simüle edilmiş değerin $[0.1, 0.9]$ üzerindeki kantil süreci (kalın eğri) ve aynı veri için doğrusal terim olan $-\sqrt n \, (F_n - F)(F^{-1}(u)) / f(F^{-1}(u))$ (ince eğri). Kesikli eğriler, limitin standart sapmasının $\pm 1.96$ katındadır.
:::

::: example ex:dnkc-median (Bir dönüşüm olarak ortanca)
$m = F^{-1}(\frac12)$ olsun. @eq:dnkc-quantile-derivative gereğince ortancanın türevi $h \mapsto -h(m)/f(m)$'dir. $F = \Phi$ olsun ve kütlenin $t$ kadarlık payını $5$ noktasına taşıyın. O zaman $h = \mathbf{1}_{[5, \infty)} - \Phi$ ve $h(0) = -\frac12$'dir, dolayısıyla ortanca yaklaşık $t \sqrt{\pi/2}$ kadar kayar. $t = 0.1$ için bu $0.1253$'tür, kesin kayma ise $\Phi^{-1}(0.5/0.9) = 0.1397$'dir. $N(0, 1)$'den gelen veri için ortancanın $\sqrt n$ katının limit dağılımı, varyansı $\frac\pi2$ olan $-B(\frac12) \sqrt{2\pi}$'nin dağılımıdır.
:::

Kırpılmış ortalama, kantil fonksiyonunun sürekli doğrusal bir dönüşümüdür, dolayısıyla onun limit dağılımı da çıkar (@exr:dnkc-trimmed-mean).

::: example ex:dnkc-roc (Bir ROC eğrisinin altındaki alan)
İki grubun $X_1, \ldots, X_n$ ve $Y_1, \ldots, Y_m$ puanları bağımsız olsun ve dağılım fonksiyonları sürekli $F$ ve $G$ olsun. ROC eğrisinin altındaki alan $\theta = P(X < Y) = \int F \, dG$'dir. Kestirimi $\hat\theta = \int F_n \, dG_m$, $X_i \le Y_j$ olan çiftlerin payıdır. $\int F \, d(G_m - G) = - \int (G_m - G) \, dF$ olduğundan şunu elde ederiz:
$$ \hat\theta - \theta = \int (F_n - F) \, dG - \int (G_m - G) \, dF + R , \quad R = \int (F_n - F) \, d(G_m - G) . $$
$R$, $nm$ tane $\mathbf{1}\{X_i \le Y_j\} - F(Y_j) + G(X_i) - 1 + \theta$ değişkeninin ortalamasıdır. Her birinin ortalaması, $X_i$ verildiğinde de $Y_j$ verildiğinde de $0$'dır, dolayısıyla bunlar ilişkisizdir. Mutlak değerleri en çok $2$'dir, dolayısıyla $E R^2 \le \frac{4}{nm}$ olur. $\frac{n}{n+m} \to \lambda$ olmak üzere $n, m \to \infty$ olsun. Öteki iki terim, iki bağımsız sürecin sürekli doğrusal dönüşümleridir. Burada uzay, @exr:dnkc-cramer-mises alıştırmasının çözümündeki gibi, sınırlı ölçülebilir fonksiyonların kapalı alt uzayıdır. Demek ki @cor:dnkc-slutsky ve @prop:dnkc-mapping gereğince
$$ \sqrt{\tfrac{nm}{n+m}} \, ( \hat\theta - \theta ) \Rightarrow \sqrt{1 - \lambda} \int B(F) \, dG - \sqrt\lambda \int B'(G) \, dF $$
olur; burada $B$ ve $B'$ bağımsız köprülerdir. $\int F_n \, dG$, $1 - G(X_i)$'lerin, $\int G_m \, dF$ ise $1 - F(Y_j)$'lerin ortalaması olduğundan limitin varyansı, Kısım 6.5'teki gibi, $(1 - \lambda) \operatorname{Var} G(X) + \lambda \operatorname{Var} F(Y)$'dir.
:::

## Bootstrap

$P_n^*$, $P_n$'den $n$ bağımsız çekilişin ampirik dağılımı olsun ve $G_n^* f = \sqrt n \, (P_n^* f - P_n f)$ olsun.

::: theorem thm:dnkc-bootstrap (Bir Donsker sınıfı için bootstrap, yalnızca ifade) {lean="none: no bootstrap"}
1. $\mathcal{F}$, @def:dnkc-donsker içindeki gibi, $P$ için bir Donsker sınıfı olsun. O zaman sabit tutulan hemen hemen her $X_1, X_2, \ldots$ veri dizisi için $\ell^\infty(\mathcal{F})$'de $G_n^* \Rightarrow G_P$ olur.
2. $\varphi$, $r_n = \sqrt n$ ile @thm:dnkc-functional-delta teoremindeki gibi olsun ve $T_n^*$, $T_n$'nin çekilişlerden elde edilen kopyası olsun. Veri verildiğinde $\sqrt n \, (T_n^* - T_n)$'nin limit dağılımı, olasılıkta, $\sqrt n \, (T_n - \theta)$'nınki ile aynıysa $\sqrt n \, (\varphi(T_n^*) - \varphi(T_n))$ ve $\sqrt n \, (\varphi(T_n) - \varphi(\theta))$ için de aynısı geçerlidir.
:::

Madde 1, Giné ve Zinn'in bir teoremidir; onlar bir karşıtını da gösterir [@ginezinn1990]. Madde 2 için bkz. [@gill1989; @beutnerzahle2016]. @lem:dnkc-quantile ile birlikte bunlar kantillerin ve kırpılmış ortalamaların bootstrap'ını verir.

::: check chk:dnkc-functional-delta
1. @eq:dnkc-hadamard içinde bütün $j$'ler için $h_j = h$ almak neden yeterli değildir?
2. @lem:dnkc-quantile lemmasının ispatı, $h$'nin $[q(a), q(b)]$ üzerinde sürekli olduğunu nerede kullanır?
3. $[0, 1]$ üzerinde düzgün dağılımlı veri için $\sqrt n \, (F_n^{-1}(\frac12) - \frac12)$'nin limitinin varyansını bulun.
:::
