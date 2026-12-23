---
title: Doğru üzerinde rasyonel fonksiyonlar
source: content/N5-complex-analysis/06-residues/04-res-rational.md
source_hash: "dc3073ca"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bütün gerçek sayı doğrusu üzerindeki bir integral, $[-R, R]$ üzerindeki integrallerin limitidir. Bu doğru parçası kapalı bir eğri değildir, bu yüzden onu $C(0, R)$ çemberinin üst yarısıyla kapatırız:
$$ S_R(t) = R e^{it} , \qquad 0 \le t \le \pi . $$
$\Gamma_R = [-R, R] + S_R$ kapalı eğrisi, @fig:res-opening içindeki gibi, $\{|z| < R, \operatorname{Im} z > 0\}$ yarım diskinin çevresinde saat yönünün tersine bir kez döner. Eğrinin indisi yarım diskin her noktası için $1$, kapalı yarım diskin dışındaki her nokta için $0$'dır. $S_R$ üzerindeki integral $0$'a yakınsarsa, üst yarı düzlemdeki rezidüler doğru üzerindeki integrali verir.

## Yay kestirimi

::: proposition prop:res-arc-estimate (Büyük bir yarım çember üzerindeki integral)
$f$, bütün büyük $R$ değerleri için $S_R$ üzerinde sürekli olsun ve $M(R) = \max_{S_R} |f|$ olsun. $R \to \infty$ iken $R M(R) \to 0$ ise $\int_{S_R} f(z) \, dz \to 0$ olur.
:::

::: proof
$S_R$'nin uzunluğu $\pi R$'dir. [[length-estimate|Uzunluk kestirimi]] (@thm:cint-estimate) gereğince $\big| \int_{S_R} f \, dz \big| \le \pi R M(R)$ bulunur.
:::

::: lean prop:res-arc-estimate
:::

@fig:res-half-circle, bu sınırı $f(z) = \frac{1}{1 + z^4}$ için integralin gerçek büyüklüğüyle karşılaştırır. $R > 1$ olmak üzere $S_R$ üzerinde $|1 + z^4| \ge R^4 - 1$ olur. Bu yüzden $M(R) \le \frac{1}{R^4 - 1}$ ve $\frac{\pi R}{R^4 - 1}$ sınırı $R^{-3}$ gibi azalır.

::: figure fig:res-half-circle {fig=n5-res-half-circle width=0.6}
$f(z) = \frac{1}{1 + z^4}$ için, $1.5 \le R \le 6$ aralığında logaritmik ölçekte, @prop:res-arc-estimate ile verilen $\frac{\pi R}{R^4 - 1}$ sınırı (üst eğri) ve $\int_{S_R} f \, dz$ integralinin modülü (alt eğri). $R = 2$ için sınır $0.419$, integralin modülü $0.081$'dir. İkisi de $R^{-3}$ gibi azalır.
:::

## Rasyonel fonksiyonlar

::: proposition prop:res-rational (Rasyonel fonksiyonların integralleri) {lean="none: rests on thm:res-residue-theorem"}
$P$ ve $Q$ polinomlar olsun, $\deg Q \ge \deg P + 2$ olsun ve $Q$'nun gerçek sıfırı olmasın. O zaman
$$ \int_{-\infty}^{\infty} \frac{P(x)}{Q(x)} \, dx = 2\pi i \sum_{\operatorname{Im} a > 0} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) , $$ {#eq:res-rational}
olur. Toplam, $Q$'nun üst yarı düzlemdeki sıfırları üzerinden alınır.
:::

::: proof
Büyük $|x|$ için integrand $K/x^2$ ile sınırlıdır, bu yüzden [[improper-integral]] mutlak yakınsaktır (@prop:improper-comparison) ve $\int_{-R}^{R}$ integralinin limitidir. $R$'yi, $Q$'nun bütün sıfırlarının modüllerinden büyük alın. @eq:res-inside gereğince
$$ \int_{-R}^{R} \frac{P(x)}{Q(x)} \, dx + \int_{S_R} \frac{P(z)}{Q(z)} \, dz = 2\pi i \sum_{\operatorname{Im} a > 0} \operatorname{Res}\Big( \frac{P}{Q}, a \Big) . $$
Büyük $R$ için $S_R$ üzerinde $|P/Q| \le K/R^2$ olur, yani $R M(R) \to 0$ ve ikinci integral @prop:res-arc-estimate gereğince $0$'a yakınsar. $R \to \infty$ yapın.
:::

::: example ex:res-quartic-integral ($1/(1 + x^4)$ integrali)
$1 + z^4$'ün üst yarı düzlemdeki sıfırları $a_0 = e^{i\pi/4}$ ve $a_1 = e^{3i\pi/4}$'tür. Bunların rezidüleri $-\frac{a_0}{4}$ ve $-\frac{a_1}{4}$'tür (@ex:res-quartic). Burada $a_0 + a_1 = i\sqrt2$ olur ve
$$ \int_{-\infty}^{\infty} \frac{dx}{1 + x^4} = 2\pi i \Big( -\frac{i\sqrt2}{4} \Big) = \frac{\pi}{\sqrt2} \approx 2.2214 . $$
Integrand çifttir, bu yüzden $\int_0^\infty \frac{dx}{1 + x^4} = \frac{\pi}{2\sqrt2}$ olur. N1'de bu integral, ikinci dereceden iki çarpanla basit kesirlere ayırmayı gerektirir.
:::

::: example ex:res-two-quadratics (İkinci dereceden iki çarpan)
$f(z) = \frac{1}{(z^2 + 1)(z^2 + 4)}$ olsun. Üst yarı düzlemdeki kutuplar $i$ ve $2i$'dir ve ikisi de basittir. @eq:res-simple-pole gereğince
$$ \operatorname{Res}(f, i) = \frac{1}{2i \cdot 3} = \frac{1}{6i} , \qquad \operatorname{Res}(f, 2i) = \frac{1}{(-3) \cdot 4i} = -\frac{1}{12i} . $$
Toplam $\frac{1}{12i}$'dir ve @eq:res-rational gereğince $\int_{-\infty}^{\infty} \frac{dx}{(x^2 + 1)(x^2 + 4)} = \frac{2\pi i}{12i} = \frac{\pi}{6}$ bulunur. Kontrol için: $\frac{1}{(x^2 + 1)(x^2 + 4)} = \frac13 \big( \frac{1}{x^2 + 1} - \frac{1}{x^2 + 4} \big)$ ve iki integral $\pi$ ile $\frac{\pi}{2}$'dir, bu yüzden değer $\frac13 \cdot \frac{\pi}{2} = \frac{\pi}{6}$ olur.
:::

Sonuç, olması gerektiği gibi gerçektir. Gerçek bir rasyonel fonksiyonun kutupları eşlenik çiftler hâlinde gelir ve $a$ ile $\bar a$ noktalarındaki rezidüler eşleniktir. Bu yüzden eğriyi aşağıdan kapatıp saat yönünde dolaşırsak alt yarı düzlem de aynı değeri verir.

## Esas değerler

::: definition def:res-principal-value (Cauchy esas değeri)
1. $f$, $\mathbb{R}$ üzerinde sürekli olsun. Limit varsa, $f$'nin $\mathbb{R}$ üzerindeki esas değeri şudur:
$$ \operatorname{PV} \int_{-\infty}^{\infty} f(x) \, dx = \lim_{R \to \infty} \int_{-R}^{R} f(x) \, dx , $$
Limit yoksa esas değer tanımsızdır.
2. $f$, $[a, b]$ üzerinde bir $c \in (a, b)$ noktası dışında sürekli olsun. Limit varsa, $f$'nin $[a, b]$ üzerindeki esas değeri şudur:
$$ \operatorname{PV} \int_a^b f(x) \, dx = \lim_{\varepsilon \to 0^+} \Big( \int_a^{c - \varepsilon} f(x) \, dx + \int_{c + \varepsilon}^{b} f(x) \, dx \Big) , $$
Limit yoksa esas değer tanımsızdır.
:::

::: lean def:res-principal-value
:::

İkisi de bir **Cauchy esas değeri** (Cauchy principal value) tanımıdır. N1 anlamındaki has olmayan integral (@def:improper-integral), iki ucun birbirinden bağımsız hareket etmesine izin verir. Bu integral yakınsaksa esas değer vardır ve değeri aynıdır. Karşıtı yanlıştır. $\frac{x}{1 + x^2}$ tek fonksiyondur, bu yüzden $\int_{-R}^{R} = 0$ ve esas değer $0$'dır. Ama $\int_0^R \frac{x \, dx}{1 + x^2} = \frac12 \ln(1 + R^2) \to \infty$ olur. Aynı biçimde $\operatorname{PV} \int_{-1}^{1} \frac{dx}{x} = 0$ iken $\int_0^1 \frac{dx}{x}$ ıraksar.

$\Gamma_R$ üzerindeki kontur integralleri $[-R, R]$ gibi simetrik aralıklar kullanır, bu yüzden esas değerleri hesaplar. İntegrand yalnızca $\frac1x$ gibi azalıyorsa yarım çember artık $0$ vermez.

::: example ex:res-pv-arc (Yok olmayan bir yay)
$f(z) = \frac{z}{1 + z^2}$ olsun. $i$ noktasındaki rezidüsü $\frac{i}{2i} = \frac12$'dir, bu yüzden $R > 1$ için $\int_{-R}^{R} f \, dx + \int_{S_R} f \, dz = \pi i$ olur. $S_R$ üzerinde $f(z) = \frac1z - \frac{1}{z(1 + z^2)}$ yazarız. Birinci terim $\int_0^\pi i \, dt = \pi i$ verir, ikinci terim en çok $\frac{\pi R}{R(R^2 - 1)} \to 0$ verir. Böylece, yukarıdaki gibi, $\operatorname{PV} \int_{-\infty}^{\infty} \frac{x \, dx}{1 + x^2} = \pi i - \pi i = 0$ olur.
:::

## Bir değeri kontrol etmek

Rezidülerle hesaplanan bir değer doğrudan sayısal integralle kontrol edilebilir ve bir rezidü de sayısal olarak hesaplanabilir. @eq:res-residue-integral gereğince rezidü, küçük bir çember üzerindeki bir integraldir. @alg:cint-trapezoid yamuk kuralı bu integrali, hatası nokta sayısına göre geometrik olarak azalacak biçimde hesaplar. $\rho$ yarıçapı, kutuptan diğer tekil noktalara olan uzaklıktan küçük olmalıdır.

::: algorithm alg:res-numeric (Gerçek integraller: rezidülerle ve sayısal integralle)
1. girdi: $f$, üst yarı düzlemdeki $a_1, \dots, a_k$ kutupları, bir $\rho$ yarıçapı ve bir $N$ nokta sayısı
2. $j = 1, \dots, k$ için:
3. | $w_m = \rho e^{2\pi i m/N}$ olmak üzere $r_j = \frac{1}{N} \sum_{m=0}^{N-1} f(a_j + w_m) \, w_m$ olsun
4. $I_{\mathrm{res}} = 2\pi i \, (r_1 + \dots + r_k)$ olsun
5. girdi: $L$ ve bir $n$ adım sayısı; $I_{\mathrm{quad}}$, $\int_{-L}^{L} f$ için Simpson toplamı olsun
6. $I_{\mathrm{res}}$ ve $I_{\mathrm{quad}}$ değerlerini döndürün
:::

Adım 3, yamuk kuralıyla hesaplanan rezidüdür.

```go file=examples/N5/residues/residues.go region=residue
var s complex128
for k := 0; k < n; k++ {
    w := cmplx.Rect(rho, 2*math.Pi*float64(k)/float64(n))
    s += f(a+w) * w
}
return s / complex(float64(n), 0)
```

$\frac{1}{1 + z^4}$ için $\rho = \frac12$ ve $N = 32$ alınırsa iki rezidünün hatası $10^{-9}$'dan küçüktür ve $I_{\mathrm{res}}$, $\frac{\pi}{\sqrt2}$ ile uyuşur. $[-100, 100]$ üzerindeki Simpson toplamı iki kuyruğu kaçırır. Kuyrukların toplamı yaklaşık $\frac{2}{3L^3} \approx 6.7 \cdot 10^{-7}$'dir. Paketin testleri iki sayıyı da kontrol eder ve @exr:res-quadrature-compute böyle çalıştırmalar ister.

::: check chk:res-rational
1. @prop:res-rational ile $\int_{-\infty}^{\infty} \frac{dx}{x^2 + 4}$ integralini hesaplayın.
2. @prop:res-rational neden $\frac{x^2}{1 + x^2}$ için geçerli değildir?
3. $\operatorname{PV} \int_{-2}^{1} \frac{dx}{x}$ değerini hesaplayın.
:::
