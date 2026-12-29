---
title: Doğru hız
source: content/F13-proof-theory/09-bounded-arithmetic/03-barm-smash.md
source_hash: "08fe39f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$+$ ve $\cdot$ ile terimlerin değerlerinin uzunluğu, yaklaşık olarak $x$'in uzunluğunun sabit bir katıdır. $2^x$ fonksiyonunun değerlerinin uzunluğu ise $x$'in kendisi kadar büyüktür. Bu kısım ortayı bulur: yinelemelerinin uzunlukları, $x$'in uzunluğunun polinomları olan yeni bir işlem.

## Sabit bir çarpan neden yetmez?

$n$ basamak alan ve, elle çarpma yaparken sizin yaptığınız gibi, $n$ satırlı ve $n$ sütunlu bir tablo yapan bir program düşünün. Tablonun tamamından tek sayı olarak söz etmek istersek bu sayının yaklaşık $n \cdot n$ basamağı olur. $+$ ve $\cdot$ ile yapılan hiçbir terim bu kadar büyük değildir, dolayısıyla Parikh teoremi gereğince $\mathsf{I}\Delta_0$ teorisi her $x$ için bir tablonun var olduğunu ispatlayamaz. *Uzunlukları* çarpan bir işleme ihtiyacımız vardır.

## Uzunluklar ve yeni işlem

Bundan sonra basamaklar ikili basamaklardır. Örneğin 5, 101 olarak, 9 da 1001 olarak yazılır.

::: definition def:barm-smash (Uzunluk ve smash) {lean="none: the length is Nat.size in Mathlib, and the operation is not there"}
Bir $x$ sayısının $|x|$ *uzunluğu*, ikili basamaklarının sayısıdır ve $|0| = 0$'dır. Şu fonksiyona **smash fonksiyonu** (smash function) denir:
$$ x \mathbin{\#} y = 2^{|x| \cdot |y|} . $$
:::

Demek ki $|x|$, $x < 2^n$ olan en küçük $n$'dir. $2^n$ sayısının $n + 1$ basamağı vardır: bir 1 ve $n$ sıfır. Dolayısıyla
$$ |x \mathbin{\#} y| = |x| \cdot |y| + 1 . $$ {#eq:barm-smash-length}

::: example ex:barm-smash (Değerler)
$|5| = 3$ ve $|9| = 4$'tür. Demek ki $5 \mathbin{\#} 9 = 2^{3 \cdot 4} = 4096$'dır ve bu, 13 basamaklı bir sayıdır. Yalnızca uzunluklar önemlidir, bu yüzden $4 \mathbin{\#} 15$ de 4096'dır. İki küçük durum: $x \mathbin{\#} 0 = 2^0 = 1$'dir ve $x \mathbin{\#} 1 = 2^{|x|}$, ikinin $x$'ten büyük en küçük kuvvetidir.

Şimdi işlemi tekrar tekrar uygulayın. $x = 99\,999$ için $|x| = 17$'dir.

| Terim | $x = 99\,999$ için uzunluk | $\lvert x \rvert = n$ için uzunluk |
| --- | --- | --- |
| $x$ | 17 | $n$ |
| $x \cdot x$ | 34 | en çok $2n$ |
| $x \mathbin{\#} x$ | 290 | $n^2 + 1$ |
| $x \mathbin{\#} (x \mathbin{\#} x)$ | 4931 | $n^3 + n + 1$ |
| $x \mathbin{\#} (x \mathbin{\#} (x \mathbin{\#} x))$ | 83 828 | $n^4 + n^2 + n + 1$ |
| $2^x$ | 100 000 | en az $2^{n - 1} + 1$ |
:::

Her yeni $\#$ sembolü $n$'nin üssünü bir artırır. Sonraki önerme, bu yolla bütün polinomları elde ettiğimizi ve daha uzun hiçbir şey elde etmediğimizi söyler.

::: proposition prop:barm-growth (Terimler ve polinomlar) {lean="none: planned for the Lean module of this chapter, and not yet done"}

1. $0, S, +, \cdot, \#$ sembolleriyle yapılan her $t(\vec{x})$ terimi için, katsayıları $\mathbb{N}$'de olan ve bütün $\vec{x}$'ler için $|t(\vec{x})| \le p(|x_1|, \dots, |x_k|)$ koşulunu sağlayan bir $p$ polinomu vardır.
2. Katsayıları $\mathbb{N}$'de olan her $p$ polinomu için, bütün $\vec{x}$'lerde $p(|x_1|, \dots, |x_k|) < |t(\vec{x})|$ olan böyle bir $t(\vec{x})$ terimi vardır. Demek ki $t(\vec{x})$, en çok $p(|x_1|, \dots, |x_k|)$ basamağı olan her sayıdan büyüktür.
:::

::: proof

1. Terim üzerinde tümevarım kullanırız. 0 için 0 polinomunu, $x_i$ için $|x_i|$'yi alın. İşlemler için şunlar geçerlidir:
$$ |S(x)| \le |x| + 1 , \quad |x + y| \le |x| + |y| + 1 , \quad |x \cdot y| \le |x| + |y| , \quad |x \mathbin{\#} y| = |x| \cdot |y| + 1 . $$
Üçüncü eşitsizlik doğrudur, çünkü $x < 2^{|x|}$ ve $y < 2^{|y|}$, $x \cdot y < 2^{|x| + |y|}$ verir. İlk ikisi benzerdir. $p$ ve $q$, $t$ ve $s$'ye aitse $p + 1$, $p + q + 1$, $p + q$ ve $p \cdot q + 1$ polinomları sırasıyla $S(t)$, $t + s$, $t \cdot s$ ve $t \mathbin{\#} s$'ye aittir. Burada, katsayıları $\mathbb{N}$'de olan polinomların argümanları büyürken azalmadığını kullanırız.

2. Bir polinom, sabitlerden ve değişkenlerden toplamlar ve çarpımlarla yapılır, bu yüzden bu kuruluş üzerinde tümevarım kullanırız. Bir $c$ sabiti için, $c$'den çok basamağı olan bir sayı terimi alın. $|x_i|$ değişkeni için, $|x_i| + 1$ basamağı olan $x_i + x_i + \bar{1}$'i alın. Şimdi $p < |t|$ ve $q < |s|$ olsun. O zaman $p + 1 \le |t|$ ve $q + 1 \le |s|$'dir, dolayısıyla
$$ p + q < (p + 1) \cdot (q + 1) \le |t| \cdot |s| < |t \mathbin{\#} s| . $$
Ayrıca $p \cdot q < (p + 1) \cdot (q + 1)$'dir. Demek ki aynı $t \mathbin{\#} s$ terimi hem toplam hem çarpım için iş görür. Son iddia için: Basamak sayısı $t(\vec{x})$'inkinden az olan bir sayı $t(\vec{x})$'ten küçüktür.
:::

Örneğin $n = |x|$ ile $n \cdot n + 3$ polinomunu alın. 8'in 4 basamağı olduğundan ispat $\bigl( (x + x + 1) \mathbin{\#} (x + x + 1) \bigr) \mathbin{\#} 8$ terimini verir. $x = 5$ için bu terimin uzunluğu $(4 \cdot 4 + 1) \cdot 4 + 1 = 69$, polinomun değeri ise 12'dir. Demek ki ispat cömerttir ve bunun zararı yoktur.

@fig:barm-smash, bölüm başındaki dört uzunluğu $n$'nin fonksiyonları olarak karşılaştırır.

::: figure fig:barm-smash {fig=f13-barm-smash width=0.95}
$n$ basamaklı en büyük $x$ için dört sayının uzunluğu. İki eksenin de ölçeğinde her adım bir sabitle çarpar. Bu ölçekte bir polinom neredeyse bir doğru olur, $2^x$'in uzunluğu ise yukarı bükülür ve her doğruyu geride bırakır.
:::

$\#$ sembolünü E. Nelson ortaya koydu [@buss1998fragments, Kısım 1.3.3]. Yalnızca $+$ ve $\cdot$ sembolleri olan bir teoride bunun yerine, bütün $x$ ve $y$'ler için $x \mathbin{\#} y$ sayısının var olduğunu söyleyen aksiyom eklenebilir. J. Paris ve A. Wilkie bu türden bir aksiyomla çalıştı [@buss1995a]. Biz sembolü alıyoruz, çünkü o zaman terimlerimizin büyüklüğü baştan doğru olur.

::: check chk:barm-smash

1. $|12|$, $|16|$ ve $12 \mathbin{\#} 16$'yı hesaplayın.
2. Bütün $x, y, z$'ler için $(x \mathbin{\#} y) \mathbin{\#} z$, $x \mathbin{\#} (y \mathbin{\#} z)$'ye eşit midir?
3. Bir teorinin sembolleri $0, S, +, \cdot, \#$ olsun ve Parikh teoreminin onun için geçerli olduğunu varsayalım. Bu teori, bütün $x$'ler için $2^x$'in var olduğunu ispatlayabilir mi?
:::
