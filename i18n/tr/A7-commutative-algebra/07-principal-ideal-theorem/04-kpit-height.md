---
title: "Yükseklik teoremi"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/04-kpit-height.md
source_hash: "df093d96"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eklenen her denklem boyutu en çok bir birim daha düşürür. Bunu kesinleştiren teoreme **Krull yükseklik teoremi** (Krull's height theorem) denir.

::: theorem thm:kpit-height (Krull yükseklik teoremi)
$A$ bir Noether halkası, $I = (x_1, \dots, x_n)$ ve $\mathfrak{p}$, $I$ üzerinde minimal olan bir asal olsun. O zaman $\operatorname{ht}(\mathfrak{p}) \le n$ olur. Özel olarak $I \neq A$ iken $\operatorname{ht}(I) \le n$ olur.
:::

::: proof
$n$ üzerinden tümevarım. $n = 0$ için $\mathfrak{p}$ asalı minimaldir ve yüksekliği $0$'dır, $n = 1$ ise @thm:kpit-principal teoremidir. $n \ge 2$ olsun. O ispattaki gibi, $A$'nın yerine $A_{\mathfrak{p}}$ koyabilir ve $A$'nın maksimal ideali $\mathfrak{p}$ olan bir yerel halka olduğunu varsayabiliriz. O zaman $\mathfrak{p}$, $I$'yı içeren biricik asaldır.

*$\mathfrak{p}$'nin hemen altında bir asal.* $\mathfrak{q} \subsetneq \mathfrak{p}$, aralarında kesin olarak hiçbir asal bulunmayan bir asal olsun. $\operatorname{ht}(\mathfrak{q}) \le n - 1$ olduğunu gösteririz. Bu yeterlidir. $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_s = \mathfrak{p}$, $s \ge 1$ olan bir zincir olsun. $\mathfrak{p}_{s - 1} \subseteq \mathfrak{q} \subsetneq \mathfrak{p}$ olan $\mathfrak{q}$ asalları boş olmayan bir küme oluşturur ve $A$ Noether halkası olduğundan bu kümenin bir maksimal elemanı vardır. Bu eleman ile $\mathfrak{p}$ arasında kesin olarak hiçbir şey yoktur ve yüksekliği en az $s - 1$'dir. Demek ki $s - 1 \le n - 1$ olur.

*Üreteçleri değiştirmek.* $\mathfrak{p}$, $I$ üzerinde minimal olduğundan bir üreteç $\mathfrak{q}$'nun dışındadır; bu, $x_n$ olsun. $\mathfrak{q} + (x_n)$'yi içeren biricik asal $\mathfrak{p}$'dir, dolayısıyla $\operatorname{rad}(\mathfrak{q} + (x_n)) = \mathfrak{p}$ olur. @prop:nart-radical-power gereğince $\mathfrak{p}^r \subseteq \mathfrak{q} + (x_n)$ olan bir $r \ge 1$ vardır. Demek ki $i < n$ için
$$ x_i^r = y_i + a_i x_n , \qquad y_i \in \mathfrak{q} , \ a_i \in A . $$ {#eq:kpit-change}
$J = (y_1, \dots, y_{n - 1}) \subseteq \mathfrak{q}$ diyelim. $J$'yi ve $x_n$'yi içeren bir asal her $x_i^r$'yi, dolayısıyla $I$'yı içerir, dolayısıyla $\mathfrak{p}$'ye eşittir.

*Tümevarım.* O hâlde $A/J$ içinde $\mathfrak{p}/J$ asalı, $x_n$'nin sınıfının ürettiği esas ideal üzerinde minimaldir. @thm:kpit-principal gereğince yüksekliği en çok $1$'dir. $\mathfrak{q}/J$'yi kesin olarak içerir, dolayısıyla $\mathfrak{q}/J$'nin yüksekliği $0$'dır, yani $\mathfrak{q}$, $J$ üzerinde minimaldir. $J$'nin $n - 1$ üreteci olduğundan tümevarım $\operatorname{ht}(\mathfrak{q}) \le n - 1$ verir.
:::

::: lean thm:kpit-height
:::

@eq:kpit-change hilesi, $\mathfrak{p}$ asalı $(y_1, \dots, y_{n - 1}, x_n)$ üzerindeki biricik asal olarak kalırken $x_1, \dots, x_{n - 1}$'i $\mathfrak{q}$'nun $y_i$ elemanlarıyla takas eder. Örneğin $A = k[x, y]_{(x, y)}$, $\mathfrak{p} = (x, y)$ ve $\mathfrak{p}$'nin hemen altındaki bir asal olan $\mathfrak{q} = (y^2 - x^3)$ olsun; üreteçler $x_1 = y$ ve $x_2 = x$ olsun. O zaman $x \notin \mathfrak{q}$'dur ve $y^2 = (y^2 - x^3) + x^2 \cdot x$, $r = 2$ ile @eq:kpit-change eşitliğidir. Demek ki $y_1 = y^2 - x^3$'tür ve $\mathfrak{q}$ bu tek eleman üzerinde minimaldir. O hâlde $\operatorname{ht}(\mathfrak{q}) \le 1$ ve $\operatorname{ht}(\mathfrak{p}) \le 2$ olur.

@fig:kpit-cutting geometriyi gösterir. Cebirsel kapalı bir cisim üzerinde her denklem bir bileşenin boyutunu en çok bir düşürür.

::: figure fig:kpit-cutting {fig=a7-kpit-cutting width=0.9}
Katı bir cismi denklemlerle kesmek. (a)'da $\mathbb{R}^3$ içinde, boyutu $3$ olan dolu bir blok. (b)'de $z = x^2 + y^2$ denklemi onu bir yüzeye, (c)'de ikinci denklem $z = 1$ bu yüzeyi bir çembere indirir. @thm:kpit-height gereğince $n$ eleman üzerinde minimal olan her asalın yüksekliği en çok $n$'dir.
:::

## Yerel halkaların boyutu sonludur

$(A, \mathfrak{m}, k)$ bir yerel Noether halkası olsun. Her asallar zinciri $\mathfrak{m}$'de bitecek biçimde uzatılabilir, dolayısıyla $\dim A = \operatorname{ht}(\mathfrak{m})$ olur. $\mathfrak{m}$'nin üreteçlerinin en az sayısı, A6, @prop:jrad-minimal-generators gereğince $\dim_k \mathfrak{m}/\mathfrak{m}^2$'dir.

::: corollary cor:kpit-local-finite (Yerel halkaların boyutu sonludur)
1. Bir $(A, \mathfrak{m}, k)$ yerel Noether halkası için
$$ \dim A \le \dim_k \mathfrak{m}/\mathfrak{m}^2 < \infty . $$ {#eq:kpit-embedding-bound}
2. Bir Noether halkasının her $\mathfrak{p}$ asalının yüksekliği sonludur ve en çok $\mathfrak{p}$'nin üreteçlerinin sayısıdır.
:::

::: lean cor:kpit-local-finite
:::

İspat @exr:kpit-local-finite alıştırmasıdır. Bu, Bölüm 1'de verilen bir sözü yerine getirir. Bir Noether halkasının kendisinin boyutu, @sec:kpit-examples kısmındaki Nagata örneğinin gösterdiği gibi, yine de sonsuz olabilir. $(x, y)$'de yerelleştirilmiş $k[x, y]$ için @eq:kpit-embedding-bound eşitsizliğinin iki tarafı da $2$'dir. Sivri noktalı eğri için, yani $A = k[x, y]_{(x, y)}/(y^2 - x^3)$ için, sol taraf $1$, sağ taraf $2$'dir, çünkü $y^2 - x^3 \in \mathfrak{m}^2$'dir. Bölüm 11, eşitliğin geçerli olduğu yerel halkaları, yani düzenli yerel halkaları inceler.

::: check chk:kpit-height
1. $\mathfrak{p}$, $k[x_1, \dots, x_5]$'in $(f, g)$ üzerinde minimal olan bir asalı olsun. $\mathfrak{p}$'nin yüksekliği hangi değerleri alabilir?
2. İspatta bir $x_i$ üreteci neden $\mathfrak{q}$'nun dışındadır?
:::
