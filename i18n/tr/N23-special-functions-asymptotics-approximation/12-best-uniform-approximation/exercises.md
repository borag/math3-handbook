---
title: Alıştırmalar
source: content/N23-special-functions-asymptotics-approximation/12-best-uniform-approximation/exercises.md
source_hash: "f95f5f1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:chba-constant {level=1}
1. $[-1, 2]$ üzerinde $f(x) = x^3 - x$ için en iyi sabiti, hatayı ve alternasyon noktalarını bulun.
2. Bunun en iyisi olduğunu @prop:chba-certificate önermesinin hangi noktaları ve hangi $\lambda_i$ sayıları gösterir?
:::

::: exercise exr:chba-cubic-line {level=1}
$[0, 1]$ üzerinde $x^3$ için en iyi doğruyu ve hatasını bulun.
:::

::: exercise exr:chba-next-degree {level=1}
1. $E_n(T_{n+1}) = 1$ olduğunu ve derecesi en çok $n$ olan en iyi polinomun 0 olduğunu gösterin.
2. $m \ge 1$ olsun. Her $n \ge 0$ için $E_n(T_m)$ nedir?
:::

::: exercise exr:chba-even-span {level=1}
$V$, $1$ ile $x^2$'nin gerdiği uzay ve $f(x) = x$ olsun.

1. $V$'nin $[0, 1]$ üzerinde bir Haar uzayı olduğunu gösterin. Orada $f$'ye en iyi yaklaşımı bulun.
2. $V$'nin $[-1, 1]$ üzerinde bir Haar uzayı olmadığını gösterin. Orada $f$'nin $V$'ye uzaklığını ve bütün en iyi yaklaşımları bulun.
:::

::: exercise exr:chba-trigonometric {level=2}
1. $t(\theta) = a_0 + \sum_{k=1}^m (a_k \cos k\theta + b_k \sin k\theta)$ gerçek trigonometrik polinomlarının, çember üzerinde boyutu $2m + 1$ olan bir Haar uzayı oluşturduğunu gösterin.
2. $\cos \theta$ ile $\sin \theta$'nın gerdiği uzayın boyutu 2'dir. Bu, çember üzerinde bir Haar uzayı mıdır? $[0, 3]$ üzerinde bir Haar uzayı mıdır?
:::

::: exercise exr:chba-exponentials {level=2}
1. $\lambda_1, \dots, \lambda_n$ farklı gerçek sayılar olsun. Katsayılarının hepsi birden 0 olmayan bir $\sum_i a_i e^{\lambda_i x}$ toplamının en çok $n - 1$ gerçek sıfırı olduğunu gösterin. Rolle teoremini kullanın.
2. $0 < a < b$ için $x^{\lambda_1}, \dots, x^{\lambda_n}$'nin $[a, b]$ üzerinde boyutu $n$ olan bir Haar uzayı gerdiğini gösterin.
:::

::: exercise exr:chba-symmetry {level=2}
$V$, $K$ üzerinde bir Haar uzayı ve $\varphi \colon K \to K$, her $v \in V$ için $v \circ \varphi \in V$ olan bir homeomorfizma olsun. $f \in C(K)$ olsun.

1. $f \circ \varphi = f$'nin $Pf \circ \varphi = Pf$'yi, $f \circ \varphi = -f$'nin ise $Pf \circ \varphi = -Pf$'yi verdiğini gösterin.
2. $f \in C[-1, 1]$ bir tek fonksiyon ve $m \ge 1$ olsun. $E_{2m}(f) = E_{2m-1}(f)$ olduğunu gösterin.
3. $f$, çember üzerinde sürekli olsun ve $f(\theta + \pi) = -f(\theta)$'yı sağlasın. Derecesi en çok $m$ olan en iyi trigonometrik polinomunda hangi frekanslar bulunabilir?
:::

::: exercise exr:chba-convex-line {level=2}
$f \in C[a, b]$ kesin dışbükey olsun.

1. $f$ için en iyi doğrunun eğiminin, kirişin $s = \frac{f(b) - f(a)}{b - a}$ eğimi olduğunu gösterin. $t$, $f(x) - sx$'in en küçük olduğu nokta olsun. En iyi doğruyu ve hatasını $a$ ve $t$ cinsinden bulun.
2. Hatanın ekstrem olduğu tam olarak üç nokta bulunduğunu gösterin.
3. $[1, 2]$ üzerinde $\frac1x$ için en iyi doğruyu bulun ve hatayı @prop:chba-pole önermesiyle karşılaştırın.
:::

::: exercise exr:chba-cosine-bound {level=2}
1. Beş nokta kullanarak $[-1, 1]$ üzerinde $E_3(\cos x) \ge \frac14 \big( \cos 1 - 2 \cos \frac{1}{\sqrt2} + 1 \big) = 0.00495328$ olduğunu gösterin.
2. $E_3(\cos x)$'i, @exr:chba-convex-line ve $[0, 1]$ üzerindeki $\cos \sqrt s$ fonksiyonu yardımıyla altı basamakla bulun.
:::

::: exercise exr:chba-leading {level=2}
1. $p(x) = \alpha x^n + \cdots$ polinomunun derecesi en çok $n \ge 1$ olsun ve $[-1, 1]$ üzerinde $|p| \le 1$ olsun. $|\alpha| \le 2^{n-1}$ eşitsizliğini @thm:chba-growth teoreminden elde edin.
2. Gerçek katsayılı ve $n \ge 1$ olan her $x^n + \cdots$ polinomunun, uzunluğu 4 olan her kapalı aralıkta mutlak değeri en az 2 olan bir değer aldığını gösterin.
:::

::: exercise exr:chba-gamma-constants {level=2}
1. $V$, en az iki noktası olan kompakt bir $K$ üzerindeki sabitlerin uzayı olsun. Her $f$ için @thm:chba-strong içindeki en büyük $\gamma$'yı bulun.
2. $V$, $[1, 2]$ üzerinde $x$'in katlarının uzayı ve $f = 1$ olsun. En iyi yaklaşımı ve en büyük $\gamma$'yı bulun.
:::

::: exercise exr:chba-mean-power {level=2}
1. $[-1, 1]$ üzerinde $x^{n+1}$'e, derecesi en çok $n$ olan polinomlarla ortalama anlamında en iyi yaklaşımı bulun ve hatanın $2^{-n}$ olduğunu gösterin.
2. Gerçek katsayılı ve $m \ge 1$ olan her $p(x) = x^m + \cdots$ polinomu için $\int_{-1}^1 |p| \, dx \ge 2^{1-m}$ olduğunu gösterin.
:::

::: exercise exr:chba-root {level=3}
Şu sayıları ve fonksiyonu alın: $u = 1.191488$, $u^3 - u = \frac12$'nin gerçek çözümü, $d = \frac{u - 1}{2(u + 1)} = 0.0436890$ ve
$$ r(x) = \frac{d + (u + 2) x}{1 + 2u x} . $$

1. $y = \sqrt x$ ile şunu gösterin:
$$ \sqrt x - r(x) - d = \frac{2u (y - 1)(y - u + 1)^2}{1 + 2u y^2} , \qquad \sqrt x - r(x) + d = \frac{2u y (y - y_2)^2}{1 + 2u y^2} , \quad y_2 = \frac{1}{\sqrt{2u}} . $$
2. $r$'nin, $[0, 1]$ üzerinde $\sqrt x$'e $(1, 1)$ tipinden en iyi yaklaşım olduğunu gösterin.
3. $[-1, 1]$ üzerinde $|x|$ için $(2, 2)$ tipinden en iyi fonksiyon hangisidir? Hatayı $E_4(|x|) = 0.0676209$ ile karşılaştırın.
:::

::: exercise exr:chba-large-exponents {level=3}
$V$, $[a, b]$ üzerinde bir Haar uzayı, $f \in C[a, b]$ ve $p$ en iyi yaklaşım olsun. $s \ge 1$ için $\lVert g \rVert_s = \big( \int_a^b |g|^s \, dx \big)^{1/s}$ olsun ve $p_s \in V$, $\lVert f - p_s \rVert_s$'yi olabildiğince küçük yapsın. $s \to \infty$ iken $p_s \to p$ yakınsamasının düzgün olduğunu gösterin.
:::

::: exercise exr:chba-disc {level=3}
$V \subseteq C(K)$, tabanı $v_1$, $v_2$ olan, boyutu 2 olan bir doğrusal uzay olsun. $x, y \in K$ için $D(x, y) = v_1(x) v_2(y) - v_2(x) v_1(y)$ olsun.

1. $V$'nin ancak ve ancak her $x \ne y$ için $D(x, y) \ne 0$ ise bir Haar uzayı olduğunu gösterin.
2. $K$ bir disk ya da bir çember ise boyutu 2 olan hiçbir $V$ uzayının Haar uzayı olmadığını gösterin.
3. $K$, ortak bir uç noktası olan ve başka hiçbir ortak noktası olmayan üç doğru parçasından oluşsun. Aynısını bu $K$ için gösterin.
:::

::: exercise exr:chba-rational-alternation {level=4 source=trefethen2019}
En sade biçimdeki $r = \frac pq$, $(m, n)$ tipinden olsun, eksikliği $\delta$ olsun ve $[a, b]$ içinde kutbu olmasın; $f \in C[a, b]$ olsun. $f - r$'nin $N = m + n + 2 - \delta$ noktada dönüşümlü işaretlerle $\pm \lVert f - r \rVert$ değerlerini aldığını varsayalım. $(m, n)$ tipinden olan ve $[a, b]$ içinde kutbu olmayan her $r_1 \ne r$ fonksiyonunun $\lVert f - r_1 \rVert > \lVert f - r \rVert$'yi sağladığını gösterin. @lem:chba-weights lemmasını kullanın.
:::

::: exercise exr:chba-absolute-compute {level=2 compute=true}
1. $E_{10}(|x|)$'i, $[0, 1]$ üzerinde $\sqrt t$ ve 5. derece için değişim yöntemiyle on basamakla hesaplayın. Bu neden aynı sayıyı verir?
2. Yöntemi $[-1, 1]$ üzerinde $|x|$'in kendisi için $n = 10$ ile, $T_{11}$'in 12 ekstrem noktasından başlatarak çalıştırın. Birinci seviye neden 0'dır ve @alg:chba-exchange o zaman ne yapar?
:::

::: exercise exr:chba-lean {level=1 lean=true}
$f \colon \mathbb{R} \to \mathbb{R}$, $x < y < z$ ve $\delta \in \mathbb{R}$ olsun; $f(x) \ge \delta$, $f(y) \le -\delta$ ve $f(z) \ge \delta$ olsun. Hiçbir $\alpha t + \beta$ doğrusunun $t = x, y, z$ noktalarının üçünde birden $|f(t) - (\alpha t + \beta)| < \delta$'yı sağlamadığını Lean'de ispatlayın. Bu, @prop:chba-lower-bound önermesinin en küçük durumudur.
:::

## Konuşalım

- En iyi polinom $f$'ye doğrusal olmayan bir biçimde bağlıdır, interpolasyon ise doğrusaldır. Bu özelliklerin her biri nerede yardım eder, nerede bir sorundur?
- Ortalama anlamında en iyi yaklaşım, küçük bir küme üzerinde olanları göz ardı eder; en iyi düzgün yaklaşım ise yalnızca en kötü noktalara bakar. Bir ses sinyali için, bir cep hesap makinesinin sinüs fonksiyonu için ve birkaç değeri yanlış olan ölçüm verileri için hangisini seçerdiniz?
- Boyutu 2 ya da daha büyük olan bir Haar uzayı yalnızca bir çemberin parçaları üzerinde vardır. Birden fazla en iyi yaklaşım varsa, bir kare üzerindeki fonksiyonlar için iyi bir yaklaşımı nasıl tanımlardınız?
