---
title: "Kararlı bir yedek"
source: content/N24-integral-equations/03-hilbert-schmidt-kernels/08-hske-tikhonov.md
source_hash: "38bf7dc8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Seriyi, önceki kısımdaki gibi, $m$ terimden sonra kesmek için tekil fonksiyonlar gerekir. Yalnızca bir tane ikinci tür doğrusal denklem gerektiren bir yedek vardır. $K f = g$ olmasını istemeyiz. $\lVert K f - g \rVert$'yi küçük yapan ve kendisi büyük olmayan bir fonksiyon ararız. $\alpha > 0$ için şöyle olsun:
$$ \Phi_\alpha(f) = \lVert K f - g \rVert^2 + \alpha \lVert f \rVert^2 \qquad (f \in L^2(I)) . $$ {#eq:hske-tikhonov-functional}
Bu, *Tikhonov yöntemidir*. $\alpha$ sayısı, büyük bir $f$'nin bedelini belirler.

Bu kısımda $g$ kesin veri, $g^\delta$ ise $\lVert g^\delta - g \rVert \le \delta$ olan ölçülmüş veridir. $g$'den çıkan sonuç için $f_\alpha$, $g^\delta$'dan çıkan sonuç için $f_\alpha^\delta$ yazarız.

::: theorem thm:hske-tikhonov (Tikhonov yöntemi) {lean="none: the library has no Schmidt expansion and no method for ill-posed equations"}
$\alpha > 0$ olsun.

1. Her $g \in L^2(J)$ için $\Phi_\alpha$ fonksiyonelinin tam olarak bir $f_\alpha$ minimum noktası vardır. Bu nokta $\alpha f + K^* K f = K^* g$'nin tek çözümüdür ve şu geçerlidir:
$$ f_\alpha = (\alpha I + K^* K)^{-1} K^* g = \sum_n \frac{s_n}{s_n^2 + \alpha} \, \langle \tilde e_n, g \rangle \, e_n . $$ {#eq:hske-tikhonov}
2. $K f = g$'nin bir çözümü olsun, $f^\dagger$ normu en küçük olan çözüm ve $\lVert g^\delta - g \rVert \le \delta$ olsun. O zaman şunlar geçerlidir:
$$ \lVert f_\alpha^\delta - f^\dagger \rVert \le \frac{\delta}{2 \sqrt\alpha} + \lVert f_\alpha - f^\dagger \rVert , \qquad \lVert f_\alpha - f^\dagger \rVert \to 0 \quad (\alpha \to 0) . $$ {#eq:hske-tikhonov-error}
3. $\alpha = \alpha(\delta)$'yı, $\delta \to 0$ iken $\alpha(\delta) \to 0$ ve $\frac{\delta^2}{\alpha(\delta)} \to 0$ olacak biçimde seçersek $L^2(I)$ içinde $f_{\alpha(\delta)}^\delta \to f^\dagger$ olur.
:::

::: proof
*Madde 1.* $f_\alpha$, @eq:hske-tikhonov ifadesinin sağındaki toplam olsun. $\frac{s_n}{s_n^2 + \alpha}$ sınırlı olduğundan bu toplam $L^2(I)$ içinde yakınsar. $K^* K f = \sum s_n^2 \langle e_n, f \rangle e_n$ ve $K^* g = \sum s_n \langle \tilde e_n, g \rangle e_n$'den $\alpha f_\alpha + K^* K f_\alpha = K^* g$ olduğunu görürüz. $h \in L^2(I)$ için çarpımları açarız:
$$ \Phi_\alpha(f_\alpha + h) = \Phi_\alpha(f_\alpha) + 2 \operatorname{Re} \langle K^*(K f_\alpha - g) + \alpha f_\alpha , h \rangle + \lVert K h \rVert^2 + \alpha \lVert h \rVert^2 . $$ {#eq:hske-tikhonov-square}
İç çarpım 0'dır. Demek ki $h \ne 0$ için $\Phi_\alpha(f_\alpha + h) > \Phi_\alpha(f_\alpha)$'dır ve $f_\alpha$ tek minimum noktasıdır. $\alpha h + K^* K h = 0$ ise $0 = \langle h, \alpha h + K^* K h \rangle = \alpha \lVert h \rVert^2 + \lVert K h \rVert^2$ ve $h = 0$'dır. Demek ki denklemin yalnızca bir çözümü vardır. Fredholm alternatifi gereğince sağ yanı $L^2(I)$'daki herhangi bir fonksiyon olabilir, dolayısıyla $\alpha I + K^* K$'nin tersi vardır.

*Madde 2.* $s > 0$ için $s^2 + \alpha \ge 2 s \sqrt\alpha$'dır, dolayısıyla $\frac{s}{s^2 + \alpha} \le \frac{1}{2 \sqrt\alpha}$'dır. Yöntem veriye göre doğrusaldır ve Bessel eşitsizliği şunu verir:
$$ \lVert f_\alpha^\delta - f_\alpha \rVert^2 = \sum_n \Big( \frac{s_n}{s_n^2 + \alpha} \Big)^2 |\langle \tilde e_n, g^\delta - g \rangle|^2 \le \frac{\delta^2}{4 \alpha} . $$
Birinci sınır budur. İkincisi için, @thm:hske-picard gereğince $\langle \tilde e_n, g \rangle = s_n \langle e_n, f^\dagger \rangle$ ve $f^\dagger = \sum \langle e_n, f^\dagger \rangle e_n$'dir. Demek ki şu geçerlidir:
$$ f^\dagger - f_\alpha = \sum_n \frac{\alpha}{s_n^2 + \alpha} \, \langle e_n, f^\dagger \rangle \, e_n . $$ {#eq:hske-bias}
$\lVert f^\dagger - f_\alpha \rVert^2 = \sum_n \big( \frac{\alpha}{s_n^2 + \alpha} \big)^2 |\langle e_n, f^\dagger \rangle|^2$'de $\alpha \to 0$ iken her terim 0'a gider ve en çok, toplamı sonlu olan $|\langle e_n, f^\dagger \rangle|^2$'dir. Toplamlar için baskın yakınsaklık gereğince bütün toplam 0'a gider.

*Madde 3.* @eq:hske-tikhonov-error ifadesindeki sınırın iki terimi de 0'a gider.
:::

@eq:hske-tikhonov ifadesinde Picard serisinin $\frac{1}{s_n}$ çarpanının yerini $\frac{s_n}{s_n^2 + \alpha}$ alır. $s_n^2$, $\alpha$'dan çok büyükse ikisi neredeyse eşittir. $s_n^2$, $\alpha$'dan çok küçükse yeni çarpan $\frac{s_n}{\alpha}$'ya yakındır, dolayısıyla bu terimler neredeyse yok olur. Pakette bu, $c_n = \langle \tilde e_n, g \rangle$ katsayıları için bir satır koddur.

```go file=examples/N24/schmidt/schmidt.go region=tikhonov
c := s.Coefficients(g)
for n, sn := range s.S {
    c[n] *= sn / (sn*sn + alpha)
}
f := s.sum(c)
```

@eq:hske-tikhonov-error ifadesindeki hatanın, ters yönlerde çeken iki parçası vardır. $\frac{\delta}{2 \sqrt\alpha}$ parçası verideki hatalardan gelir ve $\alpha$ küçüldükçe büyür. $\lVert f_\alpha - f^\dagger \rVert$ parçası yöntemden gelir ve $\alpha$ ile birlikte büyür. Demek ki arada en iyi bir $\alpha$ vardır.

::: example ex:hske-noisy-derivative (Hatalı bir fonksiyonun türevi)
$[0, 1]$ üzerinde $g(x) = x - \frac{x^3}{3}$ olsun. $V f = g$'nin çözümü $f^\dagger(x) = 1 - x^2$'dir. $g$'nin merkezlerdeki değerleriyle 200 hücre alır ve her değere $-0.01$ ile $0.01$ arasında rastgele bir sayı ekleriz. Hatanın normu $\delta = 0.00554$'tür.

Komşu değerlerin fark bölümleri işe yaramaz: en büyük hata $3.76$'dır. Tikhonov yöntemi aşağıdaki $\lVert f_\alpha^\delta - f^\dagger \rVert$ hatalarını verir. “Yöntem” satırı $\lVert f_\alpha - f^\dagger \rVert$, “veri” satırı $\lVert f_\alpha^\delta - f_\alpha \rVert$'dır.

| $\alpha$ | $10^{-6}$ | $10^{-4}$ | $10^{-3}$ | $5 \cdot 10^{-3}$ | $10^{-2}$ | $10^{-1}$ | 1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| hata | 1.7303 | 0.1565 | 0.0329 | 0.0155 | 0.0210 | 0.1465 | 0.5202 |
| yöntem | 0.0000 | 0.0002 | 0.0020 | 0.0095 | 0.0184 | 0.1457 | 0.5200 |
| veri | 1.7303 | 0.1565 | 0.0328 | 0.0111 | 0.0069 | 0.0014 | 0.0003 |

En küçük hata, $\alpha = 0.0047$ yakınında, $0.0155$'tir. Eğrinin tamamını @fig:hske-tikhonov gösterir.
:::

::: figure fig:hske-tikhonov {fig=n24-hske-tikhonov width=0.8}
@ex:hske-noisy-derivative içindeki $\lVert f_\alpha^\delta - f^\dagger \rVert$ hatası, $\alpha$'nın bir fonksiyonu olarak, logaritmik ölçeklerle. Kesikli çizgiler hatanın iki parçasıdır: veriden gelen (azalan) ve yöntemden gelen (artan).
:::

## Parametre nasıl seçilir

@thm:hske-tikhonov teoreminin 3. maddesi birçok kurala, örneğin $\alpha = \delta$'ya izin verir. İki koşuldan biri olmadan yöntem başarısız olabilir.

- $\alpha$ 0'a gitmezse, örneğin bütün $\delta$'lar için $\alpha = \alpha_0$ ise, $\delta \to 0$ iken $f_{\alpha_0}^\delta \to f_{\alpha_0}$ olur ve $f^\dagger \ne 0$ ise bu, @eq:hske-bias gereğince $f^\dagger$ değildir.
- $\alpha = \delta^2$ ise ve $K$'nin sonsuz sayıda tekil değeri varsa $\delta = s_n$ ve $g^\delta = g + \delta \tilde e_n$ alın. O zaman $f_\alpha^\delta - f_\alpha = \frac{s_n \delta}{s_n^2 + \alpha} e_n = \frac12 e_n$'dir. Demek ki $\delta = s_n \to 0$ olduğu hâlde sonuçta $\frac12$'lik hata kalır.

Hata 0'a ne kadar hızlı gider? Bütün $f^\dagger$'ler için geçerli bir cevap yoktur: $\langle e_n, f^\dagger \rangle$ katsayıları yavaş azalıyorsa $\lVert f_\alpha - f^\dagger \rVert$ parçası 0'a istediğimiz kadar yavaş gidebilir. $f^\dagger - f_\alpha$'nın $n$ numaralı katsayısı $\frac{\alpha}{s_n^2 + \alpha} \langle e_n, f^\dagger \rangle$'dir. $s_n^2 \le \alpha$ ise bu, $\langle e_n, f^\dagger \rangle$'nin en az yarısıdır. $f^\dagger$ hakkında bir şey bilmemiz gerekir. Bir **kaynak koşulu** (source condition), $f^\dagger$'nin kendisinin pürüzsüzleştiren operatörden çıktığını söyler: $w \in L^2(J)$ ile $f^\dagger = K^* w$ ya da daha güçlü olarak $w \in L^2(I)$ ile $f^\dagger = K^* K w$.

::: proposition prop:hske-rates (Hızlar) {lean="none: the library has no Schmidt expansion and no method for ill-posed equations"}
$K f = g$'nin bir çözümü olsun, $f^\dagger$ normu en küçük olan çözüm ve $\delta > 0$ ile $\lVert g^\delta - g \rVert \le \delta$ olsun.

1. $w \in L^2(J)$ ile $f^\dagger = K^* w$ ise $\lVert f_\alpha^\delta - f^\dagger \rVert \le \frac{\delta}{2 \sqrt\alpha} + \frac{\sqrt\alpha}{2} \lVert w \rVert$'dir. $\alpha = \delta$ için hata en çok $\frac{1 + \lVert w \rVert}{2} \, \delta^{1/2}$'dir.
2. $w \in L^2(I)$ ile $f^\dagger = K^* K w$ ise $\lVert f_\alpha^\delta - f^\dagger \rVert \le \frac{\delta}{2 \sqrt\alpha} + \alpha \lVert w \rVert$'dir. $\alpha = \delta^{2/3}$ için hata en çok $\big( \frac12 + \lVert w \rVert \big) \, \delta^{2/3}$'tür.
:::

::: proof
Birinci durumda $\langle e_n, f^\dagger \rangle = \langle K e_n, w \rangle = s_n \langle \tilde e_n, w \rangle$'dir. @eq:hske-bias ifadesindeki katsayı $\frac{\alpha s_n}{s_n^2 + \alpha} \langle \tilde e_n, w \rangle$ olur ve $\frac{\alpha s_n}{s_n^2 + \alpha} \le \frac{\alpha}{2 \sqrt\alpha} = \frac{\sqrt\alpha}{2}$'dir. Bessel eşitsizliği gereğince $\lVert f_\alpha - f^\dagger \rVert \le \frac{\sqrt\alpha}{2} \lVert w \rVert$'dir. İkinci durumda $\langle e_n, f^\dagger \rangle = \langle K^* K e_n, w \rangle = s_n^2 \langle e_n, w \rangle$ ve $\frac{\alpha s_n^2}{s_n^2 + \alpha} \le \alpha$'dır. Demek ki $\lVert f_\alpha - f^\dagger \rVert \le \alpha \lVert w \rVert$'dir. Şimdi @eq:hske-tikhonov-error ifadesini kullanın ve $\alpha$'nın değerlerini yerine koyun.
:::

Pürüzsüzleştiren bir operatör için kaynak koşulu, $f^\dagger$'nin pürüzsüzlüğü ve uçlardaki değerleri üzerine bir koşuldur. $V$ için $(V^* w)(y) = \int_y^1 w(x) \, dx$'tir. Demek ki $f^\dagger = V^* w$, $f^\dagger$'nin mutlak sürekli, $f^\dagger(1) = 0$ ve $w = -(f^\dagger)' \in L^2[0, 1]$ olması demektir.

::: example ex:hske-rates (Türev için iki hız)
$f^\dagger = 1 - x^2$ için $w_1(x) = 2x$ ile $f^\dagger = V^* w_1$ ve $w_2 = 2$ ile $w_1 = V w_2$'dir. Demek ki, $\lVert w_1 \rVert = \frac{2}{\sqrt3}$ ve $\lVert w_2 \rVert = 2$ ile, kaynak koşullarının ikisi de sağlanır. @ex:hske-noisy-derivative örneğini, büyüklüğü en çok $\varepsilon$ olan rastgele hatalarla yineliyoruz.

| $\varepsilon$ | $\delta$ | $\alpha = \delta$ için hata | $1.077 \, \delta^{1/2}$ sınırı | $\alpha = \delta^{2/3}$ için hata | $2.5 \, \delta^{2/3}$ sınırı | en küçük hata ve $\alpha$'sı |
| --- | --- | --- | --- | --- | --- | --- |
| 0.1 | 0.0554 | 0.1001 | 0.2536 | 0.2007 | 0.3634 | 0.0627, 0.0195 |
| 0.01 | 0.00554 | 0.0158 | 0.0802 | 0.0549 | 0.0783 | 0.0155, 0.0047 |
| 0.001 | 0.000554 | 0.0051 | 0.0254 | 0.0128 | 0.0169 | 0.0038, 0.0012 |
| 0.0001 | 0.0000554 | 0.0023 | 0.0080 | 0.0028 | 0.0036 | 0.0010, 0.0003 |

Bütün hatalar sınırların altındadır. $\alpha = \delta^{2/3}$ için hata çoğunlukla yöntemden gelir ve $\alpha \lVert w_2 \rVert$'ye yakındır. $\alpha = \delta$ için hata burada daha küçüktür, çünkü rastgele hataların her $\tilde e_n$ yönündeki payı yalnızca küçüktür, sınır ise en kötü yön içindir. Şimdi son iki satırı karşılaştırın. $\alpha = \delta$ için sınır $\sqrt{10} = 3.2$ çarpanıyla, hata ise yalnızca $2.2$ çarpanıyla azalır. Hata sınırın çok altındaydı ve ona yaklaşır. $\alpha = \delta^{2/3}$ için hata $4.5$ çarpanıyla azalır; bu, $10^{2/3} = 4.6$'ya yakındır.
:::

$K$'nin sonsuz sayıda tekil değeri varsa $\frac23$ üssü, $\alpha$ için daha iyi bir kuralla ya da daha pürüzsüz bir $f^\dagger$ ile büyütülemez (@exr:hske-tikhonov-order). @prop:hske-rates önermesinin kuralları $\delta$'yı ve bir kaynak koşulunu gerektirir. Uygulamada $\alpha$ veriden de alınır, örneğin $\lVert K f_\alpha^\delta - g^\delta \rVert$'nin büyüklüğü $\delta$ kadar olacak biçimde. Böyle kuralların teorisi [@engl1996] içindedir.

::: check chk:hske-tikhonov
1. $[0, 1]^2$ üzerindeki $k = 1$ çekirdeği ve $g = 1$ verisi için $f_\alpha$ nedir? $\alpha \to 0$ iken limiti nedir?
2. $\alpha = \delta^{1/2}$, @thm:hske-tikhonov teoreminin 3. maddesinin izin verdiği bir kural mıdır? @prop:hske-rates önermesinin 1. maddesi bunun için ne verir?
3. $f^\dagger = 1$, $f^\dagger = V^* w$ kaynak koşulunu sağlar mı?
:::
