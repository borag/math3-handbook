---
title: "Dirichlet ve Neumann kıskacı"
source: content/N12-spectral-theory/09-min-max/04-mmax-bracketing.md
source_hash: "e639e861"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir bölgeyi kutulara kesin. Kesimler üzerindeki bir Dirichlet koşulu özdeğerleri yükseltir, parçaların Neumann Laplasyenleri ise alçaltır. Kutular kesin olarak bilinir (@ex:qfrm-box, @prop:qfrm-neumann-box), dolayısıyla bu, bölgenin sayma fonksiyonunu kıskaca alır.

$R_1, \ldots, R_m$, $\mathbb{R}^n$'de ayrık açık kutular olsun ve $W$, $\bar R_1 \cup \cdots \cup \bar R_m$'nin içi olsun. O zaman $W \setminus (R_1 \cup \cdots \cup R_m)$ sonlu sayıda hiperdüzlemin içindedir, yani sıfır ölçülü bir kümedir ve kısıtlamayla $L^2(W) = L^2(R_1) \oplus \cdots \oplus L^2(R_m)$'dir. Şöyle olsun:
$$ N_D(\lambda) = \sum_{j=1}^m N(\lambda, -\Delta_{R_j}) , \qquad N_N(\lambda) = \sum_{j=1}^m N(\lambda, -\Delta^N_{R_j}) . $$

::: theorem thm:mmax-bracketing (Dirichlet-Neumann kıskacı)
1. $U \subset \mathbb{R}^n$ açıksa ve her $R_j$'yi içeriyorsa $N_D(\lambda) \le N(\lambda, -\Delta_U)$'dur.
2. $U$ açık ve $U \subset W$ ise $N(\lambda, -\Delta_U) \le N_N(\lambda)$'dır.
3. $W$ bir $R$ kutusuysa $N_D(\lambda) \le N(\lambda, -\Delta_R) \le N(\lambda, -\Delta^N_R) \le N_N(\lambda)$'dır.
:::

::: proof
*Madde 1.* $L_j \subset Q_{R_j}$, $-\Delta_{R_j}$'nin özdeğerleri $\lambda$'nın altında olan özvektörlerinin gerdiği uzay olsun; demek ki $\dim L_j = N(\lambda, -\Delta_{R_j})$'dir (@thm:qfrm-dirichlet-compact). $L_j$'nin fonksiyonları, $0$ ile genişletilince, aynı formla $Q_U$'dadır (@prop:qfrm-domain-inclusion). $u_j \in L_j$ olmak üzere $u = u_1 + \cdots + u_m$ toplamları, destekler ayrık olduğundan, $N_D(\lambda)$ boyutlu bir $L \subset Q_U$ alt uzayı oluşturur. $u \ne 0$ için
$$ q_U(u) = \sum_j q_{R_j}(u_j) < \lambda \sum_j \lVert u_j \rVert^2 = \lambda \lVert u \rVert^2 , $$
çünkü @lem:mmax-glazman ispatı gereğince $u_j \ne 0$ için $q_{R_j}(u_j) < \lambda \lVert u_j \rVert^2$'dir. Glazman lemması $N(\lambda, -\Delta_U) \ge N_D(\lambda)$ verir.

*Madde 2.* @cor:mmax-monotone sonucunun 2. maddesi ve @eq:mmax-counting-mu gereğince $N(\lambda, -\Delta_U) \le N(\lambda, -\Delta_W)$'dir. $L \subset Q_W$, $u \in L$, $u \ne 0$ için $q_W(u) < \lambda \lVert u \rVert^2$ olan bir alt uzay olsun. Her $u \in Q_W \subset H^1(W)$'nin kısıtlamaları $u_j = u|_{R_j} \in H^1(R_j)$'dir; $H^1(R_j)$, $-\Delta^N_{R_j}$'nin form tanım kümesidir. Kesimler sıfır ölçülü bir küme olduğundan
$$ q_W(u) = \int_W |\nabla u|^2 = \sum_j \int_{R_j} |\nabla u_j|^2 . $$
$P_j$, $-\Delta^N_{R_j}$'nin $E((-\infty, \lambda))$ spektral izdüşümü olsun; rankı $N(\lambda, -\Delta^N_{R_j})$'dir. $\dim L > N_N(\lambda)$ ise $L$ üzerindeki $u \mapsto (P_1 u_1, \ldots, P_m u_m)$ dönüşümünün sıfırdan farklı bir çekirdeği vardır ve onun içindeki bir $u \ne 0$ için, @eq:mmax-form-measure gereğince, her $j$ için $\int_{R_j} |\nabla u_j|^2 \ge \lambda \lVert u_j \rVert^2$'dir. Toplamak $q_W(u) \ge \lambda \lVert u \rVert^2$ verir ve bu olanaksızdır. Demek ki $\dim L \le N_N(\lambda)$'dır ve Glazman lemması gereğince $N(\lambda, -\Delta_W) \le N_N(\lambda)$'dır.

*Madde 3.* Birinci eşitsizlik, $U = R$ ile 1. maddedir. $R$'nin Neumann Laplasyeninin formu, $H^1(R) \supset Q_R$ üzerinde $\int_R |\nabla u|^2$'dir, dolayısıyla formlar anlamında $-\Delta^N_R \le -\Delta_R$'dir ve bu ikincisini verir. Üçüncüsü, $Q_W$ yerine $H^1(R)$ ile, 2. maddenin akıl yürütmesidir.
:::

Teorem, formlar anlamında $\bigoplus_j (-\Delta^N_{R_j}) \le -\Delta^N_R \le -\Delta_R \le \bigoplus_j (-\Delta_{R_j})$ olduğunu söyler: buna **Dirichlet-Neumann kıskacı** (Dirichlet-Neumann bracketing) denir (@fig:mmax-bracketing). 1. ve 2. maddeler, kenarı $h$ olan bir ızgaranın $U$'nun içinde olan küpleri ve $U$ ile kesişen küpleriyle, sınırlı her açık $U$ kümesini kapsar ve Weyl yasasına götürür (@exr:mmax-weyl-box).

::: figure fig:mmax-bracketing {fig=n12-mmax-bracketing width=0.95}
Kenarı $\frac12$ olan dört kareye kesilmiş birim kare. (a) Kesimler ve sınır üzerindeki Dirichlet koşulu (kalın çizgiler) form tanım kümesini küçültür ve özdeğerleri yükseltir. (b) Kesimler ve sınır üzerinde hiçbir koşul olmaması (kesikli çizgiler) onları alçaltır. Karenin Dirichlet Laplasyeni bunların arasındadır.
:::

::: example ex:mmax-four-squares (Dört parçada birim kare)
$R = (0, 1)^2$, kenarı $\frac12$ olan dört kareye kesilsin. @ex:qfrm-box ve @prop:qfrm-neumann-box gereğince karenin Dirichlet özdeğerleri $j, k \ge 1$ olmak üzere $\pi^2 (j^2 + k^2)$'dir, Neumann özdeğerleri $j, k \ge 0$ iledir ve bir parçanınkiler, $\pi^2$ yerine $4\pi^2$ ile, aynıdır. $\lambda = 100$ olsun, dolayısıyla $\lambda / \pi^2 \approx 10.13$ ve $\lambda / (4\pi^2) \approx 2.53$'tür:

- her parçanın $100$'ün altında tek bir Dirichlet özdeğeri vardır, $(1, 1)$'den gelir, dolayısıyla $N_D = 4$'tür;
- karenin altı tane vardır: $(1, 1)$, $(1, 2)$, $(2, 1)$, $(2, 2)$, $(1, 3)$, $(3, 1)$'den;
- karenin Neumann Laplasyeninin on üç tane vardır: bu altısı ve $(0, 0)$, $(1, 0)$, $(0, 1)$, $(2, 0)$, $(0, 2)$, $(3, 0)$, $(0, 3)$;
- her parçanın $100$'ün altında dört Neumann özdeğeri vardır, $(0, 0)$, $(1, 0)$, $(0, 1)$, $(1, 1)$'den gelir, dolayısıyla $N_N = 16$'dır.

Demek ki, 3. maddenin söylediği gibi, $4 \le 6 \le 13 \le 16$'dır. Bir parçanın birinci özdeğeri olan $8\pi^2$, karenin dördüncü özdeğeridir, dolayısıyla $8\pi^2$'nin biraz üstündeki $\lambda$ için $N_D(\lambda) = N(\lambda, -\Delta_R) = 4$'tür (@fig:mmax-counting).
:::

::: figure fig:mmax-counting {fig=n12-mmax-counting width=0.95}
$\lambda \in [0, 400]$ için @ex:mmax-four-squares örneğindeki sayma fonksiyonları: $N_D$ (en altta), karenin Dirichlet Laplasyeninin $N$'si ve $N_N$ (en üstte), Weyl'in $\lambda / (4\pi)$ terimiyle (kesikli). (a) Kenarı $\frac12$ olan dört parça. (b) Kenarı $\frac14$ olan on altı parça; $\lambda$'nın bu aralığında sınırlar orada daha zayıftır; büyük $\lambda$ için iki sınır da $\lambda / (4\pi)$'ye yaklaşır (@exr:mmax-weyl-box).
:::

::: check chk:mmax-bracketing
1. $(0, 1)$ ve $(1, 2)$'ye kesilmiş $(0, 2)$ için $N_D(\lambda)$ ve $N_N(\lambda)$'yı bulun ve 3. maddeyi $\lambda = 50$'de kontrol edin.
2. 3\. madde, karenin birinci Dirichlet özdeğeri için Neumann parçalarından bir alt sınır elde etmekte neden kullanılamaz?
:::
