---
title: "Karmaşık sayılar olmadan bir ispat"
source: content/T3-analytic-number-theory/03-prime-number-theorem/07-anpt-selberg.md
source_hash: "6d41c779"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\psi(x) \sim x$ ifadesinin içinde karmaşık sayı yoktur. Elli yıl boyunca her ispat zeta fonksiyonunu $\sigma = 1$ doğrusunun yakınında kullandı. 1949'da Selberg ve Erdős, onu kullanmayan ispatlar yayımladı [@selberg1949; @erdos1949]. Bunlar, asallar ve iki asalın çarpımları için ortak bir formülden başlar.

## Sakin bir toplam

Her $p$ asalına $\log^2 p$ ağırlığını, iki asalın her $pq$ çarpımına da çarpanların her sırası için $\log p \log q$ ağırlığını verin. Demek ki $6 = 2 \cdot 3 = 3 \cdot 2$'nin ağırlığı $2 \log 2 \log 3$, $4 = 2 \cdot 2$'nin ağırlığı $\log^2 2$'dir. Bir program şunları bulur.

| $x$ | $\sum_{p \le x} \log^2 p$ | $\sum_{pq \le x} \log p \log q$ | toplam | $2x \log x$ | $\frac1x \cdot$ fark |
| --- | --- | --- | --- | --- | --- |
| $10^2$ | 309.1 | 177.3 | 486.4 | 921.0 | $-4.3466$ |
| $10^4$ | 81 399.4 | 56 378.0 | 137 777.4 | 184 206.8 | $-4.6429$ |
| $10^6$ | 12 796 869.5 | 10 168 349.2 | 22 965 218.7 | 27 631 021.1 | $-4.6658$ |

Son sütun sınırlı kalır. Demek ki toplam, $x$ büyüklüğünde bir hatayla $2x \log x$'tir. @fig:anpt-selberg, iki parçanın nasıl toplandığını gösteriyor.

::: figure fig:anpt-selberg {fig=t3-anpt-selberg width=1}
Solda: $n \le 60$ için, her asaldaki $\log^2 p$ ağırlığı (düz çubuklar) ve iki asalın her çarpımındaki ağırlık (noktalı uçlu kesikli çubuklar). Sağda: $x$'e kadar olan ağırlıkların toplamının $x$'e oranı. Kalın eğri bütün ağırlıkların toplamıdır, ince olan asallara, noktalı olan da çarpımlara aittir. Kesikli çizgi $2 \log x$'tir.
:::

::: theorem thm:anpt-selberg (Selberg simetri formülü)
$x \ge 2$ için
$$ \sum_{p \le x} \log^2 p + \sum_{pq \le x} \log p \log q = 2x \log x + O(x) . $$ {#eq:anpt-selberg}
İkinci toplam, $pq \le x$ olan bütün sıralı $(p, q)$ asal ikililerini dolaşır. $p = q$ olan bir ikili bir kez sayılır.
:::

Bu formül **Selberg simetri formülü**dür (Selberg's symmetry formula). İspat, bölenler üzerinden toplamı $\log^2$ olan bir fonksiyona bakar:
$$ \Lambda_2(n) = \Lambda(n) \log n + \sum_{ab = n} \Lambda(a) \Lambda(b) , \qquad \sum_{d \mid n} \Lambda_2(d) = \log^2 n . $$ {#eq:anpt-lambda-two}
İkinci formülü görmek için $\log n = \sum_{d \mid n} \Lambda(d)$'yi $\log n = \log d + \log \frac nd$ ile çarpın. $\log d$'li parça $\sum_{d \mid n} \Lambda(d) \log d$'dir. Öteki parçada $\log \frac nd = \sum_{e \mid n/d} \Lambda(e)$'dir, dolayısıyla bu parça, $de \mid n$ olan bütün $d, e$'ler üzerinden $\Lambda(d) \Lambda(e)$'nin toplamıdır.

Demek ki Möbius ters çevirmesi gereğince $\Lambda_2 = \mu * \log^2$'dir. $\mu(d)$ üzerinden bir toplamı denetlemek zordur. Ama $\log^2$'den, neredeyse aynı toplamları olan bir $h$ fonksiyonu çıkarırsak, geri kalanı o kadar küçüktür ki $\lvert \mu(d) \rvert \le 1$ aşikâr sınırı yeter. $h$'yi, $\mu * h$ basit bir fonksiyon olacak biçimde seçeriz.

::: proof
*Adım 1. Toplamları aynı olan iki fonksiyon.* $y \ge 1$ için $\sum_{n \le y} \log^2 n$'yi bir integralle karşılaştırırız. $\log^2$ fonksiyonu artandır, dolayısıyla
$$ \sum_{n \le y} \log^2 n = y \log^2 y - 2y \log y + 2y + O(\log^2 2y) . $$ {#eq:anpt-log-squares}
Şimdi $h(n) = \tau(n) \log n - 2\gamma\, \tau(n) + 4\gamma^2$ olsun. @thm:ands-divisor gereğince $D(t) = \sum_{n \le t} \tau(n) = t \log t + (2\gamma - 1)\, t + O(\sqrt t)$ olur. Kısmi toplama şunu verir:
$$ \sum_{n \le y} \tau(n) \log n = D(y) \log y - \int_1^y \frac{D(t)}{t}\, dt = y \log^2 y + (2\gamma - 2)\, y \log y + (2 - 2\gamma)\, y + O(\sqrt y \log 2y) . $$
Burada $\int_1^y (\log t + 2\gamma - 1)\, dt = y \log y + (2\gamma - 2)\, y + O(1)$'dir. $2\gamma D(y)$'yi çıkarır ve $4\gamma^2 y$'yi ekleriz. $y \log y$'nin katsayısı $2\gamma - 2 - 2\gamma = -2$ olur. $y$'nin katsayısı $2 - 2\gamma - 2\gamma(2\gamma - 1) + 4\gamma^2 = 2$ olur. Demek ki $h$'nin toplamının ana terimleri @eq:anpt-log-squares eşitliğindekilerle aynıdır ve
$$ \Delta(y) = \sum_{n \le y} \big( \log^2 n - h(n) \big) = O(\sqrt y \log 2y) = O(y^{3/4}) \qquad (y \ge 1) . $$ {#eq:anpt-delta}

*Adım 2. Möbius ters çevirmesi.* $\tau(n) \log n = 2 \sum_{d \mid n} \log d$'dir, çünkü $d$ ve $\frac nd$ bölenleri ikililer oluşturur. Demek ki $k(n) = 2 \log n - 2\gamma + 4\gamma^2 \varepsilon(n)$ ile $h = \mathbf{1} * k$'dir. O zaman $\Lambda_2 - k = \mu * (\log^2 - h)$ olur ve
$$ \Big\lvert \sum_{n \le x} (\Lambda_2(n) - k(n)) \Big\rvert = \Big\lvert \sum_{d \le x} \mu(d)\, \Delta\Big( \frac xd \Big) \Big\rvert \le C \sum_{d \le x} \Big( \frac xd \Big)^{3/4} \le 4C x , $$
çünkü $\sum_{d \le x} d^{-3/4} \le \int_0^x t^{-3/4}\, dt = 4 x^{1/4}$'tür. @eq:ands-log-factorial gereğince $x \ge 2$ için $\sum_{n \le x} k(n) = 2x \log x + O(x)$'tir. Demek ki
$$ \sum_{n \le x} \Lambda(n) \log n + \sum_{ab \le x} \Lambda(a) \Lambda(b) = 2x \log x + O(x) . $$ {#eq:anpt-selberg-lambda}

*Adım 3. Asal kuvvetlerini çıkarın.* Birinci toplamda, $j \ge 2$ olan $n = p^j$ terimleri @eq:anpt-psi-theta gereğince en çok $(\psi(x) - \theta(x)) \log x \le 8 \sqrt x \log x = O(x)$ ekler. İkinci toplamda, $a$'nın ya da $b$'nin $j \ge 2$ olan bir $p^j$ kuvveti olduğu ikilileri çıkarırız. $y \ge 1$ için $\psi(y) \le 4y$ ile bunlar en çok şunu ekler:
$$ 2 \sum_p \sum_{j \ge 2} \log p\; \psi\Big( \frac{x}{p^j} \Big) \le 8x \sum_p \sum_{j \ge 2} \frac{\log p}{p^j} = 8x \sum_p \frac{\log p}{p(p - 1)} = O(x) . $$
Geriye @eq:anpt-selberg kalır.
:::

$p = q$ olan ikililer yalnızca $O(\sqrt x \log x)$ ekler. Ama $p \ne q$ olan bir ikili iki kez sayılmalıdır, yoksa ana terim değişir.

::: remark rem:anpt-selberg-series
Bu formül neden kolay da $\psi(x) \sim x$ zordur? $\Lambda_2$'nin Dirichlet serisi $\frac{\zeta''(s)}{\zeta(s)}$'dir. $s = 1$'de çift katlı bir kutbu vardır ve bu, $2x \log x$'i verir. $\zeta(s)$'nin $\sigma = 1$ doğrusu üzerindeki basit bir sıfırı yalnızca basit bir kutup, dolayısıyla $x$ büyüklüğünde bir terim verirdi. Formülün hatasında böyle bir terim için yer vardır; bu yüzden ispatının, hiç sıfır olmadığını bilmesi gerekmez.
:::

## İspat nasıl biter

Asalların kendileri için formül şu biçimi alır. Kısmi toplama gereğince $\sum_{p \le x} \log^2 p = \theta(x) \log x - \int_2^x \frac{\theta(t)}{t}\, dt = \theta(x) \log x + O(x)$'tir. Demek ki
$$ \theta(x) \log x + \sum_{p \le x} \log p\; \theta\Big( \frac xp \Big) = 2x \log x + O(x) . $$ {#eq:anpt-selberg-theta}
$\theta(x)$ fazla büyükse $\theta(\frac xp)$ değerleri ortalama olarak fazla küçük olmalıdır, ve tersine. Simetri budur.

$\alpha$ ve $\beta$, $\frac{\theta(x)}{x}$'in alt ve üst limiti olsun. $x \log x$'e bölün ve $\sum_{p \le x} \frac{\log p}{p} = \log x + O(1)$'i kullanın (@thm:ands-mertens). $\frac{\theta(x)}{x} \to \beta$ olan bir $x \to \infty$ dizisi $\beta + \alpha \le 2$, $\frac{\theta(x)}{x} \to \alpha$ olan bir dizi de $\alpha + \beta \ge 2$ verir. Demek ki $\alpha + \beta = 2$'dir.

Limit varsa 1'dir. $\alpha = \beta$ olduğunu göstermek zor adımdır ve simetriden daha fazlasını gerektirir. Selberg, makalesinin girişinde bunun nasıl bulunduğunu anlatır. Erdős formülle, her $\delta > 0$ ve yeterince büyük $x$ için $x$ ile $x + \delta x$ arasında $K(\delta) \frac{x}{\log x}$'ten çok asal olduğunu ispatladı. Selberg bu sonuçla $\alpha = \beta$'yı çıkardı. Demek ki ilk ispat ikisinin de çalışmasını kullandı. Makale sonra, Erdős'ün sonucunu kullanmayan ikinci bir yol verir.

İkinci yol $R(x) = \theta(x) - x$ ile çalışır. Formül, $\frac{\lvert R(x) \rvert}{x}$'i, küçük bir hata dışında, $\big\lvert \frac nx R(\frac xn) \big\rvert$ değerlerinin $\frac{1}{n \log x}$ ağırlıklı bir ortalamasıyla sınırlar. $\frac{R(x)}{x}$ fonksiyonu yavaş değişir ve $\frac{dx}{x}$ ile integralleri sınırlıdır. Demek ki tek bir işaretle 0'dan uzak kalamaz ve ortalama, en büyük değerden küçüktür. $\limsup \frac{\lvert R(x) \rvert}{x}$ pozitif olsaydı kendisinden küçük olurdu. @exr:anpt-elementary alıştırmasında bunu, $\theta$ yerine $\psi$ için, eksiksiz yaparsınız.

::: check chk:anpt-selberg
1. $n = 1, 2, 4, 6, 30$ için $\Lambda_2(n)$'yi hesaplayın ve @eq:anpt-lambda-two eşitliğini $n = 6$ için kontrol edin.
2. Hangi $n$'ler için $\Lambda_2(n) \ne 0$'dır?
3. $\log^2$ fonksiyonu ile ispattaki $h$ fonksiyonunun toplamları neredeyse aynıdır. $h(1)$ ve $h(2)$'yi $\log^2 1$ ve $\log^2 2$ ile karşılaştırın. Fonksiyonlar her $n$'de birbirine yakın mıdır?
:::
