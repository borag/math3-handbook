---
title: Kayan noktalı sayılar
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/01-nla-floating-point.md
source_hash: "d8b23d8d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir bilgisayar bir gerçek sayıyı sabit sayıda ikili basamakla saklar. N1, `float64` biçimini anlattı (@def:num-float): bir sayı, 53 ikili basamaklı bir $m$ tam sayısı için $\pm m \cdot 2^{E - 52}$ biçimindedir ve aralık içindeki bir $x$ gerçek sayısının saklanan değeri $\operatorname{fl}(x)$, bu biçimdeki en yakın sayıdır. Bu biçimden tek bir sayıya ihtiyacımız var.

::: definition def:nla-machine-epsilon (Makine epsilonu) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
Bir kayan noktalı biçimin **makine epsilonu** (machine epsilon) $\varepsilon_{\mathrm{mach}}$, 1'den bir sonraki daha büyük kayan noktalı sayıya olan uzaklıktır. Birim yuvarlama $u = \varepsilon_{\mathrm{mach}} / 2$ sayısıdır.
:::

`float64` biçiminde 1 ile 2 arasındaki ardışık sayılar arasındaki uzaklık $2^{-52}$'dir. Bu yüzden $\varepsilon_{\mathrm{mach}} = 2^{-52} \approx 2.2 \cdot 10^{-16}$ ve $u = 2^{-53}$ olur; bu, @prop:num-rounding önermesindeki sayıdır. Aralarında [@trefethenbau1997] de olmak üzere bazı kitaplar makine epsilonu adını $u$ için kullanır. @fig:nla-floating-line içindeki resim, üç ikili basamaklı bir oyuncak biçimi gösteriyor; orada boşluklar görülebilecek kadar büyüktür.

::: figure fig:nla-floating-line {fig=a2-nla-floating-line width=0.95}
Üç ikili basamaklı bir oyuncak biçimin pozitif sayıları: $e = -2, \dots, 2$ için $(1.d_1 d_2)_2 \cdot 2^e$. Her $[2^e, 2^{e + 1})$ aralığında dört sayı vardır ve boşluk bir aralıktan sonrakine geçerken iki katına çıkar. 1'den sonraki boşluk $\varepsilon_{\mathrm{mach}} = 2^{-2}$'dir. Boşluğun sayıya oranı $\varepsilon_{\mathrm{mach}} / 2$ ile $\varepsilon_{\mathrm{mach}}$ arasında kalır.
:::

IEEE standardı her işlemin sonucunu bir kez yuvarlar (@rem:num-ieee). Bu yüzden tam olarak saklanan $x$ ve $y$ gerçek sayıları ve $\circ = +, -, \times, /$ işlemlerinin her biri için, sonuç aralık içinde kaldığı sürece şu geçerlidir:
$$ \operatorname{fl}(x \circ y) = (x \circ y)(1 + \delta) , \qquad \lvert \delta \rvert \le u , $$ {#eq:nla-model}
Bu bölümün bütün çözümlemesi yalnızca @eq:nla-model modelini kullanır. Bir işlem zinciri bu tür çarpanları art arda çarpar; sıradaki lemma onları bir araya toplar.

::: lemma lem:nla-gamma (Yuvarlama çarpanlarının çarpımı)
$i = 1, \dots, n$ için $\lvert \delta_i \rvert \le u$ ve $nu < 1$ olsun. O zaman $\prod_{i = 1}^{n} (1 + \delta_i) = 1 + \theta$ olur ve $\theta$ şunu sağlar:
$$ \lvert \theta \rvert \le \gamma_n = \frac{nu}{1 - nu} . $$
:::

::: proof
Her çarpan pozitiftir, bu yüzden çarpım $(1 - u)^n$ ile $(1 + u)^n$ arasında kalır. $e^{-t} \ge 1 - t$ eşitsizliğinden $0 \le t < 1$ için $e^{t} \le 1/(1 - t)$ elde ederiz. Böylece $(1 + u)^n \le e^{nu} \le 1/(1 - nu) = 1 + \gamma_n$ olur. Öte yandan Bernoulli eşitsizliğiyle $(1 - u)^n \ge 1 - nu \ge 1 - \gamma_n$ olur. Böylece $\lvert \theta \rvert \le \gamma_n$ bulunur.
:::

::: lean lem:nla-gamma
:::

$n u \le 0.01$ için sınır $\gamma_n \le 1.01 \, nu$ olur. `float64` biçiminde bu, $n \approx 10^{14}$ değerine kadar geçerlidir; yani $\gamma_n$ yaklaşık olarak $n$ çarpı $u$'dur.

::: proposition prop:nla-dot (Bir iç çarpımın yuvarlama hatası) {lean="none: the rounding model is an assumption about the hardware; the proofs of backward stability are in C3"}
$x, y \in \mathbb{R}^n$ vektörlerinin elemanları kayan noktalı sayılar olsun ve $\hat{s}$, $s = \sum_i x_i y_i$ toplamının @eq:nla-model altında soldan sağa hesaplanan değeri olsun. O zaman şu geçerlidir:
$$ \hat{s} = \sum_{i = 1}^{n} x_i y_i (1 + \theta_i) , \quad \lvert \theta_i \rvert \le \gamma_n , \qquad \text{yani} \qquad \lvert \hat{s} - s \rvert \le \gamma_n \sum_{i = 1}^{n} \lvert x_i y_i \rvert . $$ {#eq:nla-dot}
:::

::: proof
$x_i y_i$ çarpımı bir kez yuvarlanır. Onu ilk içeren kısmi toplam, ondan sonraki her toplamada bir kez olmak üzere en çok $n - 1$ kez daha yuvarlanır. Böylece $x_i y_i$, $\hat{s}$ içine en çok $n$ tane $1 + \delta$ çarpanıyla çarpılmış olarak ulaşır ve @lem:nla-gamma gereğince $\lvert \theta_i \rvert \le \gamma_n$ olur. $\lvert \hat{s} - s \rvert$ üzerindeki sınır üçgen eşitsizliğinden çıkar.
:::

@eq:nla-dot eşitliğini iki biçimde okuyun. İleri sınır olarak okunduğunda, terimler birbirini götürmediğinde, yani $\sum \lvert x_i y_i \rvert$ toplamı $\lvert s \rvert$ değerinden çok büyük olmadığında $\hat{s}$ değerinin $s$ değerine yakın olduğunu söyler. Terimler birbirini götürürse $\hat{s}$ değerinin bağıl hatası büyük olabilir. İkinci okuma daha iyidir. $\hat{y}_i = y_i (1 + \theta_i)$ olsun. O zaman tam olarak $\hat{s} = x^{\mathsf T} \hat{y}$ olur: hesaplanan değer, $x$ ile, her elemanı $y$'nin elemanından bağıl olarak en çok $\gamma_n$ kadar farklı olan bir $\hat{y}$ vektörünün kesin iç çarpımıdır. Sıradaki kısım bu ikinci okumayı bir tanıma dönüştürür.

$Av$ ve $AB$ çarpımları iç çarpımlardan oluşur, bu yüzden aynı sınır her eleman için geçerlidir. Özellikle $\lvert \operatorname{fl}(Av) - Av \rvert \le \gamma_n \lvert A \rvert \lvert v \rvert$ olur. Burada $\lvert A \rvert$, elemanlarının mutlak değerlerinden oluşan matristir ve eşitsizlik eleman eleman geçerlidir.

::: check chk:nla-floating
1. `float32` biçimi 24 ikili basamak saklar. Bu biçimin $\varepsilon_{\mathrm{mach}}$ ve $u$ değerlerini bulun.
2. `float64` için $\gamma_3$ değerini iki basamakla bulun.
3. `float64` biçiminde $x = (1, 1)$ ve $y = (1, -1 + 2^{-52})$ alın. @eq:nla-dot eşitliği $\hat{s}$ değerinin bağıl hatası hakkında ne söyler?
:::
