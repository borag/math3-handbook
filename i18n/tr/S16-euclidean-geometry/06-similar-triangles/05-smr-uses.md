---
title: Benzer üçgenlerle ölçmek
source: content/S16-euclidean-geometry/06-similar-triangles/05-smr-uses.md
source_hash: "e4fbc7fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Benzer üçgenler, şerit metreyle ulaşamayacağımız uzunlukları ölçer: bir ağacın yüksekliği, bir nehrin genişliği, bir gemiye olan uzaklık. Her durumda ölçebileceğimiz küçük bir üçgen ile aynı açılara sahip büyük bir üçgen buluruz.

## Gölgelerden yükseklikler

Tales'e ve @fig:smr-opening içindeki resme dönün. Gerçek dünya hakkında üç şeyi varsayarız: güneş ışınları paraleldir, zemin düzdür, piramidin yüksekliği ve çubuk zemine diktir. O zaman iki üçgenin her birinin zeminde bir dik açısı vardır. Piramidin tepesinden geçen ışın ile çubuğun ucundan geçen ışın paraleldir ve zemin ikisini de keser, bu yüzden zeminle eşit yöndeş açılar yaparlar (@thm:pll-parallel-alternate). @thm:smr-aa gereği iki üçgen benzerdir ve karşılıklı kenarlar şunu verir:
$$ \frac{H}{L} = \frac{h}{\ell} , \qquad H = \frac{h}{\ell} \cdot L . $$

::: example ex:smr-tree
1 m uzunluğundaki bir çubuğun gölgesi 1.25 m'dir. Aynı anda bir ağacın gölgesi 14 m'dir. Ağacın yüksekliği $H = \tfrac{1}{1.25} \cdot 14 = 11.2$ m olur.
:::

::: example ex:smr-pyramid
Büyük Piramit'in tabanı kare biçimindedir ve kenarları yaklaşık 230 m'dir. 1 m'lik bir çubuğun gölgesinin 1.5 m olduğunu varsayın. Aynı anda piramidin gölgesi, tabanın bir kenarının ortasından güneşin ters yönüne doğru 104 m uzanıyor. Formüldeki $L$ gölgesi yüksekliğin ayağından, yani tabanın merkezinden başlar, bu yüzden $L = 115 + 104 = 219$ m olur. O zaman $H = \tfrac{1}{1.5} \cdot 219 = 146$ m bulunur. Bu, tarihçilerin piramidin yeni olduğu zamandaki yüksekliği için verdiği değere yakındır.
:::

Piramit, eşlemenin neden önemli olduğunu gösterir: görebildiğimiz gölge tabanın kenarından başlar, ama üçgenin kenarı yüksekliğin ayağından başlar.

## Bir nehrin genişliği

Bir nehrin kıyısında duruyorsunuz ve kıyınızdaki bir $A$ kazığından tam karşıdaki bir $T$ ağacına kadar nehrin genişliğini bilmek istiyorsunuz. @fig:smr-river, yalnızca bir şerit metre ve dik açı çizmenin bir yolunu gerektiren bir yöntemi gösteriyor.

::: figure fig:smr-river {fig=s16-smr-river width=0.68}
$A$ kazığı $T$ ağacının tam karşısındadır. Kıyı boyunca $A$'dan $B$'ye, oradan da $C$'ye yürürsünüz. Sonra nehirden uzağa doğru dik açıyla, $D$, $B$ ve $T$ bir doğru üzerinde olana kadar yürürsünüz. $TAB$ ve $DCB$ üçgenleri benzerdir.
:::

1. $A$'dan kıyı boyunca $AT$'ye dik olacak biçimde yürüyün, $B$'ye bir kazık dikin ve $C$'ye kadar yürümeye devam edin.
2. $C$'de nehirden uzağa doğru dik açıyla dönün ve $B$ kazığı ağacı gizleyene kadar yürüyün. Bu noktaya $D$ deyin.
3. $AB$, $BC$ ve $CD$ uzunluklarını ölçün.

$TAB$ ve $DCB$ üçgenlerinin $A$ ve $C$'de dik açıları vardır, $B$'deki açılar da ters açılardır, bu yüzden eşittir (@thm:prf-vertical-angles). @thm:smr-aa gereği $\triangle TAB \sim \triangle DCB$ olur ve
$$ \frac{AT}{CD} = \frac{AB}{CB} , \qquad AT = \frac{AB}{CB} \cdot CD . $$

::: example ex:smr-river-numbers
$AB = 24$ m, $BC = 12$ m ve $CD = 11$ m için genişlik $AT = \tfrac{24}{12} \cdot 11 = 22$ m olur. $B$'den sonra, $A$'dan $B$'ye yürüdüğünüz kadar yürürseniz, yani $BC = AB$ olursa, üçgenler eştir ve $AT = CD$ olur: nehri karada ölçmüş olursunuz.
:::

## Açıortay teoremi

Bir üçgenin bir açısının açıortayı karşı kenarı keser. Oluşan parçaların oranı, açının iki kenarının oranına eşittir.

::: theorem thm:smr-angle-bisector (Açıortay teoremi)
$ABC$ üçgeninde $A$ açısının açıortayı $BC$'yi $D$'de kessin. O zaman
$$ \frac{BD}{DC} = \frac{AB}{AC} . $$
:::

::: proof
$C$'den geçen ve $AD$'ye paralel olan doğruyu çizin (@fig:smr-bisector). Bu doğru $BA$ doğrusunu keser: kesmeseydi, $AB$ ve $AD$ ona paralel ve $A$'dan geçen iki doğru olurdu, bu da paralellik aksiyomuna (@def:pll-axiom-parallel) aykırıdır. Kesişme noktasına $E$ deyin. $A$ noktası $B$ ile $E$ arasındadır. Gerçekten, $CE$ doğrusu $AD$ doğrusunu kesmez, bu yüzden $E$ dâhil bütün noktaları $AD$'nin $C$'nin bulunduğu tarafındadır. $B$ noktası öbür taraftadır, çünkü $BC$ doğru parçası $AD$ doğrusunu $D$'de keser. Böylece $BE$ doğru parçası $AD$ doğrusunu keser (@def:prf-axiom-plane) ve $BE$ ile $AD$ doğrularının tek ortak noktası $A$'dır.

$\angle AEC$ ve $\angle BAD$ açıları, $BE$ doğrusunun kestiği $EC$ ve $AD$ paralelleri üzerinde yöndeş açılardır, bu yüzden eşittir. $\angle ACE$ ve $\angle DAC$ açıları, aynı paralellerin $AC$ ile kesilmesiyle oluşan iç ters açılardır, bu yüzden onlar da eşittir (@thm:pll-parallel-alternate). $\angle BAD = \angle DAC$ olduğundan $\angle AEC = \angle ACE$ elde ederiz. İki açısı eşit olan bir üçgende karşılarındaki kenarlar eşittir (@thm:iso-converse), bu yüzden $AE = AC$ olur.

Şimdi $BEC$ üçgeninde $AD$ doğrusu $EC$ kenarına paraleldir ve $A$ noktası $BE$ üzerinde, $D$ noktası $BC$ üzerindedir. @thm:smr-intercept gereği $BD / DC = BA / AE$ olur ve $AE = AC$ olduğundan $BD / DC = AB / AC$ bulunur.
:::

::: figure fig:smr-bisector {fig=s16-smr-bisector width=0.57}
$AD$, $A$ açısının açıortayıdır ve $CE$, $AD$'ye paraleldir. $E$ noktası $BA$ doğrusu üzerinde, $A$'nın ötesindedir. $ACE$ üçgeni ikizkenardır ve $AE = AC$'dir.
:::

$B$, $A$ ve $E$ noktalarının sırası önemlidir: temel orantı teoremi için $A$ noktasının $BEC$ üçgeninin $BE$ kenarı üzerinde olması gerekir. @exr:smr-bisector-converse teoremin karşıtını, @exr:smr-external-bisector ise üçgenin dışındaki açının açıortayını sorar.

::: example ex:smr-bisector-numbers
$AB = 6$, $AC = 9$ ve $BC = 10$ olan bir üçgende $A$'dan çıkan açıortay $BC$'yi $6 : 9 = 2 : 3$ oranında keser. Yani $BD = \tfrac{2}{5} \cdot 10 = 4$ ve $DC = 6$ olur. Uzun parça $DC$, uzun kenar $AC$'nin yanındadır.
:::

::: check chk:smr-uses
1. 2 m'lik bir direğin gölgesi 3.2 m'dir. Aynı anda bir binanın gölgesi 40 m'dir. Binanın yüksekliği kaç metredir?
2. @fig:smr-river içinde $AB = 30$ m, $BC = 10$ m ve $CD = 8$ m'dir. Nehir ne kadar geniştir?
3. $AB = 5$, $AC = 7$ ve $BC = 9$ olan bir üçgende $A$'dan çıkan açıortay $BC$'yi $D$'de kesiyor. $BD$'yi bulun.
4. Gölge yöntemi gerçek dünya hakkında hangi üç şeyi varsayar?
:::
