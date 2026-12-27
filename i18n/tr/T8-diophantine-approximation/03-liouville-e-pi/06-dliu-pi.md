---
title: $\pi$ aşkındır
source: content/T8-diophantine-approximation/03-liouville-e-pi/06-dliu-pi.md
source_hash: "c917d69a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\pi$ için elimizde bir kuvvetler dizisi yok. Elimizde bir denklem var: $e^{i\pi} = -1$. $\pi$ cebirsel ise $i\pi$ de cebirseldir. Lindemann bunun nasıl kullanılacağını gördü. $1 + e^{\alpha}$ çarpanlarını, $i\pi$'nin bütün $\alpha$ eşlenikleri üzerinden çarpın. $i\pi$'nin çarpanı $0$'dır, bu yüzden çarpım $0$'dır. Sonra çarpımı açın. O zaman Hermite'in integrali yeni üsler için de işe yarar; bu üsler tam sayılar yerine cebirsel sayılardır.

::: theorem thm:dliu-pi (Lindemann teoremi) {lean="none: not in the pinned Mathlib, which has irrational_pi; later versions have Real.transcendental_pi"}
$\pi$ sayısı aşkındır.
:::

$\pi$'nin aşkın olduğunu söyleyen teoreme **Lindemann teoremi** (Lindemann's theorem) denir. İspatın planı şudur:

1. Cebirsel bir $i\pi$, bir $A \geq 1$ tam sayısı ve sıfırdan farklı $\beta_j$'ler ile bir $A + e^{\beta_1} + \dots + e^{\beta_n} = 0$ bağıntısı verir. Yardımcı fonksiyonun bütün $\beta_j$'lerde mertebesi $p$ olan, $0$'da ise mertebesi $p - 1$ olan sıfırları vardır.
2. $I(\beta_j)$ integrallerinin toplamının $(p-1)!$ ile bölümü küçüktür.
3. Aynı sayı bir tam sayıdır, çünkü toplam bütün $\beta_j$'ler üzerinden alınır. $p$ asalı bu sayıyı bölmez.
4. Sıfırdan farklı bir tam sayının mutlak değeri en az $1$'dir.

::: proof
$\pi$'nin cebirsel olduğunu varsayalım. Cebirsel sayılar $i$'yi içeren bir cisim oluşturur, bu yüzden $i\pi$ cebirseldir. $\alpha_1 = i\pi, \alpha_2, \dots, \alpha_d$, bu sayının $\mathbb{Q}$ üzerindeki minimal polinomunun kökleri olsun.

*Bağıntı.* $\prod_k(1 + e^{\alpha_k})$ çarpımının bir çarpanı $1 + e^{i\pi} = 0$'dır. Çarpımı açın. $\{1, \dots, d\}$ kümesinin her $S$ alt kümesi için, $\sigma_S = \sum_{k \in S}\alpha_k$ olmak üzere bir $e^{\sigma_S}$ terimi elde ederiz ve böylece şu geçerlidir:
$$ \sum_Se^{\sigma_S} = 0 \qquad (2^d \text{ terim}) . $$
$\sigma_S$ toplamlarının bazıları $0$'dır. Bunların sayısı $A$ olsun. Boş küme $\sigma_{\varnothing} = 0$ verir, bu yüzden $A \geq 1$ olur. $\beta_1, \dots, \beta_n$ öbür toplamlar olsun; her biri ortaya çıktığı kadar yazılsın ve $n = 2^d - A$ olsun. O zaman şu elde edilir:
$$ A + e^{\beta_1} + \dots + e^{\beta_n} = 0 . $$ {#eq:dliu-pi-relation}
Özel olarak $n \geq 1$ olur, çünkü $A \neq 0$'dır.

*Tam sayı katsayılı bir polinom.* $\prod_S(x - \sigma_S)$ çarpımının katsayıları, $\alpha_1, \dots, \alpha_d$ cinsinden tam sayı katsayılı polinomlardır. $\alpha_k$'lerin bir permütasyonu alt kümelerin yerlerini kendi aralarında değiştirir, bu yüzden bu polinomlar simetriktir. @cor:splf-symmetric-roots gereğince katsayılar rasyoneldir. Çarpım $x^A\prod_j(x - \beta_j)$'dir, bu yüzden $g(x) = \prod_j(x - \beta_j)$ polinomunun katsayıları da rasyoneldir. $h = lg$ polinomunun katsayıları tam sayı olacak şekilde bir $l \geq 1$ tam sayısı seçin. $h$'nin baş katsayısı $l$'dir ve $h(0) = l(-1)^n\beta_1 \cdots \beta_n \neq 0$ olur.

$\beta_j$ sayılarının cebirsel tam sayı olması gerekmez, ama $l\beta_j$ sayıları cebirsel tam sayıdır. Bunlar şu polinomun kökleridir:
$$ \prod_{j=1}^{n}(x - l\beta_j) = l^{n-1}h(x/l) , $$
Bu polinom moniktir ve katsayıları tam sayıdır. Bu yüzden @thm:splf-symmetric-fundamental gereğince her $i \geq 0$ için $\sum_j(l\beta_j)^i$ toplamı bir tam sayıdır.

*Yardımcı fonksiyon.* Bir $p$ asalı için şöyle tanımlayalım:
$$ f(x) = l^{np-1}x^{p-1}h(x)^p . $$ {#eq:dliu-pi-function}
Derece $np + p - 1$'dir. $F$ ve $I$'yı @lem:dliu-hermite-identity içindeki gibi alın. @eq:dliu-pi-relation gereğince şu geçerlidir:
$$ J = \sum_{j=1}^{n}I(\beta_j) = F(0)\sum_{j=1}^{n}e^{\beta_j} - \sum_{j=1}^{n}F(\beta_j) = -AF(0) - \sum_{j=1}^{n}F(\beta_j) . $$ {#eq:dliu-pi-sum}

*$\beta_j$'ler üzerinden toplam $p!$ ile bölünür.* $f$'nin $\beta_j$'de mertebesi en az $p$ olan bir sıfırı vardır, bu yüzden $F(\beta_j)$'ye yalnızca $i \geq p$ olan $f^{(i)}$ türevleri katkı verir. Böyle bir türev, $g_i \in \mathbb{Z}[x]$ olmak üzere $i!\,l^{np-1}g_i(x)$ biçimindedir, çünkü $f^{(i)}/i!$ polinomunun katsayıları tam sayılarla binom katsayılarının çarpımlarıdır. $g_i$'nin derecesi en çok $np + p - 1 - i \leq np - 1$'dir. Bu yüzden $l^{np-1}g_i(\beta_j)$, $r \leq np - 1$ olan $l^{np-1-r}(l\beta_j)^r$ sayılarının, $j$'ye bağlı olmayan tam sayı katsayılarla bir bileşimidir. $j$ üzerinden toplam bir tam sayıdır. Dolayısıyla $\sum_jF(\beta_j)$, $p!$'in bir tam sayı katıdır.

*$0$'daki değer ise bölünmez.* $x$'in $f$ içindeki en küçük kuvveti $x^{p-1}$'dir ve katsayısı $l^{np-1}h(0)^p$'dir. Bu yüzden $F(0)$ bir tam sayıdır ve şu geçerlidir:
$$ \frac{F(0)}{(p-1)!} \equiv l^{np-1}h(0)^p \pmod p . $$
$p$'yi $A$, $l$ ve $\lvert h(0)\rvert$ sayılarından büyük seçin. O zaman $J/(p-1)!$ bir tam sayıdır ve şunu sağlar:
$$ \frac{J}{(p-1)!} \equiv -A\,l^{np-1}h(0)^p \not\equiv 0 \pmod p . $$
Bu yüzden $\lvert J\rvert \geq (p-1)!$ olur.

*$J$ küçüktür.* $B$, $\lvert\beta_j\rvert$ sayılarının en büyüğü olsun; $M$ de $\lvert h\rvert$'nin $\lvert x\rvert \leq B$ diski üzerindeki maksimumu olsun. Bu disk, $0$'dan $\beta_j$'ye giden doğru parçalarını içerir. @lem:dliu-hermite-identity içindeki sınır şunu verir:
$$ \lvert J\rvert \leq nBe^B \cdot l^{np-1}B^{p-1}M^p \leq C^p $$
Burada $C$; $n$, $l$, $B$ ve $M$'ye bağlı olan, ama $p$'ye bağlı olmayan bir sabittir. Büyük bir $p$ asalı için $C^p < (p-1)!$ olur ve bu bir çelişkidir.
:::

Yeni olan nokta, hiçbir $F(\beta_j)$'nin tek başına bir tam sayı olmamasıdır. Yalnızca hepsinin toplamı bir tam sayıdır, çünkü bu toplam simetriktir.

::: example ex:dliu-root-ten ($\pi$, 10'un kareköküne eşit midir?)
$\sqrt{10} = 3.162\ldots$ sayısı $\pi$'ye yakındır. İspatı $\pi = \sqrt{10}$ varsayımı için izleyelim. $i\sqrt{10}$'un eşlenikleri $\pm i\sqrt{10}$'dur, bu yüzden $d = 2$ olur. Dört toplam $0$, $i\sqrt{10}$, $-i\sqrt{10}$ ve $0$'dır. Bunların ikisi $0$'dır, bu yüzden $A = 2$ ve $n = 2$ olur ve şunlar elde edilir:
$$ h(x) = g(x) = x^2 + 10, \qquad l = 1, \qquad f(x) = x^{p-1}(x^2+10)^p . $$
Bu varsayım $2 + 2\cos\sqrt{10} = 0$ verirdi. $p = 3$ için $-\bigl(2F(0) + F(i\sqrt{10}) + F(-i\sqrt{10})\bigr)/2!$ tam sayısı $1360$'tır. Bu sayı, $-2 \cdot 10^3$ ile kurulan denkliğin söylediği gibi, $3$ modülüne göre $1$'dir. İspat $p > 10$ alır, sonra da büyük bir $p$ alır. $2 + 2\cos\sqrt{10}$ ifadesinin gerçek değeri şudur: $0.00042\ldots$
:::

## Daire ve kare

::: corollary cor:dliu-circle (Daire kareleştirilemez) {lean="none: rests on Lindemann's theorem"}
Yarıçapı $1$ olan bir daire verilsin. Hiçbir cetvel ve pergel çizimi, alanı bu daireninkiyle aynı olan bir kare vermez.
:::

::: proof
Dairenin alanı $\pi$'dir, bu yüzden @fig:dliu-circle içindeki gibi, karenin kenarı $\sqrt\pi$'dir. Bu uzunluğun çizilebildiğini varsayalım. O zaman $\sqrt\pi$ bir [[constructible-number]] olur (@def:rcc-constructible-number) ve $\pi = \sqrt\pi \cdot \sqrt\pi$ de öyle olur (@prop:rcc-field). Çizilebilir bir sayı @thm:rcc-wantzel gereğince cebirseldir. Ama $\pi$ aşkındır.
:::

::: figure fig:dliu-circle {fig=t8-dliu-circle width=0.55}
Yarıçapı $1$ olan bir daire ve alanı onunla aynı olan bir kare. Karenin kenarı $\sqrt\pi = 1.772\ldots$ uzunluğundadır ve hiçbir cetvel ve pergel çizimi bu kenarı vermez.
:::

A5, öbür olanaksız çizimleri cisimlerin dereceleriyle ispatladı. Daire için $\pi$ hakkındaki teoremi ispatsız ifade etmek zorunda kaldı; bu boşluk şimdi kapandı.

İki ispatın iskeleti aynıdır. Bölüm 4 bu iskeleti, $\gamma_j$ ve $\alpha_j$ keyfî cebirsel sayılar olmak üzere bir $\sum\gamma_je^{\alpha_j} = 0$ bağıntısı için kullanır. Oradaki Lindemann-Weierstrass teoremi bu bölümün her iki teoremini de içerir (@prop:aclo-hermite-lindemann onun bir parçasını ifade eder).

::: check chk:dliu-pi
1. Neden $A \geq 1$'dir ve ispat neden $A \neq 0$ olmasına ihtiyaç duyar?
2. Bütün $\beta_j$'ler yerine yalnızca $\beta_1 = i\pi$ kullanırsak hangi adım başarısız olur?
3. $\sqrt\pi$ aşkın mıdır? $\pi^2 + \pi$ aşkın mıdır?
:::
