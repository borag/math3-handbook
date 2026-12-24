---
title: Bootstrap testleri
source: content/P2-statistics/09-bootstrap/08-boot-tests.md
source_hash: "2388f9e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir p-değeri, $H_0$ hipotezi altında hesaplanan bir olasılıktır. Bu yüzden bir bootstrap testi, verinin ampirik dağılımından değil, $H_0$'ı sağlayan bir dağılımdan yeniden örneklem çekmelidir. Bu kısım kuralı iki örnekleme uygular, bir Monte Carlo testinin düzeyini bulur ve bootstrap testini Bölüm 8'deki [[permutation-test|permütasyon testi]] ile karşılaştırır.

## Hipotez altında yeniden örnekleme

::: example ex:boot-two-sample (İki bekleme süresi)
Canan ve Minh iki otobüs durağındaki bekleme sürelerini 10 dakikalık birimlerle ölçüyor. Canan'ın $m = 12$, Minh'in $n = 15$ değeri var. Değerler üstel dağılımlardan simüle edilmiştir (tohum 88):

- Canan: 0.29, 2.66, 0.59, 0.11, 0.49, 0.02, 0.60, 0.21, 0.42, 0.05, 0.88, 1.09;
- Minh: 1.45, 0.38, 0.81, 0.46, 3.20, 1.10, 0.66, 2.16, 0.01, 6.39, 1.14, 3.66, 1.21, 0.12, 0.75.

Ortalamalar $\bar x = 0.618$ ve $\bar y = 1.567$, standart sapmalar $s_x = 0.722$ ve $s_y = 1.699$'dur. Ortalama bekleme süresi iki durakta aynı mı? Şu istatistiğe bakalım:
$$ T = \frac{\bar X - \bar Y}{\sqrt{s_X^2/m + s_Y^2/n}} $$
Bunun değeri $t = -1.954$'tür. Büyük örneklemlerde $T$, $H_0$ altında standart normale yakındır ve bu, iki yönlü p-değerini $2(1 - \Phi(1.954)) = 0.051$ verir. Ama örneklemler küçük ve çarpıktır.
:::

$H_0$ altında yeniden örnekleme yapmak için önce iki örneklemi ortak bir ortalamaya kaydırırız. 27 değerin tümünün ortalaması $\bar z = 1.145$ olsun ve $\tilde x_i = x_i - \bar x + \bar z$ ile $\tilde y_j = y_j - \bar y + \bar z$ alın. Kaydırılmış örneklemlerin ortalamaları eşittir, biçimlerini ve yayılımlarını korurlar. $\tilde x_i$ değerlerinden $m$ büyüklüğünde bir yeniden örneklem, bundan ayrı olarak $\tilde y_j$ değerlerinden $n$ büyüklüğünde bir yeniden örneklem çekin ve $T^*$ değerini hesaplayın. Bunu $B$ kez yineleyin. Bootstrap p-değeri şudur:
$$ \hat p = \frac{1 + \#\{b : |T_b^*| \ge |t|\}}{B + 1} . $$ {#eq:boot-p-value}

$B = 9999$ ile (tohum 89), $|T_b^*|$ değerlerinden 881'i 1.954'e ulaşır ve $\hat p = 0.088$ olur. Normal yaklaşım 0.051 demişti. Çarpık örneklemler, $|T|$'nin büyük değerlerini normal dağılımın söylediğinden daha sık yapar ve bootstrap bunu görür.

::: pitfall pit:boot-null-resampling (Hipotez altında yeniden örnekleme yapın)
Kaydırılmamış örneklemlerden yeniden örnekleme yapmak, 0 yerine gözlenen $t$ civarında merkezlenmiş $T$ kopyaları verir. Otobüs verisi için bu yanlış yöntem $\hat p = 0.568$ verir, çünkü $T^*$ değerlerinin yaklaşık yarısı 0'dan $t$ kadar uzaktır. Böyle bir test neredeyse hiç reddetmez. Yeniden örnekleme dağılımını her zaman $H_0$ onun için doğru olacak biçimde kurun.
:::

## Bir Monte Carlo testinin düzeyi

@eq:boot-p-value içindeki pay ve paydadaki $1$ bir ayrıntı değildir. Kopyalar ve gözlenen istatistik değiştirilebilir olduğunda, yani $(T, T_1^*, \dots, T_B^*)$ değerlerinin herhangi bir yeniden sıralaması aynı dağılıma sahip olduğunda, testin düzeyini tam yapar.

::: proposition prop:boot-test-level (Bir Monte Carlo testinin düzeyi)
$H_0$ altında $T, T_1^*, \dots, T_B^*$ değişkenlerinin değiştirilebilir ve 1 olasılıkla birbirinden farklı olduğunu varsayın. $\hat p = \frac{1 + \#\{b : T_b^* \ge T\}}{B + 1}$ olsun. O zaman her $\alpha \in (0, 1)$ için
$$ P_{H_0}(\hat p \le \alpha) = \frac{\lfloor \alpha(B + 1) \rfloor}{B + 1} \le \alpha . $$
:::

::: proof
$R$, $T$'nin $B + 1$ değer arasında büyükten küçüğe rankı olsun: $R = 1 + \#\{b : T_b^* > T\}$. Değerler farklı olduğunda $\#\{b : T_b^* \ge T\} = R - 1$ olur, dolayısıyla $\hat p = \frac{R}{B+1}$ olur. Değiştirilebilirlik gereğince $B + 1$ değerin her biri her ranka eşit olasılıkla sahiptir, bu yüzden $R$, $\{1, \dots, B + 1\}$ üzerinde düzgündür. Buradan $P(\hat p \le \alpha) = P(R \le \alpha(B + 1)) = \frac{\lfloor \alpha(B+1) \rfloor}{B + 1}$ bulunur.
:::

::: lean prop:boot-test-level
:::

$B = 999$ ve $\alpha = 0.05$ ile düzey tam olarak $\frac{50}{1000} = 0.05$ olur. Koşul ne zaman doğrudur? $T_1^*, \dots, T_B^*$ değerleri, birbirinden ve verilerden bağımsız olarak, $T$'nin $H_0$ altındaki kesin dağılımından çekildiğinde geçerlidir. $H_0$, $T$'nin dağılımını belirlediğinde bu dağılım bilinir. @ex:boot-exponential-test içindeki üstellik testi böyle bir durumdur: $\frac{S}{\bar X}$ her üstel dağılım altında aynı dağılıma sahiptir, bu yüzden uydurulmuş üstel dağılımdan çekmek tam kopyalar verir. İki örneklem testinde ise $H_0$ iki dağılımın biçimlerini açık bırakır, yeniden örnekleme dağılımı $H_0$ altındaki bir dağılımın yalnızca bir kestirimidir ve düzey yaklaşıktır. Hatası, Kısım 5'teki nedenlerle, $m$ ve $n$ büyüdükçe kaybolur.

## Bootstrap ve permütasyon testleri

Bölüm 8 aynı verileri permütasyonlarla test eder: 27 değeri bir araya toplayın, onları rastgele 12 ve 15 büyüklüğünde gruplara ayırın ve $T$'yi yeniden hesaplayın. Otobüs verisi için 9999 rastgele ayırma 0.050 p-değerini verir. Permütasyon testi (@def:perm-permutation-test), $H_0$ altında iki örneklemin aynı dağılımdan geldiğini varsayar ve düzeyi tamdır. Bootstrap testi yalnızca ortalamaların eşit olduğunu varsayar ve düzeyi yaklaşıktır. Minh'in değerleri Canan'ınkilerden daha dağınıktır, bu yüzden ortalamalar hakkındaki bir soru için kullanılacak test bootstrap testidir.

::: check chk:boot-tests
1. $B = 99$ ile $\hat p$'nin olası değerleri nelerdir ve $\hat p \le 0.05$ olduğunda reddeden testin tam düzeyi nedir?
2. Tek örneklemle $H_0: \mu = 2$ hipotezini bootstrap ile test etmek için, yeniden örneklemeden önce veriyi nasıl kaydırmalısınız?
3. @pit:boot-null-resampling içindeki kaydırılmamış yeniden örnekleme neden $\frac12$ civarında bir p-değeri verir?
:::
