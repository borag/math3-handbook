---
title: Çözümler
source: content/S24-precalculus/01-twelve-functions/solutions.md
source_hash: "05aca5a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:twf-powers
1. $x = 0.3$ için: $x^4 = 0.0081 < x^3 = 0.027 < x = 0.3$. $x = 3$ için: $x = 3 < x^3 = 27 < x^4 = 81$.
2. $x^3 - x = x(x - 1)(x + 1)$, bu yüzden $x^3 = x$ eşitliği yalnızca $x = -1$, $0$ ve $1$ için sağlanır. Bunlar, @fig:twf-powers içinde $x$ ile $x^3$ grafiklerinin kesiştiği üç noktadır.
3. $\frac{1}{(-x)^2} = \frac{1}{x^2}$, bu yüzden fonksiyon çifttir. Tanım kümesi $x \ne 0$'dır. Görüntü kümesi $y > 0$'dır: her $y > 0$ için fonksiyonun değeri $x = \frac{1}{\sqrt{y}}$ noktasında $y$'dir.
4. $x > 0$ için $\sqrt{x}$'e bölün: $\sqrt{x} > x$ eşitsizliği $1 > \sqrt{x}$ demektir, yani $x < 1$. Böylece $\sqrt{x} > x$ eşitsizliği ancak ve ancak $0 < x < 1$ ise doğrudur. 0 ve 1 noktalarında ikisi eşittir.
:::

::: answer chk:twf-exp-log
1. $x = \ln 5 \approx 1.609$ ve $x = e^{-2} \approx 0.135$.
2. $L(3) = \frac{1}{1 + e^{-3}} \approx 0.9526$ ve $L(-3) = \frac{1}{1 + e^{3}} \approx 0.0474$. Toplam $1.0000$'dır.
3. $\frac{1}{1 + e^{-x}}$ kesrinin payını ve paydasını $e^x$ ile çarpın ve $e^x e^{-x} = 1$ eşitliğini kullanın.
4. $N(t) = 900$ eşitliği $1 + 999 e^{-t} = \frac{10}{9}$ demektir, bu yüzden $999 e^{-t} = \frac{1}{9}$ ve $e^t = 8991$ olur. Böylece $t = \ln 8991 \approx 9.1$ gün.
:::

::: answer chk:twf-waves
1. $x = -\frac{3\pi}{2}$, $-\frac{\pi}{2}$, $\frac{\pi}{2}$ ve $\frac{3\pi}{2}$.
2. Genlik 2, periyot $\frac{2\pi}{3}$'tür. Sıfırlar: $3x = \frac{\pi}{2} + k\pi$, bu yüzden $k$ tam sayıları için $x = \frac{\pi}{6} + \frac{k\pi}{3}$.
3. @prop:twf-shift önermesinde $x$ yerine $x - \frac{\pi}{2}$ koyun: $\cos\left(x - \frac{\pi}{2}\right) = \sin x$. Kosinüs çift olduğu için $\cos\left(x - \frac{\pi}{2}\right) = \cos\left(\frac{\pi}{2} - x\right)$.
:::

::: answer chk:twf-corners-steps
1. $\lfloor 3.99 \rfloor = 3$, $\lfloor -3.99 \rfloor = -4$, $\lfloor \pi \rfloor = 3$ ve $\lfloor -\pi \rfloor = -4$.
2. $-2 \le x < -1$: sayı doğrusunda $-2$'de dolu bir nokta, $-1$'de boş bir nokta ve ikisi arasında bir doğru parçası.
3. $x - 1 = 3$ ya da $x - 1 = -3$, bu yüzden $x = 4$ ya da $x = -2$.
4. 59 g için: $1.20 \times (\lfloor 2.95 \rfloor + 1) = 1.20 \times 3 = 3.60$ avro. 61 g için: $1.20 \times (\lfloor 3.05 \rfloor + 1) = 4.80$ avro.
:::

::: answer chk:twf-features
1. $x^2$, $\sqrt{x}$, $e^x$ ve $|x|$. Dördü de en az 0'dır. Tam değer fonksiyonu ne üstten ne de alttan sınırlıdır.
2. $x$, $x^3$ ve $\ln x$.
3. $|x|$.
4. Evet. $1 + x^2 \ge 1$ olduğundan $0 < \frac{1}{1 + x^2} \le 1$ olur. Grafik $0 \le y \le 1$ bandının içinde kalır.
:::

## Alıştırmalar

::: solution exr:twf-sketch
Her çizimi @sec:twf-powers kısmından @sec:twf-corners-steps kısmına kadarki grafiklerle karşılaştırın. Kullanışlı kesin noktalar: $x$, $x^2$, $x^3$, $\frac{1}{x}$ ve $\sqrt{x}$ üzerinde $(1, 1)$; $e^x$ üzerinde $(0, 1)$; $\ln x$ üzerinde $(1, 0)$; $\sin x$ üzerinde $(\frac{\pi}{2}, 1)$; $\cos x$ üzerinde $(0, 1)$; $|x|$ üzerinde $(-1, 1)$; $\lfloor x \rfloor$ üzerinde $(1.5, 1)$; $L$ üzerinde $(0, \frac{1}{2})$.
:::

::: solution exr:twf-order
(a) $x^3 = 0.125 < x^2 = 0.25 < x = 0.5 < \sqrt{x} \approx 0.707 < \frac{1}{x} = 2$. (b) $\frac{1}{x} = 0.5 < \sqrt{x} \approx 1.414 < x = 2 < x^2 = 4 < x^3 = 8$.
:::

::: solution exr:twf-parity
(a) Çift: $(-x)^4 = x^4$. (b) Tek: $(-x)^5 - (-x) = -(x^5 - x)$. (c) Ne çift ne tek: 1'deki değer 2, $-1$'deki değer 0'dır. (d) Çift: $(-x)\sin(-x) = (-x)(-\sin x) = x \sin x$. (e) Çift: $x$ yerine $-x$ yazmak iki terimin yerini değiştirir. (f) Çift, çünkü $|-x| = |x|$.
:::

::: solution exr:twf-domains
(a) Tanım kümesi $x \ge 3$, görüntü kümesi $y \ge 0$. (b) Tanım kümesi $x > -2$, görüntü kümesi bütün gerçek sayılar. (c) Tanım kümesi $x \ne 1$, görüntü kümesi $y \ne 0$. (d) Tanım kümesi bütün gerçek sayılar, görüntü kümesi $y > 1$.
:::

::: solution exr:twf-exp-log-values
$e^{\ln 7} = 7$ ve $\ln(e^{-3}) = -3$. $e^{2x} = 9$ eşitliğinden: $2x = \ln 9$, bu yüzden $x = \ln 3 \approx 1.099$. $\ln x = 3$ eşitliğinden: $x = e^3 \approx 20.09$.
:::

::: solution exr:twf-floor-values
$\lfloor 7.5 \rfloor = 7$, $\lfloor -7.5 \rfloor = -8$, $49 < 50 < 64$ olduğundan $\lfloor \sqrt{50} \rfloor = 7$ ve $e \approx 2.718$ olduğundan $\lfloor -e \rfloor = -3$. $\lfloor 2x \rfloor = 3$ eşitliği $3 \le 2x < 4$ demektir, yani $1.5 \le x < 2$.
:::

::: solution exr:twf-waves-values
(a) Genlik 4, periyot $4\pi$, sıfırlar $x = 2k\pi$. (b) Genlik 1, periyot 2, sıfırlar $k$ tam sayıları için $x = \frac{1}{2} + k$.
:::

::: solution exr:twf-logistic-values
$e^{-\ln 3} = \frac{1}{3}$, bu yüzden $L(\ln 3) = \frac{1}{1 + \frac13} = \frac{3}{4}$. $e^{\ln 3} = 3$, bu yüzden $L(-\ln 3) = \frac{1}{4}$. @prop:twf-logistic önermesinin söylediği gibi toplam 1'dir.
:::

::: solution exr:twf-news
$N(0) = \frac{500}{125} = 4$. İnsanların yarısı haberi $124 e^{-t} = 1$ olduğunda bilir, yani $t = \ln 124 \approx 4.8$ saatte. $t$ büyüdükçe $e^{-t}$ 0'a yaklaşır, bu yüzden $N(t)$ 500'e yaklaşır.
:::

::: solution exr:twf-power-four
$0 < x < 1$ için $x < 1$ eşitsizliğini $x^3 > 0$ ile çarpın: $x^4 < x^3$. Genel olarak $x^4 - x^3 = x^3(x - 1)$. Bu, $x^3$ ile $x - 1$ aynı işaretliyse pozitiftir: $x > 1$ ve $x < 0$ için.
:::

::: solution exr:twf-unbounded
$M$ herhangi bir sayı olsun ve $K = |M| + 1$ alın, böylece $K > M$ ve $-K < M$ olur. $x = K^2$ noktasında $\sqrt{x} = K > M$ olur, bu yüzden hiçbir $M$, $\sqrt{x}$ için bir üst sınır değildir. $x = \frac{1}{K}$ noktasında $\frac{1}{x} = K > M$ olur, $x = -\frac{1}{K}$ noktasında ise $\frac{1}{x} = -K < M$ olur. Böylece hiçbir $M$, $\frac{1}{x}$ için ne bir üst sınır ne de bir alt sınırdır.
:::

::: solution exr:twf-bounded-sum
$|\sin x + \cos x| \le |\sin x| + |\cos x| \le 2$, bu yüzden $\sin x + \cos x$ sınırlıdır. $x \sin x$ fonksiyonu sınırlı değildir: $x = \frac{\pi}{2} + 2k\pi$ noktasında değeri $\frac{\pi}{2} + 2k\pi$'dir ve $k$ büyüdükçe her sınırı aşar. $x = \frac{3\pi}{2} + 2k\pi$ noktasında değeri $-\left(\frac{3\pi}{2} + 2k\pi\right)$'dir, bu yüzden alttan da sınırlı değildir.
:::

::: solution exr:twf-name
(a) $\sin x$. Kosinüs çifttir ve lojistik fonksiyon tek değildir. (b) $\ln x$. (c) $\lfloor x \rfloor$. (d) $e^x$. $\frac{1}{x}$ fonksiyonu da hiçbir zaman sıfır olmaz ama negatif değerler de alır.
:::

::: hint exr:twf-logistic-inverse
$1 + e^{-x} = \frac{1}{y}$ yazın ve logaritmayı en sonda alın.
:::

::: solution exr:twf-logistic-inverse
$y = \frac{1}{1 + e^{-x}}$ eşitliğinden $1 + e^{-x} = \frac{1}{y}$ bulunur, bu yüzden $e^{-x} = \frac{1 - y}{y}$ olur. $0 < y < 1$ olduğundan bu pozitiftir. Logaritma alınca $-x = \ln \frac{1 - y}{y}$ olur, yani $x = \ln \frac{y}{1 - y}$. Ters fonksiyonun tanım kümesi $0 < y < 1$ ($L$'nin görüntü kümesi), görüntü kümesi ise bütün gerçek sayılardır ($L$'nin tanım kümesi).
:::

::: hint exr:twf-ceiling
\(a) için $n = \lfloor -x \rfloor$ olsun ve $n \le -x < n + 1$ yazın. $-1$ ile çarpın. (b) için $20(k - 1) < w \le 20k$ olan bir $w$ ağırlığı $k$ blok başlatır.
:::

::: solution exr:twf-ceiling
(a) $n = \lfloor -x \rfloor$ olsun. O zaman $n \le -x < n + 1$ olur, bu yüzden $-n - 1 < x \le -n$. $-n$ tam sayısı $x$'ten küçük değildir, bir önceki tam sayı $-n - 1$ ise $x$'ten küçüktür. Yani $-n$, $x$'ten küçük olmayan en küçük tam sayıdır, yani $\lceil x \rceil = -n = -\lfloor -x \rfloor$. (b) $20(k - 1) < w \le 20k$ ise mektup $k$ blok başlatır. 20'ye bölmek $k - 1 < \frac{w}{20} \le k$ verir, bu yüzden $k = \lceil \frac{w}{20} \rceil$ ve fiyat $1.20 \lceil \frac{w}{20} \rceil$ olur. $w = 40$ için bu $2.40$ avro verir. $w$ 20'nin katı değilse $\lceil \frac{w}{20} \rceil = \lfloor \frac{w}{20} \rfloor + 1$ olur ve formül @ex:twf-postage örneğindeki formülle uyuşur.
:::

::: hint exr:twf-frac-part
$n = \lfloor x \rfloor$ olmak üzere $x = n + t$ yazın. O zaman @prop:twf-floor gereğince $0 \le t < 1$ olur.
:::

::: solution exr:twf-frac-part
Grafik bir testeredir: her $n \le x < n + 1$ aralığında $(n, 0)$ noktasından $(n + 1, 1)$ noktasına giden doğru parçasıdır; sol uçta dolu, sağ uçta boş bir nokta vardır. @prop:twf-floor gereğince $0 \le x - \lfloor x \rfloor < 1$ olur ve $0 \le t < 1$ olan her $t$, $x = t$ noktasındaki değerdir. Bu yüzden görüntü kümesi $0 \le y < 1$'dir ve fonksiyon sınırlıdır. $\lfloor x + 1 \rfloor = \lfloor x \rfloor + 1$ olduğundan $x + 1$ noktasındaki değer $x$ noktasındaki değere eşittir: periyot 1'dir.
:::

::: hint exr:twf-sin-x
$|x| \ge 1$ için $|\sin x| \le 1$ eşitsizliğini kullanın. $0 < x < 1$ için $(\cos x, \sin x)$ noktasının yüksekliğini, $(1, 0)$ noktasından bu noktaya giden $x$ uzunluğundaki yayla karşılaştırın.
:::

::: solution exr:twf-sin-x
$|x| \ge 1$ için: $|\sin x| \le 1 \le |x|$. $x = 0$ noktasında iki taraf da 0'dır. $0 < x < 1$ olsun ve $P = (\cos x, \sin x)$ birim çember üzerinde olsun. $x < \frac{\pi}{2}$ olduğundan $P$ birinci bölgede yer alır ve $\sin x$, $P$ noktasının $x$ eksenine uzaklığıdır. Bu uzaklık, $(1, 0)$ noktasından $P$ noktasına giden kirişin uzunluğundan büyük değildir. Kiriş, $(1, 0)$ noktasından $P$ noktasına giden yaydan, yani $x$ uzunluğundan büyük değildir. Böylece $\sin x \le x$. $-1 < x < 0$ için bunu $-x$'e uygulayın ve sinüsün tek fonksiyon olduğunu kullanın.
:::

::: hint exr:twf-hermite
$n = \lfloor x \rfloor$ ve $0 \le t < 1$ olmak üzere $x = n + t$ yazın. $t < \frac{1}{2}$ ve $t \ge \frac{1}{2}$ durumlarını ayrı ayrı ele alın.
:::

::: solution exr:twf-hermite
$n = \lfloor x \rfloor$ ve $0 \le t < 1$ olmak üzere $x = n + t$ yazın. Bir $n$ tam sayısı için $\lfloor n + s \rfloor = n + \lfloor s \rfloor$ olur. $0 \le t < \frac{1}{2}$ ise $0 \le 2t < 1$ ve $\frac12 \le t + \frac12 < 1$ olur. Böylece $\lfloor 2x \rfloor = 2n$ ve sağ taraf $n + n = 2n$ olur. $\frac{1}{2} \le t < 1$ ise $1 \le 2t < 2$ ve $1 \le t + \frac{1}{2} < \frac32$ olur. Böylece $\lfloor 2x \rfloor = 2n + 1$ ve sağ taraf $n + (n + 1) = 2n + 1$ olur.
:::

::: hint exr:twf-reciprocal-close
$(x, \frac{1}{x})$ noktasının orijine uzaklığının karesi $x^2 + \frac{1}{x^2}$'dir. Bunu bir kare artı bir sayı olarak yazın.
:::

::: solution exr:twf-reciprocal-close
Uzaklığın karesi $x^2 + \frac{1}{x^2} = \left(x - \frac{1}{x}\right)^2 + 2 \ge 2$'dir. Eşitlik ancak ve ancak $x = \frac{1}{x}$, yani $x^2 = 1$ ise sağlanır. Böylece en yakın noktalar $\sqrt{2}$ uzaklığındaki $(1, 1)$ ve $(-1, -1)$ noktalarıdır ve grafiğin diğer bütün noktaları daha uzaktadır.
:::
