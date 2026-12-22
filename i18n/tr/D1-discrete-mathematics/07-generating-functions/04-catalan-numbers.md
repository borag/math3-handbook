---
title: Catalan sayıları
source: content/D1-discrete-mathematics/07-generating-functions/04-catalan-numbers.md
source_hash: "251ac5cb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Açılıştaki soruya dönüyoruz. Bir ikili ağaç ya boştur ya da bir kök ile birlikte ikili ağaçlardan oluşan sıralı bir $(L, R)$ ikilisidir; bunlar kökün sol ve sağ alt ağacıdır. Ağacın düğümleri, kök ile $L$ ve $R$'nin düğümleridir. @fig:gf-binary-trees içindeki resim üç düğümlü beş ikili ağacı gösterir. Burada sol ile sağ farklıdır: yalnızca sol çocuğu olan bir kök ile yalnızca sağ çocuğu olan bir kök iki farklı ağaçtır.

::: definition def:catalan-number (Catalan sayısı)
$n \ge 0$ için $n$ düğümlü ikili ağaçların sayısına **Catalan sayısı** (Catalan number) denir ve $C_n$ ile gösterilir.
:::

::: lean def:catalan-number
:::

Boş ağaç $C_0 = 1$ verir. $n + 1$ düğümlü bir ağaç; bir kök, belli bir $k$ sayıda düğümlü bir sol alt ağaç ve $n - k$ düğümlü bir sağ alt ağaçtan oluşur. $k$ üzerinden toplama ilkesi ve çarpma ilkesiyle şunu buluruz:
$$ C_{n+1} = \sum_{k=0}^{n} C_k C_{n-k} = C_0 C_n + C_1 C_{n-1} + \dots + C_n C_0 \qquad (n \ge 0) . $$ {#eq:gf-catalan-rule}
Bu kuraldan $C_1 = 1$, $C_2 = 2$, $C_3 = 5$, $C_4 = 14$, $C_5 = 42$ ve $C_6 = 132$ bulunur. @eq:gf-catalan-rule içindeki sağ taraf, dizinin kendisiyle konvolüsyonudur. Bu yüzden @eq:gf-convolution kuralı üreteç fonksiyon için bir denkleme dönüştürür.

::: proposition prop:gf-catalan-equation (Catalan serisinin denklemi)
$C(x) = \sum_{n \ge 0} C_n x^n$ üreteç fonksiyonu şu denklemi sağlar:
$$ C(x) = 1 + x \, C(x)^2 . $$ {#eq:gf-catalan-equation}
:::

::: proof
@eq:gf-convolution gereğince $C(x)^2$ içindeki $x^n$'nin katsayısı $\sum_{k=0}^n C_k C_{n-k} = C_{n+1}$ olur. Yani her $n \ge 0$ için $x C(x)^2$ içindeki $x^{n+1}$'in katsayısı $C_{n+1}$'dir ve bu serinin sabit terimi 0'dır. 1 eklemek $C_0 = 1$ sabit terimini verir.
:::

::: lean prop:gf-catalan-equation
:::

## Formül

Seriler yerine sayılar olsaydı, ikinci dereceden denklemin kök formülü @eq:gf-catalan-equation denklemini $C = \frac{1 - \sqrt{1 - 4x}}{2x}$ diye çözerdi. Bu bölümde serilerin karekökleri yok, ama formülün arkasındaki fikir yine işe yarar. Kök formülü tam kareye tamamlamadan çıkar, sonraki ispat da.

::: theorem thm:catalan-formula (Catalan formülü)
Her $n \ge 0$ için şu eşitlik geçerlidir:
$$ C_n = \frac{1}{n + 1} \binom{2n}{n} = \frac{(2n)!}{n! \, (n + 1)!} . $$ {#eq:gf-catalan-formula}
:::

::: proof
$D(x) = 1 - 2x C(x) = \sum_{n \ge 0} d_n x^n$ olsun. O zaman $d_0 = 1$ ve $n \ge 1$ için $d_n = -2 C_{n-1}$ olur. @eq:gf-catalan-equation gereğince $x C(x)^2 = C(x) - 1$ olduğundan şunu buluruz:
$$ D(x)^2 = 1 - 4x C(x) + 4x \cdot x C(x)^2 = 1 - 4x C(x) + 4x (C(x) - 1) = 1 - 4x . $$
@prop:gf-derivative ile türev alın: $2 D(x) D'(x) = -4$. $D(x)$ ile çarpın ve $D(x)^2 = 1 - 4x$ eşitliğini kullanın:
$$ (1 - 4x) D'(x) = -2 D(x) . $$
$x^n$'nin katsayılarını karşılaştırın: $(n + 1) d_{n+1} - 4n \, d_n = -2 d_n$, yani şu eşitlik geçerlidir:
$$ (n + 1) \, d_{n+1} = (4n - 2) \, d_n \qquad (n \ge 0) . $$
$n \ge 1$ için $d_{n+1} = -2C_n$ ve $d_n = -2 C_{n-1}$ yazın ve $-2$'ye bölün:
$$ C_n = \frac{4n - 2}{n + 1} \, C_{n-1} \qquad (n \ge 1) . $$ {#eq:gf-catalan-ratio}
Şimdi @eq:gf-catalan-formula formülünü $n$ üzerinden tümevarımla ispatlayalım. $n = 0$ için iki taraf da 1'dir. $n \ge 1$ olsun ve formül $n - 1$ için geçerli olsun. Pay ile paydayı $n$ ile çarparak şunu buluruz:
$$ C_n = \frac{2(2n - 1)}{n + 1} \cdot \frac{(2n - 2)!}{(n - 1)! \, n!} = \frac{2n (2n - 1) (2n - 2)!}{n (n - 1)! \cdot (n + 1) n!} = \frac{(2n)!}{n! \, (n + 1)!} , $$
:::

::: lean thm:catalan-formula
:::

@eq:gf-catalan-ratio kuralı hızlı bir hesap yoludur: $C_7 = \frac{26}{8} \cdot 132 = 429$ ve $C_8 = \frac{30}{9} \cdot 429 = 1430$. Kural büyümeyi de gösterir. $\frac{4n - 2}{n + 1}$ çarpanı 4'ten küçüktür ve 4'e yakınsar. Bu yüzden $C_n$ her adımda yaklaşık 4 katına çıkar, yani $4^n$'den biraz daha yavaş büyür. Dikkatli bir tahmin $C_n \approx 4^n / (n^{3/2} \sqrt{\pi})$ verir.

## Dyck yolları

Catalan sayıları başka birçok aileyi de sayar ve @eq:gf-catalan-rule kuralı ortak noktadır. $2n$ uzunluklu bir Dyck yolu, düzlemde $(0, 0)$ noktasından $(2n, 0)$ noktasına, $U = (1, 1)$ ve $D = (1, -1)$ adımlarıyla giden ve yatay eksenin altına hiç inmeyen bir yoldur. Onu $U$ ve $D$ harflerinden oluşan bir kelime olarak yazarız. $n$ tane $U$ ve $n$ tane $D$ harfi olan bir kelime, ancak ve ancak her baş parçasında en az $D$ harfi kadar $U$ harfi varsa bir Dyck yoludur. @fig:gf-dyck içindeki resim, 6 uzunluklu beş Dyck yolunu gösterir.

::: figure fig:gf-dyck {fig=d1-dyck-paths width=0.95}
Eksenin altına hiç inmeyen yukarı ve aşağı adımlarla 6 uzunluklu beş Dyck yolu. Her yolun altında, $U$ ve $D$ harfleriyle yazılmış kelimesi vardır.
:::

::: proposition prop:gf-dyck-count (Dyck yollarını saymak)
Her $n \ge 0$ için $2n$ uzunluklu Dyck yollarının sayısı $C_n$'dir.
:::

::: proof
$c_n$, $2n$ uzunluklu Dyck yollarının sayısı olsun. Boş yol için $c_0 = 1$ olur. $2n + 2$ uzunluklu bir $P$ yolu $U$ ile başlar. $P$'nin başlangıçtan sonra eksene ilk döndüğü nokta $(2k + 2, 0)$ olsun. O zaman $P = U P_1 D P_2$ olur. Burada $P_1$, ilk adım ile bu dönüş arasındaki bir birim yukarı kaldırılmış parça, $P_2$ ise geri kalandır. $P_1$, sonundan önce eksene değmediği için $2k$ uzunluklu bir Dyck yoludur, $P_2$ ise $2(n - k)$ uzunluklu bir Dyck yoludur. Tersine, her $k$ seçimi ile $P_1$ ve $P_2$ seçimi, ilk dönüşü $(2k + 2, 0)$ noktasında olan $2n + 2$ uzunluklu bir $U P_1 D P_2$ yolu verir. Böylece $c_{n+1} = \sum_{k=0}^{n} c_k c_{n-k}$ olur. Bu, aynı $c_0 = C_0$ başlangıcıyla @eq:gf-catalan-rule kuralıdır; dolayısıyla güçlü tümevarımla her $n$ için $c_n = C_n$ bulunur.
:::

::: lean prop:gf-dyck-count
:::

Kafes yolları, hiç üreteç fonksiyon kullanmadan Catalan formülünün ikinci bir ispatını verir.

::: proof (@thm:catalan-formula teoreminin ikinci ispatı)
Her $U$ adımını doğuya bir adıma, her $D$ adımını kuzeye bir adıma çevirin. Her türden $n$ harfi olan bir kelime, $(0, 0)$ noktasından $(n, n)$ noktasına bir kafes yolu olur (@def:lattice-path). Kelimenin $u$ tane $U$ ve $d$ tane $D$ harfi olan bir baş parçası $(u, d)$ noktasında biter. Yani kelime, ancak ve ancak kafes yolu $y = x$ köşegeninin üstüne hiç çıkmadığında bir Dyck yoludur. $m = n$ ile @cor:bin-paths-below gereğince bu tür $\binom{2n}{n} - \binom{2n}{n-1} = \frac{1}{n+1}\binom{2n}{n}$ yol vardır. @prop:gf-dyck-count gereğince bu sayı $C_n$'dir.
:::

## Parantezlemeler ve üçgenlemeler

@prop:gf-dyck-count ispatı, Dyck yollarını ikili ağaçlarla eşleştirir. Boş ağacı boş kelimeye, $L$ ve $R$ alt ağaçlı bir ağacı ise şu kelimeye gönderin:
$$ w(T) = U \, w(L) \, D \, w(R) . $$
Düğüm sayısı üzerinden tümevarımla, $w$ fonksiyonu $n$ düğümlü ikili ağaçlardan $2n$ uzunluklu Dyck yollarına birebir örten bir fonksiyondur. Yukarıdaki $U P_1 D P_2$ ayrışımı onun tersidir. Aynı ağaçlarda üçüncü bir aile gizlidir. $n$ düğümlü bir $T$ ikili ağacının her boş yerine bir yaprak asın. Boş yerleri tümevarımla sayın: boş ağacın bir tane vardır, bir kök ise $L$ ve $R$'nin boş yerlerini ekler. Yani $n + 1$ yaprak vardır ve onlara soldan sağa $a, b, c, \dots$ adını veririz. Şimdi ağacı bir parantezleme olarak okuyun: bir yaprak kendi adıdır, bir düğüm ise sol kısmı $X$ ile sağ kısmı $Y$'nin parantezli çarpımı $(X Y)$'dir. @fig:gf-bijections içindeki resim, bir ağaç için üç nesneyi gösterir.

::: figure fig:gf-bijections {fig=d1-catalan-bijections width=0.9}
Üç düğümlü bir ikili ağaç, Dyck yolu $UUDDUD$ ve parantezlemesi $((ab)(cd))$. $a$, $b$, $c$ ve $d$ adlı dört küçük yaprak, ağacın boş yerlerinde soldan sağa dizilir.
:::

Böylece $C_n$, $n + 1$ çarpanlı bir $a_0 a_1 \cdots a_n$ çarpımına, her parantez çifti iki çarpanın çarpımını içerecek biçimde parantez koymanın yollarını sayar. $abcd$ için bunlar $(((ab)c)d)$, $((a(bc))d)$, $((ab)(cd))$, $(a((bc)d))$ ve $(a(b(cd)))$ parantezlemeleridir. Her parantezleme, bir bilgisayara $n$ çarpmayı hangi sırayla yapacağını söyler.

::: proposition prop:gf-triangulations (Bir çokgenin üçgenlemeleri)
Her $n \ge 1$ için $n + 2$ köşeli bir dışbükey çokgen, birbirini kesmeyen köşegenlerle tam olarak $C_n$ yoldan üçgenlere ayrılabilir.
:::

::: proof
$t_n$, köşeleri sırayla $0, 1, \dots, n + 1$ olan bir dışbükey çokgenin bu tür üçgenlemelerinin sayısı olsun. İki köşeli çokgen, yani bir doğru parçası için $t_0 = 1$ alın. Bir üçgenlemede $0$ ile $n + 1$ arasındaki kenar tek bir üçgende yer alır. Bu üçgenin üçüncü köşesi $k$, $1, \dots, n$ değerlerinden biridir. Üçgen çokgeni, köşeleri $0, \dots, k$ olan çokgene ve köşeleri $k, \dots, n + 1$ olan çokgene ayırır. Bunların $k + 1$ ve $n - k + 2$ köşesi vardır ve üçgenlemenin geri kalanı her birinin bir üçgenlemesidir. Böylece $t_n = \sum_{k=1}^{n} t_{k-1} t_{n-k}$ olur. Bu, indisi bir kaydırılmış @eq:gf-catalan-rule kuralıdır. $t_0 = 1$ olduğundan güçlü tümevarımla $t_n = C_n$ bulunur. @fig:gf-triangulations içindeki resim $n = 4$ durumunu gösterir.
:::

::: lean prop:gf-triangulations
:::

::: figure fig:gf-triangulations {fig=d1-triangulations width=0.95}
Dışbükey bir altıgenin on dört üçgenlemesi. Her birinde üç köşegen ve dört üçgen vardır. Altıgenin $n + 2 = 6$ köşesi vardır ve $C_4 = 14$'tür.
:::

Bu kısımdaki üç ispat aynı kalıbı kullandı: bir nesneyi doğal bir yerinden aynı ailenin daha küçük iki nesnesine ayırmak. Bu kalıp her zaman @eq:gf-catalan-rule kuralını verir ve geri kalanı üreteç fonksiyon halleder. [@stanley2015], Catalan sayılarının saydığı iki yüzden fazla aileyi listeler.

::: check chk:gf-catalan
1. @eq:gf-catalan-ratio ile $C_8 = 1430$ değerinden $C_9$'u hesaplayın.
2. Dyck yolu $UDUDUD$ olan ikili ağacı bulun.
3. $abcd$ çarpımının 5 parantezlemesini yeniden listeleyin ve kökünün yalnızca bir sağ çocuğu, onun da yalnızca bir sağ çocuğu olan ağacın parantezlemesini bulun.
:::
