---
title: Alıştırmalar
source: content/A5-galois-theory/11-algebraic-closure/exercises.md
source_hash: "17d38c81"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:aclo-real-algebraic {level=1}
$A = \overline{\mathbb{Q}} \cap \mathbb{R}$ gerçek cebirsel sayılar cismi olsun. $A$'nın cebirsel kapalı olmadığını ve $A(i) = \overline{\mathbb{Q}}$ olduğunu gösterin. ($\alpha \in \overline{\mathbb{Q}}$ için $(\alpha + \bar\alpha)/2$ ve $(\alpha - \bar\alpha)/2i$ ile verilen gerçek ve sanal kısımlara bakın.)
:::

::: exercise exr:aclo-qpi {level=1}
$\mathbb{Q}(\pi)/\mathbb{Q}$ cebirsel midir? $\operatorname{trdeg}_{\mathbb{Q}} \mathbb{Q}(\pi)$ değerini ve $[\mathbb{Q}(\pi) : \mathbb{Q}(\pi^2)]$ derecesini bulun. $\mathbb{Q}(\pi)$, $\mathbb{Q}(\pi^2)$ ile izomorf mudur?
:::

::: exercise exr:aclo-basis-examples {level=1}
$x$, $y$, $z$ bağımsız değişkenler olmak üzere, aşağıdaki cisimlerin her biri için $\mathbb{Q}$ üzerinde bir aşkınlık tabanını ve aşkınlık derecesini bulun:

1. $\mathbb{Q}(x, y, z, \sqrt{xy}, (x + y)/z)$;
2. $\mathbb{Q}(x, \sqrt x, \sqrt[3]{x})$;
3. $\mathbb{Q}(x + y, x - y, xy)$.
:::

::: exercise exr:aclo-sin-one {level=1}
@prop:aclo-hermite-lindemann önermesini kullanarak $\sin 1$, $\cos 1$ ve $\ln 3$ sayılarının aşkın olduğunu gösterin. ($\sin 1$ cebirsel olsaydı $e^i$ ne olurdu?)
:::

::: exercise exr:aclo-fp-count {level=1}
@prop:aclo-fpbar önermesini kullanarak $\overline{\mathbb{F}}_2$ içinde $\mathbb{F}_2$ üzerinde derecesi tam 4 olan elemanların ve derecesi tam 12 olan elemanların sayısını bulun. $\mathbb{F}_2$ üzerinde derecesi 12 olan kaç tane monik indirgenemez polinom vardır?
:::

::: exercise exr:aclo-two-factorial {level=2}
$\sum_{k=1}^{\infty} 2^{-k!}$ sayısının bir Liouville sayısı olduğunu gösterin. Daha genel olarak, her $b \geq 2$ tam sayısı için $\sum_{k=1}^\infty b^{-k!}$ sayısının bir Liouville sayısı olduğunu gösterin.
:::

::: exercise exr:aclo-symmetric-independent {level=2}
$\mathbb{Q}(x, y)$ içinde $x + y$ ve $xy$ elemanlarının $\mathbb{Q}$ üzerinde cebirsel bağımsız olduğunu gösterin. ($x$ ve $y$, $T^2 - (x + y)T + xy$ polinomunun kökleri olduğundan $\mathbb{Q}(x, y)$ cismi $\mathbb{Q}(x + y, xy)$ üzerinde cebirseldir. Aşkınlık derecelerini karşılaştırın.) Aynısını üç değişkendeki $e_1, e_2, e_3$ için yapın.
:::

::: exercise exr:aclo-cone {level=2}
$x^2 + y^2 - z^2$ polinomu $\mathbb{Q}[x, y, z]$ içinde indirgenemezdir. $F$, $\mathbb{Q}[x, y, z]/(x^2 + y^2 - z^2)$ halkasının kesirler cismi olsun. $\operatorname{trdeg}_{\mathbb{Q}} F = 2$ olduğunu gösterin. Sonra $t = y/(z + x)$ için $F = \mathbb{Q}(z, t)$ olduğunu, yani $F$'nin saf aşkın olduğunu gösterin. (@prop:aclo-circle önermesini $x/z$ ve $y/z$ üzerine uygulayın.)
:::

::: exercise exr:aclo-t-squared {level=2}
$[\mathbb{Q}(t) : \mathbb{Q}(t^2)] = 2$ ve $[\mathbb{Q}(t) : \mathbb{Q}(t^3/(t + 1))] = 3$ olduğunu gösterin ve her durumda $t$'nin minimal polinomunu verin. $(at + b)/(ct + d)$ biçimindeki hangi $u$ için $\mathbb{Q}(u) = \mathbb{Q}(t)$ olur?
:::

::: exercise exr:aclo-countable-closure {level=2}
Sayılabilir bir cismin cebirsel bir genişlemesinin sayılabilir olduğunu gösterin. Buradan $\overline{\mathbb{F}}_p$, $\overline{\mathbb{Q}}$ ve $\mathbb{Q}(t)$'nin bir cebirsel kapanışının sayılabilir olduğunu ve bunların hiçbirinin $\mathbb{C}$ ile izomorf olmadığını çıkarın.
:::

::: exercise exr:aclo-compute {level=2 compute=true}
`examples/A5/transcend` paketini kullanın.

1. `Digits(30)` ve $n = 1, \dots, 4$ için `LiouvillePartial(n)` değerlerini yazdırın.
2. $n = 1, \dots, 4$ ve $d = 2, 3, 4$ için `LogScaledError(n, d)` tablosunu yapın. Hangi ikililerde $q_n^d\,|L - p_n/q_n|$ değeri $10^{-20}$'den küçüktür?
3. `SqrtTwoMin(1000)` değerini @ex:aclo-sqrt2 örneğindeki $1/(2\sqrt 2 + 1)$ sınırıyla karşılaştırın.
4. `TrDeg` kullanarak $\mathbb{Q}(x + y + z, xy + yz + zx, xyz, x^2 + y^2 + z^2)$ cisminin ve yalnızca $x^2 + y^2 + z^2$ elemanının ürettiği cismin aşkınlık derecesini bulun.
:::

::: exercise exr:aclo-lean {level=2 lean=true}
Mathlib'de `liouvilleNumber m`, $\sum_{i \geq 0} m^{-i!}$ toplamıdır. $0! = 1! = 1$ olduğundan bu toplam 1. basamağı iki kez sayar. Dolayısıyla `liouvilleNumber 10`, $L + 1/10 = 0.210001\dots$ sayısıdır. Bu sayının $\mathbb{Z}$ üzerinde aşkın olduğunu Lean'de ispatlayın. `liouville_liouvilleNumber` lemması, $m \geq 2$ için bu sayının bir Liouville sayısı olduğunu söyler. `Liouville.transcendental` ise @cor:aclo-liouville-transcendental sonucudur.

```lean
example : Transcendental ℤ (liouvilleNumber 10) := by
  sorry
```
:::

::: lean exr:aclo-lean
:::

::: exercise exr:aclo-countable-construction {level=3}
$K$ sayılabilir bir cisim olsun. $K$ üzerindeki derecesi en az 1 olan monik polinomları $f_1, f_2, \dots$ olarak listeleyin. $E_0 = K$ olsun ve $E_n$, $f_n$ polinomunun $E_{n-1}$ üzerindeki bir parçalanma cismi olsun. $E_n$ cisimlerinin birleşiminin $K$'nin bir cebirsel kapanışı olduğunu gösterin. Bu, @thm:aclo-existence teoremini sayılabilir cisimler için Zorn lemması olmadan ispatlar. (Birleşim üzerindeki bir polinomun katsayıları bir $E_n$ içindedir. Köklerinin her birinin $K$ üzerinde cebirsel olduğunu ve böyle bir kökün $K$ üzerindeki minimal polinomunun bir $f_N$ olduğunu gösterin.)
:::

::: exercise exr:aclo-cbrt2 {level=3}
$\alpha = \sqrt[3]{2}$ olsun. $p^3 - 2q^3 = (p - \alpha q)(p^2 + \alpha pq + \alpha^2q^2)$ eşitliğini kullanarak, her $p$ tam sayısı ve her $q \geq 1$ tam sayısı için şu eşitsizliğin geçerli olduğunu gösterin:
$$ \Big|\alpha - \frac pq\Big| \geq \frac{1}{(3\alpha^2 + 3\alpha + 1)\,q^3} \approx \frac{0.105}{q^3} $$
Bunu @thm:aclo-liouville ispatının verdiği sabitle karşılaştırın.
:::

::: exercise exr:aclo-tower-additive {level=3}
$K \subseteq L \subseteq M$ cisimler olsun. $B$, $L/K$ için bir aşkınlık tabanı ve $C$, $M/L$ için bir aşkınlık tabanı olsun. $B \cup C$ kümesinin $M/K$ için bir aşkınlık tabanı olduğunu ve şu eşitliğin geçerli olduğunu gösterin:
$$ \operatorname{trdeg}_K M = \operatorname{trdeg}_K L + \operatorname{trdeg}_L M . $$
:::

::: exercise exr:aclo-c-subfield {level=3}
$\mathbb{C}$'nin kendisinin has bir alt cismiyle izomorf olduğunu gösterin. ($\mathbb{C}/\mathbb{Q}$ için bir $B$ aşkınlık tabanından bir $b$ elemanını çıkarın ve $\mathbb{Q}(B \setminus \{b\})$ üzerinde cebirsel olan elemanları alın.)
:::

::: exercise exr:aclo-galois-qbar {level=3}
$p_1, p_2, \dots$ asal sayılar olsun ve $F = \mathbb{Q}(\sqrt{p_1}, \sqrt{p_2}, \dots) \subseteq \overline{\mathbb{Q}}$ olsun. Her $n$ için $\sqrt{p_{n+1}} \notin \mathbb{Q}(\sqrt{p_1}, \dots, \sqrt{p_n})$ olduğunu varsayın. Her $\varepsilon_1, \varepsilon_2, \dots$ işaret dizisi için $\sqrt{p_k} \mapsto \varepsilon_k\sqrt{p_k}$ olan bir $F$ otomorfizmasının var olduğunu gösterin. Sonra @thm:aclo-uniqueness teoremini kullanarak $\overline{\mathbb{Q}}$'nun sayılamaz çoklukta otomorfizması olduğunu gösterin.
:::

::: exercise exr:aclo-luroth-subfield {level=3}
$M = \mathbb{Q}(t^2 + t^{-2}, t^3 + t^{-3}) \subseteq \mathbb{Q}(t)$ olsun. $M = \mathbb{Q}(u)$ olacak şekilde bir $u$ bulun ve $[\mathbb{Q}(t) : M]$ değerini hesaplayın. (İki üreteci de $w = t + 1/t$ cinsinden yazın.) Sonra $\mathbb{Q} \subsetneq M \subseteq \mathbb{Q}(t)$ olan her $M$ cisminin $\mathbb{Q}(t)$ ile izomorf olduğunu gösterin.
:::

::: exercise exr:aclo-liouville-1844 {level=4 source=liouville1844}
Liouville, aşkın sayıları hızlı yakınsayan serilerden kurdu. $a_k \in \{1, 2\}$ olan her $(a_k)$ dizisi için $\sum_k a_k 10^{-k!}$ sayısının bir Liouville sayısı olduğunu gösterin. Buradan sayılamaz çoklukta Liouville sayısı olduğunu ve Liouville sayıları kümesinin $\mathbb{R}$ içinde yoğun olduğunu çıkarın.
:::

::: exercise exr:aclo-cantor-1874 {level=4 source=cantor1874}
Cantor, tam sayı katsayılı, $\gcd(a_0, \dots, a_n) = 1$ ve $a_n > 0$ olan indirgenemez $a_nx^n + \dots + a_0$ polinomunun yüksekliğini $N = n - 1 + |a_0| + \dots + |a_n|$ olarak tanımladı. Bu, en büyük $|a_i|$ değeri olan @alg:aclo-enumerate algoritmasındaki yükseklikten farklıdır. Verilen bir yükseklikte yalnızca sonlu sayıda polinom olduğunu ve böylece gerçek cebirsel sayıların yüksekliğe göre listelenebileceğini gösterin. Yükseklikleri 1, 2 ve 3 olan gerçek cebirsel sayıları listeleyin ve yüksekliği 4 olanları sayın.
:::
