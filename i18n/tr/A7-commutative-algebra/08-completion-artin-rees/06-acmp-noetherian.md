---
title: "Tamlamalar Noether halkasıdır"
source: content/A7-commutative-algebra/08-completion-artin-rees/06-acmp-noetherian.md
source_hash: "5e46f3f3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\hat{A}$ halkası $A$'dan çok daha büyük olabilir: $\mathbb{Z}_p$ ve $k[[x]]$, sonlu bir $k$ için bile, sayılamazdır. İdealleri yine de, $A$ Noether halkası olduğunda, sonlu üreteçlidir. İspat, A4'teki taban teoreminin ispatının baş terimlere baktığı gibi, elemanların en düşük terimlerine bakar.

## İlişkili dereceli halka

Bir $R$ halkasının bir $\mathfrak{a}$ ideali için ardışık kuvvetlerin bölüm modülleri şu dereceli halkayı oluşturur:
$$ \operatorname{gr}_{\mathfrak{a}}(R) = \bigoplus_{n \ge 0} \mathfrak{a}^n/\mathfrak{a}^{n+1} . $$ {#eq:acmp-graded}
$a \in \mathfrak{a}^m$ ve $b \in \mathfrak{a}^n$'nin sınıflarının çarpımı, $ab$'nin $\mathfrak{a}^{m+n}/\mathfrak{a}^{m+n+1}$ içindeki sınıfıdır. $a$ ve $b$'nin seçimine bağlı değildir. $f \notin \mathfrak{a}^{d+1}$ olan bir $f \in \mathfrak{a}^d$ elemanının başlangıç formu $\operatorname{in}(f)$, onun $d$. derecedeki sınıfıdır. $R = k[x, y]$ ve $\mathfrak{a} = (x, y)$ için halka yine $k[x, y]$'dir ve $\operatorname{in}(f)$, derecesi en düşük olan terimlerden oluşur. Bölüm 9 bu halkayı inceler.

::: lemma lem:acmp-graded (Dereceli halkadan halkaya)
$\mathfrak{a}$, bir $R$ halkasının, $R$'nin $\mathfrak{a}$-adik tam olduğu bir ideali olsun. $\operatorname{gr}_{\mathfrak{a}}(R)$ Noether halkası ise $R$ Noether halkasıdır.
:::

::: proof
$J \neq 0$, $R$'nin bir ideali olsun. Tam olmaktan dolayı $\bigcap \mathfrak{a}^n = 0$'dır, dolayısıyla sıfırdan farklı her $f \in J$'nin bir başlangıç formu vardır. $\operatorname{gr}_{\mathfrak{a}}(R)$ Noether halkası olduğundan, bütün bu formların ürettiği ideal, bunların sonlu sayıda olanı tarafından, $f_i \in J$ olmak üzere $\operatorname{in}(f_1), \dots, \operatorname{in}(f_s)$ tarafından üretilir. $d_i$, $\operatorname{in}(f_i)$'nin derecesi olsun ve $j < 0$ için $\mathfrak{a}^j = R$ koyun. $J = (f_1, \dots, f_s)$ olduğunu gösteririz.

Önce $g \in J \cap \mathfrak{a}^n$ olsun. $g$'nin $n$. derecedeki sınıfı $0$ ya da $\operatorname{in}(g)$'dir. Demek ki bir $\sum c_i \operatorname{in}(f_i)$ toplamıdır; burada $c_i$'nin derecesini $n - d_i$ alabiliriz, $n < d_i$ ise $c_i = 0$ olur. $c_i$'yi, $n < d_i$ ise $u_i = 0$ olmak üzere, $u_i \in \mathfrak{a}^{n - d_i}$'ye kaldırarak şunu elde ederiz:
$$ g - \sum_i u_i f_i \in J \cap \mathfrak{a}^{n+1} . $$ {#eq:acmp-correct}

Şimdi $f \in J$ olsun. $g_0 = f \in \mathfrak{a}^0$ ile başlayın ve @eq:acmp-correct bağıntısını $n = 0, 1, 2, \dots$ için uygulayın. Bu, $g_{n+1} = g_n - \sum_i u_{i,n} f_i \in \mathfrak{a}^{n+1}$ olan $u_{i,n} \in \mathfrak{a}^{n - d_i}$ elemanlarını verir. $R$ tam olduğundan $h_i = \sum_n u_{i,n}$ toplamı yakınsar: $h_i$, $R$'nin şu koşulu sağlayan elemanıdır:
$$ h_i \equiv \sum_{n < m + d_i} u_{i,n} \pmod{\mathfrak{a}^m} \qquad \text{şu değerlerin her biri için: } m \ge 0 . $$
Her $m$ için, $\mathfrak{a}^m$ modülünde $f - \sum_i h_i f_i$ elemanı yeterince büyük her $n$ için $g_n$'ye eşittir, dolayısıyla $\mathfrak{a}^m$ içindedir. O hâlde $f - \sum_i h_i f_i \in \bigcap \mathfrak{a}^m = 0$ olur.
:::

::: lean lem:acmp-graded
:::

::: theorem thm:acmp-noetherian (Tamlamalar Noether halkasıdır)
$A$ bir Noether halkası ve $I$, $A$'nın bir ideali olsun. O zaman $I$-adik tamlama $\hat{A}$ bir Noether halkasıdır.
:::

::: proof
$\mathfrak{a} = I\hat{A}$ olsun. @prop:acmp-complete gereğince $\hat{A}$, $\mathfrak{a}$-adik tamdır ve her $n$ için $\hat{A}/\mathfrak{a}^n \cong A/I^n$ olur. Bu izomorfizmalar uyumludur, dolayısıyla $\mathfrak{a}^n/\mathfrak{a}^{n+1} \cong I^n/I^{n+1}$ ve $\operatorname{gr}_{\mathfrak{a}}(\hat{A}) \cong \operatorname{gr}_I(A)$ olur. $I = (a_1, \dots, a_s)$ olsun. $a_i$'lerin $I/I^2$ içindeki sınıfları $\operatorname{gr}_I(A)$'yı $A/I$ üzerinde bir cebir olarak üretir. Demek ki $\operatorname{gr}_I(A)$, $(A/I)[x_1, \dots, x_s]$'nin bir bölüm halkasıdır. Bu halka Hilbert taban teoremi gereğince Noether halkasıdır (A4, @thm:noeth-hilbert-basis, @cor:noeth-polynomials). Şimdi @lem:acmp-graded, $R = \hat{A}$'ya uygulanır.
:::

::: lean thm:acmp-noetherian
:::

::: corollary cor:acmp-power-series (Kuvvet serisi halkaları Noether halkasıdır)
$A$ bir Noether halkası ise $A[[x_1, \dots, x_n]]$ Noether halkasıdır. Özel olarak her $k$ cismi için $k[[x_1, \dots, x_n]]$ Noether halkasıdır ve $p$-adik tam sayıların $\mathbb{Z}_p$ halkası Noether halkasıdır.
:::

::: proof
@prop:acmp-power-series gereğince $A[[x_1, \dots, x_n]]$ halkası, A4, @cor:noeth-polynomials gereğince Noether halkası olan $A[x_1, \dots, x_n]$'nin bir tamlamasıdır. $\mathbb{Z}_p$ halkası, $\mathbb{Z}$'nin $(p)$'deki tamlamasıdır.
:::

::: lean cor:acmp-power-series
:::

Bir Noether halkasının her tamlaması, bir kuvvet serisi halkasının bir bölüm halkasıdır. $I = (a_1, \dots, a_s)$ olsun. $x_i \mapsto a_i$ olan $A[x_1, \dots, x_s] \to A$ dönüşümü örtendir. Bu, $A$'yı $A[x_1, \dots, x_s]$ üzerinde sonlu üreteçli bir modül yapar ve $(x_1, \dots, x_s)^n A = I^n$ olur. @thm:acmp-exact teoreminin 1. maddesi gereğince tamlama $A[[x_1, \dots, x_s]] \to \hat{A}$ örtendir. Demek ki $\hat{A}$'nın elemanları, $a_1, \dots, a_s$'nin, katsayıları $A$ içinde olan kuvvet serileridir. $A = \mathbb{Z}$ ve $I = (p)$ için bu, $\mathbb{Z}_p \cong \mathbb{Z}[[x]]/(x - p)$ verir (@exr:acmp-zp-power-series).

::: example ex:acmp-graded-z5 (Dereceli halkaları benzer olan iki halka)
$R = \mathbb{Z}_5$ ve $\mathfrak{a} = (5)$ için $\operatorname{gr}_{\mathfrak{a}}(R)$ halkası $\mathbb{F}_5[x]$'tir; burada $x$, $5$'in $\mathfrak{a}/\mathfrak{a}^2$ içindeki sınıfıdır. $\mathfrak{a} = (x)$ ile $\mathbb{F}_5[[x]]$ halkasının dereceli halkası aynıdır. İki halkada da bir eleman, $\mathbb{F}_5$'ten alınan bir basamak dizisidir ve onları yalnızca $\mathbb{Z}_5$ içindeki eldeler ayırt eder. $\mathbb{Z}_5$ içinde $5 \cdot 1 \neq 0$, $\mathbb{F}_5[[x]]$ içinde ise $5 \cdot 1 = 0$ olur. $\mathbb{F}_5[x]$'in homojen elemanlarla üretilen bir ideali $0$ ya da $(x^d)$'dir. @lem:acmp-graded ispatı gereğince $\mathbb{Z}_5$'in sıfırdan farklı bir ideali $(f)$'dir; burada $\operatorname{in}(f)$'nin bir $d$ derecesi vardır. O zaman $5 \nmid u$ ile $f = 5^du$ olur, dolayısıyla $u$ tersinirdir ve ideal $(5^d)$'dir. Aynı biçimde $\mathbb{F}_5[[x]]$'in sıfırdan farklı her ideali $(x^d)$'dir.
:::

::: check chk:acmp-noetherian
1. $\mathfrak{a} = (5)$ ile $\mathbb{Z}$ içinde $f = 50$ için ve $\mathfrak{a} = (x, y)$ ile $k[x, y]$ içinde $f = y^2 - x^2 - x^3$ için $\operatorname{in}(f)$'yi bulun.
2. Sıfırdan farklı $f$ ve $g$ için $\operatorname{in}(f)\operatorname{in}(g)$'nin $0$ olabileceğini gösterin. $A = k[x]/(x^2)$ ve $\mathfrak{a} = (x)$ kullanın.
3. $k[x, y]/(xy)$'nin $(x, y)$'deki tamlaması Noether halkası mıdır? Bir tamlık bölgesi midir?
:::
