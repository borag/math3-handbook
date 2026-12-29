---
title: Üç parametreli toplamlar ve hesap
source: content/N23-special-functions-asymptotics-approximation/07-hypergeometric-functions/09-hygf-saalschutz.md
source_hash: "641136b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Daha çok parametre

::: definition def:hygf-general (Genelleştirilmiş hipergeometrik seri) {lean="none: Mathlib has the series divided by gamma factors as Complex.regularizedHGFun; the tie comes with the Lean file of the volume"}
$p, q \ge 0$ olsun ve hiçbir $c_j$, $\{0, -1, -2, \dots\}$ içinde olmasın. O zaman **genelleştirilmiş hipergeometrik seri** (generalized hypergeometric series) şudur:
$$ {}_pF_q(a_1, \dots, a_p; c_1, \dots, c_q; z) = \sum_{n=0}^{\infty} \frac{(a_1)_n \cdots (a_p)_n}{(c_1)_n \cdots (c_q)_n \, n!} \, z^n $$ {#eq:hygf-general}
Burada $z$, serinin yakınsadığı herhangi bir sayıdır.
:::

Demek ki $F = {}_2F_1$ ve $M = {}_1F_1$'dir. Oran testi gereğince seri, $p \le q$ ise bütün $z$'ler için, $p = q + 1$ ise $|z| < 1$ için yakınsar. $p > q + 1$ ise, sona ermediği sürece yalnızca 0'da yakınsar. Bir $a_j = -n$, $\le 0$ olan bir tam sayıysa toplam $n$ indisinde sona erer ve o zaman $\{0, -1, \dots, -(n - 1)\}$ içinde olmayan her $c_j$'ye izin veririz. @sec:hygf-transformations kısmındaki yöntem, iki terimin oranının $k$'nin rasyonel bir fonksiyonu olduğu her toplam için işler.

$z = 1$'de genel bir ${}_3F_2$ için formül yoktur. Bazı özel durumlar için vardır.

::: theorem thm:hygf-saalschutz (Pfaff-Saalschütz teoremi) {lean="none: Mathlib does not have this sum"}
$n \ge 0$ bir tam sayı ve $a, b, c \in \mathbb{C}$ olsun. Ne $c$ ne de $c - a - b$, $\{0, -1, \dots, -(n - 1)\}$ içinde olsun. O zaman
$$ {}_3F_2(-n, a, b; c, 1 + a + b - c - n; 1) = \frac{(c - a)_n (c - b)_n}{(c)_n (c - a - b)_n} . $$ {#eq:hygf-saalschutz}
:::

::: proof
$e = c - a - b$ olsun. Euler dönüşümünü (@thm:hygf-pfaff-euler) şu biçimde yazarız
$$ (1 - z)^{-e} F(a, b; c; z) = F(c - a, c - b; c; z) $$
ve $z^n$'nin katsayılarını önce $c \notin \{0, -1, -2, \dots\}$ için karşılaştırırız. $(1 - z)^{-e}$'de $z^m$'nin katsayısı $\frac{(e)_m}{m!}$'dir. Demek ki
$$ \sum_{k=0}^{n} \frac{(a)_k (b)_k}{(c)_k \, k!} \cdot \frac{(e)_{n-k}}{(n - k)!} = \frac{(c - a)_n (c - b)_n}{(c)_n \, n!} . $$
$\frac{n!}{(n - k)!} = (-1)^k (-n)_k$'dir. $(e)_n$'nin son $k$ çarpanının sırasını tersine çevirirsek $(e)_n = (e)_{n-k} \, (-1)^k (1 - e - n)_k$ buluruz. Varsayım gereğince $(e)_n \ne 0$'dır, dolayısıyla $\frac{(e)_n}{n!}$'e bölebiliriz ve toplam şu olur:
$$ \sum_{k=0}^{n} \frac{(-n)_k (a)_k (b)_k}{(c)_k (1 - e - n)_k \, k!} = \frac{(c - a)_n (c - b)_n}{(c)_n (e)_n} . $$
$1 - e - n = 1 + a + b - c - n$ olduğundan bu, @eq:hygf-saalschutz eşitliğidir. İki taraf da $c$'nin rasyonel fonksiyonlarıdır, dolayısıyla eşitlik $c = -n, -n - 1, \dots$ için de geçerlidir.
:::

Toplamın parametreleri bir bağıntı sağlar: alttaki ikisinin toplamı, $1$ artı üstteki üçünün toplamıdır. Bu türden bir toplam ortaya çıktığında önce bu koşul test edilmelidir.

::: example ex:hygf-saalschutz (Üç terimli bir toplam)
$n = 2$, $a = b = 1$, $c = 3$ olsun. Alttaki ikinci parametre $1 + 1 + 1 - 3 - 2 = -2$'dir. Üç terim $1$, $\frac{(-2) \cdot 1 \cdot 1}{3 \cdot (-2) \cdot 1} = \frac13$ ve $\frac{2 \cdot 2 \cdot 2}{12 \cdot 2 \cdot 2} = \frac16$'dır, toplamları $\frac32$'dir. Sağ taraf $\frac{(2)_2 (2)_2}{(3)_2 (1)_2} = \frac{36}{24} = \frac32$'dir.
:::

Başka bir durum Dixon toplamıdır. $\operatorname{Re}(a - 2b - 2c) > -2$ için ve paydaki hiçbir gama fonksiyonunun kutbu yoksa
$$ {}_3F_2(a, b, c; 1 + a - b, 1 + a - c; 1) = \frac{\Gamma(1 + \frac a2) \, \Gamma(1 + \frac a2 - b - c) \, \Gamma(1 + a - b) \, \Gamma(1 + a - c)}{\Gamma(1 + a) \, \Gamma(1 + a - b - c) \, \Gamma(1 + \frac a2 - b) \, \Gamma(1 + \frac a2 - c)} . $$ {#eq:hygf-dixon}
Onu burada ispatlamıyoruz; bkz. [@andrewsaskeyroy1999, Bölüm 2]. @exr:hygf-cubes, binom katsayılarının küplerinin, bir limit durumu olan bir toplamını ispatlar.

## Hangi z için hangi formül?

$z \to 1 - z$ ve $z \to \frac1z$ değişken değiştirmeleri, altı kesirli doğrusal dönüşümden oluşan bir grup üretir. Bunlar $0, 1, \infty$ noktalarının yerlerini değiştirir. Altı argümanın her biri için $F$'nin bir formülü vardır.

| Argüman | Formül | Koşul |
| --- | --- | --- |
| $z$ | seri | |
| $\frac{z}{z - 1}$ | Pfaff, @eq:hygf-pfaff | |
| $1 - z$ | @eq:hygf-connection-one | $c - a - b \notin \mathbb{Z}$ |
| $1 - \frac1z$ | @eq:hygf-connection-one, sonra Pfaff | $c - a - b \notin \mathbb{Z}$ |
| $\frac1z$ | @eq:hygf-connection-infinity | $a - b \notin \mathbb{Z}$ |
| $\frac{1}{1 - z}$ | @eq:hygf-connection-pfaff | $a - b \notin \mathbb{Z}$ |

Bir serinin hızı argümanının mutlak değerine bağlıdır. Bu yüzden mutlak değeri en küçük olan argümanı alırız. @fig:hygf-arguments bölgeleri gösteriyor. Bu en küçük değer her zaman 1'den küçük müdür? Değilse $|z| \ge 1$ ve $|\frac1z| \ge 1$'dir, dolayısıyla $|z| = 1$'dir. Aynı yolla $|1 - z| = 1$'dir. Geriye $e^{\pm i \pi/3}$ iki noktası kalır. Orada altı argümanın her biri $e^{i\pi/3}$ ya da $e^{-i\pi/3}$'tür ve bu noktaların yakınında altı serinin hepsi yavaştır.

::: figure fig:hygf-arguments {fig=n23-hygf-arguments width=0.85}
Düzlemin, altı argümandan her birinin mutlak değerinin en küçük olduğu bölgeleri. Sınırlar $|z| = 1$ ve $|z - 1| = 1$ çemberleri ile $\operatorname{Re} z = \frac12$ doğrusudur. Altı bölgenin hepsi $e^{i \pi/3}$ ve $e^{-i\pi/3}$ noktalarında (noktalar) buluşur.
:::

Bu noktalarda diferansiyel denklem yardım eder. $\operatorname{Re} z \le 2$ için $F$ fonksiyonu, merkezi $\frac z2$ ve yarıçapı $|1 - \frac z2|$ olan diskte holomorftur, çünkü 1'den başka sonlu tekil noktası yoktur. $z = e^{i\pi/3}$ için bu yarıçap $\frac{\sqrt3}{2}$'dir ve $z$'nin merkeze uzaklığı $\frac12$'dir. Demek ki $\frac z2$'deki Taylor serisi, oranı $\frac{1}{\sqrt3} = 0.577$ olan bir geometrik seri gibi yakınsar. Denklem, onun katsayıları için bir indirgeme bağıntısı verir. $\frac z2$'deki değer ve türev 0'daki seriden gelir.

::: algorithm alg:hygf-choice (En iyi argümanla F)
Girdi: $c \notin \{0, -1, -2, \dots\}$ olan $a$, $b$, $c$ ve $z \in \mathbb{C} \setminus [1, \infty)$. Çıktı: $F(a, b; c; z)$'nin bir yaklaşık değeri.

1. Altı argümanı listeleyin. Koşulu sağlanmayanları ya da neredeyse sağlanmayanları dışarıda bırakın.
2. Mutlak değeri en küçük olan argümanı alın.
3. Bu değer $0.8$'in üzerindeyse ve $z$, $e^{\pm i \pi/3}$ yakınındaysa, $\frac z2$'deki Taylor serisini kullanın.
4. Aksi hâlde tablodaki formülü kullanın. Her serinin terimlerini, bir terim toplamı değiştirmeyene kadar toplayın.
:::

`examples/N23/hypergeometric` Go paketinde 2-4. adımlar şu biçimdedir.

```go file=examples/N23/hypergeometric/hypergeometric.go region=choice
best := all[0]
for _, m := range all[1:] {
    if m.ok && cmplx.Abs(m.arg) < cmplx.Abs(best.arg) {
        best = m
    }
}
if cmplx.Abs(best.arg) > 0.8 && cmplx.Abs(z) < 1.2 && real(z) < 0.8 {
    return Taylor(a, b, c, z/2, z), "Taylor"
}
return best.sum(), best.name
```

Testler, sonuçları 1400'den çok $z$ noktasında Euler integraliyle karşılaştırır ve $2 \cdot 10^{-11}$'in altında bir bağıl hata bulur. @eq:hygf-saalschutz eşitliğini de kesin kesirlerle kontrol eder.

::: pitfall pit:hygf-near-integer (Neredeyse tam sayı olan bir parametre)
Tablodaki koşullar yalnızca tam sayıları dışarıda bırakır. Kayan noktalı aritmetikte bir tam sayının komşuluğu da sorundur. $c - a - b = \varepsilon$ küçük olsun. O zaman @eq:hygf-connection-one içindeki $C_1$ ve $C_2$, aynı çarpanla çarpılmış $\frac{1}{\varepsilon}$ ve $-\frac{1}{\varepsilon}$'a yakındır. İki terim büyüktür, toplamları ise değildir. Demek ki yaklaşık $\log_{10} \frac{1}{\varepsilon}$ basamak kaybolur. $a = b = \frac12$, $c = 1 + \varepsilon$ ve $z = 0.9$ için değer $1.6413$'e yakındır. Çift duyarlık, $\varepsilon = 10^{-4}$ için $8 \cdot 10^{-12}$, $\varepsilon = 10^{-8}$ için $1.5 \cdot 10^{-7}$ ve $\varepsilon = 10^{-12}$ için $1.3 \cdot 10^{-4}$ bağıl hatalarını verdi.

Formül hiçbir uyarı vermez. Başka bir argüman, ya da $\varepsilon$'a göre sonraki terimleriyle @eq:hygf-logarithm limit formülünü, ya da daha çok basamak kullanın.
:::

::: check chk:hygf-saalschutz
1. $\sum_{n \ge 1} \frac{1}{n^2}$'yi 1'de bir ${}_3F_2$ olarak yazın.
2. Bütün koşullar sağlanıyorsa @alg:hygf-choice, $z = -4$ için, $z = 2 + i$ için ve $z = 0.9 + 0.1i$ için hangi argümanı alır?
3. $n \to \infty$ iken ${}_3F_2(-n, a, b; c, 1 + a + b - c - n; 1)$'in her terimde $F(a, b; c; 1)$'e yakınsadığını gösterin. @eq:hygf-saalschutz eşitliğinin sağ tarafının limiti Gauss teoremindeki değer midir?
:::
