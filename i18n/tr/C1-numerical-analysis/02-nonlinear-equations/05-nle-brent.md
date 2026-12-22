---
title: Güvenli ve hızlı
source: content/C1-numerical-analysis/02-nonlinear-equations/05-nle-brent.md
source_hash: "0cea0dc9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İkiye bölme yöntemi her zaman yakınsar ve her adımda bir ikili basamak kazandırır. Newton yöntemi ve kiriş yöntemi basit bir kökün yakınında hızlı yakınsar. Ama kötü bir başlangıç noktasından başarısız olabilirler: $f(x) = x^{1/3}$ için Newton adımı $x - 3x = -2x$ olur ve bu, kökten olan uzaklığı her adımda iki katına çıkarır. İyi bir program kökün yakınında kiriş yöntemi kadar hızlı olmalı ve hiçbir zaman ikiye bölme yönteminden çok daha yavaş olmamalıdır. Bu kısım böyle bir yöntem kurar.

## Ters ikinci dereceden interpolasyon

Üç nokta, iki noktadan daha fazla bilgi verir. Bu noktalardan geçen bir $y = Q(x)$ parabolü uydurmak ve $Q(x) = 0$ denklemini çözmek bir karekök gerektirir ve sıfır, bir ya da iki kök verir. Bu yüzden iyi bir adım için bir karşı örnektir. Bunun yerine $x$'i $y$'nin fonksiyonu olarak uydurun.

$a, b, c$, değerleri $f_a, f_b, f_c$ birbirinden farklı olan üç nokta olsun. Bu durumda **ters ikinci dereceden interpolasyon** (inverse quadratic interpolation), $q(f_a) = a$, $q(f_b) = b$, $q(f_c) = c$ koşullarını sağlayan 2. dereceden $x = q(y)$ interpolasyon polinomunu alır ve yeni nokta olarak $q(0)$'ı kullanır. Lagrange formülü şunu verir:
$$ q(0) = \frac{a f_b f_c}{(f_a - f_b)(f_a - f_c)} + \frac{b f_a f_c}{(f_b - f_a)(f_b - f_c)} + \frac{c f_a f_b}{(f_c - f_a)(f_c - f_b)} . $$ {#eq:nle-iqi}
Basit bir kökün yakınında yöntemin mertebesi $1.839$'dur. Bu sayı $q^3 = q^2 + q + 1$ denkleminin gerçek köküdür [@brent1973]. @fig:nle-brent içindeki resim bir adımı gösterir.

::: figure fig:nle-brent {fig=c1-nle-brent width=0.85}
$x^3 - 2x - 5$ için $x = 1.5$, $2.5$ ve $3$ noktalarından geçen ters ikinci dereceden interpolasyonun bir adımı. Kesikli çizgiyle gösterilen yan yatmış $x = q(y)$ parabolü ekseni $2.013$ noktasında keser. İlk iki noktadan geçen kiriş $1.951$ verir ve bunun köke uzaklığı, parabolün verdiği noktanınkinin $1.8$ katıdır.
:::

## Brent yöntemi

Üç nokta tutan şu yönteme **Brent yöntemi** (Brent's method) denir: şimdiye kadarki en iyi nokta olan $b$; bir önceki $b$ olan $a$; ve $f(b) f(c) < 0$ olacak biçimde seçilen $c$. Böylece $b$ ile $c$ arasında bir kök bulunur. Her adım şunları yapar [@brent1973, Bölüm 4].

1. $\lvert f(c) \rvert < \lvert f(b) \rvert$ ise $b$ ile $c$'nin yerini değiştirin, böylece $b$ en iyi nokta olur.
2. $\lvert c - b \rvert / 2 \le \tau = 4u \lvert b \rvert + t$ ise ya da $f(b) = 0$ ise durun. Burada $t$, kullanıcının verdiği toleranstır.
3. $b$'den bir deneme adımı atın: $a \ne c$ ise $a, b, c$ noktalarından geçen @eq:nle-iqi ile, değilse $a$ ve $b$ noktalarından geçen kirişle.
4. Deneme noktası $b$'den $c$'ye giden yolun $3/4$ kadarının içinde kalıyorsa ve adım, sondan bir önceki adımın yarısından küçükse bu noktayı kabul edin. Değilse $b$ ile $c$'nin orta noktasını alın.
5. $b$'yi $a$'ya, yeni noktayı $b$'ye taşıyın; adım en az $\tau$ olsun. $c$ olarak, $f$'nin ters işaretli olduğu eski bir noktayı tutun.

4\. adım adımların küçülmesini zorunlu kılar, 5. adım ise kök aralığını korur. `brent.go` dosyasındaki `Brent` Go fonksiyonu Brent'in `zero` yordamını izler [@brent1971]. $[2, 3]$ aralığında ve $t = 0$ ile $x^3 - 2x - 5$ için, her adımın türünü, yeni noktayı ve hatasını, sonra da sonucu yazdırır:

```text
1 secant            2.0588235294117645 -3.57e-02
2 inverse quadratic 2.0956589322913497  1.11e-03
3 secant            2.094528891117347 -2.26e-05
4 secant            2.0945514674640098 -1.41e-08
5 inverse quadratic 2.094551481542327  4.44e-16
6 secant            2.0945514815423261 -4.44e-16
2.094551481542327
```

Altı adımdan sonra kök aralığı, $p$'nin iki yanındaki kayan noktalı sayıları içerir ve sonuç $p$'den bir son basamak birimi uzaktadır. Hiçbir ikiye bölme adımı gerekmedi. Brent, yönteminin her zaman yakınsadığını ve en fazla yaklaşık $N^2$ tane $f$ değerine ihtiyaç duyduğunu ispatladı. Burada $N$, ikiye bölme yönteminin aynı tolerans için gereksindiği sayıdır [@brent1973, Bölüm 4]. İspat 4. adımdaki küçülen adımları kullanır; @exr:nle-brent-guarantee alıştırmasına bakın. Kolay fonksiyonlarda yöntem kiriş yöntemi kadar hızlıdır ve @fig:nle-orders içindeki resim onu süperlineer yöntemler arasına yerleştirir.

Newton yönteminin başarısız olduğu $(x - 10^{-3})^{1/3}$ fonksiyonunda, $[-1, 7]$ aralığında ve $t = 10^{-12}$ ile Brent yöntemi 31 adıma, ikiye bölme yöntemi 43 adıma ihtiyaç duyar. Bir Go testi, bu fonksiyonda Brent yönteminin hiçbir zaman ikiye bölme yönteminin adım sayısının üç katından fazlasına ihtiyaç duymadığını kontrol eder.

::: pitfall pit:nle-no-bracket
Brent yöntemi bir işaret değişimi ister. $(x - 1)^2$ fonksiyonunun çift katlı kökünü bulamaz. Tek sayıda kök içeren bir $[a, b]$ aralığında köklerden birini bulur, ama seçtiğiniz kökü değil.
:::

::: check chk:nle-brent
1. $x = 0, 1, 2$ noktaları ve $-1, 1, 5$ değerleri için @eq:nle-iqi ile $q(0)$'ı bulun.
2. $a$ ve $b$ köke daha yakın olsa bile Brent yöntemi neden $c$ noktasını tutar?
3. 3\. adım ne zaman ters ikinci dereceden interpolasyondan kiriş adımına geri döner?
:::
