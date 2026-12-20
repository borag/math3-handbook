---
title: Üreteçler üzerinde bağımsızlık testi
source: content/P3-probability-theory/03-independence-zero-one/01-indep-generators.md
source_hash: "bd04e5a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

P1'de iki rastgele değişken, birincisi hakkındaki her olay ikincisi hakkındaki her olaydan bağımsız olduğunda bağımsızdır. Sonlu bir uzayda bu, sayarak kontrol edilebilir. Genel bir uzayda kontrol edilecek çok fazla olay vardır ve bu kısım küçük bir olay ailesinin yeterli olduğunu gösterir.

::: example ex:indep-two-dice (İki zar, bütün olay ikilileri)
İki hilesiz zar atın. Değerleri $X$ ve $Y$ olsun ve $36$ eş olasılıklı $(x, y)$ sonucunu alın. $X$ hakkındaki bir olay, $\{1, \ldots, 6\}$ kümesinin bir $a$ alt kümesi için $\{X \in a\}$ biçimindedir, yani bunlardan $2^6 = 64$ tane vardır. Aynı şekilde $Y$ hakkında da $64$ olay vardır. Program, $X$ hakkındaki bir olayla $Y$ hakkındaki bir olaydan oluşan ve $\mathbb{P}(A \cap B) = \mathbb{P}(A) \, \mathbb{P}(B)$ eşitliğini sağlayan $(A, B)$ ikililerini sayar. $4096$ ikilinin hepsinin bu eşitliği sağladığını bulur.

$X + Y$ toplamı $2$ ile $12$ arasındaki değerleri alır, yani onun hakkında $2^{11} = 2048$ olay vardır. $X$ hakkındaki bir olayla $X + Y$ hakkındaki bir olaydan oluşan $64 \cdot 2048 = 131072$ ikiliden yalnızca 26320 tanesi eşitliği sağlar. Bunların arasında olaylardan birinin $\varnothing$ ya da $\Omega$ olduğu ikililer de vardır, çünkü onlar her zaman eşitliği sağlar. İki aile bağımsız değildir: $\mathbb{P}(X = 6, X + Y = 2) = 0$ iken $\mathbb{P}(X = 6) \, \mathbb{P}(X + Y = 2) = \frac16 \cdot \frac1{36}$.

Şimdi yalnızca $i = 1, \ldots, 6$ için $6$ tane $\{X \le i\}$ olayını ve $6$ tane $\{Y \le j\}$ olayını alın. Bu $36$ ikili için kontrol tek satırdır: $\mathbb{P}(X \le i, Y \le j) = \frac{ij}{36} = \frac{i}{6} \cdot \frac{j}{6}$. Bu kısmın teoremi, bu $36$ ikilinin $4096$ ikilinin hepsini zaten verdiğini söyler.
:::

```go file=examples/P3/zeroone/zeroone.go region=dice
for a := 0; a < 64; a++ {
    for b := 0; b < 64; b++ {
        na, nb, nab := 0, 0, 0 // counts out of 36
        for x := range 6 {
            for y := range 6 {
                inA, inB := a>>x&1 == 1, b>>y&1 == 1
                if inA {
                    na++
                }
                if inB {
                    nb++
                }
                if inA && inB {
                    nab++
                }
            }
        }
        total++
        if 36*nab == na*nb { // P(A ∩ B) = P(A) P(B), times 36^2
            indep++
        }
    }
}
```

@fig:indep-generators içindeki resim, çarpım kuralını sağlayan bir olayı $36$ sonuç üzerinde ve bir π-sistemi oluşturan $\{X \le i\} \cap \{Y \le j\}$ dikdörtgenlerini gösterir.

::: figure fig:indep-generators {fig=p3-indep-generators width=1.0 panels=2}
İki zarın $36$ sonucu. (a) $\{X \in \{2, 5\}\} \cap \{Y \in \{1, 3, 4\}\}$ olayı $6$ hücre içerir ve $\frac{6}{36} = \frac26 \cdot \frac36$. (b) $(i, j) = (2, 2)$, $(4, 3)$ ve $(6, 5)$ için $\{X \le i\} \cap \{Y \le j\}$ dikdörtgenleri. İkisinin kesişimi yine bunlardan biridir, bu yüzden bir π-sistemi oluştururlar ve olasılıkları $\frac{i}{6} \cdot \frac{j}{6}$'dır.
:::

## Bağımsız σ-cebirler

Bölüm 1, her $X$ rastgele elemanına, $X$ hakkındaki olayların $\sigma(X)$ σ-cebirini bağladı (@def:pspace-generated). Bağımsızlık bu σ-cebirlerin bir özelliğidir ve tanım, P1'deki olaylar için verilen tanımın her σ-cebirden bir olay alınarak uygulanmasıdır.

::: definition def:indep-sigma-algebras (Bağımsız σ-cebirler)
$(\Omega, \mathcal{F}, \mathbb{P})$ bir olasılık uzayı olsun ve $(\mathcal{F}_i)_{i \in I}$, $\mathcal{F}$'nin alt σ-cebirlerinden oluşan bir aile olsun. Her sonlu $J \subseteq I$ kümesi ve $j \in J$ için her $A_j \in \mathcal{F}_j$ olay seçimi için şu eşitlik sağlanıyorsa aileye **bağımsız σ-cebirler** (independent σ-algebras) ailesi denir:
$$ \mathbb{P}\Big( \bigcap_{j \in J} A_j \Big) = \prod_{j \in J} \mathbb{P}(A_j) . $$ {#eq:indep-product-rule}
$\sigma(X_i)$ σ-cebirleri bağımsız olduğunda $(X_i)_{i \in I}$ rastgele elemanları bağımsızdır. Her biri $\mathcal{F}$'nin bir alt kümesi olan $(\mathcal{C}_i)_{i \in I}$ olay sınıfları, her sonlu $J$ ve her $A_j \in \mathcal{C}_j$ seçimi için @eq:indep-product-rule sağlandığında bağımsızdır.
:::

Rastgele değişkenler için bu, P1'deki @def:independent-random-variables tanımında verilen [[independent-random-variables|bağımsız rastgele değişkenler]] tanımıdır, çünkü $\sigma(X)$, Borel kümeleri $B$ için $\{X \in B\}$ olaylarının ailesidir. Olaylar için, @prop:cp-independent-complements gereğince $A_1, A_2, \ldots$ olayları, ancak ve ancak $\{\varnothing, A_i, A_i^c, \Omega\}$ σ-cebirleri bağımsız olduğunda @def:mutually-independent anlamında karşılıklı bağımsızdır. $I$ indeks kümesi sonsuz olabilir, ama her koşul yalnızca sonlu sayıda olayı içerir.

## Bir π-sistemi yeterlidir

@ex:indep-two-dice örneğindeki dikdörtgenler bir π-sistemi oluşturur: ikisinin kesişimi yine bunlardan biridir. Bölüm 1, bir olasılığın, σ-cebiri üreten bir π-sistemi üzerindeki değerleriyle belirlendiğini gösterdi (@thm:pspace-law-unique). Aynı argüman, N6'daki π-λ teoremiyle (@thm:salg-pi-lambda) birlikte, bağımsızlığın bir π-sistemi üzerinde belirlendiğini ispatlar.

::: theorem thm:indep-pi-system (Bağımsızlık π-sistemleri üzerinde kontrol edilir)
$(\mathcal{P}_i)_{i \in I}$, her biri bir π-sistemi olan olay sınıfları olsun. $\mathcal{P}_i$ sınıfları bağımsızsa $\sigma(\mathcal{P}_i)$ σ-cebirleri de bağımsızdır.
:::

::: proof
Sonlu bir $J \subseteq I$ kümesi seçin. $A_j \in \sigma(\mathcal{P}_j)$, $j \in J$ için @eq:indep-product-rule eşitliğini göstereceğiz ve $\mathcal{P}_j$ sınıflarını σ-cebirleriyle birer birer değiştireceğiz.

$j_0 \in J$ ve $j \in J \setminus \{j_0\}$ için $A_j \in \mathcal{P}_j$ olaylarını seçin ve $C = \bigcap_{j \ne j_0} A_j$ alın. $\mathcal{D}$, $\mathbb{P}(A \cap C) = \mathbb{P}(A) \prod_{j \ne j_0} \mathbb{P}(A_j)$ eşitliğini sağlayan $A$ olaylarının sınıfı olsun. O zaman:

1. $\Omega \in \mathcal{D}$, çünkü $j \in J \setminus \{j_0\}$ olan $\mathcal{P}_j$ sınıfları, daha küçük bir sonlu aile olarak @eq:indep-product-rule eşitliğini sağlar;
2. $A \in \mathcal{D}$ ise $\mathbb{P}(A^c \cap C) = \mathbb{P}(C) - \mathbb{P}(A \cap C)$ olur ve Adım 1 $\mathbb{P}(C) = \prod_{j \ne j_0} \mathbb{P}(A_j)$ verir, bu yüzden $A^c \in \mathcal{D}$;
3. $A_1, A_2, \ldots$ ayrık ve $\mathcal{D}$ içindeyse iki tarafta da sayılabilir toplamsallık gereğince $A = \bigcup_n A_n \in \mathcal{D}$ olur.

Demek ki $\mathcal{D}$ bir Dynkin sistemi, yani λ-sistemidir (@def:salg-dynkin). Varsayım gereğince $\mathcal{P}_{j_0}$ π-sistemini içerir. π-λ teoremi gereğince $\mathcal{D}$, $\sigma(\mathcal{P}_{j_0})$'ı içerir.

Böylece $\sigma(\mathcal{P}_{j_0})$ ve $j \ne j_0$ için $\mathcal{P}_j$ sınıfları bağımsızdır. Her sınıf hâlâ bir π-sistemidir, bu yüzden aynı adım $J$'nin bir sonraki indeksine uygulanır. $|J|$ adım sonra her $\mathcal{P}_j$, $\sigma(\mathcal{P}_j)$ ile değiştirilmiş olur.
:::

Varsayım yalnızca $J$ ailesinin tamamı için değil, her sonlu alt aile için gereklidir. İspatın Adım 1'inde daha küçük aile $\Omega \in \mathcal{D}$ sonucunu verir. $\Omega$ her $\mathcal{P}_i$ içinde yer alıyorsa, dikdörtgenlerde olduğu gibi, tüm aile için koşul daha küçük ailelerin koşullarını içerir.

$\{X \le x\}$, $x \in \mathbb{R}$ olayları, $\sigma(X)$'i üreten bir π-sistemi oluşturur. Böylece teorem, P1'deki dağılım fonksiyonları cinsinden bağımsızlık ölçütünü verir (@exr:indep-joint-cdf): $X_1, \ldots, X_n$ gerçek rastgele değişkenleri, ancak ve ancak şu eşitlik sağlanıyorsa bağımsızdır:
$$ \mathbb{P}(X_1 \le x_1, \ldots, X_n \le x_n) = \prod_{k=1}^{n} \mathbb{P}(X_k \le x_k) \quad \text{şu değerlerin hepsi için: } x_1, \ldots, x_n \in \mathbb{R} . $$
Bölüm 1'deki madenî para atışları için $\{X_1 = b_1, \ldots, X_n = b_n\}$ silindirlerinin olasılığı $2^{-n}$'dir, bu yüzden $\mathbb{P}(X_1 = b_1, \ldots, X_n = b_n) = \prod_{i \le n} \mathbb{P}(X_i = b_i)$. $J \subseteq \{1, \ldots, n\}$ alt ailesi için $J$ dışındaki koordinatların değerleri üzerinden toplarsanız çarpım kuralı $J$ için de sağlanır. Her $\{\varnothing, \{X_i = 0\}, \{X_i = 1\}, \Omega\}$ sınıfı, $\sigma(X_i)$'i üreten bir π-sistemidir. Böylece teorem gereğince @prop:pspace-three-models önermesindeki üç modelin atışları bağımsızdır.

## Bağımsız bir ailenin blokları

Bağımsız bir dizi, P1'deki maymun örneğinde olduğu gibi bloklara bölünebilir (@ex:cp-monkey). Her blok bir σ-cebir verir. Sonraki teorem bu σ-cebirlerin yine bağımsız olduğunu söyler. Bu bölümdeki hemen her ispatta kullanılır.

@fig:indep-grouping içindeki resim, on iki değişken için böyle blokları gösterir.

::: figure fig:indep-grouping {fig=p3-indep-grouping width=1.0}
Bağımsız bir dizinin $X_1, \ldots, X_{12}$ değişkenleri, $\{1, 2, 3\}$, $\{4, 5\}$, $\{6, \ldots, 9\}$ ve $\{10, 11, 12\}$ bloklarına bölünmüş. Her blok bir σ-cebir üretir. @thm:indep-grouping gereğince bu dört σ-cebir bağımsızdır.
:::

::: theorem thm:indep-grouping (Gruplama lemması)
$(\mathcal{F}_i)_{i \in I}$ bağımsız σ-cebirler olsun ve $(I_k)_{k \in K}$, $I$'nın ayrık alt kümeleri olsun. $\mathcal{G}_k = \sigma\big(\bigcup_{i \in I_k} \mathcal{F}_i\big)$ alın. O zaman $(\mathcal{G}_k)_{k \in K}$ σ-cebirleri bağımsızdır.
:::

::: proof
$\mathcal{P}_k$, $I_k$ içindeki farklı $i_1, \ldots, i_m$ indeksleri ve $A_{i_l} \in \mathcal{F}_{i_l}$ için $A_{i_1} \cap \cdots \cap A_{i_m}$ sonlu kesişimlerinin sınıfı olsun. Böyle iki kümenin kesişimi, aynı indeksli kümeler birleştirildikten sonra yine böyle bir kümedir, çünkü her $\mathcal{F}_i$ kesişim altında kapalıdır. Demek ki $\mathcal{P}_k$ bir π-sistemidir ve $i \in I_k$ olan her $\mathcal{F}_i$'yi içerdiği için $\mathcal{G}_k$'yı üretir.

Sonlu bir $L \subseteq K$ kümesi ve her $k \in L$ için bir $B_k \in \mathcal{P}_k$ kümesi alın. Her $B_k$, $i \in I_k$ olan farklı $\mathcal{F}_i$'lerden gelen olayların bir kesişimidir ve $I_k$ blokları ayrıktır. Böylece bu olayların hepsi farklı σ-cebirlerden gelir ve $\mathcal{F}_i$'ler için @eq:indep-product-rule şunu verir:
$$ \mathbb{P}\Big( \bigcap_{k \in L} B_k \Big) = \prod_{k \in L} \prod_{l} \mathbb{P}(A_{i_l}) = \prod_{k \in L} \mathbb{P}(B_k) . $$
Demek ki $\mathcal{P}_k$ sınıfları bağımsızdır ve @thm:indep-pi-system ispatı tamamlar.
:::

Bir bloğun fonksiyonu, bloğun σ-cebiri için ölçülebilirdir. Bu yüzden bağımsız bir $X_1, X_2, \ldots$ dizisi için $X_1 + X_2 + X_3$, $\max(X_4, X_5)$ ve $\limsup_n X_n$ değişkenleri bağımsızdır, çünkü $\{1, 2, 3\}$, $\{4, 5\}$ ve $\{6, 7, \ldots\}$ ayrık bloklarını kullanırlar. Son değişken sonsuz bloğa ihtiyaç duyar: $\limsup_n X_n$, $X_1, \ldots, X_5$'e bağlı değildir ve $\sigma(X_6, X_7, \ldots)$ için ölçülebilirdir.

::: pitfall pit:indep-overlap (Bloklar ayrık olmalıdır)
$\{1, 2\}$ ve $\{2, 3\}$ blokları $2$ yerini paylaşır ve gruplama lemması onlar hakkında bir şey söylemez. $B_1, B_2, B_3$ adil bitleri için $B_1 + B_2$ ve $B_2 + B_3$ toplamları bağımsız değildir: $\mathbb{P}(B_1 + B_2 = 2, B_2 + B_3 = 0) = 0$ iken her çarpan $\frac14$'tür. @sec:indep-borel-cantelli kısmındaki seri olayları bu biçimde örtüşür ve ispatları örtüşmeleri ele almalıdır.
:::

::: check chk:indep-generators
1. İki zarda $\{X \text{ çifttir}\}$ ve $\{X + Y = 7\}$ olayları bağımsız mıdır? $\sigma(X)$ ve $\sigma(\mathbf{1}\{X + Y = 7\})$ σ-cebirleri bağımsız mıdır?
2. @thm:indep-pi-system neden her $\mathcal{P}_i$'nin bir π-sistemi olmasını ister? Kendileri bağımsız olduğu hâlde σ-cebirleri bağımsız olmayan iki sınıf verin. İpucu: P1'deki XOR örneğinin üç olayını kullanın.
3. Bağımsız bir $X_1, X_2, \ldots$ dizisi için, iki seri de yakınsıyorsa $\sum_{n \ge 1} X_{2n}$ ve $\sum_{n \ge 1} X_{2n - 1}$ bağımsız mıdır?
:::
