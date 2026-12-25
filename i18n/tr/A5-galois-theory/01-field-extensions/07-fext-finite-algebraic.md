---
title: Cebirsel üzerinde cebirsel
source: content/A5-galois-theory/01-field-extensions/07-fext-finite-algebraic.md
source_hash: "240fc032"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sqrt 2 + \sqrt[3]{3}$ sayısı $\mathbb{Q}$ üzerinde cebirsel midir? @ex:fext-sqrt2-cbrt3 bu sayının derecesini bulmuştu, yani evet. Ama derecesi 5 ve 7 olan iki cebirsel sayının toplamını elle incelemek daha zor olurdu. Bu kısım, cebirsel elemanların toplamlarının, çarpımlarının ve oranlarının her zaman cebirsel olduğunu gösterir ve bunu tek bir polinom hesaplamadan yapar. Araç doğrusal cebirdir: sonlu boyutlu bir uzayda bir elemanın kuvvetleri bağımsız kalamaz.

## Sonlu genişlemeler cebirseldir

::: theorem thm:fext-finite-algebraic (Sonlu bir genişleme cebirseldir)
$L/K$, derecesi $n$ olan sonlu bir genişleme olsun. O zaman her $\alpha \in L$ elemanı $K$ üzerinde cebirseldir ve derecesi $n$'yi böler.
:::

::: proof
Boyutu $n$ olan $L$ uzayında $1, \alpha, \dots, \alpha^n$ biçimindeki $n + 1$ eleman $K$ üzerinde doğrusal bağımlıdır. En az bir $c_i \neq 0$ olmak üzere $c_0 + c_1\alpha + \dots + c_n\alpha^n = 0$ bağımlılığı, kökü $\alpha$ olan sıfırdan farklı bir polinom verir. Derece, @cor:fext-degree-divides gereğince $n$'yi böler.
:::

::: lean thm:fext-finite-algebraic
:::

İspat aynı zamanda bir yöntemdir. $\alpha$'nın kuvvetlerini $L$'nin bir tabanında yazın ve kendinden öncekilere bağımlı olan ilk kuvvette durun. Bu bağımlılığın katsayıları minimal polinomdur, çünkü daha küçük dereceli hiçbir polinomun kökü $\alpha$ değildir.

::: algorithm alg:fext-minpoly (İlk doğrusal bağımlılıkla minimal polinom)
1. $v_0 = 1$ olsun; bunu $L$'nin $K$ üzerindeki bir tabanında yazın
2. $k = 1, 2, \dots$ için:
3. | $\alpha^k$ elemanının koordinatları olan $v_k = \alpha v_{k-1}$ vektörünü hesaplayın
4. | bazı $c_i \in K$ için $v_k = \sum_{i < k} c_iv_i$ ise
5. | | $x^k - c_{k-1}x^{k-1} - \dots - c_0$ polinomunu döndürün
:::

::: example ex:fext-minpoly-sqrt23 (√2 + √3 sayısının minimal polinomu)
$\theta = \sqrt 2 + \sqrt 3$ olsun. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminin $1, \sqrt 2, \sqrt 3, \sqrt 6$ tabanında $\theta$'nın kuvvetleri şöyledir:

| kuvvet | $1$ | $\sqrt 2$ | $\sqrt 3$ | $\sqrt 6$ |
|---|---|---|---|---|
| $\theta^0$ | 1 | 0 | 0 | 0 |
| $\theta^1$ | 0 | 1 | 1 | 0 |
| $\theta^2$ | 5 | 0 | 0 | 2 |
| $\theta^3$ | 0 | 11 | 9 | 0 |
| $\theta^4$ | 49 | 0 | 0 | 20 |

İlk dört satır bağımsızdır: $\theta^1$ ve $\theta^3$ satırları yalnızca $\sqrt 2$ ve $\sqrt 3$'ü kullanır ve determinantları $1 \cdot 9 - 1 \cdot 11 = -2$'dir. $\theta^0$ ve $\theta^2$ satırları ise yalnızca $1$ ve $\sqrt 6$'yı kullanır. Son satır $10\,\theta^2 - \theta^0$'dır, çünkü $10 \cdot 5 - 1 = 49$ ve $10 \cdot 2 = 20$. Yani $\theta^4 = 10\theta^2 - 1$ ve
$$ m_\theta = x^4 - 10x^2 + 1 . $$
:::

Paketin `MinPoly` fonksiyonu bu yöntemi kesin rasyonel sayılarla çalıştırır. İndirgenmiş her vektörü, onu üreten kuvvet bileşimiyle birlikte tutar. Böylece bağımlılık, ek bir maliyet olmadan yok etme işleminden çıkar.

```go file=examples/A5/numfield/numfield.go region=minpoly
v, comb := pw, poly.FromRats(xk)
for _, r := range rows {
    if c := v[r.pivot]; c.Sign() != 0 {
        f := new(big.Rat).Set(c)
        v = a.Sub(v, a.Scale(f, r.v))
        comb = poly.Sub(comb, poly.Scale(f, r.comb))
    }
}
p := 0
for p < len(v) && v[p].Sign() == 0 {
    p++
}
if p == len(v) {
    return poly.Monic(comb)
}
f := new(big.Rat).Inv(v[p])
rows = append(rows, row{a.Scale(f, v), poly.Scale(f, comb), p})
```

## Sonlu sayıda cebirsel üreteç

::: proposition prop:fext-finite-generated (Sonlu olmak, cebirsel elemanlarla sonlu üretilmek demektir)
$L/K$ genişlemesi, ancak ve ancak $K$ üzerinde cebirsel olan sonlu sayıda $\alpha_i$ elemanı için $L = K(\alpha_1, \dots, \alpha_r)$ ise sonludur. Bu durumda şu eşitsizlik geçerlidir:
$$ [L : K] \le \prod_{i=1}^r \deg m_{\alpha_i, K} . $$
:::

::: proof
$L/K$ sonluysa bir $\alpha_1, \dots, \alpha_r$ tabanı $L$'yi üretir ve bu elemanlar @thm:fext-finite-algebraic gereğince cebirseldir. Tersine, $K_0 = K$ ve $K_i = K_{i-1}(\alpha_i)$ olsun. O zaman @prop:fext-adjoin-quotients gereğince $K_r = L$ olur. $\alpha_i$ elemanı, katsayıları $K \subseteq K_{i-1}$ içinde olan $m_{\alpha_i, K}$ polinomunun bir köküdür. Bu yüzden $K_{i-1}$ üzerindeki minimal polinomu $m_{\alpha_i, K}$'yi böler ve @thm:fext-degree-minpoly gereğince $[K_i : K_{i-1}] \le \deg m_{\alpha_i, K}$ olur. Kule yasası bu sınırları çarpar.
:::

::: lean prop:fext-finite-generated
:::

## Cebirsel elemanlar bir cisim oluşturur

::: theorem thm:fext-algebraic-subfield (Cebirsel elemanlar bir alt cisim oluşturur)
$L/K$ bir genişleme olsun. $L$'nin $K$ üzerinde cebirsel olan elemanları, $L/K$ için bir ara cisim oluşturur. $\alpha$ ve $\beta$ dereceleri $d$ ve $e$ olan cebirsel elemanlarsa, $\alpha + \beta$, $\alpha - \beta$, $\alpha\beta$ ve $\beta \neq 0$ için $\alpha/\beta$ cebirseldir ve dereceleri en çok $de$'dir.
:::

::: proof
@prop:fext-finite-generated gereğince $K(\alpha, \beta)$ cismi $K$ üzerinde sonludur ve derecesi en çok $de$'dir. Bu cisim dört elemanı da içerir ve bu elemanlar @thm:fext-finite-algebraic gereğince cebirseldir, dereceleri en çok $de$'dir. $K$'nin elemanları cebirsel olduğundan küme $K$'yi içerir ve cisim işlemleri altında kapalıdır.
:::

::: lean thm:fext-algebraic-subfield
:::

Teorem, $\alpha + \beta$ elemanının polinomunun ne olduğunu söylemez. Yalnızca derecesi en çok $de$ olan bir polinomun var olduğunu söyler. Onu bulmak için @alg:fext-minpoly algoritmasını $K(\alpha, \beta)$ içinde, $\alpha^i\beta^j$ çarpımlarından oluşan tabanla çalıştırın. `numfield`, $\sqrt 2 + \sqrt[3]{3}$ sayısının altıncı dereceden polinomunu böyle bulur (@exr:fext-sqrt2-cbrt3-minpoly). $de$ sınırına ulaşılmayabilir: $\sqrt 2 + (-\sqrt 2) = 0$ sayısının derecesi 1'dir.

::: example ex:fext-algebraic-numbers (Cebirsel sayılar cismi)
$L = \mathbb{C}$ ve $K = \mathbb{Q}$ alın. @thm:fext-algebraic-subfield gereğince [[algebraic-number|cebirsel sayılar]], $\mathbb{C}$'nin bir alt cismini oluşturur ve bu cisim $\overline{\mathbb{Q}}$ ile yazılır. Bu cisim $\sqrt 2$, $i$, $\omega$ ve $\sqrt[3]{2}$ sayılarını içerir. Dolayısıyla bunlardan dört işlemle kurulan her sayıyı da içerir, örneğin $(1 + \sqrt[3]{2})/(i - \sqrt 2)$. @fig:fext-algebraic-numbers, küçük dereceli bazı tam sayı katsayılı polinomların köklerini gösterir; bunlar $\overline{\mathbb{Q}}$'nin küçük bir parçasıdır. Bölüm 11, $\overline{\mathbb{Q}}$ cisminin cebirsel olarak kapalı olduğunu ispatlar.
:::

::: figure fig:fext-algebraic-numbers {fig=a5-fext-algebraic-numbers width=0.9}
$|a_i| \le 3$ koşulunu sağlayan tam sayı katsayılı ve $a_1, a_2, a_3$ katsayılarından en az biri sıfırdan farklı olan $a_3x^3 + a_2x^2 + a_1x + a_0$ polinomlarının karmaşık kökleri; $\mathbb{Q}$ üzerindeki derecelerine göre renklendirilmiştir: gerçek doğru üzerinde derece 1, ayrıca derece 2 ve derece 3. Bir kökün karmaşık eşleniği de kök olduğundan resim gerçek eksene göre simetriktir.
:::

::: pitfall pit:fext-algebraic-not-finite (Cebirsel olmak sonlu olmak demek değildir)
$\overline{\mathbb{Q}}$'nin her elemanı $\mathbb{Q}$ üzerinde cebirseldir ama $[\overline{\mathbb{Q}} : \mathbb{Q}]$ sonsuzdur. Her $n \ge 1$ için $x^n - 2$ polinomu, $p = 2$ için Eisenstein ölçütüyle indirgenemezdir (A4, @thm:irrt-eisenstein). Bu yüzden $\sqrt[n]{2}$ sayısının derecesi $n$'dir ve @cor:fext-degree-divides gereğince $[\overline{\mathbb{Q}} : \mathbb{Q}] \ge n$ olur. @thm:fext-finite-algebraic yalnızca tek yönde geçerlidir.
:::

## Cebirsel genişlemelerin kuleleri

::: theorem thm:fext-algebraic-tower (Cebirsel üzerinde cebirsel, cebirseldir)
$K \subseteq E \subseteq L$ cisimler olsun. $E$'nin her elemanının $K$ üzerinde cebirsel olduğunu ve $\alpha \in L$ elemanının $E$ üzerinde cebirsel olduğunu varsayın. O zaman $\alpha$, $K$ üzerinde cebirseldir.
:::

::: proof
$c_i$ katsayıları $E$ içinde olmak üzere $m_{\alpha, E} = x^n + c_{n-1}x^{n-1} + \dots + c_0$ olsun. Bu katsayılar $K$ üzerinde cebirseldir, bu yüzden $E' = K(c_0, \dots, c_{n-1})$ cismi, @prop:fext-finite-generated gereğince $K$ üzerinde sonludur. $\alpha$ elemanı katsayıları $E'$ içinde olan bir polinomun köküdür, bu yüzden $E'(\alpha)$ cismi $E'$ üzerinde sonludur. Kule yasası gereğince $E'(\alpha)$ cismi $K$ üzerinde sonludur ve @thm:fext-finite-algebraic gereğince $\alpha$, $K$ üzerinde cebirseldir.
:::

::: lean thm:fext-algebraic-tower
:::

::: example ex:fext-nested-root (İç içe bir karekök)
$\alpha = \sqrt{1 + \sqrt 2}$ olsun. $\alpha$, $E = \mathbb{Q}(\sqrt 2)$ üzerinde $x^2 - (1 + \sqrt 2)$ polinomunun köküdür ve $E$ cismi $\mathbb{Q}$ üzerinde cebirseldir. Bu yüzden $\alpha$, $\mathbb{Q}$ üzerinde cebirseldir ve ispat derecesini $2 \cdot 2 = 4$ ile sınırlar. Burada polinomu bulmak kolaydır: $\alpha^2 - 1 = \sqrt 2$ eşitliği $(\alpha^2 - 1)^2 = 2$ verir, yani $\alpha$ sayısı $x^4 - 2x^2 - 1$ polinomunun köküdür.
:::

Böylece tam sayılar, dört işlem ve her dereceden köklerle yazabildiğimiz sayıların hepsi cebirseldir. Bölüm 9, bunun karşıtının doğru olmadığını gösterir: $x^5 - 4x + 2$ polinomunun kökleri cebirseldir ve hiçbiri bu biçimde yazılamaz.

::: check chk:fext-finite-algebraic
1. $\sqrt 3 + \sqrt[4]{5}$ sayısının $\mathbb{Q}$ üzerindeki derecesini polinom hesaplamadan sınırlayın.
2. $\sqrt[3]{2 + \sqrt 5}$ sayısı $\mathbb{Q}$ üzerinde cebirsel midir? Kökü bu sayı olan sıfırdan farklı bir polinom verin.
3. $\mathbb{Q}$ üzerinde cebirsel olan gerçek sayıların kümesi bir cisim midir? $\mathbb{Q}$ üzerinde sonlu mudur?
:::
