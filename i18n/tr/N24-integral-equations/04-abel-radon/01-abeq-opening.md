---
title: "Süresi verilen bir kaydırak"
source: content/N24-integral-equations/04-abel-radon/01-abeq-opening.md
source_hash: "7cdaedc0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir boncuk, düşey bir düzlemdeki bir tel üzerinde sürtünmesiz kayıyor. $h$ yüksekliğinde durgun hâlden başlıyor ve yere ulaşmak için $T(h)$ süresine gerek duyuyor (@fig:abeq-slide). Teli biliyorsak $T$'yi hesaplayabiliriz. Niels Henrik Abel 1823'te ters soruyu sordu: her yükseklik için $T(h)$ süresini biliyoruz ve teli arıyoruz.

::: figure fig:abeq-slide {fig=n24-abeq-slide width=0.72}
Bir tel üzerinde bir boncuk. $h$ yüksekliğinde durgun hâlden başladı ve şimdi $y$ yüksekliğinde. Telin kalın parçasının uzunluğu $S(y)$'dir.
:::

$S(y)$, telin yerden $y$ yüksekliğine kadar olan uzunluğu olsun. İnerken yüksekliğin hep azaldığını varsayarız. $h$ ve $y$ yükseklikleri arasında boncuk $mg(h - y)$ potansiyel enerjisini yitirir ve bu, onun $\frac12 m v^2$ kinetik enerjisidir. Demek ki $y$ yüksekliğindeki sürati $v = \sqrt{2g(h - y)}$'dir. Telin $dS = S'(y) \, dy$ uzunluğundaki bir parçası $\frac{dS}{v}$ süresini alır. Bu sürelerin toplamı şudur:
$$ T(h) = \int_0^h \frac{S'(y)}{\sqrt{2g(h - y)}} \, dy . $$ {#eq:abeq-descent}
Burada $S'$ bilinmeyen fonksiyondur ve yalnızca integralin altında bulunur. Bu, birinci tür bir Volterra denklemidir (@sec:volt-first-kind). Boncuk 0 süratiyle başladığından çekirdeği $y = h$ köşegeninde sonsuzdur.

Tel üzerindeki bir uzunluk en az yüksekliklerin farkı kadardır, dolayısıyla $S'(y) \ge 1$'dir. $S' = 1$ için boncuk dümdüz aşağı düşer ve $T(h) = \sqrt{2h/g}$'dir. Hiçbir tel bundan hızlı değildir.

Önce kökü yok edersek verilen bir tel için integrali hesaplamak kolaydır. @eq:abeq-descent içinde $y = h \sin^2 \psi$ değişken değiştirmesi şunu verir:
$$ T(h) = \sqrt{\frac{2h}{g}} \int_0^{\pi/2} S'(h \sin^2 \psi) \, \sin \psi \, d\psi . $$ {#eq:abeq-descent-sine}

::: algorithm alg:abeq-descent (İniş süresi)
Girdi: $S'(y)$'yi döndüren bir `ds` fonksiyonu, $h$ yüksekliği, $g$ sayısı ve adımların $n$ sayısı. Çıktı: $T(h)$'nin bir yaklaşık değeri. Program @eq:abeq-descent-sine ifadesinde her adımın orta noktasını alır. Bu, `examples/N24/abel` paketinin `DescentTime` fonksiyonudur.

```go file=examples/N24/abel/abel.go region=descent
sum := 0.0
d := math.Pi / 2 / float64(n)
for i := 0; i < n; i++ {
    psi := (float64(i) + 0.5) * d
    sum += ds(h*math.Sin(psi)*math.Sin(psi)) * math.Sin(psi) * d
}
return math.Sqrt(2*h/g) * sum
```
:::

$x$ ve $y$ metre cinsinden ve $g = 9.81$ metre bölü saniye kare olmak üzere üç tel alırız. Doğrunun açısı $45^\circ$'dir, dolayısıyla $S'(y) = \sqrt2$'dir. Parabol $y = \frac{x^2}{8}$'dir ve $S'(y) = \sqrt{1 + \frac2y}$'dir. Üçüncü tel, $x = \varphi + \sin\varphi$, $y = 1 - \cos\varphi$ sikloidinin bir yayıdır. Bu eğriyi, yuvarlanan 1 yarıçaplı bir çember üzerindeki bir nokta çizer. Onun için, @sec:abeq-tautochrone kısmının gösterdiği gibi, $S'(y) = \sqrt{\frac2y}$'dir. Süreler saniye cinsindendir.

| $h$ yüksekliği | 0.25 | 0.5 | 1 | 2 |
| --- | --- | --- | --- | --- |
| doğru | 0.3193 | 0.4515 | 0.6386 | 0.9030 |
| parabol | 1.0337 | 1.0631 | 1.1186 | 1.2197 |
| sikloit | 1.0030 | 1.0030 | 1.0030 | 1.0030 |

Sikloitte süre yüksekliğe bağlı değildir. Daha yüksekten başlayan bir boncuğun yolu daha uzundur ve sürati tam gerektiği kadardır. Christiaan Huygens bunu 1673'te geometriyle buldu [@huygens1673]. Abel'in yöntemi bunu denklemden bulur ve bu özelliği taşıyan pürüzsüz tellerin yalnızca sikloitler olduğunu gösterir.

Yöntem, @eq:abeq-descent denklemini, bir çözümün bulunduğu her $T$ fonksiyonu için çözer. Çekirdeği ikinci bir kez kullanır ve iki integralin yerini değiştirir. Bölümün ikinci yarısı aynı çekirdekle başka bir yerde karşılaşır: bir fonksiyonun düzlemdeki doğrular üzerinden integrallerini bilip fonksiyonu ararken.

::: check chk:abeq-opening
1. Bir boncuk 1 yüksekliğinden dümdüz aşağı ne kadar sürede düşer? Tablonun hangi sayısı buna eşittir ve neden?
2. $T(h) = 0.4 \sqrt h$ süresi için bir tel yoktur. Neden?
3. Bir telin $y_0$ yüksekliğinin üstünde kalan parçasını, telin bu yükseklikteki noktasından geçen düşey doğruya göre yansıtın. $T(h)$ değişir mi?
:::
