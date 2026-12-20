---
title: Sonlu boyut
source: content/N7-functional-analysis/01-banach-spaces/03-bsp-finite-dim.md
source_hash: "7165e87a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu boyutta norm seçimi pek önemli değildir. N3 bunu ispatladı ve bu kısım sonuçları bir araya getiriyor, çünkü kitabın geri kalanı bunları sık sık kullanır.

Sonlu boyutlu bir uzaydaki bütün normlar [[equivalent-norms|denk]] normlardır (@prop:nsp-norms-equivalent): iki norm için $a \lVert x \rVert \le \lVert x \rVert' \le b \lVert x \rVert$ olacak şekilde $a, b > 0$ sabitleri vardır. N2 bunu $\mathbb{R}^n$ üzerinde ispatladı. Dolayısıyla sonlu boyutlu bir normlu uzay tamdır, herhangi bir normlu uzayın sonlu boyutlu bir alt uzayı kapalıdır ve sonlu boyutlu bir uzaydan çıkan her doğrusal dönüşüm sınırlıdır (@cor:nsp-finite-dim). $\mathbb{R}^n$ üzerinde $\lVert x \rVert_\infty \le \lVert x \rVert_2 \le \lVert x \rVert_1 \le n \lVert x \rVert_\infty$ eşitsizlikleri sabitleri doğrudan verir.

::: example ex:bsp-quadratics (İkinci dereceden polinomlarda iki norm)
$P_2$, $p(x) = a_0 + a_1 x + a_2 x^2$ polinomlarının uzayı olsun. Bu uzayda $[0, 1]$ üzerindeki $\lVert p \rVert_\infty$ sup normunu ve $N(p) = \max(|a_0|, |a_1|, |a_2|)$ normunu alın. Uzayın boyutu $3$'tür, dolayısıyla iki norm denktir. Burada en iyi sabitleri buluyoruz. $x \in [0, 1]$ için $|p(x)| \le |a_0| + |a_1| + |a_2| \le 3 N(p)$ olur ve $p = 1 + x + x^2$ için $x = 1$ noktasında eşitlik sağlanır. Öbür yön için katsayıları $0$, $\frac12$ ve $1$ noktalarındaki değerlerle yazın:
$$ a_0 = p(0) , \qquad a_1 = -3 p(0) + 4 p(\tfrac12) - p(1) , \qquad a_2 = 2 p(0) - 4 p(\tfrac12) + 2 p(1) . $$
Her değerin mutlak değeri en fazla $\lVert p \rVert_\infty$ olduğundan $N(p) \le 8 \lVert p \rVert_\infty$ çıkar. $q(x) = 1 - 8 x (1 - x) = 1 - 8x + 8x^2$ polinomunun $0$, $\frac12$, $1$ noktalarındaki değerleri $1$, $-1$, $1$'dir. $[0, 1]$ üzerinde $0 \le 8 x (1 - x) \le 2$ olduğundan $\lVert q \rVert_\infty = 1$ olur, oysa $N(q) = 8$'dir. Böylece şu elde edilir:
$$ \tfrac18 N(p) \le \lVert p \rVert_\infty \le 3 N(p) \quad \text{şu değerlerin her biri için: } p \in P_2 , $$
ve iki sabitten hiçbiri iyileştirilemez. Bütün polinomların uzayında, $N(p)$ bir katsayının en büyük mutlak değeri olmak üzere, iki norm denk değildir. $(1 - x)^n$ polinomunun $[0, 1]$ üzerindeki sup normu $1$'dir. $n + 1$ tane $\binom{n}{k}$ katsayısının toplamı $2^n$ olduğundan, en büyük katsayısı olan $\binom{n}{\lfloor n/2 \rfloor}$ en az $2^n/(n + 1)$'dir.
:::

Sonsuz boyutta bu önermelerin her biri bozulur. Sup normlu $c_{00}$ üzerinde $f(x) = \sum_k k x_k$ doğrusal fonksiyoneli için $f(e_k) = k$ ve $\lVert e_k \rVert_\infty = 1$ olduğundan fonksiyonel sınırlı değildir. $c_{00}$ üzerindeki $\lVert \cdot \rVert_1$ ve $\lVert \cdot \rVert_\infty$ normları denk değildir, çünkü $x = e_1 + \dots + e_n$ için $\lVert x \rVert_1 = n$ ve $\lVert x \rVert_\infty = 1$ olur. Ayrıca $c_{00}$, $c_0$ uzayının kapalı olmayan bir alt uzayıdır.

## Riesz lemması

$M$, $X$ uzayının $M \ne X$ olan kapalı bir alt uzayı olsun ve $0 < \theta < 1$ alalım. Riesz lemması, $M$'ye uzaklığı en az $\theta$ olan bir birim vektör verir (@thm:nsp-riesz-lemma). @fig:bsp-riesz-lemma içindeki resim, lemmayı $\lVert (a, b) \rVert_1 = |a| + |b|$ normlu düzlemde ve $(2, 1)$ noktasından geçen $M$ doğrusuyla gösteriyor. $(a, b)$ noktasının $M$'ye uzaklığı, $|a - 2t| + |b - t|$ ifadesinin en küçük değeridir. $t$'nin bu dışbükey fonksiyonunun köşeleri $t = a/2$ ve $t = b$ noktalarındadır, bu yüzden uzaklık $|a - 2b|/2$ olur.

::: figure fig:bsp-riesz-lemma {fig=n7-bsp-riesz-lemma width=0.5}
$\lVert (a, b) \rVert_1 = |a| + |b|$ normunun birim küresi ve $(2, 1)$ noktasından geçen $M$ doğrusu. Boyalı şerit, $M$'ye uzaklığı $\theta = 0.9$'dan küçük olan noktaları içerir. Kürenin kalın yayları şeridin dışında kalır. $x = (0, 1)$ ve $-x$ birim vektörlerinin $M$'ye uzaklığı $1$'dir.
:::

Resimdeki kalın yaylar, lemmanın $\theta = 0.9$ için izin verdiği birim vektörlerdir. Sonlu boyutta birim küre kompakttır, bu yüzden $x = (0, 1)$'in gösterdiği gibi uzaklığı tam $1$ olan bir birim vektör vardır. Sonsuz boyutta lemma kompakt yuvar teoremini verir: kapalı birim yuvar ancak ve ancak boyut sonlu ise kompakttır (@cor:nsp-compact-ball). $p < \infty$ olan $\ell^p$ uzayında bu doğrudan görülür: $n \ne m$ için $\lVert e_n - e_m \rVert_p = 2^{1/p}$ olur, dolayısıyla bu birim vektörlerin yakınsak bir alt dizisi yoktur.

::: example ex:bsp-hats-ball ($C[0, 1]$ içinde şapkalar)
$n \ge 1$ için $f_n$, $[2^{-n}, 2^{1-n}]$ dışında $0$, bu aralığın orta noktasında $1$ olan ve her yarısında doğrusal olan fonksiyon olsun. Her $f_n$, $C[0, 1]$ uzayının bir birim vektörüdür. $n \ne m$ için iki aralık en fazla bir uç noktada kesişir ve orada iki fonksiyon da $0$'dır, dolayısıyla $\lVert f_n - f_m \rVert_\infty = 1$ olur. Hiçbir alt dizi bir Cauchy dizisi değildir, bu yüzden $C[0, 1]$ uzayının kapalı birim yuvarı kompakt değildir. Her $x$ noktasında, büyük her $n$ için $f_n(x) = 0$ olur. Yani $f_n \to 0$ her noktada sağlanır ama normda sağlanmaz.
:::

Sonsuz boyutta lemma $\theta = 1$ için bozulabilir; bir sonraki örnek bunu gösteriyor.

::: example ex:bsp-riesz-sharp (Uzaklığı $1$ olan birim vektör yok)
$X = \{ f \in C[0, 1] : f(0) = 0 \}$ sup normuyla verilsin ve $\varphi(f) = \int_0^1 f$ olsun. O zaman $|\varphi(f)| \le \lVert f \rVert_\infty$ olur, yani $\varphi$ sınırlıdır ve çekirdeği olan $M$, $M \ne X$ olan kapalı bir alt uzaydır. $f \in X$ noktasının $M$'ye uzaklığı $|\varphi(f)|$'dir.

1. $m \in M$ için $|\varphi(f)| = |\varphi(f - m)| \le \lVert f - m \rVert_\infty$ olur.
2. $h_n(x) = \min(n x, 1)$ olsun. O zaman $h_n \in X$, $\lVert h_n \rVert_\infty = 1$ ve $\varphi(h_n) = 1 - \frac1{2n}$ olur. $m = f - (\varphi(f)/\varphi(h_n)) \, h_n$ fonksiyonu $M$ içindedir ve $\lVert f - m \rVert_\infty = |\varphi(f)|/(1 - \frac1{2n})$ olur. $n \to \infty$ yapın.

Şimdi $f \in X$ bir birim vektör olsun. $f(0) = 0$ olduğundan, $[0, \eta]$ üzerinde $|f| \le \frac12$ olan bir $\eta > 0$ vardır. Böylece $|\varphi(f)| \le \int_0^1 |f| \le 1 - \frac{\eta}2 < 1$ olur. $X$'in her birim vektörünün $M$'ye uzaklığı $1$'den küçüktür. Her $\theta < 1$ için, $1 - \frac1{2n} \ge \theta$ olan $h_n$ birim vektörünün uzaklığı, lemmanın söylediği gibi, en az $\theta$'dır.
:::

## Sayılabilir Hamel tabanı yoktur

Bir [[hamel-basis|Hamel tabanı]], her vektörü sonlu bir doğrusal bileşim olarak tek bir biçimde yazar. Sonsuz boyutlu bir Banach uzayında bir Hamel tabanı hiçbir zaman sayılabilir değildir (@exr:baire-hamel). İspat Baire kategori teoremini kullanır: $e_1, e_2, \ldots$ bir Hamel tabanı olsaydı uzay, $e_1, \dots, e_n$ vektörlerinin kapalı germelerinin sayılabilir birleşimi olurdu ve her germenin içi boştur. Bu yüzden Hamel tabanı $(e_n)$ olan $c_{00}$ uzayının tam bir normu yoktur ve bir Banach uzayının işe yarar tabanları başka türdendir (@sec:bsp-bases).

::: check chk:bsp-finite-dim
1. $\mathbb{R}^n$ üzerinde $a \lVert x \rVert_2 \le \lVert x \rVert_1 \le b \lVert x \rVert_2$ eşitsizliğini sağlayan en iyi $a$, $b$ sabitlerini bulun.
2. $\lVert \cdot \rVert_1$ normlu düzlemde, $(1, 1)$ noktasının $(2, 1)$ noktasından geçen $M$ doğrusuna uzaklığını bulun.
3. $c_{00}$ uzayının tam bir normu olmadığını gösteren ispat, $\ell^2$ için neden çalışmaz?
:::
