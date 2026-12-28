---
title: Okları toplamak
source: content/S23-vectors-and-complex-numbers/01-arrows-that-add/02-adding-arrows.md
source_hash: "bd215355"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

300 m doğuya, sonra 400 m kuzeye yürüyün. Başladığınız yerden 500 m uzakta, doğu ile kuzey arasında bir yönde kalırsınız. İki yürüyüş birlikte üçüncü bir hareket oluşturur ve @sec:moves-and-arrows kısmındaki 3. bilgiye göre bu hareket yine bir ötelemedir. Vektörler böyle toplanır.

::: definition def:vector-sum (İki vektörün toplamı)
$\mathbf{u}$ ve $\mathbf{v}$ birer vektör olsun. $\mathbf{u} + \mathbf{v}$ toplamı, “önce $\mathbf{u}$, sonra $\mathbf{v}$” ötelemesidir: her $P$ noktasını, $P$'nin $\mathbf{u}$ altındaki görüntüsünü $\mathbf{v}$'nin götürdüğü noktaya taşır.
:::

::: lean def:vector-sum
:::

Tanım hareketlerden söz eder. Sıradaki teorem bunun oklar için ne anlama geldiğini söyler ve her hesapta kullanacağınız kuraldır.

::: theorem thm:triangle-rule (Üçgen kuralı)
$A$, $B$ ve $C$ birer nokta olsun. O zaman
$$ \overrightarrow{AB} + \overrightarrow{BC} = \overrightarrow{AC}. $$ {#eq:triangle-rule}
:::

::: proof
$\overrightarrow{AB}$ vektörü $A$'yı $B$'ye, $\overrightarrow{BC}$ vektörü $B$'yi $C$'ye taşır. Yani toplam, önce $\overrightarrow{AB}$ sonra $\overrightarrow{BC}$, $A$'yı $C$'ye taşır. Toplam bir ötelemedir ve $A$'yı $C$'ye taşıyan tek öteleme $\overrightarrow{AC}$'dir.
:::

@eq:triangle-rule ile gösterilen kurala **üçgen kuralı** diyoruz. Hatırlamak için harflere bakın: içteki $B$ ve $B$ harfleri karşılaşır ve sadeleşir. $\mathbf{u} + \mathbf{v}$ toplamını çizmek için $\mathbf{u}$'nun bir okunu çizin, sonra bu okun ucundan $\mathbf{v}$'yi çizin. Toplam, ilk okun başlangıcından ikinci okun ucuna gider (@fig:head-to-tail). Buna çoğu zaman [uç uca]{.idx} toplama denir.

::: figure fig:head-to-tail {fig=s23-head-to-tail width=0.95}
Üç adımda üçgen kuralı. (a) Herhangi bir yere çizilmiş iki vektör, $\mathbf{u}$ ve $\mathbf{v}$. (b) $\mathbf{u}$'nun bir $\overrightarrow{OA}$ okunun ucu olan $A$'dan $\mathbf{v}$'yi çizin. (c) $\mathbf{u} + \mathbf{v}$ toplamı $O$'dan $B$'ye gider.
:::

::: lean thm:triangle-rule
:::

Yukarıdaki kutu, üçgen kuralını Lean ispat yardımcısının ifade ettiği biçimde gösterir. Bu ifade, bu kitabın bir bilgisayarın denetlediği kütüphanesindendir. Okumaya devam etmek için ona ihtiyacınız yok; denemek isterseniz F1 İspatlar kitabının 1.6 numaralı kısmı böyle bir ifadenin parçalarını açıklar.

## Paralelkenar kuralı

Çoğu zaman iki vektör de aynı noktadan başlar: iki kuvvet tek bir halkayı çeker ya da iki hareket aynı yerden başlar. O zaman toplamı bir paralelkenar verir.

::: proposition prop:parallelogram-rule (Paralelkenar kuralı)
$O$, $A$ ve $B$ aynı doğru üzerinde olmayan noktalar olsun ve $C$, $OACB$ bir paralelkenar olacak şekildeki nokta olsun. O zaman
$$ \overrightarrow{OA} + \overrightarrow{OB} = \overrightarrow{OC}. $$
:::

::: proof
$OACB$ paralelkenarının köşegenleri $OC$ ve $AB$'dir ve orta noktaları aynıdır. @prop:equal-arrows-midpoint önermesi $O$, $B$, $A$, $C$ noktalarına uygulandığında bunun $\overrightarrow{OB} = \overrightarrow{AC}$ demek olduğunu söyler. Bu durumda üçgen kuralına göre
$$ \overrightarrow{OA} + \overrightarrow{OB} = \overrightarrow{OA} + \overrightarrow{AC} = \overrightarrow{OC}. $$
:::

::: lean prop:parallelogram-rule
:::

Bu, **paralelkenar kuralı**dır: $O$'dan çıkan iki okun toplamı, bu okların oluşturduğu paralelkenarın $O$'dan çıkan köşegenidir (@fig:parallelogram). Resim ikinci bir bilgiyi de gösterir. Paralelkenarın etrafında öbür yoldan gidersek, yani önce $O$'dan $B$'ye $\mathbf{v}$, sonra $B$'den $C$'ye $\mathbf{u}$, yine $C$'ye varırız. Demek ki $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$: iki hareketin sırası nerede bittiğinizi değiştirmez.

::: figure fig:parallelogram {fig=s23-parallelogram width=0.6}
Paralelkenar kuralı. Önce $\mathbf{u}$ sonra $\mathbf{v}$ ile önce $\mathbf{v}$ sonra $\mathbf{u}$ yolları $O$'dan $C$'ye götürür, bu yüzden $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$, $\overrightarrow{OC}$ köşegenidir.
:::

::: example ex:boat-speed
Bölümün açılışında $\mathbf{b}$, teknenin durgun suda bir saatteki hareketi olsun, karşıya doğru 4 km. $\mathbf{c}$ de suyun hareketi olsun, akıntı yönünde 3 km. $P$'den çıkan iki ok dik açı yapar, bu yüzden paralelkenar kenarları 4 ve 3 olan bir dikdörtgendir. $\mathbf{b} + \mathbf{c}$ köşegeninin uzunluğu $\sqrt{4^2 + 3^2} = 5$'tir. Tekne her saatte köşegen boyunca 5 km, yani 5 km/sa hızla gider.
:::

## Toplama kuralları

Sayılar $a + b = b + a$ gibi kurallara uyar. Vektörler de aynı kurallara uyar ve vektörlerle sayılarla olduğu gibi hesap yapabilmemizin nedeni budur.

::: theorem thm:addition-rules (Toplama kuralları)
$\mathbf{u}$, $\mathbf{v}$ ve $\mathbf{w}$ birer vektör olsun. O zaman

(a) $\mathbf{u} + \mathbf{v} = \mathbf{v} + \mathbf{u}$;

(b) $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \mathbf{u} + (\mathbf{v} + \mathbf{w})$;

(c) $\mathbf{u} + \mathbf{0} = \mathbf{u}$.
:::

::: proof
(a) $\mathbf{u}$ ve $\mathbf{v}$'yi aynı $O$ noktasından $\overrightarrow{OA}$ ve $\overrightarrow{OB}$ olarak çizin. $O$, $A$ ve $B$ aynı doğru üzerinde değilse $OACB$ paralelkenar olsun. @prop:parallelogram-rule içindeki ispatta olduğu gibi $\overrightarrow{AC} = \mathbf{v}$ ve $\overrightarrow{BC} = \mathbf{u}$ olur. Bu yüzden üçgen kuralına göre $\mathbf{u} + \mathbf{v} = \overrightarrow{OA} + \overrightarrow{AC} = \overrightarrow{OC}$ ve $\mathbf{v} + \mathbf{u} = \overrightarrow{OB} + \overrightarrow{BC} = \overrightarrow{OC}$ olur. $O$, $A$ ve $B$ aynı doğru üzerindeyse bu doğruya $O$ noktası $0$'da, $A$ noktası $a$'da ve $B$ noktası $b$'de olacak şekilde bir sayı doğrusu yerleştirin. O zaman $\mathbf{u}$ doğrunun her $x$ noktasını $x + a$'ya, $\mathbf{v}$ ise $x + b$'ye taşır. Hangi sırayla olursa olsun $O$, $a + b$ noktasına gider, bu yüzden iki toplam da $O$'yu $a + b$ noktasına taşıyan ötelemedir.

(b) $\mathbf{u}$'yu bir $P$ noktasından $P_1$'e, sonra $\mathbf{v}$'yi $P_1$'den $P_2$'ye, sonra $\mathbf{w}$'yi $P_2$'den $Q$'ya çizin (@fig:three-arrows). Üçgen kuralına göre $(\mathbf{u} + \mathbf{v}) + \mathbf{w} = \overrightarrow{PP_2} + \overrightarrow{P_2Q} = \overrightarrow{PQ}$ ve $\mathbf{u} + (\mathbf{v} + \mathbf{w}) = \overrightarrow{PP_1} + \overrightarrow{P_1Q} = \overrightarrow{PQ}$.

(c) Önce $\mathbf{u}$, sonra hiçbir şeyi taşımayan hareket: bu $\mathbf{u}$'dur.
:::

::: lean thm:addition-rules
:::

::: figure fig:three-arrows {fig=s23-three-arrows width=0.75}
Uç uca üç ok. (a) İlk ikisini gruplayın: kesik çizgili ok $\mathbf{u} + \mathbf{v}$'dir. (b) Son ikisini gruplayın: kesik çizgili ok $\mathbf{v} + \mathbf{w}$'dir. İki durumda da toplam $P$'den $Q$'ya gider.
:::

\(b) sayesinde parantezleri bırakıp $\mathbf{u} + \mathbf{v} + \mathbf{w}$ yazabiliriz. (a) ile (b) birlikte, çok sayıda vektörün toplamının terimlerin sırasına bağlı olmadığını söyler. Oklardan oluşan bir yol için üçgen kuralı genişler: $\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$ ve bu, kaç adım olursa olsun böyle sürer.

## Ters vektörler ve farklar

$A$'dan $B$'ye yürüyüp geri dönerseniz yerinizden kıpırdamamış olursunuz. Geri dönen harekete bir ad verilir.

::: definition def:opposite-vector (Ters vektör)
$\mathbf{v} = \overrightarrow{AB}$ bir vektör olsun. $\mathbf{v}$'nin **ters vektör**ü $-\mathbf{v} = \overrightarrow{BA}$'dır. İki vektör $\mathbf{u}$ ve $\mathbf{v}$ için [fark]{.idx sub="iki vektörün"} $\mathbf{u} - \mathbf{v} = \mathbf{u} + (-\mathbf{v})$ olarak tanımlanır.
:::

::: lean def:opposite-vector
:::

Ters vektör, seçtiğiniz oka bağlı değildir. $\overrightarrow{AB} = \overrightarrow{CD}$ ise @prop:equal-arrows-midpoint gereğince $AD$ ile $BC$'nin orta noktaları aynıdır. Aynı önerme $B$, $A$, $D$, $C$ noktaları için okunduğunda $\overrightarrow{BA} = \overrightarrow{DC}$ verir. Üçgen kuralına göre $\mathbf{v} + (-\mathbf{v}) = \overrightarrow{AB} + \overrightarrow{BA} = \overrightarrow{AA} = \mathbf{0}$.

İki vektör de aynı noktadan başlıyorsa farkın kendine özgü bir resmi vardır.

::: proposition prop:difference-from-one-point (Aynı noktadan çıkan iki okun farkı)
$O$, $A$ ve $B$ birer nokta olsun. O zaman
$$ \overrightarrow{OA} - \overrightarrow{OB} = \overrightarrow{BA}. $$ {#eq:difference}
:::

::: proof
Üçgen kuralına ve toplama kurallarına göre $\overrightarrow{BA} = \overrightarrow{BO} + \overrightarrow{OA} = \overrightarrow{OA} + \overrightarrow{BO} = \overrightarrow{OA} + (-\overrightarrow{OB}) = \overrightarrow{OA} - \overrightarrow{OB}$.
:::

::: lean prop:difference-from-one-point
:::

Demek ki ikisi de $O$'dan başlıyorsa $\mathbf{u} - \mathbf{v}$, $\mathbf{v}$'nin ucundan $\mathbf{u}$'nun ucuna gider (@fig:difference). Şöyle okuyun: $\mathbf{u} - \mathbf{v}$, $\mathbf{v}$'den sonra $\mathbf{u}$'nun ucuna varmak için hâlâ gereken harekettir, çünkü $\mathbf{v} + (\mathbf{u} - \mathbf{v}) = \mathbf{u}$.

::: figure fig:difference {fig=s23-difference width=0.5}
$\mathbf{u}$ ve $\mathbf{v}$, $O$'dan çizildiğinde $\mathbf{u} - \mathbf{v}$ farkı, $\mathbf{v}$'nin ucu $B$'den $\mathbf{u}$'nun ucu $A$'ya gider.
:::

::: example ex:closed-path
$A$, $B$, $C$ ve $D$ herhangi dört nokta olsun. O zaman
$$ \overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} + \overrightarrow{DA} = \overrightarrow{AA} = \mathbf{0}. $$
Başladığı noktaya dönen bir yoldaki vektörlerin toplamı sıfır vektörüdür. İşte adım adım ikinci bir hesap. $\overrightarrow{AB} - \overrightarrow{CB} + \overrightarrow{CD}$ ifadesini sadeleştirmek için önce $-\overrightarrow{CB}$ yerine $\overrightarrow{BC}$ yazın. O zaman toplam $\overrightarrow{AB} + \overrightarrow{BC} + \overrightarrow{CD} = \overrightarrow{AD}$ olur.
:::

::: pitfall pit:sum-of-lengths (Uzunluklar toplanmaz)
$\mathbf{u} + \mathbf{v}$ vektörünün uzunluğu genel olarak uzunlukların toplamı değildir. @ex:boat-speed örneğinde uzunluklar 4 ve 3'tür ve toplamın uzunluğu 7 değil, 5'tir. Üçgen kuralındaki üç ok bir üçgen oluşturur ve bir üçgenin bir kenarı, diğer iki kenarın toplamından kısadır. Yani $\lVert \mathbf{u} + \mathbf{v} \rVert \le \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ ve eşitlik yalnızca $\mathbf{u}$ ile $\mathbf{v}$ aynı yöne bakıyorsa (ya da biri $\mathbf{0}$ ise) olur.
:::

::: pitfall pit:difference-direction (Farkın yönü)
$\mathbf{u} = \overrightarrow{OA}$ ve $\mathbf{v} = \overrightarrow{OB}$ iken $\mathbf{u} - \mathbf{v}$ farkı $B$'den $A$'ya, yani ilk vektörün ucuna doğru bakar. Sık yapılan bir hata onu $A$'dan $B$'ye çizmektir; o ok $\mathbf{v} - \mathbf{u}$'dur. @eq:difference ile kontrol edin: $O$ harfleri sadeleşir ve $\overrightarrow{BA}$ kalır.
:::

::: check chk:adding-arrows
1. $\overrightarrow{PQ} + \overrightarrow{QR} + \overrightarrow{RP}$ ifadesini sadeleştirin.
2. $\overrightarrow{OB} - \overrightarrow{OA}$ ifadesini sadeleştirin.
3. 6 N ve 8 N büyüklüğünde iki kuvvet bir halkayı dik açıyla çekiyor. Toplamlarının büyüklüğü nedir?
4. Uzunlukları 2 ve 5 olan iki vektörün toplamının uzunluğu 2 olabilir mi?
:::
