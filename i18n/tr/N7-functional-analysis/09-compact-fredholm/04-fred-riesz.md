---
title: "Riesz teorisi"
source: content/N7-functional-analysis/09-compact-fredholm/04-fred-riesz.md
source_hash: "7585ad1b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

N3, Riesz lemmasını ispatladı: kapalı bir $W \ne V$ alt uzayı olan her $V$ normlu uzayında, her $0 < \theta < 1$ için, $W$'ye uzaklığı en az $\theta$ olan birim vektörler vardır (@thm:nsp-riesz-lemma). Riesz bunu 1918'de, kompakt bir $T$ operatörü ve bir $z \ne 0$ skaleri için $z - T$'yi incelemekte kullandı. $z - T = z (I - T/z)$ olduğundan ve $T/z$ kompakt olduğundan $I - T$'yi ele almak yeter. Bu kısımda $X$ bir Banach uzayıdır ve $T \in B(X)$ kompakttır.

## Çekirdek ve görüntü kümesi

::: theorem thm:fred-riesz (Özdeşliğin kompakt pertürbasyonları üzerine Riesz teoremi)
$X$ bir Banach uzayı, $T \in B(X)$ kompakt ve $z \in \mathbb{K}$, $z \ne 0$ olsun.

1. $z - T$'nin çekirdeği sonlu boyutludur.
2. $z - T$'nin görüntü kümesi kapalıdır.
3. Her $k \ge 1$ için, kompakt bir $T_k$ operatörüyle $(z - T)^k = z^k (I - T_k)$ olur. Demek ki 1. ve 2. maddeler $(z - T)^k$ için de geçerlidir.
:::

::: proof
$z = 1$ alın ve $N = \ker(I - T)$ olsun.

1. $N$ üzerinde $T x = x$'tir. Demek ki $N$'nin kapalı birim yuvarı $T$ altındaki görüntüsüne eşittir ve kompakttır. @cor:nsp-compact-ball gereğince $N$ sonlu boyutludur.
2. @prop:hahn-finite-complemented gereğince, kapalı bir $W$ alt uzayı için $X = N \oplus W$ olur. $w \in W$ için $\lVert (I - T) w \rVert \ge c \lVert w \rVert$ olan bir $c > 0$ bulunduğunu öne sürüyoruz. Aksi hâlde $\lVert w_n \rVert = 1$ ve $(I - T) w_n \to 0$ olan $w_n \in W$ vektörleri vardır. Bir alt dizi için $T w_{n_k} \to y$ olur. O zaman $w_{n_k} = (I - T) w_{n_k} + T w_{n_k} \to y$ olur. $W$ kapalı olduğundan $y \in W$ ve $\lVert y \rVert = 1$'dir. Ayrıca $(I - T) y = \lim (I - T) w_{n_k} = 0$'dır, dolayısıyla $y \in N \cap W = \{ 0 \}$ olur; bu bir çelişkidir. $I - T$, $N$ üzerinde $0$ olduğundan $I - T$'nin görüntü kümesi $(I - T)(W)$'dir. $W$ Banach uzayı üzerinde $I - T$'ye uygulanan @thm:bop-closed-range gereğince bu küme kapalıdır.
3. Binom formülü gereğince, $T_k = - \sum_{j=1}^{k} \binom{k}{j} (-T)^j$ ile $(I - T)^k = I - T_k$ olur. Her $T^j$ kuvveti @prop:fred-ideal gereğince kompakttır, dolayısıyla $T_k$ da kompakttır.
:::

::: lean thm:fred-riesz
:::

Teorem $z = 0$ için bozulur. $T$ operatörünün kendisinin görüntü kümesi kapalı olmayabilir. Örneğin $D$'nin $\ell^2$ üzerindeki görüntü kümesi her sonlu diziyi içerir, dolayısıyla yoğundur. $(1, \frac12, \frac13, \ldots)$ dizisini içermez, çünkü $D$'nin bu diziye gönderdiği tek dizi $(1, 1, 1, \ldots) \notin \ell^2$'dir.

## Çekirdeklerin ve görüntü kümelerinin zincirleri

$N_0 = \{ 0 \}$ ve $R_0 = X$ ile $N_k = \ker (I - T)^k$ ve $R_k = \operatorname{ran} (I - T)^k$ olsun. O zaman şunlar geçerlidir:
$$ N_0 \subseteq N_1 \subseteq N_2 \subseteq \cdots , \qquad R_0 \supseteq R_1 \supseteq R_2 \supseteq \cdots . $$
Bir matris için boyutlar sınırlı olduğundan iki zincir de durur. $\ell^2$ üzerindeki sağa kaydırma için $\operatorname{ran} S^k$, $x_1 = \dots = x_k = 0$ olan $x$'lerin kümesidir ve görüntü kümelerinin zinciri hiç durmaz. Kompaktlık, $I - T$ için bunu dışlar.

::: example ex:fred-chains-example (Üç adımdan sonra duran zincirler)
$\ell^2$ üzerinde $T$ şöyle tanımlansın:
$$ T x = \Big( x_1 + x_2, \ x_2 + x_3, \ x_3, \ \frac{x_4}{4}, \ \frac{x_5}{5}, \ \ldots \Big) . $$
$T$, rankı $3$ olan bir operatör ile elemanları $0$'a yakınsayan bir köşegen operatörün toplamıdır, dolayısıyla $T$ kompakttır. O zaman $(I - T) x = (-x_2, -x_3, 0, \frac34 x_4, \frac45 x_5, \ldots)$ olur. İlk üç koordinatta $I - T$ şöyle etki eder: $e_3 \mapsto -e_2 \mapsto e_1 \mapsto 0$. Öteki koordinatlarda, elemanları $1 - 1/n \ge \frac34$ olan köşegen bir operatördür, dolayısıyla orada tersinirdir. Demek ki $k \le 3$ için $\dim N_k = k$ ve $k \ge 3$ için $\dim N_k = 3$ olur. $R_k$ görüntü kümesi, $3 - k < j \le 3$ için $x_j = 0$ olan $x$'lerden oluşur ve koboyutu $\min(k, 3)$'tür. @fig:fred-chains içindeki resim iki zinciri gösteriyor.
:::

::: figure fig:fred-chains {fig=n7-fred-chains width=0.95}
@ex:fred-chains-example örneğinin zincirleri. Solda: $\dim N_k$, $k$'ye karşı. Sağda: $R_k$'nin koboyutu, $k$'ye karşı. İkisi de $k = 3$'e kadar her adımda $1$ büyür, sonra sabit kalır.
:::

::: proposition prop:fred-chains (Zincirler durur)
$X$ bir Banach uzayı ve $T \in B(X)$ kompakt olsun. Her $k \ge p$ için $N_k = N_p$ ve her $k \ge q$ için $R_k = R_q$ olan $p, q \ge 0$ tam sayıları vardır.
:::

::: proof
Bir $k$ için $N_k = N_{k+1}$ ise $N_{k+1} = N_{k+2}$'dir. Gerçekten, $x \in N_{k+2}$ için $(I - T) x$ vektörü $N_{k+1} = N_k$ içindedir, dolayısıyla $x \in N_{k+1}$ olur. Demek ki bir $k$ için $N_k = N_{k+1}$ olduğunu göstermek yeter. Böyle olmadığını varsayın. Her $N_k$ kapalıdır ve $N_k \ne N_{k+1}$'dir. @thm:nsp-riesz-lemma gereğince, $\lVert x_k \rVert = 1$ olan ve $N_k$'ye uzaklığı en az $\frac12$ olan $x_k \in N_{k+1}$ vektörleri vardır. $j < k$ için şu geçerlidir:
$$ T x_k - T x_j = x_k - \big( (I - T) x_k + x_j - (I - T) x_j \big) . $$
Ayraç içindeki vektör $N_k$ içindedir: $(I - T) x_k \in N_k$, $x_j \in N_{j+1} \subseteq N_k$ ve $(I - T) x_j \in N_j \subseteq N_k$'dir. Demek ki $\lVert T x_k - T x_j \rVert \ge \frac12$ olur ve $(T x_k)$'nin yakınsak bir alt dizisi yoktur. Bu, $T$'nin kompaktlığıyla çelişir.

Görüntü kümeleri için, $R_k = R_{k+1}$ eşitliği $R_{k+1} = (I - T) R_k = (I - T) R_{k+1} = R_{k+2}$ verir. Her $R_k$, @thm:fred-riesz gereğince kapalıdır. Her $k$ için $R_k \ne R_{k+1}$ ise, $\lVert x_k \rVert = 1$ olan ve $R_{k+1}$'e uzaklığı en az $\frac12$ olan $x_k \in R_k$ alın. $j > k$ için aynı özdeşlik geçerlidir ve şimdi ayraç içindeki vektör $R_{k+1}$ içindedir. Yine $\lVert T x_k - T x_j \rVert \ge \frac12$ olur; bu bir çelişkidir.
:::

::: lean prop:fred-chains
:::

N3, Bölüm 7'nin notları Riesz'in kompakt operatörlerini haber vermişti. @thm:fred-riesz ve @prop:fred-chains, **Riesz-Schauder teorisi**nin (Riesz-Schauder theory) özüdür ve Kısım 9.5 Schauder'in payını, yani eşleniği ekler. @exr:fred-riesz1918, iki zincirin aynı $p$ indisinde durduğunu ve $X = N_p \oplus R_p$ olduğunu gösterir.

::: check chk:fred-riesz
1. Sonsuz boyutlu bir Banach uzayı üzerinde $T = \frac12 I$ ve $z = \frac12$ olsun. $z - T$'nin çekirdeğini bulun. Bu neden @thm:fred-riesz ile çelişmez?
2. @ex:fred-chains-example örneğinde, $N_2$'nin $N_1$ içinde olmayan bir vektörünü bulun.
3. $T$, $T^2 = 0$ olan kompakt bir operatör olsun. @thm:fred-riesz teoremindeki $T_2$ operatörünü bulun.
:::
