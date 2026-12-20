---
title: Bir beklenen değeri iki yolla hesaplamak
source: content/P3-probability-theory/02-expectation-integral/01-pexp-two-ways.md
source_hash: "69c87f79"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir beklenen değer iki yerde hesaplanabilir: rastgele değişkenin bir fonksiyon olduğu örnek uzayda ya da onun bir dağılımı olduğu doğru üzerinde. Bu kısımda bir beklenen değeri iki yolla da hesaplıyoruz ve iki yolun her zaman aynı sonucu verdiğini ispatlıyoruz.

::: example ex:pexp-two-ways (Üstel bir değişkenin karesinin beklenen değeri)
Lebesgue ölçüsüyle $\Omega = (0, 1)$ örnek uzayını ve $X(\omega) = -\log(1 - \omega)$ değişkenini alın. Bölüm 1'deki kantil dönüşümüne göre $X$, beklenen değeri $1$ olan üstel bir değişkendir. Örnek uzayda $\mathbb{E}[X^2]$, $\omega \mapsto X(\omega)^2$ eğrisinin altındaki alandır. Dağılıma göre ise $[0, \infty)$ üzerinde $x \mapsto x^2 e^{-x}$ eğrisinin altındaki alandır. @fig:pexp-two-ways içindeki resim bu iki alanı gösterir.

$n$ hücreli orta nokta kuralı şu değerleri verir:

| $n$ | $\Omega$ üzerinde | dağılıma göre, $[0, 40]$ üzerinde |
| --- | --- | --- |
| $100$ | $1.952938$ | $2.000184$ |
| $1000$ | $1.993698$ | $2.000000$ |
| $100\,000$ | $1.999905$ | $2.000000$ |

İkisi de $2$'ye yakınsar ve iki kez kısmi integrasyon $\int_0^\infty x^2 e^{-x} \, dx = 2$ sonucunu verir. Tohum $1$ ile ve $200\,000$ çekilişle yapılan bir simülasyon, $X^2$ için $2.0009$ örneklem ortalaması ve $0.0100$ standart hata verir.
:::

::: figure fig:pexp-two-ways {fig=p3-pexp-two-ways width=1.0 panels=2}
Üstel bir değişkenin $\mathbb{E}[X^2] = 2$ beklenen değeri, iki alan olarak. (a) $(0, 1)$ örnek uzayında, $X(\omega) = -\log(1 - \omega)$ olmak üzere $X(\omega)^2$ eğrisinin altındaki alan; grafik $6$ yüksekliğinde kesilmiştir ve kesimin üstündeki, $\omega = 1$ yakınındaki kısım da sayılır. (b) Dağılıma göre, $x^2 e^{-x}$ eğrisinin altındaki alan.
:::

$\Omega$ üzerindeki kural daha yavaş yakınsar, çünkü $X(\omega)^2$ fonksiyonu $\omega = 1$ yakınında sınırsızdır ve son hücreler alanın bir kısmını kaçırır. İşte iki toplam Go dilinde.

```go file=examples/P3/integrability/integrability.go region=omega
s := 0.0
for i := range n {
    w := (float64(i) + 0.5) / float64(n) // the midpoint of the cell i
    s += g(q(w))
}
return s / float64(n)
```

```go file=examples/P3/integrability/integrability.go region=law
h := b / float64(n)
s := 0.0
for i := range n {
    x := (float64(i) + 0.5) * h
    s += g(x) * f(x) * h
}
return s
```

## Beklenen değer bir integraldir

P1'de bir rastgele değişkenin beklenen değeri üç adımda gelmişti: kesikli değişkenler için, yoğunluğu olan değişkenler için ve genel durum için (@def:expectation-general). N6 ile bu üç adım tek adım olur. $(\Omega, \mathcal{F}, \mathbb{P})$ üzerinde bir $X$ rastgele değişkeni ölçülebilir bir fonksiyondur ve [[expectation|beklenen değeri]], olasılığa göre integralidir:
$$ \mathbb{E}[X] = \int_\Omega X \, d\mathbb{P} . $$ {#eq:pexp-expectation}
$X \ge 0$ için integral, N6, Bölüm 5'teki gibi, $X$'in altındaki basit fonksiyonların integrallerinin supremumu olarak tanımlanır ve $+\infty$ olabilir. $\mathbb{E}|X| < \infty$ ise $X$ rastgele değişkeni integrallenebilirdir ve o zaman $\mathbb{E}[X] = \mathbb{E}[X^+] - \mathbb{E}[X^-]$ olur. Böylece N6'daki doğrusallık, monotonluk ve yakınsaklık teoremleri beklenen değerler için hemen geçerlidir. P1, @thm:exp-general-agrees genel tanımın iki özel durumla uyuştuğunu göstermişti.

Sıradaki teorem bir beklenen değeri örnek uzaydan dağılıma taşır. Bu teorem, P1'deki bilinçsiz istatistikçi kuralının (@thm:lotus) genel biçimidir.

::: theorem thm:pexp-change-variables (Değişken değiştirme)
$X$, $(E, \mathcal{E})$ ölçülebilir uzayında $\mu_X$ dağılımına sahip bir rastgele eleman olsun ve $g \colon E \to \mathbb{R}$ ölçülebilir olsun.

1. $g \ge 0$ ise $\mathbb{E}[g(X)] = \int_E g \, d\mu_X$ olur; iki taraf da $+\infty$ olabilir.
2. $g(X)$ değişkeni ancak ve ancak $g$, $\mu_X$'e göre integrallenebilir ise integrallenebilirdir ve o zaman $\mathbb{E}[g(X)] = \int_E g \, d\mu_X$ olur.
:::

İspat, bu ciltte defalarca geri gelen bir kalıbı kullanır. İddiayı önce göstergeler için, sonra doğrusallıkla basit fonksiyonlar için, sonra monoton yakınsaklıkla negatif olmayan fonksiyonlar için, en sonunda da pozitif ve negatif kısımları alarak integrallenebilir fonksiyonlar için ispatlarız. Bu kalıp standart makinedir.

::: proof
$B \in \mathcal{E}$ kümesi için $g = \mathbf{1}_B$ olsun. O zaman $g(X) = \mathbf{1}\{X \in B\}$ olur, dolayısıyla $\mathbb{E}[g(X)] = \mathbb{P}(X \in B) = \mu_X(B) = \int_E \mathbf{1}_B \, d\mu_X$ bulunur. İki taraf da $g$'de doğrusaldır, bu yüzden formül, $a_i \ge 0$ olmak üzere her $g = \sum_i a_i \mathbf{1}_{B_i}$ basit fonksiyonu için geçerlidir.

$g \ge 0$ ölçülebilir olsun. N6, @thm:mfn-simple-approx gereğince $0 \le g_k \uparrow g$ olan basit fonksiyonlar vardır. O zaman $\Omega$'nın her noktasında $g_k(X) \uparrow g(X)$ olur. Monoton yakınsaklık teoremini (N6, @thm:mct-monotone) bir kez $\Omega$ üzerinde, bir kez $E$ üzerinde kullanarak şunu buluruz:
$$ \mathbb{E}[g(X)] = \lim_k \mathbb{E}[g_k(X)] = \lim_k \int_E g_k \, d\mu_X = \int_E g \, d\mu_X . $$
Bu, madde 1'i ispatlar. Madde 2 için madde 1'i $|g|$'ye uygulayın: $\mathbb{E}|g(X)| = \int_E |g| \, d\mu_X$ olur, yani bir taraf ancak ve ancak öbür taraf sonlu olduğunda sonludur. Sonra madde 1'i $g^+$ ve $g^-$ için uygulayın ve çıkarın.
:::

İki sonuç çıkar. Birincisi, bir beklenen değer yalnızca dağılıma bağlıdır: $X$ ve $Y$ aynı dağılıma sahipse, $X$ ve $Y$ farklı uzaylarda yaşasa bile her $g \ge 0$ için $\mathbb{E}[g(X)] = \mathbb{E}[g(Y)]$ olur. İkincisi, P1'deki formüller geri gelir. $\mu_X$ dağılımının bir [[density|yoğunluğu]] $f$ ise, aynı makineyi $f \, dx$ ölçüsüne uygulayarak $\int g \, d\mu_X = \int g f \, dx$ elde ederiz (@exr:pexp-density-machine). $\mu_X$ kesikli ise integral, atomlar üzerinden bir toplamdır.

Teorem rastgele vektörler için de geçerlidir. $(X, Y)$ çiftinin $\mathbb{R}^2$ üzerinde $\mu_{(X, Y)}$ ortak dağılımı varsa $\mathbb{E}[XY] = \int xy \, \mu_{(X, Y)}(dx, dy)$ olur. $X$ ve $Y$ bağımsız olduğunda ortak dağılım bir çarpım ölçüsüdür ve Tonelli teoremi integrali ayırır. Bölüm 3, $\mathbb{E}[XY] = \mathbb{E}[X] \, \mathbb{E}[Y]$ eşitliğini genel durumda bu yolla ispatlar.

::: pitfall pit:pexp-symmetric-not-integrable (Simetrik bir dağılımın beklenen değeri olmayabilir)
Cauchy dağılımının yoğunluğu $\frac{1}{\pi (1 + x^2)}$ olup $0$ etrafında simetriktir. Beklenen değerinin $0$ olduğunu söylemek cazip gelir ve gerçekten de her $n$ için $\int_{-n}^{n} x \, \frac{dx}{\pi (1 + x^2)} = 0$ olur. Ama $\mathbb{E}|X| = \int \frac{|x| \, dx}{\pi (1 + x^2)} = \infty$ olduğundan $X$ integrallenebilir değildir ve $\mathbb{E}[X]$ tanımsızdır. N6'daki integral simetrik limitler almaz. Bir Cauchy örneklemi bu etkiyi gösterir: P1, Bölüm 10'un gösterdiği gibi, onun ardışık ortalaması bir değere oturmaz.
:::

::: check chk:pexp-two-ways
1. $U$, $(0, 1)$ üzerinde düzgün olsun. $\mathbb{E}[U^2]$ değerini, $X(\omega) = \omega$ ile $\Omega = (0, 1)$ üzerinde bir integral olarak ve $(0, 1)$ üzerinde $\frac{1}{2\sqrt{v}}$ yoğunluğuna sahip $V = U^2$ değişkeninin dağılımına göre bir integral olarak hesaplayın.
2. @thm:pexp-change-variables ispatında hangi adım monoton yakınsaklık teoremine ihtiyaç duyar ve basit fonksiyonlar neden negatif olmayan alınır?
3. $X$ bir Cauchy değişkeni ise $X^2$ integrallenebilir midir?
:::
