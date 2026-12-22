---
title: Cantor kümesi
source: content/N3-real-analysis/04-compactness/07-cpt-cantor-set.md
source_hash: "c875869a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]$ aralığından açık orta üçte biri $(\tfrac13, \tfrac23)$ çıkarın. Geriye kalan iki kapalı aralığın her birinden yine açık orta üçte biri çıkarın ve bunu sonsuza kadar sürdürün. Geriye kalan, şaşırtıcı özelliklere sahip bir kompakt kümedir. Uzunluğu yoktur, hiçbir aralık içermez ve yine de $[0, 1]$ kadar noktası vardır. Bu kümeyle Bölüm 2'de, @exr:mtop-cantor-set alıştırmasında karşılaşmıştık. Bu kısım, kümenin özelliklerini bu bölümün araçlarıyla ispatlar.

$C_0 = [0, 1]$ olsun ve $n \ge 0$ için $C_{n+1}$ şöyle tanımlansın:
$$ C_{n+1} = \tfrac13 C_n \cup \big(\tfrac23 + \tfrac13 C_n\big) , $$ {#eq:cpt-cantor-step}
burada $\tfrac13 C_n$, $x \in C_n$ için $x/3$ sayılarının kümesidir, $\tfrac23 + \tfrac13 C_n$ ise $\tfrac23 + x/3$ sayılarının kümesidir. Birinci kopya $[0, \tfrac13]$ içinde, ikinci kopya $[\tfrac23, 1]$ içinde yer alır. Böylece $C_1 = [0, \tfrac13] \cup [\tfrac23, 1]$ olur ve $C_2$, uzunluğu $\tfrac19$ olan dört aralıktan oluşur (@fig:cpt-cantor-steps). @eq:cpt-cantor-step adımı, $C_n$'nin her aralığından açık orta üçte biri çıkarır, yani yukarıdaki tarifle uyuşur.

::: definition def:cpt-cantor-set (Cantor kümesi)
$C = \bigcap_{n \ge 0} C_n$ kümesine **Cantor kümesi** (Cantor set) denir.
:::

::: lean def:cpt-cantor-set
:::

::: figure fig:cpt-cantor-steps {fig=n3-cpt-cantor-steps width=0.8}
Cantor kümesinin ilk beş aşaması $C_0, \dots, C_4$. Her aşama, bir önceki aşamanın her aralığının dış iki üçte birini tutar. $C_n$ aşaması, uzunluğu $3^{-n}$ olan $2^n$ kapalı aralıktan oluşur ve Cantor kümesi bütün aşamaların ortak kısmıdır.
:::

Aralıkların uç noktaları hiçbir zaman çıkarılmaz, bu yüzden $0$, $1$, $\tfrac13$, $\tfrac23$, $\tfrac19$, $\tfrac29$ ve diğer uç noktalar $C$ içinde yer alır. Kümede başka birçok nokta da vardır. Onları görmek için sayıları 3 tabanında yazarız.

## Üçlü basamaklar

Her $x \in [0, 1]$ sayısı şu biçimde yazılabilir:
$$ x = \sum_{k \ge 1} a_k 3^{-k} = 0.a_1 a_2 a_3 \dots_3 , \qquad a_k \in \{0, 1, 2\} , $$
bunun için ondalık basamaklar yöntemi 10 yerine 3 ile uygulanır. Bazı sayıların bu türden iki yazılışı vardır, örneğin $\tfrac13 = 0.1000\dots_3 = 0.0222\dots_3$. $0$ ve $2$ basamaklarından oluşan sonlu bir $w = a_1 \dots a_n$ kelimesi için $s_w = \sum_{k=1}^n a_k 3^{-k}$ olsun ve aralık şöyle tanımlansın:
$$ I_w = [s_w, \, s_w + 3^{-n}] . $$
Boş kelime için $I_w = [0, 1]$ olur. $I_{w0}$ aralığı, $I_w$'nin sol üçte biridir. $I_{w2}$ ise sağ üçte biridir.

::: proposition prop:cpt-cantor-digits (Cantor kümesi ve basamakları)
1. Her $n$ için $C_n$ kümesi, $0$ ve $2$ basamaklarından oluşan ve uzunluğu $n$ olan $w$ kelimeleri için $2^n$ tane $I_w$ aralığının birleşimidir ve bu aralıklar ayrıktır.
2. Bir $x$ sayısı, ancak ve ancak her $a_k \in \{0, 2\}$ olmak üzere $x = \sum_k a_k 3^{-k}$ ise $C$ içindedir. $x \in C$ için bu basamak dizisi tektir.
:::

::: proof
Birinci madde için $n$ üzerinden tümevarım kullanırız. $n = 0$ için, boş kelime ile $C_0 = [0, 1] = I_w$ olur. İddia $n$ için doğruysa, $\tfrac13 I_w = I_{0w}$ ve $\tfrac23 + \tfrac13 I_w = I_{2w}$ olur, çünkü 3'e bölmek her basamağı bir yer sağa kaydırır. @eq:cpt-cantor-step gereğince $C_{n+1}$, uzunluğu $n + 1$ olan $w'$ kelimeleri için $I_{w'}$ aralıklarının birleşimidir. Uzunluğu $n$ olan iki $w \ne w'$ kelimesi ilk kez $j$'inci yerde farklılaşsın; $w$ içinde $a_j = 0$, $w'$ içinde $a_j = 2$ olsun. O zaman şu elde edilir:
$$ s_{w'} - s_w \ge 2 \cdot 3^{-j} - \sum_{k = j+1}^{n} 2 \cdot 3^{-k} = 3^{-j} + 3^{-n} > 3^{-n} , $$
yani $I_w$ ve $I_{w'}$ aralıkları kesişmez.

İkinci madde için, her $a_k \in \{0, 2\}$ olmak üzere $x = \sum_k a_k 3^{-k}$ olsun. Her $n$ için $\sum_{k > n} a_k 3^{-k}$ kuyruğu $0$ ile $3^{-n}$ arasındadır, dolayısıyla $x$, $I_{a_1 \dots a_n} \subseteq C_n$ içinde yer alır. Böylece $x \in C$ olur. Tersine, $x \in C$ olsun. 1. madde gereğince, her $n$ için $x$, uzunluğu $n$ olan bir $w_n$ kelimesiyle adlandırılan, $C_n$'nin tek bir $I_{w_n}$ aralığında yer alır. $I_{w_{n+1}}$ aralığı, $w_{n+1}$'in ilk $n$ harfinin adlandırdığı $C_n$ aralığının içindedir, dolayısıyla o kelime $w_n$'dir. Böylece $w_n$ kelimeleri birbirini uzatır ve tek bir $(a_k)$ dizisinin ilk $n$ harfidir. $x$ ve $s_{w_n}$ ikisi de $I_{w_n}$ içinde olduğundan $|x - s_{w_n}| \le 3^{-n}$ elde ederiz ve böylece $x = \sum_k a_k 3^{-k}$ olur. $0$ ve $2$ basamaklarından oluşan iki farklı dizi bir $j$'inci yerde ilk kez farklılaşır ve o zaman $C_j$'nin iki ayrık aralığını adlandırır. Bu yüzden farklı sayılar verirler.
:::

::: lean prop:cpt-cantor-digits
:::

Demek ki $C$'nin noktaları, üçlü basamakları arasında $1$ bulunmayan sayılardır. Burada $\tfrac13$ gibi bir uç nokta için $0.0222\dots_3$ yazılışını alırız. Örneğin $\tfrac{1}{10} = 0.\overline{0022}_3$ olur ($0022$ bloğu tekrarlanır), dolayısıyla $\tfrac{1}{10} \in C$ olur. $\tfrac12 = 0.111\dots_3$ sayısının yalnızca bu yazılışı vardır ve ilk orta üçte birin içinde yer aldığı için $C$ içinde değildir. @fig:cpt-cantor-tree basamakları bir ağaç olarak gösterir: $C$'nin her noktası, kökten başlayan sonsuz bir yoldur.

::: figure fig:cpt-cantor-tree {fig=n3-cpt-cantor-tree width=0.55}
Cantor kümesinin ilk aşamalarının aralıkları bir ağaç olarak. Her $I_w$ aralığının iki çocuğu vardır: sol üçte biri $I_{w0}$ ve sağ üçte biri $I_{w2}$. Ayrıtlar yeni basamağı taşır. Cantor kümesinin bir noktası, ağaçta aşağı doğru sonsuz bir yoldur ve basamakları yol üzerindeki etiketlerdir.
:::

İkinci madde, $0$ ve $1$'lerden oluşan dizilerin $\{0, 1\}^{\mathbb{N}}$ kümesinden $C$ üzerine birebir örten bir $\varphi$ dönüşümü verir:
$$ \varphi(\sigma) = \sum_{k \ge 1} 2 \sigma_k 3^{-k} . $$ {#eq:cpt-cantor-map}
$\sigma$ ve $\tau$ ilk $n$ teriminde aynıysa, $\varphi(\sigma)$ ve $\varphi(\tau)$, $C_n$'nin aynı aralığında yer alır ve $|\varphi(\sigma) - \varphi(\tau)| \le 3^{-n}$ olur. İlk kez $n$'inci yerde farklılaşırlarsa, iki nokta bir aralığın $I_{w0}$ ve $I_{w2}$ üçte birlerinde yer alır ve aralarındaki uzaklık en az $3^{-n}$ olur. Böylece $C$'nin noktalarından oluşan bir dizi, ancak ve ancak basamak dizileri giderek daha uzun başlangıç kelimelerinde aynı kalıyorsa yakınsar. Bu, @ex:cpt-products örneğindeki kompakt $\{0, 1\}^{\mathbb{N}}$ uzayındaki yakınsamadır.

## Cantor kümesinin özellikleri

::: theorem thm:cpt-cantor-set (Cantor kümesi)
Cantor kümesi $C$ kompakttır, yalıtılmış noktası yoktur, pozitif uzunlukta hiçbir aralık içermez ve sayılamazdır.
:::

::: proof
Her $C_n$, kapalı aralıkların sonlu birleşimidir, dolayısıyla kapalıdır. Kesişim $C$ kapalıdır ve $[0, 1]$ içinde yer alır, bu yüzden @thm:cpt-heine-borel gereğince kompakttır.

$J$, $C$ içinde pozitif uzunlukta bir aralık olsun. Her $n$ için $J$, $C_n$ içinde yer alır. $J$, $C_n$'nin iki aralığıyla birden kesişemez, çünkü o zaman bu aralıkların arasındaki, $C_n$ içinde olmayan boşluğu içerirdi. Dolayısıyla $J$, $C_n$'nin tek bir aralığı içinde yer alır ve uzunluğu en çok $3^{-n}$ olur. Bu her $n$ için geçerlidir ve $J$'nin pozitif uzunluğuyla çelişir.

$x \in C$ olsun ve basamakları $a_k \in \{0, 2\}$ olsun. Her $k$ için $x_k$, $k$'inci yer dışında $x$ ile aynı basamaklara sahip olan sayı olsun; $k$'inci yerde $0$ ile $2$ yer değiştirir. O zaman @prop:cpt-cantor-digits gereğince $x_k \in C$ olur, $x_k \ne x$ ve $|x_k - x| = 2 \cdot 3^{-k}$ olur. Böylece $x$ merkezli her yuvar, $C$'nin $x$'ten farklı noktalarını içerir ve $x$, $C$'nin bir yalıtılmış noktası değildir.

$C$ kümesi, tam $\mathbb{R}$ uzayında kapalıdır, bu yüzden @thm:cmpl-closed-subspace gereğince tamdır. Boş değildir ve yalıtılmış noktası yoktur. @sec:cmpl-nested kısmındaki akıl yürütme gereğince hiçbir dizi $C$'nin bütün noktalarını listeleyemez. Dolayısıyla $C$ sayılamazdır.
:::

Yalıtılmış noktası olmayan kapalı bir kümeye [mükemmel küme]{.idx} denir, yani Cantor kümesi kompakt bir mükemmel kümedir. Hiçbir aralık içermediği için içi boştur (@def:mtop-interior). @exr:cpt-cantor-uncountable, $C$'nin sayılamaz olduğunun ikinci bir ispatını basamaklar ve köşegen yöntemiyle verir.

$C$ kümesi bir bakımdan küçük, başka bir bakımdan büyüktür. $C_n$'nin $2^n$ aralığının toplam uzunluğu $(2/3)^n$'dir ve bu $0$'a yakınsar. Yani $C$, toplam uzunluğu istediğimiz kadar küçük olan sonlu aralık birleşimlerinin içinde yer alır ve Bölüm 13, $C$'nin sıfır ölçülü olduğunu söyler. Öte yandan, $a_k \in \{0, 2\}$ basamaklı $\sum_k a_k 3^{-k}$ sayısını $\sum_k (a_k / 2) 2^{-k}$ sayısına gönderen dönüşüm, $C$'yi $[0, 1]$ üzerine gönderir, çünkü $[0, 1]$'in her sayısının ikili bir yazılışı vardır. Böylece $C$'nin en az $[0, 1]$ kadar noktası vardır. Bölüm 12, bu dönüşümü $[0, 1]$ üzerinde sürekli ve artan bir fonksiyona genişletir: Cantor fonksiyonu.

## Kutuları saymak

$C$, ince bir ölçekte ne kadar büyüktür? $N(s)$, $C$'yi örten ve uzunluğu $s$ olan aralıkların en küçük sayısı olsun. $C_n$'nin $2^n$ aralığı $N(3^{-n}) \le 2^n$ verir. $C_n$'nin aralıkları arasındaki boşlukların uzunluğu en az $3^{-n}$'dir, bu yüzden uzunluğu $3^{-n}$ olan bir aralık $C_n$'nin aralıklarından en çok ikisiyle kesişir. $C_n$'nin her aralığı $C$'nin noktalarını içerir, bu yüzden $C$'yi uzunluğu $3^{-n}$ olan aralıklarla örten bir örtü en az $2^{n-1}$ aralık ister. Böylece şunlar elde edilir:
$$ 2^{n-1} \le N(3^{-n}) \le 2^n , \qquad \frac{\log N(3^{-n})}{\log 3^n} \to \frac{\log 2}{\log 3} \approx 0.6309 . $$ {#eq:cpt-cantor-boxes}
Bir aralık için aynı oran $1$'e yakınsar. Düzlemde kenarı $s$ olan karelerle örtülen bir kare için ise $2$'ye yakınsar. $s \to 0$ iken $\log N(s) / \log(1/s)$ oranının limiti bir kümenin kutu sayma boyutudur ve @exr:cpt-box-dimension, $C$ için bunun $\log 2 / \log 3$ olduğunu ispatlar. Cantor kümesinin boyutu, bir noktanın boyutu ile bir doğrunun boyutu arasındadır.

Go paketi boyutu verilerden tahmin eder. $C_{14}$'ün aralıklarının $2^{14}$ sol ucunu alır ve $n = 4, \dots, 20$ için, bunlardan birini içeren, kenarı $s = 2^{-n}$ olan $[j s, (j + 1) s)$ kutularını sayar. Sayım her nokta için bir satırdır:

```go file=examples/N3/cover/cover.go region=boxes
seen[int64(math.Floor(x/s))] = true
```

Sayılar, kenarı $\tfrac{1}{16}$ olan $10$ kutudan kenarı $2^{-20}$ olan $11\,281$ kutuya kadar artar. $(n \log 2, \log N_n)$ noktalarından geçen en küçük kareler doğrusunun eğimi $0.6295$'tir ve $\log 2 / \log 3$'e yakındır. Kenarı $2^{-n}$ olan kutular yapının üçte birlerine uymaz, bu yüzden sayılar 2'nin tam kuvvetleri değildir, ama eğim yine de boyutu bulur.

## Her kompakt metrik uzay Cantor kümesinden gelir

$\{0, 1\}^{\mathbb{N}}$ uzayının ve dolayısıyla Cantor kümesinin, kompakt metrik uzaylar arasında evrensel bir rolü vardır. Alexandroff ve Hausdorff'un bir teoremi, boş olmayan her kompakt metrik uzay $K$'nin, $C$'den $K$ üzerine giden sürekli bir dönüşümle $C$'nin görüntüsü olduğunu söyler [@kechris1995]. $[0, 1]$ aralığı, yukarıdaki ikili basamaklı dönüşümle bir örnektir. Bölüm 5 metrik uzaylar arasındaki sürekli dönüşümleri inceler ve @exr:cpt-cantor-image ispatın ana hatlarını verir.

::: check chk:cpt-cantor-set
1. $\tfrac14$, $\tfrac{3}{10}$, $\tfrac{5}{9}$ ve $\tfrac{7}{9}$ sayılarından hangileri $C$ içindedir?
2. $C$'nin simetrik olduğunu, yani ancak ve ancak $1 - x \in C$ ise $x \in C$ olduğunu gösterin.
3. $C_{10}$'un kaç aralığı vardır ve toplam uzunlukları nedir?
:::
