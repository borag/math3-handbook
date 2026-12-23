---
title: "Çekirdekler ve görüntü kümeleri"
source: content/N7-functional-analysis/03-bounded-operators/06-bop-kernel-range.md
source_hash: "05d4e415"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T \in B(X, Y)$ olsun. $\ker T = \{ x \in X : T x = 0 \}$ çekirdeği, kapalı $\{0\}$ kümesinin sürekli bir dönüşüm altındaki ters görüntüsüdür, dolayısıyla $X$'in kapalı bir alt uzayıdır. $T(X)$ görüntü kümesi $Y$'nin bir alt uzayıdır, ama kapalı olmak zorunda değildir. Sonlu boyutta her alt uzay kapalıdır (@cor:nsp-finite-dim), dolayısıyla bu soru yenidir.

## $V$ operatörünün görüntü kümesi

$V$'nin görüntü kümesi, $L^2[0, 1]$'dekilerden bir fazla türevi olan fonksiyonların uzayıdır.

::: proposition prop:bop-volterra-range ($V$ operatörünün görüntü kümesi)
$L^2[0, 1]$ üzerindeki $V$ operatörü birebirdir. Görüntü kümesi şudur:
$$ R = \{ F : F \text{ şu aralıkta mutlak sürekli: } [0, 1], \ F(0) = 0, \ F' \in L^2[0, 1] \} , $$
ve $R$ üzerinde $V^{-1} F = F'$ olur. Görüntü kümesi $L^2[0, 1]$ içinde yoğundur ve kapalı değildir.
:::

::: proof
$f \in L^2[0, 1]$, dolayısıyla $f \in L^1[0, 1]$ olsun ve $F = V f$ alın. @thm:ldiff-ftc teoreminin 1. maddesi gereğince hemen her yerde $F' = f$ olur. Demek ki $F$ aynı teoremin 2. maddesini sağlar, mutlak süreklidir ve $F(0) = 0$, $F' \in L^2$ olur. Özel olarak $V f = 0$, hemen her yerde $f = 0$ verir, dolayısıyla $V$ birebirdir. Tersine, $F \in R$ olsun. @thm:ldiff-ftc teoreminin 2. maddesi gereğince $F(x) = \int_0^x F' = V(F')(x)$ olur.

Yoğunluk için $u \in L^2[0, 1]$ ve $\varepsilon > 0$ olsun. $u$'yu $0$ ile $\mathbb{R}$'ye genişletin. @thm:lsp-dense gereğince $[0, 1]$ üzerinde $\lVert u - g \rVert < \varepsilon$ olan sürekli bir $g$ vardır. $[0, 1]$ üzerindeki sürekli bir fonksiyon kırık doğruların düzgün limitidir, dolayısıyla $g$'yi bir kırık doğru alabiliriz. Sonra $[0, \delta]$ üzerinde $g$ yerine $(0, 0)$ noktasından $(\delta, g(\delta))$ noktasına giden doğru parçasını koyun. Bu, $g$'yi uzunluğu $\delta$ olan bir kümede en çok $2 \lVert g \rVert_\infty$ kadar, dolayısıyla $L^2$ içinde en çok $2 \lVert g \rVert_\infty \sqrt\delta$ kadar değiştirir. Yeni kırık doğru $R$ içindedir ve küçük bir $\delta$ için $u$'ya uzaklığı $2 \varepsilon$'dan küçüktür.

$1$ sabiti $R$ içinde değildir. Hemen her yerde $1$'e eşit olan sürekli bir $F$ her yerde $1$'e eşittir, dolayısıyla $F(0) \ne 0$ olur. Kapalı olan yoğun bir alt uzay bütün uzaydır, dolayısıyla $R$ kapalı değildir.
:::

::: lean prop:bop-volterra-range
:::

@fig:bop-range içindeki resim, $R$'nin fonksiyonlarının $R$ dışındaki bir fonksiyona nasıl yaklaştığını gösteriyor. $u = \mathbb{1}_{[1/2, 1]}$ basamağı $\frac12$'de sıçrar. $F_n$ rampası $\frac12$'ye kadar $0$'dır, doğrusal olarak yükselip $\frac12 + \frac1n$ noktasında $1$ olur ve sonra $1$ kalır. O zaman $f_n = n \, \mathbb{1}_{[1/2, 1/2 + 1/n]}$ ile $F_n = V f_n$ ve $\lVert F_n - u \rVert^2 = \int_0^{1/n} (1 - n t)^2 \, dt = 1/(3n)$ olur. Demek ki $L^2$ içinde $F_n \to u$, oysa $\lVert f_n \rVert = \sqrt{n} \to \infty$ olur.

::: figure fig:bop-range {fig=n7-bop-range width=0.7}
$V$'nin görüntü kümesinde olmayan $\mathbb{1}_{[1/2, 1]}$ basamağı ve $n = 4, 8, 16$ için görüntü kümesindeki $F_n$ rampaları. Rampalar $L^2[0, 1]$ içinde basamağa yakınsar ve $\lVert F_n - \mathbb{1}_{[1/2, 1]} \rVert = 1/\sqrt{3n}$ olur.
:::

Demek ki $V f = u$ denkleminin $u$ basamağı için çözümü yoktur; yakındaki $F_n$'ler için ise büyük normlu $f_n$ çözümleri vardır. Verideki küçük bir değişiklik çözümde büyük bir değişiklik yapar. Bu tür bir denkleme kötü konulmuş denir ve birinci türden integral denklemleri, yani $T$ bir integral operatörü olmak üzere $T f = g$ denklemleri çoğu zaman kötü konulmuştur.

## Alttan sınırlı operatörler

$M$'nin görüntü kümesi aynı nedenle yoğundur. $u \in L^2[0, 1]$, $[0, \delta]$ üzerinde $0$ ise $|u/x| \le |u|/\delta$ ile $u = M (u/x)$ olur. $\delta \to 0$ iken $\lVert u - u \, \mathbb{1}_{[\delta, 1]} \rVert \to 0$ olduğundan böyle $u$'lar yoğundur. Ama $1$ görüntü kümesinde değildir. Demek ki $M$'nin görüntü kümesi kapalı değildir. İki örnekte de birim vektörlerden oluşan bir dizi $0$'a yakın yerlere gönderilir. Sıradaki teorem, tek engelin bu olduğunu gösterir.

$\lVert T x \rVert \ge c \lVert x \rVert$ eşitsizliğini her $x \in X$ için sağlayan bir $c > 0$ varsa $T \in B(X, Y)$ operatörü alttan sınırlıdır. O zaman $T$ birebirdir.

::: theorem thm:bop-closed-range (Alttan sınırlı operatörün görüntü kümesi kapalıdır)
$X$ bir Banach uzayı ve $T \in B(X, Y)$, $c$ sabitiyle alttan sınırlı olsun. O zaman $T$'nin görüntü kümesi $Y$ içinde kapalıdır; $T$ ise $X$'ten kendi görüntü kümesi üzerine tersinir bir operatördür ve $\lVert T^{-1} \rVert \le 1/c$ olur.
:::

::: proof
$Y$ içinde $T x_n \to y$ olsun. O zaman $\lVert x_n - x_m \rVert \le c^{-1} \lVert T x_n - T x_m \rVert$ olur, dolayısıyla $(x_n)$, $X$ içinde bir Cauchy dizisidir. Bu dizi bir $x$'e yakınsar ve süreklilik gereğince $T x = \lim T x_n = y$ olur. Demek ki $y$ görüntü kümesindedir. Görüntü kümesi üzerindeki $T^{-1}$ tersi doğrusaldır ve $y = T x$ için $\lVert T^{-1} y \rVert \le c^{-1} \lVert y \rVert$ olur.
:::

::: lean thm:bop-closed-range
:::

Sağa kaydırma için $\lVert S x \rVert = \lVert x \rVert$ olur, dolayısıyla $c = 1$ ile alttan sınırlıdır. Görüntü kümesi olan $\{ x : x_1 = 0 \}$ kapalıdır. $M$ operatörü alttan sınırlı değildir. $f_n = \sqrt{n} \, \mathbb{1}_{[0, 1/n]}$ fonksiyonları için $\lVert f_n \rVert = 1$ ve $\lVert M f_n \rVert^2 = n \int_0^{1/n} x^2 \, dx = 1/(3 n^2)$ olur. $V$ de alttan sınırlı değildir: $f_n(x) = \sqrt2 \cos(n \pi x)$ için $\lVert f_n \rVert = 1$'dir ve $V f_n = \sqrt2 \sin(n \pi x)/(n \pi)$ fonksiyonunun normu $1/(n\pi)$'dir.

$Y$ de bir Banach uzayı iken @thm:bop-closed-range teoreminin karşıtı doğrudur. Görüntü kümesi kapalı olan birebir bir operatör alttan sınırlıdır. İspat, Bölüm 5'teki açık dönüşüm teoremini gerektirir. Tamlık olmadan teorem bozulur: $\ell^2$ normlu $c_{00}$ üzerinde, $\ell^2$ içine $x \mapsto x$ dönüşümü normu korur ve görüntü kümesi olan $c_{00}$ kapalı değildir.

::: check chk:bop-kernel-range
1. $\ell^2$ üzerindeki $S^*$ sola kaydırmasının çekirdeğini ve görüntü kümesini bulun. Bunlar kapalı mıdır?
2. $x^{1/2}$, $V$'nin görüntü kümesinde midir? $x^{3/4}$ bu kümede midir?
3. $M + I$ alttan sınırlı mıdır? $M - \frac12 I$ alttan sınırlı mıdır?
:::
