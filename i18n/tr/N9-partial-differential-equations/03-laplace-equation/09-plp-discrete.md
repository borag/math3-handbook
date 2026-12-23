---
title: "Ayrık Laplace denklemi"
source: content/N9-partial-differential-equations/03-laplace-equation/09-plp-discrete.md
source_hash: "e429cebd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir ızgara üzerinde ortalama değerler

$Q = (0, 1)^2$ ve $N \ge 2$ olmak üzere $h = \frac1N$ olsun. Izgara noktaları $0 \le i, j \le N$ olan $(ih, jh)$ noktalarıdır. Bir ızgara noktası $Q$ içindeyse iç noktadır; $\partial Q$ üzerindeyse ve köşe değilse sınır noktasıdır. Her $P$ iç noktasının doğuda, batıda, kuzeyde ve güneyde, $h$ uzaklığında dört komşusu $P_{\mathrm e}, P_{\mathrm w}, P_{\mathrm n}, P_{\mathrm s}$ vardır. Izgara üzerindeki bir $U$ fonksiyonu için şunu alın:
$$ \Delta_h U(P) = \frac{U(P_{\mathrm e}) + U(P_{\mathrm w}) + U(P_{\mathrm n}) + U(P_{\mathrm s}) - 4U(P)}{h^2} . $$ {#eq:plp-discrete-laplacian}
$\Delta_h U(P) = 0$ denklemi, $U(P)$'nin dört komşudaki değerlerin ortalaması olduğunu söyler. Demek ki burada ortalama değer özelliği tanımın kendisidir ve maksimum ilkesi önceki gibi çıkar.

::: lemma lem:plp-discrete-maximum (Ayrık maksimum ilkesi)
Bütün iç noktalarda $\Delta_h W \ge 0$ olsun. O zaman $W$'nin iç noktalar ve sınır noktaları üzerindeki maksimumuna bir sınır noktasında ulaşılır.
:::

::: proof
$M$ maksimum olsun ve ona bir $P$ iç noktasında ulaşılsın. O zaman $M = W(P)$ en çok dört komşudaki değerlerin ortalamasıdır ve bu değerlerin hiçbiri $M$'yi aşmaz. Demek ki dördü de $M$'ye eşittir. $P$'den batıya gidin ve akıl yürütmeyi yineleyin. En çok $N - 1$ adımdan sonra, değeri $M$ olan bir sınır noktasına varırız.
:::

::: lean lem:plp-discrete-maximum
:::

$Q$ üzerinde $-\Delta u = f$, $\partial Q$ üzerinde $u = g$ için beş noktalı denklemler şunlardır:
$$ -\Delta_h U = f \ \text{ (iç noktalarda)} , \qquad U = g \ \text{ (sınır noktalarında)} . $$ {#eq:plp-five-point}
Bunlar $(N - 1)^2$ bilinmeyen için $(N - 1)^2$ doğrusal denklemdir. $f = 0$ ve $g = 0$ ise $U$ ve $-U$ için lemma $U = 0$ verir. Homojen sisteminin $0$'dan başka çözümü olmayan bir kare doğrusal sistemin, bütün veriler için tek bir çözümü vardır. Izgara üzerinde teklik, varlığı hemen verir.

::: proposition prop:plp-five-point (Beş noktalı denklemlerin hatası) {lean="none: needs the discrete maximum principle with a comparison function and Taylor bounds for the five-point stencil, a long computation not done here"}
$u$, $\bar Q$'yu içeren bir açık küme üzerinde $C^4$ sınıfından olsun, $Q$ üzerinde $-\Delta u = f$ olsun ve $U$, $g = u$ ile @eq:plp-five-point denklemlerinin çözümü olsun. $\bar Q$ üzerinde $|u_{xxxx}| \le M$ ve $|u_{yyyy}| \le M$ olsun. O zaman bütün iç noktalarda ve sınır noktalarında şu geçerlidir:
$$ |U - u| \le \frac{M h^2}{48} . $$ {#eq:plp-five-point-error}
:::

::: proof
@prop:hder-five-point gereğince iç noktalarda, $\tau = \frac{M h^2}{6}$ ile $|\Delta_h u - \Delta u| \le \tau$'dur. Orada $\Delta_h U = -f = \Delta u$ olduğundan $E = U - u$ hatası $|\Delta_h E| \le \tau$ eşitsizliğini sağlar ve sınır noktalarında $E = 0$'dır.

$c$ karenin merkezi olmak üzere $q(x) = \frac14 |x - c|^2$ olsun. Derecesi $2$ olan polinomlar için $\Delta_h$ operatörü kesindir, dolayısıyla $\Delta_h q = 1$'dir. O zaman $W = \pm E + \tau q$ için $\Delta_h W \ge 0$'dır. @lem:plp-discrete-maximum gereğince $W$, en çok sınır noktaları üzerindeki maksimumuna eşittir; orada $E = 0$ ve $q \le \frac14 \cdot \frac12 = \frac18$'dir. $q \ge 0$ olduğundan $\pm E \le W \le \frac{\tau}{8} = \frac{M h^2}{48}$ elde ederiz.
:::

Bu, aynı ikinci dereceden fonksiyonla, @prop:plp-bound önermesinin ayrık biçimidir. $u = \sin(\pi x) \sinh(\pi y) / \sinh \pi$ için $M = \pi^4$'tür. Program şu hataları bulur:

| $N$ | En büyük hata | $\pi^4 h^2/48$ sınırı | Çarpan |
| --- | --- | --- | --- |
| $8$ | $4.32 \cdot 10^{-3}$ | $3.17 \cdot 10^{-2}$ | |
| $16$ | $1.11 \cdot 10^{-3}$ | $7.93 \cdot 10^{-3}$ | $3.90$ |
| $32$ | $2.78 \cdot 10^{-4}$ | $1.98 \cdot 10^{-3}$ | $3.99$ |
| $64$ | $6.96 \cdot 10^{-5}$ | $4.95 \cdot 10^{-4}$ | $3.99$ |

$h$ yarıya inince hata yaklaşık dörtte birine iner.

::: example ex:plp-grid-center (Izgara üzerinde dörtte bir)
Üst kenarı $1$'de, öteki kenarları $0$'da olan kareyi alın ve $N$ çift sayı olsun; o zaman merkez bir ızgara noktasıdır. Döndürülmüş dört ızgara çözümünün toplamının sınır değerleri $1$'dir, dolayısıyla bütün iç noktalarda $1$'dir. Buradan, çift sayı olan her $N$ için kesin olarak $U(c) = \frac14$'tür. $N = 2$ için bir bilinmeyen vardır; o da $1, 0, 0, 0$'ın ortalamasıdır.

Bu $u$, köşelere kadar $C^4$ sınıfından değildir, dolayısıyla @prop:plp-five-point ona uygulanamaz. İki sıcak köşenin yakınında hata daha büyüktür.
:::

## Gevşetme

Denklemler, ortalama almayı yineleyerek çözülebilir. İç noktaları dolaşın ve $U(P)$'yi, $P$'deki denklemi doğru yapan değerle değiştirin. $1$'den büyük bir $\omega$ çarpanıyla bilerek fazla ileri gitmek daha iyidir.

::: algorithm alg:plp-relax (Bir çarpanla gevşetme)
Girdi: $N$, $f$ ve $g$ fonksiyonları, bir $\omega$ çarpanı ve bir tolerans. Çıktı: @eq:plp-five-point denklemlerinin yaklaşık bir $U$ çözümü.

1. Sınır noktalarında $U = g$, iç noktalarda $U = 0$ alın.
2. Her $P$ iç noktası için, satır satır, dört komşunun ortalaması artı $\frac{h^2}{4} f(P)$ eksi $U(P)$ olarak $d$'yi hesaplayın. $U(P)$'yi hemen $U(P) + \omega d$ ile değiştirin.
3. Bir taramadaki bütün $|d|$'ler en çok tolerans kadar olana dek 2. adımı yineleyin.
:::

```go file=examples/N9/laplace/laplace.go region=sweep
// Sweep does one step of relaxation with the factor omega for
// -Laplace(u) = f, and returns the largest residual that it met.
func Sweep(u Grid, f func(x, y float64) float64, omega float64) float64 {
    n := len(u) - 1
    h := 1 / float64(n)
    worst := 0.0
    for i := 1; i < n; i++ {
        for j := 1; j < n; j++ {
            mean := (u[i+1][j] + u[i-1][j] + u[i][j+1] + u[i][j-1]) / 4
            d := mean + h*h/4*f(float64(i)*h, float64(j)*h) - u[i][j]
            u[i][j] += omega * d
            worst = math.Max(worst, math.Abs(d))
        }
    }
    return worst
}
```

::: proposition prop:plp-relax (Gevşetme yakınsar) {lean="none: Mathlib has no convergence of the Jacobi or Gauss-Seidel relaxation for the discrete Laplacian"}
$0 < \omega < 2$ olan her $\omega$ için ve her başlangıç için, @alg:plp-relax algoritmasının durdurma kuralı olmadan ürettiği değerler @eq:plp-five-point denklemlerinin çözümüne yakınsar.
:::

::: proof
Sınır değerlerini sabit tutun ve şunu alın:
$$ J(U) = \frac12 \sum (U(P) - U(P'))^2 - h^2 \sum_P f(P) U(P) . $$ {#eq:plp-energy}
Birinci toplam, en az biri iç nokta olan komşu çiftleri üzerinden, ikincisi iç noktalar üzerindendir. $J$, öteki değerler sabit tutulduğunda $U(P)$'nin fonksiyonu olarak, $2U(P)^2$ artı daha düşük dereceli terimlerdir ve türevi $4U(P) - \sum U(P') - h^2 f(P) = -4d$'dir. Demek ki $U(P)$'nin $\omega d$ kadar değişmesi $J$'yi şu kadar değiştirir:
$$ -4d \cdot \omega d + 2 (\omega d)^2 = -2\omega(2 - \omega) d^2 \le 0 . $$ {#eq:plp-energy-step}
$J$'nin ikinci dereceden kısmı $U \ne 0$ için pozitiftir. Gerçekten de sınır değerleri $0$ olan bir ızgara fonksiyonu için bu kısım $0$ ise bütün komşuların değerleri eşittir ve $U = 0$'dır. Demek ki $J$ alttan sınırlıdır ve bütün $d^2$'lerin bütün adımlar üzerinden toplamı sonludur. Dolayısıyla $d \to 0$ olur.

Bir taramada her değer en çok $\omega \max |d|$ kadar değişir. Demek ki taramadan sonra bütün denklemlerin artıkları da küçüktür ve taramadan taramaya $0$'a yakınsar. Sistemin matrisi tersinirdir, dolayısıyla değerler çözüme yakınsar.
:::

Durağan durumun $J$ enerjisi en küçüktür. Bölüm 8 bunu Laplace denkleminin kendisi için ispatlar. Hız, $\omega$'ya güçlü biçimde bağlıdır. $N = 32$ ve bir kenarı sıcak olan kare için program, $|d| \le 10^{-10}$ olana dek $\omega = 1$ ile $1820$ tarama ister, ama $\omega = 1.5$ ile $626$ ve $\omega = 1.82$ ile $137$ tarama ister. $\omega = 1.9$ ile $226$ tarama ister. @fig:plp-relax hatanın nasıl düştüğünü gösteriyor.

::: figure fig:plp-relax {fig=n9-plp-relax width=0.8}
Bir kenarı sıcak olan kare, $N = 32$, üç $\omega$ çarpanıyla: beş noktalı denklemlerin çözümünden en büyük fark, tarama sayısına göre. Düşey ölçek logaritmiktir.
:::

::: pitfall pit:plp-small-change (Küçük bir değişim küçük bir hata değildir)
$\omega = 1$ ile $d$ değişimleri, hatadan çok önce küçülür. $N = 32$ için çok sayıda taramadan sonra hata $|d|$'nin yaklaşık $100$ katıdır. Güvenli bir test, taramadan sonra $|\Delta_h U + f|$'nin en büyük değeri olan $\tau$'yu kullanır. @prop:plp-five-point önermesinin ispatı gereğince hata en çok $\frac{\tau}{8}$'dir.
:::

::: check chk:plp-discrete
1. @eq:plp-five-point denklemlerini $N = 3$ için, $f = 0$ ile, üst sınır noktalarında $1$, ötekilerde $0$ değeriyle elle çözün.
2. $M = \pi^4$ ise @eq:plp-five-point-error hangi $N$'ler için en çok $10^{-6}$ hata güvencesi verir?
3. $\omega = 2$ ile gevşetme $J$'ye ne yapar? Çözüm olmayan bir başlangıçtan yakınsayabilir mi?
:::
