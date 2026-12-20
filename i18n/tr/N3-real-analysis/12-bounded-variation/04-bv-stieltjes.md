---
title: Riemann-Stieltjes integrali
source: content/N3-real-analysis/12-bounded-variation/04-bv-stieltjes.md
source_hash: "66e1c8a5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Riemann toplamı, $f(t_i)$ değerini parçanın $x_i - x_{i-1}$ uzunluğuyla ağırlıklandırır. Thomas Stieltjes ise onu, doğru üzerindeki bir kütle dağılımının parçaya koyduğu $\alpha(x_i) - \alpha(x_{i-1})$ kütlesiyle ağırlıklandırdı. Burada $\alpha(x)$, $x$'in solundaki kütledir. Aynı fikir toplamları, sıradan integralleri ve ikisinin karışımlarını kapsar.

## Toplamlar ve integraller

::: definition def:bv-rs-sum (Riemann-Stieltjes toplamı)
$f, \alpha \colon [a, b] \to \mathbb{R}$ olsun ve $P = \{x_0, \dots, x_m\}$, @def:riemann-sum içindeki gibi $t_i \in [x_{i-1}, x_i]$ etiketli, $[a, b]$ aralığının bir bölüntüsü olsun. $f$'nin $\alpha$'ya göre **Riemann-Stieltjes toplamı** (Riemann-Stieltjes sum) şudur:
$$ S(f, \alpha, P, t) = \sum_{i = 1}^{m} f(t_i) \, \big( \alpha(x_i) - \alpha(x_{i-1}) \big) . $$
$\alpha$ fonksiyonuna **integratör** (integrator) denir. $\Delta \alpha_i = \alpha(x_i) - \alpha(x_{i-1})$ yazarız.
:::

::: lean def:bv-rs-sum
:::

::: definition def:bv-rs-integral (Riemann-Stieltjes integrali)
Şu özelliği olan bir $I$ sayısı varsa $f$ fonksiyonu $[a, b]$ üzerinde $\alpha$'ya göre Riemann-Stieltjes integrallenebilirdir: her $\varepsilon > 0$ için öyle bir $\delta > 0$ vardır ki
$$ |S(f, \alpha, P, t) - I| < \varepsilon $$
eşitsizliği, $\operatorname{mesh}(P) < \delta$ olan her $P$ bölüntüsü (@def:mesh) ve etiketlerin her seçimi için sağlanır. $I$ sayısına **Riemann-Stieltjes integrali** (Riemann-Stieltjes integral) denir ve bu sayı $\int_a^b f \, d\alpha$ ile gösterilir.
:::

::: lean def:bv-rs-integral
:::

Limit, diziler için olduğu gibi tektir. $\alpha(x) = x$ için toplamlar Riemann toplamlarıdır ve @thm:riemann-sums-converge gereğince integral, N1'deki Riemann integralidir. Toplamlar hem $f$'de hem $\alpha$'da doğrusaldır. Bu yüzden $\int f \, d\alpha$ ve $\int g \, d\alpha$ varsa $\int (f + g) \, d\alpha$ da vardır ve ikisinin toplamına eşittir. Aynısı sabitle çarpmalar ve integratörlerin toplamları için de geçerlidir. Sabit bir integratör $0$ integralini verir.

Aralarında [@rudin1976, Bölüm 6] de bulunan bazı kitaplar, bölüntülerin inceleşmesini incelik yerine inceltmeyle tanımlar. $f$ sürekli olduğunda iki tanım aynı integrali verir; bu bölümün ana durumu budur. $f$ ve $\alpha$ aynı noktada sıçrıyorsa tanımlar birbirinden ayrılır (@exr:bv-common-discontinuity).

## Basamak integratörler

$\alpha$ bir aralıkta sabitse, o aralığın içindeki parçalar hiçbir katkı yapmaz. Yalnızca $\alpha$'nın değiştiği yerler sayılır. Bir basamak fonksiyonu $\alpha$ için bunlar sıçramalarıdır ve integral sonlu bir toplama dönüşür (@fig:bv-rs-sum).

::: figure fig:bv-rs-sum {fig=n3-bv-rs-sum width=0.9}
$[0, 3.5]$ üzerinde $f(x) = 1 + x^2/4$ fonksiyonunun $\alpha(x) = \lfloor x \rfloor$ integratörüyle Riemann-Stieltjes toplamı. Bölüntünün inceliği $0.25$, etiketler orta noktalardır. (a) $f$'nin grafiği ve etiketler; yalnızca $\alpha$'nın bir sıçramasında biten üç parçada $\Delta\alpha_i \ne 0$ olur. (b) İntegratör; $1$, $2$ ve $3$ noktalarında $1$ büyüklüğünde sıçramaları vardır. Toplam $f(0.875) + f(1.875) + f(2.875) = 6.14$ eder ve integral olan $f(1) + f(2) + f(3) = 6.5$ değerine yakındır.
:::

::: proposition prop:bv-step-integrator (Basamak integratörler)
$a = c_0 < c_1 < \dots < c_k = b$ olsun ve $\alpha$, her $(c_{j-1}, c_j)$ açık aralığında sabit olsun. $f$, $[a, b]$ üzerinde sınırlı ve her $c_j$ noktasında sürekli olsun. O zaman şu eşitlik geçerlidir:
$$ \int_a^b f \, d\alpha = \sum_{j = 0}^{k} f(c_j) \, \big( \alpha(c_j^+) - \alpha(c_j^-) \big) , $$ {#eq:bv-step-integrator}
burada $\alpha(a^-) = \alpha(a)$ ve $\alpha(b^+) = \alpha(b)$ kabul edilir.
:::

::: proof
$J_j = \alpha(c_j^+) - \alpha(c_j^-)$ ve $V = \sum_j \big( |\alpha(c_j) - \alpha(c_j^-)| + |\alpha(c_j^+) - \alpha(c_j)| \big)$ yazalım. $\varepsilon > 0$ olsun. $\delta > 0$ sayısını, her $c_j - c_{j-1}$ boşluğunun yarısından küçük ve her $j$ için $|t - c_j| < 2\delta$ iken $|f(t) - f(c_j)| < \varepsilon$ olacak biçimde seçelim. $P$ bölüntüsünün inceliği $\delta$'dan küçük olsun. Hiçbir $c_j$ içermeyen bir $[x_{i-1}, x_i]$ parçası bir $(c_{j-1}, c_j)$ aralığının içinde kalır, dolayısıyla $\Delta \alpha_i = 0$ olur. Boşluklar $2\delta$'dan büyük olduğu için diğer her parça tek bir $c_j$ içerir. $c_j$'yi içeren parçalar bir ya da iki komşu parçadır ve birleşimleri $u < c_j < w$ olan bir $[u, w]$ aralığıdır; yalnızca $c_0$ için $u = a$, $c_k$ için $w = b$ olur. $\alpha$, $(c_{j-1}, c_j)$ ve $(c_j, c_{j+1})$ aralıklarında sabit olduğundan bu parçaların $\Delta \alpha_i$ değerlerinin toplamı $\alpha(w) - \alpha(u) = J_j$ olur. Bu parçaların etiketleri $c_j$'ye $\delta$'dan daha yakındır. Böylece şu eşitsizlik elde edilir:
$$ \Big| S(f, \alpha, P, t) - \sum_{j} f(c_j) J_j \Big| \le \sum_j \sum_{[x_{i-1}, x_i] \ni c_j} |f(t_i) - f(c_j)| \, |\Delta \alpha_i| \le \varepsilon V . $$
Burada $c_j$ noktasındaki parçalar üzerinden alınan $\sum |\Delta \alpha_i|$, $V$'nin $c_j$'ye ait teriminden büyük değildir, çünkü bu parçalar $\alpha$'yı yalnızca $c_j$'de değiştirir.
:::

Örneğin $\lfloor x \rfloor$ her tam sayıda $1$ sıçrar, dolayısıyla her sürekli $f$ için şu eşitlik geçerlidir:
$$ \int_0^N f(x) \, d\lfloor x \rfloor = \sum_{n = 1}^{N} f(n) . $$ {#eq:bv-floor-sum}
Bir toplam, bir Riemann-Stieltjes integralidir ve @sec:bv-uses bunu toplamları integrallere çevirmek için kullanır.

## Pürüzsüz integratörler

::: proposition prop:bv-smooth-integrator (Pürüzsüz integratörler)
$\alpha$, $[a, b]$ üzerinde sürekli bir türeve sahip olsun ve $f$, $[a, b]$ üzerinde Riemann integrallenebilir olsun. O zaman $\int_a^b f \, d\alpha$ vardır ve şu eşitlik geçerlidir:
$$ \int_a^b f \, d\alpha = \int_a^b f(x) \, \alpha'(x) \, dx . $$ {#eq:bv-smooth-integrator}
:::

::: proof
$|f| \le B$ olsun. Ortalama değer teoremi gereğince bir $s_i \in (x_{i-1}, x_i)$ için $\Delta \alpha_i = \alpha'(s_i) \Delta x_i$ olur. Böylece şu eşitsizlik elde edilir:
$$ \Big| S(f, \alpha, P, t) - \sum_{i} f(t_i) \alpha'(t_i) \Delta x_i \Big| \le B \sum_i |\alpha'(s_i) - \alpha'(t_i)| \, \Delta x_i \le B \, \omega(\operatorname{mesh}(P)) (b - a) , $$
burada $\omega(\delta)$, $|u - v| \le \delta$ üzerinden $|\alpha'(u) - \alpha'(v)|$ değerlerinin supremumudur. $\alpha'$ düzgün sürekli olduğundan $\omega(\delta)$, $\delta$ ile birlikte $0$'a yakınsar. $f \alpha'$ çarpımı integrallenebilirdir (@exr:ri-product) ve ikinci toplam onun Riemann toplamıdır; bu toplam @thm:riemann-sums-converge gereğince $\int_a^b f \alpha'$ değerine yakınsar.
:::

Örneğin $\int_0^1 x \, d(x^2) = \int_0^1 2 x^2 \, dx = \frac23$ olur. Bir basamak fonksiyonu ile pürüzsüz bir fonksiyonun toplamı olan bir integratör, $\alpha$'daki doğrusallık sayesinde iki cevabın toplamını verir.

## Üst ve alt toplamlar

Artan bir integratör için $\Delta \alpha_i$ ağırlıkları negatif değildir ve N1'deki Darboux yöntemi çalışır. $f$ sınırlı olsun ve $M_i$ ile $m_i$, $f$'nin $[x_{i-1}, x_i]$ üzerindeki supremumu ve infimumu olsun. Üst ve alt toplamlar şunlardır:
$$ U(f, \alpha, P) = \sum_i M_i \, \Delta \alpha_i , \qquad L(f, \alpha, P) = \sum_i m_i \, \Delta \alpha_i . $$
Etiketlerin her seçimi için $L(f, \alpha, P) \le S(f, \alpha, P, t) \le U(f, \alpha, P)$ olur.

::: lemma lem:bv-darboux (Artan integratör için inceltme)
$\alpha$ artan olsun ve $Q$, $P$'nin bir inceltmesi olsun. O zaman şu eşitsizlikler geçerlidir:
$$ L(f, \alpha, P) \le L(f, \alpha, Q) \le U(f, \alpha, Q) \le U(f, \alpha, P) . $$
Dolayısıyla herhangi iki $P_1$ ve $P_2$ bölüntüsü için $L(f, \alpha, P_1) \le U(f, \alpha, P_2)$ olur.
:::

::: proof
@lem:ri-refinement ispatı, $\Delta x_i$ yerine $\Delta \alpha_i \ge 0$ konarak aynen uygulanır. Tek bir $y$ noktası $[x_{i-1}, x_i]$ aralığını bölüyorsa $M_i \Delta \alpha_i = M_i (\alpha(y) - \alpha(x_{i-1})) + M_i (\alpha(x_i) - \alpha(y))$ olur ve iki yarıdaki supremumlar $M_i$'den büyük değildir. Son iddia için iki toplamı da $P_1 \cup P_2$ bölüntüsünün toplamlarıyla karşılaştırın.
:::

::: proposition prop:bv-darboux-criterion (Varlık için bir ölçüt)
$\alpha$ artan, $f$ ise $[a, b]$ üzerinde sınırlı olsun. $\operatorname{mesh}(P) \to 0$ iken $U(f, \alpha, P) - L(f, \alpha, P) \to 0$ ise $\int_a^b f \, d\alpha$ vardır ve her etiketli bölüntü için şu eşitsizlik geçerlidir:
$$ |S(f, \alpha, P, t) - \textstyle\int_a^b f \, d\alpha| \le U(f, \alpha, P) - L(f, \alpha, P) $$
:::

::: proof
@lem:bv-darboux gereğince alt toplamların supremumu olan $I$, her üst toplamdan büyük değildir. Böylece $I$ ve $S(f, \alpha, P, t)$ her ikisi de $[L(f, \alpha, P), U(f, \alpha, P)]$ aralığında yer alır. Aralarındaki uzaklık bu aralığın uzunluğundan büyük değildir ve bu uzunluk incelikle birlikte $0$'a yakınsar.
:::

## Toplamları hesaplamak

::: algorithm alg:bv-rs-sum (Bir Riemann-Stieltjes toplamı)
1. girdi: $f$, $\alpha$, bir $x_0 < \dots < x_m$ bölüntüsü ve $t_1, \dots, t_m$ etiketleri
2. $S = 0$ ve $A = \alpha(x_0)$ olsun
3. $i = 1, \dots, m$ için:
4. | $A' = \alpha(x_i)$ olsun
5. | $S = S + f(t_i)(A' - A)$ ve $A = A'$ olsun
6. $S$ değerini döndürün
:::

`stieltjes` programı algoritmayı izler ve her etiketin kendi parçasında olup olmadığını kontrol eder. 2'den 5'e kadar olan adımlar şu satırlardır.

```go file=examples/N3/stieltjes/stieltjes.go region=rs-sum
s := 0.0
prev := alpha(x[0])
for i, ti := range t {
    if ti < x[i] || ti > x[i+1] {
        return 0, ErrTags
    }
    cur := alpha(x[i+1])
    s += f(ti) * (cur - prev)
    prev = cur
}
```

$[0, 3]$ üzerinde $f(x) = x^2$ ve $\alpha(x) = \lfloor x \rfloor$ için @eq:bv-floor-sum, $1 + 4 + 9 = 14$ verir. Program, $n$ eşit parça ve orta nokta etiketleriyle $n = 300$ için $13.94$, $n = 3000$ için $13.994$ verir. Etiketler her sıçramayı $h = 3/n$ uzunluğundaki bir parçanın yarısı kadar ıskalar, bu yüzden hata yaklaşık $(1 + 2 + 3) h = 18/n$ olur.

::: check chk:bv-stieltjes
1. $[0, 1)$ üzerinde $\alpha = 0$ ve $[1, 2]$ üzerinde $\alpha = 1$ için $\int_0^2 x \, d\alpha$ değerini hesaplayın.
2. $\int_0^{\pi/2} \cos x \, d(\sin x)$ değerini hesaplayın.
3. $\alpha$ artan olsun. $\int_a^b 1 \, d\alpha = \alpha(b) - \alpha(a)$ olduğunu gösterin.
:::
