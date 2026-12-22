---
title: ax = b biçimi
source: content/S11-expressions-and-equations/12-how-many-solutions/02-the-form-ax-equals-b.md
source_hash: "df01b818"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bu bölümdeki her birinci dereceden denklem, sonunda bir tarafında bilinmeyen, diğer tarafında bir sayı olan kısa bir denkleme dönüştü. Şu üçüne bakın: $3x = 12$, $0x = 5$ ve $0x = 0$. @fig:how-axb bunları terazilerle gösteriyor. Birincisinde üç kutu on iki birimi dengeler. Son ikisinde sol kefede hiç kutu yoktur, çünkü $0x$, her $x$ için $0$ olur.

::: figure fig:how-axb {fig=s11-how-axb width=0.9}
$ax = b$ biçiminde üç denklem. (a) Her kutunun ağırlığı $4$ olduğunda $3x = 12$ dengededir. (b) $0x = 5$ denkleminde sol kefe boş, sağda $5$ birim vardır; bu yüzden her $x$ için sağa eğilir. (c) $0x = 0$ denkleminde iki kefe de boştur, bu yüzden her $x$ için dengededir.
:::

$x$'in önündeki $a$ sayısı durumu belirler. $a$, $0$ değilse ona bölebilirsiniz. $a$, $0$ ise sol taraf her sayı için $0$ olur ve bakılacak yalnızca $b$ kalır.

## Teorem

Teoremde $a$ ve $b$ sabit sayılar, $x$ ise bilinmeyendir.

::: theorem thm:how-ax-b (ax = b denkleminin üç durumu)
$a$ ve $b$ sayı olsun.

(a) $a \ne 0$ ise $ax = b$ denkleminin tam olarak bir çözümü vardır: $x = \frac{b}{a}$.

(b) $a = 0$ ve $b \ne 0$ ise $ax = b$ denkleminin hiç çözümü yoktur.

(c) $a = 0$ ve $b = 0$ ise her sayı $ax = b$ denkleminin çözümüdür.
:::

::: proof
(a) $a \ne 0$ olsun. $ax = b$ denkleminin her iki tarafını $a$'ya bölün. Bu, Bölüm 5'teki bir hamledir ve $0$ olmayan bir sayıyla yapılır; bu yüzden çözüm kümesini korur. Yeni denklem $x = \frac{b}{a}$ olur ve tek çözümü $\frac{b}{a}$'dır. Demek ki $ax = b$ denkleminin tek çözümü budur. Kontrol: $a \cdot \frac{b}{a} = b$.

(b) $a = 0$ ve $b \ne 0$ olsun. Her $x$ sayısı için sol taraf $0 \cdot x = 0$ olur. Sağ taraf $b$'dir ve $0$ değildir. Böylece iki taraf her sayı için birbirinden farklıdır ve hiçbir sayı çözüm değildir.

(c) $a = 0$ ve $b = 0$ olsun. Her $x$ sayısı için sol taraf $0 \cdot x = 0$, sağ taraf da $0$ olur. Böylece cümle her sayı için doğrudur ve denklem bir özdeşliktir.
:::

::: lean thm:how-ax-b
:::

Bu üç durum, $a$ ve $b$ sayılarının bütün ikililerini kapsar: ya $a \ne 0$ olur ya da $a = 0$; sonra ya $b \ne 0$ olur ya da $b = 0$. @fig:how-decide iki soruyu sıraya koyar.

::: figure fig:how-decide {fig=s11-how-decide width=0.7}
İki soru, $ax = b$ denkleminin çözüm kümesini belirler. Önce $a \ne 0$ olup olmadığını sorun. Değilse $b = 0$ olup olmadığını sorun.
:::

::: example ex:how-three-cases (Teoremin üç denkleme uygulanması)
Adım 1. $-4x = 10$. Burada $a = -4 \ne 0$ olduğundan tek çözüm $x = \frac{10}{-4} = -\frac{5}{2}$ olur.

Adım 2. $0x = -7$. Burada $a = 0$ ve $b = -7 \ne 0$ olduğundan çözüm yoktur.

Adım 3. $0x = 0$. Burada $a = 0$ ve $b = 0$ olduğundan her sayı çözümdür.
:::

::: pitfall pit:how-divide-by-a (a = 0 iken a'ya bölmeyin)
Bazı öğrenciler $0x = 5$ denkleminden $x = \frac{5}{0}$ yazar. Ama $\frac{5}{0}$ bir sayı değildir. $a$'ya yalnızca (a) durumunda bölebilirsiniz. $a = 0$ olduğunda $b$'ye bakın ve (b) ya da (c) durumunu kullanın.
:::

## Her birinci dereceden denklem bu biçime getirilebilir

Bir birinci dereceden denklemin her iki tarafında da bir [[linear-expression|birinci dereceden ifade]] bulunur. Bölüm 5'teki hamlelerle onu $ax = b$ biçimine getirebilirsiniz:

- her iki tarafta parantezleri açın ve benzer terimleri toplayın;
- sağ taraftaki $x$'li terimi her iki taraftan çıkarın;
- sol taraftaki sayıyı her iki taraftan çıkarın.

Her hamle çözüm kümesini korur. Böylece sonda elde edilen $ax = b$ denklemi, ilk denklemle aynı çözümlere sahiptir. Teorem de kaç çözüm olduğunu söyler.

::: example ex:how-reduce (Üç denklemin ax = b biçimine getirilmesi)
$5x - 2(x - 4) = x + 2$ denklemini çözün.

$$
\begin{aligned} 5x - 2(x - 4) &= x + 2 && \text{denklem} \\ 3x + 8 &= x + 2 && \text{Adım 1: açma ve toplama} \\ 2x + 8 &= 2 && \text{Adım 2: her iki taraftan } x \text{ çıkarın} \\ 2x &= -6 && \text{Adım 3: her iki taraftan } 8 \text{ çıkarın} \end{aligned}
$$

Adım 4: teoremi kullanın. Burada $a = 2$ ve $b = -6$ olduğundan tek çözüm $x = -3$ olur. Kontrol: $5 \cdot (-3) - 2 \cdot (-7) = -1$ ve $-3 + 2 = -1$.

Aynı adımlar $3(x + 2) - x = 2x + 1$ denklemini $0x = -5$ biçimine getirir; bu denklemin çözümü yoktur. $4(x - 1) + 2 = 2(2x - 1)$ denklemini de $0x = 0$ biçimine getirir; bu bir özdeşliktir. @fig:how-reduce üç sonucu listeler.
:::

::: figure fig:how-reduce {fig=s11-how-reduce width=0.85}
Üç birinci dereceden denklem ve hamlelerin verdiği $ax = b$ biçimi. $a$ ve $b$ sayıları çözümleri belirler.
:::

::: example ex:how-not-linear (Örnek olmayan bir durum: ax = b biçimine getirilemeyen bir denklem)
$x^2 = 4$ denklemi birinci dereceden değildir, çünkü $x$'in karesini içerir. Bölüm 5'teki hiçbir hamle onu $ax = b$ biçimine getiremez ve teorem uygulanmaz. İki çözümü vardır: $-2$ ve $2$. Birinci dereceden bir denklemin ise tam olarak iki çözümü olamaz.
:::

Son cümle teoremden çıkar. Birinci dereceden bir denklem $ax = b$ biçimine getirilebilir. $ax = b$ denkleminin ise ya tek bir çözümü vardır, ya hiç çözümü yoktur ya da her sayı çözümdür. Bu yüzden iki ya da üç çözümü olamaz.

::: pitfall pit:how-collect-first (Karar vermeden önce toplayın)
$3x + 2 = x + 2x + 2$ denkleminde iki taraf farklı görünür. Ama sağdaki benzer terimleri toplayın: $x + 2x = 3x$. O zaman denklem $3x + 2 = 3x + 2$ olur; bu bir özdeşliktir. Kaç çözümü olduğuna karar vermeden önce denklemi $ax = b$ biçimine getirin.
:::

::: check chk:how-form
1. $7x = 0$, $0x = 7$ ve $0x = 0$ denklemlerinin çözüm kümelerini yazın.
2. $2(3x - 1) = 6x + 4$ denklemini $ax = b$ biçimine getirin ve çözüm kümesini yazın.
3. $4x - (x - 5) = 3x + 5$ denklemini $ax = b$ biçimine getirin ve çözüm kümesini yazın.
4. Birinci dereceden bir denklemin iki çözümü tam olarak $1$ ve $2$ olabilir mi? Nedenini açıklayın.
:::
