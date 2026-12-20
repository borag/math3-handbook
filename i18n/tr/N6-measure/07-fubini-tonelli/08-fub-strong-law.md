---
title: "Bağlantı: büyük sayılar kuvvetli yasası"
source: content/N6-measure/07-fubini-tonelli/08-fub-strong-law.md
source_hash: "1fec3a9e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1, büyük sayılar kuvvetli yasasını (@thm:strong-law) ifade etti ve onu yalnızca sınırlı dördüncü moment altında ispatladı. Artık tam ispat için gereken araçlar elimizde. @fig:fub-strong-law içindeki resim, yasanın @thm:fub-binary-digits teoremindeki basamaklar için ne söylediğini gösteriyor: hemen her $x$ için, ilk $n$ basamak içindeki birlerin payı $\frac12$'ye yakınsar.

::: figure fig:fub-strong-law {fig=n6-fub-strong-law width=0.95}
Üç rastgele $x$ sayısının ikili basamaklarının $(d_1 + \cdots + d_n)/n$ birikimli ortalamaları; $n$, logaritmik ölçekte $1$ ile $4000$ arasındadır. Ortalamalar $\frac12$ değerine yerleşir. Kesikli eğriler $\frac12 \pm \frac{1}{\sqrt n}$ eğrileridir, yani ortalamanın iki standart sapması kadar uzağıdır.
:::

## Etemadi'nin ispatı {#sec:fub-strong-law-proof link=P1}

### Teorem

Etemadi, yalnızca ikişerli bağımsızlık isteyen bir ispat buldu [@etemadi1981]. İspat; kesmeyi, seyrek bir dizi boyunca Chebyshev eşitsizliğini, Borel ve Cantelli lemmasını ve monoton toplamlarla ilgili bir hileyi kullanır.

::: theorem thm:fub-strong-law (Büyük sayılar kuvvetli yasası)
$X_1, X_2, \dots$, ortak bir dağılımı olan ve $\mathbb{E}[|X_1|] < \infty$ koşulunu sağlayan ikişerli bağımsız rastgele değişkenler olsun ve $\mu = \mathbb{E}[X_1]$ olsun. O zaman hemen hemen kesin olarak $\frac1n (X_1 + \cdots + X_n) \to \mu$ olur.
:::

Bağımsız değişkenler ikişerli bağımsızdır, bu yüzden @thm:strong-law da böylece ispatlanmış olur.

### İspat

::: proof
Adım 0: $X_i \ge 0$ varsayabiliriz. $X_i^+$ değişkenleri yine ortak bir dağılımı olan ikişerli bağımsız değişkenlerdir, $X_i^-$ değişkenleri de öyledir. Teorem ikisi için de geçerliyse $X_i = X_i^+ - X_i^-$ için de geçerlidir.

Adım 1: kesme. $Y_i = X_i \mathbf{1}_{\{X_i \le i\}}$ ve $T_n = Y_1 + \cdots + Y_n$ olsun. $t \in (i - 1, i]$ için $\mathbb{P}(X_1 > i) \le \mathbb{P}(X_1 > t)$ olur, bu yüzden @prop:fub-tail-formula gereğince
$$ \sum_{i \ge 1} \mathbb{P}(X_i \ne Y_i) = \sum_{i \ge 1} \mathbb{P}(X_1 > i) \le \int_0^\infty \mathbb{P}(X_1 > t) \, dt = \mathbb{E}[X_1] < \infty . $$
@prop:mct-borel-cantelli gereğince, hemen hemen kesin olarak yeterince büyük her $i$ için $X_i = Y_i$ olur. Bu yüzden $T_n / n \to \mu$ olduğunu hemen hemen kesin olarak göstermek yeter.

Adım 2: ortalamalar. $\mathbb{E}[Y_i] = \mathbb{E}[X_1 \mathbf{1}_{\{X_1 \le i\}}]$, @thm:mct-monotone gereğince artarak $\mu$'ye yakınsar. Bu yüzden $\mathbb{E}[T_n] / n$ ortalamaları da $\mu$'ye yakınsar.

Adım 3: seyrek bir dizi. $\alpha > 1$ sabitleyin ve $k_n = \lfloor \alpha^n \rfloor$ olsun. $Y_i$ değişkenleri ikişerli bağımsızdır, bu yüzden kovaryansları sıfırdır (@thm:expectation-product-independent) ve @thm:variance-of-sum gereğince $\operatorname{Var}(T_k) = \sum_{i \le k} \operatorname{Var}(Y_i) \le \sum_{i \le k} \mathbb{E}[Y_i^2]$ olur. $\varepsilon > 0$ olsun. Chebyshev eşitsizliği (@thm:chebyshev-inequality) ile ve toplamların sırasını, Tonelli teoreminin $\ge 0$ terimler için izin verdiği gibi değiştirerek şunu buluruz:
$$ \sum_{n \ge 1} \mathbb{P}\big(|T_{k_n} - \mathbb{E}[T_{k_n}]| > \varepsilon k_n\big) \le \frac{1}{\varepsilon^2} \sum_{n \ge 1} \frac{1}{k_n^2} \sum_{i \le k_n} \mathbb{E}[Y_i^2] = \frac{1}{\varepsilon^2} \sum_{i \ge 1} \mathbb{E}[Y_i^2] \sum_{n : k_n \ge i} \frac{1}{k_n^2} . $$
$\alpha^n \ge k_n \ge \frac{\alpha^n}{2}$ olduğundan iç toplam en çok $\sum_{n : \alpha^n \ge i} 4 \alpha^{-2n} \le \frac{c}{i^2}$ kadardır, burada $c = \frac{4}{1 - \alpha^{-2}}$. Sonra, toplam ve beklenen değer için Tonelli teoremi şunu verir:
$$ \sum_{i \ge 1} \frac{\mathbb{E}[Y_i^2]}{i^2} = \mathbb{E}\Big[ X_1^2 \sum_{i \ge \max(X_1, 1)} \frac{1}{i^2} \Big] \le \mathbb{E}\Big[ X_1^2 \cdot \frac{2}{\max(X_1, 1)} \Big] \le 2 \, \mathbb{E}[X_1] < \infty , $$
burada $j$, $\max(X_1, 1)$'den küçük olmayan en küçük tam sayı olmak üzere $\sum_{i \ge j} \frac{1}{i^2} \le \frac{2}{j}$ eşitsizliğini kullandık. Böylece olasılıklar serisi yakınsar ve @prop:mct-borel-cantelli gereğince, hemen hemen kesin olarak yeterince büyük her $n$ için $|T_{k_n} - \mathbb{E}[T_{k_n}]| \le \varepsilon k_n$ olur. $r = 1, 2, \dots$ için $\varepsilon = \frac1r$ alın: sıfır ölçülü kümelerin sayılabilir birleşiminin ölçüsü de sıfırdır. Adım 2 ile birlikte, hemen hemen kesin olarak $T_{k_n} / k_n \to \mu$ olur.

Adım 4: dizinin terimleri arasında. $Y_i \ge 0$ olduğundan $T_m$, $m$ ile birlikte artar. $k_n \le m \le k_{n+1}$ için
$$ \frac{T_{k_n}}{k_{n+1}} \le \frac{T_m}{m} \le \frac{T_{k_{n+1}}}{k_n} . $$
$n \to \infty$ iken $\frac{k_{n+1}}{k_n} \to \alpha$ olur, bu yüzden hemen hemen kesin olarak $\frac{\mu}{\alpha} \le \liminf_m \frac{T_m}{m} \le \limsup_m \frac{T_m}{m} \le \alpha \mu$ sağlanır. $r = 1, 2, \dots$ için $\alpha = 1 + \frac1r$ alın. O zaman hemen hemen kesin olarak $T_m / m \to \mu$ olur.
:::

### Normal sayılar

$x \in [0, 1)$ sayısının basamakları için teorem, hemen her $x$ için $\frac1n (d_1(x) + \cdots + d_n(x)) \to \frac12$ olduğunu söyler. Borel bunu 1909'da ispatladı [@borel1909]. Go testleri bunu $2^{20}$ rastgele basamaktan oluşan bir akış için kontrol eder; bu akışın ortalaması $\frac12$'den en çok $0.005$ uzaktadır. Aynı argüman basamak blokları için ve her taban için uygulandığında, hemen her sayının normal olduğunu gösterir: $b$ tabanında $j$ basamaklık her blok $b^{-j}$ sıklığıyla görünür (@exr:fub-normal).

::: check chk:fub-strong-law
1. Adım 1'de $\mathbb{P}(X_i > i)$ ifadesini neden $\mathbb{P}(X_1 > i)$ ile değiştirebiliriz?
2. $\alpha = 1.5$ için $k_1, \dots, k_5$ değerlerini bulun. $k_n$ dizisine neden seyrek denir?
3. İspat, Adım 0'dan sonra $X_i \ge 0$ olduğunu nerede kullanır?
:::
