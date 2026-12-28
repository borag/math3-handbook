---
title: "Birkaç adımda seçimler"
source: content/S21-counting-and-probability/03-choosing-subsets/04-cmb-mixed.md
source_hash: "627ab9c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok sayım, kombinasyonların yanı sıra Bölüm 1'deki çarpma yoluyla sayma ilkesine ve toplama yoluyla sayma ilkesine de ihtiyaç duyar. Seçimi adımlara bölün. Her adımda @sec:cmb-order kısmındaki testi uygulayın.

## İki gruptan seçimler

::: example ex:cmb-women-men (İki gruptan bir kurul)
Bir kulüpte 6 kadın ve 4 erkek var. 4 üyeli bir kurulda tam 2 kadın ve 2 erkek bulunuyor. Böyle kaç kurul vardır?

Önce kadınları seçin: $\binom{6}{2} = 15$ yol. Kadınların her seçimi için erkekleri seçin: $\binom{4}{2} = 6$ yol. @thm:mpr-product gereğince $15 \cdot 6 = 90$ kurul vardır.
:::

::: example ex:cmb-full-house (Ful)
Ful, bir değerden üç kart ve başka bir değerden iki kart içeren 5 kartlık bir eldir, örneğin üç papaz ve iki yedili. Bir destede 13 değer vardır ve her değerden 4 kart bulunur. Kaç el fuldür?

Üç kartın değerini seçin: 13 yol. Bu değerin 4 kartından üçünü seçin: $\binom{4}{3} = 4$ yol. İki kartın değerini diğer 12 değer arasından seçin: 12 yol. Bu değerin 4 kartından ikisini seçin: $\binom{4}{2} = 6$ yol. Böylece $13 \cdot 4 \cdot 12 \cdot 6 = 3744$ full vardır. İki değer burada sıralı seçilir, çünkü rolleri farklıdır: üç papaz ve iki yedili, üç yedili ve iki papazla aynı el değildir.
:::

## Başkanlı bir kurul

::: example ex:cmb-chair (İki sırayla sayın)
10 üyeli bir kulüp 4 üyeli bir kurul seçiyor ve 4 üyeden biri başkan oluyor. Bunu kaç yolla yapabilir?

Birinci yol: önce kurulu seçin, $\binom{10}{4} = 210$ yol, sonra 4 üyesi arasından başkanı seçin. Bu $210 \cdot 4 = 840$ verir. İkinci yol: başkanı 10 üyenin tamamından seçin, sonra diğer 3 üyeyi geriye kalan 9 kişiden seçin, $\binom{9}{3} = 84$ yol. Bu $10 \cdot 84 = 840$ verir. İki yol aynı nesneleri sayar, bu yüzden aynı sonucu vermelidir.
:::

@ex:cmb-chair örneğindeki iki yol, her $n$ ve $k$ için bir özdeşlik verir.

::: proposition prop:cmb-chair (Başkanlı kurullar)
$1 \le k \le n$ olsun. O zaman şu eşitlik geçerlidir:
$$ k \binom{n}{k} = n \binom{n - 1}{k - 1}. $$
:::

::: proof
$n$ kişiden, bir üyesi başkan olan $k$ kişilik kurulları sayalım. Önce kurulu, sonra başkanını seçersek $\binom{n}{k} \cdot k$ yol vardır. Önce başkanı, sonra diğer $k - 1$ üyeyi geriye kalan $n - 1$ kişiden seçersek $n \cdot \binom{n - 1}{k - 1}$ yol vardır. İki sayı da aynı kümeyi sayar, bu yüzden eşittir.
:::

Bu türden bir ispata iki yolla sayarak ispat denir. Bölüm 4 bunu Pascal kuralı için yeniden kullanır.

## Durumlar

::: example ex:cmb-at-least (En az bir kadın)
@ex:cmb-women-men örneğindeki kulüpte, 4 kişilik kaç kurulda en az bir kadın vardır?

Kadın sayısına göre ayırın: 1, 2, 3 ya da 4. Bu durumlar çakışmaz. Bölüm 1'deki iki ilkeye göre sayım şudur:
$$ \binom{6}{1}\binom{4}{3} + \binom{6}{2}\binom{4}{2} + \binom{6}{3}\binom{4}{1} + \binom{6}{4}\binom{4}{0} = 24 + 90 + 80 + 15 = 209. $$
Daha kısa bir yol var. Bütün kurulların sayısı $\binom{10}{4} = 210$'dur ve yalnızca bir kurulda hiç kadın yoktur: 4 erkek. Yani $210 - 1 = 209$. Bölüm 6 bu sayma yolunu geliştirir (@sec:inx-complement).
:::

::: pitfall pit:cmb-double-count (Birini seçin, sonra gerisini)
@ex:cmb-at-least için Rui şöyle diyor: “Bir kadın olduğundan emin olmak için bir kadın seçin, 6 yol. Sonra diğer 3 üyeyi geriye kalan 9 kişiden seçin, $\binom{9}{3} = 84$ yol. Yani $6 \cdot 84 = 504$ kurul var.” Kadınlar Ayşe ile Bea, erkekler Cy ile Dan olan kurulu alın. Rui bunu iki kez sayıyor: bir kez ilk seçilen kadın Ayşe iken, bir kez de Bea iken. Cevap 209 olmalıdır ve bu, 210 kurulun tamamından azdır. Her nesnenin tek bir yolla elde edildiğini kontrol edin.
:::

::: check chk:cmb-mixed
1. 5 kişilik bir takımda 8 kızdan 3 kız ve 7 erkekten 2 erkek var. Kaç takım vardır?
2. Bir çember üzerinde on nokta var. Bunlardan ikisini birleştiren kaç doğru parçası vardır? Üçünü köşe olarak alan kaç üçgen vardır?
3. 12 kenarlı bir çokgenin kaç köşegeni vardır? Köşegen, yan yana olmayan iki köşeyi birleştirir.
4. @prop:cmb-chair özdeşliğini $n = 6$ ve $k = 2$ için kontrol edin.
:::
