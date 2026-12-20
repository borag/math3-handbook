---
title: n boyutlu uzayda yuvarın hacmi
source: content/N2-multivariable-calculus/11-change-of-variables/05-cov-ball.md
source_hash: "eb07e673"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^n$ içindeki birim yuvar, orijine uzaklığı en çok 1 olan noktaların kümesidir. $n = 1, 2, 3$ için hacmi 2, $\pi$ ve $\frac43 \pi$'dir. Sonra ne gelir? Bu kısım bütün bu sayıları tek bir özyineleme ile bulur. Cevap bir sürpriz taşır: hacim 5 boyuta kadar büyür, sonra 0'a doğru azalır.

## Bir özyineleme

$\mathbb{R}^n$ içinde orijin merkezli, yarıçapı $R$ olan kapalı yuvarı $B_n(R)$ ile yazın ve $\omega_n = v(B_n(1))$ olsun. Bu sayıya **birim yuvarın hacmi** (volume of the unit ball) denir. Yuvar Jordan ölçülebilirdir, çünkü sınırı olan küre, $\pm \sqrt{1 - x_1^2 - \dots - x_{n-1}^2}$ biçimindeki iki sürekli fonksiyonun grafiklerinin birleşimidir (@prop:content-zero-graph). $\mathbf{x} \mapsto R\mathbf{x}$ dönüşümünün matrisi $RI$'dır, determinantı $R^n$'dir ve bu dönüşüm $B_n(1)$'i $B_n(R)$ üzerine götürür. Bu yüzden @thm:linear-change-volume gereğince şu eşitlik geçerlidir:
$$ v\big( B_n(R) \big) = \omega_n R^n . $$ {#eq:cov-ball-scaling}

::: theorem thm:volume-ball (Yuvarın hacmi)
$\omega_n$ hacimleri $\omega_1 = 2$, $\omega_2 = \pi$ eşitliklerini ve şu bağıntıyı sağlar:
$$ \omega_n = \frac{2\pi}{n} \, \omega_{n-2} \qquad \text{şu değerler için: } n \ge 3 . $$ {#eq:cov-ball-recursion}
Dolayısıyla $k \ge 1$ için şunlar geçerlidir:
$$ \omega_{2k} = \frac{\pi^k}{k!} , \qquad \omega_{2k+1} = \frac{2^{k+1} \pi^k}{1 \cdot 3 \cdot 5 \cdots (2k+1)} . $$
:::

::: proof
$\omega_1 = 2$ ve $\omega_2 = \pi$ değerleri, $[-1, 1]$ aralığının uzunluğu ve birim dairenin alanıdır. $n \ge 3$ olsun ve $\mathbb{R}^n$ içindeki bir noktayı $(\mathbf{y}, \mathbf{z})$ biçiminde yazın; burada $\mathbf{y}$, $\mathbb{R}^{n-2}$ içinde ve $\mathbf{z}$, $\mathbb{R}^2$ içindedir. Nokta, ancak ve ancak $\lVert \mathbf{y} \rVert^2 \le 1 - \lVert \mathbf{z} \rVert^2$ ise birim yuvarın içindedir. Bu yüzden birim daire $D$ içindeki sabit bir $\mathbf{z}$ için yuvarın kesiti, $\mathbb{R}^{n-2}$ içindeki $B_{n-2}\big( \sqrt{1 - \lVert \mathbf{z} \rVert^2} \big)$ yuvarıdır. @eq:cov-ball-scaling gereğince bu yuvarın hacmi $\omega_{n-2} (1 - \lVert \mathbf{z} \rVert^2)^{(n-2)/2}$'dir. $\mathbf{z}$, $D$'nin dışındaysa kesit boştur. Yuvarda 1, başka yerde 0 olan fonksiyon için Fubini teoremini (@thm:fubini-box) $\mathbf{z}$ dış değişken olacak biçimde uygularsak şunu buluruz:
$$ \omega_n = \iint_D \omega_{n-2} \big( 1 - \lVert \mathbf{z} \rVert^2 \big)^{(n-2)/2} \, dA . $$
$\lVert \mathbf{z} \rVert = r$ alarak kutupsal koordinatlarda (@thm:polar-integral) şunu buluruz:
$$ \omega_n = \omega_{n-2} \int_0^{2\pi} \int_0^1 (1 - r^2)^{(n-2)/2} \, r \, dr \, d\theta = \omega_{n-2} \cdot 2\pi \Big[ -\frac{(1 - r^2)^{n/2}}{n} \Big]_0^1 = \frac{2\pi}{n} \, \omega_{n-2} . $$
Çift $n = 2k$ için özyinelemeyi $k - 1$ kez, $\omega_2 = \pi$'ye kadar uygulayın: $\omega_{2k} = \frac{2\pi}{2k} \cdot \frac{2\pi}{2k - 2} \cdots \frac{2\pi}{4} \cdot \pi = \frac{\pi^k}{k!}$. Tek $n = 2k + 1$ için $\omega_1 = 2$'ye kadar inin: $\omega_{2k+1} = \frac{2\pi}{2k+1} \cdots \frac{2\pi}{3} \cdot 2 = \frac{2^{k+1} \pi^k}{3 \cdot 5 \cdots (2k+1)}$.
:::

::: lean thm:volume-ball
:::

$n = 3$ için özyineleme $\omega_3 = \frac{2\pi}{3} \cdot 2 = \frac43 \pi$ verir. Bu, @ex:cov-ball-volume içindeki değerdir. İki formül, N1'deki gama fonksiyonuyla (@def:gamma-function) tek bir formülde birleşir: her $n$ için $\omega_n = \pi^{n/2} / \Gamma\big( \frac{n}{2} + 1 \big)$, çünkü $\Gamma(k + 1) = k!$ ve $\Gamma(\frac12) = \sqrt\pi$. @exr:cov-ball-recursion bunu kontrol etmenizi ister.

## Büyük boyutlar

Tablo ilk değerleri gösteriyor.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 | 10 | 12 | 20 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| $\omega_n$ | 2 | 3.1416 | 4.1888 | 4.9348 | 5.2638 | 5.1677 | 4.7248 | 4.0587 | 2.5502 | 1.3353 | 0.0258 |

@eq:cov-ball-recursion gereğince $2\pi/n > 1$ olduğunda, yani $n \le 6$ için $\omega_n > \omega_{n-2}$ olur ve $n \ge 7$ için $\omega_n < \omega_{n-2}$ olur. En büyük değer $\omega_5 \approx 5.264$'tür. Büyük $n$ için $2\pi/n$ çarpanları küçüktür ve $\omega_n$, her kuvvetten daha hızlı biçimde $0$'a yakınsar: $\omega_{2k} = \pi^k / k!$, $e^\pi$ serisinin bir terimidir. @fig:cov-ball-volumes değerleri gösteriyor.

::: figure fig:cov-ball-volumes {fig=n2-ball-volumes width=0.75}
$\mathbb{R}^n$ içindeki birim yuvarın $\omega_n$ hacmi, $n = 1, \dots, 20$ için (noktalar) ve yuvarın $[-1, 1]^n$ küpünden doldurduğu $\omega_n / 2^n$ payı (kareler, sağda logaritmik ölçekte). Hacim en büyük değerini $n = 5$ için alır. Pay, $n = 1$ için 1'den $n = 10$ için $0.0025$'e ve $n = 20$ için $2.5 \cdot 10^{-8}$'e düşer.
:::

Birim yuvar, hacmi $2^n$ olan $[-1, 1]^n$ küpünün içindedir ve küp büyürken yuvar küçülür. 10 boyutta yuvar küpün yalnızca binde 2.5'ini doldurur. Gerisini köşeler alır: $(1, \dots, 1)$ köşesinin merkeze uzaklığı $\sqrt{n}$'dir, yuvarın her noktasının uzaklığı ise en çok 1'dir. Bu, bir yuvarın hacmini tahmin etmek için bir küpün içine rastgele noktalar atan Monte Carlo yöntemleri için önemlidir (@exr:cov-ball-monte-carlo): yüksek boyutta noktaların neredeyse hepsi yuvarı ıskalar.

İkinci sürpriz, bir yuvarın hacminin nerede toplandığıdır. $1 - \varepsilon \le \lVert \mathbf{x} \rVert \le 1$ koşulunu sağlayan noktaların oluşturduğu kabuğun hacmi, @eq:cov-ball-scaling gereğince $\omega_n \big( 1 - (1 - \varepsilon)^n \big)$'dir. Yani kabuk, yuvarın $1 - (1 - \varepsilon)^n$ payını taşır. $n = 100$ ve $\varepsilon = 0.05$ için bu pay $1 - 0.95^{100} \approx 0.994$'tür. Yüksek boyutta bir yuvarın hacminin neredeyse tamamı yüzeyine yakındır.

::: remark rem:cov-sphere-area (Kürenin alanı)
$R$ ve $R + \Delta R$ yarıçapları arasındaki kabuğun hacmi $\omega_n \big( (R + \Delta R)^n - R^n \big) \approx n \omega_n R^{n-1} \Delta R$'dir. Bu yüzden $\mathbb{R}^n$ içindeki $R$ yarıçaplı kürenin alanı, hacmin yarıçapa göre türevi olan $n \omega_n R^{n-1}$'dir. $n = 2$ için bu, çemberin $2\pi R$ uzunluğudur. $n = 3$ için kürenin $4\pi R^2$ alanıdır. Bölüm 14 bir yüzeyin alanını tanımlar ve $n = 3$ durumunu ispatlar.
:::

::: check chk:cov-ball
1. @eq:cov-ball-recursion ile $\omega_4$ ve $\omega_5$ değerlerini hesaplayın.
2. $\mathbb{R}^{10}$ içindeki birim yuvarın hacminin hangi payı, merkeze uzaklığı en çok $\frac12$ olan bölgede yer alır?
:::
