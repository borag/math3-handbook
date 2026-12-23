---
title: Fark denklemleri ve sıfır kararlılık
source: content/C1-numerical-analysis/11-multistep-methods/04-lmm-zero-stability.md
source_hash: "2a14037d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yöntemi $y' = 0$ denklemine uygulayın. Bu durumda $f = 0$ olur ve @eq:lmm-method denklemi $\sum_j \alpha_j y_{n + j} = 0$ biçimine gelir. Bu, $y_n$ için sabit katsayılı bir indirgeme bağıntısıdır. Kesin çözüm sabittir ve yöntem, başlangıç değerlerindeki her küçük değişiklikte değerlerini sınırlı tutmalıdır. Bu kısım, böyle indirgeme bağıntılarının bütün çözümlerini bulur.

## Doğrusal fark denklemleri

Sabit katsayılı, $k$ mertebesinden bir **doğrusal fark denklemi** (linear difference equation) şudur:
$$ \sum_{j = 0}^{k} \alpha_j x_{n + j} = 0 \qquad (n = 0, 1, 2, \dots) , $$ {#eq:lmm-difference}
burada $\alpha_k = 1$ ve $x_0, x_1, \dots$ karmaşık sayılardan oluşan bir dizidir. Karakteristik polinomu $\rho(\zeta) = \sum_j \alpha_j \zeta^{j}$ polinomudur. $\rho(\zeta) = 0$ ise $x_n = \zeta^{n}$ bir çözümdür, çünkü @eq:lmm-difference denkleminin sol tarafı $\zeta^{n} \rho(\zeta)$ olur. Çift katlı bir kök ikinci bir çözüm verir: $\rho(\zeta) = \rho'(\zeta) = 0$ olduğundan
$$ \sum_{j} \alpha_j (n + j) \zeta^{n + j} = \zeta^{n} \big( n \rho(\zeta) + \zeta \rho'(\zeta) \big) = 0 , $$
yani $x_n = n \zeta^{n}$ de bir çözümdür. Teorem, çözümlerin bunlardan ibaret olduğunu söyler.

::: theorem thm:lmm-difference-equation (Doğrusal bir fark denkleminin çözümleri) {lean="none: Mathlib has the geometric solutions of a linear recurrence, but not the general solution when the characteristic polynomial has repeated roots"}
$\alpha_0 \ne 0$ olsun ve $\rho$ polinomunun $m_1, \dots, m_r$ katlılıklı farklı kökleri $\zeta_1, \dots, \zeta_r$ olsun. Bir dizi, @eq:lmm-difference denklemini ancak ve ancak şu biçimdeyse sağlar:
$$ x_n = \sum_{i = 1}^{r} p_i(n) \, \zeta_i^{n} \qquad (n \ge 0) $$ {#eq:lmm-general-solution}
burada $p_i$ polinomlarının derecesi $m_i$'den küçüktür. $0 \le l < m_i$ için $n^{l} \zeta_i^{n}$ biçimindeki $k$ dizi, çözümler uzayının bir tabanıdır.
:::

::: proof
Bir çözüm $x_0, \dots, x_{k - 1}$ ile belirlenir, çünkü @eq:lmm-difference denklemi $x_{n + k}$ değerini kendinden önceki $k$ değerden verir ve başlangıç değerleri keyfî seçilebilir. Bu yüzden çözümler $k$ boyutlu bir $V$ vektör uzayı oluşturur. $X_n = (x_n, \dots, x_{n + k - 1})^{T}$ olsun. O zaman $X_{n + 1} = A X_n$ olur ve
$$ A = \begin{bmatrix} 0 & 1 & & \\ & \ddots & \ddots & \\ & & 0 & 1 \\ -\alpha_0 & -\alpha_1 & \cdots & -\alpha_{k - 1} \end{bmatrix} , $$ {#eq:lmm-companion}
bu matris, @def:rcf-companion tanımındaki $C(\rho)$ [[companion-matrix|eşlik matrisi]]nin devrigidir. Dolayısıyla $A$'nın karakteristik polinomu $\rho$'dur (A2, Bölüm 7) ve her $\zeta_i$, cebirsel katlılığı $m_i$ olan bir [[eigenvalue|özdeğer]]dir. Özuzayının boyutu 1'dir: $A v = \zeta v$ ise ilk $k - 1$ satır $v_{j + 1} = \zeta v_j$ verir, yani $v$, $(1, \zeta, \dots, \zeta^{k - 1})$ vektörünün bir katıdır. @thm:jor-existence gereğince $A = S J S^{-1}$ yazılır; burada $J$, her kök için tek bir [[jordan-block|Jordan bloğu]] $J_{m_i}(\zeta_i)$ içerir ve bu blokların boyutu $m_i$'dir.

Şimdi $x_n$, $X_n = A^{n} X_0 = S J^{n} S^{-1} X_0$ vektörünün ilk bileşenidir, yani $J^{n}$ matrisinin elemanlarının bir bileşimidir. $J_m(\zeta)^{n}$ matrisinin $(a, a + l)$ elemanı $\binom{n}{l} \zeta^{n - l}$'dir. Bu, $(\zeta I + N)^{n}$ için binom teoreminden gelir; burada $N^{l}$, ana köşegenin $l$ üstündeki köşegende birler bulunan matristir. $\rho(0) = \alpha_0 \ne 0$ olduğundan her $\zeta_i \ne 0$ ve $\binom{n}{l} \zeta^{n - l} = \zeta^{-l} \binom{n}{l} \zeta^{n}$ olur. Burada $\binom{n}{l} = n (n - 1) \cdots (n - l + 1)/l!$, $n$ cinsinden $l$ dereceli bir polinomdur ve $n < l$ için sıfırdır. Ayrıca $l < m_i$'dir. Böylece her çözüm, $n^{l} \zeta_i^{n}$ biçimindeki $k$ dizinin gerdiği $W$ uzayındadır. Bu durumda $V \subseteq W$ ve $\dim W \le k = \dim V$ olduğundan $V = W$ olur ve $k$ dizi doğrusal bağımsızdır.
:::

$\alpha_0 = 0$ ise 0 kökü, bir $n$'den sonra sıfır olan çözümler ekler. Adams yöntemlerinde $\rho(\zeta) = \zeta^{k - 1} (\zeta - 1)$ olur ve sol tarafta yalnızca $y_{n + k - 1}$ ile $y_{n + k}$ görünür. Teorem, her kökün nasıl etki ettiğini gösterir. $\lvert \zeta \rvert < 1$ olan bir kök, polinom çarpanı olsa bile sönen çözümler verir. Birim çember üzerindeki basit bir kök sınırlı bir çözüm verir. Çember üzerindeki katlı bir kök polinom hızında büyüme, dışarıdaki bir kök üstel büyüme verir. @fig:lmm-difference içindeki resim üç durumu gösteriyor.

::: figure fig:lmm-difference {fig=c1-lmm-difference width=0.95}
Mertebesi 2 olan üç fark denkleminin $x_0, \dots, x_{30}$ çözümleri: (a) $x_{n + 2} - 1.8 \cos(0.5) x_{n + 1} + 0.81 x_n = 0$, kökler $0.9 e^{\pm 0.5 i}$, sönen bir salınım; (b) $x_{n + 2} - 2 x_{n + 1} + x_n = 0$, çift katlı kök 1, $x_n = 1 + 0.1 n$ doğrusu; (c) $x_{n + 2} - 1.6 x_{n + 1} + 0.55 x_n = 0$, kökler $1.1$ ve $0.5$, $1.1^{n}$ gibi büyüme.
:::

## Kök koşulu

::: definition def:lmm-root-condition (Kök koşulu)
Bir $\rho$ polinomunun bütün kökleri $\lvert \zeta \rvert \le 1$ kapalı birim diskinde yer alıyorsa ve $\lvert \zeta \rvert = 1$ çemberi üzerindeki kökler basitse, $\rho$ polinomu **kök koşulu**nu (root condition) sağlar denir.
:::

::: lean def:lmm-root-condition
:::

::: definition def:lmm-zero-stable (Sıfır kararlı yöntem)
Birinci karakteristik polinomu kök koşulunu sağlayan doğrusal çok adımlı bir yönteme **sıfır kararlı** (zero-stable) denir.
:::

::: lean def:lmm-zero-stable
:::

@thm:lmm-difference-equation gereğince sıfır kararlılık, $\sum_j \alpha_j y_{n + j} = 0$ denkleminin bütün çözümlerinin sınırlı olması demektir. Ad, $h = 0$ durumuna gönderme yapar: $h \to 0$ iken @eq:lmm-method denkleminin sağ tarafı kaybolur ve yöntem bu indirgeme bağıntısına yakınsar. Adams yöntemleri sıfır kararlıdır, çünkü $\zeta^{k - 1} (\zeta - 1)$ polinomunun kökleri 0 ve 1'dir. BDF2'nin kökleri 1 ve $\frac{1}{3}$'tür, Milne-Simpson yönteminin basit kökleri 1 ve $-1$'dir, dolayısıyla ikisi de sıfır kararlıdır. Tutarlı bir yöntemin her zaman 1 kökü vardır ve sıfır kararlılık bu kökü basit yapar, yani $\rho'(1) \ne 0$ olur. Program kökleri sayısal olarak bulur ve koşulu bir toleransla test eder. Bu bölümdeki yöntemlerde kökler ya çemberden yeterince uzaktadır ya da tam üzerindedir, bu yüzden bu yaklaşım güvenlidir.

```go file=examples/C1/multistep/multistep.go region=root-condition
z := Roots(m)
for i, zi := range z {
    r := cmplx.Abs(zi)
    if r > 1+1e-6 {
        return false // a root outside the unit circle
    }
    if r < 1-1e-6 {
        continue
    }
    for j, zj := range z {
        if j != i && cmplx.Abs(zi-zj) < 1e-6 {
            return false // a multiple root on the circle
        }
    }
}
return true
```

::: proposition prop:lmm-unstable-example (Mertebesi 3 olan kararsız bir yöntem)
$y_{n + 2} + 4 y_{n + 1} - 5 y_n = h (4 f_{n + 1} + 2 f_n)$ yönteminin mertebesi 3, hata sabiti $\frac{1}{36}$'dır ve yöntem sıfır kararlı değildir. $y' = 0$, $y_0 = 0$ ve $y_1 = \varepsilon$ için yöntem şu değerleri verir:
$$ y_n = \frac{\varepsilon}{6} \big( 1 - (-5)^{n} \big) . $$
:::

::: proof
Mertebe ve $C_4 = \frac{1}{6}$ sabiti @sec:lmm-general kısmında hesaplandı ve $\sigma(1) = 6$'dır. $\rho(\zeta) = (\zeta - 1)(\zeta + 5)$ polinomunun kökleri 1 ve $-5$'tir. @thm:lmm-difference-equation gereğince $y_n = c_1 + c_2 (-5)^{n}$ olur ve $c_1 + c_2 = 0$, $c_1 - 5 c_2 = \varepsilon$ denklemleri $c_2 = -\varepsilon/6$ ve $c_1 = \varepsilon/6$ verir.
:::

::: lean prop:lmm-unstable-example
:::

$y_1$ içindeki $10^{-16}$ büyüklüğünde bir hata 40 adımda $5^{40}/6 \approx 1.5 \cdot 10^{27}$ çarpanıyla büyür. $y' = y$ üzerinde de aynısı olur: $h^{4}$ büyüklüğündeki her yerel hata, her adımda yaklaşık 5 çarpanıyla büyüyen bir çözüm başlatır. Daha küçük bir adım, $t = 1$'e kadar daha çok adım ve dolayısıyla daha çok büyüme demektir; @fig:lmm-opening içindeki resimde görülen budur. İndirgeme bağıntısı hataları büyütüyorsa, tek bir adımın mertebesi ve doğruluğu işe yaramaz.

## Eşlik matrisinin sınırlı kuvvetleri

Yakınsaklığın ispatı, sıfır kararlılığa sistemler ve bozulmuş indirgeme bağıntıları için de işleyen bir biçimde ihtiyaç duyar. Bu, @eq:lmm-companion matrisi hakkında bir ifadedir.

::: lemma lem:lmm-companion-norm (Eşlik matrisi ve kök koşulu) {lean="none: the proof needs the Jordan form of the companion matrix, and it is long"}
$A$, $\rho$ polinomunun @eq:lmm-companion matrisi olsun. Aşağıdakiler denktir:

1. $\rho$ kök koşulunu sağlar;
2. $A^{n}$ kuvvetleri, $n \ge 0$ için sınırlıdır;
3. $\lVert S^{-1} A S \rVert_\infty \le 1$ olacak biçimde tersinir bir karmaşık $S$ matrisi vardır.

3\. durumda, $\mathbb{C}^{k}$ üzerindeki $\lVert x \rVert_* = \lVert S^{-1} x \rVert_\infty$ normu için $\lVert A x \rVert_* \le \lVert x \rVert_*$ olur.
:::

::: proof
1'den 3'e. $A = S_0 J S_0^{-1}$, @thm:lmm-difference-equation teoreminin ispatındaki Jordan biçimi olsun; her kök için bir blok vardır. Boyutu 1 olan bir blok $\zeta$ sayısıdır ve $\lvert \zeta \rvert \le 1$'dir. Boyutu $m \ge 2$ olan bir blok katlı bir köke aittir, dolayısıyla kök koşulu gereğince $\lvert \zeta \rvert < 1$'dir. $\varepsilon = 1 - \lvert \zeta \rvert > 0$ ve $D = \operatorname{diag}(1, \varepsilon, \dots, \varepsilon^{m - 1})$ olsun. O zaman $D^{-1} J_m(\zeta) D$ matrisinin köşegeninde $\zeta$, köşegenin üstünde $\varepsilon$ bulunur, yani her satırdaki büyüklüklerin toplamı en çok $\lvert \zeta \rvert + \varepsilon = 1$ olur. $D$, bu ölçeklemelerin blok köşegen matrisi olsun; boyutu 1 olan bloklar için 1 alınır. $S = S_0 D$ olsun. O zaman $S^{-1} A S = D^{-1} J D$ matrisinin her satırındaki büyüklüklerin toplamı en çok 1'dir ve bu toplamların en büyüğü, $\lVert \cdot \rVert_\infty$ [[operator-norm|operatör normu]]dur.

3'ten 2'ye. $\lVert \cdot \rVert_*$ normunda her $n$ için $\lVert A^{n} x \rVert_* \le \lVert x \rVert_*$ olur ve $\mathbb{C}^{k}$ üzerindeki bütün normlar denktir.

2'den 1'e. $A v = \zeta v$, $v \ne 0$ ve $\lvert \zeta \rvert > 1$ ise $A^{n} v = \zeta^{n} v$ sınırsızdır. $\lvert \zeta \rvert = 1$ katlı bir kök ise Jordan biçiminde $m \ge 2$ olan bir $J_m(\zeta)$ bloğu vardır ve onun $n$. kuvvetinin $n \zeta^{n - 1}$ elemanı sınırsızdır. $J^{n} = S_0^{-1} A^{n} S_0$ olduğundan $A^{n}$ kuvvetleri de sınırsızdır.
:::

@fig:lmm-companion-powers içindeki resim, dört yöntem için $\lVert A^{n} \rVert_\infty$ değerlerini gösteriyor. 2. durumdaki sınır, sıfır kararlı bir yöntemde bile büyük olabilir. BDF6'da kuvvetler sınırlı kalır ama normları 17.4'e ulaşır, yani başlangıç değerlerindeki bir hata bu çarpanla büyüyebilir.

::: figure fig:lmm-companion-powers {fig=c1-lmm-companion-powers width=0.8}
Dört yöntemin eşlik matrisleri için $n = 0, \dots, 40$ değerlerinde, logaritmik ölçekte $\lVert A^{n} \rVert_\infty$ normu. Milne-Simpson yönteminin kökleri $\pm 1$'dir ve normu her $n$ için 1'dir. BDF6 sınırlı kalır, en çok 17.4 olur. Çember üzerinde çift katlı kökü olan $\rho(\zeta) = (\zeta - 1)^{2}$ için norm $2n + 1$'dir. Son çizgi, @prop:lmm-unstable-example önermesindeki $-5$ köklü yöntemdir; normu $5^{n}$ gibi büyür ve $n = 40$ için yaklaşık $10^{28}$ olur.
:::

::: check chk:lmm-zero-stability
1. $x_0 = 0$, $x_1 = 1$ için $x_{n + 2} - x_{n + 1} - x_n = 0$ denklemini çözün.
2. $\rho(\zeta) = \zeta^{3} - \zeta$ olan yöntem sıfır kararlı mı? $\rho(\zeta) = \zeta^{3} - \zeta^{2} - \zeta + 1$ olan yöntem?
3. BDF2 için @eq:lmm-companion matrisini yazın ve özdeğerlerini verin.
:::
