---
title: Akış
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/06-exu-flow.md
source_hash: "193d4130"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2, hızı verilmiş bir vektör alanına eşit olan eğriye akış çizgisi adını verdi (@def:flow-line). Zamana bağlı olmayan bir alan için bu bölümün teoremleri, her noktanın tek bir maksimal akış çizgisi üzerinde olduğunu söyler. Her noktayı akış çizgisi boyunca aynı süre kadar hareket ettirmek, uzayı kendi içine gönderen bir dönüşüm verir. Bu kısım bu dönüşümleri inceler.

## Otonom sistemler

$W \subseteq \mathbb{R}^n$ açık olsun ve $\mathbf{f} \colon W \to \mathbb{R}^n$ yerel Lipschitz olsun. Bölüm 1'deki gibi, şu sistem otonomdur, yani sağ tarafı $t$'ye bağlı değildir:
$$ \mathbf{x}' = \mathbf{f}(\mathbf{x}) $$ {#eq:exu-autonomous}
Bu sistem $U = \mathbb{R} \times W$ üzerinde bir sistemdir ve sağ taraf orada yerel Lipschitz'tir. Tek bir denklemde olduğu gibi, zamanda kaydırma çözümleri çözümlere gönderir: $\mathbf{x}$, $J$ üzerinde @eq:exu-autonomous denklemini çözüyorsa, $t \mapsto \mathbf{x}(t + s)$ bunu $J - s$ üzerinde çözer. Bir maksimal çözümün kaydırılmışı maksimaldir. Dolayısıyla $\mathbf{x}(t_0) = \boldsymbol{\xi}$ koşulunu sağlayan maksimal çözüm, $\mathbf{x}(0) = \boldsymbol{\xi}$ koşulunu sağlayanın $t_0$ kadar kaydırılmışıdır ve $0$ anında başlamak yeterlidir.

::: definition def:exu-flow (Akış)
$\boldsymbol{\xi} \in W$ için $J(\boldsymbol{\xi})$, @eq:exu-autonomous denkleminin $\mathbf{x}(0) = \boldsymbol{\xi}$ koşulunu sağlayan çözümünün maksimal aralığı olsun ve $\varphi_t(\boldsymbol{\xi})$, bu çözümün $t \in J(\boldsymbol{\xi})$ anındaki değeri olsun. $\boldsymbol{\xi} \in W$ ve $t \in J(\boldsymbol{\xi})$ olan ikililerin kümesi $\Omega$ üzerinde tanımlı $(t, \boldsymbol{\xi}) \mapsto \varphi_t(\boldsymbol{\xi})$ dönüşümüne @eq:exu-autonomous denklemine ait **akış** (flow) denir. $\varphi_t$ dönüşümüne zaman-$t$ dönüşümü denir.
:::

::: lean def:exu-flow
:::

Yani $t \mapsto \varphi_t(\boldsymbol{\xi})$, $\boldsymbol{\xi}$ noktasından geçen maksimal çözümdür ve $\boldsymbol{\xi} \mapsto \varphi_t(\boldsymbol{\xi})$ bütün noktaları $t$ süresi kadar hareket ettirir. Zaman-$t$ dönüşümü, $t \in J(\boldsymbol{\xi})$ olan $\boldsymbol{\xi}$ noktalarında tanımlıdır. Bütün çözümler her zaman için varsa $\Omega = \mathbb{R} \times W$ olur ve her $\varphi_t$, $W$'nin tamamında tanımlıdır.

::: example ex:exu-flow-quadratic ($x' = x^2$ denkleminin akışı)
$W = \mathbb{R}$ üzerinde $x' = x^2$ için @ex:exu-quadratic-maximal şunu verir:
$$ \varphi_t(\xi) = \frac{\xi}{1 - t\xi} , \qquad J(\xi) = \begin{cases} (-\infty, 1/\xi) & \xi > 0 , \\ \mathbb{R} & \xi = 0 , \\ (1/\xi, \infty) & \xi < 0 . \end{cases} $$
$t > 0$ için zaman-$t$ dönüşümü $(-\infty, 1/t)$ üzerinde tanımlıdır ve bu aralığı $(-1/t, \infty)$ üzerine gönderir. Doğrudan hesap, iki tarafın da tanımlı olduğu her yerde $\varphi_s(\varphi_t(\xi)) = \xi/(1 - (s + t)\xi) = \varphi_{s + t}(\xi)$ olduğunu verir.
:::

## Grup özelliği

::: theorem thm:exu-flow (Akış özelliği)
$\mathbf{f} \colon W \to \mathbb{R}^n$ yerel Lipschitz olsun ve akışı $\varphi$ olsun. O zaman:

1. Her $\boldsymbol{\xi} \in W$ için $\varphi_0(\boldsymbol{\xi}) = \boldsymbol{\xi}$ olur.
2. $\boldsymbol{\xi} \in W$ ve $s \in J(\boldsymbol{\xi})$ olsun. O zaman $J(\varphi_s(\boldsymbol{\xi})) = J(\boldsymbol{\xi}) - s$ olur ve şu eşitlik geçerlidir:
$$ \varphi_t(\varphi_s(\boldsymbol{\xi})) = \varphi_{t + s}(\boldsymbol{\xi}) \qquad \text{şu değerlerin her biri için: } t \in J(\boldsymbol{\xi}) - s . $$ {#eq:exu-group}
3. Her $\boldsymbol{\xi} \in W$ için $J(\boldsymbol{\xi}) = \mathbb{R}$ ise her $\varphi_t$, $W$'den $W$'ye birebir ve örten bir dönüşümdür ve tersi $\varphi_{-t}$'dir.
:::

::: proof
Madde 1 başlangıç koşuludur. Madde 2 için $\boldsymbol{\eta} = \varphi_s(\boldsymbol{\xi})$ olsun. $\mathbf{y}(t) = \varphi_{t + s}(\boldsymbol{\xi})$ dönüşümü, $\boldsymbol{\xi}$ noktasından geçen maksimal çözümün kaydırılmışıdır, dolayısıyla $J(\boldsymbol{\xi}) - s$ üzerinde bir maksimal çözümdür. $t = 0$ anındaki değeri $\boldsymbol{\eta}$'dır. @thm:exu-maximal gereğince $\mathbf{x}(0) = \boldsymbol{\eta}$ koşulunu sağlayan yalnızca bir maksimal çözüm vardır, o hâlde $\mathbf{y}$ odur. Bu yüzden aralığı $J(\boldsymbol{\xi}) - s$, $J(\boldsymbol{\eta})$ olur ve $\varphi_t(\boldsymbol{\eta}) = \mathbf{y}(t) = \varphi_{t + s}(\boldsymbol{\xi})$ elde edilir.

Madde 3 için, madde 2'de $t = -s$ almak her $s$ ve $\boldsymbol{\xi}$ için $\varphi_{-s}(\varphi_s(\boldsymbol{\xi})) = \varphi_0(\boldsymbol{\xi}) = \boldsymbol{\xi}$ verir. $s$ yerine $-s$ alınırsa $\varphi_s(\varphi_{-s}(\boldsymbol{\xi})) = \boldsymbol{\xi}$ de bulunur. Yani $\varphi_s$ ve $\varphi_{-s}$, $W$ üzerinde birbirinin tersi olan dönüşümlerdir.
:::

Bütün çözümler her zaman için varsa $\varphi_t$ dönüşümleri bileşke işlemine göre bir grup oluşturur ve $t \mapsto \varphi_t$, zamanların toplamını dönüşümlerin bileşkesine çevirir. Bölüm 2'deki $\mathbf{x}' = A\mathbf{x}$ doğrusal sistemi için akış $\varphi_t(\boldsymbol{\xi}) = e^{tA}\boldsymbol{\xi}$'dir ve @eq:exu-group, @eq:lsys-group içindeki $e^{(t + s)A} = e^{tA}e^{sA}$ kuralıdır.

Ters çevrilmiş alanın akışı, zamanda geriye doğru akıştır. $\mathbf{x}$, $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denklemini çözüyorsa $\mathbf{y}(t) = \mathbf{x}(-t)$, $\mathbf{y}' = -\mathbf{f}(\mathbf{y})$ denklemini çözer. Yani $-\mathbf{f}$ alanının akışı $\psi$, yansıtılmış aralıklar üzerinde $\psi_t = \varphi_{-t}$'dir. $-\mathbf{f}$ alanı için $t \to \omega_+$ hakkındaki bir ifade, $\mathbf{f}$ için $t \to \omega_-$ hakkında bir ifadedir ve çoğu zaman ikisinden yalnızca birini ispatlarız.

Bölüm 4, $\Omega$ kümesinin açık olduğunu ve $\varphi$'nin bu küme üzerinde sürekli, $\mathbf{f}$ $C^1$ sınıfındansa kendisinin de $C^1$ sınıfından olduğunu ispatlar. Global Lipschitz sabiti $L$ olan bir alan için süreklilik @thm:cmap-dependence teoreminden çıkar: $\boldsymbol{\xi}$ ve $\boldsymbol{\eta}$ noktalarından başlayan iki çözüm $\lVert \varphi_t(\boldsymbol{\xi}) - \varphi_t(\boldsymbol{\eta}) \rVert \le e^{L|t|} \lVert \boldsymbol{\xi} - \boldsymbol{\eta} \rVert$ eşitsizliğini sağlar. @fig:exu-flow-map içindeki resim sarkacın bir zaman-$t$ dönüşümünü gösterir: başlangıç durumlarından oluşan bir diski hareket ettirir ve biçimini bozar, ama alanını korur.

::: figure fig:exu-flow-map {fig=n4-exu-flow-map width=0.85}
$x_1' = x_2$, $x_2' = -\sin x_1$ sarkaç akışı, $(0, 1.5)$ merkezli $0.3$ yarıçaplı diski (gri) $1$, $2$ ve $3$ anlarındaki görüntülerine (mavi, turuncu, yeşil) taşır. İnce eğriler merkezin ve kenarın iki noktasının yörüngeleridir. $(\pm\pi, 0)$ noktalarından geçen ayırıcı eğriye yakın noktalar diğerlerinden daha yavaş hareket eder, bu yüzden disk yörüngeler boyunca uzar. Bölüm 4'ün Liouville formülüyle ispatladığı gibi, dört bölgenin alanı aynıdır.
:::

Resim, sonraki bölümlerin faz portreleri için kullandığı aşağıdaki algoritmayla hesaplandı. Zaman-$t$ dönüşümünü, klasik Runge-Kutta yöntemiyle (@alg:foe-rk4) bir başlangıç noktaları ızgarasına ya da bir eğrinin noktalarına uygular.

::: algorithm alg:exu-flow-grid (Bir ızgara üzerinde zaman-$t$ dönüşümü)
1. girdi: düzlemsel bir $\mathbf{f}$ alanı, bir $t$ zamanı, bir $n$ adım sayısı, bir $R$ yarıçapı ve $\mathbf{p}_{ij} = (x_0 + i\,\Delta x, \, y_0 + j\,\Delta y)$ ızgara noktaları
2. $h = t/n$ olsun
3. her $\mathbf{p}_{ij}$ ızgara noktası için
4. | $\mathbf{q} = \mathbf{p}_{ij}$ olsun
5. | $n$ kez tekrarlayın: $\mathbf{q}$ yerine $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ için @alg:foe-rk4 algoritmasının $h$ uzunluklu bir adımını koyun ve $\lVert \mathbf{q} \rVert > R$ ise “kaçtı” diyerek durun
6. | $\mathbf{q}$ noktasını $\varphi_t(\mathbf{p}_{ij})$ değerinin yaklaşığı olarak kaydedin
7. kaydedilen noktaları döndürün
:::

Negatif bir $t$, negatif bir adım ve geriye doğru akış verir. 5. adımdaki test önemlidir, çünkü $\varphi_t(\mathbf{p})$ var olmayabilir: @cor:exu-blowup-strip gereğince $\omega_+ < t$ olan bir çözümün normu sınırsız büyür ve $R$ yarıçapı bunu yakalar. Test bir patlamayı ispatlayamaz ve yalnızca büyük olan bir çözüm de “kaçtı” diye bildirilir.

```go file=examples/N4/flow/flow.go region=map
h := t / float64(n)
q = append([]float64(nil), p...)
for k := 0; k < n; k++ {
    q = rk.RK4(f, float64(k)*h, q, h)
    if norm(q) > r || math.IsNaN(norm(q)) {
        return q, false
    }
}
return q, true
```

Programın testleri, zaman-$t$ dönüşümü $t$ açısı kadar dönme olan $x' = -y$, $y' = x$ dönmesini kontrol eder. Ayrıca sarkaç için @eq:exu-group grup özelliğini ve $x' = x^2$ denkleminin bir yörüngesinin patlama anından önce kaçışını kontrol eder.

## Yörüngeler

::: definition def:exu-orbit (Yörünge)
$\boldsymbol{\xi} \in W$ noktasının maksimal çözümünün noktalarından oluşan $\{ \varphi_t(\boldsymbol{\xi}) : t \in J(\boldsymbol{\xi}) \}$ kümesine $\boldsymbol{\xi}$ noktasından geçen **yörünge** (orbit) denir. $t \ge 0$ ve $t \le 0$ olan kısımlara ileri ve geri yörünge denir.
:::

::: lean def:exu-orbit
:::

Yörünge zamanı unutur: çözümün grafiği değil, görüntüsüdür. Grafik $\mathbb{R} \times W$ içinde, yörünge $W$ içindedir. Düzlemde Bölüm 2'nin faz portreleri, zamanın yönü için bir okla birlikte yörüngeleri gösterir. $\mathbf{f}(\boldsymbol{\xi}) = \mathbf{0}$ olan bir $\boldsymbol{\xi}$ denge noktasının sabit bir çözümü vardır ve yörüngesi yalnızca $\boldsymbol{\xi}$ noktasından oluşur.

::: proposition prop:exu-orbits-disjoint (Yörüngeler kesişmez)
@eq:exu-autonomous denkleminin iki yörüngesi ya eşittir ya da ayrıktır. Özellikle, denge noktası olmayan bir yörünge sonlu zamanda bir denge noktasına asla ulaşmaz.
:::

::: proof
$\boldsymbol{\xi}$ ve $\boldsymbol{\eta}$ noktalarının yörüngeleri bir noktayı paylaşsın: $\varphi_s(\boldsymbol{\xi}) = \varphi_r(\boldsymbol{\eta})$. @thm:exu-flow gereğince $\boldsymbol{\zeta} = \varphi_s(\boldsymbol{\xi})$ noktasının yörüngesi $\{ \varphi_{t + s}(\boldsymbol{\xi}) : t \in J(\boldsymbol{\xi}) - s \}$ kümesidir ve bu, $\boldsymbol{\xi}$ noktasının yörüngesidir. Aynı şekilde $\boldsymbol{\eta}$ noktasının da yörüngesidir. $\boldsymbol{\xi}$ noktasının yörüngesi bir $\mathbf{p}$ denge noktasını içeriyorsa bu yörünge $\mathbf{p}$ noktasının yörüngesidir, yani $\{\mathbf{p}\}$ kümesidir. Dolayısıyla $\boldsymbol{\xi} = \mathbf{p}$ olur.
:::

Bir portredeki yörüngelerin hiç kesişmemesinin nedeni bu önermedir. Bir çözüm, kararlı bir düğümün çözümleri gibi $t \to \infty$ iken bir denge noktasına yakınsayabilir ama ona ulaşamaz. Otonom olmayan bir sistem için iki çözümün $\mathbb{R}^n$ içindeki görüntüleri kesişebilir, çünkü iki çözüm bir noktadan farklı zamanlarda ve farklı hız vektörleriyle geçebilir. Yalnızca $\mathbb{R} \times \mathbb{R}^n$ içindeki grafikleri ayrık kalır.

## Değişmez kümeler

::: definition def:exu-invariant (Değişmez küme)
Bir $S \subseteq W$ kümesinin her noktasının yörüngesi $S$ içinde kalıyorsa, yani her $\boldsymbol{\xi} \in S$ ve $t \in J(\boldsymbol{\xi})$ için $\varphi_t(\boldsymbol{\xi}) \in S$ ise $S$'ye @eq:exu-autonomous için bir **değişmez küme** (invariant set) denir. Bu $t \ge 0$ için geçerliyse küme pozitif değişmezdir.
:::

::: lean def:exu-invariant
:::

Her yörünge değişmezdir, yörüngelerin her birleşimi de öyle. Bir denge noktası değişmezdir, çözümleri $t \to \infty$ iken ona yakınsayan noktaların kümesi de öyle. Yörüngeler eşit ya da ayrık olduğundan, bir değişmez kümenin tümleyeni de değişmezdir. Bölüm 2'deki doğrusal eyer için iki özdoğru değişmezdir ve aralarındaki dört açık bölge de değişmezdir. Bölüm 9 ve 11'deki iki nüfuslu modeller için $x > 0$, $y > 0$ açık kadranı değişmezdir ve bu, nüfusların pozitif kaldığını söyler. Pozitif değişmezlik daha zayıftır. Kenarının her noktasında alanın içeri doğru yöneldiği kapalı bir disk pozitif değişmezdir (@exr:exu-sublevel): çözümler içeri girebilir ama dışarı çıkamaz.

::: check chk:exu-flow
1. $\mathbb{R}$ üzerinde $x' = 1 + x^2$ denkleminin akışını bulun ve @eq:exu-group eşitliğini kontrol edin.
2. $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ denkleminin iki çözümü aynı noktadan geçer: birincisi $0$ anında, ikincisi $5$ anında. İki çözüm birbiriyle nasıl ilişkilidir?
3. $\mathbb{R}$ üzerinde $x' = x(1 - x)$ için yörüngeleri sıralayın ve hangi aralıkların değişmez olduğunu söyleyin.
:::
