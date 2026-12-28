---
title: Üç eksen
source: content/S23-vectors-and-complex-numbers/05-space/01-three-axes.md
source_hash: "19734756"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir odanın köşesine bakın: iki duvar ve zemin orada buluşur. Köşeden üç ayrıt çıkar: ikisi zemin boyunca, biri yukarı doğru. Odanın her noktasına köşeden bu ayrıtlar boyunca üç hareketle ulaşılır: birinci ayrıt boyunca birkaç metre, ikinci ayrıt boyunca birkaç metre ve yukarı doğru birkaç metre. Yani düzlemde bir noktayı iki sayı belirlediği gibi, uzayda bir noktayı üç sayı belirler.

## Noktalar ve kutular

Bir $O$ noktası, yani orijin seçin. $O$'dan geçen ve ikişer ikişer dik olan üç doğru seçin. Bunlar $x$ ekseni, $y$ ekseni ve $z$ eksenidir. Her eksende bir uzunluk birimi ve bir pozitif yön işaretleriz. $\mathbf{e}_1$, $\mathbf{e}_2$ ve $\mathbf{e}_3$, üç eksenin pozitif yönleri boyunca uzanan, uzunluğu 1 olan vektörler olsun. Birçok kitap bunlar için $\mathbf{i}$, $\mathbf{j}$ ve $\mathbf{k}$ yazar. Biz $i$ harfini Bölüm 6'daki karmaşık sayılar için ayırıyoruz.

Üç eksen, birbirinin simetriği olan iki biçimde düzenlenebilir (@fig:space-axes).

::: definition def:right-handed-system (Sağ el sistemi)
Aşağıdaki durum geçerliyse eksenler bir **sağ el sistemi** oluşturur. $\mathbf{e}_3$'ün ucundan bakıldığında, $\mathbf{e}_1$'i $\mathbf{e}_2$'ye götüren çeyrek dönüş saat yönünün tersindedir.
:::

::: lean def:right-handed-system
:::

Bunun için bir el kuralı vardır. Sağ elinizin parmaklarını $\mathbf{e}_1$'den $\mathbf{e}_2$'ye doğru kıvırın. Sağ el sisteminde başparmağınız o zaman $\mathbf{e}_3$ yönünü gösterir. Bu kitapta her zaman bir sağ el sistemi kullanırız. @fig:space-axes (a) içindeki gibi $z$ ekseni yukarı, $x$ ekseni okuyucuya doğrudur.

::: figure fig:space-axes {fig=s23-space-axes width=0.75}
(a) Bir sağ el sistemi: yukarıdan bakıldığında $\mathbf{e}_1$'den $\mathbf{e}_2$'ye dönüş saat yönünün tersindedir. (b) Bir sol el sistemi: $x$ ve $y$ adları değiştirilmiştir ve dönüş saat yönündedir.
:::

$O$'dan $\mathbf{e}_1$ boyunca $x$ birim, sonra $\mathbf{e}_2$ boyunca $y$ birim, sonra $\mathbf{e}_3$ boyunca $z$ birim giderek bir $P$ noktasına ulaşıyorsak, $P$'nin koordinatları $(x, y, z)$'dir. Bu durumda yer vektörü şudur:
$$ \mathbf{p} = \overrightarrow{OP} = x\mathbf{e}_1 + y\mathbf{e}_2 + z\mathbf{e}_3 = \begin{bmatrix} x \\ y \\ z \end{bmatrix}. $$ {#eq:space-components}
Bu üç sayı $\mathbf{p}$'nin [[component|bileşenleridir]]. Metinde, düzlemde olduğu gibi $(x, y, z)$ yazarız.

::: example ex:space-point-box
$P = (3, 4, 2)$ noktasına ulaşmak için $x$ ekseni boyunca 3 birim, sonra $y$ eksenine paralel 4 birim, sonra 2 birim yukarı gidin (@fig:space-box). Üç hareket $3\mathbf{e}_1$, $4\mathbf{e}_2$ ve $2\mathbf{e}_3$'tür ve toplamları $\mathbf{p}$'dir. Karşılıklı köşeleri $O$ ve $P$ olan ve ayrıtları eksenler boyunca uzanan dikdörtgenler prizmasının (kısaca [kutu]{.idx sub="bir noktadan geçen"}) ayrıtları 3, 4 ve 2'dir. Bu kutunun çizimi $P$'nin nerede olduğunu gösterir. Düz bir sayfadaki tek bir nokta bunu gösteremez.
:::

::: figure fig:space-box {fig=s23-space-box width=0.95}
$P = (3, 4, 2)$ noktası, üç adımda ulaşılmış hâlde. (a) $x$ ekseni boyunca 3 birim. (b) Sonra $y$ eksenine paralel 4 birim. (c) Sonra 2 birim yukarı. Karşılıklı köşeleri $O$ ve $P$ olan kutu üç sayıyı da gösterir.
:::

$z = 0$ olan noktalar @fig:space-box içindeki zemini, yani $xy$ düzlemini oluşturur. Aynı biçimde $x = 0$ olan noktalar $yz$ düzlemini, $y = 0$ olan noktalar $xz$ düzlemini oluşturur. Koordinatlarından biri negatif olan bir nokta bu düzlemlerden birinin öbür yanında bulunur.

Toplamlar ve katlar, düzlemde olduğu gibi bileşen bileşen işler: $(1, 2, 3) + (4, 0, -1) = (5, 2, 2)$ ve $3(1, 2, 3) = (3, 6, 9)$. Bölüm 2'deki ispatlar üçüncü bir satır eklenerek aynen geçerli olur. $A$'dan $B$'ye giden vektör yine $\overrightarrow{AB} = \mathbf{b} - \mathbf{a}$'dır.

## Uzayda uzunluk

::: theorem thm:space-length (Uzayda uzunluk)
$\mathbf{v} = (x, y, z)$ vektörünün uzunluğu şudur:
$$ \lVert \mathbf{v} \rVert = \sqrt{x^2 + y^2 + z^2}. $$ {#eq:space-length}
Bu nedenle $A = (a_1, a_2, a_3)$ ve $B = (b_1, b_2, b_3)$ noktaları arasındaki uzaklık $\sqrt{(b_1 - a_1)^2 + (b_2 - a_2)^2 + (b_3 - a_3)^2}$'dir.
:::

::: proof
Plan: Pisagor bağıntısını iki kez kullanırız. Bir kez zeminde, bir kez de zemine dik olan bir düzlemde (@fig:space-diagonal).

$P = (x, y, z)$ olsun, yani $\overrightarrow{OP} = \mathbf{v}$. $Q = (x, y, 0)$ da $P$'nin altındaki ya da üstündeki zemin noktası olsun. $xy$ düzleminde, Bölüm 2'deki uzunluk formülü $OQ^2 = x^2 + y^2$ verir. $QP$ doğru parçası $z$ eksenine paraleldir ve uzunluğu $|z|$'dir. Zemine diktir, bu yüzden $OQ$'ya da diktir. Böylece $OQP$ üçgeninin $Q$'da bir dik açısı vardır. Pisagor bağıntısına göre $OP^2 = OQ^2 + QP^2 = x^2 + y^2 + z^2$. Uzaklık için bunu $\overrightarrow{AB} = \mathbf{b} - \mathbf{a}$ vektörüne uygulayın.
:::

::: lean thm:space-length
:::

Yukarıdaki kutu, teoremi bu kitabın kütüphanesinde Lean ispat yardımcısının ifade ettiği biçimde gösterir. Okumaya devam etmek için ona ihtiyacınız yok.

::: figure fig:space-diagonal {fig=s23-space-diagonal width=0.85}
$P = (3, 4, 2)$ için iki kez Pisagor. (a) Zeminde $OQ = \sqrt{3^2 + 4^2} = 5$. (b) $OQP$ üçgeni zemine diktir ve $Q$'da bir dik açısı vardır, bu yüzden $OP = \sqrt{5^2 + 2^2} = \sqrt{29}$.
:::

::: example ex:space-string
Orijini @fig:space-opening içindeki odanın bir köşesine koyun. $x$ ekseni derinlik boyunca 3 m, $y$ ekseni genişlik boyunca 6 m, $z$ ekseni yukarı doğru 2 m olsun. Tel $P = (3, 0, 0)$ noktasından $Q = (0, 6, 2)$ noktasına gidiyor. O zaman $\overrightarrow{PQ} = (-3, 6, 2)$'dir ve @thm:space-length gereğince telin uzunluğu $\sqrt{9 + 36 + 4} = \sqrt{49} = 7$ m'dir.
:::

::: pitfall pit:space-left-handed (İki ekseni değiştirmeyin)
$x$ eksenini ve $y$ eksenini birbirinin yerine çizerseniz, @fig:space-axes (b) içindeki gibi bir sol el sistemi elde edersiniz. Uzunluklar ve iç çarpımlar iki sistemde de aynı çıkar. Ama A1 Doğrusal Cebir'deki [[cross-product>]] yalnızca sağ el sisteminde sağ el kuralına uyar. Hesaplamadan önce çiziminizi sağ elinizle kontrol edin.
:::

::: check chk:three-axes
1. Karşılıklı köşeleri $O$ ve $(2, 5, 1)$ olan kutuyu anlatın. Kutunun hangi köşesi $y$ ekseni üzerindedir?
2. $(2, -3, 6)$ vektörünün uzunluğunu ve $(1, 0, 2)$ ile $(3, 4, 6)$ noktaları arasındaki uzaklığı bulun.
3. $x$ ekseni yukarı, $y$ ekseni okuyucuya doğru, $z$ ekseni sağa doğru olan sistem bir sağ el sistemi midir?
:::
