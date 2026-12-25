---
title: "Tamlamanın korudukları"
source: content/T5-local-fields/02-completions/02-lcmp-completion.md
source_hash: "649de74d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Değerler ve kalan sınıfları

$K$, bir mutlak değeri olan bir cisim ve $\hat K$ onun [[completion|tamlaması]] olsun. @lem:padl-completion gereğince işlemler ve mutlak değer limitlerle $\hat K$'ye genişler ve $\hat K$, $K$'nin yoğun olduğu bir cisimdir. Genişletilmiş mutlak değer için de $\lvert x \rvert$ yazarız.

Bir tamlama çok şeyi değiştirebilir. Alışılmış mutlak değerle $\mathbb{Q}$'nun değer grubu, pozitif rasyonel sayıların sayılabilir grubudur, onun $\mathbb{R}$ tamlamasınınki ise bütün pozitif sayıların grubudur. Arşimetçi olmayan durumda yeni bir değer ortaya çıkmaz, yeni bir kalan sınıfı da çıkmaz.

::: proposition prop:lcmp-invariants (Tamlamanın değer grubu ve kalan sınıfı cismi) {lean="none: Mathlib has the completion of a valued field, but not its value group and its residue field"}
$K$'nin mutlak değeri Arşimetçi olmasın.

1. $\hat K$'nin değer grubu $K$'ninkiyle aynıdır: $x \neq 0$ olan her $x \in \hat K$ ve $\lvert x - a \rvert < \lvert x \rvert$ olan her $a \in K$ için $\lvert a \rvert = \lvert x \rvert$'dir.
2. $\mathcal{O}_{\hat K}$, $\mathcal{O}_K$'nin $\hat K$'deki kapanışıdır ve $\mathfrak{m}_{\hat K}$, $\mathfrak{m}_K$'nin kapanışıdır.
3. $\mathcal{O}_K \to \mathcal{O}_{\hat K}$ içermesi kalan sınıfı cisimlerinin bir izomorfizmasını verir. $c \neq 0$ olan her $c \in \mathcal{O}_K$ için bir $\mathcal{O}_K/c\mathcal{O}_K \cong \mathcal{O}_{\hat K}/c\mathcal{O}_{\hat K}$ izomorfizması verir.
:::

::: proof
1. $K$ yoğun olduğundan $\lvert x - a \rvert < \lvert x \rvert$ olan bir $a \in K$ vardır. O zaman $a = x - (x - a)$, terimlerinin mutlak değerleri farklı olan bir toplamdır, dolayısıyla @eq:padl-isosceles gereğince $\lvert a \rvert = \lvert x \rvert$ olur.

2. $\lvert x \rvert \leq 1$ olan $x \in \hat K$'lerin kümesi kapalıdır, $\lvert x \rvert < 1$ olan küme de öyledir (@prop:labs-discs). Tersine, $x \in \hat K$ ve $a_n \to x$ olan $a_n \in K$ alalım. $x \neq 0$ için 1. madde bütün büyük $n$'ler için $\lvert a_n \rvert = \lvert x \rvert$ verir. $x = 0$ için bütün büyük $n$'ler için $\lvert a_n \rvert < 1$'dir. Demek ki $\mathcal{O}_{\hat K}$'nin bir elemanı $\mathcal{O}_K$'nin elemanlarının bir limitidir ve aynısı $\mathfrak{m}_{\hat K}$ ve $\mathfrak{m}_K$ için de geçerlidir.

3. Bir $a \in \mathcal{O}_K$ elemanının $\mathcal{O}_{\hat K}/c\mathcal{O}_{\hat K}$'deki görüntüsü ancak ve ancak $\lvert a \rvert \leq \lvert c \rvert$ ise 0'dır ve o zaman $\frac ac \in \mathcal{O}_K$'dir. Demek ki $\mathcal{O}_K/c\mathcal{O}_K$'den gelen dönüşüm birebirdir. $x \in \mathcal{O}_{\hat K}$ olsun ve $\lvert x - a \rvert \leq \lvert c \rvert$ olan bir $a \in K$ seçin. O zaman $\lvert a \rvert \leq 1$ ve $x - a \in c\mathcal{O}_{\hat K}$ olur. Demek ki dönüşüm örtendir. Kalan sınıfı cisimleri için $\leq \lvert c \rvert$ yerine $<1$ kullanın.
:::

Özel olarak, $K$'nin, yerel üreteci $\pi$ olan bir ayrık değerlemesi varsa $\hat K$'nin de bir ayrık değerlemesi vardır ve $\pi$, $\hat K$'nin de bir yerel üretecidir. 5 sayısı, 5-adik mutlak değerle $\mathbb{Q}$ için ve $\mathbb{Q}_5$ için bir yerel üreteçtir. @fig:lcmp-completion iki cismi karşılaştırır. Tamlama, $v$'nin her düzeyindeki boşlukları doldurur ve hiçbir düzey eklemez.

::: figure fig:lcmp-completion {fig=t5-lcmp-completion width=0.95}
(a) 5-adik değerlemeyle $\mathbb{Q}$ ve (b) onun $\mathbb{Q}_5$ tamlaması. Her satır $v$'nin bir düzeyidir ve her kutu, dört birim sınıfından birinin $5^v$ ile çarpılmış hâlidir. $\mathbb{Q}$'da bir kutu, dört elemanı çizilmiş olan sayılabilir yoğun bir küme içerir. Tamlamanın satırları ve kutuları aynıdır ve kutular doludur.
:::

::: example ex:lcmp-same-level (Bir eleman ve yaklaşımları)
$x \in \mathbb{Q}_7$, $x^2 = 2$'nin, basamakları @eq:lcmp-root-two ile verilen kökü olsun. O zaman $x - 3$'ün basamakları $0, 1, 2, 6, \ldots$'dir, dolayısıyla $\lvert x - 3 \rvert = \frac17$ olur. 10, 108, 2166 tam sayıları $x$'e daha yakındır. Hepsinin 3'ten farkı, bir $u$ birimiyle $7u$'dur, dolayısıyla $\lvert 10 - 3 \rvert = \lvert 108 - 3 \rvert = \lvert 2166 - 3 \rvert = \frac17$ olur. 3'e olan uzaklık, $\frac17$ limitine yaklaşmaz. İlk adımdan itibaren ona eşittir.
:::

## Bir tam cismin içine dönüşümler

Bir tamlama, Cauchy dizilerinin sınıflarından oluşan bir kümedir. Bir sonraki önerme, onu bildiğimiz bir cismin içinde tanımamızı sağlar.

::: proposition prop:lcmp-extension (Bir gömmenin genişletilmesi)
$K$ ve $L$ mutlak değerleri olan cisimler olsun ve $L$ tam olsun. $\sigma \colon K \to L$, bütün $x \in K$ için $\lvert \sigma(x) \rvert = \lvert x \rvert$ olan bir cisim homomorfizması olsun. O zaman $\sigma$'yı genişleten tam olarak bir sürekli $\hat\sigma \colon \hat K \to L$ dönüşümü vardır. Bu, $\lvert \hat\sigma(x) \rvert = \lvert x \rvert$ olan bir cisim homomorfizmasıdır ve görüntüsü $\sigma(K)$'nin $L$'deki kapanışıdır.
:::

::: proof
$\sigma$ dönüşümü uzaklıkları korur, çünkü $\lvert \sigma(x) - \sigma(y) \rvert = \lvert \sigma(x - y) \rvert = \lvert x - y \rvert$'dir. Demek ki düzgün süreklidir ve @thm:cmpl-extension, $K$'deki her $a_n \to x$ dizisi için $\hat\sigma(x) = \lim \sigma(a_n)$ olan tam olarak bir düzgün sürekli $\hat\sigma$ genişlemesi verir. İki sürekli genişleme yoğun $K$ kümesinde, dolayısıyla her yerde aynıdır.

$a_n \to x$ ve $b_n \to y$ olsun. O zaman $a_n + b_n \to x + y$ ve $a_nb_n \to xy$ olur ve $L$'nin işlemleri süreklidir. Demek ki $\hat\sigma(x + y) = \hat\sigma(x) + \hat\sigma(y)$ ve $\hat\sigma(xy) = \hat\sigma(x)\hat\sigma(y)$'dir. Ayrıca $\hat\sigma(1) = 1$ ve $\lvert \hat\sigma(x) \rvert = \lim \lvert a_n \rvert = \lvert x \rvert$ olur.

Görüntü, kuruluşu gereğince $\sigma(K)$'nin kapanışının içindedir. $\hat\sigma$ uzaklıkları koruduğundan görüntü tam bir uzaydır, dolayısıyla $L$'de kapalıdır. $\sigma(K)$'yi içerir, dolayısıyla kapanışın tamamıdır.
:::

::: lean prop:lcmp-extension
:::

::: corollary cor:lcmp-recognize (Bir tamlama nasıl tanınır) {lean="none: the proof is long and is left to a later pass"}
$L$ bir tam cisim ve $K$, $L$'nin mutlak değeriyle, yoğun bir alt cisim olsun. O zaman içerme, mutlak değeri koruyan bir $\hat K \cong L$ izomorfizmasına genişler.
:::

::: proof
@prop:lcmp-extension gereğince içerme $\hat K \to L$'ye genişler ve görüntü $K$'nin kapanışıdır, bu da $L$'dir. Dönüşüm, her cisim homomorfizması gibi birebirdir.
:::

$\lvert x \rvert^s$ bir mutlak değer olacak biçimde bir $s > 0$ alın ve $K$'nin $\lvert x \rvert$ mutlak değerinin yerine $\lvert x \rvert^s$ koyun. Cauchy dizileri ve limitleri aynı kalır. Demek ki tamlama, bir topolojisi olan bir cisim olarak, yere aittir. $K$'nin bir $v$ yeri için onu $K_v$ ile yazarız.

::: example ex:lcmp-gaussian ($\mathbb{Q}(i)$'nin $\mathbb{Q}_5$'e iki gömmesi)
$x^2 + 1$ polinomunun, Hensel lemması gereğince, $\mathbb{Q}_5$'te iki kökü vardır. Biri $\iota \equiv 2 \pmod 5$, öteki $-\iota \equiv 3$'tür. Bunlar $\sigma(i) = \iota$ ve $\tau(i) = -\iota$ olan iki $\sigma, \tau \colon \mathbb{Q}(i) \to \mathbb{Q}_5$ homomorfizması ve böylece $\mathbb{Q}(i)$ üzerinde iki $\lvert \sigma(x) \rvert_5$ ve $\lvert \tau(x) \rvert_5$ mutlak değeri verir. Bunlar denk değildir. $x = 2 - i$ için $\sigma(x) = 2 - \iota \equiv 0$ ve $\tau(x) = 2 + \iota \equiv 4 \pmod 5$'tir. Demek ki birinci değer 1'den küçüktür, ikincisi 1'dir.

Her ikisi için de görüntü, yoğun olan $\mathbb{Q}$ kümesini içerir. @cor:lcmp-recognize gereğince $\mathbb{Q}(i)$'nin tamlaması her iki kez de $\mathbb{Q}_5$'tir. İki yerin tamlamaları izomorftur, ama aynı cismin içine iki farklı dönüşümden gelirler.
:::

::: pitfall pit:lcmp-abstract (Bir cisim gömmesi yeterli değildir)
@prop:lcmp-extension, $\lvert \sigma(x) \rvert = \lvert x \rvert$ olmasını ya da en azından $\sigma$'nın sürekli olmasını gerektirir. $\mathbb{Q} \to \mathbb{R}$ içermesi bir cisim homomorfizmasıdır ve $\mathbb{R}$ tamdır. $\mathbb{Q}$ üzerindeki 5-adik mutlak değerle bu içerme sürekli bir $\mathbb{Q}_5 \to \mathbb{R}$ dönüşümüne genişlemez. $5^n$ sayıları $\mathbb{Q}_5$'te 0'a yakınsar, görüntüleri ise yakınsamaz.
:::

::: check chk:lcmp-completion
1. $\lvert x - 50 \rvert \leq \frac{1}{125}$ olan bir $x \in \mathbb{Q}_5$ alalım. $\lvert x \rvert$ değerini bulun.
2. 3-adik mutlak değerle $K = \mathbb{Q}$ için $\mathcal{O}_K/9\mathcal{O}_K$'nin kaç elemanı vardır?
3. $\mathbb{Q}(\sqrt 2)$'nin, 7-adik mutlak değeri genişleten bir mutlak değerdeki tamlaması $\mathbb{Q}_7$'ye eşit midir? @sec:lcmp-opening kısmını kullanın.
:::
