---
title: Student t dağılımı
source: content/P2-statistics/02-sampling-laws/06-sdist-t.md
source_hash: "765a930c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal bir örneklem için $\frac{\sqrt n(\overline{X} - \mu)}{\sigma}$ standart normaldir. $\sigma$ bilinmediğinde doğal adım, yerine $S$ koymaktır. Yeni oran normal değildir: $S$ rastgeledir ve bazen $\sigma$'dan çok küçük çıkar, bu da oranı büyütür. Gosset bu problemle Dublin'deki Guinness bira fabrikasında, dört ile on arasında sayıdan oluşan örneklemlerde karşılaştı ve onu 1908'de çözdü [@student1908]. Bu kısım onun dağılımını türetir.

## Tanım ve yoğunluk

::: definition def:sdist-t ($t$ dağılımı)
$Z$ ve $V$ bağımsız olsun, $Z \sim \mathcal{N}(0, 1)$ ve $V \sim \chi^2(k)$ olsun.
$$ T = \frac{Z}{\sqrt{V / k}} $$
rastgele değişkeninin dağılımına $k$ serbestlik dereceli **t dağılımı** (t distribution) denir. Buna Student $t$ dağılımı da denir. $T \sim t(k)$ yazarız.
:::

::: lean def:sdist-t
:::

$\sqrt{V/k}$ paydasının karesinin ortalaması $\mathbb{E}[\frac{V}{k}] = 1$'dir ve payda büyük bir $k$ için 1'e yakındır. Küçük bir $k$ için çoğu zaman küçüktür ve o zaman $T$ büyük olur.

::: proposition prop:sdist-t-density ($t$ dağılımının yoğunluğu) {lean="none: Mathlib has no Student law and no density of a quotient of independent variables; the proof is long"}
$t(k)$ dağılımının yoğunluğu şudur:
$$ f_k(t) = \frac{\Gamma\big(\frac{k + 1}{2}\big)}{\sqrt{k\pi} \, \Gamma\big(\frac{k}{2}\big)} \Big(1 + \frac{t^2}{k}\Big)^{-(k+1)/2} , \qquad t \in \mathbb{R} . $$ {#eq:sdist-t-density}
:::

::: proof
$(Z, V)$ ikilisinin $\mathbb{R} \times (0, \infty)$ üzerindeki ortak yoğunluğu $\varphi(z) g_k(v)$'dir. Burada $g_k$, @eq:sdist-chi-squared-density içindeki $\chi^2(k)$ yoğunluğudur. Değişkenleri $t = \frac{z}{\sqrt{v/k}}$ ve $w = v$ olacak biçimde değiştirin. $z = t\sqrt{w/k}$, $v = w$ ters dönüşümü, $\mathbb{R} \times (0, \infty)$ üzerinde birebir örtendir ve Jacobi determinantı $\sqrt{w/k}$'dir. @thm:jd-change-of-variables gereğince $(T, W)$ ikilisinin yoğunluğu $\varphi(t\sqrt{w/k}) \, g_k(w) \sqrt{w/k}$'dir. $w$ üzerinden integral alın:
$$ f_k(t) = \frac{1}{\sqrt{2\pi k} \, 2^{k/2} \, \Gamma(k/2)} \int_0^\infty w^{\frac{k+1}{2} - 1} \exp\Big(-\frac{w}{2}\Big(1 + \frac{t^2}{k}\Big)\Big) \, dw . $$
$a = \frac{k+1}{2}$ ve $c = \frac12(1 + \frac{t^2}{k})$ ile $\int_0^\infty w^{a-1}e^{-cw} \, dw = \Gamma(a)c^{-a}$ gama integrali, $\Gamma(\frac{k+1}{2}) \, 2^{(k+1)/2} (1 + \frac{t^2}{k})^{-(k+1)/2}$ değerini verir. 2'nin kuvvetlerinden $\frac{\sqrt 2}{\sqrt{2\pi k}} = \frac{1}{\sqrt{k\pi}}$ kalır; bu da @eq:sdist-t-density eşitliğini verir.
:::

Yoğunluk 0 etrafında simetriktir ve çan biçimindedir, ama kuyrukları $e^{-t^2/2}$ gibi değil, $|t|^{-(k+1)}$ gibi azalır. Bu yüzden $\mathbb{E}[|T|^r]$ yalnızca $r < k$ için sonludur. $k > 2$ için $Z$ ile $V$'nin bağımsızlığı ve gama dağılımının $\mathbb{E}[\frac1V] = \frac{1}{k - 2}$ değeri şunu verir:
$$ \operatorname{Var}(T) = k \, \mathbb{E}[Z^2] \, \mathbb{E}\Big[\frac1V\Big] = \frac{k}{k - 2} . $$
$k = 1$ için @eq:sdist-t-density içindeki sabit $\frac{\Gamma(1)}{\sqrt\pi \, \Gamma(1/2)} = \frac1\pi$'dir ve $f_1(t) = \frac{1}{\pi(1 + t^2)}$ olur: $t(1)$ dağılımı, P1'in Cauchy dağılımıdır (@def:cauchy-law) ve ortalaması yoktur. Öbür uçta $t(k)$, $\mathcal{N}(0, 1)$'e yaklaşır.

::: corollary cor:sdist-t-limit ($t$ dağılımı normal dağılıma yakınsar)
$T_k \sim t(k)$ olsun. O zaman her gerçek $x$ için $k \to \infty$ iken $\mathbb{P}(T_k \le x) \to \Phi(x)$ olur.
:::

::: proof
$V = v$ verildiğinde $Z$ hâlâ standart normaldir, bu yüzden kule kuralı (@thm:tower-rule) $\mathbb{P}(T_k \le x) = \mathbb{E}[\Phi(x\sqrt{V/k})]$ eşitliğini verir. $x$'i ve $\varepsilon > 0$'ı sabitleyin ve $|u - 1| < \delta$ için $|\Phi(x\sqrt u) - \Phi(x)| < \varepsilon$ olacak biçimde bir $\delta > 0$ alın. Fark her $u$ için en çok 1'dir, bu yüzden $\operatorname{Var}(\frac Vk) = \frac2k$ ile Chebyshev eşitsizliğinden (@thm:chebyshev-inequality) şu bulunur:
$$ |\mathbb{P}(T_k \le x) - \Phi(x)| \le \varepsilon + \mathbb{P}\Big(\Big|\frac Vk - 1\Big| \ge \delta\Big) \le \varepsilon + \frac{2}{k\delta^2} , $$
ve bu, yeterince büyük her $k$ için $2\varepsilon$'dan küçüktür.
:::

::: lean cor:sdist-t-limit
:::

@fig:sdist-t-densities içindeki resim yoğunlukları karşılaştırır. Ortada eğriler $k \ge 10$ için birbirine yakındır. Kuyruklarda ise büyük çarpanlarla ayrılırlar; sağ panelin logaritmik ölçeği bunu gösterir. $\mathbb{P}(T > 3)$ kuyruğu $k = 1$ için 0.102, $k = 3$ için 0.0288, $k = 10$ için 0.0067 ve normal dağılım için 0.00135'tir.

::: figure fig:sdist-t-densities {fig=p2-sdist-t-densities width=1}
Solda: $t(1)$, $t(3)$, $t(10)$ ve $\mathcal{N}(0, 1)$ yoğunlukları. $t$ yoğunlukları 0'da daha alçak, kuyruklarda daha yüksektir. Sağda: $0 \le x \le 6$ için $\mathbb{P}(T > x)$ üst kuyruğu, logaritmik ölçekte. Normal kuyruk $e^{-x^2/2}$ gibi, $t(k)$ kuyruğu $x^{-k}$ gibi düşer.
:::

## Studentlaştırılmış ortalama

::: corollary cor:sdist-t-normal-sample (Normal bir örneklemin studentlaştırılmış ortalaması)
$X_1, \ldots, X_n$ b.a.d. $\mathcal{N}(\mu, \sigma^2)$ olsun ve $n \ge 2$ olsun. O zaman
$$ \frac{\sqrt n \, (\overline{X} - \mu)}{S} \sim t(n - 1) . $$ {#eq:sdist-studentized}
:::

::: proof
$Z = \frac{\sqrt n(\overline{X} - \mu)}{\sigma}$ ve $V = \frac{(n - 1)S^2}{\sigma^2}$ alın. @thm:sdist-normal-sample gereğince $Z \sim \mathcal{N}(0, 1)$ ve $V \sim \chi^2(n - 1)$'dir. Bunlar bağımsızdır, çünkü $Z$, $\overline{X}$'in; $V$ ise $S^2$'nin bir fonksiyonudur. Böylece $\frac{Z}{\sqrt{V/(n-1)}} \sim t(n - 1)$ olur. Bu oranda $\sigma$ sadeleşir:
$$ \frac{Z}{\sqrt{V/(n - 1)}} = \frac{\sqrt n(\overline{X} - \mu)/\sigma}{S/\sigma} = \frac{\sqrt n(\overline{X} - \mu)}{S} . $$
:::

::: lean cor:sdist-t-normal-sample
:::

@eq:sdist-studentized içindeki niceliğe, yani ortalamanın hatasının, ortalamanın kestirilen standart hatası olan $\frac{S}{\sqrt n}$'ye oranına **studentlaştırılmış ortalama** (studentized mean) denir. Dağılımı $\mu$'ye ve $\sigma$'ya bağlı değildir, bu yüzden Bölüm 5 ve 6'nın pivotudur. $T \sim t(k)$ için $\mathbb{P}(T > t_{k,\alpha}) = \alpha$ ile tanımlanan üst nokta $t_{k,\alpha}$ ve dağılımın simetrisiyle şu elde edilir:
$$ \mathbb{P}\Big(\Big|\frac{\sqrt n(\overline{X} - \mu)}{S}\Big| \le t_{n-1,\alpha/2}\Big) = 1 - \alpha . $$
$t_{k,0.025}$ noktaları $k = 1, 2, 5, 30, 100$ için 12.706, 4.303, 2.571, 2.042 ve 1.984'tür ve @cor:sdist-t-limit sonucunun söylediği gibi $z_{0.025} = 1.960$'a doğru azalır.

::: example ex:sdist-sleep (Student'in uyku verileri)
Kitabın girişi, Gosset'in 1908'de kullandığı verilerin hikâyesini anlatmıştı. On hasta bir ilaçla ötekine göre ortalama 1.58 saat fazla uyudu ve on farkın standart sapması $s = 1.23$ saatti. İlaçlar aynı etkiyi yapıyorsa farklar $\mathcal{N}(0, \sigma^2)$ dağılımından bir örneklemdir ve @cor:sdist-t-normal-sample gereğince studentlaştırılmış ortalama
$$ t = \frac{\sqrt{10} \cdot 1.58}{1.23} = 4.06 $$
bir $t(9)$ değeridir. $T \sim t(9)$ için $|T| \ge 4.06$ olasılığı 0.0028'dir, bu yüzden farkı rastlantıyla açıklamak zordur. Normal dağılım $\mathbb{P}(|Z| \ge 4.06) \approx 0.00005$ verirdi, yani bunun yaklaşık ellide biri: on sayıyla normal dağılım kanıtı olduğundan güçlü gösterir.
:::

::: check chk:sdist-t
1. $T \sim t(10)$ olsun. $t_{10,0.025} = 2.228$ değerini kullanarak $\mathbb{P}(-2.228 \le T \le 2.228)$ ve $\mathbb{P}(T < -2.228)$ değerlerini bulun.
2. Canan 9 şişeyi ölçüyor: $\overline{x} = 502.1$ ml ve $s = 2.4$ ml. $\mu = 500$ için studentlaştırılmış ortalamayı hesaplayın ve $t_{8,0.025} = 2.306$ ile karşılaştırın.
3. $t(2)$ dağılımının ortalaması olduğu hâlde varyansı neden yoktur?
:::
