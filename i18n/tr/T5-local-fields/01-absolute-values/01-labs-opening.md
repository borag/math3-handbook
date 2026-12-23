---
title: "Bir fonksiyon, dört mertebe"
source: content/T5-local-fields/01-absolute-values/01-labs-opening.md
source_hash: "a77aa516"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir noktadaki mertebe

$f \neq 0$, $\mathbb{C}$ üzerinde bir rasyonel fonksiyon ve $a \in \mathbb{C}$ olsun. Paydan ve paydadan bütün $t - a$ çarpanlarını dışarı alıyoruz:
$$ f = (t - a)^n \cdot \frac gh , \qquad g(a) \neq 0, \quad h(a) \neq 0 . $$ {#eq:labs-order-at-point}
$n \in \mathbb{Z}$ üssü, $f$'nin $a$'daki *mertebesidir* ve $\operatorname{ord}_a(f)$ ile yazılır. Bir sıfırda pozitif, bir kutupta negatif, öteki bütün noktalarda $0$'dır. Sonsuzda $t = \frac 1u$ koyuyor ve $u = 0$'daki mertebeyi alıyoruz.

::: example ex:labs-four-orders ($\frac{t^2 - 1}{t^3}$'ün mertebeleri)
$f = \frac{t^2 - 1}{t^3} = \frac{(t - 1)(t + 1)}{t^3}$ olsun. Demek ki $\operatorname{ord}_1(f) = \operatorname{ord}_{-1}(f) = 1$ ve $\operatorname{ord}_0(f) = -3$'tür. Sonsuzda $f = (\frac{1}{u^2} - 1)u^3 = u(1 - u^2)$'dir, dolayısıyla $\operatorname{ord}_\infty(f) = 1$ olur. Bütün mertebelerin toplamı $1 + 1 - 3 + 1 = 0$'dır.
:::

$g$ ve $h$ polinomlarıyla $f = \frac gh$ ise $t = \frac 1u$ yerine koyması $\operatorname{ord}_\infty(f) = \deg h - \deg g$ verir. Sonlu noktalardaki mertebelerin toplamı $\deg g - \deg h$'dir, çünkü $\mathbb{C}$ üzerinde derecesi $n$ olan bir polinomun, katlılıklarıyla sayıldığında, $n$ sıfırı vardır. Demek ki toplam her $f \neq 0$ için $0$'dır.

## Bir sayı için aynı liste

Bir $x \neq 0$ rasyonel sayısı için noktaların rolünü asallar üstlenir. $p$'ye bölünmeyen $a$ ve $b$ tam sayılarıyla $x = p^n\frac ab$ yazıyoruz; $n = v_p(x)$, $x$'in $p$'deki mertebesidir. $\frac{50}{3}$ sayısının mertebesi $2$'de $1$, $5$'te $2$ ve $3$'te $-1$'dir.

Bir sayının mertebelerinin toplamı $0$ olmayabilir, çünkü $5$ çarpanı bir sayıyı $2$ çarpanından daha çok büyütür. $\log p$ ağırlığıyla alışılmış büyüklüğü verirler:
$$ \sum_p v_p(x) \log p = \log \lvert x \rvert_\infty . $$
$\lvert x \rvert_p = p^{-v_p(x)}$ ile bu, $\lvert x \rvert_\infty \prod_p \lvert x \rvert_p = 1$ çarpım formülüdür. Fonksiyonlar için de aynısını yapabiliriz. Bir $c > 1$ sayısını sabit tutuyor ve $\lvert f \rvert_a = c^{-\operatorname{ord}_a(f)}$ koyuyoruz. O zaman sonsuzla birlikte bütün noktalar üzerinden çarpım $1$'dir.

| | sayılar | fonksiyonlar |
| --- | --- | --- |
| cisim | $\mathbb{Q}$ | $\mathbb{C}(t)$ |
| halka | $\mathbb{Z}$ | $\mathbb{C}[t]$ |
| halkadaki yer | $p$ asalı | $a$ noktası, yani $t - a$ asalı |
| bu yerdeki büyüklük | $\lvert x \rvert_p = p^{-v_p(x)}$ | $\lvert f \rvert_a = c^{-\operatorname{ord}_a(f)}$ |
| halkanın dışındaki yer | $\lvert x \rvert_\infty$ | $\lvert f \rvert_\infty = c^{\deg g - \deg h}$ |
| bağıntı | çarpım $1$'dir | çarpım $1$'dir |

Tablo bir farkı gizler. $t \mapsto \frac 1t$ yerine koyması, $\mathbb{C}(t)$'nin, $0$ ile $\infty$ yerlerinin yerini değiştiren bir otomorfizmasıdır; dolayısıyla sonsuz, öteki her nokta gibi bir noktadır. $\mathbb{Q}$ için böyle bir yer değiştirme olanaklı değildir, çünkü $\infty$ yeri Arşimetçidir, asallar ise değildir.

## Dört soru

Liste dört soru doğurur.

1. $\mathbb{Q}$ olmayan bir cismin yeri nedir? @sec:labs-definition kısmından @sec:labs-valuation kısmına kadar olan kısımlara bakın.
2. Çarpım formülü bütün yerleri birbirine bağlar. Bunlardan sonlu sayıda olanlar arasında da bir bağıntı var mıdır? @sec:labs-approximation hiçbir bağıntı olmadığını gösterir.
3. $k(t)$'nin hangi yerleri vardır, örneğin $t^2 + t + 1$'in sıfırının olmadığı $\mathbb{F}_2$ üzerinde? @sec:labs-rational-functions kısmına, $k$'nin kendisinin bir yeri olduğu durum için ise @sec:labs-gauss-norm kısmına bakın.
4. “Arşimetçi” sözcüğü neden yalnızca alışılmış mutlak değer için ortaya çıkar? @sec:labs-archimedean kısmına bakın.

::: check chk:labs-opening
1. $\frac{t}{t^2 + 1}$'in $\mathbb{C}$ üzerindeki bütün mertebelerini bulun ve toplamı kontrol edin.
2. $\mathbb{R}$ üzerinde $\frac{1}{t^2 + 1}$ fonksiyonunun bir gerçek noktada kutbu yoktur. Gerçek noktalardaki ve sonsuzdaki mertebelerinin toplamı nedir? Hangi yer eksiktir ve ağırlığı nedir?
3. $v_2(x) = 3$, $v_3(x) = -1$ ve öteki bütün asallar için $v_p(x) = 0$ olan bir rasyonel sayı bulun. Böyle kaç sayı vardır?
:::
