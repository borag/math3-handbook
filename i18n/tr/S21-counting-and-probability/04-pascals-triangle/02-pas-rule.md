---
title: "Pascal kuralı"
source: content/S21-counting-and-probability/04-pascals-triangle/02-pas-rule.md
source_hash: "0e1c211e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:pas-opening içindeki resimde, bir satırın içindeki her sayı, üstündeki iki sayının toplamıdır. Binom katsayılarıyla söylersek, $n$. satırın $k$. yerinin üstündeki iki sayı, $n - 1$. satırın $k - 1$. ve $k$. yerlerindedir. Bu üç sayının eşitliğine **Pascal kuralı** denir.

::: theorem thm:pas-rule (Pascal kuralı)
$n$ ve $k$, $1 \le k \le n - 1$ koşulunu sağlayan doğal sayılar olsun. O zaman şu eşitlik geçerlidir:
$$ \binom{n}{k} = \binom{n - 1}{k - 1} + \binom{n - 1}{k}. $$
:::

::: proof
Önce sayarak bir ispat yapalım. $S$, $n$ nesneden oluşan bir küme olsun ve $S$ içinden bir $x$ nesnesi seçip sabit tutalım. $S$'nin $k$ elemanlı alt kümelerini iki gruba ayırırız.

Birinci grupta $x$'i içeren alt kümeler vardır. Böyle bir alt kümenin $k - 1$ elemanı daha vardır ve bunlar $x$ dışındaki $n - 1$ nesneden seçilir. Yani birinci grupta $\binom{n - 1}{k - 1}$ alt küme vardır.

İkinci grupta $x$'i içermeyen alt kümeler vardır. Böyle bir alt kümenin $k$ elemanının hepsi $x$ dışındaki $n - 1$ nesnenin içindedir. Yani ikinci grupta $\binom{n - 1}{k}$ alt küme vardır.

Her alt küme tek bir gruptadır. Toplama yoluyla sayma ilkesine (@thm:mpr-addition) göre bütün alt kümelerin sayısı iki sayının toplamıdır. Bu sayı aynı zamanda $\binom{n}{k}$ sayısına eşittir.

Şimdi cebirle bir ispat yapalım. @thm:cmb-formula ile ve $k! = k \cdot (k - 1)!$ ve $(n - k)! = (n - k) \cdot (n - k - 1)!$ eşitlikleriyle şunları buluruz:
$$ \binom{n - 1}{k - 1} = \frac{(n - 1)!}{(k - 1)! \, (n - k)!} = \frac{(n - 1)! \cdot k}{k! \, (n - k)!}, \qquad \binom{n - 1}{k} = \frac{(n - 1)!}{k! \, (n - k - 1)!} = \frac{(n - 1)! \cdot (n - k)}{k! \, (n - k)!}. $$
İki kesrin paydası aynıdır, bu yüzden şu eşitlik geçerlidir:
$$ \binom{n - 1}{k - 1} + \binom{n - 1}{k} = \frac{(n - 1)! \cdot (k + n - k)}{k! \, (n - k)!} = \frac{(n - 1)! \cdot n}{k! \, (n - k)!} = \frac{n!}{k! \, (n - k)!} = \binom{n}{k}. $$
:::

Sayarak yapılan ispat kuralın neden doğru olduğunu söyler. Cebirle yapılan ispat kuralı formülle kontrol eder.

::: example ex:pas-committee (Ayşe'nin bulunduğu ya da bulunmadığı bir kurul)
Bir kulübün 10 üyesi var ve Ayşe bunlardan biri. 4 üyeli bir kurul ya Ayşe'yi içerir ya da içermez. Ayşe'nin bulunduğu kurulda diğer 9 üyeden 3 üye daha seçeriz ve bunu $\binom{9}{3} = 84$ yolla yaparız. Ayşe'nin bulunmadığı kurulda 4 üyenin hepsini diğer 9 üyeden seçeriz ve bunu $\binom{9}{4} = 126$ yolla yaparız. Böylece $84 + 126 = 210$ kurul vardır ve gerçekten $\binom{10}{4} = 210$ olur.
:::

## Toplamlar üçgeni

Şimdi bölümün başındaki soruyu cevaplayabiliriz.

::: corollary cor:pas-sums (Toplamlar üçgeni)
@fig:pas-opening içindeki gibi sayı satırları kurun: 0. satır 1 sayısıdır, her satır 1 ile başlar ve 1 ile biter, diğer her sayı üstündeki iki sayının toplamıdır. O zaman $n$. satırın $k$. yerindeki sayı $\binom{n}{k}$ olur.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. 0. satır $1 = \binom{0}{0}$ sayısıdır. $n \ge 1$ olsun ve $n - 1$. satırın $\binom{n - 1}{0}, \dots, \binom{n - 1}{n - 1}$ sayılarını içerdiğini varsayalım. $n$. satırın uçları $1 = \binom{n}{0}$ ve $1 = \binom{n}{n}$ sayılarıdır. $1 \le k \le n - 1$ için $n$. satırın $k$. yerindeki sayı $\binom{n - 1}{k - 1} + \binom{n - 1}{k}$ olur ve bu sayı @thm:pas-rule gereğince $\binom{n}{k}$ sayısına eşittir.
:::

Böylece binom katsayılarını yalnızca toplama ile bulabiliriz. Küçük satırlar için bu çoğu zaman formülden daha hızlıdır.

::: example ex:pas-row-ten (9. satırdan 10. satır)
Üçgenin 9. satırı $1, 9, 36, 84, 126, 126, 84, 36, 9, 1$ sayılarından oluşur. Her komşu çifti toplayın:
$$ 1, \ \ 1 + 9 = 10, \ \ 9 + 36 = 45, \ \ 36 + 84 = 120, \ \ 84 + 126 = 210, \ \ 126 + 126 = 252, \ \ \dots $$
Simetri gereği 10. satır $1, 10, 45, 120, 210, 252, 210, 120, 45, 10, 1$ sayılarından oluşur. Yani @ex:pas-committee örneğindeki gibi $\binom{10}{4} = 210$ olur.
:::

Kural @ex:pas-row-sums örneğini de açıklar. $n - 1$. satırın her sayısı $n$. satırın iki sayısına eklenir: sol altındaki sayıya ve sağ altındaki sayıya. Bu yüzden $n$. satırın toplamı, $n - 1$. satırın toplamının iki katıdır.

::: pitfall pit:pas-rule-ends (Kural bir satırın içindeki sayılar içindir)
Pascal kuralı $1 \le k \le n - 1$ ister. $k = 0$ için sağ tarafta $\binom{n - 1}{-1}$ olur ve bir kümenin $-1$ elemanlı alt kümesi yoktur. Her satırın uçları kuraldan değil, tanımdan dolayı 1'dir. Ayrıca topladığımız iki sayı $n$. satırda değil, $n - 1$. satırdadır: kuralda alttaki iki sayının ikisi de $n - 1$'dir.
:::

::: check chk:pas-rule
1. $\binom{11}{4} = 330$ ve $\binom{11}{5} = 462$. $\binom{12}{5}$ değerini bulun.
2. Üçgenin 11. satırını 10. satırdan yazın.
3. 15 öğrencili bir sınıfta Bo da var. Bo'yu içeren kaç tane 6 öğrencilik takım vardır? Bo'yu içermeyen kaç tane vardır? Toplamın $\binom{15}{6} = 5005$ olduğunu kontrol edin.
:::
