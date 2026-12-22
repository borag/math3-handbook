---
title: Yoğunluğu olan bir rastgele değişkenin beklenen değeri
source: content/P1-probability/04-expectation/02-exp-densities.md
source_hash: "472182fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir otobüs her 10 dakikada bir geliyor ve siz rastgele bir anda varıyorsunuz. Bekleme süreniz $W$, $[0, 10]$ üzerinde düzgündür; yoğunluğu $[0, 10]$ üzerinde $f_W = \frac{1}{10}$, başka yerde 0'dır. “Ortalama 5 dakika” cevabı doğaldır ama @sec:exp-discrete kısmındaki tarif burada işe yaramaz: her bir değerin olasılığı 0'dır. $[0, 10]$ aralığını $h = 10/n$ uzunluğunda $n$ parçaya bölün ve $W$'yi kendi parçasının sol ucuna yuvarlayın. Yuvarlanmış süre $W_n$ kesiklidir, değerleri $kh$ ve olasılıkları $h/10$'dur, bu yüzden şu bulunur:
$$ \mathbb{E}[W_n] = \sum_{k=0}^{n-1} k h \cdot \frac{h}{10} \approx \int_0^{10} x \cdot \frac{1}{10} \, dx = 5 . $$
Toplam bir Riemann toplamıdır (N1, Bölüm 10) ve $n \to \infty$ iken integrale yakınsar. $p(x)$ ağırlıkları $f(x) \, dx$ olur ve toplam bir integrale dönüşür.

## Tanım

::: definition def:expectation-density (Yoğunluğu olan bir rastgele değişkenin beklenen değeri)
$X$, $f_X$ yoğunluğuna sahip bir rastgele değişken olsun (@def:density). Şu koşul sağlansın:
$$ \int_{-\infty}^{\infty} |x| \, f_X(x) \, dx < \infty , $$
o zaman $X$'in bir beklenen değeri vardır. Beklenen değer şu sayıdır:
$$ \mathbb{E}[X] = \int_{-\infty}^{\infty} x \, f_X(x) \, dx . $$
$|x| \, f_X(x)$ fonksiyonunun integrali sonsuzsa $X$'in beklenen değeri yoktur.
:::

::: lean def:expectation-density
:::

Buradaki integraller has olmayan Riemann integralleridir (N1, Bölüm 12). $|x| \, f_X(x)$ üzerindeki koşul mutlak yakınsaklığın işini görür. Hem $\int_0^\infty x f_X(x) \, dx$ hem de $\int_{-\infty}^0 |x| f_X(x) \, dx$ integralinin sonlu olduğunu söyler. O zaman $a$ ve $b$ herhangi bir biçimde $\infty$'a giderken $\int_{-a}^{b} x f_X(x) \, dx$ tek bir limite sahiptir ve bu limit $\mathbb{E}[X]$'tir. $X \ge 0$ için integral ıraksıyorsa yine $\mathbb{E}[X] = \infty$ yazarız.

@fig:exp-density, bir yoğunluğun ortalamasını, @fig:exp-balance içindeki çubuklarda olduğu gibi bir denge noktası olarak gösteriyor. Yoğunluğu, $x$ noktasında kalınlığı $f_X(x)$ olan bir metal levha gibi düşünün. Levha, $\mathbb{E}[X]$ noktasındaki bir dayanak üzerinde dengede durur.

::: figure fig:exp-density {fig=p1-expectation-density width=1}
Bir yoğunluğun ortalaması bir denge noktası olarak. (a) $[0, 1]$ üzerindeki $2x$ yoğunluğu ortada $\frac12$'de değil, $\frac23$'te dengelenir. (b) $e^{-x}$ üstel yoğunluğu 1'de dengelenir, ortancası ise $\ln 2 \approx 0.69$'dur.
:::

## Örnekler

::: example ex:exp-density-examples (Yoğunluklardan beklenen değerler)
1. $[a, b]$ üzerinde düzgün: $\mathbb{E}[X] = \int_a^b \frac{x}{b - a} \, dx = \frac{b^2 - a^2}{2(b - a)} = \frac{a + b}{2}$, yani orta nokta.
2. $[0, 1]$ üzerinde $2x$ yoğunluğu: $\mathbb{E}[X] = \int_0^1 2x^2 \, dx = \frac23$. Büyük değerler daha olasıdır, bu yüzden ortalama ortanın sağında kalır.
3. $\lambda > 0$ hızıyla üstel dağılım, $x \ge 0$ için yoğunluğu $\lambda e^{-\lambda x}$. Kısmi integrasyon şunu verir:
$$ \int_0^b x \lambda e^{-\lambda x} \, dx = \Big[ -x e^{-\lambda x} \Big]_0^b + \int_0^b e^{-\lambda x} \, dx = -b e^{-\lambda b} + \frac{1 - e^{-\lambda b}}{\lambda} . $$
$b \to \infty$ iken $b e^{-\lambda b} \to 0$ olur, bu yüzden $\mathbb{E}[X] = \frac{1}{\lambda}$. 1000 saatte 1 hızıyla bozulan bir lamba ortalama 1000 saat dayanır.
:::

## Cauchy dağılımının ortalaması yoktur

Standart Cauchy dağılımının yoğunluğu şudur:
$$ f(x) = \frac{1}{\pi (1 + x^2)} , \qquad x \in \mathbb{R} . $$
Bu bir yoğunluktur, çünkü $\int_{-\infty}^{\infty} f = \frac{1}{\pi} \big[ \arctan x \big]_{-\infty}^{\infty} = 1$. 0 etrafında simetriktir, bu yüzden 0 onun ortalaması gibi görünür. Ama değildir.

::: example ex:exp-cauchy (Cauchy dağılımının beklenen değeri yoktur)
$b > 0$ için şu bulunur:
$$ \int_0^b \frac{x}{\pi (1 + x^2)} \, dx = \frac{1}{2\pi} \ln(1 + b^2) \to \infty \quad (b \to \infty) . $$
Yani $\int |x| f(x) \, dx = \infty$ ve Cauchy dağılımına sahip bir rastgele değişkenin beklenen değeri yoktur. Yoğunluk $\frac{1}{\pi x^2}$ gibi azalır, bu yüzden $x f(x)$ de $\frac{1}{\pi x}$ gibi azalır ve $\frac1x$ fonksiyonunun integrali ıraksar.
:::

Simetrik integraller $\int_{-b}^{b} x f(x) \, dx$ her $b$ için 0'dır, ama $\int_{-b}^{2b} x f(x) \, dx$ integralleri $\frac{\ln 2}{\pi}$ değerine yakınsar (@exr:exp-cauchy-no-mean). Cevap iki ucun sonsuza nasıl gittiğine bağlıdır, bu yüzden hiçbir sayı ortalama adını hak etmez. @fig:exp-cauchy bunun veri için ne demek olduğunu gösteriyor. Cauchy yoğunluğunun kuyrukları ağırdır: 0'dan uzak değerler enderdir ama yeterince ender değildir. Normal örneklerin birikimli ortalaması, 0 ortalamasının yakınında yerleşir. Cauchy örneklerinin birikimli ortalaması ise zıplamayı sürdürür, çünkü çok büyük tek bir örnek onu tekrar tekrar oynatır.

::: figure fig:exp-cauchy {fig=p1-cauchy-no-mean width=1}
(a) Standart Cauchy yoğunluğu (renkli) ve standart normal yoğunluk (gri). Uzaklarda Cauchy yoğunluğu çok daha büyüktür. (b) Her dağılımdan 10 000 örneğin $\frac1n (X_1 + \cdots + X_n)$ birikimli ortalamaları; $n$ için logaritmik ölçek kullanılmıştır. Normal birikimli ortalama 0'da yerleşir. Cauchy birikimli ortalaması her çok büyük örnekte zıplar.
:::

Aşağıdaki Go fonksiyonu birikimli ortalamaları hesaplar. Bir Cauchy örneği, $[0, 1)$ üzerinde düzgün bir $U$ için $\tan(\pi(U - \frac12))$ ifadesidir; @exr:exp-running-means bunu kontrol etmenizi ister.

```go file=examples/P1/runningmean/runningmean.go region=means
s := 0.0
for k := 1; k <= n; k++ {
    s += draw(rng)          // the sum of the first k samples
    m[k-1] = s / float64(k) // their mean
}
```

Sabit bir tohumla, her dağılımdan bir çalıştırma şu birikimli ortalamaları verir.

| örnek sayısı $n$ | Cauchy | normal |
| --- | --- | --- |
| 10 | $-8.1954$ | $-0.3826$ |
| 100 | $-0.4181$ | $0.0645$ |
| 1000 | $0.3583$ | $-0.0264$ |
| 10000 | $-0.2762$ | $0.0232$ |
| 100000 | $0.4378$ | $0.0043$ |
| 1000000 | $2.6564$ | $0.0001$ |

Normal sütun 0'a küçülür. Cauchy sütunu küçülmez: bir milyon örnekten sonra ortalama, bin örnekten sonraki ortalamadan 0'a daha uzaktır. Hatta $n$ bağımsız standart Cauchy değişkeninin ortalaması yine standart Cauchy dağılımına sahiptir; bunu sonraki bir bölüm gösterir. Bu yüzden her $n$ için ortalama $\frac12$ olasılıkla $[-1, 1]$ dışında kalır. 1000 örnekli 400 çalıştırmada program, Cauchy dağılımı için böyle 197 çalıştırma buldu, normal dağılım için hiç bulmadı.

::: example ex:exp-density-worked (Çözümlü bir örnek: dağılım fonksiyonundan bir ortalama)
Bir $X$ rastgele değişkeninin dağılım fonksiyonu $x \ge 1$ için $F_X(x) = 1 - x^{-3}$, $x < 1$ için 0'dır. $\mathbb{E}[X]$ değerini bulun.

Dağılım fonksiyonunun $(1, \infty)$ üzerindeki türevi $3x^{-4}$'tür, bu yüzden $x > 1$ için $f_X(x) = 3 x^{-4}$, $X$'in bir yoğunluğudur (Bölüm 3). O zaman şu bulunur:
$$ \mathbb{E}[X] = \int_1^\infty x \cdot 3 x^{-4} \, dx = \int_1^\infty 3 x^{-3} \, dx = \Big[ -\tfrac32 x^{-2} \Big]_1^\infty = \frac32 . $$
Bunun yerine $F_X(x) = 1 - x^{-1}$ olsaydı yoğunluk $x^{-2}$ olurdu ve $\int_1^\infty x \cdot x^{-2} \, dx = \infty$ çıkardı: o $X$'in ortalaması olmazdı.
:::

::: pitfall pit:exp-symmetric-mean (Simetrik olmak, ortalanmış olmak demek değildir)
Bir yoğunluk $c$ etrafında simetrikse ve $X$'in bir beklenen değeri varsa $\mathbb{E}[X] = c$ olur. “Beklenen değeri var” koşulu önemlidir. Cauchy yoğunluğu 0 etrafında simetriktir ve ortalaması yoktur; örneklerinin ortalaması 0 yakınında yerleşmez. Önce her zaman $\int |x| f_X(x) \, dx < \infty$ koşulunu kontrol edin.
:::

::: check chk:exp-densities
1. $[-1, 1]$ üzerinde $f(x) = \frac32 x^2$ yoğunluğu için $\mathbb{E}[X]$ değerini bulun.
2. $[1, \infty)$ üzerindeki $(a - 1) x^{-a}$ yoğunluğunun hangi $a > 1$ değerleri için ortalaması vardır? Ortalamayı bulun.
3. Yoğunluğu 0 etrafında simetrik olduğu hâlde Cauchy dağılımının neden ortalaması olmadığını tek cümleyle açıklayın.
:::
