---
title: Eşitsizlikler
source: content/P3-probability-theory/02-expectation-integral/02-pexp-inequalities.md
source_hash: "9cbfc5c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ortalama tek bir sayıdır ve büyük değerlerin olasılıklarını kontrol eder. Bu kısım, bunu yapan eşitsizlikleri ve momentler arasındaki eşitsizlikleri bir araya getirir. Her eşitsizliğin keskin olduğu bir durum da verilir, böylece eşitsizliğin genel olarak iyileştirilemeyeceğini görebilirsiniz.

::: example ex:pexp-sharp-cases (Markov ve Chebyshev ne zaman keskindir)
$a > 0$ ve $0 < m \le a$ seçin. $X$, $a$ değerini $m/a$ olasılıkla, $0$ değerini de diğer durumda alsın. O zaman $\mathbb{E}[X] = m$ ve $\mathbb{P}(X \ge a) = m/a = \mathbb{E}[X]/a$ olur, yani Markov sınırı bir eşitliktir. Chebyshev için $k \ge 1$ seçin ve $Y$, $\pm k$ değerlerini her biri $\frac{1}{2k^2}$ olasılıkla, $0$ değerini de diğer durumda alsın. O zaman $\mathbb{E}[Y] = 0$, $\operatorname{Var}(Y) = 1$ ve $\mathbb{P}(|Y| \ge k) = 1/k^2$ olur, bu da sınırın kendisidir. Her iki durumda da değişken bütün kütlesini $0$ noktasına ve eşik değerine koyar.
:::

## Markov, Chebyshev ve Jensen

P1'in Markov eşitsizliği (@thm:markov-inequality) her $X \ge 0$ rastgele değişkeni için geçerlidir ve N6 bunu @prop:lint-markov olarak ispatlar: $a > 0$ için
$$ \mathbb{P}(X \ge a) \le \frac{\mathbb{E}[X]}{a} . $$ {#eq:pexp-markov}
İspat tek satırdır: $a \mathbf{1}\{X \ge a\} \le X$ ve beklenen değer sırayı korur. Bunu, $\varphi(a) > 0$ olan azalmayan bir $\varphi \ge 0$ için $\varphi(|X|)$ üzerine uygulayın. O zaman $\mathbb{P}(|X| \ge a) \le \mathbb{E}[\varphi(|X|)] / \varphi(a)$ olur. $\varphi(x) = x^2$ alıp $X$ yerine $X - \mathbb{E}[X]$ koyarsanız Chebyshev eşitsizliğini (@thm:chebyshev-inequality) elde edersiniz. $\varphi(x) = e^{\theta x}$ alırsanız P1'in Chernoff sınırı çıkar. Bölüm 8 bu sınırı keskin hâle getirir.

P1'in Jensen eşitsizliği (@thm:jensen), dışbükey bir $\varphi$ ve integrallenebilir bir $X$ için $\varphi(\mathbb{E}[X]) \le \mathbb{E}[\varphi(X)]$ olduğunu söyler. N6 bunu her olasılık ölçüsü için @prop:lsp-jensen olarak, $\varphi$'nin $\mathbb{E}[X]$ noktasındaki bir destek doğrusuyla ispatlar. $\varphi$ kesin dışbükey ise eşitlik yalnızca $X$ hemen hemen kesin olarak sabit olduğunda geçerlidir. Örneğin $(\mathbb{E}[X])^2 \le \mathbb{E}[X^2]$ olur, eşitlik yalnızca sabit değişken için geçerlidir ve aradaki fark varyanstır.

## Hölder ve Lyapunov

$1 < p < \infty$ olsun ve $q$, $\frac1p + \frac1q = 1$ olacak şekilde eşlenik üs olsun. Hölder eşitsizliği (N6, @thm:lsp-holder) rastgele değişkenler için şöyledir:
$$ \mathbb{E}|XY| \le \big(\mathbb{E}|X|^p\big)^{1/p} \big(\mathbb{E}|Y|^q\big)^{1/q} . $$ {#eq:pexp-holder}
$p = q = 2$ için bu, $\mathbb{E}|XY| \le \sqrt{\mathbb{E}[X^2] \, \mathbb{E}[Y^2]}$ olan Cauchy-Schwarz eşitsizliğidir. Bir olasılık uzayında $Y = 1$ alabiliriz. O zaman Hölder eşitsizliği tek bir değişkenin momentlerini karşılaştırır. Bu, **Lyapunov eşitsizliği**ni (Lyapunov's inequality) verir.

::: proposition prop:pexp-lyapunov (Lyapunov eşitsizliği)
$X$ bir rastgele değişken ve $0 < p < q < \infty$ olsun. O zaman $[0, \infty]$ içinde şu eşitsizlik geçerlidir:
$$ \big(\mathbb{E}|X|^p\big)^{1/p} \le \big(\mathbb{E}|X|^q\big)^{1/q} , $$
Yani $p \mapsto (\mathbb{E}|X|^p)^{1/p}$ azalmayan bir fonksiyondur ve $q$ mertebesinde sonlu momenti olan bir rastgele değişkenin, $p < q$ olan her mertebede de sonlu momenti vardır.
:::

::: proof
$r = q/p > 1$ alın ve @eq:pexp-holder eşitsizliğini $r$ üssüyle $|X|^p$ ve $1$ değişkenlerine uygulayın:
$$ \mathbb{E}|X|^p = \mathbb{E}\big[|X|^p \cdot 1\big] \le \big(\mathbb{E}|X|^{pr}\big)^{1/r} \big(\mathbb{E}[1]\big)^{1 - 1/r} = \big(\mathbb{E}|X|^q\big)^{p/q} . $$
İki tarafın da $1/p$ kuvvetini alın. $\mathbb{E}|X|^q = \infty$ ise ispatlanacak bir şey yoktur.
:::

@fig:pexp-lyapunov içindeki resim, üç dağılım için $p \mapsto (\mathbb{E}|X|^p)^{1/p}$ fonksiyonunu gama fonksiyonundan gelen kesin değerlerle gösterir. Her dağılımdan $400\,000$ çekilişle ve $3$ tohumuyla yapılan bir simülasyon şu değerleri verir. Kesin değerler parantez içindedir:

| $p$ | $[0, 1]$ üzerinde düzgün | üstel | standart normal |
| --- | --- | --- | --- |
| $0.5$ | $0.4448$ ($0.4444$) | $0.7852$ ($0.7854$) | $0.6785$ ($0.6760$) |
| $1$ | $0.5005$ ($0.5000$) | $0.9998$ ($1.0000$) | $0.8005$ ($0.7979$) |
| $2$ | $0.5779$ ($0.5774$) | $1.4140$ ($1.4142$) | $1.0028$ ($1.0000$) |
| $4$ | $0.6692$ ($0.6687$) | $2.2151$ ($2.2134$) | $1.3190$ ($1.3161$) |

Her sütun, önermenin söylediği gibi artar. Düzgün dağılımda değerler, değişkenin en büyük değeri olan $1$'e yakınsar. Üstel dağılımda değerler kabaca $p/e$ gibi sınırsızca büyür, çünkü bu dağılımın en büyük değeri yoktur.

::: figure fig:pexp-lyapunov {fig=p3-pexp-lyapunov width=0.8}
$[0, 1]$ üzerindeki düzgün dağılım, standart normal dağılım ve ortalaması $1$ olan üstel dağılım için $p$'ye karşı $(\mathbb{E}|X|^p)^{1/p}$ normları. Her eğri azalmayandır. Noktalar, düzgün dağılımın $\frac12$ olan beklenen değerini, normal dağılımın $1$ olan standart sapmasını ve üstel dağılımın $1$ olan beklenen değerini gösterir.
:::

::: pitfall pit:pexp-lyapunov-needs-probability (Lyapunov eşitsizliği sonlu bir ölçü ister)
İspat $\mathbb{E}[1] = 1$ eşitliğini kullandı. Lebesgue ölçüsüyle donatılmış doğruda böyle bir eşitsizlik yoktur. $[1, \infty)$ üzerindeki $f(x) = 1/x$ fonksiyonu için $\int f^2 < \infty$ ve $\int f = \infty$ olur, yani fonksiyon $L^2$ içindedir ama $L^1$ içinde değildir. $p < q$ için $L^q \subseteq L^p$ kapsamaları bir olasılık uzayında geçerlidir (N6, @prop:lsp-inclusions), doğruda ise geçerli değildir.
:::

## Kuyruk formülü

P1, yoğunluğu olan bir $X \ge 0$ değişkeni için $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt$ eşitliğini ve $\{0, 1, 2, \ldots\}$ içinde değer alan bir değişken için toplam biçimini ispatladı (@prop:tail-formula). Tonelli teoremiyle formül her $X \ge 0$ için geçerlidir ve N6 bunu @prop:fub-tail-formula olarak ispatlar. İspat, $X$'i göstergelerin bir integrali olarak yazar: $X(\omega) = \int_0^\infty \mathbf{1}\{X(\omega) > t\} \, dt$. Sonra iki integralin sırasını değiştirir:
$$ \mathbb{E}[X] = \mathbb{E} \int_0^\infty \mathbf{1}\{X > t\} \, dt = \int_0^\infty \mathbb{P}(X > t) \, dt . $$ {#eq:pexp-tail}
Aynı yolla $p > 0$ için $\mathbb{E}[X^p] = \int_0^\infty p t^{p - 1} \, \mathbb{P}(X > t) \, dt$ olur. @fig:pexp-tail-formula içindeki resim formülü bir alan olarak gösterir. Beklenen değer, dağılım fonksiyonu ile $1$ düzeyi arasında kalan alandır.

::: figure fig:pexp-tail-formula {fig=p3-pexp-tail-formula width=1.0 panels=2}
Beklenen değer, $F$ dağılım fonksiyonunun üstünde ve $1$ düzeyinin altında kalan alan olarak. (a) Hilesiz bir zar: $k = 0, \ldots, 5$ için yükseklikleri $\mathbb{P}(X > k) = 1, \frac56, \ldots, \frac16$ olan altı şerit, toplam alan $3.5$. (b) Beklenen değeri $1$ olan üstel dağılım: $e^{-t}$ eğrisinin altındaki alan, yani $1$.
:::

Formül her dağılım için geçerlidir, dolayısıyla bir örneklemin ampirik dağılımı için de geçerlidir. O zaman bir programın test edebileceği bir özdeşliktir. Örneklemin $t$'nin üstünde kalan oranının integrali, sıralanmış örneklem üzerinde bir toplamdır ve örneklem ortalamasına eşittir.

```go file=examples/P3/integrability/integrability.go region=tail
a := append([]float64(nil), xs...)
sort.Float64s(a)
n := float64(len(a))
s, prev := 0.0, 0.0
for i, x := range a {
    s += (x - prev) * (n - float64(i)) / n // n - i points lie above t in (prev, x)
    prev = x
}
return s
```

Başarı olasılığı $\frac14$ olan geometrik dağılımdan $100\,000$ çekiliş ve $4$ tohumuyla, örneklem ortalaması ve kuyruk integrali ikisi de $3.9935$ çıkar. Kesin beklenen değer $4$'tür.

::: check chk:pexp-inequalities
1. $X$, beklenen değeri $1$ olan üstel bir değişken olsun. $\mathbb{P}(X \ge 3)$ değerini Markov sınırıyla ve $\mathbb{P}(|X - 1| \ge 2)$ için Chebyshev sınırıyla karşılaştırın.
2. Lyapunov eşitsizliğini kullanarak $\mathbb{E}|X| \le \sqrt{\mathbb{E}[X^2]}$ olduğunu gösterin.
3. $X$, $\{1, 2, 3\}$ üzerinde düzgün olsun. $\sum_{k \ge 0} \mathbb{P}(X > k)$ değerini hesaplayın.
:::
