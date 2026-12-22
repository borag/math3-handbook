---
title: Gauss toplamlarıyla ispat
source: content/T1-elementary-number-theory/04-reciprocity/05-rcp-gauss-proof.md
source_hash: "1047228c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$p$ ve $q$ birbirinden farklı ve tek sayı olan asallar olsun. Gauss toplamı $g$, $p^* = \left(\frac{-1}{p}\right) p$ sayısının bir kareköküdür. Onun $q$. kuvvetini iki yolla hesaplayın. Bir yanda $g^q = g \cdot (p^*)^{(q-1)/2}$ olur ve Euler ölçütüne göre $(p^*)^{(q-1)/2} \equiv \left(\frac{p^*}{q}\right)$ elde edilir. Öbür yanda, $q$ modülünde bir toplamın $q$. kuvveti terimlerin $q$. kuvvetlerinin toplamına denktir. Bu da $g$'yi $\left(\frac{q}{p}\right) g$ yapar. İki sonucu karşılaştırınca yasa çıkar. Her adımı tam sayıların içinde tutmak için $g$ karmaşık sayısı yerine $G(x)$ polinomuyla çalışırız.

## q modülünde kuvvetler

Tam sayı katsayılı iki polinomun katsayıları $q$ modülünde denkse bu iki polinom $q$ modülünde denktir. Çarpımlar ve toplamlar bu denklikleri korur.

::: proposition prop:rcp-frobenius-sum (Bir toplamın q. kuvveti)
$q$ bir asal ve $A(x)$ tam sayı katsayılı bir polinom olsun. O zaman $A(x)^q \equiv A(x^q) \pmod q$ olur. Özel olarak, tek sayı olan $q$ için $G(x)^q \equiv G(x^q) \pmod q$ olur.
:::

::: proof
İki polinom için $(B + C)^q = \sum_{k} \binom{q}{k} B^k C^{q-k}$ olur ve $0 < k < q$ için $q \mid \binom{q}{k}$ olur. Böylece $(B + C)^q \equiv B^q + C^q \pmod q$ olur. Tümevarımla, terimlerden oluşan bir toplamın $q$. kuvveti, terimlerin $q$. kuvvetlerinin toplamıdır. $c x^a$ teriminde $(c x^a)^q = c^q x^{aq}$ ve Fermat'nın küçük teoremine göre $c^q \equiv c$ olur. Dolayısıyla $A(x)^q \equiv \sum c_a x^{aq} = A(x^q)$ olur.
:::

## q modülünde denklikler ve siklotomik polinom

İki kuralı aynı anda sağlayan bir denkliğe ihtiyacımız var: katsayıların $q$ modülünde alınması ve $\Phi_p(x) = 0$. $A - B = qU + \Phi_p V$ olacak biçimde tam sayı katsayılı $U$, $V$ polinomları varsa $A \equiv B \pmod{q, \Phi_p}$ yazın. Bu bağıntı da toplamları ve çarpımları korur. $\Phi_p$, $x^p - 1$'i böldüğü için $x^p - 1$ modülündeki bir denklik $(q, \Phi_p)$ modülünde de geçerlidir; $q$ modülündeki bir denklik de öyle.

::: lemma lem:rcp-constant
$c$, $c \equiv 0 \pmod{q, \Phi_p}$ koşulunu sağlayan bir tam sayı olsun. O zaman $q \mid c$ olur.
:::

::: proof
$c = qU + \Phi_p V$ yazın ve bütün katsayıları $q$ modülünde indirgeyin. O zaman katsayıları $q$ modülünde alınan polinomlar olarak $\bar c = \bar\Phi_p \bar V$ olur. $\bar V \neq 0$ ise, $\bar V$'nin baş katsayısı ile $\Phi_p$'nin baş katsayısı olan 1'in çarpımı $q$ modülünde 0 değildir. Bu yüzden sağ yanın derecesi en az $p - 1 \geq 2$ olur. Sol yan ise bir sabittir. Demek ki $\bar V = 0$ ve bu durumda $\bar c = 0$, yani $q \mid c$ olur.
:::

## İkinci ispat

::: proof (Karesel karşılıklılığın ikinci ispatı)
$p^* = \left(\frac{-1}{p}\right) p$ olsun. Aşağıdaki bütün denklikler $(q, \Phi_p)$ modülündedir. @thm:rcp-gauss-sum-square gereğince $G(x)^2 \equiv p^*$ olur. Böylece şu denklik elde edilir:
$$
G(x)^q = G(x) \bigl(G(x)^2\bigr)^{(q-1)/2} \equiv (p^*)^{(q-1)/2} G(x).
$$
@prop:rcp-frobenius-sum ve $b = q$ ile @prop:rcp-shift gereğince şu denklik de sağlanır:
$$
G(x)^q \equiv G(x^q) \equiv \left(\frac{q}{p}\right) G(x).
$$
Dolayısıyla $\bigl((p^*)^{(q-1)/2} - \left(\frac{q}{p}\right)\bigr) G(x) \equiv 0$ olur. $G(x)$ ile çarpın ve $G(x)^2 \equiv p^*$ denkliğini bir kez daha kullanın:
$$
\Bigl((p^*)^{(q-1)/2} - \left(\frac{q}{p}\right)\Bigr) p^* \equiv 0.
$$
Sol yan bir tam sayıdır, bu yüzden @lem:rcp-constant gereğince $q$ onu böler. $q \nmid p^*$ olduğundan $(p^*)^{(q-1)/2} \equiv \left(\frac{q}{p}\right) \pmod q$ elde ederiz. Euler ölçütüne göre sol yan $\equiv \left(\frac{p^*}{q}\right)$ olur. $q \geq 3$ modülünde denk olan $\pm 1$ değerindeki iki sayı eşittir, bu yüzden $\left(\frac{q}{p}\right) = \left(\frac{p^*}{q}\right)$ olur. Bu, @sec:rcp-statement içindeki yasanın, $p$ ile $q$'nun rolleri değiştirilmiş kısa biçimidir.
:::

@fig:rcp-proof-map içindeki resim, iki ispatı karşılaştırır. Birinci ispat elemanterdir ama yasanın nedenini gizler. İkincisi yasanın nereden geldiğini gösterir: $\sqrt{p^*}$, mertebesi $p$ olan birim köklerin ürettiği cismin içindedir. $q$. kuvvete yükseltme bu cisim üzerinde iki yolla etki eder ve ikisi aynı sonucu vermelidir. Bu fikir kübik ve daha yüksek karşılıklılık yasalarına uzanır ve cebirsel sayı teorisinin başlangıcıdır.

::: figure fig:rcp-proof-map {fig=t1-rcp-proof-map width=0.95}
Karesel karşılıklılığın iki ispatı. Üstte: Gauss lemması, Eisenstein lemması ve bir dikdörtgendeki kafes noktalarının sayımı. Altta: Gauss toplamı, onun karesi $p^*$, iki yolla hesaplanan $q$. kuvvet ve Euler ölçütüyle karşılaştırma.
:::

::: check chk:rcp-gauss-proof
1. @prop:rcp-frobenius-sum önermesini $A(x) = 1 + x$ ve $q = 3$ için kontrol edin.
2. $p = 3$ ve $q = 5$ ile yapılan ispatta, 5 modülünde $p^*$ ve $(p^*)^{(q-1)/2}$ nedir? İspat hangi sembolü verir?
:::
