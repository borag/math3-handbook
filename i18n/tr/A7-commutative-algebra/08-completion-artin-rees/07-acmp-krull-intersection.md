---
title: "Krull kesişim teoremi"
source: content/A7-commutative-algebra/08-completion-artin-rees/07-acmp-krull-intersection.md
source_hash: "6399a7cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$M \to \hat{M}$ dönüşümünün çekirdeği $\bigcap_n I^nM$'dir, yani $0$'a her mertebeden yakın olan elemanlardır. Noether halkaları için Artin-Rees lemması bu çekirdeği bulur.

::: theorem thm:acmp-krull-intersection (Krull kesişim teoremi)
$A$ bir Noether halkası, $I$ bir ideal, $M$ sonlu üreteçli bir $A$-modülü ve $N = \bigcap_{n \ge 0} I^nM$ olsun.

1. $IN = N$ olur. $(1 - r)N = 0$ olan bir $r \in I$ vardır ve
$$ N = \{ x \in M : (1 - a)x = 0 \text{, şu elemanlardan biri için: } a \in I \} . $$
2. $I$, $A$'nın Jacobson radikalinin içindeyse $N = 0$ olur. Özel olarak bu, $A$ yerel ve $I \neq A$ olduğunda geçerlidir.
3. $A$ bir tamlık bölgesi ve $I \neq A$ ise $\bigcap_{n \ge 0} I^n = 0$ olur.
:::

::: proof
1. $c$, $N \subseteq M$ için @thm:acmp-artin-rees teoremindeki gibi olsun. $N \subseteq I^{c+1}M$ olduğundan
$$ N = N \cap I^{c+1}M = I(N \cap I^cM) = IN . $$
$N$ modülü A4, @prop:noeth-fg-module gereğince sonlu üreteçlidir. Determinant hilesini (@lem:intx-determinant-trick) $N$'nin birim dönüşümüne uygulayın. Bu, $(1 + a_1 + \dots + a_m)N = 0$ olan $a_1, \dots, a_m \in I$ verir, dolayısıyla $r = -(a_1 + \dots + a_m)$ için $(1 - r)N = 0$ olur. Bu, son iddianın bir kapsamasını ispatlar. Öteki için, $a \in I$ ile $x = ax$ olsun. O zaman her $n$ için $x = a^nx \in I^nM$ olur.
2. $IN = N$ olur ve $I$, Jacobson radikalinin içindedir. Demek ki Nakayama lemması gereğince (A6, @thm:jrad-nakayama) $N = 0$ olur. Bir yerel halkada Jacobson radikali maksimal idealdir ve bu, her $I \neq A$ idealini içerir.
3. $M = A$ alın. 1. maddede $1 \notin I$ olduğundan $1 - r \neq 0$'dır. O zaman bir tamlık bölgesinde $(1 - r)N = 0$, $N = 0$ verir.
:::

::: lean thm:acmp-krull-intersection
:::

2\. madde, genellikle **Krull kesişim teoremi** (Krull intersection theorem) denen ifadedir. 3. maddenin ispatı, bir tamlık bölgesi üzerindeki, $ax = 0$ olmasının $a = 0$ ya da $x = 0$ olmasını gerektirdiği bir $M$ modülü için de aynıdır. $I$ üzerinde bir koşul gereklidir. $I = (3)$ ile $\mathbb{Z}/6$ içinde kesişim $N = (3)$'tür ve $r = 3$, $(1 - 3) \cdot 3 = -6 = 0$ eşitliğini sağlar. $\mathbb{Z}/6$'nın $(3)$'teki tamlaması $\mathbb{Z}/3$'tür, dolayısıyla $N$'yi unutur.

::: corollary cor:acmp-embeds (Bir yerel Noether halkası tamlamasının içine gömülür)
$A$, maksimal ideali $\mathfrak{m}$ olan bir yerel Noether halkası ve $\hat{\ }$, $\mathfrak{m}$-adik tamlama olsun.

1. Sonlu üreteçli bir $A$-modülü $M$ için $M \to \hat{M}$ dönüşümü birebirdir. Özel olarak $A \to \hat{A}$ birebirdir.
2. $M$'nin her $N$ alt modülü $\mathfrak{m}$-adik topolojide kapalıdır: $N = \bigcap_{n \ge 0} (N + \mathfrak{m}^nM)$.
3. $A$'nın her $J$ ideali için $J\hat{A} \cap A = J$ olur.
:::

::: proof
Çekirdek $\bigcap \mathfrak{m}^nM$ olduğundan 1. madde, teoremin 2. maddesidir. 2. madde için teoremi, $\mathfrak{m}^n(M/N)$ alt modülü $(N + \mathfrak{m}^nM)/N$ olan $M/N$'ye uygulayın. 3. madde için $a \in J\hat{A} \cap A$ olsun. $\hat{A} \to A/\mathfrak{m}^n$ dönüşümü $J\hat{A}$'yı $(J + \mathfrak{m}^n)/\mathfrak{m}^n$'ye gönderir. Demek ki her $n$ için $a \in J + \mathfrak{m}^n$ ve 2. madde gereğince $a \in J$ olur.
:::

::: lean cor:acmp-embeds
:::

3\. madde, $A$'nın bir elemanının bir idealin içinde olup olmadığına, kuvvet serileriyle hesabın olanaklı olduğu $\hat{A}$ içinde karar vermemizi sağlar.

## Teoremin geçerli olmadığı yerler

::: example ex:acmp-roots-of-x ($\mathfrak{m}^2 = \mathfrak{m}$ olan bir yerel tamlık bölgesi)
$B$, $k$ üzerinde $x, x^{1/2}, x^{1/4}, x^{1/8}, \dots$ cinsinden polinomların halkası olsun. Bu, $k[x^{1/2^j}]$ polinom halkalarının birleşimidir, dolayısıyla bir tamlık bölgesidir. $\mathfrak{n}$, sabit terimi $0$ olan elemanların ideali, bir maksimal ideal, ve $A = B_{\mathfrak{n}}$ olsun. Her $x^{1/2^j}$ üreteci $x^{1/2^{j+1}}$'in karesidir, dolayısıyla $\mathfrak{n}^2 = \mathfrak{n}$ olur ve $A$'nın $\mathfrak{m} = \mathfrak{n}A$ maksimal ideali $\mathfrak{m}^2 = \mathfrak{m}$ eşitliğini sağlar. Demek ki bir yerel tamlık bölgesinde $\bigcap \mathfrak{m}^n = \mathfrak{m} \neq 0$ ve $\hat{A} = A/\mathfrak{m} = k$ olur. Teorem gereğince $A$ Noether halkası değildir. $(x) \subsetneq (x^{1/2}) \subsetneq (x^{1/4}) \subsetneq \cdots$ zinciri bunu doğrudan gösterir. Artin-Rees lemması da geçerli değildir. $N = (x)$ için her $n$'de $N \cap \mathfrak{m}^n = N$ olur. Kararlı bir filtrasyon $\mathfrak{m}N = N$, dolayısıyla $b \in \mathfrak{m}$ ile $x = bx$ verirdi; bu, bir tamlık bölgesinde olanaksızdır.
:::

@fig:acmp-krull bu halkayı $\mathbb{Z}$ ile karşılaştırır.

::: figure fig:acmp-krull {fig=a7-acmp-krull width=0.85}
Solda: $\mathbb{Z}$ içinde $(2)$'nin kuvvetleri, hepsinin içinde yalnızca $0$ olan, küçülen çubuklar olarak. Sağda: @ex:acmp-roots-of-x örneğindeki halkada $\mathfrak{m}$'nin kuvvetleri. Bütün çubuklar eşittir ve $x$ her kuvvetin içindedir.
:::

Sonuç, Noether halkası olmayan bazı halkalar için geçerlidir, bazıları için geçerli değildir. Doğru üzerindeki pürüzsüz gerçek fonksiyonların $0$'daki tohumlarının halkasında maksimal ideal, bir esas ideal olan $(x)$'tir. $0$'da $0$ değerini alan $e^{-1/x^2}$ fonksiyonunun $0$'daki bütün türevleri $0$'dır. Demek ki her $n$ için $(x^n)$ içindedir ve kesişim sıfır değildir. Taylor serisi $0$'dır ve tamlamaya giden dönüşüm onu kaybeder.

::: pitfall
Teoremin 3. maddesi yerel halka gerektirmez, ama 2. madde Jacobson radikalini gerektirir. $I = (2)$ ile $\mathbb{Z}$-modülü $M = \mathbb{Z}/3$ için, $\mathbb{Z}$ bir Noether bölgesi ve $I \neq \mathbb{Z}$ olduğu hâlde, her $n$ için $I^nM = M$ olur. Burada $r = 4$ ile $(1 - r)M = 0$ olur.
:::

::: check chk:acmp-krull-intersection
1. $A = \mathbb{Z}/12$ ve $I = (2)$ için $\bigcap_n I^n$'yi ve 1. maddedeki gibi bir $r$ bulun.
2. $A = k[x]$ ve $I = (x)$ olsun. $M = k[x]/(x^3(x - 1))$ için $\bigcap_n I^nM$'yi bulun.
3. $A$ bir yerel Noether halkası, $J_1, J_2$ ise $J_1\hat{A} = J_2\hat{A}$ olan idealler olsun. $J_1 = J_2$ olduğunu gösterin.
:::
