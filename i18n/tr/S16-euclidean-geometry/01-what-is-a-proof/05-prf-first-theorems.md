---
title: İlk teoremler
source: content/S16-euclidean-geometry/01-what-is-a-proof/05-prf-first-theorems.md
source_hash: "642c5811"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Artık dört aksiyomumuz var ve ilk teoremlerimizi ispatlayabiliriz. Bir ispat, @sec:prf-ruler kısmındaki ispatlar gibi cümlelerle yazılabilir. Öğrenirken iki sütunlu bir tablo, her gerekçenin kolayca görülmesini sağlar.

::: definition def:prf-two-column (İki sütunlu ispat)
Verilenlerle (Verilen), ispatlanacak ifadeyle (İspatlanacak) ve bir şekille başlayan ve ardından bir tabloyla devam eden ispata **iki sütunlu ispat** denir. Her satırın solunda bir ifade, sağında onun gerekçesi vardır. Gerekçe; verilenler, bir aksiyom, bir tanım, daha önce ispatlanmış bir teorem ya da bir mantık veya cebir kuralıyla birlikte önceki satırlar olabilir. Son satır, ispatlanacak ifadedir.
:::

## Ters açılar

::: figure fig:prf-vertical {fig=s16-prf-vertical width=0.45}
$AB$ ve $CD$ doğruları $O$ noktasında kesişir. 1 ve 3 numaralı açılar ters açılardır ve 2 numaralı açı, bunların her biriyle bir komşu bütünler açı çifti oluşturur.
:::

::: theorem thm:prf-vertical-angles (Ters açılar eşittir)
İki açı ters açılarsa bu açılar eşittir.
:::

::: proof
Verilen: $AB$ ve $CD$ doğruları $O$ noktasında kesişir; $O$, $A$ ile $B$ arasında ve $C$ ile $D$ arasındadır (@fig:prf-vertical). $\angle 1 = \angle AOC$, $\angle 2 = \angle COB$ ve $\angle 3 = \angle BOD$ olsun.

İspatlanacak: $\angle 1 = \angle 3$.

| İfade | Gerekçe |
| --- | --- |
| 1. $OA$ ve $OB$ zıt ışınlardır | Verilen ve @def:prf-segment-ray |
| 2. $\angle 1 + \angle 2 = 180^\circ$ | 1 ve Aksiyom 4 (d): komşu bütünler açılar |
| 3. $OC$ ve $OD$ zıt ışınlardır | Verilen ve @def:prf-segment-ray |
| 4. $\angle 2 + \angle 3 = 180^\circ$ | 3 ve Aksiyom 4 (d): komşu bütünler açılar |
| 5. $\angle 1 + \angle 2 = \angle 2 + \angle 3$ | 2 ve 4: ikisi de $180^\circ$ |
| 6. $\angle 1 = \angle 3$ | 5: iki taraftan $\angle 2$ çıkarılır |

Aynı yolla $\angle 2 = \angle AOD$ de gösterilir. $\angle AOD$, $O$ noktasındaki dördüncü açıdır; bu kez iki toplamda da bulunan açı $\angle 3$'tür.
:::

Aynı ispat cümlelerle şöyle yazılır: 2 numaralı açı, 1 numaralı açıyla ve 3 numaralı açıyla komşu bütünler açı çifti oluşturur, bu yüzden hem $\angle 1$ hem de $\angle 3$, $180^\circ - \angle 2$ değerine eşittir. Cümlelerle yazılan ispat daha kısadır ve gerekçeleri aynıdır. Bölüm 6'dan itibaren kitaptaki ispatların çoğu cümlelerle yazılmıştır.

::: example ex:prf-vertical-numbers (Teoremi kullanmak)
İki doğru kesişiyor ve dört açıdan biri $38^\circ$. Ona ters olan açı, @thm:prf-vertical-angles uyarınca $38^\circ$'dir. Diğer iki açı onunla komşu bütünler açı çifti oluşturur, bu yüzden Aksiyom 4 (d) uyarınca her biri $180^\circ - 38^\circ = 142^\circ$'dir.
:::

## Olmayana ergi yoluyla ispat

Bazı teoremler, bir şeyin olamayacağını söyler. Bunları ispatlamanın iyi bir yolu, o şeyin olduğunu varsaymak ve bir aksiyomla ya da bir teoremle çelişen bir ifadeye ulaşmaktır. O zaman varsayım yanlıştır. Buna olmayana ergi yoluyla ispat denir. Böyle bir ispatla S12, Bölüm 8'de karşılaştınız: orada $\sqrt{2}$ sayısının bir kesir olmadığı ispatlanmıştı.

::: theorem thm:prf-lines-meet-once (İki doğru en çok bir kez kesişir)
İki farklı doğrunun en çok bir ortak noktası vardır.
:::

::: proof
$\ell$ ve $m$ farklı doğrular olsun. Olmayana ergi yoluyla ispatlamak için, bu doğruların iki farklı $P$ ve $Q$ ortak noktası olduğunu varsayalım. O zaman $\ell$, $P$ ve $Q$ noktalarını içeren bir doğrudur ve $m$ de öyledir. Aksiyom 1 (a) uyarınca $P$ ve $Q$ noktalarını içeren yalnızca bir doğru vardır, bu yüzden $\ell = m$ olur. Bu, $\ell$ ve $m$ doğrularının farklı olduğu bilgisiyle çelişir. Demek ki varsayım yanlıştır ve $\ell$ ile $m$ doğrularının en çok bir ortak noktası vardır.
:::

Yani iki farklı doğru ya tek bir noktada kesişir ya da hiç kesişmez. İkinci durumda doğrular paraleldir; Bölüm 3 bu doğruları konu alır.

## Bir doğrunun bir noktasındaki dikme

Bir sonraki teorem, bir doğrunun iki tarafı hakkında bir bilgiye ihtiyaç duyar.

::: lemma lem:prf-ray-one-side (Bir doğrudan çıkan ışın tek tarafta kalır)
$P$, bir $\ell$ doğrusunun bir noktası ve $X$, $\ell$ üzerinde olmayan bir nokta olsun. O zaman $PX$ ışınının $P$ dışındaki bütün noktaları, $\ell$ doğrusunun $X$ noktasını içeren tarafındadır. $PX$ ışınının zıt ışını ise, $P$ hariç, diğer taraftadır.
:::

::: proof
$X$ noktası $PX$ doğrusu üzerinde olduğu hâlde $\ell$ üzerinde olmadığı için $\ell$ ve $PX$ doğruları farklıdır, bu yüzden @thm:prf-lines-meet-once uyarınca yalnızca $P$ noktasında kesişirler. $Y \ne P$, $PX$ ışınının bir noktası olsun. $Y = X$ ise ispatlanacak bir şey yoktur. Değilse $XY$ doğru parçası $PX$ doğrusu üzerindedir ve $P$ noktasını içermez, çünkü $P$ noktası $X$ ile $Y$ arasında değildir (ışının başlangıcıdır). Bu yüzden $XY$ doğru parçası $\ell$ doğrusunu kesmez ve Aksiyom 3 (b) uyarınca $X$ ile $Y$ aynı taraftadır. Zıt ışının $P$ dışındaki bir $Z$ noktası için $P$, $X$ ile $Z$ arasındadır. Bu yüzden $XZ$ doğru parçası $\ell$ doğrusunu $P$ noktasında keser ve Aksiyom 3 (a) uyarınca $Z$ diğer taraftadır.
:::

::: theorem thm:prf-perpendicular-unique (Bir noktada tek dikme)
$P$, bir $\ell$ doğrusunun bir noktası olsun. O zaman $P$ noktasından geçen ve $\ell$ doğrusuna dik olan tek bir doğru vardır.
:::

::: proof
$\ell$ üzerinde $A \ne P$ olan bir nokta seçin (Aksiyom 1 (b)) ve $\ell$ doğrusunun bir tarafını seçin.

Böyle bir doğru vardır. Aksiyom 4 (b) uyarınca, $Q$ seçilen tarafta olacak biçimde $\angle APQ = 90^\circ$ olan bir $PQ$ ışını vardır. Bu yüzden $PQ$ doğrusu $\ell$ doğrusunu $P$ noktasında bir dik açıyla keser ve $\ell$ doğrusuna diktir.

Yalnızca bir tane vardır. Olmayana ergi için, $P$ noktasından geçen ve ikisi de $\ell$ doğrusuna dik olan, farklı iki doğru $m$ ve $n$ olduğunu varsayalım (@fig:prf-perpendicular). @lem:prf-ray-one-side uyarınca bunların her birinin seçilen tarafta $P$ noktasından çıkan bir ışını vardır: $m$ üzerinde bir $PQ$ ışını ve $n$ üzerinde bir $PR$ ışını. Her doğru, $\ell$ ile $P$ noktasında dört açı oluşturur ve @thm:prf-vertical-angles ile Aksiyom 4 (d) uyarınca bunlardan biri $90^\circ$ ise dördü de $90^\circ$'dir. Demek ki $\angle APQ = 90^\circ$ ve $\angle APR = 90^\circ$. Bunlar, $PA$ ile aynı açıyı yapan ve seçilen tarafta bulunan iki ışındır ve Aksiyom 4 (b) böyle yalnızca bir ışın olduğunu söyler. Bu yüzden $PQ$ ve $PR$ ışınları aynıdır ve Aksiyom 1 (a) uyarınca $m = n$ olur. Bu, $m$ ve $n$ doğrularının farklı olduğu varsayımıyla çelişir.
:::

::: figure fig:prf-perpendicular {fig=s16-prf-perpendicular width=0.49}
$m$ ve $n$ doğrularının ikisi de $P$ noktasında $\ell$ doğrusuna dik olsaydı, $\ell$ doğrusunun aynı tarafındaki $PQ$ ve $PR$ ışınlarının ikisi de $PA$ ile $90^\circ$ yapardı. Aksiyom 4 (b) böyle yalnızca bir ışına izin verir.
:::

İspata geri dönüp bakın: şekil, var olamayacak iki doğruyu gösteriyor. Olmayana ergi yoluyla yapılan bir ispattaki şekil çoğu zaman yanlış görünür, öyle görünmesi de gerekir: ispatın yanlış olduğunu gösterdiği varsayımı çizer.

::: pitfall pit:prf-circular (İspatlanacak olanı varsayan bir ispat)
İşte @thm:prf-vertical-angles için bir “ispat”.

| İfade | Gerekçe |
| --- | --- |
| 1. $\angle 1 = \angle 3$ | ters açılar |
| 2. $\angle 1 + \angle 2 = \angle 3 + \angle 2$ | 1'in iki tarafına $\angle 2$ eklenir |
| 3. $\angle 1 + \angle 2 = 180^\circ$ ve $\angle 3 + \angle 2 = 180^\circ$ | komşu bütünler açılar |
| 4. Demek ki $\angle 1 = \angle 3$ | 2 ve 3 |

Her adım öncekilerden çıkar ve son satır doğrudur. Ama 1. satır zaten ispatlanacak ifadenin kendisidir ve gerekçesi olan “ters açılar” teoremin kendisidir. İspat kısır bir döngüye girer: ancak teorem doğruysa doğrudur. Bu hataya döngüsel akıl yürütme denir. Onu bulmak için her gerekçeyi okuyun ve sorun: bu verilen mi, bir aksiyom mu, bir tanım mı, yoksa daha önce ispatlanmış bir teorem mi? Bir gerekçe teoremin kendisiyse ya da onu gerektiren bir teoremse, ispat başarısız olur.
:::

Sık görülen bir başka hatalı gerekçe “şekilden” gerekçesidir. Bir şekil, iki doğrunun kesiştiğini ya da bir noktanın bir açının içinde olduğunu yalnızca çizilen durum için gösterebilir. Bu kitapta böyle bir bilgi için @lem:prf-ray-one-side gibi bir aksiyom ya da teorem gerekir.

::: check chk:prf-first-theorems
1. @fig:prf-vertical içinde $\angle 2 = 3 \angle 1$. $O$ noktasındaki dört açıyı da bulun.
2. @thm:prf-lines-meet-once teoreminin ispatını iki sütunlu olarak yazın.
3. İki doğru $O$ noktasında kesişiyor ve $O$ noktasındaki dört açıdan biri dik açı. Diğer üçü neden dik açıdır?
:::
