---
title: Her seferinde bir koordinat
source: content/P8-high-dimensional-probability/05-entropy-method/01-lsi-opening.md
source_hash: "236a3752"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f$, $S_1 \times \cdots \times S_n$ çarpımı üzerinde ölçülebilir bir gerçek fonksiyon olsun. $X$'in $X_i$ dışındaki bütün koordinatlarını sabit tutalım. $f(X)$'in yalnızca $X_i$ üzerinden ortalaması ve varyansı $\mathbb{E}^{(i)} f(X)$ ve $\operatorname{Var}^{(i)} f(X)$ ile yazılır. Bunlar diğer koordinatların fonksiyonlarıdır. $X^{(i)}$, $X_i$'nin yerine bağımsız bir kopyası konmuş $X$ vektörü olsun.

@fig:lsi-opening içinde fonksiyon, $\{-1, 1\}^3$ küpü üzerindeki $\lvert \varepsilon_1 + \varepsilon_2 + \varepsilon_3 \rvert$ fonksiyonudur. Bir yöndeki ortalama, bir ayrıtın iki ucundaki değerlerin ortalamasıdır.

::: figure fig:lsi-opening {fig=p8-lsi-opening width=0.95 panels=2}
Küp üzerinde $\lvert \varepsilon_1 + \varepsilon_2 + \varepsilon_3 \rvert$ fonksiyonu. Sol: köşelerdeki değerleri. Sağ: bir koordinat üzerinden ortalamaları, her ayrıtın ortasında. Kalın ayrıtlarda iki değer farklıdır ve orada koordinat üzerinden varyans $1$'dir. İnce ayrıtlarda $0$'dır.
:::

::: theorem thm:lsi-efron-stein (Efron-Stein eşitsizliği) {lean="none: planned for two variables; the general form is not in Mathlib"}
$Z = f(X)$ karesi integrallenebilir olsun. O zaman
$$ \operatorname{Var} Z \le \sum_{i=1}^n \mathbb{E} \operatorname{Var}^{(i)} Z = \frac12 \sum_{i=1}^n \mathbb{E} \big( f(X) - f(X^{(i)}) \big)^2 . $$ {#eq:lsi-efron-stein}
$Z_i$, $j \ne i$ olmak üzere $X_j$ koordinatlarının karesi integrallenebilir bir fonksiyonu ise ayrıca
$$ \operatorname{Var} Z \le \sum_{i=1}^n \mathbb{E} ( Z - Z_i )^2 . $$ {#eq:lsi-leave-out}
:::

Bu **Efron-Stein eşitsizliği**nin (Efron-Stein inequality) ispatında koordinatlar birbiri ardına bilinir hâle gelir.

::: proof
$\mathbb{E}_k$, $X_1, \ldots, X_k$ sabit tutulurken $X_{k+1}, \ldots, X_n$ üzerinden ortalama olsun. Böylece $\mathbb{E}_n Z = Z$ ve $\mathbb{E}_0 Z = \mathbb{E}Z$ olur. $D_k = \mathbb{E}_k Z - \mathbb{E}_{k-1} Z$ diyelim. O zaman $Z - \mathbb{E}Z = D_1 + \cdots + D_n$ olur. $D_k$'nin $X_k$ üzerinden ortalaması $0$'dır ve $j < k$ ise $D_j$, $X_k$'yi içermez. Bu yüzden $j < k$ için $\mathbb{E} D_j D_k = 0$ ve $\operatorname{Var} Z = \sum \mathbb{E} D_k^2$ olur.

Fubini teoremi gereğince $\mathbb{E}_{k-1} Z = \mathbb{E}_k \mathbb{E}^{(k)} Z$ olur, bu yüzden $D_k = \mathbb{E}_k ( Z - \mathbb{E}^{(k)} Z )$. Bir ortalamanın karesi en çok karenin ortalaması kadardır. Dolayısıyla
$$ \mathbb{E} D_k^2 \le \mathbb{E} \big( Z - \mathbb{E}^{(k)} Z \big)^2 = \mathbb{E} \operatorname{Var}^{(k)} Z , $$
ve bu, @eq:lsi-efron-stein içindeki eşitsizliktir. Aynı dağılımlı bağımsız $U$ ve $U'$ için $\operatorname{Var} U = \frac12 \mathbb{E} (U - U')^2$ olur. Bunu sabit $X_j$, $j \ne i$ için kullanın. Son olarak her $z$ sayısı için $\operatorname{Var}^{(i)} Z \le \mathbb{E}^{(i)} (Z - z)^2$ olur. $z = Z_i$ alınırsa bu, @eq:lsi-leave-out eşitsizliğini verir.
:::

@fig:lsi-opening içinde varyans $\frac34$, toplam ise $\frac32$'tür. Bir $u_1(X_1) + \cdots + u_n(X_n)$ toplamı için iki taraf eşittir (@exr:lsi-sum).

::: example ex:lsi-eigenvalue (En büyük özdeğer)
$R$ rastgele bir simetrik matris olsun. $i \le j$ olan $r_{ij}$ elemanları bağımsızdır ve değerleri $[-K, K]$ içindedir. $Z = \lambda_1(R)$ en büyük özdeğer, yani $v^{\mathsf T} R v$'nin $v$ birim vektörleri üzerinden maksimumu olsun (@thm:spectral-real). $r_{ij}$'nin yerine bağımsız bir $r_{ij}'$ kopyasını koyun, yeni matrise $R'$ deyin ve $Z' = \lambda_1(R')$ olsun. $v$, $\lambda_1(R)$ için bir birim özvektör ise
$$ \lambda_1(R) - \lambda_1(R') \le v^{\mathsf T} (R - R') v = \begin{cases} 2 (r_{ij} - r_{ij}') v_i v_j & (i < j) , \\ (r_{ii} - r_{ii}') v_i^2 & (i = j) . \end{cases} $$
Simetri gereğince $\frac12 \mathbb{E} (Z - Z')^2 = \mathbb{E} \big( (Z - Z')^+ \big)^2$ olur; burada $a^+ = \max(a, 0)$. $\lvert r_{ij} - r_{ij}' \rvert \le 2K$ olduğundan, her $R$ için $\big( (Z - Z')^+ \big)^2$ sayılarının $i \le j$ üzerinden toplamı en çok şudur:
$$ \sum_{i < j} 16 K^2 v_i^2 v_j^2 + \sum_i 4K^2 v_i^4 \le 8K^2 \Big( \sum_i v_i^2 \Big)^2 = 8K^2 . $$
Ortalamaları alın. @eq:lsi-efron-stein gereğince her boyuttaki matrisler için $\operatorname{Var} \lambda_1(R) \le 8K^2$ olur.
:::

Şimdi birim karede $n$ bağımsız düzgün dağılımlı nokta alın. Artan zincir, bu noktaların öyle bir kümesidir ki kümenin herhangi iki noktasından birinin her iki koordinatı da daha büyüktür. $L_n$ bir artan zincirin en büyük eleman sayısı, $Z_i$ de $i$ noktası olmadan bu sayı olsun. O zaman $L_n - Z_i$ ya $0$ ya $1$'dir ve ancak $i$ noktası sabit tutulan bir en büyük zincirin içindeyse $1$ olabilir. Bu yüzden
$$ \sum_{i=1}^n (L_n - Z_i) \le L_n , \qquad \operatorname{Var} L_n \le \sum_{i=1}^n \mathbb{E} (L_n - Z_i)^2 \le \mathbb{E} L_n . $$ {#eq:lsi-chain}
$n = 10^4$ için $2000$ örneklemdeki ortalama $192$ idi. Demek ki standart sapma en çok yaklaşık $14$'tür ve örneklemlerde $4.0$ idi.

Varyans için bir sınır yalnızca $\mathbb{P}(\lvert Z - \mathbb{E}Z \rvert \ge t) \le t^{-2} \operatorname{Var} Z$ sonucunu verir. Üstel kuyruklar için $\mathbb{E} e^{\lambda Z}$ üzerinde bir sınıra ihtiyacımız var. Varyans gibi toplanan ve $\mathbb{E} e^{\lambda Z}$'yi denetleyen bir nicelik var mıdır?

::: check chk:lsi-opening
1. $X_1$, $X_2$ bağımsız rastgele işaretler ve $f(X) = X_1 X_2$ olsun. @eq:lsi-efron-stein ifadesinin her iki tarafını hesaplayın.
2. $L_n - Z_i = 0$ olduğu hâlde $i$ noktası neden bir en büyük zincirin içinde olabilir?
:::
