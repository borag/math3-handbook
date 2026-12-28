---
title: Simetrik kategoriler
source: content/F14-monoidal-categories/05-braided-categories/06-brcr-symmetric.md
source_hash: "ae37eeac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir simetrik monoidal kategoride “değişmeli” sözcüğünün bir anlamı vardır: iki çarpanı yer değiştirirse bir çarpım değişmez. Ama yer değiştirme bir işaret içerebilir. O zaman değişmeli cebirler nasıl görünür?

## Süper vektör uzayları

::: definition def:brcr-super (Süper vektör uzayı)
$K$ bir cisim olsun. Bir **süper vektör uzayı** (super vector space), $\sigma(v \otimes w) = (-1)^{\lvert v \rvert \lvert w \rvert} \, w \otimes v$ işaret kuralının simetrisiyle $\mathsf{Vect}_K(\mathbb{Z}/2)$'nin bir nesnesi olarak görülen, $\mathbb{Z}/2$-dereceli bir $V = V_0 \oplus V_1$ vektör uzayıdır. Bu simetrik monoidal kategori için $\mathsf{sVect}_K$ yazarız.
:::

## Değişmeli monoidler

::: definition def:brcr-commutative-monoid (Değişmeli monoid nesnesi)
$\mathcal{C}$ bir simetrik monoidal kategori olsun. Bir **değişmeli monoid nesnesi** (commutative monoid object), $\mathcal{C}$'nin, $\mu \circ \sigma_{M, M} = \mu$ olan bir $(M, \mu, \eta)$ [[monoid-object|monoid nesnesidir]]. Değişmeli monoidlerin bir morfizması, monoidlerin bir morfizmasıdır.
:::

$\mathsf{Vect}_K$ içinde bu, bir değişmeli cebirdir. $\mathsf{sVect}_K$ içinde ise şu eşitliği sağlayan $\mathbb{Z}/2$-dereceli bir $A$ cebiridir:
$$ v w = (-1)^{\lvert v \rvert \lvert w \rvert} \, w v . $$ {#eq:brcr-super-commutative}
Demek ki paritesi çift olan elemanlar bütün elemanlarla değişmelidir, paritesi tek olan iki eleman ise yer değiştirdiğinde işaret değiştirir.

Alışılmış değişmeli cebirler için $A \otimes B$ koçarpımdır. Resimlerle verilen ispat her simetrik kategoride işe yarar.

::: proposition prop:brcr-commutative-coproduct (Tensör çarpımı bir koçarpımdır)
$M$ ve $N$, bir $\mathcal{C}$ simetrik monoidal kategorisinde değişmeli monoidler olsun. O zaman $M \otimes N$,
$$ \mu = (\mu_M \otimes \mu_N) \circ (1_M \otimes \sigma_{N, M} \otimes 1_N) , \qquad \eta = \eta_M \otimes \eta_N $$ {#eq:brcr-tensor-monoid}
ile bir değişmeli monoiddir. $i = 1_M \otimes \eta_N \colon M \to M \otimes N$ ve $j = \eta_M \otimes 1_N \colon N \to M \otimes N$ morfizmalarıyla, değişmeli monoidler kategorisinde $M$ ile $N$'nin koçarpımıdır.
:::

::: proof
*Bir değişmeli monoid.* Bütün çarpımları sonda toplamak için $\sigma$'nın doğallığını kullanırız. O zaman $\mu \circ (\mu \otimes 1)$ ve $\mu \circ (1 \otimes \mu)$'nün her ikisi de bir $M \, N \, M \, N \, M \, N \to M \, M \, M \, N \, N \, N$ permütasyonu ve ardından $M$'nin üç çarpanının çarpımı ile $N$'nin üç çarpanının çarpımı olur. Her iki durumda da permütasyon $M$ çarpanlarının sırasını ve $N$ çarpanlarının sırasını korur. Demek ki @cor:brcr-symmetric-coherence gereğince ikisi eşittir. Birim için, doğallık ve @prop:brcr-unit gereğince $\sigma_{N, M} \circ (\eta_N \otimes 1_M) = 1_M \otimes \eta_N$ olur. Demek ki $\mu \circ (\eta \otimes 1) = \mu_M (\eta_M \otimes 1) \otimes \mu_N (\eta_N \otimes 1) = 1$ olur ve öbür taraf benzerdir. Değişmelilik için, $\mu$ ve $\mu \circ \sigma_{M \otimes N, M \otimes N}$'nin her ikisi de bir $M \, N \, M \, N \to M \, M \, N \, N$ permütasyonundan sonra $\mu_M \otimes \mu_N$'dir. Aralarındaki fark, iki $M$ çarpanının ve iki $N$ çarpanının yer değiştirmesidir; $\mu_M$ ve $\mu_N$ bunu görmez. Yalnızca bir örgüyle, birinci $M$ ile ikinci $N$'nin bir çift çaprazlaması kalırdı.

*$i$ ve $j$ dönüşümleri.* $\mu \circ (i \otimes i)$ içindeki $\eta_N$ birimlerinin çarpımı $\eta_N$'dir, dolayısıyla $\mu \circ (i \otimes i) = \mu_M \otimes \eta_N = i \circ \mu_M$ olur. Aynısı $j$ için de geçerlidir. Ayrıca şuna ihtiyacımız vardır:
$$ \mu \circ (i \otimes j) = (\mu_M \otimes \mu_N) \circ (1_M \otimes \eta_M \otimes \eta_N \otimes 1_N) = 1_{M \otimes N} . $$ {#eq:brcr-ij}

*Koçarpım.* $f \colon M \to P$ ve $g \colon N \to P$ değişmeli monoidlerin morfizmaları olsun. $h \colon M \otimes N \to P$, $h \circ i = f$ ve $h \circ j = g$ olan bir monoid morfizmasıysa, @eq:brcr-ij gereğince $h = h \circ \mu \circ (i \otimes j) = \mu_P \circ (h i \otimes h j) = \mu_P \circ (f \otimes g)$ olur. Demek ki en çok bir tane vardır. Tersine $h = \mu_P \circ (f \otimes g)$ olsun. O zaman $h \circ i = \mu_P \circ (f \otimes \eta_P) = f$ ve $h \circ j = g$, ayrıca $h \circ \eta = \eta_P$ olur. $\mu_4 \colon P^{\otimes 4} \to P$ dört çarpanın çarpımı olsun. $f$ ve $g$ morfizma olduğundan $h \circ \mu = \mu_4 \circ (f \otimes f \otimes g \otimes g) \circ (1 \otimes \sigma_{N, M} \otimes 1)$ olur ve bu, doğallık gereğince $\mu_4 \circ (1 \otimes \sigma_{P, P} \otimes 1) \circ (f \otimes g \otimes f \otimes g)$'dir. $P$'nin çarpımı değişmelidir, dolayısıyla $\sigma_{P, P}$ ortadan kalkar ve $\mu_4 \circ (f \otimes g \otimes f \otimes g) = \mu_P \circ (h \otimes h)$ elde ederiz.
:::

## Dış cebir

$S(V)$ simetrik cebiri, bir $V$ vektör uzayı üzerindeki serbest değişmeli cebirdir. $V$'nin elemanlarının paritesi tek ise serbest olan hangisidir?

::: proposition prop:brcr-exterior (Paritesi tek olan elemanlar üzerinde serbest)
$V$, $K$ üzerinde bir vektör uzayı olsun, $K$'nin karakteristiği 2'den farklı olsun ve $\Lambda^k(V)$'ye 2 modülüne göre $k$ derecesini verin. $\Lambda(V)$ [[exterior-algebra|dış cebiri]] $\mathsf{sVect}_K$ içinde bir değişmeli monoiddir. $\mathsf{sVect}_K$ içindeki her $A$ değişmeli monoidi ve her $f \colon V \to A_1$ doğrusal dönüşümü için, $v \in V$ olduğunda $F(v) = f(v)$ olan tam olarak bir $F \colon \Lambda(V) \to A$ monoid morfizması vardır.
:::

::: proof
$k$ vektörün bir çarpımı ile $l$ vektörün bir çarpımının yerini değiştirmek için $l$ vektörün her birini öbür $k$ vektörün ötesine taşırız. @eq:talg-anticommute gereğince bu $(-1)^{kl}$ işaretini verir, dolayısıyla @eq:brcr-super-commutative, $\Lambda(V)$ içinde geçerlidir.

$f \colon V \to A_1$ doğrusal olsun. @thm:talg-universal gereğince $f$'yi genişleten tam olarak bir $T(V) \to A$ cebir homomorfizması vardır. $v \in V$ için $f(v)$ elemanının paritesi tektir, dolayısıyla $f(v) f(v) = - f(v) f(v)$ ve $2 f(v)^2 = 0$ olur. $K$ içinde $2 \neq 0$ olduğundan $f(v)^2 = 0$ elde ederiz. Demek ki homomorfizma her $v \otimes v$'yi 0'a gönderir ve $\Lambda(V) = T(V) / J$ üzerinden çarpanlara ayrılır (@def:talg-exterior-algebra). $f(V) \subseteq A_1$ olduğundan ve $V$, $\Lambda(V)$'yi ürettiğinden dereceleri korur.
:::

Karakteristik 2'de işaret 1'dir ve $\mathsf{sVect}_K$'nin simetrisi takastır. O zaman $f(v)^2$'nin 0 olması gerekmez ve aynı özellik, 2 modülüne göre derecesiyle, $S(V)$ simetrik cebiri için geçerlidir (@def:talg-symmetric-algebra).

::: example ex:brcr-plane (Bir düzlemin dış cebiri)
$V$'nin tabanı $e, f$ olsun ve $K$ içinde $2 \neq 0$ olsun. O zaman $\Lambda(V)$'nin tabanı $1, e, f, ef$'dir; burada $e^2 = f^2 = 0$ ve $fe = -ef$'dir. Paritesi çift olan kısmın tabanı $1, ef$, paritesi tek olan kısmın tabanı $e, f$'dir.

Bir doğru için $\Lambda(Ke)$'nin tabanı $1, e$'dir. Serbest nesneler doğrudan toplamları koçarpımlara götürür, dolayısıyla @prop:brcr-commutative-coproduct gereğince $\Lambda(Ke \oplus Kf) \cong \Lambda(Ke) \otimes \Lambda(Kf)$ olur. @eq:brcr-tensor-monoid gereğince oradaki çarpım $(e \otimes 1)(1 \otimes f) = e \otimes f$ ve $(1 \otimes f)(e \otimes 1) = - \, e \otimes f$ eşitliklerini sağlar. İşaret simetriden gelir. Aynı şekilde $\Lambda(K^n)$, boyutu 2 olan $n$ cebirin bir çarpımıdır ve boyutu $2^n$'dir.
:::

::: check chk:brcr-symmetric
1. $K$ içinde $2 \neq 0$ olmak üzere $A$, $\mathsf{sVect}_K$ içinde bir değişmeli monoid olsun. Paritesi tek olan $x$ ve $y$ için $x y x = 0$ olduğunu gösterin.
2. $\mathcal{C}$'nin değişmeli monoidleri kategorisinde başlangıç nesnesi nedir?
3. @prop:brcr-commutative-coproduct ispatı $M$'nin değişmeli olmasını nerede kullanır?
:::
