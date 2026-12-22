---
title: Multinom katsayıları
source: content/D1-discrete-mathematics/02-permutations-combinations/04-multinomial-coefficients.md
source_hash: "3c4dac02"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

MATHS kelimesinin, 5 farklı harfinin her permütasyonu için bir tane olmak üzere, 120 anagramı vardır. BOOK kelimesinin ise $4! = 24$'ten az anagramı vardır, çünkü iki O harfinin yerini değiştirmek aynı kelimeyi verir. Bu kısım tekrarlı harfler içeren kelimeleri sayar ve bu sayım bizi multinom katsayılarına götürür.

## Anagramlar

İki O harfini O$_1$ ve O$_2$ diye işaretleyin. B, O$_1$, O$_2$, K harfleri artık farklıdır, bu yüzden $4! = 24$ dizilimi vardır. İşaretleri silin: @fig:anagrams içindeki resimde görüldüğü gibi, BOOK'un her anagramı tam 2 dizilimden gelir; birinde O$_1$, O$_2$'den önce gelir, öbüründe O$_2$ önce gelir. Böylece BOOK'un $24 / 2 = 12$ anagramı vardır. Aynı fikir, tekrarlanan harflerin sayısı ne olursa olsun işe yarar.

::: figure fig:anagrams {fig=d1-anagrams width=0.9}
İki O harfi ayrı işaretlenmiş B, O$_1$, O$_2$, K harflerinin $4! = 24$ dizilimi 12 çifte ayrılır. Her çift yalnızca O$_1$ ile O$_2$'nin yer değiştirmesiyle farklıdır ve BOOK'un 12 anagramından birini verir.
:::

::: definition def:multinomial-coefficient (Multinom katsayısı)
Toplamı $n$ olan $k_1, \dots, k_m \ge 0$ tam sayıları verilsin. Bu durumda **multinom katsayısı** (multinomial coefficient) şöyle tanımlanır:
$$ \binom{n}{k_1, k_2, \dots, k_m} = \frac{n!}{k_1! \, k_2! \cdots k_m!} . $$
:::

::: lean def:multinomial-coefficient
:::

$m = 2$ için $\binom{n}{k, n - k}$ multinom katsayısı, $\binom{n}{k}$ binom katsayısıdır. Tanım, bu kesrin bir tam sayı olduğunu göstermez. Bunu bir sonraki teorem gösterir, çünkü bir sayım her zaman bir tam sayıdır.

::: theorem thm:multinomial-count (Verilen harf sayılarıyla kelimeleri saymak)
Toplamı $n$ olan $k_1, \dots, k_m \ge 0$ verilsin. $a_1, \dots, a_m$ harfleriyle yazılan, $a_i$ harfinin tam $k_i$ kez geçtiği $n$ uzunluğundaki kelimelerin sayısı $\binom{n}{k_1, \dots, k_m}$'dir. Aynı sayı, $n$ farklı nesneyi, $i$. kutuda $k_i$ nesne olacak biçimde $m$ etiketli kutuya yerleştirme yollarını da sayar.
:::

::: proof
Çarpma ilkesini kullanırız. Bir kelime, önce $a_1$'i taşıyan $k_1$ yerin kümesiyle, sonra kalan $n - k_1$ yer arasında $a_2$'yi taşıyan $k_2$ yerin kümesiyle belirlenir ve böyle sürer. $i$. adım, boş kalan $n - k_1 - \cdots - k_{i-1}$ yer arasından $k_i$ yer seçer ve seçenek sayısı önceki adımlara bağlı değildir. Böylece sayı şudur:
$$ \binom{n}{k_1} \binom{n - k_1}{k_2} \binom{n - k_1 - k_2}{k_3} \cdots \binom{k_m}{k_m} . $$
Her çarpanı $\frac{(n - k_1 - \cdots - k_{i-1})!}{k_i! \, (n - k_1 - \cdots - k_i)!}$ biçiminde yazın. $i$. çarpanın paydası $i + 1$. çarpanın payını sadeleştirir ve son paydada $0! = 1$ vardır. Geriye $n! / (k_1! \cdots k_m!)$ kalır. Kutular için nesneleri $1, \dots, n$ diye numaralayın ve $j$. nesne $i$. kutuya giriyorsa $j$. harfi $a_i$ olan kelimeyi yazın. Bu, yerleştirmelerle kelimeler arasında birebir eşlemedir.
:::

::: lean thm:multinomial-count
:::

BOOK için kullanılan işaretleme argümanı, iki yoldan sayma ile ikinci bir ispat verir. Her harfin kopyalarını ayrı işaretleyin, böylece $n$ harfin hepsi farklı olur. $a_i$'nin $k_i$ kopyasını taşıyan her kelime, çarpma ilkesine göre her harfin işaretlerini sıralamanın her yoluna bir tane olmak üzere $k_1! \cdots k_m!$ işaretli dizilimden gelir. $n!$ işaretli dizilim bu ortak büyüklükte sınıflara ayrılır, dolayısıyla $n! / (k_1! \cdots k_m!)$ kelime vardır.

::: example ex:sel-mississippi (MISSISSIPPI)
MISSISSIPPI kelimesinin 11 harfi vardır: bir M, dört I, dört S ve iki P. Anagramlarının sayısı şudur:
$$ \binom{11}{1, 4, 4, 2} = \frac{11!}{1! \, 4! \, 4! \, 2!} = \frac{39\,916\,800}{1152} = 34\,650 $$
Çarpım biçiminde M'yi 11 yolla yerleştirin, dört I'yı diğer 10 yer arasında $\binom{10}{4} = 210$ yolla yerleştirin. Sonra dört S'yi $\binom{6}{4} = 15$ yolla yerleştirin, iki P de son 2 yere gider. Gerçekten de $11 \cdot 210 \cdot 15 = 34\,650$'dir.
:::

::: example ex:sel-teams (Adlı takımlar)
On iki öğrenci, oyun için 5 kişilik, müzik için 4 kişilik ve sahne için 3 kişilik bir takıma ayrılıyor. $\binom{12}{5, 4, 3} = \frac{12!}{5! \, 4! \, 3!} = 27\,720$ ayrım vardır. Bunun yerine 12 öğrenci adsız üç tane 4 kişilik takım oluşturursa, adsız takımlara her ayrım, adlı takımlara $3! = 6$ ayrımdan gelir. Bu yüzden $\binom{12}{4, 4, 4} / 6 = 34\,650 / 6 = 5775$ ayrım vardır.
:::

Son örnek $3!$'e böler ve burada bölme doğrudur. Bir ayrımın üç takımı farklı kümelerdir, çünkü ortak üyeleri yoktur ve hiçbiri boş değildir. Bu yüzden onlara oyun, müzik ve sahne adlarını vermenin $3!$ yolu, $3!$ farklı adlı ayrım verir.

## Multinom teoremi

::: theorem thm:sel-multinomial-theorem (Multinom teoremi)
$x_1, \dots, x_m$ sayıları ve $n \ge 0$ tam sayısı için şu eşitlik geçerlidir:
$$ (x_1 + x_2 + \cdots + x_m)^n = \sum \binom{n}{k_1, \dots, k_m} x_1^{k_1} x_2^{k_2} \cdots x_m^{k_m} , $$
Burada toplam, toplamı $n$ olan negatif olmayan tam sayılardan oluşan bütün $(k_1, \dots, k_m)$ listeleri üzerinden alınır.
:::

::: proof
$n$ tane $(x_1 + \cdots + x_m)$ çarpanının çarpımını benzer terimleri bir araya getirmeden açın. Açılımın her terimi her çarpandan bir değişken seçer. Böylece terimler, $\{x_1, \dots, x_m\}$ üzerinde $n$ uzunluğundaki kelimelere karşılık gelir ve $w$ kelimesi, harflerinin çarpımı olan terimi verir. Bu terim $x_1^{k_1} \cdots x_m^{k_m}$'dir ve $k_i$, $x_i$'nin $w$'de kaç kez geçtiğidir. @thm:multinomial-count gereğince tam $\binom{n}{k_1, \dots, k_m}$ kelime bu terimi verir.
:::

::: lean thm:sel-multinomial-theorem
:::

Örneğin $(a + b + c)^4$ içinde $a^2 b c$'nin katsayısı, AABC'nin anagram sayısı olan $\binom{4}{2, 1, 1} = 12$'dir. Bütün katsayıların toplamı $x_1 = \cdots = x_m = 1$ noktasındaki değerdir ve bu $m^n$'dir: $m$ harfle yazılan $n$ uzunluğundaki her kelimenin bir harf sayıları listesi vardır. $m = 2$ durumu, Bölüm 3'ün incelediği binom teoremidir.

::: pitfall pit:sel-divide-equal-classes (Yalnızca eşit sınıf büyüklüklerine bölün)
“Sıraların sayısına bölün” kuralı, yalnızca her sonuç aynı sayıda dizilimden geliyorsa güvenlidir. BOOK'un anagramlarında her kelime tam 2 işaretli dizilimden gelir. Kısım 3'teki aynı renkli üç zar için sonuçlar 1, 3 ya da 6 renkli atıştan gelir ve 6'ya bölmek yanlış cevap verir. Bölmeden önce sınıf büyüklüklerini kontrol edin.
:::

::: check chk:sel-multinomial
1. LEVEL kelimesinin kaç anagramı vardır?
2. $(x + y + z)^6$ içinde $x^2 y^3 z$'nin katsayısı kaçtır?
3. 9 farklı kitap, her biri 3 kitap alacak biçimde 3 öğrenciye kaç yolla verilebilir?
:::
