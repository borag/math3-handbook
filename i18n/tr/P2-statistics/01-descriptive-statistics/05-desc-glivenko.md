---
title: Glivenko-Cantelli teoremi
source: content/P2-statistics/01-descriptive-statistics/05-desc-glivenko.md
source_hash: "dcc9b785"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ampirik dağılım fonksiyonu ile gerçek dağılım fonksiyonu arasındaki uzaklık şudur:
$$ D_n = \sup_{x \in \mathbb{R}} \lvert F_n(x) - F(x) \rvert . $$
P1 Bölüm 13, $D_n$'yi bir rastgele sayı üretecini test etmek için kullandı ve @fig:desc-ecdf-converge içindeki resim onun küçüldüğünü gösteriyor. Bu kısım, her $F$ için hemen hemen kesin olarak $D_n \to 0$ olduğunu ispatlıyor. Sonra bunun ne kadar hızlı olduğunu, her $n$ için geçerli bir sınırla veriyor.

## Teorem

Supremum sayılamaz çoklukta nokta üzerinden alınır. Bu yüzden önce $D_n$'nin bir rastgele değişken olduğunu kontrol ederiz. $F_n$ de $F$ de sağdan süreklidir. Dolayısıyla her $x$ için $F_n(x) - F(x)$, $q$ rasyonel sayılar üzerinden azalarak $x$'e yaklaşırken $F_n(q) - F(q)$'nun limitidir. Bu nedenle bütün $x$ üzerinden supremum, $q$ rasyonel sayıları üzerinden supremuma eşittir. Sayılabilir çoklukta rastgele değişkenin supremumu da bir rastgele değişkendir.

::: theorem thm:desc-glivenko-cantelli (Glivenko-Cantelli)
$X_1, X_2, \ldots$ dağılım fonksiyonu $F$ olan b.a.d. rastgele değişkenler olsun ve $F_n$, $X_1, \ldots, X_n$'nin ampirik dağılım fonksiyonu olsun. O zaman
$$ \sup_{x \in \mathbb{R}} \lvert F_n(x) - F(x) \rvert \to 0 \quad \text{hemen hemen kesin olarak.} $$
:::

::: lean thm:desc-glivenko-cantelli
:::

Bu önermeye **Glivenko-Cantelli teoremi** (Glivenko-Cantelli theorem) denir. İspat tek bir fikre dayanır: bir dağılım fonksiyonu, dikey ekseni üzerindeki ince bir ızgaranın iki noktası arasında çok değişemez. Bu yüzden $F_n$'yi sonlu sayıda noktada denetlemek yeter ve @thm:desc-ecdf-pointwise bunu sağlar. @fig:desc-glivenko-grid içindeki resim ızgarayı gösteriyor.

::: figure fig:desc-glivenko-grid {fig=p2-desc-glivenko-grid width=1}
$k = 5$ için ispatın ızgarası. Dikey eksendeki $\frac{j}{5}$ düzeyleri, yatay eksende $t_j = F^{-1}(\frac{j}{5})$ noktalarını verir. $t_{j-1}$ ile $t_j$ arasında $F$ eğrisi en çok $\frac15$ yükselir. Izgara noktalarında $F$'ye yakın olan bir basamak fonksiyonu $F_n$, gölgeli kutuların içine sıkışır, bu yüzden her yerde $F$'ye yakındır. Burada $F_n$, beş aralığın her birinde sekizer değer olmak üzere 40 simüle değerden gelir, bu yüzden kutuların içinde kalır.
:::

::: proof
$k \ge 2$ tam sayısını sabitleyin. $t_0 = -\infty$, $t_k = +\infty$ ve $1 \le j \le k - 1$ için P1'deki kantil fonksiyonuyla $t_j = F^{-1}(\frac{j}{k})$ olsun. $F(-\infty) = F_n(-\infty) = 0$ ve $F(+\infty^-) = F_n(+\infty^-) = 1$ kabullerini kullanırız.

Adım 1: ızgara. $1 \le j \le k$ için $F(t_{j-1}) \ge \frac{j-1}{k}$ ve $F(t_j^-) \le \frac{j}{k}$ olduğunu gösteririz. Birincisi doğrudur, çünkü $F$ sağdan süreklidir ve bu yüzden $F(F^{-1}(u)) \ge u$ olur. İkincisi doğrudur, çünkü $t_j$ bir infimum olarak tanımlandığından $x < t_j$ olan her $x$ için $F(x) < \frac{j}{k}$ olur. Böylece $F(t_j^-) - F(t_{j-1}) \le \frac1k$ bulunur.

Adım 2: sandviç. Şunu tanımlayalım:
$$ \varepsilon_n = \max_{0 \le j \le k} \max \Bigl( \lvert F_n(t_j) - F(t_j) \rvert , \; \lvert F_n(t_j^-) - F(t_j^-) \rvert \Bigr) . $$
Herhangi bir gerçek $x$ alın ve $j$, $t_{j-1} \le x < t_j$ olan indis olsun. $F$ de $F_n$ de azalmadığı için
$$ F_n(x) \le F_n(t_j^-) \le F(t_j^-) + \varepsilon_n \le F(t_{j-1}) + \tfrac1k + \varepsilon_n \le F(x) + \tfrac1k + \varepsilon_n , $$
$$ F_n(x) \ge F_n(t_{j-1}) \ge F(t_{j-1}) - \varepsilon_n \ge F(t_j^-) - \tfrac1k - \varepsilon_n \ge F(x) - \tfrac1k - \varepsilon_n . $$
Böylece her $n$ ve her sonuç için $D_n \le \frac1k + \varepsilon_n$ olur.

Adım 3: limit. $\varepsilon_n$ sayısı, her biri sabit bir noktadaki en çok $2k + 2$ uzaklığın en büyüğüdür. @thm:desc-ecdf-pointwise gereğince her uzaklık, olasılığı 1 olan bir olay üzerinde 0'a yakınsar. Bu sonlu sayıda olayın kesişimi $A_k$ üzerinde $\varepsilon_n \to 0$ olur, dolayısıyla $\limsup_n D_n \le \frac1k$ olur. $A = \bigcap_{k \ge 2} A_k$ olayı, olasılığı 1 olan olayların sayılabilir kesişimidir, bu yüzden $\mathbb{P}(A) = 1$ olur. $A$ üzerinde her $k$ için $\limsup_n D_n \le \frac1k$ olur, dolayısıyla $D_n \to 0$ olur.
:::

İspat, $F$'nin her dağılım fonksiyonunun sahip olduğu özellikler dışında hiçbir özelliğini kullanmaz. $F$ sürekli olduğunda ızgara noktaları tam olarak $F(t_j) = \frac{j}{k}$ koşulunu sağlar ve soldan limitlere gerek kalmaz; bir alıştırma bu daha kısa ispatı istiyor. Kesikli bir dağılımın sıçramaları, Adım 1'in nedenidir.

## Ne kadar hızlı: DKW eşitsizliği

İspat bir hız vermez. @prop:desc-ecdf-moments, tek bir noktada hatanın $\frac{1}{\sqrt n}$ mertebesinde olduğunu söyler. Supremum için bilinmeyen bir sabitle bir sınır 1956'da Aryeh Dvoretzky, Jack Kiefer ve Jacob Wolfowitz'den geldi [@dvoretzky1956]. Pascal Massart en iyi sabiti 1990'da buldu [@massart1990].

::: theorem thm:desc-dkw (Dvoretzky, Kiefer ve Wolfowitz eşitsizliği) {lean="none: Mathlib has no inequality of Dvoretzky, Kiefer and Wolfowitz and no empirical process; the proof is long"}
$X_1, \ldots, X_n$, herhangi bir $F$ dağılım fonksiyonundan alınmış b.a.d. bir örneklem olsun. Her $\varepsilon > 0$ için
$$ \mathbb{P}\Bigl( \sup_{x \in \mathbb{R}} \lvert F_n(x) - F(x) \rvert > \varepsilon \Bigr) \le 2 e^{-2 n \varepsilon^2} . $$
:::

Bu sınır, seçilen bir olasılıkla $F$'nin tamamını içinde tutan, $F_n$ çevresinde bir bant verir. $0 < \alpha < 1$ olsun ve $2e^{-2n\varepsilon^2} = \alpha$ denklemini çözün:
$$ \varepsilon_{n, \alpha} = \sqrt{ \frac{\ln(2 / \alpha)}{2n} } . $$
O zaman bütün $x$ için aynı anda $F_n(x) - \varepsilon_{n,\alpha} \le F(x) \le F_n(x) + \varepsilon_{n,\alpha}$ olayının olasılığı en az $1 - \alpha$ olur. Bu bant, Bölüm 5'in diliyle $F$ için bir güven bandıdır. $F$ hakkında hiçbir varsayım gerektirmez.

::: example ex:desc-dkw-band (100 değerden bir bant)
$n = 100$ ve $\alpha = 0.05$ için $\varepsilon = \sqrt{\ln 40 / 200} = 0.136$ olur. @fig:desc-dkw-band içindeki resim, $F(x) = 1 - e^{-x}$ olan 100 simüle bekleme süresinden oluşan bir örneklem için bandı çiziyor. Gerçek $F$ bandın içindedir. Paket böyle 20 000 örneklem çeker ve bunların $\%4.8$'inde $F$ bir yerde banttan çıkar; bu, $\%5$'lik sınıra yakındır.
:::

::: figure fig:desc-dkw-band {fig=p2-desc-dkw-band width=1}
Hızı 1 olan 100 simüle bekleme süresinin ampirik dağılım fonksiyonu ve 0 ile 1'de kesilmiş $F_n \pm 0.136$ bandı. Kesikli çizgiyle gösterilen gerçek dağılım fonksiyonu $1 - e^{-x}$ bandın içinde kalır.
:::

Paketin `BandMisses` fonksiyonu sayımı yapar. Döngüsü, P1 paketi `ecdf` içindeki `Quantile` örnekleyicisini ve `Distance` uzaklığını kullanır. `eps`, $\varepsilon_{n,\alpha}$ yarı genişliğidir:

```go file=examples/P2/describe/describe.go region=dkw
for range trials {
    xs := ecdf.Quantile(rng, n, ecdf.ExpQuantile) // a fresh sample
    if ecdf.Distance(xs, ecdf.ExpCDF) > eps {     // F leaves the band
        miss++
    }
}
```

::: check chk:desc-glivenko
1. $n = 50$ ve $n = 5000$ için $\alpha = 0.1$ düzeyinde DKW bandının yarı genişliğini bulun.
2. $\alpha = 0.01$ düzeyinde yarı genişliği 0.05 olan bir bant için $n$ en az ne kadar büyük olmalıdır?
3. İspatta ızgara noktalarında neden yalnızca $F_n(t_j)$ değerlerine değil, $F_n(t_j^-)$ değerlerine de ihtiyaç duyarız?
:::
