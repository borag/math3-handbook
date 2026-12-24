---
title: Alıştırmalar
source: content/D1-discrete-mathematics/02-permutations-combinations/exercises.md
source_hash: "e28abe5d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:sel-club {level=1}
Bir kulübün 12 üyesi var.

1. Üçü de farklı kişiler olmak üzere bir başkan, bir sekreter ve bir sayman kaç yolla seçilebilir?
2. 3 kişilik bir komite kaç yolla seçilebilir?
3. İçlerinden biri başkan olmak üzere 3 kişilik bir komite kaç yolla seçilebilir?
:::

::: exercise exr:sel-seatings {level=1}
Altı arkadaş sinemaya gidiyor.

1. 6 koltuklu bir sırada kaç yolla oturabilirler?
2. Ayşe ile Eren yan yana oturmak zorundaysa kaç yolla oturabilirler?
3. Birbirinden döndürmeyle elde edilen düzenler aynı sayılırsa yuvarlak bir masada kaç yolla oturabilirler?
:::

::: exercise exr:sel-anagrams {level=1}
1. BANANA kelimesinin kaç anagramı vardır?
2. LETTER kelimesinin kaç anagramı vardır?
3. BANANA kelimesinin anagramlarından kaçı B ile başlar?
:::

::: exercise exr:sel-poker {level=2}
Poker eli, 4 takımda 13 değer bulunan 52 karttan seçilen 5 kartlık bir kümedir.

1. Kare, aynı değerde 4 kart ve başka bir kart demektir. Kaç el karedir?
2. Full, aynı değerde 3 kart ve başka bir değerde 2 kart demektir. Kaç el fulldür?
3. Bütün eller eşit olasılıklıysa bu ikisinden hangisi daha olasıdır?
:::

::: exercise exr:sel-paths-through {level=2}
$(0, 0)$ noktasından $(6, 4)$ noktasına giden kafes yollarını düşünün.

1. Kaç tane vardır?
2. Kaçı $(3, 2)$ noktasından geçer?
3. Kaçı $(3, 2)$ noktasından geçmez?
:::

::: exercise exr:sel-nonneg-solutions {level=2}
$x_1 + x_2 + x_3 + x_4 = 10$ denklemini düşünün.

1. Negatif olmayan tam sayılarda kaç çözümü vardır?
2. Pozitif tam sayılarda kaç çözümü vardır?
3. $x_1 \le 2$ koşuluyla negatif olmayan tam sayılarda kaç çözümü vardır? (İpucu: $x_1 \ge 3$ olan çözümleri sayın ve tümleyeni kullanın.)
:::

::: exercise exr:sel-dice {level=2}
Aynı renkli üç zar 56 sonuç verir (@ex:sel-dice), farklı renkli üç zar ise 216 sonuç verir.

1. 56 sonucu, gösterdikleri farklı yüzlerin sayısına (1, 2 ya da 3) göre ayırın. Her grupta kaç sonuç vardır?
2. Her gruptan bir sonuç için, kaç renkli atış o sonucu verir?
3. Üç grubun birlikte $216$ renkli atış verdiğini kontrol edin.
:::

::: exercise exr:sel-couples {level=2}
Dört çift, birbirinden döndürmeyle elde edilen düzenler aynı sayılmak üzere yuvarlak bir masada oturuyor. Erkekler ve kadınlar dönüşümlü olacak biçimde kaç yolla oturabilirler? (İpucu: önce erkekleri oturtun, sonra kadınları boşluklara yerleştirin.)
:::

::: exercise exr:sel-chair-identity {level=2}
$n$ kişi arasından seçilen, başkanı olan $k$ kişilik komiteleri iki yoldan sayarak, $1 \le k \le n$ için $k \binom{n}{k} = n \binom{n-1}{k-1}$ olduğunu ispatlayın.
:::

::: exercise exr:sel-no-consecutive {level=3}
$[n]$ kümesinin bir alt kümesi, hiçbir $i$ için hem $i$ hem $i + 1$ elemanını içermiyorsa ardışık iki elemanı yoktur.

1. $[7]$ kümesinin ardışık iki elemanı olmayan 3 elemanlı alt kümelerini listeleyin.
2. $[n]$ kümesinin ardışık iki elemanı olmayan bir $k$ elemanlı $\{a_1 < a_2 < \dots < a_k\}$ alt kümesi için $b_i = a_i - (i - 1)$ alın. $\{b_1, \dots, b_k\}$ kümesinin $[n - k + 1]$ kümesinin $k$ elemanlı bir alt kümesi olduğunu ve bu fonksiyonun birebir örten olduğunu gösterin.
3. Bu tür alt kümelerin sayısının $\binom{n - k + 1}{k}$ olduğu sonucuna varın.
:::

::: exercise exr:sel-multiset-shift {level=3}
@thm:stars-and-bars için ikinci bir ispat verin. $[n]$ üzerindeki bir $k$-çoklu kümeyi $a_1 \le a_2 \le \dots \le a_k$ diye yazın ve onu $\{a_1, a_2 + 1, a_3 + 2, \dots, a_k + k - 1\}$ kümesine gönderin. Bunun, $[n]$ üzerindeki $k$-çoklu kümelerden $[n + k - 1]$ kümesinin $k$ elemanlı alt kümelerine birebir örten bir fonksiyon olduğunu gösterin.
:::

::: exercise exr:sel-multinomial-recurrence {level=3}
1. Toplamı $n$ olan $k_1, \dots, k_m \ge 1$ sayılarını alın. Kelimeleri ilk harflerine göre sayarak şunu ispatlayın:
$$ \binom{n}{k_1, \dots, k_m} = \sum_{i = 1}^{m} \binom{n - 1}{k_1, \dots, k_i - 1, \dots, k_m} . $$
2. Bazı $k_i$ değerleri 0 olduğunda neyin değiştiğini açıklayın.
3. $(x_1 + \cdots + x_m)^n = (x_1 + \cdots + x_m)^{n-1} (x_1 + \cdots + x_m)$ yazarak ve madde 1'i kullanarak, $n$ üzerinden tümevarımla multinom teoremini (@thm:sel-multinomial-theorem) ispatlayın.
:::

::: exercise exr:sel-rooks {level=3}
Bir kale, bulunduğu satır ve sütun boyunca saldırır. Bir tahtadaki kaleler, hiçbir ikisi aynı satırı ya da sütunu paylaşmıyorsa birbirine saldırmaz.

1. Birbirine saldırmayan 8 kale, $8 \times 8$ bir tahtada kaç yolla durabilir?
2. $n \times n$ bir tahtada birbirine saldırmayan $k$ kalenin $\binom{n}{k}^2 k!$ yolla ve $\binom{n}{k} n^{\underline{k}}$ yolla durabileceğini iki yoldan gösterin ve iki cevabın aynı olduğunu kontrol edin.
:::

::: exercise exr:sel-lex-rank {level=2 compute=true}
$[n]$ kümesinin permütasyonlarını sözlük sırasıyla, 1'den başlayarak numaralandırıp listelemek için `examples/D1/permutations` içindeki `NextPermutation` fonksiyonunu kullanın.

1. $n = 4$ için listede 3142'nin yerini bulun.
2. $n = 5$ için listede 100. yerdeki permütasyonu bulun.
3. $r$. yerdeki permütasyonun neden $1 + \lfloor (r - 1) / (n - 1)! \rfloor$ harfiyle başladığını açıklayın ve bunu kullanarak madde 2'nin cevabını elle bulun.
:::

::: exercise exr:sel-injections-lean {level=2 lean=true}
Mathlib ile Lean'de `α ↪ β`, `α` tipinden `β` tipine birebir fonksiyonların tipidir ve `Nat.descFactorial n k`, $n^{\underline{k}}$ değeridir. `Fintype.card_embedding_eq` teoremi `Fintype.card (α ↪ β) = (Fintype.card β).descFactorial (Fintype.card α)` olduğunu söyler.

1. `Fin 3` tipinden `Fin 8` tipine birebir fonksiyonların sayısının 336 olduğunu ispatlayın.
2. @thm:count-injections teoremini `Fin k ↪ Fin n` için ifade edin ve ispatlayın.
:::

::: lean exr:sel-injections-lean
:::

::: exercise exr:sel-burnside {level=4 source=burnside1897}
$n \ge 1$ ve $k \ge 1$ alın ve $X$, yerleri $0, \dots, n - 1$ diye numaralanmış, $k$ renk üzerinden $n$ uzunluğundaki kelimelerin kümesi olsun. $0 \le r < n$ için $t_r$ döndürmesi, $w$ kelimesini, $i + r$ (mod $n$) yerindeki harfi $w_i$ olan kelimeye gönderir. Kısım 5'teki gibi, kolye, kelimelerin döndürmeler altındaki bir sınıfıdır. $t_r(w) = w$ olan kelimelerin sayısına $\operatorname{fix}(r)$, $t_r(w) = w$ olan $r$ değerlerinin sayısına $\operatorname{st}(w)$ deyin.

1. $w$ ve $v$ aynı kolyede olan kelimeler olsun ve $t_{r_0}(w) = v$ olsun. $t_r(w) = v$ olmasının ancak ve ancak $t_{r - r_0}(w) = w$ ise gerçekleştiğini gösterin; burada $r - r_0$ mod $n$ alınır. Buradan $\operatorname{st}(w) \cdot \lvert C \rvert = n$ olduğunu çıkarın; $C$, $w$ kelimesinin kolyesidir.
2. $t_r(w) = w$ olan $(r, w)$ ikililerini iki yoldan sayın ve Burnside lemmasını ispatlayın: kolye sayısı şudur:
$$ \frac{1}{n} \sum_{r = 0}^{n - 1} \operatorname{fix}(r) . $$
3. $\operatorname{fix}(r) = k^{\gcd(r, n)}$ olduğunu gösterin; $\gcd(0, n) = n$ alınır. (İpucu: $t_r(w) = w$, mod $n$ olmak üzere her $i$ için $w_i = w_{i + r}$ demektir; o zaman $i$ ve $j$ yerleri ancak ve ancak $i \equiv j$ mod $\gcd(r, n)$ ise aynı harfi taşımak zorundadır.)
4. 2 renkle 4 boncuklu ve 6 boncuklu kolyelerin sayısını bulun ve @fig:necklace-rotations ile karşılaştırın.
5. $p$ bir asal olsun. $k$ renkle $p$ boncuklu $(k^p - k)/p + k$ kolye olduğunu gösterin ve $p$'nin $k^p - k$ sayısını böldüğünü çıkarın.
:::

## Konuşalım

- $26^3$ ile $26 \cdot 25 \cdot 24$ arasındaki farkı, örnek olarak bir kilit kodunu ve bir podyumu kullanarak bir arkadaşınıza açıklayın.
- @thm:count-combinations ispatı $k!$ ile bölüyor, Kısım 3'teki zarlar ise bölmenin başarısız olabileceğini gösteriyor. İki durumun ortak yanlarını ve nerede ayrıldıklarını tartışın.
- @fig:twelvefold-way içinden bir hücre seçin ve günlük hayattan o hücreye düşen bir problem uydurun. Bir arkadaşınızdan hücreyi bulmasını isteyin.
- $\binom{n}{k} = n! / (k! \, (n-k)!)$ formülü mü, yoksa Pascal kuralı mı $\binom{n}{k}$ için daha iyi bir tanımdır? Her birinin neyi kolaylaştırdığını tartışın.
- Permütasyonların sayısını bir formül verse bile, bütün permütasyonları listeleyen bir programın neden yararlı olduğunu tartışın.
