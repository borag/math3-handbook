---
title: İki vektörün bileşimleri
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/04-combinations.md
source_hash: "3eda5efe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sokak ızgarası olan bir şehir haritasında her kavşağa iki tür adımla ulaşabilirsiniz: doğuya giden bloklar ve kuzeye giden bloklar. Bazı adımlar geriye, batıya ya da güneye gider ve bunlar negatif sayılır. Paralel olmayan iki vektör, bütün düzlemde aynı rolü oynar. Böyle iki vektörün toplamları ve katlarıyla her noktaya ulaşırsınız ve her noktaya tek bir yolla ulaşırsınız.

## İki doğrultudan her vektör

$a$ ve $b$ gerçek sayıları için $a\mathbf{u} + b\mathbf{v}$ toplamı, $\mathbf{u}$ ve $\mathbf{v}$ vektörlerinin bir [[linear-combination>|doğrusal bileşimi]]dir. @fig:combination-grid içindeki resim $\mathbf{u}$ ve $\mathbf{v}$ vektörlerinin katlarının oluşturduğu eğik ızgarayı ve üzerindeki $\mathbf{w} = 2\mathbf{u} + 1.5\mathbf{v}$ vektörünü gösteriyor.

::: figure fig:combination-grid {fig=s23-combination-grid width=0.65}
Paralel olmayan iki vektör $\mathbf{u}$ ve $\mathbf{v}$ eğik bir ızgara oluşturur. $\mathbf{w} = 2\mathbf{u} + 1.5\,\mathbf{v}$ vektörü, kenarları $2\mathbf{u}$ ve $1.5\,\mathbf{v}$ olan paralelkenarın köşegenidir.
:::

::: theorem thm:two-directions (İki doğrultu yeter)
$\mathbf{u}$ ve $\mathbf{v}$, paralel olmayan sıfırdan farklı vektörler olsun. Her $\mathbf{w}$ vektörü için
$$ \mathbf{w} = a\mathbf{u} + b\mathbf{v}, $$ {#eq:two-directions}
eşitliğini sağlayan $a$ ve $b$ gerçek sayıları vardır ve bu iki sayı tektir.
:::

::: proof
Plan: $a$ ve $b$ sayılarını bulmak için @fig:combination-grid içindeki paralelkenarı köşegeninden başlayarak geriye doğru çizeriz. Teklik için de iki farklı sayı çiftinin $\mathbf{u}$ ve $\mathbf{v}$ vektörlerini paralel yapacağını göstereceğiz.

Üç vektörü de bir $O$ noktasından çizin: $\mathbf{u} = \overrightarrow{OU}$, $\mathbf{v} = \overrightarrow{OV}$ ve $\mathbf{w} = \overrightarrow{OW}$. $\ell$, $OU$ doğrusu; $m$, $OV$ doğrusu olsun. $\mathbf{u}$ ve $\mathbf{v}$ paralel olmadığı için bu doğrular paralel değildir. Bu yüzden $W$ noktasından $m$ doğrusuna paralel çizilen doğru, $\ell$ doğrusunu tek bir $P$ noktasında keser. $P$ noktası $\ell$ üzerinde olduğundan @prop:collinear-points, $\overrightarrow{OP} = a\mathbf{u}$ eşitliğini sağlayan bir $a$ sayısı verir. $P$ noktasından $W$ noktasına giden ok, $m$ doğrusuna paralel bir doğru üzerindedir. Bu yüzden $O$ noktasından çizilen karşılığı $m$ üzerindedir ve @prop:collinear-points, $\overrightarrow{PW} = b\mathbf{v}$ eşitliğini sağlayan bir $b$ sayısı verir ($P = W$ ise $b = 0$). Üçgen kuralına göre $\mathbf{w} = \overrightarrow{OP} + \overrightarrow{PW} = a\mathbf{u} + b\mathbf{v}$ olur.

Şimdi ayrıca $\mathbf{w} = a'\mathbf{u} + b'\mathbf{v}$ olduğunu varsayalım. İki eşitliği birbirinden çıkarın: $(a - a')\mathbf{u} = (b' - b)\mathbf{v}$. $a \ne a'$ ise $\mathbf{u} = \frac{b' - b}{a - a'}\mathbf{v}$ olur ve $\mathbf{u}$, $\mathbf{v}$ vektörüne paralel (ya da sıfır) olurdu. Oysa durum böyle değildir. Demek ki $a = a'$. O zaman $(b' - b)\mathbf{v} = \mathbf{0}$ olur, yani uzunluğu $|b' - b| \, \lVert \mathbf{v} \rVert$ sıfırdır. $\lVert \mathbf{v} \rVert > 0$ olduğundan $b = b'$ buluruz.
:::

::: lean thm:two-directions
:::

$a$ ve $b$ sayıları, $\mathbf{w}$ vektörünün eğik ızgaradaki koordinatlarıdır. Sonraki bölümde iki vektör, bir adım doğu ve bir adım kuzey olacak ve bu sayılar $\mathbf{w}$ vektörünün [[component>|bileşenleri]] olacak.

Tekliğin verdiği bir yöntemi sık kullanırız: $\mathbf{u}$ ve $\mathbf{v}$ paralel olmayan iki vektör ve $a\mathbf{u} + b\mathbf{v} = c\mathbf{u} + d\mathbf{v}$ ise $a = c$ ve $b = d$ olur. İki polinomun katsayılarını karşılaştırdığınız gibi, $\mathbf{u}$ vektörünün önündeki sayıları ve $\mathbf{v}$ vektörünün önündeki sayıları karşılaştırırsınız.

::: example ex:parallelogram-midpoint
$OACB$, $\overrightarrow{OA} = \mathbf{u}$ ve $\overrightarrow{OB} = \mathbf{v}$ olan bir paralelkenar olsun ve $M$, $AC$ kenarının orta noktası olsun. O zaman $\overrightarrow{AC} = \overrightarrow{OB} = \mathbf{v}$ ve $\overrightarrow{AM} = \tfrac{1}{2}\mathbf{v}$ olur. Buradan
$$ \overrightarrow{OM} = \overrightarrow{OA} + \overrightarrow{AM} = \mathbf{u} + \tfrac{1}{2}\mathbf{v}. $$
Aynı yolla $\overrightarrow{BM} = \overrightarrow{BO} + \overrightarrow{OM} = -\mathbf{v} + \mathbf{u} + \tfrac{1}{2}\mathbf{v} = \mathbf{u} - \tfrac{1}{2}\mathbf{v}$ bulunur.
:::

::: pitfall pit:parallel-directions-fail (Paralel iki doğrultu yetmez)
@thm:two-directions için $\mathbf{u}$ ve $\mathbf{v}$ vektörlerinin paralel olmaması gerekir. $\mathbf{v} = 2\mathbf{u}$ ise her $a\mathbf{u} + b\mathbf{v} = (a + 2b)\mathbf{u}$ bileşimi tek bir doğru boyunca uzanır ve bu doğrunun dışındaki bir vektör hiçbir biçimde bir bileşim olamaz. Doğru üzerindeki bir vektör ise birçok biçimde bir bileşimdir: $2\mathbf{u} = 2\mathbf{u} + 0\mathbf{v} = 0\mathbf{u} + 1\mathbf{v}$. Sayıları karşılaştırmadan önce iki doğrultunun paralel olmadığını kontrol edin.
:::

## Orta noktalar ve üçgenin merkezi

Sabit bir başlangıç olarak bir $O$ noktası seçin. O zaman her $A$ noktasının $O$ noktasından çizilen tek bir oku vardır: $\overrightarrow{OA}$ vektörü. Noktalarla, bu oklar üzerinden hesap yapabiliriz.

::: proposition prop:midpoint-vector (Orta nokta)
$A$ ve $B$ noktalarının orta noktası $M$ olsun ve $O$ herhangi bir nokta olsun. O zaman
$$ \overrightarrow{OM} = \tfrac{1}{2}\left(\overrightarrow{OA} + \overrightarrow{OB}\right). $$ {#eq:midpoint}
:::

::: proof
$M$ orta nokta olduğundan $\overrightarrow{AM} = \overrightarrow{MB}$ ve dolayısıyla $\overrightarrow{BM} = -\overrightarrow{AM}$ olur. Üçgen kuralına göre $\overrightarrow{OM} = \overrightarrow{OA} + \overrightarrow{AM}$ ve $\overrightarrow{OM} = \overrightarrow{OB} + \overrightarrow{BM} = \overrightarrow{OB} - \overrightarrow{AM}$ olur. İki eşitliği toplayın: $2\overrightarrow{OM} = \overrightarrow{OA} + \overrightarrow{OB}$. $\tfrac{1}{2}$ ile çarpın.
:::

::: lean prop:midpoint-vector
:::

Resimde @eq:midpoint, $\overrightarrow{OM}$ vektörünün, $\overrightarrow{OA}$ ve $\overrightarrow{OB}$ vektörlerinin gerdiği paralelkenarın $\overrightarrow{OC}$ köşegeninin yarısı olduğunu söyler. Çünkü bir paralelkenarın köşegenleri birbirini ikiye böler (@fig:midpoint).

::: figure fig:midpoint {fig=s23-midpoint width=0.5}
$O$ noktasından $AB$ doğru parçasının orta noktası $M$ noktasına giden ok, $OACB$ paralelkenarının $\overrightarrow{OC} = \overrightarrow{OA} + \overrightarrow{OB}$ köşegeninin yarısıdır.
:::

Bir üçgenin bir [kenarortay]{.idx}ı, bir köşeyi karşı kenarın orta noktasına birleştirir. Geometride üç kenarortayın tek bir noktada kesiştiğini görmüş olabilirsiniz. Vektörlerle ispat kısa bir hesaptır (@fig:centroid).

::: theorem thm:medians-meet (Kenarortaylar kesişir)
$ABC$ bir üçgen olsun ve $M_A$, $M_B$ ile $M_C$ sırasıyla $BC$, $CA$ ve $AB$ kenarlarının orta noktaları olsun. $O$ herhangi bir nokta olsun ve $G$ noktası
$$ \overrightarrow{OG} = \tfrac{1}{3}\left(\overrightarrow{OA} + \overrightarrow{OB} + \overrightarrow{OC}\right). $$ {#eq:centroid}
eşitliğini sağlayan nokta olsun. O zaman $\overrightarrow{AG} = \tfrac{2}{3}\overrightarrow{AM_A}$, $\overrightarrow{BG} = \tfrac{2}{3}\overrightarrow{BM_B}$ ve $\overrightarrow{CG} = \tfrac{2}{3}\overrightarrow{CM_C}$ olur. Yani üç kenarortay $G$ noktasından geçer ve $G$ noktası, her köşeden karşı kenarın orta noktasına giden yolun üçte ikisinde yer alır.
:::

::: proof
$\mathbf{a} = \overrightarrow{OA}$, $\mathbf{b} = \overrightarrow{OB}$ ve $\mathbf{c} = \overrightarrow{OC}$ yazın. @eq:midpoint eşitliğinden $\overrightarrow{OM_A} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c})$ olur. @eq:difference eşitliğinden şunlar bulunur:
$$ \overrightarrow{AM_A} = \tfrac{1}{2}(\mathbf{b} + \mathbf{c}) - \mathbf{a}, \qquad \overrightarrow{AG} = \tfrac{1}{3}(\mathbf{a} + \mathbf{b} + \mathbf{c}) - \mathbf{a} = \tfrac{1}{3}(\mathbf{b} + \mathbf{c}) - \tfrac{2}{3}\mathbf{a}. $$
Son vektör $\tfrac{2}{3}\left(\tfrac{1}{2}(\mathbf{b} + \mathbf{c}) - \mathbf{a}\right) = \tfrac{2}{3}\overrightarrow{AM_A}$ vektörüdür. @prop:collinear-points gereğince $G$ noktası $AM_A$ doğrusu üzerindedir ve $A$ noktasından başlayarak yolun üçte ikisindedir. @eq:centroid formülü $A$, $B$ ve $C$ harfleri yer değiştirdiğinde değişmez. Bu yüzden aynı hesap $B$ ve $C$ için de geçerlidir.
:::

::: lean thm:medians-meet
:::

::: figure fig:centroid {fig=s23-centroid width=0.55}
Bir üçgenin üç kenarortayı $G$ noktasında kesişir. Her kenarortayda $G$ noktası, köşeden karşı kenarın orta noktasına giden yolun üçte ikisindedir.
:::

@fig:centroid içindeki $G$ noktası, üçgenin [ağırlık merkezi]{.idx}dir. Kartondan kesilmiş bir üçgen, $G$ noktasından bir iğne üzerinde dengede durur. İspat bir bilgiyi daha gösterir: $G$ noktası $O$ seçimine bağlı değildir. $G$, $AM_A$ kenarortayı boyunca $A$ noktasından başlayarak yolun üçte ikisindeki noktadır ve bu tarif $O$ noktasından söz etmez.

## Karşıya çıkan tekne

Artık açılıştaki soruyu cevaplayabiliriz. Tekne durgun suda 4 km/sa hızla gidiyor ve nehir 3 km/sa hızla akıyor. Tekne $P$ noktasının tam karşısına çıkmak için hangi doğrultuya yönelmelidir?

::: example ex:river-heading
$\mathbf{c}$, suyun bir saatteki hareketi olsun: akıntı yönünde 3 km. $\mathbf{h}$, teknenin durgun suda bir saatte yöneldiği doğrultudaki hareketi olsun; yani $\lVert \mathbf{h} \rVert = 4$. Tekne gerçekte $\mathbf{h} + \mathbf{c}$ kadar hareket eder ve bu hareket tam karşıya doğru olmalıdır. Yani $\mathbf{h} + \mathbf{c}$ vektörü $\mathbf{c}$ vektörüne diktir. Uç uca eklenen $\mathbf{h}$, $\mathbf{c}$ ve $\mathbf{h} + \mathbf{c}$ okları, hipotenüsü $\mathbf{h}$ olan bir dik üçgen oluşturur (@fig:river-upstream). Pisagor bağıntısına göre şu eşitlik vardır:
$$ \lVert \mathbf{h} + \mathbf{c} \rVert = \sqrt{4^2 - 3^2} = \sqrt{7} \approx 2.65. $$
$\mathbf{h}$ ile kıyı arasındaki, akıntıya karşı ölçülen $\theta$ açısı için $\cos\theta = \tfrac{3}{4}$ olur, yani $\theta \approx 41.4^\circ$. Tekne, akıntıya karşı kıyıyla yaklaşık $41^\circ$ açı yapacak biçimde yönelmelidir. O zaman yaklaşık 2.65 km/sa hızla karşıya geçer. Bu hız @ex:boat-speed örneğindeki 5 km/sa hızdan yavaştır ama tekne $P$ noktasının karşısına çıkar.
:::

::: figure fig:river-upstream {fig=s23-river-upstream width=0.6}
Tam karşıya çıkmak için tekne akıntıya karşı yönelir. $\mathbf{h}$ yönelimi ve $\mathbf{c}$ akıntısı toplanarak, uzunluğu $\sqrt{7}$ olan ve tam karşıya giden $\mathbf{h} + \mathbf{c}$ hareketini verir.
:::

Akıntı tekneden hızlı olsaydı hiçbir yönelim işe yaramazdı: $\lVert \mathbf{c} \rVert > \lVert \mathbf{h} \rVert$ ise hipotenüsü $\mathbf{h}$ ve dik kenarı $\mathbf{c}$ olan bir dik üçgen yoktur. Bu durumda en iyi yönelimin ne olduğunu @exr:swimmer-drift alıştırması soruyor.

::: check chk:combinations
1. @fig:combination-grid içindeki resimde $\mathbf{u}$ vektörünün ucundan $\mathbf{w}$ vektörünün ucuna giden vektörü $\mathbf{u}$ ve $\mathbf{v}$ vektörlerinin bir bileşimi olarak yazın.
2. $\mathbf{u}$ ve $\mathbf{v}$ vektörleri paralel değil ve $(a - 1)\mathbf{u} + 2\mathbf{v} = 3\mathbf{u} + b\mathbf{v}$. $a$ ve $b$ sayılarını bulun.
3. $A$, $B$ ve $C$ noktalarının $O$ noktasından çizilen okları $\mathbf{a}$, $\mathbf{b}$ ve $\mathbf{c}$ olsun. $BC$ kenarının orta noktası $M$ için $\overrightarrow{OM}$ vektörünü bulun.
4. Bir tekne, 3 km/sa hızla akan bir nehirde durgun suda 5 km/sa hızla gidiyor. Başladığı noktanın karşısına çıkacak biçimde yöneldiğinde karşıya hangi hızla geçer?
:::
