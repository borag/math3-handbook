---
title: Genelleştirilmiş özvektörler
source: content/A2-advanced-linear-algebra/06-jordan-form/01-jor-generalized.md
source_hash: "7f795666"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ kayma matrisinin tek bir özdeğeri vardır: $1$. Bu matrisin özvektörleri yalnızca $e_1$ doğrusunu doldurur. $e_2$ vektörü bir özvektör değildir, ama $(A - I) e_2 = e_1$ ve $(A - I)^2 e_2 = 0$ olur. $A - I$'nın bir kuvveti bu vektörü sıfırlar. Bu tür vektörler uzayı doldurur ve özvektörler yeterli sayıda olmadığında onların yerini alır. Bu bölümde $T$, $F$ cismi üzerinde $n \geq 1$ boyutlu bir $V$ uzayında bir operatördür ve $T - \lambda I$ yerine $T - \lambda$ yazarız.

::: definition def:jor-generalized-eigenvector (Genelleştirilmiş özvektör)
$\lambda$, $F$ içinde olsun. Bir $k \geq 1$ için $(T - \lambda)^k v = 0$ olan $v \neq 0$ vektörüne $T$'nin $\lambda$ için bir **genelleştirilmiş özvektör**ü (generalized eigenvector) denir.
:::

::: lean def:jor-generalized-eigenvector
:::

::: definition def:jor-generalized-eigenspace (Genelleştirilmiş özuzay)
$T$'nin $\lambda$ için **genelleştirilmiş özuzay**ı (generalized eigenspace) şudur:
$$ G_\lambda(T) = \{ v \in V : (T - \lambda)^k v = 0 \text{ şu sayılardan biri için: } k \geq 1 \}. $$
:::

::: lean def:jor-generalized-eigenspace
:::

Her özvektör, $k = 1$ ile bir genelleştirilmiş özvektördür. Yani $E_\lambda = \ker(T - \lambda)$ özuzayı $G_\lambda$ içinde yer alır. $G_\lambda$ kümesi bir alt uzaydır: $\ker (T - \lambda)^k$ çekirdeklerinin birleşimidir ve bu çekirdekler $k$ ile birlikte büyür. Sonraki lemma, bu çekirdeklerin büyümeyi bıraktığını, dolayısıyla $G_\lambda$'nın onlardan biri olduğunu gösterir.

::: lemma lem:jor-kernel-chain (Çekirdekler büyür ve durur)
$S$, $\dim V = n$ olan $V$ üzerinde bir operatör olsun. O zaman şu zincir vardır:
$$ \{0\} = \ker S^0 \subseteq \ker S^1 \subseteq \ker S^2 \subseteq \cdots. $$
Bir $k$ için $\ker S^k = \ker S^{k+1}$ ise her $j \geq 0$ için $\ker S^{k+j} = \ker S^k$ olur. Zincir bir $k \leq n$ adımında durur, yani $\ker S^n = \ker S^{n+1} = \cdots$.
:::

::: proof
$S^k v = 0$ ise $S^{k+1} v = S(S^k v) = 0$ olur. Demek ki çekirdekler büyür. $\ker S^k = \ker S^{k+1}$ olsun ve $S^{k+2} v = 0$ olsun. O zaman $S^{k+1}(Sv) = 0$ olur, yani $Sv$, $\ker S^{k+1} = \ker S^k$ içindedir. Böylece $S^{k+1} v = S^k(Sv) = 0$ ve $\ker S^{k+2} = \ker S^{k+1}$ olur. $j$ üzerinden tümevarım ikinci iddiayı verir. Zincir büyürken her adım boyuta en az $1$ ekler ve boyut en çok $n$'dir. Yani zincir en çok $n$ kez büyür ve $\ker S^n = \ker S^{n+1}$ olur.
:::

::: lean lem:jor-kernel-chain
:::

Böylece $n = \dim V$ olmak üzere $G_\lambda(T) = \ker (T - \lambda)^n$ olur. Hesap yaparken, art arda iki rank eşit olana kadar $r_k = \operatorname{rank}(A - \lambda I)^k$ ranklarını hesaplarız. O zaman $\dim \ker (A - \lambda I)^k = n - r_k$ olur.

::: example ex:jor-four (4'e 4 bir matrisin çekirdekleri)
Şunlar verilsin:
$$ A = \begin{bmatrix} 2 & -1 & 0 & 0 \\ -1 & 2 & 1 & 0 \\ 0 & -1 & 2 & 0 \\ -1 & -2 & 1 & 2 \end{bmatrix}, \qquad N = A - 2I = \begin{bmatrix} 0 & -1 & 0 & 0 \\ -1 & 0 & 1 & 0 \\ 0 & -1 & 0 & 0 \\ -1 & -2 & 1 & 0 \end{bmatrix}. $$
O zaman şunlar bulunur:
$$ N^2 = \begin{bmatrix} 1 & 0 & -1 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & -1 & 0 \\ 2 & 0 & -2 & 0 \end{bmatrix}, \qquad N^3 = 0. $$
Ranklar $r_0 = 4$, $r_1 = 2$, $r_2 = 1$ ve $r_3 = 0$'dır. Yani $N^k$ çekirdeklerinin boyutları $0, 2, 3, 4$'tür ve $G_2(A) = \mathbb{Q}^4$ olur. $E_2 = \ker N$ özuzayı, $(1, 0, 1, 0)$ ve $e_4$ tarafından gerilen düzlemdir. $e_1$ vektörü, $N e_1 \neq 0$, $N^2 e_1 = (1, 0, 1, 2) \neq 0$ ve $N^3 e_1 = 0$ olan bir genelleştirilmiş özvektördür. Karakteristik polinom $(x - 2)^4$, minimal polinom $(x - 2)^3$'tür. Bu matrisi bölüm boyunca kullanırız.
:::

@fig:jor-kernel-chain içindeki resim, çekirdeklerin boyutlarını $k$'ye göre çizer. Her eğri yükselir, sonra düz kalır. Adımlar küçülür; bu olguyu Kısım 6.3 ispatlar ve kullanır.

::: figure fig:jor-kernel-chain {fig=a2-jor-kernel-chain width=0.75}
$\ker (A - \lambda I)^k$ boyutunun $k$'ye göre grafiği. @ex:jor-four örneğindeki $4 \times 4$ matris ve $\lambda = 2$ için değerler $0, 2, 3, 4, 4$'tür. @ex:jor-three örneğindeki $3 \times 3$ matris ve $\lambda = 3$ için değerler $0, 1, 2, 2$'dir. Her eğri genelleştirilmiş özuzayın boyutunda durur ve adımları büyümez.
:::

::: proposition prop:jor-generalized-invariant (Genelleştirilmiş özuzay)
$\lambda$, $F$ içinde olsun ve $G = G_\lambda(T)$ olsun.

1. $G$, $T$ altında değişmezdir.
2. $G$ üzerinde $T - \lambda$ operatörü nilpotenttir.
3. $\mu \neq \lambda$ için $T - \mu$'nün $G$'ye kısıtlaması tersinirdir.
4. $G \neq \{0\}$ eşitsizliği ancak ve ancak $\lambda$, $T$'nin bir özdeğeri ise sağlanır.
:::

::: proof
1. $G = \ker (T - \lambda)^n$, $T$'nin bir polinomunun çekirdeğidir, bu yüzden değişmezdir (@cor:minp-kernel-invariant).
2. $(T - \lambda)^n$, $G$ üzerinde $0$'dır.
3. $v$, $G$ içinde ve $(T - \mu) v = 0$ olsun. O zaman $(T - \lambda) v = (\mu - \lambda) v$ olur, yani $0 = (T - \lambda)^n v = (\mu - \lambda)^n v$. $\mu \neq \lambda$ olduğundan $v = 0$ çıkar. Böylece $T - \mu$, sonlu boyutlu değişmez alt uzay $G$ üzerinde birebir olur ve bu yüzden $G$ üzerinde tersinirdir.
4. $\lambda$ bir özdeğerse özvektörleri $G$ içindedir. Tersine, $v \neq 0$ vektörü $G$ içinde olsun ve $k \geq 1$, $(T - \lambda)^k v = 0$ olan en küçük sayı olsun. O zaman $w = (T - \lambda)^{k-1} v \neq 0$ ve $(T - \lambda) w = 0$ olur, yani $w$ bir özvektördür.
:::

::: lean prop:jor-generalized-invariant
:::

Madde 3, $\lambda$ için bir genelleştirilmiş özvektörün başka hiçbir $\mu$ için genelleştirilmiş özvektör olmadığını söyler. Farklı özdeğerlerin genelleştirilmiş özuzayları yalnızca $0$'da kesişir.

::: example ex:jor-three (İki genelleştirilmiş özuzay)
Şunlar verilsin:
$$ B = \begin{bmatrix} 3 & 1 & 0 \\ 0 & 3 & 0 \\ 1 & 1 & 2 \end{bmatrix}, \qquad \chi_B = (x - 3)^2 (x - 2). $$
$\lambda = 3$ için şunlar bulunur:
$$ B - 3I = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 1 & 1 & -1 \end{bmatrix}, \qquad (B - 3I)^2 = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ -1 & 0 & 1 \end{bmatrix}. $$
$E_3$ özuzayı $(1, 0, 1)$ doğrusudur ve $G_3 = \ker (B - 3I)^2$, $(1, 0, 1)$ ve $e_2$ tarafından gerilen $z = x$ düzlemidir. $e_2$ vektörü bir genelleştirilmiş özvektördür: $(B - 3I) e_2 = (1, 0, 1)$. $\lambda = 2$ için $G_2 = E_2$, $e_3$ doğrusudur, çünkü $(B - 2I) e_3 = 0$ ve $2$'nin katlılığı $1$'dir. Düzlem ve doğru birlikte $\mathbb{R}^3$'ü gerer (sonraki kısımda @fig:jor-generalized-spaces içindeki resim).
:::

@ex:jor-three örneğindeki $E_3$ özuzayının boyutu $1$'dir; bu, $\chi_B$'nin $3$ kökünün katlılığı olan $2$'den küçüktür. $G_3$ genelleştirilmiş özuzayının boyutu $2$'dir. Sonraki kısım bunun her zaman olduğunu ispatlar: $G_\lambda$'nın boyutu, $\lambda$'nın cebirsel katlılığıdır.

::: check chk:jor-generalized
$\begin{bmatrix} 5 & 1 & 0 \\ 0 & 5 & 0 \\ 0 & 0 & 5 \end{bmatrix}$ matrisinin $\lambda = 5$ için özuzayını ve genelleştirilmiş özuzayını, ayrıca $A - 5I$'nın kuvvetlerinin $r_0, r_1, r_2$ ranklarını bulun.
:::
