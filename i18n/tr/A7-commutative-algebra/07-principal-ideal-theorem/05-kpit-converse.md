---
title: "Karşıt"
source: content/A7-commutative-algebra/07-principal-ideal-theorem/05-kpit-converse.md
source_hash: "07ca6753"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Yükseklik teoremi, bir asalın yüksekliğini, üzerinde minimal olduğu bir idealin üreteçlerinin sayısıyla sınırlar. Bir ideal bu sınıra ulaşır.

::: theorem thm:kpit-converse (Yükseklik teoreminin karşıtı)
$A$ bir Noether halkası ve $\mathfrak{p}$, yüksekliği $n$ olan bir asal olsun.

1. $\mathfrak{p}$'nin $(x_1, \dots, x_n)$ üzerinde minimal olmasını sağlayan $x_1, \dots, x_n \in \mathfrak{p}$ vardır. Bunlar, her $i \le n$ için $(x_1, \dots, x_i)$ üzerinde minimal olan her asalın yüksekliği $i$ olacak biçimde seçilebilir.
2. $(A, \mathfrak{m})$, boyutu $d$ olan bir yerel halka ise $\operatorname{rad}(x_1, \dots, x_d) = \mathfrak{m}$ olan $x_1, \dots, x_d \in \mathfrak{m}$ vardır.
:::

::: proof
1. $I_0 = (0)$ olmak üzere $I_i = (x_1, \dots, x_i)$ diyelim. $x_1, \dots, x_n$'yi, $I_i$ üzerinde minimal olan her asalın yüksekliği $i$ olacak biçimde sırayla seçeriz. $i = 0$ için bunlar $A$'nın, yüksekliği $0$ olan minimal asallarıdır. $1 \le i \le n$ olsun ve $\mathfrak{q}_1, \dots, \mathfrak{q}_s$, $I_{i - 1}$ üzerinde minimal olan asallar olsun. @thm:prsp-components gereğince bunlar sonlu sayıdadır. Her birinin yüksekliği $i - 1 < n$'dir, dolayısıyla $\mathfrak{p} \not\subseteq \mathfrak{q}_j$ olur. @prop:kpit-avoidance gereğince her $\mathfrak{q}_j$'nin dışında kalan bir $x_i \in \mathfrak{p}$ vardır.

$\mathfrak{q}$, $I_i$ üzerinde minimal olsun. $I_{i - 1}$'i içerir, dolayısıyla @prop:prsp-minimal-exist gereğince bir $\mathfrak{q}_j$'yi içerir. $x_i$'yi de içerir, dolayısıyla $\mathfrak{q} \neq \mathfrak{q}_j$ ve $\operatorname{ht}(\mathfrak{q}) \ge \operatorname{ht}(\mathfrak{q}_j) + 1 = i$ olur. @thm:kpit-height gereğince $\operatorname{ht}(\mathfrak{q}) \le i$ olur.

Sonunda $I_n \subseteq \mathfrak{p}$ olur, dolayısıyla $\mathfrak{p}$, $I_n$ üzerinde minimal olan ve yüksekliği $n$ olan bir $\mathfrak{q}$ asalını içerir. $\mathfrak{q} \neq \mathfrak{p}$ ise $\operatorname{ht}(\mathfrak{p}) \ge n + 1$ olur. Demek ki $\mathfrak{p} = \mathfrak{q}$, $I_n$ üzerinde minimaldir.

2. @cor:kpit-local-finite gereğince $d = \operatorname{ht}(\mathfrak{m})$ sonludur. 1. maddeyi $\mathfrak{m}$'ye uygulayın. Her asal $\mathfrak{m}$'nin içindedir, dolayısıyla $\mathfrak{m}$, $(x_1, \dots, x_d)$'yi içeren biricik asaldır ve bu idealin radikali $\mathfrak{m}$'dir.
:::

::: lean thm:kpit-converse
:::

İspat, @fig:kpit-converse içindeki resmin gösterdiği gibi, her $x_i$'yi asaldan kaçınmayla seçer. 1. madde, $\mathfrak{p}$'nin $(x_1, \dots, x_n)$'nin radikali olduğunu söylemez. @sec:kpit-examples kısmındaki burulmuş kübikte olduğu gibi, onun üzerinde başka asallar da minimal olabilir. 2. maddenin elemanları bir parametre sistemidir; bu kavramı Bölüm 9 inceler.

::: figure fig:kpit-converse {fig=a7-kpit-converse width=0.9}
$k[x, y, z]$ içinde, yüksekliği $3$ olan $\mathfrak{p} = (x, y, z)$ için üreteçleri birer birer seçmek. Birinci eleman $x_1 = x$ bir düzlem belirler. İkincisi $x_2 = y$, $(x)$ minimal asalından kaçınır ve bir doğru belirler. Üçüncüsü $x_3 = z$, $(x, y)$'den kaçınır ve geriye orijini bırakır.
:::

@thm:kpit-height ile birlikte teorem, yüksekliği zincirler olmadan betimler. Bir Noether halkasında bir $\mathfrak{p}$ asalının yüksekliği, $\mathfrak{p}$'nin $n$ üreteci olan bir ideal üzerinde minimal olduğu en küçük $n$'dir.

::: check chk:kpit-converse
1. $k[x, y]$ içinde $(x, y)$ asalının yüksekliği $2$'dir. $x_1 = x$, $x_2 = x + y^2$ ispatta geçerli bir seçim midir?
2. $\mathfrak{p} = (x, y)$ için ispatta $x_1 = x$'ten sonra $x_2 = x^2$ gelebilir mi? Neden gelemez?
:::
