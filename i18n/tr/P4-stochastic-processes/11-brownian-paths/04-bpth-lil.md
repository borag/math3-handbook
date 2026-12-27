---
title: "Yinelenmiş logaritma yasası"
source: content/P4-stochastic-processes/11-brownian-paths/04-bpth-lil.md
source_hash: "9e2be3f6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi başlangıç noktasını sabitleyin ve zamanı büyütün. Şunu koyun:
$$ \psi(t) = \sqrt{2 t \log \log t} , \qquad t > e . $$ {#eq:bpth-psi}
Sabit tutulan tek bir $t$ anı için $B_t$'nin $\psi(t)$'yi aşma olasılığı küçüktür, ama yolun çok şansı vardır. P3, bağımsız ve aynı dağılımlı değişkenlerin toplamları için cevabı ispatsız ifade eder (@prop:slaw-lil). Biz onu Brown hareketi için ispatlıyoruz. Önce bir zaman aralığı üzerinden maksimuma ihtiyacımız vardır.

::: lemma lem:bpth-maximal (Yol için Lévy eşitsizliği) {lean="none: the proof needs the reflection principle or Doob's inequality in continuous time, which are not in Lean yet"}
$T > 0$ ve $\lambda > 0$ için
$$ \mathbb{P}\Big( \sup_{0 \le s \le T} B_s \ge \lambda \Big) \le 2 \, \mathbb{P}(B_T \ge \lambda) . $$
:::

::: proof
$0 < \mu < \lambda$ olsun. $1 \le k \le 2^j$ olmak üzere $B(kT 2^{-j})$ ızgara değerleri, bağımsız simetrik değişkenlerin toplamlarıdır. @prop:slaw-levy-inequality gereğince bunların maksimumu en çok $2 \, \mathbb{P}(B_T \ge \mu)$ olasılıkla en az $\mu$'dür. Yolun sürekliliği gereğince, $j$ ızgarası üzerinden maksimumun $\mu$'den büyük olması olayları, $j \to \infty$ iken $\{\sup_{s \le T} B_s > \mu\}$ olayına artar. Dolayısıyla
$$ \mathbb{P}\Big( \sup_{s \le T} B_s \ge \lambda \Big) \le \mathbb{P}\Big( \sup_{s \le T} B_s > \mu \Big) \le 2 \, \mathbb{P}(B_T \ge \mu) , $$
ve sağ taraf $\mu \uparrow \lambda$ iken $2 \, \mathbb{P}(B_T \ge \lambda)$'ya yakınsar.
:::

::: theorem thm:bpth-lil (Brown hareketi için yinelenmiş logaritma yasası) {lean="none: the law of the iterated logarithm for Brownian motion has a long proof that is not in Lean yet"}
Hemen hemen kesin olarak
$$ \limsup_{t \to \infty} \frac{B_t}{\sqrt{2 t \log \log t}} = 1 \qquad \text{ve} \qquad \liminf_{t \to \infty} \frac{B_t}{\sqrt{2 t \log \log t}} = -1 . $$
:::

::: proof
*Üst sınır.* $\varepsilon > 0$ olsun ve $(1 + \varepsilon)^2 > q$ olan bir $q > 1$ seçin. @lem:bpth-maximal ve @lem:bpth-tails gereğince bütün büyük $n$'ler için
$$ \mathbb{P}\Big( \sup_{s \le q^n} B_s \ge (1 + \varepsilon) \psi(q^{n-1}) \Big) \le 2 \, \mathbb{P}\Big( Z \ge (1 + \varepsilon) \sqrt{\tfrac{2}{q} \log \log q^{n-1}} \Big) \le \big((n - 1) \log q\big)^{-(1 + \varepsilon)^2 / q} . $$
Üs $-1$'den küçüktür, dolayısıyla bu sayıların toplamı sonludur. Birinci Borel-Cantelli lemması gereğince hemen hemen kesin olarak, bütün büyük $n$'ler ve bütün $t \in [q^{n-1}, q^n]$ için $B_t \le (1 + \varepsilon) \psi(q^{n-1}) \le (1 + \varepsilon) \psi(t)$'dir, çünkü $\psi$ artar. Dolayısıyla üst limit hemen hemen kesin olarak en çok $1 + \varepsilon$'dur. $k = 1, 2, \ldots$ için $\varepsilon = \frac1k$ alın.

*Alt sınır.* $q \ge 2$ bir doğal sayı olsun ve $D_n = B_{q^n} - B_{q^{n-1}}$ olsun. Bu artımlar bağımsızdır ve $\theta = \sqrt{1 - 1/q}$ ile $D_n \sim N(0, \theta^2 q^n)$'dir. $x_n = \sqrt{2 \log(n \log q)}$ koyun. Bütün büyük $n$'ler için @lem:bpth-tails şunu verir:
$$ \mathbb{P}\big( D_n \ge \theta \, \psi(q^n) \big) = \mathbb{P}(Z \ge x_n) \ge \frac{\varphi(x_n)}{2 x_n} = \frac{1}{2 \sqrt{2\pi} \, x_n \, n \log q} . $$
$1 / (n \sqrt{\log n})$'nin toplamı sonsuzdur, dolayısıyla ikinci Borel-Cantelli lemması (@thm:borel-cantelli-second) gereğince hemen hemen kesin olarak, sonsuz sayıda $n$ için $D_n \ge \theta \psi(q^n)$'dir. $-B$ Brown hareketi için üst sınır, hemen hemen kesin olarak, bütün büyük $n$'ler için $B_{q^{n-1}} \ge -2 \psi(q^{n-1}) \ge -2 \psi(q^n) / \sqrt q$ verir. Dolayısıyla sonsuz sayıda $n$ için
$$ B_{q^n} = D_n + B_{q^{n-1}} \ge \Big( \sqrt{1 - \tfrac1q} - \tfrac{2}{\sqrt q} \Big) \psi(q^n) . $$
Hemen hemen kesin olarak bu, her $q \ge 2$ doğal sayısı için geçerlidir ve $q \to \infty$ iken parantez $1$'e yakınsar. Dolayısıyla üst limit en az $1$'dir. Alt limit üzerine ifade, $-B$ için üst limit üzerine olan ifadedir.
:::

$q^n$ anları birbirinden uzaktır. Bu, $D_n$ artımlarını neredeyse $B_{q^n}$ değerleri kadar büyük yapar, dolayısıyla değerler bağımsız denemeler gibi davranır. $q^n$ anına kadar $n$ deneme olmuştur ve $\log n$ yaklaşık $\log \log q^n$'dir. Çifte logaritma buradan gelir.

::: corollary cor:bpth-local-lil (0 anındaki yasa) {lean="none: the proof rests on the law of the iterated logarithm for Brownian motion, which is not in Lean yet"}
$s \ge 0$ olsun. Hemen hemen kesin olarak
$$ \limsup_{h \downarrow 0} \frac{B_{s+h} - B_s}{\sqrt{2 h \log \log(1/h)}} = 1 \qquad \text{ve} \qquad \liminf_{h \downarrow 0} \frac{B_{s+h} - B_s}{\sqrt{2 h \log \log(1/h)}} = -1 . $$
:::

::: proof
@thm:brown-invariance teoreminin kaydırması gereğince $s = 0$ alabiliriz. Zaman terslemesi gereğince $X_0 = 0$, $X_t = t B_{1/t}$ bir Brown hareketidir. $t = 1/h$ ile $X_{1/h} = B_h / h$'dir ve
$$ \frac{X_{1/h}}{\psi(1/h)} = \frac{B_h}{h \sqrt{(2/h) \log \log(1/h)}} = \frac{B_h}{\sqrt{2 h \log \log(1/h)}} . $$
$h \downarrow 0$ iken $X$ için @thm:bpth-lil iki limiti de verir.
:::

@fig:bpth-inversion içindeki resim $B \mapsto X$ dönüşümünü tek bir yol için gösterir.

::: figure fig:bpth-inversion {fig=p4-bpth-inversion width=1.0 panels=2}
Simüle edilmiş tek bir yolun zaman terslemesi, numpy tohumu $6$ ile. (a) $[0, 4]$ üzerinde $B$ yolu. (b) $[0, 4]$ üzerinde, aynı değerlerden elde edilen $X_t = t B_{1/t}$ yolu. $B$'nin $[1, 4]$ üzerindeki parçası, $X$'in $[\frac14, 1]$ üzerindeki aynı renkteki parçasını verir ve bunun tersi de doğrudur. $1$ anındaki değerler uyuşur.
:::

Sonuçtaki sıfır olasılıklı olay $s$'ye bağlıdır. $h$ süresi boyunca bir artımın üç büyüklüğü artık bellidir. Sabit tutulan bir $s$ anında ve sabit tutulan bir $h$ için $\sqrt h$'dir. Sabit tutulan bir $s$'de, $h \downarrow 0$ boyunca en büyüğü $\sqrt{2 \log \log(1/h)}$ çarpanıyla daha büyüktür. En kötü $s$ için çarpan $\sqrt{2 \log(1/h)}$'dir. $h = 2^{-20}$ için iki çarpan $2.29$ ve $5.27$'dir.

## Hiçbir simülasyonun göstermediği bir limit {#sec:bpth-lil-slow}

Çifte logaritma o kadar yavaş büyür ki sıradan bir simülasyon onun küçücük bir aralığını kapsar. $t = 10^6$'da sınır $\psi(t) = 2.29 \sqrt t$'dir ve $B_t$ onu $0.011$ olasılıkla aşar. $t = 10^{100}$'de $\psi(t) = 3.30 \sqrt t$'dir. Daha ileri gitmek için @alg:bpth-lil, $B_t / \sqrt t$'yi $t = e^{kd}$ anlarında simüle eder. Adımların Gauss dağılımı kesindir.

::: algorithm alg:bpth-lil (Logaritmik bir saatte yasanın oranı) {lean="none: this library has only one identity, not the law of the path and the program"}
```go file=examples/P4/bmpaths/bmpaths.go region=lil
// LogPath returns B(t)/sqrt(t) at the times t = e^(kd) for k = 0, ..., n.
// From t to t' the value is multiplied by sqrt(t/t'), and the increment
// B(t') - B(t) adds a normal variable with the variance 1 - t/t'.
func LogPath(rng *rand.Rand, n int, d float64) []float64 {
    keep, sd := math.Exp(-d/2), math.Sqrt(-math.Expm1(-d))
    x := make([]float64, n+1)
    x[0] = rng.NormFloat64()
    for k := 1; k <= n; k++ {
        x[k] = keep*x[k-1] + sd*rng.NormFloat64()
    }
    return x
}

// Peaks returns, for each j = 1, 2, ..., the largest B(t)/sqrt(2 t log log t)
// over the times of the path with 2^j <= log t < 2^(j+1).
func Peaks(x []float64, d float64) []float64 {
    var out []float64
    end := float64(len(x)-1) * d
    for lo := 2.0; 2*lo <= end; lo *= 2 {
        top := math.Inf(-1)
        for k := int(math.Ceil(lo / d)); float64(k)*d < 2*lo; k++ {
            top = max(top, x[k]/math.Sqrt(2*math.Log(float64(k)*d)))
        }
        out = append(out, top)
    }
    return out
}
```
:::

$d = \frac1{16}$ ve $2^{21}$ adımla saat $\log t = 2^{17}$'ye ulaşır. $2^j \le \log t < 2^{j+1}$ blokları üzerinden en büyük $B_t / \psi(t)$ oranları, Go tohumu $1$ ile, $j = 4, 8, 12$ ve $16$ için şunlardır:
$$ 0.833 , \quad 0.964 , \quad 0.855 , \quad 0.981 . $$
Aynı yolun $j = 7$ bloğu $1.183$ verir. Başka tohumlar da bazı bloklarda $1$'in üstünde değerler verir ve @fig:bpth-lil içindeki resim bunlardan birini gösterir. Son blok $t = e^{131072}$'de biter; orada $\log \log t$ yalnızca $11.8$'dir. Bu sayılar doğru büyüklüktedir. $1$ limiti için kanıt değildirler ve teoremin onlara ihtiyacı yoktur.

::: figure fig:bpth-lil {fig=p4-bpth-lil width=1.0 panels=2}
Simüle edilmiş iki yol ve kesikli çizilmiş $\pm \psi(t)$ eğrileri. (a) Uzunluğu $1$ olan $2^{20}$ adımlı bir yol, numpy tohumu $5$ ile. (b) $\log t = 8$'den $2^{17}$'ye kadar logaritmik bir saatte $B_t / \psi(t)$ oranı, numpy tohumu $4$ ile. Yol bazı bloklarda $1$ düzeyini geçer, başkalarında onun altında kalır ve resim üst limiti gösteremez.
:::

Bölüm 13, bağımsız ve aynı dağılımlı değişkenlerin bir toplamını bir Brown hareketine gömer ve P3'ün söz verdiği gibi @thm:bpth-lil teoremini toplamlara taşır.

::: check chk:bpth-lil
1. $\psi(10^6)$'yı hesaplayın ve $B_{10^6}$'nın standart sapmasıyla karşılaştırın.
2. Alt sınırın ispatı üst sınırı nerede kullanır?
3. $\limsup_{t \to \infty} B_t / \sqrt{t \log t}$ ve $\limsup_{t \to \infty} B_t / \sqrt t$ üst limitlerinin hemen hemen kesin olarak aldığı değerleri bulun.
:::
