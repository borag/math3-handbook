---
title: Genel eşlenik funktör teoremi
source: content/F6-category-theory/07-adjoint-functor-theorems/03-aft-general.md
source_hash: "b6030b96"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım önceki iki kısmı bir araya getirir. $X$ noktasındaki bir sol eşlenik, $X$ ve $G$ ile kurulan bir kategorinin başlangıç nesnesidir. $G$ limitleri koruduğunda bu kategori tamdır ve çözüm kümesi koşulu ona bir zayıf başlangıç kümesi verir.

## Virgül kategorileri

::: definition def:aft-comma (Virgül kategorisi)
$G \colon \mathcal{D} \to \mathcal{C}$ bir funktör, $X$ de $\mathcal{C}$'nin bir nesnesi olsun. $(X \downarrow G)$ **virgül kategorisi** (comma category) şöyle tanımlanır: nesneleri, $\mathcal{D}$'nin bir $A$ nesnesi ile bir $a \colon X \to G(A)$ morfizmasından oluşan $(A, a)$ ikilileridir. Bir $(A, a) \to (B, b)$ morfizması, $G(h) \circ a = b$ olacak biçimde $\mathcal{D}$'nin bir $h \colon A \to B$ morfizmasıdır. Bileşkeler ve birimler $\mathcal{D}$'dekilerdir.
:::

::: lean def:aft-comma
:::

$(A, a) \mapsto A$ funktörü, $(X \downarrow G)$'den $\mathcal{D}$'ye giden unutkan funktördür. $(A, a)$'dan $(B, b)$'ye giden morfizmaların hom-kümesi $\mathcal{D}(A, B)$'nin bir alt kümesidir, bu yüzden $(X \downarrow G)$ yerel olarak küçüktür. $\mathcal{C} = \mathsf{Set}$ ve $X = \{\ast\}$ olduğunda, bir $\{\ast\} \to G(A)$ morfizması $G(A)$'nın bir elemanıdır. O zaman $(\{\ast\} \downarrow G)$, @def:yon-elements içindeki $\operatorname{el}(G)$ elemanlar kategorisidir. Genel olarak $(X \downarrow G) = \operatorname{el}(\mathcal{C}(X, G(-)))$ olur. Üç örnek şöyledir.

1. $U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktör olsun ve $S$ bir küme olsun. $(S \downarrow U)$'nun bir nesnesi, bir $f \colon S \to H$ fonksiyonuyla birlikte bir $H$ grubudur. Bir morfizma ise $S$'den çıkan fonksiyonlarla değişmeli bir homomorfizmadır.
2. $G \colon Q \to P$, kısmi sıralı kümeler arasında funktör olarak görülen bir monoton fonksiyon olsun. $x \in P$ için $(x \downarrow G)$ virgül kategorisi, $Q$'nun sıralamasıyla $\{ y \in Q : x \le G(y) \}$ kümesidir.
3. $I \colon \mathsf{CHaus} \to \mathsf{Top}$, kompakt Hausdorff uzaylarının tam alt kategorisinin içerme funktörü, $X$ de bir uzay olsun. $(X \downarrow I)$'nın bir nesnesi, bir $X \to K$ sürekli dönüşümüyle birlikte bir $K$ kompakt Hausdorff uzayıdır.

::: lemma lem:aft-comma-initial (Evrensel oklar başlangıç nesneleridir)
Bir $(A, \eta)$ ikilisi, ancak ve ancak $(X \downarrow G)$'nin bir başlangıç nesnesi ise $X$'ten $G$'ye bir evrensel oktur. Dolayısıyla $G$'nin bir sol eşleniği, ancak ve ancak $\mathcal{C}$'nin her $X$ nesnesi için $(X \downarrow G)$'nin bir başlangıç nesnesi varsa vardır.
:::

::: proof
@def:adj-universal-arrow gereğince $(A, \eta)$, ancak ve ancak $(X \downarrow G)$'nin her $(Y, f)$ nesnesi için $G(h) \circ \eta = f$ koşulunu sağlayan tek bir $h \colon A \to Y$ varsa evrenseldir. Bu $h$'ler $(A, \eta) \to (Y, f)$ morfizmalarıdır, yani bu, $(A, \eta)$'nın başlangıç nesnesi olduğunu söyler. İkinci ifade @thm:adj-universal-arrows ile çıkar.
:::

::: lean lem:aft-comma-initial
:::

::: lemma lem:aft-comma-complete (Virgül kategorileri tamdır)
$\mathcal{D}$ tam olsun ve $G \colon \mathcal{D} \to \mathcal{C}$ limitleri korusun. O zaman $\mathcal{C}$'nin her $X$ nesnesi için $(X \downarrow G)$ tamdır ve $\mathcal{D}$'ye giden unutkan funktörü limitleri korur.
:::

::: proof
$J$ küçük olmak üzere $K \colon J \to (X \downarrow G)$ bir diyagram olsun ve $K(j) = (A_j, a_j)$ olsun. $(L, p)$, $\mathcal{D}$'de $j \mapsto A_j$ diyagramının bir limiti olsun. $G$ limitleri koruduğu için $(G(L), G(p))$, $j \mapsto G(A_j)$'nin bir limitidir. $J$'deki her $u \colon j \to j'$ için $K(u)$ virgül kategorisinin bir morfizmasıdır, dolayısıyla $G(K(u)) \circ a_j = a_{j'}$ olur. Bu yüzden $a_j$'ler $X$'ten bir koni oluşturur ve öyle tek bir $\ell \colon X \to G(L)$ vardır ki her $j$ için $G(p_j) \circ \ell = a_j$ olur. O zaman her $p_j$, $(L, \ell) \to (A_j, a_j)$ morfizmasıdır ve bunlar $K$ üzerinde bir koni oluşturur.

$(B, b)$, $q_j \colon (B, b) \to (A_j, a_j)$ morfizmalarından oluşan bir koniye sahip bir nesne olsun. $q_j$'ler $\mathcal{D}$'de $j \mapsto A_j$ üzerinde bir koni oluşturur, dolayısıyla öyle tek bir $m \colon B \to L$ vardır ki her $j$ için $p_j \circ m = q_j$ olur. O zaman her $j$ için $G(p_j) \circ G(m) \circ b = G(q_j) \circ b = a_j$ olur, bu yüzden $\ell$'nin tekliğinden $G(m) \circ b = \ell$ çıkar. Yani $m$, bir $(B, b) \to (L, \ell)$ morfizmasıdır ve her $j$ için $p_j \circ m = q_j$ koşulunu sağlayan tek morfizmadır. Böylece $(L, \ell)$, $p_j$ bacaklarıyla $K$'nin bir limitidir.
:::

::: lean lem:aft-comma-complete
:::

## Çözüm kümesi koşulu

$\mathcal{D}$ tam olduğunda ve $G$ limitleri koruduğunda, @lem:aft-comma-complete, @thm:aft-initial ve @lem:aft-comma-initial, her virgül kategorisinin bir zayıf başlangıç kümesi olur olmaz bir sol eşlenik verir. Bu, Freyd'in koşuludur.

::: definition def:aft-solution-set (Çözüm kümesi koşulu)
$G \colon \mathcal{D} \to \mathcal{C}$ funktörü, $\mathcal{C}$'nin her $X$ nesnesi için $f_i \colon X \to G(A_i)$, $i \in I$, morfizmalarından oluşan ve şu özelliği taşıyan bir küme olduğunda **çözüm kümesi koşulu** (solution set condition) denen koşulu sağlar. Her $f \colon X \to G(Y)$ morfizması, bir $i \in I$ ve bir $h \colon A_i \to Y$ için $f = G(h) \circ f_i$ biçimindedir. $(A_i, f_i)$ ikililerinin kümesi, $X$ noktasında bir çözüm kümesidir.
:::

::: lean def:aft-solution-set
:::

Yani $X$ noktasındaki bir çözüm kümesi, $(X \downarrow G)$'nin bir zayıf başlangıç kümesidir. $h$ morfizmasının tek olması gerekmez. @fig:aft-solution-set içindeki resim koşulu ve onun sonlu bir durumunu gösterir. Dört örnek şöyledir.

::: figure fig:aft-solution-set {fig=f6-aft-solution-set width=0.9}
Çözüm kümesi koşulu, bir nesneler kümesi üzerinden çarpanlara ayırma olarak. Solda: bir $G$ funktörünün bir $X$ nesnesindeki koşulu. Her $f \colon X \to G(Y)$ morfizması, çözüm kümesinin $f_i \colon X \to G(A_i)$ morfizmalarından biri üzerinden, kesikli çizilen bir $h \colon A_i \to Y$ morfizmasıyla $f = G(h) \circ f_i$ olarak çarpanlarına ayrılır. Sağda: tek elemanlı $\{x\}$ kümesinden $S_3$ simetrik grubuna giden fonksiyonlar, $S_3$'ün her elemanı için bir tane, ve her fonksiyonun görüntüsünün ürettiği alt grup. Her fonksiyon kendi alt grubunun içermesi üzerinden çarpanlarına ayrılır, bu yüzden beş alt grup, $\{x\}$'ten $S_3$'e giden fonksiyonlar için bir çözüm kümesi oluşturur. Program her elemanın ürettiği alt grubu hesaplar. Bunların $1$, $2$, $2$, $2$ ve $3$ mertebelerinde $5$ tane olduğunu ve $x \mapsto \sigma$ fonksiyonunun değerlerini $\sigma$'nın ürettiği alt grupta aldığını kontrol eder.
:::

1. $\mathcal{D}$ küçük olduğunda, $f \colon X \to G(A)$ olan bütün $(A, f)$ ikilileri bir küme oluşturur ve bu küme $X$ noktasında bir çözüm kümesidir. Dolayısıyla küçük bir kategoriden çıkan her funktör bu koşulu sağlar. Kısmi sıralı kümeler arasındaki monoton fonksiyonlar da buna girer.
2. $G$'nin bir $F$ sol eşleniği varsa, @def:adj-universal-arrow gereğince $\eta_X \colon X \to G(F(X))$ birimi tek başına $X$ noktasında bir çözüm kümesidir.
3. $U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörü için her $f \colon S \to H$ fonksiyonu $\langle f(S) \rangle$ alt grubu üzerinden çarpanlarına ayrılır. Bu alt grupların büyüklüğü sınırlıdır ama bir öz sınıf oluştururlar. @sec:aft-free-groups kısmı, bunlardan izomorfizma farkıyla bir küme seçer.
4. @sec:aft-question içindeki $G \colon \mathsf{Ord}^{\mathrm{op}} \to \mathbf{1}$ funktörü bu koşulu sağlamaz. $\ast$ noktasındaki bir çözüm kümesi, $\mathsf{Ord}^{\mathrm{op}}$ içinde zayıf başlangıç olan bir $W$ ordinal kümesi olurdu ve @sec:aft-initial böyle bir kümenin olmadığını göstermişti.

## Teorem

::: theorem thm:aft-general (Genel eşlenik funktör teoremi)
$\mathcal{D}$ tam bir kategori olsun ve $G \colon \mathcal{D} \to \mathcal{C}$ bir funktör olsun. O zaman $G$'nin bir sol eşleniği, ancak ve ancak $G$ limitleri koruyor ve çözüm kümesi koşulunu sağlıyor ise vardır.
:::

::: proof
$G$'nin bir sol eşleniği varsa, @thm:adj-preserves-limits gereğince $G$ limitleri korur ve yukarıdaki ikinci örnek gereğince birimler çözüm kümeleri oluşturur.

Tersine, $G$ limitleri korusun ve çözüm kümesi koşulunu sağlasın; $\mathcal{C}$'nin bir $X$ nesnesini sabitleyelim. $(X \downarrow G)$'nin bir başlangıç nesnesini dört adımda buluruz.

1. $(X \downarrow G)$ kategorisi, @lem:aft-comma-complete gereğince tamdır ve yerel olarak küçüktür.
2. $X$ noktasındaki bir $\{(A_i, f_i)\}$ çözüm kümesi, $(X \downarrow G)$'nin bir zayıf başlangıç kümesidir. Çarpımı $(P, p)$'dir. Burada $P = \prod_i A_i$ ve $p \colon X \to G(P)$, @lem:aft-comma-complete ispatındaki gibi bileşenleri $f_i$ olan morfizmadır.
3. $(E, x)$, $(X \downarrow G)$'de $(P, p)$'nin bütün endomorfizmalarının ortak eşitleyicisi olsun.
4. @thm:aft-initial ispatı gereğince $(E, x)$, $(X \downarrow G)$'nin bir başlangıç nesnesidir.

@lem:aft-comma-initial gereğince $(E, x)$, $X$'ten $G$'ye bir evrensel oktur. $X$ keyfî olduğundan, @thm:adj-universal-arrows gereğince $G$'nin bir sol eşleniği vardır.
:::

::: lean thm:aft-general
:::

Bu teoreme **genel eşlenik funktör teoremi** (general adjoint functor theorem) denir. İspat, $F(X)$'i bir çözüm kümesinin nesnelerinin çarpımındaki bir eşitleyici olarak kurar. @fig:aft-general içindeki resim adımları gösterir ve onları her adımın görülebildiği bir durumda çalıştırır.

::: figure fig:aft-general {fig=f6-aft-general width=0.95}
Genel eşlenik funktör teoreminin ispatındaki adımlar. Solda: $X$'in $G$ üzerindeki virgül kategorisi. Bir nesne, bir $X \to G(A)$ morfizmasıdır ve $(A, a)$'dan $(B, b)$'ye bir morfizma, $G(h) \circ a = b$ olan bir $h \colon A \to B$ morfizmasıdır. $G$ limitleri koruduğu için $A_1, \dots, A_k$ çözüm kümesinin $P$ çarpımı, bileşenleri $f_i$ olan $p \colon X \to G(P)$ morfizmasıyla birlikte gelir. Sağda: dört adım; çözüm kümesinden $(P, p)$ çarpımına, $(P, p)$'den bütün endomorfizmalarının $(E, x)$ eşitleyicisine, ve $(E, x)$'ten $(F(X), \eta_X)$ evrensel okuna. Program bu adımları, bir uzayın kapalı kümelerinden uzayın bütün alt kümelerine giden içerme fonksiyonu olan $G$ için, $3$ nokta üzerindeki $29$ topolojinin her birinde çalıştırır. Her $A$ alt kümesi için çözüm kümesi, $A$'yı içeren kapalı kümelerin kümesidir. Çarpımı bunların kesişimidir, eşitleyici adımı bir ön sıralamada hiçbir şeyi değiştirmez ve sonuç $A$'nın kapanışıdır. Program, sonucun $A$'yı içeren en küçük kapalı küme olduğunu ve $G$'nin bir sol eşleniği olduğunu kontrol eder.
:::

Sol eşlenik izomorfizma farkıyla tektir (@thm:adj-unique), dolayısıyla sonuç için inşanın önemi yoktur. Ama ispat varlıktan fazlasını gösterir. $F(X)$'in, çözüm kümesinin nesnelerinin bir çarpımına giden bir monomorfizması olduğunu gösterir. Gruplar için bu, $S$ üzerindeki serbest grubun, $S$'nin görüntüleriyle üretilen grupların bir çarpımının alt grubu olduğunu söyler.

## Kısmi sıralı kümeler

$Q$, her alt kümesinin bir en büyük alt sınırı olan bir kısmi sıralı küme, $G \colon Q \to P$ de bir $P$ kısmi sıralı kümesine giden monoton bir fonksiyon olsun. Kategori olarak $Q$ tamdır ve $G$, ancak ve ancak bütün en büyük alt sınırları koruyorsa limitleri korur. Çözüm kümesi koşulu yukarıdaki birinci örnek gereğince sağlanır. Dolayısıyla @thm:aft-general, $G$'nin ancak ve ancak bütün en büyük alt sınırları koruyorsa bir sol eşleniği olduğunu söyler. İspat şunu verir:
$$ F(x) = \bigwedge \{ y \in Q : x \le G(y) \} , $$
yani $(x \downarrow G)$ virgül kategorisinin çarpımını, çünkü eşitleyici adımı hiçbir şey yapmaz. Bu, $P$ keyfî bir kısmi sıralı küme olmak üzere @prop:adj-galois-meets önermesidir. Bir uzayın kapalı kümelerinden uzayın bütün alt kümelerine giden içerme fonksiyonu için $F$, @fig:aft-general içindeki gibi kapanıştır.

::: algorithm alg:aft-poset (Sonlu kısmi sıralı kümeler arasındaki bir fonksiyonun sol eşleniği, en büyük alt sınırlarla)
1. her $x \in P$ için:
2. | $T_x = \{ y \in Q : x \le G(y) \}$ olsun; bu, $(x \downarrow G)$ virgül kategorisidir
3. | $m$, $Q$'da $T_x$'in en büyük alt sınırı olsun; yoksa durun: sol eşlenik yoktur
4. | $x \not\le G(m)$ ise durun: sol eşlenik yoktur
5. | $F(x) = m$ yazın
6. bütün $x$ ve $y$ için, ancak ve ancak $F(x) \le y$ ise $x \le G(y)$ olduğunu kontrol edin
:::

::: lean alg:aft-poset
:::

$G$ en büyük alt sınırları koruduğunda $G(m)$, $G(T_x)$'in en büyük alt sınırıdır, dolayısıyla $x \le G(m)$ olur ve adım 4 durdurmaz. O zaman $m$, $T_x$'in en küçük elemanıdır, bu yüzden @alg:aft-poset, @alg:adj-galois ile aynı fonksiyonu döndürür. Adım 2 her $x$ için $O(|Q|)$ karşılaştırma yapar. Adım 3'te `Meet`, $Q$'nun her elemanını $T_x$'in bütün elemanlarıyla karşılaştırır ve bu $O(|Q|^2)$ karşılaştırma tutar. Adım 6, $O(|P| \, |Q|)$ sürer, yani algoritmanın tamamı $O(|P| \, |Q|^2)$ zamanda çalışır. Döngü şöyledir.

```go file=examples/F6/aft/aft.go region=poset
for x := 0; x < P.N; x++ {
    var comma []int
    for y := 0; y < Q.N; y++ {
        if P.Leq[x][G[y]] {
            comma = append(comma, y)
        }
    }
    m, ok := Meet(Q, comma)
    if !ok || !P.Leq[x][G[m]] {
        return nil, false // the meet is not in the comma set
    }
    F[x] = m
}
```

`PreservesMeets` fonksiyonu teoremin diğer yanını kontrol eder: $Q$'nun bütün alt kümelerini dolaşır ve her en büyük alt sınırın $G$ altındaki görüntüsünü, görüntünün en büyük alt sınırıyla karşılaştırır. Testler, küçük kafesler arasındaki rastgele monoton fonksiyonlar için `LeftAdjoint` fonksiyonunun ancak ve ancak `PreservesMeets` doğru döndürüyorsa başarılı olduğunu kontrol eder.

::: check chk:aft-general
1. $G \colon \mathsf{Ab} \to \mathsf{Set}$ unutkan funktör olsun ve $S = \{a\}$ olsun. $(S \downarrow G)$'nin iki nesnesini ve aralarındaki bir morfizmayı açıklayın.
2. $G \colon \{0 < 1\} \to \{0 < 1 < 2\}$, $G(0) = 0$ ve $G(1) = 2$ olan monoton fonksiyon olsun. $(x \downarrow G)$ virgül kategorilerini hesaplayın ve sol eşleniği bulun.
3. @thm:aft-general ispatının ikinci adımında, $(P, p)$ çarpımı neden $\mathcal{D}$'deki $P$ çarpımıyla hesaplanır?
:::
