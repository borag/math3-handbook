---
title: Ki-kare dağılımı
source: content/P2-statistics/02-sampling-laws/04-sdist-chi-squared.md
source_hash: "d0a44733"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, $\chi^2(k)$ ki-kare dağılımını $\operatorname{Gamma}(\frac{k}{2}, \frac12)$ gama dağılımı olarak tanımladı (@def:cl-chi-squared). Bu kısım, bunun $k$ tane standart normal değişkenin karelerinin toplamının dağılımı olduğunu ispatlar. Daha fazlasını da ispatlar: standart normal bir vektörün $r$ boyutlu bir alt uzaya izdüşümünün uzunluğunun karesi $\chi^2(r)$ dağılımına sahiptir.

## Kareler toplamları

$V \sim \chi^2(k)$ olsun. Yoğunluğu şudur:
$$ f_k(x) = \frac{1}{2^{k/2} \, \Gamma(k/2)} \, x^{k/2 - 1} e^{-x/2} , \qquad x > 0 . $$ {#eq:sdist-chi-squared-density}

::: proposition prop:sdist-chi-squared-mgf (Ki-kare dağılımının moment üreten fonksiyonu)
$V \sim \chi^2(k)$ olsun. O zaman $t < \frac12$ için $M_V(t) = (1 - 2t)^{-k/2}$ olur ve $\mathbb{E}[V] = k$, $\operatorname{Var}(V) = 2k$ bulunur.
:::

::: proof
$t < \frac12$ için $c = \frac12 - t > 0$ koyun. $a = \frac{k}{2}$ ile $\int_0^\infty x^{a - 1} e^{-cx} \, dx = \Gamma(a) \, c^{-a}$ gama integrali şunu verir:
$$ M_V(t) = \frac{1}{2^{k/2} \, \Gamma(k/2)} \int_0^\infty x^{k/2 - 1} e^{-(1/2 - t)x} \, dx = \frac{(1/2 - t)^{-k/2}}{2^{k/2}} = (1 - 2t)^{-k/2} . $$
0'daki türevler $M_V'(0) = k$ ve $M_V''(0) = k(k + 2)$ olur. Böylece $\mathbb{E}[V] = k$ ve $\operatorname{Var}(V) = k(k + 2) - k^2 = 2k$ bulunur. Bu sonuç, gama dağılımının ortalaması $\frac{a}{\lambda}$ ve varyansı $\frac{a}{\lambda^2}$ ile uyumludur (@thm:gamma-mean-variance); burada $a = \frac{k}{2}$ ve $\lambda = \frac12$ alınır.
:::

::: lean prop:sdist-chi-squared-mgf
:::

::: proposition prop:sdist-chi-squared-additive (Ki-kare değişkenlerinin toplamları)
1. $U \sim \chi^2(k)$ ve $V \sim \chi^2(m)$ bağımsızsa $U + V \sim \chi^2(k + m)$ olur.
2. $Z_1, \ldots, Z_k$ bağımsız ve standart normal ise $Z_1^2 + \cdots + Z_k^2 \sim \chi^2(k)$ olur.
:::

::: proof
Madde 1 için: bağımsız değişkenlerin toplamının moment üreten fonksiyonu, onların moment üreten fonksiyonlarının çarpımıdır (@thm:mgf-sum-independent). Bu yüzden $t < \frac12$ için $M_{U+V}(t) = (1 - 2t)^{-k/2}(1 - 2t)^{-m/2} = (1 - 2t)^{-(k+m)/2}$ olur. Bu, $\chi^2(k + m)$ dağılımının moment üreten fonksiyonudur ve teklik teoremi (@thm:mgf-uniqueness) dağılımı verir.

Madde 2 için önce $k = 1$ alın. $Z$ standart normal olsun; yoğunluğu $\varphi$, dağılım fonksiyonu $\Phi$ olsun. $x > 0$ için
$$ \mathbb{P}(Z^2 \le x) = \mathbb{P}(-\sqrt x \le Z \le \sqrt x) = 2\Phi(\sqrt x) - 1 . $$
Türev $2\varphi(\sqrt x) \cdot \frac{1}{2\sqrt x} = \frac{1}{\sqrt{2\pi}} x^{-1/2} e^{-x/2}$ olur. $\Gamma(\frac12) = \sqrt\pi$ olduğundan bu, @eq:sdist-chi-squared-density içindeki $f_1(x)$ yoğunluğudur; yani $Z^2 \sim \chi^2(1)$. $Z_1^2, \ldots, Z_k^2$ kareleri, bağımsız değişkenlerin fonksiyonları olarak bağımsızdır (@prop:jd-functions-independent). Madde 1 ve $k$ üzerinden tümevarım genel durumu verir.
:::

::: lean prop:sdist-chi-squared-additive
:::

Demek ki $\chi^2(k)$, $\mathbb{R}^k$ içindeki standart normal bir vektörün uzunluğunun karesinin, yani $\lVert \mathbf{Z} \rVert^2$'nin dağılımıdır. $k$ sayısı serbestlik derecesidir: toplamdaki bağımsız karelerin sayısı. @fig:sdist-chi-squared içindeki resim yoğunlukları gösterir. $k = 1$ için yoğunluk 0'da sonsuzdur, $k = 2$ için üstel yoğunluk $\frac12 e^{-x/2}$'dir, $k \ge 3$ için yoğunluk 0'dan başlayıp $x = k - 2$ noktasında tepe yapar.

::: figure fig:sdist-chi-squared {fig=p2-sdist-chi-squared width=1}
$k = 1, 2, 3, 5, 10$ için $\chi^2(k)$ yoğunlukları. $\chi^2(1)$ yoğunluğu 0'da sonsuza ıraksar ve $\chi^2(2)$ yoğunluğu $\frac12 e^{-x/2}$'dir. $k \ge 3$ için tepe $x = k - 2$ noktasındadır ve bir nokta ile işaretlenmiştir. Ortalama $k$, standart sapma $\sqrt{2k}$'dır; bu yüzden $k$ büyüdükçe dağılım sağa kayar ve genişler.
:::

::: example ex:sdist-darts (Merkezden ne kadar uzakta?)
Kenji bir hedefe dart oku atıyor. Bir okun düştüğü nokta $(X, Y)$'dir; $X$ ve $Y$ bağımsızdır ve $\mathcal{N}(0, \sigma^2)$ dağılımına sahiptir, $\sigma = 3$ cm'dir. Merkeze olan uzaklığın karesi $R^2 = X^2 + Y^2$'dir ve $\frac{R^2}{\sigma^2} = (\frac{X}{\sigma})^2 + (\frac{Y}{\sigma})^2 \sim \chi^2(2)$ olur. Bu, ortalaması 2 olan üstel dağılımdır; bu yüzden
$$ \mathbb{P}(R > r) = \mathbb{P}\Big(\chi^2(2) > \frac{r^2}{\sigma^2}\Big) = e^{-r^2 / (2\sigma^2)} . $$
Bir ok, merkezden $2\sigma = 6$ cm'den daha uzağa $e^{-2} \approx 0.135$ olasılıkla düşer. Okların $\%95$'ini içeren çemberin yarıçapı $r$, $e^{-r^2/18} = 0.05$ eşitliğini sağlar; yani $r = 3\sqrt{2 \ln 20} \approx 7.34$ cm.
:::

## Normal vektörlerin izdüşümleri

::: theorem thm:sdist-projection-chi-squared (İzdüşümü alınmış normal bir vektörün uzunluğunun karesi)
$\mathbf{Z}$, $\mathbb{R}^n$ içinde standart normal bir vektör olsun ve $P$, $r$ boyutlu bir $L$ alt uzayına izdüşüm matrisi olsun; $1 \le r < n$. O zaman

1. $\lVert P\mathbf{Z} \rVert^2 = \mathbf{Z}^{\mathsf T}P\mathbf{Z} \sim \chi^2(r)$ ve $\lVert (I - P)\mathbf{Z} \rVert^2 \sim \chi^2(n - r)$ olur;
2. $P\mathbf{Z}$ ve $(I - P)\mathbf{Z}$ bağımsızdır; uzunluklarının kareleri de bağımsızdır;
3. $r = \operatorname{rank} P = \operatorname{tr} P$ olur.
:::

::: proof
$L$ için ortonormal bir $\mathbf{u}_1, \ldots, \mathbf{u}_r$ tabanı alın ve onu $\mathbb{R}^n$ için ortonormal bir $\mathbf{u}_1, \ldots, \mathbf{u}_n$ tabanına tamamlayın (@cor:orth-basis-exists). $W_i = \mathbf{u}_i^{\mathsf T}\mathbf{Z}$ olsun. @eq:sdist-coordinates gereğince $W_1, \ldots, W_n$ bağımsız ve standart normaldir. İzdüşüm, $L$ boyunca olan koordinatları tutar, öbürlerini atar:
$$ P\mathbf{Z} = \sum_{i=1}^r W_i \mathbf{u}_i , \qquad (I - P)\mathbf{Z} = \sum_{i=r+1}^n W_i \mathbf{u}_i . $$
$\mathbf{u}_i$ vektörleri ortonormal olduğundan $\lVert P\mathbf{Z} \rVert^2 = W_1^2 + \cdots + W_r^2$ olur ve bu, @prop:sdist-chi-squared-additive gereğince $\chi^2(r)$ dağılımına sahiptir. Aynı biçimde $\lVert (I - P)\mathbf{Z} \rVert^2 = W_{r+1}^2 + \cdots + W_n^2 \sim \chi^2(n - r)$ olur. $P$ simetrik olduğundan ve $P^2 = P$ sağladığından $\lVert P\mathbf{Z} \rVert^2 = \mathbf{Z}^{\mathsf T}P^{\mathsf T}P\mathbf{Z} = \mathbf{Z}^{\mathsf T}P\mathbf{Z}$ olur. Bu, madde 1'i ispatlar.

$P\mathbf{Z}$ vektörü $(W_1, \ldots, W_r)$'nin, $(I - P)\mathbf{Z}$ vektörü ise $(W_{r+1}, \ldots, W_n)$'nin fonksiyonudur. Bağımsız değişkenlerden oluşan bu iki grubun ortak üyesi yoktur; bu yüzden iki fonksiyon bağımsızdır (@prop:jd-functions-independent). Bu, madde 2'dir.

Madde 3 için: $P$'nin rankı, görüntüsü olan $L$'nin boyutu $r$'dir (@def:rank). $\mathbf{u}_1, \ldots, \mathbf{u}_n$ tabanında $P$ köşegendir; köşegeninde $r$ tane 1 ve $n - r$ tane 0 vardır. Benzer matrisler aynı ize sahiptir (@prop:similar-trace). Böylece $\operatorname{tr} P = r$ olur.
:::

::: lean thm:sdist-projection-chi-squared
:::

## Dağılım fonksiyonunu hesaplamak

$\chi^2(k)$ dağılımının üst noktasını $\chi^2_{k,\alpha}$ ile yazarız: $\mathbb{P}(V > \chi^2_{k,\alpha}) = \alpha$ olan sayı. Aynı biçimde $z_\alpha$, $\mathcal{N}(0, 1)$ dağılımının üst noktasıdır ve $1 - \Phi(z_\alpha) = \alpha$ sağlar. $\chi^2(1)$, $Z^2$'nin dağılımı olduğundan $\chi^2_{1,\alpha} = z_{\alpha/2}^2$ olur: örneğin $\chi^2_{1,0.05} = 1.95996^2 = 3.84146$. $k = 2$ için dağılım üsteldir ve $\chi^2_{2,\alpha} = -2\ln\alpha$ olur. Diğer $k$ değerleri için dağılım fonksiyonu gerekir.

Yoğunluğun integralinde $t = \frac{u}{2}$ değişken değiştirmesi şunu verir:
$$ \mathbb{P}(V \le x) = \frac{1}{\Gamma(k/2)} \int_0^{x/2} t^{k/2 - 1} e^{-t} \, dt = P\Big(\frac{k}{2}, \frac{x}{2}\Big) , $$
burada $P$, düzenlileştirilmiş eksik gama fonksiyonudur:
$$ P(a, x) = \frac{1}{\Gamma(a)} \int_0^x t^{a - 1} e^{-t} \, dt , \qquad Q(a, x) = 1 - P(a, x) , \qquad a > 0 , \ x \ge 0 . $$ {#eq:sdist-incomplete-gamma}
Kısmi integrasyon $\int_0^x t^{a-1}e^{-t} \, dt = \frac{x^a e^{-x}}{a} + \frac1a \int_0^x t^a e^{-t} \, dt$ eşitliğini verir. Bunu son integrale tekrar tekrar uygulayın ve $\Gamma(a)$'ya bölün:
$$ P(a, x) = \frac{x^a e^{-x}}{\Gamma(a + 1)} \sum_{n=0}^\infty \frac{x^n}{(a + 1)(a + 2) \cdots (a + n)} . $$ {#eq:sdist-gamma-series}
İki terimin oranı $\frac{x}{a + n}$'dir; bu yüzden seri her $x$ için yakınsar. $x < a + 1$ için 20-40 terim, float64 duyarlığının tamamını verir. Büyük bir $x$ için $P$ 1'e yakındır ve $Q = 1 - P$ bağıl duyarlığını kaybeder. Orada Legendre'ın sürekli kesiri [@olver2026, §8.9] $Q$'yu doğrudan verir:
$$ Q(a, x) = \frac{x^a e^{-x}}{\Gamma(a)} \cdot \cfrac{1}{x + 1 - a - \cfrac{1 \cdot (1 - a)}{x + 3 - a - \cfrac{2 \cdot (2 - a)}{x + 5 - a - \cdots}}} . $$ {#eq:sdist-gamma-fraction}
Bu kesir $x > a + 1$ için hızlı yakınsar. Onu, Lentz'in değiştirilmiş yöntemiyle [@press2007, §5.2] yukarıdan aşağıya hesaplarız. Yöntem, yakınsayanların ardışık paylarının ve paydalarının $C_n$ ve $D_n$ oranlarını tutar; bu yüzden büyük sayılara ihtiyaç duymaz ve yakınsayan değişmeyince durur.

::: algorithm alg:sdist-incomplete-gamma (Düzenlileştirilmiş eksik gama fonksiyonu)
Girdi: $a > 0$ ve $x \ge 0$. Çıktı: $P(a, x)$ ve $Q(a, x)$; her biri küçük bir bağıl hatayla.

1. $x = 0$ ise $P = 0$ ve $Q = 1$ döndürün. Öndeki çarpanı hesaplayın: $w = \exp(a\ln x - x - \ln\Gamma(a))$.
2. $x < a + 1$ ise $\tau = \frac1a$ ve $s = \tau$ olsun.
3. | $n = 1, 2, \ldots$ için: $\tau = \tau \cdot \frac{x}{a + n}$ ve $s = s + \tau$ olsun. $|\tau| < \varepsilon |s|$ olunca durun.
4. | $P = sw$ ve $Q = 1 - P$ döndürün.
5. Değilse: $b = x + 1 - a$, $C = 10^{300}$, $D = \frac1b$ ve $h = D$ olsun.
6. | $n = 1, 2, \ldots$ için: $a_n = -n(n - a)$, $b = b + 2$, $D = \frac{1}{a_nD + b}$, $C = b + \frac{a_n}{C}$ ve $h = hCD$ olsun. $|CD - 1| < \varepsilon$ olunca durun.
7. | $Q = hw$ ve $P = 1 - Q$ döndürün.
:::

Tolerans $\varepsilon = 10^{-15}$'tir. Go ile seri aşağıdadır; kesir de aynı biçimde, 5., 6. ve 7. adımlar olarak kodlanır:

```go file=examples/P2/dist/incgamma.go region=incgamma-series
term := 1 / a // the term n = 0, divided by a for Gamma(a + 1) = a Gamma(a)
sum := term
for n := 1; n < maxIter; n++ {
    term *= x / (a + float64(n))
    sum += term
    if math.Abs(term) < eps*math.Abs(sum) {
        break
    }
}
return sum * gammaFront(a, x)
```

Sonra `ChiSquaredCDF(x, k)`, $P(\frac k2, \frac x2)$ değerini ve `ChiSquaredSF(x, k)`, $Q(\frac k2, \frac x2)$ değerini döndürür. @sec:sdist-f bu fonksiyonların terslerini alarak üst noktaları bulur.

::: check chk:sdist-chi-squared
1. $Z_1, Z_2, Z_3$ bağımsız ve standart normal olsun. $Z_1^2 + Z_2^2 + Z_3^2$ için dağılımı, ortalamayı ve varyansı verin.
2. $P$, $\mathbb{R}^4$ içindeki $x_1 + x_2 + x_3 + x_4 = 0$ düzlemine izdüşüm matrisi olsun. $\mathbf{Z}^{\mathsf T}P\mathbf{Z}$ hangi dağılıma sahiptir ve $\operatorname{tr} P$ kaçtır?
3. $\chi^2_{2,0.01}$ değerini bulun ve $\chi^2_{1,0.05}$ değerinin $z_{0.025} = 1.96$ sayısının karesi olduğunu kontrol edin.
:::
