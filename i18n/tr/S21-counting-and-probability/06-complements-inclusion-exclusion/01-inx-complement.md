---
title: "Tümü eksi istemedikleriniz"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/01-inx-complement.md
source_hash: "23737946"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir telefon, 0000'dan 9999'a kadar 4 rakamlı bir kodla kilitli. Kaç kodda en az bir 7 rakamı vardır? Doğrudan saymak çok sayıda duruma ayrılır: bir tane 7 olan, iki tane 7 olan, üç tane 7 olan ve dört tane 7 olan kodlar vardır ve her durumda 7'ler farklı yerlerdedir. Tersinden saymak kısadır. 7 içermeyen bir kodda her rakam için 9 seçenek vardır, bu yüzden [[multiplication-principle]] gereğince böyle $9^4 = 6561$ kod vardır. Bütün kodların sayısı $10^4 = 10\,000$'dir. Her kodda ya bir 7 vardır ya da hiç 7 yoktur, bu yüzden en az bir 7 içeren kodların sayısı şudur:
$$ 10\,000 - 6561 = 3439. $$

## Bir kümenin tümleyeni

Sonlu bir $A$ kümesinin eleman sayısını $|A|$ ile yazarız. Örneğin $A = \{2, 4, 6, 8\}$ ise $|A| = 4$ olur. Bir sayma probleminde problemin bütün nesneleri, bütün kodların kümesi gibi, sonlu bir $U$ kümesi oluşturur. İstediğimiz nesneler $U$'nun bir $A$ alt kümesini oluşturur. $U$'nun $A$ içinde olmayan nesneleri $A$'nın tümleyenini oluşturur ve onu $A^c$ ile yazarız. @fig:inx-complement bir kümeyi ve tümleyenini gösteriyor.

::: figure fig:inx-complement {fig=s21-inx-complement width=0.8}
Dikdörtgen, bütün 10 000 kodun $U$ kümesidir. Boyalı daire, en az bir 7 içeren kodların $A$ kümesidir. Dikdörtgenin geri kalanı, 7 içermeyen 6561 kodun oluşturduğu $A^c$ tümleyenidir.
:::

::: proposition prop:inx-complement (Bir tümleyenin sayısı)
$A$, sonlu bir $U$ kümesinin alt kümesi olsun. O zaman şu eşitlik geçerlidir:
$$ |A| = |U| - |A^c|. $$
:::

::: proof
$U$'nun her elemanı ya $A$ içindedir ya da $A^c$ içindedir ve hiçbir eleman ikisinde birden değildir. Bu yüzden [[addition-principle]] gereğince $|U| = |A| + |A^c|$ olur. İki taraftan $|A^c|$ çıkarın.
:::

::: definition def:inx-complementary (Tümleyen yoluyla sayma)
Bir $A$ kümesini, onun $A^c$ tümleyenini sayarak ve $|U| - |A^c|$ değerini hesaplayarak saymaya **tümleyen yoluyla sayma** denir.
:::

Tümleyen yoluyla sayma, tümleyeni saymak kümeyi saymaktan kolay olduğunda işe yarar. “En az bir”, “hepsi değil” ve “bazı” gibi sözler bunun işaretidir. “En az bir 7” kümesinde çok sayıda durum vardır ama tümleyeni olan “7 yok” kümesinde yalnızca bir durum vardır.

::: example ex:inx-repeat (Tekrar eden bir rakam)
100'den 999'a kadar olan kaç sayıda, 717 ya da 335 gibi, en az bir rakam tekrar eder?

Bu aralıkta $999 - 100 + 1 = 900$ sayı vardır. Tümleyeni, yani üç rakamı da farklı olan sayıları sayın. İlk rakam için 1'den 9'a kadar 9 seçenek vardır. İkinci rakam için 9 seçenek vardır: 10 rakamdan ilk rakam dışında kalan 9 rakam. Üçüncü rakam için 8 seçenek vardır. Böylece $9 \cdot 9 \cdot 8 = 648$ sayının üç rakamı farklıdır ve $900 - 648 = 252$ sayıda bir rakam tekrar eder.
:::

::: example ex:inx-committee (İçinde erkek olan bir kurul)
Bir kulüpte 6 kadın ve 4 erkek var. 4 üyeli kaç kurulda en az bir erkek vardır?

Bütün kurulların sayısı $\binom{10}{4} = 210$'dur. Hiç erkek olmayan kurullarda 4 kadın vardır ve bunlardan $\binom{6}{4} = 15$ tane vardır. Böylece $210 - 15 = 195$ kurulda en az bir erkek vardır.
:::

## Aynı durumu iki kez saymak

Bir el, 52 kartlık bir iskambil destesinden seçilen 5 kartlık bir kümedir. Kaç elde en az bir as vardır? Tümleyen yoluyla sayma cevabı hemen verir. Bütün ellerin sayısı $\binom{52}{5} = 2\,598\,960$'tır. Hiç as içermeyen bir elde 5 kart, as olmayan 48 kart arasından seçilir, bu yüzden böyle $\binom{48}{5} = 1\,712\,304$ el vardır. Böylece
$$ \binom{52}{5} - \binom{48}{5} = 2\,598\,960 - 1\,712\,304 = 886\,656 $$
elde en az bir as vardır.

::: pitfall pit:inx-double (Önce bir as)
Canan, en az bir as içeren elleri başka bir yolla sayıyor. “Önce bir ası 4 yolla seçin. Sonra diğer 4 kartı kalan 51 karttan $\binom{51}{4} = 249\,900$ yolla seçin. Böylece $4 \cdot 249\,900 = 999\,600$ el vardır.” Cevabı, doğru sayıdan büyüktür. Maça ası, kupa ası ve sinek 2, 3 ve 4'ten oluşan eli düşünün. Canan'ın yöntemi bu eli iki kez oluşturur: bir kez maça asını ilk as alarak, bir kez de kupa asını ilk as alarak. @fig:inx-aces bu iki yolu gösteriyor. Üç as içeren bir el üç kez, dört as içeren bir el dört kez gelir.
:::

::: figure fig:inx-aces {fig=s21-inx-aces width=0.9}
Canan'ın yöntemi aynı eli iki yolla oluşturur. Üstte ilk as maça asıdır ve kupa ası diğer 4 kartın arasındadır. Altta ilk as kupa asıdır. İki seçim tek bir el verir.
:::

Bu Dikkat kutusu, bir sayma yöntemini kontrol etmenin yolunu gösterir: yöntemin iki yolla oluşturduğu bir nesne bulun. Böyle bir nesne varsa yöntem fazla sayıyor demektir. İki çare vardır. Birinci çare, yukarıdaki gibi tümleyen yoluyla saymaktır. İkinci çare, nesneleri her nesne tam olarak bir grupta olacak biçimde gruplara ayırmak ve grupların sayılarını toplamaktır. Asların durumunda gruplar, tam olarak 1, 2, 3 ve 4 as içeren ellerdir. Tam olarak $k$ as içeren bir elde 4 as arasından $k$ as ve öbür 48 kart arasından $5 - k$ kart vardır, bu yüzden [[multiplication-principle]] gereğince $\binom{4}{k}\binom{48}{5-k}$ el vardır.

| As sayısı | El sayısı |
| --- | --- |
| 1 | $\binom{4}{1}\binom{48}{4} = 4 \cdot 194\,580 = 778\,320$ |
| 2 | $\binom{4}{2}\binom{48}{3} = 6 \cdot 17\,296 = 103\,776$ |
| 3 | $\binom{4}{3}\binom{48}{2} = 4 \cdot 1128 = 4512$ |
| 4 | $\binom{4}{4}\binom{48}{1} = 1 \cdot 48 = 48$ |
| Toplam | $886\,656$ |

İki çare, olması gerektiği gibi aynı sayıyı verir. Canan'ın sayımı $999\,600 - 886\,656 = 112\,944$ kadar fazladır. @exr:inx-lan bu farkı açıklıyor.

::: check chk:inx-complement
1. 0000'dan 9999'a kadar 4 rakamlı kodların kaçında en az bir rakam 0 veya 1'dir?
2. Alfabemizin 29 harfinden oluşan 5 harfli dizgilerin kaçında en az bir ünlü vardır? Ünlüler A, E, I, İ, O, Ö, U ve Ü'dür.
3. Bir sınıfta 12 kız ve 10 erkek öğrenci var. 5 öğrencilik kaç takımda en az bir kız vardır?
4. Tom şöyle diyor: “5 kız ve 5 erkekten 3 kişilik, en az bir kız içeren takımları saymak için önce bir kızı 5 yolla seçerim, sonra 9 öğrenciden 2 öğrenciyi daha 36 yolla seçerim. Böylece 180 takım vardır.” Tom'un iki kez saydığı bir takım bulun ve doğru cevabı bulun.
:::
