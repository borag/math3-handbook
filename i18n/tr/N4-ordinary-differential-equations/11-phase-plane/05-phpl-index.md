---
title: Kapalı bir eğrinin indisi
source: content/N4-ordinary-differential-equations/11-phase-plane/05-phpl-index.md
source_hash: "5febabd7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kapalı bir eğrinin çevresinde bir kez yürüyün ve alanın okunu izleyin. Başlangıca döndüğünüzde ok daha önceki yönü gösterir, yani tam sayıda tam dönüş yapmıştır. Poincaré bu sayıya eğrinin indisi dedi. Eğri, bir denge noktasından geçmediği sürece hareket ederken bu sayı değişmez. Bu yüzden indis, bir eğrinin içindeki denge noktalarını sezer ve @sec:phpl-equilibrium-index, kapalı bir yörüngenin içindeki denge noktalarını sezdiğini gösterir.

Bu kısımda ve sonraki kısımda, işe yaradığında $\mathbb{R}^2$ ile $\mathbb{C}$ özdeşleştirilir ve birim çember için $S^1$ yazılır. Kapalı eğri, $\gamma(0) = \gamma(1)$ olan sürekli bir $\gamma \colon [0, 1] \to \mathbb{R}^2$ dönüşümüdür.

## Sürekli bir açı

$S^1$ üzerindeki bir noktanın açısı yalnızca $2\pi$'nin katları farkıyla belirlidir. Bir yol boyunca bu seçim sürekli yapılabilir ve o zaman başlangıç değeri seçildikten sonra tektir. Parçalı pürüzsüz eğriler için N2'deki @thm:winding-integer ispatı bu açıyı açı alanının eğrisel integrali olarak kurar. Biz bunu sürekli eğriler için istiyoruz ve ispat daha kısadır.

::: lemma lem:phpl-lift (Sürekli bir açı)
$u \colon [0, 1] \to S^1$ sürekli olsun ve $\theta_0$, $u(0) = (\cos\theta_0, \sin\theta_0)$ olan bir sayı olsun. Her $s$ için $u(s) = (\cos\theta(s), \sin\theta(s))$ ve $\theta(0) = \theta_0$ olan tek bir sürekli $\theta \colon [0, 1] \to \mathbb{R}$ vardır.
:::

::: proof
$S^1$ üzerinde $w \ne -v$ olan iki nokta $v, w$ için $\angle(v, w) \in (-\pi, \pi)$, $v$'den $w$'ye açı olsun. Bu açı, $v_1 w_2 - v_2 w_1$ vektörel çarpımının ve $v \cdot w$ iç çarpımının $\operatorname{atan2}$ değeridir ve $w \ne -v$ olduğu yerlerde süreklidir. $u$ düzgün süreklidir, bu yüzden $|s - s'| \le 1/n$ iken $|u(s) - u(s')| < 2$ olan bir $n$ vardır. O zaman böyle $s$, $s'$ için $u(s') \ne -u(s)$ olur. $s_k = k/n$ olsun. $k = 0, 1, \dots, n - 1$ için adım adım, $s_k \le s \le s_{k+1}$ aralığında $\theta(s) = \theta(s_k) + \angle(u(s_k), u(s))$ tanımlayın. Bu $\theta$ süreklidir ve $u(s_k)$'yi $\angle(u(s_k), u(s))$ kadar döndürmek $u(s)$'yi verdiği için $u(s)$'nin bir açısıdır.

$\theta$ ve $\tilde\theta$ böyle iki fonksiyon ise $(\theta - \tilde\theta)/(2\pi)$ tam sayı değerli ve sürekli olduğundan sabittir ve $s = 0$'da $0$'dır.
:::

::: definition def:phpl-index-curve (Bir eğrinin indisi)
$\gamma$, $W$ içinde, $\mathbf{f}$ alanının sıfırının olmadığı kapalı bir eğri olsun. $\theta$, $u = \mathbf{f} \circ \gamma / \lVert \mathbf{f} \circ \gamma \rVert$ fonksiyonunun sürekli bir açısı olsun. $\gamma$ eğrisi için $\mathbf{f}$'ye göre **eğrinin indisi** (index of a curve) şu sayıdır:
$$ I_{\mathbf{f}}(\gamma) = \frac{\theta(1) - \theta(0)}{2\pi} . $$ {#eq:phpl-index}
:::

::: lean def:phpl-index-curve
:::

$u(1) = u(0)$ olduğundan indis bir tam sayıdır. @lem:phpl-lift içindeki teklik gereğince $\theta_0$'ı $2\pi k$ kadar değiştirmek tüm $\theta$'ya $2\pi k$ ekler, yani indis buna bağlı değildir. Aynı tanım, $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ içindeki herhangi bir kapalı $\alpha$ eğrisinin orijin etrafındaki dolanım sayısını $u = \alpha / \lVert \alpha \rVert$ ile verir. Böylece $I_{\mathbf{f}}(\gamma)$, $\mathbf{f} \circ \gamma$ eğrisinin $\mathbf{0}$ etrafındaki dolanım sayısıdır. Bu eğri parçalı pürüzsüz olduğunda, @thm:winding-integer ispatına göre @def:winding-number içindeki [[winding-number]] $w(\mathbf{f} \circ \gamma, \mathbf{0})$ olur. @fig:phpl-index-curve, $\mathbf{f}(z) = z^2$ alanı ve birim çember için iki resmi de gösterir: $\gamma$ bir kez dönerken $\mathbf{f} \circ \gamma$ iki kez döner ve indis $2$'dir.

::: figure fig:phpl-index-curve {fig=n4-phpl-index-curve panels=2 width=1.0}
(a) $\mathbf{f}(x, y) = (x^2 - y^2, \, 2xy)$ alanı, yani $z \mapsto z^2$, birim çemberin $16$ noktasında; noktalar $(1, 0)$'dan saat yönünün tersine numaralanmıştır. (b) Aynı oklar orijinden çizilmiş, aynı numaralarla. Noktalar çemberin çevresinde bir kez dönerken uçlar orijinin çevresinde iki kez döner, bu yüzden çemberin indisi $2$'dir.
:::

$\gamma$ parçalı $C^1$ ve $\mathbf{f}$, $C^1$ sınıfından olduğunda, N2'deki @eq:li-winding integrali $\mathbf{f} \circ \gamma$ eğrisi için bir formül verir. $F = f \circ \gamma$ ve $G = g \circ \gamma$ yazın. O zaman şu eşitlik geçerlidir:
$$ I_{\mathbf{f}}(\gamma) = \frac{1}{2\pi} \int_0^1 \frac{F G' - G F'}{F^2 + G^2} \, ds = \frac{1}{2\pi} \oint_\gamma \frac{f \, dg - g \, df}{f^2 + g^2} . $$ {#eq:phpl-index-integral}
Son biçimde $df$ ve $dg$, $f$ ve $g$'nin $W$ üzerindeki diferansiyelleridir ve integral, N2'deki $\gamma$ boyunca eğrisel integraldir.

## Değişmezlik

$\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ içinde, orijine uzaklıklarına kıyasla birbirine yakın kalan iki kapalı eğri aynı sayıda dolanır. Bir ağacın çevresinde tasmalı köpeğiyle yürüyen birini düşünün: tasma, kişinin ağaca uzaklığından kısaysa köpek ağacın çevresinde kişi kadar döner.

::: lemma lem:phpl-dog (Tasmalı köpek)
$\alpha$ ve $\beta$, $\mathbb{R}^2 \setminus \{ \mathbf{0} \}$ içinde kapalı eğriler olsun ve her $s$ için $\lVert \beta(s) - \alpha(s) \rVert < \lVert \alpha(s) \rVert$ olsun. O zaman $\alpha$ ve $\beta$'nın $\mathbf{0}$ etrafındaki dolanım sayısı aynıdır.
:::

::: proof
Karmaşık gösterimle $w = \beta / \alpha = 1 + (\beta - \alpha)/\alpha$ olsun. O zaman $|w(s) - 1| < 1$ olduğundan $w(s)$ sağ yarı düzlemdedir. Esas argümanı $\arg w(s) \in (-\pi/2, \pi/2)$, $s$'ye göre süreklidir ve $w(1) = w(0)$ olduğundan $\arg w(1) = \arg w(0)$'dır. $\theta$, $\alpha$'nın sürekli bir açısı ise $\theta + \arg w$, $\beta = \alpha w$'nın sürekli bir açısıdır. İki açı, $s = 0$'dan $s = 1$'e aynı miktarda değişir.
:::

::: theorem thm:phpl-index-homotopy (İndis değişmezdir)
$F \colon [0, 1] \times [0, 1] \to \mathbb{R}^2 \setminus \{ \mathbf{0} \}$ sürekli olsun ve her $\lambda$ için $F(0, \lambda) = F(1, \lambda)$ olsun. O zaman $F(\cdot, \lambda)$ kapalı eğrisinin $\mathbf{0}$ etrafındaki dolanım sayısı $\lambda$'ya bağlı değildir. Özel olarak:

1. $H \colon [0, 1] \times [0, 1] \to W$ sürekli ise, her $H(\cdot, \lambda)$ kapalı bir eğri ise ve $\mathbf{f}$'nin $H$'nin görüntüsünde sıfırı yoksa $I_{\mathbf{f}}(H(\cdot, 0)) = I_{\mathbf{f}}(H(\cdot, 1))$ olur;
2. $\mathbf{f}$ ve $\mathbf{g}$, kapalı bir $\gamma$ eğrisi üzerinde sıfırı olmayan sürekli alanlar ise ve $\gamma$'nın hiçbir noktasında zıt yönleri göstermiyorlarsa $I_{\mathbf{f}}(\gamma) = I_{\mathbf{g}}(\gamma)$ olur.
:::

::: proof
Kare kompakttır, bu yüzden $\lVert F \rVert$'nin bir $m > 0$ minimumu vardır ve $F$ düzgün süreklidir. $|\lambda - \mu| \le 1/N$ iken $\lVert F(s, \lambda) - F(s, \mu) \rVert < m$ olacak şekilde $N$ seçin. @lem:phpl-dog gereğince her $k$ için $F(\cdot, k/N)$ ve $F(\cdot, (k + 1)/N)$ eğrilerinin dolanım sayısı aynıdır, dolayısıyla hepsinin aynıdır.

Madde 1 için $F(s, \lambda) = \mathbf{f}(H(s, \lambda))$ alın. Madde 2 için $F(s, \lambda) = (1 - \lambda) \mathbf{f}(\gamma(s)) + \lambda \mathbf{g}(\gamma(s))$ alın. Bu hiçbir zaman $\mathbf{0}$ olmaz: $0 < \lambda < 1$ için bir sıfır, $\mathbf{g}(\gamma(s))$'yi $\mathbf{f}(\gamma(s))$'nin negatif bir katı yapardı.
:::

::: corollary cor:phpl-index-disc (Sıfırdan farklı indis bir denge noktası ister)
$\mathbf{c}$ merkezli, $r$ yarıçaplı kapalı daire $D$, $W$ içinde olsun ve $\gamma(s) = \mathbf{c} + r(\cos 2\pi s, \sin 2\pi s)$ onun sınırı olsun. $I_{\mathbf{f}}(\gamma) \ne 0$ ise $\mathbf{f}$'nin $D$ içinde bir sıfırı vardır.
:::

::: proof
$\mathbf{f}$'nin $D$ içinde sıfırı olmasaydı $H(s, \lambda) = \mathbf{c} + (1 - \lambda) r (\cos 2\pi s, \sin 2\pi s)$, @thm:phpl-index-homotopy içindeki 1. maddeyi sağlardı. $H(\cdot, 1)$ eğrisi sabittir ve açısı da öyledir. Bu yüzden $I_{\mathbf{f}}(\gamma) = 0$ olur.
:::

## Kapalı bir düzey eğrisinin indisi

Sürekli açı, Bölüm 3'teki, @prop:phpl-period ile korunumlu sistemler için ispatlanan iddiayı da tamamlar.

::: proposition prop:phpl-closed-level (Kapalı bir düzey eğrisi tek bir yörüngedir)
$C \subset W$ kompakt ve değişmez olsun ve $h \colon C \to S^1$ bir homeomorfizma olsun. $C$ hiçbir denge noktası içermiyorsa $C$ tek bir periyodik yörüngedir.
:::

::: proof
$\mathbf{x}$, $C$ içinde bir çözüm olsun. @thm:exu-blowup gereğince tüm zamanlar için vardır. @lem:phpl-lift her $[-n, n]$ aralığına uygulanırsa $h \circ \mathbf{x}$ dönüşümünün $\mathbb{R}$ üzerinde sürekli bir $\theta$ açısı vardır. $\mathbf{x}$ periyodik değilse birebirdir ve eşit açılar eşit noktalar verdiğinden $\theta$ da birebirdir. $\mathbb{R}$ üzerinde sürekli ve birebir bir fonksiyon kesin monotondur, diyelim artandır. $\theta$ üstten sınırlıysa $t \to \infty$ iken $\theta(t)$ yakınsar, dolayısıyla $\mathbf{x}(t)$, $C$'nin bir noktasına yakınsar. Bu nokta bir denge noktasıdır (@sec:phpl-nullclines) ve bu bir çelişkidir. $\theta$ sınırsızsa $\theta(0)$ ve $\theta(0) + 2\pi$ değerlerini alır ve $\mathbf{x}$ birebir değildir, yine bir çelişki. Demek ki $\mathbf{x}$ periyodiktir. $T$ en küçük periyodu olsun. O zaman $\theta$, $[0, T)$ üzerinde birebir ve dolayısıyla kesin monotondur, bu yüzden $\theta(T) \ne \theta(0)$ ve $\theta(T) - \theta(0)$, $2\pi$'nin sıfırdan farklı bir katıdır. Ara değer teoremi gereğince $\theta$ aralarındaki tüm değerleri alır, yani yörünge $C$'nin tamamıdır.
:::

Bir ilk integralin kapalı eğri olan bir düzey kümesi bileşeni, @prop:phpl-period ispatındaki gibi düzey kümesinin geri kalanından yalıtılmış ise varsayımı sağlar.

## İndisin hesaplanması

Bir program sürekli bir açıyı izleyemez ama küçük dönüşleri toplayabilir. Eğri üzerinde sırayla $\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$ noktalarını, $\mathbf{p}_n = \mathbf{p}_0$ olacak şekilde alın ve $\mathbf{f}(\mathbf{p}_k)$'den $\mathbf{f}(\mathbf{p}_{k+1})$'e açıları toplayın. Komşu noktalar arasında alan $\pi$'den az dönerse her terim sürekli açının gerçek değişimidir ve toplam, indisin $2\pi$ katıdır.

::: algorithm alg:phpl-index (Bir çokgenin indisi)
1. girdi: $\mathbf{f}$ alanı ve kapalı bir eğri üzerinde sırayla $\mathbf{p}_0, \dots, \mathbf{p}_{n-1}$ noktaları
2. $S \leftarrow 0$
3. $\mathbf{p}_n = \mathbf{p}_0$ olmak üzere $k = 0, 1, \dots, n - 1$ için:
4. $\quad$ $\mathbf{a} \leftarrow \mathbf{f}(\mathbf{p}_k)$, $\mathbf{b} \leftarrow \mathbf{f}(\mathbf{p}_{k+1})$; $\mathbf{a} = \mathbf{0}$ ise hata ile dur
5. $\quad$ $\delta \leftarrow \operatorname{atan2}(a_1 b_2 - a_2 b_1, \, \mathbf{a} \cdot \mathbf{b})$; $|\delta| > \pi/2$ ise dur ve daha fazla nokta iste
6. $\quad$ $S \leftarrow S + \delta$
7. $S / (2\pi)$ değerini döndür
:::

`phase` paketinin `Index` fonksiyonu algoritmayı izler.

```go file=examples/N4/phase/phase.go region=index
n := len(pts)
total := 0.0
for k := 0; k < n; k++ {
    a := f(0, pts[k][:])
    b := f(0, pts[(k+1)%n][:])
    if a[0] == 0 && a[1] == 0 {
        return 0, ErrZero
    }
    cross := a[0]*b[1] - a[1]*b[0]
    dot := a[0]*b[0] + a[1]*b[1]
    turn := math.Atan2(cross, dot)
    if math.Abs(turn) > MaxTurn {
        return 0, ErrCoarse
    }
    total += turn
}
return total / (2 * math.Pi), nil
```

Adım 5'teki test bir güvencedir, ispat değildir. Alan iki nokta arasında bir kez tam dönüp neredeyse aynı yöne geri gelebilir ve toplam tam dönüşü kaçırır. Birim çember üzerinde $64$ nokta ile program $z^2$ için $2$, $(x, -y)$ eyeri için $-1$ ve $z$, $iz$, $-z$ alanlarının her biri için $1$ döndürür.

::: pitfall pit:phpl-index-coarse (Çok az nokta)
Birim çember üzerindeki $z^5$ alanı için alan, komşu noktalar arasında $5 \cdot 2\pi/n$ kadar döner. $n = 8$ noktada her dönüş $5\pi/4$'tür, yani $\pi$'den büyüktür ve esas açıların toplamı $5$ yerine $-3$ verir. Adım 5'teki test programı burada durdurur. Alanın noktalar arasında küçük bir açıyla döneceği kadar çok nokta kullanın ve $n$ iki katına çıkınca sonucun aynı kaldığını kontrol edin.
:::

::: check chk:phpl-index
1. Birim çemberin $\mathbf{f}(z) = \bar z$, yani $(x, -y)$ alanına göre indisi kaçtır?
2. $\mathbf{f}$ alanının kapalı $D$ dairesinde sıfırı yok. Sınır çemberinin indisi kaçtır?
3. $\mathbf{f}$ ve $\mathbf{g}$ alanları, kapalı bir $\gamma$ eğrisi üzerinde $\mathbf{f} \cdot \mathbf{g} > 0$ koşulunu sağlıyor. $I_{\mathbf{f}}(\gamma) = I_{\mathbf{g}}(\gamma)$ neden doğrudur?
:::
