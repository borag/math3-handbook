---
title: "Sonuçlar"
source: content/G6-riemann-surfaces/06-riemann-roch/05-rroc-consequences.md
source_hash: "d30ccef3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Riemann-Roch teoreminde iki bilinmeyen terim vardır. Birçok durumda bunlardan biri bilinir ve teorem o zaman ötekini verir.

## Kanonik bölenler ve büyük derece

::: proposition prop:rroc-canonical (Kanonik bölen) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
$K$, $X$ üzerinde bir kanonik bölen olsun. O zaman $l(K) = g$ ve $\deg K = 2g - 2$'dir. $g \geq 1$ ise $|K|$ taban noktasızdır. Demek ki her $p \in X$ için, $p$'de $0$ olmayan bir holomorf diferansiyel vardır.
:::

::: proof
Birinci iddia, @thm:rroc-riemann-roch teoreminden sonraki iki kontrolü bir araya getirir. $g \geq 1$ ve $p \in X$ olsun. $L(p)$'deki sabit olmayan bir fonksiyonun, mertebesi $1$ olan yalnız bir kutbu olurdu ve o zaman @cor:brc-simple-pole gereğince $X$, $\mathbb{P}^1$ olurdu. Demek ki $l(p) = 1$'dir. $D = p$ için teorem $1 - l(K - p) = 2 - g$ verir, dolayısıyla $l(K - p) = g - 1 = l(K) - 1$'dir. Bu, @eq:divl-base-point-free koşuludur. @eq:rroc-omega-dimension gereğince bu, $\Omega(p) \neq \Omega(0)$ demektir.
:::

::: proposition prop:rroc-large-degree (Büyük derece) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
$D$, $X$ üzerinde bir bölen olsun.

1. $\deg D > 2g - 2$ ise $l(D) = \deg D + 1 - g$'dir.
2. $\deg D \geq 2g$ ise $|D|$ taban noktasızdır.
3. $\deg D \geq 2g + 1$ ise bütün $p, q \in X$ için $l(D - p - q) = l(D) - 2$'dir; burada $p = q$ olabilir.
:::

::: proof
1. Burada $\deg(K - D) < 0$'dır, dolayısıyla @thm:divl-dimension-bound gereğince $l(K - D) = 0$'dır.
2. $D$ ve $D - p$ için 1. madde gereğince $l(D) = \deg D + 1 - g \geq g + 1 \geq 1$ ve $l(D - p) = l(D) - 1$'dir. Bu, @eq:divl-base-point-free koşuludur.
3. $D - p - q$'nun derecesi en az $2g - 1$'dir, dolayısıyla 1. madde hem ona hem $D$'ye uygulanır.
:::

Demek ki Kısım 6.2'nin $l(np) - (n + 1 - g)$ dizisi, her $p$ noktası için, $n \geq 2g - 1$ olduğunda $0$'dır. 1. maddedeki $2g - 2$ sınırı $g \geq 1$ için düşürülemez: $D = K$'nin derecesi $2g - 2$'dir ve $l(K) = g$, $\deg K + 1 - g$'den bir fazladır.

## Cins 0

::: theorem thm:rroc-genus-zero (Cinsi 0 olan yüzeyler) {lean="none: the proof uses the Riemann-Roch theorem and the Riemann sphere as a complex manifold, which Mathlib does not have"}
Kompakt bir $X$ Riemann yüzeyi için şu ifadeler denktir.

1. $X$'in cinsi $0$'dır.
2. $p \sim q$ olan farklı iki $p, q \in X$ noktası vardır.
3. $X$ üzerinde, mertebesi $1$ olan yalnız bir kutbu olan bir meromorf fonksiyon vardır.
4. $X$, $\mathbb{P}^1$'e biholomorftur.
:::

::: proof
*1'den 2 çıkar.* $p \neq q$ ve $D = p - q$ olsun. $0$ derecesi $2g - 2 = -2$'den büyüktür, dolayısıyla $l(p - q) = 1$'dir. Sıfırdan farklı bir $f \in L(p - q)$ için $\operatorname{div} f + p - q \geq 0$'dır. Bu efektif bölenin derecesi $0$'dır, dolayısıyla bölen $0$'dır ve $p - q = \operatorname{div}(1/f)$'dir. *2'den 3 çıkar.* Böleni $q - p$ olan bir fonksiyonun biricik kutbu $p$'dedir ve mertebesi $1$'dir. *3'ten 4 çıkar.* Bu, @cor:brc-simple-pole sonucudur. *4'ten 1 çıkar.* Biholomorf bir dönüşüm bir homeomorfizmadır ve $\mathbb{P}^1$ bir küredir.
:::

Demek ki kürenin, biholomorf dönüşümler farkıyla, yalnız bir karmaşık yapısı vardır. Bu, Bölüm 1'in bir sözüydü ve Kısım 4.7 bunu eşitsizlikten zaten bulmuştu.

## Cins 1

Cinsi $1$ olan bir yüzey üzerinde, @prop:rroc-large-degree önermesinin 1. maddesi, bir simit üzerindeki gibi, $\deg D \geq 1$ için $l(D) = \deg D$ olduğunu söyler. Bu, kafes ve $\wp$ fonksiyonu olmadan bir kübik denklem bulmaya yeter.

::: proposition prop:rroc-genus-one-cubic (Cins 1 ve düzlem kübikleri) {lean="none: the proof uses the Riemann-Roch theorem and the map of a linear system to projective space, which Mathlib does not have"}
$X$, cinsi $1$ olan kompakt bir Riemann yüzeyi ve $p \in X$ olsun. $p$'deki kutuplarının mertebeleri $2$ ve $3$ olan $x \in L(2p)$ ve $y \in L(3p)$ ile
$$ y^2 = x^3 + A x + B , $$ {#eq:rroc-cubic}
olan $A, B \in \mathbb{C}$ sayıları vardır; burada sağdaki polinomun kökleri birbirinden farklıdır. $x, y, 1$ fonksiyonları $L(3p)$'nin bir tabanını oluşturur ve $\varphi = (x : y : 1)$, $X$'in $\mathbb{P}^2$'ye bir gömmesidir. Görüntüsü, denklemi $Y^2 Z = X^3 + A X Z^2 + B Z^3$ olan $C$ pürüzsüz projektif düzlem eğrisidir ve $\varphi \colon X \to C$ biholomorftur.
:::

::: proof
*Adım 1. Denklem.* $n \geq 1$ için $l(np) = n$'dir. Demek ki $L(p) = \mathbb{C}$'dir, kutbunun mertebesi tam olarak $2$ olan bir $x \in L(2p)$ vardır ve kutbunun mertebesi tam olarak $3$ olan bir $y \in L(3p)$ vardır.
$$ 1, \ x, \ y, \ x^2, \ xy, \ x^3, \ y^2 $$ {#eq:rroc-seven}
fonksiyonlarının $p$'deki kutuplarının mertebeleri $0, 2, 3, 4, 5, 6, 6$'dır ve başka kutupları yoktur. Bunlar, boyutu $6$ olan $L(6p)$'nin yedi elemanıdır, dolayısıyla aşikâr olmayan bir doğrusal bağıntı vardır. İlk beşi ile son ikisinden birinin mertebeleri farklıdır, dolayısıyla bunlar bağımsızdır. O hâlde $y^2$ ile $x^3$'ün ikisi de bağıntıda geçer; katsayıları $a \neq 0$ ve $b \neq 0$ olsun. $x = -ab \, x_1$ ve $y = a b^2 \, y_1$ koyun. O zaman $a y^2 + b x^3 = a^3 b^4 (y_1^2 - x_1^3)$ olur. $a^3 b^4$'e böldükten sonra bağıntı şudur:
$$ y_1^2 + (c x_1 + e) \, y_1 = x_1^3 + (\text{derecesi en çok } 2 \text{ olan bir polinom, değişkeni } x_1) . $$
$y_2 = y_1 + \frac{1}{2}(c x_1 + e)$ fonksiyonu soldaki ikinci terimi yok eder ve sonra $x_1$'e eklenen bir sabit, $x_1^2$'li terimi yok eder. Yeni fonksiyonların kutuplarının mertebeleri önceki gibi $2$ ve $3$'tür. Onlara yine $x$ ve $y$ deriz ve bu, @eq:rroc-cubic denklemidir. Mertebeler $1, x, y$'nin bağımsız olduğunu gösterir, dolayısıyla bunlar $L(3p)$'nin bir tabanını oluşturur.

*Adım 2. Kökler birbirinden farklıdır.* Sağ tarafın $(x - a)^2 (x - b)$ olduğunu varsayın ve $w = y/(x - a)$ olsun. O zaman $w^2 = x - b$'nin biricik kutbu $p$'dedir ve mertebesi $2$'dir. Demek ki $w$'nin biricik kutbu $p$'dedir ve mertebesi $1$'dir. Bu, $L(p) = \mathbb{C}$ ile çelişir.

*Adım 3. Eğri pürüzsüzdür.* $F = Y^2 Z - X^3 - A X Z^2 - B Z^3$ olsun. $C$ üzerinde $Z = 0$ ise $X = 0$'dır ve $(0 : 1 : 0)$'da $F_Z = Y^2 \neq 0$'dır. $Z = 1$ ve $F_X = F_Y = 0$ olan bir noktada $Y = 0$ olurdu ve $X$, $X^3 + A X + B$'nin katlı bir kökü olurdu. Demek ki $C$ pürüzsüzdür. @prop:brc-plane-curve-genus gereğince bağlantılıdır.

*Adım 4. Dönüşüm bir gömmedir.* $\deg 3p = 3 = 2g + 1$ olduğundan $|3p|$ taban noktasızdır ve bütün $q, r \in X$ için $l(3p - q) = 2$ ve $l(3p - q - r) = 1$'dir. $q \neq r$ olsun. $L(3p - q)$'da olan, ama $L(3p - q - r)$'de olmayan bir $f = a_0 x + a_1 y + a_2$ seçin. $\operatorname{div} f + 3p$ böleni $q$'yu içerir ve $r$'yi içermez. @thm:divl-linear-system-map teoreminin 3. maddesi gereğince $a_0 X + a_1 Y + a_2 Z = 0$ doğrusu $\varphi(q)$'yu içerir, $\varphi(r)$'yi içermez. Demek ki $\varphi$ birebirdir. $r = q$ için, $L(3p - q)$'da olan, ama $L(3p - 2q)$'da olmayan bir $f$ seçin. $q$ yakınında, @thm:divl-linear-system-map içindeki gibi, $\varphi = (F_0 : F_1 : F_2)$ yazın. O zaman $a_0 F_0 + a_1 F_1 + a_2 F_2$'nin $q$'da basit bir sıfırı vardır. $F_k(q) \neq 0$ olsun. Bütün $F_j/F_k$ oranlarının $q$'daki türevi $0$ olsaydı, $\sum_j a_j F_j/F_k$'nin de türevi $0$ olurdu ve bu, sıfırın basit olmasına aykırıdır. Demek ki $\varphi$ bir daldırmadır.

*Adım 5. Görüntü $C$'dir.* @eq:rroc-cubic ve süreklilik gereğince $\varphi(X) \subseteq C$'dir. $C$'nin her noktasının yakınında iki koordinatın bir oranı bir haritadır, dolayısıyla $\varphi \colon X \to C$ holomorftur. Sabit değildir, dolayısıyla @prop:rsurf-onto gereğince örtendir. Birebir örten bir holomorf dönüşümün, @thm:rsurf-local-normal-form gereğince, holomorf bir tersi vardır.
:::

@fig:rroc-cubic dönüşümü gösterir. Bölüm 7 daha fazlasını ispatlar: cinsi $1$ olan her kompakt yüzey bir $\mathbb{C}/\Lambda$ simididir. Bir simit için önerme, sabit çarpanlar farkıyla, $\wp$ ile $\wp'$'nün denklemini yeniden verir.

::: figure fig:rroc-cubic {fig=g6-rroc-cubic width=0.95}
Kare simit için, $p = 0$ ile, @prop:rroc-genus-one-cubic önermesindeki $\varphi$ dönüşümü. (a) Bir temel karede, üzerlerinde $x$ ve $y$'nin gerçek olduğu iki kapalı eğri. Düz çizgi $p$'den geçer ve hem alt hem üst kenardır. Kesikli çizgi yarı yüksekliktedir. (b) Bunların $y^2 = x^3 - x$ içindeki görüntüleri. Düz eğri, $\varphi(p) = (0 : 1 : 0)$ noktası sonsuzda olan sınırsız daldır, kesikli eğri ise ovaldir.
:::

## Düzlem eğrileri

::: proposition prop:rroc-cubic-genus (Düzlem kübikleri küre değildir) {lean="none: the proof uses the description of the surfaces of genus 0, which rests on the Riemann-Roch theorem that Mathlib does not have"}
Her pürüzsüz projektif düzlem kübiğinin cinsi $1$'dir. $C$, derecesi $d \geq 3$ olan pürüzsüz bir projektif düzlem eğrisi olsun. O zaman $C$, $\mathbb{P}^1$'e biholomorf değildir ve her $\mathbb{P}^1 \to C$ holomorf dönüşümü sabittir.
:::

::: proof
@prop:brc-plane-curve-genus gereğince $C$'nin cinsi $g = (d - 1)(d - 2)/2$'dir. $d = 3$ için bu $1$'dir, $d \geq 3$ için ise en az $1$'dir. $f \colon \mathbb{P}^1 \to C$'nin holomorf olduğunu, sabit olmadığını ve derecesinin $n \geq 1$ olduğunu varsayın. @eq:brc-riemann-hurwitz ile verilen Riemann-Hurwitz formülü, $b \geq 0$ ile, $-2 = n(2g - 2) + b$ olduğunu söyler. Sağ taraf en az $0$'dır, bu bir çelişkidir. Biholomorf bir dönüşüm böyle bir $f$ olurdu.
:::

::: proposition prop:rroc-plane-differentials (Bir düzlem eğrisi üzerindeki bütün diferansiyeller) {lean="none: the proof uses the differentials on a smooth plane curve and the Riemann-Roch theorem, which Mathlib does not have"}
$C$, derecesi $d \geq 3$ ve afin denklemi $f(x, y) = 0$ olan pürüzsüz bir projektif düzlem eğrisi olsun. $C$ üzerindeki her holomorf diferansiyel, derecesi en çok $d - 3$ olan yalnız bir $P(x, y)$ polinomu için $P \, dx/f_y$'dir.
:::

::: proof
@thm:sdf-plane-curve-differentials gereğince bu diferansiyeller, $\Omega(C)$ içinde boyutu $(d - 1)(d - 2)/2$ olan bir uzay oluşturur. @prop:brc-plane-curve-genus gereğince bu sayı $C$'nin cinsidir ve @thm:hodg-dimension gereğince $\dim \Omega(C) = g$'dir.
:::

## Clifford teoremi

$0 \leq \deg D \leq 2g - 2$ aralığında $l(D)$ ve $l(K - D)$ terimlerinin ikisi de pozitif olabilir. Teorem yalnızca farklarını verir. Her biri için bir sınır, fonksiyonların çarpımlarından gelir.

::: lemma lem:rroc-products (Çarpımlar) {lean="none: the proof needs that l(D) is finite, which rests on the degree of a holomorphic map that Mathlib does not have"}
$A$ ve $B$, $X$ üzerinde $l(A) > 0$ ve $l(B) > 0$ olan bölenler olsun. O zaman $l(A) + l(B) \leq l(A + B) + 1$'dir.
:::

::: proof
$p \in X$ olsun. Meromorf fonksiyonlardan oluşan $a$ boyutlu bir uzayın sıfırdan farklı elemanlarının $p$'de tam olarak $a$ farklı mertebesi vardır. Çünkü iki elemanın mertebesi aynıysa bunların bir bileşiminin mertebesi daha yüksektir ya da bileşim $0$'dır. Demek ki mertebesi en az $m + 1$ olan elemanların, mertebesi en az $m$ olanlar içindeki koboyutu en çok $1$'dir. $s = l(A)$ ve $t = l(B)$ olmak üzere, $a_1 < \dots < a_s$, $L(A)$'daki, $b_1 < \dots < b_t$ ise $L(B)$'deki, $p$'deki mertebeler olsun. $L(A)$ ile $L(B)$'nin elemanlarının çarpımları $L(A + B)$'dedir. Mertebeleri arasında
$$ a_1 + b_1 < a_1 + b_2 < \dots < a_1 + b_t < a_2 + b_t < \dots < a_s + b_t , $$
bulunur ve bunlar $s + t - 1$ farklı sayıdır. Mertebeleri farklı olan fonksiyonlar bağımsızdır, dolayısıyla $l(A + B) \geq s + t - 1$'dir.
:::

::: proposition prop:rroc-clifford (Clifford teoremi) {lean="none: the proof uses the Riemann-Roch theorem, which Mathlib does not have"}
$D$, $X$ üzerinde $l(D) > 0$ ve $l(K - D) > 0$ olan bir bölen olsun. O zaman
$$ 2 (l(D) - 1) \leq \deg D . $$ {#eq:rroc-clifford}
:::

::: proof
$D$ ve $K - D$ için @lem:rroc-products gereğince $l(D) + l(K - D) \leq l(K) + 1 = g + 1$'dir. @thm:rroc-riemann-roch gereğince $l(D) - l(K - D) = \deg D + 1 - g$'dir. İkisinin toplamı $2 l(D) \leq \deg D + 2$'dir.
:::

Bu, **özel bölenler üzerine Clifford teoremi**dir (Clifford's theorem on special divisors). $l(K - D) > 0$ ise efektif bir $D$ bölenine *özel* denir. İki varsayım da gereklidir: büyük derece için $l(D)$, $\deg D$'nin yarısına değil, kendisine yakındır. $g = 0$ için ikisini de sağlayan bir $D$ yoktur, çünkü $l(D) > 0$ için $\deg D \geq 0$ gerekir ve $l(K - D) > 0$ için $\deg D \leq -2$ gerekir. $D = 0$ için ve $g \geq 1$ iken $D = K$ için @eq:rroc-clifford eşitsizliğinin iki tarafı eşittir. Eşitlik, $h$'nin köklerinin birbirinden farklı ve $\deg h = 2g + 1$ olduğu $y^2 = h(x)$ yüzeyi üzerinde $0 \leq k \leq g - 1$ olan $D = 2k \infty$ için de geçerlidir, çünkü $1, x, \dots, x^k$, $L(2k \infty)$'un bir tabanıdır (@prop:divl-hyperelliptic-basis). $D \not\sim 0$ ve $D \not\sim K$ için eşitliğin yalnızca hipereliptik yüzeyler üzerinde ortaya çıktığı, ispatlamadığımız ve kullanmadığımız bir olgudur. @fig:rroc-clifford teoremlerin izin verdiği değerleri gösterir.

::: figure fig:rroc-clifford {fig=g6-rroc-clifford width=0.8}
Cins $4$'te teoremlerin izin verdiği $(\deg D, l(D))$ ikilileri. Dolu noktalar $l(D) \geq 1$, $l(K - D) \geq 1$ ve sınırı üstteki düz çizgi olan @eq:rroc-clifford koşullarını sağlar. İçi boş noktalar, $l = \deg D + 1 - g$ kesikli doğrusu üzerindeki $l(K - D) = 0$ olan ikililer ile $l(D) = 0$ olan ikililerdir.
:::

::: check chk:rroc-consequences
1. $X$'te $p \neq q$ olsun. $l(K + p + q)$ ve $l(K + p)$'yi bulun ve $p$ ile $q$'da basit kutupları olan ve başka kutbu olmayan bir diferansiyelin var olduğunu çıkarın.
2. Cins $2$'de hangi $d$ dereceleri için $l(D)$, derecesi $d$ olan bütün $D$'ler için aynıdır ve bu değer nedir?
3. $g \geq 2$ ve $\deg D = 2$ ile $l(D) \geq 2$ olsun. Clifford teoremi $l(D)$ hakkında ne söyler?
:::
