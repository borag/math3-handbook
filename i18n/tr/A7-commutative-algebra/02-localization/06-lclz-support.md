---
title: "Sıfırlayan ve destek"
source: content/A7-commutative-algebra/02-localization/06-lclz-support.md
source_hash: "fe5bd73f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k[x]$ üzerindeki $k[x]/(x)$ modülü $(x)$ noktasında yaşar: öteki her $\mathfrak{p}$ asalında $x$ elemanı $k[x]_{\mathfrak{p}}$'nin tersinir bir elemanıdır ve yerelleştirmeyi sıfırlar. Bir modülün sıfır olmadığı noktaların kümesi onun desteğidir.

::: definition def:lclz-annihilator (Bir modülün sıfırlayanı)
$A$ üzerindeki bir $M$ modülü için **modülün sıfırlayanı** (annihilator of a module), $\operatorname{Ann}(M) = \{a \in A : am = 0 \text{, şu elemanların her biri için: } m \in M\}$ idealidir.
:::

::: lean def:lclz-annihilator
:::

::: definition def:lclz-support (Bir modülün desteği)
$A$ üzerindeki bir $M$ modülü için **modülün desteği** (support of a module), $\operatorname{Supp} M = \{\mathfrak{p} \in \operatorname{Spec} A : M_{\mathfrak{p}} \neq 0\}$ kümesidir.
:::

::: lean def:lclz-support
:::

@prop:lclz-exact-local gereğince ancak ve ancak $\operatorname{Supp} M$ boş ise $M = 0$'dır. Bir $A/I$ devirli modülü için sıfırlayan $I$'dır. @eq:lclz-quotient gereğince $(A/I)_{\mathfrak{p}} = A_{\mathfrak{p}}/IA_{\mathfrak{p}}$'dir ve @lem:lclz-ideals gereğince bu, ancak ve ancak $I$, $A \setminus \mathfrak{p}$ ile kesişiyorsa, yani $I \not\subseteq \mathfrak{p}$ ise $0$'dır. Dolayısıyla
$$ \operatorname{Supp}(A/I) = V(I) . $$ {#eq:lclz-supp-cyclic}

::: theorem thm:lclz-support (Sonlu üreteçli bir modülün desteği)
$M$ sonlu üreteçli bir $A$-modül olsun. O zaman $\operatorname{Supp} M = V(\operatorname{Ann}(M))$'dir. Özel olarak $\operatorname{Supp} M$ kapalıdır.
:::

::: proof
$\mathfrak{p}$, $\operatorname{Ann}(M) \not\subseteq \mathfrak{p}$ olan bir asal olsun ve $a \notin \mathfrak{p}$ olan bir $a \in \operatorname{Ann}(M)$ seçin. O zaman her $m/s \in M_{\mathfrak{p}}$ için $m/s = am/(as) = 0$'dır, dolayısıyla $\mathfrak{p} \notin \operatorname{Supp} M$'dir. İspatın bu yarısı sonluluk gerektirmez.

Tersine, $m_1, \dots, m_n$, $M$'yi üretsin ve $M_{\mathfrak{p}} = 0$ olduğunu varsayalım. O zaman her $m_i/1 = 0$'dır, dolayısıyla bir $u_i \notin \mathfrak{p}$ için $u_i m_i = 0$'dır. $u = u_1 \cdots u_n$ çarpımı $\mathfrak{p}$ içinde değildir ve her $m_i$'yi sıfırlar, dolayısıyla $u \in \operatorname{Ann}(M)$ ve $\operatorname{Ann}(M) \not\subseteq \mathfrak{p}$'dir.
:::

::: lean thm:lclz-support
:::

Düzlem üzerindeki iki modül, desteğin ne gördüğünü gösterir (@fig:lclz-support). $k[x, y]/(xy)$ için destek $V(xy)$, yani iki eksendir. $k[x, y]/(x^2, xy)$ için $V(x^2, xy) = V(x)$, yani $y$-eksenidir, çünkü $x^2$'yi içeren bir asal $x$'i içerir. Bu modül $k[x, y]/(x)$'ten farklıdır, ama yalnızca orijinde. $y \notin \mathfrak{p}$ olan bir $\mathfrak{p} \ni x$ asalında $y$ elemanı tersinirdir, dolayısıyla $x = xy/y$, $(x^2, xy)A_{\mathfrak{p}}$'nin içindedir ve iki yerelleştirme aynıdır. Destek, @ex:prsp-embedded örneğinde karşılaşılan bu gömülü noktayı unutur.

::: figure fig:lclz-support {fig=a7-lclz-support width=0.9}
Gerçek noktalarıyla çizilen destekler. Panel (a): $k[x, y]/(xy)$'nin desteği, iki eksen. Panel (b): $k[x, y]/(x^2, xy)$'nin desteği, $y$-ekseni. Halka çizgi orijini, yani bu modülün $k[x, y]/(x)$'ten büyük olduğu biricik noktayı işaretler.
:::

Aynı biçimde, birincinin $k$ üzerindeki boyutu $2$ olduğu hâlde, $k[x]/(x^2)$ ile $k[x]/(x)$'in $k[x]$ üzerindeki desteği aynı $\{(x)\}$ kümesidir. Sonlu üreteçlilik olmadan destek $V(\operatorname{Ann}(M))$ olmak zorunda değildir ve kapalı olmak zorunda değildir. $\mathbb{Z}$ üzerinde $\mathbb{Q}$ için her şey yolundadır: $\operatorname{Ann}(\mathbb{Q}) = 0$'dır ve her asalda $\mathbb{Q}_{\mathfrak{p}} = \mathbb{Q} \neq 0$'dır, dolayısıyla $\operatorname{Supp}\mathbb{Q} = \operatorname{Spec}\mathbb{Z} = V(0)$'dır. Ama $\operatorname{Supp}(\mathbb{Q}/\mathbb{Z})$, sıfırdan farklı asalların kümesidir ve bu küme kapalı değildir (@exr:lclz-support-qz).

::: proposition prop:lclz-support-exact (Bir tam dizide destek)
Bir $0 \to M' \to M \to M'' \to 0$ tam dizisi için $\operatorname{Supp} M = \operatorname{Supp} M' \cup \operatorname{Supp} M''$'dür.
:::

::: proof
$0 \to M'_{\mathfrak{p}} \to M_{\mathfrak{p}} \to M''_{\mathfrak{p}} \to 0$ dizisi tamdır. Dolayısıyla ancak ve ancak $M'_{\mathfrak{p}} = 0$ ve $M''_{\mathfrak{p}} = 0$ ise $M_{\mathfrak{p}} = 0$'dır.
:::

::: lean prop:lclz-support-exact
:::

Dolayısıyla $M \oplus N$'nin desteği $\operatorname{Supp} M \cup \operatorname{Supp} N$'dir. $\mathbb{Z}/12 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/3$ için, $V(12)$'nin öngördüğü gibi, $\{(2), (3)\}$'tür. Aynı biçimde $k[x]/(x^2(x - 1))$'in $k[x]$ üzerindeki desteği $V(x^2(x - 1)) = \{(x), (x - 1)\}$'dir. $(x)$'te $x - 1$ çarpanı tersinirdir ve yerel halka, bir nilpotenti olan $k[x]_{(x)}/(x^2)$'dir. $(x - 1)$'de ise $k[x]_{(x - 1)}/(x - 1) \cong k$'dir.

::: check chk:lclz-support
1. $\mathbb{Z}$ üzerinde $\mathbb{Z}/60$'ın ve $\mathbb{Z} \oplus \mathbb{Z}/2$'nin desteğini bulun.
2. $\operatorname{Ann}(\mathbb{Z}/4 \oplus \mathbb{Z}/6)$'yı ve bu modülün desteğini bulun.
3. $k[x, y]$ üzerinde $k[x, y]/(x) \oplus k[x, y]/(y - 1)$'in desteğini bulun.
:::
