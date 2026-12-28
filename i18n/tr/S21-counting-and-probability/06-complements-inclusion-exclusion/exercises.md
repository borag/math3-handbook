---
title: Alıştırmalar
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/exercises.md
source_hash: "a00f145f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:inx-codes {level=1}
Bir kod, 00000'dan 99999'a kadar 5 rakamlı bir dizgidir. Kaç kod (a) en az bir 0 içerir, (b) en az bir çift rakam içerir, (c) beş rakamı da birbirine eşit değildir?
:::

::: exercise exr:inx-committee {level=1}
Bir kulüpte 8 kadın ve 6 erkek var. 5 üyeli bir kurul seçiliyor. Kaç kurulda (a) en az bir kadın vardır, (b) en az bir kadın ve en az bir erkek vardır?
:::

::: exercise exr:inx-venn-fill {level=1}
100 öğrenciden 45'i biyoloji, 38'i fizik okuyor, 15'i ise ikisini birden okuyor. Her bölgedeki öğrenci sayısını gösteren Venn şemasını çizin. Kaç öğrenci ne biyoloji ne fizik okuyor? Kaç öğrenci fizik okuyor ama biyoloji okumuyor?
:::

::: exercise exr:inx-divisible {level=1}
1'den 500'e kadar olan sayılardan kaçı 3'e veya 7'ye bölünür? Kaçı ne 3'e ne 7'ye bölünür?
:::

::: exercise exr:inx-three-sets {level=1}
$A$, $B$ ve $C$ kümelerinde $|A| = 20$, $|B| = 15$ ve $|C| = 12$ olsun. Ayrıca $|A \cap B| = 6$, $|A \cap C| = 5$, $|B \cap C| = 4$ ve $|A \cap B \cap C| = 2$ olsun. $|A \cup B \cup C|$ değerini bulun.
:::

::: exercise exr:inx-d7 {level=1}
$D_7$ değerini bulmak için @thm:inx-derange teoremini kullanın. 7 nesnenin sıralamalarının kaçta kaçı düzensiz sıralamadır? Bunu $\frac{1}{e}$ ile karşılaştırın.
:::

::: exercise exr:inx-lan {level=2}
@pit:inx-double içinde Canan 999 600 el buldu, doğru sayı ise 886 656'dır. Canan'ın yönteminin, tam olarak $k$ as içeren bir eli $k$ kez saydığını gösterin. 112 944 farkını açıklamak için @sec:inx-complement içindeki tabloyu kullanın.
:::

::: exercise exr:inx-dice {level=2}
Kırmızı, beyaz ve mavi üç zar atılıyor. $6^3 = 216$ çıktıdan kaçında (a) en az bir 6 gelir, (b) en az bir 6 ve en az bir 1 gelir?
:::

::: exercise exr:inx-row {level=2}
Ayşe ve Bao'nun da aralarında bulunduğu altı kişi, 6 sandalyelik bir sıraya oturuyor. Kaç farklı biçimde (a) Ayşe ile Bao yan yana oturmaz, (b) Ayşe ilk sandalyede, Bao da son sandalyede oturmaz?
:::

::: exercise exr:inx-bits {level=2}
8 bitlik bir dizgi, her biri 0 ya da 1 olan 8 rakamdan oluşan bir dizgidir. Kaç tane 8 bitlik dizgi en az iki tane 1 rakamı içerir?
:::

::: exercise exr:inx-coprime {level=2}
210 sayısı $2 \cdot 3 \cdot 5 \cdot 7$ çarpımına eşittir. 1'den 210'a kadar olan sayılardan kaçı 2, 3, 5 ve 7'nin hiçbirine bölünemez? Dört küme için içerme-dışlama ilkesini kullanın.
:::

::: exercise exr:inx-toys {level=2}
Birbirinden farklı altı oyuncak 3 çocuğa veriliyor ve bir çocuk istediği sayıda oyuncak alabiliyor. Kaç farklı biçimde her çocuk en az bir oyuncak alır?
:::

::: exercise exr:inx-six-friends {level=2}
Altı arkadaş bir yılbaşı çekilişi yapıyor. Kaç çekilişte tam olarak 2 arkadaş kendi adını çeker? Kaç çekilişte en az bir arkadaş kendi adını çeker?
:::

::: exercise exr:inx-recurrence {level=3}
$n \ge 3$ için $D_n = (n - 1)(D_{n-1} + D_{n-2})$ olduğunu bir sayma ile ispatlayın. Kuralı @sec:inx-derange içindeki tabloyla kontrol edin.
:::

::: exercise exr:inx-exactly-one {level=3}
$A$, $B$ ve $C$ kümelerinden tam olarak birinde bulunan elemanların sayısının şu ifadeye eşit olduğunu ispatlayın:
$$ |A| + |B| + |C| - 2\left(|A \cap B| + |A \cap C| + |B \cap C|\right) + 3|A \cap B \cap C|. $$
:::

::: exercise exr:inx-squares-cubes {level=3}
1'den 1000'e kadar olan sayılardan kaçı bir doğal sayının ne karesi ne de küpüdür?
:::

::: exercise exr:inx-couples {level=4}
Dört evli çift 8 sandalyelik bir sıraya oturuyor. Hiçbir koca eşinin yanına oturmayacak biçimde kaç farklı oturma düzeni vardır?
:::

::: exercise exr:inx-parity {level=4}
(a) $n \ge 2$ için $D_n = n D_{n-1} + (-1)^n$ olduğunu ispatlamak için @thm:inx-derange teoremini kullanın.

(b) $n$ tek iken $D_n$ sayısının çift, $n$ çift iken tek olduğunu ispatlayın.
:::

## Konuşalım

1. @pit:inx-double içindeki Canan'ın yöntemi doğal geliyor ve pek çok insan aynı hatayı yapıyor. “Önce bir as seçin” düşüncesi neden güvenli görünüyor? Bir sayma yöntemine güvenmeden önce onu nasıl kontrol edebilirsiniz?
2. Tümleyen yoluyla sayma ne zaman doğrudan saymadan daha kolaydır? Daha kolay olmadığı bir problem bulun.
3. @thm:inx-three ispatında her elemanın kaç kez sayıldığını sayarız. Bu fikri bir arkadaşınıza 1'den 30'a kadar olan sayılarla ve 2, 3 ve 5'in katlarından oluşan kümelerle anlatın.
4. Proje. 5 kartla yılbaşı çekilişini çok kez yapın ya da 30 kişilik bir sınıfta herkesten numaralı 5 kartı karıştırıp bir sıraya dağıtmasını isteyin. Bir kartın kendi yerine düşüp düşmediğini kaydedin. Hiçbir kartın kendi yerine düşmediği dağıtımların oranını $\frac{44}{120} \approx 0.37$ ile karşılaştırın. Sonra aynısını 10 kartla yapın. Oran değişiyor mu?
