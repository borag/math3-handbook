---
title: "Kenarları korumak"
source: content/C6-signal-processing/08-image-processing/06-imgp-total-variation.md
source_hash: "2b1faccc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gürültünün her yerde büyük farkları vardır, birkaç nesnenin resminin ise yalnızca çevre çizgilerinde. Bu yüzden veriye yakın olan ve farklarının büyüklükleri toplamı küçük olan bir görüntü arıyoruz.

::: definition def:imgp-total-variation (Ayrık toplam değişim)
$M$ satırlı ve $N$ sütunlu bir $u$ görüntüsü için $(Du)[i, j] \in \mathbb{R}^2$, ileri farkların şu ikilisi olsun:
$$ \big( u[i, j+1] - u[i, j], \; u[i+1, j] - u[i, j] \big) . $$
Birincisi son sütunda $0$, ikincisi son satırda $0$'dır. $u$'nun **ayrık toplam değişim**i (discrete total variation) şudur:
$$ \operatorname{TV}(u) = \sum_{i=0}^{M-1} \sum_{j=0}^{N-1} |(Du)[i, j]| . $$ {#eq:imgp-tv}
:::

::: lean def:imgp-total-variation
:::

Bir satır için bu, @def:bv-variation tanımındaki gibi, $|u[j+1] - u[j]|$'lerin toplamıdır. Yüksekliği $h$ olan bir basamağın değişimi $h$'dir, aynı uçlar arasındaki her monoton rampanınki de öyle. Demek ki bu ölçü rampayı kayırmaz. Karelerin toplamı onu kayırırdı: $n$ eşit parçalı bir rampa için bu toplam $n \cdot (\frac hn)^2 = \frac{h^2}{n}$'dir.

$\lambda > 0$ parametresiyle $f$'ye uygulanan **toplam değişimle gürültü giderme** (total variation denoising) şu problemdir:
$$ \min_u \; \tfrac12 \lVert u - f \rVert^2 + \lambda \operatorname{TV}(u) . $$ {#eq:imgp-rof}
Rudin, Osher ve Fatemi onu 1992'de, kısıt içeren bir biçimde, önerdi [@rudinosherfatemi1992]. Dualite onu pürüzsüz bir probleme çevirir.

$D^{\mathsf T}$, $D \colon \mathbb{R}^{M \times N} \to (\mathbb{R}^2)^{M \times N}$ doğrusal dönüşümünün devriği olsun. $p[i,j] \in \mathbb{R}^2$ vektörlerinden oluşan bir $p$ alanına, bütün $i, j$ için $|p[i, j]| \le 1$ ise *uygun* diyoruz.

::: theorem thm:imgp-chambolle (Toplam değişimle gürültü gidermenin duali) {lean="none: the dual of total variation denoising needs convex duality for a problem in finite dimension with the projection onto a product of discs, which Mathlib does not give in this form"}
$f$ bir görüntü ve $\lambda > 0$ olsun.

1. @eq:imgp-rof probleminin yalnız bir $u^*$ çözümü vardır. Bu çözüm $u^* = f - \lambda D^{\mathsf T} p^*$'dır; burada $p^*$, şu ifadenin değerini en küçük yapan herhangi bir uygun alandır:
$$ F(p) = \tfrac12 \lVert f - \lambda D^{\mathsf T} p \rVert^2 . $$ {#eq:imgp-dual}
2. Demek ki $u^* = f - P(f)$'dir; burada $P$, $\{ \lambda D^{\mathsf T} p : p \text{ uygun} \}$ kompakt dışbükey kümesi üzerine ortogonal izdüşümdür.
3. $p$ uygun olmak üzere $u = f - \lambda D^{\mathsf T} p$ ise ve bütün $i, j$ için $p[i,j] \cdot (Du)[i,j] = |(Du)[i,j]|$ ise $u = u^*$'dır.
:::

::: proof
@eq:imgp-rof içindeki amaç fonksiyonu süreklidir, kesin dışbükeydir ve $\lVert u \rVert \to \infty$ iken $\infty$'a gider. Demek ki yalnız bir $u^*$ minimum noktası vardır. $g(z) = \lambda \sum |z[i,j]|$ olmak üzere $\frac12 \lVert u - f \rVert^2 + g(Du)$'ya @thm:ldual-fenchel uygularız. Birinci terimin eşleniği $\frac12 \lVert w \rVert^2 + \langle w, f \rangle$'dir. $g^*(y)$ eşleniği, bütün $|y[i,j]| \le \lambda$ ise $0$, aksi durumda $\infty$'dur. $y = -\lambda p$ yazarız. Dual problem, uygun $p$'ler üzerinde şunu en büyük yapmaktır:
$$ -\tfrac12 \lVert \lambda D^{\mathsf T} p \rVert^2 + \langle \lambda D^{\mathsf T} p, f \rangle = \tfrac12 \lVert f \rVert^2 - \tfrac12 \lVert f - \lambda D^{\mathsf T} p \rVert^2 $$
Uygun alanlar kompakt bir küme oluşturur, dolayısıyla bir $p^*$ maksimum noktası vardır ve bu, $F$'nin bir minimum noktasıdır. Böyle her $p^*$ için @eq:ldual-fenchel-kkt içindeki birinci koşul $-\lambda D^{\mathsf T} p^* = u^* - f$'dir. Bu, 1. maddedir.

2\. maddedeki küme, kompakt dışbükey bir kümenin doğrusal bir dönüşüm altındaki görüntüsüdür, dolayısıyla kompakt ve dışbükeydir. 1\. madde gereğince $\lambda D^{\mathsf T} p^*$ onun $f$'ye en yakın noktasıdır.

3\. madde için $v$ herhangi bir görüntü olsun. $\mathbb{R}^2$'deki Cauchy-Schwarz eşitsizliği gereğince $\operatorname{TV}(v) \ge \sum p[i,j] \cdot (Dv)[i,j] = \langle D^{\mathsf T} p, v \rangle$'dir ve $v = u$ için eşitlik vardır. Demek ki $\lambda \operatorname{TV}(v) \ge \lambda \operatorname{TV}(u) + \langle f - u, v - u \rangle$'dur. $\frac12 \lVert v - f \rVert^2 = \frac12 \lVert u - f \rVert^2 + \langle u - f, v - u \rangle + \frac12 \lVert v - u \rVert^2$ özdeşliğini ekleyin. Toplam, amaç fonksiyonunun $v$'deki değerinin en az $u$'daki değeri kadar olduğunu söyler.
:::

Görüntünün ortalaması korunur: $D$ sabit görüntüleri $0$'a gönderir, dolayısıyla $D^{\mathsf T} p$'nin elemanlarının toplamı $0$'dır.

::: example ex:imgp-step (Gürültüsüz bir basamak)
$f = (0, 0, 0, 0, 4, 4, 4, 4)$ tek bir satır ve $\lambda = 2$ olsun. Çözümün aynı yerde bir basamak olduğunu tahmin ediyoruz. Tek bir satırda $p$'nin ikinci bileşenlerinin önemi yoktur ve birincileri sıralıyoruz. $p = (\frac14, \frac12, \frac34, 1, \frac34, \frac12, \frac14, 0)$ alanı uygundur. Son elemanı $0$'dır, çünkü ona hiçbir fark ait değildir. $p[-1] = 0$ ile $(D^{\mathsf T} p)[j] = p[j-1] - p[j]$, sol yarıda $-\frac14$, sağ yarıda $\frac14$'tür. Demek ki
$$ u = f - 2 D^{\mathsf T} p = (0.5, 0.5, 0.5, 0.5, 3.5, 3.5, 3.5, 3.5) . $$
Onun biricik farkı, $p = 1$ olan yerde, $3$'tür. @thm:imgp-chambolle teoreminin 3. maddesi gereğince çözüm budur. Basamak yerini korumuş ve $4$ yüksekliğinin $1$'ini yitirmiştir.
:::

Aynı alan, solda $m_1$ ve sağda $m_2$ elemanı olan, $h$ yüksekliğindeki bir basamak için de iş görür. $\lambda (\frac{1}{m_1} + \frac{1}{m_2}) \le h$ ise sol taraf $\frac{\lambda}{m_1}$ kadar yükselir, sağ taraf $\frac{\lambda}{m_2}$ kadar alçalır. Daha büyük bir $\lambda$ için aynı alanın $\frac{h}{\lambda} \big( \frac{1}{m_1} + \frac{1}{m_2} \big)^{-1} < 1$ katı uygundur ve sabit ortalamayı verir. Demek ki 3. madde gereğince çözüm bu ortalamadır.

## Çözümü hesaplamak

$F$ fonksiyonu dışbükey ve pürüzsüzdür; $u = f - \lambda D^{\mathsf T} p$ için gradyanı $-\lambda D u$'dur. $\lVert D \rVert \le \sqrt 8$ (@exr:imgp-gradient-norm) olduğundan gradyanın Lipschitz sabiti $\lambda^2 \lVert D \rVert^2 \le 8 \lambda^2$'dir. Uygun alanlar üzerine izdüşüm, uzunluğu $1$'den büyük olan her vektörü uzunluğuna böler. Demek ki @def:prox-fista, $\frac{1}{8\lambda^2}$ adımıyla uygulanır.

::: algorithm alg:imgp-chambolle (Toplam değişimle gürültü giderme)
Girdi: $m$ satırlı ve $n$ sütunlu bir $f$ görüntüsü, `l` olarak $\lambda$ parametresi ve adım sayısı `steps`. `Diff` $D$'dir, `DiffT` ise $D^{\mathsf T}$'dir. $p$ ve $q$ alanları $0$'dan başlar.

```go file=examples/C6/imaging/variation.go region=chambolle
primal := func(x, y Image) Image { // u = f - l D^T p
    v := DiffT(x, y)
    return New(m, n, func(i, j int) float64 { return f[i][j] - l*v[i][j] })
}
t := 1.0
for step := 0; step < steps; step++ {
    dx, dy := Diff(primal(qx, qy))
    next := (1 + math.Sqrt(1+4*t*t)) / 2
    for i := range px {
        for j := range px[i] {
            x := qx[i][j] + dx[i][j]/(8*l)
            y := qy[i][j] + dy[i][j]/(8*l)
            r := math.Max(1, math.Hypot(x, y))
            x, y = x/r, y/r // the projection onto the unit disc
            qx[i][j] = x + (t-1)/next*(x-px[i][j])
            qy[i][j] = y + (t-1)/next*(y-py[i][j])
            px[i][j], py[i][j] = x, y
        }
    }
    t = next
}
return primal(px, py)
```
:::

$p_k$, $k$ adımdan sonraki alan ve $u_k = f - \lambda D^{\mathsf T} p_k$ olsun. $p_0 = 0$ başlangıcının $p^*$'a uzaklığı en çok $\sqrt{MN}$'dir, dolayısıyla @thm:prox-fista-rate şunu verir:
$$ F(p_k) - F(p^*) \le \frac{16 \, \lambda^2 M N}{(k+1)^2} , \qquad \lVert u_k - u^* \rVert \le \frac{\sqrt{32} \, \lambda \sqrt{MN}}{k + 1} . $$ {#eq:imgp-rate}
İkinci sınır birincisinden çıkar. $u^* = f - P(f)$ olduğundan $\langle u^*, u_k - u^* \rangle \ge 0$'dır, dolayısıyla $\frac12 \lVert u_k - u^* \rVert^2 \le \frac12 \lVert u_k \rVert^2 - \frac12 \lVert u^* \rVert^2$'dir. @ex:imgp-step örneğindeki basamak için ortalama karesel hatanın karekökü $10$ adımdan sonra $0.157$, $50$ adımdan sonra $0.0026$'dır. Sınır $1.03$ ve $0.222$ verir.

@fig:imgp-total-variation yöntemi, iki düz şekil içeren bir resim üzerinde gösterir.

::: figure fig:imgp-total-variation {fig=c6-imgp-total-variation width=0.9}
Değeri $1$ olan bir disk ve değeri $0.5$ olan bir köşe, $0.2$ gürültüyle; genişliği $0.8$ olan Gauss filtresi; ve $\lambda = 0.2$ ile toplam değişimle gürültü giderme.
:::

Gauss filtresi için ortalama karesel hatanın karekökü $0.101$'dir. $0.8$ genişliği, $0.6$'dan $2$'ye kadar sekiz genişliğin en iyisidir. Toplam değişimle gürültü gidermenin hatası $0.044$'tür. Toplam değişim, gürültülü resimdeki $1510$'dan $164$'e iner, temiz resminki ise $163$'tür. Ama yumuşak gölgelemeli bir resimde küçük merdivenler oluşur ve ince doku gürültüyle birlikte yitirilir.

::: check chk:imgp-total-variation
1. Değeri $1$ olan tek bir iç piksel dışında $0$ olan bir görüntünün $\operatorname{TV}$'sini hesaplayın.
2. $f$ sabitse @eq:imgp-rof probleminin çözümü nedir?
3. Bir basamak için $m_1 = 10$, $m_2 = 40$ ve yükseklik $1$'dir. $\lambda = 2$ için ne kadar küçülür?
:::
