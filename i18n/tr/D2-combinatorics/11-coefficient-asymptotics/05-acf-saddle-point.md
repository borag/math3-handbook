---
title: Eyer noktası yöntemi
source: content/D2-combinatorics/11-coefficient-asymptotics/05-acf-saddle-point.md
source_hash: "80639cb7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Katsayı bir integral olarak {#sec:acf-saddle-point-link link=N1}

Bu kısım bölümü N1'deki integrallere ve [[power-series|kuvvet serilerine]] bağlar. @sec:acf-saddle-bound kısmındaki eyer noktası sınırı, gerçek değerin, $n$'nin bir kuvveti gibi büyüyen bir katıdır. Eksik çarpanı bir integral bulur. $A(z) = \sum a_k z^k$ serisinin yakınsaklık yarıçapı $R > 0$ olsun ve $0 < r < R$ alın. $z = r e^{i\theta}$ çemberi üzerinde şu eşitlik geçerlidir:
$$ a_n = \frac{1}{2\pi} \int_{-\pi}^{\pi} \frac{A(r e^{i\theta})}{r^n e^{i n \theta}} \, d\theta . $$ {#eq:acf-cauchy}
Bunu görmek için $A(r e^{i\theta}) = \sum_k a_k r^k e^{i k \theta}$ açılımını yazın. Seri $\theta$'ya göre düzgün yakınsar, çünkü terimleri $\lvert a_k \rvert r^k$ ile sınırlıdır ve $\sum \lvert a_k \rvert r^k$ yakınsaktır. Bu yüzden terim terim integral alınabilir. $e^{i(k - n)\theta}$ ifadesinin $[-\pi, \pi]$ üzerindeki integrali $k = n$ için $2\pi$, diğer durumlarda 0'dır. Geriye $a_n$ kalır. Karmaşık analizde @eq:acf-cauchy, katsayılar için Cauchy formülüdür: $A(z)/z^{n+1}$ ifadesinin çember boyunca integralinin $2\pi i$'ye bölünmüş hâli.

Formül her $r$ için geçerlidir ve $r$'nin seçimi formülün işe yarayıp yaramayacağını belirler. Negatif olmayan $a_k$ için integrandın mutlak değeri en çok $A(r)/r^n$ olur ve bu, @thm:acf-saddle-bound sonucunu yeniden verir. $r = r_n$ eyer noktasında integrandın $\theta = 0$ noktasında keskin bir tepesi vardır ve integral bir Gauss integraline yakındır. @fig:acf-saddle-surface içindeki resim, $n = 5$ için $\lvert e^z / z^{n+1} \rvert$ mutlak değerini gösterir. Gerçek eksen boyunca $z = n + 1 = 6$ noktasında bir minimum vardır, bu noktadan geçen çember boyunca ise bir maksimum vardır. Yani bu nokta yüzeyin bir eyer noktasıdır. Çember boyunca alınan integral geçidi en alçak noktasında keser ve değerinin hemen hemen tamamı geçidin yakınından gelir. Bir katsayıyı, eyer noktasından geçen çember üzerindeki integralle tahmin etmeye **eyer noktası yöntemi** (saddle point method) denir.

::: figure fig:acf-saddle-surface {fig=d2-acf-saddle-surface width=0.9}
Gerçek eksen yakınında sağ yarı düzlem üzerinde, sabit bir yükseklikten kesilmiş $\lvert e^z / z^6 \rvert$ yüzeyi. Gerçek eksen boyunca yükseklik, renkli nokta olan $z = 6$ noktasında minimumdur. Yüzey üzerine çizilmiş $\lvert z \rvert = 6$ çemberi boyunca ise aynı noktada maksimumdur. Çember, iki yüksek bölge arasındaki geçidi keser.
:::

## Gauss yaklaşımı

$a_k \ge 0$ olsun ve gerçek $s < \log R$ için $f(s) = \log A(e^s)$ alın. $r = e^s$ ile, @sec:acf-saddle-bound içindeki fonksiyonlar türevlerdir:
$$ f'(s) = \frac{r A'(r)}{A(r)} = a(r), \qquad f''(s) = r \, a'(r) = b(r) . $$
@eq:acf-cauchy integrandı $\exp\bigl(f(s + i\theta) - n(s + i\theta)\bigr)$ ifadesidir ve $\theta$ cinsinden Taylor formülü şunu verir:
$$ f(s + i\theta) - n (s + i \theta) = f(s) - n s + i \bigl( a(r) - n \bigr) \theta - \frac{b(r)}{2} \theta^2 + O(\theta^3) . $$
Eyer noktasında $a(r) = n$ olur, doğrusal terim 0'dır ve küçük $\theta$ için integrand $\bigl(A(r)/r^n\bigr) e^{-b \theta^2/2}$ ifadesine yakındır. N1'deki $\int_{-\infty}^{\infty} e^{-b\theta^2/2} \, d\theta = \sqrt{2\pi / b}$ Gauss integrali bunun üzerine şunu öngörür:
$$ a_n \approx \frac{A(r_n)}{r_n^n \sqrt{2\pi \, b(r_n)}} . $$ {#eq:acf-saddle-estimate}
Eyer noktası sınırıyla karşılaştırıldığında bu tahmin, sınırı $\sqrt{2 \pi b(r_n)}$'ye böler. @eq:acf-saddle-variance içinde $b(r)$'nin bir varyans olduğunu hatırlayın. $a_k r^k / A(r)$ ağırlıkları, ortalaması $n$ olan bir $k$ dağılımı oluşturur. Tahmin, bu dağılımın kütlesinin $1/\sqrt{2\pi b}$ kadarını ortalamasına koyduğunu söyler. Varyansı $b$ olan bir normal dağılım da böyle yapar. Bu, P1'deki merkezî limit teoreminin yerel biçimidir.

Öngörü, tepe dar olduğunda ve çemberin geri kalanı çok az katkı yaptığında geçerlidir. W. K. Hayman koşulları 1956'da buldu [@hayman1956].

::: theorem thm:acf-saddle-point (Hayman eyer noktası teoremi) {lean="none: Hayman's theorem, long"}
$A(z) = \sum a_k z^k$ serisinin yakınsaklık yarıçapı $R$ olsun, öyle ki $0 < R \le \infty$ ve $R$'ye yakın $r$ için $A(r) > 0$ olsun. $r \to R$ iken aşağıdakileri sağlayan, $0 < \delta(r) < \pi$ koşuluna uyan bir $\delta(r)$ fonksiyonu bulunduğunu varsayın:

1. $b(r) \to \infty$;
2. $\lvert \theta \rvert \le \delta(r)$ için düzgün olarak $A(r e^{i\theta}) \sim A(r) \, e^{i \theta a(r) - \theta^2 b(r)/2}$;
3. $\delta(r) \le \lvert \theta \rvert \le \pi$ için düzgün olarak $A(r e^{i\theta}) \sqrt{b(r)} / A(r) \to 0$.

O zaman, $r_n$ sayısı $a(r_n) = n$ denkleminin çözümü olmak üzere, @eq:acf-saddle-estimate bağıntısı $\approx$ yerine $\sim$ ile geçerlidir.
:::

Bu özelliklere sahip bir fonksiyona Hayman anlamında [kabul edilebilir]{.idx} denir. Teoremi ispatsız veriyoruz. İspatı [@flajolet2009, Kısım VIII.5] içinde vardır. Hayman ayrıca $e^z$'nin kabul edilebilir olduğunu, $A$ kabul edilebilirse $e^{A(z)}$'nin de kabul edilebilir olduğunu ve gerçek bir $P$ polinomu için $e^{P(z)}$'nin katsayıları belli bir yerden sonra pozitifse $e^{P(z)}$'nin kabul edilebilir olduğunu ispatladı. Bu, aşağıdaki üç örneği kapsar. $e^z$ için koşulları kontrol etmek kolaydır ve genel durumun ispatı aynı yolu izler.

::: corollary cor:acf-stirling (Stirling formülü)
$n! \sim \sqrt{2\pi n} \, (n/e)^n$.
:::

::: proof
$A(z) = e^z$ için $a(r) = b(r) = r$ ve $r_n = n$ olur ve @eq:acf-cauchy şöyle yazılır:
$$ \frac{1}{n!} = \frac{e^n}{n^n} \cdot \frac{1}{2\pi} \int_{-\pi}^{\pi} e^{n g(\theta)} \, d\theta , \qquad g(\theta) = e^{i\theta} - 1 - i\theta . $$
Taylor formülüne göre $g(\theta) = -\theta^2/2 + E(\theta)$ ve $\lvert E(\theta) \rvert \le \lvert \theta \rvert^3 / 6$ olur. $g$'nin gerçek kısmı $\lvert \theta \rvert \le \pi$ için $\cos\theta - 1 \le -2\theta^2/\pi^2$ sağlar. İntegrali $\lvert \theta \rvert = \delta = n^{-2/5}$ noktasında bölün. $\lvert \theta \rvert \le \delta$ için $n \lvert E(\theta) \rvert \le n^{-1/5}/6$ olur, bu yüzden integrand $e^{-n\theta^2/2} \bigl(1 + O(n^{-1/5})\bigr)$ biçimindedir. Standart normal dağılımın $x$'in ötesindeki kütlesi için $e^{-x^2/2}$ sınırı, burada $x = \delta \sqrt n = n^{1/10}$ ile, şunu verir: $e^{-n\theta^2/2}$ ifadesinin $\lvert \theta \rvert \le \delta$ üzerindeki integrali ile $\sqrt{2\pi/n}$ arasındaki fark $2\sqrt{2\pi/n} \, e^{-n^{1/5}/2}$'den küçüktür. $\delta \le \lvert \theta \rvert \le \pi$ için integrand en çok $e^{-2 n^{1/5}/\pi^2}$ olur ve bu $o(1/\sqrt n)$'dir. Böylece integral $\sqrt{2\pi/n} \, (1 + o(1))$ olur ve $1/n! \sim e^n / \bigl(n^n \sqrt{2\pi n}\bigr)$ bulunur.
:::

::: lean cor:acf-stirling
:::

N1 aynı formülü Wallis çarpımıyla ispatlar (@thm:stirling). Burada formül, genel bir yöntemin en basit durumudur. @fig:acf-gaussian içindeki resim integrandı ve onun Gauss eğrisini gösterir. $n! \ge (n/e)^n$ eyer noktası sınırı, formülün $\sqrt{2\pi n}$ çarpanı olmayan hâlidir ve $n!/\bigl(\sqrt{2\pi n}(n/e)^n\bigr)$ oranı $n = 5$ için $1.0168$, $n = 10$ için $1.0084$'tür.

::: figure fig:acf-gaussian {fig=d2-acf-gaussian width=0.9}
$e^z$ için $\lvert z \rvert = n$ çemberi üzerindeki integrandın $e^{n(\cos\theta - 1)}$ mutlak değeri, $\theta = 0$ noktasındaki değerine bölünmüş olarak, $n = 5$ ve $n = 30$ için. Kesikli çizgiler $e^{-n\theta^2/2}$ Gauss eğrilerini gösterir. Tepe $1/\sqrt n$ gibi daralır ve $n = 30$ için iki eğriyi ayırt etmek zordur.
:::

::: example ex:acf-bell (Bell sayıları)
$e^{e^z - 1}$ için $a(r) = r e^r$ ve $b(r) = r (1 + r) e^r$ olur. $r_n e^{r_n} = n$ ile şu bağıntı geçerlidir:
$$ B_n \sim n! \, \frac{e^{e^{r_n} - 1}}{r_n^n \sqrt{2\pi n (1 + r_n)}} . $$
Bu, L. Moser ve M. Wyman'ın formülüdür [@moserwyman1955]. Formül, $B_{10}$'un $1.0268$ katı, $B_{50}$'nin $1.0072$ katı ve $B_{100}$'ün $1.0041$ katıdır. $r_n$ eyer noktası $\log n - \log\log n$ değerine yakındır ve formül $\log B_n = n \log n - n \log \log n - n + o(n)$ olduğunu gösterir.
:::

::: example ex:acf-involutions (İnvolüsyonlar)
$[n]$ kümesinin [[involution|involüsyonlarının]] üstel üreteç fonksiyonu $e^{z + z^2/2}$ olur (@eq:lbl-involutions). Burada $a(r) = r + r^2$ ve $b(r) = r + 2r^2$ olur ve eyer noktası $r + r^2 = n$ denkleminin çözümüdür. @eq:acf-saddle-estimate tahmininin $n!$ katı, $t_{10} = 9496$'nın $1.0141$ katı ve $t_{100}$'ün $1.0016$ katıdır. Tahmini $n$ cinsinden açmak, @exr:acf-involutions alıştırmasında, $t_n \sim (n/e)^{n/2} e^{\sqrt n} / (\sqrt 2 \, e^{1/4})$ kapalı biçimini verir.
:::

Eyer noktası, bir bilinmeyenli bir denklemin çözümüdür ve Newton yöntemi onu bulur. $s \mapsto \log a(e^s)$ fonksiyonu $b(e^s)/a(e^s)$ türeviyle artar ve yavaş büyür. Bu yüzden $s = \log r$ bilinmeyeninde $\log a(e^s) = \log n$ denklemine uygulanan Newton yöntemi kaba bir başlangıçtan yakınsar. Yöntem şöyle işler.

::: algorithm alg:acf-saddle (Newton yöntemiyle eyer noktası)
1. girdi: $n$, $\log A$, $a$ ve $b$ fonksiyonları, bir $s_0$ başlangıç değeri
2. $s \gets s_0$
3. $\lvert \log a(e^s) - \log n \rvert < 10^{-14}$ olana kadar tekrarlayın:
4. | $s \gets s - \bigl(\log a(e^s) - \log n\bigr) \, a(e^s) / b(e^s)$
5. $r \gets e^s$
6. $\log A(r) - n \log r - \tfrac12 \log\bigl(2\pi b(r)\bigr)$ değerini döndürün, yani @eq:acf-saddle-estimate tahmininin logaritmasını
:::

`examples/D2/asymptotics` içindeki `SaddleLog` fonksiyonu bunu çalıştırır. Logaritmalarla çalışır, çünkü Bell sayıları için $n = 464$'ten sonra $r^n$ bir `float64` sayısına sığmaz:

```go file=examples/D2/asymptotics/saddle.go region=saddle
s, logn := s0, math.Log(float64(n))
for range 200 {
    r = math.Exp(s)
    g := math.Log(f.Mean(r)) - logn
    if math.Abs(g) < 1e-14 {
        break
    }
    s -= g * f.Mean(r) / f.Var(r) // the derivative of log a(e^s) is b/a
}
r = math.Exp(s)
est = f.LogA(r) - float64(n)*s - 0.5*math.Log(2*math.Pi*f.Var(r))
```

::: check chk:acf-saddle-point-link
1. $A(z) = e^{2z}$ için $r_n$ ve $b(r_n)$ değerlerini bulun ve @eq:acf-saddle-estimate tahmininin, Stirling formülü kullanıldığında $2^n/n!$ verdiğini kontrol edin.
2. $r_5 \approx 1.3267$ ile $B_5 = 52$ için eyer noktası tahminini bulun.
3. @eq:acf-saddle-estimate neden $A(z) = 1/(1 - z)$ için geçersizdir? @thm:acf-saddle-point içindeki hangi koşul bozulur?
:::
