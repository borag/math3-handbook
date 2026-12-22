---
title: "$C_0(X)$'in duali ve zayıf yakınsama"
source: content/N6-measure/12-riesz-representation/06-rmk-dual.md
source_hash: "d20c92eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürekli bir $f : X \to \mathbb{R}$ fonksiyonunda her $\varepsilon > 0$ için $\{|f| \ge \varepsilon\}$ kümesi kompakt ise $f$ sonsuzda sıfıra gider. Bu fonksiyonlar, $\lVert f \rVert_X$ düzgün normuyla birlikte $C_0(X)$ uzayını oluşturur. $\mathbb{R}$ üzerinde $e^{-x^2}$ fonksiyonu $C_0(\mathbb{R})$ içindedir ama $C_c(\mathbb{R})$ içinde değildir. $1$ sabit fonksiyonu ikisinde de değildir. $C_0(X)$ içindeki fonksiyonların bir düzgün limiti $C_0(X)$ içindedir: $\lVert f - g \rVert_X < \varepsilon/2$ ise $\{|f| \ge \varepsilon\}$ kümesi, kompakt $\{|g| \ge \varepsilon/2\}$ kümesinin kapalı bir alt kümesidir.

$C_c(X)$, $C_0(X)$ içinde yoğundur. $f \in C_0(X)$ ve $\varepsilon > 0$ olsun ve $\{|f| \ge \varepsilon\} \prec \varphi$ olacak şekilde bir $\varphi$ alalım. O zaman $\varphi f \in C_c(X)$ olur ve her noktada $|f - \varphi f| = (1 - \varphi) |f| < \varepsilon$ olur.

$C_0(X)$ üzerinde sınırlı bir doğrusal fonksiyonel, bir $M$ için $|\Lambda f| \le M \lVert f \rVert_X$ koşulunu sağlayan doğrusal bir $\Lambda$ dönüşümüdür. Böyle $M$ değerlerinin en küçüğü $\Lambda$'nın $\lVert \Lambda \rVert$ normudur. İşaretli ölçülere göre integraller bu tür dönüşümler verir. $\mathcal{B}(X)$ üzerinde, Jordan ayrışımı $\nu = \nu^+ - \nu^-$ olan bir $\nu$ işaretli ölçüsü (@def:radn-signed) için $\int f \, d\nu = \int f \, d\nu^+ - \int f \, d\nu^-$ olsun. Toplam değişimi $|\nu| = \nu^+ + \nu^-$ bir Radon ölçüsü ise $\nu$'ye işaretli Radon ölçüsü deriz.

::: theorem thm:rmk-dual ($C_0(X)$'in duali)
$X$ üzerinde bir $\nu$ işaretli Radon ölçüsü için $\Lambda_\nu f = \int f \, d\nu$ dönüşümü, $C_0(X)$ üzerinde $\lVert \Lambda_\nu \rVert = |\nu|(X)$ olan sınırlı bir doğrusal fonksiyoneldir. $C_0(X)$ üzerindeki her sınırlı doğrusal fonksiyonel, tek bir $\nu$ işaretli Radon ölçüsü için $\Lambda_\nu$ biçimindedir.
:::

Teoremi pozitif fonksiyoneller, yani $f \ge 0$ için $\Lambda f \ge 0$ olanlar için ispatlıyoruz. $C_0(X)$ üzerinde pozitif bir fonksiyonel sınırlıdır ve ölçüsü, $\lVert \Lambda \rVert = \mu(X)$ olan sonlu bir $\mu$ Radon ölçüsüdür.

::: proof
$\Lambda$, $C_0(X)$ üzerinde pozitif olsun. $\Lambda f$ değerinin, $\lVert f \rVert_X \le 1$ olan $f \ge 0$ fonksiyonları üzerinde sınırlı olmadığını varsayalım. O zaman $\Lambda f_n \ge 4^n$ olan böyle $f_n$ fonksiyonları vardır. $g = \sum_n 2^{-n} f_n$ serisi düzgün yakınsar, bu yüzden $g \in C_0(X)$ olur ve $g \ge 2^{-n} f_n$ eşitsizliği her $n$ için $\Lambda g \ge 2^n$ verir, ki bu olanaksızdır. Demek ki bu $f$ fonksiyonları için $\Lambda f \le M$ olur ve her $f$ için $|\Lambda f| \le \Lambda f^+ + \Lambda f^- \le 2M \lVert f \rVert_X$ olur.

$C_c(X)$ üzerinde fonksiyonel pozitiftir, bu yüzden @thm:rmk-riesz, $f \in C_c(X)$ için $\Lambda f = \int f \, d\mu$ olan bir $\mu$ Radon ölçüsü verir. O zaman $\mu(X) = \sup \{\Lambda f : f \prec X\} \le \lVert \Lambda \rVert$ olur. Yani $\mu$ sonludur ve $f \in C_0(X)$ için $|\int f \, d\mu| \le \mu(X) \lVert f \rVert_X$ olur. $\Lambda$ ve $f \mapsto \int f \, d\mu$ sınırlı fonksiyonelleri yoğun $C_c(X)$ kümesinde eşittir, bu yüzden $C_0(X)$ üzerinde de eşittir ve $\lVert \Lambda \rVert \le \mu(X)$ olur. Böyle ikinci bir ölçü de $\Lambda$'yı $C_c(X)$ üzerinde temsil eder, bu yüzden @thm:rmk-riesz gereğince $\mu$'ye eşittir.
:::

Genel bir $\Lambda$, pozitif $\Lambda^\pm$ ile $\Lambda = \Lambda^+ - \Lambda^-$ biçiminde ayrışır [@folland1999, Lemma 7.16]. $f \ge 0$ için $\Lambda^+ f = \sup \{\Lambda g : 0 \le g \le f\}$ olsun, genel $f$ için $\Lambda^+ f = \Lambda^+ f^+ - \Lambda^+ f^-$ olsun ve $\Lambda^- = \Lambda^+ - \Lambda$ olsun. $\Lambda^\pm$ fonksiyonellerinin $\mu^\pm$ ölçüleri $\nu = \mu^+ - \mu^-$ ölçüsünü verir. Aslında $\nu \mapsto \Lambda_\nu$ dönüşümü, $C_0(X)$ üzerindeki sınırlı doğrusal fonksiyonellerin uzayına örten bir izometridir, bu yüzden $\nu$ tektir [@folland1999, Teorem 7.17].

## Zayıf yakınsama

Teorem, sonlu Radon ölçülerini pozitif fonksiyonellerle özdeşleştirir. Bu yüzden sürekli fonksiyonların integralleri birbirine yakınsa, ölçülere yakın diyebiliriz.

::: definition def:rmk-weak-convergence (Zayıf yakınsama)
$\mu$ ve $\mu_1, \mu_2, \dots$, $X$ üzerinde sonlu Radon ölçüleri olsun. Sınırlı her sürekli $f : X \to \mathbb{R}$ için $\int f \, d\mu_n \to \int f \, d\mu$ ise $\mu_n$ dizisi $\mu$'ye **zayıf yakınsar** (converges weakly).
:::

Yalnızca $f \in C_c(X)$ ile test edersek yakınsamaya belirsiz yakınsama (vague convergence) denir. Belirsiz yakınsama, kütlenin sonsuza kaçmasına izin verir: $\mathbb{R}$ üzerinde $\delta_n$ dizisi $0$'a belirsiz yakınsar ama zayıf yakınsamaz (@exr:rmk-dirac-limit). Riemann toplamları, sonlu sayıda atomu olan ölçülere göre integrallerdir.

::: proposition prop:rmk-riemann-sums (Ölçü olarak Riemann toplamları)
$[0, 1]$ üzerinde $\mu_n = \frac1n (\delta_{1/n} + \delta_{2/n} + \dots + \delta_{n/n})$ olsun. $[0, 1]$ üzerinde $|f(x) - f(y)| \le L |x - y|$ ise şu eşitsizlik sağlanır:
$$ \Big| \int f \, d\mu_n - \int_0^1 f \, dx \Big| \le \frac{L}{2n} . $$
$\mu_n$ ölçüleri, $[0, 1]$ üzerindeki Lebesgue ölçüsüne zayıf yakınsar.
:::

::: proof
Fark $\sum_{k=1}^{n} \int_{(k-1)/n}^{k/n} (f(k/n) - f(x)) \, dx$ toplamıdır. Her terim mutlak değerce en çok $\int_{(k-1)/n}^{k/n} L (k/n - x) \, dx = L/(2n^2)$ kadardır ve $n$ terim vardır. Şimdi $f$ sürekli ve $\varepsilon > 0$ olsun. $f$ düzgün süreklidir, bu yüzden $j/N$ noktalarında $f$ ile aynı değeri alan ve bu noktalar arasında doğrusal olan $g$ fonksiyonu, yeterince büyük bir $N$ için $\lVert f - g \rVert_X < \varepsilon$ koşulunu sağlar. $g$, bir $L$ sabitiyle Lipschitz'tir, bu yüzden $f$ için fark $2 \varepsilon + L/(2n)$ değerinden küçüktür.
:::

::: algorithm alg:rmk-weak (Bir Riemann toplamının ölçüsüne göre integral)
1. girdi: $[0, 1]$ üzerinde bir $f$ fonksiyonu ve $n \ge 1$
2. $s = 0$ olsun
3. $k = 1, \dots, n$ için:
4. | $f(k/n)$ değerini $s$'ye ekleyin
5. $s/n$ döndürün
:::

```go file=examples/N6/riesz/riesz.go region=weak
s := 0.0
for k := 1; k <= n; k++ {
    s += f(float64(k) / float64(n))
}
return s / float64(n)
```

@fig:rmk-weak içindeki resim ölçüleri ve hataları gösterir. $f(x) = x^2$ için $L = 2$ alınca hata $\frac1{2n} + \frac1{6n^2}$ olur ve bu, sınırın yaklaşık yarısıdır. $f(x) = \sin \pi x$ için hata $\pi/(6n^2)$ civarındadır, çünkü $f(0) = f(1)$ olduğundan toplam yamuk kuralına eşit olur.

::: figure fig:rmk-weak {fig=n6-rmk-weak width=0.95}
Solda: @prop:rmk-riemann-sums önermesindeki $\mu_4$, $\mu_8$ ve $\mu_{16}$ ölçüleri, $k/n$ noktalarında çubuklar olarak. Sağda: $x^2$ ve $\sin \pi x$ için, $n = 4, 8, \dots, 1024$ değerlerinde $|\int f \, d\mu_n - \int_0^1 f \, dx|$ hataları, logaritmik eksenlerde; noktalı çizgiler $\frac1{2n}$ ve $\pi/(6n^2)$ eğrileridir.
:::

Zayıf yakınsama her Borel kümesinde yakınsama vermez. Her $\mu_n$ rasyonel noktalarda yaşar, bu yüzden her $n$ için $\mu_n(\mathbb{Q} \cap [0, 1]) = 1$ olur, oysa limit bu kümeye $0$ ölçüsü verir.

::: check chk:rmk-dual
1. $f(x) = 1/(1 + x^2)$ fonksiyonu $C_0(\mathbb{R})$ içinde midir? Ya $\sin x$?
2. $C_0(\mathbb{R})$ üzerinde $\Lambda f = 2 f(0)$ olsun. Ölçüsünü ve $\lVert \Lambda \rVert$ değerini bulun.
3. $\mathbb{R}$ üzerinde $\frac12 (\delta_{-1/n} + \delta_{1/n})$ dizisinin zayıf limitini bulun.
:::
