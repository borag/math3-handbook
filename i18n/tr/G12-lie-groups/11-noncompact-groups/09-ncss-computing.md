---
title: "Çarpanların hesaplanması"
source: content/G12-lie-groups/11-noncompact-groups/09-ncss-computing.md
source_hash: "3a74faf9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$SL(n, \mathbb{R})$ için bütün çarpanları iki koordinattaki dönmelerle buluyoruz. Böyle bir dönme sütunların uzunluklarını korur, dolayısıyla yuvarlama hatalarını büyütmez.

::: algorithm alg:ncss-factor (Üç çarpanlara ayrılış)
**Girdi:** $g \in SL(n, \mathbb{R})$. **Çıktı:** $g = kan$, $D$, $\overline{A^+}$'da olmak üzere $g = k_1Dk_2$ ve $p$ pozitif olmak üzere $g = kp$.

1. $r = g$ ve $q = 1$ olsun. $j = 1, \dots, n - 1$ ve $i = j + 1, \dots, n$ için $r$ ve $q$'yu soldan, $j$ ve $i$ koordinatlarının, $r_{ij} = 0$ ve $r_{jj} \ge 0$ yapan dönmesiyle çarpın. Sonunda $k = q^T$'dir, $a$, $r$'nin köşegenidir ve $n = a^{-1}r$'dir.
2. $h = g$ ve $v = 1$ olsun. $h$'nin iki sütunu ortogonal olmadığı sürece $h$ ve $v$'yi sağdan, bu iki koordinatın o sütunları ortogonal yapan dönmesiyle çarpın.
3. $h$'nin sütunlarını ve aynı biçimde $v$'nin sütunlarını, $h$'nin sütunlarının uzunlukları azalacak biçimde sıralayın. Bu uzunluklar $D$'nin köşegenidir. $k_1$, sütunlarının uzunluğu $1$ yapılmış $h$ ve $k_2 = v^T$ olsun. $\det k_2 = -1$ ise $k_1$'in birinci sütununun ve $k_2$'nin birinci satırının işaretini değiştirin.
4. $k = k_1k_2$ ve $p = k_2^TDk_2$ olsun.
:::

Adım 1 doğrudur, çünkü her anda $qg = r$'dir ve var olan sıfırlar kalır. Son $r_{nn}$ elemanı pozitiftir, çünkü $\det g = 1$'dir. Adım 2'de her anda $h = gv$'dir. Bir dönme, farklı sütunların iç çarpımlarının kareleri toplamını, yok ettiği çarpımın karesi kadar azaltır. Küçük bir toleransla, testlerde birkaç tur yeter.

```go file=examples/G12/decompositions/factor.go region=iwasawa
func Iwasawa(g Matrix) (k Matrix, a []float64, n Matrix) {
    n, q := Mul(g, Identity(len(g))), Identity(len(g)) // always qg = n
    for j := range n {
        for i := j + 1; i < len(n); i++ {
            if s := math.Hypot(n[j][j], n[i][j]); s > 0 {
                cos, sin := n[j][j]/s, n[i][j]/s
                rotate(n[j], n[i], cos, sin)
                rotate(q[j], q[i], cos, sin)
                n[i][j] = 0
            }
        }
        a = append(a, n[j][j])
        for l := range n[j] {
            n[j][l] /= a[j]
        }
    }
    return Transpose(q), a, n
}
```

Aynı dosyadaki `KAK` fonksiyonu 2. ve 3. adımları yapar. Testler @ex:ncss-three örneğindeki sayıları yineler. Ayrıca $SL(4, \mathbb{R})$'nin $1000$ rastgele matrisini çarpanlara ayırır ve çarpanları yeniden çarpar. Bütün elemanlar en çok $10^{-10}$ hatayla uyuşur.

@thm:ncss-bruhat teoreminin permütasyonu başka türden bir sonuçtur. Bir eleman $0$'dan $10^{-16}$'ya değişirse permütasyon sıçrar, dolayısıyla yuvarlamaya izin yoktur.

::: algorithm alg:ncss-bruhat (Bir matrisin permütasyonu)
**Girdi:** determinantı $1$ olan ve elemanları rasyonel olan bir $g$ matrisi. **Çıktı:** $g \in BwB$ olan $w$ permütasyonu.

1. $g$'nin sol alt köşelerinin $r_{ij}$ ranklarını kesin elemeyle hesaplayın.
2. Her $j$ sütunu için $w(j)$, @eq:ncss-corners eşitliğinin geçerli olduğu $i$ satırı olsun.
:::

Bu, `bruhat.go` dosyasındaki `Permutation` fonksiyonudur. Bir test, $g$'yi iki taraftan üst üçgen matrislerle çarparsak $w$'nin değişmediğini kontrol eder.

*Kısıtlanmış kökler.* $H \in \mathfrak{a}$ için $\operatorname{ad} H$'nin bir ortonormal tabandaki matrisi simetriktir. Özdeğerleri, katlılıkları $m_\alpha$ olan $\alpha(H)$ sayıları ve ayrıca $0$'dır. Bütün $\alpha(H)$'ler birbirinden farklıysa tek bir $H$ yeter. $\mathfrak{su}(3, 2)$ ve $t = (1, 4)$ için program, katlılığı $2$ olan $1, 4, 3, 5$ ve katlılığı $1$ olan $2, 8$ pozitif özdeğerlerini bulur. Bunlar $t_1$, $t_2$, $t_2 - t_1$, $t_1 + t_2$, $2t_1$ ve $2t_2$'dir.

::: check chk:ncss-computing
1. $t = (1, 2)$ için $\operatorname{ad} H$'nin $\mathfrak{su}(3, 2)$'de hangi özdeğerleri vardır? Bu $H$ neden kökleri göstermez?
2. $\begin{pmatrix} 1 & 0 \\ \varepsilon & 1 \end{pmatrix}$ matrisleri $\varepsilon \to 0$ için $1$'e yakınsar. $w$'ye ve $k, a, n$ çarpanlarına ne olur?
:::
