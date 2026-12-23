---
title: Çok adımlı yöntemlerin bölgeleri
source: content/C1-numerical-analysis/12-stiffness/03-stf-multistep-regions.md
source_hash: "18900f76"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğrusal çok adımlı bir @eq:lmm-method yöntemi, @eq:stf-test test denklemine uygulandığında doğrusal bir fark denklemine dönüşür. $f_{n + j} = \lambda y_{n + j}$ ve $z = h \lambda$ ile
$$ \sum_{j = 0}^{k} (\alpha_j - z \beta_j) \, y_{n + j} = 0 , $$ {#eq:stf-lmm-test}
elde edilir. Bu denklemin karakteristik polinomu, kararlılık polinomu $\rho(\zeta) - z \sigma(\zeta)$'dir. @thm:lmm-difference-equation gereğince bu denklemin bütün çözümleri ancak ve ancak bu polinom kök koşulunu sağlıyorsa sınırlıdır. Bu da @def:stf-region içindeki $\mathcal{S}$ tanımıdır. $z = 0$ için bu, $\rho$ polinomunun kök koşuludur. Bu yüzden ancak ve ancak yöntem sıfır kararlı ise $0 \in \mathcal{S}$ olur. Bu bölüm boyunca $\rho$ ve $\sigma$ polinomlarının ortak kökü olmadığını varsayarız. Ortak bir çarpanın tek etkisi, $z$'ye bağlı olmayan bir kök eklemek olurdu.

Küçük $z$ için kararlılık polinomunun bir kökü kesin çözümü izler. Yöntemin mertebesi $p$ ise, $h = z$ ve $y = e^{t}$ ile @thm:lmm-order-conditions gereğince $\rho(e^{z}) - z \sigma(e^{z}) = O(z^{p + 1})$ olur. Sıfır kararlı ve tutarlı bir yöntemde $\rho$ polinomunun 1 kökü basit olduğundan, kapalı fonksiyon teoremi $\zeta_1(z) = e^{z} + O(z^{p + 1})$ biçiminde bir kök verir. Bu kök esas köktür. Diğer $k - 1$ kök, $\rho$ polinomunun diğer köklerinden başlar ve bunlar parazit köklerdir. Çok adımlı bir yöntem, bir parazit kök diskten çıktığında ya da esas kök diskten çıktığında katı problemlerde başarısız olur.

## Sınır eğrisi

$z$, $\mathcal{S}$ kümesinin sınırı üzerindeyse, $\rho - z \sigma$ polinomunun bir kökü birim çember üzerindedir. Bu kök $\zeta = e^{i \theta}$ olsun. O zaman $\rho(e^{i \theta}) = z \sigma(e^{i \theta})$ olur ve $\sigma(e^{i \theta}) \ne 0$'dır, çünkü aksi hâlde $\rho$ ve $\sigma$ polinomlarının $e^{i \theta}$ ortak kökü olurdu. Böylece $z$ şu kapalı eğri üzerindedir:
$$ \Gamma = \Big\{ \frac{\rho(e^{i \theta})}{\sigma(e^{i \theta})} : 0 \le \theta \le 2 \pi \Big\} , $$ {#eq:stf-locus}
bu eğriye yöntemin **sınır eğrisi** (boundary locus) denir. Eğri düzlemi bağlantılı parçalara ayırır ve her parçada diskin içindeki köklerin sayısı değişmez.

::: proposition prop:stf-boundary-locus (Sınır eğrisi) {lean="none: the proof needs the connected components of the complement of a curve and a count of the roots of a polynomial on each component, and it is long"}
$G$, $\mathbb{C} \setminus \Gamma$ kümesinin bağlantılı bir bileşeni olsun ve $\beta_k \ne 0$ iken $z_\infty = \alpha_k/\beta_k$ olsun. O zaman ya $G$ içindeki $z_\infty$ dışındaki her nokta $\mathcal{S}$ içindedir ya da $G$'nin hiçbir noktası $\mathcal{S}$ içinde değildir. Dolayısıyla $\mathcal{S}$ kümesinin sınırı $\Gamma$ içinde kalır.
:::

::: proof
$z \in G$ için $\pi_z(\zeta) = \rho(\zeta) - z \sigma(\zeta)$ polinomunun $\lvert \zeta \rvert = 1$ çemberi üzerinde kökü yoktur, çünkü böyle bir kök $z$'yi $\Gamma$ üzerine koyardı. Argüman ilkesi gereğince $\pi_z$ polinomunun açık diskteki köklerinin sayısı, katlılıklarıyla birlikte sayıldığında şudur:
$$ N(z) = \frac{1}{2 \pi i} \oint_{\lvert \zeta \rvert = 1} \frac{\rho'(\zeta) - z \sigma'(\zeta)}{\rho(\zeta) - z \sigma(\zeta)} \, d\zeta . $$
İntegrali alınan fonksiyon, $G$ ile çemberin çarpımı üzerinde $z$ ve $\zeta$ bakımından süreklidir. Bu yüzden $N$, $G$ üzerinde süreklidir. $N$ tam sayı değerleri aldığından bağlantılı $G$ kümesi üzerinde sabittir. $z \ne z_\infty$ için $\pi_z$ polinomunun derecesi $k$'dır ve hiçbir kök çember üzerinde olmadığından, $z \in \mathcal{S}$ olması, $k$ kökün tamamının açık diskte olmasına, yani $N(z) = k$ olmasına denktir. Bu, $G$ içindeki bütün bu $z$ değerleri için geçerlidir ya da hiçbiri için geçerli değildir.
:::

Bölge böylece iki adımda bulunur: önce $\Gamma$ çizilir, sonra her parçada bir nokta test edilir. Program, eğrinin noktalarını hesaplar.

```go file=examples/C1/stiff/stiff.go region=boundary-locus
zs := make([]complex128, n+1)
for m := range zs {
    zeta := cmplx.Exp(complex(0, 2*math.Pi*float64(m)/float64(n)))
    rho, sigma, pw := complex(0, 0), complex(0, 0), complex(1, 0)
    for j := range alpha {
        rho += complex(alpha[j], 0) * pw
        sigma += complex(beta[j], 0) * pw
        pw *= zeta
    }
    zs[m] = rho / sigma
}
return zs
```

@fig:stf-boundary-locus içindeki resim, $\rho(\zeta) = \zeta^{2} - \zeta$ ve $\sigma(\zeta) = \frac{1}{2} (3 \zeta - 1)$ olan 2. mertebeden Adams-Bashforth yöntemi için adımları gösteriyor. $\zeta = 1$ noktası $z = 0$'a, $\zeta = -1$ noktası $z = 2/(-2) = -1$'e gider. Eğri, bu iki noktadan geçen kapalı bir eğridir. Eğrinin içinde kalan $z = -\frac{1}{2}$ noktasında $\pi_z(\zeta) = \zeta^{2} - \frac{1}{4} \zeta - \frac{1}{4}$ polinomunun kökleri $0.640$ ve $-0.390$'dır ve ikisi de diskin içindedir. Böylece $\mathcal{S}$ eğrinin içidir ve gerçek eksen üzerinde $[-1, 0]$ aralığıdır.

::: figure fig:stf-boundary-locus {fig=c1-stf-boundary-locus width=0.95}
AB2 yönteminin sınır eğrisi. (a) $\theta = k \pi/3$ için $\zeta = e^{i \theta}$ noktalarıyla birim çember. (b) Bu noktaların $z = \rho(\zeta)/\sigma(\zeta)$ görüntüleri, aynı etiketlerle. Eğri 0 ve $-1$ noktalarından geçer ve gölgeli iç bölge $\mathcal{S}$'dir.
:::

## Adams yöntemleri ve BDF

@fig:stf-adams-regions içindeki resim, Bölüm 11'deki Adams yöntemlerinin bölgelerini gösteriyor. Açık yöntemlerin bölgeleri küçüktür ve mertebe arttıkça küçülür: gerçek eksen üzerinde AB1'den AB4'e kadar sırasıyla $-2$, $-1$, $-\frac{6}{11}$ ve $-0.3$ noktasında sona erirler. AB3 bölgesi, $\operatorname{Re} z = 0.1$ değerine kadar sağ yarı düzleme bile uzanır. Kapalı yöntemlerin bölgeleri daha büyüktür ve AM3'ten AM5'e kadar $-6$, $-3$ ve $-1.84$ noktasında sona erer, ama bunlar da sınırlıdır. AM1 kapalı Euler yöntemidir, AM2 ise yamuk yöntemidir. Bu iki yöntemin bölgeleri, @sec:stf-a-stability kısmında ispatlanacağı gibi, sol yarı düzlemin tamamını içerir. Dolayısıyla mertebesi 3 ya da daha yüksek olan Adams yöntemleri, katı problemlerde aynı maliyetteki açık Runge-Kutta yöntemlerinden daha iyi değildir.

::: figure fig:stf-adams-regions {fig=c1-stf-adams-regions width=0.95}
(a) Gerçek eksen üzerinde $-2$, $-1$, $-\frac{6}{11}$ ve $-0.3$ noktasında sona eren AB1'den AB4'e Adams-Bashforth yöntemlerinin bölgeleri. (b) $-6$, $-3$ ve $-1.84$ noktasında sona eren ve yukarı doğru $3.19$, $1.90$ ve $1.51$ değerlerine kadar uzanan AM3'ten AM5'e Adams-Moulton yöntemlerinin bölgeleri. İki panelin ölçekleri farklıdır.
:::

Geriye doğru türev formülleri ise tersine davranır. Bunların bölgesi, @fig:stf-bdf-regions içindeki resimde görüldüğü gibi, sınırlı bir kümenin dışıdır. Kapalı Euler yöntemi olan BDF1 için kararsız küme $\lvert z - 1 \rvert < 1$ diskidir. Mertebe yükseldikçe kararsız küme büyür. Pozitif gerçek eksen üzerinde BDF1'den BDF6'ya kadar sırasıyla 2, 4, $6.67$, $10.67$, $17.07$ ve $27.73$ değerine ulaşır. Kesin çözümün büyüdüğü bu yerde kararlılık zaten istenmez. Negatif gerçek eksenin tamamı, altı yöntem için de $\mathcal{S}$ içindedir. BDF3'ten BDF6'ya kadar kararsız küme sanal eksenin yakınında sol yarı düzleme geçer. Bu yüzden bölge, negatif gerçek eksen çevresinde bir sektör içerir ama yarı düzlemin tamamını içermez. Bu sektörler @sec:stf-a-stability kısmında ölçülür.

::: figure fig:stf-bdf-regions {fig=c1-stf-bdf-regions width=0.95}
BDF1'den BDF6'ya kadar yöntemlerin bölgeleri (gölgeli). Her biri, pozitif gerçek eksen üzerinde 2, 4, $6.67$, $10.67$, $17.07$ ve $27.73$ değerine ulaşan beyaz kararsız kümenin dışıdır. Kesikli ışınlar, bölge içindeki en büyük $\lvert \arg(-z) \rvert \le \alpha$ sektörünü sınırlar. Burada $\alpha = 90°$, $90°$, $86.03°$, $73.35°$, $51.84°$ ve $17.84°$'dir. Panellerin ölçekleri farklıdır.
:::

::: check chk:stf-multistep-regions
1. Yamuk yönteminin kararlılık polinomunu çok adımlı bir yöntem olarak yazın ve kökünü bulun.
2. AB2 yönteminin sınır eğrisinin $\theta = \pi/2$ için noktasını hesaplayın.
3. $z = 3$ neden BDF2 bölgesinde değildir, $z = 5$ ise bölgededir?
:::
