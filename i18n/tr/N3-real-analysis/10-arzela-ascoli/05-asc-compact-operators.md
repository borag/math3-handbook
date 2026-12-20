---
title: Kompakt operatörler
source: content/N3-real-analysis/10-arzela-ascoli/05-asc-compact-operators.md
source_hash: "d850e83a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@sec:nsp-operators kısmındaki integral operatörü, $C[a, b]$ uzayının birim yuvarındaki her $f$ fonksiyonunu, ortak bir süreklilik modülü olan bir $Tf$ fonksiyonuna gönderir. Böylece görüntüler eş sürekli bir aile oluşturur ve Arzelà-Ascoli teoremi görüntüler kümesini göreli kompakt yapar. Bu kısım, böyle doğrusal dönüşümlere bir ad verir ve integral operatörlerinin bu özelliğe sahip olduğunu ispatlar.

::: definition def:asc-compact-operator (Kompakt operatör)
$V$ ve $W$ normlu uzaylar olsun ve $B = \{ x \in V : \lVert x \rVert \le 1 \}$, $V$'nin kapalı birim yuvarı olsun. $T(B)$ kümesi $W$ içinde göreli kompakt ise $T \colon V \to W$ doğrusal dönüşümüne **kompakt operatör** (compact operator) denir.
:::

::: lean def:asc-compact-operator
:::

Tanımdan hemen üç sonuç çıkar. Birincisi, kompakt bir operatör sınırlıdır, çünkü göreli kompakt bir küme sınırlıdır ve $\lVert x \rVert \le 1$ için $\lVert Tx \rVert \le \sup T(B)$ olur. İkincisi, sınırlı bir $A \subseteq V$ kümesi bir $rB$ yuvarının içinde kalır, bu yüzden $T(A) \subseteq r T(B)$ de göreli kompakttır. Üçüncüsü, @prop:asc-relatively-compact gereğince $T$, ancak ve ancak $V$ içindeki her sınırlı $(x_n)$ dizisi için $(T x_n)$ dizisinin $W$ içinde yakınsayan bir alt dizisi varsa kompakttır. Limitin $Tx$ biçiminde olması gerekmez.

::: example ex:asc-compact-operators (Kompakt olanlar ve olmayanlar)
1. Görüntü kümesi $T(V)$ sonlu boyutlu olan sınırlı bir doğrusal dönüşüm bir [sonlu ranklı operatör]{.idx}dür. Bu operatör kompakttır. $T(B)$ kümesi, sonlu boyutlu $T(V)$ uzayında sınırlıdır ve oradaki kapanışı kapalı ve sınırlıdır, dolayısıyla @cor:nsp-finite-dim gereğince kompakttır.
2. Sonsuz boyutlu bir $V$ normlu uzayının birim dönüşümü kompakt değildir, çünkü $V$'nin kapalı birim yuvarı kompakt değildir (@cor:nsp-compact-ball).
3. $\ell^2$ üzerinde $D(x_1, x_2, x_3, \dots) = (x_1, x_2/2, x_3/3, \dots)$ olsun. $\lVert x \rVert_2 \le 1$ için $y = Dx$ görüntüsünde $|y_n| \le 1/n$ olur. Her $n$ için $|y_n| \le 1/n$ olan $y \in \ell^2$ elemanlarının kümesi, $\sum 1/n^2$ yakınsak olduğundan @exr:cpt-l2-tails gereğince kompakttır. Yani $D$ kompakttır. Ağırlıksız $x \mapsto (x_1, x_2, x_3, \dots)$ dönüşümü birim dönüşümdür ve kompakt değildir.
:::

## İntegral operatörleri

$k$, $[a, b]^2$ karesi üzerinde sürekli bir fonksiyon olsun ve $T$ şu integral operatörü olsun:
$$ (Tf)(x) = \int_a^b k(x, y) f(y) \, dy . $$ {#eq:asc-integral-operator}

::: theorem thm:asc-integral-operator (İntegral operatörleri kompakttır)
@eq:asc-integral-operator integral operatörü, sup normuyla $C[a, b]$ üzerinde kompakt bir operatördür ve $\lVert T \rVert \le (b - a) \max |k|$ olur.
:::

::: proof
$B$, $C[a, b]$ uzayının kapalı birim yuvarı olsun ve $M = \max |k|$ alalım. $f \in B$ ve her $x$ için $|Tf(x)| \le (b - a) M$ olur. Böylece $T(B)$ sınırlı bir kümedir ve $\lVert T \rVert$ üzerindeki sınır buradan çıkar. Kare kompakt olduğundan @thm:mcont-heine-cantor gereğince $k$ düzgün süreklidir. $\varepsilon > 0$ olsun ve $|x - x'| < \delta$ olduğunda her $y$ için $|k(x, y) - k(x', y)| < \varepsilon$ olacak biçimde bir $\delta > 0$ alalım. $f \in B$ ve $|x - x'| < \delta$ için
$$ |Tf(x) - Tf(x')| \le \int_a^b |k(x, y) - k(x', y)| \, |f(y)| \, dy \le (b - a) \varepsilon . $$
$\delta$ sayısı $f$'ye bağlı değildir, bu yüzden $T(B)$ düzgün eş süreklidir. @thm:asc-arzela-ascoli gereğince $T(B)$, $C[a, b]$ içinde göreli kompakttır.
:::

İspat yalnızca $|f| \le 1$ koşulunu ve $k(x, \cdot) f$ fonksiyonlarının integrallerini kullanır. Bu yüzden aynı ispat, N1 anlamında integrallenebilir olan sınırlı $f$ fonksiyonları için de işler. İspat, $T$'nin, $|f| \le 1$ olan sınırlı integrallenebilir fonksiyonları $C[a, b]$ içinde göreli kompakt bir kümeye gönderdiğini gösterir. Pürüzlü fonksiyonların görüntüleri pürüzsüzdür; @fig:asc-integral-operator bunu şu çekirdek için gösteriyor:
$$ k(x, y) = \min(x, y) - xy \qquad (0 \le x, y \le 1) . $$
Bu çekirdek için $u = Tf$ fonksiyonu, $u(0) = u(1) = 0$ koşuluyla $-u'' = f$ denklemini çözer. $s_n(y)$, $\sin(n \pi y)$'nin işareti olsun; bu, $n$ parçalı bir kare dalgadır. $s_n$ fonksiyonlarından herhangi ikisi bir noktada $2$ kadar farklıdır, bu yüzden $(s_n)$'nin hiçbir alt dizisi düzgün yakınsamaz. $T s_n$ görüntüleri pürüzsüzdür, maksimumları $1/(8n^2)$'dir ve $0$'a düzgün yakınsarlar.

::: figure fig:asc-integral-operator {fig=n3-asc-integral-operator width=1}
$[0, 1]^2$ üzerinde $\min(x, y) - xy$ çekirdeğiyle integral operatörü. (a) $s_2$ ve $s_5$ kare dalgaları; burada $s_n(y)$, $\sin(n \pi y)$'nin işaretidir. Herhangi iki kare dalga bir yerde $2$ kadar farklıdır, bu yüzden hiçbir alt dizi düzgün yakınsamaz. Sıçramalardaki köşeler yuvarlatılırsa, resim aynı kalır ve fonksiyonlar sürekli olur. (b) $T s_1$, $T s_2$ ve $T s_5$ görüntüleri; burada $s_1 = 1$ ve $T s_1(x) = x(1 - x)/2$. Görüntüler pürüzsüzdür ve maksimumları olan $\tfrac18$, $\tfrac1{32}$ ve $\tfrac1{200}$ sayıları $0$'a yakınsar.
:::

## Kompakt operatörlerin limitleri

$V$'den $W$'ye kompakt operatörler, @def:nsp-operator-norm içindeki $L(V, W)$ uzayının bir alt kümesini oluşturur. İki kompakt operatörün toplamı kompakttır. $W$ tam ise, kompakt operatörlerin operatör normundaki limiti de kompakttır.

::: proposition prop:asc-compact-limit (Kompakt operatörlerin limitleri)
$V$ normlu bir uzay, $W$ bir Banach uzayı olsun. $T_n \colon V \to W$ kompakt operatörler olsun ve $T \in L(V, W)$ için $\lVert T_n - T \rVert \to 0$ olsun. O zaman $T$ kompakttır.
:::

::: proof
@prop:asc-relatively-compact önermesinin 2. maddesi gereğince $T(B)$'nin tümüyle sınırlı olduğunu göstermek yeter. $\varepsilon > 0$ olsun ve $\lVert T_n - T \rVert < \varepsilon/2$ olacak biçimde bir $n$ alalım. $T_n(B)$ kümesi göreli kompakttır, bu yüzden tümüyle sınırlıdır ve sonlu bir $\varepsilon/2$-ağı $\{ w_1, \dots, w_m \}$ vardır. $x \in B$ olsun. Bir $w_j$ için $\lVert T_n x - w_j \rVert < \varepsilon/2$ olur ve $\lVert Tx - T_n x \rVert < \varepsilon/2$ olur. Böylece $\lVert Tx - w_j \rVert < \varepsilon$ olur ve $w_j$ noktaları $T(B)$'nin sonlu bir $\varepsilon$-ağını oluşturur.
:::

::: lean prop:asc-compact-limit
:::

Bu, @thm:asc-integral-operator için ikinci bir ispat verir. $[a, b]$ aralığını $i = 0, \dots, m$ için $x_i = a + i(b - a)/m$ noktalarıyla bölün ve $\varphi_i$, $\varphi_i(x_i) = 1$ olan, her parçada doğrusal olan ve diğer noktalarda sıfır olan şapka fonksiyonu olsun. O zaman $[a, b]$ üzerinde $\sum_i \varphi_i = 1$ olur ve yalnızca $|x - x_i| < (b - a)/m$ iken $\varphi_i(x) \ne 0$ olabilir. Şu çekirdeği alın:
$$ k_m(x, y) = \sum_{i = 0}^{m} k(x_i, y) \varphi_i(x) $$
Bu çekirdek, değerleri $m + 1$ tane $\varphi_i$ fonksiyonunun toplamları olan bir $T_m$ operatörü verir, yani $T_m$ sonlu ranklıdır. Her $(x, y)$ için $k_m(x, y) - k(x, y) = \sum_i (k(x_i, y) - k(x, y)) \varphi_i(x)$ sayısının mutlak değeri en çok $\omega_k((b - a)/m)$'dir; burada $\omega_k$, $k$'nin süreklilik modülüdür (@def:mcont-modulus). Teoremdeki sınır $\lVert T_m - T \rVert \le (b - a) \, \omega_k((b - a)/m) \to 0$ verir. Böylece @prop:asc-compact-limit gereğince $T$ kompakttır.

Sonsuz boyutlu bir uzayda kompakt bir operatörün sınırlı bir tersi yoktur. $T \colon V \to W$ kompakt, birebir ve örten olsun ve sınırlı bir $S$ tersi olsun. O zaman $B = S(T(B))$ kümesi, kompakt bir kümenin sürekli görüntüsü olarak kompakt olan $S(\overline{T(B)})$ kümesinin içinde yer alır. Böylece $B$, kompakt bir kümenin kapalı bir alt kümesidir ve kompakttır; bu, @cor:nsp-compact-ball ile çelişir. Bu nedenle birinci türden denklem olan $Tf = g$ integral denklemi, sınırlı bir $g \mapsto f$ dönüşümüyle çözülemez. $g$'deki küçük değişiklikler $f$'de büyük değişikliklere yol açabilir, @exr:asc-no-inverse alıştırmasının gösterdiği gibi. İkinci türden denklemler olan $f - \lambda Tf = g$ çok daha iyi davranır. Küçük $\lambda$ için Bölüm 8 bunları büzülme dönüşümleriyle çözdü. N7'deki Fredholm alternatifi, $T$'nin kompaktlığıyla her $\lambda$ değerini ele alır.

::: check chk:asc-compact-operators
1. $\ell^2$ üzerinde $(x_1, x_2, \dots) \mapsto (x_1, 0, 0, \dots)$ dönüşümü kompakt mıdır? Rankı kaçtır?
2. $[0, 1]^2$ üzerinde $k(x, y) = xy$ olsun. $T$ integral operatörünün görüntü kümesini betimleyin ve $T$'nin Arzelà-Ascoli teoremi olmadan neden kompakt olduğunu söyleyin.
3. $\ell^2$ üzerinde $(x_1, x_2, x_3, \dots) \mapsto (0, x_1, x_2, \dots)$ dönüşümü kompakt mıdır?
:::
