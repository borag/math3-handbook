---
title: Seçimler
source: content/D1-discrete-mathematics/02-permutations-combinations/02-selections.md
source_hash: "83428e7d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

8 kişi arasından seçilen 3 kişilik bir komitede altın ya da bronz madalya yoktur: yalnızca üyelerin kümesi önemlidir. Açılışta bu tür kümeler, önce podyumlar sayılıp sonra bu sayı her kümenin 6 farklı sırasına bölünerek sayılmıştı. Bu kısım, o bölmeyi iki yoldan sayma ile bir ispata dönüştürür.

## Kombinasyonlar

::: definition def:combination (Kombinasyon)
$A$ sonlu bir küme ve $k \ge 0$ bir tam sayı olsun. $A$'nın tam $k$ elemanlı bir alt kümesine $A$'nın bir $k$-**kombinasyon**u (combination) ya da $k$ elemanlı bir alt kümesi denir. $A$'nın bütün $k$ elemanlı alt kümelerinin kümesini $\binom{A}{k}$ ile gösteririz.
:::

::: lean def:combination
:::

$[4]$ kümesinin 2 elemanlı alt kümeleri $\{1,2\}$, $\{1,3\}$, $\{1,4\}$, $\{2,3\}$, $\{2,4\}$ ve $\{3,4\}$'tür, toplam altı tane. 31 gibi bir 2-dizilim $\{1, 3\}$ alt kümesini verir, 13 de aynı alt kümeyi verir. Her 2 elemanlı alt küme 2 dizilimden gelir ve $4^{\underline{2}} = 12$ dizilim vardır, yani $12 / 2 = 6$ alt küme vardır.

::: theorem thm:count-combinations (Kombinasyonları saymak)
$A$, $n$ elemanlı sonlu bir küme olsun ve $0 \le k \le n$ olsun. O zaman şu eşitlik geçerlidir:
$$ \left\lvert \binom{A}{k} \right\rvert = \frac{n^{\underline{k}}}{k!} = \frac{n!}{k! \, (n - k)!} . $$ {#eq:sel-combinations}
:::

::: proof
$W$, $A$'nın $k$-dizilimlerinin kümesi olsun. $R \subseteq W \times \binom{A}{k}$ de, $S$'nin $w$'nin harflerinin kümesi olduğu $(w, S)$ ikililerini içersin. $R$'yi iki yoldan sayarız (@thm:double-counting).

Her $w$ diziliminin tek bir harf kümesi vardır ve $w$'nin harfleri birbirinden farklı olduğu için bu kümenin $k$ elemanı vardır. Yani her satır toplamı 1'dir ve @thm:count-injections gereğince $\lvert R \rvert = \lvert W \rvert = n^{\underline{k}}$ olur.

$k$ elemanlı bir $S$ alt kümesini sabitleyin. Harf kümesi $S$ olan dizilimler, $S$ üzerinde uzunluğu $k$ olan ve bütün harfleri farklı olan kelimelerdir, yani $S$'nin kelime olarak yazılmış permütasyonlarıdır. @thm:count-permutations gereğince bunlardan $k!$ tane vardır. Yani her sütun toplamı $k!$'dir ve $\lvert R \rvert = k! \cdot \bigl\lvert \binom{A}{k} \bigr\rvert$ olur.

İki sayım eşittir, dolayısıyla $\bigl\lvert \binom{A}{k} \bigr\rvert = n^{\underline{k}} / k!$ bulunur. Son olarak $n^{\underline{k}} \cdot (n - k)! = n!$ olur, çünkü $n (n-1) \cdots (n - k + 1)$ çarpımı $(n - k)(n - k - 1) \cdots 1$ ile devam eder.
:::

::: lean thm:count-combinations
:::

@eq:sel-combinations içindeki sayı yalnızca $n$ ve $k$'ye bağlıdır ve onu $\binom{n}{k}$ diye yazarız; Türkçede genellikle “$n$'nin $k$'lı kombinasyonu” diye okunur. F1 Bölüm 7 aynı sembolü Pascal kuralı ve sınır değerleriyle tanımlamıştı. Bölüm 3 iki anlamın aynı olduğunu gösterir, bu yüzden sembolü şimdiden rahatça kullanabiliriz. $k > n$ için $k$ elemanlı alt küme yoktur ve $\binom{n}{k} = 0$ alırız. Bu, $n^{\underline{k}} = 0$ olduğu için $n^{\underline{k}} / k!$ ile uyumludur.

İspat, birçok kez geri gelen bir örüntüdür. Bir $Y$ kümesinin her nesnesi, bir $X$ kümesinin tam $m$ nesnesinden yapılıyorsa ve $X$'in her nesnesi tek bir $Y$ nesnesi yapıyorsa $\lvert Y \rvert = \lvert X \rvert / m$ olur. Burada $X$ dizilimlerin kümesi, $Y$ alt kümelerin kümesi ve $m = k!$'dir. Kısım 5 bu kuralı genel olarak belirtir.

::: example ex:sel-committees (Komiteler ve eller)
10 kişilik bir sınıftan 4 kişilik bir komite $\binom{10}{4} = \frac{10 \cdot 9 \cdot 8 \cdot 7}{4 \cdot 3 \cdot 2 \cdot 1} = 210$ farklı biçimde seçilebilir. Bir poker eli, 52 kartın 5 elemanlı bir alt kümesidir, yani
$$ \binom{52}{5} = \frac{52 \cdot 51 \cdot 50 \cdot 49 \cdot 48}{120} = 2\,598\,960 $$
el vardır. Başkanlı 4 kişilik bir komite için: komiteyi 210 yolla seçin, sonra başkanı 4 üyesi arasından seçin, bu $210 \cdot 4 = 840$ eder. Ya da başkanı 10 kişi arasından seçin ve diğer 3 kişiyi geriye kalan 9 kişi arasından seçin, bu $10 \cdot \binom{9}{3} = 10 \cdot 84 = 840$ eder.
:::

Başkanlı komitelerin iki sayımı, olması gerektiği gibi aynı sonucu verir. Böyle bir sayım çifti bir özdeşliği ispatlar; burada bu özdeşlik $4 \binom{10}{4} = 10 \binom{9}{3}$'tür. Bölüm 3 birçok özdeşliği bu yolla ispatlar.

::: example ex:sel-complement-subsets (Kimin kalacağını seçmek)
10 kişiden 7'sini bir geziye seçmek, evde kalacak 3 kişiyi seçmektir. $S \mapsto [10] \setminus S$ fonksiyonu $\binom{[10]}{7}$'den $\binom{[10]}{3}$'e birebir örtendir, bu yüzden $\binom{10}{7} = \binom{10}{3} = 120$ olur. Genel olarak $\binom{n}{k} = \binom{n}{n-k}$ olur, bu $n! / (k! (n-k)!)$ formülünden de açıktır.
:::

## Kafes yolları

$(0, 0)$ noktasından $(m, n)$ noktasına bir kafes yolu, tam sayı ızgarası üzerinde $m + n$ birim adım atan bir yürüyüştür. Her adım ya bir adım doğuya (E) ya da bir adım kuzeye (N) olur. Yürüyüş, bir sırayla, tam $m$ tane E adımı ve $n$ tane N adımı atmalıdır.

::: proposition prop:sel-lattice-paths (Kafes yollarını saymak)
$m, n \ge 0$ olsun. $(0, 0)$ noktasından $(m, n)$ noktasına giden kafes yollarının sayısı $\binom{m + n}{m}$'dir.
:::

::: proof
Bir yolu adımlarının kelimesi olarak kaydedin: $\{\mathrm{E}, \mathrm{N}\}$ üzerinde uzunluğu $m + n$ olan ve tam $m$ tane E harfi içeren bir kelime. Yol ve kelime birbirini belirler, yani bu birebir eşlemedir. Böyle bir kelime de E'nin bulunduğu yerlerin kümesiyle belirlenir: $[m + n]$'nin $m$ elemanlı bir alt kümesi. $m$ elemanlı her alt küme bir kelime verir. Yani yolların sayısı, $[m + n]$'nin $m$ elemanlı alt kümelerinin sayısıdır ve @thm:count-combinations gereğince bu $\binom{m + n}{m}$'dir.
:::

::: lean prop:sel-lattice-paths
:::

@fig:lattice-paths (a) bir yolu ve kelimesini gösterir.

::: figure fig:lattice-paths {fig=d1-lattice-paths width=0.9}
(a) $(0, 0)$'dan $(4, 2)$'ye giden EENENE yolunun kelimesinde E, 1, 2, 4 ve 6. yerlerdedir, yani bu yol $[6]$'nın 4 elemanlı $\{1, 2, 4, 6\}$ alt kümesidir. (b) $(0,0)$'dan her ızgara noktasına giden yolların sayısı, noktanın üzerine yazılmıştır. Her sayı, solundaki ve altındaki sayıların toplamıdır ve köşedeki sayı $\binom{6}{4} = 15$'tir.
:::

@fig:lattice-paths içindeki (b) resmi saymanın başka bir yolunu gösterir. $(i, j)$ noktasına giden bir yol ya $(i - 1, j)$ noktasından ya da $(i, j - 1)$ noktasından gelir ve bu iki tür yol ayrıktır. Bu yüzden toplama ilkesi, $(i, j)$ noktasındaki sayıyı solundaki ve altındaki sayıların toplamı olarak verir. Bu, yan yatırılmış Pascal kuralıdır ve Bölüm 3 bu fikri izler.

::: example ex:sel-paths-through (Bir noktadan geçen yollar)
Bir şehir ızgarasında $(0, 0)$ noktasından $(5, 3)$ noktasına en kısa yoldan yürümek bir kafes yoludur, bu yüzden $\binom{8}{3} = 56$ yürüyüş vardır. $(2, 1)$ noktasındaki kafeden geçen bir yürüyüş, kafeye kadar bir yürüyüşü ve ardından kafeden $(5, 3)$ noktasına bir yürüyüşü içerir. İkinci parça 3 adım E ve 2 adım N içeren bir yoldur. Çarpma ilkesi, kafeden geçen $\binom{3}{1} \binom{5}{2} = 3 \cdot 10 = 30$ yürüyüş verir. Kafeden geçmeyen yürüyüş sayısı $56 - 30 = 26$'dır.
:::

::: pitfall pit:sel-order-or-not (Sıra önemli mi?)
“Seçmek”, “ayırmak” ve “almak” sözcükleri sıranın önemli olup olmadığını söylemez. Aynı üyelere sahip ama farklı sırada olan iki sonucun aynı sonuç olup olmadığını sorun. 3 kişilik bir komite: aynı sonuç, yani $\binom{n}{3}$. Bir başkan, bir sekreter ve bir sayman: farklı sonuçlar, yani $n^{\underline{3}}$. Bazı roller adlandırılmış, diğerleri adlandırılmamışsa, başkanlı bir komitede olduğu gibi, iki parçaya çarpma ilkesini uygulayın.
:::

::: check chk:sel-selections
1. $\binom{8}{3}$ ve $\binom{8}{5}$ değerlerini hesaplayın. Neden eşitler?
2. Bir pizzacıda 9 malzeme var. Tam 3 farklı malzemeli kaç pizza yapılabilir?
3. $(0, 0)$ noktasından $(3, 3)$ noktasına kaç kafes yolu gider?
:::
