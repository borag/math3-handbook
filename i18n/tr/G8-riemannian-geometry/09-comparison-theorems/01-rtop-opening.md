---
title: "Model düzlemlerde menteşeler"
source: content/G8-riemannian-geometry/09-comparison-theorems/01-rtop-opening.md
source_hash: "ffc54d9f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Model düzlemler

$k \in \mathbb{R}$ için $M_k^2$, $k > 0$ ise yarıçapı $\frac{1}{\sqrt{k}}$ olan küre, $k = 0$ ise $\mathbb{R}^2$ düzlemi, $k < 0$ ise metriği $\frac{1}{|k|}$ ile çarpılmış hiperbolik düzlem olsun. Tam ve basit bağlantılıdır ve sabit $k$ eğriliği vardır. Her noktanın çevresinde metriği, @eq:rmet-sn içindeki $\mathrm{sn}_k$ ile, $dr^2 + \mathrm{sn}_k(r)^2 d\theta^2$'dir. $k > 0$ için $D_k = \frac{\pi}{\sqrt{k}}$, öbür durumlarda $D_k = \infty$ olsun. Bu, $M_k^2$'nin çapıdır. İki fonksiyon daha kullanıyoruz:
$$ \mathrm{cs}_k = \mathrm{sn}_k' , \qquad \mathrm{md}_k(r) = \int_0^r \mathrm{sn}_k(s) \, ds . $$ {#eq:rtop-md}
Demek ki $\mathrm{cs}_1 = \cos$, $\mathrm{cs}_0 = 1$, $\mathrm{cs}_{-1} = \cosh$'tur. Ayrıca $\mathrm{md}_1(r) = 1 - \cos r$, $\mathrm{md}_0(r) = \frac{r^2}{2}$ ve $\mathrm{md}_{-1}(r) = \cosh r - 1$'dir. $\mathrm{sn}_k'' = -k \, \mathrm{sn}_k$'nin integralini alın. Sonuç şudur:
$$ \mathrm{cs}_k' = -k \, \mathrm{sn}_k , \qquad \mathrm{cs}_k + k \, \mathrm{md}_k = 1 . $$ {#eq:rtop-cs}
$(0, D_k)$ üzerinde $\mathrm{sn}_k > 0$ olduğundan $\mathrm{md}_k$ fonksiyonu $[0, D_k]$ üzerinde kesin artandır.

::: definition def:rtop-hinge (Menteşe)
Bir Riemann manifoldunda, aynı $q$ noktasından çıkan birim hızlı bir $\gamma \colon [0, a] \to M$ ve $c \colon [0, b] \to M$ jeodezik çiftine **jeodezik menteşe** (geodesic hinge) denir. Açısı, $\gamma'(0)$ ile $c'(0)$ arasındaki $\alpha \in [0, \pi]$ açısıdır ve uç uzaklığı $d(\gamma(a), c(b))$'dir. $0 \le a, b \le D_k$ için $\operatorname{side}_k(a, b, \alpha)$, $M_k^2$'de kenarları $a$, $b$ ve açısı $\alpha$ olan bir menteşenin uç uzaklığı olsun.
:::

$\operatorname{side}_k(a, b, \alpha)$ sayısı menteşeye bağlı değildir: $M_k^2$'nin bir nokta çevresindeki dönmeleri oradaki yönler üzerinde, izometriler de noktalar üzerinde geçişli etki eder (@prop:rmet-models-symmetric).

::: proposition prop:rtop-cosines (Kosinüs teoremi)
$0 \le a, b \le D_k$ ve $\alpha \in [0, \pi]$ olsun. O zaman $c = \operatorname{side}_k(a, b, \alpha)$ şunu sağlar:
$$ \mathrm{md}_k(c) = \mathrm{md}_k(a - b) + \mathrm{sn}_k(a) \, \mathrm{sn}_k(b) \, (1 - \cos\alpha) . $$ {#eq:rtop-cosines}
$0 < a, b < D_k$ olsun. $\alpha$, $0$'dan $\pi$'ye giderken $c$, $|a - b|$'den $\min(a + b, 2D_k - a - b)$'ye kesin olarak artar.
:::

::: proof
$k = 1$ olsun ve $q$ bir birim vektör olsun. @prop:rgeo-model-geodesics gereğince uçlar, $u, w \perp q$ birim vektörleri ve $\langle u, w \rangle = \cos\alpha$ ile, $x = \cos a \, q + \sin a \, u$ ve $y = \cos b \, q + \sin b \, w$'dir. Dolayısıyla
$$ \cos c = \langle x, y \rangle = \cos a \cos b + \sin a \sin b \cos\alpha = \cos(a - b) - \sin a \sin b \, (1 - \cos\alpha) . $$
Bu, iddiadır. $k = -1$ için $\mathbb{R}^{n,1}$'de $\cosh c = -\langle x, y \rangle$'yi aynı hesapla kullanın. $k = 0$ için bu, düzlemin kosinüs teoreminin $2$'ye bölünmüş hâlidir. Metriği $\frac{1}{|k|}$ ile çarparsak uzunluklar $|k|^{-1/2}$ ile, @eq:rtop-cosines eşitliğinin iki tarafı da $\frac{1}{|k|}$ ile çarpılır. Bu, öbür $k$ değerlerini verir.

Sağ taraf $\alpha$ ile kesin olarak artar, $c$ de öyle. $\alpha = 0$ için $c = |a - b|$ elde ederiz. $\alpha = \pi$ için, toplam formülü gereğince, sağ taraf $\mathrm{md}_k(a + b)$'dir. $a + b \le D_k$ ise $c = a + b$'dir. Değilse $c = 2D_k - a - b$'dir, çünkü $k > 0$ için $\mathrm{md}_k$, $D_k$'ye göre simetriktir.
:::

Demek ki verilen $a, b \in (0, D_k)$ kenarları için, $|a - b| \le c \le \min(a + b, 2D_k - a - b)$ olan her $c$ sayısı tek bir açıya aittir; buna $\angle_k(a, b, c)$ diyoruz. Bu, $M_k^2$'nin kenarları $a, b, c$ olan üçgeninde $c$ kenarının karşısındaki açıdır.

Şimdi $b$ kenarının ucu hareket etsin. Sabit tutulan $a$ ve $\alpha$ için $\hat{y}(t) = \mathrm{md}_k(\operatorname{side}_k(a, t, \alpha))$ fonksiyonu şudur:
$$ \hat{y}(t) = \mathrm{md}_k(a - t) + \mathrm{sn}_k(a) (1 - \cos\alpha) \, \mathrm{sn}_k(t) . $$ {#eq:rtop-model-side}
@eq:rtop-cs gereğince bu, şunun çözümüdür:
$$ \hat{y}'' + k \hat{y} = 1 , \qquad \hat{y}(0) = \mathrm{md}_k(a) , \qquad \hat{y}'(0) = -\mathrm{sn}_k(a) \cos\alpha . $$ {#eq:rtop-model-ode}
Demek ki model düzlemde bir noktadan uzaklık, bir jeodezik boyunca $\mathrm{md}_k$ ile ölçüldüğünde, sabit katsayılı bir doğrusal denklemi sağlar.

## Bütün $k$'ler için bir program

Küçük kenarlar için @eq:rtop-cosines, hemen hemen eşit sayıların bir farkıdır. $\mathrm{md}_k(r) = 2 \, \mathrm{sn}_k(\frac{r}{2})^2$ eşitliği bunu ortadan kaldırır ve şunu verir:
$$ \mathrm{sn}_k(\tfrac{c}{2})^2 = \mathrm{sn}_k(\tfrac{a - b}{2})^2 + \mathrm{sn}_k(a) \, \mathrm{sn}_k(b) \sin^2 \tfrac{\alpha}{2} . $$ {#eq:rtop-half}
Bunu, $\mathrm{sn}_k(x)^2 - \mathrm{sn}_k(y)^2 = \mathrm{sn}_k(x + y) \, \mathrm{sn}_k(x - y)$ ile açı için çözüyoruz.

::: algorithm alg:rtop-model (Model düzlemlerde menteşeler ve üçgenler)
Girdi: $k$ ve aralarındaki açı $\alpha$ olan iki $a$, $b$ kenarı ya da üç $a$, $b$, $c$ kenarı.

1. Üçüncü kenar için $s = \mathrm{sn}_k(\frac{c}{2})$'yi @eq:rtop-half eşitliğinden hesaplayın ve $\mathrm{sn}_k$'nin $[0, \frac{D_k}{2}]$ üzerindeki tersini alın.
2. $c$'nin karşısındaki açı için $\sin^2 \frac{\alpha}{2} = \dfrac{\mathrm{sn}_k(\frac{c + a - b}{2}) \, \mathrm{sn}_k(\frac{c - a + b}{2})}{\mathrm{sn}_k(a) \, \mathrm{sn}_k(b)}$'yi hesaplayın.
:::

```go file=examples/G8/comparison/model.go region=model

// Sn returns sn_k(t).
func Sn(k, t float64) float64 {
    switch r := math.Sqrt(math.Abs(k)); {
    case k > 0:
        return math.Sin(r*t) / r
    case k < 0:
        return math.Sinh(r*t) / r
    }
    return t
}

// Side returns side_k(a, b, g) for sides a, b of at most D_k.
func Side(k, a, b, g float64) float64 {
    u, v := Sn(k, (a-b)/2), math.Sin(g/2)
    s := math.Sqrt(u*u + Sn(k, a)*Sn(k, b)*v*v) // s = Sn(k, c/2)
    switch r := math.Sqrt(math.Abs(k)); {
    case k > 0:
        return 2 / r * math.Asin(min(1, r*s))
    case k < 0:
        return 2 / r * math.Asinh(r*s)
    }
    return 2 * s
}

// Angle returns the angle opposite c in the model triangle with the sides a, b, c.
func Angle(k, a, b, c float64) float64 {
    q := Sn(k, (c+a-b)/2) * Sn(k, (c-a+b)/2) / (Sn(k, a) * Sn(k, b))
    return 2 * math.Asin(math.Sqrt(max(0, min(1, q))))
}
```

::: example ex:rtop-hinges (Kenarları $1$, $1$ ve açısı $60°$ olan menteşe)
Program, $k = 1, 0, -1$ için, @fig:rtop-opening içindeki gibi, $0.86851$, $1$ ve $1.11633$ uç uzaklıklarını verir. Üç kenarı da $1$ olan üçgen için $69.465°$, $60°$ ve $52.643°$ açılarını verir. Demek ki pozitif eğrilik bir menteşenin uçlarını birbirine yaklaştırır ve bir üçgenin açılarını büyük yapar.
:::

Şimdi bir manifold üzerinde yalnızca $K \ge k$ bilinsin. Her menteşenin uç uzaklığı en çok $M_k^2$'deki kadar mıdır? Jacobi alanları kesim noktaları hakkında hiçbir şey bilmez, dolayısıyla uzun kenarlar için bu açık değildir. Birbirine yakın jeodeziklerle başlıyoruz.

::: check chk:rtop-opening
1. $\operatorname{side}_1(\frac{\pi}{2}, \frac{\pi}{2}, \alpha)$'yı ve $\operatorname{side}_1(\pi, t, \alpha)$'yı bulun.
2. $\angle_0(3, 4, 5)$'i hesaplayın. $0.3$, $0.4$, $0.5$ kenarları için $\angle_1$ daha mı büyüktür, daha mı küçüktür?
3. @eq:rtop-model-ode eşitliklerini $k = 0$ için kosinüs teoremiyle doğrulayın.
:::
