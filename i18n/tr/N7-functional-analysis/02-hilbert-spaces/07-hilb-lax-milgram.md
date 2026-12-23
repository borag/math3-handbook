---
title: "Lax-Milgram teoremi"
source: content/N7-functional-analysis/02-hilbert-spaces/07-hilb-lax-milgram.md
source_hash: "7fa3ee47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şu sınır değer problemini alın:
$$ -u'' + u = f \quad \text{şu aralıkta: } (0, 1) , \qquad u(0) = u(1) = 0 $$
Bu problemin $f = 1$ için çözümü $u(x) = 1 - \cosh(x - \frac12) / \cosh \frac12$'dir. Gerçekten, $u'' = -\cosh(x - \frac12)/\cosh \frac12$ olduğundan $-u'' + u = 1$ ve $u(0) = u(1) = 0$ olur. En büyük değeri $u(\frac12) = 1 - 1/\cosh \frac12 \approx 0.11318$'dir. Genel bir $f \in L^2[0, 1]$ için böyle bir formül yoktur. Bu kısım, problemin zayıf anlamda tek bir çözümü olduğunu ispatlar ve bu çözümü Galerkin yöntemiyle hesaplar.

## Zayıf biçim

$u$'nun iki sürekli türevi olduğunu ve problemi çözdüğünü varsayalım. Denklemi $v \in H_0^1$ ile çarpın ve integralini alın. $v(0) = v(1) = 0$ olduğundan kısmi integrasyon $-\int u'' v$ ifadesini $\int u' v'$ ifadesine çevirir ve şu olur:
$$ \int_0^1 (u' v' + u v) = \int_0^1 f v \qquad \text{şu fonksiyonların her biri için: } v \in H_0^1 . $$
Problemin bu biçimi $u$'nun yalnızca, $L^2$ içinde olan bir türevini gerektirir. Sol tarafı $u$ ve $v$'ye göre bir çift doğrusal form, sağ tarafı $v$'nin sınırlı bir fonksiyonelidir.

::: definition def:hilb-coercive (Sınırlı ve koersif çift doğrusal formlar)
$H$ gerçek bir Hilbert uzayı ve $a : H \times H \to \mathbb{R}$ bir [[bilinear-form|çift doğrusal form]] olsun. $|a(u, v)| \le C \lVert u \rVert \lVert v \rVert$ eşitsizliğini her $u, v$ için sağlayan bir $C$ varsa $a$ formu sınırlıdır. $a(u, u) \ge \alpha \lVert u \rVert^2$ eşitsizliğini her $u \in H$ için sağlayan bir $\alpha > 0$ varsa, sınırlı bir $a$ formuna **koersif çift doğrusal form** (coercive bilinear form) denir.
:::

::: lean def:hilb-coercive
:::

Form simetrik olmak zorunda değildir. Bir iç çarpım, $\alpha = C = 1$ olan simetrik bir koersif formdur.

::: example ex:hilb-coercive-form ($H_0^1$ üzerinde koersif bir form)
$H_0^1$ üzerinde $a(u, v) = \int_0^1 (u' v' + u v)$ olsun. O zaman $a(u, u) = \lVert u \rVert^2 + \int u^2 \ge \lVert u \rVert^2$ olur, dolayısıyla $\alpha = 1$ işe yarar. $L^2$'deki Cauchy-Schwarz eşitsizliği ve @prop:hilb-h01 önermesinin 2. maddesi gereğince
$$ \Big| \int_0^1 u v \Big| \le \Big( \int u^2 \Big)^{1/2} \Big( \int v^2 \Big)^{1/2} \le \frac16 \lVert u \rVert \lVert v \rVert , $$
olur, dolayısıyla $|a(u, v)| \le \frac76 \lVert u \rVert \lVert v \rVert$ ve $C = \frac76$ işe yarar. $-u'' + u' + u = f$ denkleminin $b(u, v) = a(u, v) + \int_0^1 u' v$ formu simetrik değildir. $\int u' u = \frac12 (u(1)^2 - u(0)^2) = 0$ olduğundan aynı $\alpha$ ile koersiftir.
:::

Bir form sınırlı olup koersif olmayabilir. $a(u, v) = \int_0^1 (u' v' - \pi^2 u v)$ olsun; bu, $-u'' - \pi^2 u = f$ denkleminin formudur. $u = \sin \pi x$ için $a(u, u) = 0$ elde ederiz ve $u$, $u(0) = u(1) = 0$ koşuluyla $-u'' - \pi^2 u = 0$ denklemini çözer, dolayısıyla çözüm tek değildir. @exr:hilb-lax-milgram-second alıştırması, $\int (u' v' - c u v)$ formunun her $c < \pi^2$ için koersif olduğunu gösterir.

::: definition def:hilb-weak-solution (Zayıf çözüm)
$f \in L^2[0, 1]$ olsun. $a$, @ex:hilb-coercive-form örneğindeki form olmak üzere, her $v \in H_0^1$ için $a(u, v) = \int_0^1 f v$ olan bir $u \in H_0^1$ fonksiyonuna, $u(0) = u(1) = 0$ koşullu $-u'' + u = f$ probleminin zayıf çözümü denir.
:::

::: lean def:hilb-weak-solution
:::

Yukarıdaki kısmi integrasyon gereğince, iki sürekli türevi olan bir çözüm bir zayıf çözümdür. Tersine, bir $u$ zayıf çözümünün iki sürekli türevi olsun ve $f$ sürekli olsun. Kısmi integrasyonu geri yönde yapın. O zaman $g = -u'' + u - f$ süreklidir ve her $v \in H_0^1$ için $\int g v = 0$ olur. $g(x_0) > 0$ ise $x_0$ çevresinde küçük bir $v$ çadırı $\int g v > 0$ verir. Demek ki $g = 0$ olur ve $u$ problemi çözer.

## Teorem

::: theorem thm:hilb-lax-milgram (Lax-Milgram teoremi)
$H$ gerçek bir Hilbert uzayı, $a$, $H$ üzerinde sabitleri $C$ ve $\alpha$ olan bir koersif çift doğrusal form ve $\ell$, $H$ üzerinde sınırlı bir doğrusal fonksiyonel olsun. O zaman şu koşulu sağlayan tek bir $u \in H$ vardır:
$$ a(u, v) = \ell(v) \qquad \text{şu elemanların her biri için: } v \in H , $$
ve $\lVert u \rVert \le \lVert \ell \rVert / \alpha$ olur.
:::

::: proof
@thm:hilb-riesz-frechet gereğince $a(u, v) = \langle A u, v \rangle$ olan sınırlı bir doğrusal $A$ dönüşümü ve $\ell(v) = \langle w, v \rangle$ olan bir $w$ vektörü vardır, dolayısıyla denklem $A u = w$ biçimini alır. Burada $\lVert A u \rVert^2 = a(u, A u) \le C \lVert u \rVert \lVert A u \rVert$, dolayısıyla $\lVert A \rVert \le C$ olur. $\rho > 0$ ve $v \in H$ için şu olur:
$$ \lVert v - \rho A v \rVert^2 = \lVert v \rVert^2 - 2 \rho \, a(v, v) + \rho^2 \lVert A v \rVert^2 \le (1 - 2 \rho \alpha + \rho^2 C^2) \lVert v \rVert^2 . $$
$\rho = \alpha / C^2$ ve $T u = u - \rho (A u - w)$ alın. $v = u - u'$ ile bu, $\lVert T u - T u' \rVert^2 \le (1 - \alpha^2 / C^2) \lVert u - u' \rVert^2$ verir. Demek ki $T$, @thm:cmap-banach gereğince tek bir sabit noktası olan bir büzülme dönüşümüdür ve $T$'nin sabit noktaları çözümlerdir. Ayrıntıları @exr:hilb-lax-milgram-proof verir. Sınır için $\alpha \lVert u \rVert^2 \le a(u, u) = \ell(u) \le \lVert \ell \rVert \lVert u \rVert$ olur.
:::

::: lean thm:hilb-lax-milgram
:::

Bu sonuca **Lax-Milgram teoremi** (Lax-Milgram theorem) denir [@laxmilgram1954]. Simetrik bir $a$ için, $a$ iç çarpımına uygulanan Riesz-Fréchet teoremi $u$'yu hemen verir. Teorem, @ex:hilb-coercive-form örneğindeki $b$ formu gibi simetrik olmayan formlar için gereklidir.

::: example ex:hilb-lax-milgram-one ($f = 1$ için çözüm)
$H_0^1$ üzerinde @ex:hilb-coercive-form örneğindeki $a$ formunu ve $f \in L^2[0, 1]$ olmak üzere $\ell(v) = \int_0^1 f v$ fonksiyonelini alın; bu fonksiyonel @prop:hilb-h01 gereğince sınırlıdır. Teorem her $f$ için tek bir $u$ zayıf çözümü verir.

$f = 1$ için, bu kısmın başındaki $u = 1 - \cosh(x - \frac12)/\cosh \frac12$ fonksiyonunun iki sürekli türevi vardır, dolayısıyla zayıf çözüm odur. $\alpha = 1$ ve $C = \frac76$ ile büzülme çarpanı $\sqrt{1 - 36/49} = \frac{\sqrt{13}}{7} \approx 0.515$'tir. @sec:hilb-riesz kısmı gereğince $\ell$'nin normu $\frac{1}{\sqrt{12}} \approx 0.2887$'dir. Çözümün normu şudur:
$$ \lVert u \rVert = \Big( \int_0^1 \frac{\sinh^2 (x - \frac12)}{\cosh^2 \frac12} \, dx \Big)^{1/2} = \Big( \frac{\sinh 1 - 1}{2 \cosh^2 \frac12} \Big)^{1/2} \approx 0.2625 , $$
Bu, teoremin söylediği gibi $\lVert \ell \rVert / \alpha \approx 0.2887$ değerinden küçüktür.
:::

## Galerkin yöntemi

Teorem $u$ için bir formül vermez. Galerkin yöntemi, $H$'nin yerine sonlu boyutlu bir $V$ alt uzayını koyar ve aynı denklemi orada çözer.

::: proposition prop:hilb-galerkin (Galerkin yöntemi)
$H$, $a$ ve $\ell$, @thm:hilb-lax-milgram teoremindeki gibi ve $u$ çözüm olsun; $V \subseteq H$ sonlu boyutlu bir alt uzay olsun.

1. Öyle tek bir $u_V \in V$ vardır ki her $v \in V$ için $a(u_V, v) = \ell(v)$ olur.
2. Her $v \in V$ için $a(u - u_V, v) = 0$ olur.
3. $\lVert u - u_V \rVert \le \frac{C}{\alpha} \, \operatorname{dist}(u, V)$.
:::

::: proof
1. $V$ kapalıdır, dolayısıyla bir Hilbert uzayıdır ve $a$ ile $\ell$'nin $V$'ye kısıtlamaları teoremin varsayımlarını sağlar.
2. $v \in V$ için $a(u, v) = \ell(v)$ eşitliğinden $a(u_V, v) = \ell(v)$ eşitliğini çıkarın.
3. $v \in V$ olsun. O zaman $u_V - v \in V$ olur ve 2. madde $a(u - u_V, u_V - v) = 0$ verir. Demek ki şu olur:
$$ \alpha \lVert u - u_V \rVert^2 \le a(u - u_V, u - u_V) = a(u - u_V, u - v) \le C \lVert u - u_V \rVert \lVert u - v \rVert . $$
$\alpha \lVert u - u_V \rVert$ ile bölün ve $v \in V$ üzerinden infimum alın.
:::

::: lean prop:hilb-galerkin
:::

Madde 3, Céa lemmasıdır. Simetrik bir $a$ için 2. madde, $u_V$'nin $a$ iç çarpımına göre $u$'nun $V$ üzerine ortogonal izdüşümü olduğunu söyler.

$H_0^1$ üzerinde şapkaları alın. $h = 1/(n + 1)$ ve $x_i = i h$ olsun. $\varphi_i$ şapkası $x_i$'de $1$, öteki düğümlerde ve $(x_{i-1}, x_{i+1})$ dışında $0$, düğümler arasında doğrusaldır. $V_n$, $\varphi_1, \dots, \varphi_n$ şapkalarının germesi, yani köşeleri düğümlerde olan kırık doğrular olsun. $u_n = \sum_j c_j \varphi_j$ yazın. O zaman 1. madde $\sum_j a(\varphi_j, \varphi_i) c_j = \ell(\varphi_i)$ doğrusal denklem sistemidir. @ex:hilb-coercive-form örneğindeki form için şunlar geçerlidir:
$$ a(\varphi_i, \varphi_i) = \frac2h + \frac{2h}{3} , \qquad a(\varphi_i, \varphi_{i \pm 1}) = -\frac1h + \frac{h}{6} , $$
ve $|i - j| \ge 2$ için $a(\varphi_i, \varphi_j) = 0$ olur. Demek ki matris üç köşegenlidir. $u_n(x_i)$ değeri $c_i$'dir.

::: example ex:hilb-galerkin-one (Bir şapka ve dört şapka)
$f = 1$ ve $n = 1$ alın, dolayısıyla $h = \frac12$ olur ve $\varphi_1$, $\frac12$ noktasındaki tepesi $1$ olan çadırdır. O zaman $a(\varphi_1, \varphi_1) = 4 + \frac13 = \frac{13}{3}$ ve $\ell(\varphi_1) = \int_0^1 \varphi_1 = \frac12$ olur, dolayısıyla $c_1 = \frac{3}{26} \approx 0.11538$ çıkar. Gerçek değer $u(\frac12) \approx 0.11318$'dir.

$n = 4$ şapka ile $h = \frac15$ olur ve sistem düğümlerde $0.073197$, $0.109073$, $0.109073$, $0.073197$ değerlerini verir. $u(\frac15) \approx 0.072974$ ve $u(\frac25) \approx 0.108743$ gerçek değerleri bunlardan $4 \cdot 10^{-4}$'ten az farklıdır. @fig:hilb-galerkin içindeki resim $u$, $u_1$ ve $u_4$'ü gösteriyor.
:::

::: figure fig:hilb-galerkin {fig=n7-hilb-galerkin width=0.95}
Solda: $-u'' + u = 1$, $u(0) = u(1) = 0$ probleminin $u$ çözümü (siyah) ve kırık doğrular olan $u_1$ (bir şapka) ve $u_4$ (dört şapka) Galerkin çözümleri. Sağda: $n = 1, 2, 4, 9, 19$ için, $h = 1/(n + 1)$ adımına karşı $H_0^1$ normundaki $\lVert u - u_n \rVert$ hatası. Noktalar $0.267 \, h$ doğrusuna yakındır.
:::

Resimdeki hatalar $h$ ile orantılı olarak azalır. Céa lemması bunların neden $0$'a yakınsadığını açıklar. $I_n u \in V_n$, $I_n u(x_i) = u(x_i)$ olan kırık doğru olsun. $(x_i, x_{i+1})$ hücresinde eğimi $(u(x_{i+1}) - u(x_i)) / h$'dir ve bu, $u'$'nün hücredeki ortalama değeridir. Demek ki $(I_n u)' = E_h u'$ olur; burada $E_h g$, her hücrede $g$'nin ortalama değerini alır. Cauchy-Schwarz eşitsizliği gereğince $g$'nin bir hücredeki ortalama değerinin karesi en çok $|g|^2$'nin ortalama değeridir, dolayısıyla $\lVert E_h g \rVert_2 \le \lVert g \rVert_2$ olur. Sürekli bir $g$ için $\omega_g(h)$, $|s - t| \le h$ olmak üzere $|g(s) - g(t)|$ değerlerinin en büyüğü olsun. O zaman her noktada $|g - E_h g| \le \omega_g(h)$, dolayısıyla $\lVert g - E_h g \rVert_2 \le \omega_g(h)$ olur. Böylece şu elde edilir:
$$ \lVert u' - E_h u' \rVert_2 \le \lVert u' - g \rVert_2 + \lVert g - E_h g \rVert_2 + \lVert E_h (g - u') \rVert_2 \le 2 \lVert u' - g \rVert_2 + \omega_g(h) . $$
@thm:lsp-dense gereğince $\lVert u' - g \rVert_2$ küçük yapılabilir ve sonra, $g$ düzgün sürekli olduğundan, $h \to 0$ iken $\omega_g(h) \to 0$ olur. Demek ki $\operatorname{dist}(u, V_n) \le \lVert u - I_n u \rVert = \lVert u' - E_h u' \rVert_2 \to 0$ olur ve Céa lemması gereğince $H_0^1$ içinde $u_n \to u$ olur. @prop:hilb-h01 önermesinin 2. maddesi gereğince bu yakınsama aynı zamanda düzgündür.

::: algorithm alg:hilb-galerkin (Şapkalarla Galerkin)
1. girdi: $n$ ve $f$; $h = 1/(n + 1)$, $d = 2/h + 2h/3$ ve $e = -1/h + h/6$ olsun
2. $i = 1, \dots, n$ için $b_i = h f(i h)$ olsun
3. $e_1' = e / d$ ve $c_1 = b_1 / d$ olsun
4. $i = 2, \dots, n$ için:
5. | $m = d - e \, e_{i-1}'$ olsun
6. | $e_i' = e / m$ ve $c_i = (b_i - e \, c_{i-1}) / m$ olsun
7. $i = n - 1, \dots, 1$ için $c_i = c_i - e_i' c_{i+1}$ olsun
8. $u_n$'nin düğümlerdeki değerleri olan $c_1, \dots, c_n$ sayılarını döndürün
:::

Adım 2, $\int \varphi_i = h$ olduğundan $\ell(\varphi_i) = \int f \varphi_i$ yerine $h f(x_i)$ koyar. Adım 3 ile 7 arası, üç köşegenli bir matris için Gauss yok etmesidir ve maliyeti $O(n)$ işlemdir.

```go file=examples/N7/hilbert/hilbert.go region=galerkin
d, e := 2/h+2*h/3, -1/h+h/6 // the diagonal and the entries next to it
cp := make([]float64, n)    // the new upper entries
c := make([]float64, n)     // first the new right side, then the solution
for i := 0; i < n; i++ {
    b := h * f(float64(i+1)*h)
    if i == 0 {
        cp[i], c[i] = e/d, b/d
        continue
    }
    m := d - e*cp[i-1]
    cp[i], c[i] = e/m, (b-e*c[i-1])/m
}
for i := n - 2; i >= 0; i-- {
    c[i] -= cp[i] * c[i+1]
}
return c
```

::: check chk:hilb-lax-milgram
1. $a(u, v) = \int_0^1 (u' v' + 2 u' v + u v)$ formu $H_0^1$ üzerinde koersif midir? Simetrik midir?
2. $-u'' = 1$, $u(0) = u(1) = 0$ probleminin zayıf biçimini yazın. Hangi $\alpha$ ve $C$ işe yarar ve zayıf çözüm nedir?
3. $-u'' = 1$ denklemini bir şapkalı Galerkin yöntemiyle çözün. $c_1$'i gerçek değer olan $u(\frac12)$ ile karşılaştırın.
:::
