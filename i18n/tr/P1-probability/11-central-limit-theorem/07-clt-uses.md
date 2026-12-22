---
title: Normal yaklaşımın kullanımı
source: content/P1-probability/11-central-limit-theorem/07-clt-uses.md
source_hash: "08032f24"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım teoremi uygulamalı kurallara dönüştürür. İlk kural, tam sayı değerli değişkenler için yaklaşımı iyileştirir. İkinci kural, değişkenler üzerinde hiçbir sınır olmadan verilerden hata çubukları verir. İkisi de yaklaşımdır ve kısmın son parçası nerede geçersiz olduklarını gösterir.

## Süreklilik düzeltmesi

Tam sayı değerli bir $S$ değişkeni kütlesini tam sayılara yerleştirir, normal eğri ise onu doğru boyunca yayar. $\mathbb{P}(S = k)$ olasılığını, $[k - \frac12, k + \frac12]$ üzerinde genişliği 1 olan bir kutunun alanı olarak düşünün. O zaman $\mathbb{P}(S \le b)$, $b + \frac12$ noktasına kadarki kutuların alanıdır ve normal eğri $b$ noktasında değil, $b + \frac12$ noktasında kesilmelidir. Tam sayılardan oluşan bir aralığın her ucunda yapılan bu $\frac12$ kaydırmasına **süreklilik düzeltmesi** (continuity correction) denir. @fig:clt-continuity-correction bunu gösteriyor.

::: proposition prop:normal-approximation-binomial (Süreklilik düzeltmesiyle normal yaklaşım)
$S_n$, $n$ ve $p \in (0, 1)$ parametreli binom dağılımlı olsun ve $q = 1 - p$ olsun. $a \le b$ tam sayıları için şu ifadeyi tanımlayalım:
$$ N_n(a, b) = \Phi\Big(\frac{b + \frac12 - np}{\sqrt{npq}}\Big) - \Phi\Big(\frac{a - \frac12 - np}{\sqrt{npq}}\Big) . $$
O zaman $n \to \infty$ iken $\sup_{a \le b} \big| \mathbb{P}(a \le S_n \le b) - N_n(a, b) \big| \to 0$ olur.
:::

::: proof
$F_n$, $Z_n = \frac{S_n - np}{\sqrt{npq}}$ değişkeninin dağılım fonksiyonu olsun ve $h = \frac{1}{\sqrt{npq}}$ olsun. $x_k = (k - np)h$ ile şu eşitlik vardır:
$$ \mathbb{P}(a \le S_n \le b) = F_n(x_b) - F_n(x_{a-1}) . $$
@thm:de-moivre-laplace ve Pólya teoremi (@prop:clt-polya) gereğince $\varepsilon_n = \sup_x |F_n(x) - \Phi(x)| \to 0$ olur. $N_n(a, b)$ içindeki $\Phi$'nin iki argümanı $x_b + \frac h2$ ve $x_{a-1} + \frac h2$'dir. $\Phi$'nin türevi $\varphi \le \frac{1}{\sqrt{2\pi}} < \frac12$ olduğundan $\frac h2$ kadar bir kaydırma $\Phi$'yi $\frac h4$'ten az değiştirir. Böylece önermedeki fark, bütün $a \le b$ için en çok $2\varepsilon_n + \frac h2$ olur ve bu 0'a gider.
:::

::: lean prop:normal-approximation-binomial
:::

Önerme, düzeltmenin zarar vermediğini ispatlar. Değeri hatanın büyüklüğünde yatar. $p = \frac12$ olduğunda düzeltmeli hata $\frac1n$ mertebesindedir, düzeltmesiz hata ise $\frac{1}{\sqrt n}$ mertebesindedir. Diğer $p$ değerleri için düzeltme, kutulardan gelen $\frac{1}{\sqrt n}$ mertebesindeki hatayı giderir ve çarpıklıktan gelen hatayı bırakır. Aynı düzeltme, Poisson sayımı ya da zarların toplamı gibi tam sayı değerli her değişken için geçerlidir.

::: figure fig:clt-continuity-correction {fig=p1-continuity-correction width=1}
20 ve $\frac12$ parametreli binom dağılımlı $S$ için süreklilik düzeltmesi. Her $\mathbb{P}(S = k)$ olasılığı, $k$ merkezli, genişliği 1 olan bir kutudur; $k \le 8$ için kutular doludur. Normal eğrinin altındaki renkli alan $8.5$ noktasında biter. Kesin değer: $\mathbb{P}(S \le 8) = 0.2517$. Düzeltme olmadan $\Phi\big(\frac{8 - 10}{\sqrt5}\big) = 0.1855$; düzeltmeyle $\Phi\big(\frac{8.5 - 10}{\sqrt5}\big) = 0.2512$.
:::

Önceki örnekler de aynı biçimde iyileşir. @ex:clt-tosses örneğindeki 10 000 atışta $[4949.5, 5050.5]$ aralığı $\Phi(1.01) - \Phi(-1.01) = 0.6875$ verir ve bu, dört basamağa kadar kesin değere eşittir. @ex:clt-dice-600 örneğindeki 600 zar için toplam 1'er adımla ilerler ve $\mathbb{P}(S_{600} \ge 2150) \approx 1 - \Phi\big(\frac{2149.5 - 2100}{41.83}\big) = 0.11835$ bulunur, kesin değer ise $0.11838$'dir.

::: example ex:clt-airline (Fazla bilet satışı)
Bir havayolu, 300 koltuklu bir uçuş için 320 bilet satıyor. Her yolcu, diğerlerinden bağımsız olarak $0.9$ olasılıkla geliyor. Gelen yolcu sayısının koltuk sayısından fazla olma olasılığı nedir?

Yolcu sayısı $S$, ortalaması 288 ve standart sapması $\sqrt{320 \cdot 0.9 \cdot 0.1} = 5.367$ olan binom dağılımlıdır. Süreklilik düzeltmesiyle şu yaklaşım bulunur:
$$ \mathbb{P}(S \ge 301) \approx 1 - \Phi\Big(\frac{300.5 - 288}{5.367}\Big) = 1 - \Phi(2.329) \approx 0.0099 . $$
Kesin değer $0.0068$'dir. Mutlak hata küçüktür, $0.003$, ama göreli hata $\%45$'tir. $p = 0.9$ olan binom dağılımı sola çarpıktır, bu yüzden sağ kuyruğu normalinkinden incedir. Bir kuyruğun uç kesiminde normal yaklaşım doğru büyüklük mertebesini verir, ama doğru basamakları vermez. Fazla bilet satışının riskiyle ilgili bir karar için kesin binom toplamını hesaplayın.
:::

## Güven aralıkları

Teoremin en önemli kullanımı, bir örneklem ortalamasının hatasının büyüklüğünü vermektir. Zayıf yasa $\overline{X}_n$'in $\mu$'ye yakın olduğunu söyler. Merkezî limit teoremi ne kadar yakın olduğunu söyler: $\overline{X}_n - \mu$ yaklaşık olarak standart sapması $\frac{\sigma}{\sqrt n}$ olan normal dağılımlıdır, dolayısıyla şu yakınsama vardır:
$$ \mathbb{P}\Big(|\overline{X}_n - \mu| \le 1.96 \frac{\sigma}{\sqrt n}\Big) = \mathbb{P}(|Z_n| \le 1.96) \to \Phi(1.96) - \Phi(-1.96) = 0.95 . $$
Genellikle $\sigma$ da bilinmez. Onun yerine örneklem standart sapmasını koyun:
$$ s_n = \sqrt{\frac{1}{n - 1} \sum_{i=1}^n (X_i - \overline{X}_n)^2} , $$
bu nicelik güçlü yasa gereğince hemen hemen kesin olarak $\sigma$'ya yakınsar (@exr:clt-sample-sd). $\frac{s_n}{\sqrt n}$ niceliği ortalamanın **standart hata**sıdır (standard error).

::: definition def:confidence-interval (Güven aralığı)
$\theta$ bilinmeyen bir sayı olsun ve $L$ ile $U$, verilerden hesaplanan, $L \le U$ olan rastgele değişkenler olsun. $\mathbb{P}(L \le \theta \le U) \ge 1 - \alpha$ olduğunda $[L, U]$ aralığı, $\theta$ için $1 - \alpha$ düzeyinde bir **güven aralığı**dır (confidence interval). $[L_n, U_n]$ aralıklarından oluşan bir dizi, $\mathbb{P}(L_n \le \theta \le U_n) \to 1 - \alpha$ olduğunda asimptotik $1 - \alpha$ düzeyine sahiptir.
:::

::: lean def:confidence-interval
:::

Varyansı sonlu olan bağımsız ve aynı dağılımlı veriler için şu aralığın asimptotik düzeyi $0.95$'tir:
$$ \overline{X}_n \pm 1.96 \, \frac{s_n}{\sqrt n} $$ {#eq:clt-interval}
$s_n$ yerine $\sigma$ yazılırsa bu, yukarıdaki hesaptır. $\sigma$'dan $s_n$'ye geçiş, $\frac{\sigma}{s_n}$ çarpanının rastgele olduğu, @prop:clt-affine önermesinin bir sürümüdür. Bu, P3 cildinin ispatladığı Slutsky teoremidir. Diğer düzeyler için $1.96$ yerine $\Phi(z) = 1 - \frac\alpha2$ olan $z$ sayısını koyun; $\%90$ için $z = 1.645$, $\%99$ için $z = 2.576$ gibi.

Olasılık, tek bir aralıkla ilgili değil, yöntemle ilgilidir. Veriler gelmeden önce aralık rastgeledir ve $\mu$'yü $0.95$ olasılıkla içerir. Veriler geldikten sonra aralık sabittir ve $\mu$'yü ya içerir ya da içermez. @fig:clt-confidence-interval yöntemin 50 tekrarını gösteriyor.

::: figure fig:clt-confidence-interval {fig=p1-confidence-interval width=1}
Hilesiz bir zarın ortalaması için elli adet $\%95$ güven aralığı. Her biri @eq:clt-interval ile 50 atıştan elde edilir. Dikey çizgi gerçek ortalama olan $3.5$'tir. Üç aralık (vurgu renginde 21, 28 ve 29. çalıştırmalar) onu kaçırır; beklenen sayı $2.5$'tir.
:::

`examples/P1/galton` içindeki Go fonksiyonu `Coverage`, yöntemi çok kez tekrarlar ve $\mu$'yü içeren aralıkları sayar.

```go file=examples/P1/galton/galton.go region=interval
hits := 0
for r := 0; r < runs; r++ {
    sum, sumsq := 0.0, 0.0
    for i := 0; i < n; i++ {
        x := draw(rng)
        sum += x
        sumsq += x * x
    }
    mean := sum / float64(n)
    s := math.Sqrt((sumsq - float64(n)*mean*mean) / float64(n-1))
    if math.Abs(mean-mu) <= 1.96*s/math.Sqrt(float64(n)) {
        hits++
    }
}
return float64(hits) / float64(runs)
```

Test, güçlü biçimde çarpık bir dağılım olan, ortalaması 1 olan üstel dağılımdan veriler çeker ve her $n$ için 10 000 aralık oluşturur. Kapsama oranı $n = 5$ için $0.813$, $n = 30$ için $0.919$ ve $n = 1000$ için $0.948$'dir. $0.95$ düzeyi yalnızca limitte geçerlidir ve çarpık bir dağılım için limite yavaş varılır.

::: example ex:clt-poll (Anket, üçüncü kez)
@ex:lln-poll örneğindeki anket için örneklem oranı $\hat p$'nin standart sapması $\sqrt{p(1 - p)/n} \le \frac{1}{2\sqrt n}$'dir. $1.96 \cdot \frac{1}{2\sqrt n} \le 0.03$ olduğunda hata yaklaşık $\%95$ olasılıkla en çok 3 yüzde puan olur; bu koşul şu demektir:
$$ n \ge \Big(\frac{1.96}{0.06}\Big)^2 = 1067.1 . $$
Demek ki 1068 kişi yeter. Hoeffding eşitsizliğinden (@ex:lln-poll-hoeffding) 2050, Chebyshev eşitsizliğinden 5556 çıkıyordu. Gerçek anketlerin büyüklüğü budur. Bunun bedeli, garantinin artık yaklaşık olmasıdır: bu bir eşitsizlik değil, bir limittir.
:::

::: example ex:clt-monte-carlo (Monte Carlo için hata çubukları)
$\pi$ için @alg:monte-carlo algoritmasında her $Y = 4 \cdot \mathbf{1}\{U^2 + V^2 \le 1\}$ örneğinin standart sapması $\sigma = 4\sqrt{\frac\pi4(1 - \frac\pi4)} \approx 1.642$'dir. Hatanın yaklaşık $\%95$ olasılıkla en çok $0.01$ olması için $1.96 \cdot \frac{1.642}{\sqrt n} \le 0.01$ gerekir, yani $n \approx 103\,600$. $Y$ hakkında yalnızca $[0, 4]$ içinde kaldığını bilen Hoeffding eşitsizliği $295\,111$ nokta ister. Uygulamada $\sigma$ bilinmez ve program kestirimi ve $\pm 1.96$ standart hatayı bildirir. @sec:lln-monte-carlo kısmındaki tablonun son sütunu bu standart hatadır.
:::

::: pitfall pit:clt-approximate-coverage (Düzey yalnızca yaklaşıktır)
@eq:clt-interval aralığının, sabit bir $n$ için $\mu$'yü içerme olasılığı tam olarak $0.95$ değildir. Çarpık bir dağılımdan alınan küçük örneklemlerde, `Coverage` testinin gösterdiği gibi, çok daha sık kaçırır. Ağır kuyruklu bir dağılımda örneklem hiç büyük değer içermeyebilir ve o zaman $s_n$, $\sigma$'dan çok daha küçük olur. Varyans sonsuzsa aralığın anlamı yoktur. Ayrıca teorem bağımsız gözlemler ister: veriler pozitif korelasyonluysa gerçek hata $\frac{s_n}{\sqrt n}$'den büyüktür ve aralık fazla kısa kalır.
:::

::: check chk:clt-uses
1. Hilesiz bir paranın 100 atışında en çok 40 tura gelme olasılığını süreklilik düzeltmesiyle ve düzeltmesiz yaklaşık olarak hesaplayın.
2. 400 ölçümlük bir örneklemin ortalaması $12.3$ ve standart sapması $2.0$'dır. Gerçek ortalama için $\%95$ güven aralığı verin.
3. Hatanın yaklaşık $\%95$ olasılıkla en çok 1 yüzde puan olması için bir anket kaç kişiye sormalıdır?
:::
