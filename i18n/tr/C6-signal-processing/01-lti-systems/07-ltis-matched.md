---
title: "Gürültüde bilinen bir biçimi bulmak"
source: content/C6-signal-processing/01-lti-systems/07-ltis-matched.md
source_hash: "ef2063e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir radar kısa bir sinyal gönderir ve onun, zayıf ve gürültüyle örtülü olan yankısını bekler. Alıcı sinyalin biçimini bilir, ama geri dönüş zamanını bilmez. Hangi filtre yankıyı en çok öne çıkarır?

## Sinyallerin korelasyonu

::: definition def:ltis-correlation (Korelasyon)
$x, y \in \ell^2$ olsun. $x$ ve $y$'nin **çapraz korelasyon**u (cross-correlation) şu sinyaldir:
$$ r_{xy}[k] = \sum_{n \in \mathbb{Z}} x[n+k]\, \overline{y[n]} . $$ {#eq:ltis-correlation}
$x$'in **otokorelasyon**u (autocorrelation) $r_x = r_{xx}$'tir.
:::

::: lean def:ltis-correlation
:::

Toplam, Cauchy-Schwarz eşitsizliği gereğince mutlak yakınsar ve $\lvert r_{xy}[k] \rvert \le \lVert x \rVert_2 \lVert y \rVert_2$ olur. İç çarpım cinsinden $r_{xy}[k] = \langle S^k y, x \rangle$'tir: $y$'yi $k$ adım kaydırın ve $x$ ile karşılaştırın.

Bir korelasyon, sinyallerden biri ters çevrilmiş bir evrişimdir: $\tilde y[n] = \overline{y[-n]}$ ile $r_{xy} = x * \tilde y$ olur. $\tilde y$'nin dönüşümü $\overline{\hat y}$'dir.

::: proposition prop:ltis-autocorrelation (Otokorelasyon) {lean="none: this library has only part (a), not the transform of the autocorrelation and its bound"}
$x \in \ell^2$ olsun.

(a) $r_x[0] = \lVert x \rVert_2^2$ ve $r_x[-k] = \overline{r_x[k]}$.

(b) Bütün $k$'ler için $r_x[k] = \frac{1}{2\pi} \int_{-\pi}^{\pi} \lvert \hat x(\omega) \rvert^2\, e^{ik\omega}\, d\omega$ olur. $x \in \ell^1$ ise $r_x \in \ell^1$'dir ve dönüşümü $\lvert \hat x \rvert^2$'dir.

(c) $\lvert r_x[k] \rvert \le r_x[0]$. $x \ne 0$ ise eşitsizlik her $k \ne 0$ için kesindir.
:::

@exr:ltis-autocorrelation ispatı ister. Doğru üzerindeki ifade @prop:plch-autocorrelation önermesidir. (c) gereğince bir sinyal kendisiyle en iyi $0$ kaydırmasında uyuşur. Ne kadar daha iyi uyuştuğu sinyale bağlıdır.

## Beyaz gürültü

::: definition def:ltis-white-noise (Beyaz gürültü)
Gerçek ya da karmaşık rastgele değişkenlerin bir $(w[n])_{n \in \mathbb{Z}}$ ailesine, $\mathbb{E}\, \lvert w[n] \rvert^2 = \sigma^2$, $\mathbb{E}\, w[n] = 0$ ve aşağıdaki eşitlik sağlanıyorsa, varyansı $\sigma^2 > 0$ olan **beyaz gürültü** (white noise) denir:
$$ \mathbb{E}\big[ w[n]\, \overline{w[k]} \big] = 0 \quad \text{şunlar için: } n \ne k . $$ {#eq:ltis-white}
:::

::: lean def:ltis-white-noise
:::

Gerçek değişkenler için @eq:ltis-white, $w[n]$ ile $w[k]$'nin [[uncorrelated|korelasyonsuz]] olduğunu söyler (@def:covariance). Ortalaması $0$ ve varyansları aynı olan bağımsız değişkenler buna bir örnektir.

Sonlu bir $h$ için $n$ zamanındaki çıktı $\sum_k h[k]\, w[n-k]$ toplamıdır. Kareyi açtığımızda, @thm:variance-of-sum teoreminde olduğu gibi, yalnızca zamanları eşit olan terimlerin beklenen değeri $0$'dan farklıdır. Demek ki şu geçerlidir:
$$ \mathbb{E}\, \lvert (h * w)[n] \rvert^2 = \sigma^2 \sum_k \lvert h[k] \rvert^2 = \sigma^2\, \lVert h \rVert_2^2 . $$ {#eq:ltis-noise-gain}
$h \in \ell^2$ için, aynı formül gereğince, $\lvert k \rvert \le K$ üzerinden kısmi toplamlar karesel ortalamada bir Cauchy dizisidir. Demek ki toplam karesel ortalamada yakınsar (@thm:lsp-riesz-fischer) ve @eq:ltis-noise-gain geçerlidir. Bundan sonra $h * w$'nun anlamı budur. Üç komşunun ortalaması varyansı $\frac13$ ile, $\frac14, \frac12, \frac14$ ağırlıkları $\frac38$ ile, özyineleme $\frac{1}{19}$ ile çarpar.

## En iyi filtre

Kayıt $s + w$, yani bilinen bir sinyal ile beyaz gürültü olsun. $h * s + h * w$ çıktısında, $0$ zamanındaki sinyal parçasının gürültüye göre büyük olmasını istiyoruz.

::: theorem thm:ltis-matched-filter (Uyumlu filtre) {lean="none: Mathlib has no white noise as a family of random variables with the expectation of a convolution, so the bound and its case of equality have no statement there"}
$s \ne 0$ olmak üzere $s \in \ell^2$ olsun ve $w$, varyansı $\sigma^2$ olan beyaz gürültü olsun. $h \ne 0$ olan her $h \in \ell^2$ için şu geçerlidir:
$$ \frac{\lvert (h * s)[0] \rvert^2}{\mathbb{E}\, \lvert (h * w)[0] \rvert^2} \le \frac{\lVert s \rVert_2^2}{\sigma^2} . $$ {#eq:ltis-matched-bound}
Eşitlik ancak ve ancak, bir $c \ne 0$ sabitiyle, bütün $n$'ler için $h[n] = c\, \overline{s[-n]}$ ise sağlanır.
:::

::: proof
$\tilde s[n] = \overline{s[-n]}$ ile $(h * s)[0] = \sum_k h[k]\, s[-k] = \sum_k \overline{\tilde s[k]}\, h[k] = \langle \tilde s, h \rangle$ olur. Cauchy-Schwarz eşitsizliği gereğince $\lvert (h * s)[0] \rvert^2 \le \lVert \tilde s \rVert_2^2\, \lVert h \rVert_2^2 = \lVert s \rVert_2^2\, \lVert h \rVert_2^2$'dir. @eq:ltis-noise-gain gereğince payda $\sigma^2 \lVert h \rVert_2^2 > 0$'dır. Bölerek @eq:ltis-matched-bound eşitsizliğini elde edin. Cauchy-Schwarz eşitsizliği ancak ve ancak $h$, $\tilde s$'nin bir katıysa eşitliktir ve $h \ne 0$ olduğundan bu kat $0$ değildir.
:::

$h = \tilde s$ olan filtreye ya da onun bir katına, $s$ için **uyumlu filtre** (matched filter) denir. Bir $y$ kaydı için çıktısı $r_{ys} = y * \tilde s$ korelasyonudur.

Sinyal $k_0$ adım geç gelirse bakılacak en iyi zaman $k_0$'dır. Örnekleri $s[0], \dots, s[M]$ olan bir sinyal için uyumlu filtre geleceğe ihtiyaç duyar. $h[n] = \overline{s[M-n]}$ filtresi nedenseldir ve aynı çıktıyı $M$ adım sonra verir.

::: algorithm alg:ltis-matched (Bilinen bir biçimi korelasyonla bulma)
Girdi: $A > 0$ ve $0$ olmayan gerçek bir $s[0], \dots, s[M]$ biçimi ile, $A\,s$'yi bilinmeyen bir konumda içeren gerçek bir $y[0], \dots, y[K-1]$ kaydı, $M < K$.
1. $k = 0, 1, \dots, K - 1 - M$ için: $c[k] = \sum_{n=0}^{M} y[k+n]\, s[n]$ koyun
2. $k_0$, $c[k]$'nin en büyük olduğu ilk $k$ olsun
3. $k_0$ konumunu ve $c[k_0] / \sum_n s[n]^2$ büyüklüğünü döndürün
:::

Doğru konumda $c[k] / \sum_n s[n]^2$'nin beklenen değeri $A$'dır. `examples/C6/lti/` içindeki `Find` fonksiyonu algoritmayı izler.

## Barker kodu

Bir göndericinin tepe gücü sınırlıdır, dolayısıyla enerji uzun bir sinyalden gelmek zorundadır. Ama yüksekliği sabit olan uzun bir atımın otokorelasyonu geniştir: değeri $1$ olan on üç örnek için $r[k] = 13 - \lvert k \rvert$'dir. O zaman doğru konumun komşuları, neredeyse konumun kendisi kadar iyi uyuşur. Uzunluğu 13 olan [Barker kodu]{.idx}nun [@barker1953] işaretleri $s = (+, +, +, +, +, -, -, +, +, -, +, -, +)$'dir. Otokorelasyonu $0$'da $13$'tür. $1 \le \lvert k \rvert \le 12$ için, @fig:ltis-barker içindeki resmin gösterdiği gibi, $k$ tek sayıysa $0$, çift sayıysa $1$'dir.

::: figure fig:ltis-barker {fig=c6-ltis-barker width=1}
(a) Uzunluğu 13 olan Barker kodu. (b) Tepesi $13$, bütün öteki değerleri $0$ ya da $1$ olan otokorelasyonu. Noktalı çizgiler, 13 eşit örnekten oluşan bir atımın otokorelasyonu olan $13 - \lvert k \rvert$'yi gösterir. (c) Standart sapması $1$ olan beyaz gürültülü ve kodu $90$ zamanında içeren bir kayıt. (d) Kaydın kodla korelasyonu. En büyük değeri $90$ zamanında $16.2$'dir.
:::

Aynı yükseklikte tek bir atımın enerjisi $1$'dir. Demek ki @thm:ltis-matched-filter gereğince kod, en iyi oranda $13$ çarpanını, yani $10 \log_{10} 13 = 11.14$ [[decibel|desibel]] kazandırır.

::: example ex:ltis-barker (Gürültü içinde bir Barker kodu)
@fig:ltis-barker içindeki kayıtta $\sigma = 1$ olan 200 normal gürültü örneği vardır ve $1$ yüksekliğindeki kod $90$ zamanında başlar. Korelasyon en büyük değerini, yani $16.23$'ü $k = 90$'da alır; ondan sonraki en büyük değer $9.42$'dir. Algoritma $16.23/13 = 1.25$ büyüklüğünü döndürür, doğru büyüklük ise $1$'dir.

Aynı biçimde üretilen 5000 kayıt üzerinde algoritma, kayıtların $\%79.4$'ünde doğru yeri bulur. Kodun yerine $1$ yüksekliğinde tek bir atım konursa bunu $\%5.1$'inde yapar. Doğru yerdeki değerin beklenen değeri $13$, standart sapması $\sqrt{13} \approx 3.6$'dır. Yaklaşık her beş kayıttan birinde öteki 187 değerin en büyüğü daha yüksektir.
:::

Bu türden daha uzun bir kod bilinmemektedir [@borwein2014] (@exr:ltis-barker-report).

::: check chk:ltis-matched
1. $(1, 1, -1)$'in otokorelasyonunu hesaplayın.
2. Varyansı $4$ olan beyaz gürültü $(1, 1, 1, 1)$ filtresinden geçer. Çıktının varyansı nedir?
3. $0, 1, 2$ zamanlarındaki $s = (1, 2, i)$ için nedensel uyumlu filtreyi ve $s$ girdisi için çıktısının $2$ zamanındaki değerini verin.
:::
