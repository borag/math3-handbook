---
title: Galois bağlantıları
source: content/F6-category-theory/06-adjunctions/06-adj-galois.md
source_hash: "6005b05c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısmi sıralı kümeler arasındaki eşleniklikler en basit eşlenikliklerdir ve kategori teorisinden daha eskidir. Bir kısmi sıralı kümede iki nesne arasında en çok bir morfizma vardır. Bu yüzden @def:adj-adjunction içindeki doğallık kendiliğinden sağlanır ve üçgen özdeşlikleri de sağlanır. Kısmi sıralı kümeler arasındaki bir eşleniklik, iki monoton fonksiyon üzerine konan bir koşuldur; başka hiçbir veri gerektirmez.

::: definition def:adj-galois (Galois bağlantısı)
$P$ ve $Q$ [[partial-order|kısmi sıralı kümeler]] olsun. $P$ ile $Q$ arasındaki bir **Galois bağlantısı** (Galois connection), her $x \in P$ ve $y \in Q$ için
$$ f(x) \le y \iff x \le g(y) $$ {#eq:adj-galois}
koşulunu sağlayan $f \colon P \to Q$ ve $g \colon Q \to P$ monoton fonksiyonlarından oluşan bir çifttir. $f$'ye alt eşlenik, $g$'ye üst eşlenik deriz. Bazı kitaplar sıralamayı ters çeviren $f$ ve $g$ fonksiyonlarını kullanır ve $y \le f(x) \iff x \le g(y)$ yazar. Böyle bir çift, $P$ ile karşıt kısmi sıralı küme $Q^{\mathrm{op}}$ arasında bir Galois bağlantısıdır.
:::

::: lean def:adj-galois
:::

Bir Galois bağlantısı, $P$'nin ve $Q$'nun kategorileri arasında bir $f \dashv g$ eşlenikliğidir. Birim $x \le g(f(x))$ olduğunu, kobirim ise $f(g(y)) \le y$ olduğunu söyler. İşte üç örnek.

1. *Taban ve tavan.* $i \colon \mathbb{Z} \to \mathbb{R}$ içerme fonksiyonu olsun. $n \in \mathbb{Z}$ ve $r \in \mathbb{R}$ için $n \le r$ ancak ve ancak $n \le \lfloor r \rfloor$ ise doğrudur ve $r \le n$ ancak ve ancak $\lceil r \rceil \le n$ ise doğrudur. Yani $\lceil - \rceil \dashv i \dashv \lfloor - \rfloor$ olur.
2. *Görüntüler.* Kümeler arasındaki bir $f \colon X \to Y$ fonksiyonu için, @sec:adj-gallery kısmında olduğu gibi $f_\ast \dashv f^\ast \dashv \forall_f$ olur.
3. *Kapanış.* $X$ bir topolojik uzay olsun, $\mathcal{F}$ onun kapalı kümelerinin kısmi sıralı kümesi, $j \colon \mathcal{F} \to \mathcal{P}(X)$ de içerme fonksiyonu olsun. Bir $A$ alt kümesi ve bir $C$ kapalı kümesi için $\overline{A} \subseteq C$ ancak ve ancak $A \subseteq C$ ise doğrudur, çünkü $\overline{A}$, $A$'yı içeren en küçük kapalı kümedir. Böylece kapanış, $j$'nin sol eşleniğidir.

İki klasik bağlantı sıralamayı ters çevirir. $k$ bir cisim olsun. $k[x_1, \dots, x_n]$ içindeki bir $S$ polinom kümesi için $V(S) \subseteq k^n$ bu polinomların ortak sıfırlarının kümesi olsun. Bir $A \subseteq k^n$ kümesi için de $I(A)$, $A$ üzerinde sıfır olan polinomların kümesi olsun. O zaman $A \subseteq V(S)$ ancak ve ancak $S \subseteq I(A)$ ise doğrudur. İki koşul da $S$'nin her polinomunun $A$'nın her noktasında sıfır olduğunu söyler. Aynı şekilde, $L/K$ bir cisim genişlemesi, $E$ bir ara cisim ve $H$, $L$'nin $K$ üzerindeki otomorfizmalarından oluşan bir grup olsun. O zaman $E$, ancak ve ancak $H$'nin her elemanı $E$'yi sabit bırakıyorsa $H$'nin sabit cisminin içindedir. Bu, A5'in incelediği Galois teorisinin bağlantısıdır ve kavrama adını vermiştir.

## Kapalı elemanlar

::: proposition prop:adj-galois-closure (Bir Galois bağlantısının kapalı elemanları)
$f \colon P \to Q$ ve $g \colon Q \to P$ bir Galois bağlantısı olsun ve $c = g \circ f$ olsun.

1. $f \circ g \circ f = f$ ve $g \circ f \circ g = g$.
2. $c$ monotondur ve her $x$ için $x \le c(x)$ ve $c(c(x)) = c(x)$ olur.
3. $c(x) = x$ olan $x$ elemanları tam olarak $g(y)$ biçimindeki elemanlardır. $f(g(y)) = y$ olan $y$ elemanları tam olarak $f(x)$ biçimindeki elemanlardır. $f$'nin ve $g$'nin bu iki kümeye kısıtlamaları, birbirinin tersi olan sıra izomorfizmalarıdır.
4. $g(y)$, $f(x) \le y$ olan en büyük $x$ elemanıdır ve $f(x)$, $x \le g(y)$ olan en küçük $y$ elemanıdır. Yani $f$ ve $g$ birbirini belirler.
:::

::: proof
1. $g(y)$ noktasındaki birim $g(y) \le g(f(g(y)))$ verir. Kobirim $f(g(y)) \le y$ verir ve $g$ monoton olduğundan $g(f(g(y))) \le g(y)$ olur. Dolayısıyla $g \circ f \circ g = g$ olur. Aynı şekilde, $f$ monoton olduğundan ve $x \le g(f(x))$ olduğundan $f(x) \le f(g(f(x)))$ olur. $f(x)$ noktasındaki kobirimden de $f(g(f(x))) \le f(x)$ gelir.
2. $c$ monoton fonksiyonların bileşkesidir, $x \le c(x)$ birimdir ve madde 1'den $c(c(x)) = g(f(g(f(x)))) = g(f(x))$ olur.
3. $c(x) = x$ ise $x = g(f(x))$ olur ve $x$, $g$'nin görüntüsündedir. Tersine, madde 1'den $c(g(y)) = g(y)$ olur. İkinci ifade, $f$ ile $g$ yer değiştirerek aynı biçimde gösterilir. Kapalı bir $x$ için $g(f(x)) = x$ olur ve $y = f(x')$ için $f(g(y)) = y$ olur. Yani $f$ ve $g$, iki küme arasında birbirinin tersi olan birebir örten fonksiyonlardır ve ikisi de monotondur.
4. @eq:adj-galois gereğince $f(x) \le y$ olan $x$'lerin kümesi, $x \le g(y)$ olan $x$'lerin kümesidir ve bu kümenin en büyük elemanı $g(y)$'dir. İkinci ifade aynı biçimde gösterilir.
:::

::: lean prop:adj-galois-closure
:::

Madde 4'e göre bir monoton fonksiyonun en çok bir üst eşleniği ve en çok bir alt eşleniği vardır; bu, kısmi sıralı kümeler için @thm:adj-unique teoremidir. Bir kısmi sıralı kümede limit en büyük alt sınırdır, kolimit ise en küçük üst sınırdır. Bu yüzden @thm:adj-preserves-limits, bir alt eşleniğin var olan bütün en küçük üst sınırları koruduğunu ve bir üst eşleniğin bütün en büyük alt sınırları koruduğunu söyler. Örneğin $f^\ast$, iki yanda da eşleniği olduğu için birleşimleri ve kesişimleri korur; $f_\ast$ ise birleşimleri korur ama kesişimleri korumak zorunda değildir. Tam kafesler için bunun karşıtı, hiçbir büyüklük koşulu olmadan geçerlidir.

::: proposition prop:adj-galois-meets (Tam kafesler arasındaki eşlenikler)
$P$ ve $Q$ tam kafesler olsun ve $g \colon Q \to P$, bütün en büyük alt sınırları koruyan bir monoton fonksiyon olsun. O zaman $g$'nin alt eşleniği şudur:
$$ f(x) = \bigwedge \{ y \in Q : x \le g(y) \} . $$
:::

::: proof
$T_x = \{ y : x \le g(y) \}$ olsun. $g$ en büyük alt sınırları koruduğundan $g(f(x)) = \bigwedge_{y \in T_x} g(y)$ olur ve $x$ bu elemanların bir alt sınırıdır, dolayısıyla $x \le g(f(x))$ olur. $f(x) \le y$ ise $x \le g(f(x)) \le g(y)$ olur. $x \le g(y)$ ise $y \in T_x$ olur, dolayısıyla $f(x) \le y$ olur. $x \le x'$ için $T_{x'} \subseteq T_x$ olduğundan $f$ monotondur.
:::

::: lean prop:adj-galois-meets
:::

Bir uzayın kapanışı buna bir örnektir. $X$'in kapalı kümeleri bir tam kafes oluşturur, $j$ içerme fonksiyonu kesişimleri korur ve formül $\overline{A}$'yı, $A$'yı içeren kapalı kümelerin kesişimi olarak verir. O zaman @prop:adj-galois-closure, G1, @thm:tsp-closure-axioms içindeki Kuratowski aksiyomlarından ikisini, yani $A \subseteq \overline{A}$ ve $\overline{\overline{A}} = \overline{A}$ aksiyomlarını verir. Ayrıca $A \subseteq B$ için $\overline{A} \subseteq \overline{B}$ olduğunu da verir. Diğer iki aksiyom, $\varnothing$ kapalı olduğu ve iki kapalı kümenin birleşimi kapalı olduğu için sağlanır. $\mathcal{P}(X)$'in kapalı elemanları kapalı kümelerdir. @fig:adj-closure içindeki resim bunu üç noktalı bir uzay için gösterir.

::: figure fig:adj-closure {fig=f6-adj-closure width=0.85}
$3$ noktalı bir uzayın alt kümelerinin Kuratowski kapanışı, bir kapanış operatörü olarak. $X = \{1, 2, 3\}$ uzayının açık kümeleri $\varnothing$, $\{1\}$, $\{1, 2\}$ ve $X$'tir, dolayısıyla kapalı kümeleri $X$, $\{2, 3\}$, $\{3\}$ ve $\varnothing$'dir. Solda: $X$'in alt kümeleri Hasse diyagramıyla gösterilmiştir, kapalı kümeler işaretlidir. Sağda: soldaki her $A$ alt kümesinden sağdaki $\operatorname{cl}(A)$ kapanışına bir ok gider. Kapanış, kapalı kümelerin bütün alt kümelere içerme fonksiyonunun sol eşleniğidir: her kapalı $C$ için $\operatorname{cl}(A) \subseteq C$ ancak ve ancak $A \subseteq C$ ise doğrudur. Program $\operatorname{cl}(A)$ kümesini $A$'yı içeren en küçük kapalı küme olarak hesaplar, eşlenikliği bütün çiftler için kontrol eder ve $\operatorname{cl}$ fonksiyonunun monoton, genişleyen ve idempotent olduğunu, ayrıca $\operatorname{cl}(\varnothing) = \varnothing$ ve $\operatorname{cl}(A \cup B) = \operatorname{cl}(A) \cup \operatorname{cl}(B)$ olduğunu kontrol eder.
:::

Bir $f \colon X \to Y$ fonksiyonunun görüntüleri için $X$'in kapalı alt kümeleri $f^{-1}(B)$ kümeleridir, yani tam liflerin birleşimleridir. $Y$'nin kapalı alt kümeleri $f(A)$ kümeleridir, yani $f$'nin görüntüsünün alt kümeleridir. @prop:adj-galois-closure önermesinin 3. maddesi bu iki ailenin birbirine karşılık geldiğini söyler; @fig:adj-galois içindeki resim bunları üç noktadan üç noktaya giden bir fonksiyon için gösterir. Galois teorisinde madde 3, ana teoremin ilk yarısıdır: kapalı alt gruplar, kapalı ara cisimlere karşılık gelir. İkinci yarı, sonlu bir Galois genişlemesi için her alt grubun ve her ara cismin kapalı olduğunu söyler.

::: figure fig:adj-galois {fig=f6-adj-galois width=0.85}
İki sonlu kısmi sıralı küme arasında, kapalı elemanları işaretli bir Galois bağlantısı. $f(1) = f(2) = a$ ve $f(3) = b$ olan $f \colon \{1, 2, 3\} \to \{a, b, c\}$ fonksiyonu, $\{1, 2, 3\}$'ün alt kümelerinden $\{a, b, c\}$'nin alt kümelerine giden doğrudan görüntü $f_\ast$'ı ve geriye giden ters görüntü $f^\ast$'ı verir. Her kuvvet kümesi Hasse diyagramıyla çizilmiştir ve içermeler yukarı doğru gider. $f_\ast$, $f^\ast$'ın sol eşleniğidir. Soldaki işaretli kümeler $f^\ast f_\ast (A) = A$ olan $A$ kümeleridir ve sağdaki işaretli kümeler $f_\ast f^\ast (B) = B$ olan $B$ kümeleridir. Program, $f_\ast(A) \subseteq B$ ancak ve ancak $A \subseteq f^\ast(B)$ olduğunu $64$ çiftin hepsi için kontrol eder ve her yanda $4$ işaretli küme olduğunu kontrol eder. Ayrıca $f_\ast$'ın soldaki işaretli kümelerden sağdakilere giden, tersi $f^\ast$ olan birebir örten bir fonksiyon olduğunu kontrol eder.
:::

## Monoton fonksiyonların eşleniklerini hesaplamak

@prop:adj-galois-closure önermesinin 4. maddesi bir algoritmadır. Sonlu kısmi sıralı kümeler için `galois` paketi bir kısmi sıralı kümeyi sıralama bağıntısıyla, yani `Leq` adlı bir mantıksal değerler tablosuyla, bir monoton fonksiyonu da değerlerinin listesiyle saklar. `LeftAdjoint` fonksiyonu her $\{ y : x \le G(y) \}$ kümesinin en küçük elemanını arar, `RightAdjoint` fonksiyonu ise her $\{ x : F(x) \le y \}$ kümesinin en büyük elemanını arar.

::: algorithm alg:adj-galois (Sonlu kısmi sıralı kümeler arasındaki bir monoton fonksiyonun alt eşleniği)
1. her $x \in P$ için:
2. | $\ell$, $T_x = \{ y \in Q : x \le G(y) \}$ kümesinin ilk elemanı olsun; $T_x$ içinde $y \le \ell$ olan sonraki her $y$ için $\ell = y$ yapın; $T_x$ boşsa durun: alt eşlenik yoktur
3. | $T_x$ içinde $\ell \not\le y$ olan bir $y$ varsa durun: $T_x$'in en küçük elemanı yoktur ve alt eşlenik yoktur
4. | $F(x) = \ell$ yapın
5. @eq:adj-galois koşulunu bütün $x$ ve $y$ için kontrol edin; sağlanmıyorsa $G$ monoton değildir ve alt eşlenik yoktur
:::

::: lean alg:adj-galois
:::

Adım 2, $Q$ üzerinden bir kez geçer ve bir aday tutar. $T_x$'in bir en küçük elemanı varsa, döngü ona rastladığında aday bu eleman olur ve sonra aynı kalır. Adım 3, adayın $T_x$'in bütün elemanlarının altında olduğunu kontrol eder. Her adım her $x$ için $O(|Q|)$ karşılaştırma yapar, adım 5 ise $O(|P| \, |Q|)$; bu yüzden algoritmanın tamamı $O(|P| \, |Q|)$ zaman alır. İşte döngü.

```go file=examples/F6/galois/galois.go region=left
for x := 0; x < P.N; x++ {
    least := -1
    for y := 0; y < Q.N; y++ {
        if !P.Leq[x][G[y]] {
            continue // y is not in the set {y : x ≤ G(y)}
        }
        if least == -1 || Q.Leq[y][least] {
            least = y
        }
    }
    if least == -1 {
        return nil, false // the set is empty
    }
    for y := 0; y < Q.N; y++ {
        if P.Leq[x][G[y]] && !Q.Leq[least][y] {
            return nil, false // the set has no least element
        }
    }
    F[x] = least
}
if !IsGalois(P, Q, F, G) {
    return nil, false // G is not monotone
}
```

`Closure` fonksiyonu $c = G \circ F$ kapanış operatörünü ve onun kapalı elemanlarının listesini döndürür.

```go file=examples/F6/galois/galois.go region=closure
c = make([]int, len(F))
for x := range F {
    c[x] = G[F[x]]
    if c[x] == x {
        closed = append(closed, x)
    }
}
```

Testler bu kısmın üç örneğini kontrol eder. `TestFloor`, $-5$'ten $5$'e kadar olan tam sayıları ve $-5$'ten $5$'e kadar olan $k/4$ çeyreklerini iki zincir olarak alır. İçerme fonksiyonunun üst eşleniği olarak tabanı, alt eşleniği olarak tavanı bulur. `TestImages`, en çok $4$ elemanlı kümeler arasındaki $300$ rastgele fonksiyon alır ve $f_\ast$ ile $\forall_f$ fonksiyonlarını $f^\ast$'ın iki eşleniği olarak bulur. `TestKuratowski`, $3$ nokta üzerindeki $29$ topolojinin her birini alır, kapanışı kapalı kümelerin içerme fonksiyonunun alt eşleniği olarak bulur ve Kuratowski aksiyomlarını kontrol eder. `TestFixedPoints`, rastgele fonksiyonlar için @prop:adj-galois-closure önermesinin 3. maddesini kontrol eder. `TestNoAdjoint`, $0 < 1 < 2$ zincirinde sabit $1$ fonksiyonunun iki eşleniğinin de olmadığını kontrol eder, çünkü bu fonksiyon en küçük elemanı da en büyük elemanı da korumaz.

::: check chk:adj-galois
1. $m \colon \mathbb{Z} \to \mathbb{Z}$, $3$ ile çarpma olsun. $m$'nin üst eşleniğini bulun ve $m$'nin bir alt eşleniği olup olmadığına karar verin.
2. $0 < 1 < 2$ zincirinde hangi $\{0, 1, 2\} \to \{0, 1, 2\}$ monoton fonksiyonlarının üst eşleniği vardır? @prop:adj-galois-meets önermesinin dualini kullanın.
3. @fig:adj-galois içindeki $f$ için $\{1, 2, 3\}$ ve $\{a, b, c\}$ kümelerinin kapalı alt kümelerini listeleyin ve $f_\ast$'ın $\{1\}$ ile $\{2\}$ kümelerinin kesişimini korumadığını kontrol edin.
:::
