---
title: "Faz uzayının hacmi sabittir"
source: content/C8-classical-mechanics/07-hamiltonian-mechanics/05-hmec-liouville.md
source_hash: "948586c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sarkacın durumlarından oluşan küçük bir disk alın ve her birini $t$ süresi boyunca hareket ettirin. Disk uzun, eğri bir şerit olur. @fig:hmec-liouville onu dört anda gösteriyor. Şeridin alanı diskin alanıdır.

::: figure fig:hmec-liouville {fig=c8-hmec-liouville width=0.95}
$H = \frac12p^2 - \cos q$ sarkacının durumlarından oluşan bir disk; anlar $0$, $1.5$, $3$ ve $5$. Merkezi $(0, 1.4)$, yarıçapı $0.5$'tir. İnce eğriler $H$'nin düzeyleridir, kesikli olan ayırıcı eğridir. Enerjisi daha çok olan durumların bir tur için daha çok zamana gereksinimi vardır ve bunlar geride kalır, bu yüzden bölge uzar. Alanı bütün anlarda $\pi/4$'tür.
:::

## Liouville hacmi

::: definition def:hmec-liouville-volume (Liouville hacmi) {lean="none: math3-lean has this definition for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$P$, boyutu $2n$ olan bir faz uzayı olsun. $\omega^n = \omega \wedge \dots \wedge \omega$ formu hiçbir noktada sıfır olmaz, dolayısıyla $P$'ye bir yönlendirme verir. Kompakt bir $D \subseteq P$ bölgesinin **Liouville hacmi** (Liouville volume), bu yönlendirmeyle ve integrali tanımlı olan her $D$ için, şudur:
$$ \operatorname{vol}(D) = \frac{1}{n!}\int_D \omega^n , $$ {#eq:hmec-volume}
$T^*Q$'nun bir doğal haritasında bu, $\int_D dq^1 \cdots dq^n\,dp_1 \cdots dp_n$ hacmidir.
:::

Son iddia @eq:dfm-canonical eşitliğidir: $\omega^n$, $\pm n!\,dq^1 \wedge \dots \wedge dq^n \wedge dp_1 \wedge \dots \wedge dp_n$'dir ve işaret yalnızca yönlendirmeyi belirler. Hacim doğal haritaya bağlı değildir. $q$'nun bir değişimi $p$'leri ters çarpanla uzatır. $n = 1$ için hacim alandır ve birimleri bir etkinin birimleridir: kütle çarpı uzunluğun karesi bölü zaman.

## Liouville teoremi

$H$, $t$'ye bağlıysa bir hareket başladığı ana bağlıdır. $s$ anında $z$'de olan hareketin $t$ anındaki durumu için $\Phi_{t,s}(z)$ yazarız. $H$, $t$'ye bağlı değilse $\Phi_{t,s} = \Phi_{t-s}$ akıştır. Hareketler $P$'den sonlu sürede çıkabilir, dolayısıyla $\Phi_{t,s}$ açık bir $P_{t,s} \subseteq P$ kümesi üzerinde tanımlıdır. Açık $P_{s,t}$ kümesi üzerine bir difeomorfizmadır ve $s$ ile $t$ arasındaki $r$ için $P_{t,s}$ üzerinde $\Phi_{t,s} = \Phi_{t,r} \circ \Phi_{r,s}$'dir ($\mathbb{R} \times P$ üzerindeki $\partial_t + X_H$ alanı için @thm:vff-fundamental-flows).

::: theorem thm:hmec-liouville (Liouville teoremi) {lean="none: math3-lean proves this for a phase space that is an open set of a vector space, not yet for every symplectic manifold"}
$H$, boyutu $2n$ olan bir $P$ faz uzayı üzerinde, $t$'ye bağlı olabilen pürüzsüz bir fonksiyon olsun. O zaman

1. $P_{t,s}$ üzerinde $\Phi_{t,s}^*\,\omega = \omega$'dır;
2. hacmi olan her kompakt $D \subseteq P_{t,s}$ bölgesi için $\operatorname{vol}(\Phi_{t,s}(D)) = \operatorname{vol}(D)$'dir.
:::

::: proof
1. $\mathbb{R} \times P$ üzerinde $Y = \partial_t + X_H$ alanını ve $\Omega = \omega + dH \wedge dt$ $2$-formunu alın. Burada $\omega$, $P$'den geri çekilmiştir ve $dH$, $(\partial H/\partial t)\,dt$ terimini içerir. $Y$'nin $t - s$ süresindeki akışı $(s, z)$'yi $(t, \Phi_{t,s}(z))$'ye taşır. $X_H$'nin tanımı gereğince $i_Y\omega = dH - (\partial H/\partial t)\,dt$'dir. Ayrıca, $dH(X_H) = \omega(X_H, X_H) = 0$ olduğundan, $dH(Y) = \partial H/\partial t$'dir. Demek ki
    $$ i_Y\Omega = dH - \frac{\partial H}{\partial t}\,dt + \frac{\partial H}{\partial t}\,dt - dH = 0 . $$
    $d\Omega = d\omega + ddH \wedge dt = 0$ olduğundan Cartan formülü (@thm:dfm-cartan) $\mathcal{L}_Y\Omega = d(i_Y\Omega) + i_Yd\Omega = 0$ verir. @thm:tlie-invariance gereğince $Y$'nin akışı $\Omega$'yı korur. $\{s\} \times P$ ve $\{t\} \times P$ dilimlerine teğet vektörler üzerinde $dt$ formu $0$'dır ve $\Omega$, $\omega$'dır. Bu, $\Phi_{t,s}^*\,\omega = \omega$ verir.
2. Geri çekme formların çarpımlarına saygı gösterir, dolayısıyla $\Phi_{t,s}^*\,\omega^n = \omega^n$'dir. Özel olarak $\Phi_{t,s}$ yönlendirmeyi korur. @thm:stk-integral-well-defined gereğince $\int_{\Phi_{t,s}(D)}\omega^n = \int_D\Phi_{t,s}^*\,\omega^n = \int_D\omega^n$'dir.
:::

$H$, $t$'yi içermiyorsa 1. madde @thm:dfm-hamiltonian-flow teoremidir. Matrislerle şöyle okunur. @eq:hmec-omega gereğince $\omega(a, b) = a \cdot Jb$'dir. Demek ki doğal haritalarda $X = D\Phi_{t,s}(z)$ türevi şunu sağlar:
$$ X^{\mathsf T}JX = J . $$ {#eq:hmec-symplectic-matrix}
@exr:hmec-liouville bunu $\mathbb{R}^{2n}$'de, varyasyon denkleminden yeniden ispatlar.

$\mathbb{R}^{2n}$'de 2. maddenin daha kısa bir ispatı vardır. Alanın [[divergence|diverjansı]] şudur:
$$ \sum_{i=1}^n \Bigl( \frac{\partial}{\partial q^i}\frac{\partial H}{\partial p_i} - \frac{\partial}{\partial p_i}\frac{\partial H}{\partial q^i} \Bigr) = 0 . $$ {#eq:hmec-divergence}
Demek ki @prop:dep-volume, içinde $t$ olmayan bir $H$ için iddiayı verir. Bu ispat daha azını gösterir. $n > 1$ için 1. madde 2. maddeden daha güçlüdür: $(q^1, q^2, p_1, p_2) \mapsto (2q^1, \frac12q^2, p_1, p_2)$ doğrusal dönüşümünün determinantı $1$'dir, ama $\omega$'yı $2\,dq^1 \wedge dp_1 + \frac12\,dq^2 \wedge dp_2$'ye taşır.

Teorem, bu bölümün başındaki soruyu cevaplar. Doğru üzerinde $L = \frac12W(q)v^2$ için hareketler $v' = -\frac12(W'/W)v^2$'yi sağlar. $q$ ve $v$ düzleminde diverjans $-(W'/W)v$'dir, dolayısıyla $W' \ne 0$ ve $v \ne 0$ olan yerde alanlar değişebilir. $q$ ve $p = Wv$ düzleminde hiçbir zaman değişmezler.

## Sürtünme hacmi küçültür

::: proposition prop:hmec-damped (Sönümlü sistemler)
$U$, $\mathbb{R}^n$'nin açık bir kümesi üzerinde pürüzsüz bir fonksiyon, $m > 0$ ve $c$ sabitler olsun ve
$$ \frac{dq^i}{dt} = \frac{p_i}{m} , \qquad \frac{dp_i}{dt} = -\frac{\partial U}{\partial q^i} - cp_i . $$ {#eq:hmec-damped}
$\Phi_t$ akışı kompakt ve Jordan ölçülebilir bir $D$ kümesi üzerinde tanımlıysa $(q, p)$ değişkenlerindeki hacim $\operatorname{vol}(\Phi_t(D)) = e^{-nct}\operatorname{vol}(D)$'yi sağlar.
:::

::: proof
İlk terimler, $\lvert p\rvert^2/(2m) + U$'nun, diverjansı $0$ olan Hamilton denklemleridir. $-cp_i$ terimleri her $i$ için $-c$ ekler. Demek ki diverjans $-nc$ sabitidir ve @prop:dep-volume önermesinin 2. maddesi iddiayı verir.
:::

::: lean prop:hmec-damped
:::

Burada $p = mq'$'dür ve sürtünme kuvveti $-cmq'$'dür. $-bq'$ olarak yazılırsa $c = b/m$'dir. $p$ yerine $v = p/m$ ile bütün hacimler aynı $m^{-n}$ çarpanıyla değişir, dolayısıyla oran $e^{-nct}$ olarak kalır. @fig:hmec-damped bir bölgeyi dört anda gösteriyor.

::: figure fig:hmec-damped {fig=c8-hmec-damped width=0.95}
@fig:hmec-liouville içindeki disk, $q' = p$ ve $p' = -\sin q - 0.2p$ sönümlü denklemleri altında, aynı anlarda. Alan $e^{-0.2t}\pi/4$'tür. $t = 5$'te $e^{-1}\pi/4 = 0.288932$, yani başlangıçtakinin yaklaşık $\%37$'sidir.
:::

@fig:hmec-damped içindeki resimde durumlar sarmal çizerek durgun duruma doğru gider ve alan $0$'a yakınsar. Hiçbir Hamilton sistemi bunu yapamaz. Ama @ex:hmec-time aynı hareketler için bir Hamilton fonksiyonu verir. Bir çelişki yoktur. Oradaki kanonik momentum $e^{ct}mq'$'dür ve $(q, e^{ct}mq')$ değişkenlerinde alan sabittir. $(q, mq')$ değişkenlerinde ise, önermenin söylediği gibi, bunun $e^{-ct}$ katıdır.

## Alanı hesaplamak

$\Phi_t(D)$'nin sınırı, $D$'nin sınırının görüntüsüdür. Demek ki kapalı bir eğriyi taşımak yeter.

::: algorithm alg:hmec-phase-area (Taşınan bir bölgenin alanı)
1. girdi: kapalı bir $\gamma \colon [0, 1] \to \mathbb{R}^2$ eğrisi, $\Phi_t$ için bir yordam, bir $N \ge 3$ tam sayısı ve bir $\delta > 0$ uzaklığı
2. $i = 0, \dots, N$ için $z_i = \Phi_t(\gamma(i/N))$ noktalarını hesaplayın, örneğin @alg:foe-rk4 ile
3. iki komşu arasındaki uzaklık $\delta$'dan büyük olduğu sürece, $\gamma$'nın, parametrelerinin tam ortasındaki noktasının görüntüsünü hesaplayın ve onu aralarına koyun
4. kapalı çokgendeki bütün komşular üzerinden $\frac12\sum(q_ip_{i+1} - q_{i+1}p_i)$'yi döndürün
:::

4\. adım @prop:shoelace önermesindeki ayakkabı bağı formülüdür. 3\. adım sona erer, çünkü $\Phi_t \circ \gamma$ düzgün süreklidir. Sonuç bir çokgenin alanıdır, dolayısıyla noktalar kesin olsa bile bir hatası vardır. Kod, hiç nokta eklememek için $d = 0$ koyar.

```go file=examples/C8/phaseflow/phaseflow.go region=area
var z []Point
var add func(s0, s1 float64, a, b Point)
add = func(s0, s1 float64, a, b Point) {
    if d > 0 && math.Hypot(a[0]-b[0], a[1]-b[1]) > d {
        s := (s0 + s1) / 2
        m := flow(c(s))
        add(s0, s, a, m)
        add(s, s1, m, b)
        return
    }
    z = append(z, a)
}
first := flow(c(0))
a := first
for i := 1; i <= n; i++ {
    b := first
    if i < n {
        b = flow(c(float64(i) / float64(n)))
    }
    add(float64(i-1)/float64(n), float64(i)/float64(n), a, b)
    a = b
}
return z, Shoelace(z)
```

::: example ex:hmec-disk (Sarkacın durumlarından oluşan bir disk)
@fig:hmec-liouville içindeki diskin alanı $\pi/4 = 0.785398$'dir. Sınırının $2000$ noktasını yaklaşık $0.01$'lik Runge-Kutta adımlarıyla taşıyalım. Tablo çokgenin alanını ve uzunluğunu veriyor.

| $t$ | alan | sınırın uzunluğu |
|---|---|---|
| $0$ | $0.785397$ | $3.14$ |
| $1.5$ | $0.785397$ | $3.38$ |
| $3$ | $0.785396$ | $5.42$ |
| $5$ | $0.785394$ | $6.82$ |

Alan $10^{-5}$ duyarlıkla doğrudur ve sınırın uzunluğu iki katını aşmıştır. $40$ noktayla ve inceltme yapmadan $t = 5$'teki alan $0.7744$'tür. $\delta = 0.02$ ile algoritma, $500$ noktası oluncaya kadar nokta ekler ve $0.7853$ bulur. Alanın eşit olması, bölgenin biçimini koruduğu anlamına gelmez.
:::

::: check chk:hmec-liouville
1. Düzlemde $H = \frac12p^2$'nin akışını bulun. Bu akış $[0, 1] \times [0, 1]$ karesine ne yapar?
2. $mq'' + bq' + kq = 0$ osilatörü için $m = 2$ ve $b = 0.6$'dır. $q$ ve $p = mq'$ düzlemindeki alan $10$ süresinde hangi çarpanla değişir?
3. Düzlemin bir doğrusal dönüşümü her alanı ve alanın yönünü koruyor. $dq \wedge dp$'yi korur mu?
:::
