---
title: "Momentum dönüşümleri"
source: content/C8-classical-mechanics/05-symmetry-noether/04-symn-momentum-map.md
source_hash: "a7d499ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzayın dönmelerinin üç bağımsız ekseni vardır, dolayısıyla üç integral verirler. Boyutu $d$ olan bir $G$ [[lie-group|Lie grubu]] $d$ integral verir. Bunlar, değerleri $d$ boyutlu bir vektör uzayında olan tek bir dönüşümün bileşenleridir [@marsdenratiu1999, Bölüm 11 ve 12; @arnold1989, Ek 5].

## Tanım

$G$, $Q$ üzerinde soldan pürüzsüz etki etsin. $\mathfrak{g}$ [[lie-algebra-of-group|Lie cebirindeki]] $\xi$ için $\xi_Q$ şu infinitezimal üreteç olsun:
$$ \xi_Q(p) = \frac{d}{ds}\Big|_{s=0} \exp(s\xi) \cdot p , $$ {#eq:symn-xi-q}
G4 bunu $V_\xi$ yazar (@eq:lgp-generator). Bu, $g \mapsto g \cdot p$ dönüşümünün $e$'deki türevi altında $\xi$'nin görüntüsüdür, dolayısıyla $\xi$'ye göre doğrusaldır. Her $p \mapsto g \cdot p$ dönüşümü $(Q, L)$'nin bir simetrisiyse $G$'nin $L$'yi koruduğunu söyleriz.

::: definition def:symn-momentum-map (Momentum dönüşümü)
Etkinin **momentum dönüşümü** (momentum map), $\mathfrak{g}$'nin [[dual-space|dual uzayına]] giden ve şunu sağlayan $J \colon TQ \to \mathfrak{g}^*$ dönüşümüdür:
$$ \langle J(p, v), \xi\rangle = \Bigl\langle\frac{\partial L}{\partial v}(p, v), \xi_Q(p)\Bigr\rangle , \qquad \xi \in \mathfrak{g} . $$ {#eq:symn-momentum-map}
:::

::: lean def:symn-momentum-map
:::

Her $\xi$ için $\langle J, \xi\rangle$ sayısı, @def:symn-noether-integral tanımının $I_{\xi_Q}$ fonksiyonudur. Tanım, $G$'nin $L$'yi korumasını gerektirmez. Sonraki teorem gerektirir.

::: theorem thm:symn-momentum-map (Momentum dönüşümü hareketler üzerinde sabittir)
$G$, $Q$ üzerinde etki etsin ve $L$'yi korusun. O zaman $J$, $(Q, L)$'nin her hareketi boyunca sabittir. $L$, $t$'ye bağlı değilse ve $W$, $TQ$ üzerinde tersinirse $J$'nin, $\mathfrak{g}^*$'nin bir tabanındaki her bileşeni bir ilk integraldir.
:::

::: proof
$\xi \in \mathfrak{g}$'yi sabitleyin. @thm:lgp-exponential gereğince $s \mapsto \exp(s\xi)$, $G$'nin tek parametreli bir alt grubudur. Demek ki $h_s(p) = \exp(s\xi) \cdot p$, üreteci $\xi_Q$ olan tek parametreli bir simetri grubudur. @thm:symn-noether gereğince $\langle J, \xi\rangle$ her hareket boyunca sabittir. Bu, $\mathfrak{g}$'nin bir tabanındaki bütün $\xi$'ler için geçerlidir ve bu sayılar $J$'yi belirler.
:::

::: lean thm:symn-momentum-map
:::

::: example ex:symn-so2 (Düzlemin dönmeleri)
$G = SO(2)$, $Q = \mathbb{R}^2$ üzerinde dönmelerle etki etsin ve $U(\lvert\mathbf{x}\rvert)$ pürüzsüz olmak üzere $L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\lvert\mathbf{x}\rvert)$ olsun. Lie cebirinin boyutu $1$'dir. Onun $\xi$ elemanı $\xi$ açısal hızıyla dönmedir, dolayısıyla $\exp(s\xi)$, $s\xi$ açısıyla dönmedir ve
$$ \xi_Q(\mathbf{x}) = \xi\,(-x_2, x_1) . $$
$\partial L/\partial\mathbf{v} = m\mathbf{v}$ ile momentum dönüşümü şudur:
$$ \langle J(\mathbf{x}, \mathbf{v}), \xi\rangle = \xi\,m(x_1v_2 - x_2v_1) . $$ {#eq:symn-so2}
Demek ki $\mathfrak{g}^*$'yi $\mathbb{R}$ ile özdeşleştirdiğimizde $J$ açısal momentumdur. Orijinde her $\xi_Q$, $0$'dır ve orada $J = 0$'dır. Kutupsal açının orijinde değeri yoktur, ama $J$, $TQ$'nun tamamı üzerinde tanımlıdır.
:::

## J grup altında nasıl değişir

Bir hareketi döndürürseniz açısal momentumu da onunla birlikte döner. Genel bir grup için bu ifade, $G$'nin kendi Lie cebiri üzerindeki etkisini gerektirir. $g \in G$ için $\mathrm{Ad}_g \colon \mathfrak{g} \to \mathfrak{g}$, $h \mapsto ghg^{-1}$'in $e$'deki türevi olsun. Bir matris grubu için $\mathrm{Ad}_g\xi = g\xi g^{-1}$'dir. Grup, $\mathfrak{g}^*$ üzerinde soldan $(g \cdot \mu)(\xi) = \mu(\mathrm{Ad}_{g^{-1}}\xi)$ ile etki eder. Bir sol etki elde etmek için ters gereklidir.

::: proposition prop:symn-equivariance (Momentum dönüşümü etkiyi izler)
$G$, $Q$ üzerinde etki etsin ve $L$'yi korusun; $g \cdot (p, v)$, $p \mapsto g \cdot p$'nin teğet yükseltmesi olsun. O zaman
$$ \langle J(g \cdot (p, v)), \xi\rangle = \langle J(p, v), \mathrm{Ad}_{g^{-1}}\xi\rangle , \qquad g \in G , \ \xi \in \mathfrak{g} . $$ {#eq:symn-equivariance}
:::

::: lean prop:symn-equivariance
:::

Sade sözlerle: önce duruma $g$ ile etki edip sonra $J$'yi alın ya da önce $J$'yi alıp sonra $\mathfrak{g}^*$ üzerinde $g$ ile etki edin. Sonuç aynıdır. Bunu @exr:symn-equivariance alıştırmasında ispatlayacaksınız. Değişmeli bir grup için $\mathrm{Ad}_g$ birim dönüşümdür ve $J$ hiç değişmez. @ex:symn-so2 örneğindeki durum budur.

::: proposition prop:symn-so3 (Dönmelerin momentum dönüşümü açısal momentumdur)
$Q$, $(\mathbb{R}^3)^N$'nin, $R \in SO(3)$ olmak üzere $R \cdot (\mathbf{x}_1, \dots, \mathbf{x}_N) = (R\mathbf{x}_1, \dots, R\mathbf{x}_N)$ ile korunan bir açık kümesi olsun. $L = \frac12\sum_i m_i\lvert\mathbf{v}_i\rvert^2 - U(\mathbf{x})$ olsun. $\mathfrak{so}(3)$'ü $\mathbf{w} \mapsto \hat{\mathbf{w}}$ ile $\mathbb{R}^3$'le, onun dualini de iç çarpımla $\mathbb{R}^3$'le özdeşleştirin. O zaman
$$ J(\mathbf{x}, \mathbf{v}) = \mathbf{M} = \sum_i m_i\,\mathbf{x}_i \times \mathbf{v}_i , \qquad \mathbf{M}(R\mathbf{x}, R\mathbf{v}) = R\,\mathbf{M}(\mathbf{x}, \mathbf{v}) . $$ {#eq:symn-so3}
Bütün $R$'ler için $U(R\mathbf{x}) = U(\mathbf{x})$ ise $\mathbf{M}$ her hareket boyunca sabittir.
:::

::: proof
@prop:lgp-so3-cross gereğince, $\hat{\mathbf{w}}\mathbf{x} = \mathbf{w} \times \mathbf{x}$ olan $\mathbf{w} \mapsto \hat{\mathbf{w}}$, $\mathbb{R}^3$'ten $\mathfrak{so}(3)$ üzerine bir izomorfizmadır. Demek ki $\xi = \hat{\mathbf{w}}$'nin üreteci $\xi_Q(\mathbf{x}) = (\mathbf{w} \times \mathbf{x}_i)_i$'dir. $\partial L/\partial v$ kovektörü $(m_i\mathbf{v}_i)_i$'dir. @ex:symn-shift-rotation örneğindeki gibi
$$ \langle J, \hat{\mathbf{w}}\rangle = \sum_i m_i\mathbf{v}_i \cdot (\mathbf{w} \times \mathbf{x}_i) = \mathbf{w} \cdot \mathbf{M} . $$
Bu, birinci formüldür. İkincisi geçerlidir, çünkü $R \in SO(3)$ için $(R\mathbf{a}) \times (R\mathbf{b}) = R(\mathbf{a} \times \mathbf{b})$'dir. $U$ değişmezse $SO(3)$, $L$'yi korur ve @thm:symn-momentum-map son cümleyi verir.
:::

::: lean prop:symn-so3
:::

İkinci formül @eq:symn-equivariance ile uyuşur. Matrisler için $R^{-1}\hat{\mathbf{w}}R$, $R^{-1}\mathbf{w}$'nin şapkalısıdır ve $\mathbf{M} \cdot R^{-1}\mathbf{w} = R\mathbf{M} \cdot \mathbf{w}$'dir. Önerme, bir açısal momentumun neden yalnızca $3$ boyutta bir vektör olduğunu da açıklar. $\mathbb{R}^n$'de o, $\mathfrak{so}(n)$'nin dualinin bir elemanıdır; bunun boyutu ise $n(n-1)/2$'dir.

## On integral

Şimdi Galilei grubunun tamamını alın. Boyutu $10$'dur (@eq:nwtn-galilean): üç kaydırma, üç dönme, bir zaman kaydırması ve üç düzgün hareket.

::: proposition prop:symn-ten-integrals ($N$ noktanın on integrali)
$Q \subseteq (\mathbb{R}^3)^N$, çarpışmasız konumların kümesi olsun. $U \colon Q \to \mathbb{R}$ pürüzsüz ve kuvvetler $\mathbf{F}_i = -\partial U/\partial\mathbf{x}_i$ olsun.

1. Yasa Galilei dönüşümleri altında değişmezse (@prop:nwtn-galilean-invariance), bütün $R \in SO(3)$ ve $\mathbf{b} \in \mathbb{R}^3$ için $U(R\mathbf{x}_1 + \mathbf{b}, \dots, R\mathbf{x}_N + \mathbf{b}) = U(\mathbf{x}_1, \dots, \mathbf{x}_N)$'dir.
2. $U$'nun bu özelliği varsa $\mathbf{P}$ ve $\mathbf{M}$'nin bileşenleri ve $E = T + U$ enerjisi her hareket boyunca sabittir. Bunlar $TQ$ üzerinde yedi fonksiyondur.
3. $m = \sum_i m_i$ ve $\mathbf{X}$ kütle merkezi olmak üzere, $\mathbf{K} = m\mathbf{X} - t\mathbf{P}$'nin üç bileşeni de her hareket boyunca sabittir. Bunlar $t$'ye bağlıdır ve $\mathbf{K} = m\mathbf{X}(0)$'dır.
:::

::: lean prop:symn-ten-integrals
:::

Bunu @exr:symn-ten-integrals alıştırmasında ispatlayacaksınız. @prop:symn-boost önermesinin göstereceği gibi, $\mathbf{K}$'yi düzgün hareket dönüşümleri verir. Varsayım bir potansiyeldir. Potansiyeli olmayan kuvvetler için sonucun bazı parçaları yine elimizdedir. Kuvvetler $\mathbf{F}_{ji} = -\mathbf{F}_{ij}$ çiftleri hâlinde geliyorsa $\mathbf{P}$ ve $\mathbf{K}$ sabittir (@prop:nwtn-momentum). Her $\mathbf{F}_{ij}$ ayrıca iki noktadan geçen doğru boyunca yöneliyorsa $\mathbf{M}$ sabittir, çünkü bir çiftin torklarının toplamı $(\mathbf{x}_i - \mathbf{x}_j) \times \mathbf{F}_{ij} = \mathbf{0}$'dır. Enerji daha fazlasını gerektirir: iki nokta arasında, onları birleştiren doğru boyunca olan sürtünme $\mathbf{P}$, $\mathbf{K}$ ve $\mathbf{M}$'yi korur, ama $E$ düşer.

::: algorithm alg:symn-integrals ($N$ noktanın on integrali)
1. girdi: $m_i > 0$ kütleleri, farklı $\mathbf{x}_i$ konumları, $\mathbf{v}_i$ hız vektörleri, $t$ zamanı ve her çiftin $r > 0$ için tanımlı $u_{ij}(r)$ potansiyel enerjisi
2. $\mathbf{P} = \mathbf{M} = \mathbf{K} = \mathbf{0}$ ve $E = 0$ olsun
3. $i = 1, \dots, N$ için:
4. $\quad$ $\mathbf{q} = m_i\mathbf{v}_i$ olsun
5. $\quad$ $\mathbf{P}$'ye $\mathbf{q}$'yu, $\mathbf{M}$'ye $\mathbf{x}_i \times \mathbf{q}$'yu, $\mathbf{K}$'ye $m_i\mathbf{x}_i$'yi ve $E$'ye $\frac12\mathbf{q} \cdot \mathbf{v}_i$'yi ekleyin
6. $\quad$ her $j < i$ için $E$'ye $u_{ij}(\lvert\mathbf{x}_i - \mathbf{x}_j\rvert)$'yi ekleyin
7. $\mathbf{P}$, $\mathbf{M}$, $\mathbf{K} - t\mathbf{P}$ ve $E$'yi döndürün
:::

`examples/C8/noether` Go paketinde bu algoritma vardır. Kodda `l` $\mathbf{M}$, `k` $\mathbf{K}$, `u` ise çift potansiyelidir.

```go file=examples/C8/noether/noether.go region=integrals
for i := range m {
    q := v[i].Scale(m[i])
    p = p.Add(q)
    l = l.Add(x[i].Cross(q))
    k = k.Add(x[i].Scale(m[i]))
    e += q.Dot(v[i]) / 2
    for j := 0; j < i; j++ {
        e += u(i, j, x[i].Add(x[j].Scale(-1)).Norm())
    }
}
return p, l, k.Add(p.Scale(-t)), e
```

::: example ex:symn-three-bodies (Üç cismin on integrali)
Üç cisim birbirini $u_{ij} = -m_im_j/r$ ile çekiyor. $t = 0$'da şöyle olsun:

| Cisim | $m_i$ | $\mathbf{x}_i$ | $\mathbf{v}_i$ |
| --- | --- | --- | --- |
| 1 | $3$ | $(0, 0, 0)$ | $(0, 0, 0)$ |
| 2 | $2$ | $(2, 1, 0)$ | $(-1, 1, 0)$ |
| 3 | $1$ | $(-1, 2, 1)$ | $(-1, 0, 1)$ |

O zaman $\mathbf{P} = (-2, 2, 0) + (-1, 0, 1) = (-3, 2, 1)$ ve $\mathbf{M} = (0, 0, 6) + (2, 0, 2) = (2, 0, 8)$'dir. Sonra $\mathbf{K} = (4, 2, 0) + (-1, 2, 1) = (3, 4, 1)$'dir. Enerji şudur:
$$ E = 3 - \frac{6}{\sqrt5} - \frac{3}{\sqrt6} - \frac{2}{\sqrt{11}} = -1.51105 . $$
Kütle merkezi $\mathbf{X}(t) = \frac16(3, 4, 1) + \frac t6(-3, 2, 1)$ doğrusu üzerinde hareket eder. @fig:symn-three-body, Runge-Kutta yöntemiyle hesaplanan hareketi $t = 5$'e kadar gösterir. Toplam momentum, yuvarlama dışında, sabittir.
:::

::: figure fig:symn-three-body {fig=c8-symn-three-body width=0.85}
@ex:symn-three-bodies örneğindeki üç cisim, $0 \le t \le 5$ için, $z$ ekseni boyunca bakıldığında. Yollar birbirinin çevresinde kıvrılır. Kütle merkezleri (kesikli) bir doğru üzerinde hareket eder ve doğru üzerindeki çentikler eşit aralıklı anlardadır.
:::

Neden momentum tamdır, enerji ise değildir? Bir Runge-Kutta yönteminin her aşaması hız vektörlerini ve kuvvetleri toplar ve kuvvetlerin toplamı $\mathbf{0}$'dır. Demek ki yöntem her doğrusal integrali korur. Açısal momentum ve enerji doğrusal değildir ve yöntem bunlarda, @exr:symn-three-bodies alıştırmasında ölçeceğiniz bir hata yapar.

::: check chk:symn-momentum-map
1. $\mathbb{R}^2$ grubu düzlem üzerinde kaydırmalarla etki ediyor. $L = \frac12m\lvert\mathbf{v}\rvert^2$ için momentum dönüşümünü bulun.
2. Bir durum için $\mathbf{M} = (0, 0, 2)$ olsun. Durumu $x$ ekseni etrafında, $\mathbf{e}_2 \mapsto \mathbf{e}_3$ olacak biçimde, $90$ derece döndürün. Yeni $\mathbf{M}$'yi bulun.
3. Üç cisim, orijinde sabit duran bir güneşin alanında hareket ediyor ve birbirini çekiyor. On büyüklükten hangileri hâlâ sabittir?
:::
