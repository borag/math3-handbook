---
title: Kantiller ve simülasyon
source: content/P1-probability/03-random-variables/07-rv-quantiles.md
source_hash: "88492196"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar bize $(0, 1)$ aralığında düzgün seçilmiş bir nokta gibi davranan sayılar verir. @ex:rv-exponential-from-uniform örneğinde $u \mapsto -\ln u$ dönüşümü böyle bir sayıyı üstel dağılımlı bir bekleme süresine çevirdi. Düzgün bir sayıyı, istediğimiz herhangi bir $F$ dağılım fonksiyonuna sahip bir rastgele değişkene çevirebilir miyiz? $F$ sürekli ve kesin artan ise cevap, $F^{-1}$ ters fonksiyonunu uygulamaktır. Genel bir $F$ sıçramalara ve düz parçalara sahip olabilir ve o zaman tersi yoktur. Bu kısım her zaman işe yarayan bir yedek kurar ve böylece @thm:cdf-properties teoreminin karşıtını ispatlar.

## Kantil fonksiyonu

::: definition def:quantile-function (Kantil fonksiyonu)
$F$ bir dağılım fonksiyonu olsun. Onun **kantil fonksiyonu** (quantile function), şu şekilde tanımlanan $F^{-1} : (0, 1) \to \mathbb{R}$ fonksiyonudur:
$$ F^{-1}(u) = \inf \{ x \in \mathbb{R} : F(x) \ge u\} . $$
Bir $X$ rastgele değişkeni için $F_X^{-1}$ yazarız. $\mathbb{P}(X \le m) \ge \frac12$ ve $\mathbb{P}(X \ge m) \ge \frac12$ koşullarını sağlayan bir $m$ sayısı $X$'in bir **ortanca**sıdır (median) ve $F_X^{-1}(\frac12)$ en küçük ortancadır.
:::

::: lean def:quantile-function
:::

Buradaki [[infimum|infimum]] bir gerçek sayıdır. $\{x : F(x) \ge u\}$ kümesi boş değildir, çünkü $x \to \infty$ iken $F(x) \to 1 > u$ olur. Alttan sınırlıdır, çünkü $x \to -\infty$ iken $F(x) \to 0 < u$ olur. Burada $0 < u < 1$ kullanıyoruz ve $u = 0$ ile $u = 1$ bu yüzden dışarıda bırakılır.

$F$ sürekli ve kesin artan ise $F^{-1}(u)$, $F(x) = u$ koşulunu sağlayan tek bir $x$ noktasıdır. Bu durumda kantil fonksiyonu ters fonksiyondur ve gösterim uyumludur. $F(t) = 1 - e^{-t}$ olan bekleme süresi için $F^{-1}(u) = -\ln(1 - u)$ olur. @fig:rv-quantile öbür iki durumu gösteriyor. $F$'nin bir sıçraması $F^{-1}$'in düz bir parçası olur, $F$'nin düz bir parçası da $F^{-1}$'in bir sıçraması olur.

::: figure fig:rv-quantile {fig=p1-quantile width=1.0}
1'de sıçraması ve $[2, 3]$ üzerinde düz parçası olan bir dağılım fonksiyonu ve onun kantil fonksiyonu. $(0.3, 0.6]$ içindeki bütün $u$ değerleri için $F^{-1}(u) = 1$ olur, yani sıçramanın yeri. $u = 0.8$ noktasında kantil fonksiyonu, düz parçayı aşarak 2'den 3'e sıçrar. Kantil fonksiyonu soldan süreklidir.
:::

Infimum alınmasının ve “$> u$” değil “$\ge u$” yazılmasının nedeni bir sonraki sonuçtur. Bu sonuç, $F^{-1}$ ile $F$'nin ters fonksiyon olmadıkları yerlerde bile eşitsizliklerde ters fonksiyon gibi davrandığını söyler.

::: proposition prop:rv-quantile-switch (Değiştirme kuralı)
$F$ bir dağılım fonksiyonu, $u \in (0, 1)$ ve $x \in \mathbb{R}$ olsun. O zaman şu denklik geçerlidir:
$$ F^{-1}(u) \le x \iff u \le F(x) . $$
:::

::: proof
$S_u = \{y : F(y) \ge u\}$ olsun, böylece $F^{-1}(u) = \inf S_u$ olur. $F$ azalmayan olduğu için $y \in S_u$ ve $y' > y$ ise $y' \in S_u$ olur. Yani $S_u$, $\infty$'a uzanan bir aralıktır.

$S_u$ kümesi kendi infimumu olan $q = F^{-1}(u)$ noktasını içerir. $y_n \downarrow q$ olacak şekilde $y_n \in S_u$ alın. O zaman her $n$ için $F(y_n) \ge u$ olur ve $F$ sağdan sürekli olduğu için $F(y_n) \to F(q)$ olur. Yani $F(q) \ge u$ olur. Bu, $S_u = [q, \infty)$ olduğunu gösterir.

Şimdi $u \le F(x)$ ifadesi $x \in S_u$ demektir ve bu, $x \ge q$ ile aynıdır.
:::

::: lean prop:rv-quantile-switch
:::

Daha sonra kullanacağımız iki olgu hemen çıkar. $x = F^{-1}(u)$ için kural $F(F^{-1}(u)) \ge u$ verir. Ayrıca $u \le v$ iken $S_v \subseteq S_u$ olduğundan $F^{-1}$ azalmayandır. @exr:rv-quantile-properties daha fazlasını ister.

## Her dağılım fonksiyonu bir rastgele değişkenden gelir

::: theorem thm:quantile-transform (Kantil dönüşümü)
$F$, @thm:cdf-properties teoreminin 1'den 3'e kadar olan maddelerindeki özelliklere sahip bir fonksiyon olsun: azalmayan, sağdan sürekli, $-\infty$'da limiti 0 ve $\infty$'da limiti 1. $U$, $(0, 1)$ üzerinde düzgün olsun. O zaman $X = F^{-1}(U)$, dağılım fonksiyonu $F$ olan bir rastgele değişkendir.
:::

::: proof
Borel kümeleriyle birlikte $(0, 1)$ olasılık uzayını ve @def:uniform-interval tanımındaki düzgün olasılığı alın; $U(\omega) = \omega$ olsun. @prop:rv-quantile-switch önermesinin ispatı yalnızca varsayımdaki $F$ özelliklerini kullanır, bu yüzden burada da geçerlidir. Her $x$ için şunu verir:
$$ \{X \le x\} = \{ \omega \in (0, 1) : F^{-1}(\omega) \le x \} = \{ \omega \in (0, 1) : \omega \le F(x) \} = (0, F(x)] \cap (0, 1) . $$
Bu bir aralıktır, dolayısıyla bir olaydır ve @prop:rv-halflines gereğince $X$ bir rastgele değişkendir. Olasılığı aralığın uzunluğu olan $F(x)$'tir, yani $F_X(x) = \mathbb{P}(X \le x) = F(x)$.
:::

::: lean thm:quantile-transform
:::

@thm:cdf-properties ile birlikte bu, @sec:rv-distribution-functions kısmındaki soruyu cevaplar. Bir $F : \mathbb{R} \to \mathbb{R}$ fonksiyonu, ancak ve ancak azalmayan ve sağdan sürekli ise ve 0'dan 1'e gidiyorsa bir rastgele değişkenin dağılım fonksiyonudur. Yani bir dağılım böyle herhangi bir fonksiyonla verilebilir ve her seferinde bir olasılık uzayı kurmak zorunda kalmayız. İspat, @thm:uniform-interval-exists teoremindeki düzgün dağılımdan bir olasılık uzayı kurdu.

Karşıt yön de yararlıdır. $F$ sürekli ise ve $X$'in dağılım fonksiyonu $F$ ise, $F(X)$, $(0, 1)$ üzerinde düzgündür. @exr:rv-probability-integral bunun ispatını ve $F$'nin bir sıçraması olduğunda bir karşı örnek ister.

::: example ex:rv-quantile-traffic (Çözümlü bir örnek: trafik ışığı)
@ex:rv-traffic-light örneğindeki trafik ışığında bekleme süresi $W$ için $0 \le w < 2$ iken $F(w) = \frac{1 + w}{3}$, $w < 0$ iken $F = 0$ ve $w \ge 2$ iken $F = 1$ olsun. Kantil fonksiyonunu ve ortancaları bulun ve $W$'nin nasıl simüle edileceğini söyleyin.

$0 < u \le \frac13$ için $F(0) = \frac13 \ge u$ olur, oysa $x < 0$ için $F(x) = 0 < u$ olur, yani $F^{-1}(u) = 0$ olur. $\frac13 < u < 1$ için $\frac{1 + x}{3} = u$ denklemini çözeriz ve $F^{-1}(u) = 3u - 1$ buluruz. Böylece $F^{-1}(\frac12) = \frac12$ olur ve $F$, $\frac12$ yakınında kesin artan olduğu için tek ortanca $\frac12$'dir. $W$'yi simüle etmek için $U$ çekin; $U \le \frac13$ ise 0, değilse $3U - 1$ üretin. Hiç teori kullanmasak da yapacağımız şey budur: durumların üçte birinde ışık yeşildir ve beklemeyiz, öbür durumlarda bekleme süresi $[0, 2]$ üzerinde düzgündür.
:::

Bir ortanca tek olmak zorunda değildir. Hilesiz bir zar için $[3, 4]$ içindeki her $m$ sayısı $\mathbb{P}(X \le m) \ge \frac12$ ve $\mathbb{P}(X \ge m) \ge \frac12$ koşullarını sağlar. Kantil fonksiyonu en küçüğünü, yani $F^{-1}(\frac12) = 3$ değerini seçer. Birçok kitap onun yerine orta nokta olan $3.5$'i kullanır.

## Simülasyon ve ampirik dağılım fonksiyonu

Kantil dönüşümü, Bölüm 13'teki ilk simülasyon yöntemidir. Aşağıdaki program, $X_i = F^{-1}(U_i) = -\ln(1 - U_i)$ ile $F(x) = 1 - e^{-x}$ olan $n$ bekleme süresi çeker.

```go file=examples/P1/ecdf/ecdf.go region=quantile
for i := range out {
    u := rng.Float64()
    for u == 0 { // Float64 lies in [0, 1); the quantile function needs (0, 1)
        u = rng.Float64()
    }
    out[i] = Finv(u)
}
```

Noktaların doğru dağılıma sahip olduğunu nereden biliriz? $F$'yi $x_1, \ldots, x_n$ örnekleminin ampirik dağılım fonksiyonuyla karşılaştırın:
$$ F_n(x) = \frac{1}{n} \cdot \#\{ i : x_i \le x \} , $$
yani $x$'e eşit ya da ondan küçük noktaların oranı. Bu, örneklemden düzgün seçilmiş bir noktanın dağılım fonksiyonudur ve her noktada $\frac1n$ sıçraması olan bir basamak fonksiyonudur. @fig:rv-ecdf bunu 20 nokta için gösteriyor. Şu uzaklık
$$ D_n = \sup_{x} \lvert F_n(x) - F(x) \rvert $$
örneklemin $F$'den ne kadar uzak olduğunu ölçer. [[supremum|Supremum]] bütün gerçek $x$ değerleri üzerinden alınır, ama sürekli bir $F$ için bir örnek noktasının hemen yanında erişilir. Sıralanmış $x_{(i)}$ noktasında $F_n$, $\frac{i - 1}{n}$ değerinden $\frac{i}{n}$ değerine sıçrar, $F$ ise yerinden oynamaz. Yani yalnızca bu $2n$ sayıyı kontrol etmek gerekir. İndis Go'daki gibi 0'dan başlarsa kod şöyle olur:

```go file=examples/P1/ecdf/ecdf.go region=distance
for i, x := range xs {
    fx := F(x)
    above := float64(i+1)/n - fx // F_n jumps up to (i+1)/n at x
    below := fx - float64(i)/n   // just left of x, F_n is i/n
    d = max(d, above, below)
}
```

::: figure fig:rv-ecdf {fig=p1-ecdf width=0.8}
Kantil dönüşümüyle üretilen 20 bekleme süresinin ampirik dağılım fonksiyonu $F_{20}$ ve gerçek $F(x) = 1 - e^{-x}$. Vurgulu doğru parçası en büyük açıklığı, $D_{20} \approx 0.17$ değerini işaretler.
:::

Paketin testleri programı sabit tohumlarla çalıştırır. Uzaklığı ince bir ızgarayla kontrol eder ve noktaların yaklaşık yarısının $\ln 2$ ortancasının altına düştüğünü kontrol eder. Büyüyen $n$ değerleri için şunları verdi:

| $n$ | $D_n$ | $\sqrt{n} \, D_n$ |
|---:|---:|---:|
| 10 | 0.2549 | 0.806 |
| 100 | 0.0665 | 0.665 |
| 1000 | 0.0216 | 0.683 |
| 10000 | 0.0052 | 0.518 |
| 100000 | 0.0033 | 1.033 |

Uzaklık 0'a gider ve yaklaşık $\frac{1}{\sqrt n}$ hızıyla gider: son sütun ne büyür ne de 0'a gider, değerleri 0.5 ile 1.1 arasında kalır. Uzaklığın 1 olasılıkla 0'a gitmesi bir teoremdir ve $\sqrt{n} \, D_n$'in bilinen bir limit dağılımı vardır. Bu tür sonuçların araçları Bölüm 10 ve 11'de gelir ve Bölüm 13 bir örnekleyiciyi test etmek için $D_n$'i kullanır. Şimdilik tablo programın bir testidir: yanlış bir kantil fonksiyonu kullanmış olsaydık $D_n$ pozitif bir sayının yakınında takılıp kalırdı.

::: pitfall pit:rv-quantile-inverse (Tersi olmayan bir fonksiyonun tersini almak)
Trafik ışığını simüle etmek için $F(x) = u$ denklemini $x$ için çözmeyi deneyebilirsiniz. $u = 0.2$ için çözüm yoktur, çünkü $F$, 0'da $0.2$ değerini atlayarak sıçrar. Bir zar ve $u = \frac12$ için çok sayıda çözüm vardır: $[3, 4)$ aralığının hepsi. “$\inf$” ve “$\ge$” içeren kantil fonksiyonu her iki sorunu birden çözer. Kodlarken “$\ge$” yerine “$>$” yazarsanız, düz parçalar cevabı sağ uca kaydırır ve değiştirme kuralı bozulur.
:::

::: check chk:rv-quantiles
1. $[a, b]$ üzerindeki düzgün dağılımın kantil fonksiyonunu bulun.
2. $X$, 1, 2, 4 değerlerini sırasıyla $\frac12, \frac13, \frac16$ olasılıklarıyla alsın. Bütün $u \in (0, 1)$ için $F_X^{-1}(u)$ değerini ve $X$'in ortancalarını bulun.
3. Büyüklüğü 4 olan bir örneklem $0.1, 0.5, 0.6, 0.9$ değerleridir. $[0, 1]$ üzerindeki düzgün dağılıma göre $D_4$ değerini hesaplayın.
:::
