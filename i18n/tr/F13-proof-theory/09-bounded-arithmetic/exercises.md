---
title: Alıştırmalar
source: content/F13-proof-theory/09-bounded-arithmetic/exercises.md
source_hash: "7c46b6d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:barm-five-lengths {level=1}
$x = 0, 1, 17, 31, 1000$ için $|x|$'i bulun. Bu sayılardan hangileri için $x \mathbin{\#} 1$ değerleri aynıdır?
:::

::: exercise exr:barm-seven {level=1}
$7 \mathbin{\#} 7$'yi ve uzunluğunu hesaplayın. $7 \mathbin{\#} y$ hangi $y$'ler için aynı sayıdır?
:::

::: exercise exr:barm-four-growths {level=1}
Bu $f$ fonksiyonlarından hangileri için, $0, S, +, \cdot, \#$ sembolleriyle yapılan ve bütün $x$'ler için $f(x) \le t(x)$ olan bir $t(x)$ terimi vardır? Terimi verin ya da neden hiçbir terim olmadığını söyleyin.

1. $(x + 1)^5$
2. $2^{|x|^3}$
3. $x^{|x|}$
4. $2^y$; burada $y$, $x$'in tam sayı kareköküdür
:::

::: exercise exr:barm-thousand {level=1}
Polinom tümevarımının 0'dan 1000'e giderken geçtiği sayıları yazın. Kaç adım vardır? Hangi adımlar iki katını aldıktan sonra bir ekler?
:::

::: exercise exr:barm-smash-digit {level=2}
Bütün $x$ ve $y$'ler için $x \mathbin{\#} (2y + 1) = (x \mathbin{\#} y) \cdot (x \mathbin{\#} 1)$ olduğunu gösterin. $2y + 1$'in yerine $2y$ konursa aynısı hangi $x$ ve $y$'ler için doğrudur?
:::

::: exercise exr:barm-multiplication {level=2}
$x \cdot z$'yi, toplamadan ve temel fonksiyonlardan gösterim üzerinde sınırlı özyinelemeyle tanımlayın. $\#$ ile bir sınır verin ve kırpmanın hiç devreye girmediğini gösterin. Tanımınızla $6 \cdot 5$'i hesaplayın.
:::

::: exercise exr:barm-no-smash {level=2}
$t(x)$, yalnızca $0, S, +, \cdot$ sembolleriyle yapılan bir terim olsun.

1. Bütün $x$'ler için $|t(x)| \le c \cdot |x| + c$ olan bir $c$ sayısının var olduğunu gösterin.
2. Yeterince büyük bütün $x$'ler için $t(x) < x \mathbin{\#} x$ olduğunu gösterin.
3. $\mathsf{I}\Delta_0$'ın, $y = x \mathbin{\#} x$ diyen sınırlı bir formülü vardır (bunu ispatlamanız gerekmez). $\mathsf{I}\Delta_0$, her $x$ için böyle bir $y$'nin var olduğunu ispatlar mı?
:::

::: exercise exr:barm-mod-three {level=2}
$\mathsf{I}\Delta_0$'da, her $x$ için $x = 3q + r$ olan bir $q$ ve bir $r \le 2$ bulunduğunu gösterin. Tümevarım için sınırlı bir formül yazın. Sonra $q$ ve $r$'nin tek türlü belirli olduğunu gösterin.
:::

::: exercise exr:barm-two-variables {level=2}
$\theta(x_1, x_2, y)$ sınırlı bir formül olsun ve $\mathsf{I}\Delta_0$, $\forall x_1 \, \forall x_2 \, \exists y \, \theta$'yı ispatlasın. Öyle bir $k$ sayısı olduğunu gösterin ki bütün $a$ ve $b$ doğal sayıları için en az bir $y \le (a + b + 2)^k$, $\theta(a, b, y)$'yi sağlasın. Sınır yalnızca $a$'ya bağlı olabilir mi?
:::

::: exercise exr:barm-prime {level=2}

1. “$x$ bir asal sayıdır” önermesini, $\mathrm{rem}$ ile, bir $\Pi^b_1$ formülü olarak yazın. Formülü $x = 0$, $1$ ve $2$ için kontrol edin.
2. “$x$ iki asal sayının çarpımıdır” önermesini, 1. maddedeki formülle, sınırlı bir formül olarak yazın. Biçimine göre hangi sınıftadır? Asallık testi için bir fonksiyon sembolü varsa hangi sınıftadır?
:::

::: exercise exr:barm-one-quantifier {level=2}
Her koşulu, @lem:barm-closure lemmasının yöntemiyle, bir niceleyicili bir $\Sigma^b_1$ formülü olarak yazın. Parantez içindeki sayılar için sınırı ve bir tanığı verin.

1. $x$ bir kare, $y$ de bir küptür ($x = 36$, $y = 27$).
2. $x$ bir karedir ya da $y$ bir küptür ($x = 35$, $y = 27$).
3. $u^3 + v^3 = x$ olan $u \le x$ ve $v \le u$ vardır ($x = 35$).
:::

::: exercise exr:barm-other-proofs {level=2}
$i \ge 1$ olmak üzere $A$, $\Sigma^b_i$'de olsun.

1. $A$ için polinom tümevarımını, $\forall x \le y \, A(x)$ formülü için $y$ üzerinde olağan tümevarımla ispatlamak istiyoruz. İspatı yazın. Bu formül hangi sınıftadır ve ispat hangi $\mathsf{T}^j_2$ teorisini gerektirir?
2. $\mathsf{T}^i_2$'nin, $\Pi^b_i$'deki her $C$ formülü için de polinom tümevarımını ispatladığını gösterin. *İpucu.* $C(a)$'nın yanlış olduğunu varsayın ve aşağı inin.
:::

::: exercise exr:barm-needs-smash {level=3}
$\mathcal{C}_0$, $\#$ temel fonksiyonunun yerine $+$ ve $\cdot$ konursa @def:barm-bounded-recursion tanımındaki gibi elde edilen fonksiyonların kümesi olsun.

1. $\mathcal{C}_0$'daki her $f$ için $|f(\vec{x})| \le c \cdot (|x_1| + \dots + |x_k|) + c$ olan bir $c$ bulunduğunu gösterin.
2. $\mathcal{C}_0 \ne \mathsf{FP}$ sonucunu çıkarın. İspatınız özyinelemedeki sınırı nerede kullanır?
3. 1. madde bize, $\mathsf{FP}$'nin yalnızca 0 ve 1 değerlerini alan her fonksiyonunun $\mathcal{C}_0$'da olup olmadığını neden söylemez?
:::

::: exercise exr:barm-parikh-cuts {level=3}
@thm:barm-parikh teoreminin ikinci bir ispatı şöyledir. @sec:frag-free-cut kısmının hesabını, $0, S, +, \cdot$ sembolleriyle ve sınırlı formüller için tümevarım kuralıyla alın. Temel aksiyomların niceleyicilerinin sınırları olsun, $\Phi$ de sınırlı formüllerin kümesi olsun. $\exists u \le s \, B$'yi $\exists u \, (u \le s \wedge B)$ olarak yazabiliriz.

1. @thm:frag-free-cut ile $\exists y \, \theta(\vec{x}, y)$'nin, her formülü ya $\exists y \, \theta(\vec{x}, y)$ ya da sınırlı bir formül olan bir türetimini elde edin.
2. Bu türetimin her $\Delta, \exists y \, \theta(\vec{x}, y)$ sekuenti için, sekuentin serbest değişkenlerinde öyle bir $t$ terimi olduğunu gösterin ki $\mathsf{I}\Delta_0$, $\Delta, \exists y \le t \, \theta(\vec{x}, y)$'yi ispatlasın. Kuralları birer birer ele alın. $\forall$ kuralında ya da bir tümevarımda kaybolan bir değişkenle ne yaparsınız?
:::

::: exercise exr:barm-shortest-witness {level=3}
$B(y)$, parametreleri olabilen açık bir formül, $t$ de bir terim olsun. $\mathsf{S}^1_2$'de şunu gösterin: $B(y)$'yi sağlayan bir $y \le t$ varsa, uzunluğu en küçük olan bir tane de vardır, yani $B(z)$'yi sağlayan bütün $z \le t$'ler için $|y| \le |z|$'dir. *İpucu.* $|y| \le |t| \mathbin{\dot{-}} |w|$ olan bir $y$ tanığının var olduğunu söyleyen bir formül için $w$ üzerinde polinom tümevarımı kullanın. İspatınız neden en küçük tanığın kendisini vermez?
:::

::: exercise exr:barm-linear-memory {level=4}
$\varphi(x)$, $\mathsf{I}\Delta_0$'ın sınırlı bir formülü olsun. $n = |x| + 1$ olmak üzere, bir makinenin $\varphi(x)$'in doğru olup olmadığına $O(n)$ bellek hücresiyle karar verebileceğini gösteriyoruz.

1. Yalnızca $\varphi$'ye bağlı olan ve $\varphi(x)$ değerlendirilirken karşılaşılan bütün değişken ve terim değerleri en çok $(x + 2)^k$ olacak biçimde bir $k$ bulunduğunu gösterin. Bu değerlerin kaç basamağı vardır?
2. $m$ basamaklı sayıların toplamlarının, çarpımlarının ve karşılaştırmalarının yalnızca $O(m)$ hücre gerektirdiğini gösterin.
3. Doğruluk değerini bulan bir makineyi formül üzerinde tümevarımla betimleyin. Makine aynı anda kaç sayıyı aklında tutmalıdır?
4. Makinenin, bir $d$ için, en çok $2^{d n}$ adım attığını gösterin.
5. $\varphi$, $\#$ sembolünü içerebiliyorsa 1. ve 3. maddelerde ne değişir?
:::

::: exercise exr:barm-gcd-steps {level=2 compute=true}

1. $a = 99$ ve $b = 37$ için @ex:barm-gcd içindeki $(r, s)$ ikililerini ve sondaki $q' a = q b + g$ ya da $q b = q' a + g$ eşitliğini elle hesaplayın.
2. $99, 37$ için ve $4181, 2584$ için turları, bölmeleri ve adımları `bounded` paketiyle hesaplayın. Bölmelerin sayısı $|a \cdot b|$ sınırından ne kadar uzaktır?
:::

::: exercise exr:barm-lean-binary {level=2 lean=true}
`A`, `ℕ` üzerinde `A 0`'ı sağlayan bir yüklem olsun ve her `x` için `A (x / 2)`'nin `A x`'i gerektirdiğini varsayalım. `∀ a, A a`'yı Lean'de, @prop:barm-s-in-t önermesinin ispatındaki gibi, olağan bir tümevarımla ispatlayın. Güçlü tümevarımı ya da `Nat.binaryRec`'i kullanmayın. *İpucu.* `a / 2 ^ (a - u)` sayılarını kullanın.
:::
