---
title: Çarpımlar ve yansıma formülü
source: content/N5-complex-analysis/12-gamma-zeta/05-gz-gamma-product.md
source_hash: "0c49346e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Euler integrali $\Gamma$'nın bir tanımıdır. Bu kısım ikincisini verir: rasyonel fonksiyonların limiti olarak bir tanım. Bu tanım bütün tanım kümesinde geçerlidir. $\Gamma$'nın başlıca özdeşlikleri ondan çıkar.

## Gauss limiti ve Weierstrass çarpımı

::: theorem thm:gz-gamma-product (Gauss limiti ve Weierstrass çarpımı) {lean="none: this library has the limit of Gauss, but not the Weierstrass product"}
Her $z \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$ için şu eşitlik geçerlidir:
$$ \Gamma(z) = \lim_{n \to \infty} \frac{n! \, n^z}{z (z + 1) \cdots (z + n)} . $$ {#eq:gz-gauss}
$\frac{1}{\Gamma}$ fonksiyonu bir tam fonksiyona genişletilebilir ve $\gamma$ Euler sabiti olmak üzere şu eşitlik geçerlidir:
$$ \frac{1}{\Gamma(z)} = z e^{\gamma z} \prod_{k = 1}^{\infty} \Big( 1 + \frac{z}{k} \Big) e^{-z/k} , $$ {#eq:gz-weierstrass}
burada kısmi çarpımlar $\mathbb{C}$ üzerinde yerel düzgün yakınsar.
:::

::: proof
$G_n(z)$, @eq:gz-gauss içindeki kesir olsun. Önce $\operatorname{Re} z = x > 0$ olsun. $t = nu$ yerine koyma ve $n$ kez kısmi integrasyon şunu verir:
$$ \int_0^n t^{z - 1} \Big( 1 - \frac{t}{n} \Big)^n \, dt = n^z \int_0^1 u^{z - 1} (1 - u)^n \, du = G_n(z) . $$
$0 \le t \le n$ için $0 \le e^{-t} - (1 - \frac{t}{n})^n \le \frac{t^2}{n} e^{-t}$ olur. Böylece $|\Gamma(z) - G_n(z)|$, en çok $\frac{\Gamma(x + 2)}{n} + \int_n^\infty t^{x - 1} e^{-t} \, dt$ kadardır ve bu $0$'a yakınsar. Bu, @eq:gz-gauss eşitliğini $\operatorname{Re} z > 0$ için ispatlar.

Şimdi $n^{-z} = e^{-z \ln n}$ ve $H_n = \sum_{k \le n} \frac1k$ yazın. O zaman şu eşitlik geçerlidir:
$$ \frac{1}{G_n(z)} = z \, e^{z (H_n - \ln n)} \prod_{k = 1}^{n} \Big( 1 + \frac{z}{k} \Big) e^{-z/k} . $$
$R > 0$ sabitleyin. $k \ge 2R$ ve $|z| \le R$ için $(1 + \frac{z}{k}) e^{-z/k}$ çarpanı, esas logaritma $h_k(z) = \operatorname{Log}(1 + \frac zk) - \frac zk$ ile $e^{h_k(z)}$ biçimindedir ve $|h_k(z)| \le \frac{|z|^2}{k^2}$ olur. M-testi (@prop:nsp-m-test) gereğince $h_k$ fonksiyonlarının toplamı $|z| \le R$ üzerinde düzgün yakınsar, bu yüzden $k \ge 2R$ olan çarpanların çarpımı düzgün yakınsar. Sonlu sayıdaki diğer çarpanlar, polinomlarla üstel fonksiyonların çarpımıdır. $H_n - \ln n \to \gamma$ olduğundan (@cor:euler-constant), $\frac{1}{G_n}$ dizisi $\mathbb{C}$ üzerinde yerel düzgün olarak @eq:gz-weierstrass eşitliğinin sağ tarafı $E(z)$'ye yakınsar. @thm:cif-weierstrass gereğince $E$ bir tam fonksiyondur. $\operatorname{Re} z > 0$ üzerinde $E \Gamma = 1$ olur, bu yüzden özdeşlik teoremi gereğince $\Gamma$'nın bütün tanım kümesinde $E \Gamma = 1$ olur. Bu, @eq:gz-weierstrass eşitliğini verir ve @eq:gz-gauss her $z$ için ondan çıkar.
:::

::: corollary cor:gz-gamma-no-zeros (Gama fonksiyonunun sıfırı yoktur)
Her $z \in \mathbb{C} \setminus \{0, -1, -2, \dots\}$ için $\Gamma(z) \ne 0$ olur. Böylece $\frac{1}{\Gamma}$, sıfırları $0, -1, -2, \dots$ noktalarındaki basit sıfırlar olan bir [[entire-function]] olur.
:::

::: proof
$\Gamma$'nın tanım kümesinde $E \Gamma = 1$ olduğundan orada $\Gamma$'nın sıfırı yoktur. $E$'nin sıfırları, çarpanların $-k$ sıfırlarıdır ve her biri basittir.
:::

::: lean cor:gz-gamma-no-zeros
:::

## Yansıma formülü

::: theorem thm:gz-reflection (Yansıma formülü)
Her $z \in \mathbb{C} \setminus \mathbb{Z}$ için şu eşitlik geçerlidir:
$$ \Gamma(z) \, \Gamma(1 - z) = \frac{\pi}{\sin \pi z} . $$ {#eq:gz-reflection}
:::

::: proof
İki taraf da $\mathbb{C} \setminus \mathbb{Z}$ bölgesinde holomorftur, bu yüzden özdeşlik teoremi gereğince @eq:gz-reflection eşitliğini $0 < z = a < 1$ için ispatlamak yeter. Fubini teoremi ve iç integralde $s = tx$ yerine koyma şunu verir:
$$ \Gamma(a) \Gamma(1 - a) = \int_0^\infty \int_0^\infty t^{-a} s^{a - 1} e^{-s - t} \, ds \, dt = \int_0^\infty x^{a - 1} \int_0^\infty e^{-t(1 + x)} \, dt \, dx = \int_0^\infty \frac{x^{a - 1}}{1 + x} \, dx . $$
Son integral, @prop:res-keyhole içindeki anahtar deliği konturu gereğince $\frac{\pi}{\sin \pi a}$ değerine eşittir.
:::

::: lean thm:gz-reflection
:::

@fig:gz-reflection içindeki resim iki tarafı gerçek sayı doğrusu üzerinde karşılaştırıyor. $z = \frac12$ için formül yine $\Gamma(\frac12)^2 = \pi$ verir. Yansıma formülü sayesinde $\Gamma$ fonksiyonunun $\operatorname{Re} z < \frac12$ üzerindeki değerleri, $\operatorname{Re} z > \frac12$ üzerindeki değerlerinden elde edilir. Aşağıdaki program bunu kullanır.

::: figure fig:gz-reflection {fig=n5-gz-reflection width=0.5}
$-1.5 < x < 2.5$ üzerinde $\frac{\pi}{\sin \pi x}$ fonksiyonu (vurgulu), $|y| = 8$ düzeyinde kesilmiş, ve tam sayı olmayan $x = \frac{k}{10}$ noktalarında $\Gamma(x) \Gamma(1 - x)$ çarpımları (noktalar). Noktalar eğrinin üzerindedir. $x = \frac12$ noktasında ikisi de $\pi$'dir.
:::

Mathlib'de @eq:gz-reflection eşitliği `Complex.Gamma_mul_Gamma_one_sub` olarak geçer ve @exr:gz-lean alıştırması onu kullanır.

## İkileme formülü

::: theorem thm:gz-duplication (Legendre ikileme formülü)
$2z \notin \{0, -1, -2, \dots\}$ olan her $z$ için şu eşitlik geçerlidir:
$$ \Gamma(z) \, \Gamma\big( z + \tfrac12 \big) = 2^{1 - 2z} \sqrt\pi \, \Gamma(2z) . $$
:::

::: proof
@eq:gz-gauss eşitliğini $z$ ve $z + \frac12$ için $n$ indisiyle, $2z$ için $2n + 1$ indisiyle uygulayın. Paydalar şu eşitlikle ilişkilidir:
$$ \prod_{k = 0}^{n} (z + k) \prod_{k = 0}^{n} \big( z + \tfrac12 + k \big) = 2^{-2n - 2} \prod_{k = 0}^{2n + 1} (2z + k) . $$
Böylece paydalar oranda sadeleşir ve şu eşitlik elde edilir:
$$ \frac{\Gamma(z) \Gamma(z + \frac12)}{\Gamma(2z)} = \lim_{n \to \infty} \frac{(n!)^2 \, 2^{2n + 2} \, n^{1/2}}{(2n + 1)!} \Big( \frac{n}{2n + 1} \Big)^{2z} = 2^{-2z} C , $$
burada $C$, ilk kesrin limitidir ve $z$'ye bağlı değildir. $z = \frac12$ için sol taraf $\Gamma(\frac12) = \sqrt\pi$ olur, bu yüzden $C = 2\sqrt\pi$ bulunur.
:::

::: lean thm:gz-duplication
:::

## Beta fonksiyonu

::: definition def:gz-beta (Beta fonksiyonu)
$\operatorname{Re} a > 0$ ve $\operatorname{Re} b > 0$ için **beta fonksiyonu** (beta function) şöyle tanımlanır:
$$ B(a, b) = \int_0^1 t^{a - 1} (1 - t)^{b - 1} \, dt . $$
:::

::: lean def:gz-beta
:::

::: proposition prop:gz-beta-gamma (Beta ve gama)
$\operatorname{Re} a > 0$ ve $\operatorname{Re} b > 0$ için şu eşitlik geçerlidir:
$$ B(a, b) = \frac{\Gamma(a) \, \Gamma(b)}{\Gamma(a + b)} . $$
:::

::: proof
$\Gamma(a) \Gamma(b)$ çarpımını $(0, \infty)^2$ üzerinde bir çift katlı integral olarak yazın ve $u > 0$, $0 < v < 1$ ve Jacobi determinantı $u$ olacak şekilde $s = uv$, $t = u(1 - v)$ yerine koyun. İntegral, $\int_0^\infty u^{a + b - 1} e^{-u} \, du = \Gamma(a + b)$ ile $B(a, b)$ çarpımına ayrılır. Ayrıntılar @exr:gz-beta alıştırmasında isteniyor.
:::

::: lean prop:gz-beta-gamma
:::

$a = b = \frac12$ için önerme $\int_0^1 \frac{dt}{\sqrt{t(1 - t)}} = \Gamma(\frac12)^2 = \pi$ verir.

## Stirling formülü ve gama fonksiyonunun hesabı

N1'deki Stirling formülü (@thm:stirling) karmaşık argümanlara genişletilebilir. Her $\delta > 0$ için, $|\arg z| \le \pi - \delta$ üzerinde düzgün olarak şu eşitlik geçerlidir:
$$ \operatorname{Log} \Gamma(z) = \Big( z - \frac12 \Big) \operatorname{Log} z - z + \frac12 \ln(2\pi) + O\Big( \frac{1}{|z|} \Big) , $$
burada $\operatorname{Log} \Gamma$, $\Gamma$'nın $\mathbb{C} \setminus (-\infty, 0]$ üzerinde pozitif eksende gerçek olan logaritmasıdır. Bunu ispatsız veriyoruz. Formül, $|y| \to \infty$ iken $|\Gamma(x + iy)|$ değerinin $\sqrt{2\pi} \, |y|^{x - 1/2} e^{-\pi |y|/2}$ gibi azaldığını gösterir.

Lanczos, $\Gamma$'yı $\operatorname{Re} z \ge \frac12$ yarı düzleminin tamamında kayan noktanın tam duyarlığıyla hesaplayan bir seri buldu [@lanczos1964]. $g = 7$ ve dokuz $p_0, \dots, p_8$ sayısıyla bu seri şudur:
$$ \Gamma(z + 1) \approx \sqrt{2\pi} \, (z + g + \tfrac12)^{z + 1/2} e^{-(z + g + 1/2)} \Big( p_0 + \sum_{k = 1}^{8} \frac{p_k}{z + k} \Big) . $$

::: algorithm alg:gz-lanczos (Lanczos ve yansıma ile gama fonksiyonu)
1. girdi: $n \le 0$ biçiminde bir tam sayı olmayan $z$
2. $\operatorname{Re} z < \frac12$ ise:
3. | $\Gamma(1 - z)$ için adım 5'i kullanarak $\pi / (\sin(\pi z) \, \Gamma(1 - z))$ döndürün
4. $w = z - 1$, $x = p_0 + \sum_{k = 1}^{8} p_k / (w + k)$ ve $t = w + g + \frac12$ olsun
5. $\sqrt{2\pi} \, t^{w + 1/2} e^{-t} x$ döndürün
:::

Adım 4 ve 5 seriyi hesaplar.

```go file=examples/N5/zeta/zeta.go region=lanczos
z -= 1
x := complex(lanczos[0], 0)
for i := 1; i < len(lanczos); i++ {
    x += complex(lanczos[i], 0) / (z + complex(float64(i), 0))
}
t := z + complex(lanczosG+0.5, 0)
return complex(math.Sqrt(2*math.Pi), 0) * cmplx.Pow(t, z+0.5) * cmplx.Exp(-t) * x
```

Paketin testleri şunları kontrol eder: $10^{-13}$ bağıl hatayla, $n \le 15$ için $\Gamma(n) = (n - 1)!$ ve $\Gamma(\frac12) = \sqrt\pi$ eşitlikleri, yansıma formülü birkaç noktada, gerçek eksenin dışında $\Gamma(z + 1) = z \Gamma(z)$ ve @exr:gz-gamma-critical içindeki $|\Gamma(\frac12 + it)|^2 = \frac{\pi}{\cosh \pi t}$ özdeşliği.

::: check chk:gz-gamma-product
1. @eq:gz-gauss eşitliğini $z = 1$ noktasında kullanarak limitin $\Gamma(1) = 1$ olduğunu kontrol edin.
2. Yansıma formülünü kullanarak $\Gamma(\frac14) \Gamma(\frac34)$ değerini hesaplayın.
3. @prop:gz-beta-gamma ile $\int_0^1 t^2 (1 - t)^3 \, dt$ değerini hesaplayın.
:::
