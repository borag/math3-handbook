---
title: "Sınırları hesaplamak"
source: content/N12-spectral-theory/09-min-max/07-mmax-computing.md
source_hash: "4d6e3d1e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rayleigh-Ritz, formun bir ortonormal tabandaki matrisini ve onun özdeğerlerini gerektirir. Temple eşitsizliği ayrıca $A u$'yu ve spektrumun geri kalanı için bir $\nu$ alt sınırını gerektirir. $A = -\frac{d^2}{dx^2} + x^4$ için Hermite tabanında ikisi de eldedir ve iki sınır $1.0603620905$'te buluşur.

::: algorithm alg:mmax-ritz (Jacobi döndürmeleriyle Rayleigh-Ritz)
1. girdi: $L$'nin bir $\varphi_1, \ldots, \varphi_n$ ortonormal tabanı için $n \times n$ simetrik $h = (q(\varphi_i, \varphi_j))$ matrisi
2. $S = h$ ve $V = I$ olsun
3. yineleyin: $S_{pq} \ne 0$ olan her $p < q$ çifti için, $p$ ve $q$'nun düzleminde $(J^T S J)_{pq} = 0$ olan $J$ döndürmesini alın ve $S \leftarrow J^T S J$ ve $V \leftarrow V J$ yapın; $\sum_{p < q} S_{pq}^2 \le 10^{-26} \sum_{i, j} h_{ij}^2$ olduğunda durun
4. $S$'nin köşegen elemanlarını artan sırada, yani Ritz değerlerini, ve $V$'nin bunlara karşılık gelen sütunlarını, yani Ritz vektörlerinin katsayılarını döndürün
:::

```go file=examples/N12/minmax/minmax.go region=ritz
theta := (s[q][q] - s[p][p]) / (2 * s[p][q])
t := 1 / (math.Abs(theta) + math.Sqrt(theta*theta+1))
if theta < 0 {
    t = -t
}
c := 1 / math.Sqrt(t*t+1)
sn := t * c
for k := 0; k < n; k++ {
    skp, skq := s[k][p], s[k][q]
    s[k][p] = c*skp - sn*skq
    s[k][q] = sn*skp + c*skq
    vkp, vkq := v[k][p], v[k][q]
    v[k][p] = c*vkp - sn*vkq
    v[k][q] = sn*vkp + c*vkq
}
for k := 0; k < n; k++ {
    spk, sqk := s[p][k], s[q][k]
    s[p][k] = c*spk - sn*sqk
    s[q][k] = sn*spk + c*sqk
}
```

Bu kod, 3. adımda bir $p < q$ çifti için yapılan döndürmedir. $S$'yi $h$'ye benzer tutar ve ağırlığı $S_{pq}$'dan köşegene taşır; köşegen dışı toplam bir kez küçük olunca, her tarama onun, bir sabit çarpan farkıyla, karesini alır. $V$'nin sütunları ortonormal kalır. 4. adımda döndürülen birinci sütun, yani $S$'nin en küçük köşegen elemanına ait olan sütun, normu $1$ olan ve $q(u) = \nu_1$'i sağlayan $u = \sum_j V_{j1} \varphi_j$ Ritz vektörünü verir.

::: algorithm alg:mmax-temple (Temple'ın alt sınırı)
1. girdi: bir $u = \sum_{j < n} c_j \varphi_j$ birim vektörünün $c$ katsayıları, $j < n$ için ve gerdiği uzay $A \varphi_j$'leri içeren bir ortonormal ailenin bütün $i$'leri için $a_{ij} = \langle \varphi_i, A \varphi_j \rangle$ sayıları ve $\nu$
2. $w = a c$ olsun, dolayısıyla $A u = \sum_i w_i \varphi_i$'dir; $e = \sum_{i < n} c_i w_i$ ve $s = \sum_i w_i^2$ olsun
3. $e \ge \nu$ ise durun: sınır yoktur
4. $e - (s - e^2)/(\nu - e)$ değerini döndürün
:::

```go file=examples/N12/minmax/minmax.go region=temple
ax2 := 0.0
for i := range a {
    w := 0.0
    for j := range c {
        w += a[i][j] * c[j]
    }
    ax2 += w * w
    if i < len(c) {
        e += c[i] * w
    }
}
if e >= nu {
    return 0, e, ErrGap
}
lower = e - (ax2-e*e)/(nu-e)
```

Kuartik salınıcı için $x^4 g_j$, $g_{j-4}, \ldots, g_{j+4}$'ün gerdiği uzaydadır, dolayısıyla $A$, $g_0, \ldots, g_{n-1}$'in gerdiği uzayı $g_0, \ldots, g_{n+3}$'ün gerdiği uzayın içine götürür ve @alg:krel-hermite-matrix matrisinin $(n+4) \times n$ bloğu $A u$'yu kesin olarak verir. Her $g_j$, $D(A)$'dadır: bir polinom çarpı $e^{-x^2/2}$'dir ve $v \in Q(A)$ için $v \bar g_j'$ çarpımının türevi integrallenebilirdir ve çarpım $\pm\infty$'da $0$'a yakınsar. Demek ki kısmi integrasyon, $f = -g_j'' + x^4 g_j \in L^2$ ile $q(v, g_j) = \langle v, f \rangle$ verir ve @thm:qfrm-representation teoreminin 4. maddesi uygulanır.

$\nu$ sayısı bir karşılaştırmadan gelir. $(x^2 - a)^2 \ge 0$ olduğundan her $a > 0$ için $x^4 \ge 2a x^2 - a^2$'dir, dolayısıyla formlar olarak $A \ge A_a = -\frac{d^2}{dx^2} + 2a x^2 - a^2$ ve $Q(A) \subset Q(A_a)$'dır. @ex:sadj-oscillator örneğini ölçeklemek, $A_a$'nın özdeğerlerinin $\sqrt{2a} (2k + 1) - a^2$ olduğunu gösterir ve @cor:mmax-monotone, $\mu_{k+1}(A) \ge \sqrt{2a}(2k + 1) - a^2$ verir. En iyi seçim olan $2a = (2k+1)^{2/3}$ şunu verir:
$$ \mu_{k+1}(A) \ge \tfrac34 (2k + 1)^{4/3} . $$ {#eq:mmax-quartic-lower}
$k = 1$ için bu, $\nu = \frac34 \cdot 3^{4/3} \approx 3.2451 \le \mu_2$'dir, dolayısıyla @thm:mmax-temple uygulanır. Kaba bir $\nu$'nün bedeli küçüktür, çünkü hata, artığın karesinin $\nu - e$'ye bölümüdür.

Tablo, $n$ Hermite fonksiyonu için, `examples/N12/minmax` içindeki `Quartic` ile hesaplanan $\nu_1$ üst sınırını ve Ritz vektörünün Temple sınırını verir. $n$ çift sayıysa son fonksiyon $g_{n-1}$ tek fonksiyondur, dolayısıyla iki değer de $n - 1$ için olanlara eşittir.

| $n$ | üst sınır | Temple alt sınırı |
| --- | --- | --- |
| $2$ | $1.25$ | $-0.504$ |
| $4$ | $1.071091654200$ | $0.904398942895$ |
| $8$ | $1.065027659535$ | $0.924230457674$ |
| $12$ | $1.060452950654$ | $1.050753193820$ |
| $16$ | $1.060387843121$ | $1.059009894350$ |
| $24$ | $1.060362169240$ | $1.060346896207$ |
| $40$ | $1.060362090614$ | $1.060362064351$ |
| $60$ | $1.060362090484$ | $1.060362090458$ |

Demek ki $60$ fonksiyonla $1.0603620904 \le \mu_1 \le 1.0603620905$'tir; bu, @sec:krel-computing kısmında verilen her basamağın, aritmetikteki yuvarlama farkıyla, bir ispatıdır. Üst sınırlar, @prop:mmax-ritz önermesinin söylediği gibi, azalır; ama alt sınırlar artmayabilir, çünkü artık $n$'ye göre monoton değildir. Üst hata, yaklaşık olarak, Ritz vektörünün form normundaki hatasının karesi, alt hata ise, yaklaşık olarak, artığının karesidir ve bu daha büyüktür (@fig:mmax-temple).

::: figure fig:mmax-temple {fig=n12-mmax-temple width=0.95}
(a) $-\frac{d^2}{dx^2} + x^4$'ün temel durumu için Rayleigh-Ritz üst sınırı ve Temple alt sınırı, Hermite fonksiyonlarının $n = 4, 6, \ldots, 30$ sayısına karşı; $1.0603620905$'e (kesikli) iki yandan yaklaşırlar. (b) İki sınırın $\mu_1 = 1.06036209048418$'e ($120$ Hermite fonksiyonuyla hesaplandı) uzaklıkları, logaritmik ölçekte, $n = 4, 6, \ldots, 60$'a karşı.
:::

@sec:qfrm-computing kısmındaki, L biçimli bölgenin sonlu eleman değerleri de Ritz değerleridir. $V_\ell$ uzayı $Q_U$'nun içindedir ve @alg:qfrm-fem-eigen algoritmasının genelleştirilmiş özdeğer problemi, $-\Delta_U$'nun $V_\ell$'ye, ortonormal olmayan bir tabandaki sıkıştırmasıdır. Demek ki $9.91655, 9.72837, \ldots, 9.64366$, $9.6397238440$ için, $V_{\ell/2} \supset V_\ell$ olduğundan, ağ inceltildikçe azalan üst sınırlardır. Bir Temple sınırına ulaşılamaz: parçalı doğrusal bir $u$, $D(-\Delta_U)$'da değildir, çünkü $\Delta u$ kenarlar üzerinde bir ölçüdür.

::: check chk:mmax-computing
1. @eq:mmax-quartic-lower eşitsizliğini kullanarak $-\frac{d^2}{dx^2} + x^4$'ün $10$'un altında en çok üç özdeğeri olduğunu gösterin.
2. Tablodaki Temple sınırı $n = 2$ için neden pozitif çıkmaz?
:::
