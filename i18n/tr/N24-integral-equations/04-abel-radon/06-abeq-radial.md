---
title: "Uzaklığın fonksiyonları"
source: content/N24-integral-equations/04-abel-radon/06-abeq-radial.md
source_hash: "a958967b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Uzun bir tüpteki ışıldayan bir gaza yandan bakın. Her bakış doğrusu, rastladığı bütün noktaların ışığını toplar. Gaz eksenin yakınında daha parlaksa tek bir noktanın ışığını bu toplamlardan nasıl bulabiliriz?

Tüpün bir kesitinde, düzlemde bir $f$ fonksiyonumuz ve onun doğrular üzerinden integralleri vardır. Bir $\varphi$ açısı için $\theta = (\cos \varphi, \sin \varphi)$ ve $\theta^\perp = (-\sin \varphi, \cos \varphi)$ olsun. Noktaları $p\theta + t\theta^\perp$, $t \in \mathbb{R}$, olan doğru $\theta$'ya diktir ve 0'a uzaklığı $|p|$'dir. İntegral mutlak yakınsak olduğunda şöyle yazarız:
$$ Rf(\varphi, p) = \int_{-\infty}^\infty f(p\theta + t\theta^\perp) \, dt $$ {#eq:abeq-line-integral}
Bu, $f$'nin Radon dönüşümüdür. C6, Kısım 8.8 onu resimlerin yeniden kurulması için, aynı açıyla ve bizim $p$'mizin yerine $s$ harfiyle ele alır. Oradan hiçbir şey gerekmez. $(\varphi, p)$ ve $(\varphi + \pi, -p)$ ikilileri aynı doğruya aittir, dolayısıyla şu geçerlidir:
$$ Rf(\varphi + \pi, -p) = Rf(\varphi, p) . $$ {#eq:abeq-even}

Bu kısım tüpün durumunu, yani $f$'nin yalnızca eksene olan uzaklığa bağlı olduğu durumu ele alır (@fig:abeq-radial). O zaman $Rf$, $\varphi$'ye bağlı değildir. $p \ge 0$ uzaklığındaki doğru üzerinde $t$ noktasının 0'a uzaklığı $r = \sqrt{p^2 + t^2}$'dir. $t > 0$ için $dt = \frac{r \, dr}{\sqrt{r^2 - p^2}}$'dir ve doğrunun iki yarısı aynı değeri verir.

::: definition def:abeq-radial-transform (Radyal bir fonksiyonun doğru integrali dönüşümü) {lean="none: Mathlib has no Radon transform"}
$f$, $[0, \infty)$ üzerinde bir Borel fonksiyonu olsun. $f(|x|)$ için **radyal fonksiyonun doğru integrali dönüşümü** (line transform of a radial function) şudur:
$$ F(p) = 2 \int_p^\infty \frac{f(r) \, r}{\sqrt{r^2 - p^2}} \, dr = 2 \int_0^\infty f \big( \sqrt{p^2 + t^2} \big) \, dt , \qquad p \ge 0 , $$ {#eq:abeq-radial-transform}
Dönüşüm, integralin mutlak yakınsadığı bütün $p$'ler için tanımlıdır.
:::

::: figure fig:abeq-radial {fig=n24-abeq-radial width=0.9}
(a) Radyal bir fonksiyon ve merkezinden $p$ uzaklığında bir doğru. Daha koyu, daha büyük değer demektir. (b) Resimdeki $f(r) = (1 - r^2)^2 (1 + 4r^2)$ fonksiyonu. (c) Onun $F(p)$ doğru integrali dönüşümü. Nokta, (a) içindeki, $p = 0.45$ olan doğruya aittir.
:::

Dışarıdan sayarsak çekirdek Abel'inkidir. $r \ge b$ için $f(r) = 0$ ise şöyle alın:
$$ s = b^2 - r^2 , \quad t = b^2 - p^2 , \quad u(s) = f \big( \sqrt{b^2 - s} \big) , \quad G(t) = F \big( \sqrt{b^2 - t} \big) . $$ {#eq:abeq-outside}
O zaman $r \, dr = -\frac12 ds$ ve $r^2 - p^2 = t - s$'dir ve @eq:abeq-radial-transform, $0 \le t \le b^2$ için $G(t) = \int_0^t \frac{u(s)}{\sqrt{t - s}} \, ds$ olur.

::: theorem thm:abeq-radial-inversion (Radyal fonksiyonlar için ters çevirme) {lean="none: Mathlib has no Abel equation"}
$f \in C^1[0, \infty)$, $r \ge b$ için $f(r) = 0$ ve $F$, onun doğru integrali dönüşümü olsun.

1. $F \in C^1[0, \infty)$'dur ve $p > 0$ için şu geçerlidir:
$$ F'(p) = 2p \int_p^\infty \frac{f'(r)}{\sqrt{r^2 - p^2}} \, dr . $$ {#eq:abeq-radial-derivative}
Ayrıca $M = \max |f'|$ ile $0 < p \le b$ için $|F'(p)| \le 2 M p \operatorname{arcosh} \frac bp$ ve $F'(0) = 0$'dır.
2. Her $r \ge 0$ için şu geçerlidir:
$$ f(r) = - \frac1\pi \int_r^\infty \frac{F'(p)}{\sqrt{p^2 - r^2}} \, dp . $$ {#eq:abeq-radial-inversion}
$r = 0$ için bu şudur:
$$ f(0) = - \frac1\pi \int_0^\infty \frac{F'(p)}{p} \, dp . $$ {#eq:abeq-center}
:::

::: proof
*Madde 1.* @eq:abeq-radial-transform ifadesinin ikinci biçiminde integralin altındaki fonksiyon $t > b$ için 0'dır. $p$'ye göre türevi $f'(\sqrt{p^2 + t^2}) \, \frac{p}{\sqrt{p^2 + t^2}}$'dir ve bunun büyüklüğü en çok $M$'dir. Demek ki $F$, $[0, \infty)$ üzerinde süreklidir ve $p > 0$ için integralin altında türev alabiliriz (@thm:mct-parameter-derivative):
$$ F'(p) = 2p \int_0^\infty \frac{f' \big( \sqrt{p^2 + t^2} \big)}{\sqrt{p^2 + t^2}} \, dt . $$
Baskın yakınsaklık gereğince bu, $p > 0$ için süreklidir ve $r = \sqrt{p^2 + t^2}$ değişken değiştirmesi @eq:abeq-radial-derivative formülünü verir. Sınır, $\int_p^b \frac{dr}{\sqrt{r^2 - p^2}} = \operatorname{arcosh} \frac bp$'den çıkar. Bu sayı $p \to 0$ iken yalnızca $\log \frac{2b}{p}$ gibi büyür, dolayısıyla $F'(p) \to 0$'dır. Ortalama değer teoremi gereğince $F'(0)$ vardır ve 0'dır ve $F'$, 0'da süreklidir.

*Madde 2.* @eq:abeq-outside ifadesindeki fonksiyonları kullanırız. $0 \le t < b^2$ için zincir kuralı, $p = \sqrt{b^2 - t}$ ile, $G'(t) = - \frac{F'(p)}{2p}$ verir. Madde 1 gereğince $\int_0^{b^2} |G'(t)| \, dt = \int_0^b |F'(p)| \, dp < \infty$'dur. Ayrıca $G(0) = F(b) = 0$'dır ve $G$, $[0, b^2]$ üzerinde süreklidir. Demek ki $G$ mutlak süreklidir. $\alpha = \frac12$ ile @cor:abeq-smooth-data gereğince şu geçerlidir:
$$ u(t) = \frac1\pi \int_0^t \frac{G'(s)}{\sqrt{t - s}} \, ds \qquad \text{şunların hemen hepsi için: } t \in (0, b^2) . $$
$s = b^2 - p^2$ ve $t = b^2 - r^2$ koyun. O zaman $G'(s) \, ds = F'(p) \, dp$'dir ve $p$, $b$'den $r$'ye iner. Bu, hemen her $r \in (0, b)$ için @eq:abeq-radial-inversion formülüdür. $r \ge b$ için iki yan da 0'dır.

Sol yan $r$'ye göre süreklidir. Sağ yan için $p = \sqrt{r^2 + q^2}$ alın; o zaman $\frac{dp}{\sqrt{p^2 - r^2}} = \frac{dq}{p}$'dir. Sağ yan, $p = \sqrt{r^2 + q^2}$ ile, $-\frac1\pi \int_0^\infty \frac{F'(p)}{p} \, dq$'dir. $q < b$ için integralin altındaki fonksiyonun büyüklüğü en çok $2M \operatorname{arcosh} \frac bq$'dur ve $q \ge b$ için fonksiyon 0'dır. Bu sınır integrallenebilirdir ve $r$'ye bağlı değildir. İntegralin altındaki fonksiyon her $q > 0$ için $r \ge 0$'ın sürekli bir fonksiyonudur. Demek ki sağ yan $r \ge 0$ için süreklidir (@thm:mct-parameter-continuity) ve iki yan her $r$ için, $r = 0$ için de, eşittir.
:::

::: pitfall pit:abeq-far-lines (Merkez için bütün doğrular gerekir)
$p$ uzaklığındaki bir doğru $|x| < p$ olan noktalardan geçmez. Yine de @eq:abeq-radial-inversion gereğince $f(r)$ değeri, $p \ge r$ olan bütün $F(p)$'lere bağlıdır. Merkezden geçen doğrular $f(0)$ için yetmez, çünkü dışarıdaki her şeyin toplamını da taşırlar. Öteki doğrular ne kadar çıkarılacağını söyler.
:::

Daire için $r < 1$ ise $f = 1$ ve $r > 1$ ise $f = 0$'dır, dolayısıyla $f$, $C^1$'de değildir. Ama ispat onun için de bir sonuç verir. $f$, $\int_0^b |f(r)| \, r \, dr < \infty$ olan ve $r \ge b$ için $f(r) = 0$ olan bir Borel fonksiyonu olsun. $F$, her $a > 0$ için $[a, b]$ üzerinde mutlak sürekli ve $F(b) = 0$ olsun. O zaman @eq:abeq-radial-inversion hemen her $r > 0$ için geçerlidir. Gerçekten $u$, $L^1$'dedir ve Abel denklemini çözer ve $G$, $G(0) = 0$ ile her $[0, b^2 - a^2]$ aralığında mutlak süreklidir. Demek ki orada @cor:abeq-smooth-data uygulanabilir.

::: example ex:abeq-radial-table (Dört fonksiyon)
*Daire.* $p < 1$ uzaklığındaki doğrunun dairenin içindeki kirişinin uzunluğu $F(p) = 2\sqrt{1 - p^2}$'dir. Ters çevirmeyi kontrol etmek için $w = p^2$ alın:
$$ - \frac1\pi \int_r^1 \frac{F'(p) \, dp}{\sqrt{p^2 - r^2}} = \frac1\pi \int_r^1 \frac{2p \, dp}{\sqrt{(1 - p^2)(p^2 - r^2)}} = \frac1\pi \int_{r^2}^1 \frac{dw}{\sqrt{(1 - w)(w - r^2)}} = 1 . $$

*Kuvvetler.* $m \ge 0$ bir tam sayı olmak üzere $r \le 1$ için $f(r) = (1 - r^2)^m$ ve dışarıda 0 olsun. $c = \sqrt{1 - p^2}$ ile şunu elde ederiz:
$$ F(p) = \int_{-c}^c (c^2 - t^2)^m \, dt = B \big( \tfrac12, m + 1 \big) \, (1 - p^2)^{m + \frac12} . $$ {#eq:abeq-radial-powers}
$m = 1, 2, 3$ için çarpan $\frac43, \frac{16}{15}, \frac{32}{35}$'tir. Demek ki $1 - r^2$ fonksiyonu için $F(p) = \frac43 (1 - p^2)^{3/2}$'dir.

*Gauss fonksiyonu.* $f(r) = e^{-\pi r^2}$ için $F(p) = e^{-\pi p^2} \int e^{-\pi t^2} \, dt = e^{-\pi p^2}$'dir. Fonksiyon kendi doğru integrali dönüşümüdür. Kompakt desteği yoktur, ama @exr:abeq-decay gereğince @eq:abeq-radial-inversion onun için geçerlidir.

*Bir gaz sütunu.* @fig:abeq-radial içindeki fonksiyon $f = (1 - r^2)^2 (1 + 4r^2) = 5(1 - r^2)^2 - 4(1 - r^2)^3$'tür. En büyük değeri yaklaşık $1.157$'dir ve merkezde değil, $r = \frac{1}{\sqrt6}$'dadır. @eq:abeq-radial-powers gereğince $F(p) = \frac{16}{3} (1 - p^2)^{5/2} - \frac{128}{35} (1 - p^2)^{7/2}$'dir.

| $p$ | 0 | 0.25 | 0.5 | 0.75 |
| --- | --- | --- | --- | --- |
| daire | 2 | 1.9365 | 1.7321 | 1.3229 |
| $1 - r^2$ | 1.3333 | 1.2103 | 0.8660 | 0.3858 |
| $e^{-\pi r^2}$ | 1 | 0.8217 | 0.4559 | 0.1708 |
| gaz sütunu | 1.6762 | 1.6209 | 1.2619 | 0.4727 |

Son fonksiyonun merkezindeki çukur, 0'dan 1'e kadar azalan $F$'de görülemez.
:::

## Bir program ve hatalı veri

$h = \frac bn$ ile $i = 0, \dots, n - 1$ için $p_i = ih$ uzaklıklarında $F$'yi bildiğimizi varsayın. $f$'yi her $jh \le r < (j + 1)h$ halkasında sabit alırız. $p_i$ uzaklığındaki doğru $j < i$ olan halkalara rastlamaz. Demek ki en dıştaki halka son doğrudan, sonraki halka ondan önceki doğrudan çıkar ve merkeze kadar böyle sürer. Yöntemi kullananlar buna soğan soymak der [@cormack1979].

::: algorithm alg:abeq-rings (Dışarıdan merkeze doğru radyal bir fonksiyon)
Girdi: $i = 0, \dots, n - 1$ için $\frac{ib}{n}$ uzaklıklarındaki doğru integralleri olan `F[i]` ve dışında $f$'nin 0 olduğu $b$ yarıçapı. Program bu yarıçapı `R` ile gösterir. Çıktı: $\frac{jb}{n}$ ile $\frac{(j + 1)b}{n}$ arasındaki halkadaki değer olan `f[j]`. $i$ doğrusunun $jh$ yarıçaplı daire içindeki kirişinin uzunluğu $2h\sqrt{j^2 - i^2}$'dir. Bu, `examples/N24/abel` paketinin `Rings` fonksiyonudur.

```go file=examples/N24/abel/abel.go region=rings
n := len(F)
h := R / float64(n)
chord := func(i, j int) float64 { // the part of the line i inside the radius jh
    return 2 * h * math.Sqrt(float64(j*j-i*i))
}
f := make([]float64, n)
for i := n - 1; i >= 0; i-- { // from the outer ring to the center
    rest := F[i]
    for j := i + 1; j < n; j++ {
        rest -= f[j] * (chord(i, j+1) - chord(i, j))
    }
    f[i] = rest / chord(i, i+1)
}
return f
```
:::

::: example ex:abeq-plasma (Yandan bir gaz sütunu)
Fizikçiler bir plazma sütununun ışığını bu yolla bulur [@bockasten1961]. @ex:abeq-radial-table içindeki sütunu alır ve $F$'yi $n$ uzaklıkta hesaplarız. İkinci bir çalıştırmada her değere bir hata ekleriz. Hatalar $-0.01 \, F(0)$ ile $0.01 \, F(0)$ arasında sözde rastgele sayılardır. $z = 1$ başlangıcıyla $z \leftarrow 48271 z \bmod (2^{31} - 1)$ kuralından gelirler ve $z$ sayısı $\big( \frac{2z}{2^{31} - 1} - 1 \big) \cdot 0.01 \, F(0)$ hatasını verir. Tablo, $f$'nin $n$ değerindeki hatanın kareler ortalamasının karekökünü gösterir; her değer, $f$'nin kendi halkasının ortasındaki değeriyle karşılaştırılır.

| $n$ | 10 | 20 | 40 | 80 | 160 | 320 |
| --- | --- | --- | --- | --- | --- | --- |
| kesin veri | 0.0242 | 0.0092 | 0.0034 | 0.0012 | 0.0004 | 0.0002 |
| hatalı veri | 0.0355 | 0.0430 | 0.0619 | 0.0909 | 0.1346 | 0.1994 |

Kesin veriyle daha çok doğru daha iyidir. Hatalarla daha çok doğru daha kötüdür: dört katı doğru yaklaşık iki katı hata verir. Bu, @sec:abeq-loss kısmının $n^{1/2}$ çarpanıdır. @fig:abeq-noise, en büyük hatanın $0.43$ olduğu $n = 80$ durumunu gösterir. Tablodaki en iyi doğru sayısı en küçük olanıdır. Program, $i$ doğrusunun kendi halkasındaki $2h\sqrt{2i + 1}$ kirişine böler ve bu kiriş, yarıçapı büyük olan halkalarda daha uzundur. Merkezin yakınında en kısadır, dolayısıyla en büyük hatalar oradadır. @sec:hske-tikhonov genel olarak en iyi uzlaşmayı arar.
:::

::: figure fig:abeq-noise {fig=n24-abeq-noise width=0.9}
80 doğrudan gaz sütunu. Eğri $f$'dir, noktalar @alg:abeq-rings algoritmasının değerleridir. (a) Kesin veri. (b) Hatası $F(0)$'ın en çok yüzde 1'i olan veri.
:::

::: check chk:abeq-radial
1. $r \le 1$ için $f(r) = r^2$ ve dışarıda 0 olsun. $F(p)$'yi, integral almadan, örneklerin tablosundan hesaplayın.
2. $a > 0$ ile $f_a(r) = f(\frac ra)$ olsun. $f_a$'nın doğru integrali dönüşümü nedir?
3. $f(r)$'yi yalnızca $r \ge \frac12$ için istiyorsanız $F(p)$'yi hangi $p$'ler için bilmelisiniz?
:::
