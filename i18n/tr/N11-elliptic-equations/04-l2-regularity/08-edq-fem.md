---
title: "Sonlu elemanların mertebesi"
source: content/N11-elliptic-equations/04-l2-regularity/08-edq-fem.md
source_hash: "174580f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Karesel ortalamada ikinci mertebe

@thm:ewk-fem, $u \in H^2(U)$ ise doğrusal sonlu elemanların enerji normundaki hatasını $C h \lVert D^2 u \rVert$ ile sınırlar. Şimdi bunun ne zaman böyle olduğunu biliyoruz. @ex:ewk-square örneğindeki tablo, değerlerin kendilerinin daha hızlı, $h^2$ mertebesiyle yakınsadığını gösterdi. Bunun nedeni, düzenliliğin, başka bir denklem için, ikinci bir kullanımıdır.

::: theorem thm:edq-l2-error (Dışbükey bir çokgende hatalar)
$U \subset \mathbb{R}^2$, ağ büyüklüğü $h$ ve bütün açıları en az $\theta_0$ olan bir $\mathcal{T}$ üçgenlemesiyle birlikte dışbükey bir çokgen olsun. $f \in L^2(U)$ olsun, $u \in H_0^1(U)$, $-\Delta u = f$'nin zayıf çözümü ve $u_\mathcal{T} \in V_\mathcal{T}$ onun sonlu eleman yaklaşımı olsun. O zaman
$$ \lVert \nabla (u - u_\mathcal{T}) \rVert \le C h \, \lVert f \rVert , \qquad \lVert u - u_\mathcal{T} \rVert \le C^2 h^2 \, \lVert f \rVert , $$ {#eq:edq-l2-error}
burada $C$ yalnızca $\theta_0$'a bağlıdır.
:::

::: proof
*Enerji.* @thm:edq-convex gereğince $\lVert D^2 u \rVert \le \lVert f \rVert$'dir. Bunu @thm:ewk-fem teoreminin 2. maddesine koyun.

*Karesel ortalama.* $e = u - u_\mathcal{T}$ olsun ve $z \in H_0^1(U)$, $-\Delta z = e$'nin zayıf çözümü olsun. Bu denklemi $e$'nin kendisiyle test ederiz:
$$ \lVert e \rVert^2 = \int_U \nabla z \cdot \nabla e \, dx = \int_U \nabla (z - z_\mathcal{T}) \cdot \nabla e \, dx \le \lVert \nabla (z - z_\mathcal{T}) \rVert \, \lVert \nabla e \rVert . $$ {#eq:edq-duality}
Burada $z_\mathcal{T} \in V_\mathcal{T}$, $z$'nin yaklaşımıdır ve onu çıkarabiliriz, çünkü $\nabla e$ her $v \in V_\mathcal{T}$ için $\nabla v$'ye ortogonaldir. Sağ tarafı $e$ olan $z$'ye uygulanan birinci kısım, birinci çarpanı $C h \lVert e \rVert$ ile sınırlar. İkinci çarpan en çok $C h \lVert f \rVert$'dir. $\lVert e \rVert$ ile bölün.
:::

Bu hüner **Aubin-Nitsche dualitesi**dir (Aubin-Nitsche duality): hata yeni bir problemin sağ tarafı olur ve yeni çözümün düzenliliği bir $h$ çarpanı daha verir.

## Köşesi olan bir bölgede

$U$ L biçimli bölge, yani sağ alt çeyreği $[0, 1) \times (-1, 0]$ çıkarılmış $(-1, 1)^2$ karesi olsun. İç köşesi $0$'dadır. Kesin çözüm olarak, $\omega = \frac{3\pi}{2}$ ve $\alpha = \frac23$ ile $s$ köşe fonksiyonunu alırız: $U$'da harmoniktir ve $\partial U$ üzerinde kendi değerlerini veririz. Demek ki bütün hatalar hesaplanabilir.

*Alttan bir sınır.* $T$, ağın, bir köşesi bölgenin köşesinde olan, $h$ çaplı bir üçgeni olsun. Doğrusal bir fonksiyon $T$ üzerinde $s$'yi izleyemez. $x = hy$ ölçeklemesi gereğince, bütün $l$ doğrusal fonksiyonları üzerinden $\int_T |\nabla (s - l)|^2 \, dx$'in en küçük değeri $c h^{2\alpha}$'dır. $c > 0$ çarpanı yalnızca $\frac1h T$ üçgeninin biçimine ve konumuna bağlıdır. Demek ki yöntem bölgenin geri kalanında ne yaparsa yapsın, enerji hatası en az $h^\alpha$ mertebesindedir.

*Üstten bir sınır.* Köşeden $r \ge h$ uzaklığındaki, $h$ büyüklüğünde bir üçgen üzerinde interpolasyon hatasının gradyanı en çok $C h |D^2 s|$, yani $C h r^{\alpha - 2}$'dir. Karelerin toplamı en çok
$$ C h^2 \int_h^2 r^{2\alpha - 4} \, r \, dr \le C h^2 \, h^{2\alpha - 2} = C h^{2\alpha} . $$ {#eq:edq-mesh-sum}
Köşedeki üçgenlerin katkısı da, ölçekleme gereğince, en çok $C h^{2\alpha}$'dır. Demek ki enerji normundaki mertebe $h^{2/3}$'tür. @eq:edq-duality içinde şimdi iki çarpan da bu mertebededir, çünkü $z$'nin içinde aynı köşe fonksiyonu vardır. $e$ hatası dış kenarlar üzerinde tam olarak $0$ değildir, ama $s$ orada pürüzsüzdür ve bu yalnızca $h^2$ mertebesinde bir terim ekler. Bu, programın gösterdiği, $L^2$'deki $h^{4/3}$ mertebesini açıklar.

## Köşede daha küçük üçgenler

@eq:edq-mesh-sum içindeki integral çareyi gösterir: köşenin yakınında daha küçük üçgenlere ihtiyacımız vardır. Düzgün bir ağın köşe noktaları bölgenin köşesine doğru hareket etsin. Maksimum normunda $d$ uzaklığındaki bir köşe noktası, bir $g > 1$ sayısıyla, aynı ışın üzerinde $d^g$ uzaklığına gider. O zaman $r = d^g$ uzaklığındaki üçgenlerin büyüklüğü yaklaşık $g h d^{g-1} = g h r^{1 - 1/g}$'dir. $h$'nin yerine bu büyüklük konunca karelerin toplamı en çok
$$ C h^2 \int_0^2 r^{2 - 2/g} \, r^{2\alpha - 4} \, r \, dr , $$ {#eq:edq-graded}
olur ve bu, ancak ve ancak $\alpha > \frac1g$ ise sonludur. Demek ki L biçimli bölge için $g > \frac32$ yeterlidir ve $g = 2$ iyi bir seçimdir (@fig:edq-lshape). Üçgenlerin sayısı değişmez ve $g$ sabit tutulduğunda açılar $0$'dan uzak kalır. $g = 2$ olan ağlarımızda en küçük açı yaklaşık $15$ derecedir.

::: figure fig:edq-lshape {fig=n11-edq-lshape width=0.95}
L biçimli bölgenin, üçgen sayıları aynı olan iki ağı. (a) Kenarlar üzerinde $h = \frac18$ olan düzgün ağ. (b) $g = 2$ olan kademeli ağ. Köşede kenarların uzunluğu $\frac1{64}$'tür ve dış sınırda öncekinin neredeyse iki katıdır.
:::

::: algorithm alg:edq-lshape (Kademeli bir ağ üzerinde sonlu elemanlar)
Girdi: L biçimli bölgenin düzgün bir üçgenlemesi, bir $g \ge 1$ sayısı ve $s$ sınır değerleri. Çıktı: $\Delta u = 0$'ın sonlu eleman çözümünün köşe noktalarındaki değerleri. Köşe noktalarını `Graded` ile hareket ettirin. $s$'nin bütün köşe noktalarındaki değerleriyle başlayın ve onları içeride, @alg:ewk-fem algoritmasındaki gibi, eşlenik gradyan yöntemiyle düzeltin.
:::

```go file=examples/N11/regularity/regularity.go region=graded
// Graded moves the vertices of a mesh toward the corner 0: a vertex at the
// distance d in the maximum norm moves on its ray to the distance d^g.
func Graded(m fem.Mesh, g float64) fem.Mesh {
    p := make([][2]float64, len(m.P))
    for i, q := range m.P {
        if d := math.Max(math.Abs(q[0]), math.Abs(q[1])); d > 0 {
            s := math.Pow(d, g-1)
            p[i] = [2]float64{q[0] * s, q[1] * s}
        }
    }
    m.P = p
    return m
}
```

::: example ex:edq-rates (Dört mertebe)
Program, uzunluğu $1$ olan bir kenarda $m$ aralığı bulunan ağlar için hataları hesaplar. İntegraller bir kuadratür kuralından gelir, dolayısıyla son basamak $1$ ya da $2$ kadar yanlış olabilir. Mertebeler, iki hatanın oranlarının $2$ tabanında logaritmalarıdır.

| $m$ | düzgün, $L^2$ | mertebe | enerji | mertebe | kademeli, $L^2$ | mertebe | enerji | mertebe |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $8$ | $0.00664$ | | $0.1238$ | | $0.00292$ | | $0.0772$ | |
| $16$ | $0.00272$ | $1.29$ | $0.0790$ | $0.65$ | $0.00077$ | $1.92$ | $0.0401$ | $0.95$ |
| $32$ | $0.00110$ | $1.30$ | $0.0502$ | $0.65$ | $0.00020$ | $1.95$ | $0.0205$ | $0.97$ |
| $64$ | $0.00045$ | $1.31$ | $0.0318$ | $0.66$ | $0.00005$ | $1.97$ | $0.0104$ | $0.98$ |

Düzgün ağlarda mertebeler $\frac43$'e ve $\frac23$'e gider. Kademeli ağlarda, karedeki gibi, $2$'ye ve $1$'e gider (@fig:edq-rates). $m = 64$ için kademeli ağın $L^2$'deki hatası, aynı işle, düzgün ağınkinin dokuzda biridir. Düzgün ağlarla aynı enerji hatasını elde etmek için $m$ yaklaşık beş katı olmalıdır, çünkü $5^{2/3} \approx 3$'tür.
:::

::: figure fig:edq-rates {fig=n11-edq-rates width=0.95}
Hatalar, $h = \frac1m$'ye karşı, logaritmik ölçeklerde. (a) $L^2$'de, (b) enerji normunda. Noktalar: $u = \sin \pi x_1 \sin \pi x_2$ ile birim kare. Çemberler: düzgün ağlarla L biçimli bölge. Kareler: kademeli ağlarla L biçimli bölge. Kesikli doğruların eğimleri (a)'da $2$ ve $\frac43$, (b)'de $1$ ve $\frac23$'tür.
:::

::: pitfall pit:edq-smooth-data (Pürüzsüz veriler ve yavaş bir yöntem)
Üçgenler üzerinde daha yüksek dereceli polinomlar yardımcı olmaz. Düzgün ağlarda onların da enerji normundaki mertebesi $h^{2/3}$'tür, çünkü bir polinom da $r^{2/3}$'ü izleyemez.
:::

::: check chk:edq-fem
1. Yarıklı bir bölgede düzgün bir ağ için hangi mertebeleri beklersiniz ve hangi $g$ onları onarır?
2. @thm:edq-l2-error teoreminin ispatında dışbükeylik iki kez kullanılır. Nerede?
3. Sağ taraf yalnızca $H^{-1}(U)$'da olsun. Dualite akıl yürütmesi $\lVert u - u_\mathcal{T} \rVert$ için yine de ne verir?
:::
