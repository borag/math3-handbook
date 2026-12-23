---
title: "Bir zar hesaplamak"
source: content/N11-elliptic-equations/11-quasilinear-equations/09-eql-computing.md
source_hash: "e2ca65b6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki yineleme

$U$, üçgenlemesi verilmiş bir çokgen olsun ve $V_g$, her üçgen üzerinde doğrusal olan ve sınırdaki köşelerde verilen değerleri alan sürekli fonksiyonların kümesi olsun. $V_0$, $0$ değerleri için aynısıdır. $V_g$ üzerinde $\mathcal{A}(v)$ alanı sonlu sayıda gerçek sayının, iç köşelerdeki değerlerin, bir fonksiyonudur. $G$ kesin dışbükey olduğundan ve $V_g$'deki bir fonksiyonu gradyanı belirlediğinden alan da kesin dışbükeydir. Demek ki en çok bir $u_*$ minimumu vardır ve $u_*$ şununla nitelenir:
$$ \int_U \frac{\nabla u_* \cdot \nabla \varphi}{\sqrt{1 + |\nabla u_*|^2}} \, dx = 0 \qquad \text{şunların hepsi için: } \varphi \in V_0 . $$ {#eq:eql-discrete}

@eq:eql-frozen-problem içindeki $T$ dönüşümü bir yineleme önerir: $\frac1W$ çarpanını dondurun, doğrusal bir problem çözün ve tekrarlayın.

::: algorithm alg:eql-frozen (Dondurulmuş katsayılar)
Girdi: bir üçgenleme, sınır değerleri, bir $\tau$ toleransı. Çıktı: $u_*$'ın bir yaklaşımı.

1. $u_0 \in V_g$ ayrık harmonik fonksiyon ve $k = 0$ olsun.
2. Her üçgen üzerinde $W_k = \sqrt{1 + |\nabla u_k|^2}$ olsun.
3. Her $\varphi \in V_0$ için $\int_U \frac{1}{W_k} \nabla u_{k+1} \cdot \nabla \varphi \, dx = 0$ olan $u_{k+1} \in V_g$'yi bulun.
4. $\max |u_{k+1} - u_k| < \tau$ ise durun. Değilse $k$'yi $1$ artırın ve 2. adıma gidin.
:::

::: proposition prop:eql-frozen (Alan düşer ve yineleme yakınsar)
@alg:eql-frozen algoritmasının, 4. adım olmadan, dizisi için
$$ \mathcal{A}(u_{k+1}) + \frac12 \int_U \frac{|\nabla (u_{k+1} - u_k)|^2}{W_k} \, dx \le \mathcal{A}(u_k) . $$ {#eq:eql-area-falls}
$u_*$ minimumu vardır ve her $u_0 \in V_g$ başlangıcı için $u_k \to u_*$'dır.
:::

::: proof
$s \mapsto \sqrt{1 + s}$ fonksiyonu içbükeydir, dolayısıyla grafiği her teğetin altındadır: $W = \sqrt{1 + |p|^2}$ ile $\sqrt{1 + |q|^2} \le W + \frac{|q|^2 - |p|^2}{2W}$. $p = \nabla u_k$ ve $q = \nabla u_{k+1}$ alır ve integral alırız. $e = u_{k+1} - u_k \in V_0$ olsun. $|q|^2 - |p|^2 = 2 q \cdot (q - p) - |q - p|^2$ ve $\varphi = e$ ile 3. adımdan şunu elde ederiz:
$$ \mathcal{A}(u_{k+1}) - \mathcal{A}(u_k) \le \int_U \frac{|\nabla u_{k+1}|^2 - |\nabla u_k|^2}{2 W_k} \, dx = - \int_U \frac{|\nabla e|^2}{2 W_k} \, dx . $$

Demek ki her $k$ için $\int_U |\nabla u_k| \, dx \le \mathcal{A}(u_0)$'dır. Ağ sonludur, dolayısıyla öyle bir $M_0$ sayısı vardır ki bütün üçgenler üzerinde $|\nabla u_k| \le M_0$ olur ve dizi $V_g$'de sınırlıdır. @eq:eql-area-falls içindeki integrallerin toplamı en çok $\mathcal{A}(u_0)$'dır ve $\frac{1}{W_k} \ge (1 + M_0^2)^{-1/2}$'dir. Buradan $u_{k+1} - u_k \to 0$ çıkar. Bir alt dizi $u \in V_g$'ye yakınsasın. O zaman $u_{k+1}$, aynı alt dizi boyunca $u$'ya yakınsar. 3\. adımdaki limit, $u$'nun @eq:eql-discrete denklemini sağladığını söyler. Demek ki $u = u_*$'dır ve özel olarak minimum vardır. Her alt dizinin bu limiti olan bir alt dizisi daha vardır ve bu nedenle $u_k \to u_*$'dır.
:::

Ne kadar hızlıdır? $u_*$'ın yakınında, küçük $e$ ve $e'$ ile $u_k = u_* + e$ ve $u_{k+1} = u_* + e'$ olsun. 3\. adımdaki birinci mertebeden terimler şunlardır:
$$ \int_U \frac{\nabla e' \cdot \nabla \varphi}{W} \, dx = \int_U \frac{(\nabla u_* \cdot \nabla e)(\nabla u_* \cdot \nabla \varphi)}{W^3} \, dx , \qquad W = \sqrt{1 + |\nabla u_*|^2} . $$
Demek ki $e' = Be$'dir; burada $B$, $\int \frac1W \nabla e \cdot \nabla \varphi \, dx$ iç çarpımı için simetriktir ve negatif değildir. Normu en çok $\frac{|\nabla u_*|^2}{W^2}$'nin en büyük değeridir. $M$, $u_*$'ın en büyük eğimiyse her adım hatayı
$$ \frac{M^2}{1 + M^2} $$ {#eq:eql-frozen-rate}
çarpanıyla ya da daha iyisiyle küçültür. Yassı bir zar için bu hızlıdır. Dik bir zar için yavaştır.

::: algorithm alg:eql-newton (Alan için Newton yöntemi)
Girdi ve çıktı @alg:eql-frozen algoritmasındaki gibidir.

1. $u_0 \in V_g$ ayrık harmonik fonksiyon ve $k = 0$ olsun.
2. Her $\varphi \in V_0$ için $\int_U D^2 G(\nabla u_k) \nabla d \cdot \nabla \varphi \, dx = \int_U \frac{1}{W_k} \nabla u_k \cdot \nabla \varphi \, dx$ olan $d \in V_0$'ı bulun.
3. $s = 1$ olsun. $\mathcal{A}(u_k - s d) > \mathcal{A}(u_k)$ olduğu sürece $s$'nin yerine $\frac s2$ koyun.
4. $u_{k+1} = u_k - sd$ olsun. $\max |sd| < \tau$ ise durun. Değilse $k$'yi $1$ artırın ve 2. adıma gidin.
:::

$D^2 G$ pozitif tanımlı olduğundan doğrusal problemin matrisi de öyledir. Demek ki 2. adımın her zaman bir çözümü vardır ve $-d$, alanın düştüğü bir yöndür. $u_*$'ın yakınında $s = 1$ adımı alınır ve her adımda hatanın, sabit bir çarpan farkıyla, karesi alınır.

İki yöntem yalnızca bir yerde, matriste farklıdır. @alg:eql-frozen matrisi $\frac1W I$, @alg:eql-newton matrisi ise şudur:
$$ D^2 G(p) = \frac{1}{W^3} \begin{pmatrix} 1 + p_2^2 & -p_1 p_2 \\ -p_1 p_2 & 1 + p_1^2 \end{pmatrix} . $$
Programda ikisi de yeni fonksiyonu $u - d$ olarak yazar.

```go file=examples/N11/quasilinear/quasilinear.go region=linearize
// A Method gives the matrix of the linear problem for the slope s. The three
// numbers are the entries 11, 12 and 22.
type Method func(s [2]float64) [3]float64

// Frozen keeps the factor 1/W of the last step.
func Frozen(s [2]float64) [3]float64 {
    w := math.Sqrt(1 + s[0]*s[0] + s[1]*s[1])
    return [3]float64{1 / w, 0, 1 / w}
}

// Newton is the second derivative of the area.
func Newton(s [2]float64) [3]float64 {
    w := math.Sqrt(1 + s[0]*s[0] + s[1]*s[1])
    c := w * w * w
    return [3]float64{(1 + s[1]*s[1]) / c, -s[0] * s[1] / c, (1 + s[0]*s[0]) / c}
}

// Step replaces u by u - d, where d solves the linear problem with the matrix
// of the method at u, and the right side is the derivative of the area. If the
// area does not fall, it halves d. It returns the largest change.
func (m Mesh) Step(u []float64, method Method) float64 {
    k := newMatrix(m)
    b := m.Derivative(u)
    for n, t := range m.T {
        area, g := m.element(t)
        a := method(slope(u, t, g))
        for i := range t {
            for j := range t {
                k.e[n][i][j] = area * (a[0]*g[i][0]*g[j][0] + a[2]*g[i][1]*g[j][1] +
                    a[1]*(g[i][0]*g[j][1]+g[i][1]*g[j][0]))
            }
        }
    }
    d := k.solve(b)
    old, v := m.Area(u), make([]float64, len(u))
    for part := 1.0; ; part /= 2 {
        most := 0.0
        for i := range u {
            v[i] = u[i] - part*d[i]
            most = max(most, math.Abs(part*d[i]))
        }
        if m.Area(v) <= old*(1+1e-13) || part < 1e-6 {
            copy(u, v)
            return most
        }
    }
}
```

`Derivative` metodu @alg:eql-newton algoritmasının 2. adımının sağ tarafını döndürür. Doğrusal problem eşlenik gradyanlarla çözülür.

## Scherk yüzeyi

::: example ex:eql-rates (Tek bir zar için iki yineleme)
Birim diski, @ex:eql-scherk örneğinin sınır değerlerini ve yarıçap boyunca $32$ adımı alıyoruz. Adımlardaki en büyük değişimler şunlardır:

| Adım | Newton | Dondurulmuş |
|--:|--:|--:|
| 1 | $3.2 \cdot 10^{-2}$ | $2.2 \cdot 10^{-2}$ |
| 2 | $1.8 \cdot 10^{-3}$ | $7.0 \cdot 10^{-3}$ |
| 3 | $1.9 \cdot 10^{-5}$ | $2.7 \cdot 10^{-3}$ |
| 4 | $4.9 \cdot 10^{-9}$ | $1.2 \cdot 10^{-3}$ |
| 5 | $4.5 \cdot 10^{-16}$ | $5.5 \cdot 10^{-4}$ |

Newton yöntemi her adımda doğru basamakların sayısını ikiye katlar. Dondurulmuş katsayılı yineleme $10^{-12}$'ye varmak için $48$ adım gerektirir. Sonda çarpan $0.650$'dir. $M = \tan 1$ ile @eq:eql-frozen-rate gereğince en çok $\sin^2 1 = 0.708$'dir. İki yöntem de aynı fonksiyonda biter. Onun @eq:eql-scherk fonksiyonuna uzaklığı $1.7 \cdot 10^{-4}$'tür ve bu, ağın hatasıdır. @fig:eql-iteration aynı karşılaştırmayı daha kaba bir ağ üzerinde, değişimler yerine hatalar için gösteriyor.
:::

::: figure fig:eql-iteration {fig=n11-eql-iteration width=0.9}
Yarıçap boyunca $12$ adımı olan bir disk ağı üzerinde, Scherk'in sınır değerleri için, $k$ adımdan sonra ayrık zara uzaklık. Newton yöntemi makinenin duyarlığına dört adımdan sonra ulaşır. Dondurulmuş katsayılı yineleme bir doğruyu izler. Kesikli doğrunun eğimi, @eq:eql-frozen-rate çarpanının izin verdiği eğimdir.
:::

## Bir bilgisayar var olmayan bir zarı arıyor

::: example ex:eql-no-film (Halkalar, kritik yüksekliğin altında ve üstünde)
Şimdi $U$, iç çember üzerinde yüksekliği $h$ olan $1 < |x| < 2$ halkasıdır. Yarıçap boyunca $64$ ve merkezin çevresinde $32$ adımı olan bir ağ üzerinde Newton yöntemini kullanıyoruz. *Çekme*, hesaplanan zarın iç halkaya uyguladığı düşey kuvvetin $2\pi$'ye bölünmüşüdür. Bir zar için bu, @eq:eql-first-integral içindeki $c$ sayısıdır. *Düşüş*, iç halkadaki ve bir sonraki köşelerdeki yüksekliklerin farkıdır.

| $h$ | Adım sayısı | Düşüş | Çekme | $c$ |
|--:|--:|--:|--:|--:|
| $0.5$ | $4$ | $0.013$ | $0.636$ | $0.635$ |
| $1.0$ | $6$ | $0.045$ | $0.950$ | $0.950$ |
| $1.2$ | $7$ | $0.095$ | $0.993$ | $0.993$ |
| $1.3$ | $7$ | $0.152$ | $1.001$ | $1.000$ |
| $1.4$ | $8$ | $0.233$ | $1.004$ | yok |
| $1.6$ | $9$ | $0.422$ | $1.006$ | yok |

Kritik yükseklik $1.317$'dir. Ama program bunun üstünde başarısız olmaz. Alanın $V_g$ üzerindeki minimumu, @prop:eql-frozen gereğince, her zaman vardır. Sayıları okumak gerekir. $h = 1$ için en içteki üçgenlerde eğim, yarıçap boyunca $16$, $32$ ve $64$ adım için $2.41$, $2.68$ ve $2.85$'tir ve oturur. $h = 1.6$ için $9.1$, $15.4$ ve $27.0$'dır. Neredeyse adım sayısı gibi büyür, dolayısıyla düşüş küçülmez. Daha ince ağlarda düşüşün, yavaşça, $h - \operatorname{arcosh} 2 = 0.283$'e yaklaşmasını bekliyoruz. O zaman fonksiyon, iç halkada düşey bir sabun zarı parçası olan kritik zara benzer. Düşey bir parça $1$ kuvvetiyle çeker ve çekme sütunu bunu gösterir: $h$ ne kadar büyük olursa olsun çekme $1$'in yakınında kalır.
:::

Bu genel bir kuraldır. Sonlu sayıda boyuttaki ayrık bir problemin, denklemin çözümü olmadığı halde bir çözümü olabilir. Bunu yalnızca bir ağlar dizisi ya da bir a priori kestirim söyleyebilir. Halka için bu kestirim @prop:eql-annulus önermesidir. Düzgün dışbükey bir bölge üzerinde @thm:eql-minimal-surface, gerçek zarın eğimlerinin $K$'nin altında kaldığını söyler ve sayılar oturmak zorundadır.

::: check chk:eql-computing
1. Sınır değerleri afin bir fonksiyonunkiler olsun. İki algoritma ne yapar?
2. Bir zarın en büyük eğimi $10$'dur. Bir ondalık basamak daha için @alg:eql-frozen algoritmasının kaç adımı gerekebilir?
3. @alg:eql-frozen içindeki $\mathcal{A}(u_k)$ neden bir program için iyi bir testtir?
4. @ex:eql-no-film örneğindeki düşüş, daha ince ağlarda hangi $h$'ler için $0$'a yakınsar?
:::
