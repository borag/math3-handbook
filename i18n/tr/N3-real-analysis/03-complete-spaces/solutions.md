---
title: Çözümler
source: content/N3-real-analysis/03-complete-spaces/solutions.md
source_hash: "97b05d50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cmpl-cauchy
1. Hayır. $m = 4n$ için $\sqrt{4n} - \sqrt n = \sqrt n$ bulunur ve bu küçük değildir. Küçük adımlar bir Cauchy dizisi yapmaz.
2. $3^n$ dizisi bir Cauchy dizisidir, çünkü $m > n$ için $|3^m - 3^n|_3 = 3^{-n}$ olur ve bu $0$'a yakınsar. $3^{-n}$ dizisi Cauchy dizisi değildir, çünkü $|3^{-n-1} - 3^{-n}|_3 = |2 \cdot 3^{-n-1}|_3 = 3^{n+1}$ büyür.
3. Adımlar $d_\infty(f_n, f_{n+1}) = \sup_{[0, 1]} x^{n+1}/(n+1)! = 1/(n+1)!$ olur. $(n+1)! \ge 2^n$ olduğundan adımlar en çok $(\tfrac12)^n$ kadardır ve @prop:cmpl-geometric-steps, $C = 1$ ve $r = \tfrac12$ ile uygulanır.
:::

::: answer chk:cmpl-complete
1. $[1, \infty)$ ve $\mathbb{N}$ kümeleri $\mathbb{R}$ içinde kapalıdır, bu yüzden tamdır. $\{ 1 + 1/n \}$ kümesi yığılma noktası $1$'i içermez, $\mathbb{Q} \cap [0, 1]$ kümesi de $\tfrac{1}{\sqrt 2}$'yi içermez. Bu yüzden ikisi de ne kapalıdır ne de tamdır.
2. $xy = 1$ hiperbolü kapalıdır, çünkü sürekli $xy$ fonksiyonunun $1$ değerini aldığı kümedir. Bu yüzden tamdır. Açık disk kapalı değildir, bu yüzden tam değildir: $(1 - 1/n, 0)$ noktaları, içinde limiti olmayan bir Cauchy dizisi oluşturur.
3. Sonlu bir küme her metrik uzayda kapalıdır, bu yüzden uzay tam olduğunda kendisi de tamdır. Bunu kullanmadan: sonlu bir $Y$ kümesindeki bir Cauchy dizisinde, bir yerden itibaren $d(y_m, y_n) < \delta$ olur. Burada $\delta$, $Y$'nin iki farklı noktası arasındaki en küçük uzaklıktır. Bu yüzden dizi bir yerden itibaren sabittir ve yakınsar.
:::

::: answer chk:cmpl-function-spaces
1. Evet. $m > n$ için $d_2(x^{(n)}, x^{(m)})^2 = \sum_{k=n+1}^m 1/k^2 < 1/n$ olur. Limit, $\ell^2$ içinde bulunan $(1/k)$ dizisidir.
2. $d_1(f_n, 0) = \tfrac{1}{n+1}$ ve $d_\infty(f_n, 0) = 1$ olur. Yani $(f_n)$, $d_1$ için $0$'a yakınsar ve bu uzaklık için bir Cauchy dizisidir. $d_\infty$ için değildir: $d_\infty(f_n, f_{2n}) = \max_x (x^n - x^{2n}) = \tfrac14$.
3. Tek noktalı bir küme üzerindeki sınırlı bir fonksiyon tek bir gerçek sayıdır ve $d_\infty$ iki sayı arasındaki uzaklıktır. Bu yüzden $B(X)$, $\mathbb{R}$'nin bir kopyasıdır.
:::

::: answer chk:cmpl-nested
1. $F_n = (0, \tfrac1n]$. Bu kümeler $(0, 1)$ içinde kapalıdır, çünkü tümleyenleri $(\tfrac1n, 1)$ orada açıktır. Çapları $\tfrac1n$'dir ve kesişimleri boştur.
2. Her $F_n$ kapalıdır, çünkü $\{ |x_k| \le 1 \}$ ve $\{ x_k = 1 \}$ kapalı kümelerinin kesişimidir ve $F_{n+1} \subseteq F_n$ olur. Kesişim tek noktadır: $(1, 1, 1, \dots)$. Her çap $2$'dir; bunu $(1, \dots, 1, 1, 1, \dots)$ noktasından $(1, \dots, 1, -1, -1, \dots)$ noktasına olan uzaklık gösterir. Demek ki iç içe bir dizinin çapları küçülmese de ortak bir noktası olabilir.
3. İspat, $m \ge n$ için $x_m \in F_n$ olmasını kullanır. Bu, $d(x_m, x_n) \le \operatorname{diam} F_n$ sınırını verir ve limiti her $F_n$ içine koyar.
:::

::: answer chk:cmpl-completion
1. $[0, 1]$ aralığı, yani $\mathbb{Q} \cap [0, 1]$ kümesinin $\mathbb{R}$ içindeki kapanışı. $\{ 2^{-n} \} \cup \{0\}$ kümesi.
2. $\widehat{d}(\iota(x), \iota(y)) = d(x, y)$ olur ve bu yalnızca $x = y$ için $0$'dır.
3. $\varepsilon > 0$ alın ve $m, n \ge N$ için $d(x_m, x_n) < \varepsilon$ olacak biçimde $N$ seçin. $k \ge N$ için $n_k \ge k \ge N$ olur, bu yüzden $d(x_{n_k}, x_k) < \varepsilon$ bulunur. Böylece $d(x_{n_k}, x_k) \to 0$ olur ve iki dizi denktir.
:::

::: answer chk:cmpl-extension
1. Hayır. $\mathbb{R}$ üzerine sürekli bir genişleme $x^2$ olmak zorundadır, çünkü $\mathbb{Q}$ yoğundur ve limitler tektir. $x^2$ fonksiyonu $\mathbb{R}$ üzerinde düzgün sürekli değildir, çünkü $(x + \delta)^2 - x^2 = 2x\delta + \delta^2$ büyük $x$ için büyüktür. $\mathbb{Q} \cap [0, 1]$ üzerinde $|q^2 - r^2| \le 2|q - r|$ olur, bu yüzden fonksiyon düzgün süreklidir ve $[0, 1]$ üzerinde $x^2$ olarak genişler.
2. $a_n = 1/(2\pi n + \pi/2)$ ve $b_n = 1/(2\pi n)$ noktaları $0$'a yakınsar, oysa $\sin(1/a_n) = 1$ ve $\sin(1/b_n) = 0$ olur. Sürekli bir genişleme için iki limitin de $0$'daki değerine eşit olması gerekirdi.
3. $x, x' \in X$ alın ve $A$ içinde $a_n \to x$ ve $a'_n \to x'$ olsun. O zaman $d_Y(g(x), g(x')) = \lim d_Y(f(a_n), f(a'_n)) = \lim d(a_n, a'_n) = d(x, x')$ olur, çünkü uzaklık, terimlerin uzaklıklarının limitidir.
:::

::: answer chk:cmpl-reals-padics
1. $|182 - 57|_5 = |125|_5 = 5^{-3}$. $\xi$ kökü $57$ ile ilk üç basamakta, yani $2, 1, 2$ basamaklarında uyuşur ve sonraki basamağı $1$'dir. Bu yüzden $\xi - 57 = 5^3 + \cdots$ ve $|\xi - 57|_5 = 5^{-3}$ olur.
2. $2, 2, 2, \dots$ basamakları $s_n = 3^n - 1 \to -1$ verir. $1, 0, 1, 0, \dots$ basamakları $\sum_k 9^k$ verir. Bu, $|9|_3 < 1$ olan bir geometrik seridir ve toplamı $1/(1 - 9) = -\tfrac18$'dir.
3. $x_1 = 3$: $c = 2$ ve $2x \equiv 1$, bu yüzden $t = -2 \equiv 3$ ve $x_2 = 18$ olur. Sonra $18^2 + 1 = 325 = 25 \cdot 13$, $2 \cdot 18 \equiv 1$, $t = -13 \equiv 2$ ve $x_3 = 68$ bulunur. Gerçekten $68 = 125 - 57$.
:::

## Alıştırmalar

::: solution exr:cmpl-cauchy-practice
1. $\mathbb{R}$ içinde limiti $0$ olan bir Cauchy dizisidir. $(0, 1]$ içinde limiti olmayan bir Cauchy dizisidir. Ayrık metrikte Cauchy dizisi değildir, çünkü terimlerinin hepsi farklıdır.
2. $\mathbb{R}$ içinde $e$'ye yakınsar, bu yüzden orada bir Cauchy dizisidir. Uzaklıklar aynı olduğundan $\mathbb{Q}$ içinde de Cauchy dizisidir. $e$ irrasyonel olduğundan $\mathbb{Q}$ içinde limiti yoktur.
3. Adımlar $1/(n+1)^2$ ve $x_m - x_n < \sum_{k > n} 1/k^2 < 1/n$ olur. Limiti $\pi^2/6$ olan bir Cauchy dizisidir.
4. $(-1)^n$ dizisi Cauchy dizisi değildir, çünkü ardışık terimler arasındaki uzaklık $2$'dir. $3^n$ dizisi, 3-adik limiti $0$ olan bir Cauchy dizisidir.
:::

::: solution exr:cmpl-complete-subsets
@thm:cmpl-closed-subspace gereğince $\mathbb{R}$'nin bir alt kümesi ancak ve ancak kapalıysa tamdır. $[0, \infty)$, $\{0\} \cup \{1/n\}$ ve $\mathbb{Z}$ kümeleri kapalıdır. $\{ \sqrt n \}$ kümesi de kapalıdır: sınırlı bir aralık onun yalnızca sonlu sayıda noktasını içerir, bu yüzden yığılma noktası yoktur. $\mathbb{Q} \cap [0, 1]$, $\{1/n\}$ ve $(0, 1)$ kümeleri kapalı değildir, bu yüzden tam değildir.
:::

::: solution exr:cmpl-ramps-distance
1. $d_1(f_n, f_m) = \tfrac12 (\tfrac1n - \tfrac1m)$, yani üçgenin alanı. Grafikler arasındaki en büyük açıklık $x = \tfrac12 + \tfrac1m$ noktasındadır; orada $f_m = 1$ ve $f_n = \tfrac{n}{m}$ olur. Yani $d_\infty(f_n, f_m) = 1 - \tfrac nm$.
2. $m = 2n$ için her $n$'de $d_\infty(f_n, f_{2n}) = \tfrac12$ olur.
3. $d_1(f_n, h)$, rampa ile basamak arasındaki üçgenin alanıdır, yani $\tfrac{1}{2n}$. Böylece sınırlı integrallenebilir fonksiyonlar üzerinde $L^1$ uzaklığında $f_n \to h$ olur, ama $h$ sürekli değildir.
:::

::: solution exr:cmpl-open-interval
1. $1/n$ dizisi, $(0, 1)$ içinde limiti olmayan bir Cauchy dizisidir, çünkü $\mathbb{R}$ içindeki limiti $0$ dışarıdadır.
2. $\varphi$ fonksiyonu artandır, bu yüzden birebirdir ve $d'$, @ex:ms-metric-from-injection içindeki gibi bir metriktir. $\varphi$, $\mathbb{R}$ üzerine birebir örtendir ve $((0, 1), d')$ uzayından $\mathbb{R}$ üzerine bir izometridir. $(x_n)$ dizisi $d'$ için bir Cauchy dizisiyse, $(\varphi(x_n))$ dizisi $\mathbb{R}$ içinde bir $y$ limitine sahip bir Cauchy dizisidir ve $d'$ için $x_n \to \varphi^{-1}(y)$ olur.
3. Olağan metrikte $(0, 1)$ içinde $x_n \to x$ olsun. $\varphi$ sürekli olduğundan $\varphi(x_n) \to \varphi(x)$ olur, bu yüzden $d'$ için $x_n \to x$ bulunur. Tersine, $\varphi(x_n) \to \varphi(x)$ ise ters fonksiyon $\varphi^{-1}(y) = \tfrac12 + \tfrac1\pi \arctan y$ sürekli olduğundan $x_n = \varphi^{-1}(\varphi(x_n)) \to x$ olur. İki metriğin yakınsak dizileri aynıdır, bu yüzden @prop:mtop-equivalent-same-open gereğince denktirler.
:::

::: solution exr:cmpl-l1-complete
$(x^{(n)})$, $\ell^1$ içinde bir Cauchy dizisi olsun. $|x^{(n)}_k - x^{(m)}_k| \le d_1(x^{(n)}, x^{(m)})$ olduğundan her koordinat bir $y_k$ değerine yakınsar. $\varepsilon > 0$ verildiğinde, $m, n \ge N$ için $d_1(x^{(n)}, x^{(m)}) < \varepsilon$ olacak biçimde $N$ seçin. $n \ge N$ ve her $K$ için $\sum_{k \le K} |x^{(n)}_k - x^{(m)}_k| < \varepsilon$ olur ve $m \to \infty$ yapınca $\sum_{k \le K} |x^{(n)}_k - y_k| \le \varepsilon$ bulunur. $K \to \infty$ yapın: $\sum_k |x^{(n)}_k - y_k|$ serisi yakınsar ve toplamı en çok $\varepsilon$'dur. Yani $x^{(n)} - y \in \ell^1$ olur ve mutlak değer için üçgen eşitsizliğiyle $y = x^{(n)} - (x^{(n)} - y) \in \ell^1$ bulunur. Son olarak $n \ge N$ için $d_1(x^{(n)}, y) \le \varepsilon$ olur.
:::

::: solution exr:cmpl-nested-intervals
1. Aralıklar boş değildir ve tam $\mathbb{R}$ uzayında kapalıdır, ayrıca $\operatorname{diam}\, [a_n, b_n] = b_n - a_n \to 0$ olur. Bu yüzden @thm:cmpl-cantor-intersection tek bir ortak nokta verir.
2. $A$'dan bir $x$ noktası seçin, $a_0 = x - 1$ alın ve $b_0$, $A$'nın bir üst sınırı olsun. $a_n$ üst sınır değil, $b_n$ üst sınır olan $[a_n, b_n]$ verildiğinde, $c$ orta nokta olsun. $c$ bir üst sınırsa $[a_{n+1}, b_{n+1}] = [a_n, c]$, değilse $[c, b_n]$ alın. O zaman $b_n - a_n = (b_0 - a_0)/2^n$ olur ve $2^n \ge n$ olduğundan Arşimet özelliği gereğince bu $0$'a yakınsar. $m \ge n$ için $a_m$ ve $b_m$ ikisi de $[a_n, b_n]$ içindedir, bu yüzden $(a_n)$ ve $(b_n)$ Cauchy dizileridir ve ortak bir $s$ limitleri vardır. Her $x \in A$ için $x \le b_n$ olur, dolayısıyla $x \le s$ ve $s$ bir üst sınırdır. $u < s$ ise bir $n$ için $u < a_n$ olur ve $a_n$ üst sınır olmadığından $u$ da değildir. Yani $s$, $A$'nın supremumudur.
:::

::: solution exr:cmpl-c0-closed
1. $x^{(n)} \in c_0$ olsun ve $\ell^\infty$ içinde $x^{(n)} \to x$ olsun; $\varepsilon > 0$ alın. $d_\infty(x^{(n)}, x) < \varepsilon/2$ olacak biçimde $n$, sonra $k \ge K$ için $|x^{(n)}_k| < \varepsilon/2$ olacak biçimde $K$ seçin. O zaman $k \ge K$ için $|x_k| < \varepsilon$ olur, yani $x \in c_0$. Böylece $c_0$, tam $\ell^\infty$ uzayında kapalıdır ve tamdır.
2. $x \in c_0$ için, $n$ terimden sonra keserek $x^{(n)} \in c_{00}$ elde edin. O zaman $d_\infty(x^{(n)}, x) = \sup_{k > n} |x_k| \to 0$ olur. Yani $c_{00}$, $c_0$ içinde yoğundur ve içerme dönüşümüyle birlikte $c_0$, $c_{00}$'ın bir tamlamasıdır. $(1, \tfrac12, \tfrac13, \dots)$ dizisi $c_0$ içindedir ve $c_{00}$ içinde değildir, bu yüzden $c_{00}$, $\ell^\infty$ içinde kapalı değildir ve tam değildir.
:::

::: solution exr:cmpl-cauchy-metric-dependence
1. $n \mapsto 1/n$ dönüşümü birebirdir, bu yüzden $d$ bir metriktir. $n$ merkezli ve $\tfrac1n - \tfrac{1}{n+1}$ yarıçaplı yuvar $\{n\}$'dir. Yani her küme açık yuvarların birleşimidir ve her küme açıktır.
2. $m, n \ge N$ için $d(m, n) = |1/m - 1/n| < 1/N$ olur, bu yüzden $(n)$ bir Cauchy dizisidir. Bir $k$ limiti için $|1/n - 1/k| \to 0$ gerekirdi, ama bu $1/k > 0$ sayısına yakınsar. Ayrık metrik, @ex:cmpl-cauchy-examples örneğinin 2. maddesi gereğince $\mathbb{N}$'yi tam yapar.
3. $n \mapsto 1/n$ dönüşümü, $(\mathbb{N}, d)$ uzayından $\{ 1/n \}$ kümesi üzerine bir izometrik gömmedir ve bu küme, tam $\{0\} \cup \{ 1/n \}$ uzayında yoğundur. Yani bu uzay, tek yeni noktası $0$ olan bir tamlamadır.
:::

::: solution exr:cmpl-closed-lean
İlk iki olgu Mathlib'in iki lemmasıdır ve üçüncüsü ikincisini kapalı aralığa uygular:

```lean
example {X : Type*} [MetricSpace X] [CompleteSpace X] {s : Set X}
    (hs : IsClosed s) : IsComplete s :=
  hs.isComplete

example {X : Type*} [MetricSpace X] [CompleteSpace X] {s : Set X}
    (hs : IsClosed s) : CompleteSpace s :=
  hs.completeSpace_coe

example : CompleteSpace (Set.Icc (0 : ℝ) 1) :=
  isClosed_Icc.completeSpace_coe
```
:::

::: solution exr:cmpl-hensel-compute
1. $2$ ile başlayan kök, en düşük basamak önce olmak üzere $2, 1, 2, 1, 3, 4, 2, 3, 0, 3, 2, 2, 0, 4, 1, 3, 2, 4, 0, 4$ basamaklarına sahiptir. Öbür kökün basamakları $3, 3, 2, 3, 1, 0, 2, 1, 4, 1, 2, 2, 4, 0, 3, 1, 2, 0, 4, 0$'dır.
2. İlk basamakların toplamı $5$ eder, bu $0$ bırakır ve $1$ elde verir. Sonraki her yerde iki basamak ve eldenin toplamı $5$ eder; $1 + 3 + 1$ ve $2 + 2 + 1$ bunu gösterir. Yani toplam $5^{20}$ modülünde $0$'dır ve $\xi + (-\xi)$ için böyle olması gerekir.
3. $x_1 = 3$ için 7 tabanındaki basamaklar $3, 1, 2, 6, 1, 2, 1, 2, 4, 6, 6, 2, 1, 1, 0$'dır. $x_1 = 4$ için $4, 5, 4, 0, 5, 4, 5, 4, 2, 0, 0, 4, 5, 5, 6$'dır.
:::

::: solution exr:cmpl-completion-details
1. $d(x_n, y_n) \to 0$ ve $d(y_n, z_n) \to 0$ ise $d(x_n, z_n) \le d(x_n, y_n) + d(y_n, z_n) \to 0$ olur. Üçgen eşitsizliği için $d(x_n, z_n) \le d(x_n, y_n) + d(y_n, z_n)$ her $n$ için geçerlidir ve limitler eşitsizliği korur.
2. $\widehat{d}([x_n], [y_n]) = \lim d(x_n, y_n) = 0$ ifadesi, $(x_n) \sim (y_n)$ tanımıdır.
3. $X$ tam ve $\xi = [x_n]$ ise bir $x \in X$ için $x_n \to x$ olur, yani $d(x_n, x) \to 0$ ve $\xi = \iota(x)$ bulunur. Tersine, $\iota$ örten ve $(x_n)$ bir Cauchy dizisi ise bir $x$ için $[x_n] = \iota(x)$ olur, yani $d(x_n, x) \to 0$ ve $x_n \to x$.
4. $\widehat{X}$ uzayı tamdır, bu yüzden kendi içinde kapalı ve yoğundur ve birim dönüşüm bir izometridir. Yani birim dönüşümle birlikte $\widehat{X}$, kendisinin bir tamlamasıdır.
:::

::: solution exr:cmpl-nested-converse
$(x_n)$ bir Cauchy dizisi olsun ve $F_n$, $T_n = \{ x_m : m \ge n \}$ kümesinin kapanışı olsun. $F_n$ kümeleri boş değildir, kapalıdır ve iç içedir. Bir kapanışın çapı kümenin çapına eşittir; bu, @thm:mtop-closure-limits ve uzaklığın sürekliliğinden gelir. Yani $\operatorname{diam} F_n = \operatorname{diam} T_n$ olur ve dizi Cauchy dizisi olduğundan bu $0$'a yakınsar. Varsayım gereğince bütün $F_n$ kümelerinde bir $x$ noktası vardır. Her $n$ için $x$ noktası $T_n$'nin kapanışındadır, bu yüzden bir $m \ge n$ için $d(x, x_m) < 1/n$ olur. Böyle $m = m_n$ değerlerini artan seçmek, $x$'e yakınsayan bir alt dizi verir. @prop:cmpl-cauchy-bounded önermesinin 3. maddesi gereğince dizinin tamamı $x$'e yakınsar.
:::

::: solution exr:cmpl-squares-qp
1. $\mathbb{Q}_3$ içinde $\xi^2 = -1$ olsun. O zaman $|\xi|_3^2 = 1$, yani $|\xi|_3 = 1$ olur. $|q - \xi|_3 < \tfrac13$ olacak biçimde bir rasyonel $q$ seçin. O zaman $|q|_3 = 1$ olur, yani $3 \nmid a$ ve $3 \nmid b$ olmak üzere $q = a/b$ yazılır ve $|q^2 + 1|_3 = |(q - \xi)(q + \xi)|_3 < \tfrac13$ olur. $xb \equiv a \pmod 3$ olan bir $x$ tam sayısı seçin. O zaman $3$, $a^2 + b^2$'yi ve dolayısıyla $x^2 + 1$'i böler. Ama $x^2 \equiv 0$ ya da $1$ (mod $3$) olur, yani $x^2 + 1 \equiv 1$ ya da $2$ bulunur. Bu bir çelişkidir.
2. $6 \equiv 1 = 1^2 \pmod 5$ ve $5 \nmid 2$ olduğundan @prop:cmpl-hensel-five içindeki yükseltme işler. $x_1 = 1$ ile $x_2 = 16$ ve $x_3 = 16$ bulunur, yani ilk basamaklar $1, 3, 0$'dır.
3. $\eta^2 = -1$ olsun. O zaman $(\eta - \xi)(\eta + \xi) = \eta^2 - \xi^2 = 0$ olur ve $\mathbb{Q}_5$ bir cisimdir, bu yüzden $\eta = \xi$ ya da $\eta = -\xi$ olur. $\xi \ne 0$ ve $2 \xi \ne 0$ olduğundan iki kök farklıdır.
4. $1 - p \equiv 1 = 1^2 \pmod p$ ve $p \nmid 2$ olur. @prop:cmpl-hensel-five içindeki gibi, $t$ değerini $c + 2x t \equiv 0 \pmod p$ koşulundan seçerek yükseltmek, $\mathbb{Q}_p$ içinde $x^2 = 1 - p$ denkleminin bir $\eta$ kökünü verir. Sıralı bir cisimde her kare en az $0$'dır. Ayrıca $1 > 0$ olduğundan her pozitif tam sayı pozitiftir ve $1 - p = -(p - 1) < 0$ olur. Yani $\mathbb{Q}_p$ üzerinde onu sıralı cisim yapan bir sıralama yoktur.
:::

::: solution exr:cmpl-qp-field
1. $(x_n)$ ve $(y_n)$, $|\cdot|_p$ bakımından $M$ ile sınırlı Cauchy dizileri olsun. O zaman $|x_n y_n - x_m y_m|_p \le \max\big(|x_n|_p |y_n - y_m|_p, |y_m|_p |x_n - x_m|_p\big) \le M \max(|y_n - y_m|_p, |x_n - x_m|_p)$ olur ve toplamlar daha kolaydır. $(x'_n) \sim (x_n)$ ise, $y_m$ yerine $y_n$ ile aynı sınır $x'_n y_n - x_n y_n \to 0$ olduğunu gösterir.
2. $|\xi|_p = \widehat{d}(\xi, 0) = \lim |x_n - 0|_p$ olur. $\xi \ne 0$ ise bu $c$ limiti pozitiftir ve büyük $m$ ve $n$ için $|x_n - x_m|_p < c/2 < |x_m|_p$ olur. Ultrametrik kuraldaki eşitlik durumu o zaman $|x_n|_p = |x_m|_p$ verir.
3. Madde 2 gereğince $n \ge N$ için $|x_n|_p = c > 0$ olur. Böyle $m$ ve $n$ için $|1/x_n - 1/x_m|_p = |x_m - x_n|_p / c^2$ olur, yani $(1/x_n)$ bir Cauchy dizisidir. Sınıfının $\xi$ ile çarpımı, sabit $1$ dizisinin sınıfıdır.
4. Bir cismin kuralları rasyonel terimler için geçerlidir, bu yüzden sınıflar için de geçerlidir. $|x_n y_n|_p = |x_n|_p |y_n|_p$ kuralı limite geçer.
:::

::: solution exr:cmpl-completion-examples
1. $\mathbb{Z}_2$ kümesi, kapalı bir yuvar olarak $\mathbb{Q}_2$ içinde kapalıdır, bu yüzden tamdır. Her $\xi$ elemanı, $|q|_2 \le 1$ olan, yani paydası $b$ tek sayı olan rasyonellerin limitidir. Böyle $q = a/b$ ve her $k$ için $xb \equiv a \pmod{2^k}$ olan bir $x$ tam sayısı vardır ve $|q - x|_2 \le 2^{-k}$ olur. Yani $\mathbb{Z}$, $\mathbb{Z}_2$ içinde yoğundur ve $\mathbb{Z}_2$, $\mathbb{Z}$'nin tamlamasıdır. Basamaklara gelince, $\xi$'ye $2^{-k}$ içinde yaklaşan tam sayılar $2^k$ modülünde tek bir sınıf oluşturur ve $c_0, \dots, c_{k-1}$ basamakları, bu sınıfın negatif olmayan en küçük üyesinin ikili basamaklarıdır. Bunlar farklı $k$ değerleri için uyuşur, bu yüzden toplamı $\xi$ olan tek bir seri tanımlarlar. İki farklı basamak serisi ilk kez bir $k$ yerinde ayrılır, bu yüzden toplamları mutlak değeri $2^{-k}$ olan bir elemanla farklıdır.
2. $3 \cdot 11 = 33 \equiv 1 \pmod{32}$ ve $3 \cdot 43 = 129 \equiv 1 \pmod{128}$. Basamaklar $1, 1, 0, 1, 0, 1, 0, 1, \dots$ olur ve gerçekten $1 + 2 + 2^3 + 2^5 + \cdots = 1 + 2/(1 - 4) = \tfrac13$. Payda $3$ tek sayıdır, bu yüzden $|\tfrac13|_2 = 1$.
3. $\mathbb{Q} \cap [0, 1]$, tam $[0, 1]$ uzayında yoğundur. Gerçek katsayılı bir polinom, $[0, 1]$ üzerinde rasyonel katsayılı polinomların düzgün limitidir, çünkü $|\sum (a_k - q_k) x^k| \le \sum |a_k - q_k|$ olur. @thm:weierstrass-approximation ile birlikte, rasyonel katsayılı polinomlar tam $C[0, 1]$ uzayında yoğundur.
:::

::: solution exr:cmpl-kuratowski-embedding
1. Ters üçgen eşitsizliğiyle $|f_x(y)| = |d(x, y) - d(a, y)| \le d(x, a)$ olur, bu yüzden $f_x$ sınırlıdır. Ayrıca $|f_x(y) - f_{x'}(y)| = |d(x, y) - d(x', y)| \le d(x, x')$ olur ve eşitlik $y = x'$ için sağlanır. Yani $d_\infty(f_x, f_{x'}) = d(x, x')$.
2. Madde 1, dönüşümün uzaklıkları koruduğunu söyler.
3. $B(X)$ uzayı @thm:cmpl-bounded-functions gereğince tamdır. Görüntünün kapanışı onun kapalı bir alt kümesidir, bu yüzden tamdır ve görüntü onda yoğundur. $x \mapsto f_x$ dönüşümüyle birlikte bu, $X$'in bir tamlamasıdır.
:::

::: solution exr:cmpl-hensel-lemma
1. Bir polinomun $x$ noktasındaki açılımıyla, tam sayı katsayılı bir $Q$ polinomu için $P(x + h) = P(x) + h P'(x) + h^2 Q(x, h)$ olur. $h = t p^k$ için son terim $p^{2k}$ ile bölünür ve $2k \ge k + 1$.
2. $P(x_k) = p^k c$ ve $x_k \equiv x_1 \pmod p$ olsun, yani $P'(x_k) \equiv P'(x_1) \not\equiv 0 \pmod p$. $c + t P'(x_k) \equiv 0 \pmod p$ olacak biçimde $t$ seçin ve $x_{k+1} = x_k + t p^k$ alın. Madde 1 gereğince $P(x_{k+1}) \equiv p^k (c + t P'(x_k)) \equiv 0 \pmod{p^{k+1}}$ olur. Dizi @prop:cmpl-geometric-steps gereğince bir Cauchy dizisidir ve $P(\xi)$, $0$'a yakınsayan $P(x_k)$ değerlerinin limitidir.
3. $\eta$, $\mathbb{Z}_p$ içinde $\eta \equiv x_1 \pmod p$ olan başka bir kök olsun ve $\eta \ne \xi$ olduğunu varsayın. $|R|_p \le 1$ olmak üzere $P(\eta) - P(\xi) = (\eta - \xi)\big(P'(\xi) + (\eta - \xi) R\big)$ yazın. Sol taraf $0$'dır. $|P'(\xi)|_p = 1$ ve $|\eta - \xi|_p < 1$ olduğundan ikinci çarpanın mutlak değeri $1$'dir. Yani $\eta - \xi = 0$ olur ve bu bir çelişkidir.
4. Fermat'nın küçük teoremi gereğince her $x_1 \in \{1, \dots, p - 1\}$, $p$ modülünde $x^{p-1} - 1$'in köküdür ve $P'(x_1) = (p - 1) x_1^{p-2} \not\equiv 0$ olur. Yani her biri $\mathbb{Z}_p$ içinde bir köke yükselir ve ilk basamakları farklı olduğundan $p - 1$ kök birbirinden farklıdır.
:::
