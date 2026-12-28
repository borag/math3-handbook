---
title: Normal gürültülü kanal
source: content/P5-information-theory/10-gaussian-channel/04-gchn-channel.md
source_hash: "e980a415"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir alıcı bir gerilim okur. Gönderici onu $x$ değerine ayarlamıştır ve yolda birçok küçük bozucu etki eklenir. P1'deki merkezî limit teoremi bunların toplamı için normal bir dağılım düşündürür. Bir teldeki ya da bir radyo alıcısındaki gürültü için en yaygın model budur.

$N > 0$ için $\mathcal{N}(0, N)$'nin yoğunluğunu $\varphi_N(z) = \frac1{\sqrt{2 \pi N}} e^{-z^2/(2N)}$ ile gösteririz.

::: definition def:gchn-gaussian-channel (Gauss kanalı) {lean="none: a new tie, Mathlib has the normal law as ProbabilityTheory.gaussianReal"}
$N > 0$ ve $P > 0$ olsun. Gürültü gücü $N$ olan **Gauss kanalı**nda (Gaussian channel) her girdi bir gerçek sayıdır. $x^n = (x_1, \ldots, x_n)$ girdi kelimesi şu çıktıları verir:
$$ Y_i = x_i + Z_i , \qquad i = 1, \ldots, n , $$ {#eq:gchn-channel}
burada $Z_1, \ldots, Z_n$ bağımsızdır ve dağılımları $\mathcal{N}(0, N)$'dir.

Bir $(n, M)$ kodu her $m$ mesajına bir $x^n(m) \in \mathbb{R}^n$ kelimesi verir. Çözücüsünün $\mathbb{R}^n$'de ayrık $D_1, \ldots, D_M$ kümeleri vardır ve çıktı $D_m$'deyse $m$ cevabını verir. Kod, şu koşul geçerliyse $P$ **güç kısıtı**nı (power constraint) sağlar:
$$ x_1(m)^2 + \cdots + x_n(m)^2 \le nP \qquad \text{şu mesajların her biri için: } m . $$ {#eq:gchn-power}
$\frac PN$ oranına **sinyal-gürültü oranı** (signal-to-noise ratio) denir.
:::

Oran, $\lambda_m = \mathbb{P}(Y^n \notin D_m)$ hatası, ortalama hata ve en büyük hata @def:cnvs-code tanımındakilerdir. @def:cnvs-achievable tanımındaki kodlar @eq:gchn-power koşuluyla seçilebiliyorsa oran $P$ gücüyle ulaşılabilirdir. $D_m$ kümelerinden yalnızca, yoğunlukların bu kümeler üzerindeki integrallerinin var olmasını isteriz. İspatlarımızdaki çözücüler yoğunlukların logaritmalarının sonlu sayıda toplamını karşılaştırır ve onların kümeleri için integraller vardır.

Neden kare? Bir dirençteki $x$ geriliminin gücü $x^2$ gibi büyür. Demek ki @eq:gchn-power her kelimenin ortalama gücünü sınırlar. Kelimenin tek bir sayısı, ötekiler küçükse büyük olabilir. Mühendisler $\frac PN$ oranını desibel cinsinden, $10 \log_{10} \frac PN$ olarak yazar. 10 çarpanı 10 dB, 1000 çarpanı 30 dB, 2 çarpanı yaklaşık 3 dB'dir.

## Bir kullanımın bilgisi

$X$, $Z$ gürültüsünden bağımsız rastgele bir girdi olsun. İki türe izin veririz: $X$ sonlu sayıda değer alır ya da $X$'in bir yoğunluğu vardır. İki durumda da $Y = X + Z$'nin bir yoğunluğu vardır.

::: lemma lem:gchn-output (Çıktının yoğunluğu) {lean="none: not in Mathlib"}
$Z$'nin dağılımı $\mathcal{N}(0, N)$ olsun. $X$, $Z$'den bağımsız olsun, sonlu sayıda değeri ya da bir yoğunluğu olsun ve $\mathbb{E} X^2 < \infty$ olsun. O zaman $Y = X + Z$'nin yoğunluğu şudur:
$$ q(y) = \mathbb{E} \, \varphi_N(y - X) . $$ {#eq:gchn-output}
Bu yoğunluk pozitiftir, süreklidir ve en çok $\frac1{\sqrt{2 \pi N}}$'dir; ayrıca $\mathbb{E} Y^2 = \mathbb{E} X^2 + N$'dir. Demek ki $q$ uysaldır ve $h(Y)$ vardır.
:::

::: proof
$X$, $x$ değerlerini $p(x)$ olasılıklarıyla alsın. O zaman $\mathbb{P}(Y \le t) = \sum_x p(x) \, \mathbb{P}(Z \le t - x)$ olur. Demek ki $\sum_x p(x) \varphi_N(y - x)$, $Y$'nin bir yoğunluğudur. $X$'in bir yoğunluğu varsa formül @thm:convolution-density teoremidir. $\varphi_N$ fonksiyonu pozitiftir, $\varphi_N(0)$ ile sınırlıdır ve türevi sınırlıdır; $|\varphi_N'| \le L$ diyelim. $X$ üzerinden ortalama ilk iki özelliği korur ve $|q(y) - q(y')| \le L \, |y - y'|$ verir. Son olarak bağımsızlıktan $\mathbb{E}(X + Z)^2 = \mathbb{E} X^2 + 2 \, \mathbb{E} X \, \mathbb{E} Z + \mathbb{E} Z^2$ olur ve $\mathbb{E} Z = 0$'dır.
:::

Harfler için bilgi $I(X; Y) = H(Y) - H(Y \mid X)$'tir. Girdi $x$ ise @prop:gchn-scaling gereğince her $x$ için $Y = x + Z$'nin entropisi $h(Z)$'dir. Bu yüzden bu kanal için şöyle tanımlarız:
$$ I(X; Y) = h(X + Z) - h(Z) . $$ {#eq:gchn-information}
$X$ sonlu sayıda değer alıyorsa bu aynı zamanda, @eq:mutu-mean-divergence içindeki gibi, bir ıraksamanın ortalamasıdır:
$$ I(X; Y) = \sum_x p(x) \int \varphi_N(y - x) \log \frac{\varphi_N(y - x)}{q(y)} \, dy . $$ {#eq:gchn-mean-divergence}
Bunu görmek için logaritmayı ayırın. Birinci kısım her $x$ için $-h(Z)$ verir. İkinci kısım @eq:gchn-output gereğince $-\int q \log q = h(Y)$ verir. İki kısım da yakınsaktır: her $x$ değeri için $p(x) \varphi_N(y - x) \le q(y) \le \varphi_N(0)$'dır, bu yüzden $|\log q(y)|$ en çok $y$'ye göre 2. dereceden bir polinom kadardır.

## Kapasite formülü

::: theorem thm:gchn-capacity-formula (Kapasite formülü) {lean="none: a new tie, not in Mathlib"}
$Z$'nin dağılımı $\mathcal{N}(0, N)$ olsun. $Z$'den bağımsız olan, sonlu sayıda değeri ya da bir yoğunluğu olan ve $\mathbb{E} X^2 \le P$ koşulunu sağlayan her $X$ için
$$ h(X + Z) - h(Z) \le C = \frac12 \log \Big( 1 + \frac PN \Big) . $$ {#eq:gchn-capacity}
Eşitlik ancak ve ancak $X$'in dağılımı $\mathcal{N}(0, P)$ ise geçerlidir.
:::

::: proof
@lem:gchn-output gereğince $Y = X + Z$ değişkeninin uysal bir yoğunluğu vardır ve $\mathbb{E} Y^2 \le P + N$'dir. Demek ki @thm:gchn-gaussian-maximum, $h(Y) \le \frac12 \log(2 \pi e (P + N))$ verir. $h(Z) = \frac12 \log(2 \pi e N)$'yi çıkarır ve @eq:gchn-capacity eşitsizliğini elde ederiz.

Eşitlik ancak ve ancak $Y$'nin dağılımı $\mathcal{N}(0, P + N)$ ise geçerlidir. $X$'in dağılımı $\mathcal{N}(0, P)$ ise bu @ex:jd-normal-sum gereğince doğrudur. Tersine, $Y$'nin dağılımı bu olsun. Her gerçek $t$ için bağımsız ve pozitif $e^{tX}$ ve $e^{tZ}$ değişkenleri $\mathbb{E} e^{tX} \, \mathbb{E} e^{tZ} = \mathbb{E} e^{tY}$ eşitliğini sağlar. Demek ki @prop:mgf-normal gereğince $\mathbb{E} e^{tX} = e^{(P + N) t^2/2 - N t^2/2} = e^{P t^2/2}$ olur. @thm:mgf-uniqueness gereğince $X$'in dağılımı $\mathcal{N}(0, P)$'dir.
:::

$C$ sayısı, Bölüm 7'deki kapasitenin rolünü oynar. Sonraki iki kısım onun kodların oranları için sınır olduğunu ispatlar.

| $\frac PN$ | desibel cinsinden | $C$ |
| --- | --- | --- |
| 1 | 0 | 0.500 |
| 3 | 4.8 | 1.000 |
| 15 | 11.8 | 2.000 |
| 100 | 20 | 3.329 |
| 1000 | 30 | 4.984 |

Küçük güç için $\ln(1 + t) \approx t$'dir, demek ki $C$ yaklaşık $\frac{P}{2N} \log e$'dir ve iki kat güç neredeyse iki kat bit verir. Büyük güç için iki kat güç yalnızca yaklaşık yarım bit ekler.

## Az sayıda düzey

Normal bir girdi her gerçek değeri alır. Gerçek vericiler birkaç sabit düzey kullanır. Aralarındaki uzaklıklar eşit olan, 0'a göre simetrik ve eşit olasılıklı $m$ düzey alın. Kareler ortalaması $P$ için bunlar şunlardır:
$$ x_j = (2j - 1 - m) \sqrt{\frac{3P}{m^2 - 1}} , \qquad j = 1, \ldots, m . $$ {#eq:gchn-levels}
@thm:gchn-capacity-formula gereğince $C$'ye göre bir şey kaybederler. Ne kadar?

@eq:gchn-mean-divergence bilgisi, bir programın hesaplaması gereken bir integraldir. $y = x + z$ yerine koyun. O zaman $z$ üzerinden integralde pürüzsüz $\varphi_N(z)$ çarpanı ve yavaş büyüyen bir logaritma vardır. Program değerleri ince bir ızgara üzerinde toplar. İkinci türev üzerindeki bir sınır hatayı denetler; bu sınırı @exr:gchn-many-levels türetir. 0.001 adımıyla toplamın integralden farkı aşağıdaki tabloda 0.0001'den azdır. Bilgisayarın içindeki yuvarlama bu sınırın parçası değildir.

```go file=examples/P5/gaussian/gaussian.go region=information
// Information returns I(X; Y) in bits for Y = X + Z with normal noise Z of
// the power 1. The input has the values x with the chances p. The integral
// over the noise z is a sum with the given step from -10 to 10.
func Information(x, p []float64, step float64) float64 {
    sum := 0.0
    for i := -int(10 / step); i <= int(10/step); i++ {
        z := float64(i) * step
        density := math.Exp(-z*z/2) / math.Sqrt(2*math.Pi)
        for j := range x {
            q := 0.0
            for k := range x {
                d := x[j] - x[k]
                q += p[k] * math.Exp(-d*d/2-d*z)
            }
            sum -= density * p[j] * math.Log2(q)
        }
    }
    return sum * step
}
```

::: example ex:gchn-levels (İki, dört ve sekiz düzey)
Tablo, 1 gürültü gücü ve eşit olasılıklı @eq:gchn-levels düzeyleri için $I(X; Y)$'yi gösteriyor.

| dB cinsinden $\frac PN$ | 2 düzey | 4 düzey | 8 düzey | $C$ |
| --- | --- | --- | --- | --- |
| 0 | 0.486 | 0.495 | 0.496 | 0.500 |
| 5 | 0.859 | 0.987 | 0.996 | 1.029 |
| 10 | 0.997 | 1.582 | 1.634 | 1.730 |
| 15 | 1.000 | 1.964 | 2.341 | 2.514 |
| 20 | 1.000 | 2.000 | 2.901 | 3.329 |

0 dB'de iki düzey $\%3$'ten azını kaybeder. 20 dB'de ise yüksek oranlar için işe yaramazlar, çünkü iki düzey hiçbir zaman 1 bitten fazlasını taşımaz. Genel olarak eşit olasılıklı $m$ düzey en çok $\log m$ bit taşır, çünkü $q(y) \ge \frac1m \varphi_N(y - x)$, @eq:gchn-mean-divergence içindeki her logaritmayı en çok $\log m$ yapar.
:::

@fig:gchn-capacity aynı eğrileri gösteriyor. Her düzey sayısı bir süre $C$'yi izler, sonra düzleşir. Demek ki iyi bir modem, gürültü değişince düzey kümesini değiştirir.

::: figure fig:gchn-capacity {fig=p5-gchn-capacity width=1.0}
Desibel cinsinden sinyal-gürültü oranına göre $C = \frac12 \log(1 + \frac PN)$ kapasitesi ve aynı güçteki iki, dört ve sekiz eşit olasılıklı düzey için bilgi; hepsi kullanım başına bit cinsinden.
:::

::: check chk:gchn-channel
1. Uzunluğu 4 olan bir kodun güç kısıtı $P = 1$'dir. $(1, 1, 1, 1)$, $(2, 0, 0, 0)$ ve $(2, 1, 0, 0)$ kelimelerinden hangilerini kullanabilir?
2. Sinyal-gürültü oranı 20 dB'dir. $\frac PN$ nedir ve gürültü gücü yarıya inerse $C$'de ne değişir?
3. Bütün gerilimler milivolt cinsinden ölçülürse $h(X + Z) - h(Z)$ neden aynı sayıdır?
4. $-3, -1, 1, 3$ düzeyleri eşit olasılıklıdır ve $N = 1$'dir. $P$'yi ve $C$'yi hesaplayın.
:::
