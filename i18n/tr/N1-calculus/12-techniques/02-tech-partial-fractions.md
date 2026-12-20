---
title: Kısmi kesirler
source: content/N1-calculus/12-techniques/02-tech-partial-fractions.md
source_hash: "acf9359f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Rasyonel fonksiyon, iki polinomun $P/Q$ oranıdır. Okulda kesirleri toplarsınız: $\frac{4/3}{x - 1} + \frac{5/3}{x + 2} = \frac{3x + 1}{(x - 1)(x + 2)}$. Kısmi kesirler ise ters yönde gider: bir rasyonel fonksiyonu basit parçalara ayırırlar ve her basit parçanın ters türevi tabloda vardır. @fig:tech-partial-fractions bu örnek için ayırmayı gösterir.

::: figure fig:tech-partial-fractions {fig=n1-partial-fractions width=1}
$f(x) = \frac{3x + 1}{(x - 1)(x + 2)}$ rasyonel fonksiyonu (koyu) ve iki basit parçası $\frac{4/3}{x - 1}$ ile $\frac{5/3}{x + 2}$ (açık ve kesikli). Her parçanın bir kutbu vardır, $f$'nin ise iki kutbu da vardır. Her $x$ için $f$'nin yüksekliği iki yüksekliğin toplamıdır; $x = 3$ için bu $\frac23 + \frac13 = 1$ olur.
:::

## Bir örnekte yöntem

$f(x) = \frac{3x + 1}{(x - 1)(x + 2)}$ fonksiyonunu ayırmak için şu eşitliği sağlayan $A$ ve $B$ sayılarını ararız:
$$ \frac{3x + 1}{(x - 1)(x + 2)} = \frac{A}{x - 1} + \frac{B}{x + 2} \quad\text{şu değerler için: } x \ne 1, -2 . $$
$(x - 1)(x + 2)$ ile çarparız ve $x \ne 1, -2$ için $3x + 1 = A(x + 2) + B(x - 1)$ elde ederiz. İki taraf da polinomdur, bu yüzden her $x$ için eşittirler. Çünkü sonsuz sayıda noktada eşit olan iki polinom birbirine eşittir. $x = 1$ için $4 = 3A$, $x = -2$ için $-5 = -3B$ bulunur. Yani $A = \tfrac43$ ve $B = \tfrac53$ olur. Bu hilenin bir adı vardır, kapatma kuralı: $A$, $(x - 1)$ çarpanı kapatılan $f$'nin 1'deki değeridir. Şimdi tablo, örneğin, şunu verir:
$$ \int_2^4 \frac{3x + 1}{(x - 1)(x + 2)} \, dx = \Big[ \tfrac43 \ln(x - 1) + \tfrac53 \ln(x + 2) \Big]_2^4 = \tfrac43 \ln 3 + \tfrac53 \ln \tfrac32 \approx 2.1406 . $$

## Teorem

Gerçek katsayılı ikinci dereceden bir $x^2 + px + q$ polinomunun gerçek kökü yoksa, yani $p^2 < 4q$ ise, bu polinoma indirgenemez denir. Tam kareye tamamlama $x^2 + px + q = (x + p/2)^2 + d^2$ verir; burada $d = \sqrt{q - p^2/4} > 0$. Bu polinomun, gerçek olmayan iki karmaşık kökü vardır: $z = -p/2 \pm i d$.

::: theorem thm:partial-fractions (Kısmi kesirler)
$P$ ve $Q$ gerçek katsayılı polinomlar olsun; $\deg P < \deg Q$ olsun ve $Q$'nun baş katsayısı 1 olsun. Şunu varsayalım:
$$ Q(x) = (x - a_1)^{m_1} \cdots (x - a_r)^{m_r} \, (x^2 + p_1 x + q_1)^{n_1} \cdots (x^2 + p_s x + q_s)^{n_s} , $$
burada $a_i$ birbirinden farklı gerçek sayılardır ve $x^2 + p_j x + q_j$ birbirinden farklı indirgenemez ikinci derece polinomlardır. O zaman, $Q(x) \ne 0$ olan her $x$ için şu eşitliği sağlayan $A_{ik}$, $B_{jk}$ ve $C_{jk}$ gerçek sayıları vardır:
$$ \frac{P(x)}{Q(x)} = \sum_{i=1}^{r} \sum_{k=1}^{m_i} \frac{A_{ik}}{(x - a_i)^k} + \sum_{j=1}^{s} \sum_{k=1}^{n_j} \frac{B_{jk} x + C_{jk}}{(x^2 + p_j x + q_j)^k} $$ {#eq:tech-partial-fractions}
:::

::: lean thm:partial-fractions
:::

İspat, her adımda bir basit parçayı ayırır. Her adım kapatma kuralıdır.

::: proof
$Q$'nun derecesi üzerinden tümevarım kullanırız. $\deg Q = 0$ ise $Q = 1$ ve $P = 0$ olur, boş toplam işe yarar. $\deg Q \ge 1$ olsun ve iddianın daha küçük dereceli bütün paydalar için doğru olduğunu varsayalım.

Durum 1: $Q$'nun gerçek bir çarpanı vardır. $Q = (x - a)^m R$ yazalım; burada $a = a_1$, $m = m_1$ ve $R$ diğer çarpanların çarpımıdır; dolayısıyla $R(a) \ne 0$ olur. $A = P(a)/R(a)$ olsun. O zaman $P - AR$ polinomunun $a$'da bir sıfırı vardır. Polinomlarda bölme gereğince, bir $P_1$ polinomu için $P - AR = (x - a) P_1$ olur. Böylece şunu elde ederiz:
$$ \frac{P}{Q} = \frac{A R}{(x - a)^m R} + \frac{P - A R}{(x - a)^m R} = \frac{A}{(x - a)^m} + \frac{P_1}{(x - a)^{m-1} R} . $$
Burada $\deg(P - AR) \le \max(\deg P, \deg R) < \deg Q$ olduğundan $\deg P_1 < \deg Q - 1$ olur; bu, yeni $(x - a)^{m-1} R$ paydasının derecesidir. Tümevarım varsayımına göre son kesir @eq:tech-partial-fractions biçimindedir.

Durum 2: $Q$'nun yalnızca ikinci dereceden çarpanları vardır. $Q = S^n R$ yazalım; burada $S = x^2 + p_1 x + q_1$, $n = n_1$ ve $R$ diğer çarpanların çarpımıdır. $z = -p_1/2 + i d$, $S$'nin karmaşık bir kökü olsun; $d > 0$. Önce, $T(z) = 0$ olan gerçek katsayılı bir $T$ polinomu $S$'nin bir katıdır. Gerçekten, $T$'yi $S$'ye bölelim: gerçek $\alpha$ ve $\beta$ için $T = S U + \alpha x + \beta$. O zaman $\alpha z + \beta = 0$ olur. Sanal kısım $\alpha d = 0$ verir, yani $\alpha = 0$ ve sonra $\beta = 0$. Sonra, $R(z) \ne 0$ olur. Gerçekten, $R(z)$, diğer ikinci dereceden $S_j$ çarpanlarının $S_j(z)$ değerlerinin çarpımıdır. $S_j(z) = 0$ olsaydı $S_j$, $S$'nin katı olurdu. İkisinin de derecesi 2 ve baş katsayısı 1 olduğundan $S_j = S$ olurdu, ki bu yanlıştır. $w = P(z)/R(z)$ olsun; bu bir karmaşık sayıdır. $z$'nin sanal kısmı $d \ne 0$ olduğundan, $B z + C = w$ olacak şekilde gerçek $B$ ve $C$ sayıları vardır: $B = \operatorname{Im} w / d$ ve $C = \operatorname{Re} w - B \operatorname{Re} z$ alın. O zaman gerçek katsayılı $P - (Bx + C) R$ polinomunun $z$'de bir sıfırı vardır, dolayısıyla gerçek katsayılı bir $P_1$ polinomu için $S P_1$'e eşittir. Durum 1'deki gibi şunu elde ederiz:
$$ \frac{P}{Q} = \frac{B x + C}{S^n} + \frac{P_1}{S^{n-1} R} , $$
ve $\deg P_1 < \deg Q - 2$ olur; bu, $S^{n-1} R$'nin derecesidir. Tümevarım varsayımı ispatı bitirir.
:::

$A_{ik}$, $B_{jk}$ ve $C_{jk}$ sayıları tektir, ama buna ihtiyacımız yok. Uygulamada onları kapatma kuralıyla, katsayıları karşılaştırarak ya da $x$ yerine değerler koyarak bulursunuz. $\deg P \ge \deg Q$ ise önce bölün: $\deg P_0 < \deg Q$ olacak şekilde $P = Q U + P_0$ yazılır, böylece $P/Q = U + P_0/Q$ olur ve $U$ polinomunun kuvvet kuralıyla bir ters türevi vardır. Teorem, $Q$'nun gerçek doğrusal ve indirgenemez ikinci dereceden çarpanların çarpımı olduğunu varsayar. Her gerçek katsayılı polinomun böyle bir çarpanlara ayrılışı vardır. Bu, sabit olmayan her polinomun bir karmaşık kökü olduğunu söyleyen cebirin temel teoreminden gelir. Karmaşık analiz cildi bunu ispatlar.

## Basit parçaların integrali

İki tür basit parça vardır. Birinci tür için tablo, $a$ içermeyen her aralıkta şunu verir:
$$ \int \frac{dx}{x - a} = \ln \lvert x - a \rvert , \qquad \int \frac{dx}{(x - a)^k} = -\frac{1}{(k - 1)(x - a)^{k-1}} \quad (k \ge 2) . $$
Burada sınırsız yazılan $\int f$, okuldaki gibi $f$'nin bir ters türevi demektir. İkinci tür için $S = x^2 + px + q = (x + p/2)^2 + d^2$ yazın ve payı $Bx + C = \tfrac B2 (2x + p) + (C - \tfrac{Bp}{2})$ diye ayırın. $S' = 2x + p$ olduğundan ilk parça $\tfrac B2 S'/S^k$ olur ve @sec:tech-table içindeki 2. ve 3. kurallar onun integralini verir: $k = 1$ için $\tfrac B2 \ln S$, $k \ge 2$ için $\tfrac B2 S^{1-k}/(1 - k)$ bulunur. İkinci parça için $u = (x + p/2)/d$ değişken değiştirmesi şunu verir:
$$ \int \frac{dx}{S^k} = \frac{1}{d^{2k-1}} \int \frac{du}{(1 + u^2)^k} . $$
$k = 1$ için bu $\frac1d \arctan \frac{x + p/2}{d}$ olur. $k \ge 2$ için kısmi integrasyon $k$'yi bir azaltır (@exr:tech-quadratic-recursion). Sonuç bir ada değer.

::: corollary cor:tech-rational-antiderivative (Rasyonel fonksiyonların ters türevleri)
$P/Q$ bir rasyonel fonksiyon olsun ve $Q$, @thm:partial-fractions içindeki gibi olsun. $Q$'nun sıfırını içermeyen her aralıkta, $P/Q$'nun bir ters türevi vardır; bu ters türev bir rasyonel fonksiyonun, $\ln \lvert x - a \rvert$ ve $\ln(x^2 + px + q)$ ifadelerinin katlarının ve doğrusal fonksiyonların $\arctan$ altındaki görüntülerinin katlarının toplamıdır.
:::

::: example ex:tech-repeated-factor (Tekrarlanan bir çarpan)
$\frac{1}{x(x + 1)^2} = \frac{A}{x} + \frac{B}{x + 1} + \frac{C}{(x + 1)^2}$ şeklinde ayırın. 0'da kapatma kuralı $A = 1/(0 + 1)^2 = 1$ verir. $-1$'de $(x + 1)^2$'yi kapatın ve $C = 1/(-1) = -1$ bulun. $B$ için $x(x + 1)^2$ ile çarptıktan sonra $x^2$'nin katsayılarını karşılaştırın: $0 = A + B$, yani $B = -1$. $x = 1$'de kontrol edin: $1 - \tfrac12 - \tfrac14 = \tfrac14 = \frac{1}{1 \cdot 4}$. Böylece şunu buluruz:
$$ \int_1^2 \frac{dx}{x (x + 1)^2} = \Big[ \ln x - \ln(x + 1) + \frac{1}{x + 1} \Big]_1^2 = \ln \tfrac43 - \tfrac16 \approx 0.1210 . $$
:::

::: example ex:tech-quadratic-factor (İndirgenemez bir ikinci dereceden polinom)
$x^2 + 2x + 5 = (x + 1)^2 + 4$ polinomunun gerçek kökü yoktur. Payı ayırın: $x + 3 = \tfrac12 (2x + 2) + 2$. O zaman şunu buluruz:
$$ \int_0^1 \frac{x + 3}{x^2 + 2x + 5} \, dx = \tfrac12 \big[ \ln(x^2 + 2x + 5) \big]_0^1 + 2 \Big[ \tfrac12 \arctan \frac{x + 1}{2} \Big]_0^1 = \tfrac12 \ln \tfrac85 + \frac\pi4 - \arctan \tfrac12 \approx 0.5568 . $$
Burada $d = 2$ ve $u = (x + 1)/2$ değişken değiştirmesi $\tfrac12$ çarpanını verdi. $\arctan \tfrac12 \approx 0.4636$ değeri Bölüm 16'dan gelir.
:::

Bazı integraller bir değişken değiştirmeden sonra rasyonel olur. $\int_0^4 \frac{dx}{1 + \sqrt x}$ için $u \in [0, 2]$ olacak şekilde $x = u^2$ alın; @thm:substitution gereğince $dx = 2u \, du$ olur. İntegral şuna dönüşür:
$$ \int_0^2 \frac{2u}{1 + u} \, du = \int_0^2 \Big( 2 - \frac{2}{1 + u} \Big) du = 4 - 2 \ln 3 \approx 1.8028 . $$

::: pitfall pit:tech-improper-fraction
Teorem $\deg P < \deg Q$ ister. $\frac{x^2}{x^2 - 1}$ için $\frac{A}{x - 1} + \frac{B}{x + 1}$ denemesi başarısız olur, çünkü bu toplam $x \to \infty$ iken 0'a yakınsar, oysa $\frac{x^2}{x^2 - 1}$ 1'e yakınsar. Önce bölün: $\frac{x^2}{x^2 - 1} = 1 + \frac{1}{x^2 - 1} = 1 + \frac{1/2}{x - 1} - \frac{1/2}{x + 1}$.
:::

::: check chk:tech-partial-fractions
1. $\frac{1}{x^2 - 4}$ ifadesini kısmi kesirlere ayırın.
2. $\int_3^5 \frac{dx}{x^2 - 4}$ integralini hesaplayın.
3. @thm:partial-fractions, $\frac{x}{(x^2 + 1)^2}$ için hangi biçimi verir ve bir ters türev nedir?
:::
