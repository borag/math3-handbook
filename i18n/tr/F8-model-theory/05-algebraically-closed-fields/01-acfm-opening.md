---
title: "Tek soru, bütün cisimler"
source: content/F8-model-theory/05-algebraically-closed-fields/01-acfm-opening.md
source_hash: "17c45f13"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Monik ikinci dereceden iki polinomun ne zaman ortak bir kökü olduğunu soruyoruz. Cevap, dört katsayının bir polinom denklemidir. Bu kısım bu denklemi elle bulur ve başka hangi soruların bu türden cevapları olduğunu sorar.

## Harfler

F2'deki $\mathcal{L}_{\mathrm{ring}} = \{0, 1, +, -, \cdot\}$ dilinde çalışırız; burada $-$ bir değişkenlidir. Bir cisim, $F$ cisim aksiyomlarının bir modelidir. $\alpha_n$ cümlesi, derecesi $n$ olan her monik polinomun bir kökü olduğunu söyler, $\chi_n$ cümlesi ise $n$ terimle $1 + \dots + 1 = 0$ olduğunu söyler. F2'de ve Bölüm 1'de olduğu gibi $\operatorname{ACF}$, cebirsel kapalı cisimlerin teorisidir, yani $F \cup \{\alpha_n : n \geq 1\}$ kümesinin sonuçlarının kümesidir. Bir $p$ asalı için $\operatorname{ACF}_p$ teorisi buna $\chi_p$'yi ekler, $\operatorname{ACF}_0$ ise her $n \geq 1$ için $\neg \chi_n$'yi ekler. $\operatorname{ACF}$ teorisi tam değildir, çünkü ne $\chi_2$'yi ne de $\neg \chi_2$'yi gerektirir.

Bir cismin bir alt yapısı $0$ ile $1$'i içerir ve $+$, $-$ ve $\cdot$ altında kapalıdır. Demek ki bir alt halkadır ve bir cismin her alt halkası bir tamlık bölgesidir. Bir $K$ cismi için A5'teki gibi $\overline{K}$ ile bir cebirsel kapanışı, $\mathbb{F}_p$ ile de $p$ elemanlı cismi gösteririz.

Değişkenleri $x$ ve $y$ olan bir $t(x, y)$ *terimi*, her cisimde, katsayıları $y$'nin tam sayı katsayılı polinomları olan bir $x$ polinomunun değerini alır. Demek ki bir $t_1 = t_2$ atomik formülü, $\mathbb{Z}[y][x]$ içindeki $g = t_1 - t_2$ ile, her cisimde $g(x, y) = 0$'a denktir. Bunu ayrıca belirtmeden kullanırız.

## İki ikinci dereceden polinom

Katsayıları bir $K$ cisminde olan $f = x^2 + ax + b$ ve $g = x^2 + cx + d$ verilsin. Şunu tanımlayalım:
$$ R(a, b, c, d) = (b - d)^2 - (a - c)(bc - ad) . $$
Çarpımları açınca girişteki polinomu buluruz:
$$ R = a^2 d - abc - acd + b^2 + bc^2 - 2bd + d^2 . $$

::: proposition prop:acfm-common-root (İkinci dereceden iki polinomun ortak bir kökü)
$K$ bir cisim ve $a, b, c, d \in K$ olsun.

1. $f$ ile $g$'nin $K$ içinde ortak bir kökü varsa $R(a, b, c, d) = 0$ olur.
2. $R(a, b, c, d) = 0$ ise ya $f$ ile $g$'nin $K$ içinde ortak bir kökü vardır ya da $f = g$'dir ve $f$'nin $K$ içinde kökü yoktur.
3. $K$ cebirsel kapalı ise $f$ ile $g$'nin $K$ içinde ancak ve ancak $R(a, b, c, d) = 0$ ise ortak bir kökü vardır.
:::

::: proof
$f$ ile $g$'nin ortak bir $r$ kökü şu polinomun da köküdür:
$$ f - g = (a - c) x + (b - d) . $$
*$a \neq c$ durumu.* Bu durumda $f - g$'nin tam olarak bir kökü vardır: $r_0 = (d - b) / (a - c)$. Demek ki $f$ ile $g$'nin ancak ve ancak $f(r_0) = 0$ ise ortak bir kökü vardır. Şunu hesaplarız:
$$ (a - c)^2 f(r_0) = (d - b)^2 + a (d - b)(a - c) + b (a - c)^2 . $$
$R$ ile sağ taraf arasındaki fark şudur:
$$ -(a - c) \bigl( bc - ad + a(d - b) + b(a - c) \bigr) = -(a - c) \cdot 0 = 0 . $$
Demek ki $(a - c)^2 f(r_0) = R$'dir ve $a - c \neq 0$ olduğundan ancak ve ancak $R = 0$ ise ortak kök vardır.

*$a = c$ ve $b \neq d$ durumu.* Bu durumda $f - g$, sıfırdan farklı $b - d$ sabitidir, dolayısıyla ortak kök yoktur. Ayrıca $R = (b - d)^2 \neq 0$'dır.

*$a = c$ ve $b = d$ durumu.* Bu durumda $f = g$ ve $R = 0$'dır. Ortak kök, $f$'nin bir köküdür.

Bu üç durum 1. ve 2. maddeleri verir. Cebirsel kapalı bir cisimde son durumdaki $f$ polinomunun bir kökü vardır ve bu da 3. maddeyi verir.
:::

$K$'nin cebirsel kapalı olduğunu yalnızca son durum kullanır. $\mathbb{R}$ içinde $f = g = x^2 + 1$ polinomları $R = 0$ verir ve bunların $\mathbb{R}$ içinde ortak kökü yoktur.

::: example ex:acfm-resultant (Girişteki polinomlar)
$a = -3$, $b = 2$, $c = -1$ ve $d = -2$ alın; o zaman $f = x^2 - 3x + 2$ ve $g = x^2 - x - 2$'dir. Buradan $b - d = 4$, $a - c = -2$ ve $bc - ad = -2 - 6 = -8$ olur. Demek ki
$$ R = 16 - (-2)(-8) = 16 - 16 = 0 . $$
İspattaki $a \neq c$ durumu $r_0 = (d - b)/(a - c) = (-4)/(-2) = 2$ kökünü verir. Gerçekten de $f = (x - 1)(x - 2)$ ve $g = (x - 2)(x + 1)$'dir.
:::

$R$ polinomu, A5'teki $\operatorname{Res}(f, g)$ resültantıdır (@def:splf-resultant). $\alpha_1$ ile $\alpha_2$, $f$'nin $\overline{K}$ içindeki kökleri ise $\operatorname{Res}(f, g) = g(\alpha_1) g(\alpha_2)$ olur ve A5 bunu bir $4 \times 4$ matrisin determinantı olarak hesaplar. Bu determinantı açınca $R$'yi buluruz. Bizim ispatımız köklere gerek duymadı ve 2. madde, cebirsel kapalı olmayan bir cisimde $R = 0$'ın ne anlama geldiğini söyler.

## Örneğin arkasındaki soru

Şu formülün bir niceleyicisi vardır:
$$ \exists x \, (x^2 + a x + b = 0 \wedge x^2 + c x + d = 0) $$
3\. madde, bu formülün her cebirsel kapalı cisimde, hiç niceleyicisi olmayan $R(a, b, c, d) = 0$ formülüne denk olduğunu söyler. Denklik, $R$'nin katsayıları tam sayı olduğundan, cisme de karakteristiğine de bağlı değildir.

$\mathbb{R}$ cisminde aynı düşünce daha tek bir polinomda bozulur. $\exists x \, (x^2 + ax + b = 0)$ formülü $a^2 - 4b \geq 0$ olduğunu söyler. Bu, sıralama hakkında bir ifadedir. Kısım 4.1'in gösterdiği gibi, bunun $\mathcal{L}_{\mathrm{ring}}$ dilinde niceleyicisiz bir biçimi yoktur. Bölüm 6 sıralamayı ekler ve gerçek sayıları ele alır.

O hâlde iki soru soruyoruz.

1. Cebirsel kapalı cisimler hakkındaki her formül, bütün karakteristikler için aynı cevapla, niceleyicisiz bir formüle denk midir?
2. Böyle bir cevaptan cebirde ne çıkar?

Kısım 5.2 birinci soruya evet cevabını verir, bölümün geri kalanı ise ikincisini cevaplar.

::: check chk:acfm-opening
1. $f = x^2 - 1$ ve $g = x^2 + x$ için $R$'yi hesaplayın. Hangi ortak kökü buluyorsunuz?
2. $\mathbb{Q}$ içinde, $R = 0$ olan ve $\mathbb{Q}$ içinde ortak kökü olmayan $f$ ve $g$ bulun.
3. $R$'nin $-2$ katsayısı olduğu hâlde $R(a, b, c, d) = 0$ formülü neden $\mathcal{L}_{\mathrm{ring}}$ dilinin bir formülüdür?
:::
