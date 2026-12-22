---
title: Fazladan terimli indirgeme bağıntıları
source: content/D1-discrete-mathematics/06-recurrence-relations/04-inhomogeneous.md
source_hash: "99e46bec"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$T_n = 2T_{n-1} + 1$ Hanoi kuralında ve doğrular için $L_n = L_{n-1} + n$ kuralında, diziyi içermeyen fazladan bir $f(n)$ terimi vardır. Böyle bir kural homojen değildir. Bu kısmın yöntemi önce bir çözüm bulur, sonra öteki bütün çözümleri homojen kuraldan elde eder.

## Özel çözümler

@eq:rec-linear ile verilen bir doğrusal indirgeme bağıntısının homojen kısmı, $f(n)$ yerine 0 konmuş aynı kuraldır. Homojen kısmın karakteristik polinomu da aynıdır.

::: theorem thm:inhomogeneous-solution (Homojen olmayan indirgeme bağıntıları)
$(u_n)$, bir doğrusal indirgeme bağıntısının bir çözümü olsun. O zaman bir $(a_n)$ dizisi, ancak ve ancak $(a_n - u_n)$ dizisi bağıntının homojen kısmının bir çözümüyse bir çözümdür.
:::

::: proof
$a_n$ için ve $u_n$ için kuralı yazın ve çıkarın. $f(n)$ terimleri birbirini götürür ve geriye $a_n - u_n$ için homojen kural kalır. Aynı hesap tersten okunursa karşıtı da ispatlar: $a_n - u_n$ homojen kurala uyuyorsa, $u_n$ için kuralı eklemek $a_n$ için tam kuralı verir.
:::

::: lean thm:inhomogeneous-solution
:::

Tek başına alınan bir $(u_n)$ çözümüne özel çözüm denir. Yani çözümler şunlardır:
$$ a_n = u_n + h_n , $$
burada $(h_n)$, homojen kısmın Kısım 2 ve 3'te anlatılan çözümlerini dolaşır. Başlangıç değerleri $h_n$ içindeki sabitleri en sonda, özel çözüm bulunduktan sonra belirler.

Bir özel çözümü nasıl buluruz? $f(n)$'nin bir polinom çarpı bir kuvvet olduğu yaygın durumda, neyi denememiz gerektiğini Kısım 3'teki teori söyler.

::: proposition prop:rec-particular (Bir özel çözüm)
$Q$, $d$. dereceden bir polinom ve $s \ne 0$ olmak üzere fazladan terim $f(n) = Q(n) s^n$ olsun. $m$, $s$'nin $p$ karakteristik polinomunun bir kökü olarak katlılığı olsun; $p(s) \ne 0$ ise $m = 0$ olsun. O zaman indirgeme bağıntısının, $q$ derecesi en çok $d$ olan bir polinom olmak üzere $u_n = n^m q(n) s^n$ biçiminde bir özel çözümü vardır.
:::

::: proof
$(a_n)$ herhangi bir çözüm olsun. $n$ yerine $n + k$ için yazılan @eq:rec-linear kuralı, $L_p a$'nın $g_n = f(n + k) = Q(n + k) s^k \cdot s^n$ olan, yani $d$. dereceden bir polinom çarpı $s^n$ olan $g$ dizisi olduğunu söyler. @lem:rec-step lemmasının 2. maddesi gereğince $\Delta_s$'yi $g$'ye uygulamak polinomun derecesini düşürür, dolayısıyla $d + 1$ adım sıfır dizisini verir. @lem:rec-peel lemması $d + 1$ kez kullanılınca şu olur:
$$ L_{p(x)(x - s)^{d+1}} \, a = \Delta_s \bigl( \Delta_s ( \cdots \Delta_s (L_p a) \cdots ) \bigr) = 0 , $$
yani $a$, $s$'nin katlılığı $m + d + 1$ olan bir kök olduğu $p(x)(x - s)^{d+1}$ polinomuna uyar. @thm:repeated-roots-solution gereğince $a_n$, $\deg q^* < m + d + 1$ olan bir $q^*(n) s^n$ terimi ile $p$'nin öteki $r_j$ kökleri için, $\deg q_j$ o kökün $p$ içindeki katlılığından küçük olan $q_j(n) r_j^n$ terimlerinin toplamıdır. Bu terimler ve $q^*(n) s^n$ içindeki $i < m$ olan $c_i n^i s^n$ terimleri, yine @thm:repeated-roots-solution gereğince homojen kısmın çözümleridir. Bunları $a_n$'den çıkarın. Geriye kalan, @thm:inhomogeneous-solution gereğince hâlâ bir çözümdür ve $\sum_{i=m}^{m+d} c_i n^i s^n = n^m q(n) s^n$ biçimindedir.
:::

::: lean prop:rec-particular
:::

Uygulamada, katsayıları bilinmeyen $n^m q(n) s^n$ ifadesini kuralda yerine koyar ve iki tarafı karşılaştırırız. Önerme, bu denklemlerin bir çözümü olduğunu güvence altına alır.

## Örnekler

::: example ex:rec-hanoi-again (Yine Hanoi)
$T_n = 2T_{n-1} + 1$ için fazladan terim, $d = 0$ ve $s = 1$ ile $1 = 1 \cdot 1^n$ olur. $x - 2$ karakteristik polinomu 1'de sıfır olmadığı için bir $u_n = c$ sabitini deneriz. O zaman $c = 2c + 1$ eşitliği $c = -1$ verir. $T_n = 2T_{n-1}$ homojen kısmının çözümleri $b 2^n$ dizileridir, dolayısıyla $T_n = b 2^n - 1$ olur ve $T_0 = 0$ koşulu $b = 1$ verir. Bu yine @prop:hanoi-moves önermesidir, ama bu kez tahminsiz bulunmuştur.
:::

::: example ex:rec-lines-again (Yine doğrular)
$L_n = L_{n-1} + n$ için fazladan terim, $d = 1$ ve $s = 1$ ile $n = n \cdot 1^n$ olur. Şimdi 1, $x - 1$'in $m = 1$ katlı bir köküdür, bu yüzden $u_n = n(\alpha n + \beta)$ deneriz. Kural şunu ister:
$$ n(\alpha n + \beta) - (n - 1)\bigl(\alpha (n - 1) + \beta\bigr) = \alpha (2n - 1) + \beta = n , $$
yani $2\alpha = 1$ ve $\beta - \alpha = 0$, buradan da $\alpha = \beta = \frac12$ olur. Homojen çözümler sabitlerdir, dolayısıyla $L_n = b + \frac{n(n+1)}{2}$ olur ve $L_0 = 1$ koşulu, @prop:lines-regions önermesindeki gibi $b = 1$ verir. $n^m$ çarpanı olmadan $u_n = \alpha n + \beta$ deneseydik denklemlerin çözümü olmazdı.
:::

::: example ex:rec-exponential-term (Fazladan terim olarak bir kuvvet)
$a_0 = 0$ olmak üzere $a_n = 3a_{n-1} + 2^n$ bağıntısını çözün. Burada $s = 2$, $x - 3$'ün bir kökü değildir, bu yüzden $u_n = c 2^n$ deneriz. Kural $c 2^n = 3c 2^{n-1} + 2^n$ eşitliğini ister, yani $c = \frac32 c + 1$ ve $c = -2$ olur. Böylece $a_n = b 3^n - 2^{n+1}$ olur ve $a_0 = 0$ koşulu $b = 2$ verir:
$$ a_n = 2 \cdot 3^n - 2^{n+1} . $$
Kontrol: $a_1 = 0 + 2 = 2 = 6 - 4$ ve $a_2 = 6 + 4 = 10 = 18 - 8$.
:::

Son örnekteki $2^n$ fazladan terimi $m = 0$ durumudur. 2'nin bir kök olduğu $a_n = 2a_{n-1} + 2^n$ kuralında $c 2^n$ denemesi başarısız olur, $c n 2^n$ ise işe yarar (@exr:rec-inhomogeneous). $f(n)$, $Q(n) s^n$ biçiminde birkaç terimin toplamıysa, kural doğrusal olduğundan her terim için bir özel çözüm bulun ve bunları toplayın.

::: pitfall pit:rec-constants-first
Homojen çözümün sabitlerini ancak özel çözümü ekledikten sonra belirleyin. @ex:rec-hanoi-again örneğinde önce $b 2^n$'yi $T_0 = 0$'a uydurursanız $b = 0$ bulursunuz ve o zaman $0 - 1$ cevap olmaz. Başlangıç değerleri çözümün bir parçasına değil, bütün $u_n + h_n$ çözümüne uygulanır.
:::

::: check chk:rec-inhomogeneous
1. $a_n = 5a_{n-1} + 3$ için @prop:rec-particular önermesi hangi biçimde bir özel çözüm verir? Onu bulun.
2. $a_n = a_{n-1} + n^2$ için hangi biçimi verir ve $\alpha n^2 + \beta n + \gamma$ denemesi neden başarısız olur?
3. $a_0 = 1$ olmak üzere $a_n = 2a_{n-1} + 3$ bağıntısını çözün.
:::
