---
title: "Dik üçgenin kenarları, bir açıdan bakıldığında"
source: content/S19-trigonometry/01-right-triangles/01-rtt-sides.md
source_hash: "21c5e29c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düz bir zemin üzerinde 1.5 m boyunda bir çubuk dik duruyor ve gölgesi 2 m uzunluğunda. Aynı anda, yakınındaki bir ağacın gölgesi 12 m uzunluğunda. Ağaç kaç metre boyunda? Güneş ışınları paraleldir, bu yüzden çubuk ve ağaç güneşi aynı açıyla görür. Bu kısımda, eşit bir dar açıya sahip iki dik üçgenin kenar oranlarının aynı olduğunu ispatlayacağız ve bunu böyle soruları cevaplamak için kullanacağız.

## Karşı kenar ve komşu kenar

Bir dik üçgende en uzun kenar dik açının karşısında bulunur. Bu kenar [[hypotenuse|hipotenüs]]tür. Diğer iki kenar dik kenarlardır. İki dar açıdan birine baktığımızda, iki dik kenar farklı roller oynar.

::: definition def:rtt-sides (Karşı kenar ve komşu kenar)
$ABC$, $C$ köşesinde dik açısı olan bir üçgen olsun. $A$ dar açısı için, $A$'ya değmeyen $BC$ dik kenarı $A$'nın **karşı kenar**ıdır. $A$ açısının bir kenarı olan $AC$ dik kenarı ise $A$'nın **komşu kenar**ıdır.
:::

Alışılmış harfleri kullanırız: $a = BC$, $b = CA$ ve $c = AB$. Böylece her kenar, karşısındaki köşenin küçük harfini taşır. O zaman $A$ açısı için karşı kenar $a$, komşu kenar $b$ ve hipotenüs $c$'dir. $B$ açısı için iki dik kenarın rolleri değişir: karşı kenar $b$, komşu kenar $a$'dır. @fig:rtt-sides her iki görünümü gösteriyor.

::: figure fig:rtt-sides {fig=s19-rtt-sides width=1}
(a) $A$ açısından bakıldığında $a$ dik kenarı karşı, $b$ dik kenarı komşudur. (b) $B$ açısından bakıldığında $b$ dik kenarı karşı, $a$ dik kenarı komşudur. $c$ hipotenüsü her iki görünümde de aynıdır.
:::

::: pitfall pit:rtt-which-angle (Kenarları açıdan yola çıkarak adlandırın)
“Karşı” ve “komşu” sözcüklerinin, hangi açıya baktığınızı söylemediğiniz sürece bir anlamı yoktur. $A$'nın karşı kenarı, $B$'nin komşu kenarıdır. Bir oran yazmadan önce şekilde açıyı işaretleyin, sonra onun karşı kenarını ve komşu kenarını işaretleyin. Yalnızca hipotenüs, iki açı için de adını korur.
:::

## Oranlar yalnızca açıya bağlıdır

$35^\circ$'lik bir dar açıya sahip iki dik üçgen çizin: biri küçük, biri büyük olsun. Kenarları aynı değildir ama şekilleri aynıdır. Sıradaki teorem, kenar oranlarının eşit olduğunu söyler.

::: theorem thm:rtt-ratios (Oranlar yalnızca açıya bağlıdır)
$ABC$ ve $A'B'C'$, $C$ ve $C'$ köşelerinde dik açıları olan üçgenler olsun ve $\angle A = \angle A'$ olsun. O zaman şu eşitlikler vardır:
$$ \frac{BC}{AB} = \frac{B'C'}{A'B'}, \qquad \frac{AC}{AB} = \frac{A'C'}{A'B'}, \qquad \frac{BC}{AC} = \frac{B'C'}{A'C'} . $$
:::

::: proof
Üçgenlerde $\angle A = \angle A'$ ve $\angle C = \angle C' = 90^\circ$ vardır. AA benzerlik kuralına (@thm:smr-aa) göre $\triangle ABC \sim \triangle A'B'C'$ olur ve $A \to A'$, $B \to B'$, $C \to C'$ karşılık gelir. @def:smr-similar uyarınca şu eşitlikleri sağlayan bir $k > 0$ sayısı vardır:
$$ A'B' = k \cdot AB, \qquad B'C' = k \cdot BC, \qquad C'A' = k \cdot CA . $$
Böylece $\frac{B'C'}{A'B'} = \frac{k \cdot BC}{k \cdot AB} = \frac{BC}{AB}$ olur. $k$ çarpanı diğer iki oranda da aynı biçimde sadeleşir.
:::

Sözle söylersek: $A$ açısına sahip bütün dik üçgenlerde karşı kenarın hipotenüse oranı aynıdır. Aynısı komşu kenarın hipotenüse oranı ve karşı kenarın komşu kenara oranı için de geçerlidir. Bu oranlar üçgene değil, açıya aittir.

::: example ex:rtt-measure ($35^\circ$'nin oranlarını ölçmek)
Bir $A$ noktasından bir ışın çizin, sonra $A$'dan ona $35^\circ$'lik açı yapan ikinci bir ışın çizin. Birinci ışın üzerinde $A$'dan 2 cm, 4 cm ve 6 cm uzaklıklarda, @fig:rtt-similar içindeki gibi ikinci ışına kadar dikmeler çizin. Dikkatli bir çizim 1.4 cm, 2.8 cm ve 4.2 cm yüksekliklerini verir. Üç dik üçgenin her birinde şu eşitlik vardır:
$$ \frac{\text{karşı}}{\text{komşu}} = \frac{1.4}{2} = \frac{2.8}{4} = \frac{4.2}{6} = 0.70 . $$
@thm:rtt-ratios uyarınca bu eşitlik çizimin şanslı bir tesadüfü değildir. $35^\circ$'lik açıya sahip her dik üçgenin bu oranı yaklaşık 0.70'tir.
:::

::: figure fig:rtt-similar {fig=s19-rtt-similar width=0.9}
$A$ köşesinde $35^\circ$'lik açısı olan üç dik üçgen. Komşu kenarlar 2, 4 ve 6, karşı kenarlar yaklaşık 1.4, 2.8 ve 4.2'dir. Her karşı kenar, komşu kenarının yaklaşık 0.70 katıdır.
:::

Bir çizim oranı bir ya da iki basamakla verir. Bir sonraki kısımda hesap makinesi bunu birçok basamakla verecek, ama fikir aynıdır.

## Gölgelerden yükseklikler

Güneş ışınları paraleldir. Bu yüzden bir anda güneş, yakınımızda her yerde zeminle aynı açıyı yapar: bu açılar paralel ışınlardaki yöndeş açılardır. Dik duran bir çubuk ve gölgesi bu açıyla bir dik üçgen oluşturur, bir ağaç ve gölgesi de öyle.

::: example ex:rtt-shadow (Bir ağacın yüksekliği)
Kısmın başındaki soruyu cevaplıyoruz. @fig:rtt-shadow içinde çubuk ve gölgesi, gölgenin ucunda güneşin $\alpha$ açısıyla bir dik üçgen oluşturur. Ağaç ve gölgesi de aynı $\alpha$ açısıyla başka bir dik üçgen oluşturur. $\alpha$ açısı için yükseklik karşı kenar, gölge komşu kenardır. @thm:rtt-ratios uyarınca şunu buluruz:
$$ \frac{h}{12} = \frac{1.5}{2} = 0.75, \qquad \text{yani} \qquad h = 0.75 \cdot 12 = 9 . $$
Ağaç 9 m boyundadır. $\alpha$ açısını bilmemiz gerekmedi. Yalnızca iki üçgende de aynı olduğunu bilmemiz yetti.
:::

::: figure fig:rtt-shadow {fig=s19-rtt-shadow width=1}
1.5 m boyundaki bir çubuğun gölgesi 2 m uzunluğunda. Aynı anda bir ağacın gölgesi 12 m uzunluğunda. Güneşin paralel ışınları iki dik üçgende de zeminle aynı $\alpha$ açısını yapar.
:::

Miletoslu Tales'in bir piramidin yüksekliğini 2500 yıldan fazla önce bu yolla ölçtüğü söylenir. Bölümün sonundaki notlar bu hikâyeyi anlatır.

::: check chk:rtt-sides
1. $PQR$ üçgeninin $Q$ köşesinde dik açısı var. Hipotenüsünü, $P$ açısının karşı kenarını ve $R$ açısının komşu kenarını adlandırın.
2. 2 m boyundaki bir direğin gölgesi 3 m uzunluğunda. Aynı anda bir binanın gölgesi 27 m uzunluğunda. Bina kaç metre boyundadır?
3. İki dik üçgenin eşit bir $A$ dar açısı var. Birincisinde $A$'nın karşı kenarı 3, hipotenüs 4'tür. İkincisinde hipotenüs 10'dur. İkinci üçgende $A$'nın karşı kenarını bulun.
:::
