---
title: "Katsayıları yuvarlamak"
source: content/C6-signal-processing/05-z-transform/08-ztrf-realization.md
source_hash: "d6347734"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi 8 olan keskin bir alçak geçiren filtre tasarlıyor, katsayılarını dört ondalık basamağa yuvarlıyor ve filtreyi başlatıyoruz. Çıktı sınırsız büyüyor. Ne ters gitti?

## Keskin bir filtre

Filtre $\omega_c = 0.05\pi$'ye kadar olan frekansları geçirir. Kazancın karesi olarak
$$ |G(i\Omega)|^2 = \frac{1}{1 + e^2\, T_8(\Omega/\Omega_c)^2} , \qquad \Omega_c = \tan\frac{\omega_c}{2} , $$ {#eq:ztrf-chebyshev}
ifadesini kullanırız; burada $T_8$, derecesi 8 olan [[chebyshev-polynomial|Chebyshev polinomu]]dur (@def:bap-chebyshev-t). $|\Omega| \le \Omega_c$ için kazancın karesi $1$ ile $\frac{1}{1 + e^2}$ arasında gidip gelir, dışarıda ise $T_8$ hızla büyür. Alt değeri, 1 kazancına göre $-0.5$ dB seçeriz, yani $1 + e^2 = 10^{0.05}$ ve $e = 0.34931$. Bu bir Chebyshev filtresidir.

Kutupları, karmaşık $u$ için de geçerli olan $T_8(\cos u) = \cos 8u$'dan çıkar. $\mu = \frac18 \operatorname{arsinh}\frac1e$ ve $\theta_k = \frac{(2k-1)\pi}{16}$ ile sol yarı düzlemdeki kutuplar şunlardır:
$$ s_k = \Omega_c\, (-\sinh\mu\, \sin\theta_k + i\cosh\mu\, \cos\theta_k) , \qquad k = 1, \dots, 8 . $$ {#eq:ztrf-chebyshev-poles}
Gerçekten $s_k = i\Omega_c \cos(\theta_k - i\mu)$ ve $\cos(8\theta_k - 8i\mu) = \pm i\sinh 8\mu = \pm\frac ie$'dir, dolayısıyla orada $1 + e^2 T_8^2 = 0$'dır. Bilineer dönüşüm özyinelemeyi verir. Geçirme bandı dar olduğundan bütün kutupları $z = 1$'in yakınındadır. En büyük modül $0.9932$'dir, dolayısıyla filtre kararlıdır.

## Tek bir filtrenin iki biçimi

::: definition def:ztrf-sections (Doğrudan biçim, ikinci mertebeden bölümler) {lean="none: the direct form and the second-order sections are a description of a computation, a cascade of recursions with real coefficients, and not a mathematical statement to state in Lean"}
Bir özyinelemenin *doğrudan biçimi* @eq:ztrf-recursion eşitliğini olduğu gibi hesaplar. Bir **ikinci mertebeden bölüm** (second-order section), $M \le 2$, $N \le 2$ olan ve katsayıları gerçek olan bir özyinelemedir. Bölümler hâlindeki bir filtre, sinyali art arda birkaç bölümden geçirir.
:::

@prop:ztrf-rules[(e)] gereğince bir zincirin aktarım fonksiyonu çarpımdır. Her gerçek özyineleme bu biçimde yazılabilir, çünkü gerçek $A$ ve $B$ polinomları, derecesi en çok 2 olan gerçek çarpanların çarpımlarıdır.

::: algorithm alg:ztrf-sections (Bir filtreyi ikinci mertebeden bölümlerle çalıştırma)
1. girdi: bir $x$ sinyali ve $b_0, b_1, b_2$ filtre katsayıları ile $a_1, a_2$ katsayıları olan bölümler.
2. her bölüm için: $u = v = 0$ ile başlayın ve sırayla her $x$ örneği için:
3. | $y = b_0 x + u$ olsun
4. | $u$'nun yerine $b_1 x + a_1 y + v$, $v$'nin yerine $b_2 x + a_2 y$ koyun
5. | $y$ çıktısı bir sonraki bölümün girdisidir
6. çıktı: son bölümün çıktısı.
:::

```go file=examples/C6/ztransform/sections.go region=sections
y := append([]float64(nil), x...)
for _, s := range sections {
    u, v := 0.0, 0.0
    for n, in := range y {
        out := s.B[0]*in + u
        u = s.B[1]*in + s.A[0]*out + v
        v = s.B[2]*in + s.A[1]*out
        y[n] = out
    }
}
return y
```

Bir bölüm iki sayı saklar ve örnek başına beş çarpma gerektirir, dolayısıyla 8 mertebesi, doğrudan biçimdeki $17$'ye karşı, $20$ çarpma gerektirir.

Şimdi yalnızca $a_j$ sayılarını yuvarlayın. (Filtre katsayılarının, dışarıda tuttuğumuz ortak bir çarpanı vardır.) Doğrudan biçimde bunlar dört ondalık basamakla $7.7714, -26.4727, 51.6260, \dots, -0.8353$'tür. En büyük kutbun modülü $0.9932$'den $1.1839$'a gider ve filtre kararsızdır. Bölümlerde en büyük modül hâlâ $0.9932$'dir. Bkz. @fig:ztrf-rounding.

::: figure fig:ztrf-rounding {fig=c6-ztrf-rounding width=1}
Mertebesi 8 olan filtrenin $z = 1$ yakınındaki kutupları, birim çemberin bir parçasıyla. Çemberler: kesin kutuplar. Çarpılar: dört ondalık basamağa yuvarladıktan sonraki kutuplar. (a) Doğrudan biçim. Yuvarlanmış üç kutup çemberin dışında, biri $1$'dedir. (b) Bölümler. Çarpılar, kesin kutupların çemberlerinin içindedir.
:::

## Bir kutup ne kadar uzağa gider

::: proposition prop:ztrf-sensitivity (Basit bir kökün hareketi) {lean="none: the motion of a simple root under small changes of the coefficients needs the implicit function theorem for polynomials with a bound in a disc, which Mathlib does not give in this form"}
$P(z) = z^N + c_1 z^{N-1} + \dots + c_N$'nin basit kökü $p$ ve öteki kökleri $p_2, \dots, p_N$ olsun. Aşağıdaki özelliği olan $\varepsilon_0 > 0$, $\rho > 0$ ve $C$ vardır. Katsayılar, $\varepsilon = \max_k |e_k| \le \varepsilon_0$ ile $c_k + e_k$ olarak değişirse, yeni polinomun $|\tilde p - p| < \rho$ olan tam olarak bir $\tilde p$ kökü vardır ve şu geçerlidir:
$$ \Big|\, \tilde p - p + \frac{\sum_{k=1}^{N} e_k\, p^{N-k}}{\prod_{j=2}^{N} (p - p_j)} \,\Big| \le C \varepsilon^2 . $$ {#eq:ztrf-sensitivity}
:::

Demek ki tek bir $c_k$'deki bir $e$ hatası kökü yaklaşık olarak, $-e\, p^{N-k}$'nin öteki köklere uzaklıkların çarpımına oranı kadar kaydırır. Özyineleme için $c_k = -a_k$'dir ve $a_k$'deki bir hata kutbu, $+$ işaretiyle, aynı sayı kadar kaydırır. Bu, @eq:flp-root-shift kök kaymasının kalanıyla birlikte hâlidir. İspat @exr:ztrf-sensitivity alıştırmasıdır.

::: example ex:ztrf-sensitivity (İki biçim, iki çarpım)
Mertebesi 8 olan filtre için $0.9656 + 0.0304i$ kutbunun küçük uzaklıklarda yedi komşusu vardır ve $1/\prod_j |p - p_j| = 6.4 \cdot 10^6$'dır. Dört ondalık basamak her katsayıda $5 \cdot 10^{-5}$'lik bir hataya izin verir. O zaman birinci mertebeden terim $300$'den büyük olabilir, dolayısıyla kestirim hiçbir şey söylemez ve kutup uzağa gidebilir. Program, kararlı bir doğrudan biçimi dokuz ondalık basamaktan başlayarak bulur. Aynı kutbun kendi bölümünde tek bir komşusu, eşleniği vardır; uzaklığı $2 \cdot 0.0304 = 0.0608$'dir. Çarpan $16.4$'tür ve kutup $0.002$'den daha az yer değiştirir.
:::

Kökler birbirine yakınken katsayılardan köklere dönüşümün [[condition-number|koşul sayısı]] büyüktür. Bu yüzden çarpanlar hâlinde tasarlayın, çarpanlar hâlinde saklayın ve çarpanlar hâlinde çalıştırın.

::: check chk:ztrf-realization
1. $y[n] = 1.8\, y[n-1] - 0.8181\, y[n-2] + x[n]$ bölümünün kutupları $0.9 \pm 0.09i$'dir. $a_2$'deki $0.001$'lik bir hata, birinci mertebeden, $0.9 + 0.09i$ kutbunu ne kadar kaydırır?
2. Önerme neden basit bir kök ister? Küçük $e > 0$ için $z^2 - e$'ye bakın.
3. On bölüm örnek başına kaç çarpma gerektirir ve aynı filtrenin doğrudan biçimi kaç çarpma gerektirir?
:::
