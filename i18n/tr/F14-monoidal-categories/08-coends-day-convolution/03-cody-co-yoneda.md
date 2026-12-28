---
title: Ko-Yoneda lemması
source: content/F14-monoidal-categories/08-coends-day-convolution/03-cody-co-yoneda.md
source_hash: "d924810e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hangi funktörleri yapıştırmak kolaydır? @sec:cody-opening kısmında gördüğünüz gibi, $X \times_G G$'nin her sınıfı bir $(x, 1)$ ikilisi içerir. Hom-funktörlerinin her kategori üzerinde bu özelliği vardır.

## Bir ok

$\mathcal{C}$, iki nesnesi $0$ ve $1$ olan ve birim morfizmalar dışında bir tek $f \colon 0 \to 1$ morfizması olan kategori olsun. Bir $F \colon \mathcal{C} \to \mathsf{Set}$ funktörü, kümeler arasında bir dönüşümdür. $f p = f q = s$ ve $f r = t$ ile $F(0) = \{p, q, r\}$ ve $F(1) = \{s, t\}$ alın. $W = \mathcal{C}(-, 1)$ ön demetini $F$'ye yapıştırırız. Kümeleri $W(0) = \{f\}$ ve $W(1) = \{1\}$'dir, dolayısıyla beş ikili vardır: $(f, p)$, $(f, q)$, $(f, r)$, $(1, s)$ ve $(1, t)$. $f = 1 f$ olduğundan @eq:cody-functor-gluing kuralı $(f, x) = (1 f, x) \sim (1, f x)$ verir. Demek ki $(f, p) \sim (1, s)$, $(f, q) \sim (1, s)$ ve $(f, r) \sim (1, t)$ olur. İki sınıf kalır ve her biri birim morfizmalı tam olarak bir ikili içerir (@fig:cody-co-yoneda). Bölüm kümesi $F(1)$ kümesidir.

::: figure fig:cody-co-yoneda {fig=f14-cody-co-yoneda width=0.85}
Tek $f$ oklu bir kategori için $\mathcal{C}(x, 1) \times F(x)$'in koucu. Üst satırda $0$'daki, alt satırda $1$'deki ikililer vardır. Her ok, ikinci elemana $f$'yi uygular. Boyalı bir sınıfta birim morfizmalı tam olarak bir ikili vardır.
:::

## Lemma

Bir $S$ kümesi ve $\mathcal{E}$'nin bir $E$ nesnesi için $S \cdot E$, varsa, $E$'nin her $s \in S$ için bir tane olmak üzere kopyalarının koçarpımı olsun. Bir $S \cdot E \to Z$ morfizması, bir $v_s \colon E \to Z$ morfizmaları ailesidir, dolayısıyla
$$ \mathcal{E}(S \cdot E, Z) \cong \mathsf{Set}(S, \mathcal{E}(E, Z)) . $$ {#eq:cody-copower}
olur. $\mathcal{E} = \mathsf{Set}$ için $S \cdot E$, $S \times E$'dir.

::: theorem thm:cody-co-yoneda (Ko-Yoneda lemması)
$\mathcal{C}$ yerel olarak küçük bir kategori, $a$ da $\mathcal{C}$'nin bir nesnesi olsun.

1. $F \colon \mathcal{C} \to \mathsf{Set}$ bir funktör olsun. $\mathcal{C}(x, a) \times F(x) \to F(a)$, $(h, s) \mapsto h s$ dönüşümleri evrensel bir kokama oluşturur. Demek ki
$$ F(a) \cong \int^x \mathcal{C}(x, a) \times F(x) . $$ {#eq:cody-co-yoneda}
2. Daha genel olarak, $F \colon \mathcal{C} \to \mathcal{E}$, $\mathcal{C}(x, a) \cdot F(y)$ koçarpımları var olan bir funktör olsun. O zaman $F(a) \cong \int^x \mathcal{C}(x, a) \cdot F(x)$ olur; burada $h \colon x \to a$'nın bileşeni $F(h) \colon F(x) \to F(a)$'dır.
3. $F \colon \mathcal{C} \to \mathsf{Set}$ için $F(a) \to \mathsf{Set}(\mathcal{C}(a, x), F(x))$, $s \mapsto (h \mapsto h s)$ dönüşümleri evrensel bir kama oluşturur. Demek ki
$$ F(a) \cong \int_x \mathsf{Set}(\mathcal{C}(a, x), F(x)) . $$ {#eq:cody-yoneda-end}

Bütün bu izomorfizmalar $a$'ya göre ve $F$'ye göre doğaldır.
:::

Madde 1'e **ko-Yoneda lemması** (co-Yoneda lemma) denir. Madde 3, bir uç olarak yazılmış Yoneda lemmasıdır.

::: proof
*Madde 2.* $\mathcal{C}(-, a) \cdot F$'den $Z$'ye bir kokama, her $h \colon x \to a$ için bir tane olmak üzere bir $v_{x, h} \colon F(x) \to Z$ morfizmaları ailesidir. $g \colon x \to x'$ ve $h \colon x' \to a$ için kokama koşulu şudur:
$$ v_{x, h \circ g} = v_{x', h} \circ F(g) . $$ {#eq:cody-co-yoneda-cowedge}
$v_{x, h} = F(h)$ ailesi bunu sağlar. Şimdi $v$ herhangi bir kokama olsun. Bütün $h$'ler için $u \circ F(h) = v_{x, h}$ olan tam olarak bir $u \colon F(a) \to Z$ gerekir. $h = 1_a$ için bu, $u = v_{a, 1}$ olduğunu söyler, dolayısıyla en çok bir $u$ vardır. $u = v_{a, 1}$ de işe yarar: $x' = a$ ile ve $h$ yerine birim morfizmayla @eq:cody-co-yoneda-cowedge, her $g \colon x \to a$ için $v_{x, g} = v_{a, 1} \circ F(g)$ verir.

*Madde 1*, $\mathcal{E} = \mathsf{Set}$ için madde 2'dir.

*Madde 3.* $\mathsf{Set}(\mathcal{C}(a, x), F(x))$ kümesi, $\mathcal{C}(a, -)$ ve $F$ funktörleri için @prop:kan-end-nat içindeki hom-kümesidir. Orada verilen ispat, doğal dönüşümlerin bir küme oluşturduğu her durumda geçerlidir. Yoneda lemması (@thm:yon-lemma) gereğince oluştururlar ve $s \mapsto (h \mapsto h s)$, $F(a)$'dan bunlara birebir örten bir fonksiyondur.

*Doğallık*, $k \colon a \to a'$ için $k (h s) = (k h) s$'den ve $\theta \colon F \Rightarrow F'$ için $\theta(h s) = h \, \theta(s)$'den çıkar.
:::

Bir grupta, yani $\mathcal{C} = \mathsf{B}G$ için, madde 1 $G \times_G Y \cong Y$ olduğunu söyler. Bir $W$ ön demeti için $\mathcal{C}^{\mathrm{op}}$ üzerindeki lemma şu biçimi alır:
$$ W(a) \cong \int^x W(x) \times \mathcal{C}(a, x) . $$ {#eq:cody-co-yoneda-presheaf}
Demek ki her ön demet, @thm:kan-density içindeki gibi, temsil edilebilir ön demetlerden yapıştırılır.

## Hesabın kuralları

Bütün uçların ve kouçların var olduğu varsayılır.

1. *Hom.* $\mathcal{E}(X, \int_c T) \cong \int_c \mathcal{E}(X, T)$ ve $\mathcal{E}(\int^c T, X) \cong \int_c \mathcal{E}(T, X)$ (@prop:cody-hom).
2. *Sıra.* İki uç yer değiştirebilir, iki kouç da öyle (@thm:cody-fubini).
3. *Kolimitler.* Kolimitleri koruyan bir funktör kouçları korur (@prop:cody-existence). Demek ki $S \times -$ ve $S \cdot -$ korur. İkincisi birim funktörlerin bir koçarpımıdır ve kolimitler birbiriyle değişmelidir (@cor:lim-commute).
4. *Yoneda.* İntegral işaretinin altındaki bir hom-funktörü kaldırılabilir (@thm:cody-co-yoneda).
5. *Doğallık.* Funktörler olarak $T \cong T'$ ise bu izomorfizma farkıyla kamaları aynıdır, dolayısıyla uçları ve kouçları izomorftur.
6. *Test nesneleri.* $Z$'ye göre doğal olarak $\mathcal{E}(A, Z) \cong \mathcal{E}(B, Z)$ ise $A \cong B$ olur ($\mathcal{E}^{\mathrm{op}}$ için @cor:yon-iso).

::: proposition prop:cody-kan (Kouç olarak sol Kan genişlemeleri)
$\mathcal{C}$ küçük, $\mathcal{D}$ yerel olarak küçük, $\mathcal{E}$ de yerel olarak küçük ve kotam olmak üzere $K \colon \mathcal{C} \to \mathcal{D}$ ve $F \colon \mathcal{C} \to \mathcal{E}$ funktörler olsun. O zaman $L(d) = \int^c \mathcal{D}(K(c), d) \cdot F(c)$, $F$'nin $K$ boyunca bir sol Kan genişlemesidir.
:::

::: proof
@thm:cody-fubini içindeki madde 1'in duali $L$'yi bir funktör yapar. $S \colon \mathcal{D} \to \mathcal{E}$ bir funktör olsun. @prop:kan-end-nat, kural 1 ve @eq:cody-copower gereğince
$$ \begin{aligned} \operatorname{Nat}(L, S) &= \int_d \mathcal{E}\Bigl( \int^c \mathcal{D}(K(c), d) \cdot F(c), \, S(d) \Bigr) \cong \int_d \int_c \mathsf{Set}\bigl( \mathcal{D}(K(c), d), \mathcal{E}(F(c), S(d)) \bigr) \\ &\cong \int_c \int_d \mathsf{Set}\bigl( \mathcal{D}(K(c), d), \mathcal{E}(F(c), S(d)) \bigr) \cong \int_c \mathcal{E}(F(c), S(K(c))) = \operatorname{Nat}(F, S \circ K) . \end{aligned} $$
olur. İkinci satır @eq:cody-interchange izomorfizmasını, sonra $d \mapsto \mathcal{E}(F(c), S(d))$ funktörü ve $K(c)$ nesnesi için @eq:cody-yoneda-end izomorfizmasını kullanır.

$\mathcal{D}$ büyükse bu uçların var olduğunu göstermeliyiz. Bütün $c'$ ve $c$ için $\int_d \mathsf{Set}(\mathcal{D}(K(c), d), \mathcal{E}(F(c'), S(d)))$ ucu @eq:cody-yoneda-end gereğince vardır ve $\mathcal{E}(F(c'), S(K(c)))$'dir. $c$ üzerindeki uçlar vardır, çünkü $\mathcal{C}$ küçüktür. Demek ki @thm:cody-fubini içindeki madde 3 uygulanır: ikinci satırın başındaki çift uç vardır, dolayısıyla birinci satırın sonundaki de vardır. Onun elemanları, @prop:kan-end-nat ispatındaki gibi, $L \Rightarrow S$ doğal dönüşümleridir, dolayısıyla bunlar bir küme oluşturur.

Birebir örten fonksiyon $S$'ye göre doğaldır. $S = L$ için $\eta \colon F \Rightarrow L \circ K$, $1_L$'nin görüntüsü olsun. Doğallık gereğince $\beta \colon L \Rightarrow S$, $\beta K \circ \eta$'ya gider. Demek ki her $\alpha \colon F \Rightarrow S \circ K$, tam olarak bir $\beta$ için $\beta K \circ \eta$'dır; bu, @def:kan-left tanımıdır.
:::

Kümeler için bu, @prop:kan-coend-formula önermesidir.

::: check chk:cody-co-yoneda
1. Tek oklu örnekte ikilileri listeleyerek $\int^x \mathcal{C}(x, 0) \times F(x)$'i hesaplayın.
2. @eq:cody-co-yoneda içinde $(h, s)$'nin sınıfında birim morfizmalı hangi ikili bulunur?
3. $S$ bir küme, $\mathcal{C}$ de küçük bir kategori olsun. Kuralları kullanarak $\mathsf{Set}(\int^x \mathcal{C}(x, a), S) \cong S$ olduğunu gösterin. Kovaryant değişkene bağlı olmayan bir funktörün koucu olan $\int^x \mathcal{C}(x, a)$ nedir?
:::
