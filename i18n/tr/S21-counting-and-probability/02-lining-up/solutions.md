---
title: Çözümler
source: content/S21-counting-and-probability/02-lining-up/solutions.md
source_hash: "f41992d3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pmn-orders
1. 123, 132, 213, 231, 312, 321.
2. $6! = 720$.
3. Diğer 5 harf ilk 5 yeri istediği sırayla doldurur, bu yüzden T ile biten $5! = 120$ sıralama vardır.
4. $4^4 = 256$ dizgi ve $4! = 24$ sıralama vardır, bu yüzden $256 - 24 = 232$ dizgi sıralama değildir.
:::

::: answer chk:pmn-factorial
1. $7! = 5040$ ve $\frac{8!}{6!} = 8 \cdot 7 = 56$.
2. $\frac{(n + 2)!}{n!} = (n + 2)(n + 1)$.
3. Kim'in 2 seçeneği var: iki uç. Bunların her biri için diğer 6 kişi diğer 6 sandalyeyi $6! = 720$ sırayla doldurur. Böylece $2 \cdot 720 = 1440$ sıra vardır.
4. $n = 1$ için $n! = n \cdot (n - 1)!$ kuralı $0! = 1$ olmasını ister. Ayrıca hiç nesnesi olmayan bir kümenin tek bir sıralaması vardır: boş liste.
:::

::: answer chk:pmn-some
1. $5 \cdot 4 = 20$.
2. $10 \cdot 9 = 90$ ve $10! = 3\,628\,800$.
3. $29 \cdot 28 \cdot 27 = 21\,924$.
4. (a) permütasyon kullanır, çünkü rakamların sırası önemlidir: $10 \cdot 9 \cdot 8 \cdot 7 = 5040$ şifre vardır. (b) kullanmaz, çünkü bir takımın sırası yoktur.
:::

::: answer chk:pmn-repeats
1. KAYAK kelimesinde iki K, iki A ve bir Y var, bu yüzden $\frac{5!}{2! \, 2! \, 1!} = 30$.
2. AABBB, ABABB, ABBAB, ABBBA, BAABB, BABAB, BABBA, BBAAB, BBABA, BBBAA. 10 tane vardır ve $\frac{5!}{2! \, 3!} = 10$.
3. SÜTSÜZ kelimesinde iki S, iki Ü, bir T ve bir Z var, bu yüzden $\frac{6!}{2! \, 2!} = 180$.
4. $\frac{7!}{3! \, 2! \, 2!} = \frac{5040}{24} = 210$.
:::

::: answer chk:pmn-circle
1. $5! = 120$.
2. Ayşe ile Eren'i tek bir blok olarak bağlayın. Blok ve diğer 3 kişi 4 birimdir ve masanın etrafına $3! = 6$ sırayla oturur. Bloğun içinde 2 sıra vardır. Böylece 12 oturma düzeni vardır.
3. Kolyenin çevresinde $5! = 120$ sıra vardır ve her kolye iki kez görünür, bu yüzden 60 kolye vardır.
4. Sandalyeler numaralı olduğunda masanın döndürülmesi her kişiyi başka numaralı bir sandalyeye taşır, bu yüzden oturma düzeni değişir. 1 numaralı sandalyenin $n$, 2 numaralı sandalyenin $n - 1$ seçeneği vardır ve böyle devam eder. Bu da $n!$ verir.
:::

## Alıştırmalar

::: solution exr:pmn-compute
$6! = 720$. $\frac{9!}{7!} = 9 \cdot 8 = 72$. $\frac{12!}{10! \, 2!} = \frac{12 \cdot 11}{2} = 66$.
:::

::: solution exr:pmn-line
$8! = 40\,320$ sıra vardır. En uzun boylu çocuk en başta durursa diğer 7 çocuk $7! = 5040$ sırayla dizilir.
:::

::: solution exr:pmn-podium
$12 \cdot 11 \cdot 10 = 1320$.
:::

::: solution exr:pmn-triangle
KOMŞULAR kelimesinin 8 harfi de birbirinden farklıdır, bu yüzden $8! = 40\,320$ sıralama vardır. Bunların $7! = 5040$ tanesi K ile başlar.
:::

::: solution exr:pmn-statistics
İSTATİSTİK kelimesi 10 harflidir: üç İ, üç T, iki S, bir A ve bir K. Bu yüzden $\frac{10!}{3! \, 3! \, 2!} = \frac{3\,628\,800}{72} = 50\,400$ sıralama vardır.
:::

::: solution exr:pmn-round
@thm:pmn-circle gereğince $7! = 5040$ oturma düzeni vardır.
:::

::: solution exr:pmn-shelf
Üç matematik kitabını tek bir blok olarak bağlayın. Blok ve diğer 4 kitap 5 birimdir ve $5! = 120$ sırası vardır. Bloğun içinde üç kitabın $3! = 6$ sırası vardır. Böylece $120 \cdot 6 = 720$ sıra vardır.
:::

::: solution exr:pmn-apart
5 erkek çocuk $5! = 120$ sırayla dizilir. Bunlar 6 boşluk oluşturur: birincinin önünde bir, erkekler arasında dört ve sonuncunun arkasında bir. Her kız farklı bir boşluğa geçer. Birinci kızın 6, ikincinin 5 ve üçüncünün 4 boşluğu vardır, bu yüzden kızların $6 \cdot 5 \cdot 4 = 120$ seçeneği vardır. Toplamda $120 \cdot 120 = 14\,400$ sıra vardır.
:::

::: solution exr:pmn-even
$7 \cdot 6 \cdot 5 \cdot 4 = 840$ sayı vardır. Son rakamı 2, 4 ya da 6 olan sayı çifttir. Son rakamdan başlayın: 3 seçenek. Sonra diğer üç yer, kalan 6 rakamın $6 \cdot 5 \cdot 4 = 120$ permütasyonunu alır. Böylece $3 \cdot 120 = 360$ sayı çifttir.
:::

::: solution exr:pmn-solve
$\frac{n!}{(n - 2)!} = n(n - 1)$. $n(n - 1) = 56 = 8 \cdot 7$ olmalıdır, bu yüzden $n = 8$. $n < 8$ için çarpım 56'dan küçük, $n > 8$ için büyüktür, bu yüzden tek cevap $n = 8$'dir.
:::

::: solution exr:pmn-alternate
Her oturma düzenini, erkeklerden biri olan Tom en üstteki sandalyede oturacak biçimde döndürün. O zaman erkeklerin sandalyeleri ve kadınların sandalyeleri belli olur. Diğer 3 erkek, erkeklere kalan 3 sandalyeyi $3! = 6$ sırayla, 4 kadın da kadınların 4 sandalyesini $4! = 24$ sırayla doldurur. Böylece $6 \cdot 24 = 144$ oturma düzeni vardır.
:::

::: solution exr:pmn-rank
1 ile ya da 2 ile başlayan sıralamalar önce gelir: bunlardan $2 \cdot 4! = 48$ tane vardır. Sonra 31 ile başlayanlar gelir. Bunların arasında önce 31245 ve 31254, sonra 31425 ve 31452, sonra 31524 gelir. Böylece 31524 sayısının sırası $48 + 2 + 2 + 1 = 53$'tür.
:::

::: hint exr:pmn-zeros
1'den 20'ye kadar olan sayılardaki 5 çarpanlarını sayın. 2 çarpanları 5 çarpanlarından fazladır. $100!$ için 25, 50, 75 ve 100'ün her birinin iki tane 5 çarpanı verdiğini unutmayın.
:::

::: solution exr:pmn-zeros
$n!$ sayısının sonundaki sıfırların sayısı, 10 çarpanlarının sayısıdır. Her 10 çarpanı bir 2 ve bir 5 çarpanı ister ve $n!$ içinde 2 çarpanları 5 çarpanlarından fazladır. Bu yüzden 5 çarpanlarını sayarız.

1'den 20'ye kadar 5, 10, 15 ve 20 sayılarının her birinde tek bir 5 çarpanı vardır. Böylece $20!$ sayısı 4 sıfırla biter. Gerçekten $20! = 2\,432\,902\,008\,176\,640\,000$.

1'den 100'e kadar 5'in 20 tane katı vardır ve 25'in 4 tane katı birer 5 çarpanı daha verir. Böylece $100!$ sayısı $20 + 4 = 24$ sıfırla biter.
:::

::: hint exr:pmn-telescope
$k \cdot k! = (k + 1)! - k!$ olduğunu gösterin. Sonra toplamın her terimini bu biçimde yazın.
:::

::: solution exr:pmn-telescope
Her $k \ge 1$ için $(k + 1)! - k! = (k + 1) \cdot k! - k! = k \cdot k!$ olur. Bu yüzden şu eşitlik geçerlidir:
$$ 1 \cdot 1! + 2 \cdot 2! + \dots + n \cdot n! = (2! - 1!) + (3! - 2!) + \dots + \bigl((n + 1)! - n!\bigr). $$
$2!$'den $n!$'e kadar her faktöriyel bir kez $+$ ile, bir kez $-$ ile görünür, bu yüzden toplam $(n + 1)! - 1! = (n + 1)! - 1$ olur. $n$ üzerinden tümevarımla ispat da işe yarar.
:::

::: hint exr:pmn-left
Bir sıralamada $A$ ile $B$ harflerinin yerini değiştirin. “$A$, $B$'nin solunda mı” sorusuna ne olur?
:::

::: solution exr:pmn-left
120 sıralamayı çiftlere ayırın: her sıralama ve onun $A$ ile $B$'nin yer değiştirmiş hâli. Her çiftte tek bir sıralamada $A$, $B$'nin solundadır. Bu yüzden cevap $\frac{120}{2} = 60$'tır.
:::

::: hint exr:pmn-consecutive
Çarpımı faktöriyellerin bölümü olarak yazın. Sonra $k!$ ile bölün ve @sec:pmn-repeats kısmında bu sonucu veren bir kelime sayımı arayın.
:::

::: solution exr:pmn-consecutive
@thm:pmn-some gereğince $n (n - 1) \cdots (n - k + 1) = \frac{n!}{(n - k)!}$ olur. Bu yüzden şu eşitlik geçerlidir:
$$ \frac{n (n - 1) \cdots (n - k + 1)}{k!} = \frac{n!}{k! \, (n - k)!}. $$
@thm:pmn-repeats gereğince sağ taraf, $k$ tane A ve $n - k$ tane B harfinin farklı sıralamalarının sayısıdır. Bu sayı bir doğal sayıdır, bu yüzden $k!$ çarpımı böler.
:::
