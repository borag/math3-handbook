---
title: "Filtrasyonlar ve dereceli cebirler"
source: content/A9-lie-algebras/10-enveloping-pbw/03-pbw-filtrations.md
source_hash: "945a0a99"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En çok p dereceli olmak

Tensör cebirinin bir derecesi vardır: $T(L)$, $T^p(L)$ parçalarının direkt toplamıdır. $xy - yx = [x, y]$ bağıntısı $2$ ve $1$ derecelerini karıştırır, dolayısıyla bir parantez $0$ değilse bu ayrışım $U(L)$'ye geçmez. Geriye kalan, bir elemanın derecesinin en çok $p$ olduğu ifadesidir.

::: definition def:pbw-filtered (Filtrelenmiş cebir)
$1 \in A_0$, $\bigcup_p A_p = A$ ve bütün $p, q \ge 0$ için $A_pA_q \subseteq A_{p+q}$ olacak biçimde $A_0 \subseteq A_1 \subseteq A_2 \subseteq \cdots$ alt uzaylarıyla birlikte verilen bir $A$ cebirine **filtrelenmiş cebir** (filtered algebra) denir. $A_{-1} = 0$ koyarız.
:::

::: lean def:pbw-filtered
:::

$n$ değişkenli polinomlar dereceyle filtrelenir. $A_1(k)$ Weyl cebiri (@def:lmod-weyl-algebra) bir diferansiyel operatörün mertebesiyle, yani içindeki en büyük $\partial$ kuvvetiyle filtrelenir. $U(L)$ için şunu alırız:
$$ U_p(L) = \text{şu çarpımların gerdiği uzay: } \iota(x_1) \cdots \iota(x_q) \text{, burada } q \le p \text{ ve } x_i \in L . $$ {#eq:pbw-filtration}
Bu, $T^0(L) \oplus \dots \oplus T^p(L)$'nin görüntüsüdür ve boş çarpım $1$'dir. $T(L)$'nin çarpımı dereceleri toplar, dolayısıyla tanımın koşulları geçerlidir. $U_0(L) = k$ ve $U_1(L) = k + \iota(L)$'dir.

## İlişkili dereceli cebir

Derecesi $p$ olan bir polinomun baş terimi, derecesi $p$'den küçük olan terimleri yok saydığımızda ondan geriye kalandır. Sonraki tanım bunu filtrelenmiş bir cebirde yapar.

::: definition def:pbw-graded (İlişkili dereceli cebir) {lean="none: Mathlib has no associated graded algebra of a filtered algebra in the book form"}
$A$ filtrelenmiş bir cebir olsun. $a \in A_p$ ve $b \in A_q$ olmak üzere şu cebire $A$'nın **ilişkili dereceli cebir**i (associated graded algebra) denir:
$$ \operatorname{gr} A = \bigoplus_{p \ge 0} A_p/A_{p-1} \quad \text{burada} \quad (a + A_{p-1})(b + A_{q-1}) = ab + A_{p+q-1} $$
$A_p/A_{p-1}$ için $\operatorname{gr}_p A$ yazarız.
:::

Çarpım iyi tanımlıdır: $a$, $A_{p-1}$'in bir elemanı kadar değişirse $ab$, $A_{p-1}A_q \subseteq A_{p+q-1}$'in bir elemanı kadar değişir; aynısı $b$ için de geçerlidir. $A$'nın çarpımı birleşmeli olduğundan bu çarpım da birleşmelidir ve birim elemanı $1$'in $A_0$'daki sınıfıdır. Boyutlar sonluysa
$$ \dim A_p = \sum_{q=0}^{p} \dim \operatorname{gr}_q A . $$ {#eq:pbw-gr-dim}
Demek ki $\operatorname{gr} A$'nın büyüklüğü $A$'nınkiyle aynıdır, ama çarpımı yalnızca baş terimleri tutar.

::: example ex:pbw-weyl-graded (Weyl cebirinin dereceli cebiri)
$k$'nin karakteristiği $0$ olsun. $A = A_1(k)$'de $x^i\partial^j$ operatörleri bir taban oluşturur. Gerçekten, $D = \sum_j g_j(x)\partial^j$ sıfırdan farklı bir operatör ve $j$, $g_j \neq 0$ olan en küçük indis olsun. O zaman $D(x^j) = j!\, g_j \neq 0$'dır. Demek ki $A_p$'nin tabanı, $j \le p$ olan $x^i\partial^j$'lerdir. $\partial x - x\partial = 1 \in A_0$ olduğundan $\partial$'nın $\operatorname{gr}_1 A$'daki $\xi$ sınıfı $x$ ile değişmelidir. Demek ki $\operatorname{gr} A = k[x, \xi]$'dir. $A$ cebiri değişmeli değildir, ama $\operatorname{gr} A$ bir polinom halkasıdır.
:::

Aynısı $U(L)$ için de olur, çünkü iki elemanın parantezinin derecesi çarpımlarınınkinden küçüktür.

::: proposition prop:pbw-surjection (Polinomlardan dereceli cebirin üzerine) {lean="none: needs the associated graded algebra of the enveloping algebra, which Mathlib does not have"}
$L$ bir Lie cebiri olsun ve $\operatorname{gr} U(L)$, @eq:pbw-filtration filtrasyonundan gelsin.

1. $\operatorname{gr} U(L)$ cebiri değişmelidir ve onu $\iota(x)$ elemanlarının $\operatorname{gr}_1 U(L)$'deki sınıfları üretir.
2. $x \in L$'yi $\iota(x)$'in $\operatorname{gr}_1 U(L)$'deki sınıfına gönderen tek bir $\varphi \colon S(L) \to \operatorname{gr} U(L)$ cebir homomorfizması vardır. Bu, her $p$ için $S^p(L)$'yi $\operatorname{gr}_p U(L)$'nin üzerine gönderir.
:::

::: proof
1. $\bar x$, $\iota(x)$'in $\operatorname{gr}_1 U(L)$'deki sınıfı olsun. @eq:pbw-filtration gereğince $U_p(L)$'yi, $U_{p-1}(L)$ ile $\iota(x_1) \cdots \iota(x_p)$ çarpımları gerer. Böyle bir çarpımın $\operatorname{gr}_p U(L)$'deki sınıfı $\bar x_1 \cdots \bar x_p$'dir. Demek ki $\bar x$ sınıfları cebiri üretir. Şimdi $\iota(x)\iota(y) - \iota(y)\iota(x) = \iota([x, y])$, $U_1(L)$'dedir, dolayısıyla $\operatorname{gr}_2 U(L) = U_2(L)/U_1(L)$'deki sınıfı $0$'dır. Bu, $\bar x\bar y = \bar y\bar x$ demektir. Üreteçler birbiriyle değişmelidir, dolayısıyla cebir değişmelidir.
2. $x \mapsto \bar x$ dönüşümü doğrusaldır ve değişmeli bir cebire gider. @thm:talg-polynomials teoreminin birinci iddiası gereğince $S(L)$ üzerinde tek bir $\varphi$ homomorfizmasına genişler. Bu, $x_1 \cdots x_p$'yi $\bar x_1 \cdots \bar x_p$'ye gönderir ve 1. madde gereğince bu elemanlar $\operatorname{gr}_p U(L)$'yi gerer.
:::

::: example ex:pbw-upper-bound (Boyutlar için bir üst sınır)
$\dim L = n$ olsun. O zaman @thm:talg-polynomials gereğince $\dim S^p(L) = \binom{n+p-1}{p}$'dir. Demek ki önerme ve @eq:pbw-gr-dim şunu verir:
$$ \dim U_p(L) \le \sum_{q=0}^{p} \binom{n+q-1}{q} = \binom{n+p}{p} . $$
$\mathfrak{sl}_2$ için $n = 3$'tür ve $p = 0, 1, 2, 3$ için sınırlar $1$, $4$, $10$, $20$'dir. @fig:pbw-filtration içindeki resim, bu uzayları geren tek terimlileri gösterir. Sonraki kısım, sınırların boyutlara eşit olduğunu gösterir.
:::

::: figure fig:pbw-filtration {fig=a9-pbw-filtration width=0.95}
$U(\mathfrak{sl}_2)$'nin filtrasyonunun, biri ötekinin içinde olan ilk dört parçası. Her çerçeve, içinde yeni olan tek terimlileri gösterir: bunlardan $1$, $3$, $6$ ve $10$ tane vardır. Demek ki parçaları $1$, $4$, $10$ ve $20$ tek terimli gerer.
:::

## Baş terimler ve sıfır bölenler

Dereceli cebirler özellikleri aktarmaya yardım eder. $A$ filtrelenmiş bir cebir olsun. $A$'daki $a \neq 0$ için $p$, $a \in A_p$ olan en küçük indis olsun. $a$'nın $\operatorname{gr}_p A$'daki sınıfı $0$ değildir. $p$'ye $a$'nın derecesi, bu sınıfa da $\operatorname{lt}(a)$ baş terimi deriz.

::: lemma lem:pbw-leading (Baş terimler çarpılır) {lean="none: needs the associated graded algebra of the enveloping algebra, which Mathlib does not have"}
$A$, $\operatorname{gr} A$'nın sıfır böleni olmayacak biçimde filtrelenmiş bir cebir olsun. O zaman $A$'nın sıfır böleni yoktur. $A$'daki $a, b \neq 0$ için $\deg(ab) = \deg a + \deg b$ ve $\operatorname{lt}(ab) = \operatorname{lt}(a)\operatorname{lt}(b)$'dir.
:::

::: proof
$a$'nın derecesi $p$ ve $b$'nin derecesi $q$ olsun. O zaman $ab \in A_{p+q}$'dur ve $\operatorname{gr}_{p+q} A$'daki sınıfı $\operatorname{lt}(a)\operatorname{lt}(b) \neq 0$'dır. Demek ki $ab \notin A_{p+q-1}$'dir. Bu, $ab \neq 0$ olduğunu, derecesinin $p + q$ olduğunu ve baş teriminin ne olduğunu gösterir.
:::

@ex:pbw-weyl-graded gereğince karakteristik $0$'da Weyl cebirinin sıfır böleni yoktur. $U(L)$ için önce $\operatorname{gr} U(L)$'yi bilmemiz gerekir.

::: check chk:pbw-filtrations
1. $L$, @ex:pbw-affine örneğindeki gibi olsun. $\operatorname{gr} U(L)$, $k[\bar x, \bar y]$ ise, $xy - yx - y + 2yx^2$'nin $\operatorname{gr} U(L)$'deki baş terimini $\bar x$ ve $\bar y$'nin bir polinomu olarak bulun.
2. @ex:pbw-upper-bound, $\mathfrak{sl}_3$ ve $p = 1, 2$ için hangi sınırları verir?
3. $A_0 = k$ ve $p \ge 1$ için $A_p = A$ olmak üzere $A = k[t]/(t^2)$ olsun. $\operatorname{gr} A$'yı bulun.
:::
