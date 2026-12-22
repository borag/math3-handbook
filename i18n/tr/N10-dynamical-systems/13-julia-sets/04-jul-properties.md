---
title: Julia kümelerinin özellikleri
source: content/N10-dynamical-systems/13-julia-sets/04-jul-properties.md
source_hash: "fb43f7f0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Örnekler, ilginç dinamiğin tamamının $J_c$ içinde olduğunu ve $J_c$'nin büyük bir küme olduğunu düşündürür. Bu kısım, bu resmin ilk parçasını ispatlar. Bunun için $f$'nin diskleri nasıl hareket ettirdiğini anlatan bir lemma ve polinomların türevleri için bir sınır kullanılır.

::: definition def:jul-completely-invariant (Tamamen değişmez küme)
$f^{-1}(E) = E$ ise $E \subseteq \mathbb{C}$ kümesine $f$ altında **tamamen değişmez** (completely invariant) denir.
:::

$f$, $\mathbb{C}$'yi $\mathbb{C}$ üzerine gönderdiği için bu koşul $f(E) = f(f^{-1}(E)) = E$ eşitliğini de verir. Yani $z \in E$ ilişkisi ancak ve ancak $f(z) \in E$ ise sağlanır: yörüngeler, ileri ya da geri yönde, $E$'ye hiç girmez ve $E$'den hiç çıkmaz.

::: lemma lem:jul-open (Kökler az hareket eder)
$f(z_0) = w_0$ ve $|w - w_0| < \varepsilon^2$ olsun. O zaman $f(z) = w$ olan ve $|z - z_0| < \varepsilon$ koşulunu sağlayan bir $z$ vardır. Dolayısıyla $f$ açık kümeleri açık kümeler üzerine gönderir.
:::

::: proof
$z_1, z_2$, $z^2 = w - c$ denkleminin kökleri olsun. O zaman $z^2 - (w - c) = (z - z_1)(z - z_2)$ olur. $z = z_0$ için bu şunu verir:
$$ (z_0 - z_1)(z_0 - z_2) = z_0^2 + c - w = w_0 - w . $$
İki uzaklığın çarpımı $\varepsilon^2$'den küçüktür, bu yüzden bunlardan biri $\varepsilon$'dan küçüktür. $U$ açık ve $z_0 \in U$ ise, $z_0$ merkezli $\varepsilon$ yarıçaplı disk $U$ içinde kalacak biçimde $\varepsilon$ seçin. O zaman $w_0$ merkezli $\varepsilon^2$ yarıçaplı disk $f(U)$ içinde kalır.
:::

::: theorem thm:jul-invariant (Değişmezlik)
$K_c$, $\operatorname{int} K_c$, $J_c$ ve $A(\infty)$ kümeleri $f_c$ altında tamamen değişmezdir.
:::

::: proof
$z$'nin yörüngesi ancak ve ancak $f(z)$'nin yörüngesi sınırlıysa sınırlıdır. Bu yüzden $f^{-1}(K_c) = K_c$ olur ve tümleyeni $A(\infty)$ da tamamen değişmezdir. $f$ sürekli olduğundan $f^{-1}(\operatorname{int} K_c)$ kümesi açıktır ve $f^{-1}(K_c) = K_c$ içinde kalır. Dolayısıyla $\operatorname{int} K_c$ içinde kalır. Tersine, $f(\operatorname{int} K_c)$ kümesi @lem:jul-open gereğince açıktır ve $f(K_c) = K_c$ içinde kalır, yani $\operatorname{int} K_c$ içinde kalır. Bu da $\operatorname{int} K_c \subseteq f^{-1}(\operatorname{int} K_c)$ demektir. Son olarak $J_c = K_c \setminus \operatorname{int} K_c$ ve ters görüntüler küme farklarına uyar.
:::

Demek ki $f$, $J_c$'yi kendi üzerine gönderir ve $J_c$'nin her noktasının ters görüntüleri $J_c$ içindedir. Sonraki lemma, son kısımdan önce bölümün tek analitik aracıdır. Bir türevi, bir çember üzerindeki değerlerle sınırlar.

::: lemma lem:jul-coefficient (Katsayı sınırı)
$P$ bir polinom olsun ve $|z - z_0| = r$ çemberi üzerinde $|P(z)| \le M$ olsun. O zaman $|P'(z_0)| \le M/r$ olur.
:::

::: proof
$P(z_0 + u) = \sum_{k=0}^{d} a_k u^k$ yazın. Böylece $a_1 = P'(z_0)$ olur. $\int_0^{2\pi} e^{imt}\,dt$ integrali $m = 0$ için $2\pi$, diğer her $m$ tam sayısı için $0$ olduğundan,
$$ \frac{1}{2\pi} \int_0^{2\pi} P(z_0 + re^{it})\, e^{-it}\, dt = \sum_{k=0}^{d} a_k r^k \frac{1}{2\pi}\int_0^{2\pi} e^{i(k - 1)t}\, dt = a_1 r . $$
Karmaşık bir fonksiyonun integralinin modülü, en çok modülünün integrali kadardır ve burada bu en çok $2\pi M$'dir. Böylece $|a_1| r \le M$ olur.
:::

::: proposition prop:jul-repelling (İten çevrimler Julia kümesindedir)
$f_c$'nin her iten periyodik noktası $J_c$ içindedir ve her çeken periyodik noktası $\operatorname{int} K_c$ içindedir.
:::

::: proof
İkinci iddia @sec:jul-basins kısmında gösterildi. $z_0$ noktasının periyodu $n$ ve çarpanı $\lambda$ olsun, $|\lambda| > 1$ olsun. Yörüngesi sınırlıdır, dolayısıyla $z_0 \in K_c$ olur. $z_0 \in \operatorname{int} K_c$ olduğunu varsayalım ve $z_0$ merkezli $r$ yarıçaplı kapalı disk $K_c$ içinde olsun. Her $m$ için $P = f^{nm}$ polinomu bu diski $K_c \subseteq D_R$ içine gönderir, yani çember üzerinde $|P| \le R$ olur. Zincir kuralı gereğince $P'(z_0) = \lambda^m$ olur ve @lem:jul-coefficient her $m$ için $|\lambda|^m \le R/r$ verir. Bu, büyük $m$ için yanlıştır. Demek ki $z_0 \notin \operatorname{int} K_c$, yani $z_0 \in J_c$.
:::

Önerme, resimlerin gösterdiği gibi, bazilikanın $(1 \mp \sqrt5)/2$ sabit noktalarını ve tavşanın $\alpha$, $\beta$ noktalarını $J_c$ içine yerleştirir. Her $c$ için bir sabit nokta en baştan $J_c$ içindedir. $\beta = \frac12 + \sqrt{\frac14 - c}$ olsun ve karekökün gerçek kısmı negatif olmasın. O zaman $\operatorname{Re}(2\beta) \ge 1$ olur, bu yüzden $2\beta$ çarpanı için $|2\beta| \ge 1$ olur ve eşitlik yalnızca $\sqrt{1/4 - c} = 0$ iken sağlanır. $c \ne 1/4$ için $\beta$ noktası iter ve $J_c$ içindedir.

## Julia kümesi ne kadar büyüktür?

Birincisi, $J_c$'nin iç noktası yoktur, çünkü $J_c$ içindeki açık bir disk $K_c$ içinde, dolayısıyla $\operatorname{int} K_c$ içinde olurdu. İkincisi, $K_c$'nin boşluğu yoktur: $A(\infty)$ havzası bağlantılıdır. $W$, $A(\infty)$'nin sınırlı bir bileşeni olsaydı $\partial W \subseteq K_c$ olurdu, yani her $n$ için $\partial W$ üzerinde $|f^n| \le R$ olurdu. Bir polinom, sınırlı bir açık kümenin kapanışında en büyük modülünü sınırında alır (@exr:jul-full), dolayısıyla $W$ üzerinde $|f^n| \le R$ olur ve $W \subseteq K_c$ çıkar. Bu yanlıştır. $c = 0$ için iki olgu da bir bakışta görülür: $J_0$ iç noktası olmayan bir çemberdir ve kapalı birim diskin dışı bağlantılıdır. Bir dairesel halka hiçbir zaman dolu bir Julia kümesi olamaz, çünkü boşluğu $A(\infty)$'nin sınırlı bir parçası olurdu.

$J_c$ sonsuz bir kümedir. $|E|$ noktalı sonlu bir $E$ kümesinin tamamen değişmez olduğunu varsayalım. Her $w \ne c$ noktasının iki ters görüntüsü vardır, $c$'nin ise yalnızca $0$ ters görüntüsü vardır. Bu yüzden $c \in E$ ise $f^{-1}(E)$ kümesinin $2|E| - 1$ noktası, değilse $2|E|$ noktası vardır. $f^{-1}(E) = E$ olduğundan bu, $|E| = 1$ ve $f^{-1}(c) = \{c\}$ olan $E = \{c\}$ olmasını zorunlu kılar. Buradan $c = 0$ ve $E = \{0\}$ çıkar. Ama $J_0$ birim çemberdir. Dolayısıyla boş olmayan, tamamen değişmez ve $\{0\}$ olmayan $J_c$ sonsuzdur.

Çok daha fazlası doğrudur. Julia ve Fatou her $c$ için şu üç olguyu ispatladı [@milnor2006]. Bölümün son kısmı ilk ikisini ispatlar.

1. $J_c$'nin yalıtılmış noktası yoktur.
2. Her $z \in J_c$ için geri yörünge $\bigcup_{n} f^{-n}(z)$, $J_c$ içinde yoğundur.
3. $J_c$, iten periyodik noktalar kümesinin kapanışıdır.

Olgu 2, $J_c$'yi çizmenin ikinci bir yolunu verir. $J_c$ içinde, iten $\beta$ noktası gibi bir noktadan başlayın ve $z \mapsto \pm\sqrt{z - c}$ ters dallarından birini rastgele uygulayın. @thm:jul-invariant gereğince bütün noktalar $J_c$ içinde kalır ve olasılık $1$ ile onun her noktasının yakınına gelirler. Dallar $f$'yi geri alır, bu yüzden $f$'nin ittiği yerde büzerler ve yuvarlama hataları sönümlenir.

::: algorithm alg:jul-inverse (Ters yineleme)
1. girdi: bir $c$ parametresi, bir $z_0 \in J_c$ noktası, bir $n$ sayısı ve atlanacak $s$ adım sayısı
2. $z \leftarrow z_0$ olsun
3. $n + s$ kez tekrarlayın: $z \leftarrow \sqrt{z - c}$; $\frac12$ olasılıkla $z \leftarrow -z$; ilk $s$ adımdan sonra $z$'yi kaydedin
4. kaydedilen $n$ noktayı döndürün
:::

Go paketinin `Inverse` fonksiyonu bunu `math/rand/v2` üretecini kullanarak yapar.

```go file=examples/N10/julia/julia.go region=inverse
out := make([]complex128, 0, n)
z := z0
for k := 0; k < n+skip; k++ {
    z = cmplx.Sqrt(z - c)
    if rng.IntN(2) == 1 {
        z = -z
    }
    if k >= skip {
        out = append(out, z)
    }
}
```

::: pitfall pit:jul-inverse-start
$J_c$ dışından başlatılan ters yineleme yine çalışır ama ilk noktaları yanlıştır. $c = 0$ için istisnai $0$ noktası dışındaki her noktanın geri yörüngeleri $J_c$ üzerinde yığılır. Ancak çeken bir çevrimin havzasında başlamak, $J_c$'den uzak, o havzada ilk noktalar verir. Tavşan için $0$'dan başlamak $\operatorname{int} K_c$ içinde olan $\pm\sqrt{-c}$ noktalarını verir. Algoritmanın ilk $s$ adımı atlamasının ve $J_c$ içindeki $\beta$'dan başlamanın daha güvenli olmasının nedeni budur.
:::

@fig:jul-inverse içindeki resim yöntemi tavşan için gösterir. $10^3$ noktayla ana hat ortaya çıkar ama düzensizdir: noktalar kulakların uçlarında yığılır ve $K_c$'nin parçalarının buluştuğu yerlere nadiren ulaşır. $10^5$ noktayla ana hat neredeyse tamamlanır. Düzensiz yayılım üretecin bir kusuru değildir. Uzun vadede kaydedilen noktalar $J_c$ üzerinde sabit bir dağılımı izler ve bu dağılım $K_c$'nin parçaları arasındaki dar yerlere az ağırlık verir. $c = -2$ için dağılım tam olarak bulunabilir. $t \in [0, \pi]$ için $z = 2\cos t$ yazın. İki dal $2\cos t$'yi $2\cos(t/2)$'ye ve $-2\cos(t/2) = 2\cos(\pi - t/2)$'ye gönderir, yani açılar üzerinde bunlar $t \mapsto t/2$ ve $t \mapsto \pi - t/2$ olur. Her biri uzunlukları yarıya indirir ve görüntüleri $[0, \pi/2]$ ile $[\pi/2, \pi]$, $[0, \pi]$ aralığını döşer. Dolayısıyla $t$, $[0, \pi]$ üzerinde düzgün dağılmışsa rastgele bir adımdan sonra da düzgün dağılmış kalır. O zaman $2\cos t$ noktalarının $(-2, 2)$ üzerindeki yoğunluğu $1/(\pi\sqrt{4 - z^2})$ olur. Bu, @eq:erg-logistic-density eşitliğindeki $\rho$ yoğunluğunun $z = 2 - 4x$ ile taşınmış hâlidir. En büyük değerini $\pm 2$ uçlarının yakınında alır, nitekim @fig:jul-inverse içindeki uçlarda yığılma da bunu düşündürür.

::: figure fig:jul-inverse {fig=n10-jul-inverse panels=3 width=1.0}
Tavşan için $\beta$'dan başlayan ters yineleme, $20$ atlanan adımdan sonra $10^3$, $10^4$ ve $10^5$ noktayla. Her panel, açık renkle çizilmiş $K_c$ üzerinde, $150 \times 128$'lik bir ızgaranın noktaların uğradığı hücrelerini işaretler. Noktalar uçlarda yığılır ve dar yerlere en son ulaşır.
:::

İki yöntem birbirini tamamlar: kaçış zamanı $K_c$'yi çizer ve bir ızgara ister, ters yineleme ise $J_c$'nin kendisini çizer ve yalnızca onun içinde bir başlangıç noktası ister.

::: check chk:jul-properties
1. $c = 0$ için $\{0\}$ kümesinin tamamen değişmez olduğunu ve $c = -1$ için $\{-1, 0\}$ kümesinin tamamen değişmez olmadığını gösterin.
2. @lem:jul-coefficient lemmasını $z_0 = 0$ merkezli $|z| = r$ üzerinde $P(z) = z^d$ polinomuna uygulayın. Sınır keskin midir?
3. $c = -2$ için ters yineleme hangi noktadan başlar ve bütün noktaları neden $[-2, 2]$ içinde kalır?
:::
