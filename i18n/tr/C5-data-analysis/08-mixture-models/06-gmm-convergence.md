---
title: "Yakınsama ve bileşenlerin sayısı"
source: content/C5-data-analysis/08-mixture-models/06-gmm-convergence.md
source_hash: "e71f92e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## EM nereye yakınsar

C. F. J. Wu, EM'nin limitlerinin hangi koşullar altında $\ell$'nin kritik noktaları olduğunu buldu [@wu1983].

::: theorem thm:gmm-wu (Wu'nun yakınsaklık teoremi) {lean="none: Mathlib has no EM algorithm and no theory of the limit points of the iterates of a point-to-set map, the Zangwill theorem of the proof"}
Parametreler açık bir $\Theta \subseteq \mathbb{R}^d$ kümesinde değişsin, $f(x, z; \theta)$ her $z$ için $\theta$'ya göre türevlenebilir olsun ve $Q(\theta \mid \theta')$ iki değişkenine göre birlikte sürekli olsun. Her $\theta' \in \Theta$ için M adımının, $Q(\cdot \mid \theta')$'nün $\Theta$ içinde bir maksimum noktası olduğunu ve $\{\theta \in \Theta : \ell(\theta) \ge \ell(\theta_0)\}$ kümesinin kompakt olduğunu varsayalım. O zaman bir $\theta_0, \theta_1, \dots$ EM dizisinin her $\theta^*$ yığılma noktası $\ell$'nin bir [[critical-point|kritik noktası]]dır ve $\ell(\theta_t)$ artarak $\ell(\theta^*)$'a yakınsar.
:::

İspatı @exr:gmm-wu verir. Bir kritik nokta bir [[local-maximum|yerel maksimum]] ya da bir eyer noktası, hatta çalıştırma tam üzerine düşerse bir yerel minimum olabilir. Teorem $\theta_t$ dizisinin yakınsadığını söylemez. Wu ayrıca, $\ell$'nin limit değerini aldığı kritik noktalar tek bir nokta oluşturduğunda, ya da ayrık bir küme oluşturup ayrıca $\lVert \theta_{t+1} - \theta_t \rVert \to 0$ olduğunda dizinin yakınsadığını gösterdi.

Bir Gauss karışımı için, @thm:gmm-unbounded teoreminin 1. maddesi gereğince, kompakt küme yoktur: bir dizi, $\Sigma_j$'nin tekil olduğu bir sivri tepeye yaklaşabilir. Alt eşik $\ell$'yi sınırlar, ama teoremdeki küme yine de kompakt olmayabilir, örneğin bir ağırlık 0'a yakınsadığında. Alt eşikle parametre kümesi açık da değildir, dolayısıyla alt eşiğin tuttuğu bir limitin $\ell$'nin bir kritik noktası olması gerekmez. Bu yüzden her uyumu kontrol ederiz ve @alg:gmm-bic, alt eşiğin tuttuğu uyumları atar.

## EM ne kadar hızlı yakınsar

Bir $\theta^*$ limitinin yakınında $\theta_t \mapsto \theta_{t+1}$ EM dönüşümü, doğrusal parçası gibi davranır:
$$ \theta_{t+1} - \theta^* \approx J (\theta_t - \theta^*) , $$
burada $J$, dönüşümün $\theta^*$'daki türevidir. Dempster, Laird ve Rubin, $-\nabla^2 \ell(\theta^*)$ gözlenen bilgisi pozitif tanımlı olduğunda $J$'nin özdeğerlerinin $[0, 1)$ içinde olduğunu ve örtük değişkenlerin gizlediği bilginin payını ölçtüğünü gösterdi [@dempster1977]. Hata her adımda yaklaşık olarak en büyük özdeğerle çarpılarak küçülür. Demek ki EM'nin [[order-of-convergence|yakınsama mertebesi]] 1'dir ve bileşenler örtüştüğünde hızı kötüdür (@fig:gmm-convergence).

::: figure fig:gmm-convergence {fig=c5-gmm-convergence width=0.85}
Simüle veri: $\mathcal{N}(0, 1)$'den 200 ve $\mathcal{N}(\Delta, 1)$'den 200 nokta, tohum 20261221. $k = 2$ ile, $\frac12$ ağırlıklarından, $\bar x \pm s$ ortalamalarından ve ikisi de $s^2$ olan varyanslardan başlatılan EM'nin $t$ adımına karşı, logaritmik ölçekte $\ell^* - \ell(\theta_t)$ farkı. $\Delta = 4$ için fark her adımda yaklaşık 0.55 katına iner ve 26 adımdan sonra $10^{-6}$'nın altındadır. $\Delta = 1.5$ için her adımda yaklaşık 0.9986 katına iner ve 2288 adım gerekir.
:::

$\Delta = 4$ ile uyum gerçeğe yakındır. $\Delta = 1.5$ ile tümsekler birleşir ve uyum gerçekten uzaktır. Yavaş bir EM çoğu zaman düz bir olabilirliğin işaretidir.

## Yeniden başlatmalar

@thm:gmm-wu herhangi bir kritik noktaya izin verir, bu yüzden EM'yi k-ortalamalar++ ile seçilen 20 başlangıçtan çalıştırır ve en büyük $\ell$'yi tutarız. Bekleme süreleri için 20 çalıştırmanın hepsi $-1157.54$'e ulaşır, ama iki boyutta Old Faithful için 7 çalıştırma bir yerel maksimumda durur (@fig:gmm-responsibilities). En iyi çalıştırma, bulduğumuz en iyi yerel maksimumdur; global olduğu ispatlanmış bir maksimum değildir.

## Bileşenlerin sayısını seçmek

Daha büyük bir $k$ en büyük olabilirliği hiçbir zaman düşürmez, bu yüzden olabilirlik $k$'yi seçemez. Bölüm 6, parametreler için bedel ödeten ölçütleri inceler; bunlardan biri Schwarz'ın Bayes bilgi ölçütüdür [@schwarz1978]:
$$ \mathrm{BIC} = -2 \ell(\hat\theta) + d \log n , $$ {#eq:gmm-bic}
burada $\hat\theta$ uyum, $d$ @eq:gmm-params ile verilen serbest parametre sayısı ve $n$ nokta sayısıdır. Daha küçük bir değer daha iyidir. Eklenen her parametrenin, bedelini karşılamak için $\ell$'yi $\frac12 \log n$'den fazla yükseltmesi gerekir.

::: algorithm alg:gmm-bic ($k$'yi BIC ile seçmek)
1. girdi: noktalar, en büyük $k_{\max}$, çalıştırmaların $R$ sayısı
2. $k = 1, \dots, k_{\max}$ için:
3. | @alg:gmm-em algoritmasını k-ortalamalar++ ile seçilen $R$ başlangıçtan çalıştırın
4. | alt eşiğin tuttuğu her çalıştırmayı atın: bir $\Sigma_j$'nin $\varepsilon$'a eşit bir özdeğeri vardır ya da bir $\pi_j < (p + 1)/n$'dir
5. | $\ell_k$, öteki çalıştırmaların son log-olabilirliklerinin en büyüğü olsun
6. | $\mathrm{BIC}_k \leftarrow -2 \ell_k + d_k \log n$; $d_k$, @eq:gmm-params ile bulunur
7. $\mathrm{BIC}_k$'si en küçük olan $k$'yi döndürün
:::

4\. adım, @thm:gmm-unbounded teoreminin sivri tepelerini, yani $p + 1$'den az nokta üzerindeki bileşenleri çıkarır. `Fit` fonksiyonu bunu uygular:

```go file=examples/C5/mixture/mixture.go region=gmm-fit
var best Model
bl := math.Inf(-1)
for range runs {
    m, trace, _ := EM(X, Start(r, X, k), iters, floor, tol)
    if Held(m, len(X), floor) {
        continue // a spike: discard the run
    }
    if ll := trace[len(trace)-1]; ll > bl {
        best, bl = m, ll
    }
}
```

| $k$ | 1 | 2 | 3 | 4 | 5 |
| --- | --- | --- | --- | --- | --- |
| Old Faithful, $\ell_k$ | $-1191.28$ | $-1046.39$ | $-1015.68$ | $-993.76$ | $-984.45$ |
| Old Faithful, BIC | 2409.56 | 2152.16 | 2123.12 | 2111.68 | 2125.44 |
| penguenler, $\ell_k$ | $-1516.15$ | $-1206.79$ | $-1146.43$ | $-1121.63$ | $-1102.37$ |
| penguenler, BIC | 3113.99 | 2582.79 | 2549.60 | 2587.50 | 2636.51 |

@fig:gmm-bic içindeki resimde BIC, penguenler için türlerin sayısı olan $k = 3$'ü seçer. $k = 5$'te 20 çalıştırmanın 4'ü, $-1081.30$'a kadar çıkan $\ell$ ile, bir sivri tepede biter ve 4. adım onları atar. Alt eşiğin tuttuğu bir uyum için BIC'in hiçbir anlamı yoktur. $\varepsilon$ onda birine her inişinde, böyle bir uyumun $\ell$'si, $\Sigma_j$'nin alt eşikteki her özdeğeri için yaklaşık $\frac{N_j}{2} \log 10$ büyür; burada $N_j$, sivri tepenin yumuşak sayımıdır. Demek ki yeterince küçük bir alt eşik böyle bir uyumun kazanmasını sağlar.

::: figure fig:gmm-bic {fig=c5-gmm-bic width=0.95}
Bileşenlerin $k$ sayısına karşı BIC; her uyum, alt eşiğin tutmadığı çalıştırmalar arasında, 20 çalıştırmanın en iyisidir. Solda: Old Faithful'un süresi ölçülmüş 221 püskürmesi; en küçük değer $k = 4$'te 2111.68'dir. Sağda: 342 standartlaştırılmış penguen; en küçük değer $k = 3$'te 2549.60'tır.
:::

Old Faithful için BIC $k = 4$'ü seçer, $k = 3$ de yakındır; bu bileşenler, püskürmenin fiziksel çeşitleri olmadan yoğunluğu betimler.

::: check chk:gmm-convergence
1. $k$ büyüdüğünde en büyük olabilirlik neden hiçbir zaman düşmez?
2. $n = 221$ iken, BIC'i düşürmek için eklenen bir parametre $\ell$'yi ne kadar yükseltmelidir?
3. EM bir veri kümesinde 2000 adım gerektiriyor. Bu, bileşenler hakkında ne düşündürür?
:::
