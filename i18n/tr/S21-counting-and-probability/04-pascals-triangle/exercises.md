---
title: Alıştırmalar
source: content/S21-counting-and-probability/04-pascals-triangle/exercises.md
source_hash: "203f2a7a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pas-rows-eight {level=1}
@fig:pas-opening içindeki 7. satırdan yararlanarak Pascal üçgeninin 8. ve 9. satırlarını yazın. Yalnızca toplama kullanın.
:::

::: exercise exr:pas-read {level=1}
Üçgenden okuyun: $\binom{7}{3}$, $\binom{8}{2}$, $\binom{9}{8}$ ve $\binom{6}{6}$.
:::

::: exercise exr:pas-rule-use {level=1}
$\binom{15}{6} = 5005$ ve $\binom{15}{7} = 6435$. $\binom{16}{7}$ ve $\binom{16}{9}$ değerlerini bulun.
:::

::: exercise exr:pas-small-grids {level=1}
$(0, 0)$ noktasından $(6, 1)$ noktasına kaç kafes yolu gider? $(0, 0)$ noktasından $(3, 4)$ noktasına kaç kafes yolu gider?
:::

::: exercise exr:pas-sum-rows {level=1}
Üçgenin 10. satırının toplamını ve 12. satırının toplamını bulun.
:::

::: exercise exr:pas-hockey-check {level=1}
$1 + 5 + 15 + 35 = \binom{8}{5}$ eşitliğini üçgendeki sayılarla kontrol edin. Soldaki dört sayı hangi binom katsayılarıdır?
:::

::: exercise exr:pas-through-point {level=2}
$(0, 0)$ noktasından $(6, 4)$ noktasına kaç kafes yolu gider? Bunların kaçı $(3, 2)$ noktasından geçer?
:::

::: exercise exr:pas-avoid {level=2}
$(0, 0)$ noktasından $(4, 4)$ noktasına giden kafes yollarından kaçı $(2, 2)$ noktasından geçmez?
:::

::: exercise exr:pas-find-n {level=2}
$\binom{n}{2} = 45$ ise $n$ değerini bulun. $\binom{n}{2} = 78$ ise $n$ değerini bulun.
:::

::: exercise exr:pas-twice {level=2}
Pascal kuralını iki kez uygulayarak $2 \le k \le n - 2$ için şu eşitliği ispatlayın:
$$ \binom{n}{k} = \binom{n - 2}{k - 2} + 2 \binom{n - 2}{k - 1} + \binom{n - 2}{k} $$
$n = 6$ ve $k = 3$ için kontrol edin.
:::

::: exercise exr:pas-fifty {level=2}
Hokey sopası özdeşliğini kullanarak $1 + 2 + 3 + \dots + 50$ ve $\binom{3}{3} + \binom{4}{3} + \dots + \binom{10}{3}$ toplamlarını hesaplayın.
:::

::: exercise exr:pas-space {level=2}
Uzayda bir yol $(0, 0, 0)$ noktasından $(2, 2, 2)$ noktasına gider. Her adım üç koordinattan birine 1 ekler. Kaç yol vardır?
:::

::: exercise exr:pas-oranges {level=3}
Bir dükkân portakalları, @ex:pas-pyramid örneğindeki gibi, tabanı üçgen olan bir piramit biçiminde yığıyor. Piramidin 10 katı var. Piramitte kaç portakal vardır?
:::

::: exercise exr:pas-increase {level=3}
$1 \le k \le n$ için şu eşitliği ispatlayın:
$$ \frac{\binom{n}{k}}{\binom{n}{k - 1}} = \frac{n - k + 1}{k} $$
Buradan, $n$. satırdaki sayıların satırın ortasına kadar arttığını, sonra azaldığını çıkarın.
:::

::: exercise exr:pas-squares {level=3}
(a) Her $m \ge 2$ doğal sayısı için $m^2 = 2 \binom{m}{2} + \binom{m}{1}$ olduğunu kontrol edin.

(b) Hokey sopası özdeşliğini kullanarak şu eşitliği ispatlayın:
$$ 1^2 + 2^2 + \dots + n^2 = 2 \binom{n + 1}{3} + \binom{n + 1}{2} = \frac{n (n + 1) (2n + 1)}{6}. $$

(c) $1^2 + 2^2 + \dots + 10^2$ toplamını hesaplayın.
:::

::: exercise exr:pas-fibonacci {level=3}
$n \ge 0$ için $f(n)$, $j \le n - j$ olduğu sürece $j = 0, 1, 2, \dots$ değerleri için $\binom{n - j}{j}$ sayılarının toplamı olsun. Örneğin $f(4) = \binom{4}{0} + \binom{3}{1} + \binom{2}{2} = 5$. Bu sayılar üçgende az eğimli bir doğru üzerinde yer alır.

(a) $f(0), f(1), \dots, f(6)$ değerlerini hesaplayın.

(b) Pascal kuralını kullanarak $n \ge 2$ için $f(n) = f(n - 1) + f(n - 2)$ olduğunu ispatlayın. Demek ki $f(n)$ sayıları [[fibonacci-sequence|Fibonacci sayıları]]dır.
:::

::: exercise exr:pas-squares-sum {level=4}
Şu eşitliği ispatlayın:
$$ \binom{n}{0}^2 + \binom{n}{1}^2 + \dots + \binom{n}{n}^2 = \binom{2n}{n}. $$
$(0, 0)$ noktasından $(n, n)$ noktasına giden kafes yollarını sayın ve onları $x + y = n$ doğrusunu kestikleri noktaya göre ayırın.
:::

## Konuşalım

1. $\binom{20}{10}$ değerini bulmak için 20. satıra kadar satırları toplayabilir ya da @thm:cmb-formula teoremindeki formülü kullanabilirsiniz. Elle hangi yol daha hızlıdır? Bir bilgisayar programı için hangi yol daha kolaydır?
2. Pascal kuralının sayma yoluyla bir ispatı, cebirle de bir ispatı vardır. Hangi ispat size daha çok şey anlatır? Hangisini kontrol etmek daha kolaydır?
3. Proje. Üçgenin 0. satırından 15. satırına kadar olan satırlarını kareli kâğıda yazın ya da bir hesap tablosu kullanın. Her tek sayıyı boyayın. Gördüğünüz örüntüyü anlatın ve 16. satırdan 31. satıra kadar olan satırların örüntüsünü tahmin edin.
