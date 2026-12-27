---
title: Köklerle çözmek
source: content/A5-galois-theory/08-radicals/01-kumm-radicals.md
source_hash: "40c60d0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^2 + bx + c$ polinomunun kökleri $(-b \pm \sqrt{b^2 - 4c})/2$ ifadesiyle verilir. Her kök, katsayılardan dört cisim işlemi ve bir karekök ile elde edilir. Bu kısımda üçüncü dereceden polinom için aynı türden bir formül bulacağız, sonra da “köklerle” ifadesini kesinleştireceğiz.

## Cardano formülü

$x = y - a/3$ yerine koyması, $x^3 + ax^2 + bx + c$ polinomunu $y$ cinsinden, kare terimi olmayan bir üçüncü dereceden polinoma çevirir. Bu yüzden $x^3 + px + q$ biçimindeki indirgenmiş bir kübiği çözmek yeterlidir. $x = u + v$ deneyin. $(u + v)^3 = u^3 + v^3 + 3uv(u + v)$ olduğundan
$$ x^3 + px + q = u^3 + v^3 + q + (3uv + p)(u + v) . $$
$u$ ve $v$ değerlerini $uv = -p/3$ olacak şekilde seçin. O zaman son terim sıfırlanır ve $u^3 + v^3 = -q$ olması gerekir. Demek ki $u^3$ ve $v^3$ küplerinin toplamı $-q$, çarpımı $-p^3/27$'dir. Bunlar, kök formülüyle çözülen $z^2 + qz - p^3/27$ ikinci dereceden polinomunun iki köküdür.

::: proposition prop:kumm-cardano (Cardano formülü)
$p, q \in \mathbb{C}$ ikisi birden 0 olmayan sayılar olsun. $q^2/4 + p^3/27$ sayısının, $-q/2 + d \neq 0$ olacak şekilde bir $d$ karekökünü ve $-q/2 + d$ sayısının bir $u$ küpkökünü seçin. $v = -p/(3u)$ alın. O zaman $x^3 + px + q$ polinomunun katlılıklarıyla birlikte kökleri şunlardır:
$$ u + v, \qquad \omega u + \omega^2 v, \qquad \omega^2 u + \omega v . $$
:::

::: proof
$d$ seçimi mümkündür. $d = 0$ ve $-q/2 + d = 0$ ise $q = 0$ ve $p^3 = 27d^2 = 0$ olur, bu da varsayımla çelişir. $d \neq 0$ ise $-q/2 \pm d$ iki değeri farklıdır, bu yüzden bunlardan biri 0 değildir.

$(-q/2 + d)(-q/2 - d) = q^2/4 - d^2 = -p^3/27$ olduğundan $v^3 = -p^3/(27u^3) = -q/2 - d$ buluruz. Böylece $u^3 + v^3 = -q$ ve $uv = -p/3$ olur. Sonra, sağ tarafı $\omega^3 = 1$ ve $1 + \omega + \omega^2 = 0$ ile açmak şu özdeşliği ispatlar:
$$ a^3 + b^3 + c^3 - 3abc = (a + b + c)(a + \omega b + \omega^2 c)(a + \omega^2 b + \omega c) . $$
$a = -x$, $b = u$ ve $c = v$ koyun. Sol taraf $-x^3 + u^3 + v^3 + 3uvx = -(x^3 + px + q)$ olur. Sağ taraf $(-x + u + v)(-x + \omega u + \omega^2 v)(-x + \omega^2 u + \omega v)$ olur. İki tarafı $-1$ ile çarpmak şunu verir:
$$ x^3 + px + q = (x - (u + v))(x - (\omega u + \omega^2 v))(x - (\omega^2 u + \omega v)) . $$
:::

::: lean prop:kumm-cardano
:::

@prop:kumm-cardano önermesindeki üç ifadeye **Cardano formülü** (Cardano's formula) denir. Açık yazıldığında ilk kök şudur:
$$ x = \sqrt[3]{-\frac q2 + \sqrt{\frac{q^2}{4} + \frac{p^3}{27}}} + \sqrt[3]{-\frac q2 - \sqrt{\frac{q^2}{4} + \frac{p^3}{27}}} , $$
burada iki küpkökün çarpımı $-p/3$ olmalıdır. Aşağıdaki algoritma önermeyi izler. İspatta olduğu gibi ikinci küpkökü birinciden seçer.

::: algorithm alg:kumm-cardano (Cardano formülü)
1. $d$, $q^2/4 + p^3/27$ sayısının bir karekökü olsun
2. $u$, $-q/2 + d$ sayısının bir küpkökü olsun; $u = 0$ ise $-q/2 - d$ sayısının bir küpkökü olsun
3. $u \neq 0$ ise $v \gets -p/(3u)$ alın, değilse $v \gets 0$ alın
4. $u + v$, $\omega u + \omega^2 v$, $\omega^2 u + \omega v$ değerlerini döndürün
:::

```go file=examples/A5/radicals/radicals.go region=cardano
d := cmplx.Sqrt(q*q/4 + p*p*p/27) // the square root in the formula
u := Cbrt(-q/2 + d)
if cmplx.Abs(u) < 1e-12 {
    u = Cbrt(-q/2 - d) // use the other sign when this cube root is 0
}
var v complex128
if u != 0 {
    v = -p / (3 * u) // choose v so that uv = -p/3
}
w := Omega
return [3]complex128{u + v, w*u + w*w*v, w*w*u + w*v}
```

::: example ex:kumm-bombelli (Karmaşık küpköklerden üç gerçek kök)
$x^3 - 15x - 4$ polinomunu alın, yani $p = -15$ ve $q = -4$. O zaman $q^2/4 + p^3/27 = 4 - 125 = -121$ ve $d = 11i$ olur. $2 + 11i$ sayısının bir küpkökü $u = 2 + i$'dir, çünkü
$$ (2 + i)^3 = 8 + 12i - 6 - i = 2 + 11i . $$
Sonra $v = 15/(3(2 + i)) = 5/(2 + i) = 2 - i$ ve ilk kök $u + v = 4$ olur. $v = \bar u$ ve $\omega^2 = \bar\omega$ olduğundan diğer iki kök $2\operatorname{Re}(\omega u) = -2 - \sqrt 3$ ve $2\operatorname{Re}(\omega^2 u) = -2 + \sqrt 3$ sayılarıdır.
:::

Üç kök de gerçektir, ama formül onlara $2 \pm 11i$ karmaşık sayıları üzerinden ulaşır. Bu durum, üç farklı gerçek kökü olan her kübik için geçerlidir: o zaman $q^2/4 + p^3/27 < 0$ olur; @sec:kumm-cubic-quartic kısmı bunu gösterir. Kübik indirgenemez olduğunda bu durumun eski adı casus irreducibilis'tir ve @exr:kumm-casus alıştırması, bu durumda yalnızca gerçek sayıların kökleriyle yazılan hiçbir formülün bundan kaçınamayacağını ispatlar.

::: pitfall pit:kumm-pair-roots (Küpkökler doğru eşleştirilmelidir)
Yazılı formüldeki iki küpkökün her birinin üç değeri vardır ve bu dokuz toplam verir. Bunların yalnızca üçü köktür. $x^3 - 15x - 4$ için $(2 + i) + \omega(2 - i)$ toplamı gerçek değildir, bu yüzden kök değildir. $uv = -p/3$ koşulu doğru çiftleri seçer.
:::

## Kök genişlemeleri

Köklerle yazılan bir formül, cevabını adım adım kurar. Her adım, daha önce kurulmuş bir elemanın $n$. dereceden kökünü alır. $K \subseteq \mathbb{C}$ cismi üzerinde $x^3 + px + q$ için adımlar şunlardır:
$$ K \subseteq K(d) \subseteq K(d, \omega) \subseteq K(d, \omega, u) , $$
burada $d^2 \in K$, $\omega^3 = 1 \in K$ ve $u^3 = -q/2 + d \in K(d)$ olur. Burada $d$, @prop:kumm-cardano önermesindeki gibi seçilir, bu yüzden $p = q = 0$ değilse $u \neq 0$ olur. $u \neq 0$ iken kübiğin üç kökü de son cisimdedir, çünkü $v = -p/(3u)$. $p = q = 0$ iken tek kök 0'dır.

::: definition def:kumm-radical-extension (Kök genişlemesi)
$K$, karakteristiği 0 olan bir cisim olsun. $K$ üzerinde bir **kök kulesi** (radical tower), her $i$ için $K_i = K_{i-1}(\alpha_i)$ ve bir $n_i \geq 1$ tam sayısı için $\alpha_i^{n_i} \in K_{i-1}$ olan şu biçimde bir cisim zinciridir:
$$ K = K_0 \subseteq K_1 \subseteq \dots \subseteq K_r $$
$K$ üzerinde bir kök kulesi için $L = K_r$ ise $L/K$ genişlemesine **kök genişlemesi** (radical extension) denir.
:::

::: lean def:kumm-radical-extension
:::

Örneğin $\mathbb{Q}(\sqrt[3]{2}, \omega)$, $\alpha_1 = \omega$, $n_1 = 3$, $\alpha_2 = \sqrt[3]{2}$ ve $n_2 = 3$ ile $\mathbb{Q}$ üzerinde bir kök genişlemesidir. $\mathbb{Q}(\sqrt{1 + \sqrt 2})$ cismi, $\alpha_1 = \sqrt 2$ ve $\alpha_2 = \sqrt{1 + \sqrt 2}$ ile kök genişlemesidir. Bir kök genişlemesinin normal olması gerekmez: $\mathbb{Q}(\sqrt[3]{2})$ kök genişlemesidir ama $\mathbb{Q}$ üzerinde normal değildir.

Her $n_i$ sayısını asal alabiliriz. $\alpha^{ab} \in K$ ise $\beta = \alpha^b$ için $\beta^a \in K$ olur ve $\alpha^b = \beta \in K(\beta)$ olur. Böylece $K \subseteq K(\alpha)$ adımı, üsleri $a$ ve $b$ olan $K \subseteq K(\beta) \subseteq K(\beta, \alpha)$ adımlarına ayrılır. Bunu yinelemek her üssü asal çarpanlarına ayırır.

::: definition def:kumm-solvable-radicals (Köklerle çözülebilir)
$K$, karakteristiği 0 olan bir cisim olsun. $f \in K[x]$ olsun. Bir $R/K$ kök genişlemesi ve $f$'nin $K$ üzerinde $L \subseteq R$ koşulunu sağlayan bir $L$ parçalanma cismi varsa $f$'ye $K$ üzerinde **köklerle çözülebilir** (solvable by radicals) polinom denir.
:::

::: lean def:kumm-solvable-radicals
:::

Yukarıdaki kule, $\mathbb{C}$'nin bir alt cismi üzerindeki her kübiğin köklerle çözülebilir olduğunu gösterir. Tanım yalnızca köklerin bir kök genişlemesinde bulunmasını ister. Parçalanma cisminin kendisinin kök genişlemesi olması gerekmez; sonraki tuzak bunu gösterir.

::: pitfall pit:kumm-contained (Çözülebilir olmak, parçalanma cisminin kök genişlemesi olması demek değildir)
$x^3 - 3x + 1$ polinomunun kökleri $k = 1, 2, 4$ için $a_k = 2\cos(2\pi k/9)$ sayılarıdır ve $a_1^2 - 2 = a_2$, $a_2^2 - 2 = a_4$ olur. Bu yüzden parçalanma cismi, derecesi 3 olan ve $\mathbb{R}$ içinde kalan $L = \mathbb{Q}(a_1)$ cismidir. $a_1 = \zeta + \zeta^{-1}$ olduğundan $L$, $\zeta = e^{2\pi i/9}$ ve $\zeta^3 = \omega$ olan $\mathbb{Q}(\omega, \zeta)$ kök genişlemesinin içindedir. Ama $L$, $\mathbb{Q}$ üzerinde kök genişlemesi değildir. Tepesi $L$ olan bir kök kulesinde dereceler çarpılınca 3 eder. Bu yüzden bir adımın derecesi 3, diğerlerinin derecesi 1'dir ve bu adım $\beta^n \in \mathbb{Q}$ olmak üzere $\mathbb{Q} \subseteq \mathbb{Q}(\beta) = L$ adımıdır. $\beta$'nın eşlenikleri $x^n - \beta^n$ polinomunun kökleridir, bu yüzden $\eta^n = 1$ olmak üzere $\eta\beta$ biçimindedir. $L$ bir parçalanma cismi olduğundan bunlar $L \subseteq \mathbb{R}$ içindedir. Gerçek olanlar yalnızca $\pm\beta$ sayılarıdır. Demek ki $\beta$'nın en çok iki eşleniği vardır; bu da 3. dereceyle çelişir.
:::

::: check chk:kumm-radicals
1. $x^3 + 6x - 20$ polinomunu Cardano formülüyle çözün. $1 + \sqrt 3$ sayısının $10 + 6\sqrt 3$ sayısının bir küpkökü olduğunu gösterin.
2. $\mathbb{Q}$ üzerinde, tepesi $\sqrt{2} + \sqrt[3]{1 + \sqrt 5}$ sayısını içeren bir kök kulesi yazın.
3. $\mathbb{Q}(\sqrt 2, \sqrt 3)$, $\mathbb{Q}$ üzerinde bir kök genişlemesi midir? Normal midir?
:::
