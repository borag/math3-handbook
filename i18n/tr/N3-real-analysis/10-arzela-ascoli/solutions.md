---
title: Çözümler
source: content/N3-real-analysis/10-arzela-ascoli/solutions.md
source_hash: "e268d124"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:asc-equicontinuous
1. Evet. Sabit fonksiyonlar için $|f(x) - f(x')| = 0$ olur, bu yüzden her $\delta$ her $\varepsilon$ için yeter ve aile düzgün eş süreklidir. Aile sınırlı değildir, tek bir noktada bile değildir, çünkü sabitler bütün gerçek değerleri alır.
2. Birinci aile için evet, çünkü $|cx - cx'| \le 3|x - x'|$ ve $\delta = \varepsilon/3$ bütün $c$ değerleri için yeter. İkinci aile $0$'da eş sürekli değildir. Her $\delta > 0$ için $x = \delta/2$ noktası ve $c = 4\varepsilon/\delta$ değeri $|cx - c \cdot 0| = 2\varepsilon$ verir.
3. Her $n$ için $|x/n - x'/n| \le |x - x'|$ olur, bu yüzden $\delta = \varepsilon$ bütün aileye yeter. $f_1(x) = x$ fonksiyonu $\mathbb{R}$ üzerinde sınırlı değildir.
:::

::: answer chk:asc-bounded
1. İkisi de. Her değer $[-1, 1]$ içindedir, bu yüzden aile düzgün sınırlıdır, dolayısıyla noktasal sınırlıdır.
2. Yalnızca $x = 0$ noktasında sınırlıdır, çünkü $x > 0$ için $nx \to \infty$ olur. Bu yüzden noktasal sınırlı değildir. $0$'da eş sürekli de değildir: her $\delta > 0$ için $x = 1/n < \delta$ noktası $|f_n(x) - f_n(0)| = 1$ verir.
3. $M_x = \sup_f |f(x)|$ sınırları her noktada vardır, ama sonsuz sayıda sonlu $M_x$ sayısının supremumu sonsuz olabilir, @ex:asc-pointwise-not-uniform içindeki çadırlarda olduğu gibi. İspat yalnızca sonlu sayıda $x_i$ noktası kullanır ve bu noktalarda $M_i$ sayılarının maksimumu sonludur.
:::

::: answer chk:asc-theorem
1. Evet. $[0, 2\pi]$ aralığından $C[0, 2\pi]$ uzayına giden $c \mapsto \sin(\cdot + c)$ dönüşümü $\lVert \sin(\cdot + c) - \sin(\cdot + c') \rVert_\infty \le |c - c'|$ sağlar, bu yüzden süreklidir. $\sin(x + c)$, $c$ bakımından $2\pi$ periyotlu olduğundan küme, kompakt $[0, 2\pi]$ aralığının görüntüsüdür ve kompakttır. Arzelà-Ascoli teoremi de kümenin göreli kompakt olduğunu gösterir, çünkü küme $1$ ile sınırlıdır ve eğimleri en çok $1$'dir.
2. Hayır. $\sin(cx)$ fonksiyonu $x = \pi/(2c)$ noktasında $1$ değerini alır, bu nokta $c \to \infty$ iken $0$'a yakınsar, oysa $0$'daki değeri $0$'dır. Bu yüzden küme $0$'da eş sürekli değildir ve @thm:asc-arzela-ascoli gereğince göreli kompakt değildir.
3. $N$ seçiminde. Her $d_i$ noktası kendi $N_i$ sayısını verir ve $N = \max_i N_i$ vardır, çünkü noktalar sonlu sayıdadır. Sonsuz sayıda nokta için $N_i$ sayıları sınırsız olabilirdi.
:::

::: answer chk:asc-peano
1. $R = [0, 1] \times [-1, 1]$ üzerinde $M = \max (1 + y^2) = 2$ olur, dolayısıyla $h = \min(1, \tfrac12) = \tfrac12$ bulunur. $\tan t$ çözümü $\pi/2$'ye kadar vardır, yani teorem burada gerçekte olandan daha azını verir.
2. Adım $\tau = 1$'dir. O zaman $y_1 = 1 + \sqrt{1} = 2$ ve $y_2 = 2 + \sqrt2 \approx 3.414$ olur. $(\tfrac{t}{2} + 1)^2$ çözümünün $t = 2$ noktasındaki değeri $4$'tür.
3. $f(t, 0) = \sqrt{0} = 0$ olduğundan $y_i = 0$ noktasından atılan her Euler adımı $y_{i+1} = 0$ verir ve her çokgen sıfır fonksiyonudur. Teorem bir çözüm verir (burada $y = 0$) ve hepsini bulduğunu iddia etmez.
:::

::: answer chk:asc-compact-operators
1. Evet. Görüntü kümesi $(1, 0, 0, \dots)$ vektörünün katlarından oluşan doğrudur, yani rankı $1$'dir ve sonlu ranklı bir operatör kompakttır (@ex:asc-compact-operators).
2. Burada $(Tf)(x) = x \int_0^1 y f(y) \, dy$ olur, bu yüzden görüntü kümesi $x$ fonksiyonunun katlarından oluşan doğrudur. Operatörün rankı $1$'dir ve @ex:asc-compact-operators örneğinin 1. maddesi gereğince kompakttır.
3. Hayır. Sağa kaydırma $S$ normları korur, bu yüzden birim vektörlerin $S e_n = e_{n+1}$ görüntüleri $n \ne m$ için $\lVert S e_n - S e_m \rVert_2 = \sqrt2$ sağlar. $(e_n)$ sınırlı olduğu hâlde hiçbir alt dizi yakınsamaz.
:::

::: answer chk:asc-uses
1. Birinci küme @prop:asc-c0-compact gereğince göreli kompakttır: dizilerinin her birinde $|x_n| \le 1/n$ olur, bu yüzden küme $1$ ile sınırlıdır ve $N$'den sonraki kuyrukları $1/N$'den küçüktür. Küme kapalı değildir, çünkü elemanları $(1, \tfrac12, \tfrac13, \dots)$ dizisine yakınsar. İkinci küme sınırlıdır, ama $k$. ve $(k + 1)$. terimleri $1$ olan elemanının her $N < k$ için $N$'den sonraki kuyruğu $1$ büyüklüğündedir. Bu yüzden göreli kompakt değildir.
2. Her basamağın $1/m$ uzunluğunda bir yatay ve bir dikey parçası vardır, bu yüzden uzunluk $m \cdot 2/m = 2$ olur. Köşegenden en uzak noktalar, köşegenin dışındaki köşelerdir ve uzaklıkları $1/(m\sqrt2)$'dir.
3. $\Gamma$'nın kapalı olduğunun ispatında: düzgün bir limitin $\gamma(t) = \lim_j \gamma_j(t)$ değerleri $K$ içinde kalır, çünkü $K$ kapalıdır. Bu olmasaydı limit eğrisi eksik bir sınır noktasından $K$'nin dışına çıkabilirdi.
:::

## Alıştırmalar

::: solution exr:asc-equicontinuous-or-not
1. $[0, \tfrac12]$ üzerinde $|f_n'(x)| = n x^{n-1} \le n 2^{1-n} \le 1$ olur. Bu yüzden ailenin Lipschitz sabiti $1$'dir ve @prop:asc-lipschitz-family gereğince düzgün eş süreklidir. Her noktada eş süreklidir.
2. $x \in [0, \pi]$ ve $n \ge 2$ olsun ve $x \le \pi/2$ olduğunu varsayalım. $x + \frac{\pi}{2n}$ ve $x + \frac{\pi}{n}$ noktaları $[0, \pi]$ içindedir. $s = \sin nx$ ve $c = \cos nx$ ile, $f_n$ fonksiyonunun $x$, $x + \frac{\pi}{2n}$ ve $x + \frac{\pi}{n}$ noktalarındaki değerleri $s$, $c$ ve $-s$ olur. $|s| \ge \tfrac12$ ise ilk ve son değerler $2|s| \ge 1$ kadar farklıdır. Değilse $|c| \ge \sqrt3/2$ olur ve ilk iki değer en az $\sqrt3/2 - \tfrac12 > \tfrac13$ kadar farklıdır. $x > \pi/2$ için $x - \frac{\pi}{2n}$ ve $x - \frac{\pi}{n}$ noktalarını kullanın, değerleri $-c$ ve $-s$'dir. Yani $x$'e uzaklığı en çok $\pi/n$ olan bir noktada $f_n$, $f_n(x)$'ten $\tfrac13$'ten çok farklıdır. $\varepsilon = \tfrac13$ için bütün $n$ değerlerine yeten bir $\delta$ yoktur ve aile hiçbir noktada eş sürekli değildir.
3. $x > 0$ olsun. $t \ge x/2$ için $f_n'(t) = n/(1 + n^2 t^2) \le 1/(n t^2) \le 4/x^2$ olur. Bu yüzden $[x/2, \infty)$ üzerinde bütün $f_n$ fonksiyonlarının Lipschitz sabiti $4/x^2$'dir ve aile $x$'te eş süreklidir. $x < 0$ durumu simetriyle aynıdır. $0$'da aile eş sürekli değildir, çünkü $f_n(1/n) = \arctan 1 = \pi/4$ ve $f_n(0) = 0$'dır. Bu yüzden düzgün eş sürekli değildir.
:::

::: solution exr:asc-lipschitz-bound
1. $f_c'(x) = 1/(2\sqrt{x + c}) \le 1/(2\sqrt{c}) \le \tfrac12$ olur, bu yüzden ortalama değer teoremi gereğince bütün $f_c$ fonksiyonlarının Lipschitz sabiti $\tfrac12$'dir. Daha küçük bir sabit işe yaramaz, çünkü $t \to 0$ iken $(\sqrt{1 + t} - 1)/t \to \tfrac12$ olur.
2. $u \ge v \ge 0$ olsun. O zaman $(\sqrt{v} + \sqrt{u - v})^2 = u + 2\sqrt{v(u - v)} \ge u$ olur, yani $\sqrt{u} - \sqrt{v} \le \sqrt{u - v}$. Dolayısıyla $|\sqrt{x + c} - \sqrt{x' + c}| \le \sqrt{|x - x'|}$ ve $\delta = \varepsilon^2$ bütün $c > 0$ değerlerine yeter. $\sqrt{x + c}$ için $[0, 1]$ üzerindeki bir Lipschitz sabiti $L$, $0$'daki eğim olan $1/(2\sqrt{c})$'den büyük ya da eşit olmalıdır. Bu, $c \to 0$ iken sınırlı değildir.
3. $[0, 1]$ üzerinde $|p'(x)| \le \sum_{k = 1}^{d} k |a_k| \le d(d + 1)/2$ olur. Yani $d(d + 1)/2$ ortak bir Lipschitz sabitidir.
:::

::: solution exr:asc-sin-nx
1. Kareyi açın. $\int_0^{2\pi} \sin^2 nx \, dx = \pi$ ve $n \ne m$ için $\int_0^{2\pi} \sin nx \sin mx \, dx = \tfrac12 \int_0^{2\pi} (\cos(n - m)x - \cos(n + m)x) \, dx = 0$ olur. Bu yüzden integral $\pi + \pi - 0 = 2\pi$ eder.
2. İntegral en çok $2\pi \lVert \sin nx - \sin mx \rVert_\infty^2$ kadardır, bu yüzden norm en az $1$'dir. Düzgün yakınsayan bir alt dizi sup normu için bir Cauchy dizisi olurdu, bu da olanaksızdır.
3. Küme $1$ ile sınırlıdır. Kümedeki bir $(g_j)$ dizisi $C[0, 2\pi]$ içinde yakınsasın. Bu bir Cauchy dizisidir, bu yüzden $j, k \ge N$ için $\lVert g_j - g_k \rVert_\infty < 1$ olur. 2. madde gereğince $j \ge N$ için $g_j = g_N$ olur ve limit $g_N$ kümenin içindedir. Yani küme kapalıdır. $(\sin nx)$ dizisinin yakınsak alt dizisi yoktur, bu yüzden küme kompakt değildir.
:::

::: solution exr:asc-convergent-equicontinuous
1. $\varepsilon > 0$ olsun ve $n \ge N$ için $\lVert f_n - f \rVert_\infty < \varepsilon/3$ olacak şekilde $N$ alın. Sonlu sayıdaki $f_1, \dots, f_{N-1}, f$ fonksiyonları @thm:mcont-heine-cantor gereğince düzgün süreklidir, bu yüzden $d(x, y) < \delta$ iken bunların her biri için $|g(x) - g(y)| < \varepsilon/3$ olacak şekilde ortak bir $\delta > 0$ vardır. $n \ge N$ ve $d(x, y) < \delta$ için
$$ |f_n(x) - f_n(y)| \le |f_n(x) - f(x)| + |f(x) - f(y)| + |f(y) - f_n(y)| < \varepsilon . $$
2. $S = \{ f \} \cup \{ f_n : n \ge 1 \}$ kümesindeki her dizi ya bir değeri sonsuz kez alır ya da indisleri sonsuza giden ve $f$'ye yakınsayan bir $f_n$ alt dizisine sahiptir. Bu yüzden $S$ kompakttır ve @thm:asc-arzela-ascoli gereğince eş süreklidir. Eş sürekli bir ailenin alt kümesi eş süreklidir ve kompakt $K$ uzayında @thm:asc-uniform-equicontinuity gereğince düzgün eş süreklidir.
3. $f_n(0) = 0$ olur ve $x > 0$ için $2/n < x$ olur olmaz $f_n(x) = 0$ olur. Bu yüzden her noktada $f_n \to 0$ olur. Ama $f_n(1/n) = 1$, yani $\lVert f_n \rVert_\infty = 1$ ve yakınsama düzgün değildir. $1/n \to 0$ ve $f_n(1/n) - f_n(0) = 1$ olduğundan aile $0$'da eş sürekli değildir.
:::

::: solution exr:asc-unit-ball
1. Farklı $n$ değerleri için $[\frac{1}{n+1}, \frac1n]$ aralıkları en çok bir uç noktada kesişir ve orada iki çadır da sıfırdır. $f_n$'nin tepesinde $f_n = 1$ ve $f_m = 0$ olur, bu yüzden $\lVert f_n - f_m \rVert_\infty \ge 1$. Bütün değerler $[0, 1]$ içindedir, yani uzaklık $1$'dir. $(f_n)$ dizisinin hiçbir alt dizisi Cauchy dizisi değildir, bu yüzden $B$ dizisel kompakt değildir, kompakt da değildir.
2. $f_n$ çadırları $0$'da sıfırdır ve $0$'a $1/n$'den yakın noktalarda $1$ değerini alır, bu yüzden $B$ kümesi $0$'da eş sürekli değildir. Aynısı her $x_0 \in [0, 1]$ noktasında geçerlidir: $\max(0, 1 - n|x - x_0|)$ fonksiyonları $B$ içindedir, $x_0$'da $1$ değerini alır ve $[0, 1]$ içindeki $1/n$ uzaklıktaki bir noktada $0$ değerini alır. Yani $B$ hiçbir noktada eş sürekli değildir.
3. Kümeye $L$ diyelim. Her $f \in L$ için $|f(x)| = |f(x) - f(0)| \le x \le 1$ olur. Ailenin Lipschitz sabiti $1$'dir, bu yüzden eş süreklidir. $L$ içindeki fonksiyonların düzgün limiti $0$'da sıfırdır ve $|f(x) - f(y)| \le |x - y|$ sağlar, çünkü iki koşul da her noktada limite geçer. Yani $L$ kapalı, sınırlı ve eş süreklidir ve @thm:asc-arzela-ascoli gereğince kompakttır.
:::

::: solution exr:asc-sqrt-solutions
1. $y' = \sqrt{|y|} \ge 0$ olduğundan ortalama değer teoremi $s \le t$ için $y(s) \le y(t)$ verir. $y$ sürekli olduğundan $Z$ kümesi kapalıdır ve $0 \in Z$. $s, t \in Z$ iken $s < u < t$ ise $0 = y(s) \le y(u) \le y(t) = 0$ olur, yani $u \in Z$. Demek ki $Z$, $-\infty \le c_1 \le 0 \le c_2 \le \infty$ olmak üzere $[c_1, c_2]$ kapalı aralığıdır.
2. $y > 0$ olan yerlerde zincir kuralı $(2\sqrt{y})' = y'/\sqrt{y} = \sqrt{y}/\sqrt{y} = 1$ verir. $y < 0$ olan yerlerde $(2\sqrt{-y})' = -y'/\sqrt{-y} = -1$ verir.
3. $t > c_2$ için $y(t) \ge 0$ ve $t \notin Z$ olduğundan $y(t) > 0$ olur. 2. madde gereğince $(c_2, \infty)$ üzerinde $2\sqrt{y(t)} = t + C$ olur. $t \to c_2$ iken $C = -c_2$ bulunur, yani $y(t) = \tfrac14 (t - c_2)^2$. Aynı şekilde $t < c_1$ için $y(t) < 0$ ve $2\sqrt{-y(t)} = c_1 - t$ olur, yani $y(t) = -\tfrac14 (t - c_1)^2$. $Z$ üzerinde $y = 0$ ile birlikte bu, @eq:asc-sqrt-solutions denklemidir.
:::

::: solution exr:asc-euler-compute
`examples/N3/peano` programı $t = 2$ noktasında aşağıdaki uç değerleri verir. Son sütun çözümün uç değeridir.

| $k$ | $m = 10$ | $m = 160$ | $m = 20\,480$ | çözüm |
| --- | --- | --- | --- | --- |
| 2 | 0.973525 | 1.193618 | 1.209871 | 1.21 |
| 4 | 0.649322 | 0.991332 | 1.019872 | 1.0201 |
| 6 | 0.530902 | 0.960634 | 1.001663 | 1.002001 |
| 8 | 0.462420 | 0.949274 | 0.999751 | 1.0002 |
| 10 | 0.415399 | 0.942457 | 0.999466 | 1.00002 |
| 12 | 0.380156 | 0.937580 | 0.999368 | 1.000002 |

1. Çokgenler her $k$ için çözüme yakınsar, ama büyük $k$ için daha yavaş. $20\,480$ adımla hata $k = 2$ için yaklaşık $10^{-4}$, $k = 12$ için yaklaşık $6 \cdot 10^{-4}$ olur.
2. $y \mapsto y + \tau \sqrt{y}$ dönüşümü $[0, \infty)$ üzerinde artandır, bu yüzden $m$ adımlı çokgenin uç değeri $y(0)$'ın artan ve sürekli bir fonksiyonudur. $y(0) = 0$ iken değeri $0$'dır. Yani sabit bir $m$ için uç değerler $k \to \infty$ iken azalarak $0$'a yakınsar. Adımlar açısından: $10^{-k}$ değerinden atılan ilk adım yalnızca $\tau \, 10^{-k/2}$ ekler ve çokgen yükselmeden önce birkaç adım boyunca $0$'ın yakınında kalır. Çözüm hemen yükselir, çünkü $\sqrt{y}$ baştan itibaren birim zamanda $\tfrac12$ kadar artar.
3. $(10^{-k/2} + \tfrac{t}{2})^2$ çözümleri, $c_2 = 0$ olan çözüm $\tfrac14 t^2$'ye yakınsar. Bu, $t \ge 0$ için en büyük çözümdür.
:::

::: solution exr:asc-pointwise-uniform
1. $x \in K$ ve $\varepsilon > 0$ olsun ve $d(x, y) < \delta$ iken bütün $n$ için $|f_n(y) - f_n(x)| < \varepsilon$ olacak şekilde $\delta$ alın. $n \to \infty$ iken limit alınırsa, $d(x, y) < \delta$ için $|f(y) - f(x)| \le \varepsilon$ elde edilir. Yani $f$, $x$'te süreklidir.
2. @exr:asc-convergent-equicontinuous alıştırmasındaki çadırlar, yoğun bir küme olan $[0, 1]$'in her noktasında $0$'a yakınsar, ama düzgün yakınsamaz. $0$'da eş sürekli değildirler, bu yüzden lemma uygulanmaz ve sonucu da geçersizdir.
3. $\arctan$ fonksiyonunun Lipschitz sabiti $1$'dir, bu yüzden aile düzgün eş süreklidir. Her $x$ için $\arctan(x - n) \to -\pi/2$ olur. Ama $f_n(n) = 0$, yani $\sup_x |f_n(x) + \pi/2| \ge \pi/2$ ve yakınsama düzgün değildir. $\mathbb{R}$ uzayı kompakt değildir.
4. @prop:asc-uniform-bound ve @thm:asc-arzela-ascoli gereğince $(f_n)$ dizisinin her alt dizisinin, varsayım gereğince limiti $f$ olan, düzgün yakınsak bir alt dizisi vardır. $(f_n)$ dizisinin $f$'ye düzgün yakınsamadığını varsayalım. O zaman bir $\varepsilon > 0$ ve her $k$ için $\lVert f_{n_k} - f \rVert_\infty \ge \varepsilon$ olan bir alt dizi vardır. Bunun da bir alt dizisi $f$'ye düzgün yakınsar, bu bir çelişkidir.
:::

::: solution exr:asc-lean
`LipschitzWith.uniformEquicontinuous` lemması aileyi, sabiti ve her üye için Lipschitz sınırını alır.

```lean
import Mathlib

theorem lipschitz_family_uniformEquicontinuous {ι : Type*} (f : ι → ℝ → ℝ)
    (K : NNReal) (h : ∀ i, LipschitzWith K (f i)) : UniformEquicontinuous f :=
  LipschitzWith.uniformEquicontinuous f K h

example : UniformEquicontinuous (fun (_ : ℕ) => Real.sin) :=
  lipschitz_family_uniformEquicontinuous _ 1 fun _ => Real.lipschitzWith_sin

#check @BoundedContinuousFunction.arzela_ascoli
```

`BoundedContinuousFunction.arzela_ascoli` teoremi kompakt bir topolojik $\alpha$ uzayını, bir $\beta$ metrik uzayını, kompakt bir $s \subseteq \beta$ kümesini ve değerleri $s$ içinde olan, $\alpha \to \beta$ sınırlı sürekli dönüşümlerinden oluşan bir $A$ kümesini alır. $A$ eş sürekliyse $A$'nın kapanışı kompakttır. $\beta = \mathbb{R}$ ve $s = [-C, C]$ için bu, @thm:asc-arzela-ascoli içindeki (2)'den (1)'e geçiştir. Mathlib, $\alpha$ üzerinde bir metrik istemez ve değerler herhangi bir metrik uzayda olabilir, @exr:asc-compact-range alıştırmasındaki gibi.
:::

::: solution exr:asc-total-boundedness
1. $|f(d_i)| \le C$ olduğundan her $j_i$, $-C/\varepsilon - 1$ ile $C/\varepsilon$ arasında bir tam sayıdır. Bu yüzden en çok $(2C/\varepsilon + 2)^p$ demet ortaya çıkar.
2. $f, g \in A$ aynı demete sahip olsun. O zaman $f(d_i)$ ve $g(d_i)$ aynı $[j_i \varepsilon, (j_i + 1)\varepsilon)$ aralığındadır, yani $|f(d_i) - g(d_i)| < \varepsilon$. $x \in K$ için $d(x, d_i) < \delta$ olacak şekilde $i$ alın. O zaman
$$ |f(x) - g(x)| \le |f(x) - f(d_i)| + |f(d_i) - g(d_i)| + |g(d_i) - g(x)| < 3\varepsilon . $$
3. Ortaya çıkan her demet için $A$'dan bir fonksiyon seçin. Bu sonlu sayıdaki fonksiyonlar $A$'nın bir $3\varepsilon$-ağını oluşturur. $\varepsilon$ keyfî olduğundan $A$ tümüyle sınırlıdır ve $C(K)$ tam olduğundan @prop:asc-relatively-compact gereğince $A$ göreli kompakttır.
:::

::: solution exr:asc-tonelli
1. $[a, a + \tau]$ üzerinde $y_m = y_0$ olur. $y_m$ fonksiyonunun $[a, a + j\tau]$ üzerinde tanımlı ve sürekli olduğunu ve değerlerinin $[y_0 - r, y_0 + r]$ içinde kaldığını varsayalım. $t \in [a + j\tau, a + (j + 1)\tau]$ için integral yalnızca $s \le t - \tau \le a + j\tau$ değerlerini kullanır, bu yüzden $y_m(t)$'yi tanımlar. $R$ üzerinde $|f| \le M$ olduğundan $|y_m(t) - y_0| \le M(t - \tau - a) \le Mh \le r$ elde ederiz, yani değerler aralıkta kalır ve tümevarım sürer. $s, t \in J$ için integrand $M$ ile sınırlıdır, bu yüzden $|y_m(t) - y_m(s)| \le M |t - s|$.
2. $y_m$ fonksiyonları $|y_0| + r$ ile sınırlıdır ve Lipschitz sabitleri $M$'dir. @thm:asc-arzela-ascoli gereğince bir $y_{m_k}$ alt dizisi bir $y \in C(J)$ fonksiyonuna düzgün yakınsar. Bütün $t \in J$ için
$$ \Big| y_m(t) - y_0 - \int_a^t f(s, y_m(s)) \, ds \Big| \le M\tau = \frac{Mh}{m} , $$
çünkü iki integral, uzunluğu en çok $\tau$ olan bir aralık üzerindeki bir integral kadar farklıdır. @thm:asc-peano ispatındaki gibi, $f$'nin $R$ üzerinde düzgün sürekli olması sayesinde $f(s, y_{m_k}(s)) \to f(s, y(s))$ yakınsaması düzgündür. Limitte $y(t) = y_0 + \int_a^t f(s, y(s)) \, ds$ olur ve @lem:ode-integral-equation gereğince $y$ problemi çözer.
3. $f(t, 0) = 0$ olduğundan $f(s, 0)$ integrali $0$'dır ve tümevarımla her $y_m$ sıfırdır. Limit, $y = 0$ çözümüdür.
:::

::: solution exr:asc-volterra-compact
1. $\lVert f \rVert_\infty \le 1$ için $|Vf(x) - Vf(x')| \le |x - x'|$ ve $Vf(0) = 0$ olur, yani $|Vf| \le 1$. Bu yüzden birim yuvarın görüntüsü sınırlı ve eş süreklidir ve @thm:asc-arzela-ascoli gereğince göreli kompakttır. Yani $V$ kompakttır.
2. $|V^{n-1} f(t)| \le \frac{t^{n-1}}{(n-1)!} \lVert f \rVert_\infty$ olduğunu varsayalım. O zaman $|V^n f(x)| \le \int_0^x \frac{t^{n-1}}{(n-1)!} \, dt \, \lVert f \rVert_\infty = \frac{x^n}{n!} \lVert f \rVert_\infty$ olur. Yani $\lVert V^n \rVert \le 1/n!$ ve $f = 1$ için $V^n 1 = x^n/n!$ olur, normu $1/n!$'dir.
3. Görüntü kümesi, her $k \ge 0$ için $V(x^k) = x^{k+1}/(k + 1)$ fonksiyonlarını içerir ve bunlar doğrusal bağımsızdır. Bu yüzden $V$ sonlu ranklı değildir. $L_m$ dönüşümü doğrusaldır, değerleri $m + 1$ şapka fonksiyonunun toplamıdır ve $\lVert L_m g \rVert_\infty \le \lVert g \rVert_\infty$ sağlar. Yani $L_m V$, sonlu ranklı sınırlı bir operatördür. $\lVert f \rVert_\infty \le 1$ olsun, böylece $g = Vf$ fonksiyonunun Lipschitz sabiti $1$ olur. $x \in [j/m, (j + 1)/m]$ için $L_m g(x)$ değeri $g(j/m)$ ile $g((j + 1)/m)$ arasındadır ve ikisinin de $g(x)$'e uzaklığı en çok $1/m$'dir. Bu yüzden $\lVert L_m V - V \rVert \le 1/m \to 0$.
:::

::: solution exr:asc-lp-compact
1. $x \in A$ için $\lVert x \rVert_p \le C$ olsun ve $\varepsilon > 0$ alalım. Kuyrukları $\varepsilon^p$'den küçük olacak şekilde $N$ seçin ve $P_N x = (x_1, \dots, x_N, 0, 0, \dots)$ olsun. $P_N(A)$ kümesi $N$ boyutlu bir alt uzayda sınırlıdır, bu yüzden @cor:nsp-finite-dim gereğince tümüyle sınırlıdır. Onun sonlu bir $\varepsilon$-ağını $\{ z_1, \dots, z_q \}$ alın. $x \in A$ için $\lVert P_N x - z_j \rVert_p < \varepsilon$ olacak şekilde $j$ seçin. O zaman $\lVert x - z_j \rVert_p \le \lVert P_N x - z_j \rVert_p + \lVert x - P_N x \rVert_p < 2\varepsilon$ olur. Yani $A$ tümüyle sınırlıdır. $\ell^p$ uzayı tamdır, bu yüzden @prop:asc-relatively-compact gereğince $A$ göreli kompakttır.
2. Göreli kompakt bir küme tümüyle sınırlıdır, dolayısıyla sınırlıdır. $A$'nın $\ell^p$ içinde sonlu bir $\varepsilon$-ağını $\{ y^1, \dots, y^q \}$ alın. Her $y^j$ için bir $N_j$ ile $\sum_{n > N_j} |y^j_n|^p < \varepsilon^p$ olur ve $N = \max_j N_j$ olsun. $x \in A$ için $\lVert x - y^j \rVert_p < \varepsilon$ olacak şekilde $j$ alın. $N$'den sonraki terimlere uygulanan Minkowski eşitsizliği $(\sum_{n > N} |x_n|^p)^{1/p} < \varepsilon + \varepsilon = 2\varepsilon$ verir.
3. Küme kompakttır. Kümeye $E$ diyelim. $x \in E$ için $\sum x_n^2 \le \sum n x_n^2 \le 1$ ve $\sum_{n > N} x_n^2 \le \frac1N \sum_{n > N} n x_n^2 \le \frac1N$ olur. Bu yüzden $E$ sınırlıdır ve kuyrukları düzgün olarak küçüktür, 1. madde gereğince göreli kompakttır. $x^{(j)} \in E$ için $\ell^2$ içinde $x^{(j)} \to x$ ise her terim yakınsar, bu yüzden her $N$ için $\sum_{n \le N} n x_n^2 \le 1$ olur ve $x \in E$. Yani $E$ kapalıdır ve kompakttır.
:::

::: solution exr:asc-no-inverse
1. İntegrali $y = x$ noktasında bölün:
$$ u(x) = (1 - x) \int_0^x y f(y) \, dy + x \int_x^1 (1 - y) f(y) \, dy . $$
Çarpım kuralı ve analizin temel teoremi $u'(x) = -\int_0^x y f(y) \, dy + \int_x^1 (1 - y) f(y) \, dy$ verir, çünkü $f(x)$ içeren terimler birbirini götürür. Sonra $u''(x) = -x f(x) - (1 - x) f(x) = -f(x)$ olur. Ayrıca $u(0) = u(1) = 0$. $Tf = 0$ ise $f = -(Tf)'' = 0$ olur, yani $T$ birebirdir.
2. $v = \sin(n\pi x)/(n\pi)^2$ fonksiyonu $-v'' = f_n$ ve $v(0) = v(1) = 0$ sağlar. $w = Tf_n - v$ farkı için $w'' = 0$ ve $w(0) = w(1) = 0$ olur, yani $w = 0$. Dolayısıyla $T f_n = f_n/(n\pi)^2$.
3. $g_n = g + f_n/(n\pi)^2 = T(f + f_n)$ olsun. O zaman $\lVert g_n - g \rVert_\infty = 1/(n\pi)^2 \to 0$ olur, ama $T h = g_n$ ve $T h = g$ denklemlerinin $f + f_n$ ve $f$ çözümlerinin uzaklığı $\lVert f_n \rVert_\infty = 1$'dir. Bu yüzden $T$'nin görüntü kümesi üzerindeki $Tf \mapsto f$ ters dönüşümü hiçbir $g$ noktasında sürekli değildir ve sınırlı değildir.
:::

::: solution exr:asc-peano-rn
1. $\mathbb{R}^n$ üzerinde Öklid normu $|\cdot|$ kullanın. @lem:asc-euler-polygons içindeki tümevarım aynen işler: $|y_i - y_0| \le M(t_i - a) \le Mh \le r$ ise $(t_i, y_i) \in R$ olur, dolayısıyla $|f(t_i, y_i)| \le M$ ve $|y_{i+1} - y_0| \le M(t_{i+1} - a)$. Çokgenlerin değerleri yuvarın içindedir ve $|\varphi_m(t) - \varphi_m(s)| \le M |t - s|$ sağlarlar.
2. Çokgenler, $C([a, a + h], \mathbb{R}^n)$ içinde ortak bir Lipschitz sabiti olan sınırlı bir küme oluşturur. Değerleri $\mathbb{R}^n$ içinde olan dönüşümler için @thm:asc-arzela-ascoli gereğince bir alt dizi bir $\varphi$ fonksiyonuna düzgün yakınsar. Sonra @thm:asc-peano ispatı her koordinata uygulanır. Basamak fonksiyonları $g_m$, $f$'nin kompakt $R$ kümesi üzerinde düzgün sürekli olması sayesinde $f(s, \varphi(s))$ fonksiyonuna düzgün yakınsar ve $\varphi$ integral denklemini çözer. Her koordinata uygulanan @lem:ode-integral-equation gereğince $\varphi$ problemi çözer.
3. $[a, b] \times \mathbb{R}^n$ üzerinde $|f| \le M$ olsun ve $\alpha = b - a$, $r = M(b - a)$ alın, $M = 0$ ise $r = 1$ alın. O zaman $M > 0$ için $h = \min(\alpha, r/M) = b - a$, $M = 0$ için $h = \alpha = b - a$ olur ve 2. madde $[a, b]$ aralığının tamamında bir çözüm verir.
:::

::: solution exr:asc-compact-range
1. $(f_n)$, $C(X, Y)$ içinde bir Cauchy dizisi olsun. Her $x$ için $(f_n(x))$ dizisi $Y$ içinde bir Cauchy dizisidir ve @prop:cpt-sequential-complete gereğince $Y$ tamdır. $f(x)$ onun limiti olsun. $n, k \ge N$ için $d(f_n, f_k) < \varepsilon$ ise $k \to \infty$ iken bütün $x$ için $d_Y(f_n(x), f(x)) \le \varepsilon$ elde edilir. Yani $f_n$ dizisi $f$'ye düzgün yakınsar ve @thm:nsp-uniform-limit gereğince $f$ süreklidir.
2. $\overline{A}$ kompakt olsun. $\varepsilon > 0$ alın ve $A$'nın sonlu bir $\varepsilon/3$-ağını $g_1, \dots, g_q$ seçin. Her $g_j$ düzgün süreklidir, bu yüzden $d(x, x') < \delta$ iken bütün $j$ için $d_Y(g_j(x), g_j(x')) < \varepsilon/3$ olacak şekilde ortak bir $\delta$ vardır. $f \in A$ için $d(f, g_j) < \varepsilon/3$ olacak şekilde $j$ seçin. Üç adım $d_Y(f(x), f(x')) < \varepsilon$ verir. Yani $A$ eş süreklidir. Tersine, $A$ eş sürekli olsun ve $(f_n)$, $A$ içinde bir dizi olsun. @prop:cpt-separable gereğince $X$ uzayının sayılabilir yoğun bir $D$ kümesi vardır. $Y$ içindeki her dizinin yakınsak bir alt dizisi vardır, bu yüzden @prop:asc-diagonal içindeki köşegen yöntemi, $D$'nin her noktasında yakınsayan bir alt dizi verir. @lem:asc-dense-convergence ispatı, $|\cdot|$ yerine $d_Y$ ile, bu alt dizinin $C(X, Y)$ içinde bir Cauchy dizisi olduğunu gösterir. 1. madde gereğince yakınsar, bu yüzden @prop:asc-relatively-compact gereğince $A$ göreli kompakttır.
3. Burada $X = Y = [0, 1]$ olur ve kümenin Lipschitz sabiti $1$'dir, bu yüzden küme eş süreklidir ve 2. madde gereğince göreli kompakttır. Lipschitz sınırı her noktada limite geçtiği için küme kapalıdır. Yani küme kompakttır ve üzerindeki sürekli bir fonksiyon @thm:mcont-extreme-value gereğince en büyük değerini alır.
:::
