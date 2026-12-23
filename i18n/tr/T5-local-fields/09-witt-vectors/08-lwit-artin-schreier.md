---
title: "Derecesi p^n olan devirli genişlemeler"
source: content/T5-local-fields/09-witt-vectors/08-lwit-artin-schreier.md
source_hash: "5a91946a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $K$, karakteristiği $p$ olan herhangi bir cisimdir ve $K_s$, $K$'nin bir cebirsel kapanışının ayrılabilir elemanlarının cismidir. $K$'nin derecesi $p$ olan bir devirli genişlemesini, $x^p - x - a$'nın bir kökü üretir (@prop:kumm-artin-schreier). Derece $p^2$ için durum nedir? Kummer teorisi hiçbir cevap vermez, çünkü $p$ karakteristiğinde $x^{p^n} - 1$'in biricik kökü $1$'dir. Witt, $x$ ve $a$ elemanlarının yerine Witt vektörleri koydu ve denklemi korudu.

$pA = 0$ olan bir $A$ halkası için $F$ dönüşümü bileşenlerin $p$-inci kuvvetini alır, dolayısıyla $W_n(A)$ üzerinde de tanımlıdır. Şöyle olsun:
$$ \wp: W_n(A) \to W_n(A) , \qquad \wp(y) = F(y) - y . $$ {#eq:lwit-wp}
Bu, toplamsal grupların bir homomorfizmasıdır. $n = 1$ için $y \mapsto y^p - y$'dir. $K_s$'nin bir $\sigma$ cisim otomorfizması $W_n(K_s)$ üzerinde bileşenler üzerinden, $W_n(\sigma)$ halka otomorfizması olarak etki eder ve $F$, $V$ ve $\wp$ ile değişmelidir. @cor:lwit-unramified sonucundaki gibi $W_n(\mathbb{F}_p) = \mathbb{Z}/p^n$ yazıyoruz ve bu, $W_n(K)$'nin bir alt halkasıdır.

## Hilbert 90 teoreminin toplamsal biçimi

::: lemma lem:lwit-hilbert90 (Witt vektörleri için Hilbert 90) {lean="none: Mathlib has Hilbert 90 for the multiplicative group, but not for Witt vectors"}
$L/K$, karakteristiği $p$ olan cisimlerin bir Galois genişlemesi, grubu da mertebesi $m$ ve üreteci $\sigma$ olan devirli bir grup olsun. $y \in W_n(L)$ için $\operatorname{Tr}(y) = \sum_{j = 0}^{m - 1} \sigma^j(y)$ olsun.

1. $\operatorname{Tr}$, $W_n(L)$'yi $W_n(K)$'nin üzerine götürür.
2. $\operatorname{Tr}(y) = 0$ ise, bir $z \in W_n(L)$ için $y = \sigma(z) - z$'dir.
:::

::: proof
*Madde 1.* $\operatorname{Tr}(y)$, $\sigma$ altında sabittir, dolayısıyla bileşenleri $K$'dedir. $n$ üzerinde tümevarım kullanıyoruz. $n = 1$ için dönüşüm $K$-doğrusaldır ve @thm:ftgt-dedekind gereğince sıfır değildir, dolayısıyla $K$'nin üzerinedir. $n \geq 2$ ve $u \in W_n(K)$ olsun. $\operatorname{Tr}(b) = u_0$ olan bir $b \in L$ seçin. $u - \operatorname{Tr}([b])$'nin ilk bileşeni $0$'dır, dolayısıyla bu vektör, $u' \in W_{n - 1}(K)$ ile $V(u')$'dür. Tümevarımla $u' = \operatorname{Tr}(y')$ ve $u = \operatorname{Tr}([b] + V(y'))$'dür.

*Madde 2.* 1. madde gereğince $\operatorname{Tr}(c) = 1$ olan bir $c \in W_n(L)$ vardır. $1 \leq j \leq m$ için $s_j = y + \sigma(y) + \dots + \sigma^{j - 1}(y)$ olsun. O zaman $s_1 = y$, $s_m = 0$ ve $j < m$ için $\sigma(s_j) = s_{j + 1} - y$'dir. $z' = \sum_{j = 1}^{m - 1} s_j\,\sigma^j(c)$ koyun. Şunu elde ederiz:
$$ \sigma(z') = \sum_{j = 2}^{m} (s_j - y)\,\sigma^j(c) = \sum_{j = 1}^{m} (s_j - y)\,\sigma^j(c) = z' - y\operatorname{Tr}(c) = z' - y . $$
Demek ki $z = -z'$ istenen özelliği taşır.
:::

## Teorem

::: theorem thm:lwit-artin-schreier (Derecesi $p^n$ olan devirli genişlemeler) {lean="none: Mathlib has no Artin-Schreier-Witt theory"}
$K$, karakteristiği $p$ olan bir cisim, $n \geq 1$ ve $a \in W_n(K)$ olsun.

1. $\wp(y) = a$ denkleminin bir $y \in W_n(K_s)$ çözümü vardır. Bütün çözümler, $u \in \mathbb{Z}/p^n$ ile $y + u$'dur. $K(y) = K(y_0, \dots, y_{n - 1})$ cismi $K$ üzerinde Galois'dır ve $y$'nin seçimine bağlı değildir. $\sigma \mapsto \sigma(y) - y$ dönüşümü, birebir bir $\operatorname{Gal}(K(y)/K) \to \mathbb{Z}/p^n$ homomorfizmasıdır. Demek ki $K(y)/K$ devirlidir ve derecesi $p^n$'yi böler.
2. Derece ancak ve ancak $a_0 \notin \wp(K)$ ise $p^n$'dir.
3. $K$'nin $K_s$ içindeki, derecesi $p^n$'yi bölen her devirli genişlemesi, bir $a$ için $K(y)$'dir.
4. $a, a' \in W_n(K)$, ikisinin de derecesi $p^n$ olan $K(y)$, $K(y')$ genişlemelerini versin. O zaman $K(y) = K(y')$ eşitliği ancak ve ancak $\mathbb{Z}/p^n$'nin bir $u$ birimi ve bir $b \in W_n(K)$ ile $a' = ua + \wp(b)$ ise geçerlidir.
:::

::: proof
*Madde 1.* Denklem $F(y) = y + a$'dır. @ex:lwit-s-one gereğince indisi $i$ olan bileşen şudur:
$$ y_i^p = y_i + a_i + Q_i(y_0, \dots, y_{i - 1}, a_0, \dots, a_{i - 1}) . $$
Bu denklemleri $y_0, y_1, \ldots$ için bu sırayla çözüyoruz. Her $x^p - x - c$ polinomunun türevi $-1$'dir, dolayısıyla kökleri $K_s$'dedir. $\wp(y) = \wp(y')$ ise $u = y' - y$, $F(u) = u$'yu sağlar, dolayısıyla $u_i^p = u_i$ ve $u \in W_n(\mathbb{F}_p)$'dir. Bu, bütün çözümleri verir. Bileşenleri $K(y)$'dedir, dolayısıyla $K(y)$ seçime bağlı değildir. $K_s$'nin $K$ üzerindeki bir $\sigma$ otomorfizması için $\sigma(y)$ de bir çözümdür ve $\sigma(K(y)) = K(y)$'dir. Demek ki $K(y)/K$ Galois'dır. $\sigma(y) = y + u_\sigma$ olsun. $\sigma$, $\mathbb{Z}/p^n$'yi sabit bıraktığından $\sigma\tau(y) = y + u_\sigma + u_\tau$'dur. $u_\sigma = 0$ ise $\sigma$ bütün $y_i$'leri sabit bırakır, dolayısıyla $\sigma \mapsto u_\sigma$ dönüşümü birebirdir.

*Madde 2.* Galois grubunun görüntüsü $\mathbb{Z}/p^n$'nin bir alt grubudur. Bu alt grup ancak ve ancak $u_0 = 0$ olan $u$'ların kümesi olan $p\mathbb{Z}/p^n$'nin içindeyse bütün grup değildir. $\sigma(y) - y$'nin ilk bileşeni $\sigma(y_0) - y_0$'dır. Demek ki derece ancak ve ancak $y_0 \in K$ ise $p^n$'den küçüktür. $y_0^p - y_0 = a_0$ olduğundan ve $x^p - x - a_0$'ın bütün kökleri $c \in \mathbb{F}_p$ ile $y_0 + c$ olduğundan bu, $a_0 \in \wp(K)$ demektir.

*Madde 3.* $r \leq n$ olmak üzere $L/K$, derecesi $p^r$ ve üreteci $\sigma$ olan devirli bir genişleme olsun. $c = p^{n - r} \in \mathbb{Z}/p^n$ olsun. O zaman $\operatorname{Tr}(c) = p^rc = 0$'dır. @lem:lwit-hilbert90 gereğince $\sigma(y) = y + c$ olan bir $y \in W_n(L)$ vardır. $a = \wp(y)$ olsun. O zaman $\sigma(a) = a + \wp(c) = a$'dır, dolayısıyla $a \in W_n(K)$'dir. $0 < j < p^r$ için $\sigma^j(y) - y = jc \neq 0$'dır. Demek ki $\operatorname{Gal}(L/K)$'nin yalnızca birim elemanı $K(y)$'yi sabit bırakır ve @thm:ftgt-fundamental gereğince $K(y) = L$'dir.

*Madde 4.* $u \in \mathbb{Z}/p^n$ için $F(u) = u$ ve $\wp(uy) = u\wp(y)$'dir. $a' = ua + \wp(b)$ ise $uy + b$, $a'$ için bir çözümdür, dolayısıyla $K(y') \subseteq K(y)$'dir. İki derece de $p^n$'dir ve cisimler aynıdır. Tersine, $L = K(y) = K(y')$ olsun. $\sigma \mapsto \sigma(y) - y$ ve $\sigma \mapsto \sigma(y') - y'$ dönüşümleri $\operatorname{Gal}(L/K) \to \mathbb{Z}/p^n$ izomorfizmalarıdır. Demek ki ikincisi, bir $u$ birimi için birincinin $u$ katıdır. Buradan $b = y' - uy$'nin grup altında sabit olduğu, $b \in W_n(K)$ olduğu ve $a' = \wp(uy + b) = ua + \wp(b)$ olduğu çıkar.
:::

::: example ex:lwit-degree-four (Derecesi 4 olan bir devirli genişleme)
$K = \mathbb{F}_2((t))$ ve $a = (t^{-1}, 0) \in W_2(K)$ olsun. $S_1 = X_1 + Y_1 - X_0Y_0$ ile $F(y) = y + a$ denklemi şudur:
$$ y_0^2 + y_0 = t^{-1} , \qquad y_1^2 + y_1 = t^{-1}y_0 . $$ {#eq:lwit-degree-four}
$t^{-1}$, $\wp(K)$'de midir? $c \in K$'nin bir kutbu varsa $v(c^2 - c) = 2v(c)$ çift sayıdır. Yoksa $v(c^2 - c) \geq 0$'dır. Demek ki $t^{-1} \notin \wp(K)$'dir ve $L = K(y_0, y_1)$ devirlidir ve derecesi $4$'tür.

$\sigma(y) = y + 1$ olan $\sigma$ üreteci $y + (1, 0) = (y_0 + 1, \, y_1 + y_0)$ ile verilir. Demek ki şunlar geçerlidir:
$$ \sigma(y_0) = y_0 + 1 , \quad \sigma(y_1) = y_1 + y_0 , \qquad \sigma^2(y_0) = y_0 , \quad \sigma^2(y_1) = y_1 + 1 . $$
$K$'nin değerlemesini $L$'ye genişletin. O zaman $v(y_0) = -\frac12$'dir ve $2v(y_1) = -1 - \frac12$, $v(y_1) = -\frac34$ verir. Demek ki $L/K$ tam dallanır ve $ty_1$, değerlemesi $\frac14$ olan bir yerel üreteçtir. @fig:lwit-tower kuleyi gösterir.
:::

::: figure fig:lwit-tower {fig=t5-lwit-tower width=0.9}
@ex:lwit-degree-four örneğindeki, $K = \mathbb{F}_2((t))$'nin derecesi $4$ olan devirli genişlemesi. Solda: denklemleriyle iki adım. Sağda: $\sigma$'nın üreteçler üzerindeki etkisi ve üreteçlerin değerlemeleri. Alt adım, $t^{-1}$ için Artin-Schreier genişlemesidir. Üst adımda sağ taraftaki $t^{-1}y_0$, $S_1$ polinomundan gelir.
:::

$K(y_0)$'ın keyfî bir kuadratik genişlemesi genel olarak $K$ üzerinde Galois bile değildir. $S_1$ polinomu, üst adımın denklemlerinden bütün genişlemeyi devirli yapanları seçer.

::: check chk:lwit-artin-schreier
1. $K = \mathbb{F}_p$ olsun. Hangi $a \in W_n(\mathbb{F}_p)$ için $K(y)$'nin derecesi $p^n$'dir ve bu hangi cisimdir?
2. $K = \mathbb{F}_2((t))$ ve $a = (0, t^{-1})$ olsun. $K(y)$'yi ve derecesini bulun.
3. @ex:lwit-degree-four örneğinde $K$ ile $L$ arasında hangi cisimler vardır?
:::
