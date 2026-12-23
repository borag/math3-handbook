---
title: "Bir jeodeziğin indeksi"
source: content/G8-riemannian-geometry/07-second-variation/04-svar-index.md
source_hash: "dac0a5c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İlk eşlenik noktadan sonra bir jeodezik kısaltılabilir. Birbirinden bağımsız kaç yolla?

::: definition def:svar-index (İndeks)
Bir $\gamma \colon [0, b] \to M$ jeodeziği için, $\mathcal{V}$'nin, üzerinde $I$'nın negatif tanımlı olduğu alt uzaylarının en büyük $i(\gamma)$ boyutuna **jeodeziğin indeksi** (index of a geodesic) denir.
:::

Uçlarda $0$ olan bütün parçalı pürüzsüz alanlarla indeks aynıdır. @eq:svar-tangential gereğince $I(V, V) < 0$, $I(V^\perp, V^\perp) < 0$ olmasını gerektirir. Demek ki $V \mapsto V^\perp$, $I$'nın negatif tanımlı olduğu bir alt uzay üzerinde birebirdir ve $I$ görüntü üzerinde negatif tanımlıdır.

::: theorem thm:svar-morse-index (Morse indeks teoremi)
$\gamma \colon [0, b] \to M$ birim hızlı bir jeodezik olsun. $0 < t \le b$ için $m(t)$, $\gamma(t)$'nin $\gamma$ boyunca $\gamma(0)$'ın eşlenik noktası olarak katlılığı olsun; eşlenik değilse $m(t) = 0$ olsun. O zaman indeks sonludur ve
$$ i(\gamma) = \sum_{0 < t < b} m(t) . $$ {#eq:svar-morse}
:::

@thm:jac-conjugate-critical gereğince toplamın $0$ olmayan sonlu sayıda terimi vardır. $t = b$ ucu sayılmaz.

## Kırık Jacobi alanları

İlk adım $\mathcal{V}$'nin yerine sonlu boyutlu bir uzay koyar.

*Kısa parçalar.* Öyle bir $\eta > 0$ vardır ki $0 < |\tau - \sigma| < \eta$ için $\gamma(\sigma)$ ve $\gamma(\tau)$ noktaları, $\gamma$'nın aralarındaki parçası boyunca eşlenik değildir. Bunu görmek için kompakt $\gamma([0, b])$ kümesini @lem:rgeo-uniformly-normal içindeki sonlu sayıda $W$ kümesiyle örtün. Küçük $\eta$ için böyle her parçanın iki ucu da bir $W$'nin içindedir ve parça onun yarıçapından kısadır. Dolayısıyla $\exp_{\gamma(\sigma)}$, $\gamma(\tau)$'nun vektörünün yakınında bir difeomorfizmadır ve @thm:jac-conjugate-critical uygulanır. Parçaları $\eta$'dan kısa olan bir bölüntüye *ince* deriz.

$0 = \tau_0 < \tau_1 < \dots < \tau_k = b$ ince bir bölüntü olsun ve $\mathcal{T}$, her $[\tau_{i-1}, \tau_i]$ parçası üzerinde Jacobi alanı olan $X \in \mathcal{V}$'lerin uzayı olsun. $\mathcal{T}'$, bütün $i$'ler için $Y(\tau_i) = 0$ olan $Y \in \mathcal{V}$'lerin uzayı olsun. @exr:jac-boundary-values gereğince $X(\tau_1), \dots, X(\tau_{k-1})$ değerleri bir $X \in \mathcal{T}$ alanını belirler ve $\gamma'(\tau_i)^\perp$'deki bütün değerler ortaya çıkar. Demek ki $\mathcal{T}$'nin boyutu sonludur ve $(k - 1)(n - 1)$'dir.

::: lemma lem:svar-broken (Kırık Jacobi alanlarına indirgeme)
$\mathcal{V} = \mathcal{T} \oplus \mathcal{T}'$'dür, $X \in \mathcal{T}$ ve $Y \in \mathcal{T}'$ için $I(X, Y) = 0$'dır ve $I$, $\mathcal{T}'$ üzerinde pozitif tanımlıdır. Demek ki $I$'nın $\mathcal{T}$ üzerindeki indeksi $\mathcal{V}$ üzerindekiyle aynıdır, sıfır uzayı da aynıdır.
:::

::: proof
$V \in \mathcal{V}$ için $X \in \mathcal{T}$, değerleri $V(\tau_i)$ olan alan olsun. O zaman $V - X \in \mathcal{T}'$ ile $V = X + (V - X)$'tir. İki uzayda da olan bir alan, her parça üzerinde, parçanın uçlarındaki değerleri $0$ olan bir Jacobi alanıdır, dolayısıyla $0$'dır. $I(X, Y)$ için @eq:svar-parts içindeki bütün terimler sıfır olur. $Y \in \mathcal{T}'$ için @lem:svar-index-lemma lemmasının son iddiası her parça üzerinde geçerlidir, dolayısıyla $Y \ne 0$ ise $I(Y, Y) > 0$'dır.

$I$, bir $N \subseteq \mathcal{V}$ alt uzayı üzerinde negatif tanımlı olsun. $V = X + Y \in N$, $V \ne 0$ için $I(X, X) = I(V, V) - I(Y, Y) < 0$'dır. Demek ki $N$'nin $\mathcal{T}$'ye izdüşümü birebirdir ve $I$ onun görüntüsü üzerinde negatif tanımlıdır. Dolayısıyla $\mathcal{T}$ üzerindeki indeks, $\mathcal{V}$ üzerindeki indeksten küçük değildir. $\mathcal{T} \subseteq \mathcal{V}$ olduğundan büyük de değildir. $X \in \mathcal{T}$, $I$'nın $\mathcal{T}$ üzerindeki sıfır uzayındaysa bütün $V \in \mathcal{V}$ için $I(X, V) = 0$'dır. Tersine, $\mathcal{V}$ üzerindeki sıfır uzayının alanları Jacobi alanlarıdır (@lem:svar-null), dolayısıyla $\mathcal{T}$'dedirler.
:::

Demek ki indeks sonludur. Tanımı hiçbir bölüntü kullanmaz, dolayısıyla her ince bölüntü aynı sayıyı verir.

## Ucun fonksiyonu olarak indeks

::: proof (@thm:svar-morse-index teoreminin ispatı)
*Plan: $i(t)$, $\gamma$'nın $[0, t]$ üzerindeki indeksi olsun. Küçük $t$ için $0$'dır. Bir $t_*$ anının solunda değişmediğini ve $t_*$'ın hemen ardından $m(t_*)$ arttığını gösteriyoruz.*

$t < \eta$ için indeks lemması $i(t) = 0$ verir. $t < t'$ ise $[0, t]$ üzerinde uçlarda $0$ olan bir alan, $I$'nın aynı değeriyle, $0$ olarak $[0, t']$'ye sürdürülebilir. Dolayısıyla $i(t) \le i(t')$'dür.

*Bir kuadratik form ailesi.* $t_* \in (0, b]$'yi sabit tutun. $j \ge 1$ ile $0 = \tau_0 < \dots < \tau_j < t_*$'ı öyle seçin ki $t_*$'a yakın bütün $t \in (0, b]$ için $\tau_0, \dots, \tau_j, t$, $[0, t]$'nin ince bir bölüntüsü olsun. $F = \gamma'(\tau_1)^\perp \oplus \dots \oplus \gamma'(\tau_j)^\perp$ olsun. $x = (x_1, \dots, x_j) \in F$ ve $t_*$'a yakın $t$ için $X_t$, $[0, t]$ üzerinde $X_t(\tau_i) = x_i$ ve $X_t(t) = 0$ olan kırık Jacobi alanı olsun ve $Q_t(x) = I(X_t, X_t)$ olsun. @lem:svar-broken ve @lem:svar-null gereğince $F$ üzerindeki $Q_t$ kuadratik formunun indeksi $i(t)$'dir ve sıfır uzayının boyutu $m(t)$'dir. @eq:svar-parts gereğince
$$ Q_t(x) = -\sum_{i=1}^{j} \langle \Delta X_t'(\tau_i), x_i \rangle . $$ {#eq:svar-form-family}
$X_t$'nin yalnızca son parçası $t$'ye bağlıdır. $C$ ve $S$, $Y'' + rY = 0$'ın $C(\tau_j) = 1$, $C'(\tau_j) = 0$, $S(\tau_j) = 0$, $S'(\tau_j) = 1$ olan matris çözümleri olsun. $S(t)$ matrisi tersinirdir ve son parça $-S(t)^{-1} C(t) x_j$ türeviyle başlar. Demek ki $Q_t$, $t$'ye sürekli olarak bağlıdır.

Sylvester'in eylemsizlik yasası (@thm:form-sylvester) gereğince $F = N \oplus N_0 \oplus P$'dir; burada $Q_{t_*}$, $N$ üzerinde negatif tanımlı ve $P$ üzerinde pozitif tanımlıdır, $N_0$ onun sıfır uzayıdır ve üç uzay $Q_{t_*}$ için ortogonaldir. Burada $\dim N = i(t_*)$ ve $\dim N_0 = m(t_*)$'dır.

*Solda.* $N$'nin birim küresi kompakttır, dolayısıyla $t_*$'a yakın $t$ için $Q_t$, $N$ üzerinde negatif tanımlıdır. Dolayısıyla $i(t) \ge i(t_*)$'dır. $t < t_*$ için ayrıca $i(t) \le i(t_*)$'dır. Demek ki $t_*$'a yakın $t < t_*$ için $i(t) = i(t_*)$'dır.

*Sağda, üst sınır.* $t_*$'a yakın $t$ için $Q_t$ formu $P$ üzerinde pozitif tanımlıdır. Üzerinde negatif tanımlı olduğu bir alt uzay $P$ ile yalnızca $0$'da kesişir. Dolayısıyla $i(t) \le \dim F - \dim P = i(t_*) + m(t_*)$'dır.

*Sağda, alt sınır.* $t > t_*$, $t_*$'a yakın olsun ve $x \in N \oplus N_0$, $x \ne 0$ olsun. $Q_t(x) < 0$ olduğunu gösteriyoruz. $X_{t_*}$'ı $0$ olarak sürdürüp $[0, t]$ üzerinde bir $Y$ alanı elde edin. O zaman $I(Y, Y) = Q_{t_*}(x) \le 0$'dır ve $[0, \tau_j]$ üzerinde $Y = X_t$'dir. $[\tau_j, t]$ üzerinde iki alanın uçlardaki değerleri aynıdır ve $X_t$ bir Jacobi alanıdır. Dolayısıyla indeks lemması gereğince $Q_t(x) \le I(Y, Y) = Q_{t_*}(x) \le 0$'dır. İki işaretin de eşitlik olduğunu varsayalım. O zaman $x \in N_0$'dır ve $Y = X_t$, $[\tau_j, t]$ üzerinde bir Jacobi alanıdır. $[t_*, t]$ üzerinde $0$'dır, dolayısıyla $[\tau_j, t]$ üzerinde $0$'dır. Demek ki $x \in N_0$ olduğu için $[0, t_*]$ üzerinde bir Jacobi alanı olan $X_{t_*}$, $[\tau_j, t_*]$ üzerinde ve dolayısıyla her yerde $0$'dır. Bu, $x \ne 0$ ile çelişir. Demek ki $Q_t$, $N \oplus N_0$ üzerinde negatif tanımlıdır ve $i(t) \ge i(t_*) + m(t_*)$'dır.

Dolayısıyla $t_*$'a yakın $t > t_*$ için $i(t) = i(t_*) + m(t_*)$'dır. Demek ki $i$, soldan sürekli olan ve her $t_*$ eşlenik anının hemen ardından $m(t_*)$ artarak sıçrayan bir basamak fonksiyonudur. $b$'den önceki sıçramaların toplamı @eq:svar-morse formülüdür.
:::

## Küre

::: example ex:svar-sphere-index (Bir küre üzerinde indeks)
$S^n$, $n \ge 2$ üzerinde, birim hızlı bir jeodezikteki eşlenik noktalar $j\pi$ anlarındadır ve her birinin katlılığı $n - 1$'dir (@ex:jac-sphere). Demek ki uzunluğu $L$ olan bir jeodeziğin indeksi $(n - 1) \cdot \#\{j \ge 1 : j\pi < L\}$'dir. Bunu teorem olmadan da denetleyebiliriz. Bir $E \perp \gamma'$ paralel birim alanı ve $j \ge 1$ için $V_j = \sin\frac{j\pi t}{L} E$ alanı şunu sağlar:
$$ I(V_j, V_j) = \lambda_j \int_0^L |V_j|^2 \, dt , \qquad \lambda_j = \frac{j^2 \pi^2}{L^2} - 1 . $$ {#eq:svar-eigenvalues}
Bütün $j$'ler ve $n - 1$ ortonormal $E$ için $V_j$ alanları $I$ için ortogonaldir. Fourier serileri gereğince her $V \in \mathcal{V}$ bir $\sum a_j V_j$ toplamıdır ve $V'$, ortalama anlamında, $a_j V_j'$'lerin toplamıdır. Dolayısıyla $I(V, V) = \sum a_j^2 I(V_j, V_j)$'dir ve indeks, her biri $n - 1$ kez sayılmak üzere, negatif $\lambda_j$'lerin sayısıdır (@fig:svar-index). $S^3$ üzerinde $L = 3$, $4$, $7$ ve $10$ için $0$, $2$, $4$ ve $6$'dır.
:::

::: figure fig:svar-index {fig=g8-svar-index width=1.0}
(a) $L$ uzunluğunun fonksiyonları olarak @eq:svar-eigenvalues içindeki $\lambda_1, \lambda_2, \lambda_3$ sayıları. $\lambda_j$ sayısı $L = j\pi$'de $0$'dır. (b) $S^3$ üzerinde uzunluğu $L$ olan bir jeodeziğin indeksi. $\pi$'nin her katında $2$ artarak sıçrar ve $L = j\pi$'de hâlâ alttaki değeri alır.
:::

Demek ki indeks ancak ve ancak içeride bir eşlenik nokta varsa pozitiftir. İçeride eşlenik nokta yoksa ama $\gamma(b)$, $\gamma(0)$'a eşlenikse, $\mathcal{V}$'deki bir $V \ne 0$ için $I(V, V) = 0$'dır ve ikinci varyasyon bir şey belirlemez.

::: check chk:svar-index
1. $\mathbb{R}^n$'de ve birinci çarpanın bir büyük çemberi boyunca $S^2 \times \mathbb{R}$'de, uzunluğu $10$ olan bir jeodeziğin indeksi nedir?
2. $S^4$ üzerinde uzunluğu tam olarak $2\pi$ olan bir jeodezik: indeksi ve $I$'nın sıfır uzayının boyutu nedir?
3. İndeks teoreminin ispatı, $b$ ucundaki katlılığın sayılmadığını nerede kullanır?
:::
