---
title: "Hesaplama"
source: content/G12-lie-groups/08-maximal-tori/09-mtor-computing.md
source_hash: "9350f717"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir dönmenin açıları

@prop:mtor-angles önermesinin ispatı A2'den bir normal biçim alır. Bir program için daha kısa bir yol vardır. $S = \frac12(Q + Q^{\mathsf T})$ matrisi simetriktir ve $Q$ ile değişmelidir. $|x| = 1$ ile $Sx = cx$ olsun. $Q^{\mathsf T} = Q^{-1}$ olduğundan bu, $Qx + Q^{-1}x = 2cx$ ve böylece $Q(Qx) = 2c\,Qx - x$ der. Demek ki $Q$, $x$ ile $Qx$'in germesini korur. Bu germe bir düzlem ise $|y| = 1$ ve $s > 0$ ile $s\,y = Qx - cx$ koyun. $c = \langle x, Qx \rangle$ olduğundan $y$ vektörü $x$'e diktir ve $c^2 + s^2 = 1$'dir. O zaman
$$ Qx = cx + sy , \qquad Qy = \tfrac1s\big( Q(Qx) - c\,Qx \big) = \tfrac1s\big( c\,Qx - x \big) = -sx + cy . $$ {#eq:mtor-plane}
Demek ki $Q$ bu düzlemi, $\cos\theta = c$ ve $\sin\theta = s$ olan $\theta$ açısı kadar döndürür.

::: algorithm alg:mtor-torus-form (Bir dönmenin düzlemleri ve açıları)
Girdi: $m = 2n$ ya da $m = 2n + 1$ olmak üzere $Q \in SO(m)$. Çıktı: $P^{\mathsf T}QP = R(\theta_1, \dots, \theta_n)$ olan $P \in SO(m)$ ve açılar.

1. $\frac12(Q + Q^{\mathsf T})$'nin özvektörlerinden oluşan bir ortonormal taban bulun. Boş bir $L$ vektör listesiyle başlayın.
2. Her özvektörden, $L$'nin germesine izdüşümünü çıkarın. $x$, sonuçların en uzununun, uzunluğu $1$ olacak biçimde ölçeklenmişi olsun.
3. $Qx$'ten, $L$ ile $x$'in germesine izdüşümünü çıkarın. Sonuç $0$ ise $x$ bir doğru gerer ve $Qx = \pm x$'tir. $x$'i $L$'ye koyun. Değilse sonucu uzunluğu $1$ olacak biçimde ölçekleyin. Bu, $y$'dir ve @eq:mtor-plane açıyı $(0, \pi)$'de verir. $x$ ve $y$'yi $L$'ye koyun.
4. $L$'de $m$ vektör oluncaya kadar 2. ve 3. adımları yineleyin.
5. $Qx = -x$ olan doğruları, $\pi$ açısıyla, ikişer ikişer birleştirin. $Qx = x$ olan doğruları, $0$ açısıyla, ikişer ikişer birleştirin. Bir doğru artarsa onu sona koyun.
6. Vektörleri $P$'nin sütunlarına yazın. $\det P = -1$ ise son sütunun işaretini değiştirin. $m = 2n$ için bu, $\theta_n$'nin işaretini değiştirir.
:::

Her turdan sonra $L$'nin germesi $Q$ ve $Q^{\mathsf T}$ altında değişmezdir. Demek ki 2. adımdaki izdüşümler $S$ ile değişmelidir ve her sonuç bir özvektördür ya da $0$'dır. İki açı eşit olup $S$'nin özvektörleri düzlemleri bilmediğinde de bu doğrudur. Program metninde `used`, $L$'dir.

```go file=examples/G12/tori/form.go region=planes
    var used [][]float64
    for len(used) < m {
        x := largest(v, used) // of the eigenvectors, minus the part in used
        qx := apply(q, x)
        c := dot(x, qx)
        y := reduce(qx, append(used, x)) // y = sin(angle) times a unit vector
        if sin := length(y); sin > lineSine {
            y = normalize(reduce(normalize(y), append(used, x)))
            planes = append(planes, plane{x, y, math.Atan2(sin, c)})
            used = append(used, x, y)
            continue
        }
        if c > 0 {
            plus = append(plus, x)
        } else {
            minus = append(minus, x)
        }
        used = append(used, x)
    }
```

@ex:mtor-shift örneğindeki devirli kaydırma için program $144^\circ$ ve $72^\circ$ döndürür. Büyüklüğü en çok $8$ olan rastgele dönmeler için $P^{\mathsf T}QP$ matrisi en çok $10^{-12}$ hatayla doğrudur. Zayıf nokta, $0$'a ya da $\pi$'ye yakın bir açıdır. Orada $y$, $\sin\theta$'ya bölünen küçük bir vektördür ve yuvarlama hataları bu çarpanla büyür. Program, $\sin\theta \le 10^{-7}$ olan bir düzlemi iki doğru olarak ele alır. Böyle açılarla yapılan testlerde hata $2 \cdot 10^{-7}$'nin altında kalır ve $P$, en çok $10^{-12}$ hatayla ortogonaldir.

## Üçgendeki yer

$U \in SU(n)$ için özvektörlerden oluşan bir ortonormal taban açıları verir, ama yalnızca $2\pi$'nin katları ve sıra farkıyla. $U$'nun sınıfı, toplamı $0$ olan $\theta_1 \ge \dots \ge \theta_n \ge \theta_1 - 2\pi$ simpleksinin bir noktasıdır. Bu, $3$'ün yerinde $n$ ile @ex:mtor-su3-triangle örneğidir. Onu bulmak için bütün açıları $[0, 2\pi)$'ye taşıyın ve sıralayın. $\det U = 1$ olduğundan toplamları, $k$ bir tam sayı olmak üzere $2\pi k$'dir. Sonra en büyük $k$ tanesinden $2\pi$ çıkarın ve yeniden sıralayın. Aynı dosyadaki `Alcove` fonksiyonu bunu yapar.

## Bir Lie cebirinin maksimal simidi

Şimdi $G$ yalnızca Lie cebirinin bir tabanıyla verilmiş olsun. @prop:mtor-maximal gereğince her $X \in \mathfrak{g}$, maksimal değişmeli bir $\mathfrak{t}$ alt cebirindedir. @eq:mtor-root-spaces gereğince, $X$'te hiçbir kök $0$ değilse $\operatorname{ad} X$'in sıfır uzayı $\mathfrak{t}$'dir. Hemen hemen her elemanın bu özelliği vardır.

::: proposition prop:mtor-random (Rastgele bir eleman simidi bulur) {lean="none: the proof needs the conjugacy of maximal tori, which this library has not stated yet"}
$G$ kompakt bağlantılı bir Lie grubu olsun. Ölçüsü $0$ olan bir kümenin dışındaki bütün $X \in \mathfrak{g}$'ler için şunlar geçerlidir. $\operatorname{ad} X$'in $\mathfrak{t}$ sıfır uzayı maksimal değişmeli bir alt cebirdir ve $\mathfrak{t}$'ye göre kökler $\alpha(X) \ne 0$ koşulunu ve $\beta \ne \pm\alpha$ için $\alpha(X) \ne \pm\beta(X)$ koşulunu sağlar.
:::

::: proof
Lie cebiri $\mathfrak{t}_0$ olan bir $T_0$ maksimal simidini sabit tutun. @thm:mtor-conjugacy ve @prop:mtor-maximal gereğince her $X$, $H \in \mathfrak{t}_0$ ile $\operatorname{Ad}(g)H$'dir ve iddia $X$ için ancak ve ancak $H$ için geçerli ise geçerlidir. $H$ için iddia, yalnızca $\mathfrak{t}_0$'ın, bir $\alpha$, $\alpha - \beta$ ya da $\alpha + \beta$'nın $0$ olduğu hiperdüzlemleri üzerinde bozulur. Bu doğrusal fonksiyonlar $0$ değildir, dolayısıyla boyutu $\dim T_0 - 1$ olan sonlu sayıda $A$ hiperdüzlemi vardır. Kötü $X$'ler, pürüzsüz $G/T_0 \times A \to \mathfrak{g}$, $(gT_0, H) \mapsto \operatorname{Ad}(g)H$ dönüşümlerinin görüntülerindedir. Soldaki uzayın boyutu $\dim G - 1$'dir, dolayısıyla görüntülerin ölçüsü $0$'dır (@prop:pou-mini-sard).
:::

$\mathfrak{g}$ üzerinde $\operatorname{Ad}(G)$'nin koruduğu bir iç çarpım seçin. O zaman $\operatorname{ad} X$ çarpık simetrik, $(\operatorname{ad} X)^2$ simetriktir. @prop:mtor-random önermesindeki gibi bir $X$ için $(\operatorname{ad} X)^2$'nin özuzayları $\mathfrak{t}$ ve her $\pm\alpha$ çifti için bir düzlemdir. $y, z$ bu düzlemin bir ortonormal tabanı ise $H \in \mathfrak{t}$ için
$$ [H, y] = a(H)z , \qquad [H, z] = -a(H)y , \qquad [H, y - iz] = ia(H)(y - iz) . $$ {#eq:mtor-real-plane}
Demek ki $y - iz$, $\alpha(H) = ia(H)$ olan $\alpha$ kökünün kök uzayını gerer ve $\alpha(-iH) = a(H)$'dir.

::: algorithm alg:mtor-maximal-torus (Bir maksimal simit ve kökleri)
Girdi: değişmez bir iç çarpım için $\mathfrak{g}$'nin bir ortonormal tabanı. Çıktı: maksimal değişmeli bir $\mathfrak{t}$ alt cebirinin bir $H_1, \dots, H_r$ ortonormal tabanı ve bütün kökler için $\alpha(-iH_j)$ sayıları.

1. $X$'in koordinatlarını bağımsız normal rastgele sayılar olarak seçin. $\operatorname{ad} X$'in $A$ matrisini ve $A^2$'nin özvektörlerini hesaplayın.
2. Özdeğeri $0$ olan özvektörler $\mathfrak{t}$'nin $H_1, \dots, H_r$ tabanıdır.
3. Bulunan bütün vektörlerin ortogonal tümleyeninde bir $y$ özvektörü seçin. $z$, uzunluğu $1$ olacak biçimde ölçeklenmiş $Ay$ olsun.
4. $a_j = \langle z, [H_j, y] \rangle$'yi hesaplayın. O zaman $(a_1, \dots, a_r)$ ve $(-a_1, \dots, -a_r)$ iki köktür.
5. $\mathfrak{g}$'nin tamamı kullanılıncaya kadar 3. ve 4. adımları yineleyin.
6. $H_j$'lerin birbiriyle değişmeli olduğunu ve $\operatorname{ad} H_j$'nin elemanlarının karelerinin toplamının $\sum_\alpha \alpha(-iH_j)^2$ olduğunu kontrol edin. Değilse yeni bir $X$ seçin.
:::

```go file=examples/G12/tori/maximal.go region=torus
    var used [][]float64
    for k, value := range values {
        if math.Abs(value) < 1e-9 { // the null space of ad X
            used = append(used, column(k))
            t.H = append(t.H, combine(column(k), basis))
        }
    }
    for len(used) < d {
        y := largest(v, used) // a unit vector of a plane that ad X keeps
        z := apply(a, y)
        scale(z, 1/length(z))
        used = append(used, y, z)
        root := make([]float64, len(t.H))
        for j, h := range t.H {
            hy := bracket(h, combine(y, basis))
            root[j] = inner(combine(z, basis), hy) // [H_j, y] = root[j] z
        }
        t.Roots = append(t.Roots, root, negative(root))
    }
```

$a_j$ sayıları rastgele $X$'e bağlıdır. $\beta(\alpha^\vee) = 2(\beta, \alpha)/(\alpha, \alpha)$ sayıları bağlı değildir ve testlerde en çok $10^{-8}$ hatayla tam sayıdır. $s_\alpha$ yansımaları sonlu $\Phi$ kümesini permüte eder. $W$, $i\mathfrak{z}$'nin her noktasını sabit bıraktığından $W$'nin bir elemanını permütasyonu belirler. Demek ki program $|W|$'yi bir aramayla bulur: birim dönüşümle başlar ve yeni bir şey çıkmayıncaya kadar yansımalarla çarpar. Sonuçlar @prop:mtor-classical ile uyuşur.

| $\mathfrak{g}$ | $\dim\mathfrak{g}$ | Rank | $\lvert\Phi\rvert$ | $\lvert W\rvert$ |
| --- | --- | --- | --- | --- |
| $\mathfrak{su}(2)$ | $3$ | $1$ | $2$ | $2$ |
| $\mathfrak{su}(3)$ | $8$ | $2$ | $6$ | $6$ |
| $\mathfrak{su}(4)$ | $15$ | $3$ | $12$ | $24$ |
| $\mathfrak{so}(2)$ | $1$ | $1$ | $0$ | $1$ |
| $\mathfrak{so}(4)$ | $6$ | $2$ | $4$ | $4$ |
| $\mathfrak{so}(5)$ | $10$ | $2$ | $8$ | $8$ |
| $\mathfrak{so}(6)$ | $15$ | $3$ | $12$ | $24$ |
| $\mathfrak{sp}(2)$ | $10$ | $2$ | $8$ | $8$ |
| $\mathfrak{sp}(3)$ | $21$ | $3$ | $18$ | $48$ |

$\mathfrak{su}(4)$ ve $\mathfrak{so}(6)$ satırları aynıdır, $\mathfrak{so}(5)$ ve $\mathfrak{sp}(2)$ satırları da öyledir. @thm:lcor-low-rank gereğince bu Lie cebiri çiftleri izomorftur.

::: check chk:mtor-computing
1. $\mathbb{R}^3$'ün devirli kaydırması için @alg:mtor-torus-form algoritmasını elle uygulayın. $x = \frac{1}{\sqrt3}(1, 1, 1)$ ile başlayın.
2. $\operatorname{diag}(-1, -1, 1)$ için @eq:mtor-alcove üçgeninin noktasını bulun.
3. $\mathfrak{su}(3)$'te $X = \operatorname{diag}(i, i, -2i)$ için @alg:mtor-maximal-torus algoritmasının 2. adımı ne döndürür?
:::
