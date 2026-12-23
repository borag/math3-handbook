---
title: "Hesaplama"
source: content/T5-local-fields/11-hilbert-symbol/09-lqfm-computing.md
source_hash: "b7eea727"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Formüller ve sınıflandırma kısa programlardır. Birincisi sembolü bulur.

::: algorithm alg:lqfm-hilbert (Hilbert sembolü)
Girdi: sıfırdan farklı $a$ ve $b$ tam sayıları ve $\mathbb{Q}$'nun bir $v$ yeri. Çıktı: $(a, b)_v$.

1. $v = \infty$ ise, $a < 0$ ve $b < 0$ olduğunda $-1$'i, olmadığında $1$'i döndürün.
2. $v = p$ olsun. Olabildiğince çok kez $p$'ye bölün ve $a = p^\alpha u$ ve $b = p^\beta w$ yazın.
3. $p = 2$ ise $u$ ve $w$'yi $8$ modülünde bulun ve @eq:lqfm-two formülünün işaretini döndürün.
4. $p$ tek sayıysa $s = (-1)^{\alpha\beta(p - 1)/2}$ ile başlayın. $\beta$ tek sayıysa $s$'yi $\left(\frac up\right)$ ile çarpın. $\alpha$ tek sayıysa $s$'yi $\left(\frac wp\right)$ ile çarpın. $s$'yi döndürün.
:::

$\left(\frac up\right)$ sembolü, $u^{(p - 1)/2}$'nin $p$ modülündeki sınıfıdır ve tekrarlı kare alma yaklaşık $\log_2 p$ adım gerektirir. Kesirler için $\left( \frac mn, b \right) = (mn, b)$ kullanıyoruz. $a$ ve $b$ sayılarını çarpanlarına ayırmak gerekmez. Ama $\mathbb{Q}$ üzerindeki bir denklemin bütün kötü yerlerini bulmak için katsayıları bölen asallar gerekir.

```go file=examples/T5/hilbert/hilbert.go region=symbol
// Symbol returns the Hilbert symbol (a, b) at the place p.
func Symbol(a, b, p int64) int {
    if p == Inf {
        if a < 0 && b < 0 {
            return -1
        }
        return 1
    }
    v, u := split(a, p)
    w, t := split(b, p)
    if p == 2 {
        e := func(u int64) int { return int(u&3) / 2 }       // 0 for 1, 5 and 1 for 3, 7
        o := func(u int64) int { return (int(u&7) + 1) / 4 } // even for 1, 7 and odd for 3, 5
        return sign(e(u)*e(t) + v*o(t) + w*o(u))
    }
    s := sign(v * w * int((p-1)/2))
    if w%2 == 1 {
        s *= legendre(u, p)
    }
    if v%2 == 1 {
        s *= legendre(t, p)
    }
    return s
}
```

İkinci program bir formun bir sıfırı olup olmadığına karar verir. Ona yalnızca rank, $d$ ve $\varepsilon$ gerekir.

::: algorithm alg:lqfm-isotropic (Formun bir sıfırı var mıdır?)
Girdi: sıfırdan farklı $a_1, \dots, a_n$ tam sayıları ve bir $p$ asalı. Çıktı: $Q = \langle a_1, \dots, a_n \rangle$'nin $\mathbb{Q}_p$ üzerinde aşikâr olmayan bir sıfırı varsa evet, yoksa hayır.

1. $n = 1$ ise hayır döndürün. $n \geq 5$ ise evet döndürün.
2. $d = 1$ ve $\varepsilon = 1$ ile başlayın. $i = 1, \dots, n$ için $\varepsilon$ yerine $\varepsilon \cdot (d, a_i)_p$, sonra $d$ yerine $d\,a_i$'nin sınıfını koyun.
3. $n = 2$ ise ancak ve ancak $\mathbb{Q}_p^\times/\mathbb{Q}_p^{\times 2}$'de $d = -1$ olduğunda evet döndürün.
4. $n = 3$ ise ancak ve ancak $\varepsilon = (-1, -d)_p$ olduğunda evet döndürün.
5. $n = 4$ ise ancak ve ancak $d \neq 1$ ya da $\varepsilon = (-1, -1)_p$ olduğunda evet döndürün.
:::

Adım 2 doğrudur, çünkü $\prod_{i < j}(a_i, a_j)$, $(a_1 \cdots a_{j - 1}, a_j)$ sembollerinin çarpımıdır. Birinci $(1, a_1) = 1$ sembolü dışında $\frac{n(n - 1)}2$ değil, $n - 1$ sembol gerektirir. Programda `Class` kare sınıfındaki küçük bir sayıyı döndürür, dolayısıyla iki sınıf ancak ve ancak sayılar eşitse eşittir.

```go file=examples/T5/hilbert/hilbert.go region=isotropic
// Invariants returns the class of the discriminant and the Hasse invariant.
func Invariants(a []int64, p int64) (d int64, eps int) {
    d, eps = 1, 1
    for _, c := range a {
        eps *= Symbol(d, c, p)
        d = Class(d*Class(c, p), p)
    }
    return d, eps
}

// Isotropic says if the form has a zero over Q_p, for a prime p.
func Isotropic(a []int64, p int64) bool {
    d, eps := Invariants(a, p)
    switch len(a) {
    case 0, 1:
        return false
    case 2:
        return d == Class(-1, p)
    case 3:
        return eps == Symbol(-1, -d, p)
    case 4:
        return d != 1 || eps == Symbol(-1, -1, p)
    }
    return true
}
```

@thm:lqfm-classification gereğince aynı iki sayı, iki formun denk olup olmadığını belirler.

## Bir sıfır bulmak

$\mathbb{Q}_p$'deki bir sıfırın sonsuz sayıda basamağı vardır, bu yüzden ilk basamakları soruyoruz. Bir denkliğin bir çözümü ne zaman yeterince iyidir?

::: proposition prop:lqfm-lifting (Bir denklikten bir sıfıra) {lean="none: the proof needs Hensel's lemma in several unknowns, which Mathlib does not have"}
$a_1, \dots, a_n \in \mathbb{Z}_p$'nin değerlemesi $0$ ya da $1$, $Q = \langle a_1, \dots, a_n \rangle$ olsun ve $p$ tek sayıysa $m = 3$, $p = 2$ ise $m = 5$ koyun. $x \in \mathbb{Z}_p^n$, $Q(x) \equiv 0 \pmod{p^m}$ koşulunu sağlasın ve $x_j$ bir birim olsun. O zaman $\xi \equiv x_j \pmod{p^{m - 2}}$ olan öyle bir $\xi \in \mathbb{Z}_p$ vardır ki $x_j$ yerine $\xi$ koyarsak $Q$, $0$ olur.

Demek ki $Q$, ancak ve ancak $Q(x) \equiv 0 \pmod{p^m}$ denkliğinin bir koordinatı birim olan bir çözümü varsa $\mathbb{Q}_p$ üzerinde izotroptur.
:::

::: proof
$f(t) = a_jt^2 + \sum_{i \neq j}a_ix_i^2$ olsun. O zaman $f'(x_j) = 2a_jx_j$'nin $s$ değerlemesi, tek sayı olan $p$ için $s \leq 1$, $p = 2$ için $s \leq 2$'dir. İki durumda da $2s < m$'dir, dolayısıyla $\lvert f(x_j) \rvert < \lvert f'(x_j) \rvert^2$'dir. @prop:lhen-newton gereğince $v_p(\xi - x_j) = v_p(f(x_j)) - s \geq m - 2$ olan bir $\xi$ kökü vardır.

$Q$'nun $\mathbb{Q}_p^n$'de aşikâr olmayan bir sıfırı varsa onu $p$'nin bir kuvvetiyle, bütün koordinatlar $\mathbb{Z}_p$'de olacak ve biri birim olacak biçimde çarpıyoruz. Bu, denkliğin bir çözümüdür.
:::

Her form bu biçime getirilebilir: elemanlardan $p$'nin karelerini çıkarıyoruz. Önerme, sıfırlar için sembol kullanmayan ikinci bir test verir. Programları bununla, $\mathbb{Q}_2$, $\mathbb{Q}_3$ ve $\mathbb{Q}_5$ üzerinde rankı en çok $4$ olan bütün formlar için test ettik. $p = 2$ için arama kısadır, çünkü $32$ modülünde bir kare $0, 1, 4, 9, 16, 17, 25$ sayılarından biridir. Tek sayı olan $p$ için, @cor:lqfm-two-parts içindeki iki birim formda $p$ modülünde arıyoruz. Sonra, istenen duyarlıkta bir karekök işi bitirir.

::: example ex:lqfm-find-zero ($\mathbb{Q}_2$ üzerinde bir sıfır)
$\mathbb{Q}_2$ üzerinde $Q = x^2 + 3y^2 + 5z^2$ olsun. Diskriminant $15$'tir ve sınıfı $7 = -1$'dir. Hasse değişmezi $\varepsilon = (1, 3)(1, 5)(3, 5) = 1$'dir. Bir sıfır için koşul $\varepsilon = (-1, -d) = (-1, 1) = 1$'dir, dolayısıyla bir sıfır vardır.

Küçük sayıları deniyoruz. $y = 1$ ve $z = 2$ ile $x^2 = -3 - 20 = -23$ gerekir. $-23 \equiv 1 \pmod 8$ olduğundan bu bir karedir ve $(\sqrt{-23}, 1, 2)$ bir sıfırdır. Kökü Newton yöntemiyle hesaplıyoruz. Başlangıç, $x_0^2 + 23 = 32$ olan $x_0 = 3$'tür. Adım $x_{i + 1} = x_i - \frac{x_i^2 + 23}{2x_i}$'dir:

| Adım | $i = 0$ | $i = 1$ | $i = 2$ | $i = 3$ |
| --- | --- | --- | --- | --- |
| $v_2(x_i^2 + 23)$'ün değeri | $5$ | $8$ | $14$ | $26$ |
| şu modülde doğru | $2^4$ | $2^7$ | $2^{13}$ | $2^{25}$ |

Örneğin $x_1 = 3 - \frac{32}6 = -\frac73 \equiv 83 \pmod{2^7}$ ve $83^2 + 23 = 6912 = 2^8 \cdot 27$'dir. $2^{13}$ modülünde kök $5075$'tir.
:::

`examples/T5/hilbert` içindeki `Root` fonksiyonu, verilen bir duyarlıkta bir karekök bulur. Tek sayı olan $p$ için Newton yöntemini kullanır, $p = 2$ için ise basamakları birbiri ardınca bulur. `Zero` fonksiyonu parçaları birleştirir ve $p^n$ duyarlığında bir sıfır döndürür. $\mathbb{Q}_2$ üzerinde $\langle 1, 1, 1, 1, 1 \rangle$ için, @ex:lqfm-sums-of-squares örneğindeki gibi, bir karekök gerektirir.

::: pitfall pit:lqfm-rational-zero ($\mathbb{Q}_p$'deki bir sıfır rasyonel bir sıfır değildir)
$x^2 + 3y^2 + 5z^2$'nin $(\sqrt{-23}, 1, 2)$ sıfırının yaklaşık değerleri tam sayılardır: $5075^2 + 3 + 20$, $2^{14}$'e bölünür. Ama formun hiçbir rasyonel sıfırı yoktur, çünkü $\mathbb{R}^3$'ün sıfırdan farklı her vektöründe pozitiftir. Hiçbir sonlu sayıda basamak, rasyonel bir sıfırın var olduğunu ispatlayamaz.
:::

::: check chk:lqfm-computing
1. $(2 \cdot 3^4 \cdot 7, 3^2 \cdot 5)$ için @alg:lqfm-hilbert, $p = 3$'te, $p = 5$'te ve $p = 7$'de kaç Legendre sembolü gerektirir? Üç değeri bulun.
2. $\mathbb{Q}_7$ üzerinde $x^2 + y^2 + 3z^2$'nin bir sıfırını $7^2$ duyarlığında bulun.
3. $\langle 2, 6 \rangle$ formuyla, $m = 5$ yerine $m = 3$ koyarsak @prop:lqfm-lifting önermesinin $p = 2$ için yanlış olduğunu gösterin.
:::
