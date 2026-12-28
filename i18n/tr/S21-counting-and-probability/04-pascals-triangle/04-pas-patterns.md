---
title: "Bir köşegen boyunca toplamlar"
source: content/S21-counting-and-probability/04-pascals-triangle/04-pas-patterns.md
source_hash: "7a06276f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:pas-opening içinde, 2. satırın sonundan aşağı ve sola doğru giden $1, 3, 6, 10$ sayılarını toplayın. Toplam 20'dir ve 20, 6. satırdadır, yani 10'un aşağısında ve sağındadır. Aynı şey başka köşegenlerde de olur: $1 + 4 + 10 = 15$ ve 15 de 6. satırdadır. Bu örüntüye **hokey sopası özdeşliği** denir.

::: theorem thm:pas-hockey (Hokey sopası özdeşliği)
$k$ ve $n$, $0 \le k \le n$ koşulunu sağlayan doğal sayılar olsun. O zaman şu eşitlik geçerlidir:
$$ \binom{k}{k} + \binom{k + 1}{k} + \binom{k + 2}{k} + \dots + \binom{n}{k} = \binom{n + 1}{k + 1}. $$
:::

@fig:pas-hockey özdeşliği $k = 2$ ve $n = 5$ için gösteriyor. Sol taraftaki sayılar uzun bir çizgi oluşturur, yani sopanın sapını. Sağ taraftaki sayı ise sopanın ucudur.

::: figure fig:pas-hockey {fig=s21-pas-hockey width=0.6}
$k = 2$ ve $n = 5$ için hokey sopası: $\binom{2}{2} + \binom{3}{2} + \binom{4}{2} + \binom{5}{2} = 1 + 3 + 6 + 10 = 20 = \binom{6}{3}$.
:::

::: proof
Önce sayarak bir ispat yapalım. $\{1, 2, \dots, n + 1\}$ kümesinin $k + 1$ elemanlı alt kümelerini sayın. Bunlardan $\binom{n + 1}{k + 1}$ tane vardır. Onları en büyük elemanları $m$'ye göre ayırın. $m$ en az $k + 1$, en çok $n + 1$ olabilir. En büyük eleman $m$ ise diğer $k$ eleman $\{1, \dots, m - 1\}$ kümesinin bir alt kümesidir, yani böyle $\binom{m - 1}{k}$ alt küme vardır. $m = k + 1, k + 2, \dots, n + 1$ için bu sayılar $\binom{k}{k}, \binom{k + 1}{k}, \dots, \binom{n}{k}$ olur. Toplama yoluyla sayma ilkesine göre bunların toplamı $\binom{n + 1}{k + 1}$ olur.

İkinci olarak Pascal kuralıyla bir ispat yapalım. Sabit bir $k$ için $n$ üzerinden tümevarım kullanırız. $n = k$ için iki taraf da 1'dir. $n > k$ olsun ve özdeşliğin $n - 1$ için doğru olduğunu varsayalım. O zaman $\binom{n - 1}{k}$ terimine kadar olan ilk terimlerin toplamı $\binom{n}{k + 1}$ olur. Bu yüzden şu eşitlik geçerlidir:
$$ \binom{k}{k} + \dots + \binom{n - 1}{k} + \binom{n}{k} = \binom{n}{k + 1} + \binom{n}{k} = \binom{n + 1}{k + 1}, $$
burada son adımda $n + 1$. satır ve $k + 1$. yer için @thm:pas-rule kullanılır.
:::

Pascal kuralıyla yapılan ispat, sopayı üçgenin içinde gösterir. Uç olan $\binom{n + 1}{k + 1}$, $\binom{n}{k}$ ile bunun $n$. satırdaki sağ komşusunun toplamıdır. Bu komşu da yine bir toplamdır ve böylece sap boyunca yukarı doğru devam eder.

::: example ex:pas-gauss ($1 + 2 + \dots + n$ toplamı)
$k = 1$ için sap $\binom{1}{1} + \binom{2}{1} + \dots + \binom{n}{1} = 1 + 2 + \dots + n$ olur. Buna göre şu eşitlik geçerlidir:
$$ 1 + 2 + \dots + n = \binom{n + 1}{2} = \frac{(n + 1) n}{2}. $$
Bu, S20, Bölüm 3'teki Gauss toplamıdır. $n = 100$ için $\binom{101}{2} = 5050$ verir.
:::

::: example ex:pas-pyramid (Toplardan bir piramit)
Toplar, tabanı bir üçgen olan bir piramit biçiminde üst üste dizilmiştir. En üst katta 1 top vardır, altındaki katlarda $3, 6, 10, \dots$ top vardır; bunlar üçgensel sayılardır. Üstten $m$. katta $\binom{m + 1}{2}$ top vardır. 4 katlı bir piramitte
$$ \binom{2}{2} + \binom{3}{2} + \binom{4}{2} + \binom{5}{2} = \binom{6}{3} = 20 $$
top vardır; bu, @fig:pas-hockey içindeki toplamdır. Bu piramitlerdeki $\binom{m + 2}{3} = 1, 4, 10, 20, 35, \dots$ top sayıları [[tetrahedral-number>|dörtyüzlü sayılardır]].
:::

::: pitfall pit:pas-hockey-start (Sap kenardan başlar)
Özdeşlik, toplamın üçgenin kenarındaki $\binom{k}{k} = 1$ ile başlamasını ister. Toplam daha aşağıdan başlıyorsa eksik kısmı çıkarın. Örneğin:
$$ \binom{4}{2} + \binom{5}{2} + \binom{6}{2} = \binom{7}{3} - \Bigl(\binom{2}{2} + \binom{3}{2}\Bigr) = 35 - \binom{4}{3} = 35 - 4 = 31, $$
ve gerçekten $6 + 10 + 15 = 31$ olur.
:::

::: check chk:pas-patterns
1. $1 + 4 + 10 + 20 + 35$ toplamını hokey sopası özdeşliğiyle hesaplayın.
2. $1 + 2 + 3 + \dots + 30$ toplamını hokey sopası özdeşliğiyle hesaplayın.
3. $\binom{5}{2} + \binom{6}{2} + \binom{7}{2} + \binom{8}{2} + \binom{9}{2}$ toplamını hesaplayın.
4. Simetri gereği her hokey sopasının bir simetriği vardır. @fig:pas-hockey içindeki sopanın simetriğini $\binom{n}{0}$, $\binom{n + 1}{1}$ ve benzeri terimlerin toplamı olarak yazın.
:::
