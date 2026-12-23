---
title: "Gruplarla hesaplamak"
source: content/G8-riemannian-geometry/10-space-forms/09-scc-computing.md
source_hash: "a432778a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sekizgen grubu

$P$, hiperboloit modelinde merkezi $o = (0, 0, 1)$ olan sekizgen olsun ve $s_k$ kenarının orta noktası $\frac{k\pi}{4}$ yönünde olsun. $a_k$ kenar eşlemesi, $\cosh r = 1 + \sqrt{2}$ ile, bu yönde $2r$ ile ötelemedir. $s_{k+4}$'ü $s_k$'ye götürür ve $a_{k+4} = a_k^{-1}$'dir.

```go file=examples/G8/spaceforms/spaceforms.go region=octagon
// Translation returns the translation by the length d along the line through (0, 0, 1) with the angle t.
func Translation(t, d float64) Mat {
    x, y := math.Cos(t), math.Sin(t)
    c, s := math.Cosh(d), math.Sinh(d)
    return Mat{
        {1 + (c-1)*x*x, (c - 1) * x * y, s * x},
        {(c - 1) * x * y, 1 + (c-1)*y*y, s * y},
        {s * x, s * y, c},
    }
}

// Pairing returns the side pairing a_k of the octagon. The inverse of a_k is a_{k+4}.
func Pairing(k int) Mat {
    return Translation(float64(k)*math.Pi/4, 2*math.Acosh(1+math.Sqrt2))
}
```

$F \colon \mathbb{H}^2 \to X$, @ex:scc-octagon içindeki $X$ yüzeyinin, $P$ üzerinde yapıştırma dönüşümü olan örtüsü ve $\Gamma$ onun güverte grubu olsun. $s_{k+4}$ kenarının yakınında $F \circ a_k$ ve $F$ dönüşümleri uyuşur. Dolayısıyla @thm:rgeo-isometry-rigidity gereğince $F \circ a_k = F$ ve $a_k \in \Gamma$'dır. $\gamma P$ görüntüleri $\mathbb{H}^2$'yi doldurur ve $\gamma P$'nin komşuları $\gamma a_kP$'lerdir. $o$'dan $\gamma o$'ya giden ve köşelerden kaçınan bir yol sonlu çoklukta kenarı keser, dolayısıyla $\gamma$ kenar eşlemelerinin bir çarpımıdır. Bir köşenin çevresinde sekiz görüntü buluşur. Bu, @ex:scc-octagon içindeki kelimenin biçiminde bir bağıntı verir:
$$ a_0\,a_1^{-1}\,a_2\,a_3^{-1}\,a_0^{-1}\,a_1\,a_2^{-1}\,a_3 = 1 . $$ {#eq:scc-relation}

@prop:chad-axis gereğince $\Gamma$'daki her $\gamma \ne 1$'in bir ekseni vardır. $a_k$'ler yönü korur, dolayısıyla $\gamma$, eksen boyunca bir $\ell$ uzunluğuyla ötelemedir. Eksen, $X$'te uzunluğu $\ell$ olan bir kapalı jeodezik verir ve bütün kapalı jeodezikler böyle ortaya çıkar. Ekseni bir koordinat düzleminde olan bir tabanda $\gamma$'nın matrisi yukarıdaki gibi bir ötelemedir, dolayısıyla izi $1 + 2\cosh\ell$'dir.

::: algorithm alg:scc-octagon (Sekizgen yüzeyinin kısa kapalı jeodezikleri)
1. girdi: harf sayısı $w$
2. $a_0, \dots, a_7$ matrislerini hesaplayın ve @eq:scc-relation bağıntısını kontrol edin
3. en çok $w$ harfli olan ve $a_k$, $a_{k+4}$ komşuları bulunmayan, $a_k$'lerle yazılmış her kelime için $\gamma$ çarpımını hesaplayın
4. $\gamma \ne 1$ ise $\ell$'yi $\operatorname{tr}\gamma = 1 + 2\cosh\ell$'den hesaplayın
5. farklı $\ell$ değerlerini artan sırayla döndürün
:::

Matrisler @eq:scc-relation bağıntısını, her elemanda en çok $10^{-10}$ hatayla sağlar. Ama az harfli bir kelime uzun bir jeodezik verebilir. Demek ki sonlu çoklukta kelimeden elde edilen bir liste, bir uzunluğun eksik olduğunun ispatı değildir. Bu grup için aritmetik yardım eder.

::: proposition prop:scc-octagon-lengths (Olanaklı uzunluklar)
$\Gamma$'daki her $\gamma \ne 1$ için şunu sağlayan $m, n \ge 1$ tam sayıları vardır:
$$ \cosh\frac{\ell}{2} = m + n\sqrt{2} , \qquad m \text{ tek sayı} , \qquad |m - n\sqrt{2}| \le 1 . $$ {#eq:scc-lengths}
Demek ki $X$'in bir kapalı jeodeziğinin en küçük uzunluğu $2\,\mathrm{arcosh}(1 + \sqrt{2}) = 3.05714$'tür.
:::

::: proof
Disk modelinde yönü koruyan izometriler, $|\alpha|^2 - |\beta|^2 = 1$ ile $z \mapsto \frac{\alpha z + \beta}{\bar{\beta}z + \bar{\alpha}}$'dır. Bunların ikisinin çarpımı için $\alpha'' = \alpha\alpha' + \beta\bar{\beta}'$ ve $\beta'' = \alpha\beta' + \beta\bar{\alpha}'$'dür. Merkezden $\phi$ yönünde $d$ ile öteleme için $\alpha = \cosh\frac{d}{2}$ ve $\beta = \sinh\frac{d}{2}\,e^{i\phi}$'dir. Eşlenik alma $\operatorname{Re}\alpha$'yı değiştirmez, dolayısıyla $\ell$ ile bir öteleme için $|\operatorname{Re}\alpha| = \cosh\frac{\ell}{2}$'dir.

$\varepsilon = e^{i\pi/4}$ ve $u = \sinh^2 r = 2 + 2\sqrt{2}$ olsun. $a_k$ için $\alpha = 1 + \sqrt{2}$ ve $\beta = \sqrt{u}\,\varepsilon^k$'dir. Her $\gamma \in \Gamma$ için şunu gösteriyoruz:
$$ \alpha \in 1 + \sqrt{2}\,\mathbb{Z}[\sqrt{2}, i] , \qquad \beta \in \sqrt{u}\,\mathbb{Z}[\varepsilon] . $$
Bu, $a_k$'ler için geçerlidir ve çarpımlar onu korur: $u = \sqrt{2} \cdot \sqrt{2}(1 + \sqrt{2})$ ve $u\varepsilon = \sqrt{2}(1 + \sqrt{2})(1 + i)$'dir. Demek ki $u\,\mathbb{Z}[\varepsilon] \subseteq \sqrt{2}\,\mathbb{Z}[\sqrt{2}, i]$'dir ve $\beta\bar{\beta}'$ oradadır. Dolayısıyla $m$ tek sayı olmak üzere $\operatorname{Re}\alpha = m + n\sqrt{2}$'dir. $(\alpha, \beta)$'nın işaretini, bu pozitif olacak biçimde seçiyoruz.

$\mathbb{Q}(\sqrt{2}, i)$ cisminin, $\sigma(\sqrt{2}) = -\sqrt{2}$ ve $\sigma(i) = i$ olan $\sigma$ otomorfizması vardır. Karmaşık eşlenik almayla değişmelidir. $\beta = \sqrt{u}\,\beta_0$ yazın ve $\sigma$'yı $|\alpha|^2 - u|\beta_0|^2 = 1$'e uygulayın. Sonuç şudur:
$$ |\sigma(\alpha)|^2 + (2\sqrt{2} - 2)\,|\sigma(\beta_0)|^2 = 1 . $$
Demek ki $|m - n\sqrt{2}| = |\operatorname{Re}\sigma(\alpha)| \le 1$'dir. $m + n\sqrt{2} = \cosh\frac{\ell}{2} > 1$ olduğundan iki sayının toplamı ve farkı pozitiftir, dolayısıyla $m, n \ge 1$'dir. En küçük değer $1 + \sqrt{2}$'dir ve $a_k$'ler bu değeri alır.
:::

@eq:scc-lengths koşulunu sağlayan ilk çiftler, uzunluk sırasıyla, aşağıdakilerdir. Program her birini, verilen sayıda harfi olan bir kelimeyle bulur. Matrislerle değil, $\alpha$ ve $\beta/\sqrt{u}$ ile tam sayılarda hesaplar. Demek ki tablo eksiksizdir.

| $(m, n)$ | $(1, 1)$ | $(3, 2)$ | $(5, 3)$ | $(5, 4)$ | $(7, 5)$ | $(9, 6)$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\ell$ | $3.05714$ | $4.89690$ | $5.82807$ | $6.11428$ | $6.67201$ | $7.10738$ |
| harf sayısı | $1$ | $2$ | $2$ | $2$ | $3$ | $4$ |

## Bir düz simidin noktası

::: algorithm alg:scc-lattice-moduli (Bir düz simidin $D$'deki noktası)
1. girdi: bir düzlem kafesinin, $b$, $a$'nın solunda olan bir $a, b$ tabanı
2. @alg:rmet-lattice ile bir $c, d$ indirgenmiş tabanını hesaplayın
3. $x = \frac{\langle c, d \rangle}{|c|^2}$ ve $y = \frac{|\det(c, d)|}{|c|^2}$ olsun
4. $d$, $c$'nin sağındaysa ve $x + iy$, $D$'nin bir iç noktasıysa $x$'in yerine $-x$ koyun
5. $x + iy$'yi döndürün
:::

::: example ex:scc-moduli-point (Uzun tabanlı bir kafes)
$a = (4, 1)$ ve $b = (7, 4)$ olsun. Algoritma $b$'den $2a$'yı çıkarır ve $a$'dan kısa olan $(-1, 2)$'yi elde eder. İndirgenmiş taban, $|c|^2 = 5$, $\langle c, d \rangle = 2$ ve $\det(c, d) = 9$ ile, $c = (-1, 2)$, $d = (-4, -1)$'dir. Demek ki nokta $0.4 + 1.8i$'dir. $300$ rastgele kafes için test, tabanı $SL(2, \mathbb{Z})$'nin rastgele matrisleriyle değiştirir ve nokta en çok $10^{-6}$ hatayla aynı kalır.
:::

::: check chk:scc-computing
1. $O^+(2, 1)$'deki bir ötelemenin matrisinin izi $15$'tir. $\ell$'yi bulun.
2. Sekizgen yüzeyi üzerinde $\cosh\frac{\ell}{2} = 2 + \sqrt{2}$ olan bir kapalı jeodezik var mıdır?
3. $D$'nin hangi noktası, tabanı $(1, 0)$, $(5, 1)$ olan kafese aittir?
:::
