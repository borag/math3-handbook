---
title: Dönüm noktası
source: content/C1-numerical-analysis/12-stiffness/07-stf-milestone.md
source_hash: "de121806"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 11 ve bu bölüm, Dahlquist'in iki teoremine dayanır. Bu teoremler doğrusal çok adımlı bir yönteme iki yönden bakar. Birincisi sabit bir problemde $h \to 0$ olmasına izin verir. İkincisi $h$'yi sabitler ve problemin istediği kadar katı olmasına izin verir.

| | Denklik teoremi ve birinci engel | İkinci engel |
| --- | --- | --- |
| Soru | $h \to 0$ iken değerler yakınsar mı? | Katı doğrusal problemlerde değerler her $h$ için sınırlı kalır mı? |
| Koşul | sıfır kararlılık: $\rho$'nun kökleri (@def:lmm-zero-stable) | A-kararlılık: her $\operatorname{Re} z \le 0$ için $\rho - z \sigma$'nın kökleri (@def:stf-a-stable) |
| Ne verir | tutarlı ve sıfır kararlı olmak, yakınsak olmakla aynıdır (@thm:lmm-equivalence) | $\lambda$'dan gelen bir sınır olmadan her adım için bir sınır |
| Neyi yasaklar | çift $k$ için $k + 2$'nin, tek $k$ için $k + 1$'in, açık yöntemler için $k$'nin üzerindeki mertebe (@thm:lmm-first-barrier) | 2'nin üzerindeki mertebe ve mertebe 2'de $C > -\frac{1}{12}$ (@thm:stf-second-barrier) |
| Neye izin verir | her mertebeden Adams yöntemleri, $k = 6$'ya kadar BDF | yamuk yöntemi ve BDF2 |

Birinci teorem her problem hakkındadır ve engeli yüksek mertebelere hâlâ izin verir. İkincisi katı problemler sınıfı hakkındadır ve engeli serttir: A-kararlı çok adımlı bir yöntem, yamuk yönteminden daha doğru değildir. İki ispat da yöntemin bir özelliğini bir polinomun köklerinin nerede olduğu hakkında bir önermeye çevirir, sonra bu köklerde karmaşık analiz kullanır.

## Engelle yaşamak

Uygulamadaki katı çözücüler, ikinci engelin çevresinden üç yolla dolaşır.

1. *Daha zayıf kararlılık.* Mertebesi 3'ten 6'ya kadar olan BDF yöntemleri, @fig:stf-bdf-regions içindeki açılarla A($\alpha$)-kararlıdır. Birçok katı problemin büyük özdeğerleri negatif gerçek eksenin yakınındadır ve bunlar için bir sektör yeterlidir. C. W. Gear ile başlayan BDF kodları [@gear1971] mertebeyi ve adımı değiştirir ve her Newton yinelemesinde $I - h \beta_k J$ matrisiyle $n$ boyutunda tek bir sistem çözer. Bu, bir adımı ucuz yapar. Sınırlar şunlardır: mertebe en çok 5 ya da 6'dır ve sanal eksene yakın özdeğerler sektörün dışında kalır.
2. *Tek adımlı yöntemler.* Kapalı Runge-Kutta yöntemleri doğrusal çok adımlı yöntemler değildir ve engel onlara uygulanmaz. Üç aşamalı Radau IIA yönteminin mertebesi 5'tir ve L-kararlıdır. Her adım daha büyük bir sistem çözer ama adımlar uzun olabilir ve yöntem hızlı bileşenleri tamamen söndürür. Yüksek doğruluk istenen ve sanal eksene yakın özdeğerleri olan problemlere uygundur.
3. *Düşük mertebe.* Orta doğruluk için yamuk yöntemi ve BDF2 çoğu zaman yeterlidir ve uygulaması da çözümlemesi de basittir.

Değişken adımlı BDF2 programı, çok adımlı bir kodun işini gösterir. $w = h_n/h_{n - 1}$ adım oranıyla yöntem, $y_{n - 1}$, $y_n$ ve $y_{n + 1}$'i bir ikinci derece polinomla interpole eder ve bu polinomun $t_{n + 1}$'deki türevinin $f(t_{n + 1}, y_{n + 1})$'e eşit olmasını ister. Her adım, $z = y_{n + 1}$ için $z = g + c f(t_{n + 1}, z)$ denklemini Newton yöntemiyle çözer. Başlangıç değeri doğrusal ekstrapolasyondan gelir.

```go file=examples/C1/stiff/stiff.go region=bdf-variable
// solve z = g + c f(t, z) by Newton's method from the given z
for it := 0; it < 10; it++ {
    fz := f(t, z)
    res.Evals++
    r := make([]float64, n)
    for i := range r {
        r[i] = -(z[i] - g[i] - c*fz[i])
    }
    J := jac(t, z)
    M := make([][]float64, n) // I - c J
    for i := range M {
        M[i] = make([]float64, n)
        for j := range M[i] {
            M[i][j] = -c * J[i][j]
        }
        M[i][i]++
    }
    d := solve(M, r)
    small := true
    for i := range z {
        z[i] += d[i]
        if math.Abs(d[i]) > 1e-12*(1+ode.Norm(z)) {
            small = false
        }
    }
    if small {
        return z, true
    }
}
```

Cildin üç çözücüsü, @eq:stf-robertson Robertson problemi üzerinde, $[0, 40]$ aralığında ve $10^{-6}$ bağıl toleransla şöyle karşılaştırılır. Tablo kabul edilen adımları, $f$ değerlendirmelerini, reddedilen adımları ve $t = 40$'ta bir bileşenin bir referans çözüme göre en büyük bağıl hatasını verir.

| Çözücü | Adım | $f$ değerlendirmesi | Reddedilen | Bağıl hata |
| --- | --- | --- | --- | --- |
| Radau IIA, 3 aşama | 23 | 1026 | 0 | $7.2 \cdot 10^{-8}$ |
| BDF2 | 393 | 987 | 3 | $5.6 \cdot 10^{-5}$ |
| Dormand-Prince | 36140 | 296305 | 13244 | $2.1 \cdot 10^{-2}$ |

Açık çift, kapalı çözücülerin üç yüz katı iş yapar ve en kötü cevabı verir. Hata testi $1 + \lvert y_i \rvert$'e göre bağıldır ve bu, küçük $y_2$'yi çözümlemez. Adımlarının dörtte birinden fazlası kararlılık sınırında reddedilir. İki kapalı çözücü yaklaşık aynı sayıda $f$ değerlendirmesi kullanır. Radau IIA bunları az sayıda uzun adımdaki Newton yinelemelerinde harcar, BDF2 ise daha düşük mertebeli çok sayıda ucuz adımda harcar. Sayımlar Jacobi matrislerini ve LU ayrışımlarını hesaba katmaz. Büyük $n$ için bunlar baskındır ve orada BDF kodlarının daha ucuz sistemleri kendini öder.

## Cildin inşa ettikleri

Son bölüm, cildin araçlarının çoğunu kullandı. Yuvarlamayı ve koşulluluğu Bölüm 1'den, aşama denklemleri için Newton yöntemini Bölüm 2'den aldı. Kolokasyon yöntemleri Bölüm 3 ve 6'daki interpolasyona ve kuadratüre, Newton matrisleri Bölüm 7'deki Gauss yok etmesine, bir sistemin katılığı da Bölüm 9'daki özdeğerlere dayanır. Yöntemlerin kendisi Bölüm 10 ve 11'den gelir. Cildin örüntüsü burada yinelenir: bir yöntem bir yaklaşımdan türetilir, hatası ispatlanır, kararlılığı çözümlenir ve bir program ikisini de kontrol eder.

::: check chk:stf-milestone
1. Bu yöntemlerden hangileri ikinci engel tarafından dışlanır: mertebesi 3 olan A-kararlı 3 adımlı bir yöntem, mertebesi 3 olan A($80°$)-kararlı 3 adımlı bir yöntem, mertebesi 6 olan A-kararlı bir kapalı Runge-Kutta yöntemi?
2. BDF2 neden adım başına Radau IIA'dan daha az $f$ değerlendirmesi ister ve neden daha çok adım ister?
3. Tablodaki açık çiftin neden bu kadar çok adımı reddettiğine dair iki neden söyleyin.
:::
