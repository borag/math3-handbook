---
title: Vektörleri yuvarlamak
source: content/D14-computational-complexity/12-hardness-of-approximation/08-inap-goemans-williamson.md
source_hash: "00922afc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

MAX-CUT için ayrıtların yarısı kolaydır. Goemans ve Williamson $0.878$ oranını yeni bir fikirle buldu: işaretlerin yerine vektörlerle bir problem çözün ve rastgele bir düzlemle işaretlere geri dönün [@goemanswilliamson1995].

## İşaretlerden vektörlere

$G$, köşeleri $1, \dots, n$ olan ve ayrıtlarında $w_{ij} \geq 0$ rasyonel ağırlıkları olan bir çizge olsun. Her köşeye bir $x_i \in \{1, -1\}$ işareti verin. $ij$ ayrıtı $x_i x_j = -1$ ise kesilir, dolayısıyla kesimin ağırlığı $\sum_{ij} w_{ij} \frac{1 - x_i x_j}{2}$'dir. Şimdi işaretlerin yerine $v_i \in \mathbb{R}^n$ birim vektörlerine izin verin:
$$
\text{en büyükle: } \sum_{ij \in E} w_{ij} \frac{1 - \langle v_i, v_j \rangle}{2} \quad \text{koşul: } \|v_i\| = 1 \text{, her köşe için: } i .
$$ {#eq:inap-vector-program}
$\mathrm{sdp}(G)$ en büyük değer olsun. İşaretler, bütün vektörlerin $v$ ya da $-v$ olduğu durumdur. Demek ki $\mathrm{sdp}(G) \geq \mathrm{maxcut}(G)$ olur. Böyle daha büyük bir probleme gevşetme denir.

Elemanları $X_{ij} = \langle v_i, v_j \rangle$ olan $X$ matrisi [[positive-semidefinite|pozitif yarı tanımlıdır]] ve köşegen elemanları $1$'dir. Böyle her matris $n$ birim vektörden gelir. Değer $X$'e göre doğrusaldır. Yarı tanımlı bir program, pozitif yarı tanımlı olan ve sonlu sayıda doğrusal denklemi sağlayan simetrik bir matrisin doğrusal bir fonksiyonunu en büyükler. Demek ki @eq:inap-vector-program böyle bir programdır. Çözümü hakkındaki şu olguyu ispatsız ifade ediyoruz.

*Doğruluk.* Şu özelliği olan bir algoritma vardır. Bir $\eta \in (0, 1)$ rasyonel sayısı için, köşegen elemanları $1$ olan, $X' + \eta I$'nin pozitif yarı tanımlı olduğu ve şunu sağlayan simetrik rasyonel bir $X'$ matrisi bulur:
$$
\sum_{ij \in E} w_{ij} \frac{1 - X'_{ij}}{2} \geq \mathrm{sdp}(G) - \eta\, w(E), \qquad w(E) = \sum_{ij \in E} w_{ij} .
$$ {#eq:inap-accuracy}
Süresi, girdinin uzunluğuna ve $\log(1/\eta)$'ya göre polinomdur. Bu, elipsoit yönteminden çıkar [@grotschellovaszschrijver1981]. Kesin bir çözüm istemek fazla olur, çünkü elemanları irrasyonel olabilir.

## Rastgele düzlem

::: theorem thm:inap-goemans-williamson (Goemans ve Williamson) {lean="none: the solution of semidefinite programs is not in Mathlib"}
Yarı tanımlı programlar hakkındaki @eq:inap-accuracy olgusu gereğince aşağıdaki geçerlidir. Şu sayıyı alın:
$$
\alpha = \min_{0 < \theta \leq \pi} \frac{2}{\pi} \cdot \frac{\theta}{1 - \cos \theta} = 0.878567\dots
$$
Her $\varepsilon \in (0, \frac12)$ rasyonel sayısı için, $w_{ij} \geq 0$ rasyonel ağırlıklı her $G$ çizgesi için ortalama ağırlığı en az $(\alpha - \varepsilon)\, \mathrm{maxcut}(G)$ olan bir kesim bulan, rastgele bitli ve polinom zamanlı bir algoritma vardır. Ayrıca $\mathrm{maxcut}(G) \geq \alpha\, \mathrm{sdp}(G)$ olur.
:::

Bu, **Goemans-Williamson algoritması**dır (Goemans-Williamson algorithm). İspatın fikri: başlangıç noktasından geçen rastgele bir düzlem iki vektörü, aralarındaki açının $\pi$'ye bölümü olan bir olasılıkla ayırır (@fig:inap-plane). Bunu her açı için ayrıtın programa katkısıyla karşılaştırın.

::: figure fig:inap-plane {fig=d14-inap-plane width=0.75}
Aralarındaki açı $\theta$ olan iki birim vektör, kendi düzlemlerinde görüldüğü gibi. Rastgele düzlem bir doğru olarak görünür. Bu doğru, her birinin açısı $\theta$ olan iki boyalı dilimin içindeyse vektörleri ayırır.
:::

::: proof
*Vektörler.* $w(E) > 0$ olsun, çünkü aksi hâlde her kesim en iyisidir. $\eta = \varepsilon/4$ için @eq:inap-accuracy içindeki $X'$'yü alın ve $X = (X' + 2\eta I)/(1 + 2\eta)$ koyun. $X' + \eta I$ matrisi pozitif yarı tanımlıdır, dolayısıyla $X$ pozitif tanımlıdır. Köşegen elemanları $1$'dir. Değeri şudur:
$$
\sum_{ij \in E} \frac{w_{ij}}{2} \Bigl( 1 - \frac{X'_{ij}}{1 + 2\eta} \Bigr) \geq \frac{1}{1 + 2\eta} \sum_{ij \in E} w_{ij} \frac{1 - X'_{ij}}{2} \geq (1 - 2\eta) \bigl( \mathrm{sdp}(G) - \eta\, w(E) \bigr) .
$$
@thm:drnd-max-cut içindeki gibi, rastgele bir kesim ortalama olarak ağırlığın yarısını taşır, dolayısıyla $w(E) \leq 2\, \mathrm{maxcut}(G) \leq 2\, \mathrm{sdp}(G)$ olur. Buna göre değer en az $(1 - 2\eta)^2\, \mathrm{sdp}(G) \geq (1 - 4\eta)\, \mathrm{sdp}(G) = (1 - \varepsilon)\, \mathrm{sdp}(G)$'dir. Cholesky algoritmasıyla (@alg:cholesky) $X = V^{\mathsf{T}} V$ yazın. $V$'nin sütunları, $\langle v_i, v_j \rangle = X_{ij}$ olan $v_1, \dots, v_n$ birim vektörleridir.

*Düzlem.* Elemanları bağımsız standart normal dağılımlı olan bir $r \in \mathbb{R}^n$ vektörü seçin. $i$ köşesi $\langle v_i, r \rangle \geq 0$ ise birinci tarafa, değilse ikinci tarafa gider. $r$'nin yoğunluğu $(2\pi)^{-n/2} e^{-\|r\|^2/2}$'dir. Yalnızca $r$'nin uzunluğuna bağlıdır, dolayısıyla her ortonormal tabanda aynıdır.

*Bir ayrıt.* $\theta \in [0, \pi]$, $v_i$ ile $v_j$ arasındaki açı olsun. $\theta = 0$ ise ayrıt hiç kesilmez. $\theta = \pi$ ise, $\langle v_i, r \rangle = 0$ olmadıkça kesilir ve bunun olasılığı $0$'dır. Öbür durumlarda, ilk iki vektörü $v_i$ ile $v_j$'nin düzlemini geren bir ortonormal taban alın. $r$'nin bu tabandaki ilk iki elemanı bu düzlemin bir noktasıdır ve yönü çember üzerinde düzgün dağılımlıdır. İki iç çarpımın işaretleri ancak ve ancak bu yöne dik olan doğru $v_i$'yi $v_j$'den ayırıyor ise farklıdır (@fig:inap-plane). Bu yönler, uzunluğu $\theta$ olan iki yaydır, dolayısıyla
$$
\Pr[\text{ayrıt } ij \text{ kesilir}] = \frac{2\theta}{2\pi} = \frac{\theta}{\pi} .
$$

*Karşılaştırma.* $\alpha$'nın seçimi gereğince $0 < \theta \leq \pi$ için $\frac{\theta}{\pi} \geq \alpha \frac{1 - \cos\theta}{2}$ olur. $\theta = 0$ için iki taraf da $0$'dır. $w_{ij} \geq 0$ ile çarpın ve toplayın. Kesimin ortalama ağırlığı en az şudur:
$$
\alpha \sum_{ij \in E} w_{ij} \frac{1 - \langle v_i, v_j \rangle}{2} \geq \alpha (1 - \varepsilon)\, \mathrm{sdp}(G) \geq (\alpha - \varepsilon)\, \mathrm{maxcut}(G) .
$$
En büyük kesim en az ortalama kadardır, dolayısıyla her $\varepsilon$ için $\mathrm{maxcut}(G) \geq \alpha(1 - \varepsilon)\, \mathrm{sdp}(G)$ ve buna göre $\mathrm{maxcut}(G) \geq \alpha\, \mathrm{sdp}(G)$ olur.

*Sabit.* $q(\theta) = \frac{2}{\pi} \frac{\theta}{1 - \cos\theta}$ oranı $\theta \to 0$ için $\infty$'a ıraksar ve $q(\pi) = 1$'dir. Türevi $1 - \cos\theta = \theta \sin\theta$ ise $0$'dır ve $0 < \theta < \pi$ için bu, $\tan\frac{\theta}{2} = \theta$ demektir. $\tan\frac\theta2 - \theta$ fonksiyonu $[0, \pi)$ üzerinde kesin dışbükeydir. $\theta = 0$'da değeri $0$, eğimi $-\frac12$'dir ve fonksiyon $\infty$'a ıraksar. Demek ki tam olarak bir $\theta_0 > 0$ sıfırı vardır. Bu, $\theta_0 = 2.33112\dots$, yani $133.56$ derecedir. Orada $q(\theta_0) = \frac{2}{\pi \sin\theta_0} = 0.878567\dots < 1$'dir ve bu en küçük değerdir (@fig:inap-constant).

*Sonlu sayılar.* Bir program $v_i$ ve $r$ vektörlerini yalnızca sonlu sayıda basamakla hesaplar. Bir işaret yalnızca $|\langle v_i, r \rangle|$, hesaplanan sayının $\tau$ hatasından büyük değilse yanlış olabilir. Bu sayı standart normal bir değişkendir, dolayısıyla olasılık en çok $\tau$'dur. $\tau = \varepsilon/n$ ve $r$'nin basamakları için benzer sınırlarla, bütün işaretler en az $1 - 2\varepsilon$ olasılıkla doğrudur. $w(E) \leq 2\,\mathrm{maxcut}(G)$ olduğundan ortalama en çok $4\varepsilon\, \mathrm{maxcut}(G)$ kadar düşer. $\varepsilon$ yerine $\varepsilon/5$ ile başlayın.
:::

::: figure fig:inap-constant {fig=d14-inap-constant width=0.9}
Bir ayrıtın kesilme olasılığının, programa katkısına bölümü, açının bir fonksiyonu olarak. En küçük değer olan $0.878567\dots$, $133.56$ derecededir. $144$ derecedeki değer beş köşeli döngüye aittir.
:::

Daha kesin olarak $\alpha = 0.8785672\dots$'dir, dolayısıyla $\alpha > 0.878567$ olur.

*Ortalamadan bir çalıştırmaya.* $Z$, kesimin ağırlığının $\mathrm{maxcut}(G)$'ye bölümü olsun. O zaman $Z \leq 1$ ve $\mathbb{E}[Z] \geq \alpha - \varepsilon$ olur. $p$, $Z \geq \alpha - 2\varepsilon$ olmasının olasılığı olsun. $\alpha \leq 2\varepsilon$ ise $p = 1$'dir. Aksi hâlde $\alpha - \varepsilon \leq p + \alpha - 2\varepsilon$, dolayısıyla $p \geq \varepsilon$ elde ederiz. $s \geq 1$ olsun. $\lceil s/\varepsilon \rceil$ bağımsız çalıştırmanın en iyi kesimini alın. Bu kesim, en az $1 - (1 - \varepsilon)^{s/\varepsilon} \geq 1 - e^{-s}$ olasılıkla, en büyük ağırlığın en az $\alpha - 2\varepsilon$ oranına ulaşır.

## Beş köşe

::: example ex:inap-five-cycle (Beş köşeli döngü)
Beş köşeli döngüyü ve bütün ağırlıkları $1$ alın. Bir döngüde kesilen ayrıtların sayısı çift sayıdır, dolayısıyla en büyük kesimin $4$ ayrıtı vardır. $v_1, \dots, v_5$'i, komşular arasındaki açı $\frac{4\pi}{5}$, yani $144$ derece olacak şekilde bir düzleme koyun. Değer $5 \cdot \frac{1 - \cos(4\pi/5)}{2} = 4.5225$'tir.

Hiçbir seçim daha iyi değildir. $L$, karesel formu $\sum_{ij \in E} (x_i - x_j)^2$ olan matris olsun. En büyük özdeğeri $2 - 2\cos\frac{4\pi}{5} = 3.6180$'dir. Bunu vektörlerin her koordinatına uygulayın:
$$
\sum_{ij \in E} \frac{1 - \langle v_i, v_j \rangle}{2} = \frac14 \sum_{ij \in E} \|v_i - v_j\|^2 \leq \frac{3.6180\dots}{4} \sum_{i=1}^{5} \|v_i\|^2 = 4.5225\dots
$$
Demek ki $\mathrm{maxcut}/\mathrm{sdp} = 4/4.5225 = 0.88446$'dır ve $\alpha$'ya yakındır. Her ayrıt $\frac45$ olasılıkla kesilir. Ortalama $4$'tür ve hiçbir kesimin daha çok ayrıtı yoktur, dolayısıyla bu kesin vektörlerle her rastgele düzlem, $1$ olasılıkla, en iyi bir kesim verir.
:::

Bir en büyükleme problemi için bir gevşetmenin **tam sayılılık aralığı** (integrality gap), en iyi değerin gevşetmenin en iyi değerine oranının, en iyi değeri pozitif olan bütün örnekler üzerinden en büyük alt sınırıdır. Bir en küçükleme problemi için bu oranın en küçük üst sınırıdır. Teorem, @eq:inap-vector-program için tam sayılılık aralığının en az $\alpha$ olduğunu gösterir. Döngü, bunun en çok $0.88446$ olduğunu gösterir. Kesimini yalnızca $\mathrm{sdp}(G)$ ile karşılaştıran bir algoritma, bu sayının üzerinde bir oranı ispatlayamaz.

Ağırlıklar her iki işareti de alabilirse her ayrıt için karşılaştırma başarısız olur. Keyfî $a_{ij}$ gerçek sayılarıyla $\sum_{i,j} a_{ij} \langle u_i, v_j \rangle$ toplamları için Grothendieck eşitsizliği, birim vektörler için en iyi değeri işaretler için en iyi değerle, bir sabit çarpan farkıyla karşılaştırır. P8 bu eşitsizliği ispatlar.

Küçük bir programa elipsoit yöntemi gerekmez. `Vectors` fonksiyonu rastgele birim vektörlerle başlar. Öbür bütün vektörler sabitse en iyi $v_i$, $\sum_j w_{ij} v_j$'nin karşıt yönüdür. Fonksiyon köşeleri sırayla, `rounds` kez ele alır. Değer hiç azalmaz, ama bu inişin bu kitapta bir güvencesi yoktur. `Graph` türünde köşelerin `N` sayısı ve uçları `U` ve `V`, ağırlığı `W` olan ayrıtların `Edges` listesi vardır. Yardımcı `Direction` fonksiyonu rastgele bir birim vektör döndürür, `dot` ise iç çarpımdır. `Round`, normal vektörü `normal` olan düzlemle keser.

```go file=examples/D14/approx/maxcut.go region=vectors
// Vectors starts with one random unit vector for each vertex and improves the value of the program
// for MAX-CUT. A step replaces the vector of one vertex by the best one for the other vectors.
func (g Graph) Vectors(dim, rounds int, rng *rand.Rand) [][]float64 {
    x := make([][]float64, g.N)
    for v := range x {
        x[v] = Direction(dim, rng)
    }
    for range rounds {
        for v := range x {
            pull := make([]float64, dim) // the weighted sum of the vectors of the neighbours
            for _, e := range g.Edges {
                if e.U != v && e.V != v {
                    continue
                }
                for i, c := range x[e.U+e.V-v] {
                    pull[i] += e.W * c
                }
            }
            if length := math.Sqrt(dot(pull, pull)); length > 1e-12 {
                for i, c := range pull {
                    x[v][i] = -c / length
                }
            }
        }
    }
    return x
}

// Round cuts the vectors with a plane. The vertices on its positive side get the value true.
func Round(x [][]float64, normal []float64) []bool {
    side := make([]bool, len(x))
    for v := range x {
        side[v] = dot(x[v], normal) >= 0
    }
    return side
}
```

::: check chk:inap-goemans-williamson
1. İki parçalı bir çizge için hangi vektörler @eq:inap-vector-program programını çözer? Rastgele düzlem onlara ne yapar?
2. Bir üçgen için herhangi iki vektör arasındaki açı $120$ derecedir. Programın değerini, en büyük kesimi ve algoritmanın ortalamasını hesaplayın.
3. İspat neden $w_{ij} \geq 0$ ister? Adımı söyleyin.
:::
