---
title: Cebirsel ve aşkın elemanlar
source: content/A5-galois-theory/01-field-extensions/04-fext-algebraic.md
source_hash: "86b854c4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\sqrt[3]{2}$ sayısı $x^3 - 2$ polinomunun bir köküdür ve $\mathbb{Q}(\sqrt[3]{2})$ cisminin üç elemanlı bir tabanı vardır: $1, \sqrt[3]{2}, \sqrt[3]{4}$. $\pi$ sayısı sıfırdan farklı hiçbir rasyonel polinomun kökü değildir ve $\mathbb{Q}(\pi)$ cisminin derecesi sonsuzdur. Bu kısım, yalnızca bu iki durumun olduğunu ve birinci durumda tek bir polinomun bütün cismi denetlediğini gösterir.

## Değerlendirme dönüşümü

$L/K$ bir genişleme ve $\alpha \in L$ olsun.
$$ \operatorname{ev}_\alpha \colon K[x] \to L, \qquad f \mapsto f(\alpha), $$
değerlendirme dönüşümü bir halka homomorfizmasıdır ve görüntüsü @sec:fext-adjoin içindeki $K[\alpha]$ halkasıdır. Çekirdeği, $\alpha$'da sıfır olan polinomların idealidir. $K[x]$ bir esas ideal bölgesi olduğu için (A4, @cor:ufd-polynomial-field) çekirdek $(0)$ ya da derecesi en az 1 olan bir $m$ polinomu için $(m)$ olur ve $m$'yi monik alabiliriz. @fig:fext-evaluation dönüşümü gösteriyor.

::: figure fig:fext-evaluation {fig=a5-fext-evaluation width=0.9}
Cebirsel bir $\alpha$ için $K[x]$'ten $L$'ye $f \mapsto f(\alpha)$ değerlendirme dönüşümü. $\alpha$'da sıfır olan polinomlar solda gölgeli gösterilen $(m)$ idealini oluşturur. Her $f + (m)$ sınıfı, sağdaki $K(\alpha)$ görüntüsünün tek bir elemanına gider, yani $K[x]/(m) \cong K(\alpha)$.
:::

::: definition def:fext-algebraic (Cebirsel ve aşkın elemanlar)
$L/K$ bir genişleme ve $\alpha \in L$ olsun. Sıfırdan farklı bir $f \in K[x]$ için $f(\alpha) = 0$ ise $\alpha$'ya $K$ üzerinde **cebirsel** (algebraic) denir. Aksi hâlde $\alpha$'ya $K$ üzerinde **aşkın** (transcendental) denir.
:::

::: lean def:fext-algebraic
:::

::: definition def:fext-minimal-polynomial (Bir elemanın minimal polinomu)
$\alpha$, $K$ üzerinde cebirsel olsun. Bu durumda **bir elemanın minimal polinomu** (minimal polynomial of an element) şöyle tanımlanır: $\alpha$'nın $K$ üzerindeki minimal polinomu, $\operatorname{ev}_\alpha$ dönüşümünün çekirdeğini üreten monik $m_\alpha$ polinomudur. Cisim önemliyse $m_{\alpha, K}$ yazarız. **Cebirsel elemanın derecesi** (degree of an algebraic element) de şöyle tanımlanır: $\alpha$'nın $K$ üzerindeki derecesi $\deg m_\alpha$ sayısıdır.
:::

::: lean def:fext-minimal-polynomial
:::

Yani $m_\alpha(\alpha) = 0$ olur ve $f(\alpha) = 0$ koşulunu sağlayan her $f \in K[x]$, $m_\alpha$'nın bir katıdır. “Cebirsel” ve “aşkın” sözcükleri her zaman bir cisme göre söylenir. $\mathbb{Q}$ üzerinde cebirsel olan karmaşık sayılar, okul ciltlerindeki [[algebraic-number|cebirsel sayılar]]dır. Her $\alpha \in K$ elemanı $K$ üzerinde cebirseldir ve $m_\alpha = x - \alpha$ olur. $\pi$ sayısı $\mathbb{Q}$ üzerinde aşkın olduğu hâlde $\mathbb{R}$ üzerinde cebirseldir.

::: proposition prop:fext-minpoly-unique (Minimal polinomu tanımak)
$\alpha$, $K$ üzerinde cebirsel olsun.

1. $m_\alpha$, $K$ üzerinde indirgenemezdir.
2. $f \in K[x]$ monik ve indirgenemez ise ve $f(\alpha) = 0$ ise $f = m_\alpha$ olur.
3. $m_\alpha$, kökü $\alpha$ olan en küçük dereceli monik polinomdur.
:::

::: proof
1. $m_\alpha = gh$ olsun ve $g$ ile $h$ daha küçük dereceli olsun. O zaman $L$ cisminde $g(\alpha)h(\alpha) = 0$ olur, yani $g(\alpha) = 0$ ya da $h(\alpha) = 0$. Bu durumda $m_\alpha$, daha küçük dereceli ve sıfırdan farklı olan $g$ ya da $h$ polinomunu böler. Bu olanaksızdır.
2. $f$ çekirdekte yer alır, bu yüzden $m_\alpha$ onu böler. $f$ indirgenemez ve $m_\alpha$ sabit olmadığı için $f = c\,m_\alpha$ olur ($c \in K$). İkisi de monik olduğundan $c = 1$ olur.
3. Kökü $\alpha$ olan sıfırdan farklı her polinom $m_\alpha$'nın bir katıdır, bu yüzden derecesi en az $\deg m_\alpha$ olur.
:::

::: lean prop:fext-minpoly-unique
:::

Önermenin 2. maddesi, minimal polinomu bulmanın olağan yolunu verir: kökü $\alpha$ olan monik bir polinom tahmin edin ve onun indirgenemez olduğunu ispatlayın.

::: example ex:fext-cbrt2-degree (2'nin küpkökü)
$x^3 - 2$ polinomu, $p = 2$ için Eisenstein ölçütüyle $\mathbb{Q}$ üzerinde indirgenemezdir (A4, @thm:irrt-eisenstein). Monik olup kökü $\sqrt[3]{2}$ olduğundan $\sqrt[3]{2}$'nin $\mathbb{Q}$ üzerindeki minimal polinomudur ve $\sqrt[3]{2}$ sayısının derecesi 3'tür. Aynı biçimde her $n \geq 1$ için $x^n - 2$ indirgenemezdir, bu yüzden $\sqrt[n]{2}$ sayısının $\mathbb{Q}$ üzerindeki derecesi $n$'dir.
:::

::: example ex:fext-minpoly-examples (Daha fazla minimal polinom)
1. $i$ sayısının $\mathbb{Q}$ üzerindeki minimal polinomu $x^2 + 1$, $\mathbb{C}$ üzerindeki minimal polinomu $x - i$ olur. Aynı elemanın farklı cisimler üzerinde farklı minimal polinomları vardır.
2. $\omega = e^{2\pi i/3}$ sayısının $\mathbb{Q}$ üzerindeki minimal polinomu $x^2 + x + 1$'dir: $\omega$ bu polinomun bir köküdür ve polinomun rasyonel kökü yoktur; derecesi 2 olduğundan polinom indirgenemezdir.
3. $\sqrt 2 + \sqrt 3$ sayısının $\mathbb{Q}$ üzerindeki minimal polinomu $x^4 - 10x^2 + 1$'dir. $\theta - \sqrt 2 = \sqrt 3$ eşitliğinin karesini almak $\theta^2 - 2\sqrt 2\theta - 1 = 0$ verir. $\theta^2 - 1 = 2\sqrt 2\theta$ eşitliğinin karesini almak da $\theta^4 - 10\theta^2 + 1 = 0$ verir. @exr:fext-sqrt23-minpoly bu polinomun indirgenemez olduğunu ispatlar.
4. $\mathbb{F}_4$ içinde $x$'in $\alpha$ sınıfının $\mathbb{F}_2$ üzerindeki minimal polinomu $x^2 + x + 1$'dir.
:::

## K(α) cisminin yapısı

::: theorem thm:fext-simple-structure (Basit cebirsel genişlemenin yapısı)
$L/K$ bir genişleme olsun ve $\alpha \in L$, $K$ üzerinde cebirsel olsun. Minimal polinomu $m$ olsun ve derecesi $n$ olsun. O zaman:

1. $K[\alpha] = K(\alpha)$;
2. $K[x]/(m) \to K(\alpha)$, $f + (m) \mapsto f(\alpha)$ dönüşümü bir cisim izomorfizmasıdır;
3. $1, \alpha, \dots, \alpha^{n-1}$ elemanları $K(\alpha)$'nın $K$ üzerindeki bir tabanını oluşturur.
:::

::: proof
$\operatorname{ev}_\alpha$ dönüşümünün çekirdeği $(m)$, görüntüsü $K[\alpha]$'dır. Halkalar için birinci izomorfizma teoremi (A4, @thm:rquo-first-isomorphism) bize $K[x]/(m) \to K[\alpha]$ izomorfizmasını verir. @prop:fext-minpoly-unique gereğince $m$ indirgenemezdir, bu yüzden $K[x]/(m)$ bir cisimdir (A4, @prop:rquo-irreducible-maximal). Böylece $K[\alpha]$ bir cisimdir. $K$'yi ve $\alpha$'yı içerir ve $K$ ile $\alpha$'yı içeren her alt cismin içinde yer alır, bu yüzden $K[\alpha] = K(\alpha)$ olur. Bu, 1. ve 2. maddeleri ispatlar. 3. madde, $K[x]/(m)$ halkasının $1, x, \dots, x^{n-1}$ tabanından çıkar (A4, @thm:rquo-adjoin-root). İzomorfizma bu tabanı $1, \alpha, \dots, \alpha^{n-1}$ elemanlarına götürür.
:::

::: lean thm:fext-simple-structure
:::

::: theorem thm:fext-degree-minpoly (K(α) cisminin derecesi)
$L/K$ bir genişleme ve $\alpha \in L$ olsun.

1. $\alpha$, $K$ üzerinde cebirsel ise $[K(\alpha) : K] = \deg m_\alpha$ olur.
2. Ancak ve ancak $[K(\alpha) : K]$ sonlu ise $\alpha$, $K$ üzerinde cebirseldir.
:::

::: proof
1. Bu, @thm:fext-simple-structure içindeki 3. maddedir.
2. $\alpha$ cebirsel ise derece 1. madde gereğince sonludur. $[K(\alpha) : K] = n$ sonlu ise $n + 1$ eleman olan $1, \alpha, \dots, \alpha^n$, $K$ üzerinde doğrusal bağımlıdır. En az bir $c_i \neq 0$ olmak üzere $c_0 + c_1\alpha + \dots + c_n\alpha^n = 0$ bağımlılığı, kökü $\alpha$ olan sıfırdan farklı bir polinomdur.
:::

::: lean thm:fext-degree-minpoly
:::

Yani $\alpha$ elemanının derecesi ile $K(\alpha)/K$ genişlemesinin derecesi aynı sayıdır. Teorem ayrıca aynı indirgenemez polinomun iki kökünün izomorf cisimler ürettiğini söyler. Örneğin $\mathbb{Q}(\sqrt[3]{2})$ ve $\mathbb{Q}(\omega\sqrt[3]{2})$ cisimlerinin ikisi de $\mathbb{Q}[x]/(x^3 - 2)$ halkasına izomorftur, ama birincisi $\mathbb{R}$ içinde yer alır, ikincisi yer almaz. Bölüm 2 bu izomorfizmaları inceler.

## Aşkın elemanlar

::: proposition prop:fext-transcendental (Aşkın bir eleman eklemek)
$t \in L$, $K$ üzerinde aşkın olsun. O zaman $K[t] \cong K[x]$ olur ve $K(t)$ cismi, $f(x)/g(x) \mapsto f(t)/g(t)$ dönüşümüyle rasyonel fonksiyonların $K(x)$ cismine izomorftur. Özel olarak $[K(t) : K] = \infty$ olur.
:::

::: proof
$\operatorname{ev}_t$ dönüşümünün çekirdeği $(0)$'dır, bu yüzden $\operatorname{ev}_t$, $K[x]$'ten $K[t]$'ye bir izomorfizmadır. $g \neq 0$ için $g(t) \neq 0$ olur, bu yüzden $f/g \mapsto f(t)/g(t)$ dönüşümü $K(x)$ üzerinde tanımlıdır. İyi tanımlıdır: $f/g = f'/g'$ ise $fg' = f'g$ olur, yani $f(t)g'(t) = f'(t)g(t)$. Bu, bir cisim homomorfizmasıdır, bu yüzden @prop:fext-hom-injective gereğince birebirdir. Görüntüsü, @prop:fext-adjoin-quotients gereğince $K(t)$'dir.
:::

::: lean prop:fext-transcendental
:::

Hermite 1873'te $e$ sayısının $\mathbb{Q}$ üzerinde aşkın olduğunu ispatladı [@hermite1873]. Lindemann da 1882'de aynısını $\pi$ için ispatladı [@lindemann1882]. Bu ispatlar analiz kullanır ve bu bölümün kapsamının dışındadır. Bölüm 11, $\sum_{k \geq 1} 10^{-k!}$ sayısının aşkın olduğunu ve cebirsel sayılar sayılabilir bir küme oluşturduğu anlamında gerçek sayıların hemen hemen hepsinin aşkın olduğunu ispatlar.

::: pitfall pit:fext-root-not-minpoly (Kökü $\alpha$ olan bir polinom minimal polinom olmayabilir)
$\alpha = 1 + i$ sayısı monik $x^4 + 4$ polinomunun köküdür, ama $\alpha$'nın $\mathbb{Q}$ üzerindeki derecesi 4 değil, 2'dir. Polinom $x^4 + 4 = (x^2 - 2x + 2)(x^2 + 2x + 2)$ biçiminde çarpanlara ayrılır ve $m_\alpha = x^2 - 2x + 2$ olur. Bir polinoma minimal polinom demeden önce onun indirgenemez olduğunu ispatlayın.
:::

::: check chk:fext-algebraic
1. $\sqrt 5$ sayısının $\mathbb{Q}$ üzerindeki ve $\mathbb{Q}(\sqrt 5)$ üzerindeki minimal polinomunu bulun.
2. $\sqrt[5]{3}$ sayısının $\mathbb{Q}$ üzerindeki derecesi kaçtır?
3. $\sqrt 2$, $\mathbb{Q}(\pi)$ üzerinde cebirsel midir? $\pi$, $\mathbb{Q}(\pi^2)$ üzerinde cebirsel midir?
4. $\mathbb{Q}(\sqrt[4]{2})$ cisminin $\mathbb{Q}$ üzerindeki bir tabanını verin.
:::
