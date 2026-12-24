---
title: Yüzeyler
source: content/G9-differential-topology/07-handle-decompositions/07-hndl-surfaces.md
source_hash: "e6323ac1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G5 kapalı yüzeyleri çokgen kelimeleriyle sınıflandırır (@thm:cw-classification). Bu kısım aynı listeyi bir disk üzerinde kayan şeritlerle bulur. İspat daha kısadır ve yalnızca bir homeomorfizma değil, bir difeomorfizma verir.

## Bir disk üzerinde şeritler

$\Sigma$ bağlantılı bir kapalı yüzey olsun. @prop:hndl-one-zero-handle gereğince bu yüzeyin bir $D$ diski, birkaç şerit ve bir kapaktan oluşan bir ayrışımı vardır. Disk ile şeritlerin $A$ birleşiminin bir sınır çemberi vardır, çünkü onu kapak kapatır.

Bir şeridin $\partial D$ çemberi üzerinde iki *ayağı* vardır. Çemberin çevresinde bir kez dolaşın ve her ayak için bir harf yazın. Sonuç, her harfin iki kez geçtiği devirli bir kelimedir, örneğin $a\,a$ ya da $a\,b\,a\,b$. Her harf için şeridin *düz* mü, yani diskin bu şeritle birlikte yönlendirilebilir mi olduğunu, yoksa *burulmuş* mu olduğunu da not ederiz. @prop:hndl-isotopy gereğince kelime ve tipler $A$'yı bir difeomorfizma farkıyla belirler. Bir ayağın yeri, başka bir ayakla karşılaşmadığı sürece, bir izotopiyle çember boyunca kaydırılabilir ve her ayakta yalnızca yön önemlidir.

İki $a$ ve $b$ şeridinin ayakları çember boyunca $a\,b\,a\,b$ biçiminde dönüşümlü olarak sıralanıyorsa bu şeritlere *iç içe geçmiş* denir. İki ayağı komşu olan bir harf, $a\,a$, yüzeyin geri kalanının yanında durur. Böylece iki $w_1$ ve $w_2$ kelimesi için $w_1w_2$ kelimesinin yüzeyi, $w_1$ ve $w_2$ kelimelerinin yüzeylerinin sınır bağlantılı toplamıdır.

*Kaydırma.* $a$'nın bir ayağı $b$'nin bir ayağının hemen yanında dursun. Bu ayak $b$'nin kenarı boyunca $b$'nin öbür ayağına kayabilir. @fig:hndl-surface-edges vardığı yeri verir.

::: figure fig:hndl-surface-edges {fig=g9-hndl-surface-edges width=0.9}
Bir disk üzerindeki bir $b$ şeridinin kenarları. Diskin sınırı bir doğru olarak çizilmiştir ve disk onun altındadır. (a) $b$ düz ise her kenar bir ayağın sol yanını öbür ayağın sağ yanına bağlar. (b) $b$ burulmuş ise bir kenar iki sol yanı, öbür kenar iki sağ yanı birbirine bağlar.
:::

- $b$ düz ise $b$'nin bir ayağının solundaki bir ayak, $b$'nin öbür ayağının sağına varır; sağdaki bir ayak da sola varır. $a$'nın tipi aynı kalır.
- $b$ burulmuş ise $b$'nin bir ayağının solundaki bir ayak öbür ayağın soluna varır ve aynısı sağ yan için de geçerlidir. $a$'nın tipi değişir, çünkü $a$ artık $b$'nin yarım dönüşünden de geçer.

::: lemma lem:hndl-three-bands (Burulmuş bir şerit iki düz şeridi değiştirir) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Burulmuş bir $c$ şeridi ve iç içe geçmiş iki düz $a$, $b$ şeridi olan, kelimesi $c\,c\,a\,b\,a\,b$ olan bir disk, altı kaydırmayla, üç burulmuş şeridi olan ve kelimesi $c\,c\,b\,b\,a\,a$ olan bir diske dönüşür.
:::

::: proof
Tabloda hareket eden ayak bir şapkayla işaretlenmiştir ve burulmuş şeritler listelenmiştir.

| Adım | Kaydırma | Kaydırmadan sonraki kelime | Burulmuş |
| --- | --- | --- | --- |
| başlangıç | | $c\,c\,a\,b\,a\,b$ | $c$ |
| 1 | $a$, $c$ üzerinden | $c\,\hat{a}\,c\,b\,a\,b$ | $a, c$ |
| 2 | $b$, $a$ üzerinden | $c\,\hat{b}\,a\,c\,a\,b$ | $a, b, c$ |
| 3 | $c$, $a$ üzerinden | $c\,b\,\hat{c}\,a\,a\,b$ | $a, b$ |
| 4 | $b$, $a$ üzerinden | $c\,b\,c\,a\,\hat{b}\,a$ | $a$ |
| 5 | $b$, $a$ üzerinden | $c\,b\,c\,\hat{b}\,a\,a$ | $a, b$ |
| 6 | $c$, $b$ üzerinden | $c\,\hat{c}\,b\,b\,a\,a$ | $a, b, c$ |

Adım 1'de $a$'nın ayağı $c$'nin ikinci ayağının sağındadır ve $c$ burulmuştur, bu yüzden ayak birinci ayağın sağına varır. Adım 2'de $b$'nin birinci ayağı $a$'nın ikinci ayağının solundadır. Adım 3'te $c$'nin ikinci ayağı $a$'nın aynı ayağının solundadır. Adım 4'te $b$'nin ikinci ayağı onun sağındadır, adım 5'te ise solundadır. Adım 6'da $c$'nin ikinci ayağı $b$'nin ikinci ayağının solundadır. Bu altı kaydırmanın her biri burulmuş bir şerit üzerinden yapılır, bu yüzden her biri hareket eden şeridin tipini değiştirir.
:::

Burulmuş bir şeridi olan bir disk bir Möbius şeridi içerir, bu yüzden yönlendirilebilir değildir. Yönlendirilebilir bir şerit kümesinde yalnızca düz şeritler bulunabilir.

## Sınıflandırma

$T_1$, düz şeritlerle $a\,b\,a\,b$ kelimesinin yüzeyi olsun; $M_1$ de Möbius şeridi, yani burulmuş bir şeritle $c\,c$ kelimesinin yüzeyi olsun. Her ikisinin de bir sınır çemberi vardır. Bir kapak, $T_1$'den simidi, $M_1$'den de $\mathbb{R}P^2$'yi yapar. Çünkü @ex:hndl-spheres gereğince simit, iki şeridi ve bir kapağı olan bir disktir. Simit yönlendirilebilir olduğu için şeritler düzdür; iç içe geçmişlerdir, çünkü aksi hâlde $A$'nın üç sınır çemberi olurdu.

::: theorem thm:hndl-surfaces (Difeomorfizma farkıyla kapalı yüzeyler) {lean="none: Mathlib has no classification of surfaces"}
Her bağlantılı kapalı yüzey, şu yüzeylerden tek birine difeomorftur:
$$ S^2 , \qquad \#^g \, T^2 \ (g \geq 1) , \qquad \#^h \, \mathbb{R}P^2 \ (h \geq 1) . $$ {#eq:hndl-surface-list}
İlk iki tip yönlendirilebilirdir ve sırasıyla $\chi = 2$ ve $\chi = 2 - 2g$ olur. Son tip yönlendirilebilir değildir ve $\chi = 2 - h$ olur.
:::

::: proof
*Adım 1, bloklar.* $A$, $k \geq 1$ şeridi ve bir sınır çemberi olan bir disk olsun. Kaydırmaların, $c$'nin burulmuş olduğu $c\,c$ bloklarından ve $a$, $b$'nin düz olduğu $a\,b\,a\,b$ bloklarından oluşan bir kelime verdiğini gösterelim.

Burulmuş bir $c$ şeridinin var olduğunu varsayalım. Disk, $c$ ile birlikte bir Möbius şerididir ve sınırı bir çemberdir. Diğer bütün şeritlerin ayakları bu çemberin üzerindedir. Çemberin bir izotopisiyle bütün bu ayakları, çemberin $\partial D$ içinde kalan küçük bir yayına taşırız. Yolda $c$ üzerinden kayarlar. Şimdi kelime $c\,c\,w$ olur.

Bütün şeritlerin düz olduğunu varsayalım. Bunlardan birini, $a$'yı alın. Disk, $a$ ile birlikte bir dairesel halkadır. Diğer her şeridin iki ayağı da iki sınır çemberinden birinin üzerinde olsaydı, $\partial A$'nın bu iki çemberin her biri için en az bir bileşeni olurdu. Demek ki her çemberde bir ayağı olan bir $b$ şeridi vardır. O zaman $a$ ve $b$ iç içe geçmiştir. Diskin $a$ ve $b$ ile birlikte sınırını izleriz. Birinci ayağın sol yanından başlayın. Onun kenarı üçüncü ayağın sağ yanına, sonra $\partial D$ dördüncü ayağın sol yanına götürür. Böyle her adımda bir ayağın sol yanından, şeridinin öbür ayağının sağ yanına, sonra da $\partial D$ boyunca bir sonraki ayağın sol yanına gideriz. Dört adımdan sonra dört kenarın hepsi kullanılmıştır, bu yüzden bu bir çemberdir. Diğer bütün şeritlerin bu çember üzerindeki ayaklarını $\partial D$ içindeki küçük bir yaya taşıyın. Kelime $a\,b\,a\,b\,w$ olur.

Her iki durumda da $A$, bir blok ile $w$'nin $A'$ yüzeyinin sınır bağlantılı toplamıdır. Sınır çemberlerinin sayısı $r$ ve $s$ olan yüzeylerin sınır bağlantılı toplamının $r + s - 1$ sınır çemberi vardır. Demek ki $\partial A'$ bir çemberdir ve $A'$'nın şeritleri daha azdır. $A'$ ile devam ederiz. $w$'nin ayaklarının kaydırmaları hazır olan bloklara dokunmaz.

*Adım 2, tek tip.* Blokların sırası önemli değildir. Sınır çemberinin bir izotopisi, bir bloğun bütün ayaklarını içeren bir yayı diğer bloklar boyunca taşır ve sonunda bloğun kelimesi aynıdır, belki tersten okunur. Bir $c\,c$ bloğu varsa, her $a\,b\,a\,b$ bloğunun yerine burulmuş şeritlerden iki blok koymak için onu @lem:hndl-three-bands ile kullanırız. Böylece $A$, $\natural^g T_1$'e ya da $\natural^h M_1$'e difeomorftur ya da bir disktir.

*Adım 3, kapak.* Kapak, bir çemberin bir difeomorfizmasıyla yapıştırılır. @exr:tubn-two-discs gereğince bu difeomorfizma özdeşliğe ya da bir yansımaya izotoptur ve bir yansıma kapağa genişler. Bu yüzden @prop:hndl-isotopy gereğince $\Sigma$, $A$ tarafından belirlenir. $A = D$ diski $S^2$'yi verir.

Bağlantılı toplamla karşılaştıralım. $w_1 w_2$'nin bir kapakla birlikte yüzeyinde $A_1$ ve $A_2$, $D$'nin $w_1$'in ve $w_2$'nin şeritleriyle birlikte iki yarısı, biraz küçültülmüş olarak, olsun. Geri kalan, $D$'nin bunların arasındaki bir şeridi ile bu şeride iki serbest kenarı boyunca değen kapaktır. Demek ki geri kalan, bir sınır çemberi $A_1$ üzerinde, bir sınır çemberi $A_2$ üzerinde olan bir dairesel halkadır. Bu bir yakadır ve $\Sigma$, sınır çemberleri boyunca yapıştırılmış $A_1$ ve $A_2$'dir. Bir kapakla birlikte $A_i$ yüzeyleri, kapak çıkarılınca, aynısını verir. Yapıştırma dönüşümü önemli değildir: $a\,b\,a\,b$ ya da $c\,c$ kelimesinin bir yansıması, $T_1$'in ya da $M_1$'in sınır çemberini ters çeviren bir difeomorfizmasıdır. Demek ki bir kapakla birlikte $\natural^g T_1$, $\#^g T^2$'dir ve bir kapakla birlikte $\natural^h M_1$, $\#^h \mathbb{R}P^2$'dir.

*Adım 4, tekrar yok.* @eq:hndl-euler gereğince $k$ şeridi olan bir yüzey için $\chi = 1 - k + 1$ olur; burada $k = 2g$ ya da $k = h$'dir. Yüzey, ancak ve ancak bütün şeritler düz ise yönlendirilebilirdir. $\chi$ sayıları ve yönlendirilebilirlik difeomorfizmalar altında değişmez ve birlikte @eq:hndl-surface-list listesindeki yeri belirler.
:::

Euler karakteristiği ve yönlendirilebilirlik homeomorfizmaların da değişmezleridir (@cor:cw-distinct-surfaces). Bu yüzden homeomorf olan iki kapalı pürüzsüz yüzey difeomorftur. Boyut $4$'te ve boyut $7$'de bu yanlıştır ve Bölüm 10'da boyut $7$'de bir örnek vardır.

::: example ex:hndl-surface-word (Yüzeyi bulun)
Dört düz şeridin kelimesi $a\,b\,c\,d\,a\,b\,c\,d$ olsun. Sınır çemberlerini sayarız. Ayakları $0$'dan $7$'ye kadar numaralayın. $i$ numaralı ayağın sağ yanından disk boyunca $i + 1$ numaralı ayağın sol yanına gideriz. Onun şeridi düzdür, bu yüzden kenarı $i + 1 + 4$ numaralı ayağın sağ yanına götürür. Demek ki ayak numarası her adımda modulo $8$ olarak $5$ artar. $5$ ile $8$ aralarında asal olduğu için bir çember sekiz kenarın hepsini kullanır. Bir kapak yüzeyi kapatır ve $\chi = 1 - 4 + 1 = -2$ olur. Bütün şeritler düzdür, bu yüzden yüzey $T^2 \# T^2$'dir.

Üç düz şerit için $a\,b\,c\,a\,b\,c$ kelimesinde adım modulo $6$ olarak $4$'tür. Her birinde üç kenar olan iki çember vardır. İki kapak $\chi = 1 - 3 + 2 = 0$ verir ve yüzey bir simittir.
:::

::: check chk:hndl-surfaces
1. Bir diskin iç içe geçmiş, her ikisi de burulmuş iki şeridi ve mümkünse bir kapağı var. Kaç sınır çemberi vardır ve yüzey nedir?
2. $T^2 \# T^2 \# \mathbb{R}P^2$ listedeki hangi yüzeydir?
3. Adım 1, $\partial A$'nın bağlantılı olduğunu nerede kullanır?
4. @lem:hndl-three-bands içindeki kaydırmalar sınır çemberlerinin sayısını değiştirir mi?
:::
