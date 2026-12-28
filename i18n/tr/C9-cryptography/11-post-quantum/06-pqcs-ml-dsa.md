---
title: ML-DSA
source: content/C9-cryptography/11-post-quantum/06-pqcs-ml-dsa.md
source_hash: "14dbe28e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

FIPS 204, adaylardan CRYSTALS-Dilithium üzerine kurulan ML-DSA imza şemasını verir [@fips204]. Standardın sözleriyle, ML-DSA “vazgeçmeli Fiat-Shamir yapısını kullanır”. Reddetme adımı bir yana, imzalaması yapı bakımından Schnorr imzalarına (@def:dsig-schnorr) benzer. Bu kısım o adım ve onun çevresindeki şema hakkındadır. Bu türden bir imzalayanın cevabını neden bazen atması gerektiğini gösteriyor ve tuttuğu cevapların anahtar hakkında hiçbir şey söylemediğini ispatlıyoruz. Sonra standardın şemasını veriyor, imzalarının kontrolü geçtiğini ispatlıyor, deneme sayısını ve boyutlarını türetiyoruz.

## Sızdıran bir cevap

Schnorr protokolünde cevap, düzgün dağılımlı bir $k \in \mathbb{Z}/q\mathbb{Z}$ nonce'uyla $s = k + e x \bmod q$'dur. Sabit $x$ ve $e$ için $k \mapsto k + e x$ dönüşümü $\mathbb{Z}/q\mathbb{Z}$'nin birebir örten bir dönüşümüdür. Demek ki anahtar ne olursa olsun $s$ düzgün dağılımlıdır. Cevap anahtarı bütünüyle gizler ve onu yalnızca yinelenen bir nonce ele verir (@eq:dsig-extract).

ML-DSA, $n = 256$ ve $q = 8\,380\,417$ ile @def:pqcs-ring tanımındaki $R_q$ halkasında çalışır. $s$ anahtarının katsayıları küçüktür ve $c$ meydan okumasının katsayıları $\{-1, 0, 1\}$ içindedir. $y$ nonce'u, katsayıları $q$'dan çok daha küçük bir aralıkta olacak biçimde çekilir ve doğrulayıcı yalnızca küçük katsayılı bir cevabı kabul eder (FIPS 204, Kısım 3). Cevap $z = y + c s$'dir. Katsayıları orta büyüklükte tam sayılardır ve toplam hiçbir zaman $q$ modülünde başa dönmez. Bu yüzden Schnorr protokolü için verilen argüman burada geçerli değildir. Nonce yalnızca bir kutu üzerinde düzgün dağılımlıdır ve $z$, o kutunun $c s$ kadar kaydırılmışı üzerinde düzgün dağılımlıdır. Standart, cevabın “gizli değerle ilişkili bir yönde yanlı olacağını” söyler. Etkiyi tek bir katsayı bile gösterir.

::: example ex:pqcs-aborts-one (Bir boyutta reddetme adımı)
$y$ nonce'u, 17 tam sayılık bir küme olan $\{-8, \dots, 8\}$ üzerinde düzgün dağılımlı olsun. Meydan okuma $c = 1$ olsun ve $s = 2$ ile $s = -1$ anahtarlarını karşılaştırın. O zaman $\lvert c s \rvert \le 2$'dir, bu yüzden $\beta = 2$ koyuyoruz.

Kontrol olmadan $z = y + c s$ cevabı, $s = 2$ için $\{-6, \dots, 10\}$, $s = -1$ için $\{-9, \dots, 7\}$ üzerinde düzgün dağılımlıdır. $8$, $9$ ve $10$ cevapları yalnızca $s = 2$ için, $-9$, $-8$ ve $-7$ cevapları yalnızca $s = -1$ için ortaya çıkar. Ayrıca $y$'nin ortalaması $0$'dır, bu yüzden $z$'nin ortalaması $c s$'dir. Meydan okumaları bilinen birçok cevabın ortalamasını alan bir dinleyici anahtarı öğrenir.

Şimdi imzalayan $z$'yi yalnızca $\lvert z \rvert \le 8 - 2 = 6$ olduğunda tutsun. İki anahtarın her biri için, tutulan bir $z$ cevabı tek bir nonce'tan, $y = z - c s$'den gelir ve bu nonce $\{-8, \dots, 8\}$ içindedir. Demek ki 17 nonce'un 13'ü geçer ve tutulan her cevabın olasılığı $\frac{1}{13}$'tür. Tutulan cevap iki anahtar için de $\{-6, \dots, 6\}$ üzerinde düzgün dağılımlıdır. Bir deneme $\frac{13}{17}$ olasılıkla geçer ve ortalama deneme sayısı $\frac{17}{13} \approx 1.31$'dir. @fig:pqcs-aborts dört dağılımı gösterir.
:::

::: figure fig:pqcs-aborts {fig=c9-pqcs-aborts width=1.0}
$y$, $\{-8, \dots, 8\}$ üzerinde düzgün dağılımlı ve $c = 1$ iken @ex:pqcs-aborts-one içindeki $z = y + c s$ cevabının dağılımı. Solda: kontrol olmadan, $s = 2$ ve $s = -1$ anahtarları için dağılımlar birbirinin kaydırılmış kopyalarıdır; açık renkli sütunlar $\lvert z \rvert \le 6$ şeridinin dışındadır. Sağda: tutulan cevapların dağılımı iki anahtar için de $\{-6, \dots, 6\}$ üzerindeki aynı düzgün dağılımdır.
:::

## Reddetme anahtarı gizler

Örnek, genel bir olgunun bir durumudur. İspat, bir yoğunluğun yerine sonlu bir küme için, @thm:rejection-correct teoreminin fikrini izler.

::: theorem thm:pqcs-aborts (Reddetme anahtarı gizler)
$Y$ ve $S$, $\mathbb{Z}^m$'nin boş olmayan sonlu alt kümeleri olsun; $V \subseteq \mathbb{Z}^m$, bütün $z \in S$ ve $v \in V$ için $z - v \in Y$ olan bir kaydırmalar kümesi olsun. $v \in V$'yi sabitleyin. Bir deneme $y$'yi $Y$'den, önceki bütün denemelerden bağımsız olarak düzgün dağılımla çeker ve $z = y + v$ koyar. $z \in S$ ise geçer. Denemeleri ilk geçişe kadar yineleyin; $Z$ o denemenin cevabı, $N$ de denemelerin sayısı olsun. O zaman:

1. Her deneme $p = \lvert S \rvert / \lvert Y \rvert$ olasılıkla geçer ve $N$, $p$ parametreli geometriktir. Demek ki $\mathbb{E}[N] = \lvert Y \rvert / \lvert S \rvert$'dir.
2. $Z$, $S$ üzerinde düzgün dağılımlıdır.
3. $Z$ ve $N$ bağımsızdır.

Demek ki $(Z, N)$'nin ortak dağılımı her $v \in V$ kaydırması için aynıdır.
:::

::: proof
Bir deneme alın. $z \in S$ için cevap ancak ve ancak $y = z - v$ ise $z$'dir ve $S$ üzerindeki koşul gereğince $z - v \in Y$'dir. Demek ki şu geçerlidir:
$$ \Pr[\text{deneme şu cevapla geçer: } z] = \Pr[y = z - v] = \frac{1}{\lvert Y \rvert} \quad \text{her şu değer için: } z \in S . $$ {#eq:pqcs-abort-one-try}
Farklı $z$'ler farklı nonce'lar verir, bu yüzden olaylar ayrıktır. $z \in S$ üzerinden toplamları, denemenin geçmesi olasılığını, $p = \lvert S \rvert / \lvert Y \rvert$'yi verir.

Denemeler bağımsız nonce'lar kullanır, bu yüzden her biri $p$ olasılıkla başarılı olan bağımsız deneylerdir. İlk başarının $N$ sayısı $p$ parametreli geometriktir (@def:geometric) ve ortalaması $1/p$'dir (@prop:dl-geometric-mean-variance). Bu, madde 1'dir.

$n \ge 1$ ve $z \in S$ için $\{N = n, Z = z\}$ olayı, $1$'den $n - 1$'e kadar olan denemelerin başarısız olduğunu ve $n$ numaralı denemenin $z$ cevabıyla geçtiğini söyler. Bağımsızlık ve @eq:pqcs-abort-one-try gereğince şu geçerlidir:
$$ \Pr[N = n, \ Z = z] = (1 - p)^{n-1} \cdot \frac{1}{\lvert Y \rvert} = (1 - p)^{n-1} p \cdot \frac{1}{\lvert S \rvert} . $$
$n$ üzerinden toplayın: $\Pr[Z = z] = 1/\lvert S \rvert$; bu, madde 2'dir. Ortak olasılık $\Pr[N = n]$ ile $\Pr[Z = z]$'nin çarpımıdır; bu, madde 3'tür. Ne $p$ ne de $Z$'nin dağılımı $v$'yi içerir; bu da son iddiayı verir.
:::

@def:rejection-sampler tanımının terimleriyle hedef $S$ üzerindeki düzgün dağılım, öneri $y + v$'nin dağılımıdır ve $M = \lvert Y \rvert / \lvert S \rvert$'dir. $f / (M g)$ oranı $S$ üzerinde $1$, $S$ dışında $0$'dır. Demek ki test ek bir rastgele seçim gerektirmez: yalnızca $z \in S$ olup olmadığını sorar.

Kümelerin olağan seçimi bir çift kutudur. $Y = \{-\gamma, \dots, \gamma\}^m$, $V$, $\beta < \gamma$ olmak üzere $\lVert v \rVert_\infty \le \beta$ olan $v$'lerin kümesi ve $S = \{-(\gamma - \beta), \dots, \gamma - \beta\}^m$ olsun. $\lvert z_i \rvert \le \gamma - \beta$ ve $\lvert v_i \rvert \le \beta$ ise $\lvert z_i - v_i \rvert \le \gamma$'dır, bu yüzden koşul sağlanır. Bir denemenin geçme olasılığı şudur:
$$ p = \Big( \frac{2(\gamma - \beta) + 1}{2\gamma + 1} \Big)^m = (1 - x)^m , \qquad x = \frac{2\beta}{2\gamma + 1} . $$ {#eq:pqcs-abort-box}
$\gamma$, $m \beta$'nın yanında büyük olmadıkça $m$ üssü bunu küçültür. Bernoulli eşitsizliği gereğince $(1 - x)^m \ge 1 - m x$'tir. $\gamma \ge 2 m \beta$ ise $x < \beta / \gamma \le 1/(2m)$, bu yüzden $p > \frac12$ ve $\mathbb{E}[N] < 2$ olur. Bedeli daha büyük bir cevaptır: katsayıları $\gamma - \beta$'ya ulaşır; bu, $c s$'nin $\beta$ büyüklüğündeki katsayılarından çok daha fazladır.

FIPS 204 bu türden kümeler kullanır. $y$'nin katsayılarını $\{-\gamma_1 + 1, \dots, \gamma_1\}$'den çeker ve $\lVert z \rVert_\infty \ge \gamma_1 - \beta$ olduğunda reddeder (Algoritma 7, satır 23). Burada $\beta = \tau \eta$, $c s$'nin katsayılarını sınırlar; üç parametre kümesi için $78$, $196$ ve $120$'dir. $\lVert z \rVert_\infty < \gamma_1 - \beta$ olan cevapların $S$ kümesi @thm:pqcs-aborts teoreminin koşulunu sağlar. Standardın döngüsü aynı denemede başka değerleri de kontrol eder (Algoritma 7, satır 23 ve 28).

## Vazgeçmeli Fiat-Shamir

Lyubashevsky bu fikri imzalar için bir yönteme dönüştürdü [@lyubashevsky2009]. İspatlayıcısı, meydan okumayı gördükten sonra cevap vermeyi reddedebilen bir kimlik doğrulama şemasıyla (@def:dsig-identification) başlayın. Bir ret çalıştırmayı bitirir ve yeni bir taahhütle yeni bir çalıştırma başlar. Doğrulayıcı yalnızca bir cevapla biten çalıştırmaları görür. Böyle bir protokolden, meydan okuma, taahhüdün ve mesajın bir özeti olarak hesaplanmak üzere, Fiat ve Shamir'in yöntemiyle elde edilen imza şemasına **vazgeçmeli Fiat-Shamir** (Fiat-Shamir with aborts) denir. Bir $s$ anahtarı, taahhüt için açık bir $y \mapsto w$ dönüşümü ve bir $H$ özet fonksiyonu ile bir $\mu$ mesajı şöyle imzalanır.

1. $Y$'den düzgün dağılımla yeni bir $y$ nonce'u çekin ve $y$'den $w$ taahhüdünü hesaplayın.
2. $c = H(w, \mu)$ meydan okumasını hesaplayın.
3. $z = y + c s$'yi hesaplayın. $z \notin S$ ise $y$, $w$, $c$ ve $z$'yi atın ve adım 1'e dönün.
4. $z$'den ve $c$ ya da $w$'den oluşan imzayı verin.

Etkileşimli protokolde doğrulayıcı $c$'yi $y$'den bağımsız olarak çeker. O zaman @thm:pqcs-aborts, $v = c s$ ile, her sabit $c$ için uygulanır. İmzada $c = H(w, \mu)$, $y$'den hesaplanır. $H$'yi rastgele bir kâhin (@def:hmsg-random-oracle) olarak modelleyin. $(w, \mu)$ noktası daha önce sorulmadıysa $c$ düzgün dağılımlıdır ve $y$'den bağımsızdır; teorem $c$'nin her değeri için yine uygulanır.

Teoremden ve Bölüm 8'den üç kural çıkar.

- Reddedilen bir cevap imzalayandan hiçbir zaman çıkmamalıdır. Tutulan ve reddedilen cevaplar birlikte @ex:pqcs-aborts-one içindeki kaydırılmış dağılıma sahiptir ve o dağılım anahtarı gösterir.
- Her deneme yeni bir nonce gerektirir. Aynı nonce'la verilen $z = y + c s$ ve $z' = y + c' s$ cevapları $z - z' = (c - c') s$ verir. Bu, @eq:dsig-extract içindeki kusurdur. FIPS 204, “imzalayanın, $y$'nin yeni bir değerinden baştan başladığını” söyler.
- Deneme sayısı, örneğin imzalamanın aldığı sürede, görünebilir. Meydan okuma ve anahtar ne olursa olsun her deneme $\lvert S \rvert / \lvert Y \rvert$ olasılıkla geçer. Demek ki $N$'nin dağılımı $s$ hakkında hiçbir şey göstermez ve teoremin 3. maddesi gereğince $N$, tutulan cevap hakkında da hiçbir şey göstermez.

Lyubashevsky daha sonra düzgün kutunun yerine normal dağılımlar kullandı [@lyubashevsky2012]. O zaman $f / (M g)$ oranı yalnızca bu iki değeri değil, $0$ ile $1$ arasındaki değerleri alır, bu yüzden test @def:rejection-sampler tanımındaki ek rastgele seçimi gerektirir. ML-DSA, testi tam sayıların bir karşılaştırması olan düzgün kutuyu korur.

## FIPS 204'ün şeması

FIPS 204'ün imza şemasına **ML-DSA** denir. Bu, $n = 256$ ve $q = 8\,380\,417 = 2^{23} - 2^{13} + 1$ asalıyla $R_q$ halkası üzerinde, anahtar için modül LWE ile, vazgeçmeli Fiat-Shamir'dir [@fips204, Kısım 3.2]. 512, $q - 1$'i böldüğü için $R_q$'daki çarpımlar @sec:pqcs-ntt kısmının tam dönüşümünü kullanır.

@sec:pqcs-ml-kem kısmındaki gibi vektörleri satır olarak yazıyoruz. Bir $\rho$ tohumu açık $A \in R_q^{\ell \times k}$ matrisini verir. Gizli anahtar, katsayıları $\{-\eta, \dots, \eta\}$ içinde olan $s_1 \in R^{\ell}$ ve $s_2 \in R^k$'yi tutar ve $t = s_1 A + s_2$'dir. Demek ki $(A, t)$, küçük sırlı ve küçük hatalı bir @def:pqcs-module-lwe örneğidir. FIPS 204, sütunlarla $t = A s_1 + s_2$ yazar, bu yüzden onun matrisi bizim $A^{\mathsf T}$'mizdir.

İki fikir şemayı önceki kısmın yalın yönteminden daha kısa yapar. Birincisi, açık anahtar $t$'nin tamamını tutmaz. Her katsayı, $d = 13$ ve $\lvert t_0 \rvert \le 2^{12}$ ile $t = t_1 2^d + t_0$ olarak ayrılır ve açık anahtar yalnızca $t_1$'i tutar. İkincisi, imza $w = y A$ taahhüdünü tutmaz. Özet fonksiyonu yalnızca $w$'nin yüksek kısmı $w_1$'i görür ve doğrulayıcı $w_1$'i $z$, $c$, $t_1$ ve kısa bir ipucundan yeniden hesaplar.

Bu adımların dönüşümleri her polinomun her katsayısına ayrı ayrı uygulanır. $x \in \mathbb{Z}_q$ için, $\{-(q-1)/2, \dots, (q-1)/2\}$ içindeki temsilcisinin mutlak değerini $\lvert x \rvert$ ile, $v$'nin $x$ katsayıları üzerinden en büyük $\lvert x \rvert$'i $\lVert v \rVert_\infty$ ile gösteriyoruz. $r \in \mathbb{Z}_q$ için $r^+$, $\{0, \dots, q - 1\}$ içindeki temsilcisi olsun.

- Power2Round$(r) = (r_1, r_0)$; burada $r_0 \equiv r^+ \pmod{2^d}$, $-2^{d-1} < r_0 \le 2^{d-1}$ ve $r_1 = (r^+ - r_0)/2^d$'dir [@fips204, Algoritma 35].
- $\alpha = 2 \gamma_2$ olsun; bu, $q - 1$'i böler; $m = (q - 1)/\alpha$ koyun. $-\gamma_2 < r_0 \le \gamma_2$ ile $r_0 \equiv r^+ \pmod \alpha$ olsun. Decompose$(r)$, $r^+ - r_0 = q - 1$ ise $(0, r_0 - 1)$, aksi hâlde $((r^+ - r_0)/\alpha, r_0)$'dır [@fips204, Algoritma 36]. HighBits ve LowBits onun birinci ve ikinci parçalarıdır.
- MakeHint$(z, r)$, $\mathrm{HighBits}(r + z) \ne \mathrm{HighBits}(r)$ ise $1$, aksi hâlde $0$'dır. $(r_1, r_0) = \mathrm{Decompose}(r)$ ile UseHint$(h, r)$, $h = 1$ ve $r_0 > 0$ ise $(r_1 + 1) \bmod m$, $h = 1$ ve $r_0 \le 0$ ise $(r_1 - 1) \bmod m$, $h = 0$ ise $r_1$'dir [@fips204, Algoritma 39 ve 40].

Burada ML-DSA-44 için $m = 44$, diğer iki küme için $m = 16$'dır. Her durumda $0 \le r_1 < m$ ve $\lvert r_0 \rvert \le \gamma_2$ ile $r \equiv r_1 \alpha + r_0 \pmod q$ olur. Decompose içindeki istisna, $q - 1$'e yakın $r^+$ içindir. Orada yalın kural $r_1 = m$ verirdi ve $m \alpha = q - 1 \equiv -1$ olduğundan bu $r$'ler $r_1 = 0$ ve 1 eksiltilmiş bir alçak kısım alır.

::: proposition prop:pqcs-rounding (Küçük değişiklikler altında yüksek bitler)
$r, s, z \in \mathbb{Z}_q$ ve $0 \le \beta < \gamma_2$ olsun.

1. $\lvert s \rvert \le \beta$ ve $\lvert \mathrm{LowBits}(r) \rvert < \gamma_2 - \beta$ ise $\mathrm{HighBits}(r + s) = \mathrm{HighBits}(r)$ olur.
2. $\lvert z \rvert \le \gamma_2$ ise $\mathrm{UseHint}(\mathrm{MakeHint}(z, r), r) = \mathrm{HighBits}(r + z)$ olur.
:::

::: proof
$O_0 = \{-\gamma_2, \dots, \gamma_2\}$ olsun ve $1 \le j < m$ için $O_j = \{-\gamma_2 + 1, \dots, \gamma_2\}$ olsun. Önce şu olguyu gösteriyoruz.

(\*) $0 \le j < m$ ve bir $e$ tam sayısı için: $r \equiv j \alpha + e \pmod q$ ve $e \in O_j$ ise $\mathrm{Decompose}(r) = (j, e)$'dir. Ayrıca her $r$ için $\mathrm{LowBits}(r) \in O_{\mathrm{HighBits}(r)}$'dir.

$j \ge 1$ ya da $e \ge 0$ ise $0 \le j \alpha + e \le (m - 1)\alpha + \gamma_2 = q - 1 - \gamma_2$ olur. Demek ki $r^+ = j \alpha + e$'dir ve $-\gamma_2 < e \le \gamma_2$ olduğundan $r_0 = e$'dir. O zaman $r^+ - r_0 = j \alpha < q - 1$ olur ve Decompose $(j, e)$ verir. $j = 0$ ve $e < 0$ ise $-\gamma_2 < 1 + e \le 0$ ile $r^+ = q + e = m \alpha + 1 + e$ olur. Demek ki $r_0 = 1 + e$ ve $r^+ - r_0 = m \alpha = q - 1$'dir ve Decompose $(0, e)$ verir. Son iddia için: Decompose$(r)$'nin ikinci parçası, istisnanın dışında $\{-\gamma_2 + 1, \dots, \gamma_2\}$ içindedir. İstisnada, $q - 1 - \gamma_2 < r^+ \le q - 1$ ile $r^+ - q$'dur, bu yüzden $\{-\gamma_2, \dots, -1\}$ içindedir ve birinci parça $0$'dır.

Madde 1. $(j, e) = \mathrm{Decompose}(r)$ olsun. O zaman $r + s \equiv j \alpha + (e + s)$ ve $\lvert e + s \rvert < \gamma_2$'dir, bu yüzden $e + s \in O_j$'dir. (\*) gereğince $\mathrm{HighBits}(r + s) = j$ olur.

Madde 2. $(j, e) = \mathrm{Decompose}(r)$ olsun, yani $e \in O_j$; $z$'nin $\lvert z \rvert \le \gamma_2$ olan temsilcisini alın. O zaman $r + z \equiv j \alpha + (e + z)$ olur. $e + z \in O_j$ ise (\*) gereğince $\mathrm{HighBits}(r + z) = j$'dir. Demek ki ipucu $0$'dır ve UseHint $j$ verir. Şimdi $e + z \notin O_j$ olsun.

$e > 0$ ise $1 - \gamma_2 \le e + z \le 2 \gamma_2$'dir, bu yüzden $e + z > \gamma_2$ olur. $e' = e + z - \alpha$ koyun; böylece $-\gamma_2 < e' \le 0$ ve $r + z \equiv (j + 1)\alpha + e'$ olur. $j + 1 < m$ ise $e' \in O_{j+1}$'dir ve (\*) gereğince $\mathrm{HighBits}(r + z) = j + 1$ olur. $j + 1 = m$ ise $(j + 1)\alpha = q - 1 \equiv -1$'dir, bu yüzden $e' - 1 \in O_0$ ile $r + z \equiv e' - 1$ ve $\mathrm{HighBits}(r + z) = 0$ olur. İki durumda da $\mathrm{HighBits}(r + z) = (j + 1) \bmod m$'dir.

$e \le 0$ ise $-2 \gamma_2 \le e + z \le \gamma_2$'dir. $j \ge 1$ için bu, $e + z \le -\gamma_2$ verir. O zaman $0 \le e + z + \alpha \le \gamma_2$ ile $r + z \equiv (j - 1)\alpha + (e + z + \alpha)$ olur, bu yüzden (\*) gereğince $\mathrm{HighBits}(r + z) = j - 1$'dir. $j = 0$ için $e + z < -\gamma_2$ verir. $(m - 1)\alpha = q - 1 - \alpha \equiv -\alpha - 1$ olduğundan, $1 \le e + z + \alpha + 1 \le \gamma_2$ ile $r + z \equiv (m - 1)\alpha + (e + z + \alpha + 1)$ elde ederiz. Demek ki $\mathrm{HighBits}(r + z) = m - 1$'dir. İki durumda da $\mathrm{HighBits}(r + z) = (j - 1) \bmod m$'dir.

$m \ge 2$ olduğundan bu iki hâlde $\mathrm{HighBits}(r + z) \ne j$'dir. Demek ki ipucu $1$'dir ve UseHint, $e > 0$ için $(j + 1) \bmod m$, $e \le 0$ için $(j - 1) \bmod m$ verir. Bu, $\mathrm{HighBits}(r + z)$'dir.
:::

Madde 1, Dilithium belirtiminin Lemma 2'sidir, madde 2 ise Lemma 1'inin bir parçasıdır [@dilithiumspec2021, Kısım 2.4]. Şimdi şemaya geçelim. Parametreleri ondan sonraki tablodadır. Burada $H$, belirtilen bayt sayısıyla SHAKE256'dır [@fips204, Kısım 3.7] ve $\beta = \tau \eta$'dır.

::: algorithm alg:pqcs-ml-dsa (ML-DSA)
Girdisiz anahtar üretimi.

1. $\xi \in \mathbb{B}^{32}$ çekin. $k$ ve $\ell$ birer baytlık olmak üzere, $\rho$, $\rho'$ ve $K$, $H(\xi \,\|\, k \,\|\, \ell)$'nin 32, 64 ve 32 baytı olsun.
2. $0 \le i < \ell$ ve $0 \le j < k$ için $a_{ij} \in R_q$, SHAKE128'in $\rho \,\|\, i \,\|\, j$'den ürettiği düzgün dağılımlı polinom olsun. Katsayıları $\{-\eta, \dots, \eta\}$ içinde olan $s_1$ ve $s_2$'yi, SHAKE256'nın $\rho'$ ve bir sayaç üzerindeki bitleriyle çekin.
3. $t = s_1 A + s_2$ ve $(t_1, t_0) = \mathrm{Power2Round}(t)$ hesaplayın.
4. $pk = (\rho, t_1)$ ve 64 baytla $tr = H(pk)$ koyun. $pk$'yi ve $sk = (\rho, K, tr, s_1, s_2, t_0)$'ı döndürün.

Bir $M$ mesajının $sk$ ile imzalanması.

5. İkisi de 64 baytla $\mu = H(tr \,\|\, M)$ ve $\rho'' = H(K \,\|\, rnd \,\|\, \mu)$ koyun; burada $rnd$, 32 yeni rastgele bayt ya da rastgelelik içermeyen imzalama için 32 sıfır baytıdır.
6. Katsayıları $\{-\gamma_1 + 1, \dots, \gamma_1\}$ içinde olan $y \in R^{\ell}$'yi, SHAKE256'nın $\rho''$ ve her denemede artan bir sayaç üzerindeki bitleriyle çekin. $w = y A$ ve $w_1 = \mathrm{HighBits}(w)$ hesaplayın.
7. $\lambda/4$ baytla $\tilde c = H(\mu \,\|\, w_1)$ koyun. $c \in R$, $\tilde c$'den üretilen ve tam $\tau$ katsayısı $\{-1, 1\}$ içinde, diğerlerinin hepsi $0$ olan polinom olsun.
8. $z = y + c s_1$ ve $r_0 = \mathrm{LowBits}(w - c s_2)$ hesaplayın. $\lVert z \rVert_\infty \ge \gamma_1 - \beta$ ya da $\lVert r_0 \rVert_\infty \ge \gamma_2 - \beta$ ise adım 6'ya dönün.
9. $h = \mathrm{MakeHint}(-c t_0, w - c s_2 + c t_0)$ hesaplayın. $\lVert c t_0 \rVert_\infty \ge \gamma_2$ ise ya da $h$'de $\omega$'dan çok bir varsa adım 6'ya dönün.
10. $\sigma = (\tilde c, z, h)$ döndürün.

$M$ üzerindeki $\sigma = (\tilde c, z, h)$'nin $pk$ ile doğrulanması.

11. $\lVert z \rVert_\infty \ge \gamma_1 - \beta$ ise ya da $h$'de $\omega$'dan çok bir varsa reddedin. $\mu = H(H(pk) \,\|\, M)$ koyun ve $c$'yi adım 7'deki gibi $\tilde c$'den üretin.
12. $w_1' = \mathrm{UseHint}(h, z A - c t_1 2^d)$ hesaplayın.
13. $\tilde c = H(\mu \,\|\, w_1')$ ise kabul edin, aksi hâlde reddedin.
:::

Bu, bizim gösterimimizle FIPS 204'ün Algoritma 6, 7 ve 8'ini izler [@fips204]. Adım 2'deki elemana standart, kendi matrisinin $\hat A[j, i]$ elemanı der ve onu dönüşüm tarafında üretir. Adım 2, 6 ve 7'nin dönüşümleri onun ExpandA, ExpandS, ExpandMask ve SampleInBall dönüşümleridir; $pk$, $sk$ ve $\sigma$'nın kodlamaları da onun Kısım 7.2'sindekilerdir. İmzalamadan ya da kontrol etmeden önce standart, $M$'nin önüne bir $0$ baytı, bir bağlam dizgisinin uzunluğunu ve o dizgiyi koyar [@fips204, Algoritma 2 ve 3].

| Küme | $(k, \ell)$ | $\eta$ | $\tau$ | $\beta$ | $\gamma_1$ | $\gamma_2$ | $\omega$ | $\lambda$ |
|---|---|---|---|---|---|---|---|---|
| ML-DSA-44 | $(4, 4)$ | 2 | 39 | 78 | $2^{17}$ | $(q-1)/88$ | 80 | 128 |
| ML-DSA-65 | $(6, 5)$ | 4 | 49 | 196 | $2^{19}$ | $(q-1)/32$ | 55 | 192 |
| ML-DSA-87 | $(8, 7)$ | 2 | 60 | 120 | $2^{19}$ | $(q-1)/32$ | 75 | 256 |

Bunlar, üçü için de $d = 13$ ile, FIPS 204'ün Tablo 1'indeki değerlerdir [@fips204]. Standart kümeleri @sec:pqcs-opening kısmındaki kategorilerden 2, 3 ve 5'e yerleştirir [@fips204, Kısım 4].

::: proposition prop:pqcs-ml-dsa-correct (Dürüst imzalar geçer)
@alg:pqcs-ml-dsa algoritmasının 10. adımının $M$ üzerinde döndürdüğü bir imza, $pk$ ve $M$ ile adım 11-13'ü geçer.
:::

::: proof
Adım 11 geçilir, çünkü adım 8 ve adım 9 aynı sınırları test etmiştir ve $tr = H(pk)$ olduğundan doğrulayıcı aynı $\mu$ ve $c$'yi üretir. Adım 12 için $u = w - c s_2$ koyun. $z = y + c s_1$, $w = y A$ ve $t = s_1 A + s_2 = t_1 2^d + t_0$ ile şu geçerlidir:
$$ z A - c t_1 2^d = y A + c s_1 A - c (t - t_0) = w - c s_2 + c t_0 = u + c t_0 . $$
Adım 9, $\lVert c t_0 \rVert_\infty < \gamma_2$ verir. $r = u + c t_0$ ve $-c t_0$ değişikliğiyle @prop:pqcs-rounding önermesinin 2. maddesi gereğince, $w_1'$'nün her katsayısı $u$'nun katsayısının yüksek kısmıdır, yani $w_1' = \mathrm{HighBits}(u)$'dur. $c$ meydan okumasının $\tau$ tane $\pm 1$ katsayısı vardır ve $R$'de $X^n \equiv -1$'dir. Demek ki $c s_2$'nin her katsayısı, $s_2$'nin, her biri bir işaret alan $\tau$ katsayısının toplamıdır ve $\lVert c s_2 \rVert_\infty \le \tau \eta = \beta$ olur. Adım 8, $\lVert \mathrm{LowBits}(u) \rVert_\infty < \gamma_2 - \beta$ verir. $r = u$ ve $s = c s_2$ ile madde 1 gereğince $\mathrm{HighBits}(w) = \mathrm{HighBits}(u + c s_2) = \mathrm{HighBits}(u)$'dur. Demek ki $w_1' = w_1$'dir ve adım 13 kabul eder.
:::

Adım 8'de $z$ üzerindeki kontrol, @thm:pqcs-aborts teoreminin reddetmesidir. Sabit bir $c$ için $Y = \{-\gamma_1 + 1, \dots, \gamma_1\}^{n\ell}$ alın; $V$, $\lVert v \rVert_\infty \le \beta$ olan vektörler, $S$ de $\lVert z \rVert_\infty \le \gamma_1 - \beta - 1$ olanlar olsun. $z \in S$ ve $v \in V$ için $z - v$'nin katsayıları $\{-\gamma_1 + 1, \dots, \gamma_1 - 1\}$ içindedir, bu yüzden teoremin koşulu $v = c s_1$ ile sağlanır. Diğer kontroller $w - c s_2$ ve $c t_0$'a bakar. $w - c s_2 = z A - c t$ olduğundan bunlar yalnızca $z$, $c$, $t$ ve $t_0$'a bağlıdır. Dilithium'un güvenliği $t_0$'ın gizli olmasına dayanmaz [@dilithiumspec2021, Ek B], bu yüzden bu kontroller $s_1$ ve $s_2$'ye yeni bir bağımlılık eklemez. Standart, ML-DSA'nın güvenliğini modül LWE'ye ve SIS'in (@def:latw-sis) modüller üzerindeki bir varyantı olan SelfTargetMSIS'e dayandırır [@fips204, Kısım 3.2]. Onu burada ispatlamıyoruz.

## Beklenen deneme sayısı

Adım 8'in bir denemesi, $z$ üzerindeki kontrolü @thm:pqcs-aborts teoremindeki $\lvert S \rvert / \lvert Y \rvert$ olasılıkla geçer. $n \ell$ katsayının her birinin $2 \gamma_1$ değerden $2(\gamma_1 - \beta) - 1$ iyi değeri vardır, bu yüzden şu geçerlidir:
$$ p_z = \Big( \frac{2(\gamma_1 - \beta) - 1}{2 \gamma_1} \Big)^{n \ell} . $$
Bu değer kesindir ve bütün anahtarlar için aynıdır. $r_0$ üzerindeki kontrol için Dilithium belirtimi, $\mathrm{LowBits}(w - c s_2)$'nin katsayılarının $2\gamma_2$ modülünde düzgün dağılımlı olduğunu varsayar [@dilithiumspec2021, Kısım 3.4]. O zaman $n k$ katsayının her birinin $2 \gamma_2$ değerden $2(\gamma_2 - \beta) - 1$ iyi değeri vardır, bu yüzden şu geçerlidir:
$$ p_r = \Big( \frac{2(\gamma_2 - \beta) - 1}{2 \gamma_2} \Big)^{n k} . $$
Bu bir teorem değil, bir modeldir. Aynı belirtime göre parametreler, adım 9'daki kontrolün durumların $\%1$ ile $\%2$'si arasında başarısız olmasına yol açar; bu da sezgiseldir ve onu dışarıda bırakıyoruz. Bu model altında bir deneme $p_z p_r$ olasılıkla geçer ve deneme sayısı, ortalaması $1/(p_z p_r)$ olan geometrik dağılımlıdır. $1 - x \approx e^{-x}$ ve $(2\beta + 1)/(2\gamma_i) \approx \beta / \gamma_i$ ile belirtim şunu elde eder:
$$ \frac{1}{p_z p_r} \approx e^{n \beta (\ell / \gamma_1 + k / \gamma_2)} , $$ {#eq:pqcs-tries}
bu, onun (5) numaralı denklemidir.

::: example ex:pqcs-tries-44 (ML-DSA-44'ün denemeleri)
Burada $n = 256$, $k = \ell = 4$, $\beta = 39 \cdot 2 = 78$, $\gamma_1 = 2^{17} = 131\,072$ ve $\gamma_2 = 95\,232$'dir. O zaman şu geçerlidir:
$$ p_z = \Big( \frac{261987}{262144} \Big)^{1024} \approx 0.5415 , \qquad p_r = \Big( \frac{190307}{190464} \Big)^{1024} \approx 0.4298 . $$
Demek ki $1/(p_z p_r) \approx 4.297$'dir. @eq:pqcs-tries içindeki üs $256 \cdot 78 \cdot (4/131\,072 + 4/95\,232) \approx 1.4481$'dir ve $e^{1.4481} \approx 4.255$'tir.
:::

Üç kümenin hepsi için:

| Küme | $p_z$ | $p_r$ | $1/(p_z p_r)$ | @eq:pqcs-tries ile | FIPS 204 |
|---|---|---|---|---|---|
| ML-DSA-44 | 0.5415 | 0.4298 | 4.297 | 4.255 | 4.25 |
| ML-DSA-65 | 0.6189 | 0.3157 | 5.118 | 5.094 | 5.1 |
| ML-DSA-87 | 0.6624 | 0.3896 | 3.875 | 3.852 | 3.85 |

Son sütun, FIPS 204'ün Tablo 1'indeki “yinelemeler” satırıdır; standart onu Dilithium belirtiminin (5) numaralı denkleminden alır [@fips204]. Bu, yuvarlanmış @eq:pqcs-tries değeridir. $1 - x < e^{-x}$ ve $(2\beta + 1)/(2\gamma_i) > \beta / \gamma_i$ olduğundan $1/(p_z p_r)$ çarpımları yaklaşık $\%0.5$ ile $\%1$ arasında daha yüksektir. Bir gerçekleme, döngüyü sabit sayıda, en az 814 denemeden sonra durdurabilir [@fips204, Ek C]. Standart, 5.1 ortalamasını alır; böylece 814'ten fazla deneme en çok $(4.1/5.1)^{814} < 2^{-256}$ olasılıkla ortaya çıkar. Tablodaki $5.118$ ortalamasıyla aynı sınır yaklaşık $2^{-255.3}$'tür.

Algoritma için Go dilinde bir program `examples/C9/postquantum/mldsa.go` dosyasındadır. @alg:pqcs-ml-dsa adımlarını korur, ama bayt biçimlerini korumaz ve $n = 64$, $k = \ell = 2$, $\eta = 2$, $\tau = 16$, $d = 8$, $\omega = 20$, $\gamma_1 = 2^{13}$ ve $\gamma_2 = 2^{12}$ ile hiçbir güvenlik sağlamaz. O zaman $1/(p_z p_r) \approx 4.611$'dir. Bir anahtar altında toplam 45 929 denemeyle 10 000 imza üretti; bu, ortalama 4.593 denemedir ve modelin $\%0.4$ altındadır. Her imza kontrolü geçti.

## Boyutlar ve parametreler

Bayt cinsinden boyutlar, $\mathrm{bitlen}(x)$, $x$'in bit sayısı olmak üzere, FIPS 204'ün kodlamalarından çıkar [@fips204, Algoritma 1-3 ve Kısım 7.2]:
$$ \lvert pk \rvert = 32 + 32 k (23 - d), \qquad \lvert \sigma \rvert = \frac{\lambda}{4} + 32 \ell \, (1 + \mathrm{bitlen}(\gamma_1 - 1)) + \omega + k , $$
$$ \lvert sk \rvert = 32 + 32 + 64 + 32 \big( (k + \ell) \, \mathrm{bitlen}(2 \eta) + d k \big) . $$
$pk$'de $\rho$ tohumu 32 bayttır ve $t_1$'in $256 k$ katsayısının her biri $23 - d = 10$ bittir. $\sigma$'da $z$'nin her katsayısı $1 + \mathrm{bitlen}(\gamma_1 - 1)$ bittir. İpucu $\omega + k$ bayt tutar: en çok $\omega$ tane olan birlerinin yerleri ve $k$ polinomun her biri için o ana kadarki birlerin sayısı.

::: example ex:pqcs-ml-dsa-44-bytes (ML-DSA-44'ün baytları)
ML-DSA-44 için $k = \ell = 4$, $\eta = 2$, $\gamma_1 = 2^{17}$, $\omega = 80$ ve $\lambda = 128$'dir.

- Açık anahtar: $32 + 32 \cdot 4 \cdot 10 = 1312$ bayt. $t$'nin tamamıyla, katsayı başına 23 bitte, $32 + 32 \cdot 4 \cdot 23 = 2976$ bayt olurdu.
- İmza: $\tilde c$, $128/4 = 32$ bayttır. $z$'nin bir katsayısı $1 + 17 = 18$ bit tutar, bu yüzden $z$, $32 \cdot 4 \cdot 18 = 2304$ bayt tutar. İpucu $80 + 4 = 84$ bayt tutar. Toplam $2420$ bayt.
- Gizli anahtar: $\mathrm{bitlen}(4) = 3$'tür, bu yüzden $128 + 32 \, (8 \cdot 3 + 13 \cdot 4) = 2560$ bayt.
:::

Aynı formüller ML-DSA-65 için $1952$, $3309$ ve $4032$ bayt, ML-DSA-87 için $2592$, $4627$ ve $4896$ bayt verir. Bunlar FIPS 204'ün Tablo 2'sindeki değerlerdir [@fips204] ve @sec:pqcs-next kısmındaki @fig:pqcs-sizes onları diğer şemalarla karşılaştırır.

Parametreler farklı yönlere çeker. $z$ cevabı $c s_1$'i gizlemelidir ve @eq:pqcs-abort-box gereğince iyi denemelerin $p_z$ payı yaklaşık $e^{-n \ell \beta / \gamma_1}$'dir. Demek ki $\gamma_1$, $n \ell \beta$'nın yanında küçük olmamalıdır. Büyük bir $\gamma_1$, $z$'yi uzatır ve taklidi kolaylaştırır, çünkü bir taklitçi kısa bir vektör bulmak zorundadır ve daha büyük bir sınırı sağlamak daha kolaydır. Dengeyi Dilithium belirtimi verir [@dilithiumspec2021, Kısım 6.5]. $k$ ve $\ell$'nin ikisi de 1 artarsa açık anahtar yaklaşık 300 bayt, imza yaklaşık 700 bayt, güvenlik yaklaşık 30 bit artar. $\gamma_1$ ve $\gamma_2$'nin ikisi de yarıya indirilirse @eq:pqcs-tries içindeki üs iki katına çıkar, bu yüzden ortalama deneme sayısının karesi alınmış olur. Bu yüzden standart $(k, \ell)$'yi kümeden kümeye yükseltir. $\gamma_1$ ve $\gamma_2$'yi yalnızca bir kez, ML-DSA-44'ten ML-DSA-65'e geçerken yükseltir.

::: check chk:pqcs-ml-dsa
1. @ex:pqcs-aborts-one içinde nonce kümesinin yerine $\{-20, \dots, 20\}$ koyun ve $\beta = 5$ alın. İmzalayan hangi cevapları tutar? Bir deneme hangi olasılıkla geçer?
2. Aynı örnekte, kontrol olmadan, imzalayan $s = 2$ anahtarı ve $c = 1$ meydan okuması için 1000 cevap yayımlıyor. Bunların ortalamasının beklenen değeri nedir?
3. Bütün $z \in S$ ve $v \in V$ için $z - v \in Y$ koşulu, @ex:pqcs-aborts-one içinde $S = \{-7, \dots, 7\}$ için neden sağlanmaz?
4. ML-DSA-65'in bir açık anahtarı kaç bayttır? $t$'nin tamamıyla, katsayı başına 23 bitte, kaç bayt olurdu?
:::
