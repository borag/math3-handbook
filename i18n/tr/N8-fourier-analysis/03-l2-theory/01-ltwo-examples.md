---
title: "Enerji"
source: content/N8-fourier-analysis/03-l2-theory/01-ltwo-examples.md
source_hash: "46907c57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Çember üzerindeki bir $f$ dalgasının enerjisi $\lVert f \rVert_2^2 = \frac{1}{2\pi} \int_{-\pi}^{\pi} |f(\theta)|^2 \, d\theta$, yani $|f|^2$'nin ortalamasıdır. N7'nin $\langle f, g \rangle = \frac{1}{2\pi} \int_{-\pi}^{\pi} \overline{f(\theta)} \, g(\theta) \, d\theta$ iç çarpımıyla, @def:fser-fourier-coefficient tanımındaki katsayı $\hat f(n) = \langle e_n, f \rangle$ olur. Bir $P = \sum_{|n| \le N} c_n e_n$ trigonometrik polinomu için @eq:fser-orthogonality ortogonallik bağıntıları şunu verir:
$$ \lVert P \rVert_2^2 = \sum_{|n| \le N} |c_n|^2 . $$
Düzlemdeki ortogonal vektörlerde olduğu gibi, toplamın enerjisi harmoniklerin $|c_n|^2$ enerjilerinin toplamıdır. N7 aynı şeyin her $f \in L^2(\mathbb{T})$ için geçerli olduğunu ispatladı:
$$ \lVert f \rVert_2^2 = \sum_{n \in \mathbb{Z}} |\hat f(n)|^2 . $$ {#eq:ltwo-parseval}
Bu, @thm:hilb-trig-complete gereğince tam olan trigonometrik sistem için Parseval özdeşliğidir (@thm:hilb-parseval). Tamlığın oradaki ispatı, @cor:sw-trigonometric yoluyla Stone-Weierstrass teoremini kullandı.

::: example ex:ltwo-triangle (Üçgen dalganın enerjisi)
$f(\theta) = |\theta|$ üçgen dalgası için $\lVert f \rVert_2^2 = \frac{\pi^2}{3} \approx 3.2899$'dur (@chk:fser-circle). Katsayıları $\hat f(0) = \frac{\pi}{2}$, tek sayı olan $n$'ler için $\hat f(n) = -\frac{2}{\pi n^2}$ ve öbür $n$'ler için $0$'dır (@ex:fser-three-waves). Enerjinin $\frac{\pi^2}{4} \approx 2.4674$'ünü ortalama, $\frac{8}{\pi^2} \approx 0.8106$'sını $n = \pm 1$ çifti taşır. Öbür harmoniklerin hepsi birlikte $0.0119$ taşır. Bu paylara uygulandığında @eq:ltwo-parseval, @exr:fser-odd-fourth alıştırmasının 3. maddesinde istendiği gibi $\sum_{k \text{ tek}} k^{-4} = \frac{\pi^4}{96}$ verir.
:::

Üçgen dalganın eğimi $1/k^2$'lerin toplamını yeniden verir. Üçgen dalga sürekli ve parçalı $C^1$'dir; türevi, enerjisi $1$ olan kare dalgadır. @prop:fser-derivative gereğince $f'$ fonksiyonunun katsayıları $i n \hat f(n)$'dir, dolayısıyla $f'$ için @eq:ltwo-parseval şunu söyler:
$$ 1 = \sum_{n \in \mathbb{Z}} n^2 |\hat f(n)|^2 = \frac{8}{\pi^2} \sum_{k \text{ tek}, \, k > 0} \frac{1}{k^2} . $$ {#eq:ltwo-slope}
Demek ki tek sayıların karelerinin terslerinin toplamı $\frac{\pi^2}{8} \approx 1.2337$'dir. @cor:fser-odd-squares bu değeri serinin $0$'daki yakınsaklığından buldu. $\frac{1}{(2m)^2}$ çift terimleri, $\zeta(2) = \sum_{n \ge 1} \frac{1}{n^2}$ toplamının dörtte birini oluşturur. Demek ki $\frac34 \zeta(2) = \frac{\pi^2}{8}$ ve $\zeta(2) = \frac{\pi^2}{6}$ olur; bu, N7'nin testere dişinden bulduğu değerdir (@prop:hilb-basel).

## Örneklerden enerji

$\theta_j = 2\pi j / M$ noktalarındaki $M$ tane $f(\theta_j)$ örneğiyle enerji, yamuk kuralı gereğince, $|f(\theta_j)|^2$ değerlerinin ortalamasına yakındır. @eq:fser-trapezoid içindeki $c_n$ katsayıları, örneklerin ayrık Fourier dönüşümünün $M$'ye bölümüdür. Dönüşüm, bir üniter dönüşümün $\sqrt{M}$ katıdır (@prop:cip-dft-unitary), dolayısıyla $|f(\theta_j)|^2$ değerlerinin ortalaması $\sum_{n=0}^{M-1} |c_n|^2$ toplamına tam olarak eşittir. Bu, $M$ nokta için Parseval özdeşliğidir.

::: algorithm alg:ltwo-energy (Örneklerden enerji)
1. girdi: $\mathbb{T}$ üzerinde bir $f$ fonksiyonu, örneklerin sayısı $M$
2. $e \leftarrow \frac{1}{M} \sum_{j=0}^{M-1} |f(\theta_j)|^2$, burada $\theta_j = 2\pi j / M$
3. $c_0, \dots, c_{M-1} \leftarrow$ örneklerin @eq:fser-trapezoid ile verilen katsayıları
4. birbirine eşit olan $e$ ve $\sum_{n=0}^{M-1} |c_n|^2$ değerlerini döndürün
:::

```go file=examples/N8/parseval/parseval.go region=energy
e := 0.0
for j := 0; j < M; j++ {
    v := f(2 * math.Pi * float64(j) / float64(M))
    e += v * v
}
return e / float64(M)
```

Üçgen dalga ve $M = 1025$ için iki sayı arasındaki fark en çok $10^{-9}$'dur ve ikisinin de $\frac{\pi^2}{3}$'e uzaklığı $10^{-4}$'ten küçüktür.

Bölüm şöyle devam eder. Kısım 3.2 tamlığı Fejér teoreminden yeniden ispatlar. Kısım 3.3 her karesi toplanabilir dizinin bir katsayı dizisi olduğunu gösterir. Kısım 3.4 ve 3.5 pürüzsüzlüğü ve mutlak yakınsaklığı katsayılardan okur. Kısım 3.6 bir ölçünün katsayılarını tanımlar, Kısım 3.7 ise $\zeta(2k)$'yi hesaplar.

::: check chk:ltwo-examples
1. $e_3 + 2 e_{-1}$'in enerjisi nedir?
2. @ex:ltwo-triangle örneğinde $n = \pm 1$ çifti neden $\frac{4}{\pi^2}$ değil de $\frac{8}{\pi^2}$ taşır?
3. Kare dalganın katsayıları, tek sayı olan $n$'ler için $\frac{2}{\pi i n}$'dir. @eq:ltwo-slope, $f'$ yerine kare dalganın türevi konarak, neden kare dalgaya uygulanamaz?
:::
