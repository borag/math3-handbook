---
title: Limit olarak uçlar ve kouçlar
source: content/F14-monoidal-categories/08-coends-day-convolution/02-cody-ends.md
source_hash: "1c0c5f8b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kutu üzerindeki integraller her seferinde bir değişkene göre hesaplanabilir. Uçların ve kouçların böyle bir kuralı var mıdır?

## Tanımlar ve varlık

$T \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$ bir funktör olsun. @def:kan-coend gereğince $e$'den $T$'ye bir kama, şu koşulu sağlayan bir $w_c \colon e \to T(c, c)$ ailesidir:
$$ T(c, f) \circ w_c = T(f, c') \circ w_{c'} \colon e \to T(c, c') \qquad \text{şunların her biri için: } f \colon c \to c' . $$ {#eq:cody-wedge}
$\int_c T(c, c)$ ucu evrensel kamadır: her kama onun üzerinden tam olarak bir yolla çarpanlara ayrılır (@fig:cody-wedge). $\int^c T(c, c)$ [[coend|koucu]] evrensel kokamadır. $T$'nin bir koucu, $T^{\mathrm{op}}$'un, değerleri $\mathcal{E}^{\mathrm{op}}$ içinde olan bir ucudur, dolayısıyla uçlar hakkındaki her ifadenin kouçlar için bir duali vardır.

::: figure fig:cody-wedge {fig=f14-cody-wedge width=0.8}
Bir $T$ funktörünün evrensel kaması. İçteki kare, uç için @eq:cody-wedge koşuludur. İkinci bir $v$ kaması için tam olarak bir $u$ kesikli oku, üçgenleri bütün $c$ nesneleri için değişmeli yapar.
:::

::: proposition prop:cody-existence (Eşitleyici olarak uçlar)
$\mathcal{C}$ küçük olsun ve $\mathcal{E}$'nin çarpımları ve eşitleyicileri olsun. O zaman her $T \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$ funktörünün bir ucu vardır; bu uç, şu iki morfizmanın eşitleyicisidir:
$$ \prod_{c} T(c, c) \rightrightarrows \prod_{f \colon c \to c'} T(c, c') . $$ {#eq:cody-equalizer}
Çarpımları ve eşitleyicileri koruyan bir funktör uçları korur. Dual olarak, $\mathcal{E}$'nin koçarpımları ve koeşitleyicileri varsa kouçlar vardır ve kolimitleri koruyan bir funktör kouçları korur.
:::

::: proof
İki morfizmanın $f$'deki bileşenleri $T(c, f) \circ \operatorname{pr}_c$ ve $T(f, c') \circ \operatorname{pr}_{c'}$'dür. $e$'den bir $(w_c)$ ailesi bunları ancak ve ancak @eq:cody-wedge geçerli ise eşitler. Demek ki evrensel bir kama bir eşitleyiciyle aynı şeydir (@def:lim-equalizer) ve çarpımları ve eşitleyiciyi koruyan bir funktör onu korur.
:::

Kümeler için $S \times -$ gibi bir sol eşlenik kolimitleri korur (@prop:adj-exponential, @thm:adj-preserves-limits). Demek ki
$$ S \times \int^c T(c, c) \cong \int^c S \times T(c, c) . $$ {#eq:cody-product-rule}

## Bir uca giden ve bir kouçtan çıkan morfizmalar

::: proposition prop:cody-hom (Hom ve uçlar)
$\mathcal{E}$ yerel olarak küçük, $T \colon \mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{E}$ bir funktör, $X$ de $\mathcal{E}$'nin bir nesnesi olsun. $T$'nin ucu ya da koucu varsa, sırasıyla
$$ \mathcal{E} \Bigl( X, \int_c T(c, c) \Bigr) \cong \int_c \mathcal{E}(X, T(c, c)) , \qquad \mathcal{E} \Bigl( \int^c T(c, c), X \Bigr) \cong \int_c \mathcal{E}(T(c, c), X) , $$ {#eq:cody-hom}
olur ve her iki birebir örten fonksiyon $X$'e göre doğaldır.
:::

::: proof
$(c', c) \mapsto \mathcal{E}(X, T(c', c))$'nin $\mathsf{Set}$ içindeki ucu, @eq:cody-wedge koşulunu sağlayan $(w_c)$ ailelerinin kümesidir, dolayısıyla $X$'ten $T$'ye kamaların kümesidir. Evrensel özellik gereğince $u \mapsto (w_c \circ u)_c$, $\mathcal{E}(X, \int_c T(c, c))$'den bu kümeye birebir örten bir fonksiyondur. Demek ki $\mathcal{C}$ büyük olduğunda da aileler bir küme oluşturur. Bu fonksiyon $X$'e göre doğaldır. İkinci ifade, $\mathcal{E}^{\mathrm{op}}$ için birincisidir. Onun ucundaki funktör $(c', c) \mapsto \mathcal{E}(T(c, c'), X)$'tir.
:::

## Parametreler ve Fubini teoremi

::: theorem thm:cody-fubini (Parametreler ve Fubini)
1. $T \colon \mathcal{A}^{\mathrm{op}} \times \mathcal{A} \times \mathcal{D} \to \mathcal{E}$ bir funktör olsun ve bütün $S(d) = \int_a T(a, a, d)$ uçlarının, $w^d$ kamalarıyla, var olduğunu varsayın. O zaman $S$'yi, her $w_a^d \colon S(d) \to T(a, a, d)$ $d$'ye göre doğal olacak şekilde bir $\mathcal{D} \to \mathcal{E}$ funktörü yapmanın tam olarak bir yolu vardır.
2. $T \colon \mathcal{A}^{\mathrm{op}} \times \mathcal{A} \times \mathcal{B}^{\mathrm{op}} \times \mathcal{B} \to \mathcal{E}$ bir funktör olsun ve bütün $b'$ ve $b$ için $S(b', b) = \int_a T(a, a, b', b)$'nin var olduğunu varsayın. O zaman
$$ \int_{(a, b)} T(a, a, b, b) \cong \int_b \int_a T(a, a, b, b) . $$ {#eq:cody-fubini}
olur. Burada soldaki uç $\mathcal{A} \times \mathcal{B}$ üzerindendir. Bir taraf ancak ve ancak öbür taraf varsa vardır.
3. Ayrıca bütün $a'$ ve $a$ için $\int_b T(a', a, b, b)$ varsa
$$ \int_a \int_b T(a, a, b, b) \cong \int_b \int_a T(a, a, b, b) , $$ {#eq:cody-interchange}
olur ve yine bir taraf ancak ve ancak öbürü varsa vardır.

Dual ifadeler kouçlar için geçerlidir.
:::

::: proof
*Madde 1.* $k \colon d \to d'$ olsun. $T(a, a, k) \circ w_a^d$ ailesi $S(d)$'den $T(-, -, d')$'ye bir kamadır, çünkü $T(a, f, d') \circ T(a, a, k) = T(a, a', k) \circ T(a, f, d)$ olur ve birinci değişken için de aynısı geçerlidir. Demek ki şu eşitliği sağlayan tam olarak bir $S(k)$ vardır:
$$ w_a^{d'} \circ S(k) = T(a, a, k) \circ w_a^d \qquad \text{şunların hepsi için: } a . $$ {#eq:cody-parameter}
Bu, $w_a$'nın doğallığıdır. $S(d)$'nin birim morfizması $k = 1_d$ için eşitliği, $S(k') \circ S(k)$ ise $k' \circ k$ için olanı sağlar. Demek ki teklik, $S$'nin bir funktör olduğunu gösterir.

*Madde 2.* Madde 1 gereğince $S$, $\mathcal{B}^{\mathrm{op}} \times \mathcal{B}$ üzerinde bir funktördür. Kamaları için $w_a^{b', b} \colon S(b', b) \to T(a, a, b', b)$ yazarız. Her $e$ nesnesi için
$$ v_{a, b} = w_a^{b, b} \circ u_b $$ {#eq:cody-fubini-rule}
kuralının, $\mathcal{B}$ üzerindeki $u_b \colon e \to S(b, b)$ kamalarından $\mathcal{A} \times \mathcal{B}$ üzerindeki $v_{a, b} \colon e \to T(a, a, b, b)$ kamalarına birebir örten bir fonksiyon olduğunu gösteririz. Kural, bir $e' \to e$ morfizmasıyla bileşke almakla değişmelidir, dolayısıyla evrensel kamaları evrensel kamalara gönderir.

$v$, $\mathcal{A} \times \mathcal{B}$ üzerinde bir kama olsun. Sabit bir $b$ için $(f, 1_b)$ morfizmaları $(v_{a, b})_a$'nın $\mathcal{A}$ üzerinde bir kama olduğunu gösterir. Demek ki @eq:cody-fubini-rule kuralını sağlayan tam olarak bir $u_b$ vardır. $u$'nun $\mathcal{B}$ üzerinde bir kama olduğunu gösteririz. $g \colon b \to b'$ için @eq:cody-parameter gereğince
$$ w_a^{b, b'} \circ S(b, g) \circ u_b = T(a, a, b, g) \circ w_a^{b, b} \circ u_b = T(a, a, b, g) \circ v_{a, b} , $$
olur ve aynı biçimde $w_a^{b, b'} \circ S(g, b') \circ u_{b'} = T(a, a, g, b') \circ v_{a, b'}$ olur. $v$'nin $(1_a, g)$ için kama koşulu gereğince iki sağ taraf eşittir. $S(b, b')$ ucuna giden bir morfizma, bütün $w_a^{b, b'}$ ile bileşkeleriyle belirlenir. Demek ki $S(b, g) \circ u_b = S(g, b') \circ u_{b'}$ olur.

Tersine, $u$, $\mathcal{B}$ üzerinde bir kama olsun ve $v$'yi @eq:cody-fubini-rule ile tanımlayın. Sağdan sola okunan aynı hesap, $v$'nin $(1_a, g)$ için kama koşulunu verir. $(f, 1_b)$ için koşul geçerlidir, çünkü $w^{b, b}$ bir kamadır. $f \colon a \to a'$ ve $g \colon b \to b'$ için ikisini birleştiririz:
$$ \begin{aligned} T(a, f, b, g) \circ v_{a, b} &= T(a, f, b, b') \circ T(a, a, b, g) \circ v_{a, b} = T(a, f, b, b') \circ T(a, a, g, b') \circ v_{a, b'} \\ &= T(a, a', g, b') \circ T(a, f, b', b') \circ v_{a, b'} = T(a, a', g, b') \circ T(f, a', b', b') \circ v_{a', b'} . \end{aligned} $$
Son terim $T(f, a', g, b') \circ v_{a', b'}$'dür. Demek ki $v$, $\mathcal{A} \times \mathcal{B}$ üzerinde bir kamadır.

*Madde 3.* $T$ için ve değişkenlerinin yeri değiştirilmiş $T$ için madde 2 gereğince her iki taraf $\int_{(a, b)} T(a, a, b, b)$'dir.
:::

$\mathcal{A}$ ve $\mathcal{B}$ kategorileri burada büyük olabilir.

::: check chk:cody-ends
1. $\mathcal{C}$'nin yalnızca birim morfizmaları olsun. $\int_c T(c, c)$ ve $\int^c T(c, c)$ nedir?
2. $\mathcal{C} = \mathsf{B}G$ ve $\mathcal{E} = \mathsf{Set}$ için @eq:cody-equalizer gösterimini yazın ve ucu bir küme olarak betimleyin.
3. @thm:cody-fubini içindeki madde 2'nin ispatı, $S(b, b')$'nün $b \neq b'$ için de bir uç olmasını nerede kullanır?
:::
