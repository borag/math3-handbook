---
title: Kararlı serbest modüller
source: content/A6-modules/03-projective-modules/06-proj-stably-free.md
source_hash: "b8573e00"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Serbest bir modül eklendikten sonra serbest olmak

::: definition def:proj-stably-free (Kararlı serbest modül)
Bir sol $R$-modül $P$ için bazı $m$ ve $n$ sayılarıyla $P \oplus R^m \cong R^n$ oluyorsa $P$'ye **kararlı serbest modül** (stably free module) denir.
:::

::: lean def:proj-stably-free
:::

Rankı sonlu olan bir serbest modül, $m = 0$ alınarak, kararlı serbesttir. Kararlı serbest bir modül de $R^n$'nin bir direkt toplam terimi olduğu için projektiftir. @sec:proj-ideal içindeki $I$ ideali projektiftir ve kararlı serbest değildir. @thm:proj-steinitz içindeki madde 3'ü $I \oplus R^m = R^{(m + 1) - 1} \oplus I$ ve $R^n = R^{n - 1} \oplus R$ için uygularsak, $I \oplus R^m \cong R^n$ izomorfizması $n = m + 1$ ve $I = \lambda R$ gerektirir. $I$ ise esas değildir. Bu yüzden üç sınıf birbirinden farklıdır:
$$ \text{sonlu ranklı serbest} \subsetneq \text{kararlı serbest} \subsetneq \text{sonlu üreteçli projektif} , $$
ve bu kısım ilk kapsamanın kesin olduğunu gösterir.

Değişmeli bir $R$ halkası üzerinde, bir $a = (a_1, \dots, a_n)$ satırı, bazı $b_1, \dots, b_n \in R$ için $a_1b_1 + \cdots + a_nb_n = 1$ ise unimodülerdir. O zaman $a: R^n \to R$, $v \mapsto a_1v_1 + \cdots + a_nv_n$ dönüşümü örtendir. $b$, $b_i$'lerin sütunu olmak üzere $r \mapsto rb$ de bu dönüşümün bir kesitidir, çünkü $a(rb) = r$. Parçalanma lemması gereğince şu izomorfizma vardır:
$$ \ker a \oplus R \cong R^n . $$ {#eq:proj-unimodular}
Demek ki unimodüler bir satırın çekirdeği kararlı serbesttir. $n = 2$ için çekirdek serbesttir ve tabanı $(-a_2, a_1)$'dir (@exr:proj-length-two). $n = 3$ için serbest olmak zorunda değildir.

## Küre üzerindeki teğet vektörler

$R = \mathbb{R}[x, y, z]/(x^2 + y^2 + z^2 - 1)$ olsun. $x^2 + y^2 + z^2 - 1$ polinomu $S^2 = \{p \in \mathbb{R}^3 : |p| = 1\}$ üzerinde $0$ olduğu için, $R$'nin her elemanı küre $S^2$ üzerinde bir polinom fonksiyonudur. $w = (x, y, z)$ satırı $b = w$ ile unimodülerdir, çünkü $R$'de $x^2 + y^2 + z^2 = 1$. $K$, $w: R^3 \to R$ dönüşümünün çekirdeği olsun. $K$'nın bir $u = (u_1, u_2, u_3)$ elemanı $xu_1 + yu_2 + zu_3 = 0$ eşitliğini sağlar, bu yüzden kürenin her $p$ noktasında $u(p)$ vektörü $p$'ye ortogonaldir. Demek ki $K$, koordinatları polinom olan, küre üzerindeki teğet vektör alanlarından oluşan bir modüldür.

::: proposition prop:proj-sphere (Kürenin teğet modülü) {lean="none: the proof needs the hairy ball theorem, which Mathlib does not have"}
$R$, $w$ ve $K$ yukarıdaki gibi olsun. O zaman $R^3 = K \oplus Rw$ olur, yani $K \oplus R \cong R^3$ ve $K$ kararlı serbesttir. $K$ modülü serbest değildir.
:::

::: proof
İlk kısım, $b = w$ için @eq:proj-unimodular eşitliğidir: her $v \in R^3$, $(v - (w \cdot v)w) + (w \cdot v)w$ biçiminde yazılır ve ilk terim $K$'dadır.

$K$'nın serbest olduğunu varsayalım. $K$, $R^3$'ün bir bölüm modülü olarak sonlu üreteçlidir, bu yüzden $K$'nın bir tabanı sonludur, diyelim $m$ elemanlıdır. O zaman $R^{m + 1} \cong R^3$ olur ve değişmeli halkalar değişmez taban sayısına sahip olduğu için $m = 2$ çıkar (@cor:lmod-ibn-commutative). $u$, $v$, $K$'nın bir tabanı olsun. Her sabit $c \in \mathbb{R}^3$ vektörü $R^3 = K \oplus Rw$ modülünün bir elemanıdır, bu yüzden $\alpha, \beta, \gamma \in R$ için $c = \alpha u + \beta v + \gamma w$ olur. Kürenin bir $p$ noktasında bu eşitlik $c = \alpha(p)u(p) + \beta(p)v(p) + \gamma(p)p$ biçimini alır. Böylece $u(p)$, $v(p)$ ve $p$ vektörleri $\mathbb{R}^3$'ü gerer ve özellikle $u(p) \neq 0$ olur. O zaman $p \mapsto u(p)$, $S^2$ üzerinde hiçbir yerde $0$ olmayan bir teğet vektör alanıdır ve koordinatları polinom olduğu için pürüzsüzdür. Tüylü top teoremi böyle bir alanın olmadığını söyler. Demek ki $K$ serbest değildir.
:::

Tüylü top teoremi topolojinin bir sonucudur. G3 onu Poincaré-Hopf teoreminden ispatlar. Biz burada onu ispatsız kullanıyoruz. @fig:proj-sphere içindeki resim modülü çiziyor.

::: figure fig:proj-sphere {fig=a6-proj-sphere width=0.9}
$R = \mathbb{R}[x, y, z]/(x^2 + y^2 + z^2 - 1)$ olsun. $(x\ y\ z): R^3 \to R$ dönüşümünün çekirdeği $K$, küre üzerindeki polinom teğet vektör alanlarının modülüdür. $r \mapsto r(x, y, z)$ dönüşümü diziyi parçalar, bu yüzden $K \oplus R \cong R^3$ ve $K$ kararlı serbesttir. Tüylü top teoremi $K$'nın serbest olmadığını gösterir.
:::

Aynı modül, @sec:proj-idempotents içinde söz verilen idempotent elemanları da verir. $w$ aynı zamanda $(x, y, z)^{\mathsf{T}}$ sütununu göstersin ve $e = ww^{\mathsf{T}} \in M_3(R)$ olsun. O zaman $e^2 = w(w^{\mathsf{T}}w)w^{\mathsf{T}} = e$ olur, $eR^3 = Rw$ görüntüsü $R$'ye izomorftur ve çekirdek $K$'dır. $f = \operatorname{diag}(1, 0, 0)$ idempotent elemanının görüntüsü de $R$'dir ve çekirdeği $R^2$'dir. $K \not\cong R^2$ olduğundan $e$ ve $f$ idempotent elemanları $M_3(R)$ içinde eşlenik değildir.

## Quillen-Suslin teoremi

$\mathbb{R}[x, y, z]$ polinom halkasının kendisi üzerinde böyle bir örnek yoktur. Serre 1955'te, bir cisim üzerindeki bir $k[x_1, \dots, x_n]$ polinom halkası üzerinde sonlu üreteçli her projektif modülün serbest olup olmadığını sordu [@serre1955]. Quillen ve Suslin soruyu 1976'da, birbirinden bağımsız olarak ve farklı yöntemlerle yanıtladı [@quillen1976; @suslin1976].

::: theorem thm:proj-quillen-suslin (Quillen-Suslin) {lean="none: the Quillen-Suslin theorem is not in Mathlib"}
$k$ bir cisim olsun. $k[x_1, \dots, x_n]$ üzerinde sonlu üreteçli her projektif modül serbesttir.
:::

Teoremi ispatsız veriyoruz. $n = 1$ durumu @thm:proj-pid-free ile aynıdır. Daha büyük $n$ için teorem, kürede görülen olgunun $x^2 + y^2 + z^2 = 1$ bağıntısına ihtiyaç duyduğunu söyler. Polinom halkasında unimodüler bir satır, tersinir bir matrisin ilk satırıdır ve çekirdeği serbesttir (@exr:proj-unimodular-completion).

::: check chk:proj-stably-free
1. $R = \mathbb{Z}$ üzerinde $(2, 3)$ satırı unimodüler midir? Çekirdeğinin bir tabanını bulun.
2. @prop:proj-sphere içindeki $K$ modülü için $R \oplus R \oplus K \cong R^4$ olduğunu gösterin.
3. $R = \mathbb{Z}/6$ üzerinde $3R$ projektif modülü kararlı serbest midir?
:::
