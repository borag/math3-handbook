---
title: "Doğru üzerinde ısı ve dalgalar"
source: content/N12-spectral-theory/05-stone-theorem/01-ston-opening.md
source_hash: "cb3f136d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$H^2(\mathbb{R}^n)$ üzerinde $H = -\Delta$ olsun. $u_t = \Delta u$ ısı denklemi ve $u_t = i \Delta u$ serbest Schrödinger denklemi, $e^{-4\pi^2 t |\xi|^2}$ ve $e^{-4\pi^2 i t |\xi|^2}$ çarpanlarıyla çözülür (@thm:fpde-heat, @thm:fpde-schrodinger). @prop:spub-laplacian gereğince her Borel $f$ için $f(H) = \mathcal{F}^{-1} M_{f(4\pi^2 |\xi|^2)} \mathcal{F}$'dir, dolayısıyla şunlar geçerlidir:
$$ e^{-tH} = \mathcal{F}^{-1} M_{e^{-4\pi^2 t |\xi|^2}} \mathcal{F} \quad (t \ge 0) , \qquad e^{-itH} = \mathcal{F}^{-1} M_{e^{-4\pi^2 i t |\xi|^2}} \mathcal{F} \quad (t \in \mathbb{R}) . $$ {#eq:ston-free-groups}
$U(t) = e^{-itH}$ operatörleri, çarpanlarının modülü $1$ olduğundan üniterdir ve $U(s) U(t) = U(s + t)$'dir. $u \in L^2(\mathbb{R}^n)$ için baskın yakınsaklık (@thm:mct-dominated) ve Plancherel teoremi (@thm:plch-plancherel), $t \to 0$ iken $\lVert U(t) u - u \rVert^2 = \int |e^{-4\pi^2 i t |\xi|^2} - 1|^2 |\hat u(\xi)|^2 \, d\xi \to 0$ verir.

::: example ex:ston-free-gaussian (Bir Gauss fonksiyonu üzerinde serbest Schrödinger grubu)
$n = 1$ ve $u(x) = e^{-\pi x^2}$ olsun; o zaman @thm:ftr-gaussian gereğince $\hat u(\xi) = e^{-\pi \xi^2}$'dir. $U(t) u$'nun dönüşümü $e^{-\pi (1 + 4\pi i t) \xi^2}$'dir. @thm:ftr-gaussian teoreminin formülü, $a$'ya göre analitiklik nedeniyle, $\operatorname{Re} a > 0$ olan $e^{-\pi a x^2}$ için de geçerlidir, dolayısıyla şunlar elde edilir:
$$ U(t) u (x) = (1 + 4\pi i t)^{-1/2} \exp ( -\frac{\pi x^2}{1 + 4\pi i t} ) , \qquad |U(t) u (x)|^2 = \frac{1}{\sqrt{1 + 16\pi^2 t^2}} \exp ( -\frac{2\pi x^2}{1 + 16\pi^2 t^2} ) , $$ {#eq:ston-free-gaussian}
burada karekökün $t = 0$'da pozitif olan dalı alınır. Genişlik $(1 + 16\pi^2 t^2)^{1/2}$ gibi büyür, integral ise $1/\sqrt 2$ olarak kalır (@fig:ston-opening).
:::

Demek ki N8'in çarpanları, güçlü sürekli olan bir $U(t)$ üniter grubu verir ve $-\Delta$ bu gruptan geri elde edilir: $u \in H^2(\mathbb{R}^n)$ için $(U(t) u - u)/t$'nin dönüşümü $(e^{-4\pi^2 i t |\xi|^2} - 1) \hat u / t$'dir; bu, baskın yakınsaklık gereğince $L^2$'de $-4\pi^2 i |\xi|^2 \hat u$'ya yakınsar, dolayısıyla $(U(t) u - u)/t \to -i H u$ olur. Hangi üniter aileler öz-eşlenik bir $A$ için $e^{itA}$'dır ve $A$ nasıl bulunur? @sec:ston-calculus hesabı genişlettikten sonra @sec:ston-stone bunu yanıtlar.

::: check chk:ston-opening
1. @eq:ston-free-gaussian ile, $|U(t) u (0)|^2$ tepe değerinin $t = 0$'daki değerinin yarısı olduğu $t > 0$ anını bulun.
2. $u = e^{-\pi x^2}$ için $\lVert e^{-tH} u \rVert$'yi bularak, $t > 0$ için $e^{-tH}$'nin üniter olmadığını gösterin.
:::
