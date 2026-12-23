---
title: "Tek bir konik"
source: content/G7-algebraic-varieties/02-projective-varieties/01-pvar-opening.md
source_hash: "9e8827c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Üç düzlem ve bir koni

Çizebilmek için önce gerçek sayıları alın. Denklemi $x^2 + y^2 = z^2$ olan $K$ konisi, $0$'dan geçen doğruların bir birleşimidir: $(x, y, z)$ denklemi sağlıyorsa her $\lambda$ için $(\lambda x, \lambda y, \lambda z)$ de sağlar. Onu üç düzlemle kesin.

- $z = 1$ düzlemi $x^2 + y^2 = 1$ çemberini verir.
- $y = 1$ düzlemi $z^2 - x^2 = 1$ hiperbolünü verir.
- $z = y + 1$ düzlemi, $K$'nin $(0, 1, 1)$'den geçen doğrusuna paraleldir. Orada $x^2 = z^2 - y^2 = (z - y)(z + y) = 2y + 1$'dir; bu, $x$ ve $y$ koordinatlarında bir paraboldür.

Şimdi bir eğrinin her noktasını $0$ ile birleştirin. Koninin bir doğrusunu elde ederiz.

::: proposition prop:pvar-three-views (Tek bir koninin üç görünüşü) {lean="none: the bijections from the circle, the parabola and the hyperbola onto the lines of the real cone are a computation in R^3 that Mathlib does not state"}
$\mathcal{L}$, gerçek $x^2 + y^2 = z^2$ konisi üzerinde $0$'dan geçen doğruların kümesi olsun.

1. Bir noktayı $0$ ile birleştirmek, çemberden $\mathcal{L}$'ye bir birebir eşlemedir.
2. Parabolden, bir doğrusu, yani $(0, 1, 1)$'den geçen doğru çıkarılmış $\mathcal{L}$'ye bir birebir eşlemedir.
3. Hiperbolden, iki doğrusu, yani $(1, 0, 1)$ ve $(-1, 0, 1)$'den geçenler çıkarılmış $\mathcal{L}$'ye bir birebir eşlemedir.
:::

::: proof
$E$, üç düzlemden biri, denklemi de $\ell(x, y, z) = 1$ olsun; burada $\ell$, $z$, $z - y$ ya da $y$ doğrusal formudur. $0$'dan ve $v \ne 0$'dan geçen bir doğru $E$'yi, $\lambda\ell(v) = 1$ olan $\lambda v$ noktalarında keser. $\ell(v) \ne 0$ olduğunda bu tek bir noktadır, $\ell(v) = 0$ olduğunda ise nokta yoktur. Demek ki $K$'nin $\ell = 0$ olan doğrularını bulmalıyız. $z = 0$ ise $x^2 + y^2 = 0$, dolayısıyla $x = y = 0$'dır ve böyle bir doğru yoktur. $z = y$ ise $x^2 = 0$'dır ve doğru, $(0, 1, 1)$'den geçen doğrudur. $y = 0$ ise $x^2 = z^2$'dir; bu, $(1, 0, 1)$ ve $(-1, 0, 1)$'den geçen doğruları verir.
:::

Parabolden çembere giden dönüşümü yazabiliriz bile. Parabolün birinci koordinatı $x$ olan noktasında $y = (x^2 - 1)/2$ ve $z = y + 1 = (x^2 + 1)/2$'dir. $z = 1$ düzlemine ulaşmak için $z$'ye bölün:
$$ x \longmapsto \left( \frac{2x}{x^2 + 1}, \, \frac{x^2 - 1}{x^2 + 1} \right) . $$ {#eq:pvar-circle}
$x$, iki yönden hangisinde olursa olsun, sınırsız büyüdüğünde bu nokta, eksik nokta olan $(0, 1)$'e yakınsar. Parabolün iki ucu, onun iki yanıdır.

## Kesişen paralel doğrular

Aynı görünüş değişikliği doğrularda da yardımcı olur. Bir düzlemde iki farklı doğru, paralel olmadıkça, tek bir noktada kesişir. Düzlemi uzayda $z = 1$ yüksekliğine koyun ve her doğruyu $0$ ile birleştirin. Bir doğru, $0$'dan geçen bir düzlem olur ve $0$'dan geçen iki farklı düzlem her zaman bir doğruda kesişir (@fig:pvar-parallel).

::: figure fig:pvar-parallel {fig=g7-pvar-parallel width=0.75}
$z = 1$ düzlemindeki $y = 0$ ve $y = 1$ doğruları ve onları $0$ ile birleştiren düzlemler. İki düzlem, yatay olan ve $z = 1$ düzlemini kesmeyen kesikli doğruda kesişir. Bu kesikli doğru, iki paralel doğrunun sonsuzdaki ortak noktasıdır.
:::

::: example ex:pvar-parallel (Paralel doğrular nerede kesişir)
$b \ne c$ olmak üzere $y = mx + b$ ve $y = mx + c$ doğruları, $0$'dan geçen $y = mx + bz$ ve $y = mx + cz$ düzlemlerini gerer. Çıkarın: $(b - c)z = 0$, dolayısıyla $z = 0$ ve $y = mx$ olur. Düzlemler $(1, m, 0)$'dan geçen doğruda kesişir. Bu doğru $m$ eğimine bağlıdır, $b$ ile $c$'ye bağlı değildir. Demek ki eğimi aynı olan bütün doğrular sonsuzdaki tek bir noktayı paylaşır, eğimleri farklı olan doğruların ise sonsuzdaki noktaları farklıdır.
:::

$0$'dan geçen yatay bir doğru, $z = 1$ düzleminin göstermediği bir noktadır. Bu noktaları düzleme eklersek iki farklı doğru her zaman yalnız bir noktada kesişir. Parabol ve hiperbol, çemberle aynı eğriye kapanır.

Gerçek bir resim noktalar gizler. $K$ konisinin $z = 0$ olan gerçek doğrusu yoktur, ama $\mathbb{C}$ üzerinde iki tane vardır: $(1, i, 0)$ ve $(1, -i, 0)$'dan geçen doğrular. Demek ki $\mathbb{C}$ üzerinde çemberin ve hiperbolün her birinde iki nokta, parabolde ise bir nokta eksiktir. Eksik noktaların sayısı ikinci dereceden bir denklemin sıfırlarının sayısıdır ve parabol, çift katlı bir sıfırın durumudur.

::: check chk:pvar-opening
1. @eq:pvar-circle, $x = 0$ için çemberin hangi noktasını, $x = 1$ için hangisini verir?
2. $2x + 3y = 5$ doğrusunun sonsuzdaki noktasını, uzayda $0$'dan geçen bir doğru olarak bulun.
3. @prop:pvar-three-views önermesinin hangi $\ell = 1$ düzlemi çemberi verir ve bu düzlem $\mathbb{C}$ üzerinde koninin hangi doğrularını kaçırır?
:::
