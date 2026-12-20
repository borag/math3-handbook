---
title: Sayılabilir cebirsel sayılar ve Liouville teoremi
source: content/A5-galois-theory/11-algebraic-closure/03-aclo-countable.md
source_hash: "dcdc597d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her karmaşık sayı cebirsel midir? Cantor 1874'te sayarak cevap verdi: cebirsel sayılar bir listeye dizilebilir, gerçek sayılar dizilemez. Otuz yıl önce Liouville, kesirlerin bazı sayılara çok hızlı yaklaştığını göstererek cebirsel olmayan somut sayılar bulmuştu. Bu kısım iki ispatı da verir.

## Cebirsel sayıları saymak

::: definition def:aclo-transcendental (Aşkın sayı)
Bir karmaşık sayı $\mathbb{Q}$ üzerinde cebirsel değilse, yani rasyonel katsayılı sıfırdan farklı hiçbir polinomun kökü değilse bu sayıya **aşkın sayı** (transcendental number) denir.
:::

Bu, bir [[transcendental-element|aşkın eleman]] için $K = \mathbb{Q}$, $L = \mathbb{C}$ durumudur (@def:fext-algebraic). Karmaşık aşkın sayılar $\mathbb{C} \setminus \overline{\mathbb{Q}}$ kümesini oluşturur.

::: proposition prop:aclo-countable (Cebirsel sayılar sayılabilirdir)
$\overline{\mathbb{Q}}$ cismi sayılabilirdir. Bu yüzden gerçek aşkın sayıların kümesi sayılamazdır ve özellikle boş değildir.
:::

::: proof
Paydaları eşitleyerek her cebirsel sayının, tam sayı katsayılı sıfırdan farklı bir polinomun kökü olduğunu görürüz. $\mathbb{Z}[x]$ kümesi sayılabilirdir (@ex:card-polynomials). $n$ dereceli sıfırdan farklı bir polinomun $\mathbb{C}$ içinde en çok $n$ kökü vardır. Böylece $\overline{\mathbb{Q}}$, sayılabilir çoklukta sonlu kümenin birleşimidir ve @prop:card-countable-union gereğince sayılabilirdir.

$\mathbb{R}$ kümesi sayılamazdır (@ex:card-reals-uncountable) ve $\mathbb{R} \cap \overline{\mathbb{Q}}$ ile gerçek aşkın sayıların birleşimidir. İkisi de sayılabilir olsaydı $\mathbb{R}$ sayılabilir olurdu. O hâlde gerçek aşkın sayılar sayılamaz bir küme oluşturur.
:::

Bu ispat bir varlık ispatıdır. Tek bir aşkın sayının bile adını vermez. Ama bir inşaya dönüştürülebilir. Tam sayı katsayılı bir polinomun yüksekliği, katsayılarının mutlak değerlerinin en büyüğüdür. Gerçek cebirsel sayıları polinomlarının yüksekliğine göre listeleyin, sonra Cantor'un köşegen yönteminde olduğu gibi (@thm:cantor-diagonal) $k$'inci sayıdan $k$'inci ondalık basamakta farklı olan bir gerçek sayı kurun. Liste, aşağıdaki algoritmayla etkin biçimde elde edilir.

::: algorithm alg:aclo-enumerate (Gerçek cebirsel sayıların listelenmesi)
1. $h = 1, 2, 3, \dots$ için:
2. | derecesi 1 ile $h$ arasında olan ve her katsayısı $\{-h, \dots, h\}$ içinde bulunan, tam sayı katsayılı her $f$ polinomu için:
3. | | $f'$ türevinin kökleri arasında ikiye bölme ile $f$'nin gerçek köklerini bulun
4. | $h$ aşamasında bulunan ve daha önce verilmemiş gerçek kökleri artan sırayla çıktı olarak verin
:::

Her gerçek cebirsel sayı tam sayı katsayılı bir polinomun köküdür; bu polinom, $h$ hem derecesinden hem de en büyük katsayısından küçük olmadığında $h$ aşamasında görünür. Her aşama sonludur. 1. aşama $-1, 0, 1$ sayılarını verir. 2. aşama $\pm 1/2$, $\pm \sqrt 2$ ve altın oran $(1 + \sqrt 5)/2$ gibi 28 sayı ekler. `transcend` paketi bu aşamaları `AlgebraicPoints` ile çalıştırır.

```go file=examples/A5/transcend/transcend.go region=enumerate
// Polys returns the integer polynomials of degree 1 to d and height at most
// h whose leading coefficient is positive. A polynomial and its negative
// have the same roots, so this list has all the roots.
func Polys(d, h int) []Poly {
    var out []Poly
    for deg := 1; deg <= d; deg++ {
        f := make(Poly, deg+1)
        var fill func(i int)
        fill = func(i int) {
            if i == deg {
                for a := 1; a <= h; a++ {
                    f[deg] = a
                    out = append(out, append(Poly(nil), f...))
                }
                return
            }
            for a := -h; a <= h; a++ {
                f[i] = a
                fill(i + 1)
            }
        }
        fill(0)
    }
    return out
}

// RealRoots returns the real roots of f, each once and in increasing
// order. The roots of the derivative cut the line into intervals on which
// f is monotone, and each interval where f changes sign holds one root,
// found by bisection.
func RealRoots(f Poly) []float64 {
    c := make([]float64, f.Degree()+1)
    for i := range c {
        c[i] = float64(f[i])
    }
    return realRoots(c)
}

// AlgebraicPoints returns the distinct real roots of the polynomials of
// degree at most d and height at most h, in increasing order. These are the
// real roots of the integer polynomials of degree at most d and height at most h.
func AlgebraicPoints(d, h int) []float64 {
    var all []float64
    for _, f := range Polys(d, h) {
        all = append(all, RealRoots(f)...)
    }
    return dedup(all)
}
```

Bu sayıların adedi hızla artar. Derecesi en çok 2 olan ve katsayıları $\{-1, 0, 1\}$ içinde olan polinomların 7 farklı gerçek kökü vardır: $0$, $\pm 1$, $\pm\varphi$ ve $\pm 1/\varphi$ ($\varphi = (1 + \sqrt 5)/2$). Derecesi en çok 3 ve katsayıları $\{-2, \dots, 2\}$ içinde olan polinomlar için 187 kök vardır. Bunlar @fig:aclo-opening içindeki noktalardır.

@fig:aclo-diagonal içindeki resim, köşegen inşasını listenin 0 ile 1 arasındaki ilk sekiz sayısı üzerinde uygular.

::: figure fig:aclo-diagonal {fig=a5-aclo-diagonal width=0.95}
@alg:aclo-enumerate algoritmasının verdiği sırayla, 0 ile 1 arasındaki ilk sekiz cebirsel sayı ve bunların ilk sekiz ondalık basamağı. Köşegen basamakları kutu içindedir. Çizginin altındaki sayı, her $a$ köşegen basamağını $a \leq 7$ ise $a + 1$ ile, $a \geq 8$ ise 1 ile değiştirir. Böylece $k$'inci sayıdan $k$'inci basamakta farklıdır ve 0 ya da 9 basamağı yoktur. Bütün liste boyunca uygulanan inşa, 0 ile 1 arasında, listenin hiçbir yerinde olmayan, bu yüzden aşkın olan bir sayı verir.
:::

## Liouville teoremi

Bir irrasyonel $\alpha$ sayısına $p/q$ kesirleriyle istediğimiz kadar yaklaşılabilir. Soru, paydası $q$ olan bir kesrin ne kadar yaklaşabileceğidir. $\sqrt 2$ için cevap şudur: yaklaşık $0.34/q^2$'den daha yakın olmaz ve ispatlanabilir biçimde $0.26/q^2$'den daha yakın olmaz. Nedeni cebirseldir: $p^2 - 2q^2$ sıfırdan farklı bir tam sayıdır, bu yüzden mutlak değeri en az 1'dir.

::: example ex:aclo-sqrt2 (Kesirler 2'nin kareköküne ne kadar yaklaşır)
$|\sqrt 2 - p/q| < 1$ olan bir $p/q$ kesri alın. Bu durumda
$$ \Big|\sqrt 2 - \frac pq\Big| = \frac{|2q^2 - p^2|}{q^2\,|\sqrt 2 + p/q|} \geq \frac{1}{q^2(2\sqrt 2 + 1)} \approx \frac{0.261}{q^2} . $$
En iyi kesirler, $\sqrt 2$'nin sürekli kesrinin yakınsayanları olan $1/1$, $3/2$, $7/5$, $17/12$, $41/29$, $99/70$ kesirleridir. Bunlar için $q^2|\sqrt 2 - p/q|$ değerleri $0.414$, $0.343$, $0.355$, $0.353$, $0.3536$ ve $0.3535$'tir. Bu değerler $1/(2\sqrt 2) \approx 0.3536$ değerine yakınsar. En küçükleri, $q = 2$ için elde edilen $6 - 4\sqrt 2 \approx 0.343$ değeri, $0.261$ sınırının üstündedir.
:::

Liouville aynı yöntemin her cebirsel sayı için işlediğini gördü. $d$ dereceli bir cebirsel sayı için $q^2$ yerine $q^d$ gelir.

::: theorem thm:aclo-liouville (Liouville teoremi)
$\alpha$, $d \geq 1$ dereceli bir gerçek cebirsel sayı olsun. O zaman $p/q \neq \alpha$ olan bütün $p$ ve $q \geq 1$ tam sayıları için
$$ \Big|\alpha - \frac pq\Big| \geq \frac{c}{q^d} $$
olacak şekilde bir $c > 0$ sabiti vardır.
:::

::: proof
$f \in \mathbb{Z}[x]$, $\alpha$'nın minimal polinomunun katsayılarının ortak paydasıyla çarpılmış hâli olsun. Derecesi $d$'dir ve $\mathbb{Q}$ üzerinde indirgenemezdir. $d = 1$ ise tek rasyonel kökü $\alpha$'dır, $d \geq 2$ ise rasyonel kökü yoktur.

$M$, $|f'|$ fonksiyonunun $[\alpha - 1, \alpha + 1]$ aralığındaki en büyük değeri olsun. $f'$ sıfırdan farklı bir polinom olduğu için $M$ pozitiftir. $c = \min(1, 1/M)$ alın ve $q \geq 1$ için $p/q \neq \alpha$ olsun.

$|\alpha - p/q| \geq 1$ ise $|\alpha - p/q| \geq 1 \geq c/q^d$ olur. Aksi hâlde $p/q$ bu aralıktadır. O zaman $f(p/q) \neq 0$ ve $q^d f(p/q)$ bir tam sayıdır, çünkü her $a_i p^i q^{d-i}$ terimi tam sayıdır. Dolayısıyla $|f(p/q)| \geq 1/q^d$. Ortalama değer teoremine göre $\alpha$ ile $p/q$ arasında
$$ \frac{1}{q^d} \leq |f(p/q)| = |f(p/q) - f(\alpha)| = |f'(\xi)|\,\Big|\frac pq - \alpha\Big| \leq M\,\Big|\alpha - \frac pq\Big| . $$
sağlayan bir $\xi$ vardır. Böylece $|\alpha - p/q| \geq 1/(Mq^d) \geq c/q^d$.
:::

$\alpha = \sqrt 2$ için ispat $f = x^2 - 2$ ve $M = 2(\sqrt 2 + 1)$ kullanır, yani $c = 1/(2\sqrt 2 + 2) \approx 0.207$ olur. @ex:aclo-sqrt2 örneğindeki doğrudan yöntem daha iyi olan $0.261$ sabitini verir. Teorem en iyi sabiti aramaz. Önemli olan $d$ üssüdür.

## Liouville sayıları

::: definition def:aclo-liouville (Liouville sayısı)
Her $n \geq 1$ için şu koşulu sağlayan $p$ ve $q \geq 2$ tam sayıları varsa $x$ gerçek sayısına **Liouville sayısı** (Liouville number) denir:
$$ 0 < \Big|x - \frac pq\Big| < \frac{1}{q^n} . $$
:::

::: corollary cor:aclo-liouville-transcendental (Liouville sayıları aşkındır)
Her Liouville sayısı aşkındır.
:::

::: proof
$x$ bir Liouville sayısı ve $d$ dereceli cebirsel olsun. $c$, @thm:aclo-liouville içindeki sabit olsun ve $2^{n-d} > 1/c$ olacak şekilde $n > d$ seçin. $0 < |x - p/q| < 1/q^n$ olan $p$ ve $q \geq 2$ alın. O zaman $p/q \neq x$ ve
$$ \frac{c}{q^d} \leq \Big|x - \frac pq\Big| < \frac{1}{q^n} = \frac{1}{q^d\,q^{n-d}} \leq \frac{1}{q^d\,2^{n-d}} < \frac{c}{q^d} . $$
Bu bir çelişkidir.
:::

::: example ex:aclo-liouville-constant (Liouville'in sayısı)
$$ L = \sum_{k=1}^{\infty} 10^{-k!} = 0.110001000000000000000001000\dots $$
olsun. $1, 2, 6, 24, 120, \dots$ basamaklarında 1, diğerlerinde 0 vardır. $p_n/q_n$, $k = n$'ye kadar alınan kısmi toplam olsun, yani $q_n = 10^{n!}$. $n = 3$ için $p_3/q_3 = 110001/10^6$. Serinin geri kalanı $(n + 1)!$ basamağından başlar, bu yüzden
$$ 0 < L - \frac{p_n}{q_n} < 2 \cdot 10^{-(n+1)!} = \frac{2}{q_n^{\,n+1}} . $$
$m$ verilsin ve $n \geq m$ alın. $q_n \geq 10$ olduğundan $2/q_n^{n+1} < 1/q_n^n \leq 1/q_n^m$ elde ederiz. Demek ki $L$ bir Liouville sayısıdır ve @cor:aclo-liouville-transcendental gereğince aşkındır.
:::

Hatanın büyüklüğü kolayca okunur. $q_n^d\,|L - p_n/q_n|$ sayısı yaklaşık $10^{d \cdot n! - (n+1)!}$ kadardır. $n = 3$ için üsler $d = 2, 3, 4$ değerlerinde $-12$, $-6$ ve $0$'dır. Yani $q_3^3|L - p_3/q_3| \approx 10^{-6}$ ve $n$ büyüdükçe $q_n^3|L - p_n/q_n|$ sayısı 0'a yakınsar. Böylece herhangi bir üçüncü dereceden irrasyonel sayının $c$ sabitinin altına düşer. Her $d$ için üs, $n$ büyüdükçe $-\infty$'a ıraksar. Bu yüzden hiçbir $d$ derecesi mümkün değildir (@fig:aclo-liouville).

::: algorithm alg:aclo-liouville (Liouville sayısının kısmi toplamları ve hataları)
1. $q \gets 10^{n!}$ ve $p \gets \sum_{k=1}^{n} 10^{n! - k!}$ olsun, böylece $p/q = \sum_{k=1}^{n} 10^{-k!}$ olur
2. $p$, $q$ ve $d \cdot n! - (n+1)!$ üssünü döndürün. Bu üs, $q^d|L - p/q|$ sayısının 10 tabanında logaritmasıdır ve 2'den küçük bir çarpan farkıyla doğrudur
:::

```go file=examples/A5/transcend/transcend.go region=liouville
// LiouvillePartial returns p and q = 10^(n!) with p/q the sum of 10^(-k!)
// for k = 1 to n, the n-th partial sum of Liouville's number.
func LiouvillePartial(n int) (p, q *big.Int) {
    ten := big.NewInt(10)
    q = new(big.Int).Exp(ten, big.NewInt(int64(factorial(n))), nil)
    p = new(big.Int)
    for k := 1; k <= n; k++ {
        e := factorial(n) - factorial(k)
        p.Add(p, new(big.Int).Exp(ten, big.NewInt(int64(e)), nil))
    }
    return p, q
}

// LogScaledError returns log10 of q^d |x - p/q| for the n-th partial sum
// p/q of Liouville's number x. The tail x - p/q is the sum of 10^(-k!) for
// k > n; the terms after the first change the logarithm by less than
// 10^(-(n+2)! + (n+1)!), so the first term gives the value.
func LogScaledError(n, d int) float64 {
    return float64(d*factorial(n) - factorial(n+1))
}
```

::: figure fig:aclo-liouville {fig=a5-aclo-liouville width=0.9}
Liouville sayısının $n = 1, \dots, 4$ için $p_n/q_n$ kısmi toplamları. Yatay eksen $\log_{10} q_n = n!$, düşey eksen $-\log_{10}|L - p_n/q_n|$ değeridir ve bu değer yaklaşık $(n+1)!$ kadardır. $c$ sabitinin $\log_{10}$ değeri kadar aşağı kaydırılmış, eğimi $d = 2, 3, 4$ olan doğrular, Liouville teoreminin $d$ dereceli bir cebirsel sayı için izin verdiği sınırlardır. Bir noktanın eğimi $d$ olan doğrunun üstündeki yüksekliği $(n+1)! - d \cdot n!$ sonsuza ıraksar ve $n = 4$ için olan nokta üç doğrunun da üstündedir.
:::

::: pitfall pit:aclo-not-liouville (Aşkın sayıların çoğu Liouville sayısı değildir)
Liouville teoremi, yalnızca az sayıda sayı için aşkınlığı ispatlayan bir test verir. Liouville sayıları sayılamazdır ama gerçek doğru üzerinde uzunlukları sıfırdır. Aşkın sayılar ise doğrunun neredeyse tamamını doldurur. $e$ ve $\pi$ sayıları Liouville sayısı değildir ve aşkınlıkları başka yöntemler ister.
:::

## e ve pi sayıları

Hermite 1873'te $e$'nin aşkın olduğunu [@hermite1873], Lindemann 1882'de $\pi$'nin aşkın olduğunu [@lindemann1882] ispatladı. İki ispat da polinomların $e^{-x}$ ile çarpımlarının integrallerini kullanır. Sonuçları ispatsız veriyoruz. S16, ikincisini çemberin kareye dönüştürülemeyeceğini göstermek için kullandı (@thm:cns-lindemann).

::: proposition prop:aclo-hermite-lindemann (Hermite ve Lindemann) {lean="none: the proofs of Hermite and Lindemann are quoted for their consequences, and they need analysis beyond this volume"}
$e$ ve $\pi$ sayıları aşkındır. Daha genel olarak, $\alpha \neq 0$ cebirsel ise $e^\alpha$ aşkındır.
:::

İkinci cümle birincisini verir: $\alpha = 1$ alın. $\pi$ için $\alpha = i\pi$ alın: $e^{i\pi} = -1$ cebirsel olduğundan $i\pi$ cebirsel değildir. $i$ cebirsel olduğu için $\pi$ da cebirsel değildir. Aynı önerme, $e^{\ln 2} = 2$ olduğundan $\ln 2$'nin aşkın olduğunu ve @exr:aclo-sin-one alıştırmasında görüleceği gibi $\sin 1$'in de aşkın olduğunu gösterir.

::: check chk:aclo-countable
1. @alg:aclo-enumerate algoritmasının 2. aşaması 0 ile 1 arasında hangi sayıları çıktı olarak verir? Her biri için, derecesi en çok 2 olan ve katsayıları $\{-2, \dots, 2\}$ içinde bulunan, kökü o sayı olan bir polinom yazın.
2. @thm:aclo-liouville ispatındaki $c$ sabitini $\alpha = 1/2$ için bulun ve eşitsizliği $p/q = 1/3$ için kontrol edin.
3. $L$ sayısının ilk 30 basamağını yazın ve $n = 4$ ile $d = 4, 5$ için $d \cdot n! - (n+1)!$ üssünü hesaplayın.
:::
