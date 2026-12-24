---
title: Alıştırmalar
source: content/A6-modules/01-modules-over-rings/exercises.md
source_hash: "20ea6c6d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:lmod-z6-z4 {level=1}
$M = \mathbb{Z}/6 \oplus \mathbb{Z}/4$ olsun ve $M$'yi bir $\mathbb{Z}$-modül olarak düşünün.

1. $nM = 0$ olacak şekilde en küçük $n > 0$ sayısını bulun ve $M$'nin $\mathbb{Z}/n$ üzerinde bir modül olduğunu çıkarın.
2. $2M$ alt modülünü ve eleman sayısını bulun.
3. $2m = 0$ olan $m$ elemanlarını bulun. Kaç tane vardır?
:::

::: exercise exr:lmod-nilpotent {level=1}
$\mathbb{Q}$ üzerinde $A = \begin{pmatrix} 1 & -1 \\ 1 & -1 \end{pmatrix}$ olsun ve $V_A$, @sec:lmod-concrete içindeki $\mathbb{Q}[x]$-modülü olsun.

1. $A^2 = 0$ olduğunu, yani $x^2$'nin $V_A$'yı sıfırladığını gösterin.
2. $V_A$'nın bütün alt modüllerini bulun.
3. $PAP^{-1} = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$ olacak şekilde tersinir bir $P$ bulun ve böylece $V_A$ ile $V_N$ arasında bir izomorfizma elde edin.
:::

::: exercise exr:lmod-left-ideals {level=1}
$W$, $k^2$ satırlarının bir alt uzayı olsun ve $L_W$, iki satırı da $W$ içinde olan $M_2(k)$ matrislerinin kümesi olsun.

1. $L_W$'nin $M_2(k)$'nin $2\dim W$ boyutlu bir sol ideali olduğunu gösterin.
2. $M_2(k)$'nin $2$ boyutlu her sol idealinin, bir $W$ doğrusu için $L_W$ olduğunu gösterin. (İpucu: ideal içindeki sıfırdan farklı bir $A$ matrisinin $w \neq 0$ olan bir satırı vardır, diyelim $i$. satır; $E_{1i}A$ ve $E_{2i}A$ bu satırı iki satırdan istenene yerleştirir.)
3. $M_2(\mathbb{F}_2)$'nin $2$ boyutlu kaç sol ideali vardır?
:::

::: exercise exr:lmod-matrices-bimodule {level=1}
$k$ üzerindeki $m \times n$ matrislerin bir $(M_m(k), M_n(k))$-çift modül oluşturduğunu gösterin. Son sütunu $0$ olan $m \times n$ matrislerin kümesi bir alt çift modül müdür?
:::

::: exercise exr:lmod-transpose-op {level=2}
$R$ bir halka ve $n \geq 1$ olsun.

1. Devriğin $M_n(R)^{\mathrm{op}} \to M_n(R^{\mathrm{op}})$ halka izomorfizması olduğunu gösterin.
2. Bir $k$ cismi için $M_n(k) \cong M_n(k)^{\mathrm{op}}$ olduğunu çıkarın.
3. Devriği kullanarak, bir sağ $M_n(k)$-modülü olan $k^n$ satırlarını sol $M_n(k)$-modülüne çevirin ve bunun sütunlara izomorf olduğunu gösterin.
:::

::: exercise exr:lmod-end-zn {level=2}
$n \geq 2$ olsun.

1. Halkalar olarak $\operatorname{End}_\mathbb{Z}(\mathbb{Z}/n) \cong \mathbb{Z}/n$ olduğunu gösterin.
2. $\mathbb{Z}/n$'nin idempotent elemanlarının, $\gcd(a, b) = 1$ olan $n = ab$ çarpanlarına ayırmalarına karşılık geldiğini ve $r$ farklı asal çarpanı olan $n$ için $2^r$ idempotent elde edildiğini gösterin.
3. $\mathbb{Z}/60$'ın idempotent elemanlarını ve her birinin verdiği $\mathbb{Z}/60$ ayrışımını yazın.
:::

::: exercise exr:lmod-c2-modules {level=2}
$C_2 = \{1, g\}$ olsun. $2$ boyutlu bir $\mathbb{Q}[C_2]$-modülü, $g$ için $T^2 = I$ olan bir $T$ matrisiyle birlikte $\mathbb{Q}^2$'dir.

1. $T$'nin özdeğerleri $\{1, -1\}$ içinde olan köşegenleştirilebilir bir matris olduğunu gösterin. (İpucu: $v = \frac12(v + Tv) + \frac12(v - Tv)$.)
2. İzomorfizma farkıyla böyle tam olarak üç modül olduğunu çıkarın ve bunları verin.
3. $\mathbb{F}_2$ üzerinde, $T = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ matrisinin iki doğrunun direkt toplamı olmayan bir $\mathbb{F}_2[C_2]$-modülü verdiğini gösterin. Madde 1'in hangi adımı bozulur?
:::

::: exercise exr:lmod-quaternion-op {level=2}
$q \mapsto \bar q$ dönüşümünün bir $\mathbb{H} \to \mathbb{H}^{\mathrm{op}}$ halka izomorfizması olduğunu gösterin. Her sağ $\mathbb{H}$-modülünün, $q \cdot m = m\bar q$ ile bir sol $\mathbb{H}$-modülü olduğunu çıkarın ve $i$'nin $\mathbb{H}$ sağ modülü üzerindeki sol etkisini yazın.
:::

::: exercise exr:lmod-ibn-op {level=2}
$R$'nin ancak ve ancak $R^{\mathrm{op}}$ halkasının değişmez taban sayısı varsa değişmez taban sayısı olduğunu gösterin. (İpucu: @prop:lmod-iso-matrices içindeki matrislerin devriğini alın.) Böylece bu koşul sağ modüllerle de söylenebilir.
:::

::: exercise exr:lmod-rotation-c3 {level=2}
$C_3 = \langle g \rangle$, @fig:lmod-group-action içindeki gibi $\mathbb{R}^2$ üzerinde $2\pi/3$ açılı $T$ dönmesiyle etki etsin.

1. $\mathbb{R}^2$ $\mathbb{R}[C_3]$-modülünün yalnızca $0$ ve $\mathbb{R}^2$ alt modüllerine sahip olduğunu gösterin.
2. $\mathbb{C}$ üzerinde, aynı $T$ matrisiyle $\mathbb{C}^2$'nin alt modüllerini bulun.
3. $\operatorname{End}_{\mathbb{R}[C_3]}(\mathbb{R}^2)$'yi bulun ve $\mathbb{C}$'ye izomorf bir cisim olduğunu gösterin.
:::

::: exercise exr:lmod-compute-pairs {level=2 compute=true}
$k^2$ üzerinde bir $k[x, y]$-modül yapısı, $A_1A_2 = A_2A_1$ olan $2 \times 2$ matrislerin bir $(A_1, A_2)$ ikilisidir. $(A_1, A_2)$ ve $(B_1, B_2)$ ikilileri, ancak ve ancak tersinir bir $P$ için $(B_1, B_2) = (PA_1P^{-1}, PA_2P^{-1})$ ise izomorf modüller verir. $\mathbb{F}_2$ üzerinde, birbiriyle değişmeli ikilileri listeleyen ve sınıflara ayıran bir program yazın. Kaç ikili ve kaç sınıf vardır? İkili sayısını, komütantların boyutlarından elle kontrol edin.
:::

::: exercise exr:lmod-lean-units {level=2 lean=true}
Mathlib'de elemanı $a$ olan $E_{ij}$ matris birimi `Matrix.single i j a` ile yazılır. $E_{12}$ ve $E_{21}$'in $M_2(\mathbb{Z})$ içinde birbiriyle değişmeli olmadığını gösterin. İndisler `Fin 2` içinde değer aldığı için $E_{12}$, `Matrix.single 0 1 1` olur.

```lean
example : Matrix.single (0 : Fin 2) (1 : Fin 2) (1 : ℤ) * Matrix.single 1 0 1 ≠
    Matrix.single 1 0 1 * Matrix.single 0 1 1 := by
  sorry
```

İki çarpım neye eşittir?
:::

::: exercise exr:lmod-end-right {level=3}
Sağ modüller için @thm:lmod-end-of-r sonucunun ikizini ispatlayın: $R_R$ sağ modülünün endomorfizma halkası, $\lambda_a(r) = ar$ olmak üzere $a \mapsto \lambda_a$ ile $R$'nin kendisine izomorftur. Burada neden karşıt halka yoktur? $R$ değişmeliyse iki teoremin de $\operatorname{End}_R(R) \cong R$ dediğini çıkarın.
:::

::: exercise exr:lmod-t2-summands {level=3}
$R = T_2(k)$, yani üst üçgen $2 \times 2$ matrisler olsun.

1. $R$'nin bütün idempotent elemanlarını bulun. (İpucu: bir idempotentin köşegeni $(0, 0)$, $(1, 0)$, $(0, 1)$ ya da $(1, 1)$ olur.)
2. ${}_R R = Re_{11} \oplus Re_{22}$ olduğunu gösterin ve $Re_{11}$ ile $Re_{22}$'yi sütunlar üzerindeki modüller olarak tarif edin.
3. @thm:lmod-end-of-r ve @thm:lmod-summands-idempotents sonuçlarını kullanarak, $N$ ve $K$ sıfırdan farklı olmak üzere ${}_R R = N \oplus K$ biçimindeki bütün ayrışımları bulun. $N$ ve $K$ her zaman $Re_{11}$ ve $Re_{22}$'ye izomorf müdür?
:::

::: exercise exr:lmod-double-commutant {level=3}
$J = J_3(0)$, $k$ üzerinde $3$ boyutlu nilpotent Jordan bloğu olsun.

1. $\{J\}'$ komütantının, $a + bJ + cJ^2$ polinomlarının $3$ boyutlu kümesi olduğunu gösterin.
2. $\{J\}''$ çift komütantının $\{J\}'$ komütantına eşit olduğunu gösterin.
3. @alg:lmod-commutant algoritmasını madde 1 için $9$ bilinmeyen üzerinde elle ya da paketle çalıştırın ve $3$ boyutunu kontrol edin.
:::

::: exercise exr:lmod-weyl-charp {level=3}
$k$, karakteristiği $p > 0$ olan bir cisim olsun ve $A_1$, @ex:lmod-path-algebras içindeki $k\langle X, \partial \rangle$ serbest cebirinin $\partial X - X\partial - 1$ ile üretilen iki yanlı ideale göre bölüm halkası olsun; böylece $A_1$ içinde @eq:lmod-weyl geçerlidir. (Karakteristiği $p$ olan bir cisim üzerinde bu halka, @def:lmod-weyl-algebra içindeki operatörler halkasından büyüktür, çünkü $\partial^p$, $k[x]$ üzerinde $0$ olarak etki eder.)

1. $x$ ile çarpmanın ve $d/dx$ türevinin $k[x]/(x^p)$ bölüm uzayı üzerinde etki ettiğini ve @eq:lmod-weyl bağıntısını sağladığını gösterin. Böylece $A_1$'in, karakteristik $0$'ın aksine, $p$ boyutlu bir modülü vardır.
2. $k$ üzerinde sonlu $n$ boyutlu her $A_1$-modülü için $p \mid n$ olduğunu gösterin. (İpucu: @prop:lmod-weyl-no-finite içindeki iz akıl yürütmesi.)
3. $A_1$ içinde $X^p$ ve $\partial^p$'nin $X$ ve $\partial$ ile değişmeli olduğunu, dolayısıyla $A_1$'in merkezinde olduğunu gösterin.
:::

::: exercise exr:lmod-kronecker {level=4 source=gabriel1972}
Kronecker sadağının, boyut vektörü $(1, 1)$ olan bir temsili, iki $k \to k$ dönüşümünü veren bir $(a, b)$ skaler ikilisidir.

1. $(a, b)$ ve $(a', b')$ ikililerinin ancak ve ancak bir $c \neq 0$ için $(a', b') = c(a, b)$ ise izomorf olduğunu gösterin.
2. $(0, 0)$'ın ayrışabilir, diğer her ikilinin ayrışmaz olduğunu gösterin. $(1, 1)$ boyutlu ayrışmaz temsillerin, $k$ üzerindeki projektif doğrunun noktalarına karşılık geldiğini çıkarın.
3. Sonsuz bir cisim üzerinde Kronecker sadağının, $A_2$'nin aksine, sonsuz sayıda ayrışmaz temsili olduğu sonucuna varın. Bu, Gabriel teoremiyle uyumludur, çünkü Kronecker sadağının çizgesi bir Dynkin diyagramı değildir.
:::

::: exercise exr:lmod-hamilton {level=4 source=hamilton1844}
Hamilton kuaterniyonları $i^2 = j^2 = k^2 = ijk = -1$ ile tanımladı. $\mathbb{H}$'yi kendi üzerinde bir sol modül olarak düşünün.

1. Tek alt modüllerinin $0$ ve $\mathbb{H}$ olduğunu gösterin.
2. @thm:lmod-end-of-r sonucunu ve @exr:lmod-quaternion-op alıştırmasını kullanarak $\operatorname{End}_\mathbb{H}(\mathbb{H}) \cong \mathbb{H}$ olduğunu gösterin.
3. $\mathbb{C} = \mathbb{R} + \mathbb{R}i$ sağdan etki ederken $\mathbb{H}$'nin $\mathbb{C}$-tabanı $1$, $j$'dir. $i$, $j$ ve $k$ ile sol çarpmanın $2 \times 2$ karmaşık matrislerini yazın ve bunlarla $ijk = -1$ olduğunu kontrol edin.
4. Sol çarpmayla $\mathbb{R}^4 = \mathbb{H}$'nin $\mathbb{H}$ üzerinde bir modül olduğunu, ama $\mathbb{R}^3$'ün hiçbir etkiyle $\mathbb{H}$ üzerinde modül olmadığını gösterin. (İpucu: bir bölme halkası üzerindeki modül, o halka üzerinde bir vektör uzayıdır.)
:::
