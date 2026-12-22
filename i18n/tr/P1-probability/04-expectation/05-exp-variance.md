---
title: Varyans, standart sapma ve momentler
source: content/P1-probability/04-expectation/05-exp-variance.md
source_hash: "d7ca5039"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Oynaması hiçbir şeye mal olmayan iki oyun düşünün. Birincisinde hilesiz bir madenî para, 1 avro mu kazanacağınızı yoksa 1 avro mu kaybedeceğinizi belirler. İkincisinde para, 1000 avro mu kazanacağınızı yoksa 1000 avro mu kaybedeceğinizi belirler. İki oyunda da ortalama kazanç 0'dır ama az kişi bu iki oyunu eşit çekici bulur. Ortalama, değerlerin nerede dengelendiğini söyler. Değerlerin bu noktanın çevresinde ne kadar yayıldığı hakkında bir şey söylemez. Bu kısım yayılmayı ölçer.

## Tanım

İlk akla gelen fikir, ortalama $\mu$'dan olan ortalama uzaklık $\mathbb{E}[|X - \mu|]$'dur. Mutlak değerle hesap yapmak zordur. Kare daha kolaydır ve @prop:variance-formula önermesindeki formüle, Chebyshev eşitsizliğine ve sonraki bölümlerde merkezî limit teoremine götürür.

::: definition def:variance (Varyans ve standart sapma)
$X$, $\mathbb{E}[X^2] < \infty$ olan bir rastgele değişken olsun ve $\mu = \mathbb{E}[X]$ olsun. $X$'in **varyans**ı (variance) şudur:
$$ \operatorname{Var}(X) = \mathbb{E}\big[(X - \mu)^2\big] , $$
$X$'in **standart sapma**sı (standard deviation) ise $\sigma = \sqrt{\operatorname{Var}(X)}$ sayısıdır. Değişkenin adını belirtmemiz gerektiğinde $\sigma_X$ yazarız.
:::

::: lean def:variance
:::

Tanım $\mu$'ya ihtiyaç duyar, bu yüzden $X$ integrallenebilir olmalıdır. Bu, her $x$ için $|x| \le \frac12 (1 + x^2)$ olduğundan $\mathbb{E}[X^2] < \infty$ koşulundan çıkar. O zaman $(X - \mu)^2 = X^2 - 2\mu X + \mu^2$, doğrusallık nedeniyle integrallenebilirdir. Varyans bir karenin ortalaması olduğu için en az 0'dır. Birimi, $X$'in biriminin karesidir: metre cinsinden bir uzunluk için varyans metrekare cinsindendir. Standart sapma, $X$ ile aynı birimdedir ve $X - \mu$ sapmasının tipik büyüklüğüdür.

::: proposition prop:variance-formula (Varyans için kurallar)
$\mathbb{E}[X^2] < \infty$ olsun ve $a, b \in \mathbb{R}$ olsun. O zaman şu eşitlikler geçerlidir:
$$ \operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2 \qquad \text{ve} \qquad \operatorname{Var}(aX + b) = a^2 \operatorname{Var}(X) . $$
Özel olarak $\mathbb{E}[X]^2 \le \mathbb{E}[X^2]$ olur ve $aX + b$'nin standart sapması $|a| \, \sigma_X$'tir.
:::

::: proof
$\mu = \mathbb{E}[X]$ olsun. Doğrusallıktan (@thm:linearity-expectation) şu bulunur:
$$ \mathbb{E}\big[(X - \mu)^2\big] = \mathbb{E}[X^2] - 2\mu \, \mathbb{E}[X] + \mu^2 = \mathbb{E}[X^2] - \mu^2 . $$
$aX + b$ değişkeninin ortalaması $a\mu + b$'dir, bu yüzden $(aX + b) - (a\mu + b) = a(X - \mu)$ olur ve $\operatorname{Var}(aX + b) = \mathbb{E}[a^2 (X - \mu)^2] = a^2 \operatorname{Var}(X)$ bulunur. Eşitsizlik, varyans en az 0 olduğu için geçerlidir.
:::

::: lean prop:variance-formula
:::

$b$ kadar bir kaydırma bütün değerleri taşır ve yayılmayı değiştirmez. $a$ ile bir ölçekleme bütün uzaklıkları $|a|$ ile çarpar. Bu yüzden $\sigma_X > 0$ ise standartlaştırılmış $Z = (X - \mu)/\sigma_X$ değişkeninin ortalaması 0, varyansı 1'dir. $Z$'nin bir değeri, $X$'in ortalamasından kaç standart sapma uzakta olduğunu söyler.

## Örnekler

::: example ex:exp-variance-examples (Varyanslar)
1. $\mathbb{P}(A) = p$ olan bir gösterge $\mathbf{1}_A$: $\mathbf{1}_A^2 = \mathbf{1}_A$, bu yüzden $\operatorname{Var}(\mathbf{1}_A) = p - p^2 = p(1 - p)$. Hilesiz bir madenî para $\frac14$ verir, bu en büyük değerdir.
2. Hilesiz bir zar: $\mathbb{E}[X^2] = \frac{91}{6}$ ve $\mathbb{E}[X] = \frac72$, bu yüzden $\operatorname{Var}(X) = \frac{91}{6} - \frac{49}{4} = \frac{35}{12}$ ve $\sigma \approx 1.71$.
3. $[a, b]$ üzerinde düzgün: önce $[0, 1]$ için $\operatorname{Var}(U) = \frac13 - \frac14 = \frac{1}{12}$. Sonra $X = a + (b - a) U$, $[a, b]$ üzerinde düzgündür ve $\operatorname{Var}(X) = \frac{(b - a)^2}{12}$.
4. $\lambda$ hızıyla üstel: iki kez kısmi integrasyonla $\mathbb{E}[X^2] = \int_0^\infty x^2 \lambda e^{-\lambda x} \, dx = \frac{2}{\lambda^2}$ bulunur, bu yüzden $\operatorname{Var}(X) = \frac{2}{\lambda^2} - \frac{1}{\lambda^2} = \frac{1}{\lambda^2}$. Standart sapma, ortalama $\frac{1}{\lambda}$'ya eşittir.
5. Başlangıçtaki iki oyunun varyansları 1 ve $10^6$, standart sapmaları 1 ve 1000 avrodur.
:::

@fig:exp-variance-spread, ortalaması 0 ve standart sapmaları $\frac12$, 1 ve 2 olan üç yoğunluğu gösteriyor. Küçük bir standart sapma kütleyi ortalamaya yakın tutar. Büyük bir standart sapma onu yayar.

::: figure fig:exp-variance-spread {fig=p1-variance-spread width=1}
Ortalaması 0 olan üç yoğunluk. (a) Standart sapmaları $\frac12$, 1 ve 2 olan normal yoğunluklar; işaretler her biri için $\pm \sigma$ değerini gösterir. (b) Aynı $\sigma$ değerleri için $[-\sqrt3 \, \sigma, \sqrt3 \, \sigma]$ üzerinde düzgün yoğunluklar: standart sapması $\sigma$ olan bir düzgün dağılımın genişliği $2\sqrt3 \, \sigma$'dır.
:::

Örnek olmayan bir durum: bir değişkenin ortalaması olup varyansı olmayabilir. $X$'in yoğunluğu $[1, \infty)$ üzerinde $2x^{-3}$ olsun. O zaman $\mathbb{E}[X] = \int_1^\infty 2x^{-2} \, dx = 2$ olur ama $\mathbb{E}[X^2] = \int_1^\infty 2x^{-1} \, dx = \infty$ olur. Yani $X$ integrallenebilirdir ve $\operatorname{Var}(X)$ tanımlı değildir. Bu durumda $\operatorname{Var}(X) = \infty$ yazarız.

## Momentler

Ortalama $X$'i, varyans $X^2$'yi kullanır. Daha yüksek kuvvetler şeklin başka özelliklerini ölçer: üçüncüsü asimetriyi, dördüncüsü kuyrukların ağırlığını anlatır.

::: definition def:moment (Momentler)
$k \ge 1$ bir tam sayı olsun ve $X$, $\mathbb{E}[|X|^k] < \infty$ olan bir rastgele değişken olsun. $X$'in $k$ mertebeden **moment**i (moment) $\mathbb{E}[X^k]$ sayısıdır ve $k$ mertebeden merkezî momenti $\mathbb{E}[(X - \mathbb{E}[X])^k]$'dir.
:::

::: lean def:moment
:::

Yani ortalama birinci moment, varyans ikinci merkezî momenttir. @thm:lotus gereğince, kesikli bir $X$ için $\mathbb{E}[X^k] = \sum_x x^k p_X(x)$ ve yoğunluğu olan bir $X$ için $\mathbb{E}[X^k] = \int x^k f_X(x) \, dx$ olur.

::: proposition prop:exp-lower-moments (Alt momentler vardır)
$\mathbb{E}[|X|^k] < \infty$ ve $1 \le j \le k$ ise $\mathbb{E}[|X|^j] < \infty$ olur.
:::

::: proof
$|x| \le 1$ için $|x|^j \le 1$ ve $|x| > 1$ için $|x|^j \le |x|^k$ olur. Bu yüzden $|X|^j \le 1 + |X|^k$ olur ve monotonluk $\mathbb{E}[|X|^j] \le 1 + \mathbb{E}[|X|^k] < \infty$ verir.
:::

::: lean prop:exp-lower-moments
:::

::: example ex:exp-moments-worked (Çözümlü bir örnek: düzgün dağılımın momentleri)
$U$, $[0, 1]$ üzerinde düzgün olsun. O zaman $\mathbb{E}[U^k] = \int_0^1 x^k \, dx = \frac{1}{k + 1}$ olur. $X = 2U - 1$ olsun, yani $[-1, 1]$ üzerinde düzgün. Tek mertebeden momentleri simetriden dolayı 0'dır ve çift mertebeden momentleri $\mathbb{E}[X^{2m}] = \int_{-1}^1 \frac{x^{2m}}{2} \, dx = \frac{1}{2m + 1}$'dir. Bu yüzden $\operatorname{Var}(X) = \frac13$ olur, bu da $4 \cdot \frac{1}{12}$'dir; @prop:variance-formula önermesinin $a = 2$ için söylediği gibi. Dördüncü momentin varyansın karesine oranı $\frac{1/5}{1/9} = \frac95$'tir; normal dağılımlar için bu oran 3'tür (Bölüm 6), çünkü kuyrukları daha ağırdır.
:::

::: pitfall pit:exp-variance-scale (Varyanslar kareleri toplar)
$\operatorname{Var}(2X) = 4 \operatorname{Var}(X)$'tir, $2 \operatorname{Var}(X)$ değil. Genel olarak da $\operatorname{Var}(X + Y) \ne \operatorname{Var}(X) + \operatorname{Var}(Y)$: $Y = -X$ için sol taraf 0'dır. Bölüm 7, bağımsız değişkenlerin varyanslarının toplandığını gösterir. Standart sapmalar, bağımsız değişkenler için bile bu biçimde asla toplanmaz.
:::

::: check chk:exp-variance
1. Değerleri 0 ve 10 olan, her birinin olasılığı $\frac12$ olan bir değişkenin varyansını ve standart sapmasını bulun.
2. Santigrat derece cinsinden bir sıcaklığın ortalaması 20, standart sapması 5'tir. $F = \frac95 C + 32$ ile Fahrenheit derece cinsinden ortalamayı ve standart sapmayı bulun.
3. $\operatorname{Var}(X) = \mathbb{E}[X(X - 1)] + \mathbb{E}[X] - \mathbb{E}[X]^2$ olduğunu gösterin.
:::
