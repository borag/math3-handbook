---
title: Varlık ve özellikler
source: content/N3-real-analysis/12-bounded-variation/05-bv-existence.md
source_hash: "a3447ad3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir basamak integratörü, $f$ fonksiyonunun integratörün sıçrama noktalarında sürekli olmasını gerektirir. Pürüzsüz bir integratör ise Riemann integrallenebilir her $f$ ile çalışır. Genel bir integratörde $\alpha$'dan daha azını, $f$'den daha fazlasını isteriz: $\alpha$ sınırlı değişimli, $f$ sürekli olsun. Bölümün geri kalanı bu ikili üzerine kuruludur.

## Varlık

::: theorem thm:bv-rs-exists (İntegralin varlığı)
$f$, $[a, b]$ üzerinde sürekli olsun ve $\alpha \in BV[a, b]$ olsun. O zaman $\int_a^b f \, d\alpha$ vardır.
:::

::: proof
Önce $\alpha$ artan olsun. $\omega(\delta)$, $|u - v| \le \delta$ üzerinden $|f(u) - f(v)|$ değerlerinin supremumu olsun. Bu sayı, @thm:mcont-heine-cantor gereğince $\delta$ ile birlikte $0$'a yakınsar. Uzunluğu en çok $\delta$ olan bir parçada $M_i - m_i \le \omega(\delta)$ olur, dolayısıyla şu eşitsizlik geçerlidir:
$$ U(f, \alpha, P) - L(f, \alpha, P) = \sum_i (M_i - m_i) \Delta \alpha_i \le \omega(\operatorname{mesh}(P)) \big( \alpha(b) - \alpha(a) \big) . $$
Bu, incelikle birlikte $0$'a yakınsar ve @prop:bv-darboux-criterion integrali verir. $\alpha \in BV[a, b]$ için @thm:bv-jordan, $\alpha = \alpha(a) + p - n$ yazımını verir. Burada $p$ ve $n$ artandır. $p$'ye ve $n$'ye göre integraller vardır, sabit bir integratör $0$ verir ve toplamlar integratörde doğrusaldır. Böylece $\int f \, d\alpha = \int f \, dp - \int f \, dn$ vardır.
:::

İspat, artan bir $\alpha$ için daha fazlasını verir: etiketler ne olursa olsun, toplamların integrale uzaklığı en çok $\omega(\operatorname{mesh}(P)) (\alpha(b) - \alpha(a))$ olur.

## Sınırlar ve fonksiyonel olarak integral

::: proposition prop:bv-rs-bound (İntegral için sınırlar)
$f$ ve $g$, $[a, b]$ üzerinde sürekli olsun ve $\alpha \in BV[a, b]$ olsun.

1. $\big| \int_a^b f \, d\alpha \big| \le \lVert f \rVert_\infty \, V_a^b(\alpha)$.
2. $\alpha$ artan ve $f \le g$ ise $\int_a^b f \, d\alpha \le \int_a^b g \, d\alpha$ olur.
3. $\alpha$ artan ise $\int_a^b f \, d\alpha = f(\xi) \big( \alpha(b) - \alpha(a) \big)$ olacak şekilde bir $\xi \in [a, b]$ vardır.
:::

::: proof
1. Her toplam $|S(f, \alpha, P, t)| \le \sum |f(t_i)| \, |\Delta \alpha_i| \le \lVert f \rVert_\infty V(\alpha, P) \le \lVert f \rVert_\infty V_a^b(\alpha)$ eşitsizliğini sağlar. Limit de sağlar.
2. Artan bir $\alpha$'ya göre $g - f \ge 0$ fonksiyonunun toplamları negatif değildir. Limitleri de negatif değildir.
3. $m$ ve $M$, $f$'nin minimumu ve maksimumu olsun. Madde 2 gereğince $\int f \, d\alpha$, $m (\alpha(b) - \alpha(a))$ ile $M (\alpha(b) - \alpha(a))$ arasındadır. $\alpha(b) = \alpha(a)$ ise her $\xi$ işe yarar. Değilse $\int f \, d\alpha / (\alpha(b) - \alpha(a))$ oranı $[m, M]$ içindedir ve ara değer teoremi $\xi$'yi verir.
:::

Madde 1 şunu söyler: sabit bir $\alpha \in BV[a, b]$ için şu dönüşüm
$$ \Lambda_\alpha(f) = \int_a^b f \, d\alpha $$ {#eq:bv-functional}
maksimum normlu $C[a, b]$ uzayından $\mathbb{R}$'ye giden sınırlı bir doğrusal dönüşümdür ve @def:nsp-operator-norm anlamında $\lVert \Lambda_\alpha \rVert \le V_a^b(\alpha)$ olur. Sınırlı bir doğrusal dönüşüm süreklidir, dolayısıyla $f_n$, $f$'ye düzgün yakınsarsa $\int f_n \, d\alpha \to \int f \, d\alpha$ olur. @sec:bv-riesz, $C[a, b]$ üzerindeki her sınırlı doğrusal fonksiyonelin bu biçimde olduğunu gösterir.

::: proposition prop:bv-rs-additive (Aralıklar üzerinde toplamsallık)
$f$ sürekli ve $\alpha \in BV[a, b]$ olsun, ayrıca $a < c < b$ olsun. O zaman şu eşitlik geçerlidir:
$$ \int_a^b f \, d\alpha = \int_a^c f \, d\alpha + \int_c^b f \, d\alpha . $$
:::

::: proof
@prop:bv-additive gereğince $\alpha$, $[a, c]$ ve $[c, b]$ üzerinde sınırlı değişimlidir. Bu yüzden üç integral de @thm:bv-rs-exists gereğince vardır. $[a, b]$ aralığının $c$'yi içeren, etiketleri herhangi olan ve inceliği $0$'a yakınsayan $P$ bölüntülerini alalım. Her $S(f, \alpha, P, t)$ toplamı, $[a, c]$ üzerindeki bir Riemann-Stieltjes toplamı ile $[c, b]$ üzerindeki bir toplamın toplamıdır ve ikisinde de incelik sınırı aynıdır. Limite geçelim.
:::

## Kısmi integrasyon

::: theorem thm:bv-parts (Kısmi integrasyon)
$f, \alpha \colon [a, b] \to \mathbb{R}$ olsun. $\int_a^b f \, d\alpha$ varsa $\int_a^b \alpha \, df$ de vardır ve şu eşitlik geçerlidir:
$$ \int_a^b f \, d\alpha + \int_a^b \alpha \, df = f(b) \alpha(b) - f(a) \alpha(a) . $$ {#eq:bv-parts}
:::

::: proof
$P = \{x_0, \dots, x_m\}$ ve etiketleri $t_i$ olsun. $t_0 = a$ ve $t_{m+1} = b$ alalım. $S(\alpha, f, P, t) = \sum_{i = 1}^{m} \alpha(t_i) \big( f(x_i) - f(x_{i-1}) \big)$ toplamının terimlerini $f(x_i)$ değerlerine göre toplarız. Bu, bir kısmi toplamadır:
$$ f(b) \alpha(b) - f(a) \alpha(a) - S(\alpha, f, P, t) = \sum_{i = 0}^{m} f(x_i) \big( \alpha(t_{i+1}) - \alpha(t_i) \big) . $$
Bunu kontrol etmek için $f(x_0) = f(a)$ ve $f(x_m) = f(b)$ olduğuna dikkat edin ve her $f(x_i)$'nin katsayısını iki tarafta karşılaştırın. Tekrarlanan noktaları, yani sıfır terim veren noktaları atarsak $a = t_0 \le t_1 \le \dots \le t_{m+1} = b$ noktaları $[a, b]$ aralığının bir $Q$ bölüntüsünü oluşturur. $x_i$ noktası $[t_i, t_{i+1}]$ içindedir, yani bir etikettir ve sağ taraf $S(f, \alpha, Q, x)$ olur. $1 \le i \le m - 1$ için $t_{i+1} - t_i \le x_{i+1} - x_{i-1}$, ayrıca $t_1 - t_0 \le x_1 - x_0$ ve $t_{m+1} - t_m \le x_m - x_{m-1}$ olduğundan $Q$'nun inceliği $P$'nin inceliğinin en çok iki katıdır. $P$'nin inceliği $0$'a yakınsarken $Q$'nunki de yakınsar ve sağ taraf $\int f \, d\alpha$ integraline yakınsar. Böylece $S(\alpha, f, P, t)$ toplamları $f(b) \alpha(b) - f(a) \alpha(a) - \int f \, d\alpha$ değerine yakınsar.
:::

$f(a) = \alpha(a) = 0$ olan artan $f$ ve $\alpha$ için formül alanlarla ilgili bir ifadedir (@fig:bv-parts). $t \mapsto (\alpha(t), f(t))$ eğrisi $[0, \alpha(b)] \times [0, f(b)]$ dikdörtgenini iki parçaya böler. Eğrinin altındaki parçanın alanı $\int f \, d\alpha$, solundaki parçanın alanı $\int \alpha \, df$ olur.

::: figure fig:bv-parts {fig=n3-bv-parts width=0.6}
$t \in [0, 2]$ için, $\alpha(t) = 2t - t^2/2$ ve $f(t) = t^2/2 + t/4$ olan $t \mapsto (\alpha(t), f(t))$ eğrisi. Eğrinin altındaki bölgenin alanı $\int_0^2 f \, d\alpha = 1$, solundaki bölgenin alanı $\int_0^2 \alpha \, df = 4$'tür. İkisi birlikte alanı $\alpha(2) f(2) = 2 \cdot 2.5 = 5$ olan dikdörtgeni doldurur.
:::

@thm:bv-rs-exists ile birlikte teorem, varlığın ikinci bir durumunu verir: $f$ sınırlı değişimli ve $\alpha$ sürekli ise $\int f \, d\alpha$ vardır. Pürüzsüz $f$ ve $\alpha$ için @prop:bv-smooth-integrator, @eq:bv-parts eşitliğini N1'deki kısmi integrasyona (@thm:integration-by-parts) dönüştürür.

## Değişken değiştirme

::: proposition prop:bv-change-variables (Değişken değiştirme)
$\varphi \colon [c, d] \to [a, b]$ sürekli, kesin artan ve örten olsun. $\int_a^b f \, d\alpha$ varsa şu eşitlik geçerlidir:
$$ \int_c^d (f \circ \varphi) \, d(\alpha \circ \varphi) = \int_a^b f \, d\alpha . $$
:::

::: proof
$[c, d]$ aralığının, etiketleri $\tau_i$ olan etiketli bir $s_0 < \dots < s_m$ bölüntüsü, $[a, b]$ aralığının $t_i = \varphi(\tau_i)$ etiketli $x_i = \varphi(s_i)$ bölüntüsüne gider. İki Riemann-Stieltjes toplamı terim terim eşittir. $\varphi$ düzgün sürekli olduğundan, $s$'nin inceliği $0$'a yakınsarken görüntünün inceliği de $0$'a yakınsar. Böylece $[c, d]$ üzerindeki toplamlar $\int_a^b f \, d\alpha$ integraline yakınsar.
:::

Bir integratör bir parametreye bağlı değildir. Yalnızca noktaların sırası ve $\alpha$'nın değerleri önemlidir; artan bir değişken değiştirme hiçbir şeyi değiştirmez.

::: check chk:bv-existence
1. @eq:bv-parts eşitliğini kullanarak @eq:bv-floor-sum eşitliğinden $\int_0^3 \lfloor x \rfloor \, dx$ değerini hesaplayın.
2. $\alpha$, $[0, 1]$ üzerinde artan olsun ve $\alpha(1) - \alpha(0) = 2$ olsun. $\big| \int_0^1 \sin(e^x) \, d\alpha \big| \le 2$ olduğunu gösterin.
3. @prop:bv-rs-additive ve @prop:bv-smooth-integrator ile $\int_{-1}^{1} x \, d|x| = 1$ olduğunu gösterin ve cevabı @eq:bv-parts ile kontrol edin.
:::
