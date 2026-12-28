---
title: Yakınsama ne kadar hızlı
source: content/P1-probability/11-central-limit-theorem/08-clt-berry-esseen.md
source_hash: "9ce258bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Merkezî limit teoremi bir limit ifadesidir: $n$'nin ne kadar büyük olması gerektiğini söylemez. Sabit bir $n$ hakkında bir ifade için hatanın bir sınırına ihtiyacımız var:
$$ D_n = \sup_{x \in \mathbb{R}} \big| \mathbb{P}(Z_n \le x) - \Phi(x) \big| . $$
Bu bölümdeki örnekler, $D_n$'nin $\frac{1}{\sqrt n}$ gibi azaldığını ve sabitin dağılımın çarpıklığına bağlı olduğunu düşündürür. 1941 ve 1942'de Andrew Berry ve Carl-Gustav Esseen bunu birbirlerinden bağımsız olarak ispatladı [@berry1941] [@esseen1942].

## Berry-Esseen sınırı

::: proposition prop:berry-esseen (Berry-Esseen sınırı) {lean="none: this library has only the uniform convergence to the normal law, not the bound on its rate"}
$X_1, X_2, \ldots$ bağımsız ve aynı dağılımlı olsun; ortalamaları $\mu$, varyansları $\sigma^2 > 0$ ve üçüncü mutlak merkezî momentleri $\rho = \mathbb{E}\big[|X_1 - \mu|^3\big]$ sonlu olsun. $Z_n = \frac{S_n - n\mu}{\sigma\sqrt n}$ olsun. O zaman her $n \ge 1$ için,
$$ \sup_{x \in \mathbb{R}} \big| \mathbb{P}(Z_n \le x) - \Phi(x) \big| \le \frac{C \rho}{\sigma^3 \sqrt n} \qquad \text{burada } C = 0.4748 . $$ {#eq:clt-berry-esseen}
:::

İspat, $Z_n$ ile $Z$'nin karakteristik fonksiyonlarını karşılaştırır ve Esseen'in bir eşitsizliği aralarındaki uzaklığı dağılım fonksiyonları için bir sınıra dönüştürür. İspat P3 cildindedir. Sabitin değerinin uzun bir tarihi vardır. Esseen sınırı $C = 7.59$ ile ispatladı ve birçok yazar sabiti küçülttü. $0.4748$ değeri 2011'de Irina Shevtsova'ya aittir [@shevtsova2011]. Esseen ayrıca $0.4097$'den küçük hiçbir sabitin bütün dağılımlar için geçerli olmadığını da ispatladı. $\frac{\rho}{\sigma^3}$ oranı birimlere bağlı değildir ve $|X_1 - \mu|^2$ ile $y \mapsto y^{3/2}$ dışbükey fonksiyonuna uygulanan Jensen eşitsizliği (@thm:jensen) gereğince en az 1'dir.

Sınır her $n$ için, başka koşul olmadan geçerlidir. $\frac{\rho}{\sigma^3}$ için bazı değerler:

| dağılım | $\frac{\rho}{\sigma^3}$ | $n = 100$ için sınır $\frac{0.4748 \rho}{\sigma^3 \sqrt n}$ |
|:---|---:|---:|
| hilesiz madenî para, Bernoulli $\frac12$ | 1 | 0.047 |
| hilesiz zar | 1.280 | 0.061 |
| üstel | 2.415 | 0.115 |
| Bernoulli $0.1$ | 2.733 | 0.130 |

$p$ parametreli bir Bernoulli dağılımı için $\frac{\rho}{\sigma^3} = \frac{p^2 + q^2}{\sqrt{pq}}$ olur ve bu değer $p \to 0$ iken sınırsız büyür. Bu, @pit:clt-small-p ile uyumludur: küçük bir $p$ büyük bir $n$ ister.

## Sınır keskin mi

@fig:clt-berry-esseen gerçek $D_n$ uzaklığını üç dağılım için sınırla karşılaştırır. Üç uzaklık da $\frac{1}{\sqrt n}$ gibi azalır, bu yüzden @eq:clt-berry-esseen eşitsizliğindeki $\frac12$ kuvveti doğrudur.

::: figure fig:clt-berry-esseen {fig=p1-berry-esseen width=1}
$p = 0.1$ olan Bernoulli dağılımı, hilesiz madenî para ve üstel dağılım için $D_n = \sup_x |\mathbb{P}(Z_n \le x) - \Phi(x)|$ uzaklığının $n$'ye göre logaritmik ölçeklerde grafiği. Kesikli çizgiler $\frac{0.4748 \rho}{\sigma^3\sqrt n}$ Berry-Esseen sınırlarıdır. Bütün çizgilerin eğimi $-\frac12$'dir. $n = 1000$ için $\sqrt n \, D_n$ değerleri $0.841$, $0.399$ ve $0.133$'tür; sınırlar $1.298$, $0.475$ ve $1.146$ verir.
:::

Hilesiz madenî para için sınıra neredeyse ulaşılır. En büyük hata, ortalamadaki sıçramadadır: çift bir $n$ için $D_n$, $\mathbb{P}(S_n = \frac n2)$'nin yaklaşık yarısıdır ve bu değer @thm:de-moivre-laplace teoreminin yerel biçimine göre $\frac12\sqrt{\frac{2}{\pi n}} = \frac{0.399}{\sqrt n}$ eder. Sınır $\frac{0.4748}{\sqrt n}$'dir. Yani bir kafes üzerindeki dağılımlar için sıçramalar tek başına $\frac{1}{\sqrt n}$ mertebesinde bir hatayı zorunlu kılar ve daha iyi bir sınır mümkün değildir.

Üstel dağılım için gerçek hata sınırdan çok daha küçüktür. Bu dağılımın bir yoğunluğu vardır, bu yüzden sıçrama yoktur ve hata çarpıklıktan gelir. Daha ince bir analiz olan Edgeworth açılımı şunu verir:
$$ \mathbb{P}(Z_n \le x) = \Phi(x) - \frac{\gamma}{6\sqrt n}(x^2 - 1)\varphi(x) + o\Big(\frac{1}{\sqrt n}\Big) $$
Bu, yoğunluğu olan bir dağılım ve @sec:clt-statement kısmındaki çarpıklık olan $\gamma = \mathbb{E}[Y^3]$ için geçerlidir. $|x^2 - 1|\varphi(x)$'in en büyük değeri $x = 0$'da $\varphi(0) = 0.399$'dur. Üstel dağılım için $\gamma = 2$ olduğundan $\sqrt n \, D_n \to \frac{2 \cdot 0.399}{6} = 0.133$ olur, bu da resimdeki değerdir.

## Uzaklığı simülasyonla ölçmek

$S_n$'nin dağılımının bir formülü olmadığında $D_n$'yi simülasyonla kestirebiliriz. $Z_n$'nin $m$ bağımsız kopyasını çekin ve bu kopyaların ampirik dağılım fonksiyonunu $\Phi$ ile karşılaştırın. `examples/P1/galton` içindeki `StandardizedSums` Go fonksiyonu kopyaları çeker:

```go file=examples/P1/galton/galton.go region=standardize
z := make([]float64, reps)
scale := sigma * math.Sqrt(float64(n))
for j := range z {
    s := 0.0
    for i := 0; i < n; i++ {
        s += draw(rng)
    }
    z[j] = (s - float64(n)*mu) / scale
}
return z
```

`SupDistance` fonksiyonu, bir örneklemin ampirik dağılım fonksiyonu ile verilen bir $F$ arasındaki en büyük uzaklığı hesaplar. Ampirik fonksiyon, sıralanmış her $x_{(i)}$ değerinde $\frac{i - 1}{m}$'den $\frac im$'ye sıçrar ve $F$ sürekli ve artandır. Bu yüzden en büyük uzaklık bu sıçramalardan birinde, bir yanda ya da öbür yanda olur:

```go file=examples/P1/galton/galton.go region=sup
xs := slices.Clone(samples)
slices.Sort(xs)
m := float64(len(xs))
d := 0.0
for i, x := range xs {
    // The empirical function jumps at x from i/m (or less, at ties) to (i+1)/m.
    d = max(d, float64(i+1)/m-F(x), F(x)-float64(i)/m)
}
return d
```

$m = 100000$ kopya ile paketin testi aşağıdaki uzaklıkları buldu. Simülasyon $\frac{1}{\sqrt m} \approx 0.003$ mertebesinde bir gürültü ekler, bu yüzden küçük değerlerde yalnızca ilk iki basamak anlamlıdır.

| $n$ | zar: uzaklık | zar: sınır | üstel: uzaklık | üstel: sınır |
|---:|---:|---:|---:|---:|
| 1 | 0.1450 | 0.6077 | 0.1587 | 1.1464 |
| 5 | 0.0526 | 0.2718 | 0.0586 | 0.5127 |
| 20 | 0.0277 | 0.1359 | 0.0307 | 0.2563 |
| 100 | 0.0129 | 0.0608 | 0.0144 | 0.1146 |

Her uzaklık kendi sınırının altındadır, 4 ile 9 arasında bir çarpanla. $n = 5$'ten $n = 100$'e $n$, 20 katına çıkar ve uzaklıkların küçülme çarpanı $4.1$ olur, bu da $\sqrt{20} = 4.5$'e yakındır.

::: pitfall pit:clt-rule-of-thirty (Otuz kuralı)
Yaygın bir kural, normal yaklaşımın $n \ge 30$ için iyi olduğunu söyler. Dağılımın merkezi için bu çoğu zaman doğrudur. Çarpık dağılımlarda kuyruklar için yanlıştır. 30 üstel değişkenin ortalaması için normal yaklaşım $\mathbb{P}(Z_{30} > 2.326) \approx 0.0100$ verir. Gerçek değer $0.0170$'tir ve alt kuyruk $\mathbb{P}(Z_{30} < -2.326)$ $0.0034$'tür. Bu büyüklükteki hatalar $\%1$ düzeyindeki bir testte önemlidir. $n = 30$ için Berry-Esseen sınırı $0.21$'dir ve $0.01$ büyüklüğündeki olasılıklar hakkında hiçbir şey söylemez. Sınır mutlak hatayı denetler ve küçük bir olasılığın göreli hatası büyük olabilir.
:::

::: check chk:clt-berry-esseen
1. $[0, 1]$ üzerindeki düzgün dağılım için $\frac{\rho}{\sigma^3}$ değerini hesaplayın.
2. Hilesiz madenî para için Berry-Esseen sınırının $0.01$'in altında olması için $n$ ne kadar büyük olmalıdır?
3. Tam sayılar üzerindeki bir dağılım için $D_n$ uzaklığı, $Z_n$'nin dağılım fonksiyonunun en büyük sıçramasının yaklaşık yarısından neden küçük olamaz?
:::
