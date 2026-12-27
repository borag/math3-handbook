---
title: "Alıştırmalar"
source: content/T5-local-fields/05-extensions/exercises.md
source_hash: "f53ee5d4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lext-root-minus-three {level=1}
$\mathbb{Q}_2(\sqrt{-3})$'te ve $\mathbb{Q}_3(\sqrt{-3})$'te $\lvert 1 + \sqrt{-3} \rvert$'ü hesaplayın. Sonra iki cisimde de $\lvert \sqrt{-3} \rvert$'ü hesaplayın.
:::

::: exercise exr:lext-quartic-polygon {level=1}
$x^4 + 3x^2 + 27$'nin $\mathbb{Q}_3$ üzerindeki Newton çokgenini çizin. Dört kökün değerlemelerini ve her indirgenemez çarpan için $e$ ve $f$'yi bulun.
:::

::: exercise exr:lext-two-quadratic {level=1}
$\mathbb{Q}_5(\sqrt2)$ için ve $\mathbb{Q}_5(\sqrt5)$ için $e$'yi, $f$'yi, bir yerel üreteci ve değerleme halkasının $\mathbb{Z}_5$ üzerindeki bir tabanını bulun.
:::

::: exercise exr:lext-quintic-valuations {level=1}
$x^5 + 10x^2 + 25$'in $\mathbb{Q}_5$ üzerindeki ve $\mathbb{Q}_2$ üzerindeki köklerinin değerlemelerini bulun. $\mathbb{Q}_5$ üzerindeki indirgenemez çarpanların dereceleri nelerdir?
:::

::: exercise exr:lext-dumas {level=2 source=dumas1906}
$K$, tam olan ya da olmayan, ayrık bir değerlemesi olan bir cisim olsun. $g(x) = a_nx^n + \dots + a_0 \in K[x]$'in Newton çokgeninin yalnızca bir kenarı olsun ve $v(a_0) - v(a_n)$, $n$ ile aralarında asal olsun.

1. $g(x)$'in $K$ üzerinde indirgenemez olduğunu gösterin.
2. Eisenstein ölçütünü çıkarın.
3. $x^3 + 4x + 4$'ün $\mathbb{Q}$ üzerinde indirgenemez olduğunu gösterin. $p = 2$ ile Eisenstein ölçütü ona uygulanır mı?
:::

::: exercise exr:lext-exponential {level=2}
$g_n(x) = 1 + x + \frac{x^2}{2!} + \dots + \frac{x^n}{n!}$ olsun.

1. $g_6(x)$'in $\mathbb{Q}_2$ üzerindeki Newton çokgenini çizin ve köklerin değerlemelerini bulun.
2. $p$, $n$'yi bölen bir asal olsun. $g_n(x)$'in $\bar{\mathbb{Q}}_p$'deki her kökünün değerlemesinin, $0 < m < \frac1{p - 1}$ olan bir $m$ olduğunu gösterin. $k \geq 1$ için $v_p(k!) < \frac k{p - 1}$ olduğunu kullanın.
3. $n \geq 2$ için $g_n(x)$'in hiçbir rasyonel kökü olmadığı sonucuna varın.
:::

::: exercise exr:lext-not-equivalent {level=2}
$x^2 - 2$ polinomunun $c \equiv 3 \pmod 7$ olan bir $c \in \mathbb{Z}_7$ kökü vardır. $\lvert y \rvert_1$ ve $\lvert y \rvert_2$, $\mathbb{Q}(\sqrt2)$ üzerinde, $7$-adik mutlak değerden $\sqrt2 \mapsto c$ ve $\sqrt2 \mapsto -c$ ile gelen mutlak değerler olsun. Bunların, $\mathbb{Q}$-vektör uzayı olan $\mathbb{Q}(\sqrt2)$ üzerinde, denk olmayan normlar olduğunu gösterin. Tek bir elemanın kuvvetlerini kullanın.
:::

::: exercise exr:lext-gaussian-tensor {level=2}
$p = 2, 3, 5$ için $\mathbb{Q}(i) \otimes_{\mathbb{Q}} \mathbb{Q}_p$'yi, $e$ ve $f$ ile birlikte, cisimlerin bir çarpımı olarak betimleyin. $p = 5$ için, tensör çarpımının $(1, 0) \in \mathbb{Q}_5 \times \mathbb{Q}_5$'e karşılık gelen elemanını bulun.
:::

::: exercise exr:lext-krasner-root-two {level=2}
1. Krasner lemması hangi $r$ gerçek sayıları için, $\lvert b - \sqrt2 \rvert < r$ olan her $b \in \bar{\mathbb{Q}}_2$ için $\sqrt2 \in \mathbb{Q}_2(b)$ olduğunu söyler?
2. $\bar{\mathbb{Q}}_2$'de $\lvert \sqrt{10} - \sqrt2 \rvert$'yi hesaplayın ve 1. maddedeki en büyük $r$'nin yerine daha büyüğünün konulamayacağını gösterin.
:::

::: exercise exr:lext-trace-onto {level=2}
$K$ ayrık bir değerlemeyle tam olsun ve $L/K$, $e = 1$ olan ve $\ell/k$ kalan sınıfı cismi genişlemesi ayrılabilir olan sonlu bir genişleme olsun. İz dönüşümünün $\mathcal{O}_L$'yi $\mathcal{O}_K$ üzerine örten olarak gönderdiğini gösterin. $\mathbb{Q}_2(\sqrt2)$ ile bunun genel olarak geçersiz olduğunu gösterin.
:::

::: exercise exr:lext-one-side {level=3}
$K$ ayrık bir $v = v_K$ değerlemesiyle tam olsun ve $g \in K[x]$, $\gcd(h, n) = 1$ olmak üzere çokgeninin $(0, h)$'den $(n, 0)$'a giden yalnız bir kenarı olan $n$ dereceli monik bir polinom olsun. $\alpha$, $g(x)$'in bir kökü olsun.

1. $K(\alpha)/K$ için $e = n$ ve $f = 1$ olduğunu ve $sh + tn = 1$ ise $\alpha^s\pi^t$'nin bir yerel üreteç olduğunu gösterin.
2. Tersine, $L/K$, $e = n$ olan $n$ dereceli bir genişleme olsun ve $\alpha \in L$ için $v_L(\alpha)$, $n$ ile aralarında asal olsun. $L = K(\alpha)$ olduğunu ve $\alpha$'nın minimal polinomunun yukarıdaki gibi bir çokgeni olduğunu gösterin.
3. $\mathbb{Q}_3(\sqrt[5]{27})$'nin bir yerel üretecini ve onun minimal polinomunu bulun.
:::

::: exercise exr:lext-finitely-between {level=3}
1. $\mathbb{Q}_p$'nin sonlu bir genişlemesinin, $\mathbb{Q}_p$'yi içeren yalnızca sonlu sayıda alt cismi olduğunu gösterin.
2. $\sigma^p = s$ ve $\tau^p = t$ ile $K = \mathbb{F}_p(s)((t))$ ve $L = K(\sigma, \tau)$ olsun. $L/K$'nin $e$'sini, $f$'sini ve derecesini bulun.
3. $c \in K$ için $K(\sigma + c\tau)$ cisimlerinin hepsinin birbirinden farklı olduğunu gösterin. Demek ki $K$ ayrık bir değerlemeyle tamdır ve $L/K$'nin sonsuz sayıda ara cismi vardır.
:::

::: exercise exr:lext-fourth-root {level=3}
$\alpha^4 = 2$ ile $L = \mathbb{Q}(\alpha)$ olsun.

1. $L$'nin $2$, $5$ ve $7$'nin üstündeki yerlerdeki tamlamalarını, $e$ ve $f$ ile birlikte bulun.
2. $2$'nin üstündeki ve $7$'nin üstündeki bütün $w$ yerleri için $\lvert 2 - \alpha \rvert_w$'yi hesaplayın ve @cor:lext-local-norm sonucunun 2. maddesini test edin.
:::

::: exercise exr:lext-cp-invariants {level=3}
1. $\mathbb{C}_p$'nin değer grubunun $p^{\mathbb{Q}}$ ve kalan sınıfı cisminin $\bar{\mathbb{F}}_p$ olduğunu gösterin.
2. $\mathbb{C}_p$'nin $\mathbb{Q}$ üzerinde cebirsel olan elemanlarının $\mathbb{C}_p$'de yoğun olduğunu gösterin. Demek ki $\mathbb{C}_p$'nin sayılabilir yoğun bir alt kümesi vardır.
3. $\mathbb{C}_p$'de $r > 0$ olan hiçbir $\{x : \lvert x \rvert \leq r\}$ yuvarının kompakt olmadığını gösterin.
:::

::: exercise exr:lext-henselian-unique {level=3}
$K$, Arşimetçi olmayan bir mutlak değeri ve $\mathcal{O}$ değerleme halkası olan bir cisim olsun. $\mathcal{O}$'nun ancak ve ancak $K$'nin mutlak değerinin $K$'nin her sonlu genişlemesine yalnızca bir genişlemesi varsa bir Hensel halkası (@def:lhen-henselian) olduğunu gösterin.

1. Genişlemelerin biricik olduğunu varsayın. Monik indirgenemez bir $g \in \mathcal{O}[x]$ için $\bar g(x)$ indirgemesinin tek bir indirgenemez polinomun bir kuvveti olduğunu gösterin.
2. $v$, $K$'nin yeri olsun. Grubu $G$ olan sonlu bir $N/K$ Galois genişlemesinin $v$'nin üstünde en az iki yeri olduğunu varsayın. $w$ bu yerlerden biri ve $Z$, $D_w$'nin sabit bıraktığı cisim olsun. $\lvert b - 1 \rvert_w < 1$ ve $v$'nin üstündeki öteki bütün $w'$ yerleri için $\lvert b \rvert_{w'} < 1$ olan bir $b \in Z$ bulun. $b$'nin $K$ üzerindeki minimal polinomunun indirgemesi nedir?
:::

::: exercise exr:lext-not-spherical {level=4 source=robert2000}
Arşimetçi olmayan bir cisimde, $r_n > 0$ ile $D_n = \{x : \lvert x - a_n \rvert \leq r_n\}$ kapalı disklerinin her $D_1 \supseteq D_2 \supseteq \dots$ dizisinin ortak bir noktası varsa cisim *küresel tamdır*.

1. Ayrık bir değerlemesi olan tam bir cismin küresel tam olduğunu gösterin.
2. $\mathbb{C}_p$'nin küresel tam olmadığını gösterin. Sayılabilir yoğun bir $\{c_1, c_2, \dots\}$ alt kümesi kullanın ve $D_n$'yi $c_n \notin D_n$ olacak biçimde seçin.
:::

::: exercise exr:lext-compute-degrees {level=2 compute=true}
$1 \leq a, b \leq 10$ ile $g(x) = x^4 + ax + b$ polinomlarını alın. Çift katlı bir kökü olan $x^4 + 4x + 3 = (x + 1)^2(x^2 - 2x + 3)$'ü dışarıda bırakın, böylece $99$ tane kalır. $p = 2$ ve $p = 3$ için $\mathbb{Q}_p$ üzerindeki indirgenemez çarpanların $(e, f)$ ikililerini @alg:lext-places ile bulun. Her tür ne sıklıkla ortaya çıkar? Algoritma hangi polinomlar için karar vermez ve bunlara nasıl karar verebilirsiniz?
:::

::: exercise exr:lext-lean-spectral {level=2 lean=true}
Lean'de, Mathlib ile, `K` Arşimetçi olmayan normlu bir cisim ve `L` cebirsel bir genişleme olsun. `K` tam ise `spectralNorm K L` fonksiyonu, @thm:lext-extension teoremindeki mutlak değerdir. Bunun `K` üzerinde verilmiş değerleri aldığını ve `a ^ 2 = algebraMap K L c` olan bir `a : L` elemanının büyüklüğünün `‖c‖ ^ (1 / 2 : ℝ)` olduğunu ispatlayın.
:::

::: lean exr:lext-lean-spectral
:::

## Konuşalım

- $3 + \sqrt2$'nin neden $2$ asalı için tek bir büyüklüğü, $7$ asalı için iki büyüklüğü olduğunu bir arkadaşınıza açıklayın. $3$ asalı için ne olur?
- Krasner lemması $a$'ya uzaklığı, $a$'nın eşleniklerine uzaklığıyla karşılaştırır. $\mathbb{R}$ üzerinde $\mathbb{C}$ için resmi çizin. Alışılmış üçgen eşitsizliği için hangi çarpanı eklemelisiniz?
- $\mathbb{R}$ için, cebirsel kapalı bir cisim elde etmeye $-1$'in tek bir karekökü yeter. $\mathbb{Q}_p$ için ne ters gider ve neden iki sonsuz adıma gerek duyarız?
- Proje: katsayıları tam sayı olan $4$ dereceli bir polinom seçin ve bütün $p < 50$ için $\mathbb{Q}_p$ üzerindeki çarpanlarını bulun. Türleri bir araya getirin. Hangi Galois grubunu beklersiniz?
