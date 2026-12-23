---
title: "λ-tanımlanabilir fonksiyonlar"
source: content/F5-computability/05-lambda-calculus/06-lcalc-equivalence.md
source_hash: "b8b40d42"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda, λ-terimlerinin Church sayıları üzerinde hesapladığı fonksiyonlar ile kısmi özyinelemeli fonksiyonların aynı olduğunu ispatlıyoruz. Bir $n = (n_1, \dots, n_k)$ demeti için $F c_n$ yazarız. Bu, $F c_{n_1} \cdots c_{n_k}$ anlamına gelir.

::: definition def:lcalc-definable (λ-tanımlanabilir fonksiyon)
Bir $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonu için, her $n \in \mathbb{N}^k$ için aşağıdakileri sağlayan kapalı bir $F$ terimi varsa $f$'ye **λ-tanımlanabilir** (λ-definable) denir:

1. $f(n) = m$ ise $F c_n =_\beta c_m$;
2. $f(n)$ tanımsız ise $F c_n$ teriminin β-normal biçimi yoktur.
:::

::: lean def:lcalc-definable
:::

$\lambda x_1 \cdots x_j.\, (\lambda u.\, M) N R_1 \cdots R_l$ teriminin *baş redeksi* $(\lambda u.\, M) N$'dir. Bu, en soldaki en dıştaki redekstir ve başka bir redeks üzerindeki bir adım onu baş redeks olarak bırakır.

::: lemma lem:lcalc-head (Baş adımları) {lean="none: the proof is long and is left to a later pass"}
$P \twoheadrightarrow_\beta \lambda x y.\, y$ ise normal sıra $P A B$ terimini $B$'ye götürür.
:::

::: proof
$P$'den $\lambda x y.\, y$'ye giden standart bir indirgeme alın. Baş redeks olduğu sürece her adım onu indirger: aksi hâlde o redeks sona kadar kalırdı ve $\lambda x y.\, y$ teriminde redeks yoktur. $\lambda x_1 \cdots x_j.\, z R_1 \cdots R_l$ terimi yalnızca aynı biçimdeki terimlere indirgenir. Böylece baş adımları $P$'yi $\lambda x y.\, y$'ye götürür.

Baş adımları $P$'yi $\lambda x_1 \cdots x_j.\, x_j$ terimine götürüyorsa baş adımlarının $P A_1 \cdots A_j$ terimini $A_j$'ye götürdüğünü, adım sayısı ve $j$ üzerinden tümevarımla gösteririz. Hiç adım yoksa $j$ baş adımı $A_j$'yi verir. $P$ bir soyutlama değilse onun baş redeksi $P A_1 \cdots A_j$ teriminin baş redeksidir. $P = \lambda x_1.\, P_1$ ise $P A_1 \cdots A_j$ terimi $P_1[A_1/x_1]\, A_2 \cdots A_j$ terimine adım atar. $P_1$'in her baş adımı, @prop:lcalc-substitution gereğince $P_1[A_1/x_1]$ için bir baş adımı verir, dolayısıyla tümevarım uygulanır. Normal sıra baş adımları atar ve bu lemmayı ispatlar.
:::

::: proposition prop:lcalc-recursive-definable (Özyinelemeli fonksiyonlar λ-tanımlanabilirdir) {lean="none: the proof needs the arithmetic on numerals and the predecessor, which this library has not stated yet"}
Her kısmi özyinelemeli fonksiyon λ-tanımlanabilirdir.
:::

::: proof
*Adım 1: ilkel özyinelemeli fonksiyonlar.* @def:prec-primitive-recursive üzerinden tümevarımla, her ilkel özyinelemeli $f$ için $F c_n =_\beta c_{f(n)}$ eşitliğini bütün $n$ değerlerinde sağlayan kapalı bir $F$ terimi bulunduğunu ispatlarız. Sıfır fonksiyonu $\lambda x.\, c_0$, ardıl fonksiyonu $\mathsf{succ}$ ve $\operatorname{proj}^k_i$ fonksiyonu $\lambda x_1 \cdots x_k.\, x_i$'dir. Bir $g \circ (f_1, \dots, f_l)$ bileşkesi için $\lambda x.\, G (F_1 x) \cdots (F_l x)$ terimini alın. Burada $x$, $x_1, \dots, x_k$ yerine geçer. $h(x, 0) = f(x)$ ve $h(x, y + 1) = g(x, y, h(x, y))$ ile verilen $h$ için, öncül fonksiyonunda olduğu gibi ikililer üzerinde yineleyin:
$$ H = \lambda x y.\, \mathsf{snd}\, \bigl( y\, (\lambda p.\, \mathsf{pair}\, (\mathsf{succ}\, (\mathsf{fst}\, p))\, (G x (\mathsf{fst}\, p) (\mathsf{snd}\, p)))\, (\mathsf{pair}\, c_0 (F x)) \bigr). $$
$y$ üzerinden tümevarımla, $y$ kez uygulanan yineleme $\mathsf{pair}\, c_y\, c_{h(x, y)}$ ile β-eşittir, dolayısıyla $H c_x c_y =_\beta c_{h(x, y)}$ olur. $x$ yoksa ve $h(0) = a$ ise $F x$ yerine $c_a$ koyun.

*Adım 2: tek bir arama.* $f$ kısmi özyinelemeli olsun. @prop:murec-one-mu gereğince $f(x) \simeq u(\mu s \, [\, g(x, s) = 0 \,])$ olacak şekilde ilkel özyinelemeli $g$ ve $u$ vardır. $G$ ve $U$, Adım 1'den bunlara karşılık gelen terimler olsun ve
$$ Q_x = \lambda h s.\, \mathsf{if}\, (\mathsf{iszero}\, (G x s))\, (U s)\, (h\, (\mathsf{succ}\, s)), \qquad F = \lambda x.\, \Theta\, Q_x\, c_0, $$ {#eq:lcalc-search}
olsun. Burada $\Theta$, @prop:lcalc-y-combinator içindeki terimdir. @prop:lcalc-y-combinator gereğince $\Theta Q_x S =_\beta \mathsf{if}\, (\mathsf{iszero}\, (G x S))\, (U S)\, (\Theta Q_x (\mathsf{succ}\, S))$ olur. $s_0$, $g(x, s) = 0$ olan en küçük $s$ ise $s \le s_0$ üzerinden tümevarımla $F c_x =_\beta \Theta Q_x c_s$ olur ve böylece $F c_x =_\beta U c_{s_0} =_\beta c_{f(x)}$ bulunur.

Böyle bir $s$ yoksa $S =_\beta c_s$ olmak üzere $\Theta Q_x S$ teriminden normal sırayı izleyin. Baş adımları $\Theta$, $Q_x$, $\mathsf{if}$ ve $\mathsf{iszero}$ terimlerini açar ve $P = G x S\, (\lambda z.\, \mathsf{false})\, \mathsf{true}$ olmak üzere $P\, (U S)\, (\Theta Q_x (\mathsf{succ}\, S))$ terimine ulaşır. $g(x, s) \ne 0$ olduğundan @thm:lcalc-unique-normal-form teoreminin 3. maddesi gereğince $P \twoheadrightarrow_\beta \mathsf{false}$ olur. Böylece @lem:lcalc-head gereğince normal sıra $\Theta Q_x (\mathsf{succ}\, S)$ terimine devam eder. Bu hiç bitmez, dolayısıyla @thm:lcalc-standardization gereğince $F c_x$ teriminin normal biçimi yoktur.
:::

::: theorem thm:lcalc-equivalence (λ-tanımlanabilir olmak kısmi özyinelemeli olmaktır) {lean="none: the proof needs that recursive functions are lambda definable and a coding of terms, which this library has not stated yet"}
Bir $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonu ancak ve ancak kısmi özyinelemeli ise λ-tanımlanabilirdir. Yani λ-tanımlanabilir fonksiyonlar, Bölüm 1'deki hesaplanabilir fonksiyonlardır.
:::

::: proof
Bir yön @prop:lcalc-recursive-definable ile gelir. Diğeri için $F$, $f$'yi tanımlasın. de Bruijn terimlerini @prop:prec-coding içindeki dizi koduyla kodlayın: bir $i$ indisini $\operatorname{code}(0, i)$, $\lambda M$ terimini $\operatorname{code}(1, \ulcorner M \urcorner)$ ve $M N$ terimini $\operatorname{code}(2, \ulcorner M \urcorner, \ulcorner N \urcorner)$ ile kodlayın. Parçaların kodları daha küçüktür, dolayısıyla normal sıra adımı, normal biçim testi ve $n \mapsto \ulcorner c_n \urcorner$ dönüşümü, değerler geçmişi özyinelemesiyle (@prop:prec-course-of-values) ilkel özyinelemelidir. Bir bağlayıcının altında yerine koyma, yerini aldığı indisin $k$ derinliğini artırır. Bu yüzden yerine koyma, $N$ sabit parametre olmak üzere, bütün $k \le \ulcorner M \urcorner$ için sonuçların listesini bir seferde hesaplar. Ayrıntıları atlıyoruz.

$r(n, s)$, $F c_n$ teriminden $s$ normal sıra adımından sonra ulaşılan terimin kodu olsun. Normal biçim daha önce gelirse onun kodu olsun. Bu, $s$ üzerinde ilkel özyinelemeyle ilkel özyinelemelidir. $\operatorname{val}(z)$, $z = \ulcorner c_m \urcorner$ olduğunda sınırlı bir aramayla bulunan $m$ sayısı olsun, aksi hâlde $0$ olsun. O zaman
$$ f(n) \simeq \operatorname{val}\bigl( r(n, \mu s \, [\, r(n, s) \text{ normal biçimdedir} \,]) \bigr). $$
$f(n) = m$ ise normal sıra $c_m$ terimine ulaşır ve arama orada durur. $f(n)$ tanımsız ise $F c_n$ teriminin normal biçimi yoktur ve arama hiç durmaz. @thm:murec-equivalence gereğince bu fonksiyonlar hesaplanabilir olanlardır.
:::

Teorem @fig:lcalc-opening içindeki resmi tamamlar.

::: check chk:lcalc-equivalence
1. Tek argümanlı boş fonksiyonu λ-tanımlayan kapalı bir terim verin.
2. $h(x, 0) = x$ ve $h(x, y + 1) = h(x, y) + 1$ için Adım 1'deki $H$ terimini yazın ve hangi fonksiyonu tanımladığını söyleyin.
:::
