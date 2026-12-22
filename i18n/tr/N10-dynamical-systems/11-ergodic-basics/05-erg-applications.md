---
title: Uygulamalar
source: content/N10-dynamical-systems/11-ergodic-basics/05-erg-applications.md
source_hash: "e9ede868"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2$'nin kuvvetleri $2, 4, 8, 16, 32, 64, 128, 256, 512, 1024$ diye başlar. Bu sayıların ilk basamakları eşit dağılmaz: @fig:erg-benford, $n \le 1000$ için bunları sayar. $1$ rakamı $301$ kez, $9$ rakamı yalnızca $45$ kez ilk basamakta yer alır.

::: figure fig:erg-benford {fig=n10-erg-benford panels=1 width=1.0}
$2^n$, $n = 1, \ldots, 1000$ sayılarının ilk basamağı $d$'nin sıklıkları sütunlarla, $\log_{10}(1 + 1/d)$ sayıları noktalarla gösterilmiştir. Sayımlar $301, 176, 125, 97, 79, 69, 56, 52, 45$'tir ve her biri $1000 \log_{10}(1 + 1/d)$ değerinden en çok $0.0025 \cdot 1000$ uzaktadır.
:::

::: definition def:erg-benford (Benford yasası)
Pozitif sayılardan oluşan bir dizi her $d = 1, \ldots, 9$ için aşağıdaki koşulu sağlıyorsa, bu dizi **Benford yasası**na (Benford's law) uyar. İlk $N$ teriminden ondalık yazımda ilk basamağı $d$ olanların oranı, $N \to \infty$ iken $\log_{10}(1 + 1/d)$ değerine yakınsar.
:::

$\log_{10}(1 + 1/d)$ sayılarının toplamı $\log_{10} 10 = 1$ eder. Bu sayılar $0.30103$, $0.17609$, $0.12494$, $0.09691$, $0.07918$, $0.06695$, $0.05799$, $0.05115$ ve $0.04576$'dır.

::: proposition prop:erg-benford (İkinin kuvvetlerinin ilk basamakları)
$2^n$, $n \ge 1$ dizisi için Benford yasası geçerlidir.
:::

::: proof
$2^n = 10^{m + s}$ yazalım. Burada $m$ bir tam sayıdır ve $s = n \log_{10} 2 \bmod 1$ olur. $2^n$ sayısının ilk basamağı $10^s$'nin tam kısmıdır. Bu yüzden ilk basamak, ancak ve ancak $\log_{10} d \le s < \log_{10}(d + 1)$ ise $d$ olur. $\log_{10} 2$ sayısı irrasyoneldir: $p, q \ge 1$ için $\log_{10} 2 = p/q$ olsaydı $2^q = 10^p$ elde ederdik, ama $5$ sayısı $10^p$'yi böler, $2^q$'yu bölmez. Dolayısıyla $n \log_{10} 2$ sayısı $1$ modülünde eşit dağılımlıdır (@sec:erg-weyl). $s$ değeri $[\log_{10} d, \log_{10}(d + 1))$ aralığında kalan $n \le N$ sayılarının oranı, bu aralığın uzunluğuna yakınsar.
:::

İspat, saymak için iki yol önerir ve paket bunları karşılaştırır. Biri $2^n$ sayısını kesin olarak tutar. Öbürü basamağı, kayan noktalı sayılarla $n \log_{10} 2$ değerinden okur.

::: algorithm alg:erg-benford (İkinin kuvvetlerinin ilk basamakları)
1. girdi: bir $N$ sınırı
2. kesin yöntem: $2^n$ sayısını $10^9$ tabanında basamaklar olarak tutun; $n = 1, \ldots, N$ için sayıyı eldelerle iki katına çıkarın ve ilk ondalık basamağı $10^9$ tabanındaki en üst basamaktan okuyun
3. logaritmayla: $n = 1, \ldots, N$ için $s \leftarrow n \log_{10} 2 \bmod 1$ olsun ve $\lfloor 10^s \rfloor$ basamağını sayın
4. iki sayım tablosunu karşılaştırın
:::

`ergodic` paketindeki `LeadingDigits` fonksiyonu kesin yöntemdir.

```go file=examples/N10/ergodic/ergodic.go region=benford
var c [10]int
limbs := []uint64{1}
for n := 1; n <= N; n++ {
    carry := uint64(0)
    for i, v := range limbs {
        v = 2*v + carry
        limbs[i], carry = v%1e9, v/1e9
    }
    if carry > 0 {
        limbs = append(limbs, carry)
    }
    top := limbs[len(limbs)-1] // 1 <= top < 10^9
    for top >= 10 {
        top /= 10
    }
    c[top]++
}
return c
```

$N = 10^5$ için sayımlar $30\,102$, $17\,611$, $12\,492$, $9692$, $7919$, $6695$, $5797$, $5116$ ve $4576$'dır; bunların karşılığı, yukarıdaki listeden gelen $10^5 \log_{10}(1 + 1/d)$ değerleridir. Test, $N = 2000$ için $10^9$ tabanındaki basamakları Go'nun `math/big` paketiyle, $N = 10^5$ için de iki yöntemi birbiriyle karşılaştırır. Logaritma yönteminin bir tuzağı vardır. $n = 1, 2, 3$ için $2^n$ sayısının kendisi bir basamaktır. Bu yüzden $s$ tam olarak $\log_{10} d$ olur ve yuvarlama $10^s$ değerini $d$'nin biraz altına düşürebilir. $4 \le n \le 10^5$ için kesir kısım hiçbir $\log_{10} d$ değerine $1.66 \times 10^{-6}$'dan fazla yaklaşmaz. Bu, yaklaşık $10^{-11}$ olan yuvarlama hatasından çok büyüktür.

Aynı düşünce daha fazlasını ispatlar. Dönme sayısı irrasyonel olan bir çember homeomorfizması (@def:rotn-circle-homeomorphism), Bölüm 6'daki Denjoy örneğinin gösterdiği gibi, bir dönmeye eşlenik olmak zorunda değildir. Yine de ortalamaları iyi davranır.

::: theorem thm:erg-circle-homeo (Çember homeomorfizmaları)
Dönme sayısı $\rho$ irrasyonel olan bir $f$ çember homeomorfizması tek türlü ergodiktir.
:::

::: proof
$h$, @thm:rotn-poincare içindeki ve $h \circ f = R_\rho \circ h$ eşitliğini sağlayan yarı eşleniklik olsun. $J$ de $f$'nin bir değişmez integrali olsun. $\psi \in C(\mathbb{S})$ için $K(\psi) = J(\psi \circ h)$ yazalım. O zaman $K$ pozitiftir, $K(1) = 1$ olur ve $K(\psi \circ R_\rho) = J(\psi \circ h \circ f) = K(\psi)$ elde edilir. @thm:erg-rotation gereğince $K(\psi) = \int_0^1 \psi \, dt$ olur.

Geriye, verilen bir $\varphi \in C(\mathbb{S})$ fonksiyonunu $\psi \circ h$ biçimindeki fonksiyonlar arasına sıkıştırmak kalır. $h^{-1}(t)$ lifleri ayrık noktalar ve kapalı yaylardır, bu yüzden yay olanlar yalnızca sayılabilir çoklukta olabilir. $\varepsilon > 0$ sabitleyelim ve $x$ ile $y$ arasındaki uzaklık en çok $\delta$ olduğunda $|\varphi(x) - \varphi(y)| < \varepsilon$ olacak biçimde bir $\delta > 0$ seçelim. $m \ge 2$ alalım ve $s_j = c + j/m$, $0 \le j < m$ noktalarının lifleri tek noktalı $\{x_j\}$ olacak biçimde $c$ seçelim. $h$'nin azalmayan bir yükseltmesi olduğundan, $[s_j, s_{j+1}]$ yayının ters görüntüsü $x_j$'den $x_{j+1}$'e giden $I_j$ yayıdır. Bu $m$ yay çemberi örter ve yalnızca uçlarında kesişir. Bu yüzden bunlardan $1/\delta$'dan azı $\delta$'dan uzundur.

$M_j^+$ ve $M_j^-$, $\varphi$'nin $I_j$ üzerindeki maksimumu ve minimumu olsun. O zaman $1/\delta$'dan az sayıdaki $j$ değeri dışında $M_j^+ - M_j^- < \varepsilon$ olur. Bu istisnai değerlerde fark en çok $2\|\varphi\|$'dir. $\psi^+$ parçalı doğrusal olsun. $[s_j + \eta, s_{j+1} - \eta]$ üzerinde $M_j^+$'ya ve $s_j$ noktasında $\max(M_{j-1}^+, M_j^+)$'ya eşit olsun. Burada $\eta > 0$ o kadar küçük seçilsin ki $\int_0^1 \psi^+ \, dt \le \frac1m \sum_j M_j^+ + \frac\varepsilon2$ olsun. O zaman $[s_j, s_{j+1}]$ üzerinde $\psi^+ \ge M_j^+$ olur. Dolayısıyla her $I_j$ üzerinde, yani her yerde $\psi^+ \circ h \ge \varphi$ olur. $\psi^-$ fonksiyonunu da $M_j^-$ değerlerinden aynı biçimde kurarsak $\psi^- \circ h \le \varphi$ elde ederiz. $J$'nin pozitifliğinden
$$ \int_0^1 \psi^- \, dt \le J(\varphi) \le \int_0^1 \psi^+ \, dt , \qquad \int_0^1 (\psi^+ - \psi^-) \, dt \le \varepsilon + \frac{2\|\varphi\|}{m \delta} + \varepsilon . $$
$m$ büyük olduğunda sağ taraf $3\varepsilon$'dan küçüktür. Bu sınırlar $J$'ye bağlı değildir, dolayısıyla $J(\varphi)$ belirlidir.
:::

Dönmenin kendisi için, @sec:erg-weyl gereğince her yörünge bir $[a, b)$ yayını $b - a$ sıklığıyla ziyaret eder ve sapma hatayı sınırlar. Altın oran $\alpha$, $x = 0$ ve $N = 10^5$ için $N D_N^* = 2.6133$ olur. Böylece yay, payına düşen $10^5 (b - a)$ noktayı en çok $5.23$ nokta farkla alır.

::: check chk:erg-applications
1. $2^{10}$ sayısının ilk basamağı kaçtır ve $10 \log_{10} 2 \bmod 1$ hangi aralıktadır?
2. $3^n$ dizisi için Benford yasası geçerli midir? $10^n$ dizisi için?
3. @thm:erg-circle-homeo ispatında, $h^{-1}(t)$ liflerinden neden yalnızca sayılabilir çoklukta tanesi yaydır?
:::
