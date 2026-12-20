---
title: Olasılığı değiştirmek
source: content/P3-probability-theory/02-expectation-integral/07-pexp-change-measure.md
source_hash: "0751e810"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Örnek uzay üzerindeki bir yoğunluk, bir olasılığı başka bir olasılığa dönüştürür. En basit durumda hilesiz bir madenî para hileli bir paraya dönüşür ve adil atışların bir simülasyonu hileli para için ortalamaları hesaplar.

::: example ex:pexp-reweight-coin (Adil atışlardan hileli bir para)
Hilesiz bir madenî parayı $10$ kez atın ve $H$ tura sayısı olsun. Sonuca şu ağırlığı verin:
$$ Z = (2p)^H \, \big(2(1 - p)\big)^{10 - H} , \qquad p = 0.7 . $$
$H$ turalı her dizinin olasılığı $2^{-10}$'dur ve $2^{-10} Z = p^H (1 - p)^{10 - H}$ olur. Bu, $\mathbb{P}(\text{tura}) = p$ olan bir para için dizinin olasılığıdır. Dolayısıyla atışların bir fonksiyonunun ağırlıklı ortalaması, o fonksiyonun hileli para için ortalamasıdır. Program, tohum $5$ ile $10$ adil atışlık $200\,000$ deneme çeker ve $H$'nin ağırlıklı ortalamasını alır:

```go file=examples/P3/integrability/integrability.go region=tilt
for range m {
    h := 0
    for range n {
        h += int(rng.Uint64() >> 63)
    }
    z := math.Pow(2*p, float64(h)) * math.Pow(2*(1-p), float64(n-h))
    mean += f(h) * z
    avgZ += z
}
return mean / float64(m), avgZ / float64(m)
```

Sonuç $7.0586$ çıkar. Hileli para için kesin ortalama $10 \cdot 0.7 = 7$'dir. Ortalama ağırlık $1.0062$'dir ve kesin ortalaması olan $1$'e yakındır. Ağırlıklı ortalamanın standart hatası yaklaşık $0.037$'dir. Hileli paranın doğrudan simülasyonunda standart hata $0.003$'tür, çünkü ağırlıklı ortalamada çok turalı birkaç deneme büyük ağırlık taşır.
:::

## Yoğunluklu olasılıklar

::: definition def:pexp-change-measure (Olasılık değişimi)
$Z \ge 0$, $(\Omega, \mathcal{F}, \mathbb{P})$ üzerinde $\mathbb{E}[Z] = 1$ olan bir rastgele değişken olsun. $Z$ yoğunluğuna sahip $\mathbb{Q}$ olasılığı şudur:
$$ \mathbb{Q}(A) = \mathbb{E}\big[Z \mathbf{1}_A\big] , \qquad A \in \mathcal{F} . $$
$Z = d\mathbb{Q}/d\mathbb{P}$ yazarız ve $\mathbb{Q}$ altındaki beklenen değer için $\mathbb{E}_\mathbb{Q}$ kullanırız. $\mathbb{P}$'den $\mathbb{Q}$'ya geçişe **olasılık değişimi** (change of probability) denir.
:::

$\mathbb{Q}$ bir olasılıktır: $\mathbb{Q}(\Omega) = \mathbb{E}[Z] = 1$ ve sayılabilir toplamsallık, seriler için monoton yakınsaklıktan çıkar. Bu, N6'daki yoğunluklu ölçünün (@prop:mct-density-measure) bir olasılık uzayındaki hâlidir. Ölçü şu özelliğe sahiptir: $\mathbb{P}(A) = 0$ ise $\mathbb{Q}(A) = 0$ olur. Radon ve Nikodym teoremi (N6, @thm:radn-radon-nikodym) tersini verir: $\mathcal{F}$ üzerinde bu özelliğe sahip her $\mathbb{Q}$ olasılığının, hemen hemen kesin olarak biricik bir $Z$ yoğunluğu vardır.

::: proposition prop:pexp-change-law (Olasılık değişimi altında beklenen değerler)
$\mathbb{Q}$, $\mathbb{P}$'ye göre $Z$ yoğunluğuna sahip olsun.

1. Her $Y \ge 0$ rastgele değişkeni için $\mathbb{E}_\mathbb{Q}[Y] = \mathbb{E}[YZ]$ olur. Bir $Y$ rastgele değişkeni, ancak ve ancak $YZ$ değişkeni $\mathbb{P}$-integrallenebilirse $\mathbb{Q}$-integrallenebilirdir ve o zaman aynı formül geçerlidir.
2. Hemen hemen kesin olarak $Z > 0$ ise $\mathbb{P}$'nin $\mathbb{Q}$'ya göre yoğunluğu $1/Z$'dir.
3. $X$ bir rastgele değişken ise $\mathbb{Q}$ altındaki dağılımı $\mu_X^\mathbb{Q}(B) = \mathbb{E}[Z \mathbf{1}\{X \in B\}]$'dir. Ölçülebilir bir $h \ge 0$ için $Z = h(X)$ ise $\mu_X^\mathbb{Q}$, $X$'in $\mathbb{P}$ altındaki $\mu_X$ dağılımına göre $h$ yoğunluğuna sahiptir.
:::

::: proof
1. $Y = \mathbf{1}_A$ için formül $\mathbb{Q}$'nun tanımıdır. Doğrusallıkla basit $Y \ge 0$ için, standart makinele her $Y \ge 0$ için genişler: $0 \le Y_k \uparrow Y$ olan basit $Y_k$ alın ve $Y_k Z \uparrow YZ$ olduğundan $\mathbb{Q}$ altında ve $\mathbb{P}$ altında monoton yakınsaklığı kullanın. İntegrallenebilir durum $Y^+$ ve $Y^-$ ile çıkar.

2. Hemen hemen kesin tanımlı olan $Y = \mathbf{1}_A / Z$ ile madde 1'den $\mathbb{E}_\mathbb{Q}[\mathbf{1}_A / Z] = \mathbb{E}[\mathbf{1}_A \mathbf{1}\{Z > 0\}] = \mathbb{P}(A)$ bulunur.

3. İlk formül, madde 1'in $Y = \mathbf{1}\{X \in B\}$ ile uygulanmasıdır. $Z = h(X)$ ise @thm:pexp-change-variables gereğince $\mathbb{E}[h(X) \mathbf{1}\{X \in B\}] = \int_B h \, d\mu_X$ olur.
:::

@ex:pexp-reweight-coin örneğinde yoğunluk, $h(k) = (2p)^k (2(1 - p))^{10 - k}$ olmak üzere $Z = h(H)$'dir. Madde 3 gereğince $H$'nin $\mathbb{Q}$ altındaki dağılımının ağırlıkları $h(k) \binom{10}{k} 2^{-10} = \binom{10}{k} p^k (1 - p)^{10 - k}$ olur. Bu, $p$ parametreli binom dağılımıdır. @fig:pexp-tilt içindeki resim yoğunluğu ve iki dağılımı gösterir.

::: figure fig:pexp-tilt {fig=p3-pexp-tilt width=1.0 panels=2}
On atış için hilesiz bir madenî paranın, $\mathbb{P}(\text{tura}) = 0.7$ olan bir paraya yeniden ağırlıklandırılması. (a) $Z$ yoğunluğu, tura sayısı $H$'ye göre logaritmik ölçekte: $H \le 6$ için kesikli $1$ düzeyinin altında, $H \ge 7$ için üstündedir. (b) $H$'nin $\mathbb{P}$ altındaki dağılımı ($p = \frac12$ ile binom) ve $\mathbb{Q}$ altındaki dağılımı ($p = 0.7$ ile binom). İkinci dağılımın her çubuğu, birinci dağılımın çubuğunun $Z$ ile çarpımıdır.
:::

## Üstel eğme

@ex:pexp-reweight-coin örneğindeki yoğunluk özel bir biçime sahiptir. $\theta = \log\frac{p}{1 - p}$ ile $Z = e^{\theta H} / \mathbb{E}[e^{\theta H}]$ olur, çünkü $\mathbb{E}[e^{\theta H}] = \big(\frac{1 + e^\theta}{2}\big)^{10}$'dur. Genel olarak $X$, bir $\theta$ civarında sonlu $M(\theta) = \mathbb{E}[e^{\theta X}]$ moment üreten fonksiyonuna sahip bir rastgele değişken olsun. $\mathbb{P}$'nin $X$ ile üstel eğmesi, yoğunluğu şu olan olasılık değişimidir:
$$ Z_\theta = \frac{e^{\theta X}}{M(\theta)} . $$ {#eq:pexp-tilt}
@prop:pexp-change-law önermesinin madde 1'i gereğince $X$'in eğilmiş olasılık altındaki ortalaması $\mathbb{E}[X e^{\theta X}] / M(\theta) = M'(\theta)/M(\theta)$'dir. İç noktanın civarında integral altında türev almaya baskın yakınsaklık izin verir. Böylece eğme, $X$'in ortalamasını seçilen bir değere taşır. Bölüm 8 bu fikri Cramér teoremini ispatlamak için kullanır: bir örneklem ortalamasının nadir bir değeri tipik değer olsun diye eğer ve bunun bedelini yoğunlukla öder.

::: pitfall pit:pexp-singular-sequences (Sonsuz dizi için yoğunluk yoktur)
$n$ atış için yoğunluk $Z_n = (2p)^{H_n} (2(1 - p))^{n - H_n}$'dir ve her $n$ için bir yoğunluktur. Sonsuz atış dizisi için yoğunluk yoktur. Güçlü yasa gereğince $\mathbb{P}$ altında hemen hemen kesin olarak $H_n/n \to \frac12$, $\mathbb{Q}$ altında ise hemen hemen kesin olarak $H_n/n \to p$ olur. Bu yüzden $\{H_n/n \to p\}$ olayının olasılığı $\mathbb{P}$ altında $0$, $\mathbb{Q}$ altında $1$'dir. İki dağılım karşılıklı tekildir. Ağırlıklar bunu bir simülasyonda gösterir: $\mathbb{E}[Z_n^2] = 1.16^n$ olur. Bu, $n = 10$ için $4.41$, $n = 100$ için yaklaşık $2.8 \times 10^6$'dır ve ağırlıklı ortalama uzun denemelerde işe yaramaz hâle gelir.
:::

::: check chk:pexp-change-measure
1. $\mathbb{P}$, $\{1, \ldots, 6\}$ üzerinde düzgün olsun ve $Z(k) = k/3.5$ olsun. $\mathbb{Q}(\{6\})$ ve $\mathbb{E}_\mathbb{Q}[X]$ değerlerini bulun; burada $X(k) = k$'dir.
2. $X$, $\mathbb{P}$ altında standart normal olsun ve $Z = e^{\theta X - \theta^2/2}$ olsun. $X$'in $\mathbb{Q}$ altındaki dağılımını bulun.
3. @def:pexp-change-measure tanımında neden $\mathbb{E}[Z] = 1$ olmalıdır?
:::
