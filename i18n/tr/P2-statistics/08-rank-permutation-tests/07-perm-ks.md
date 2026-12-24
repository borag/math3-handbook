---
title: Kolmogorov-Smirnov testi
source: content/P2-statistics/08-rank-permutation-tests/07-perm-ks.md
source_hash: "67b44015"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki testler bir merkezi soruyordu. Bazen soru bütün dağılımla ilgilidir: bu veri $F_0$ dağılımından mı geldi? $F_n$ [[empirical-distribution-function|ampirik dağılım fonksiyonu]] (@def:desc-ecdf) bütün dağılımı kestirir ve onun $F_0$'dan en büyük uzaklığı, sıfır dağılımı her sürekli $F_0$ için aynı olan bir [[goodness-of-fit-test|uyum iyiliği testi]] verir. @prop:hyt-pearson-lr önermesindeki ki-kare testinden farklı olarak verinin hücrelere gruplanmasını gerektirmez.

## İstatistik

::: definition def:perm-ks (Kolmogorov-Smirnov istatistiği)
Ampirik dağılım fonksiyonu $F_n$ olan b.a.d. bir örneklem ve sürekli bir $F_0$ dağılım fonksiyonu için Kolmogorov-Smirnov istatistiği şudur:
$$ D_n = \sup_x |F_n(x) - F_0(x)| . $$
$H_0$: “dağılım $F_0$'dır” hipotezi için **Kolmogorov-Smirnov testi** (Kolmogorov-Smirnov test), büyük $D_n$ değerlerinde reddeder.
:::

::: lean def:perm-ks
:::

[[glivenko-cantelli-theorem|Glivenko-Cantelli teoremi]] gereğince $H_0$ altında $D_n \to 0$ hemen hemen kesin olarak (@thm:desc-glivenko-cantelli). Başka bir $F$ dağılımı altında $D_n$, $\sup_x |F(x) - F_0(x)| > 0$ değerine yakınsar. P1, $H_0$ altında $D_n$'nin dağılımının $F_0$'a bağlı olmadığını ifade etti (@prop:sim-ks-free) ve ispatı alıştırma olarak bıraktı. İspat aşağıdadır; $D_n$'yi $n$ adımda hesaplayan bir formülle birlikte.

::: theorem thm:perm-ks-distribution-free (İstatistik $F_0$'dan bağımsızdır)
$X_1, \dots, X_n$, sürekli bir $F_0$ dağılım fonksiyonuyla b.a.d. olsun. O zaman şu eşitlik geçerlidir:
$$ D_n = \max_{1 \le i \le n} \max\Bigl(\frac in - F_0(X_{(i)}), \; F_0(X_{(i)}) - \frac{i-1}{n}\Bigr) , $$
ve $D_n$, aynı ifadede $F_0(X_{(i)})$ yerine $[0, 1]$ üzerinde düzgün dağılımlı $n$ b.a.d. değişkenin $U_{(i)}$ sıra istatistikleri konarak elde edilen ifadenin dağılımına sahiptir.
:::

::: proof
$x_{(0)} = -\infty$ ve $x_{(n+1)} = \infty$ yazın; $F_0(x_{(0)}) = 0$ ve $F_0(x_{(n+1)}) = 1$ olsun. $[x_{(i)}, x_{(i+1)})$ üzerinde $F_n$ fonksiyonu $\frac in$'ye eşittir ve $F_0$, süreklilikten, $F_0(x_{(i)})$ değerinden $F_0(x_{(i+1)})$ sol limitine artar. Bu yüzden orada $|F_n - F_0|$'ın supremumu, $|\frac in - F_0(x_{(i)})|$ ile $|F_0(x_{(i+1)}) - \frac in|$ değerlerinin büyüğüdür. $\pm(\frac in - F_0(x_{(i)}))$ ve $\pm(F_0(x_{(i+1)}) - \frac in)$ değerlerinin her biri formülün bir teriminden büyük değildir, çünkü $F_0(x_{(i)}) - \frac in < F_0(x_{(i)}) - \frac{i-1}{n}$ ve $\frac in - F_0(x_{(i+1)}) < \frac{i+1}{n} - F_0(x_{(i+1)})$. Tersine, formülün her terimi $F_n - F_0$ ya da $F_0 - F_n$ fonksiyonunun bir değeri ya da bir sol limitidir. Böylece $D_n$ bu terimlerin maksimumudur.

$U_i = F_0(X_i)$ olsun. $u \in (0, 1)$ için $q = \max\{x : F_0(x) = u\}$ olsun; $F_0$ sürekli olduğundan ve 0'a ve 1'e yakınsadığından bu sayı vardır. O zaman $F_0(x) \le u$ ancak ve ancak $x \le q$ ise; bu yüzden $P(U_i \le u) = F_0(q) = u$ olur: her $U_i$, $[0, 1]$ üzerinde düzgündür ve $U_i$ değişkenleri bağımsızdır. $F_0$ azalmayan olduğundan $F_0(X_{(i)})$, $U_j$ değişkenlerinin $i$'inci en küçüğüdür. Böylece her sürekli $F_0$ için $D_n$, $U_{(1)}, \dots, U_{(n)}$ değişkenlerinin aynı fonksiyonudur.
:::

::: lean thm:perm-ks-distribution-free
:::

```go file=examples/P2/rank/ks.go region=ks
xs := slices.Sorted(slices.Values(x))
n := float64(len(xs))
d := 0.0
for i, v := range xs {
    u := F(v)
    // F_n jumps from i/n to (i+1)/n at xs[i]
    d = max(d, float64(i+1)/n-u, u-float64(i)/n)
}
return d
```

Küçük $n$ için $D_n$'nin kesin dağılımı, düzgün sıra istatistiklerinden simülasyonla ya da kesin bir algoritmayla elde edilir. Büyük $n$ için Kolmogorov limiti buldu [@kolmogorov1933b]: $t > 0$ için şu geçerlidir:
$$ P(\sqrt n \, D_n \le t) \to K(t) = 1 - 2 \sum_{k=1}^\infty (-1)^{k-1} e^{-2k^2 t^2} . $$ {#eq:perm-kolmogorov}
Bunu ispatsız ifade ediyoruz. $K(1.36) = 0.9505$ ve $K(1.224) = 0.900$ olduğundan test, 0.05 düzeyinde $\sqrt n \, D_n > 1.36$ olduğunda reddeder. @fig:perm-kolmogorov içindeki resim, $\sqrt n D_n$'nin dağılımının daha $n = 50$ için bile $K$'ye ne kadar yakın olduğunu gösteriyor. Smirnov 1948'de $K$'nin bir tablosunu yayımladı [@smirnov1948].

::: figure fig:perm-kolmogorov {fig=p2-perm-kolmogorov width=0.68}
$n = 50$ düzgün nokta için $\sqrt n D_n$'nin simüle edilmiş 5000 değerinin ampirik dağılım fonksiyonu (tohum 87); kesikli eğri Kolmogorov'un $K(t)$ limiti.
:::

::: example ex:perm-lan-ks (Canan'ın beklemeleri ve bir üstel dağılım)
Canan'ın 12 otobüs beklemesinin (@ex:perm-bus-rank-sum) dağılımı ortalaması 1 olan, yani ortalama beklemesi 10 dakika olan üstel dağılım mıdır? Burada $F_0(x) = 1 - e^{-x}$. Sıralanmış beklemeler 0.02, 0.05, 0.11, 0.21, 0.29, 0.42, 0.49, 0.59, 0.60, 0.88, 1.09 ve 2.66'dır. Formülün 24 teriminin en büyüğü $x_{(9)} = 0.60$ noktasındadır; orada $F_0(0.60) = 0.451$ ve $F_n(0.60) = \frac{9}{12}$ olur, bu yüzden $D_{12} = 0.75 - 0.451 = 0.299$. Limit dağılım $1 - K(\sqrt{12} \cdot 0.299) = 1 - K(1.035) = 0.234$, kesin dağılım ise 0.191 verir. Test reddetmez (@fig:perm-ks).
:::

::: figure fig:perm-ks {fig=p2-perm-ks width=0.68}
Canan'ın 12 beklemesinin ampirik dağılım fonksiyonu (basamaklar) ve ortalaması 1 olan üstel dağılım fonksiyonu (eğri). $x = 0.60$ noktasındaki düşey doğru parçası en büyük farkı, $D_{12} = 0.299$ değerini gösterir.
:::

::: pitfall pit:perm-ks-estimated (Aynı veriye uydurulan parametreler)
$D_n$'nin sıfır dağılımı, $F_0$'ın veri görülmeden önce sabitlendiğini varsayar. Bir normal dağılımın ortalamasını ve varyansını veriye uydurduğunuzu, sonra $D_n$'yi uydurulan dağılıma göre hesapladığınızı varsayın. O zaman $F_0$ veriyi izler, $D_n$ daha küçük çıkar ve $K$ tablosu gereğinden büyük p-değerleri verir. Bunun yerine sıfır dağılımını, Bölüm 9'daki parametrik bootstrap'in yaptığı gibi, uydurulan modelden simülasyonla hesaplayın (@def:boot-parametric).
:::

## İki örneklem

Ampirik dağılım fonksiyonları $F_m$ ve $G_n$ olan $X_1, \dots, X_m$ ve $Y_1, \dots, Y_n$ örneklemleri için iki örneklem istatistiği $D_{m,n} = \sup_t |F_m(t) - G_n(t)|$'dir. İki fonksiyon da yalnızca veri noktalarında değişir ve basamaklar yalnızca birleştirilmiş değerlerin sıralanışına bağlıdır. Bu yüzden $D_{m,n}$ bir rank istatistiğidir ve $F$ sürekli olmak üzere $H_0 : F = G$ altında dağılımı her $F$ için aynıdır (@thm:perm-ranks-uniform). $m, n \to \infty$ iken $\sqrt{mn/(m+n)} \, D_{m,n}$'nin limit dağılımı da $K$'dir.

Otobüs beklemeleri için $D_{12,15} = \frac{29}{60} = 0.483$ olur; bu değere $t = 0.60$ noktasında ulaşılır, orada $F_{12}(t) = \frac{9}{12}$ ve $G_{15}(t) = \frac{4}{15}$'tir. $\binom{27}{12}$ bölünüş üzerinde bir sayım olan kesin iki yönlü p-değeri 0.061'dir; limit dağılım ise $1 - K(1.248) = 0.089$ verir. Bu küçük örneklemler için limit kötü bir kılavuzdur.

::: check chk:perm-ks
1. Tek bir $x_1$ gözlemi $[0, 1]$ üzerindeki düzgün dağılıma karşı test ediliyor. $u = x_1$ ile $D_1 = \max(u, 1 - u)$ olduğunu gösterin ve $P(D_1 \le 0.9)$ olasılığını bulun.
2. $n = 400$ için $D_n$'nin hangi değerleri testin 0.05 düzeyinde reddetmesine yol açar?
3. $D_{m,n}$ neden bir rank istatistiğidir?
:::
