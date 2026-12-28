---
title: "Sürekli zamanda iflas"
source: content/P4-stochastic-processes/12-continuous-martingales/01-ctm-opening.md
source_hash: "8210c078"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küçük bir firmanın sermayesi $2$ birimdir. Sermayesi rastgele biçimde yükselip alçalır ve firma her birim zamanda ortalama yarım birim kaybeder. Sahibi, sermaye $3$'e ulaşırsa firmayı satar, $0$'a ulaşırsa kapatır. Satışın olasılığı nedir ve firma ortalama ne kadar yaşar?

$B$ bir Brown hareketi olsun ve şunları alalım:
$$ X_t = B_t + \mu t , \qquad \tau = \inf\{t \ge 0 : X_t \notin (-b, a)\} . $$ {#eq:ctm-opening}
Sermayedeki değişim, sürüklenmesi $\mu = -\frac12$ olan $X_t$'dir. $X$, $-b = -2$'den önce $a = 1$'e ulaşırsa firma satılır. Demek ki $\mathbb{P}(X_\tau = a)$ ve $\mathbb{E}[\tau]$ değerlerini soruyoruz.

$\mu = 0$ için cevaplar @prop:brown-exit önermesindedir. Satışın olasılığı $\frac{b}{a+b} = \frac23$, ortalama süre $ab = 2$'dir. Kayıplar satışı daha az olası yapmalıdır. Bunun ne kadar olduğunu ve ortalama sürenin hangi yönde değiştiğini tahmin etmek daha zordur (@fig:ctm-opening).

::: figure fig:ctm-opening {fig=p4-ctm-opening width=1.0}
$X_t = B_t - \frac12 t$ sürecinin $(-2, 1)$ aralığından çıkışa kadar simüle edilmiş altı yolu, $7$ numpy tohumuyla, inceliği $\frac{1}{500}$ olan bir ızgara üzerinde. Kesikli doğru sürüklenmedir. İşaretli noktalar yolların uçlarıdır: iki yol $1$ düzeyinde, dört yol $-2$ düzeyinde biter.
:::

Bir yürüyüş bir tahmin verir. $\frac a\delta$ ve $\frac b\delta$ tam sayı olsun ve bir yürüyüş her $\delta^2$ süresinde $\pm \delta$ kadar bir adım atsın; yukarı adımın olasılığı $\frac12 (1 + \mu \delta)$ olsun. Adımlarının ortalaması $\mu \delta^2$'dir, dolayısıyla birim zamandaki sürüklenmesi $\mu$'dür ve birim zamandaki varyansı $1$'e yakındır. @prop:gamblers-ruin gereğince, $\rho = \frac{1 - \mu \delta}{1 + \mu \delta}$ ile, $-b$'den önce $a$'ya şu olasılıkla ulaşır:
$$ \frac{1 - \rho^{b/\delta}}{1 - \rho^{(a+b)/\delta}} \longrightarrow \frac{1 - e^{-2 \mu b}}{1 - e^{-2 \mu (a + b)}} \qquad (\delta \to 0) , $$ {#eq:ctm-walk-guess}
çünkü $\rho^{1/\delta} \to e^{-2\mu}$ olur. Firma için bu değer $\frac{1 - e^2}{1 - e^3} = 0.3348$'dir. Kayıplar satışın olasılığını yarıya indirir. Bu tahmin bir ispat değildir, çünkü yürüyüşün ve çıkışının $X$'e ve $\tau$'ya yakınsadığını göstermedik.

Bir program tahmini test edebilir. Program bir $h$ zaman adımında $x$'ten $y$'ye gider. Yalnızca bu iki değere bakmamalıdır, çünkü yol aradaki sürede aralıktan çıkıp geri dönebilir.

::: algorithm alg:ctm-exit (Bir aralıktan çıkış)
Uzunluğu $h$ olan bir adımın uçlarındaki $x, y < a$ değerleri verildiğinde, yol bu arada $a$'ya $e^{-2(a - x)(a - y)/h}$ olasılıkla ulaşır. @ex:ctm-bridge bunu ispatlar. `Crosses` fonksiyonu bunu kullanır.

```go file=examples/P4/ctmart/ctmart.go region=exit
// Exit follows B(t) + mu t in steps of length h until it leaves (-b, a). It
// returns the end of the last step, and whether the path left at a.
func Exit(rng *rand.Rand, mu, a, b, h float64) (t float64, top bool) {
    for x := 0.0; ; {
        y := x + mu*h + math.Sqrt(h)*rng.NormFloat64()
        t += h
        if y >= a || y > -b && Crosses(rng, x, y, a, h) {
            return t, true
        }
        if y <= -b || Crosses(rng, -x, -y, b, h) {
            return t, false
        }
        x = y
    }
}
```
:::

::: lean alg:ctm-exit
:::

$h = \frac{1}{50}$ ve $2$ tohumuyla, $40000$ çalıştırmada satışların oranı $0.3305$, ortalama süre $2.0091$'dir. Kesin değerlerin $\frac12$ ve $1$ olduğu $a = b = 1$ ve $\mu = 0$ için $1$ tohumu $0.5013$ ve $1.0057$ verir. Her çalıştırmada süre, $h$'den az bir farkla fazla uzundur. İki ucu da geçen bir adımın olasılığı burada ihmal edilebilir.

Demek ki ortalama süre hâlâ $2$'ye yakındır. @prop:ctm-wald iki sayıyı da kesin olarak verir. İspat iki martingali $\tau$'da durdurur ve bu bölüm bunun için gereken teoriyi kurar. Sonra yolun rastgele bir zamandan sonra ne yaptığını sorar ve yolu böyle bir zamanda yansıtır. Bu, maksimumun, geçiş zamanlarının ve son sıfırın dağılımını verir.

::: check chk:ctm-opening
1. @eq:ctm-walk-guess, $a = b = 1$ ve $\mu = 1$ için ne verir?
2. Firmanın ne kapandığını ne de satıldığını varsayın. $X$'in herhangi bir anda $1$ düzeyine ulaşma olasılığını @eq:ctm-walk-guess ifadesinin hangi limiti verir?
3. Bir program yalnızca ızgara anlarına bakıyor. Bulduğu çıkış zamanı ortalama olarak fazla büyük müdür, fazla küçük müdür?
:::
