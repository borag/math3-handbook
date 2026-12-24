---
title: Polinom ile üstel arasında
source: content/G17-geometric-group-theory/03-growth/09-grow-intermediate.md
source_hash: "4f75ad9c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Milnor 1968'de polinom büyüme ile üstel büyüme arasında bir şey olup olmadığını sordu ve Grigorchuk 1983'te ilk örnekleri buldu [@grigorchuk1985]. Bu kısımda yalnızca Kısım 3.1 ve 3.2 gereklidir.

::: definition def:grow-intermediate (Ara büyüme)
Sonlu üreteçli bir grubun büyümesi üstel altıysa ama polinom değilse, bu grubun büyümesine **ara büyüme** (intermediate growth) denir.
:::

## Bir ağacın dört dönüşümü

İkili ağacın köşeleri $0$ ve $1$ ile yazılan sonlu kelimelerdir. $w$ kelimesinin altında $w0$ ve $w1$ bulunur. Kelimeler kümesinden kendisine dört $a, b, c, d$ dönüşümü tanımlıyoruz. Bunlar boş kelimeyi korur ve her $w$ kelimesi için şunlar geçerlidir:

$$ \begin{aligned} a(0w) &= 1w , & b(0w) &= 0\,a(w) , & c(0w) &= 0\,a(w) , & d(0w) &= 0w , \\ a(1w) &= 0w , & b(1w) &= 1\,c(w) , & c(1w) &= 1\,d(w) , & d(1w) &= 1\,b(w) . \end{aligned} $$ {#eq:grow-four-maps}

Demek ki $a$ ağacın iki yarısının yerlerini değiştirir; $b$, $c$, $d$ ise bir düzey daha aşağıda birbirleriyle tanımlanır (@fig:grow-tree). Kelimelerin uzunluğu üzerinde tümevarımla $a^2 = b^2 = c^2 = d^2 = 1$ olur. Demek ki bu dönüşümler birebir örtendir. Kelimelerin uzunluğunu ve başlangıçlarını korurlar, bu yüzden ağacın otomorfizmalarıdır. Bunların ürettiği $\mathfrak{G}$ grubuna **Grigorchuk grubu** (Grigorchuk's group) denir.

::: figure fig:grow-tree {fig=g17-grow-tree width=1.0}
İkili ağaç üzerinde $\mathfrak{G}$'nin üreteçleri. (a) $a$ iki yarının yerlerini değiştirir. (b) $b$, $c$ ve $d$ sağdaki $1, 11, 111, \dots$ dalını korur. Bir köşedeki harf, dönüşümün bu köşenin altındaki iki yarının yerlerini değiştirdiğini söyler. Dalın sol tarafında $b$'nin örüntüsü $a, a, 1$, $c$'ninki $a, 1, a$ ve $d$'ninki $1, a, a$ olur ve her örüntü tekrar eder.
:::

$\mathrm{St}$, $0$ ve $1$'i koruyan elemanların alt grubu olsun. $\mathrm{St}$'nin bir elemanı $0w$ kelimeleri üzerinde bir $g_0$ dönüşümüyle, $1w$ kelimeleri üzerinde bir $g_1$ dönüşümüyle etki eder. $g = (g_0, g_1)$ yazarız. O zaman çarpımlar her parçada ayrı ayrı alınır ve şunlar geçerlidir:
$$ b = (a, c) , \quad c = (a, d) , \quad d = (1, b) , \quad aba = (c, a) , \quad aca = (d, a) , \quad ada = (b, 1) , $$ {#eq:grow-parts}
çünkü $a$ ile eşlenik alma iki parçanın yerlerini değiştirir. Üreteçlerin bir çarpımı, ancak ve ancak içindeki $a$ harflerinin sayısı çift ise $\mathrm{St}$'nin elemanıdır. Demek ki $\mathrm{St}$'nin indeksi $2$'dir ve $\mathrm{St}$, @eq:grow-parts içindeki altı eleman tarafından üretilir. Dolayısıyla $g_0, g_1 \in \mathfrak{G}$ olur.

$bc = (1, cd)$, $cd = (a, db)$ ve $db = (a, bc)$ çarpımları, düzey üzerinde tümevarımla $bc = d$, $cd = b$ ve $db = c$ olduğunu gösterir. Demek ki $1, b, c, d$ dört elemanlı bir grup oluşturur. Bir kelimede $\{ b, c, d \}$ kümesinden iki komşu harfin yerine bir harf konabilir ya da hiç harf konmayabilir. Demek ki her elemanın, $a$ ile $\{ b, c, d \}$ kümesindeki harflerin dönüşümlü olarak dizildiği bir en kısa kelimesi vardır. Böyle kelimelere *indirgenmiş* deriz. $|g|$ ise $\{ a, b, c, d \}$ kümesine göre uzunluktur.

::: example ex:grow-orders (Üç mertebe)
$(ad)^2 = ada \cdot d = (b, 1)(1, b) = (b, b)$ olur, bu yüzden $ad$'nin mertebesi $4$'tür. O zaman $(ac)^2 = aca \cdot c = (da, ad)$ olur ve $ac$'nin mertebesi $8$'dir. Son olarak $(ab)^2 = aba \cdot b = (ca, ac)$ olur ve $ab$'nin mertebesi $16$'dır.
:::

::: theorem thm:grow-grigorchuk (Grigorchuk grubu)
1. $\mathfrak{G}$ sonsuzdur.
2. $\mathfrak{G}$'nin her elemanının mertebesi $2$'nin bir kuvvetidir.
3. $\mathfrak{G}$ ve $\mathfrak{G} \times \mathfrak{G}$ ortak ölçülebilirdir.
:::

::: proof
*1.* @eq:grow-parts içindeki birinci parçalar $a$, $a$, $1$, $c$, $d$ ve $b$'dir. Demek ki $g \mapsto g_0$, indeksi $2$ olan $\mathrm{St}$ alt grubunu $\mathfrak{G}$ üzerine örten olarak götürür. Sonlu bir grup için bu olanaksızdır.

*2.* $|g|$ üzerinde tümevarım kullanırız. $|g| \leq 1$ için mertebe $1$ ya da $2$'dir. $|g| \geq 2$ olsun ve $g$ için bir en kısa indirgenmiş kelime alalım. Uzunluğu tek ise ilk ve son harflerinin ya her ikisi $a$'dır ya da her ikisi $\{ b, c, d \}$ kümesindedir. İlk harfle eşlenik alma, aynı mertebeden daha kısa bir eleman verir. O hâlde uzunluk $2m$ olsun. Gerekirse $a$ ile eşlenik aldıktan sonra $u_i \in \{ b, c, d \}$ olmak üzere $g = au_1au_2 \cdots au_m$ olur ya da $g$ kısalır.

$m$ çift olsun. O zaman $g = (au_1a)u_2(au_3a)u_4 \cdots$ elemanı $\mathrm{St}$'dedir. $m$ çarpanın her biri her parçaya en çok bir harf verir, bu yüzden $|g_0|, |g_1| \leq m < 2m$ olur. $g$'nin mertebesi, $g_0$ ve $g_1$'in mertebelerinin büyük olanıdır ve bu mertebeler $2$'nin kuvvetleridir.

$m$ tek olsun. O zaman $g^2$, $\mathrm{St}$'dedir ve $au_ia$ ve $u_i$ biçimindeki $2m$ çarpanın çarpımıdır. Her $u_i$ her biçimde bir kez görünür. Demek ki $g^2$'nin parçaları, uzunluğu en çok $2m$ olan kelimelerdir. Bir $u_i = d$ ise, $d = (1, b)$ ve $ada = (b, 1)$ gereğince her parçada bir çarpan $1$'dir. Parçaların uzunlukları $2m$'den küçüktür ve ispat biter. Hiçbir $i$ için $u_i = d$ değilse ama bir $i$ için $u_i = c$ ise, her parça $a$ ile öteki harflerin dönüşümlü olarak dizildiği $2m$ uzunluğunda bir kelimedir ve içinde $d$ görünür. Demek ki bu parça ya $2m$'den kısadır ya da $a$ ile eşlenik alma farkıyla önceki durumun elemanlarından biridir. Her iki durumda mertebesi $2$'nin bir kuvvetidir. Bütün $u_i$'ler $b$ ise $g = (ab)^m$ ve $g^{16} = 1$ olur.

*3.* $B$, $\mathfrak{G}$'nin $b$'nin eşlenikleri tarafından üretilen normal alt grubu olsun. $\mathfrak{G}/B$'de $c = d$ olur, bu yüzden bu grup $a$ ve $d$'nin görüntüleri tarafından üretilir ve $a^2 = d^2 = (ad)^4 = 1$ sağlanır. Grubun en çok $8$ elemanı vardır. $\psi(g) = (g_0, g_1)$, $\mathrm{St}$'den $\mathfrak{G} \times \mathfrak{G}$'ye giden birebir homomorfizma olsun. $h \in \mathfrak{G}$ olsun. $g \mapsto g_1$ de örten olduğundan $g_1 = h$ olan bir $g \in \mathrm{St}$ vardır ve $gdg^{-1} = (1, hbh^{-1})$ olur. Demek ki $\psi(\mathrm{St})$, $1 \times B$'yi ve aynı yolla $B \times 1$'i içerir. $B \times B$ grubunun $\mathfrak{G} \times \mathfrak{G}$ içindeki indeksi en çok $64$'tür. Demek ki $\psi(\mathrm{St})$ sonlu indekslidir ve $\mathfrak{G}$ içinde indeksi $2$ olan $\mathrm{St}$ alt grubuna izomorftur.
:::

Demek ki $\mathfrak{G}$, her elemanının mertebesi sonlu olan, sonlu üreteçli sonsuz bir gruptur.

## Büyüme

$\mathrm{St}$'nin bir elemanının iki parçası vardır ve bunlar birlikte, $1$ farkıyla, elemandan daha uzun değildir. Üç kez ayırırsak bir çarpan kazanırız.

::: lemma lem:grow-contraction (Büzülme)
$g \in \mathfrak{G}$, uzunluğu $3$ olan $8$ tane $v$ kelimesini korusun ve $g_v$, $g$'nin bunların altındaki $8$ parçası olsun. O zaman şu geçerlidir:
$$ \sum_{|v| = 3} |g_v| \leq \frac34 |g| + 7 . $$ {#eq:grow-contraction}
:::

::: proof
$a, b, c, d$ ile yazılan bir $w$ kelimesi için $|w|$ kelimenin uzunluğu, $|w|_b$, $|w|_c$, $|w|_d$ de içindeki $b$, $c$, $d$ harflerinin sayıları olsun. Şunları tanımlayalım:
$$ F_1(w) = |w| - \tfrac12 |w|_d , \qquad F_2(w) = |w| - \tfrac12 |w|_c - \tfrac12 |w|_d . $$
Bir kelimeyi indirgersek bu sayıların hiçbiri büyümez. $uu$ silinirse uzunluk $2$ azalır ve öteki terimler en çok $1$ değişir. $\{ b, c, d \}$ kümesinden iki farklı harf üçüncü harfe dönüşürse uzunluk $1$ azalır ve $\frac12$'li terimler en çok $1$ değişir: en kötü durumda $cd$, $b$ olur.

$w$, $\mathrm{St}$'nin bir elemanı için $\{ b, c, d \}$ kümesinden $m$ harf içeren indirgenmiş bir kelime olsun. O zaman $m \leq \frac12(|w| + 1)$ olur. $w$'yi $u$ ve $aua$ çarpanlarının çarpımı olarak yazalım. $w_0$ ve $w_1$, iki parçanın @eq:grow-parts ile elde edilen, henüz indirgenmemiş kelimeleri olsun. $w$'nin bir $b$ harfi $a, c$ harflerini, bir $c$ harfi $a, d$ harflerini, bir $d$ harfi ise yalnızca $b$'yi verir. Demek ki şunlar geçerlidir:
$$ \begin{aligned} |w_0| + |w_1| &= 2m - |w|_d &&\leq F_1(w) + 1 , \\ F_1(w_0) + F_1(w_1) &= 2m - |w|_d - \tfrac12 |w|_c &&\leq F_2(w) + 1 , \\ F_2(w_0) + F_2(w_1) &= 2m - |w|_d - \tfrac12 |w|_c - \tfrac12 |w|_b = \tfrac32 m - \tfrac12 |w|_d &&\leq \tfrac34 (|w| + 1) . \end{aligned} $$
Şimdi $g$ için bir en kısa indirgenmiş kelimeyle başlayalım. Onu ayıralım, parçaları indirgeyelim ve bunu üç kez yapalım. Birinci düzeydeki $F_2$ değerlerinin toplamı en çok $\frac34(|g| + 1)$'dir. İkinci düzeyin dört kelimesi üzerinden $F_1$ değerlerinin toplamı en çok bu sayı artı $2$'dir. Üçüncü düzeyin sekiz kelimesinin uzunlukları toplamı en çok bu sayı artı $4$'tür. Hepsi birlikte $\frac34|g| + 6\frac34$ eder.
:::

::: theorem thm:grow-intermediate (Grigorchuk grubunun büyümesi)
$\mathfrak{G}$'nin büyümesi ara büyümedir. Daha kesin olarak, $\lim b(n)^{1/n} = 1$ olur ve öyle $\alpha, c > 0$ vardır ki bütün büyük $n$'ler için $b(n) \geq 2^{cn^\alpha}$ olur.
:::

::: proof
*Üst sınır.* $\omega$ büyüme hızı ve $\epsilon > 0$ olsun. Öyle bir $C$ vardır ki bütün $n \geq 0$ için $b(n) \leq C(\omega + \epsilon)^n$ olur. Uzunluğu $3$ olan bütün kelimeleri koruyan elemanlar, sonlu $M$ indeksli bir $\mathrm{St}_3$ alt grubu oluşturur. Bunun sağ yan kümelerinin temsilcilerini seçelim ve $\rho$ bunların en büyük uzunluğu olsun. Her $g \in B(n)$, $h \in \mathrm{St}_3$, $k$ bir temsilci ve $|h| \leq n + \rho$ olmak üzere $g = hk$ biçimindedir. $h$ elemanı $8$ parçasıyla belirlenir. @lem:grow-contraction gereğince bunların $l_1, \dots, l_8$ uzunluklarının toplamı en çok $L = \frac34(n + \rho) + 7$ olur. Uzunluklar için en çok $(L + 1)^8$ seçim vardır ve bunların her biri için parçaların en çok $b(l_1) \cdots b(l_8) \leq C^8 (\omega + \epsilon)^L$ seçimi vardır. Demek ki şu geçerlidir:
$$ b(n) \leq M \, (L + 1)^8 \, C^8 \, (\omega + \epsilon)^L . $$
$n$. dereceden kökü alalım ve $n \to \infty$ olsun. Her $\epsilon > 0$ için $\omega \leq (\omega + \epsilon)^{3/4}$ elde ederiz, bu yüzden $\omega \leq \omega^{3/4}$ olur. $\omega \geq 1$ ile birlikte bu, $\omega = 1$ verir.

*Alt sınır.* @thm:grow-grigorchuk ve @prop:grow-invariant gereğince $\mathfrak{G}$ ve $\mathfrak{G} \times \mathfrak{G}$ gruplarının büyüme tipi aynıdır. $\mathfrak{G} \times \mathfrak{G}$ içinde, $(s, 1)$ ve $(1, s)$ üreteçlerine göre $2n$ yarıçaplı yuvar $B(n) \times B(n)$'yi içerir. Demek ki şunu sağlayan bir $K \geq 2$ tam sayısı vardır:
$$ b(n)^2 \leq K \, b(Kn) \qquad \text{şu değerlerin hepsi için: } n \geq 1 . $$ {#eq:grow-square}
$\beta(n) = b(n)/K$ olsun. O zaman $\beta(Kn) \geq \beta(n)^2$ olur. $\mathfrak{G}$ sonsuz olduğundan $\beta(n_0) \geq 2$ olan bir $n_0$ vardır. Tümevarımla $\beta(K^in_0) \geq 2^{2^i}$ olur. $n \geq n_0$ için $i$, $K^in_0 \leq n < K^{i+1}n_0$ koşulunu sağlayan tam sayı ve $\alpha = \log 2/\log K$ olsun. O zaman $b(n) \geq 2^{2^i}$ ve $2^i = (K^i)^\alpha > (n/(Kn_0))^\alpha$ olur. Bu, $c = (Kn_0)^{-\alpha}$ ile istenen sınırdır. Büyük $n$ için her $Cn^d$'den büyüktür.
:::

@thm:grow-milnor-wolf gereğince ara büyümeli bir grup sanal çözülebilir değildir. @fig:grow-grigorchuk, $\mathfrak{G}$'yi başka iki grupla karşılaştırır.

::: figure fig:grow-grigorchuk {fig=g17-grow-grigorchuk width=1.0}
$1 \leq n \leq 16$ için $\log_2 b(n)$ sayıları. (a) $\log_2 n$'ye göre çizilince bir kuvvet bir doğrudur. $\mathfrak{G}$ ve $L_2$'nin noktaları yukarı doğru bükülür. (b) $n$'ye göre çizilince bir üstel fonksiyon bir doğrudur. $L_2$'nin noktaları eğimi $\log_2 \varphi = 0.694$ olan bir doğruya yaklaşır, $\mathfrak{G}$'nin adımları ise genel olarak küçülür.
:::

## Kelime problemi

@eq:grow-parts, herhangi bir bağıntı listesi olmadan $w = 1$ için hızlı bir test verir.

::: algorithm alg:grow-grigorchuk (Grigorchuk grubunda kelime problemi)
*Girdi:* $a, b, c, d$ ile yazılan bir $w$ kelimesi. *Çıktı:* $\mathfrak{G}$'de $w = 1$ olup olmadığı.

1. $w$'yi indirgeyin. $w$ boşsa evet döndürün. $w$'nin bir harfi varsa ya da içindeki $a$ harflerinin sayısı tekse hayır döndürün.
2. İki parçanın $w_0$ ve $w_1$ kelimelerini hesaplayın. Algoritma her ikisi için evet döndürürse evet döndürün.
:::

Algoritma sona erer, çünkü $|w| \geq 2$ ise her parçanın en çok $\frac12(|w| + 1) < |w|$ harfi vardır. Yaklaşık $\log_2 |w|$ düzey vardır.

```go file=examples/G17/growth/grigorchuk.go region=word
// IsOne says whether the word w in a, b, c, d is 1 in Grigorchuk's group.
func IsOne(w string) bool {
    w = Reduce(w)
    if len(w) < 2 {
        return w == ""
    }
    odd, w0, w1 := Split(w)
    return odd == 0 && IsOne(w0) && IsOne(w1)
}
```

@alg:grow-spheres ile hesaplanan küreler için, normal biçim yerine her elemana bir ad gerekir. Bu ad, bir üçlüye karşılık gelen bir sayıdır: $a$ harflerinin sayısının tek mi çift mi olduğu ve iki parçanın adları. İlk kürelerin $1, 4, 6, 12, 17, 28, 40, 68, 95, 156$ elemanı vardır.

## Bilinenler

Dört sonuç bu bölümün ötesindedir ve bunları ispatsız ifade ediyoruz.

- *$\mathfrak{G}$'nin üssü.* $\lambda_0$, $X^3 - X^2 - 2X - 4$ polinomunun pozitif kökü olsun. O zaman $\frac{\log \log b(n)}{\log n}$, $\frac{\log 2}{\log \lambda_0} = 0.7674$ sayısına $n \to \infty$ iken yakınsar [@erschlerzheng2020]. İspatımız daha küçük bir üs verir ve @exr:grow-square-root bunu $\frac12$ değerine iyileştirir.
- *Boşluk sanısı.* Grigorchuk, büyüme tipi $e^{\sqrt n}$'ninkinden kesin olarak küçük olan bir grubun her zaman polinom büyümeli olup olmadığını sorar [@grigorchuk2014]. Aralık 2026'ya kadar bildiğimiz bir ispat da bir karşı örnek de yoktur.
- *Gromov teoreminin sonlu bir biçimi.* Şu özelliği taşıyan bir $C$ sayısı vardır. Bir $R > \exp(\exp(Cd^C))$ için bir yuvar $b(R) \leq R^d$ koşulunu sağlarsa $G$ sanal nilpotenttir [@shalomtao2010].
- *Yaklaşık gruplar.* Breuillard, Green ve Tao, bir grupta $1 \in E$ olan ve $E \cdot E$'nin, $E$'nin sınırlı sayıda ötelemesiyle örtüldüğü sonlu $E = E^{-1}$ kümelerini betimledi. Sonuçları Gromov teoreminin yeni bir ispatını verir [@breuillardgreentao2012].

::: check chk:grow-intermediate
1. $b(110)$'ı, $a(b(010))$'ı ve $abab$'nin parçalarını hesaplayın.
2. $(ad)^4 = 1$ olduğunu @alg:grow-grigorchuk ile gösterin.
3. $|g_0| + |g_1|$ toplamı $g = b$, $g = d$ ve $g = abab$ için hangi değerleri alır? $1$'den küçük bir çarpan elde etmek için bir kez ayırmak neden yetmez?
:::
