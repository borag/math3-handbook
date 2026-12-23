---
title: "Bir siklotomik cismin tam sayılar halkası"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/02-cyfd-integers.md
source_hash: "dacdbf55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kummer, elemanlarını yazmak kolay olduğu için $\mathbb{Z}[\zeta_n]$ içinde hesap yaptı. $\mathbb{Q}(\zeta_n)$'nin tam sayılar halkası baştan daha büyük olabilirdi. Kuadratik cisimlerde $d \equiv 1 \pmod 4$ olduğunda $\mathbb{Z}[\sqrt d]$ halkası fazla küçüktür ve Bölüm 2'de kuvvetlerden oluşan bir tabanı olmayan kübik bir cisim gördük. $n = p$ asal olduğunda eşitliği @ex:nrmd-cyclotomic örneğinde ispatladık. Şimdi, Bölüm 1, 2 ve 4'ün söz verdiği gibi, onu her $n$ için ispatlıyoruz.

## Hangi cisimler var

$\mathbb{Q}(\zeta_n)$ cisminin $\mathbb{Q}$ üzerindeki derecesi $\varphi(n)$'dir (A5, @thm:cycl-irreducible). $n = 1$ ve $n = 2$ için $\mathbb{Q}$'dur. Tek sayı olan bir $s$ ile $n = 2s$ ise $-\zeta_s$'nin mertebesi $2s$'dir, dolayısıyla $\mathbb{Q}(\zeta_{2s}) = \mathbb{Q}(\zeta_s)$ ve ayrıca $\mathbb{Z}[\zeta_{2s}] = \mathbb{Z}[\zeta_s]$ olur. Demek ki $n \equiv 2 \pmod 4$ sayılarını dışarıda bırakabiliriz. Öteki $n$'ler farklı cisimler verir, çünkü @ex:nfld-cyclotomic-w gereğince $\mathbb{Q}(\zeta_n)$'deki birim köklerin sayısı çift $n$ için $n$, tek sayı olan $n$ için $2n$'dir.

## Asal kuvvetleri

$q = p^k$, bir asalın $q > 2$ olan bir kuvveti olsun ve $m = \varphi(q) = p^{k-1}(p - 1)$ olsun. $\zeta_q$'nun minimal polinomu şudur:
$$ \Phi_q(x) = \Phi_p\bigl(x^{q/p}\bigr) = 1 + x^{q/p} + x^{2q/p} + \dots + x^{(p-1)q/p} . $$

::: lemma lem:cyfd-lambda ($p$'nin üstündeki asal)
$\lambda = 1 - \zeta_q$ olsun. O zaman $\operatorname{N}(\lambda) = p$'dir ve $\mathbb{Q}(\zeta_q)$'nun tam sayılar halkasında $(p) = (\lambda)^m$ olur. Demek ki $p$ tam dallanır ve $(\lambda)$, $p$'nin üstündeki biricik asaldır. Kalan sınıfı cismi $\mathbb{F}_p$'dir.
:::

::: proof
$\lambda$'nın normu, $1 \leq a < q$ ve $p \nmid a$ olan $1 - \zeta_q^a$ eşleniklerinin çarpımıdır. Bu, $\Phi_q(1) = p$'dir. Böyle bir $a$ için $ab \equiv 1 \pmod q$ olan bir $b \geq 1$ seçin. O zaman şunlar elde edilir:
$$ \frac{1 - \zeta_q^a}{1 - \zeta_q} = 1 + \zeta_q + \dots + \zeta_q^{a-1} , \qquad \frac{1 - \zeta_q}{1 - \zeta_q^a} = \frac{1 - \zeta_q^{ab}}{1 - \zeta_q^a} = 1 + \zeta_q^a + \dots + \zeta_q^{a(b-1)} . $$ {#eq:cyfd-ratio}
Demek ki oranın kendisi de tersi de tam sayıdır ve oran bir birimdir. Dolayısıyla $p$, bir birim ile $\lambda^m$'nin çarpımıdır ve $(p) = (\lambda)^m$ olur. Derece $m$'dir, dolayısıyla $\sum e_i f_i = m$ (@thm:ramk-fundamental) yalnızca $e = m$ ve $f = 1$ olan tek bir asala yer bırakır.
:::

::: lean lem:cyfd-lambda
:::

::: proposition prop:cyfd-prime-power (Bir asal kuvveti için tam sayılar)
$\mathbb{Q}(\zeta_q)$'nun tam sayılar halkası $\mathbb{Z}[\zeta_q]$'dur ve diskriminant, $\pm$ işaretiyle, $p$'nin bir kuvvetidir.
:::

::: proof
Önce $1, \zeta_q, \dots, \zeta_q^{m-1}$'in $D$ diskriminantına bakarız. @prop:nrmd-power-basis gereğince $\pm\operatorname{N}(\Phi_q'(\zeta_q))$'dur. $h(x) = x^{q/p} - 1$ olmak üzere $x^q - 1 = \Phi_q(x)h(x)$ eşitliğinin türevini alır ve $x = \zeta_q$ koyarız. Bu, $q\zeta_q^{q-1} = \Phi_q'(\zeta_q)h(\zeta_q)$ verir. Üç çarpanın hepsi tam sayıdır, dolayısıyla $\operatorname{N}(\Phi_q'(\zeta_q))$, $\operatorname{N}(q) = q^m$'yi böler. Demek ki $D$, $\pm$ işaretiyle, $p$'nin bir kuvvetidir. @thm:nrmd-index gereğince $\mathbb{Z}[\zeta_q]$'nun tam sayılar halkasındaki indeksinin karesi $D$'yi böler, dolayısıyla indeks $p$'nin bir kuvvetidir.

Şimdi $p$'nin indeksi bölmediğini gösteriyoruz. $\mathbb{Z}[\zeta_q]$ halkası aynı zamanda $\mathbb{Z}[\zeta_q - 1]$'dir ve $\zeta_q - 1$'in minimal polinomu $g(x) = \Phi_q(x + 1)$'dir. $p$ modülünde $\Phi_q(x) \cdot (x - 1)^{q/p} = (x - 1)^q$'dur, dolayısıyla $\Phi_q(x) \equiv (x - 1)^m$ ve $g(x) \equiv x^m$ olur. Sabit terim $g(0) = \Phi_q(1) = p$'dir. Demek ki $g$, $p$ asalında bir Eisenstein polinomudur ve @lem:nrmd-eisenstein gereğince $p$ indeksi bölmez. İndeks $1$'dir.
:::

::: lean prop:cyfd-prime-power
:::

## Genel durum

Asal kuvvetlerinden bütün $n$'lere geçiş, diskriminantları aralarında asal olan iki cismin bileşik cismini kullanır.

::: theorem thm:cyfd-integers (Siklotomik cisimlerin tam sayıları)
Her $n \geq 1$ için $\mathbb{Q}(\zeta_n)$'nin tam sayılar halkası $\mathbb{Z}[\zeta_n]$'dir ve $1, \zeta_n, \dots, \zeta_n^{\varphi(n)-1}$ sayıları bir tam tabandır. Diskriminantı yalnızca $n$'yi bölen asallar bölebilir.
:::

::: proof
$n$'yi bölen asalların sayısı üzerinden tümevarım kullanırız. $n = 1$ ve $n = 2$ için halka $\mathbb{Z}$'dir. Bir $n > 2$ asal kuvveti için iddia @prop:cyfd-prime-power önermesidir. Şimdi, $q = p^k > 1$ bir asal kuvveti, $p \nmid s$ ve $s > 1$ olmak üzere $n = qs$ olsun. $K = \mathbb{Q}(\zeta_q)$ ve $L = \mathbb{Q}(\zeta_s)$ olsun.

A5, @prop:cycl-compositum gereğince $KL$ bileşik cismi $\mathbb{Q}(\zeta_n)$'dir. Derecesi, derecelerin çarpımı olan $\varphi(n) = \varphi(q)\varphi(s)$'dir. $K$'nin diskriminantı, $\pm$ işaretiyle, $p$'nin bir kuvveti ya da $1$'dir ve tümevarımla $L$'nin diskriminantının yalnızca $s$'nin asal çarpanları vardır. Demek ki iki diskriminant aralarında asaldır. @thm:nrmd-composite gereğince $\zeta_q^i\zeta_s^j$ çarpımları $\mathbb{Q}(\zeta_n)$'nin bir tam tabanıdır ve diskriminant $d_K^{\varphi(s)}d_L^{\varphi(q)}$'dur. Asal çarpanları $n$'yi böler. Her $\zeta_q^i\zeta_s^j$ çarpımı $\zeta_n$'nin bir kuvvetidir, dolayısıyla tam sayılar halkası $\mathbb{Z}[\zeta_n]$'nin içindedir. Öteki kapsama açıktır, çünkü $\zeta_n$ bir tam sayıdır. $i < \varphi(n)$ olan $\zeta_n^i$ kuvvetleri, $\Phi_n$ monik olduğundan, $\mathbb{Z}[\zeta_n]$ grubunu üretir ve doğrusal bağımsızdır.
:::

::: lean thm:cyfd-integers
:::

Demek ki $\mathbb{Q}(\zeta_n)$'nin her $n$ için kuvvetlerden oluşan bir tam tabanı vardır. İspat, diskriminant için bir formül de verir.

::: proposition prop:cyfd-discriminant (Bir siklotomik cismin diskriminantı)
$n \geq 3$ için $\mathbb{Q}(\zeta_n)$'nin diskriminantı şudur:
$$ d = (-1)^{\varphi(n)/2} \, \frac{n^{\varphi(n)}}{\prod_{p \mid n} p^{\varphi(n)/(p-1)}} , $$ {#eq:cyfd-discriminant}
burada çarpım $n$'yi bölen asallar üzerindendir.
:::

::: lean prop:cyfd-discriminant
:::

@exr:cyfd-discriminant ispatı ister. İşaret için, $n \geq 3$ iken $\mathbb{Q}(\zeta_n)$'nin gerçek bir gömmesi olmadığına, dolayısıyla $r_2 = \varphi(n)/2$ olduğuna dikkat edin; işareti @prop:nrmd-sign verir. $n = 1$ ve $n = 2$ için diskriminant $1$'dir.

::: example ex:cyfd-discriminants (Küçük siklotomik cisimler)
| $n$ | $\varphi(n)$ | formül | diskriminant |
|---|---|---|---|
| $5$ | $4$ | $5^4/5$ | $125$ |
| $7$ | $6$ | $-7^6/7$ | $-16\,807$ |
| $8$ | $4$ | $8^4/2^4$ | $256$ |
| $9$ | $6$ | $-9^6/3^3$ | $-19\,683$ |
| $12$ | $4$ | $12^4/(2^4 \cdot 3^2)$ | $144$ |

$n = 12$ için cisim, $\mathbb{Q}(i)$ ile $\mathbb{Q}(\sqrt{-3})$'ün bileşik cismidir. Diskriminantlar $-4$ ve $-3$'tür ve $(-4)^2(-3)^2 = 144$ olur. $n = 6$ için formül $-6^2/(2^2 \cdot 3) = -3$ verir. Bu, olması gerektiği gibi, $\mathbb{Q}(\zeta_3)$'ün diskriminantıdır.
:::

::: corollary cor:cyfd-ramified (Dallanan asallar)
$n \not\equiv 2 \pmod 4$ olsun. Bir $p$ asalı $\mathbb{Q}(\zeta_n)$'de ancak ve ancak $p$, $n$'yi bölüyorsa dallanır.
:::

::: proof
$p \nmid n$ ise @thm:ramk-cyclotomic gereğince $p$ dallanmamıştır. $p \mid n$ olsun ve $q$, $p$'nin $n$'yi bölen en büyük kuvveti olsun. Varsayım gereğince $q > 2$'dir, dolayısıyla $\varphi(q) > 1$ olur. $p$ asalı $\mathbb{Q}(\zeta_q)$'da tam dallanır, dolayısıyla @eq:ramk-tower-ef gereğince $\mathbb{Q}(\zeta_n)$'de dallanır.
:::

::: lean cor:cyfd-ramified
:::

Bölümün geri kalanında $1, \zeta, \dots, \zeta^{p-2}$'den başka bir tam taban bazen daha iyidir. $p$ tek sayı ve $\zeta = \zeta_p$ iken $\zeta$'nın $p$ tane kuvveti arasındaki biricik bağıntı, bir çarpan farkıyla, $1 + \zeta + \dots + \zeta^{p-1} = 0$'dır.

::: lemma lem:cyfd-basis (Herhangi $p - 1$ kuvvet) {lean="none: the proof that any p minus 1 of the powers of a root of unity form a basis needs a determinant computation that Mathlib does not have"}
$1, \zeta, \dots, \zeta^{p-1}$ sayılarının herhangi $p - 1$ tanesi $\mathbb{Q}(\zeta_p)$'nin bir tam tabanıdır. $a_i$ tam sayılarıyla bir $\sum_{i=0}^{p-1} a_i\zeta^i$ toplamı $\mathbb{Z}[\zeta]$ içinde $p$'ye bölünüyorsa ve $a_i$'lerden biri $0$ ise $p$ bütün $a_i$'leri böler.
:::

::: proof
Eksik olan kuvvet, ötekilerin toplamının eksi işaretlisidir. Demek ki seçilen $p - 1$ sayı, rankı $p - 1$ olan serbest $\mathbb{Z}[\zeta]$ grubunu üretir. Demek ki bir tabandırlar. Bir eleman ancak ve ancak bir tam tabandaki bütün koordinatları $p$'ye bölünüyorsa $p$'ye bölünür. $a_i$ katsayısı $0$ olan kuvveti içermeyen tabanı kullanırız.
:::

::: check chk:cyfd-integers
1. $\mathbb{Q}(\zeta_{16})$'nın ve $\mathbb{Q}(\zeta_{20})$'nin diskriminantını bulun.
2. $\frac{1 + \sqrt5}{2}$, $\mathbb{Z}[\zeta_5]$'in içinde midir? Onu $\zeta_5$'in kuvvetlerinin bir toplamı olarak yazın.
3. $\mathbb{Z}[\zeta_5]$ içinde $1 + \zeta + \zeta^2 + \zeta^3 + \zeta^4$ sayısı $5$'e bölünür, ama katsayıları bölünmez. Bu neden @lem:cyfd-basis ile çelişmez?
:::
