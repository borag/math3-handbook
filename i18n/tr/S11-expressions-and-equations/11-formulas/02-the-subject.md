---
title: Bir formülde yalnız bırakılan değişken
source: content/S11-expressions-and-equations/11-formulas/02-the-subject.md
source_hash: "0829bdc6"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir halının alanı $24$ metrekare, uzunluğu $6$ m'dir. Genişliği nedir? $A = lw$ formülü kenarlardan alanı verir, ama burada alanı biliyoruz ve bir kenarı bulmamız gerekiyor. @fig:for-area-rect halıyı gösteriyor.

::: figure fig:for-area-rect {fig=s11-for-area-rect width=0.55}
Alanı $A = 24$ ve uzunluğu $l = 6$ olan bir halı. Genişlik sıra sayısıdır: $24$ kare, her sırada $6$ kare olacak biçimde dizildiğinde $4$ sıra eder.
:::

Sayıları formülde yerlerine koyarız: $24 = 6w$. Burada tek bilinmeyenli bir [[equation|denklem]] vardır ve onu Bölüm 6'daki gibi çözeriz: iki tarafı da 6'ya böleriz ve $w = 4$ buluruz. Birçok halımız varsa aynı bölmeyi harflerle bir kez yapabilir ve $w$ için bir formül elde edebiliriz.

::: definition def:for-subject (Formülde yalnız bırakılan değişken) {lean="none: a word of school language for the letter that stands on its own on the left"}
Bir formülün bir tarafında, genellikle sol tarafında, tek başına duran harf, formülün **yalnız bırakılan değişken**idir. Bir formülü, başka bir harfin yalnız bırakılan değişken olduğu denk bir formüle dönüştürmeye **değişkeni yalnız bırakmak** denir.
:::

$A = lw$ formülünde yalnız bırakılan değişken $A$'dır. $F = 1.8C + 32$ formülünde yalnız bırakılan değişken $F$'dir. Diğer harfleri bildiğinizde formül, yalnız bırakılan değişkeni verir. Başka bir harfi bulmak için o harfi yalnız bırakırsınız.

## Harfler ve sayılar yan yana

Değişkeni yalnız bırakmak için bir denklemden [[equivalent-equations|denk denklemler]] elde etmenizi sağlayan hamleleri kullanırsınız. İki tarafa da aynı işlemi yaparsınız. Yeni yalnız bırakılan değişken dışındaki harfler sayı gibi davranır. @fig:for-side-by-side, $A = lw$ formülünde yalnız bırakılan değişkenin $w$ olması için yapılan işlemleri, @fig:for-rectangle içindeki dikdörtgene ait $15 = 5w$ denkleminin yanında gösteriyor.

::: figure fig:for-side-by-side {fig=s11-for-side-by-side width=0.75}
Aynı adımlar sayılarla ve harflerle. (a) Başlangıç. (b) İki tarafı da $w$'nin önündeki sayıya bölün. (c) Sadeleştirin. (d) $w$ solda olacak şekilde denklemi çevirin.
:::

Böylece $w = \frac{A}{l}$ elde edilir. Halı için, önceki gibi, $w = \frac{24}{6} = 4$ m bulunur. Şeklin her satırında iki sütun da aynı biçimdedir. “İki tarafı da $l$'ye bölün” adımı için $l \ne 0$ gerekir; “5'e bölün” adımı için $5 \ne 0$ gerektiği gibi. Bir dikdörtgende $l > 0$ olduğundan bu adım yapılabilir.

## Ters işlemleri ters sırayla yapın

$F = 1.8C + 32$ formülü $C$'den $F$'yi iki adımda verir: önce $1.8$ ile çarpar, sonra $32$ ekler. $C$'yi yeniden bulmak için adımların ters işlemlerini ters sırayla yaparız. @fig:for-temp-machine iki makine sırasını gösteriyor.

::: figure fig:for-temp-machine {fig=s11-for-temp-machine width=0.75}
(a) $F = 1.8C + 32$ formülü iki makine olarak ve bunların ters işlemlerini ters sırayla yapan makineler. (b) $C = 100$ için iki sıra: ileri yönde $212$, geri yönde $100$.
:::

::: example ex:for-temp-subject (C değişkenini yalnız bırakın)
$F = 1.8C + 32$ formülünde $C$ değişkenini yalnız bırakın.

$$
\begin{aligned} F&=1.8C+32&& \text{başlangıç}\\ F-32&=1.8C&& \text{32 çıkarma}\\ \frac{F-32}{1.8}&=C&& \text{1.8'e bölme}\\ C&=\frac{F-32}{1.8}&& \text{çevirme} \end{aligned}
$$

Bildiğiniz sayılarla deneyin: $F = 212$ için $C = \frac{180}{1.8} = 100$ olur. Sağ tarafı kapatın ve adımları yeniden yapın.
:::

Artık Sam fırında bir şeyler pişirebilir. $F = 350$ için formül $C = \frac{350 - 32}{1.8} = \frac{318}{1.8} \approx 176.7$ verir. Sam fırını yaklaşık $177$ santigrat dereceye ayarlar. Bu, @fig:for-opening içindeki soru işaretinin yerinde duran sayıdır.

Aynı adımlar bu biçimdeki her formül için işe yarar. Bunları harflerle bir kez yazalım.

::: proposition prop:for-linear-subject (y = ax + b formülünde değişkeni yalnız bırakma)
$a$, $b$, $x$, $y$ birer sayı olsun ve $a \ne 0$ olsun. Bu durumda $y = ax + b$ ancak ve ancak $x = \frac{y - b}{a}$ doğru olduğunda doğrudur.
:::

::: proof
$y = ax + b$ olduğunu varsayalım. İki taraftan da $b$ çıkaralım: $y - b = ax$. İki tarafı da $a$'ya bölebiliriz, çünkü $a \ne 0$: $\frac{y - b}{a} = x$. Şimdi $x = \frac{y - b}{a}$ olduğunu varsayalım. İki tarafı da $a$ ile çarpalım: $ax = y - b$. İki tarafa da $b$ ekleyelim: $ax + b = y$. Böylece her denklem diğerinden çıkar.
:::

::: lean prop:for-linear-subject
:::

$F = 1.8C + 32$ için $a = 1.8$ ve $b = 32$ alın. Önerme yine $C = \frac{F - 32}{1.8}$ sonucunu verir.

::: example ex:for-perimeter-subject (Çevre formülünde w değişkenini yalnız bırakın)
$P = 2l + 2w$ formülünde $w$ değişkenini yalnız bırakın.

$$
\begin{aligned} P&=2l+2w&& \text{başlangıç}\\ P-2l&=2w&& 2l \text{ çıkarma}\\ \frac{P-2l}{2}&=w&& \text{2'ye bölme}\\ w&=\frac{P-2l}{2}&& \text{çevirme} \end{aligned}
$$

@fig:for-rectangle ile deneyin: $P = 16$ ve $l = 5$ için $w = \frac{16 - 10}{2} = 3$ olur. Bu doğrudur.
:::

::: pitfall pit:for-wrong-order (Önce son adımın ters işlemini yapın)
Bazı öğrenciler $C = \frac{F}{1.8} - 32$ yazar. Bu yazımda önce çarpmanın, en son da toplamanın ters işlemi yapılır. Sıra yanlıştır. $F = 212$ ile deneyin: $\frac{212}{1.8} - 32 \approx 85.8$ bulursunuz; bu $100$ değildir. $F = 1.8C + 32$ formülünde son adım “32 ekleme”dir, bu yüzden geri dönüşteki ilk adım “32 çıkarma”dır.
:::

::: check chk:for-subject
1. $d = vt$ formülünde yalnız bırakılan değişken hangisidir? $C = 3 + 2k$ formülünde hangisidir?
2. $P = 4s$ formülünde $s$ değişkenini yalnız bırakın.
3. $C = 3 + 2k$ formülünde $k$ değişkenini yalnız bırakın. $C = 15$ ve $k = 6$ ile deneyin.
4. $C = \frac{F - 32}{1.8}$ formülünü kullanarak $C$'nin $F = 50$ için değerini bulun.
:::
