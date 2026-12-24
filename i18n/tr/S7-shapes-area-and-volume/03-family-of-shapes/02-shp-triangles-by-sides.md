---
title: Kenarlarına göre üçgenler
source: content/S7-shapes-area-and-volume/03-family-of-shapes/02-shp-triangles-by-sides.md
source_hash: "d4cef712"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her üçgenin üç kenarı vardır. Bazen üç kenar eşittir, bazen ikisi eşittir, bazen de hiçbir ikisi eşit değildir. Bu kısımda üçgenleri kenarlarına göre ayıracaksınız ve eşit kenarların açılar hakkında ne söylediğini göreceksiniz.

## Üç tür üçgen

Bir üçgenin üç kenarını cetvelle ölçün. Sonra üç uzunluğu karşılaştırın.

- Üç kenarı eşit olan üçgene **eşkenar üçgen** denir.
- En az iki kenarı eşit olan üçgene **ikizkenar üçgen** denir.
- Üç kenarının uzunluğu birbirinden farklı olan üçgene **çeşitkenar üçgen** denir: kenarlarından hiçbir ikisi eşit değildir.

@fig:shp-by-sides her türden bir üçgeni gösteriyor. Eşitlik işaretleri hangi kenarların eşit olduğunu söyler. Çeşitkenar üçgende her kenarın çizgi sayısı farklıdır, bu yüzden hiçbir iki kenar eşit değildir.

::: figure fig:shp-by-sides {fig=s7-shp-by-sides width=0.75}
Kenarlarına göre ayrılmış üçgenler. Çizgi sayısı aynı olan kenarlar eşittir.
:::

İkizkenar üçgenin tanımındaki “en az iki” sözlerine bakın. Eşkenar üçgenin üç kenarı eşittir, yani en az iki kenarı eşittir. O hâlde her eşkenar üçgen aynı zamanda bir ikizkenar üçgendir. Yalnızca iki kenarı eşit olan bir ikizkenar üçgende üçüncü kenara taban denir. Tabanın karşısındaki köşeye tepe denir.

İngilizcede bu üçgenin adı “isosceles”tir ve “eşit bacaklı” demektir: eşit olan iki kenar bacaklardır.

::: example ex:shp-sort-sides (Ölçerek ayırın)
Kim üç üçgen ölçüyor. Birincisinin kenarları 5 cm, 5 cm ve 3 cm. İki kenarı eşit, bu yüzden tabanı 3 cm olan bir ikizkenar üçgendir. İkincisinin kenarları 4 cm, 4 cm ve 4 cm. Bu bir eşkenar üçgendir ve aynı zamanda ikizkenardır. Üçüncüsünün kenarları 3 cm, 4 cm ve 5 cm. Hiçbir iki kenarı eşit değil, bu yüzden çeşitkenar üçgendir.
:::

## İkizkenar üçgeni katlayın

Müsvedde kâğıdına AB ve AC kenarları eşit olan bir ABC ikizkenar üçgeni çizin ve kesin. AB kenarı AC kenarının üzerine gelecek biçimde katlayın. @fig:shp-iso-fold içindeki (a) resmi, katı A'dan BC üzerindeki M noktasına giden kesikli bir doğru olarak gösteriyor.

::: figure fig:shp-iso-fold {fig=s7-shp-iso-fold width=0.7}
(a) A'dan M'ye giden kat, ikizkenar üçgenin bir yarısını öbür yarısının üzerine koyar. (b) Bir eşkenar üçgen üç biçimde katlanır.
:::

::: proposition prop:shp-iso-base (İkizkenar üçgenin taban açıları)
Bir ikizkenar üçgende tabanın uç noktalarındaki iki açı eşittir.
:::

::: proof (Neden işe yarar)
Üçgeni, A'dan geçen ve A'daki açıyı iki eşit parçaya ayıran doğru boyunca katlayın. O zaman AB kenarı AC kenarının üzerine gelir. İki kenar eşittir, bu yüzden B noktası C noktasının üzerine düşer. BM kenarı CM kenarının üzerine düşer, dolayısıyla B'deki açı C'deki açının üzerine düşer ve ona tam oturur. Birbirine tam oturan iki açı eşittir.
:::

Kat ayrıca M'nin BC'nin orta noktası olduğunu ve katın BC ile dik açı yaptığını gösterir.

::: proposition prop:shp-equi-angles (Eşkenar üçgenin açıları)
Bir eşkenar üçgenin her açısı $60^\circ$'dir.
:::

::: proof (Neden işe yarar)
Üçgene ABC deyin. AB ve AC eşittir, bu yüzden @prop:shp-iso-base gereğince B ve C'deki açılar eşittir. BA ve BC de eşittir, bu yüzden aynı biçimde A ve C'deki açılar eşittir. Böylece üç açının hepsi eşittir. Toplamları $180^\circ$'dir (@prop:prot-triangle-sum), bu yüzden her biri $180 \div 3 = 60$ derecedir.
:::

Demek ki bir eşkenar üçgenin kenarları da açıları da eşittir. Bu, üç kenarlı düzgün çokgendir ve Kısım 1'deki tabloda yer alan düzgün üçgendir.

::: pitfall pit:shp-iso-turned (Eşit kenarlar herhangi bir yöne bakabilir)
Canan, bir ikizkenar üçgenin tabanı üzerinde durması ve tepesinin yukarıda olması gerektiğini düşünüyor. Ama üçgeni sayfada döndürebilirsiniz ve kenarları uzunluklarını korur. Bir ikizkenar üçgen bacaklarından biri üzerinde yatabilir ya da aşağıya bakabilir. Tabanı bulmak için önce eşit olan iki kenarı arayın. Üçüncü kenar, nerede olursa olsun, tabandır.
:::

::: check chk:shp-sides
1. Bir üçgenin kenarları 6 cm, 4 cm ve 6 cm. Bu ne tür bir üçgendir? Hangi kenar tabandır?
2. Her ikizkenar üçgen eşkenar mıdır? Her eşkenar üçgen ikizkenar mıdır?
3. Bir ikizkenar üçgende tabanın bir ucundaki açı $70^\circ$'dir. Tabanın öbür ucundaki açı kaç derecedir? Tepedeki açı kaç derecedir?
:::
