---
title: Hill denklemi
source: content/N4-ordinary-differential-equations/05-variable-coefficients/07-lvar-hill.md
source_hash: "39558bf9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sertliği periyodik olarak değişen bir osilatör için @sec:lvar-floquet kısmındaki genel teori tek bir sayıya dönüşür. Bu kısım, kararlılığı monodromi matrisinin izinin belirlediğini gösterir ve bunu Mathieu denklemi için bir parametre ağında hesaplar.

## İz belirler

$T$ periyotlu sürekli bir $Q$ fonksiyonuyla yazılan
$$ y'' + Q(t) y = 0 $$ {#eq:lvar-hill}
denklemine **Hill denklemi** (Hill's equation) denir. $(y, y')$ için bir sistem olarak matrisi $A(t) = \begin{bmatrix} 0 & 1 \\ -Q(t) & 0 \end{bmatrix}$ olur ve izi $0$'dır. $y_1$, $y_2$, $(y_1, y_1')(0) = (1, 0)$ ve $(y_2, y_2')(0) = (0, 1)$ koşullarını sağlayan çözümler olsun. O zaman
$$ M = \begin{bmatrix} y_1(T) & y_2(T) \\ y_1'(T) & y_2'(T) \end{bmatrix} , \qquad \det M = 1 $$
olur, bunu @eq:lvar-det-m verir. Çarpanlar $\rho^2 - \Delta \rho + 1 = 0$ denkleminin kökleridir, burada
$$ \Delta = \operatorname{tr} M = y_1(T) + y_2'(T) . $$ {#eq:lvar-discriminant}

::: theorem thm:lvar-hill (Hill denkleminin kararlılığı)
$\Delta$, @eq:lvar-hill için @eq:lvar-discriminant ile verilen iz olsun.

1. $|\Delta| < 2$ ise bütün çözümler $\mathbb{R}$ üzerinde sınırlıdır.
2. $|\Delta| > 2$ ise $t \to \infty$ iken $|y(t)| + |y'(t)| \to \infty$ olan bir çözüm vardır.
3. $\Delta = 2$ ise periyodu $T$ olan sıfırdan farklı bir çözüm vardır. $\Delta = -2$ ise periyodu $2T$ olan sıfırdan farklı bir çözüm vardır.
:::

::: proof
$|\Delta| < 2$ için $\rho^2 - \Delta\rho + 1$ polinomunun kökleri, $\rho \ne \bar\rho$ ve $|\rho|^2 = \rho\bar\rho = 1$ olan iki karmaşık eşlenik $\rho$, $\bar\rho$ sayısıdır. Bunlar farklıdır, bu yüzden $M$, $\mathbb{C}$ üzerinde köşegenleştirilebilir: $M = S \operatorname{diag}(\rho, \bar\rho) S^{-1}$. Böylece $M^k = S \operatorname{diag}(\rho^k, \bar\rho^k) S^{-1}$ pozitif ve negatif bütün $k$ tam sayıları için sınırlıdır. $0 \le \tau < T$ için $\mathbf{x}(kT + \tau) = \Phi(\tau) M^k \mathbf{x}(0)$ olduğundan her çözüm $\mathbb{R}$ üzerinde sınırlıdır.

$|\Delta| > 2$ için kökler gerçektir ve çarpımları $1$'dir, bu yüzden birinde $|\rho| > 1$ olur. Çözümü @prop:lvar-multiplier-stability önermesinin 3. maddesi verir.

$\Delta = \pm 2$ için polinom $(\rho \mp 1)^2$'dir, yani $\pm 1$ bir çarpandır ve periyodik çözümü @prop:lvar-floquet-solution verir.
:::

Durum 2'de öbür çarpan $1/\rho$'dur, bu yüzden $0$'a yakınsayan bir çözüm de vardır ve bunun katı olmayan her çözüm sınırsızdır. Durum 3'te $M = \pm I$ ise bütün çözümler sınırlıdır. Aksi hâlde $M$ bir Jordan bloğudur ve bazı çözümler doğrusal olarak büyür. Yani kararlılık yalnızca $\Delta = \pm 2$ olan yerlerde değişir ve orada denklemin periyodu $T$ ya da $2T$ olan bir çözümü vardır.

::: example ex:lvar-hill-constant (Sabit bir katsayı)
$\omega > 0$ olmak üzere $Q = \omega^2$ için $y_1 = \cos \omega t$, $y_2 = \frac1\omega \sin \omega t$ ve $\Delta = 2\cos \omega T$ olur. Dolayısıyla $\omega T$, $\pi$'nin katı olmadıkça $|\Delta| < 2$'dir. Orada $M = \pm I$ olur ve bütün çözümlerin periyodu $T$ ya da $2T$'dir. $Q = -\omega^2 < 0$ için $\Delta = 2 \cosh \omega T > 2$ olur ve $e^{\omega t}$ büyür.
:::

## Mathieu denklemi

Gerçek $a$ ve $q$ parametreleriyle yazılan
$$ y'' + (a - 2q \cos 2t) \, y = 0 $$ {#eq:lvar-mathieu}
denklemine **Mathieu denklemi** (Mathieu equation) denir. Periyodu $\pi$ olan bir Hill denklemidir. $q = 0$ için bu, @ex:lvar-hill-constant örneğinin $\omega = \sqrt{a}$ ve $T = \pi$ durumudur, yani $a > 0$ için $\Delta = 2\cos(\pi\sqrt{a})$ olur. Bu ifade $k = 0, 1, 2, \dots$ olmak üzere $a = k^2$ noktaları dışında $|\Delta| < 2$ verir ve $a < 0$ için $\Delta > 2$ olur.

$q \ne 0$ olduğunda $\Delta$ için bir formül yoktur, bu yüzden onu hesaplarız. `floquet` paketinin `HillTrace` fonksiyonu, @eq:lvar-hill sistemi için $\Delta$'yı @alg:lvar-monodromy ile hesaplar ve `MathieuChart` onu bir ağ üzerinde değerlendirir.

::: algorithm alg:lvar-mathieu-chart (Mathieu denkleminin kararlılık haritası)
1. girdi: $(a_i, q_j)$ noktalarından oluşan bir ağ ve adım sayısı $N$
2. her nokta için: $\Delta(a_i, q_j)$ değerini @alg:lvar-monodromy ile $T = \pi$ ve $N$ adımla hesaplayın
3. $|\Delta| < 2$ ise noktayı kararlı, değilse kararsız olarak işaretleyin
4. işaretleri döndürün
:::

```go file=examples/N4/floquet/floquet.go region=chart
chart := make([][]bool, nq)
for j := range chart {
    chart[j] = make([]bool, na)
    q := float64(j) * dq
    for i := range chart[j] {
        a := a0 + float64(i)*da
        tr := HillTrace(func(t float64) float64 { return a - 2*q*math.Cos(2*t) }, math.Pi, steps)
        chart[j][i] = math.Abs(tr) < 2
    }
}
return chart
```

@fig:lvar-mathieu-chart sonucu gösteriyor. Kararsız küme, $q = 0$ ekseninin $a = k^2$ noktalarından başlayan ve $q$ büyüdükçe genişleyen dillerden oluşur. Paketin testleri haritayı altı noktada, ayrı bir hesabın izleriyle karşılaştırarak kontrol eder.

::: figure fig:lvar-mathieu-chart {fig=n4-lvar-mathieu-chart width=0.85}
$y'' + (a - 2q\cos 2t)y = 0$ Mathieu denkleminin $-1 \le a \le 10$ ve $0 \le q \le 4$ için kararlılık haritası. $441 \times 161$ noktalı bir ızgara üzerinde $|\Delta| - 2$ ifadesinin işaretinden çizilmiştir. Boyalı bölgeler kararsızdır: $|\Delta| > 2$. Diller, doğal frekans $\sqrt{a}$'nın $0, 1, 2, 3$ olduğu $a = 0, 1, 4, 9$ noktalarından başlar. Noktalar, @fig:lvar-opening ve @fig:lvar-pumped içindeki parametreleri gösterir.
:::

## Parametrik rezonans

$a = 1$ noktasındaki dil en geniş olanıdır. Orada osilatörün doğal frekansı $1$'dir ve katsayı $2$ frekansıyla, yani doğal frekansın iki katıyla salınır. Salıncak da böyle çalışır: binen kişi kütle merkezini her tam salınımda iki kez yükseltip alçaltır ve bu, osilatörün sertliğini kendi frekansının iki katıyla değiştirir. $a = 1$ ve $q = 0.1$ için hesaplanan iz $\Delta = -2.0247$'dir, yani çarpanlar $-1.170$ ve $-0.855$'tir. Büyüyen çözümün üssü $\operatorname{Re} \mu = \frac1\pi \ln 1.170 = 0.050$'dir ve $q/2$'ye yakındır. Genliği, @fig:lvar-opening içindeki gibi $e^{0.05t}$ çarpanıyla büyür. Dış bir kuvvetle değil, bir parametrenin periyodik değişimiyle oluşan büyümeye *parametrik rezonans* denir.

Harita ters etkiyi de gösterir. $a < 0$ ve $q = 0$ için denklem $y'' = |a| y$'dir, yani kararsız bir denge. Ama küçük $|a|$ için $q > 0$ ile kararlı bir bölge vardır: $(a, q) = (-0.1, 0.5)$ noktasında $\Delta = 1.762$'dir. Baş aşağı tutulan bir sarkaç böyle bir sistemdir. Dayanak noktası $d \cos \nu t$ ile aşağı yukarı hareket etsin. Dayanak noktasının referans çerçevesinde yer çekimi $g - d\nu^2 \cos \nu t$ olur ve yukarı doğru düşeyden ölçülen $\varphi$ açısı birinci mertebeden yaklaşımla şu denklemi sağlar:
$$ \varphi'' = \frac{g - d\nu^2 \cos \nu t}{\ell} \, \varphi . $$
$s = \nu t/2$ yeni zamanıyla bu, $a = -4g/(\ell\nu^2)$ ve $q = -2d/\ell$ olan Mathieu denklemidir. $q$'nun işareti önemli değildir, çünkü $s \mapsto s + \pi/2$ kayması onu değiştirir. Böylece $a = -0.1$, $|q| = 0.5$ demek $d = \ell/4$ ve $\nu^2 = 40 g/\ell$ demektir. Dayanak noktasının yeterince hızlı titreşimi, @fig:lvar-pumped içinde görüldüğü gibi dik konumu kararlı yapar.

::: figure fig:lvar-pumped {fig=n4-lvar-pumped width=0.8}
Mathieu denkleminin $[0, 6\pi]$ üzerinde $y(0) = 1$ ve $y'(0) = 0$ olan iki çözümü. Sürekli çizgi: $a = -0.1$, $q = 0.5$, $\Delta = 1.762$; iki zaman ölçeğiyle salınan sınırlı bir çözüm. Kesikli çizgi: $a = -0.1$, $q = 0.4$, $\Delta = 2.232$ ve çarpan $1.611$; $t = 5.5\pi$ civarında $10.3$'e ulaşan bir çözüm. Dayanak noktasının daha zayıf titreşimi ters sarkacı kararlı yapmaz.
:::

::: check chk:lvar-hill
1. $y'' + 4y = 0$ için $T = \pi$ periyoduyla $\Delta$'yı bulun ve çözümleri betimleyin.
2. Bir Hill denkleminde $\Delta = 3$'tür. Çarpanları ve üslerin gerçek kısımlarını bulun.
3. Bir Hill denkleminin çarpanları neden hiçbir zaman $2$ ve $3$ olamaz?
:::
