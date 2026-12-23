---
title: Afin alt uzaylar
source: content/G2-classical-geometry/05-affine-geometry/02-afg-subspaces.md
source_hash: "1d199b7c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir doğru, bir nokta ile bir yönden oluşur. Bu kısımda $\mathcal{A}$, $V$ üzerinde bir afin uzaydır. $V$'nin bir alt uzayı da A1'deki anlamıyla bir [[subspace]]dır.

::: definition def:afg-affine-subspace (Afin alt uzay)
$\mathcal{A}$'nın bir **afin alt uzay**ı (affine subspace) şu biçimde bir kümedir:
$$ S = P + W = \{ P + w : w \in W \} , $$
burada $P$ bir nokta ve $W$, $V$'nin bir alt uzayıdır. $W$ uzayı $S$'nin yönüdür ve $\dim S = \dim W$. Boyutu $0$, $1$ ya da $2$ olan bir afin alt uzay sırasıyla bir nokta, bir doğru ya da bir düzlemdir. $\dim \mathcal{A} = n$ ise boyutu $n - 1$ olan bir afin alt uzay bir [hiperdüzlem]{.idx}dir.
:::

::: lean def:afg-affine-subspace
:::

$W$ yönü, $Q, R \in S$ için $Q - R$ farklarının kümesidir. $Mx = b$ denkleminin çözümleri, varsa, $F^n$ içinde yönü $\{ x : Mx = 0 \}$ olan bir afin alt uzay oluşturur.

::: proposition prop:afg-subspace-combinations (Alt uzaylar ve bileşimler)
Boş olmayan bir $S$ nokta kümesi, ancak ve ancak kendi noktalarından oluşan her sonlu listenin her afin bileşimini içeriyorsa bir afin alt uzaydır.
:::

::: proof
$S = P + W$ ve $X_i = P + w_i$ olsun. $\sum_i \lambda_i = 1$ ise $\sum_i \lambda_i X_i = P + \sum_i \lambda_i w_i$ noktası $S$ içindedir. Tersine, $S$ kendi noktalarının afin bileşimlerini içersin, $P \in S$ seçelim ve $W = \{ Q - P : Q \in S \}$ olsun. $Q, R \in S$ ve $t \in F$ için
$$ (Q - P) + (R - P) = (Q + R - P) - P , \qquad t (Q - P) = \bigl( t Q + (1 - t) P \bigr) - P . $$
$Q + R - P$ ve $tQ + (1 - t)P$ noktaları $S$'nin noktalarının afin bileşimleridir, bu yüzden iki vektör de $W$ içindedir. Böylece $W$ bir alt uzaydır ve $S = P + W$ olur.
:::

::: lean prop:afg-subspace-combinations
:::

Demek ki afin alt uzayların kesişimi boştur ya da bir afin alt uzaydır.

## Paralel alt uzaylar

::: definition def:afg-parallel (Paralel alt uzaylar)
**Paralel afin alt uzaylar** (parallel affine subspaces), yönleri $W$ ve $U$ için $W \subseteq U$ ya da $U \subseteq W$ olan iki afin alt uzaydır.
:::

::: lean def:afg-parallel
:::

@fig:afg-parallel içindeki $\ell$ ve $m$ gibi, aynı yöne sahip iki doğru paraleldir. $W \subseteq U$ olan paralel alt uzaylar ayrıktır ya da biri ötekinin içindedir: $X$ ikisinde de ise $X + W \subseteq X + U$ olur. Her $Q$ noktasından, yönü $W$ olan tek bir $Q + W$ afin alt uzayı geçer. Dolayısıyla her $F$ cismi için $F^2$, @def:hax-affine-plane anlamında bir afin düzlemdir.

::: figure fig:afg-parallel {fig=g2-afg-parallel width=0.6}
İki paralel düzlem. İki düzlemdeki $\ell$ ve $m$ doğruları paraleldir, $\ell$ ve $n$ doğruları ise aykırıdır.
:::

## Afin germe ve afin bağımsızlık

::: definition def:afg-span (Afin germe)
Boş olmayan bir $X$ nokta kümesinin **afin germe**si (affine span) $\operatorname{aff} X$, $X$'i içeren bütün afin alt uzayların kesişimidir.
:::

::: lean def:afg-span
:::

@prop:afg-subspace-combinations gereğince $\operatorname{aff} X$, $X$'in noktalarından oluşan sonlu listelerin afin bileşimlerinin kümesidir. $X = \{ P_0, \dots, P_k \}$ ise $\operatorname{aff} X = P_0 + \operatorname{span}(P_1 - P_0, \dots, P_k - P_0)$ olur; burada $\operatorname{span}$, A1'deki [[span]] işlemidir.

::: definition def:afg-affine-independent (Afin bağımsızlık ve afin tabanlar)
$P_1 - P_0, \dots, P_k - P_0$ vektörleri doğrusal bağımsız ise $P_0, \dots, P_k$ noktaları **afin bağımsız**dır (affinely independent). $\mathcal{A}$'nın bir **afin taban**ı (affine basis), afin germesi $\mathcal{A}$ olan, afin bağımsız noktaların bir listesidir.
:::

::: lean def:afg-affine-independent
:::

$\sum_i \lambda_i = 0$ ise $\sum_i \lambda_i P_i = \sum_{i \ge 1} \lambda_i (P_i - P_0)$ olur. Bu yüzden noktalar ancak ve ancak $\sum_i \lambda_i = 0$ iken $\sum_i \lambda_i P_i = 0$ eşitliği bütün $\lambda_i = 0$ sonucunu veriyorsa afin bağımsızdır ve $P_0$ seçiminin önemi yoktur. @thm:afg-barycentric-unique içinde olduğu gibi, $n$ boyutlu bir uzayın afin tabanı $n + 1$ noktadan oluşur.

## İki alt uzayın birleşimi

İki afin alt uzayın $S \vee T$ birleşimi $\operatorname{aff}(S \cup T)$ kümesidir. İki alt uzayın $W + U$ toplamını kullanırız. A1'den $\dim(W + U) = \dim W + \dim U - \dim(W \cap U)$ eşitliği bilinir.

::: theorem thm:afg-join-dimension (Birleşimin boyutu)
$S = P + W$ ve $T = Q + U$ afin alt uzaylar olsun. O zaman
$$ \dim (S \vee T) = \begin{cases} \dim(W + U) & \text{eğer } S \cap T \ne \emptyset , \\ \dim(W + U) + 1 & \text{eğer } S \cap T = \emptyset . \end{cases} $$
:::

::: proof
Önce, $S$ ile $T$ ancak ve ancak $Q - P \in W + U$ ise kesişir. $X$ ikisinde de ise $Q - P = (X - P) - (X - Q)$ vektörü $W + U$ içindedir. $w \in W$ ve $u \in U$ için $Q - P = w - u$ ise $P + w = Q + u$ noktası ikisinde de bulunur.

$D = W + U + F (Q - P)$ olsun. $S \vee T = P + D$ olduğunu gösterelim. $P + D$ kümesi bir afin alt uzaydır. $S = P + W$ kümesini içerir ve $Q + u = P + (Q - P) + u$ olduğundan $T$'yi de içerir. Tersine, $S$ ve $T$'yi içeren bir afin alt uzay $P + D'$ biçimindedir. Yönü olan $D'$, $W$'yi, $Q - P$ vektörünü ve her $u \in U$ için $(Q + u) - P$ vektörünü içerir. Bu yüzden $U$'yu içerir ve $D'$, $D$'yi içerir.

Böylece $\dim(S \vee T) = \dim D$ olur. Bu değer, $Q - P \in W + U$ ise $\dim (W + U)$, değilse $\dim(W + U) + 1$ olur.
:::

::: lean thm:afg-join-dimension
:::

::: corollary cor:afg-lines-planes (Doğrular ve düzlemler) {lean="none: this library has not stated it yet"}
1. Bir afin düzlemdeki iki doğru eşittir, paraleldir ya da tek bir noktada kesişir.
2. Boyutu $3$ olan bir afin uzaydaki iki düzlem eşittir, paraleldir ya da bir doğruda kesişir.
3. Boyutu $3$ olan bir afin uzayda, kesişmeyen ve paralel olmayan iki doğru bütün uzayı gerer.
:::

::: proof
(1) $\ell$ ve $m$ doğrularının yönleri $W$ ve $U$ olsun ve doğrular ayrık olsun. O zaman $\dim(W + U) + 1 \le 2$ olur, yani $W + U$ bir boyutludur ve $W = U$ çıkar. (2) Ayrık düzlemler için aynı sayım $W = U$ verir. Kesişiyor ve farklıysa $\dim(W \cap U) = 2 + 2 - 3 = 1$ olur. (3) Burada $\dim(W + U) = 2$ olduğundan birleşimin boyutu $3$'tür.
:::

Madde 3'teki doğrular, @fig:afg-parallel içindeki $\ell$ ve $n$ gibi, [aykırı doğrular]{.idx}dır.

::: check chk:afg-subspaces
1. $\mathbb{R}^3$ içinde $x + y + z = 1$ denkleminin çözüm kümesinin yönünü ve boyutunu bulun.
2. $\mathbb{R}^3$ içindeki $(1, 0, 0)$, $(0, 1, 0)$, $(0, 0, 1)$ ve $(1, 1, -1)$ noktaları afin bağımsız mıdır?
3. $\mathbb{R}^3$ içinde, $(0, 0, 0)$ noktasından geçen ve yönü $(1, 0, 0)$ olan $\ell$ doğrusu ile $(0, 1, 1)$ noktasından geçen ve yönü $(0, 1, 0)$ olan $m$ doğrusu veriliyor. Kesişirler mi? $\ell \vee m$'nin boyutu kaçtır?
:::
