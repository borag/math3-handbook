---
title: "Simplektik integratörler"
source: content/C8-classical-mechanics/08-canonical-transformations/06-cano-integrators.md
source_hash: "11c5f4c4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir Hamilton sisteminin akışı bir kanonik dönüşümler ailesidir. Bir bilgisayar yöntemi, kısa bir $h$ süresindeki akışın yerine daha basit bir dönüşüm koyar. Şimdi, adımı kanonik bir dönüşüm olan yöntemler kuruyoruz.

## İki yöntem

Ayrılabilir $H(q, p) = T(p) + U(q)$ fonksiyonlarını ele alırız. O zaman Hamilton denklemleri $q' = \nabla T(p)$ ve $p' = -\nabla U(q)$'dur. İki kısım, @ex:cano-shears örneğinin sürüklenmesi ve darbesidir ve her kısmın akışının basit bir formülü vardır.

::: definition def:cano-symplectic-euler (Simplektik Euler yöntemi)
$h > 0$ ile **simplektik Euler yöntemi**nin (symplectic Euler method) adımı, şöyle tanımlanan $(q, p) \mapsto (q_+, p_+)$'dır:
$$ p_+ = p - h\nabla U(q) , \qquad q_+ = q + h\nabla T(p_+) . $$ {#eq:cano-symplectic-euler}
:::

::: lean def:cano-symplectic-euler
:::

Euler yönteminden (@alg:euler-method) tek farkı, ikinci formülün yeni momentumu kullanmasıdır. Önce $q$'yu değiştiren, sonra darbede yeni konumu kullanan ikinci bir biçimi vardır. Bu bölümde sayılar @eq:cano-symplectic-euler içindekine aittir.

::: definition def:cano-stormer-verlet (Störmer-Verlet yöntemi)
$h > 0$ ile **Störmer-Verlet yöntemi**nin (Störmer-Verlet method) adımı şudur:
$$ p_{1/2} = p - \frac{h}{2}\nabla U(q) , \qquad q_+ = q + h\nabla T(p_{1/2}) , \qquad p_+ = p_{1/2} - \frac{h}{2}\nabla U(q_+) . $$ {#eq:cano-verlet}
:::

::: lean def:cano-stormer-verlet
:::

Yönteme leapfrog (birdirbir) yöntemi de denir. Bir tek adımlı yöntemin bir Hamilton sistemi için her adımı, adımın tanımlı olduğu açık küme üzerinde, kanonik bir dönüşümse yönteme **simplektik integratör** (symplectic integrator) denir.

::: algorithm alg:cano-symplectic-euler (Simplektik Euler yönteminin bir adımı)
1. girdi: $\nabla T$, $\nabla U$, bir $(q, p)$ durumu ve bir $h > 0$ adımı
2. $p$'nin yerine $p - h\nabla U(q)$ koyun
3. $q$'nun yerine $q + h\nabla T(p)$ koyun
4. $(q, p)$'yi döndürün
:::

```go file=examples/C8/symplectic/symplectic.go region=euler
n := len(z) / 2
w := append([]float64(nil), z...)
q, p := w[:n], w[n:]
for i, g := range gradU(q) {
    p[i] -= h * g
}
for i, v := range gradT(p) {
    q[i] += h * v
}
return w
```

::: algorithm alg:cano-stormer-verlet (Störmer-Verlet yönteminin bir adımı)
1. girdi: $\nabla T$, $\nabla U$, bir $(q, p)$ durumu ve bir $h > 0$ adımı
2. $p$'nin yerine $p - \frac{h}{2}\nabla U(q)$ koyun
3. $q$'nun yerine $q + h\nabla T(p)$ koyun
4. $p$'nin yerine $p - \frac{h}{2}\nabla U(q)$ koyun
5. $(q, p)$'yi döndürün
:::

```go file=examples/C8/symplectic/symplectic.go region=verlet
n := len(z) / 2
w := append([]float64(nil), z...)
q, p := w[:n], w[n:]
for i, g := range gradU(q) {
    p[i] -= h / 2 * g
}
for i, v := range gradT(p) {
    q[i] += h * v
}
for i, g := range gradU(q) {
    p[i] -= h / 2 * g
}
return w
```

Son algoritmada $U$'nun iki gradyanı geçer, ama ikincisi bir sonraki adımın birincisidir. Demek ki uzun bir çalıştırma her adım için bir yeni gradyan gerektirir.

::: proposition prop:cano-euler-canonical (Simplektik Euler kanoniktir)
$U$ açık bir $W \subseteq \mathbb{R}^n$ kümesi üzerinde, $T$ $\mathbb{R}^n$ üzerinde pürüzsüz olsun. Her $h$ için @eq:cano-symplectic-euler dönüşümü, $W \times \mathbb{R}^n$'den $\mathbb{R}^{2n}$'nin açık bir alt kümesi üzerine kanonik bir difeomorfizmadır.
:::

::: lean prop:cano-euler-canonical
:::

Bunu @exr:cano-euler-canonical alıştırmasında ispatlarsınız.

::: proposition prop:cano-verlet-canonical (Störmer-Verlet kanoniktir)
$U$ ve $T$ önceki gibi olmak üzere $S_h$, $q_+ \in W$ olan bütün $(q, p) \in W \times \mathbb{R}^n$'lerin açık kümesi üzerinde @eq:cano-verlet adımı olsun. O zaman $S_h$ görüntüsü üzerine kanonik bir difeomorfizmadır ve tersi $S_{-h}$'dir, yani $h$ yerine $-h$ konmuş aynı formüldür.
:::

::: lean prop:cano-verlet-canonical
:::

Bunu @exr:cano-verlet-composition alıştırmasında ispatlarsınız. $n = 1$ için açık Euler adımı $(q + hT'(p), p - hU'(q))$ ile karşılaştırın. Türevinin determinantı $1 + h^2T''(p)U''(q)$'dur. Sarkaç için bu $1 + h^2\cos q$'dur ve $1$ değildir. Kararlı durgun noktanın yakınında her adım alanları büyütür.

## Uzun süre boyunca sarkaç

::: example ex:cano-pendulum-energy (Sarkaç üzerinde dört yöntem)
$q(0) = 1$, $p(0) = 0$ başlangıcıyla $H = \frac12p^2 - \cos q$ olsun. Tablo, $\lvert H(q_k, p_k) - H(q_0, p_0) \rvert$'nin $t$ anına kadarki adımlar üzerinden en büyük değerini veriyor. RK4, @alg:foe-rk4 algoritmasının klasik Runge-Kutta yöntemidir.

| Yöntem | $h$ | $t = 10$'a kadar | $t = 10^4$'e kadar |
| --- | --- | --- | --- |
| açık Euler | $0.1$ | $0.540$ | $100$'den çok |
| açık Euler | $0.2$ | $1.32$ | $100$'den çok |
| simplektik Euler | $0.1$ | $0.0226$ | $0.0226$ |
| simplektik Euler | $0.2$ | $0.0473$ | $0.0473$ |
| Störmer-Verlet | $0.1$ | $0.00106$ | $0.00106$ |
| Störmer-Verlet | $0.2$ | $0.00424$ | $0.00425$ |
| RK4 | $0.1$ | $5.27 \cdot 10^{-7}$ | $4.58 \cdot 10^{-4}$ |
| RK4 | $0.2$ | $1.54 \cdot 10^{-5}$ | $1.44 \cdot 10^{-2}$ |
:::

@fig:cano-energy-error hataların büyümesini gösteriyor ve üç ders içeriyor.

- Açık Euler enerji kazanır. $h = 0.2$ ile hesaplanan enerji $t = 14.6$'dan sonra $1$'den büyüktür. O andan başlayarak hesaplanan sarkaç tepeyi aşar; gerçek sarkaç bunu hiçbir zaman yapmaz.
- RK4 başta en doğru yöntemdir. Ama enerji hatası $t$ ile orantılı büyür. $h = 0.2$ ile sonunda Störmer-Verlet'inkinden büyüktür.
- İki simplektik yöntem için $t = 10^4$'teki hata, ilk birkaç salınımdan sonraki hatayla aynıdır. Adım yarıya inince hata simplektik Euler için yaklaşık yarıya, Störmer-Verlet için yaklaşık dörtte bire iner.

::: figure fig:cano-energy-error {fig=c8-cano-energy-error width=1.0}
$q(0) = 1$, $p(0) = 0$ ve $h = 0.2$ ile sarkaç için, logaritmik ölçeklerde, $t$ anına kadarki en büyük enerji hatası. RK4'ün hatası, eğimi $1$ olan bir doğru boyunca büyür. İki simplektik yöntemin hataları $t = 10^4$'e kadar aynı düzeyde kalır.
:::

Hatanın $t = 10^4$'e kadar aynı düzeyde kalması bir gözlemdir. Kanonik olma özelliği bunu tek başına ispatlamaz. Neyin bilindiğini @sec:cano-link-c1 söyler. Hesaplanan enerji sabit de değildir: her salınım sırasında artar ve azalır. "Simplektik", $\omega$'nın korunduğu anlamına gelir, $H$'nin korunduğu anlamına değil.

@fig:cano-verlet-phase bütün yörüngeleri karşılaştırıyor. Störmer-Verlet'in noktaları kapalı eğrilerin yakınında kalır. Açık Euler'in noktaları dışa doğru hareket eder ve ayırıcı eğriyi geçer.

::: figure fig:cano-verlet-phase {fig=c8-cano-verlet-phase width=1.0}
$h = 0.2$ ile sarkaç. Kesikli eğri ayırıcı eğridir. (a) $p = 0$ ile $q = 0.5, 1, 1.5, 2, 2.5$'ten başlayan Störmer-Verlet, 200 adım. Noktalar kapalı eğrilere yakın kalır. (b) $q = 1$, $p = 0$'dan başlayan açık Euler, 100 adım. Noktalar dışa doğru sarmal çizer ve hesaplanan sarkaç tepeyi aşar.
:::

## Bin periyot boyunca bir gezegen

::: example ex:cano-kepler-verlet (Örnek Kepler yörüngesi)
@ex:nwtn-running-elements örneğinin yörüngesini $m = k = 1$, $\mathbf{q}(0) = (1, 0)$ ve $\mathbf{p}(0) = (0, 1.2)$ ile alıyoruz. $E = -0.28$, dış merkezliği $0.44$ ve periyodu $14.9933$'tür. $1000$ periyodu Störmer-Verlet ile hesaplıyoruz.

| Bir periyottaki adım | en büyük enerji hatası | eksenin dönmesi | $10$ periyottan sonra uzaklık | $1000$ periyottan sonra |
| --- | --- | --- | --- | --- |
| $200$ | $4.45 \cdot 10^{-4}$ | $-3.09$ | $0.443$ | $1.59$ |
| $400$ | $1.11 \cdot 10^{-4}$ | $-0.774$ | $0.111$ | $3.20$ |

Enerji hatası en büyük değerine ilk periyotta ulaşır ve ondan sonra büyümez. Açısal momentum, yuvarlama dışında, sabittir. Nedeni basittir: bir darbe $\mathbf{p}$'yi $\mathbf{q}$'nun bir katı kadar, bir sürüklenme $\mathbf{q}$'yu $\mathbf{p}$'nin bir katı kadar değiştirir. Hiçbiri $\mathbf{q} \times \mathbf{p}$'yi değiştirmez.
:::

Ama hesaplanan gezegen, gerçek gezegenin olduğu yerde değildir. Elipsin ekseni, bu örnekte saat yönünde, tablodaki açı kadar (radyan olarak) döner. Runge-Lenz vektörü korunmaz. Yörünge üzerindeki yer de yanlıştır: son iki sütun, hesaplanan nokta ile kesin nokta arasındaki Öklid uzaklığını veriyor. $1000$ periyottan sonra bu uzaklık iki adım için de yörüngenin büyüklüğündedir. Demek ki simplektik bir yöntem hareketin biçimini uzun süre korur, ama doğru konumu vermez. @fig:cano-kepler-verlet iki olguyu da gösteriyor.

::: figure fig:cano-kepler-verlet {fig=c8-cano-kepler-verlet width=1.0}
Bir periyotta $200$ adımla Störmer-Verlet'in verdiği örnek Kepler yörüngesi. (a) Kesin elips (kesikli) ve hesaplanan $1$, $250$ ve $500$ numaralı periyotlar. Eksen saat yönünde döner. (b) $1000$ periyot için, her periyottaki en büyük enerji hatası. $4.5 \cdot 10^{-4}$'ün altında kalır.
:::

::: pitfall pit:cano-variable-step (Adımı değiştirmek)
Merkezin yakınında küçük, uzakta büyük bir adım kullanmak çekicidir. $h$ duruma bağlıysa adım $z \mapsto S_{h(z)}(z)$'dir. Bu dönüşüm genel olarak kanonik değildir ve uzun sürelerdeki iyi davranış yitirilebilir. @alg:cano-stormer-verlet algoritmasında $h$ bu nedenle sabittir.
:::

::: check chk:cano-integrators
1. $H = \frac12(q^2 + p^2)$ için simplektik Euler yönteminin bir adımını matris olarak yazın ve determinantını kontrol edin.
2. Bu adımın $p^2 - hqp + q^2$ fonksiyonunu kesin olarak koruduğunu gösterin.
3. Bu fonksiyonun düzey eğrileri hangi $h > 0$ için elipstir? Daha büyük $h$ için noktalara ne olabilir?
:::
