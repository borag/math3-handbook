---
title: Tam sayılar
source: content/F1-proofs/08-integers/01-integer-rules.md
source_hash: "62bdbe50"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal sayılarda toplayabilir ve çarpabilirsiniz ama her zaman çıkaramazsınız: $3 - 5$ bir doğal sayı değildir. $-4$ derece gösteren bir termometre ve 30 avro borcu olan bir banka hesabı, 0'ın altındaki sayılara ihtiyaç duyar. Bu yüzden $-1, -2, -3, \dots$ negatiflerini $\mathbb{N}$'ye ekleriz ve tam sayıları elde ederiz. Onlarla okuldan beri hesap yapıyorsunuz. Bu kısımda kullandığınız kuralları yazıyoruz ve bu kuralları bu bölümdeki ve sonraki bölümdeki ispatların başlangıç noktası olarak alıyoruz.

## Aritmetiğin kuralları

::: definition def:integers (Tam sayılar)
$\dots, -3, -2, -1, 0, 1, 2, 3, \dots$ sayılarına **tam sayı** (integer) denir ve bunların kümesi $\mathbb{Z}$'dir. Her $a, b, c \in \mathbb{Z}$ için $a + b$ toplamı ve $ab$ çarpımı tam sayıdır ve şu kurallar geçerlidir.

1. Sıra önemli değildir: $a + b = b + a$ ve $ab = ba$.
2. Parantezler önemli değildir: $(a + b) + c = a + (b + c)$ ve $(ab)c = a(bc)$.
3. Çarpma toplama üzerine dağılır: $a(b + c) = ab + ac$.
4. Sıfır ve bir: $a + 0 = a$ ve $a \cdot 1 = a$, ayrıca $0 \neq 1$.
5. Negatifler: $a + (-a) = 0$ olacak şekilde bir $-a$ tam sayısı vardır.
:::

::: lean def:integers
:::

$\mathbb{Z}$ harfi, sayılar anlamına gelen Almanca “Zahlen” sözcüğünden gelir. $a + (-b)$ yerine $a - b$ yazarız. $0, 1, 2, \dots$ doğal sayıları negatif olmayan tam sayılardır, yani $\mathbb{N} \subseteq \mathbb{Z}$.

Bu beş kural tam sayılara özgü değildir. Rasyonel sayılar ve gerçek sayılar da bu kurallara uyar. Bu yüzden kurallar, tam sayılar için doğru ama rasyonel sayılar için yanlış olan bir olguyu, örneğin “0 ile 1 arasında hiçbir sayı yoktur” olgusunu ispatlayamaz. Bunun için aşağıdaki sıralama kurallarına ihtiyacımız var. Önce, beş kuralın, sizin ispatsız kullandığınız olguları zaten ispatladığını görelim.

::: proposition prop:int-arith-rules (İlk sonuçlar)
Her $a$ ve $b$ tam sayısı için:

1. $a \cdot 0 = 0$;
2. negatif tektir: $a + x = 0$ ise $x = -a$;
3. $(-1) a = -a$ ve $-(-a) = a$;
4. $(-a)(-b) = ab$.
:::

::: proof
1. Kural 4 ve kural 3 ile $a \cdot 0 = a (0 + 0) = a \cdot 0 + a \cdot 0$ olur. İki tarafa $-(a \cdot 0)$ ekleyin. Sol taraf 0 olur, sağ taraf da kural 2, 5 ve 4 ile $a \cdot 0$ olur. Yani $0 = a \cdot 0$.
2. $a + x = 0$ olsun. İki tarafa $-a$ ekleyin: $(-a) + (a + x) = (-a) + 0$. Kural 2, 1 ve 5 ile sol taraf $((-a) + a) + x = 0 + x = x$ olur, sağ taraf da $-a$'dır. Yani $x = -a$.
3. Kural 3 ve 1. madde ile $a + (-1)a = 1 \cdot a + (-1) a = (1 + (-1)) a = 0 \cdot a = 0$ elde ederiz. 2. madde gereğince $(-1)a = -a$ olur. Ayrıca $(-a) + a = 0$ olduğundan, 2. maddeyi $a$ yerine $-a$ ile uygularsak, $a$ tam sayısı $-a$'nın negatifidir, yani $-(-a) = a$.
4. 3\. madde ile kural 1 ve 2 gereğince $(-a)(-b) = (-1)a(-1)b = (-1)(-1)ab$ olur. 3. madde gereğince $(-1)(-1) = -(-1) = 1$ olur. Yani $(-a)(-b) = ab$.
:::

::: lean prop:int-arith-rules
:::

Madde 4, birçok öğrenciyi şaşırtan “eksi çarpı eksi artı eder” kuralıdır. Burada bu bir anlaşma değildir. Dağılma özelliğinden çıkar: $(-1)(-1)$ 1 olmasaydı, bazı tam sayılar için $a(b + c) = ab + ac$ bozulurdu.

## Sıralama kuralları

Şimdi tam sayıları rasyonel sayılardan ayıran şeyi ekleyelim. Bildiğiniz sıralamada $a \geq 1$ olduğunda $a$ tam sayısına pozitif deriz ve pozitif tam sayıların kümesi $\{1, 2, 3, \dots\}$'dir.

::: definition def:int-order (Tam sayıların sıralaması)
Pozitif tam sayılar $1, 2, 3, \dots$ doğal sayılarıdır. Şu kurallara uyarlar.

6. İki pozitif tam sayının toplamı ve çarpımı pozitiftir.
7. Her $a$ tam sayısı için şunlardan tek biri geçerlidir: $a$ pozitiftir, $a = 0$'dır ya da $-a$ pozitiftir.
8. Boş olmayan her doğal sayı kümesinin bir en küçük elemanı vardır (@thm:well-ordering).

$b - a$ pozitif olduğunda $a < b$, $a < b$ ya da $a = b$ olduğunda $a \leq b$ yazarız.
:::

::: lean def:int-order
:::

Kural 8, Bölüm 7'deki iyi sıralama ilkesidir. Rasyonel sayılar, pozitif tam sayılar yerine pozitif rasyonel sayılarla kural 6 ve 7'ye uyar ama kural 8'e uymaz: pozitif rasyonel sayıların kümesinin en küçük elemanı yoktur (@fig:least-element). 1'den 8'e kadar olan kurallar birlikte tam sayıları betimler ve onlar hakkında başka hiçbir olgu kullanmayız. Bölüm 11 tam sayıları doğal sayılardan kurar ve kuralları ispatlar. Bildiğiniz eşitsizlik kurallarının hepsi kural 6 ve 7'den çıkar. İşte ihtiyacımız olanlar ve ikisinin ispatı.

::: proposition prop:int-order-rules (Eşitsizlik kuralları)
Her $a$, $b$ ve $c$ tam sayısı için:

1. $a < b$ ve $b < c$ ise $a < c$;
2. $a < b$ ise $a + c < b + c$;
3. $a < b$ ve $c > 0$ ise $ac < bc$;
4. $a < b$ ve $c < 0$ ise $ac > bc$;
5. $a \neq 0$ ise $a^2 > 0$; özellikle $1 = 1^2 > 0$.
:::

::: proof
Madde 3 ve 5'i ispatlarız. Diğerlerinin ispatları aynı türdendir ve @exr:int-order-proofs alıştırması bunları ister.

*Madde 3.* $b - a$ ve $c$ sayıları pozitiftir, bu yüzden kural 6 gereğince çarpımları $(b - a) c = bc - ac$ pozitiftir. Yani $ac < bc$.

*Madde 5.* Kural 7 gereğince $a$ pozitiftir ya da $-a$ pozitiftir. İlk durumda $a^2 = a \cdot a$, kural 6 gereğince pozitiftir. İkinci durumda @prop:int-arith-rules ile $a^2 = (-a)(-a)$ olur ve bu, kural 6 gereğince pozitiftir.
:::

::: lean prop:int-order-rules
:::

Madde 4, negatif bir sayıyla çarparken eşitsizliği ters çevirmeniz gerektiğini söyleyen kuraldır: $2 < 3$ ama $(-1) \cdot 2 > (-1) \cdot 3$, yani $-2 > -3$.

## Mutlak değer

$a$ tam sayısının mutlak değeri, $a \geq 0$ ise $\lvert a \rvert = a$, $a < 0$ ise $\lvert a \rvert = -a$'dır. Yani $\lvert 7 \rvert = 7$, $\lvert -7 \rvert = 7$ ve $\lvert 0 \rvert = 0$. Mutlak değer hiçbir zaman negatif değildir ve $\lvert ab \rvert = \lvert a \rvert \lvert b \rvert$: $a$ ve $b$'nin işaretlerinin dört durumunu kontrol edin. $a \neq 0$ için $\lvert a \rvert \geq 1$ olur, çünkü $\lvert a \rvert$ pozitif bir tam sayıdır.

Mutlak değer, sayı doğrusunda $a$'dan 0'a olan uzaklıktır ve $\lvert a - b \rvert$, $a$'dan $b$'ye olan uzaklıktır.

::: proposition prop:int-no-zero-divisors (Sıfır bölen yoktur)
$a$ ve $b$ tam sayılar olsun.

1. $ab = 0$ ise $a = 0$ ya da $b = 0$.
2. $ab = ac$ ve $a \neq 0$ ise $b = c$.
:::

::: proof
1. Karşıt tersi ispatlarız. $a \neq 0$ ve $b \neq 0$ olsun. O zaman $\lvert a \rvert$ ve $\lvert b \rvert$ pozitiftir, bu yüzden $\lvert ab \rvert = \lvert a \rvert \lvert b \rvert$, kural 6 gereğince pozitiftir. $\lvert 0 \rvert = 0$ pozitif olmadığından $ab \neq 0$.
2. $ab = ac$ eşitliğinden $a(b - c) = ab - ac = 0$ elde ederiz. $a \neq 0$ olduğundan 1. madde $b - c = 0$ verir, yani $b = c$.
:::

::: lean prop:int-no-zero-divisors
:::

Madde 2, sadeleştirme kuralıdır. Tam sayılarda genel olarak bölme olmamasına rağmen, $3x = 12$ denklemini “3'e bölerek” çözmenizi sağlayan odur. $a \neq 0$ hipotezi olmadan bu kural bozulur: $0 \cdot 2 = 0 \cdot 5$ ama $2 \neq 5$.

::: example ex:int-between (0 ile 1 arasında tam sayı yoktur)
$0 < n < 1$ olan bir $n$ tam sayısının olmadığını ispatlarız. Böyle bir $n$ pozitif olurdu, dolayısıyla $n \geq 1$ olan bir doğal sayı olurdu ve bu $n < 1$ ile çelişir. İspat, @def:int-order tanımındaki “pozitif” sözcüğünün anlamını kullanır: pozitif tam sayılar 1'den başlayan doğal sayılardır. Buradan, her $a$ tam sayısı için $a$ ile $a + 1$ arasında, ikisinden de farklı hiçbir tam sayı olmadığı çıkar: $a < n < a + 1$ ise $0 < n - a < 1$ olurdu.

Aynı önerme rasyonel sayılar için yanlıştır. $\frac12$ sayısı 0 ile 1 arasındadır. Bu yüzden yalnızca 1'den 7'ye kadar olan kuralları kullanan hiçbir ispat bunu ispatlayamaz, çünkü 1'den 7'ye kadar olan kurallar rasyonel sayılar için de geçerlidir.
:::

::: pitfall pit:int-negative-factor
Sık yapılan bir hata, bir eşitsizliği işaretini bilmediğiniz bir sayıyla çarpmaktır. $a < b$ eşitsizliğinden, $c > 0$ olduğunu bilmiyorsanız $ac < bc$ sonucunu çıkaramazsınız. Örneğin $1 < 2$ ama $1 \cdot (-3) > 2 \cdot (-3)$. Bir ispatta, bir eşitsizliğin iki tarafını $c$ ile çarpmadan önce $c$'nin neden pozitif olduğunu yazın ya da $c > 0$, $c = 0$ ve $c < 0$ durumlarına ayırın.
:::

::: check chk:div-integers
1. 1'den 8'e kadar olan kurallardan hangisi doğal sayılar için bozulur? Hangisi rasyonel sayılar için bozulur?
2. Kuralları kullanarak her $a$ ve $b$ tam sayısı için $(a + b)^2 = a^2 + 2ab + b^2$ olduğunu ispatlayın. Kullandığınız her kuralı belirtin.
3. $a \leq b$ ve $c \leq d$ ise $a + c \leq b + d$ olduğunu ispatlayın.
:::
