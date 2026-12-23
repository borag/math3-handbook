---
title: "Pürüzlü katsayılarla hesaplama"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/09-edg-computing.md
source_hash: "85608016"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Dört tanenin buluştuğu yer

@thm:edg-holder teoreminin ispatı bir üs verir, ama yararlı bir sayı vermez. @fig:edg-opening içindeki levhada üs nedir? Orada matris, skaler bir $k$ ile $A = k(x) I$'dır ve bu, @prop:edg-sharp-exponent önermesinin kullandığından daha az özgürlüktür. En kötü noktalar, dört tanenin buluştuğu ve iki malzemenin birbirini izlediği noktalardır.

::: example ex:edg-quadrants (Dört çeyrek düzlem)
Düzlemi $0$'dan geçen iki dik doğruyla bölün. $a > b > 0$ ile, karşılıklı iki çeyrek düzlemde $k = a$, öteki ikisinde $k = b$ olsun. $\theta$'yı, $k = a$ olan çeyrek düzlemlerden birinin ortasından başlayarak ölçün. $0 < \alpha < 1$ ile, $\theta$'ya göre çift fonksiyon olan ve $\theta = \frac\pi2$ doğrusuna göre yansımada işaret değiştiren bir $u = r^\alpha s(\theta)$ çözümü ararız. Şu sağlanırsa her çeyrek düzlemde harmoniktir:
$$ s = \cos \alpha\theta \ \text{ şunlar için: } |\theta| \le \tfrac\pi4 , \qquad s = \cot \tfrac{\alpha\pi}{4} \, \sin \alpha \big( \tfrac\pi2 - \theta \big) \ \text{ şunlar için: } \tfrac\pi4 \le \theta \le \tfrac{3\pi}{4} . $$
Çarpan, $s$'yi $\theta = \frac\pi4$'te sürekli yapar. Doğrudan geçen akı, $a \sin \frac{\alpha\pi}{4} = b \cot \frac{\alpha\pi}{4} \cos \frac{\alpha\pi}{4}$ ise süreklidir, bu da şu demektir:
$$ \tan^2 \frac{\alpha\pi}{4} = \frac ba , \qquad \alpha = \frac4\pi \arctan \sqrt{\frac ba} . $$ {#eq:edg-quadrant-exponent}
@prop:edg-sharp-exponent önermesindeki gibi $u$, $0$'ın yakınında da bir zayıf çözümdür. $a / b = 4$ kontrastı $\alpha = 0.5903$, $a / b = 9$ ise $0.4097$ verir. $a = b$ için $\alpha = 1$ elde ederiz ve $u$ doğrusaldır.
:::

Bu sayılar, $\frac12$ ve $\frac13$ olan $\sqrt{b/a}$'nın üstündedir. Piccinini ve Spagnolo, $b = a_0$ ve $a = a_1$ ile @eq:edg-quadrant-exponent formülünün, düzlemdeki bütün *skaler* iletkenliklerin en kötü üssü olduğunu ispatladılar [@piccininispagnolo1972]. Demek ki bir noktadaki dört tane, bir desenin olabileceği en kötü durumdur.

## Taneler için bir çözücü

$k$'nin türevini alan bir sonlu fark şeması burada işe yaramaz. Onun yerine ısı dengesini kullanırız. Birim kareyi, kenarı $h = \frac1N$ olan $N \times N$ hücreye bölün ve her $i$ hücresinin bir $k_i$ iletkenliği ve merkezinde bilinmeyen bir $u_i$ sıcaklığı olsun. Bir hücreye dört yüzünden giren ısının toplamı $0$'dır. Bu bir *sonlu hacim* yöntemidir.

İki $i$ ve $j$ hücresi arasındaki yüzden geçen akı nedir? İki merkez arasında ısı, her malzemenin $\frac h2$ kalınlığında bir tabakasından geçer. @ex:ewk-wall gereğince iki tabaka, harmonik ortalamayla, bir tek tabaka gibi davranır. Demek ki $h$ uzunluğundaki yüzden geçen akı
$$ h \, k_{ij} \, \frac{u_j - u_i}{h} = k_{ij} (u_j - u_i) , \qquad k_{ij} = \frac{2 k_i k_j}{k_i + k_j} . $$ {#eq:edg-face}
Sıcaklığı verilmiş bir duvarda arada yalnızca yarım hücre vardır, dolayısıyla çarpan $2 k_i$'dir. Sistemin matrisi simetriktir ve @prop:emx-discrete önermesinin işaretlerini taşır. Demek ki, her desen için, ayrık sıcaklığın maksimumu duvarlardadır.

::: algorithm alg:edg-oscillation (Pürüzlü katsayılı bir çözümün üssü)
Girdi: $N^2$ hücrenin iletkenlikleri, sınırın bir parçasındaki sıcaklık, bir $x_0$ noktası ve $r, \frac r2, \dots, \frac{r}{2^m}$ yarıçapları. Çıktı: $x_0$'da ölçülen üs.
1. @eq:edg-face akılarıyla denge denklemlerini eşlenik gradyan yöntemiyle çözün.
2. Her yarıçap için, merkezleri yuvarda olan hücrelerdeki en büyük ve en küçük değerin $\omega$ farkını hesaplayın.
3. $(\log r, \log \omega)$ noktalarına bir doğru uydurun. Onun eğimi üstür.
:::

```go file=examples/N11/rough/rough.go region=solve
// Edge gives the temperature at a boundary point, or false if no heat flows
// there.
type Edge func(x, y float64) (float64, bool)

// Solve computes the temperature in the cells. The flux through the face
// between two cells is the difference of their temperatures times the harmonic
// mean of their conductivities.
func (p Plate) Solve(g Edge) []float64 {
    n, s := p.N, newSystem(p.N)
    h := 1 / float64(n)
    wall := func(k int, x, y float64) { // half a cell lies before the wall
        if t, ok := g(x, y); ok {
            s.d[k] += 2 * p.A[k]
            s.b[k] += 2 * p.A[k] * t
        }
    }
    for k := range p.A {
        i, j := k%n, k/n
        x, y := (float64(i)+0.5)*h, (float64(j)+0.5)*h
        r, t := s.near(k)
        if i < n-1 {
            s.join(k, r, &s.e[k], harmonic(p.A[k], p.A[r]))
        } else {
            wall(k, 1, y)
        }
        if j < n-1 {
            s.join(k, t, &s.u[k], harmonic(p.A[k], p.A[t]))
        } else {
            wall(k, x, 1)
        }
        if i == 0 {
            wall(k, 0, y)
        }
        if j == 0 {
            wall(k, x, 0)
        }
    }
    return s.solve()
}
```

Doğru uydurma birkaç satır daha tutar (aynı dosyada `Exponent`). Yuvar $h$'ye göre büyük olmalıdır. Birkaç hücrelik bir yuvarda ölçülen salınım, $u$'dan çok ızgara hakkında bilgi verir.

::: example ex:edg-measured (Ölçülen üs)
$N = 256$, merkezi karenin ortasında olmak üzere @ex:edg-quadrants örneğinin dört çeyrek düzlemi, sınırda $u$'nun kesin değerleri ve $m = 3$ ile $r = \frac14$ alın. Son yuvarın yarıçapı $8$ hücredir.

| Kontrast | Kesin üs | Ölçülen | $\sqrt{a_0 / a_1}$ |
| --- | --- | --- | --- |
| $1$ | $1$ | $1.013$ | $1$ |
| $4$ | $0.5903$ | $0.591$ | $0.500$ |
| $9$ | $0.4097$ | $0.396$ | $0.333$ |

@fig:edg-measured salınımları gösterir. $N = 128$ ile $8 \times 8$ rastgele taneli bir karede program, üssü tanelerin $49$ iç köşesinin hepsinde ölçtü. En küçük değerler, $4$ kontrastı için $0.70$ ve $9$ kontrastı için $0.44$'tü. Bunlar ince olmayan bir ızgaraya ve en çok yarım tanelik yuvarlara aittir. Ama $0.59$ ve $0.41$'in altında hiçbir şeye izin vermeyen teoriyle uyuşurlar.
:::

::: figure fig:edg-measured {fig=n11-edg-measured width=0.75}
Hesaplanan çözümün, dört çeyrek düzlemin merkezi çevresindeki yuvarlarda salınımı, üç kontrast için. İki eksen de logaritmiktir. Noktalar ölçülmüştür ve doğruların @eq:edg-quadrant-exponent formülündeki kesin eğimleri vardır.
:::

## Hücre problemi

Aynı denge homojenleştirilmiş katsayıyı verir. $e = e_1$ için, periyodik bir $\chi$ ile $u = x_1 + \chi$ yazın. Hücrelerin ilk ve son sütunu artık komşudur, ilk ve son satır da öyle.

::: algorithm alg:edg-cell (Homojenleştirilmiş katsayı)
Girdi: bir periyodun $N^2$ hücresinin iletkenlikleri. Çıktı: @eq:edg-homogenized matrisinin $\bar A_{11}$ elemanı.
1. $x_1$'in düşey bir yüz üzerindeki sıçraması $h$'dir. Onun akısı bilinir ve $\chi$ için denge denklemlerinin sağ tarafına gider.
2. $\chi$'yi eşlenik gradyan yöntemiyle çözün. Matrisin çekirdeği sabitlerdir ve sağ tarafın toplamı $0$'dır, dolayısıyla yöntem yakınsar.
3. $k_{ij} ( h + \chi_j - \chi_i )$ akılarını bütün düşey yüzler üzerinden toplayın ve $h$ ile çarpın.
:::

```go file=examples/N11/rough/rough.go region=cell
// Cell solves the periodic cell problem for the direction (1, 0). The result is
// the mean flux in this direction, which is the first entry of the homogenized
// matrix.
func (p Plate) Cell() float64 {
    s := newSystem(p.N)
    for k := range p.A {
        r, t := s.near(k)
        c := harmonic(p.A[k], p.A[r])
        s.join(k, r, &s.e[k], c)
        s.join(k, t, &s.u[k], harmonic(p.A[k], p.A[t]))
        s.b[k] += c // the flux of the function x through the face
        s.b[r] -= c
    }
    v, flux := s.solve(), 0.0
    for k := range p.A {
        r, _ := s.near(k)
        flux += s.e[k] * (1 + v[r] - v[k])
    }
    return flux / float64(len(p.A))
}
```

Program $x_1$'i hücrelerle ölçer, dolayısıyla onun sıçraması $1$'dir.

::: example ex:edg-cell (Hesaplanan dama tahtası)
$1$ ve $4$'ün düşey tabakalarından geçen yatay ısı akışı için program, yuvarlama farkıyla, $1.6$ verir. Dama tahtası için şunları verir:

| $N$ | $16$ | $32$ | $64$ | $128$ | kesin |
| --- | --- | --- | --- | --- | --- |
| $1$ ve $4$ | $1.9450$ | $1.9754$ | $1.9891$ | $1.9952$ | $2$ |
| $1$ ve $9$ | $2.6796$ | $2.8138$ | $2.8930$ | $2.9389$ | $3$ |

$h$'yi yarıya indirirsek hata birinci satırda $2.2$, $2.3$ ve $2.3$'e, ikincide yaklaşık $1.7$'ye bölünür. Pürüzsüz problemler $4$ çarpanını verir. Nedeni köşelerdir. Bir köşenin yakınında $\nabla \chi$'nin büyüklüğü $r^{\alpha - 1}$'dir, enerjinin hatası yaklaşık $h^{2\alpha}$'dır ve $2^{2\alpha}$, $\alpha = 0.5903$ için $2.27$, $\alpha = 0.4097$ için $1.76$'dır. Demek ki bu bölümün üssü bir hata tablosunda görünür.
:::

::: check chk:edg-computing
1. $\frac ab \to \infty$ için @eq:edg-quadrant-exponent ne verir? Onu $\sqrt{b/a}$ ile karşılaştırın.
2. Çözücü bir yüzde neden aritmetik ortalamayı değil harmonik ortalamayı kullanır? İkisini de tabakalar için test edin.
3. @ex:edg-measured içinde $1$ kontrastı $1$ değil $1.013$ verir. Fark nereden gelir?
4. $\bar A_{12}$'yi, @alg:edg-cell üzerinde küçük bir değişiklikle nasıl bulabiliriz?
:::
