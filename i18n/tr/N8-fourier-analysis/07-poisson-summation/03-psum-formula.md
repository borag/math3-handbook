---
title: "Poisson toplama formülü"
source: content/N8-fourier-analysis/07-poisson-summation/03-psum-formula.md
source_hash: "e575987a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f_{\mathrm{per}}$ periyodikleştirmesinin katsayıları $\hat f(k)$'dir. Fourier serisi ona her noktada yakınsarsa ikisini de $x = 0$'da hesaplayabiliriz.

::: theorem thm:psum-poisson (Poisson toplama formülü)
$f$, $\mathbb{R}$ üzerinde sürekli olsun ve $C, \delta > 0$ sayıları bütün gerçek $x$ ve $\xi$ için şunu sağlasın:
$$ |f(x)| \le \frac{C}{(1 + |x|)^{1 + \delta}} \quad \text{ve} \quad |\hat f(\xi)| \le \frac{C}{(1 + |\xi|)^{1 + \delta}} . $$ {#eq:psum-decay}
O zaman her $x \in \mathbb{R}$ için
$$ \sum_{n \in \mathbb{Z}} f(x + n) = \sum_{k \in \mathbb{Z}} \hat f(k) \, e^{2\pi i k x} , $$ {#eq:psum-poisson}
olur ve iki seri de mutlak yakınsar. Özel olarak şu geçerlidir:
$$ \sum_{n \in \mathbb{Z}} f(n) = \sum_{k \in \mathbb{Z}} \hat f(k) . $$ {#eq:psum-poisson-zero}
Bu, her $f \in \mathcal{S}(\mathbb{R})$ için geçerlidir.
:::

::: proof
Birinci sınır $f$'yi integrallenebilir yapar. @prop:psum-periodization-coefficients gereğince @eq:psum-poisson eşitliğinin sol tarafı, katsayıları $\hat f(k)$ olan sürekli bir $f_{\mathrm{per}}$ fonksiyonuna mutlak yakınsar. İkinci sınır gereğince $\sum_k |\hat f(k)| < \infty$'dur. Demek ki @thm:fser-absolute-convergence sürekli $f_{\mathrm{per}}$ fonksiyonuna uygulanır: Fourier serisi ona düzgün yakınsar. Bu, @eq:psum-poisson eşitliğidir ve $x = 0$, @eq:psum-poisson-zero eşitliğini verir.

$f \in \mathcal{S}(\mathbb{R})$ ise @thm:ftr-schwartz-invariant gereğince $\hat f \in \mathcal{S}(\mathbb{R})$'dir ve iki fonksiyon da $\delta = 1$ ile @eq:psum-decay koşulunu sağlar.
:::

::: lean thm:psum-poisson
:::

@eq:psum-poisson özdeşliğine **Poisson toplama formülü** (Poisson summation formula) denir. Gauss fonksiyonu durumu, N5'in teta fonksiyonu için ifade ettiği olgudur ve Kısım 7.4 ona geri döner.

::: proposition prop:psum-coth (Kısım 3.4'ten bir toplam) {lean="none: Mathlib has the series of the cotangent but not this sum in terms of coth"}
$$ \sum_{n \in \mathbb{Z}} \frac{1}{1 + n^2} = \pi \coth \pi = 3.1533481\ldots $$ {#eq:psum-coth}
Demek ki @thm:ltwo-sobolev-embedding teoremindeki $C_1$ sabiti $s = 1$ için $(\pi \coth \pi)^{1/2} = 1.7757669\ldots$'dur.
:::

::: proof
$f(x) = \frac{1}{1 + x^2}$ fonksiyonu süreklidir, $f(x) \le \frac{2}{(1 + |x|)^2}$'dir ve @ex:ftr-four gereğince $\hat f(\xi) = \pi e^{-2\pi|\xi|}$'dir. Demek ki @eq:psum-poisson-zero uygulanır; $\sum_k \pi e^{-2\pi|k|}$ geometrik serisinin toplamı da Kısım 7.1'de bulundu. Kısım 3.4'te $C_1^2 = \sum_n \frac{1}{1 + n^2}$'dir.
:::

## Formülün geçerli olmadığı bir fonksiyon

@eq:psum-decay azalması olmadan formül, $f$ sürekli ve integrallenebilir olduğunda ve iki seri de mutlak yakınsadığında bile geçersiz olabilir.

::: example ex:psum-failure (İki toplam da yakınsar ve farklıdır)
$j \in \mathbb{Z}$ için, $0$'dan $1$'e doğru artan $x_j \in (0, 1)$ noktaları seçin: $j \le 0$ için $x_j = 2^{j-1}$ ve $j \ge 0$ için $x_j = 1 - 2^{-j-1}$ olsun. $T_j$, $[0, 1]$ üzerinde $T_j(x_j) = 1$ olan, $(x_{j-1}, x_{j+1})$ dışında $0$ olan ve komşu noktalar arasında doğrusal olan çadır fonksiyonu olsun. $(0, 1)$ üzerinde çadırların toplamı $1$'dir. $j$-inci çadırı $[j, j + 1]$ aralığına koyun: $j \le x \le j + 1$ için $f(x) = T_j(x - j)$ olsun. Her $T_j$, $0$'ın ve $1$'in yakınında $0$'dır, dolayısıyla $f$, $\mathbb{R}$ üzerinde süreklidir ve her $n$ tam sayısı için $f(n) = 0$'dır. Ayrıca $f \ge 0$ ve $\int f = \sum_j \int_0^1 T_j = 1$'dir. $0 < x < 1$ için $f_{\mathrm{per}}(x) = \sum_j T_j(x) = 1$ olur. @prop:psum-periodization-coefficients gereğince $\hat f(0) = 1$ ve $k \ne 0$ için $\hat f(k) = 0$'dır. Demek ki $\sum_n f(n) = 0$ ve $\sum_k \hat f(k) = 1$'dir. $f$'nin tümseklerinin yüksekliği, ne kadar uzakta olurlarsa olsunlar, $1$'dir, dolayısıyla @eq:psum-decay içindeki birinci sınır sağlanmaz.
:::

@exr:psum-poisson-variation, $\hat f$ üzerindeki sınır yerine $f'$ üzerine bir varsayımla, başka bir yeter koşul verir.

## Yamuk kuralı

$f$, @eq:psum-decay koşulunu sağlasın ve $h > 0$ olsun. $g(x) = h f(hx)$ fonksiyonu da böyle sınırları sağlar ve @prop:ftr-rules gereğince $\hat g(\xi) = \hat f(\xi/h)$'dir. Demek ki şu geçerlidir:
$$ h \sum_{n \in \mathbb{Z}} f(nh) = \sum_{k \in \mathbb{Z}} \hat f\Big( \frac kh \Big) = \int_{-\infty}^{\infty} f(x) \, dx + \sum_{k \ne 0} \hat f\Big( \frac kh \Big) . $$ {#eq:psum-trapezoid}
Sol taraf, bütün doğru üzerinde adımı $h$ olan yamuk toplamıdır. Hatası, $\hat f$'nin $\pm\frac1h, \pm\frac2h, \dots$ noktalarındaki değerlerinin toplamıdır ve $\hat f$ hızla azaldığında küçüktür. $f(x) = e^{-\pi x^2}$ için hata $2 e^{-\pi/h^2} + 2 e^{-4\pi/h^2} + \cdots$'tır: $h = \frac12$ için $7.0 \cdot 10^{-6}$, $h = \frac14$ için $3 \cdot 10^{-22}$'dir. Bu, Kısım 5.4 ve 5.7'nin gözlediği doğruluktur. $\xi$'deki dönüşüm için @eq:psum-trapezoid eşitliğini, hata terimleri $\hat f(\xi + \frac kh)$ olan $f(x) e^{-2\pi i x\xi}$'ye uygulayın.

$f(x) = e^{-|x|}$ için hata $\sum_{k \ne 0} \frac{2h^2}{h^2 + 4\pi^2 k^2}$'dir ve @exr:ftr-trapezoid alıştırmasındaki gibi $\frac{4h^2}{4\pi^2} \cdot \frac{\pi^2}{6} = \frac{h^2}{6}$'ya yakındır. $0$'daki köşe, $\hat f$'nin yalnızca $\xi^{-2}$ gibi azalmasına yol açar.

## $\mathbb{R}^n$'de kafesler

Tersinir bir gerçek $n \times n$ matrisi $A$ için, $A$'nın sütunlarının tam sayı katsayılı bileşimlerinin $L = A\mathbb{Z}^n$ kümesi, $\mathbb{R}^n$'de bir [[period-lattice|kafestir]]. $A[0, 1)^n$ hücresinin hacmi $\operatorname{vol}(L) = |\det A|$'dır. $A\mathbb{Z}^n = B\mathbb{Z}^n$ ise $A^{-1}B$'nin ve tersi olan $B^{-1}A$'nın elemanları tam sayıdır. Determinantları, çarpımları $1$ olan tam sayılardır, dolayısıyla $|\det A| = |\det B|$'dir ve $\operatorname{vol}(L)$ yalnızca $L$'ye bağlıdır.

::: definition def:psum-lattice-dual (Dual kafes)
$L$, $\mathbb{R}^n$'de bir kafes olsun. Şu kümeye $L$ için **dual kafes** (dual lattice) denir:
$$ L^* = \{ w \in \mathbb{R}^n : w \cdot v \in \mathbb{Z} \text{ şu vektörlerin her biri için: } v \in L \} . $$ {#eq:psum-lattice-dual}
:::

::: lean def:psum-lattice-dual
:::

$L = A\mathbb{Z}^n$ için $w$ üzerindeki koşul, her $m \in \mathbb{Z}^n$ için $w \cdot Am = (A^{\mathsf T} w) \cdot m \in \mathbb{Z}$ olmasıdır. Bu, $A^{\mathsf T} w \in \mathbb{Z}^n$ demektir. Demek ki şu geçerlidir:
$$ L^* = A^{-\mathsf T} \mathbb{Z}^n, \qquad \operatorname{vol}(L^*) = \frac{1}{\operatorname{vol}(L)}, \qquad (L^*)^* = L . $$ {#eq:psum-dual-matrix}
$w \in L^*$ vektörleri, $e^{2\pi i w \cdot x}$ dalgasının $L$'deki her ötelemeyle değişmeden kaldığı frekanslardır.

::: example ex:psum-hexagonal (Altıgen kafes)
$L$'yi $(1, 0)$ ve $(\frac12, \frac{\sqrt3}{2})$ gersin, dolayısıyla $\operatorname{vol}(L) = \frac{\sqrt3}{2} = 0.8660$'tır. $A^{-\mathsf T}$'nin sütunları $(1, -\frac{1}{\sqrt3})$ ve $(0, \frac{2}{\sqrt3})$'tür. İkisinin de uzunluğu $\frac{2}{\sqrt3} = 1.1547$, aralarındaki açı $120^\circ$'dir. Demek ki $L^*$ yine altıgendir; $\frac{2}{\sqrt3}$ katına büyütülmüş ve $30^\circ$ döndürülmüştür. @fig:psum-lattice ikisini de çizer.
:::

::: figure fig:psum-lattice {fig=n8-psum-lattice width=0.9}
(a) $L$ altıgen kafesi ve alanı $0.8660$ olan bir hücresi. (b) $L^*$ dual kafesi ve alanı $1.1547$ olan bir hücresi. $L^*$'ın en kısa vektörleri $L$'nin sıralarına diktir ve $1.1547$ olan uzunlukları, sıralar arasındaki $0.8660$ uzaklığının çarpmaya göre tersidir.
:::

::: theorem thm:psum-lattice (Bir kafes için Poisson toplama formülü) {lean="none: Mathlib has Poisson summation on the line only, not for a lattice in Rn"}
$L$, $\mathbb{R}^n$'de bir kafes olsun. $f$, $\mathbb{R}^n$ üzerinde sürekli olsun ve bazı $C, \delta > 0$ sayıları için $|f(x)| \le C (1 + |x|)^{-n-\delta}$ ve $|\hat f(\xi)| \le C (1 + |\xi|)^{-n-\delta}$ olsun. O zaman her $x \in \mathbb{R}^n$ için
$$ \sum_{v \in L} f(x + v) = \frac{1}{\operatorname{vol}(L)} \sum_{w \in L^*} \hat f(w) \, e^{2\pi i w \cdot x} , $$ {#eq:psum-lattice}
olur ve iki seri de mutlak yakınsar. Bu, her $f \in \mathcal{S}(\mathbb{R}^n)$ için geçerlidir.
:::

::: proof
Önce $L = \mathbb{Z}^n$ olsun. $\max_j |m_j| = r$ olan $m \in \mathbb{Z}^n$'lerin sayısı en çok $r^{n-1}$'in bir sabit katıdır, dolayısıyla $\sum_m (1 + |m|)^{-n-\delta} < \infty$ olur. @prop:psum-periodization-coefficients önermesindeki gibi, $F(x) = \sum_{m \in \mathbb{Z}^n} f(x + m)$, $[0, 1]^n$ üzerinde, her değişkende $1$ periyotlu sürekli bir fonksiyona düzgün yakınsar ve $k \in \mathbb{Z}^n$ için katsayıları $\int_{[0, 1]^n} F(x) e^{-2\pi i k \cdot x} \, dx = \hat f(k)$'dir. $G(x) = \sum_k \hat f(k) e^{2\pi i k \cdot x}$ serisi de $\hat f$ üzerindeki sınır gereğince düzgün yakınsar. Terim terim integral almak $G$'nin katsayılarının da aynı olduğunu gösterir. Demek ki $D = F - G$ sürekli ve periyodiktir ve bütün katsayıları $0$'dır. $D = 0$ olduğunu $n$ üzerinden tümevarımla gösteririz. $n = 1$ için bu, @thm:fser-uniqueness teoremidir. $n > 1$ için $x = (x_1, x')$ yazın ve $k' \in \mathbb{Z}^{n-1}$'i sabitleyin. $x_1 \mapsto \int_{[0, 1]^{n-1}} D(x_1, x') e^{-2\pi i k' \cdot x'} \, dx'$ fonksiyonu sürekli ve periyodiktir ve Fubini teoremi gereğince katsayıları $D$'nin katsayılarıdır, dolayısıyla $0$'dır. $n = 1$ durumu gereğince her $x_1$ için $0$'dır. Demek ki sabit her $x_1$ için $D(x_1, \cdot)$'nin bütün katsayıları $0$'dır ve tümevarım varsayımı gereğince $D(x_1, \cdot) = 0$ olur.

Şimdi $L = A\mathbb{Z}^n$ ve $g(y) = f(Ay)$ olsun. @prop:ftr-rules gereğince $\hat g(\eta) = |\det A|^{-1} \hat f(A^{-\mathsf T} \eta)$'dır. $|y| \le \lVert A^{-1} \rVert \, |Ay|$ olduğundan ve aynısı $A^{-\mathsf T}$ için de geçerli olduğundan $g$ ve $\hat g$ fonksiyonları aynı biçimde sınırlar sağlar. $y = A^{-1}x$'te birinci durum şunu verir:
$$ \sum_{m \in \mathbb{Z}^n} f(x + Am) = \frac{1}{|\det A|} \sum_{k \in \mathbb{Z}^n} \hat f(A^{-\mathsf T} k) \, e^{2\pi i k \cdot A^{-1} x} . $$
Burada $k \cdot A^{-1}x = (A^{-\mathsf T} k) \cdot x$'tir ve $w = A^{-\mathsf T} k$ bütün $L^*$'ı dolaşır.
:::

Sağdaki $w = 0$ terimi, $\int f$'nin bir hücrenin hacmine bölümüdür.

::: check chk:psum-formula
1. $f(x) = e^{-\pi x^2}$ ve $L = 2\mathbb{Z}$ olsun. @eq:psum-lattice eşitliğinin iki tarafını $x = 0$'da yazın ve beş ondalık basamağa kadar hesaplayın.
2. @eq:psum-poisson eşitliğinde $x = \frac12$ alın. $\sum_k (-1)^k \hat f(k)$, $f$'nin hangi toplamını verir?
3. @ex:psum-failure örneğinde $\sum_k \hat f(k) e^{2\pi i k x}$ serisi her $x$ için yakınsar. @eq:psum-poisson hangi $x$'ler için geçerlidir?
:::
