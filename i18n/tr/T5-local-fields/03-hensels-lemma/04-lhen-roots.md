---
title: "Kökler"
source: content/T5-local-fields/03-hensels-lemma/04-lhen-roots.md
source_hash: "72ede4fb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kökler için, türevin $\mathfrak{m}$'de olabildiği, T2'deki daha güçlü biçim elimizdedir. Bu biçim aynı ispatla her tam cisim üzerinde geçerlidir.

::: proposition prop:lhen-newton (Newton yöntemi) {lean="none: Mathlib has the statement only for the p-adic integers"}
$K$ tam olsun ve $f \in \mathcal{O}[x]$ ile $a \in \mathcal{O}$ için şu geçerli olsun:
$$ \lvert f(a) \rvert < \lvert f'(a) \rvert^2 . $$ {#eq:lhen-newton}
O zaman $f(x)$'in $\lvert \xi - a \rvert < \lvert f'(a) \rvert$ olan tam olarak bir $\xi \in \mathcal{O}$ kökü vardır. Bu kök $\lvert \xi - a \rvert = \lvert f(a)/f'(a) \rvert$ ve $\lvert f'(\xi) \rvert = \lvert f'(a) \rvert$ eşitliklerini sağlar. $t = \lvert f(a) \rvert/\lvert f'(a) \rvert^2$ olsun. $a_0 = a$, $a_{n + 1} = a_n - f(a_n)/f'(a_n)$ dizisi tanımlıdır ve $\lvert \xi - a_n \rvert \leq \lvert f'(a) \rvert\,t^{2^n}$ olur.
:::

::: proof
@thm:padl-hensel teoreminin ispatı $\mathbb{Z}_p$ üzerine üç olgu kullanır: güçlü üçgen eşitsizliği, tamlık ve şu açılım:
$$ f(x + h) = f(x) + f'(x)h + g h^2 , \qquad g \in \mathcal{O} \text{, şunlar için: } x, h \in \mathcal{O} . $$ {#eq:lhen-taylor}
Üçü de $\mathcal{O}$ için geçerlidir. Açılım binom teoreminden gelir ve $2$ ile hiçbir bölme yapılmaz. Demek ki ispat sözcüğü sözcüğüne taşınır.
:::

$\bar a$, $\bar f$'nin basit bir köküyse $\lvert f'(a) \rvert = 1$ ve $\lvert f(a) \rvert < 1$'dir. Demek ki $k$'deki basit bir kök $\mathcal{O}$'daki tam olarak bir köke yükselir. @eq:lhen-newton koşulu $a$'ya bağlıdır ve ilk seçilen $a$ onu sağlamadığında daha iyi bir $a$ onu sağlayabilir.

::: example ex:lhen-newton-cubic (Kübik polinom için Newton yöntemi)
$\mathbb{Z}_2$ üzerinde $P(x) = x^3 + x^2 - 2x + 8$ için $P'(x) = 3x^2 + 2x - 2$'dir.

| $a$ | $P(a)$ | $P'(a)$ | $t$ | kök, mod $256$ | $\lvert \xi - a \rvert$ |
| --- | --- | --- | --- | --- | --- |
| $0$ | $8$ | $-2$ | $\frac12$ | $44$ | $\frac14$ |
| $1$ | $8$ | $3$ | $\frac18$ | $169$ | $\frac18$ |
| $2$ | $16$ | $14$ | $\frac14$ | $42$ | $\frac18$ |

Demek ki üç kök de vardır ve $0$ ile $2$, çift sayı olan iki kökü ayırmak için yeterince iyidir. $a = 4$ başlangıcı için $P(4) = 80$ ve $P'(4) = 54$'tür, dolayısıyla $t = \frac14$ olur ve bu başlangıç yine $44$ kökünü verir. $a = 6$ başlangıcı $42$ kökünü verir. @fig:lhen-newton doğru basamakları sayar.
:::

::: figure fig:lhen-newton {fig=t5-lhen-newton width=0.95}
$P(x)$ için $0$, $1$ ve $2$ başlangıçlarından Newton adımlarının doğru basamak sayısı $v_2(\xi - a_n)$. Noktalar kesin sayılardır. İçi boş işaretler @prop:lhen-newton önermesinin vaat ettiği basamaklardır. $1$'den başlayınca yöntem vaat edilenden daha iyidir, çünkü orada @eq:lhen-taylor içindeki $h^2$'nin katsayısı çift sayıdır.
:::

## Birim kökler

::: proposition prop:lhen-roots-of-unity (Mertebesi $p$ ile aralarında asal olan birim kökler) {lean="none: the proof needs Hensel's lemma over a general local field, which this library has not stated yet"}
$K$, kalan sınıfı cisminin $q$ elemanı olan ve kalan sınıfı cisminin karakteristiği $p$ olan bir yerel cisim olsun. $x^{q - 1} = 1$ denkleminin $K$'de $q - 1$ çözümü vardır ve $\mathfrak{m}$ modülündeki sıfırdan farklı her sınıfta bunların biri bulunur. Bunlar, $K$'deki, mertebesi $p$ ile aralarında asal olan bütün birim köklerdir.
:::

::: proof
Bir çözümün mutlak değeri $1$'dir, dolayısıyla çözüm $\mathcal{O}$'dadır. $f(x) = x^{q - 1} - 1$'in indirgemesinin kökleri $k^\times$'in $q - 1$ elemanının hepsidir. Her biri basittir, çünkü $f'(a) = (q - 1)a^{q - 2} \equiv -a^{q - 2}$ bir birimdir. @prop:lhen-newton gereğince her biri tam olarak bir köke yükselir.

Şimdi $n$, $p$ ile aralarında asal olmak üzere $\zeta^n = 1$ olsun. $\zeta^{q - 1}$ elemanı $x^n - 1$'in bir köküdür ve $\mathfrak{m}$ modülünde $1$'dir. $1$ elemanı aynı indirgemesi olan bir köktür. $nx^{n - 1}$ türevi $1$'de bir birimdir, dolayısıyla @prop:lhen-newton önermesindeki biriciklik gereğince iki kök eşittir. Bu, $\zeta^{q - 1} = 1$ verir.
:::

Demek ki $\mathbb{Q}_p$, mertebesi $p - 1$ olan birim kökleri, $\mathbb{F}_q((t))$ ise $\mathbb{F}_q$'dakileri içerir. Bölüm 4 bu kökleri bir basamak sistemine, Teichmüller temsilcilerine dönüştürür. Önerme, mertebesi $p$ olan birim kökler hakkında hiçbir şey söylemez. $\mathbb{Q}_2$ cismi $-1$'i içerir; $p$ karakteristiğinde ise mertebesi $p$ olan hiçbir eleman yoktur, çünkü $x^p - 1 = (x - 1)^p$'dir.

## Kuvvetler

::: proposition prop:lhen-powers ($1$'e yakın elemanlar kuvvettir) {lean="none: this library has the statement only for the p-adic integers"}
$K$ tam olsun ve $m \geq 1$, $K$'de $0$ olmayan bir tam sayı olsun. $\lvert u - 1 \rvert < \lvert m \rvert^2$ ise $v^m = u$ ve $\lvert v - 1 \rvert < \lvert m \rvert$ olan tam olarak bir $v \in K$ vardır. Bu eleman $\lvert v - 1 \rvert = \lvert u - 1 \rvert/\lvert m \rvert$ eşitliğini sağlar. Demek ki aşikâr olmayan bir mutlak değer için $m$-inci kuvvetlerin $K^{\times m}$ grubu $K^\times$'te açıktır.
:::

::: proof
$\lvert m \rvert \leq 1$'dir, dolayısıyla $u \in \mathcal{O}$ olur. @prop:lhen-newton önermesini $f(1) = 1 - u$ ve $f'(1) = m$ ile $f(x) = x^m - u$'ya ve $a = 1$'e uygulayın. $y = z^m \neq 0$ ise $\lvert u - 1 \rvert < \lvert m \rvert^2$ olan bütün $yu$'ların diski yalnızca $m$-inci kuvvetler içerir.
:::

$p$, $m$'yi bölmüyorsa $\lvert m \rvert = 1$'dir ve $1 + \mathfrak{m}$'nin her elemanı bir $m$-inci kuvvettir. @fig:lhen-powers, $p$'nin $m$'yi böldüğü iki durumu gösterir. $K$'nin karakteristiği $m$'yi bölüyorsa iddia yanlış olabilir. $\mathbb{F}_p((t))$'de $p$-inci kuvvetler $t^p$'nin serileridir ve $p$, $n$'yi bölmüyorsa $1 + t^n$ bir $p$-inci kuvvet değildir.

::: figure fig:lhen-powers {fig=t5-lhen-powers width=0.95}
$\mathbb{Z}_2$'nin $16$ modülündeki birimleri ve $\mathbb{Z}_3$'ün $27$ modülündeki birimleri. Dolu hücreler $\mathbb{Z}_2$'de kare, $\mathbb{Z}_3$'te küptür. Kalın çerçeveler, @prop:lhen-powers önermesinin bir kök bulduğu $\lvert u - 1 \rvert < \lvert 2 \rvert_2^2$ ve $\lvert u - 1 \rvert < \lvert 3 \rvert_3^2$ diskleridir.
:::

::: example ex:lhen-fourth-power (17, $\mathbb{Q}_2$'de bir dördüncü kuvvettir)
Burada $\lvert 17 - 1 \rvert_2 = \frac1{16} = \lvert 4 \rvert_2^2$'dir, dolayısıyla @prop:lhen-powers, $m = 4$ ile uygulanamaz. İki adımda ise işe yarar. $m = 2$ için koşul $\lvert u - 1 \rvert_2 < \frac14$'tür. Demek ki $\lvert w - 1 \rvert_2 = \frac1{16} : \frac12 = \frac18$ ile $17 = w^2$ olur. Bu yine $\frac14$'ten küçüktür, dolayısıyla $w = v^2$ ve $17 = v^4$ olur. Böyle bir $v$, $64$ modülünde $45$'tir. $5$ sayısı $\mathbb{Q}_2$'de bir kare değildir, çünkü tek sayı olan kareler $8$ modülünde $1$'dir. $\lvert 5 - 1 \rvert_2 = \frac14 = \lvert 2 \rvert_2^2$'dir, dolayısıyla önermedeki kesin eşitsizlik zayıflatılamaz.
:::

::: check chk:lhen-roots
1. $a = 0, 1, 2, 3$ başlangıçlarından hangileri için $f(x) = x^2 - x + 4$, $\mathbb{Z}_2$ üzerinde @eq:lhen-newton koşulunu sağlar? $4$ modülünde hangi kökleri verirler?
2. $\mathbb{F}_3(t)$'nin $t^2 + 1$'deki tamlaması, mertebesi $p$ ile aralarında asal olan kaç birim kök içerir?
3. $K$, kalan sınıfı cismi $\mathbb{F}_4$ olan bir yerel cisim olsun. $1 + \mathfrak{m}$'nin her elemanı bir küp müdür? Her birim bir küp müdür?
:::
