---
title: "Dual kodlar"
source: content/D5-coding-theory/02-linear-codes/04-lcod-dual.md
source_hash: "4984086d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir denetim matrisinin satırları da $\mathbb{F}_q^n$'nin vektörleridir, dolayısıyla onlar da bir doğrusal kod gerer.

## Parite denetimlerinin kodu

$x, y \in \mathbb{F}_q^n$ için $x \cdot y = x_1 y_1 + \dots + x_n y_n \in \mathbb{F}_q$ [[dot-product|iç çarpım]] olsun. Bu, simetrik bir [[bilinear-form|çift doğrusal formdur]] ve [[nondegenerate-form|dejenere değildir]] (@def:form-nondegenerate): her $y$ için $x \cdot y = 0$ ise her $i$ için $x_i = x \cdot e_i = 0$ olur; burada $e_i$, $i$ konumunda bir tek 1 içeren kelimedir.

::: definition def:lcod-dual (Dual kod)
Bir $C \subseteq \mathbb{F}_q^n$ doğrusal kodu için, her $c \in C$ ile $x \cdot c = 0$ olan bütün $x \in \mathbb{F}_q^n$'lerin $C^{\perp}$ kümesine **dual kod** (dual code) denir.
:::

::: lean def:lcod-dual
:::

Bu bir alt uzaydır, çünkü $x \cdot c$, $x$'te doğrusaldır. $c$'de doğrusallık gereğince bir üreteç matrisinin $g_1, \dots, g_k$ satırlarını test etmek yeter. Demek ki $C^{\perp}$, $G$'nin sıfır uzayıdır: $C$'nin bir üreteç matrisi, $C^{\perp}$ için bir parite denetimleri listesidir.

::: theorem thm:lcod-dual-dimension (Dual kodun boyutu)
$C$ bir $[n, k]_q$ kodu olsun. O zaman $\dim C^{\perp} = n - k$. $1 \le k < n$ için $C$'nin bir üreteç matrisi $C^{\perp}$'in bir parite denetim matrisidir ve $C$'nin bir parite denetim matrisi $C^{\perp}$'in bir üreteç matrisidir.
:::

::: proof
$x \in \mathbb{F}_q^n$'yi, $\varphi_x(y) = x \cdot y$ olan $\varphi_x$ fonksiyoneline gönderin. Bu, $\mathbb{F}_q^n$'den onun [[dual-space|dual uzayına]] bir doğrusal dönüşümdür. İç çarpım dejenere olmadığı için birebirdir ve iki uzayın da boyutu $n$'dir, dolayısıyla bir izomorfizmadır. $x$ kelimesi ancak ve ancak $\varphi_x$, $C$ üzerinde sıfırsa, yani $\varphi_x$, $C^0$ [[annihilator|sıfırlayanındaysa]] $C^{\perp}$'tedir. Demek ki @thm:dual-annihilator-dimension gereğince $\dim C^{\perp} = \dim C^0 = n - k$ olur.

$G$, $C$'nin bir üreteç matrisi olsun. Rankı $k = n - (n - k)$, sıfır uzayı $C^{\perp}$'tir, dolayısıyla $C^{\perp}$'in bir parite denetim matrisidir. $H$, $C$'nin bir parite denetim matrisi olsun. Satırlarının her biri bütün kod kelimelerine ortogonaldir, dolayısıyla $C^{\perp}$'tedir. $n - k$ satır bağımsızdır ve $\dim C^{\perp} = n - k$'dir. Demek ki onlar bir taban oluşturur.
:::

::: lean thm:lcod-dual-dimension
:::

::: proposition prop:lcod-double-dual (Dualin duali)
$C$ bir doğrusal kod olsun. O zaman $(C^{\perp})^{\perp} = C$.
:::

::: proof
$C^{\perp}$'in tanımı gereğince her $c \in C$, $C^{\perp}$'in bütün kelimelerine ortogonaldir. Demek ki $C \subseteq (C^{\perp})^{\perp}$. İki kez kullanılan @thm:lcod-dual-dimension gereğince sağdaki uzayın boyutu $n - (n - k) = k = \dim C$'dir. Demek ki iki uzay eşittir.
:::

::: lean prop:lcod-double-dual
:::

::: example ex:lcod-dual-pairs (Dual kod çiftleri)
1. $11 \dots 1$ kelimesi, uzunluğu $n$ olan tekrar kodunu üretir. Demek ki onun duali $x_1 + \dots + x_n = 0$ ile verilir. $q = 2$ için bu, çift ağırlık kodudur (@exr:lcod-repetition-dual).
2. Hamming kodunun duali, @eq:hamming-matrix matrisinin satırlarının, yani $1010101$, $0110011$ ve $0001111$ kelimelerinin ürettiği $[7, 3]$ kodudur. Sıfırdan farklı 7 kelimesinin her birinin ağırlığı 4'tür, dolayısıyla o bir $[7, 3, 4]$ kodudur.
:::

::: example ex:lcod-gl3 (Hamming kodunun 168 otomorfizması)
$C$, @eq:hamming-matrix ile verilen $H$ denetim matrisli Hamming kodu olsun ve $B$, $\mathbb{F}_2$ üzerinde tersinir bir $3 \times 3$ matris olsun. $v \mapsto Bv$ dönüşümü $\mathbb{F}_2^3$'ün sıfırdan farklı yedi vektörüne bir permütasyon uygular ve bunlar $H$'nin sütunlarıdır. Demek ki $BH$, sütunlarına bir permütasyon uygulanmış $H$'dir. Ama $BH$ ile $H$'nin sıfır uzayı aynıdır. Demek ki konumların bu permütasyonu $C$'yi kendisinin üzerine gönderir. $H$'nin sütunları $\mathbb{F}_2^3$'ü gerdiği için farklı $B$'ler farklı permütasyonlar verir.

Her otomorfizma bu yolla ortaya çıkar. Bir otomorfizma $H$'yi $C$'nin başka bir $H'$ denetim matrisine çevirir. @thm:lcod-dual-dimension gereğince $H$'nin ve $H'$'nin satırları $C^{\perp}$'in iki tabanıdır, dolayısıyla tersinir bir $B$ için $H' = BH$ olur. Buradan $\operatorname{Aut}(C)$'nin eleman sayısı $\mathrm{GL}_3(\mathbb{F}_2)$ [[general-linear-group|genel doğrusal grubununkiyle]] aynıdır; bu sayı @thm:qan-gl-order gereğince $7 \cdot 6 \cdot 4 = 168$'dir.
:::

## Bir kod dualiyle kesişebilir

$\mathbb{R}^n$'de bir $W$ alt uzayı ile [[orthogonal-complement|ortogonal tümleyeni]] yalnızca $0$'da kesişir, çünkü $x \cdot x = 0$ olması $x = 0$ olmasını zorunlu kılar. Sonlu bir cisim üzerinde bu bozulur. $\mathbb{F}_2^2$'de $11 \cdot 11 = 1 + 1 = 0$'dır. Uzunluğu 2 olan çift ağırlık kodu $C = \{00, 11\}$'dir ve $C^{\perp} = \{00, 11\} = C$ olur. Bu en küçük durumdur.

::: definition def:lcod-self-dual (Öz-ortogonal ve öz-dual kodlar)
$C \subseteq C^{\perp}$ olduğunda, yani her $c, c' \in C$ için $c \cdot c' = 0$ olduğunda, bir $C$ doğrusal koduna **öz-ortogonal kod** (self-orthogonal code) denir. $C = C^{\perp}$ olduğunda ona **öz-dual kod** (self-dual code) denir.
:::

::: lean def:lcod-self-dual
:::

@thm:lcod-dual-dimension gereğince öz-ortogonal bir $[n, k]_q$ kodu için $k \le n - k$, dolayısıyla $k \le n/2$ olur. Kod ancak ve ancak $k = n/2$ ise öz-dualdir. Kod ancak ve ancak $G G^{\mathsf T} = 0$ ise öz-ortogonaldir, çünkü bu matrisin elemanları satır ikililerinin çarpımlarıdır.

::: example ex:lcod-extended (Uzunluğu 8 olan öz-dual bir kod)
$C$, satırları $10000111$, $01001011$, $00101101$ ve $00011110$ olan kod olsun (@fig:lcod-dual). Her satırın ağırlığı 4'tür, dolayısıyla kendisiyle çarpımı $\mathbb{F}_2$'de $4 = 0$'dır. Farklı iki satırın, ikisinde de 1 bulunan iki ortak konumu vardır, dolayısıyla çarpımları $2 = 0$'dır. Demek ki $G G^{\mathsf T} = 0$ ve $k = 4 = n/2$'dir; $C$ öz-dualdir. Aşağıdaki @prop:lcod-even-weights gereğince bütün ağırlıkları 4'e bölünür. $11111111$ kelimesi dört satırın toplamıdır ve sıfırdan farklı öteki 14 kelimenin ağırlığı 4'tür. Demek ki $C$ bir $[8, 4, 4]$ kodu, genişletilmiş Hamming kodudur. Konumların bir permütasyonu onu @exr:chan-weight-parity alıştırmasındaki koda dönüştürür.
:::

::: figure fig:lcod-dual {fig=d5-lcod-dual width=1}
$[8, 4, 4]$ kodunun $G$ üreteç matrisi, devriği ve bunların $\mathbb{F}_2$ üzerindeki çarpımı. 16 elemanın hepsi sıfırdır ve boyut $4 = 8/2$'dir, dolayısıyla kod kendisinin dualidir.
:::

Tetrakod da öz-dualdir. $(1, 0, 1, 1)$ ve $(0, 1, 1, 2)$ satırlarının çarpımları $3$, $6$ ve $3$'tür; bunlar 3 modülünde 0'dır.

## Öz-ortogonal kodların ağırlıkları

İkili kelimeler için $x \wedge y$, tam olarak hem $x$'te hem $y$'de 1 bulunan yerlerde 1 içeren kelime olsun. O zaman
$$ \operatorname{wt}(x + y) = \operatorname{wt}(x) + \operatorname{wt}(y) - 2 \operatorname{wt}(x \wedge y) , $$ {#eq:lcod-weight-sum}
olur (@exr:chan-weight-parity). Ayrıca $x \cdot y$, 2 modülünde $\operatorname{wt}(x \wedge y)$'dir.

::: proposition prop:lcod-even-weights (İkili öz-ortogonal kodların ağırlıkları)
$C$ ikili bir öz-ortogonal kod olsun.

1. Her kod kelimesinin ağırlığı çift sayıdır.
2. $C$'nin, satırlarının hepsinin ağırlığı 4'e bölünen bir üreteç matrisi varsa, her kod kelimesinin ağırlığı 4'e bölünür.
:::

::: proof
1\. madde için: $c_i^2 = c_i$ olduğundan ikili bir kelimede 2 modülünde $c \cdot c = \operatorname{wt}(c)$ olur. Kod öz-ortogonaldir, dolayısıyla $c \cdot c = 0$'dır ve ağırlık çift sayıdır.

2\. madde için: her kod kelimesi $G$'nin satırlarının bir toplamıdır. Toplamdaki satır sayısı üzerinde tümevarım kullanırız. Boş toplamın ağırlığı 0'dır. $x$, $\operatorname{wt}(x)$'i 4'e bölünen bir satırlar toplamı ve $g$ bir satır daha olsun. O zaman $x \cdot g = 0$'dır, dolayısıyla $\operatorname{wt}(x \wedge g)$ çift sayıdır ve $2 \operatorname{wt}(x \wedge g)$ 4'e bölünür. @eq:lcod-weight-sum gereğince $\operatorname{wt}(x + g)$ de 4'e bölünür.
:::

::: lean prop:lcod-even-weights
:::

Ağırlıklarının hepsi 4'e bölünen ikili bir koda iki kat çift kod denir. Böyle bir kod, @eq:lcod-weight-sum gereğince, her zaman öz-ortogonaldir. $\{00, 11\}$'in gösterdiği gibi, karşıtı doğru değildir.

::: pitfall pit:lcod-weight-four (Ağırlığı 4 olan üreteçler yetmez)
$11110000$ ve $10001110$ kelimelerinin ağırlığı 4'tür, ama 1 bulunan tek bir ortak konumları vardır ve $01111110$ toplamlarının ağırlığı 6'dır. 2. madde satırların çarpımlarına da ihtiyaç duyar.
:::

::: check chk:lcod-dual
1. $\{0000, 1100, 0011, 1111\}$ kodunun dualini bulun.
2. Bir $[9, 5]$ kodu öz-ortogonal olabilir mi? Bir $[9, 4]$ kodu öz-dual olabilir mi?
3. $C$, $111100$ ve $001111$'in ürettiği kod olsun. $C$ öz-ortogonal midir? Hangi ağırlıklar ortaya çıkar?
:::
