---
title: Sorudaki harfler
source: content/S11-expressions-and-equations/12-how-many-solutions/04-letters-in-the-question.md
source_hash: "3fb9bce7"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir sınıfa “$ax = 6$ denklemini çözün” görevi verilir. Bir öğrenci $a = 2$ alır ve $x = 3$ bulur. Başka bir öğrenci $a = 3$ alır ve $x = 2$ bulur. Üçüncü bir öğrenci $a = 0$ alır ve çözüm olmadığını bulur. Burada $a$ harfi bilinmeyen değildir. Çözüme başlamadan önce belirlenen bir sayının yerine geçer ve $a$'nın her değeri farklı bir denklem verir. @fig:how-param-lines bu denklemlerden bazılarını tek bir grafikte gösterir. Çözüm, $y = ax$ doğrusunun $y = 6$ doğrusuyla kesiştiği yerdeki $x$ değeridir.

::: figure fig:how-param-lines {fig=s11-how-param-lines width=0.6}
$a = -2$, $1$, $2$ ve $3$ için $y = ax$ doğruları, $y = 6$ doğrusuyla $x = \frac{6}{a}$ noktasında kesişir. $a = 0$ için $y = 0x$ doğrusu $x$ eksenidir ve $y = 6$ doğrusuyla hiç kesişmez.
:::

## Sabit bir harf

::: definition def:how-parameter (Parametre) {lean="none: a word for a use of letters, not a statement"}
Bir denklemde sabit bir sayının yerine geçen ve değerini aramadığımız harfe **parametre** denir. Parametrenin her değeri bir denklem verir. [[unknown|Bilinmeyen]] ise değerini bulmaya çalıştığımız harftir.
:::

$ax = 6$ denkleminde $a$ harfi parametre, $x$ harfi bilinmeyendir. Parametreli bir denklemi çözmek, parametrenin her değeri için çözüm kümesini vermektir. @sec:the-form-ax-equals-b içindeki teorem nereye bakacağınızı söyler: $x$'in katsayısını $0$ yapan değerlere.

::: example ex:how-ax-six (ax = 6 denklemi)
Adım 1: özel değerleri bulun. $x$'in katsayısı $a$'dır. Yalnızca $a = 0$ için $0$ olur.

Adım 2: $a \ne 0$ durumu. Teoremin (a) maddesine göre tek çözüm $x = \frac{6}{a}$ olur.

Adım 3: $a = 0$ durumu. Denklem $0x = 6$ olur. (b) maddesine göre çözüm yoktur.
:::

@fig:how-param-table, parametrenin bazı değerleri için çözümleri listeler. Ayrıca parametresi $k$ olan ikinci bir denklemi, $(k - 2)x = k - 2$ denklemini de listeler.

::: figure fig:how-param-table {fig=s11-how-param-table width=0.75}
Üstte: $a = -3$ ile $3$ arasındaki değerler için $ax = 6$ denkleminin çözümü. Çerçeve içindeki $a = 0$ sütununda çözüm yoktur. Altta: $k = 0$ ile $4$ arasındaki değerler için $(k - 2)x = k - 2$ denkleminin çözümü. Çerçeve içindeki $k = 2$ sütununda her sayı çözümdür.
:::

::: example ex:how-k-minus-two ((k - 2)x = k - 2 denklemi)
Adım 1: özel değerleri bulun. $x$'in katsayısı $k - 2$'dir. Yalnızca $k = 2$ için $0$ olur.

Adım 2: $k \ne 2$ durumu. O zaman $k - 2 \ne 0$ olur, bu yüzden ona bölebilirsiniz. Tek çözüm $x = \frac{k - 2}{k - 2} = 1$ olur.

Adım 3: $k = 2$ durumu. Denklem, bir özdeşlik olan $0x = 0$ olur. Her sayı çözümdür.
:::

Böylece bu denklemin cevabında iki durum vardır: her $k \ne 2$ için tek çözüm $x = 1$'dir; $k = 2$ için ise her sayı çözümdür.

## Parametreli bir denklem için plan

::: example ex:how-m-plan (İki tarafta da parametre)
$mx + 4 = 2x + m$ denklemini, $m$ parametresinin her değeri için $x$ bilinmeyenine göre çözün.

$$
\begin{aligned} mx + 4 &= 2x + m && \text{denklem} \\ mx - 2x + 4 &= m && \text{Adım 1: her iki taraftan } 2x \text{ çıkarın} \\ (m - 2)x &= m - 4 && \text{Adım 2: her iki taraftan } 4 \text{ çıkarın, } x \text{ parantezine alın} \end{aligned}
$$

Adım 3: $m \ne 2$ durumu. Tek çözüm $x = \frac{m - 4}{m - 2}$ olur. Örneğin $m = 6$ için $x = \frac{2}{4} = \frac{1}{2}$ olur. Kontrol: $6 \cdot \frac{1}{2} + 4 = 7$ ve $2 \cdot \frac{1}{2} + 6 = 7$.

Adım 4: $m = 2$ durumu. Denklem $0x = -2$ olur, bu yüzden çözüm yoktur.
:::

Planın dört adımı vardır. Denklemi $ax = b$ biçimine getirin. Burada $a$ ve $b$, parametre cinsinden ifadelerdir. $a$'yı $0$ yapan parametre değerlerini bulun. Diğer değerler için $a$'ya bölün. Her özel değer için $b$'ye bakın ve teoremin (b) ya da (c) maddesini kullanın.

::: example ex:how-not-parameter (a harfi bu kez parametre değil, bilinmeyen)
$ax = 6$ hakkında yeni bir soru sorun: $x = 2$, hangi $a$ için bir çözümdür? Şimdi $x$, $2$'de sabittir ve $2a = 6$ denklemini $a$ için çözersiniz. Cevap $a = 3$'tür. Bu soruda $a$ bilinmeyendir, parametre değildir. Bir harfin parametre mi bilinmeyen mi olduğunu adı değil, soru belirler.
:::

::: pitfall pit:how-divide-by-parameter (0 olabilen bir parametreye bölmeyin)
Bir öğrenci $(k - 2)x = k - 2$ denkleminde $k - 2$'ye böler ve her $k$ için “$x = 1$” yazar. Bu, $k = 2$ durumunu gözden kaçırır; bu durumda $0$'a bölme yapılır ve her sayı çözümdür. Parametre cinsinden bir ifadeye bölmeden önce, onu $0$ yapan değerleri bulun.
:::

::: pitfall pit:how-every-case (Her değer için cevap verin)
$ax = 6$ için “$x = \frac{6}{a}$” cevabı eksiktir, çünkü $a = 0$ hakkında hiçbir şey söylemez. Cevabı, @ex:how-ax-six içindeki gibi, parametrenin her değerini kapsayan durumlar listesi olarak yazın.
:::

::: check chk:how-parameter
1. $px = 10$ denklemini $p$ parametresinin her değeri için çözün.
2. Hangi $t$ değeri için $(t + 1)x = 3$ denkleminin çözümü yoktur?
3. $(c - 5)x = 2c - 10$ denklemini $c$'nin her değeri için çözün.
4. Hangi $b$ değeri için $bx = 12$ denkleminin çözümü $x = 4$ olur?
:::
