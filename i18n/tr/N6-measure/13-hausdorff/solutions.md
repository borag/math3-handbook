---
title: Çözümler
source: content/N6-measure/13-hausdorff/solutions.md
source_hash: "a900b85b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:haus-thin
1. $\sum_j d_j = 2^k 3^{-k} = (2/3)^k \to 0$. Bu, $m(C) = 0$ ile uyuşur (@prop:omeas-cantor).
2. $\sum_j d_j^{\,s} = k \cdot k^{-s} = k^{1 - s}$. $s = \frac12$ için bu $\sqrt k \to \infty$, $s = 1$ için $1$, $s = 2$ için $1/k \to 0$ olur.
3. Her hesapta her $k$ için yalnızca bir örtü kullandık. Başka bir örtü daha küçük toplamlar verebilir ve ölçü, bütün örtüler üzerinden infimum alır.
:::

::: answer chk:haus-metric-outer
1. Çap, iki karşılıklı köşe arasındaki uzaklık olan $\sqrt2$'dir. Uzaklık $1$'dir.
2. Hayır. Aralarındaki uzaklık $0$'dır, bu yüzden tanım onlardan hiçbir şey istemez.
3. $x \notin A$ için $\operatorname{dist}(x, A) > 0$ adımında. Bu adım $E \setminus A$ kümesini $E_k$ ile $j \ge k$ için $R_j$ halkalarının birleşimi yapar.
:::

::: answer chk:haus-measure
1. @prop:haus-counting gereğince $\mathcal{H}^0 = 3$. $\mathcal{H}^1 = 0$, çünkü üç nokta her $\delta$ için toplamı $0$ olan bir δ-örtüsü oluşturur.
2. Her kenar $\mathcal{H}^1 = 1$ olan bir doğru parçasıdır (@ex:haus-segment) ve köşelerin $\mathcal{H}^1$ değeri $0$'dır. Yani köşeleri çıkarılmış dört kenar ayrık Borel kümeleridir ve @thm:haus-properties gereğince $\mathcal{H}^1 = 4$ olur.
3. $\mathcal{H}^2 = \kappa_2 m_2 = \frac4\pi \cdot \pi = 4$.
:::

::: answer chk:haus-dimension
1. @thm:haus-jump gereğince $\mathcal{H}^{1/2}(E) = \infty$ ve $\mathcal{H}^2(E) = 0$, ayrıca $\dim_H E = 1$.
2. Doğru parçasının boyutu $1$'dir ve $\mathbb{Q}^2$ sayılabilirdir, bu yüzden @prop:haus-countable-stability gereğince birleşimin boyutu $\max(1, 0) = 1$ olur.
3. $(x, y) \mapsto (x, 0)$ dönüşümü $L = 1$ ile Lipschitz'tir ve boyutu $2$ olan kareyi boyutu $1$ olan bir doğru parçası üzerine gönderir.
:::

::: answer chk:haus-self-similar
1. $5 \cdot 3^{-s} = 1$ ifadesinden $s = \log 5/\log 3 \approx 1.4650$ bulunur.
2. $\operatorname{diam} U = 0.07$ ve $3^{-3} \le 0.07 < 3^{-2}$, bu yüzden $k = 2$ ve $\mu_c(U) \le 2^{-2} = \frac14$.
3. $V = (0, 1)$ ile $(0, \frac12)$ ve $(\frac12, 1)$ görüntüleri $V$ içinde yer alır ve ayrıktır. Çekici, boyutu $1$ olan $[0, 1] = [0, \frac12] \cup [\frac12, 1]$ aralığıdır ve $2 \cdot 2^{-1} = 1$ ifadesi $s = 1$ verir.
:::

::: answer chk:haus-box
1. $5$: $j = 0, \dots, 4$ için $[\frac j4, \frac{j+1}4) \times [0, \frac14)$ kareleri. Sonuncusu doğru parçasıyla yalnızca $(1, 0)$ noktasında kesişir.
2. $0$. $k$ noktalı bir kümede $N_\delta \le k$ olur, bu yüzden $\log N_\delta / \log(1/\delta) \to 0$.
3. $P$ nokta en çok $P$ kutuyla kesişir, yani $N_\delta \le P$. Küçük $\delta$ için sayı artmayı bırakır ve eğim $0$'a doğru düşer.
:::

::: answer chk:haus-next
1. @thm:haus-metric-borel ispatındaki Carathéodory testi (@thm:omeas-caratheodory). Öteleme altında değişmez ölçülerin tekliği de (@thm:omeas-translation-unique) @prop:haus-lebesgue-line içinde yeniden karşımıza çıktı.
2. $\frac{\alpha_n}{2^n} \mathcal{H}^n$ ölçüsü; bu, $\kappa_n = 2^n/\alpha_n$ kesin sabitinden çıkar.
:::

## Alıştırmalar

::: solution exr:haus-middle-half
$2 \cdot 4^{-s} = 1$ ifadesinden $s = \log 2/\log 4 = \frac12$ bulunur. $V = (0, 1)$ ile $(0, \frac14)$ ve $(\frac34, 1)$ görüntüleri $V$ içinde yer alır ve ayrıktır. Yani açık küme koşulu sağlanır ve @thm:haus-self-similar gereğince $\dim_H = \frac12$ olur.
:::

::: solution exr:haus-finite
@prop:haus-counting gereğince $\mathcal{H}^0(E) = k$. $s > 0$ için $k$ tane tek noktalı küme her $\delta$ için toplamı $k \cdot 0^s = 0$ olan bir δ-örtüsü oluşturur. Yani $\mathcal{H}^s(E) = 0$ ve $\dim_H E = 0$.
:::

::: solution exr:haus-delta-not-metric
$\operatorname{dist}(A, B) = \frac12 > 0$. $\{0, \frac12\}$ kümesinin çapı $\frac12 \le 1$'dir ve $A \cup B$'yi örter, bu yüzden $\mathcal{H}^0_1(A \cup B) = 1$. Ama $\mathcal{H}^0_1(A) + \mathcal{H}^0_1(B) = 2$.
:::

::: solution exr:haus-heuristic
Her $f_i(F)$ kompakttır, dolayısıyla bir Borel kümesidir. @thm:haus-properties ve @prop:haus-scaling gereğince
$$ \mathcal{H}^t(F) = \sum_i \mathcal{H}^t(f_i(F)) = \sum_i r_i^t \, \mathcal{H}^t(F) . $$
$\mathcal{H}^t(F) \in (0, \infty)$ ile bölün. O zaman $\varphi(t) = 1$ olur ve $\varphi$'nin tek bir kökü vardır.
:::

::: solution exr:haus-even-digits
$a \in \{0, 2, 4, 6, 8\}$ için $f_a(x) = (x + a)/10$ olsun; bunlar oranı $\frac1{10}$ olan benzerliklerdir. $E$ kümesi kompakttır, çünkü kompakt $\{0, 2, 4, 6, 8\}^{\mathbb{N}}$ uzayının $(a_k) \mapsto \sum_k a_k 10^{-k}$ sürekli dönüşümü altındaki görüntüsüdür. Bir sayı, ancak ve ancak bir $y \in E$ için $(a_1 + y)/10$ biçimindeyse $E$ içindedir; yani $E = \bigcup_a f_a(E)$ olur ve @thm:cmap-hutchinson gereğince $E$ bu sistemin çekicisidir. $V = (0, 1)$ ile $(\frac{a}{10}, \frac{a + 1}{10})$ görüntüleri ayrıktır, bu yüzden açık küme koşulu sağlanır. O zaman $5 \cdot 10^{-s} = 1$ ve $\dim_H E = \log 5/\log 10 \approx 0.6990$. Go testleri ikiye bölme yöntemiyle $0.698970004336$ bulur.
:::

::: solution exr:haus-carpet
Halı, $a \in \{0, \frac13, \frac23\}^2$ ve $a \ne (\frac13, \frac13)$ olmak üzere $x/3 + a$ biçimindeki $8$ dönüşümün çekicisidir. Gerçekten de aşamalar, @thm:cmap-hutchinson içindeki Hutchinson operatörünün kuvvetleri altında $[0, 1]^2$'nin görüntüleridir. Azalırlar, bu yüzden kesişimlerine yakınsarlar. $V = (0, 1)^2$ ile görüntüler $V$ içindeki ayrık açık karelerdir. Yani $8 \cdot 3^{-s} = 1$ ifadesi $\dim_H = \log 8/\log 3 \approx 1.8928$ verir.
:::

::: solution exr:haus-one-over-n
$E$ sayılabilirdir, bu yüzden $\dim_H E = 0$. $M = \lfloor \delta^{-1/2} \rfloor$ olsun. $1 \le n < n' \le M$ için
$$ \frac1n - \frac1{n'} \ge \frac{1}{n(n+1)} > \frac{1}{M^2} \ge \delta , $$
ve bir ızgara aralığındaki iki nokta birbirinden $\delta$'dan az farklıdır. Yani $n \le M$ için $1/n$ noktaları $M$ farklı aralıkta yer alır ve $N_\delta(E) \ge M$. Diğer noktalar, en çok $\delta^{1/2}/\delta + 1$ ızgara aralığıyla kesişen $[0, \frac{1}{M+1}] \subseteq [0, \delta^{1/2}]$ içindedir. Yani $N_\delta(E) \le 2\delta^{-1/2} + 1$. İki sınır da $\log N_\delta(E)/\log(1/\delta) \to \frac12$ verir. Go testleri $\delta = 2^{-k}$ ve $k = 10, 12, \dots, 24$ için $N_\delta = 2^{k/2 + 1}$ sayar ve eğim $0.5000$ çıkar.
:::

::: solution exr:haus-cantor-box
$C_k$'nin aralıkları $[a, a + 3^{-k}]$ biçimindedir; burada $e_j \in \{0, 2\}$ için $a = \sum_{j \le k} e_j 3^{-j}$, $3^{-k}$'nin bir katıdır. İki uç nokta da $C$ içindedir. Böylece $2^k$ aralığın her biri kendi $a$ noktasını kendi ızgara aralığı $[a, a + 3^{-k})$ içine koyar ve $N_{3^{-k}}(C) \ge 2^k$ olur. Her aralık yalnızca $a$ ve $a + 3^{-k}$ noktalarında başlayan ızgara aralıklarıyla kesişir, bu yüzden $N_{3^{-k}}(C) \le 2^{k+1}$. O zaman
$$ \frac{k \log 2}{k \log 3} \le \frac{\log N_{3^{-k}}(C)}{\log 3^k} \le \frac{(k + 1) \log 2}{k \log 3} , $$
ve @sec:haus-box kısmında gördüğümüz gibi $\delta = 3^{-k}$ kuvvetleri yeterlidir. Go testleri iki sınırı, kaos oyununun noktaları üzerinde $k = 1, \dots, 7$ için kontrol eder.
:::

::: solution exr:haus-unequal
$u = 2^{-s}$ olsun. O zaman $2^{-s} + 4^{-s} = u + u^2 = 1$, yani $u = (\sqrt5 - 1)/2$ ve $2^s = 1/u = (1 + \sqrt5)/2$. $V = (0, 1)$ ile $(0, \frac12)$ ve $(\frac34, 1)$ görüntüleri ayrıktır, bu yüzden @thm:haus-self-similar $\dim_H F = \log\frac{1 + \sqrt5}{2}/\log 2 \approx 0.6942$ verir.
:::

::: solution exr:haus-graph
$g(x) = (x, f(x))$ dönüşümü için $|g(x) - g(y)| \le \sqrt{1 + L^2} \, |x - y|$. Yani @prop:haus-lipschitz ve @prop:haus-lebesgue-line gereğince $\mathcal{H}^1(G) \le \sqrt{1 + L^2} \, \mathcal{H}^1([0, 1]) = \sqrt{1 + L^2}$. $(x, y) \mapsto x$ izdüşümü $L = 1$ ile Lipschitz'tir ve $G$'yi $[0, 1]$ üzerine gönderir, bu yüzden $1 \le \mathcal{H}^1(G)$. O zaman $\dim_H G = 1$.
:::

::: solution exr:haus-metric-converse
$\operatorname{dist}(A, B) > 0$ olsun ve $K = \overline{A}$, kapalı bir küme olsun. $K$'nin her noktasının $A$'ya uzaklığı $0$'dır, bu yüzden $K \cap B = \varnothing$. $E = A \cup B$ kümesini $K$ için test kümesi olarak kullanın: $E \cap K = A$ ve $E \setminus K = B$. Yani $\mu^*(A \cup B) = \mu^*(A) + \mu^*(B)$.
:::

::: solution exr:haus-content
$\mathcal{H}^s_\infty \le \mathcal{H}^s_\delta \le \mathcal{H}^s$ olduğundan bir yön açıktır. $s = 0$ için ikisi de yalnızca $E = \varnothing$ iken $0$'dır. $s > 0$ ve $\mathcal{H}^s_\infty(E) = 0$ olsun, ayrıca $\varepsilon > 0$ olsun. Bir örtü için $\sum_j (\operatorname{diam} U_j)^s < \varepsilon$ olur. O zaman her $(\operatorname{diam} U_j)^s < \varepsilon$, yani örtü bir $\varepsilon^{1/s}$-örtüsüdür ve $\mathcal{H}^s_{\varepsilon^{1/s}}(E) < \varepsilon$. Sabit bir $\delta$ ve $\varepsilon \le \delta^s$ için bu, $\mathcal{H}^s_\delta(E) \le \mathcal{H}^s_{\varepsilon^{1/s}}(E) < \varepsilon$ verir. Yani her $\delta$ için $\mathcal{H}^s_\delta(E) = 0$ ve $\mathcal{H}^s(E) = 0$.
:::

::: solution exr:haus-hausdorff
Cantor fonksiyonu için $x \in [0, 1]$ olmak üzere $c(x/3) = c(x)/2$ ve $c(\frac23 + \frac{x}{3}) = \frac12 + c(x)/2$ geçerlidir, ayrıca $3^s = 2$.

1. $k = 0$ için uç noktalar $0$ ve $1$'dir ve $c(1) - c(0) = 1 = 1^s$. $C_{k+1}$'in uç noktaları, $C_k$'nin $x'$ uç noktaları için $x'/3$ ve $\frac23 + x'/3$'tür. $x = x'/3$ ve $y = y'/3$ ise $c(y) - c(x) = \frac12 (c(y') - c(x')) \le \frac12 (3(y - x))^s = (y - x)^s$. $x, y \ge \frac23$ durumu aynıdır. $x = x'/3$ ve $y = \frac23 + y'/3$ ise aynı biçimde $c(\frac13) - c(x) = \frac12 (c(1) - c(x')) \le u^s$ ve $c(y) - c(\frac23) = \frac12 (c(y') - c(0)) \le v^s$ olur; burada $u = \frac13 - x$ ve $v = y - \frac23$, $[0, \frac13]$ içindedir. $c(\frac13) = c(\frac23)$ olduğundan ve $t^s$ içbükey olduğundan
$$ c(y) - c(x) \le u^s + v^s \le 2 \Big( \frac{u + v}{2} \Big)^s = \Big( \frac{3 (u + v)}{2} \Big)^s \le \Big( u + v + \frac13 \Big)^s = (y - x)^s , $$
burada $2 = 3^s$ kullanıldı ve $u + v \le \frac23$ olduğundan $\frac32 (u + v) \le u + v + \frac13$.
2. Uç noktalar $C$ içinde yoğundur ve $c$ süreklidir, bu yüzden sınır $C$ içindeki $x \le y$ için geçerlidir. $0 \le x \le y \le 1$ için $[x, y]$ aralığı $C$ ile kesişmiyorsa $c(x) = c(y)$ olur. Aksi hâlde $x^*$ ve $y^*$, $C \cap [x, y]$ kümesinin en küçük ve en büyük noktaları olsun. O zaman $c(x) = c(x^*)$, $c(y) = c(y^*)$ ve $y^* - x^* \le y - x$.

Şimdi $U \subseteq \mathbb{R}$ kapalı olsun ve $[x_0, x_1] = [\inf U, \sup U] \cap [0, 1]$ olsun. O zaman $\mu_c(U) \le \mu_c([x_0, x_1]) = c(x_1) - c(x_0) \le (\operatorname{diam} U)^s$ ve $U$, $[0, 1]$ ile kesişmiyorsa $\mu_c(U) = 0$. @thm:haus-mass-distribution, $b = 1$ ile $\mathcal{H}^s(C) \ge 1$ verir ve @prop:haus-cantor $\mathcal{H}^s(C) \le 1$ verir.
:::

::: solution exr:haus-hutchinson
$3 \cdot 2^{-s} = 1$ ifadesinden $s = \log 3/\log 2 \approx 1.585$ bulunur. $[0, 1] = [0, \frac12] \cup [\frac14, \frac34] \cup [\frac12, 1]$ olduğundan çekici, boyutu $1 < s$ olan $[0, 1]$'dir. Açık küme koşulu sağlansaydı @thm:haus-self-similar teoreminin 2. maddesi $\dim_H [0, 1] = s > 1$ verirdi. Yani koşul sağlanmaz. Doğrudan: $V$, $f_i(V) \subseteq V$ görüntüleri ayrık olan boş olmayan sınırlı bir açık küme olsaydı @eq:omeas-dilation eşitliği $m(V) \ge 3 \cdot \frac12 m(V)$ verirdi; $0 < m(V) < \infty$ olduğundan bu yanlıştır.
:::

::: solution exr:haus-compute
Go testi, tohum $1$ ile `ChaosGame`'i ilk $100$ adımdan sonra $10^6$ nokta için çalıştırır ve taban $2$ ile `BoxDim`'i kullanır. $k = 4, \dots, 14$ için sayılar $8, 13, 21, 34, 55, 89, 144, 233, 377, 610, 987$'dir, yani Fibonacci sayılarıdır. Uydurulan eğim $0.6944$'tür; $\log\frac{1 + \sqrt5}{2}/\log 2 \approx 0.6942$ ile karşılaştırın. Fibonacci sayıları bir rastlantı değildir. Oranları $\frac12$ ve $\frac14$ olan kopyalarla $F = f_1(F) \cup f_2(F)$ olduğundan $N_{2^{-k}} = N_{2^{-k+1}} + N_{2^{-k+2}}$ beklenir. Bu sayıların oranları $\frac{1 + \sqrt5}{2}$ sayısına yakınsar, bu yüzden eğim boyuta yakınsar.
:::

::: solution exr:haus-lean
İspat, sayılabilir bir tipten tanımlı bir dönüşümün görüntü kümesinin sayılabilir olmasını kullanır.

```lean
import Mathlib.Topology.MetricSpace.HausdorffDimension

theorem dimH_rationals : dimH (Set.range ((↑) : ℚ → ℝ)) = 0 :=
  (Set.countable_range _).dimH_zero
```

Kod, Lean 4.36.0 ve Mathlib ile kontrol edildi.
:::
