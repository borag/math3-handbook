---
title: Eşit polinomlar
source: content/S17-functions-and-graphs/08-remainder-factor/04-rft-identity.md
source_hash: "b969e9e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

S15, Bölüm 3'te bir soru sormuştuk. Standart biçimde yazılmış ve katsayıları aynı olan iki polinom her sayıda aynı değeri alır. Peki iki polinom her sayıda aynı değeri alıyorsa, katsayıları da aynı mıdır? S15 bunu birinci dereceden polinomlar için ve Bölüm 6'nın yardımıyla ikinci dereceden polinomlar için ispatladı (@exr:poly-equal-quadratic). Cevabın bütün polinomlar için evet olduğunu söyledi ama genel durumu ispatlamadı. Şimdi bunu ispatlayabiliriz ve çok daha azına ihtiyacımız var: birkaç sayıda eşit değerler yeterlidir.

## Özdeşlik teoremi

::: theorem thm:rft-identity (Yeterince çok noktada aynı değeri alan polinomlar)
$p$ ve $q$ birer polinom olsun ve her biri ya 0 ya da en çok $n$ dereceli olsun. $n + 1$ farklı $a$ sayısı için $p(a) = q(a)$ olsun. O zaman $p$ ile $q$'nun katsayıları aynıdır. Özellikle, her sayıda aynı değeri alan iki polinomun katsayıları aynıdır.
:::

::: proof
$d = p - q$ olsun. @prop:poly-degree-sum gereği $d$ ya 0'dır ya da en çok $n$ derecelidir. $n + 1$ sayının her birinde $d(a) = p(a) - q(a) = 0$ olur. Demek ki $d$'nin $n + 1$ farklı kökü vardır ve bu sayı $n$'den büyüktür. @cor:rft-zero gereği $d$ sıfır polinomudur. Yani $p$ ile $q$'nun aynı dereceli terimlerinin katsayıları arasındaki fark hep 0'dır; bu katsayılar eşittir.

Son cümle için, $n$ derecelerin büyüğü olsun; ikisi de 0 ise $n = 0$ alın. Her sayıda eşit değer, $0, 1, \ldots, n$ gibi $n + 1$ farklı sayıda da eşit değer verir.
:::

$(x + 1)^2 = x^2 + 2x + 1$ gibi, her $x$ sayısı için doğru olan bir eşitliğe *özdeşlik* denir. Teorem, polinomlar arasındaki bir özdeşliğin katsayıların eşit olmasıyla aynı şey olduğunu söyler. Bu yüzden bir polinomun yalnızca bir standart biçimi vardır: aynı fonksiyonu iki farklı katsayı listesiyle yazamayız.

$n + 1$ sayısı daha küçük olamaz. En çok $n$ dereceli iki polinom $n$ farklı noktada aynı değeri alıp yine de farklı olabilir.

::: example ex:rft-agree
Teorem burada kullanılamaz. $x^3$ ve $x$ polinomları $-1$, 0 ve 1'de aynı değerleri alır (@fig:rft-agree). Katsayıları farklıdır. Bir çelişki yoktur: ikisi de en çok 3 derecelidir, bu yüzden teorem dört sayı ister ve dördüncü sayı olan 2'de $8 \ne 2$ buluruz. Aynı biçimde, $x^2$ ile $3x - 2$ polinomlarının değerleri $x = 1$ ve $x = 2$ için eşittir; ama bunlar, derecesi en çok 2 olan iki farklı polinomdur.
:::

::: figure fig:rft-agree {fig=s17-rft-agree width=0.8}
$y = x^3$ ve $y = x$ grafikleri. $-1$, 0 ve 1 üzerindeki üç noktada kesişirler ve başka yerde kesişmezler. Üç noktada aynı değeri alan, en çok 3 dereceli iki polinom farklı olabilir.
:::

## Katsayıları karşılaştırmak

Teorem, bilinmeyen sayıları bulmak için bir yöntem verir. Bir polinomu, bilinmeyen katsayılı verilmiş bir biçimde yazmak istediğimizi düşünün. Biçimi açarız ve özdeşlik teoremi, $x$'in her kuvvetinin katsayılarının eşit olması gerektiğini söyler. Bu, her kuvvet için bir denklem verir.

::: definition def:rft-undetermined (Belirsiz katsayılar yöntemi)
**Belirsiz katsayılar yöntemi**, polinomlar arasındaki bir özdeşlikte bilinmeyen sayıları bulur. İki tarafı da standart biçimde yazın ve $x$'in her kuvvetinin katsayılarını birbirine eşitleyin. Katsayı yerine seçilen sayılardaki değerleri de karşılaştırabiliriz.
:::

Yöntemin iki biçimi de @thm:rft-identity üzerine kuruludur. Eşit katsayılar aynı polinomu verir. Yeterince çok sayıda eşit değer de aynı polinomu verir.

::: example ex:rft-shift-form
$x^2 + 5x + 7$ polinomunu $x + 1$'in kuvvetleri cinsinden, yani $a(x + 1)^2 + b(x + 1) + c$ biçiminde yazın. Açın:
$$ a(x + 1)^2 + b(x + 1) + c = a\,x^2 + (2a + b)\,x + (a + b + c). $$
Katsayılar $x^2 + 5x + 7$ polinomununkiler olmalıdır, bu yüzden
$$ a = 1, \qquad 2a + b = 5, \qquad a + b + c = 7. $$
Böylece $a = 1$, $b = 3$ ve $c = 3$ bulunur ve $x^2 + 5x + 7 = (x + 1)^2 + 3(x + 1) + 3$ olur.
:::

Değerleri karşılaştırmak çoğu zaman daha hızlıdır. Burada $x = -1$ iki terimi 0 yapar ve hemen $c = (-1)^2 + 5(-1) + 7 = 3$ verir.

::: example ex:rft-partial
Şu eşitliği sağlayan $A$ ve $B$ sayılarını bulun:
$$ \frac{1}{x(x + 1)} = \frac{A}{x} + \frac{B}{x + 1} \quad \text{burada } x \ne 0, -1. $$
$x(x + 1)$ ile çarpın: her $x \ne 0, -1$ için $1 = A(x + 1) + Bx$ olmalıdır. İki taraf da ya 0'dır ya da en çok 1 derecelidir ve birçok sayıda aynı değeri alırlar, bu yüzden @thm:rft-identity gereği aynı polinomdurlar. Şimdi her sayıda, 0 ve $-1$'de de aynı değeri alırlar. $x = 0$ için $1 = A$ buluruz. $x = -1$ için $1 = -B$ buluruz, yani $B = -1$. Böylece
$$ \frac{1}{x(x + 1)} = \frac{1}{x} - \frac{1}{x + 1}. $$
:::

“Şimdi her sayıda aynı değeri alırlar” adımı teoremi gerektirir. $1 = A(x + 1) + Bx$ eşitliği başta yalnızca $x \ne 0, -1$ için doğruydu. Özdeşlik teoremi olmasaydı bu eşitlikte $x = 0$ yazamazdık.

Bu biçim toplamlarda işe yarar. Örneğin,
$$ \frac{1}{1 \cdot 2} + \frac{1}{2 \cdot 3} + \cdots + \frac{1}{99 \cdot 100} = \left(1 - \frac{1}{2}\right) + \left(\frac{1}{2} - \frac{1}{3}\right) + \cdots + \left(\frac{1}{99} - \frac{1}{100}\right) = 1 - \frac{1}{100}. $$
Ortadaki bütün terimler birbirini götürür ve toplam $\frac{99}{100}$ olur.

::: example ex:rft-cubic-form
$x^3 = a(x - 1)^3 + b(x - 1)^2 + c(x - 1) + d$ eşitliğini sağlayan $a$, $b$, $c$ ve $d$ sayılarını bulun. $t = x - 1$ deyin, yani $x = t + 1$:
$$ (t + 1)^3 = t^3 + 3t^2 + 3t + 1. $$
İki taraf da $t$'nin polinomudur ve özdeşlik teoremi $a = 1$, $b = 3$, $c = 3$ ve $d = 1$ verir. $x = 2$ için kontrol edin: $1 + 3 + 3 + 1 = 8 = 2^3$.
:::

## Özdeşlikler ve denklemler

Bir özdeşlik her sayıda doğrudur, bir denklem ise bazı sayılarda doğrudur. Yöntem, katsayıları yalnızca bir özdeşlik için karşılaştırır.

::: pitfall pit:rft-compare
$x^2 = 3x - 2$ denklemi $x = 1$ ve $x = 2$ için doğrudur. Burada katsayıları karşılaştırmayın: $x^2$ için $1 = 0$ yanlıştır ama denklemin yine de kökleri vardır. Katsayıları yalnızca iki tarafın her sayıda ya da dereceden daha çok sayıda aynı değeri alması gerektiğinde karşılaştırın.
:::

::: check chk:rft-identity
1. $a(x - 2)^2 + b(x - 2) + c = x^2 - x + 1$ eşitliğini her $x$ için sağlayan $a$, $b$ ve $c$ sayılarını bulun.
2. En çok 4 dereceli iki polinom 0, 1, 2, 3 ve 4'te aynı değeri alıyor. Eşit midirler? Yalnızca 0, 1, 2 ve 3'te aynı değeri alsalardı ne olurdu?
3. $\frac{3}{x(x + 3)} = \frac{A}{x} + \frac{B}{x + 3}$ eşitliğini sağlayan $A$ ve $B$ sayılarını bulun.
:::
