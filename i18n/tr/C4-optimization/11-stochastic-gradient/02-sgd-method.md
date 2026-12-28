---
title: "Stokastik gradyan inişi"
source: content/C4-optimization/11-stochastic-gradient/02-sgd-method.md
source_hash: "6b095293"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gradyan inişi $-\nabla f(x_k)$ boyunca adım atar. Stokastik yöntem ise rastgele bir terimin gradyanı boyunca adım atar; bu $n$ kat daha ucuzdur ve ortalamada doğrudur.

## Yöntem

::: definition def:sgd-method (Stokastik gradyan inişi)
$f$, @eq:sgd-finite-sum biçiminde sonlu bir toplam olsun. Bir $x_0$ noktasından, önceden sabitlenmiş $\alpha_0, \alpha_1, \dots > 0$ adımlarıyla başlayan ve her $k = 0, 1, 2, \dots$ adımında $\{1, \dots, n\}$ kümesinden, önceki indislerden bağımsız olarak, düzgün dağılımla bir $i_k$ indisi çekip aşağıdaki güncellemeyi yapan yönteme **stokastik gradyan inişi** (stochastic gradient descent) ya da SGD denir:
$$ x_{k+1} = x_k - \alpha_k \nabla f_{i_k}(x_k) . $$ {#eq:sgd-step}
:::

::: lean def:sgd-method
:::

::: algorithm alg:sgd-basic (Stokastik gradyan inişi) {lean="none: the routine draws random indices, so its output is random and has no exact value to prove"}
Girdi: $f_1, \dots, f_n$ terimleri ve $\nabla f_i$ için bir kural, bir $x_0$ başlangıç noktası, $\alpha_k$ adımları, bir $K$ adım sayısı ve bir rastgele indis kaynağı.
1. $x = x_0$ olsun
2. $k = 0, 1, \dots, K - 1$ için:
3. | $\{1, \dots, n\}$ kümesinden düzgün dağılımla $i$ çekin
4. | $x = x - \alpha_k \nabla f_i(x)$ olsun
5. $x$ döndürün
:::

`examples/C4/stochastic/` içindeki `SGD` fonksiyonunun döngü gövdesi şudur:

```go file=examples/C4/stochastic/stochastic.go region=sgd
i := r.Intn(p.N()) // one term, chosen uniformly and independently of the past
p.GradI(i, x, g)   // the stochastic gradient g = ∇f_i(x_k)
a := step(k)
for j := range x {
    x[j] -= a * g[j]
}
```

$x_k$ yinelemesi bir rastgele vektördür: $i_0, \dots, i_{k-1}$ indislerine bağlıdır ve başka hiçbir şeye bağlı değildir. $\mathbb{E} \lVert x_k - x^* \rVert^2$ beklenen hatasını ve $\mathbb{E} f(x_k) - f^*$ beklenen farkını inceleriz; bunlar bütün çalıştırmalar üzerinden ortalamalardır.

Bu ortalamalar da sonlu toplamlardır. İlk $k + 1$ indis bir $(i_0, \dots, i_k)$ dizisi oluşturur; bu dizinin olası $n^{k+1}$ değeri vardır, hepsinin olasılığı $n^{-k-1}$'dir ve $\mathbb{E}$ bu diziler üzerinden ortalamadır. $x_k$ ve $i_k$ içeren bir ifadenin ortalamasını hesaplamak için önce son indis $i_k$ üzerinden toplayabiliriz. Her sabit $i_0, \dots, i_{k-1}$ için $x_k$ noktası sabittir ve @prop:sgd-unbiased gereğince $\nabla f_{i_k}(x_k)$'nin $i_k$ üzerinden ortalaması $\nabla f(x_k)$'dir. Sonra öteki indisler üzerinden alınan ortalama şunu verir:
$$ \mathbb{E}\, \nabla f_{i_k}(x_k) = \mathbb{E}\, \nabla f(x_k) , \qquad \mathbb{E} \langle \nabla f_{i_k}(x_k), v_k \rangle = \mathbb{E} \langle \nabla f(x_k), v_k \rangle $$ {#eq:sgd-last-index}
Bu, yalnızca $i_0, \dots, i_{k-1}$ indislerine bağlı olan her $v_k$ vektörü için geçerlidir. P1'in dilinde bu bir koşullu beklenen değerdir ve bölümün sonundaki Bağlantı kısmı bu ilişkiyi kurar.

## Ortalama örneği

@sec:sgd-finite-sums kısmındaki ortalama örneğinde her şey hesaplanabilir. SGD'nin bir adımı $x_k$'yi $a_{i_k}$ sayısına doğru hareket ettirir:
$$ x_{k+1} = (1 - \alpha_k) x_k + \alpha_k a_{i_k} . $$

::: proposition prop:sgd-mean-example (n sayının ortalamasında SGD) {lean="none: the claim is about expected values over random index sequences, which needs probability that is long to set up in Lean"}
Ortalama örneğinde SGD'yi $x_0$ noktasından çalıştırın ve $e_0 = (x_0 - \bar a)^2$ olsun.

1. $\alpha_k = 1/(k + 1)$ adımlarıyla, $k \ge 1$ için $x_k$ yinelemesi o ana kadar çekilen sayıların $\frac1k (a_{i_0} + \dots + a_{i_{k-1}})$ ortalamasıdır ve $\mathbb{E} (x_k - \bar a)^2 = \sigma^2/k$ olur.
2. Sabit bir $0 < \alpha < 2$ adımıyla, her $k \ge 0$ için
$$ \mathbb{E} (x_k - \bar a)^2 = (1 - \alpha)^{2k} e_0 + F \big( 1 - (1 - \alpha)^{2k} \big) , \qquad F = \frac{\alpha \sigma^2}{2 - \alpha} . $$ {#eq:sgd-mean-floor}
:::

::: proof
Madde 1 için, ilk adımda $\alpha_0 = 1$'dir ve $x_0$ ne olursa olsun $x_1 = a_{i_0}$ verir. $x_k$, $k$ sayının ortalamasıysa $x_{k+1} = \frac{k}{k+1} x_k + \frac{1}{k+1} a_{i_k}$, $k + 1$ sayının ortalamasıdır. $a_{i_0}, a_{i_1}, \dots$ sayıları bağımsızdır ve her birinin ortalaması $\bar a$, varyansı $\sigma^2$'dir. Bağımsız rastgele değişkenlerin toplamının varyansı, varyanslarının toplamıdır (@thm:rvr-independent) ve $1/k$ çarpanı bunu $k^2$'ye böler (@prop:rvr-var-linear). Dolayısıyla bunlardan $k$ tanesinin ortalamasının varyansı $k \sigma^2/k^2 = \sigma^2/k$'dir.

Madde 2 için $d_k = x_k - \bar a$ ve $z_k = a_{i_k} - \bar a$ olsun. O zaman $d_{k+1} = (1 - \alpha) d_k + \alpha z_k$ ve
$$ d_{k+1}^2 = (1 - \alpha)^2 d_k^2 + 2 \alpha (1 - \alpha) d_k z_k + \alpha^2 z_k^2 . $$
Önce son indis $i_k$ üzerinden toplayın. $z_k$ sayısının ortalaması $0$, karesinin ortalaması $\sigma^2$'dir ve $d_k$, $i_k$'ye bağlı değildir. Dolayısıyla $\mathbb{E}\, d_k z_k = 0$ ve $\mathbb{E}\, d_{k+1}^2 = (1 - \alpha)^2 \mathbb{E}\, d_k^2 + \alpha^2 \sigma^2$ olur. $F$ sayısı bu yinelemeli bağıntının sabit noktasıdır, çünkü $(1 - (1 - \alpha)^2) F = \alpha (2 - \alpha) F = \alpha^2 \sigma^2$'dir. Böylece $\mathbb{E}\, d_{k+1}^2 - F = (1 - \alpha)^2 (\mathbb{E}\, d_k^2 - F)$ olur ve tümevarım @eq:sgd-mean-floor eşitliğini verir.
:::

@fig:sgd-mean içindeki resim, $[-1, 1]$ üzerindeki düzgün dağılımdan çekilen $1000$ sayı üzerinde iki çalıştırmayı gösterir. $\alpha_k = 1/(k + 1)$ ile ilk adım çekilen ilk sayıya sıçrar ve çalıştırma ondan sonra o ana kadarki ortalamayı izler. $\alpha = 0.1$ ile çalıştırma $x_0$'ı yaklaşık $30$ adımda unutur, sonra $\bar a$ çevresinde rastgele, $\sqrt{F} = 0.132$'ye yakın bir standart sapmayla hareket eder.

::: figure fig:sgd-mean {fig=c4-sgd-mean width=1}
$\bar a = -0.0362$ ve $\sigma^2 = 0.329$ olan $1000$ sayının ortalamasında, $x_0 = 3$ noktasından ve iki çalıştırmada da aynı rastgele indislerle SGD. $\alpha_k = 1/(k + 1)$ adımlarıyla $x_k$, çekilen ilk $k$ sayının ortalamasıdır ve $x_{100} = -0.0211$ olur. $\alpha = 0.1$ sabit adımıyla çalıştırma $\bar a$ çevresinde hareket eder ve yerleşmez. Kesikli çizgiler, @eq:sgd-mean-floor içindeki $F = 0.0173$ gürültü tabanı için $\bar a \pm \sqrt{F}$ düzeylerini işaretler.
:::

## İki evre

@eq:sgd-mean-floor formülünün iki kısmı vardır. $(1 - \alpha)^{2k} e_0$ kısmı, $\alpha$ adımlı gradyan inişinin yapacağı şeydir: $f$ için $L = \mu = 1$'dir ve her kesin adım $x - \bar a$'yı $1 - \alpha$ ile çarpar. $F$ kısmı gürültünün bedelidir. Bu bir tabandır: hata $0$'a değil $F$'ye yakınsar. Dolayısıyla sabit adımlı bir çalıştırmanın iki evresi vardır. Birincisinde hata gradyan inişinin doğrusal hızıyla düşer. İkincisinde $F$'nin yakınında kalır.

İki evreyi de adım belirler. $F = \alpha \sigma^2/(2 - \alpha)$ tabanı yaklaşık $\alpha \sigma^2/2$'dir, yani $\alpha$ ile orantılıdır. Birinci evre $(1 - \alpha)^{2k} e_0 = F$ olduğunda, yaklaşık $\log(e_0/F)/(2\alpha)$ adımdan sonra biter. @fig:sgd-two-phases içindeki resim bunu üç adım uzunluğu için gösterir. On kat küçük bir adım on kat alçak bir taban verir ve ona ulaşmak on kattan daha uzun sürer, çünkü $\log(e_0/F)$ de büyür (@exr:sgd-floor).

::: figure fig:sgd-two-phases {fig=c4-sgd-two-phases width=1}
@fig:sgd-mean içindeki ortalama örneğinde, $e_0 = 9.22$'den başlayan SGD'nin $\mathbb{E}(x_k - \bar a)^2$ ortalama kare hatası, logaritmik ölçeklerde $k$'ye karşı. Düz çizgili eğriler $\alpha = 0.1$, $0.01$ ve $0.001$ sabit adımları için @eq:sgd-mean-floor formülüdür, noktalar ise $1000$ çalıştırma üzerinden ortalamalardır. Her eğri önce gradyan inişi gibi düşer, sonra $F$ tabanında (noktalı) durur. Kesikli çizgi, $1/(k + 1)$ adımlarının hatası olan $\sigma^2/k$'dir; her tabana sabit adımdan biraz önce ulaşır.
:::

$1/(k + 1)$ adımları her sabit adımdan daha iyidir. Bunların $\sigma^2/k$ hatası $0$'a yakınsar ve $k$ numaralı adımda, $\alpha = 1/k$ sabit adımının $\alpha \sigma^2/2$ tabanının yaklaşık iki katıdır. $k$ ile azalan bir adım, bütün sabit adımların tabanlarından geçerek ilerler.

Adımlar ne kadar hızlı azalabilir? Robbins ve Monro bunu 1951'de, gürültüyle gözlenen bir fonksiyonun kökü için yanıtladı [@robbins1951].

::: definition def:sgd-robbins-monro (Robbins-Monro koşulları)
$\alpha_k > 0$ adımları için aşağıdaki iki koşula **Robbins-Monro koşulları** (Robbins-Monro conditions) denir:
$$ \sum_{k=0}^\infty \alpha_k = \infty \quad \text{ve} \quad \sum_{k=0}^\infty \alpha_k^2 < \infty . $$ {#eq:sgd-robbins-monro}
:::

::: lean def:sgd-robbins-monro
:::

Birinci koşul yinelemelerin istenen uzaklığa gidebilmesini sağlar, böylece başlangıç unutulur: ortalama örneğinde $\prod_k (1 - \alpha_k)^2 \to 0$ olur. İkincisi toplam gürültüyü sonlu tutar: gürültü $k$ numaralı adımda hataya $\alpha_k^2 \sigma^2$ ekler. Robbins ve Monro, yöntemlerinin @eq:sgd-robbins-monro koşulları ve fonksiyon üzerindeki sınırlar altında karesel ortalamada yakınsadığını ispatladı. Ortalama örneğinde bu, @prop:sgd-mean-example ispatındaki yinelemeli bağıntıdan çıkar ve @exr:sgd-robbins-monro-paper bunu ister.

::: check chk:sgd-method
$0, 1, 5$ sayılarıyla ortalama örneğini, $x_0 = 10$ başlangıç noktasını ve $5, 0, 5$ sayılarını çeken $3, 1, 3$ indislerini alın. $x_1, x_2, x_3$ değerlerini $\alpha_k = 1/(k + 1)$ adımlarıyla ve $\alpha = \frac12$ sabit adımıyla hesaplayın. Hangi çalıştırma $\bar a = 2$'ye daha yakın biter? $\alpha = \frac12$ için $F$ tabanını hesaplayın.
:::
