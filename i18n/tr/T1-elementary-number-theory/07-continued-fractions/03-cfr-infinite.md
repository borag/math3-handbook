---
title: Sonsuz sürekli kesirler
source: content/T1-elementary-number-theory/07-continued-fractions/03-cfr-infinite.md
source_hash: "9ef24ad6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x$ irrasyonel olsun. @prop:cfr-rational-finite gereğince açılımı hiçbir zaman bitmez, bu yüzden her $n \geq 0$ için $p_n/q_n$ yakınsayanları vardır. $n \geq 1$ için $a_n \geq 1$ olduğundan indirgeme bağıntısı $q_n \geq q_{n-1} + q_{n-2}$ verir, dolayısıyla $q_n \geq F_{n+1}$ olur; burada $F_{n+1}$ Fibonacci sayısıdır. Paydalar en azından üstel olarak büyür.

## Bir yakınsayanın hatası

::: theorem thm:cfr-error (Bir yakınsayanın hatası)
$x$ irrasyonel olsun ve yakınsayanları $p_n/q_n$ olsun. O zaman $n \geq 0$ için şunlar geçerlidir:
$$
x - \frac{p_n}{q_n} = \frac{(-1)^n}{q_n (x_{n+1} q_n + q_{n-1})}, \qquad\text{yani}\qquad \frac{1}{q_n (q_n + q_{n+1})} < \left| x - \frac{p_n}{q_n} \right| < \frac{1}{q_n q_{n+1}} \leq \frac{1}{q_n^2} .
$$
:::

::: proof
@thm:cfr-recurrence içinde $t = x_{n+1}$ alınırsa $x = [a_0; \dots, a_n, x_{n+1}] = (x_{n+1} p_n + p_{n-1})/(x_{n+1} q_n + q_{n-1})$ olur. Buradan şu bulunur:
$$
x - \frac{p_n}{q_n} = \frac{p_{n-1} q_n - p_n q_{n-1}}{q_n (x_{n+1} q_n + q_{n-1})} = \frac{(-1)^n}{q_n (x_{n+1} q_n + q_{n-1})}
$$
İkinci eşitlik @prop:cfr-determinant gereğince geçerlidir. $a_{n+1} < x_{n+1} < a_{n+1} + 1$ olduğundan $x_{n+1} q_n + q_{n-1}$ sayısı $q_{n+1}$ sayısından büyük, $q_{n+1} + q_n$ sayısından küçüktür. Son olarak $q_{n+1} \geq q_n$ olur.
:::

::: lean thm:cfr-error
:::

Demek ki $p_n/q_n \to x$ olur ve $x = [a_0; a_1, a_2, \dots]$ yazarız. $(-1)^n$ işareti, yakınsayanların sırayla $x$'in altında ve üstünde kaldığını söyler. @fig:cfr-convergents-line bunu $\sqrt 2$ için, @fig:cfr-error ise $\pi$ için hatayı gösterir.

::: figure fig:cfr-convergents-line {fig=t1-cfr-convergents-line width=0.75}
$\sqrt 2 = [1; 2, 2, 2, \dots]$ sayısının $1, \frac32, \frac75, \frac{17}{12}, \frac{41}{29}, \dots$ yakınsayanları, $n$'ye karşı. Çift sıralı olanlar $\sqrt 2$'nin altında, tek sıralı olanlar üstündedir ve aralıklar hızla küçülür.
:::

::: proposition prop:cfr-alternating (Yakınsayanlar sırayla iki yanda yer alır)
$x$ irrasyonel ise çift sıralı yakınsayanlar artar, tek sıralı yakınsayanlar azalır ve
$$
\frac{p_0}{q_0} < \frac{p_2}{q_2} < \frac{p_4}{q_4} < \cdots < x < \cdots < \frac{p_5}{q_5} < \frac{p_3}{q_3} < \frac{p_1}{q_1} .
$$
:::

::: proof
@prop:cfr-determinant gereğince $p_n/q_n - p_{n-2}/q_{n-2} = (-1)^n a_n/(q_n q_{n-2})$ olur; bu, çift $n$ için pozitif, tek $n$ için negatiftir. @thm:cfr-error gereğince $x - p_n/q_n$ sayısının işareti $(-1)^n$ ile aynıdır.
:::

::: figure fig:cfr-error {fig=t1-cfr-error width=0.95}
$n = 0, \dots, 12$ için $|\pi - p_n/q_n|$ hatası (turuncu) ve $1/q_n^2$ sınırı (mavi), logaritmik ölçekte. $n = 3$ iken sonraki kısmi bölüm $a_4 = 292$ olduğundan $q_4 \approx 292\, q_3$ olur ve $355/113$ yakınsayanı $1/q_3^2$ sınırından çok daha iyidir.
:::

Tersine, $a_0$, $a_1, a_2, \dots \geq 1$ olan her tam sayı dizisi, tek bir irrasyonel sayının açılımıdır. Dizinin çift ve tek sıralı yakınsayanları aynı $x$ sayısına iki yandan yaklaşır ve $x$'in açılımı $a_n$ değerlerini geri verir [@hardy2008, Bölüm 10]. Böylece sonsuz basit sürekli kesirlerle irrasyonel sayılar birebir eşleşir.

## Altın oran

En basit sonsuz açılımda bütün $a_n = 1$ olur. Değeri $\varphi = [1; 1, 1, \dots]$, $\varphi = 1 + 1/\varphi$ eşitliğini sağlar; bu yüzden $\varphi^2 = \varphi + 1$ ve $\varphi = (1 + \sqrt 5)/2$ olur, yani altın oran bulunur. $a_n = 1$ iken indirgeme bağıntısı Fibonacci indirgeme bağıntısıdır; dolayısıyla $p_n = F_{n+2}$ ve $q_n = F_{n+1}$ olur ve yakınsayanlar $\frac11, \frac21, \frac32, \frac53, \frac85, \dots$ biçimindedir. Determinant özdeşliği Cassini özdeşliğine dönüşür: $F_{n+2} F_n - F_{n+1}^2 = (-1)^{n+1}$. Aynısı $1/\varphi = (\sqrt 5 - 1)/2 = [0; 1, 1, 1, \dots]$ için de geçerlidir; yakınsayanlar ters çevrilmiş olur. @fig:cfr-farey bunları paydası küçük bütün kesirlerin arasına yerleştirir.

::: figure fig:cfr-farey {fig=t1-cfr-farey width=0.95}
$[0, 1]$ aralığında paydası $q \leq 8$ olan kesirler, her biri $q$ yüksekliğinde; ve $(\sqrt 5 - 1)/2$ sayısının $\frac01, \frac11, \frac12, \frac23, \frac35, \frac58$ yakınsayanları bir yol olarak. $\frac11$'den itibaren her yakınsayan, kendi yüksekliğindeki ve daha yukarıdaki kesirler arasında doğruya en yakın olandır.
:::

Benzer biçimde $\sqrt 2 + 1 = 2 + (\sqrt 2 - 1) = 2 + 1/(\sqrt 2 + 1)$ olduğundan $\sqrt 2 + 1 = [2; 2, 2, \dots]$ ve $\sqrt 2 = [1; 2, 2, 2, \dots]$ olur. $\sqrt 2$ sayısının $p_n/q_n$ yakınsayanları $p_n^2 - 2 q_n^2 = (-1)^{n+1}$ eşitliğini sağlar: $1 - 2 = -1$, $9 - 8 = 1$, $49 - 50 = -1$ ve böyle sürer. Bölüm 8 buradan başlar.

::: check chk:cfr-infinite
1. $\sqrt 2 - 1$ ve $1/\sqrt 2$ sayılarının açılımını bulun.
2. @thm:cfr-error ile $|\sqrt 2 - 41/29|$ değerini alttan ve üstten sınırlayın.
3. $\sqrt 2$ sayısının $1, \frac32, \frac75, \frac{17}{12}$ yakınsayanlarından hangileri $\sqrt 2$'den büyüktür?
:::
