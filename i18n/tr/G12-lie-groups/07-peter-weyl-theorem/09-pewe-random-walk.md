---
title: "Yeniden rastgele yürüyüş"
source: content/G12-lie-groups/07-peter-weyl-theorem/09-pewe-random-walk.md
source_hash: "c944e1d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mu$, kompakt $G$ grubunun Borel kümeleri üzerinde bir olasılık ölçüsü ve $g_1, g_2, \dots$, dağılımı $\mu$ olan bağımsız rastgele elemanlar olsun. $g_n \cdots g_1$ çarpımının $\mu_n$ dağılımının Haar ölçüsünden ne kadar uzak olduğunu soruyoruz. [Toplam varyasyon uzaklığı]{.idx}, herhangi bir testin bulabileceği en büyük olasılık farkıdır:
$$ d_{TV}(\mu_n, \mu_G) = \sup_A |\mu_n(A) - \mu_G(A)| . $$ {#eq:pewe-tv}
$\mu_n$'nin bir $p$ yoğunluğu varsa supremuma $A = \{p > 1\}$'de ulaşılır. $\int (p - 1) \, dg = 0$ olduğundan bu, $\frac12\int_G |p - 1| \, dg$'dir.

$\mu$, açısı sabit olan ve ekseni rastgele olan durumdaki gibi, eşleme altında değişmez olsun. O zaman indirgenemez bir $V$ üzerinde $\int g|_V \, d\mu(g)$ ortalaması $G$ ile değişmelidir. Demek ki şu skalerdir:
$$ r_V = \frac{1}{d_V}\int_G \chi_V \, d\mu , \qquad |r_V| \le 1 . $$ {#eq:pewe-factor}
Bağımsız matrislerin çarpımının ortalaması, ortalamaların çarpımıdır. Demek ki $g_n \cdots g_1$'in $V$ üzerindeki ortalaması $r_V^n$'dir.

::: theorem thm:pewe-random-walk (Haar ölçüsüne uzaklık) {lean="none: the proof needs the Plancherel formula for compact groups, which this library has not stated yet"}
$\mu$, kompakt bir $G$ grubu üzerinde eşleme altında değişmez bir olasılık ölçüsü ve $n \ge 1$ olsun.

1. Toplam aşikâr olmayan $V \in \widehat G$'ler üzerinden alınmak üzere $\displaystyle B_n = \sum_{V \ne 1} d_V^2\,|r_V|^{2n} < \infty$ ise $\mu_n$'nin yoğunluğu şudur:
$$ p_n = \sum_{V \in \widehat G} d_V \, \overline{r_V}^{\,n}\chi_V \in L^2(G) , \qquad \text{ve} \quad d_{TV}(\mu_n, \mu_G) \le \tfrac12\sqrt{B_n} . $$ {#eq:pewe-walk-bound}
2. Aşikâr olmayan her $V \in \widehat G$ için $d_{TV}(\mu_n, \mu_G) \ge \frac12|r_V|^n$'dir.
:::

::: proof
1\. Karakterler ortonormaldir, dolayısıyla seri $L^2(G)$'de yakınsar ve $\lVert p_n - 1 \rVert^2 = B_n$'dir. $\varphi(g) = \langle v, gw \rangle$, $V$'nin bir katsayısı olsun. O zaman $\int \varphi \, d\mu_n = r_V^n\langle v, w \rangle$'dir. Ortogonallik gereğince $\int \varphi\,p_n \, dg$'de yalnızca $\overline{\chi_V}$ karakterli terim sayılır. Bu terim $\overline V$'ye aittir ve çarpanı $r_{\overline V} = \overline{r_V}$'dir. @eq:pewe-orthogonality gereğince $\int \overline{\chi_V}\,\varphi \, dg = \langle v, w \rangle/d_V$'dir. Demek ki $\int \varphi\,p_n \, dg = d_V \, r_V^n\langle v, w \rangle/d_V = r_V^n\langle v, w \rangle$'dir. İki integral $\mathcal{R}(G)$ üzerinde uyuşur. @thm:pewe-peter-weyl gereğince $C(G)$ üzerinde de uyuşurlar. $V$ ve $\overline V$'nin terimleri birbirinin eşleniği olduğundan $p_n$ fonksiyonu gerçektir. $p^\pm \ge 0$ olmak üzere $p_n = p^+ - p^-$ yazın. O zaman $\mu_n + p^- dg$ ve $p^+ dg$ ölçüleri her sürekli fonksiyona aynı integrali verir, dolayısıyla eşittir (@thm:rmk-regular ve @thm:rmk-riesz). Buradan $\mu_n = p_n \, dg$'dir. Son olarak $\int |p_n - 1| \, dg \le \lVert p_n - 1 \rVert$'dir.

2\. $\psi = \chi_V/d_V$ fonksiyonu için $|\psi| \le 1$, $\int \psi \, d\mu_G = 0$ ve $\int \psi \, d\mu_n = r_V^n$'dir. $|c| = 1$ olan uygun bir $c$ için $c\psi$'nin $u$ gerçek kısmının ortalamaları $0$ ve $|r_V|^n$'dir. O zaman $-1 \le u \le 1$'dir. $-1 < s < 1$ için $\{u > s\}$ kümelerinin $\mu_n$ ve $\mu_G$'ye göre olasılıkları arasındaki fark en çok $d_{TV}$'dir. Her $\nu$ olasılık ölçüsü için $\int u \, d\nu = -1 + \int_{-1}^1 \nu(u > s) \, ds$ olduğundan $|r_V|^n \le 2\,d_{TV}$ elde ederiz.
:::

$B_k$'nin bir $k$ için sonlu olduğunu varsayın. O zaman $V \ne 1$ olan çarpanların mutlak değerlerinin bir $r$ en büyüğü vardır ve $n > k$ için $B_n \le r^{2(n - k)}B_k$'dir. Demek ki uzaklık, $\frac12r^n$ ile $r^n$'nin sabit bir katı arasındadır ve hızı $r$ belirler.

::: example ex:pewe-quarter ($90^\circ$'lik dönmeler)
Düzgün dağılımlı rastgele bir eksen çevresinde $\alpha$ kadar bir dönme için $V_{2l}$'nin çarpanı $r_l = \chi_{2l}(\alpha)/(2l + 1)$'dir (@eq:pewe-chi). $\alpha = 90^\circ$ için çarpanlar
$$ 1, \; \tfrac13, \; -\tfrac15, \; -\tfrac17, \; \tfrac19, \; \tfrac1{11}, \; \dots \qquad (l = 0, 1, 2, \dots) , $$ {#eq:pewe-quarter}
sayılarıdır, çünkü $\sin(2l + 1)45^\circ = \pm\sin 45^\circ$'dir. Demek ki $B_n = \sum_{l \ge 1} (2l + 1)^{2 - 2n}$'dir. $n = 1$ için toplam sonsuzdur ve yoğunluk yoktur: açı hep $90^\circ$'dir ve uzaklık $1$'dir. $n \ge 2$ için toplamlar bilinir: $B_2 = \frac{\pi^2}8 - 1$, $B_3 = \frac{\pi^4}{96} - 1$ ve $B_4 = \frac{\pi^6}{960} - 1$.

| $n$ | $B_n$ | $\frac12\sqrt{B_n}$ | $d_{TV}(\mu_n, \mu_G)$ | $\frac12 \cdot 3^{-n}$ |
| --- | --- | --- | --- | --- |
| $2$ | $0.2337$ | $0.2417$ | $0.1154$ | $0.0556$ |
| $3$ | $0.01468$ | $0.0606$ | $0.0537$ | $0.0185$ |
| $4$ | $0.001447$ | $0.0190$ | $0.0143$ | $0.0062$ |
| $5$ | $0.000155$ | $0.0062$ | $0.0054$ | $0.0021$ |

Dört dönmeden sonra konumu inceleyen hiçbir testin üstünlüğü $0.0191$'den büyük değildir. Uzun vadede her yeni dönme uzaklığı yaklaşık $3$'e böler (@fig:pewe-walk).
:::

::: figure fig:pewe-walk {fig=g12-pewe-walk width=0.9}
$90^\circ$'lik dönmelerle yürüyüş. Dönmelerin $n$ sayısına karşı, logaritmik ölçekle, @thm:pewe-random-walk teoreminin sınırı (kareler), gerçek uzaklık (dolu noktalar) ve $\frac12 \cdot 3^{-n}$ alt sınırı (içi boş noktalar).
:::

Gerçek uzaklık için yoğunluklar gerekir. İki dönmeden sonra @eq:pewe-two-turns, sınırlı olmayan $p_2 = \pi/(4\sin\frac\theta2)$'yi verir. Üç dönme için, $0 \le x \le \pi$ olmak üzere $\sum_{l \ge 0} \cos((2l + 1)x)/(2l + 1)^2 = \frac{\pi^2}8 - \frac{\pi x}4$ toplamını kullanırız. $p_3$ serisine $(2l + 1)r_l = \sqrt2\sin(2l + 1)\frac\pi4$ ile @eq:pewe-chi formülünü yerleştirin ve sinüsler için çarpım formülünü kullanın:
$$ p_3(\theta) = \frac{\sqrt2\,\pi}8 \cdot \frac{\min(\theta, \frac\pi2)}{\sin\frac\theta2} . $$ {#eq:pewe-three-turns}
Açının $\frac{\sqrt2}4\min(\theta, \frac\pi2)\sin\frac\theta2$ yoğunluğunu elde etmek için $(1 - \cos\theta)/\pi$ ile çarpın (@fig:pewe-series).

::: figure fig:pewe-series {fig=g12-pewe-series width=1.0}
$90^\circ$'lik 2 dönmeden (solda) ve 3 dönmeden (sağda) sonra açının yoğunluğu. Kalın: kesin yoğunluk. İnce: @eq:pewe-walk-bound serisinin $l \le 2$ ve $l \le 8$ olan kısmi toplamları. Kesikli: Haar ölçüsü.
:::

::: pitfall pit:pewe-finite-steps
$\mu$ sonlu sayıda dönmenin üzerinde toplanmışsa her $\mu_n$ de öyledir ve bütün $n$'ler için $d_{TV}(\mu_n, \mu_G) = 1$'dir. Sürekli fonksiyonların ortalamaları yine de Haar ölçüsününkilere yakınsayabilir.
:::

::: algorithm alg:pewe-walk (Sınır ve simülasyon)
**Girdi:** bir dönmenin $\alpha \in (0, \pi]$ açısı, dönmelerin $n$ sayısı, bir $L$ derecesi. **Çıktı:** uzaklık için bir sınır ($n \ge 2$) ve $n$ dönmeden sonraki tek bir rastgele açı.

1. $1 \le l \le L$ için $(2l + 1)^2r_l^{2n}$'leri toplayın.
2. $|(2l + 1)r_l| \le 1/\sin\frac\alpha2$ olduğundan $l > L$ olan terimlerin $B_n$ toplamına katkısı en çok $\dfrac{(2L + 1)^{3 - 2n}}{2(2n - 3)\sin^{2n}\frac\alpha2}$'dir. Bu sayıyı da ekleyin ve karekökün yarısını alın.
3. Simülasyon için $1$ kuaterniyonuyla başlayın. Her adımda düzgün dağılımlı bir $\mathbf{n}$ ekseni seçin ve soldan $\cos\frac\alpha2 + \sin\frac\alpha2\,\mathbf{n}$ ile çarpın.
:::

```go file=examples/G12/peterweyl/walk.go region=walk
func AngleAfter(r *rand.Rand, a float64, n int) float64 {
    w, x, y, z := 1.0, 0.0, 0.0, 0.0
    c, s := math.Cos(a/2), math.Sin(a/2)
    for range n {
        h, phi := 2*r.Float64()-1, 2*math.Pi*r.Float64()
        k := s * math.Sqrt(1-h*h)
        p, q, t := k*math.Cos(phi), k*math.Sin(phi), s*h
        w, x, y, z = c*w-p*x-q*y-t*z, c*x+p*w+q*z-t*y,
            c*y+q*w+t*x-p*z, c*z+t*w+p*y-q*x
    }
    return 2 * math.Atan2(math.Sqrt(x*x+y*y+z*z), math.Abs(w))
}
```

Paketin `Bound` fonksiyonu 1. ve 2. adımları yapar. Bir test, üç dönmeli 100 000 yürüyüş yapar ve açıları $20$ sınıfa ayırır. Her sınıfta ölçülen yoğunluğun @eq:pewe-three-turns formülünden farkı $0.02$'den küçüktür.

::: check chk:pewe-random-walk
1. Yarım dönmeler, yani $\alpha = 180^\circ$ için $r_l$ çarpanlarını bulun. Yürüyüşün özelliği nedir?
2. Sınır, uzaklığın en çok $10^{-3}$ olması için kaç tane $90^\circ$'lik dönme gerektirir?
3. $\mu$, kapalı bir $N$ normal alt grubu üzerindeki Haar ölçüsü olsun. $r_V$ hangi değerleri alabilir?
:::
