---
title: Bir boyutta Koenigs doğrusallaştırması
source: content/N10-dynamical-systems/02-hartman-grobman/07-hgr-koenigs.md
source_hash: "4b4015a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir boyutta, çeken bir sabit noktada rezonans yoktur ve doğrusal kısma olan eşlenikliğin bir formülü vardır. Koenigs bu formülü 1884 yılında buldu [@koenigs1884]: $x$'in yörüngesini sabit noktaya doğru izleyin ve onu çarpanın kuvvetleriyle ölçekleyin.

::: theorem thm:hgr-koenigs (Koenigs doğrusallaştırması)
$f$, $\mathbb{R}$ içinde $0$ yakınında tanımlı, $f(0) = 0$ ve $f'(0) = \lambda$ olan bir $C^2$ dönüşümü olsun; burada $0 < |\lambda| < 1$. O zaman bir $[-r, r]$ aralığında şu limit vardır ve yakınsama düzgündür:
$$ \varphi(x) = \lim_{n \to \infty} \frac{f^n(x)}{\lambda^n} $$ {#eq:hgr-koenigs}
Ayrıca $\varphi$ görüntüsü üzerine bir $C^1$ difeomorfizmasıdır, $\varphi(0) = 0$ ve $\varphi'(0) = 1$ olur ve şu eşitlik geçerlidir:
$$ \varphi(f(x)) = \lambda \, \varphi(x) . $$ {#eq:hgr-schroeder}
$\psi$, $0$ yakınında $\psi(0) = 0$, $\psi'(0) = 1$ ve $0$ yakınında $\psi \circ f = \lambda \psi$ olan bir $C^1$ dönüşümü ise $0$ yakınında $\psi = \varphi$ olur.
:::

$\varphi$ dönüşümüne $f$'nin $0$ noktasındaki **Koenigs doğrusallaştırması** (Koenigs linearization) denir; buna Koenigs fonksiyonu da denir. @eq:hgr-schroeder eşitliği ise Schröder denklemidir.

::: proof
$M$, $0$ yakınında $\frac12 |f''|$ için bir sınır olsun. Taylor teoremi $|f(x) - \lambda x| \le M x^2$ ve $|f'(x) - \lambda| \le 2M|x|$ verir. $r > 0$ sayısını, $\kappa = |\lambda| + Mr$ için $\kappa^2 < |\lambda|$ olacak kadar küçük seçin. O zaman $|x| \le r$ için $|f(x)| \le (|\lambda| + M|x|)|x| \le \kappa |x|$ olur. Böylece $x_j = f^j(x)$ noktaları $|x_j| \le \kappa^j |x|$ eşitsizliğini sağlar.

*Yakınsama.* $\varphi_n(x) = x_n / \lambda^n$ olsun. O zaman şu eşitsizlik geçerlidir:
$$ |\varphi_{n+1}(x) - \varphi_n(x)| = \frac{|f(x_n) - \lambda x_n|}{|\lambda|^{n+1}} \le \frac{M \kappa^{2n} x^2}{|\lambda|^{n+1}} = \frac{M x^2}{|\lambda|} \Big( \frac{\kappa^2}{|\lambda|} \Big)^n . $$
Sağ taraf yakınsak bir geometrik seridir. Bu yüzden $\varphi_n$, $[-r, r]$ üzerinde düzgün yakınsar ve $\varphi(0) = 0$ olur. $\varphi_n(f(x)) = x_{n+1}/\lambda^n = \lambda \varphi_{n+1}(x)$ olduğundan limit @eq:hgr-schroeder denklemini sağlar.

*Türev.* Zincir kuralı gereğince $\varphi_n'(x) = \prod_{j=0}^{n-1} f'(x_j)/\lambda = \prod_{j=0}^{n-1} (1 + a_j)$ ve $|a_j| \le 2M \kappa^j r / |\lambda|$ olur. Sınırların toplamı sonludur. Bu yüzden çarpımlar sürekli bir fonksiyona düzgün yakınsar. $r$ her $|a_j| < 1$ olacak kadar küçükse bu fonksiyonun sıfırı yoktur. Türevlerin düzgün limitleri hakkındaki teorem gereğince $\varphi$ bir $C^1$ fonksiyonudur ve $\varphi'(x) = \prod_{j \ge 0} f'(x_j)/\lambda$ olur, ayrıca $\varphi'(0) = 1$ olur. Türevi sabit işaretli olan bir $C^1$ fonksiyonu, görüntüsü üzerine bir difeomorfizmadır.

*Teklik.* $0$ yakınında $g = \psi \circ \varphi^{-1}$ olsun. $g$ bir $C^1$ fonksiyonudur, $g(0) = 0$ ve $g'(0) = 1$ olur. $\psi$ ve $\varphi$ için @eq:hgr-schroeder denklemi $g(\lambda y) = \lambda g(y)$ verir. Böylece her $n$ için $g(y) = g(\lambda^n y)/\lambda^n$ olur ve sağ taraf $g'(0) y = y$ değerine yakınsar.
:::

@eq:hgr-koenigs formülü bir algoritmadır. İspat, hatasını $(\kappa^2/|\lambda|)^n$ ile bir sabitin çarpımıyla sınırlar. Bu çarpım, $\kappa$'nın $|\lambda|$'ya yakın olduğu $0$ yakınındaki noktalar için hızla $0$'a yakınsar.

::: algorithm alg:hgr-koenigs (Koenigs fonksiyonu)
1. girdi: $0$ noktasında çeken bir sabit noktası ve $\lambda$ çarpanı olan bir $f$ dönüşümü, çekim havzasında bir $x$ noktası, bir $n$ adım sayısı
2. $y \leftarrow x$, $p \leftarrow 1$
3. $n$ kez tekrarlayın: $y \leftarrow f(y)$, $p \leftarrow \lambda p$
4. $y / p$ değerini döndürün
:::

```go file=examples/N10/linearize/linearize.go region=koenigs
y, p := x, 1.0
for k := 0; k < n; k++ {
    y = f(y)
    p *= lambda
}
return y / p
```

## Bir örnek

$f(x) = x/2 + x^2$ ve $\lambda = \frac12$ olsun. Sabit noktaları, çeken $0$ ve iten $\frac12$ noktalarıdır. $\varphi(x) = x + a x^2 + b x^3 + \cdots$ kuvvet serisi, şu eşitlik sağlandığında @eq:hgr-schroeder denklemini sağlar:
$$ \frac{x}{2} + \Big( 1 + \frac a4 \Big) x^2 + \Big( a + \frac b8 \Big) x^3 + \cdots = \frac x2 + \frac a2 x^2 + \frac b2 x^3 + \cdots , $$
dolayısıyla $a = 4$ ve $b = \frac{32}{3}$ olur. Her katsayı, baş çarpanı $\lambda^m - \lambda$ olan bir doğrusal denklemden bulunur. Burada $\lambda^m$, $\varphi(f(x))$ ifadesinden, $\lambda$ ise $\lambda \varphi(x)$ ifadesinden gelir. Rezonans olmadığı için bu çarpan hiçbir zaman $0$ olmaz. $n = 60$ ile @alg:hgr-koenigs algoritması $\varphi(0.1) = 0.154233$, $\varphi(0.2) = 0.526459$ ve $\varphi(0.3) = 1.638603$ değerlerini verir. `linearize` paketi de @eq:hgr-schroeder denklemini $10^{-12}$ duyarlıkla kontrol eder.

$\varphi$ fonksiyonu teoremdeki aralığın ötesine uzanır. $\varphi(x) = \lambda^{-k} \varphi(f^k(x))$ formülü, $f^k(x)$'i $0$ yakınına getirecek kadar büyük bir $k$ ile, $\varphi$'yi $0$'ın bütün çekim havzasında tanımlar. Bu havza $(-1, \frac12)$ aralığıdır. $(-\frac14, \frac12)$ üzerinde $f$ artandır, $\varphi$ ise $(\varphi(-\frac14), \infty)$ üzerine bir difeomorfizmadır ve $\varphi(-\frac14) = -0.098227$ olur. $x$ iten $\frac12$ noktasına yakınsadıkça $x$'in yörüngesi $\frac12$ yakınında oyalanır ve $\varphi(x)$ değeri sonsuza ıraksar. $-\frac14$ kritik noktasında $\varphi'$ türevi sıfır olur, çünkü $f'(-\frac14) = 0$ ispattaki çarpımın bir çarpanıdır. @fig:hgr-koenigs içindeki resim $\varphi$'yi ve eşlenikliği çizer.

::: figure fig:hgr-koenigs {fig=n10-hgr-koenigs panels=2 width=1.0}
$f(x) = x/2 + x^2$ için Koenigs fonksiyonu. (a) $\varphi$'nin $(-1, \frac12)$ havzası üzerindeki grafiği, $4$ yüksekliğinde kesilmiştir. $0$ yakınındaki kübik yaklaşımı $x + 4x^2 + \frac{32}{3} x^3$ kesik çizgiyle gösterilmiştir. $f(-\frac12 - x) = f(x)$ olduğundan grafik $-\frac14$ kritik noktasına göre simetriktir ve iki ucunda da sınırsız büyür. (b) $f$'nin $x_0 = 0.4$ noktasından başlayan yörüngesi (siyah) ve onun görüntüsü $\varphi(x_n) = \varphi(x_0)/2^n$ (vurgulu), $n$'ye karşı logaritmik ölçekte. Görüntü bir doğru üzerindedir. Yörünge ise $x_n$, $0$'a yakınsarken bu doğruya yaklaşır.
:::

Koenigs teoremi, karmaşık düzlemin $0 < |\lambda| < 1$ olan holomorf dönüşümleri için de aynı ispatla geçerlidir ve bu durumda $\varphi$ holomorf olur. Bu teorem, karmaşık dinamiğin yerel teorisinin başlangıç noktasıdır. Bu teoride $|\lambda| = 1$ durumu, $\lambda = e^{2\pi i \theta}$ içindeki $\theta$ sayısının kesirlerle ne kadar iyi yaklaşıldığına dair sayı teorisi sorularına götürür.

::: check chk:hgr-koenigs
1. $0 < \lambda < 1$ için $f(x) = \lambda x / (1 + x)$ fonksiyonunun Koenigs fonksiyonunu bulun. (İpucu: $1/f(x)$ ifadesini düşünün.)
2. $f(x) = x/2 + x^2$ için $\varphi$ içindeki $x^4$ katsayısını hesaplayın.
3. İspat neden $\lambda \ne 0$ olmasını gerektirir?
:::
