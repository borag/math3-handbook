---
title: "Kökler olmadan kararlılık"
source: content/C6-signal-processing/05-z-transform/04-ztrf-stability.md
source_hash: "6e6e0806"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$y[n] = 1.2\, y[n-1] - 0.8\, y[n-2] + 0.3\, y[n-3] + x[n]$ özyinelemesi kararlı mıdır? Bir kübik polinomun köklerini hesaplayabilirdik. Bu kısım cevabı üç bölmeyle verir.

## Birim çemberin içindeki kutuplar

::: theorem thm:ztrf-stability (Bir özyinelemenin kararlılığı) {lean="none: the stability criterion needs the impulse responses of thm:ztrf-rational and the absolute summability of polynomials times powers, which the Lean files do not state"}
Geçmişi sıfır olan @eq:ztrf-recursion özyinelemesinin aktarım fonksiyonu, en sade biçimde $H = B/A$ olsun. Özyineleme, ancak ve ancak $H$'nin her $p \ne 0$ kutbu için $|p| < 1$ ise kararlıdır.
:::

::: proof
Bütün $|p_i| < 1$ olsun. @thm:ztrf-rational[(a)] gereğince $h[n]$, sonlu sayıda örnek dışında, $n^l p_i^n$ terimlerinin sonlu bir toplamıdır. Her $\sum_n n^l |p_i|^n$ toplamı sonludur, dolayısıyla $h \in \ell^1$'dir ve @thm:ltis-stability gereğince sistem kararlıdır.

Şimdi $h \in \ell^1$ olsun ve $w = \frac1z$ koyun. O zaman $\sum_{n \ge 0} h[n] w^n$, $|w| \le 1$ için mutlak yakınsar ve orada modülü en çok $\lVert h \rVert_1$'dir. $|w| < 1$ ve $A \ne 0$ için $B/A$'ya eşittir. $p$, $|p| \ge 1$ olan bir kutupsa, kapalı birim diskteki $w_0 = \frac1p$'de $A = 0$ ve $B \ne 0$'dır. Demek ki $w$, diskin içinden $w_0$'a giderken $B/A$ sınırsızdır, bu bir çelişkidir.
:::

Geçmiş sıfır olmalıdır: $\frac{1}{1 - 2/z}$ formülü kararlı bir sinyale, $n < 0$ için $-2^n$'ye de aittir, ama geçmişi sıfır olan hiçbir özyineleme bunu hesaplamaz. Kutuplar $z$ düzleminde sayılır, dolayısıyla kararlı, çemberin içinde demektir. $0$'daki bir kutbun zararı yoktur.

::: pitfall pit:ztrf-cancelled (Sadeleşmiş bir kutup)
$y[n] = 2y[n-1] + x[n] - 2x[n-1]$ özyinelemesi için $H(z) = \frac{1 - 2/z}{1 - 2/z} = 1$'dir. Bir sistem olarak girdisini geri verir ve kararlıdır. Ama yuvarlamanın $y[0]$'a $10^{-10}$'luk bir hata koyduğunu varsayın. Hata $e[n] = 2e[n-1]$'i izler ve 40 adım sonra $2^{40} \cdot 10^{-10} = 110$'dur. Bu yüzden programın $A$ paydasını, sadeleştirmeden önce, olduğu gibi test edin.
:::

## Schur ve Cohn testi

Buradan sonra $P(z) = z^N + c_1 z^{N-1} + \dots + c_N$, katsayıları gerçek ya da karmaşık olan bir polinom olsun. Özyineleme için $c_j = -a_j$ alın. O zaman $P(z) = z^N A(z)$'dir ve $P$'nin bütün kökleri açık birim diskteyken program güvenlidir.

İşaret farkıyla, $c_N$ köklerin çarpımıdır. $|c_N| \ge 1$ ise bir kökün modülü en az $1$'dir. $|c_N| < 1$ ise henüz hiçbir şey bilmeyiz, ama dereceyi bir düşürebiliriz. Araç, ters çevrilmiş $P^*(z) = z^N\, \overline{P(1/\bar z)} = 1 + \bar c_1 z + \dots + \bar c_N z^N$ polinomudur. $|z| = 1$ için $1/\bar z = z$'dir, dolayısıyla $|P^*(z)| = |P(z)|$'dir. $\gamma = c_N = P(0)$ koyun. O zaman $P - \gamma P^*$'ın sabit terimi $0$'dır, dolayısıyla onu $z$'ye bölebiliriz.

::: theorem thm:ztrf-schur-cohn (Schur ve Cohn testi) {lean="none: this library has only part (a), not the step and the test itself"}
$P$, derecesi $N \ge 1$ olan, katsayıları karmaşık bir monik polinom olsun ve $\gamma = P(0)$ olsun.

(a) $|\gamma| \ge 1$ ise $P$'nin $|z| \ge 1$ olan bir kökü vardır.

(b) $|\gamma| < 1$ ise
$$ Q(z) = \frac{P(z) - \gamma P^*(z)}{(1 - |\gamma|^2)\, z} $$ {#eq:ztrf-schur-step}
derecesi $N - 1$ olan bir monik polinomdur. $P$'nin bütün kökleri, ancak ve ancak $Q$'nun bütün kökleri açık birim diskteyse açık birim disktedir.

(c) $P_N = P$ ile başlayın. $\gamma_n = P_n(0)$ için $|\gamma_n| < 1$ olduğu sürece, $P_{n-1}$, $P_n$'nin $Q$'su olsun. $P$'nin bütün kökleri, ancak ve ancak bu süreç $P_0 = 1$'e ulaşıyorsa, yani $n = N, N-1, \dots, 1$ için $|\gamma_n| < 1$ ise açık birim disktedir.
:::

::: proof
(a) $N$ kökün çarpımı $(-1)^N \gamma$'dır. Hepsinin modülü $1$'den küçük olsaydı çarpımınki de öyle olurdu.

(b) $P - \gamma P^*$'da $z^N$'nin katsayısı $1 - \gamma \bar \gamma$, sabit terim $0$'dır. Demek ki $Q$ moniktir ve derecesi $N - 1$'dir. $G = P - \gamma P^* = (1 - |\gamma|^2)\, z\, Q$ koyun.

$P$'nin bütün kökleri açık diskte olsun. Birim çember üzerinde $P \ne 0$'dır ve şu geçerlidir:
$$ |P(z) - G(z)| = |\gamma|\, |P^*(z)| = |\gamma|\, |P(z)| < |P(z)| . $$ {#eq:ztrf-rouche}
Rouché teoremi (@thm:argp-rouche) gereğince $G$'nin açık diskteki sıfırlarının sayısı $P$'ninkiyle aynıdır, yani $N$'dir. Bunlardan biri, $z$ çarpanından gelen, $0$'daki sıfırdır. Öteki $N - 1$ sıfır $Q$'nun bütün kökleridir.

Şimdi $Q$'nun bütün kökleri açık diskte olsun. O zaman $G$'nin orada $N$ sıfırı vardır, çember üzerinde ise hiç sıfırı yoktur. Çemberin bir $z_0$ noktası için $P(z_0) = 0$ ise $|P^*(z_0)| = |P(z_0)| = 0$ ve $G(z_0) = 0$'dır, bu bir çelişkidir. Demek ki çember üzerinde $P \ne 0$'dır, orada @eq:ztrf-rouche geçerlidir ve aynı teorem gereğince $P$'nin açık diskte $N$ sıfırı vardır.

(c) Süreç, kökü olmayan $P_0 = 1$'e ulaşırsa, (b) gereğince $P_1, P_2, \dots, P_N$'nin bütün kökleri açık disktedir. Süreç $|\gamma_n| \ge 1$ olan $P_n$'de durursa, (a) gereğince $P_n$'nin açık diskin dışında bir kökü vardır. (b) gereğince $P_{n+1}, \dots, P_N$'nin de vardır.
:::

$\gamma_N, \dots, \gamma_1$ sayıları **Schur-Cohn testi**nin (Schur-Cohn test) test sayılarıdır. Gerçek katsayılar için gerçektirler. Bir duruş, bir kökün birim çemberin üzerinde ya da dışında olduğunu söyler, daha fazlasını söylemez. Örneğin $z - 1$ ve $z - 2$ hemen durur; $z^2 + \frac52 z + 1$ ise, kökleri $-\frac12$ ve $-2$ olduğu hâlde, $\gamma_2 = 1$ ile durur.

::: example ex:ztrf-schur-cohn (Üç katsayı)
Kısmın başındaki özyineleme için $c = (-1.2,\ 0.8,\ -0.3)$'tür. Birinci test sayısı $\gamma_3 = -0.3$ ve $1 - \gamma_3^2 = 0.91$'dir. @eq:ztrf-schur-step adımı $c_1$'in yerine $\frac{-1.2 + 0.3 \cdot 0.8}{0.91} = -1.05495$, $c_2$'nin yerine $\frac{0.8 - 0.3 \cdot 1.2}{0.91} = 0.48352$ koyar. Demek ki $\gamma_2 = 0.48352$ ve $\gamma_1 = \frac{-1.05495\, (1 - \gamma_2)}{1 - \gamma_2^2} = \frac{-1.05495}{1.48352} = -0.71111$'dir. Üçünün de modülü $1$'den küçüktür, dolayısıyla özyineleme kararlıdır. En büyük kökün modülü $0.67354$'tür. Şimdi $0.3$'ü $0.7$ yapın. Test sayıları $-0.7$, $-0.07843$ ve $-1.36170$'tir ve özyineleme kararsızdır.
:::

::: algorithm alg:ztrf-schur-cohn (Katsayılardan kararlılık)
1. girdi: $P$'nin $c_0 = 1, c_1, \dots, c_N$ katsayıları.
2. $n = N, N-1, \dots, 1$ için:
3. | $\gamma = c_n$ olsun; $\lvert \gamma \rvert \ge 1$ ise “kararlı değil” döndürün
4. | $0 \le j \le n - 1$ için, hepsini aynı anda, $c_j$'nin yerine $(c_j - \gamma\, \bar c_{n-j}) / (1 - \lvert \gamma \rvert^2)$ koyun
5. “kararlı” döndürün
:::

```go file=examples/C6/ztransform/schurcohn.go region=schur-cohn
c = append([]complex128(nil), c...)
for n := len(c) - 1; n > 0; n-- {
    k := c[n]
    test = append(test, k)
    m := real(k)*real(k) + imag(k)*imag(k)
    if m >= 1 {
        return test, false
    }
    q := make([]complex128, n)
    for j := range q {
        q[j] = (c[j] - k*cmplx.Conj(c[n-j])) / complex(1-m, 0)
    }
    c = q
}
return test, true
```

Test yaklaşık $\frac{N^2}{2}$ çarpma ve bir o kadar bölme gerektirir. Derecesi en çok 8 olan 10 000 rastgele polinomda program, hesaplanmış köklerle aynı cevabı verir.

$N = 2$ ve gerçek katsayılar için kararlı özyinelemeler, @fig:ztrf-triangle içindeki $|a_2| < 1$, $|a_1| < 1 - a_2$ üçgenini oluşturur (@exr:ztrf-triangle).

::: figure fig:ztrf-triangle {fig=c6-ztrf-triangle width=0.7}
Kararlı $y[n] = a_1 y[n-1] + a_2 y[n-2] + x[n]$ özyinelemeleri (kenarları olmadan gri üçgen). Kesikli $a_1^2 + 4 a_2 = 0$ parabolünün altında kutuplar, $r^2 = -a_2$ olan bir $re^{\pm i\theta}$ çiftidir, üstünde ise gerçektir. Noktalar: özyinelemesi kararlı olan örnek noktalar. Çarpılar: özyinelemesi kararsız olan örnek noktalar.
:::

::: check chk:ztrf-stability
1. $y[n] = -0.5\, y[n-2] + x[n]$ kararlı mıdır? Kutupları bulun ve sonra testi çalıştırın.
2. Testi $P(z) = z^3 - 0.9 z^2 + 0.5 z + 0.2$ için çalıştırın.
3. Bütün $a_j \ge 0$ ve $\sum_j a_j \ge 1$ olsun. Programın kararlı olmadığını gösterin. $P(1)$'e bakın.
:::
