---
title: Tanıdığınız modüller
source: content/A6-modules/01-modules-over-rings/01-lmod-concrete.md
source_hash: "0d27e411"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A4, üç tür değişmeli halka üzerindeki modülleri tanıttı. Bu kısım, halka değişme özelliğini kaybetmeden önce onlara yeniden bakıyor. Her durumda bir modül, zaten bildiğimiz nesnelerden oluşan bir kümedir ve üzerinde bir yapı daha vardır.

## Tam sayılar ve n modülünde tam sayılar üzerinde modüller

Bir $\mathbb{Z}$-modül bir değişmeli gruptur ve her değişmeli grup, $na = a + \dots + a$ olacak biçimde, tek bir yolla bir $\mathbb{Z}$-modüldür (A4, @prop:modh-abelian-z). Halka hiçbir şey eklemez: [[submodule|alt modüller]] alt gruplardır ve [[module-homomorphism|homomorfizmalar]] grup homomorfizmalarıdır. Bu yüzden $\mathbb{Z}/12$ grubu, 12'nin her böleni için bir tane olmak üzere altı alt modüle sahip bir $\mathbb{Z}$-modüldür. $\mathbb{Z}/4 \oplus \mathbb{Z}/2$ ise sekiz alt modüle sahip bir $\mathbb{Z}$-modüldür.

Bir $\varphi: R \to S$ halka homomorfizması, her $S$-modülü bir $R$-modüle çevirir ve çarpım $rm = \varphi(r)m$ ile verilir (A4, @ex:modh-examples). $\mathbb{Z} \to \mathbb{Z}/n$ dönüşümü için bunun karşıtı da doğrudur.

::: proposition prop:lmod-zn-modules (n modülünde tam sayılar üzerinde modüller)
$n \geq 1$ olsun. Bir $\mathbb{Z}/n$-modül, her $a \in A$ için $na = 0$ olan bir $A$ değişmeli grubuyla aynı şeydir. Çarpım $(k + n\mathbb{Z})a = ka$ ile verilir.
:::

::: proof
$A$ bir $\mathbb{Z}/n$-modül ise $\mathbb{Z} \to \mathbb{Z}/n$ üzerinden bir $\mathbb{Z}$-modüldür. Bu yüzden $ka$, $a$'nın $k$-ıncı katıdır ve $na = (n + n\mathbb{Z})a = 0 \cdot a = 0$ olur. Tersine, her $a$ için $na = 0$ ise $ka$ yalnızca $k + n\mathbb{Z}$'ye bağlıdır, çünkü $(k + nt)a = ka + t(na) = ka$. Bu yüzden $(k + n\mathbb{Z})a = ka$ çarpımı iyi tanımlıdır. Modülün dört aksiyomu da $\mathbb{Z}$'nin çarpımı için geçerli oldukları için sağlanır.
:::

::: lean prop:lmod-zn-modules
:::

Demek ki $\mathbb{Z}/4 \oplus \mathbb{Z}/2$, $\mathbb{Z}/4$ ve $\mathbb{Z}/8$ üzerinde bir modüldür ama $\mathbb{Z}/2$ üzerinde değildir, çünkü $2 \cdot (1, 0) \neq 0$. Bir $p$ asalı için $\mathbb{Z}/p$ üzerinde bir modül, $\mathbb{F}_p$ cismi üzerinde bir vektör uzayıdır.

## k[x] üzerinde modüller

$k$ bir cisim olsun. Bir $k[x]$-modül, $k$ üzerinde bir $V$ vektör uzayı ile $x$'in etkisi olan tek bir $T: V \to V$ doğrusal dönüşümünden oluşur ve $f \cdot v = f(T)v$ olur (A2, @def:rcf-module-of-operator). $V = k^n$ ve $T$ bir $A$ matrisi olduğunda $V_A$ yazarız. $V_A$'nın alt modülleri, $A$'nın kendi içine gönderdiği alt uzaylardır. Bir $V_A \to V_B$ homomorfizması ise $PA = BP$ olan bir doğrusal $P$ dönüşümüdür. Dolayısıyla ancak ve ancak tersinir bir $P$ için $B = PAP^{-1}$ ise $V_A \cong V_B$ olur: izomorf modüller benzer matrislerdir. A4, Bölüm 10 bir cisim üzerindeki bu modülleri rasyonel ve Jordan biçimleriyle sınıflandırdı (A4, @thm:canf-rational, @thm:canf-jordan).

::: example ex:lmod-three-planes (Düzlemde üç modül)
$k = \mathbb{Q}$ ve $V = \mathbb{Q}^2$ alın.

1. $A = \begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$. Alt modüller $0$, iki eksen ve $V$'dir. $0$'dan geçen ve $A$'nın kendi içine gönderdiği bir doğru bir özvektör tarafından gerilir ve özvektörler eksenler üzerindedir.
2. $N = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$. Alt modüller $0$, $\langle e_1 \rangle = \ker N$ doğrusu ve $V$'dir. $\langle e_1 \rangle$ doğrusunun alt modül olan bir tümleyeni yoktur, bu yüzden $V_N$ iki doğrunun direkt toplamı olarak ayrışmaz.
3. $R = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$, bir dik açılık dönme. Matrisin $\mathbb{Q}^2$ içinde özvektörü yoktur, bu yüzden alt modüller yalnızca $0$ ve $V$'dir. Burada $x^2 + 1$ her vektörü sıfırlar ve $V_R \cong \mathbb{Q}[x]/(x^2 + 1) = \mathbb{Q}(i)$ olur.
:::

Üç modülün vektör uzayı aynıdır ama endomorfizma halkaları farklıdır. 1. durumda $PA = AP$ olan $P$ dönüşümleri köşegen matrislerdir. 2. durumda $aI + bN$ matrisleridir, 3. durumda ise $\mathbb{Q}(i)$'nin bir kopyası olan $aI + bR$ matrisleridir. @sec:lmod-endomorphisms bu tür halkaları genel olarak hesaplar.

## k[x, y] üzerinde modüller

İki değişkenli polinomların $k[x, y]$ halkası yeni bir modül türü verir. İki değişkeni birbiriyle değişmeli olduğu için etkileri de birbiriyle değişmeli olmak zorundadır.

::: proposition prop:lmod-commuting-pairs (k[x, y] üzerinde modüller) {lean="none: this library has only one direction, and only for part 1"}
$k$ bir cisim ve $V$, $k$ üzerinde bir vektör uzayı olsun.

1. $V$ üzerinde bir $k[x, y]$-modül yapısı, $XY = YX$ olan bir $X, Y: V \to V$ doğrusal dönüşüm çiftiyle aynı şeydir. Çarpım $f \cdot v = f(X, Y)v$ ile verilir.
2. Alt modüller, hem $X$'in hem $Y$'nin kendi içine gönderdiği alt uzaylardır.
3. $V = k^n$ için, $(A, B)$ ve $(A', B')$ çiftlerinin verdiği modüller, ancak ve ancak $A' = PAP^{-1}$ ve $B' = PBP^{-1}$ olan tersinir bir $P$ varsa izomorftur.
:::

::: proof
1. Bir modül verilsin ve $X$ ile $Y$, $x$ ile $y$'nin etkileri olsun. Sabitler skaler olarak etki ettiği için bunlar doğrusaldır. Halkada $xy = yx$ olduğundan birbiriyle değişmelidirler: $XYv = x \cdot (y \cdot v) = (xy) \cdot v = (yx) \cdot v = YXv$. Tersine, birbiriyle değişmeli $X$ ve $Y$ için $f(X, Y)$ değeri, tek terimlilerin yazılış sırasına bağlı değildir ve $(fg)(X, Y) = f(X, Y)g(X, Y)$ ile $(f + g)(X, Y) = f(X, Y) + g(X, Y)$ olur. Bunlar bir modülün aksiyomlarıdır.
2. $f(X, Y)$, $X$, $Y$ ve skalerlerin çarpımlarının bir toplamıdır.
3. Bir homomorfizma, her $f$ için $P(f \cdot v) = f \cdot Pv$ olan bir doğrusal $P$ dönüşümüdür. Bu eşitlik ancak ve ancak $x$ ve $y$ için geçerliyse, yani $PA = A'P$ ve $PB = B'P$ ise her $f$ için geçerlidir. Bir izomorfizma, böyle tersinir bir $P$'dir.
:::

Demek ki $n$ boyutlu bir $k[x, y]$-modül, ikisinin de aynı matrisle eşlenmesi farkıyla, birbiriyle değişmeli iki $n \times n$ matristir. Tek bir matris için rasyonel ve Jordan biçimleri bütün sınıfların bir listesini verir. İki matris için $n$ büyükken böyle bir liste bilinmiyor. 2 boyutta ise yine elle yapabiliriz.

::: example ex:lmod-pairs-plane (Düzlemde birbiriyle değişmeli çiftler)
$V = k^2$ olsun, $k = \mathbb{Q}$ alın ve $X = A$, @ex:lmod-three-planes içindeki matrislerden biri olsun.

1. $A = \operatorname{diag}(1, 2)$ için bir $B$ matrisi, ancak ve ancak köşegen ise $A$ ile değişmelidir. Yani $B = \operatorname{diag}(b_1, b_2)$ olur ve çiftin alt modülleri $V_A$'nın alt modülleridir: $0$, iki eksen ve $V$.
2. $A = N$ için $N$ ile değişmeli olan matrisler $B = bI + cN$ biçimindedir. Her biri $\langle e_1 \rangle$'i kendi içine gönderir, bu yüzden alt modüller yine $0$, $\langle e_1 \rangle$ ve $V$'dir.
3. $A = 0$ için her $B$, $A$ ile değişmelidir ve $(0, B)$ çifti $V_B$ $k[y]$-modülüdür. Ayrıca $B = 0$ ise her alt uzay bir alt modüldür ve sonsuz çoklukta alt modül vardır.
:::

@fig:lmod-commuting-pair içindeki resim, $(N, 0)$ çiftinin ve $(\operatorname{diag}(1, 2), \operatorname{diag}(3, 3))$ çiftinin alt modüllerini kafesler olarak çiziyor. @exr:lmod-compute-pairs, $\mathbb{F}_2^2$ üzerindeki bütün $k[x, y]$-modülleri bir programla sayıyor.

::: figure fig:lmod-commuting-pair {fig=a6-lmod-commuting-pair width=0.9}
Düzlemdeki iki $\mathbb{Q}[x, y]$-modülün alt modül kafesleri. Solda: $x$, $\operatorname{diag}(1, 2)$ olarak ve $y$, $\operatorname{diag}(3, 3)$ olarak etki eder. Kafes $0$, iki eksen ve düzlemden oluşur ve bir elmasa benzer. Sağda: $x$ nilpotent $N$ matrisi olarak, $y$ ise $0$ olarak etki eder. Kafes bir zincirdir: $0 \subset \langle e_1 \rangle \subset \mathbb{Q}^2$. Biri ötekini içeriyor ve aralarında başka alt modül yoksa, iki alt modül bir çizgiyle birleştirilir.
:::

::: check chk:lmod-concrete
1. $\mathbb{Z}/6$, $\mathbb{Z}/3$ üzerinde bir modül müdür? $\mathbb{Z}/3 \oplus \mathbb{Z}/3$ müdür?
2. $\mathbb{Q}$ üzerinde $A = \begin{pmatrix} 2 & 1 \\ 0 & 2 \end{pmatrix}$ için $V_A$'nın alt modüllerini bulun.
3. $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ ve $\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$ matrisleri $\mathbb{Q}^2$ üzerinde bir $\mathbb{Q}[x, y]$-modül verir mi?
:::
