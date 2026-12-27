---
title: "Alıştırmalar"
source: content/G12-lie-groups/12-lattices/exercises.md
source_hash: "6974744f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mahl-points {level=1}
Tabanları şunlar olan kafesler için $\mathcal{F}$'nin noktasını bulun: (a) $(1, 0)$, $(0, 1)$; (b) $(3, 1)$, $(1, 2)$; (c) $(3, 0)$, $(1, 1)$; (d) $(2, 0)$, $(1, \sqrt3)$. (Bir kafesin biçimi eş hacmine bağlı değildir.)
:::

::: exercise exr:mahl-reduce {level=1}
$(13, 5)$, $(8, 3)$ tabanını @alg:mahl-reduce ile indirgeyin. Bu hangi kafestir ve bu, algoritma olmadan nasıl görülebilir?
:::

::: exercise exr:mahl-not-lattice {level=1}
$\Gamma \subset SL(2, \mathbb{R})$, $m \in \mathbb{Z}$ olan $\begin{pmatrix} 1 & m \\ 0 & 1 \end{pmatrix}$ matrislerinin grubu olsun. $\Gamma$'nın ayrık olduğunu, ama $SL(2, \mathbb{R})$'de bir kafes olmadığını gösterin.
:::

::: exercise exr:mahl-hexagonal {level=1}
$\tau \in \mathcal{F}$ olsun.

1. $\mathbb{Z} + \mathbb{Z}\tau$ kafesinin $2$, $4$ ya da $6$ tane en kısa vektörü olduğunu gösterin ve her durumun ne zaman ortaya çıktığını bulun.
2. $SL(2, \mathbb{Z})$'nin $\pm I$'dan farklı bir elemanının $\tau$'yu yalnızca $\tau = i$ ise ya da $\tau$, $\mathcal{F}$'nin bir köşesiyse sabit bıraktığını gösterin.
3. $X_2$'de $\ell$'si en büyük olan kafeslerin kaç tane en kısa vektörü vardır?
:::

::: exercise exr:mahl-cocompact {level=2}
$\Gamma$, bir $G$ Lie grubunun, $G/\Gamma$'nın kompakt olduğu ayrık bir alt grubu olsun. $G$'nin unimodüler olduğunu ve $\Gamma$'nın $G$'de bir kafes olduğunu gösterin. ($C_c(G)$'de, bütün $g$'ler için $\sum_\gamma u(g\gamma) = 1$ olan $u \ge 0$ alın. Bir $\nu$ sağ Haar ölçüsü için $\int u \, d\nu$'nün böyle bütün $u$'lar için aynı sayı olduğunu gösterin.)
:::

::: exercise exr:mahl-finite-index {level=2}
$G$, topolojisinin sayılabilir bir tabanı olan unimodüler bir Lie grubu, $\Gamma$ ayrık bir alt grup ve $\Gamma' \subseteq \Gamma$, indeksi sonlu bir $m$ sayısı olan bir alt grup olsun. $\operatorname{covol}(\Gamma') = m\operatorname{covol}(\Gamma)$ olduğunu gösterin. Demek ki $\Gamma'$ ancak ve ancak $\Gamma$ bir kafes ise bir kafestir.
:::

::: exercise exr:mahl-unipotent {level=2}
$N$, köşegeninde $1$ olan gerçek üst üçgen $n \times n$ matrislerin grubu olsun. $N$'deki, elemanları tam sayı olan matrislerin $N$'de kokompakt bir kafes olduğunu gösterin.
:::

::: exercise exr:mahl-short {level=2}
@eq:mahl-short eşitliğini, $\mathcal{F}$'nin bir kısmının alanından yeniden ispatlayın. Sonra $1 \le r \le (4/3)^{1/4}$ için şunu gösterin:
$$ \lambda_1(\ell < r) = \frac6\pi\Big( \arcsin x_0 + r^2\big( \tfrac12 - x_0 \big) \Big) , \qquad x_0 = \sqrt{1 - r^{-4}} . $$ {#eq:mahl-short-long}
:::

::: exercise exr:mahl-bounded-basis {level=2}
Bir $M \subseteq X_n$ kümesinin kapanışının ancak ve ancak şu özellikte bir $R$ sayısı varsa kompakt olduğunu gösterin: her $\Lambda \in M$'nin, bütün vektörlerinin uzunluğu en çok $R$ olan bir tabanı vardır.
:::

::: exercise exr:mahl-forms {level=2}
1. $p$, $4$ ile bölümünden kalanı $3$ olan bir asal sayı olsun. $x^2 + y^2 = pz^2$'nin $(0, 0, 0)$'dan başka tam sayı çözümü olmadığını gösterin.
2. $x^2 + y^2 = 5z^2$'nin $z = 1$ olan bir çözümünü bulun. @thm:mahl-anisotropic, $x^2 + y^2 - 7z^2$ ve $x^2 + y^2 - 5z^2$ formları için ne söyler?
:::

::: exercise exr:mahl-quadratic {level=2}
$\alpha$, $a \ne 0$, $b$, $c$ tam sayıları ile $aX^2 - bX + c$'nin irrasyonel bir kökü ve $\alpha'$ öteki kök olsun. $Q(m, q) = am^2 + bmq + cq^2$ olsun.

1. $Q(m, q) = a(m + q\alpha)(m + q\alpha')$ olduğunu ve $(m, q) \ne (0, 0)$ tam sayıları için bunun $\ne 0$ olduğunu gösterin.
2. $M^{-1}g_tM$'nin bütün $t$'ler için $Q$'yu koruduğu bir $M = \begin{pmatrix} 1 & 0 \\ \beta & 1 \end{pmatrix}\begin{pmatrix} 1 & \alpha \\ 0 & 1 \end{pmatrix}$ matrisi bulun.
3. @thm:mahl-anisotropic teoreminden $\alpha$'nın kötü yaklaşılabilir olduğu sonucunu çıkarın.
:::

::: exercise exr:mahl-sol {level=3}
$G = \mathbb{R}^2 \rtimes \mathbb{R}$, $g_s = \operatorname{diag}(e^s, e^{-s})$ olmak üzere $(v, s)(w, t) = (v + g_sw, s + t)$ çarpımıyla verilsin. $S = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ olsun. $PSP^{-1} = g_T$ olan $P$ ve $T > 0$ seçin ve $\Gamma = \{ (Pm, kT) : m \in \mathbb{Z}^2, k \in \mathbb{Z} \}$'nin $G$'de kokompakt bir kafes olduğunu gösterin. @ex:mahl-axb-none ile karşılaştırın.
:::

::: exercise exr:mahl-cusp-measure {level=3}
$n \ge 2$ olsun. Öyle $0 < c < C$ sayıları olduğunu gösterin ki $0 < r \le 1$ olan her $r$ için $cr^n \le \lambda_1(\ell < r) \le Cr^n$ olsun. $X_n$'nin kompakt olmadığı sonucunu çıkarın. (Önce $a_1^n = \prod_i t_i^{n - i}$ olduğunu gösterin. Alt sınır için $\mathfrak{S}$'nin, $i \ge 2$ için $\frac12 \le t_i \le 1$ olan kısmını kullanın.)
:::

::: exercise exr:mahl-free {level=3}
$U = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$ ve $L = \begin{pmatrix} 1 & 0 \\ 2 & 1 \end{pmatrix}$ olsun ve $F$ bunların ürettiği grup olsun.

1. $F$'nin, serbest üreteçleri $U$ ve $L$ olan bir serbest grup olduğunu gösterin. (Düzlemdeki $|x| > |y|$ ve $|x| < |y|$ kümelerine bakın.)
2. $F$'nin, $SL(2, \mathbb{Z})$'de köşegen dışındaki elemanları çift sayı olan ve köşegen elemanlarının $4$ ile bölümünden kalanı $1$ olan matrislerin kümesi olduğunu gösterin.
3. $F$'nin $SL(2, \mathbb{R})$'de bir kafes olduğu sonucunu çıkarın.
:::

::: exercise exr:mahl-density {level=4 source=siegel1945b}
$n \ge 2$ olsun. @thm:mahl-siegel-formula teoremini ve Mahler ölçütünü kullanarak, $\mathbb{R}^n$'de, noktalarının çevresindeki eşit yuvarlardan oluşan ve yoğunluğu en az $2\zeta(n)/2^n$ olan bir paketlemesi bulunan bir kafesin var olduğunu gösterin. $n = 2$ için altıgen kafesle karşılaştırın.
:::

::: exercise exr:mahl-matrix {level=4 source=dani1985}
$A$ gerçek bir $m \times n$ matris olsun. Öyle bir $c > 0$ varsa ki bütün $q \in \mathbb{Z}^n \setminus \{0\}$ ve $p \in \mathbb{Z}^m$ için $|Aq + p|^m|q|^n \ge c$ olsun, $A$'ya kötü yaklaşılabilir denir. Şunlar verilsin:
$$ \Lambda_A = \begin{pmatrix} I & A \\ 0 & I \end{pmatrix}\mathbb{Z}^{m + n} , \qquad g_t = \begin{pmatrix} e^{t/m}I & 0 \\ 0 & e^{-t/n}I \end{pmatrix} . $$ {#eq:mahl-matrix-flow}
$\{ g_t\Lambda_A : t \ge 0 \}$'ın $X_{m + n}$'deki kapanışının ancak ve ancak $A$ kötü yaklaşılabilirse kompakt olduğunu gösterin.
:::

::: exercise exr:mahl-law {level=2 compute=true}
@alg:mahl-sample ile $100\,000$ rastgele kafes çekin. $r = 0.5$, $1$, $1.02$ ve $1.05$ için $\ell < r$ olanların payını kesin olasılıkla karşılaştırın.
:::

::: exercise exr:mahl-lean {level=1 lean=true}
$x^2 + y^2 = 3z^2$ olan tam sayıların hepsinin $0$ olduğunu Lean'de ispatlayın.
:::

::: lean exr:mahl-lean
:::
