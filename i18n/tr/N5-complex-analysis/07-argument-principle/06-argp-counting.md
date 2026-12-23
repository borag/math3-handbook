---
title: Sayma ve sıfırları bulma
source: content/N5-complex-analysis/07-argument-principle/06-argp-counting.md
source_hash: "789bb7de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Argüman ilkesi, sıfırların sayısını bir integrale ya da bir eğri boyunca argümanın değişimine dönüştürür. İkisi de $f$'nin eğri üzerindeki değerlerinden hesaplanabilir. İntegrandda $z^p$ bulunursa aynı integral sıfırların kuvvet toplamlarını verir ve bunlardan sıfırların kendisi bulunur.

## Sıfırların kuvvet toplamları

::: theorem thm:argp-power-sums (Sıfırlar üzerinden toplamlar) {lean="none: rests on thm:argp-argument-principle"}
$f$ ve $g$, $U$ açık kümesinde holomorf olsun. $\gamma$, $\bar D \subseteq U$ olacak biçimde sınırlı bir $D$ bölgesinin çevresinde bir kez dolanan kapalı bir eğri olsun. $f$'nin $\gamma^*$ üzerinde sıfırı olmadığını varsayalım ve $z_1, \dots, z_N$, $f$'nin $D$ içindeki sıfırları olsun; sıfırlar mertebelerine göre tekrarlanır. O zaman
$$ \frac{1}{2\pi i} \oint_\gamma g(z) \, \frac{f'(z)}{f(z)} \, dz = \sum_{j = 1}^{N} g(z_j) . $$ {#eq:argp-sums}
Özel olarak, $s_p = z_1^p + \dots + z_N^p$ kuvvet toplamları için $s_p = \frac{1}{2\pi i} \oint_\gamma z^p f'(z)/f(z) \, dz$ olur ve $s_0 = N$'dir.
:::

::: proof
@prop:argp-log-derivative-residues ispatı gereğince, mertebesi $m$ olan bir $a$ sıfırının yakınında $f'/f = m/(z - a) + h(z)$ yazılır ve $h$ holomorftur. Böylece $g f'/f = m g(a)/(z - a) + (\text{holomorf})$ olur ve $\operatorname{Res}(g f'/f, a) = m \, g(a)$ bulunur. $g f'/f$ fonksiyonu $D$'nin öbür noktalarında holomorftur ve rezidü teoremi (@thm:res-residue-theorem) @eq:argp-sums eşitliğini verir.
:::

Kuvvet toplamları sıfırları belirler. $P(z) = \prod_j (z - z_j) = z^N - e_1 z^{N - 1} + e_2 z^{N - 2} - \dots + (-1)^N e_N$ olsun; burada $e_k$, birbirinden farklı $k$ sıfırın çarpımlarının toplamıdır. @eq:argp-power-series gereğince büyük $|z|$ için $P'(z) = P(z) \sum_{p \ge 0} s_p z^{-p - 1}$ olur. İki yandaki $z^{N - k - 1}$ katsayılarını karşılaştırın. Bu, Newton özdeşliklerini verir:
$$ k \, e_k = \sum_{i = 1}^{k} (-1)^{i - 1} e_{k - i} \, s_i , \qquad e_0 = 1 , \quad k = 1, \dots, N . $$ {#eq:argp-newton}
Bunlar önce $e_1 = s_1$, sonra $e_2 = (s_1^2 - s_2)/2$ ve böyle devam eden değerleri verir. Yani $f$ ile $D$ içinde aynı sıfırlara sahip $P$ polinomu $s_1, \dots, s_N$ değerlerinden hesaplanabilir.

## Kuvvet toplamları yöntemi

$C(c, r)$ çemberi üzerinde @eq:argp-sums integralleri periyodik integrallerdir ve Bölüm 4'teki yamuk kuralı bunları az sayıda noktayla hesaplar. $z_k = c + r \omega^k$ ve $\omega = e^{2\pi i/N_q}$ için $dz = i (z - c) \, dt$ olur ve
$$ s_p \approx \frac{1}{N_q} \sum_{k = 0}^{N_q - 1} z_k^p \, \frac{f'(z_k)}{f(z_k)} \, (z_k - c) . $$ {#eq:argp-trapezoid}

::: algorithm alg:argp-power-sums (Bir diskteki sıfırlar, kuvvet toplamlarıyla)
1. girdi: $f$, $f'$, üzerinde $f$'nin sıfırı bulunmayan bir $C(c, r)$ çemberi ve bir $N_q$ nokta sayısı
2. $k = 0, \dots, N_q - 1$ için $z_k = c + r e^{2\pi i k/N_q}$ ve $q_k = f'(z_k) (z_k - c)/(N_q f(z_k))$ olsun
3. $p = 0, 1, \dots, p_{\max}$ için $s_p = \sum_k z_k^p q_k$ olsun
4. $s_0$'ı en yakın $N$ tam sayısına yuvarlayın; bu, diskteki sıfırların sayısıdır
5. @eq:argp-newton ile $e_1, \dots, e_N$ değerlerini hesaplayın
6. $z^N - e_1 z^{N - 1} + \dots + (-1)^N e_N$ polinomunun sıfırlarını döndürün
:::

Go fonksiyonu bütün toplamları noktalar üzerinde tek geçişle hesaplar. Paket ayrıca toplamları @eq:argp-newton ile $P$'nin katsayılarına çevirir.

```go file=examples/N5/zeros/zeros.go region=sums
s := make([]complex128, pmax+1)
for k := 0; k < n; k++ {
    w := cmplx.Rect(r, 2*math.Pi*float64(k)/float64(n))
    z := c + w
    fz := f(z)
    if fz == 0 {
        return nil, ErrZeroOnPath
    }
    q := df(z) / fz * w / complex(float64(n), 0)
    zp := complex(1, 0)
    for p := 0; p <= pmax; p++ {
        s[p] += zp * q
        zp *= z
    }
}
```

::: example ex:argp-power-sums ($e^z - 5z^2$ fonksiyonunun iki sıfırı)
$f(z) = e^{z} - 5z^2$ olsun. Birim çember üzerinde $|5z^2| = 5 > e \ge |e^{z}|$ olduğundan @thm:argp-rouche gereğince $f$'nin birim diskte iki sıfırı vardır. Bunlar gerçektir: $-0.371418$ ve $0.605267$. Üçüncü gerçek sıfır olan $4.7079$ dışarıdadır. $C(0, 1)$ üzerinde @alg:argp-power-sums şu hataları verir.

| $N_q$ | $s_0$ hatası | $0.605267$ sıfırının hatası |
|---|---|---|
| $8$ | $1.9 \cdot 10^{-2}$ | $7.5 \cdot 10^{-3}$ |
| $16$ | $3.2 \cdot 10^{-4}$ | $1.4 \cdot 10^{-4}$ |
| $32$ | $1.1 \cdot 10^{-7}$ | $4.4 \cdot 10^{-8}$ |
| $64$ | $1.1 \cdot 10^{-14}$ | $4.7 \cdot 10^{-15}$ |

Hata $0.605^{N_q}$ gibi azalır. $N_q = 64$ için polinom $z^2 - 0.233849 z - 0.224807$ olur ve gösterilen bütün basamaklar doğrudur.
:::

Bu hız, @exr:argp-delves-lyness alıştırmasında görüldüğü gibi, @prop:cif-trapezoid-error içindeki örtüşme hatasından gelir. Çemberin içindeki bir $a$ sıfırı $(|a|/r)^{N_q}$ büyüklüğünde, dışındaki bir sıfır ise $(r/|a|)^{N_q}$ büyüklüğünde hata ekler. Bu yüzden çember ile bütün sıfırlar arasında bir pay bırakılmalıdır.

$N$ büyük olduğunda Newton özdeşlikleri doğruluğunu yitirir, çünkü verilen sıfırlara sahip polinom kötü koşulludur. Delves ve Lyness yöntemi her seferinde birkaç sıfır için önerdi. $s_0$ büyükse diski daha küçük disklere bölün ve her birini ayrı ele alın.

## Argümanın değişimiyle sayma

$s_0$ sayısı için $f'$ gerekir. Eğri boyunca argümanın değişimi için gerekmez. @eq:argp-winding gereğince, holomorf bir $f$'nin kapalı bir çokgenin içindeki sıfırlarının sayısı, $f$'nin sürekli bir argümanının çokgen boyunca değişiminin $\frac{1}{2\pi}$ katıdır. @alg:cint-index içindeki gibi, $z$'den $z'$'ye kısa bir adımdaki değişim, gerçek değişimin mutlak değeri $\pi$'den küçük kaldığı sürece $\operatorname{Arg}(f(z')/f(z))$ esas argümanıdır.

::: algorithm alg:argp-count (Bir çokgendeki sıfırlar, argümanın değişimiyle)
1. girdi: $f$, kapalı bir çokgenin $v_0, \dots, v_{m-1}$ köşeleri ve kenar başına bir $n$ adım sayısı
2. $s = 0$ olsun
3. her kenar ve kenarın $n$ adımından her $[z, z']$ adımı için:
4. | $f(z) = 0$ ya da $f(z') = 0$ ise hata vererek durun
5. | $|\operatorname{Arg}(f(z')/f(z))| > \pi/4$ ise adımı ikiye bölün ve iki yarıyı ayrı ele alın
6. | değilse $\operatorname{Arg}(f(z')/f(z))$ değerini $s$'ye ekleyin
7. $s/2\pi$'ye en yakın tam sayıyı döndürün
:::

```go file=examples/N5/zeros/zeros.go region=count
total := 0.0
for i, a := range vertices {
    b := vertices[(i+1)%len(vertices)]
    z0, f0 := a, f(a)
    for k := 1; k <= n; k++ {
        z1 := a + (b-a)*complex(float64(k)/float64(n), 0)
        f1 := f(z1)
        d, err := step(f, z0, z1, f0, f1, 0)
        if err != nil {
            return 0, err
        }
        total += d
        z0, f0 = z1, f1
    }
}
return int(math.Round(total / (2 * math.Pi))), nil
```

İkiye bölme kuralı sezgisel bir kuraldır. Bir adımın iki ucundaki değerler, $f$'nin arada kaç kez döndüğünü göstermez. Bir sınır, kuralı güvenli kılar. Adım üzerindeki her $\zeta$ için $|f(\zeta) - f(z)| < |f(z)|$ ise $f(\zeta)/f(z)$, $D(1, 1)$ içinde kalır ve esas argüman gerçek değişimdir. Çokgenin yakınında $|f'| \le M$ ise bu, çokgen boyunca $\min |f|/M$'den kısa adımlar için geçerlidir.

$p(z) = z^5 + 3z + 1$ ve $|\operatorname{Re} z|, |\operatorname{Im} z| < h$ karelerinde, Go fonksiyonu $h = 0.5$, $1$ ve $1.5$ için $1$, $3$ ve $5$ sıfır döndürür ve en çok $74$ tane $p$ değeri kullanır. Bu, @fig:argp-annulus içindeki sıfırlarla uyuşur.

::: check chk:argp-counting
1. $f(z) = z^3 - z$ için $\frac{1}{2\pi i} \oint_{C(0, 2)} z^2 \, \frac{f'(z)}{f(z)} \, dz$ değerini hesaplayın.
2. Üç sıfırın kuvvet toplamları $s_1 = 0$, $s_2 = 2$ ve $s_3 = 0$'dır. Bu sıfırlara sahip polinomu bulun.
3. $f(z) = \sin z$ için $\frac{1}{2\pi i} \oint_{C(0, 3)} \frac{z f'(z)}{f(z)} \, dz = 0$ neden doğrudur?
:::
