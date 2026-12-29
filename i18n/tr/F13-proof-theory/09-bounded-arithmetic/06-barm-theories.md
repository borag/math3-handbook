---
title: Buss'ın teorileri
source: content/F13-proof-theory/09-bounded-arithmetic/06-barm-theories.md
source_hash: "5a80c3cf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

0'dan $x$'e olağan bir tümevarım, $x$ adımlık bir zincirdir. 100 basamaklı bir sayı için hiçbir program onu izleyemez. Şimdi onun yerine, her basamak için bir adımı olan bir zincir koyuyoruz. Bu aksiyom ne kadar daha zayıftır? Aynı formüller için olağan tümevarımdan daha güçlü değildir, bir niceleyici fazlasıyla da daha zayıf değildir.

## Temel teori

İki tür teorinin de temeli aynıdır: @sec:barm-formulas kısmının dilinde bir $\mathsf{BFP}$ teorisi. Bütün aksiyomları açık formüllerdir:

1. bütün sembollerin tanımlayıcı eşitlikleri: izdüşümler, $2x$ ve $c$ için alışılmış olanlar, bir bileşke için $f(\vec{x}) = h(g_1(\vec{x}), \dots, g_m(\vec{x}))$. Gösterim üzerinde sınırlı özyineleme için bunlar $f(\vec{x}, 0) = g(\vec{x})$ ile, $z \ne 0$ ve $v = h(\vec{x}, z, f(\vec{x}, \lfloor z / 2 \rfloor))$ için şu iki durumdur: $v \le k(\vec{x}, z)$ ise $f(\vec{x}, z) = v$, değilse $f(\vec{x}, z) = k(\vec{x}, z)$. Öbür temel fonksiyonlar için 2 ve 3'teki yasaları alırız;
2. $0, S, +, \cdot, \le$'nin $\mathbb{N}$'deki yasaları: tam sıralı, en küçük elemanı $0$ olan bir sıralı yarı halkanın yasaları ile $S(x) = x + 1$ ve $x < S(y) \leftrightarrow x \le y$. Sonra $x \le y$ için $x + (y \mathbin{\dot{-}} x) = y$ ve $y \le x$ için $y \mathbin{\dot{-}} x = 0$; $x \bmod 2 \le 1$ olmak üzere $x = 2 \lfloor x / 2 \rfloor + (x \bmod 2)$; ve $y \ne 0$ için $\mathrm{rem}(x, y) < y$ olmak üzere $x = \mathrm{div}(x, y) \cdot y + \mathrm{rem}(x, y)$;
3. uzunluklar için: $|0| = 0$ ve $z \ne 0$ için $|z| = S(|\lfloor z / 2 \rfloor|)$; $0 \mathbin{\#} 1 = 1$ ve $x \ne 0$ için $x \mathbin{\#} 1 = 2 \cdot (\lfloor x / 2 \rfloor \mathbin{\#} 1)$; $x < x \mathbin{\#} 1$; $x \mathbin{\#} 0 = 1$ ve $y \ne 0$ için $x \mathbin{\#} y = (x \mathbin{\#} \lfloor y / 2 \rfloor) \cdot (x \mathbin{\#} 1)$; $x$ ya da $y$ büyüdüğünde $|x|$ ve $x \mathbin{\#} y$ azalmaz;
4. sayıları kesmek için: $\mathrm{sh}(x, x) = 0$; $x$'in ilk $u$ basamağının oluşturduğu $\mathrm{top}(x, u)$ sayısı için $\mathrm{top}(x, 0) = 0$, $u \ge |x|$ için $\mathrm{top}(x, u) = x$ ve $u < |x|$ için $\lfloor \mathrm{top}(x, S(u)) / 2 \rfloor = \mathrm{top}(x, u)$;
5. ikililer için: $y$ ya da $z$ büyüdüğünde $\langle y, z \rangle = (y + z) \cdot (y + z) + y$ azalmaz; $\ell(\langle y, z \rangle) = y$ ve $r(\langle y, z \rangle) = z$.

Bütün aksiyomlar doğal sayılar için doğrudur. Listede bu bölümün ispatlarının kullandıkları vardır ve liste en küçük değildir. $n$ ikilisinden $y + z$, $n$'nin tam sayı karekökü olarak elde edilir, dolayısıyla $\ell$ ve $r$, $\mathsf{FP}$'dedir.

Kırpma burada işe yarar. $\mathsf{BFP}$ teorisi her $f$ sembolü için, $0, S, +, \cdot, \#$ ile yapılmış bir $b_f$ terimiyle, $f(\vec{x}) \le b_f(\vec{x})$'i *ispatlar*. Bunu $f$'nin tanımı üzerinde tümevarımla görürüz. Bir özyineleme için aksiyomlar $f \le g + k$ der, dolayısıyla $b_g + b_k$ iş görür. Bir bileşke için içteki fonksiyonların sınırlarını dıştakinin sınırında yerine koyun. Sınırlar, argümanları büyüdüğünde azalmaz.

::: lemma lem:barm-closure (Niceleyicileri birleştirme) {lean="none: Mathlib has no classes of bounded formulas for this language"}
$i \ge 1$ olsun. $\mathsf{BFP}$'deki denklik farkıyla şunlar geçerlidir.

1. $A$ ve $B$, $\Sigma^b_i$'deyse $A \wedge B$, $A \vee B$ ve $\exists y \le t \, A$ da öyledir. $\Pi^b_i$'de iseler $A \wedge B$, $A \vee B$ ve $\forall y \le t \, A$ da öyledir.
2. $\Sigma^b_i$ formüllerinden $\neg$, $\wedge$, $\vee$, $\rightarrow$ ile yapılan bir formül $\Sigma^b_{i + 1}$'dedir ve $\Pi^b_{i + 1}$'dedir.
:::

::: proof

1. $i$ üzerinde tümevarım kullanırız. $\Pi^b_i$ için iddialar, $\Sigma^b_i$ için olanlardan değillemeyle çıkar. $\exists y \le 0$ gibi, hiçbir şey yapmayan bir niceleyiciyle, $\Sigma^b_i$'deki her formül, $C$, $\Pi^b_{i - 1}$'de olmak üzere $\exists y \le s \, C$ biçimini alır. Şimdi bir sayı, bir tanık ikilisini tutar. $\exists y \le s \, C(y) \, \wedge \, \exists z \le t \, D(z)$ şuna denktir:
$$ \exists u \le \langle s, t \rangle \; \bigl( \ell(u) \le s \wedge r(u) \le t \wedge C(\ell(u)) \wedge D(r(u)) \bigr) . $$
Parantez içindeki parça $\Pi^b_{i - 1}$'dedir: $i = 1$ için açık olduğundan, $i > 1$ için tümevarım hipotezi gereğince. $\vee$ için parantezin içine $(\ell(u) \le s \wedge C(\ell(u))) \vee (r(u) \le t \wedge D(r(u)))$ yazın. Aynısı, $\langle t, b_s(t) \rangle$ sınırıyla, $\exists y \le t \, \exists z \le s(y) \, C(y, z)$ için de yürür, çünkü $s(y) \le b_s(y) \le b_s(t)$'dir.

2. $\Sigma^b_i$ de $\Pi^b_i$ de hem $\Sigma^b_{i + 1}$'in hem $\Pi^b_{i + 1}$'in içindedir. Değillemeleri içeri itin ve 1. maddeyi $i + 1$ için kullanın.
:::

## Basamaklar üzerinde tümevarım

::: definition def:barm-polynomial-induction (Polinom tümevarımı) {lean="none: Nat.binaryRec is the induction principle in Mathlib, and there is no theory with it as a schema"}
Parametreleri olabilen bir $A(x)$ formülü için **polinom tümevarımı** (polynomial induction) şu aksiyomdur:
$$ A(0) \; \wedge \; \forall x \, \bigl( A(\lfloor x / 2 \rfloor) \rightarrow A(x) \bigr) \; \rightarrow \; \forall x \, A(x) . $$ {#eq:barm-pind}
:::

Bu, polinomlar üzerinde değil, ikili basamaklar üzerinde bir tümevarımdır. Doğal sayılar için, güçlü tümevarım gereğince doğrudur, çünkü $x > 0$ için $\lfloor x / 2 \rfloor < x$'tir. 37'ye ulaşmak için, 37'nin ilk basamaklarının oluşturduğu sayılardan geçeriz: $0, 1, 2, 4, 9, 18, 37$. Bunlar 37 değil 6 adımdır (@fig:barm-induction).

::: figure fig:barm-induction {fig=f13-barm-induction width=0.95}
0'dan 37'ye iki yol. Üst sırada, uzunluğu bir olan 37 adım vardır. Alt sırada, ikili tabanda 100101 olan 37'nin her ikili basamağı için bir tane olmak üzere altı adım vardır. Her adım sayıyı iki katına çıkarır, yeni basamak 1 ise bir de ekler.
:::

::: definition def:barm-theories ($\mathsf{S}^i_2$ ve $\mathsf{T}^i_2$ teorileri) {lean="none: Mathlib has no theories of bounded arithmetic"}
$i \ge 1$ olsun. $\mathsf{S}^i_2$, bütün $\Sigma^b_i$ formülleri için polinom tümevarımıyla birlikte $\mathsf{BFP}$'dir. $\mathsf{T}^i_2$, bütün $\Sigma^b_i$ formülleri için olağan tümevarımla, yani $A(0) \wedge \forall x \, (A(x) \rightarrow A(S(x))) \rightarrow \forall x \, A(x)$ ile birlikte $\mathsf{BFP}$'dir.
:::

Adlar Buss'tan gelir. Onun teorilerinde yalnızca @rem:barm-buss-language içindeki az sayıda sembol ve sonlu bir temel aksiyomlar listesi vardır. $i \ge 1$ için onun $\mathsf{S}^i_2$ ve $\mathsf{T}^i_2$ teorileri $\mathsf{FP}$'deki bütün fonksiyonları tanımlayabilir. Bunlar için semboller eklenir ve semboller tümevarımlarda kullanılırsa eski dilde yeni teorem ortaya çıkmaz [@buss1998fragments, Kısım 1.3.3 ve 1.3.4]. $\mathsf{BFP}$'nin aksiyomları orada da, basamaklar üzerinde tümevarımlarla, ispatlanabilir. Demek ki bizim teorilerimiz, onun sembolleriyle yazılan cümlelerden onunkilerle aynılarını ispatlar.

## Bir örnek: karekökler

::: example ex:barm-square-root (Her sayının bir tam sayı karekökü vardır)
$\mathsf{S}^1_2$'de, @eq:barm-root içindeki $R$ ile, $\exists y \le x \, R(x, y)$'nin bütün $x$'ler için sağlandığını gösteriyoruz. Alışılmış ispat $x$'ten $x + 1$'e geçer: Kök aynı kalır ya da bir artar. Bu, $\mathsf{T}^1_2$'de bir ispattır.

Basamaklar üzerinde bir tümevarım için, daha kısa bir sayıdan bir adım gerekir. *İki* basamak atalım: $q = \lfloor x / 4 \rfloor$ ve $s$ onun kökü olsun, yani $s^2 \le q < (s + 1)^2$. O zaman
$$ (2s)^2 = 4 s^2 \le 4q \le x < 4 (q + 1) \le 4 (s + 1)^2 = (2s + 2)^2 . $$
Demek ki $x$'in kökü $2s$ ya da $2s + 1$'dir ve bir test karar verir.

Ama polinom tümevarımı bize $\lfloor x / 4 \rfloor$'ü değil yalnızca $\lfloor x / 2 \rfloor$'yi verir. Bu yüzden iki kökü birlikte taşırız. $A(x)$, $\exists y \le x \, R(x, y)$ ve $B(x)$, $A(x) \wedge A(\lfloor x / 2 \rfloor)$ olsun. @lem:barm-closure gereğince bu $\Sigma^b_1$'dedir. $B(0)$ sağlanır, çünkü 0, 0'ın köküdür. $B(\lfloor x / 2 \rfloor)$ sağlanıyorsa $\lfloor x / 2 \rfloor$ ve $\lfloor x / 4 \rfloor$'ün kökleri vardır. İkincisi, yukarıdaki gibi $x$'in bir kökünü, böylece $B(x)$'i verir. $x = 99$ için olan şudur:

| sayı | 0 | 1 | 3 | 6 | 12 | 24 | 49 | 99 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| kök | 0 | 1 | 1 | 2 | 3 | 4 | 7 | 9 |

99'un 9 kökü, 24'ün 4 kökünden gelir: 8 ya da 9'dur ve $81 \le 99$'dur.
:::

## Olağan tümevarım polinom tümevarımını verir

::: proposition prop:barm-s-in-t ($\mathsf{T}^i_2$, $\mathsf{S}^i_2$'yi ispatlar) {lean="none: Mathlib has no theories of bounded arithmetic"}
$i \ge 1$ olsun. $\mathsf{T}^i_2$, bütün $\Sigma^b_i$ formülleri için polinom tümevarımını ispatlar.
:::

::: proof
$A$, $\Sigma^b_i$'de olsun. $A(0)$'ın sağlandığını ve her $x$ için $A(\lfloor x / 2 \rfloor)$'nin $A(x)$'i gerektirdiğini varsayalım. Bir $a$ sayısını sabitleyin. $A(\mathrm{top}(a, u))$'yu $u$ üzerinde olağan tümevarımla ispatlarız. Bu formül $\Sigma^b_i$'dedir, çünkü yalnızca $x$'in yerine bir terim koyuyoruz.

$u = 0$ için bu, $A(0)$'dır. $u$ için sağlandığını varsayalım. $u < |a|$ ise $\mathrm{top}(a, u)$, $\mathrm{top}(a, S(u))$'nun yarısıdır ve $A$ üzerindeki varsayım $A(\mathrm{top}(a, S(u)))$'yu verir. $u \ge |a|$ ise iki sayı da $a$'dır. Demek ki formül bütün $u$'lar için sağlanır. $u = |a|$ için bu, $A(a)$'dır.
:::

## Bir niceleyici daha, uzun yolun bedelini öder

Öbür yönde 0'dan $a$'ya, uzunluğu bir olan adımlarla tırmanmamız gerekir ve elimizde polinom tümevarımının yalnızca yaklaşık $|a|$ adımı vardır. Püf noktası *atlamalardan* söz etmektir. $A$, uzunluğu $u$ olan her atlamada korunuyorsa uzunluğu $2u$ olan her atlamada da korunur, çünkü bu, uzunluğu $u$ olan iki atlamadır.

“Her $x$ başlangıcı için”, $\forall$ ile yeni bir niceleyicidir. Bu yüzden $\Pi^b_{i + 1}$ formülleri için polinom tümevarımına ihtiyacımız vardır.

::: lemma lem:barm-pi-induction (Aşağı inmek) {lean="none: Mathlib has no theories of bounded arithmetic"}
$j \ge 1$ olsun. $\mathsf{S}^j_2$, bütün $\Pi^b_j$ formülleri için polinom tümevarımını ispatlar.
:::

::: proof
$C$, $\Pi^b_j$'de olsun; $C(0)$ ve bütün $x$'ler için $C(\lfloor x / 2 \rfloor) \rightarrow C(x)$ sağlansın. $C(a)$'nın yanlış olduğunu varsayalım. O zaman $C(\lfloor a / 2 \rfloor)$ de yanlıştır ve 0'a kadar böyle gider. Bu, $\mathrm{sh}(a, w)$ son $|w|$ basamağı atılmış $a$ olmak üzere, $D(w) := \neg C(\mathrm{sh}(a, w))$ $\Sigma^b_j$ formülü için bir tümevarımdır.

$D(0)$ sağlanır, çünkü $\mathrm{sh}(a, 0) = a$'dır. $w > 0$ olsun ve $D(\lfloor w / 2 \rfloor)$'nin sağlandığını varsayalım. $\mathrm{sh}$'nin @ex:barm-addition içindeki tanımı gereğince $\mathrm{sh}(a, w)$, $\mathrm{sh}(a, \lfloor w / 2 \rfloor)$'nin yarısıdır. $C$ bir sayı için yanlışsa yarısı için de yanlıştır. Demek ki $D(w)$ sağlanır. Polinom tümevarımı gereğince $D(a)$ elimizdedir. Ama $\mathrm{sh}(a, a) = 0$'dır, dolayısıyla $C(0)$ yanlıştır. Bu bir çelişkidir.
:::

::: theorem thm:barm-t-in-s ($\mathsf{S}^{i + 1}_2$, $\mathsf{T}^i_2$'yi ispatlar) {lean="none: Mathlib has no theories of bounded arithmetic"}
$i \ge 1$ olsun. $\mathsf{S}^{i + 1}_2$, bütün $\Sigma^b_i$ formülleri için olağan tümevarımı ispatlar.
:::

::: proof
$A$, $\Sigma^b_i$'de olsun; $A(0)$ ve bütün $x$'ler için $A(x) \rightarrow A(S(x))$ sağlansın. Bir $a$ sayısını sabitleyin. $C(u)$, $A$'nın, uzunluğu $u$ olan ve $a$'yı aşmayan her atlamada korunduğunu söylesin:
$$ C(u) \; := \; \forall x \le a \; \bigl( x + u \le a \wedge A(x) \; \rightarrow \; A(x + u) \bigr) . $$ {#eq:barm-jump}
@lem:barm-closure lemmasının 2. maddesi gereğince parantez içindeki formül $\Pi^b_{i + 1}$'dedir ve 1. madde gereğince $C(u)$ da öyledir. Dolayısıyla @lem:barm-pi-induction gereğince $C$ için polinom tümevarımını kullanabiliriz.

$C(0)$ sağlanır. Şimdi $u > 0$ ve $e = \lfloor u / 2 \rfloor$ olsun ve $C(e)$'nin sağlandığını varsayalım. $x + u \le a$ olsun ve $A(x)$ sağlansın. $x + e \le a$ olduğundan $C(e)$ gereğince $A(x + e)$ sağlanır. Ayrıca $(x + e) + e \le a$'dır, dolayısıyla $x + e$ başlangıcı için $C(e)$, $A(x + 2e)$'yi verir. $u$ çift sayı ise $u = 2e$'dir ve bitirmiş oluruz. $u$ tek sayı ise $u = 2e + 1$'dir ve $A$ üzerindeki varsayımın bir adımı $x + 2e$'den $x + u$'ya götürür. Demek ki $C(u)$ sağlanır.

Polinom tümevarımı gereğince $C(a)$ sağlanır. $x = 0$ için bu, $A(0)$'ın $A(a)$'yı gerektirdiğini söyler.
:::

Demek ki teoriler bir merdiven oluşturur (@fig:barm-theories):
$$ \mathsf{S}^1_2 \subseteq \mathsf{T}^1_2 \subseteq \mathsf{S}^2_2 \subseteq \mathsf{T}^2_2 \subseteq \cdots $$ {#eq:barm-ladder}
Birleşimlerine $\mathsf{S}_2$ ya da $\mathsf{T}_2$ denir. Onda dilimizin bütün sınırlı formülleri için tümevarım vardır, çünkü bunların her biri en az bir $\Sigma^b_i$'deki bir formüle denktir.

::: figure fig:barm-theories {fig=f13-barm-theories width=0.9}
Teorilerin merdiveni. $\mathsf{S}^i_2$'den $\mathsf{T}^i_2$'ye her adım formülleri olduğu gibi bırakır ve tümevarımı uzatır. $\mathsf{T}^i_2$'den $\mathsf{S}^{i + 1}_2$'ye her adım bir niceleyici ekler ve tümevarımı yeniden kısaltır. Hiçbir adım için, bir teorem ekleyip eklemediği bilinmiyor.
:::

Bölüm 8'deki $\mathsf{I}\Sigma_n$ merdiveninde her adım kesin kapsamadır (@thm:frag-strict). Burada hiç kimse bunu hiçbir adım için bilmiyor ve @sec:barm-complexity buna nelerin bağlı olduğunu açıklar.

::: check chk:barm-theories

1. Polinom tümevarımı 100'e giderken hangi sayılardan geçer?
2. @ex:barm-square-root içindeki $B(x)$ neden yalnızca $A(x)$ değil de bir tümel evetlemedir?
3. @thm:barm-t-in-s teoreminin ispatında $C$'nin neden $x$ başlangıcı üzerinde bir evrensel niceleyiciye ihtiyacı vardır?
:::
