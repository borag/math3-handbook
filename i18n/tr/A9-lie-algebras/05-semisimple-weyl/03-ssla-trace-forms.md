---
title: "Sadık modüllerin iz formları"
source: content/A9-lie-algebras/05-semisimple-weyl/03-ssla-trace-forms.md
source_hash: "3cd13f87"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 4 adjoint modülün iz formunu kullandı. Başka modüller, $\mathfrak{sl}_n$ üzerindeki $\operatorname{tr}(xy)$ gibi, çoğu zaman hesaplaması daha kolay olan iz formları verir.

## Dejenere olmayan iz formları

Yalnızca $x = 0$ bir $V$ $L$-modülü üzerinde $0$ olarak etki ettiğinde $V$'ye sadık denir. Demek ki $x \mapsto x_V$, $L$'den $\mathfrak{gl}(V)$'nin bir alt cebirine bir izomorfizmadır. $\beta_V(x, y) = \operatorname{tr}(x_Vy_V)$ olduğunu hatırlayın (@def:kill-trace-form).

::: proposition prop:ssla-trace-nondegenerate (Sadık modüllerin iz formları) {lean="none: needs Cartan's criterion, which Mathlib has only in an auxiliary form"}
$L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri ve $V$ sonlu boyutlu sadık bir $L$-modülü olsun. O zaman $\beta_V$ iz formu dejenere değildir.
:::

::: proof
$S$, $\beta_V$'nin radikali, yani bütün $y \in L$ için $\beta_V(x, y) = 0$ olan $x \in L$'lerin uzayı olsun. Form değişmezdir (@prop:kill-invariant), dolayısıyla $S = L^{\perp}$, $L$'nin bir idealidir (@prop:kill-perp-ideal). $S_V \subseteq \mathfrak{gl}(V)$, $S$'nin görüntüsü olsun. Bütün $x, y \in S$ için $\operatorname{tr}(x_Vy_V) = 0$'dır. Demek ki Cartan ölçütü (@thm:kill-cartan-solvable) gereğince $S_V$ çözülebilirdir. $V$ sadık olduğundan $S \cong S_V$'dir ve $S$, $L$'nin çözülebilir bir idealidir. $\operatorname{Rad} L = 0$ olduğundan $S = 0$'dır.
:::

::: example ex:ssla-trace-forms (Sadık olan ve olmayan, yarı basit olan ve olmayan)
1. $\mathfrak{sl}_2$'nin $V(m)$ modülü $m \ge 1$ için sadıktır: etkinin çekirdeği bir idealdir, $h$, $0$ olarak etki etmez ve $\mathfrak{sl}_2$ basittir (@thm:lalg-sl2-simple). $m = 0$ için form $0$'dır.
2. $V(m)$ üzerinde $ef v_i = (i + 1)(m - i)v_i$ ve $h^2v_i = (m - 2i)^2v_i$'dir. $i$ üzerinden toplamlar şunlardır:
$$ \beta_{V(m)}(e, f) = \frac{m(m + 1)(m + 2)}{6}, \qquad \beta_{V(m)}(h, h) = \frac{m(m + 1)(m + 2)}{3} . $$ {#eq:ssla-trace-vm}
$(e, e)$, $(f, f)$, $(e, h)$ ve $(h, f)$ çiftleri için çarpım $h$'nin özdeğerini kaydırır, dolayısıyla izi $0$'dır. Demek ki $\beta_{V(m)}$, $\mathbb{C}^2$'nin $\operatorname{tr}(xy)$ formunun $\tfrac16m(m + 1)(m + 2)$ katıdır. $m = 2$ için çarpan, $\kappa = 4\operatorname{tr}(xy)$'deki gibi $4$'tür.
3. $\mathfrak{b}_2$'nin $\mathbb{C}^2$ modülü sadıktır. Ama bütün $y \in \mathfrak{b}_2$ için $\operatorname{tr}(E_{12}y) = y_{21} = 0$'dır. Demek ki form dejeneredir ve $\mathfrak{b}_2$ yarı basit değildir.
:::

## Dual tabanlar

$\beta$, $L$ üzerinde dejenere olmayan simetrik bir çift doğrusal form ve $x_1, \dots, x_d$, $L$'nin bir tabanı olsun. $y \mapsto \beta(\,\cdot\,, y)$ dönüşümü $L$'den $L^*$'a bir izomorfizmadır. Demek ki şu eşitliği sağlayan biricik $y_1, \dots, y_d \in L$ vardır:
$$ \beta(x_i, y_j) = \delta_{ij} . $$ {#eq:ssla-dual}
$y_1, \dots, y_d$'ye $x_1, \dots, x_d$'nin $\beta$ altındaki dual tabanı deriz. İzomorfizma onu A2'deki [[dual-basis|dual tabana]] (@def:dual-basis) taşır. Her $z \in L$'nin koordinatları şunlardır:
$$ z = \sum_j \beta(z, y_j)x_j = \sum_j \beta(z, x_j)y_j . $$ {#eq:ssla-coordinates}
İkinci eşitliği kontrol etmek için iki tarafın da $\beta(\,\cdot\,, x_i)$'sini alın. Birincisi $y_i$ ile kontrol edilir.

::: algorithm alg:ssla-dual-basis (Bir form altındaki dual taban)
Girdi: $\mathbb{Q}$ üzerinde simetrik bir formun, elemanları $\beta(x_i, x_j)$ olan $G$ matrisi. Çıktı: $y_i = \sum_j Q_{ij}x_j$ olan bir $Q$ matrisi ya da $\beta$'nın dejenere olduğu cevabı.

1. Her $i$ için, $u_i$, $i$. birim vektör olmak üzere $Gq = u_i$ doğrusal sistemini çözün.
2. Bir sistemin çözümü yoksa $\beta$ dejeneredir. Durun.
3. $i$. satırı, $i$ için bulunan $q$ çözümü olan $Q$ matrisini döndürün.
:::

$Gq$'nun $k$. elemanı $\beta(x_k, \sum_j q_jx_j)$'dir, dolayısıyla adım 1, @eq:ssla-dual eşitliğidir. $Q$ matrisi, simetrik olan $G^{-1}$'dir.

::: example ex:ssla-dual-sl2 ($\mathfrak{sl}_2$'de dual tabanlar)
$\mathbb{C}^2$ üzerindeki $\operatorname{tr}(xy)$ altında, taban üzerindeki sıfırdan farklı değerler $\operatorname{tr}(ef) = 1$ ve $\operatorname{tr}(h^2) = 2$'dir. Demek ki $e, h, f$'nin dual tabanı $f, \tfrac12h, e$'dir (@fig:ssla-dual-bases). $\kappa = 4\operatorname{tr}(xy)$ altında dual taban $\tfrac14f, \tfrac18h, \tfrac14e$'dir: form bir çarpanla büyüdüğünde dual taban aynı çarpanla küçülür.
:::

::: figure fig:ssla-dual-bases {fig=a9-ssla-dual-bases width=0.75}
Solda $\mathfrak{sl}_2$'nin $e, h, f$ tabanı, sağda onun $\mathbb{C}^2$'nin iz formu altındaki dual tabanı. Üç doğru, değeri $1$ olan çiftleri birleştirir. Öteki altı değer $0$'dır.
:::

::: example ex:ssla-dual-sl3 ($\mathfrak{sl}_3$'te dual tabanlar)
$\operatorname{tr}(xy)$ formuyla $\mathfrak{sl}_3$'ün, $i \neq j$ olan $E_{ij}$'lerden, $H_1 = E_{11} - E_{22}$'den ve $H_2 = E_{22} - E_{33}$'ten oluşan tabanını alın. $\operatorname{tr}(E_{ij}E_{kl})$, $(k, l) = (j, i)$ için $1$, değilse $0$ olduğundan $E_{ij}$'nin dual vektörü $E_{ji}$'dir. $H_1, H_2$ üzerinde formun matrisi şudur:
$$ \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} \quad \text{ve tersi} \quad \frac13\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} . $$
Demek ki $H_1$ ve $H_2$'nin dual vektörleri $\tfrac13(2H_1 + H_2) = \tfrac13\operatorname{diag}(2, -1, -1)$ ve $\tfrac13(H_1 + 2H_2) = \tfrac13\operatorname{diag}(1, 1, -2)$'dir.
:::

## İki taban üzerindeki etki

Değişmez bir form için $\operatorname{ad} x$'in iki tabandaki matrisleri yakından ilişkilidir.

::: lemma lem:ssla-dual-action (Dual tabanlarda adjoint dönüşüm) {lean="none: a computation in dual bases for the Casimir element, which Mathlib does not have"}
$L$, bir $k$ cismi üzerinde, dejenere olmayan, simetrik, değişmez bir $\beta$ çift doğrusal formu olan bir Lie cebiri olsun. $x_1, \dots, x_d$ bir taban, $y_1, \dots, y_d$ onun dual tabanı olsun. $x \in L$ ve $[x, x_i] = \sum_j a_{ij}x_j$ olsun. O zaman $[x, y_i] = -\sum_j a_{ji}y_j$'dir.
:::

::: proof
@eq:ssla-coordinates gereğince $[x, y_i]$'de $y_j$'nin katsayısı $\beta([x, y_i], x_j) = \beta(x_j, [x, y_i])$'dir. Form değişmezdir, yani $\beta([u, v], w) = \beta(u, [v, w])$'dir. Demek ki
$$ \beta(x_j, [x, y_i]) = \beta([x_j, x], y_i) = -\beta([x, x_j], y_i) = -\sum_l a_{jl}\,\beta(x_l, y_i) = -a_{ji} . $$
:::

$\mathfrak{sl}_2$'de $x = h$ için $a_{ii}$ sayıları $e, h, f$ tabanında $2, 0, -2$'dir. $f, \tfrac12h, e$ dual tabanı üzerinde $h$ elemanının özdeğerleri, lemmanın söylediği gibi $-2, 0, 2$'dir.

::: check chk:ssla-trace-forms
1. $\mathfrak{sl}_2$'de $e + f$, $e - f$, $h$'nin $\operatorname{tr}(xy)$ altındaki dual tabanını bulun.
2. $V$ sadık bir $L$-modülü olsun. $V \oplus V$ sadık mıdır? İki iz formu arasındaki ilişki nedir?
3. Tabanı $e_1, e_2, e_3$ olan ve $\mathbb{C}^3$ üzerinde $v \mapsto e_i \times v$ ile etki eden $\mathfrak{so}_3$'te $\operatorname{tr}(e_ie_j) = -2\delta_{ij}$'dir. Dual tabanı bulun.
:::
