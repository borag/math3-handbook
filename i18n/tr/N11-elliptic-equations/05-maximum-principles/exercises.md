---
title: "Alıştırmalar"
source: content/N11-elliptic-equations/05-maximum-principles/exercises.md
source_hash: "2d372edc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U$, $\mathbb{R}^n$'nin boştan farklı bir açık alt kümesidir ve $L$, @eq:emx-operator operatörüdür. Başka bir şey söylenmedikçe çözümler $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde süreklidir.

::: exercise exr:emx-ellipse {level=1}
$U$, $\frac{x^2}{a^2} + \frac{y^2}{b^2} < 1$ elipsi olsun. $\partial U$ üzerinde $u = 0$ ile $U$'da $-\Delta u = 1$'in çözümünü ve onun en büyük değerini bulun. Sabit tutulan $b$ ve $a \to \infty$ için limit nedir?
:::

::: exercise exr:emx-signs {level=1}
$U$, $\mathbb{R}^n$'deki birim yuvar olsun ve $u$, $\partial U$ üzerinde $u = 0$ olan bir çözüm olsun. @thm:emx-weak bu denklemlerin hangileri için $u = 0$ verir?

1. $-\Delta u + 3u = 0$
2. $\Delta u + u = 0$
3. $-\Delta u + x_1 u = 0$
4. $\Delta u - |x|^2 u = 0$
5. $-\Delta u + u^3 = 0$

Ötekiler için @exr:emx-narrow alıştırmasını kullanın.
:::

::: exercise exr:emx-not-unique {level=1}
$\partial U$ üzerinde $u = 0$ ile $-\Delta u - u = 0$'ın iki çözümünü, önce düzlemdeki bir karede, sonra $\mathbb{R}^3$'teki bir yuvarda verin. Yuvar için $\frac{\sin |x|}{|x|}$'i deneyin.
:::

::: exercise exr:emx-two-domains {level=1}
$U$ sınırlı ve $V \subset U$ açık olsun. $\partial U$ üzerinde $u = 0$ ve $\partial V$ üzerinde $v = 0$ ile $U$'da $-\Delta u = 1$ ve $V$'de $-\Delta v = 1$ olsun. $V$'de $v \le u$ olduğunu gösterin. $U = (-1, 1)^2$ karesi için $u(0)$'ı iki yandan sınırlamak üzere bunu ve iki diski kullanın.
:::

::: exercise exr:emx-narrow {level=2}
$U$ sınırlı ve $U$'da $0 < x_1 < d$ olsun. $A$ ve $c$ sınırlı, $b = 0$ ve $\gamma > 0$ ile $c \ge -\gamma$ olsun.

1. $d < \pi \sqrt{a_0 / \gamma}$ olsun. $U$'da $Lu \le 0$'ın ve $\partial U$ üzerinde $u \le 0$'ın $U$'da $u \le 0$ verdiğini bir kosinüsle gösterin.
2. $L = -\Delta - \gamma$ ve $d > \pi / \sqrt \gamma$ olsun. $0 < x_1 < d$ şeridinde, bunun yanlış olduğu sınırlı bir $U$ bulun.
:::

::: exercise exr:emx-strip {level=2}
$n \ge 2$ ile $S = \{ x \in \mathbb{R}^n : 0 < x_1 < d \}$ olsun. $u$ *sınırlı* olsun, $S$'de $-\Delta u \le 0$ ve $\partial S$ üzerinde $u \le 0$ olsun. $S$'de $u \le 0$ olduğunu gösterin. $|x|$'in büyük olduğu yerde büyük olan pozitif bir harmonik fonksiyon kullanın. Sonra sınırlı sözcüğünden vazgeçilemeyeceğini gösterin.
:::

::: exercise exr:emx-corner {level=2}
1. $U = \{ x_1 > 0, x_2 > 0, |x| < 1 \}$ ve $u = -x_1 x_2$ olsun. O zaman $u$ harmoniktir ve $U$'da $u < u(0)$'dır. Küçük $t > 0$ için $-t\nu \in U$ olan her $\nu$ birim vektörü için $x_0 = 0$'da @eq:emx-hopf eşitsizliğinin bozulduğunu gösterin.
2. Aynısını, açısı $\omega \in (0, 2\pi)$ olan bir dilim ve bir $-r^\alpha \sin \alpha \theta$ fonksiyonu için yapın. @eq:emx-hopf içindeki limit hangi $\omega$ için pozitiftir?
:::

::: exercise exr:emx-cubic {level=2}
$U$ sınırlı olsun, $f$, $U$ üzerinde sınırlı ve $g$, $\partial U$ üzerinde sürekli olsun. $U$'da $-\Delta u + u^3 = f$, $\partial U$ üzerinde $u = g$ probleminin en çok bir çözümü olduğunu gösterin. Ayrıca $|u| \le \max \big( \max |g|, \, \sup |f|^{1/3} \big)$ olduğunu gösterin. Bu sınır neden $U$'nun büyüklüğü olmadan doğru olabilir?
:::

::: exercise exr:emx-large-drift {level=2}
$U$ sınırlı ve $U$'da $|x_1| < R$ olsun. $\beta > 0$ ile $|b| \le \beta$ olsun ve $\partial U$ üzerinde $u = 0$ ve $|f| \le 1$ ile $U$'da $-\Delta u + b \cdot \nabla u = f$ olsun.

1. $|u| \le \frac{1}{2\beta^2} ( e^{4\beta R} - 1 )$ olduğunu göstermek için $k = 2 \beta$ ile $e^{kR} - e^{k x_1}$'in bir katını kullanın.
2. $U$'da $b_1 \ge \beta_1 > 0$ olduğunu varsayın. $|u| \le \frac{2R}{\beta_1}$ olduğunu gösterin. @ex:emx-outward örneğiyle karşılaştırın.
:::

::: exercise exr:emx-touching {level=3}
$U$ bağlantılı olsun.

1. Katsayılar sınırlı ve $c$'nin işareti ne olursa olsun, $Lu \ge 0$ ile $u \ge 0$ olsun ve bir $x_1 \in U$ için $u(x_1) = 0$ olsun. $u = 0$'ı @thm:emx-strong teoreminin $c \ge 0$ durumundan çıkarın.
2. $f(x, s, p)$, $U \times \mathbb{R} \times \mathbb{R}^n$ üzerinde $C^1$ sınıfından olsun ve $u \le v$, $-\Delta u = f(x, u, \nabla u)$'nun iki çözümü olsun. $u = v$ olduğunu ya da $U$'da $u < v$ olduğunu gösterin.
3. $n = 1$ olsun. Adi diferansiyel denklemler üzerine hangi teorem 2. maddeyi, hatta daha fazlasını verir?
:::

::: exercise exr:emx-convex-direction {level=3}
$U$ sınırlı, $x_1 = 0$ düzlemine göre simetrik ve $x_1$ yönünde dışbükey olsun: $U$, yalnızca birinci koordinatları farklı olan iki $x, y$ noktasıyla birlikte aralarındaki doğru parçasını da içerir. $f$ sınırlı aralıklar üzerinde Lipschitz olsun. $u$, $\bar U$ üzerinde $C^2$ sınıfından olsun, $U$'da $-\Delta u = f(u)$ ve $u > 0$ olsun ve $\partial U$ üzerinde $u = 0$ olsun. $u$'nun $x_1$'e göre simetrik olduğunu ve $x_1 > 0$ için $\partial_1 u < 0$ olduğunu gösterin. Kapakların bağlantılı olması gerekmez.
:::

::: exercise exr:emx-serrin {level=3}
$n \ge 2$ olsun ve $U$ sınırlı, bağlantılı ve sınırı $C^2$ sınıfından olsun. $u$, $\bar U$ üzerinde $C^2$ sınıfından olsun, $U$'da $-\Delta u = 1$ ve $\kappa$ bir sabit olmak üzere $\partial U$ üzerinde $u = 0$ ve $\partial_\nu u = -\kappa$ olsun. Serrin $U$'nun bir yuvar olduğunu ispatladı. $x_1 = \lambda$ düzlemini sağdan hareket ettirin. $\Sigma_\lambda'$, $\Sigma_\lambda = U \cap \{ x_1 > \lambda \}$ kapağının ayna görüntüsü olsun. Şu olguyu kullanabilirsiniz: bir ilk $\lambda^*$'a kadar $U$'da kalır. Orada (a) $\bar \Sigma_{\lambda^*}'$, $\partial U$'ya $x_1 < \lambda^*$ olan bir noktada değer ya da (b) düzlem bir noktada $\partial U$'ya ortogonaldir.

1. Kapakta $w(x) = u(x^{\lambda^*}) - u(x)$ olsun. $w$'nin harmonik ve $w \ge 0$ olduğunu gösterin. Kapağın her bileşeninde $w > 0$ ya da $w = 0$'dır.
2. \(a) durumunda bir bileşende $w = 0$ olduğunu Hopf lemmasıyla gösterin.
3. \(b) durumunda nokta $0$ ve $\lambda^* = 0$ olsun ve $U$, $0$'ın yakınında, $\nabla \psi(0) = 0$ ile $\{ x_n > \psi(x') \}$ olsun. $w$'nin birinci ve ikinci mertebeden bütün türevlerinin $0$'da $0$ olduğunu gösterin. $0$'daki bileşende $w > 0$ ise bir halkanın yarısında $w$'yi, $y = r e_n$ ile $x_1 \big( e^{-k|x - y|^2} - e^{-kr^2} \big)$ fonksiyonuyla karşılaştırın ve $\varepsilon > 0$ ile $w(t, 0, \dots, 0, t) \ge \varepsilon t^2$'yi bulun. Bu bir çelişkidir.
4. $U$'nun $x_1 = \lambda^*$ düzlemine göre simetrik olduğu, sonra da $U$'nun bir yuvar olduğu sonucunu çıkarın.
:::

::: exercise exr:emx-logistic-unique {level=3}
$U$ sınırlı ve bağlantılı olsun ve $\mu > \lambda_1$ olsun.

1. @eq:emx-logistic probleminin yalnız bir $u \ge 0$, $u \ne 0$ zayıf çözümü olduğunu gösterin. Önce bir çözümü, $0$, $1$ çifti için @thm:emx-iteration teoremindeki $u_{\max}$ ile karşılaştırın. Sonra her birinin denklemini ötekiyle test edin.
2. $u_\mu$ bu çözüm olsun. $\int_U u_\mu \varphi_1 \, dx \le \big( 1 - \frac{\lambda_1}{\mu} \big) \int_U \varphi_1 \, dx$ olduğunu gösterin. $\mu \to \lambda_1$ için ne olur?
:::

::: exercise exr:emx-cube {level=3}
$Q = \{ |x_i| < d, \ i = 1, \dots, n \}$ olsun ve $|u| \le M$ ve $|f| \le F$ ile $Q$'da $-\Delta u = f$ olsun. Şunu gösterin:
$$ |\partial_n u(0)| \le \frac{n}{d} \, M + \frac d2 \, F . $$
Küpün $x_n > 0$ yarısında $\varphi(x) = \frac12 \big( u(x', x_n) - u(x', -x_n) \big)$'yi ele alın. Onu $\frac{M}{d^2} \big( |x'|^2 + x_n ( nd - (n-1) x_n ) \big) + \frac F2 x_n (d - x_n)$ ile karşılaştırın.
:::

::: exercise exr:emx-gidas {level=4 source=gidas1979}
Gidas, Ni ve Nirenberg'in makalesi yuvarlardan fazlasını ele alır. $f$ sınırlı aralıklar üzerinde Lipschitz olsun.

1. $A = \{ \rho < |x| < R \}$ olsun ve $u$, $\bar A$ üzerinde $C^2$ sınıfından olsun, $A$'da $-\Delta u = f(u)$ ve $u > 0$ olsun ve $|x| = R$ için $u = 0$ olsun. $|x| = \rho$ için hiçbir şey varsayılmaz. $\frac{\rho + R}2 \le |x| < R$ için $u$'nun radyal türevinin negatif olduğunu gösterin. @fig:emx-annulus şeklinin (b) parçasındaki çözümün maksimumu nerededir?
2. $f(r, s)$ sürekli, $r$'ye göre zayıf anlamda azalan ve $s$'ye göre, her $r \in [0, R]$ ve sınırlı bir aralıktaki $s$ için ortak bir sabitle, Lipschitz olsun. @thm:emx-moving-planes teoremini $-\Delta u = f(|x|, u)$ için ispatlayın.
:::

::: exercise exr:emx-sliding {level=4 source=berestyckinirenberg1991}
Berestycki ve Nirenberg bir fonksiyonu yansıtmak yerine kaydırırlar da. $\omega \subset \mathbb{R}^{n-1}$ sınırlı, açık ve bağlantılı olsun ve $U = (-a, a) \times \omega$ olsun. $f$, $[-1, 1]$ üzerinde Lipschitz olsun. $u$ ve $v$, $\bar U$ üzerinde $C^2$ sınıfından olsun, $U$'da $-\Delta u = f(u)$, $-\Delta v = f(v)$ ve $-1 < u, v < 1$ olsun. Sınır değerleri aynı olsun: $x_1 = -a$ için $-1$, $x_1 = a$ için $1$ ve $(-a, a) \times \partial \omega$ üzerinde $x_1$ ile zayıf anlamda artan bir fonksiyon.

1. $0 < \tau < 2a$ için $(-a, a - \tau) \times \omega$ üzerinde $w_\tau(x) = u(x + \tau e_1) - v(x)$ olsun. Her $\tau$ için $w_\tau \ge 0$ olduğunu gösterin. $2a$'ya yakın $\tau$ ile başlayın.
2. $u = v$ olduğu ve $u(x_1, y)$'nin $x_1$ ile kesin arttığı sonucunu çıkarın.
:::

::: exercise exr:emx-first-mu {level=2 compute=true}
$-\Delta u = \mu u (1 - u)$ için monoton yinelemeyi $1$ üst çözümünden başlayarak, $K = \mu$ ile, $(0, 1)$ aralığı üzerinde ve birim kare üzerinde çalıştırın. Küçük $\mu$ için yineleme terimleri $0$'a gider. Gitmedikleri ilk $\mu$'yü ikiye bölme yöntemiyle bulun. `examples/N11/maximum` içindeki `FirstMu`'yu kullanın. Bölgenin ve ızgaranın $\lambda_1$'iyle karşılaştırın. Program, maksimum $0.001$'in altına inince durur. Bu, yanıtı ne kadar değiştirir?
:::

::: exercise exr:emx-lean-maximum {level=2 lean=true}
Lean'de ispatlayın: $u$, $(0, 1)$ üzerinde $C^2$ sınıfından ve orada $-u'' < 0$ ise $u$'nun $(0, 1)$'de yerel maksimumu yoktur. Mathlib'in bir yerel *minimum* için ikinci türev testini kullanın.
:::

## Konuşalım

- Bu bölümün hangi ispatları tek bir noktaya bakar, hangileri ölçüsü pozitif olan bir kümeye bakar? Her tür, $u$'nun hangi özelliklerine ihtiyaç duyar?
- “Problem simetriktir, dolayısıyla çözüm simetriktir.” Bunun yanlış olduğu bir örnek verin ve @thm:emx-moving-planes teoreminin ne eklediğini söyleyin.
- Proje: bir kareyi ızgara noktalarıyla doldurun ve sınırdaki değerleri sabit tutun. Her iç değerin yerine, elle ya da bir hesap tablosunda, yeniden ve yeniden dört komşusunun ortalamasını koyun. Bir kez aşağıdan, bir kez yukarıdan başlayın. İki tablo ne zaman iki basamağa kadar uyuşur?
