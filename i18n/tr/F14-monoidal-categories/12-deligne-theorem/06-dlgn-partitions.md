---
title: t noktalı bir simetrik grubun temsilleri
source: content/F14-monoidal-categories/12-deligne-theorem/06-dlgn-partitions.md
source_hash: "26fbf5c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$S_n$, $V = K^n$ üzerinde $v_1, \dots, v_n$ tabanını permüte ederek etki etsin. Hangi $V \otimes V \to V$ doğrusal dönüşümleri etkiyle değişmelidir? Böyle bir dönüşümün $a_{ij, k}$ elemanları, $S_n$'nin $(i, j, k)$ üçlüleri üzerindeki yörüngelerinde sabittir. Bir yörüngeyi, üçlünün eşit sayılar bulunan yerleri belirler. Üç yer için 5 durum vardır: hepsi eşit, 3 yolla ikisi eşit, hiçbir ikisi eşit değil. Son durum $n \geq 3$ gerektirir.

Demek ki $V$'nin tensör kuvvetleri arasındaki dönüşümler sonlu kümelerin bölüntüleriyle betimlenir ve $n$ buraya yalnızca iki biçimde girer. Renkleri sayar ve blokların sayısını sınırlar. Bölüntüleri tutar ve $n$'nin yerine bir skaler koyarız.

## Bölüntü diyagramları

$k$'den $l$'ye bir $\pi$ *bölüntü diyagramı*, $k$ üst ve $l$ alt noktalı bir kümenin bloklara bir bölüntüsüdür. Bir resim, bir bloğun noktalarını iplerle birleştirir ve bloğun hangi noktalarını birleştirdiğimiz önemli değildir. $\sigma$, $l$'den $m$'ye bir diyagram olsun. $\sigma$'yı $\pi$'nin altına koyar ve onları $l$ orta noktada birleştiririz. Bir dış noktası olan bileşenler, $k$'den $m$'ye bir $\sigma \cdot \pi$ diyagramı verir. Öbür bileşenlerin yalnızca orta noktaları vardır. Bunlar *kaybolur* ve $\operatorname{lost}(\sigma, \pi)$ onların sayısıdır (@fig:dlgn-partitions).

::: figure fig:dlgn-partitions {fig=f14-dlgn-partitions width=0.95}
3'ten 4'e $\pi$ ile 4'ten 2'ye $\sigma$'nın bileşkesi. Kesikli çizilmiş bileşenin dış noktası yoktur. Bu bileşen kaybolur ve $t$ çarpanını verir.
:::

::: definition def:dlgn-partition-category (Bölüntü kategorisi)
$K$ bir cisim ve $t \in K$ olsun. $\mathsf{Par}(t)$ *bölüntü kategorisi*nde nesneler $0, 1, 2, \dots$ sayılarıdır ve $\operatorname{Hom}(k, l)$, tabanı $k$'den $l$'ye bölüntü diyagramları olan vektör uzayıdır. Bileşke çift doğrusaldır ve
$$ \sigma \circ \pi = t^{\operatorname{lost}(\sigma, \pi)} \; \sigma \cdot \pi . $$ {#eq:dlgn-partition-composite}
Tensör çarpımı, diyagramlar yan yana konarak, $k \otimes l = k + l$'dir.
:::

Üst üste konmuş üç diyagramda her iki bileştirme yolu da aynı dış diyagramı verir ve ikisi de dış noktası olmayan her bileşeni bir kez sayar. Demek ki bileşke birleşmelidir. $n$ noktanın bir permütasyonu, $n$ bloklu bir diyagramdır ve bu diyagramlar bir simetri verir. İki nokta üzerinde bir tek bloğu olan iki diyagram, yani iki noktası da üstte ya da iki noktası da altta olanlar, zikzak denklemlerini sağlar, dolayısıyla her nesne kendisinin dualidir. $1$ nesnesinin kapalı diyagramı, kaybolan bir bileşendir ve böylece $\dim 1 = t$ olur. Program bileşenleri bulur: her $m$ orta noktası için `b`'nin bir bloğunu `a`'nın bir bloğuyla birleştirir.

```go file=examples/F14/partitions/partitions.go region=mul
low := b.Blocks()
for m := range b.Down {
    parent[find(b.Block[b.Up+m])] = find(low + a.Block[m])
}
```

::: definition def:dlgn-deligne-category (Deligne kategorisi)
$K$'nin karakteristiği 0 ve $t \in K$ olsun. $\operatorname{Rep}(S_t)$ **Deligne kategorisi** (Deligne category), @prop:cody-linear içindeki $\operatorname{Kar}(\mathsf{Par}(t)^{\oplus})$ zarfıdır. $1$ nesnesi için $X$ yazarız.
:::

Tensör çarpımı, simetri ve dualler toplamlara ve idempotentlerin görüntülerine genişler. Demek ki $\operatorname{Rep}(S_t)$, $K$ üzerinde kompakt kapalı bir doğrusal monoidal kategoridir. Hiçbir noktanın bir tek bölüntüsü olduğundan $\operatorname{End}(I) = K$'dir ve $\dim X = t$ olur. Her nesne, $X^{\otimes k}$ kuvvetlerinin sonlu bir toplamının bir direkt toplam terimidir. $S_t$ diye bir grup yoktur, yalnızca kategori vardır.

::: example ex:dlgn-standard (İlk toplam terimleri)
$\operatorname{End}(X)$ cebirinin tabanı $1, e$'dir; burada $e$'nin birer noktalı iki bloğu vardır. $e \circ e$'de bir bileşen kaybolur, dolayısıyla $e^2 = t e$ olur. $t \neq 0$ olsun. O zaman $\frac{1}{t} e$, $I$ üzerinden çarpanlara ayrılan bir idempotenttir ve $\dim X' = t - 1$ olmak üzere $X \cong I \oplus X'$ olur. $t = n$ için bu, $K^n$'nin sabit vektörlere ve koordinatlarının toplamı $0$ olan vektörlere ayrılmasıdır. $t = 0$ için $e^2 = 0$'dır ve $X$ parçalanmaz.
:::

## Bir doğal sayıda

$V = K^n$ olsun. Bir diyagramın noktalarının bir *boyaması*, her noktaya $1, \dots, n$ sayılarından birini verir. Bir $V^{\otimes k} \to V^{\otimes l}$ doğrusal dönüşümünün $F(\pi)$ matrisinin satırları alt noktaların, sütunları üst noktaların boyamalarıyla numaralanır. Bütün $k + l$ noktanın boyaması $\pi$'nin her bloğu üzerinde sabitse eleman $1$, aksi hâlde $0$'dır.

::: theorem thm:dlgn-partition-functor (Bölüntü diyagramları ve simetrik grup)
$K$ bir cisim, $n \geq 0$ ve $t$, $n$'nin $K$ içindeki görüntüsü olsun.

1. O zaman $k \mapsto V^{\otimes k}$, $\pi \mapsto F(\pi)$, $\mathsf{Par}(t)$'den $\operatorname{Rep}_K(S_n)$'ye $K$-doğrusal, simetrik, güçlü monoidal bir funktördür.
2. Bu funktör tamdır: $S_n$'nin temsillerinin her $V^{\otimes k} \to V^{\otimes l}$ dönüşümü, $F(\pi)$ matrislerinin bir doğrusal bileşimidir.
3. $\operatorname{Hom}(k, l)$ uzayının, bölüntü diyagramlarıyla numaralanan öyle bir $(x_\pi)$ tabanı vardır ki $n$'den çok bloğu olan $x_\pi$'ler $F$'nin çekirdeğinin bir tabanıdır. Demek ki $F$, $\operatorname{Hom}(k, l)$ üzerinde ancak ve ancak $k + l \leq n$ ise birebirdir.
:::

::: proof
*Madde 1.* $F(\sigma) F(\pi)$'nin bir dış boyamadaki elemanı, orta noktaları, üst üste konmuş diyagramların her bileşeni bir renkli olacak biçimde boyamanın yollarının sayısıdır. Dış boyama $\sigma \cdot \pi$'nin bir bloğu üzerinde sabit değilse hiçbir yol yoktur. Aksi hâlde dış noktalar kendi bileşenlerinin renklerini belirler ve kaybolan her bileşenin $n$ serbest seçimi vardır. Demek ki $F(\sigma) F(\pi) = n^{\operatorname{lost}(\sigma, \pi)} F(\sigma \cdot \pi)$ olur. Yan yana iki diyagramın bir boyaması ancak ve ancak iki parçası da öyleyse bloklar üzerinde sabittir, dolayısıyla $F(\pi \otimes \rho) = F(\pi) \otimes F(\rho)$ olur. Bir permütasyonun diyagramı, tensör çarpanlarını permüte eden matrisi verir. Renklerin bir permütasyonu bir boyama üzerindeki koşulu değiştirmez, dolayısıyla $F(\pi)$, $S_n$ ile değişmelidir.

*Madde 2.* $k + l$ noktanın bir boyamasının *deseni*, renkleri aynı olan iki noktanın birlikte olduğu bölüntüdür. En çok $n$ bloğu vardır ve en çok $n$ bloğu olan her bölüntü bir desendir. İki boyama ancak ve ancak desenleri aynıysa $S_n$'nin aynı yörüngesindedir. Bir $\mu$ bölüntüsü için $M_\mu$, elemanı deseni $\mu$ olan boyamalarda $1$, başka yerlerde $0$ olan matris olsun. $\mu$'nün $n$'den çok bloğu varsa $M_\mu = 0$'dır. Öbür $M_\mu$'ler, $S_n$ ile değişmeli olan dönüşümlerin bir tabanıdır, çünkü böyle bir dönüşümün elemanları yörüngeler üzerinde sabittir.

$\pi$'nin her bloğu $\mu$'nün bir bloğunun içindeyse $\mu \geq \pi$ yazarız. Bir boyama ancak ve ancak $\mu$ deseni $\mu \geq \pi$ sağlıyorsa $\pi$'nin blokları üzerinde sabittir. Demek ki
$$ F(\pi) = \sum_{\mu \geq \pi} M_\mu . $$ {#eq:dlgn-patterns}
$\operatorname{Hom}(k, l)$ içinde $x_\pi$'yi, önce bir bloklu bölüntü için, sonra daha ince bölüntüler için, $x_\pi = \pi - \sum_{\mu > \pi} x_\mu$ ile tanımlarız. Tümevarım gereğince $x_\pi$, $\pi$ ile $\mu > \pi$ diyagramlarının bir bileşiminin toplamıdır, dolayısıyla $x_\pi$'ler bir tabandır. Yine tümevarım gereğince @eq:dlgn-patterns, $F(x_\pi) = M_\pi$ verir. Demek ki her $M_\pi$, $F$'nin görüntüsündedir ve bu, madde 2'dir.

*Madde 3.* $F$ dönüşümü, en çok $n$ bloğu olan $x_\pi$'leri görüntüsünün bir tabanına, öbürlerini $0$'a gönderir. Demek ki öbürleri çekirdeğin bir tabanıdır. $k + l$ noktanın $n$'den çok bloğu olan bir bölüntüsü ancak ve ancak $k + l > n$ ise vardır.
:::

$k = l = 2$ için en çok $n$ bloğu olan diyagramlar @fig:dlgn-ranks içinde sayılmıştır.

::: figure fig:dlgn-ranks {fig=f14-dlgn-ranks width=0.95}
2'den 2'ye 15 bölüntü diyagramı, 1, 2, 3 ve 4 bloklu gruplar hâlinde. $n$'nin ayracı, en çok $n$ bloğu olan son diyagramdan sonra biter. Üzerindeki sayı, $V \otimes V$'nin $S_n$ ile değişmeli olan endomorfizmalarının uzayının boyutudur.
:::

$n = 1$ ve $k = l = 1$ için çekirdeğin tabanı $x_e = e - 1$'dir: bir doğru üzerinde @ex:dlgn-standard içindeki iki diyagramın matrisi aynıdır: $(1)$.

::: corollary cor:dlgn-interpolation (Deligne kategorisinden temsillere)
$K$'nin karakteristiği 0 olsun. $t = n$ için $F$ funktörü, $K$-doğrusal, simetrik, güçlü monoidal bir $\operatorname{Rep}(S_t) \to \operatorname{Rep}_K(S_n)$ funktörüne genişler. Bu funktör tamdır ve sonlu boyutlu her temsil bir görüntüye izomorftur.
:::

::: proof
$\operatorname{Rep}_K(S_n)$'de direkt toplamlar vardır ve her idempotent parçalanır, dolayısıyla $F$, @prop:cody-linear gereğince genişler. $Y$ üzerindeki $d$ ve $Y'$ üzerindeki $d'$ idempotentleri için, $F(d)$'nin görüntüsünden $F(d')$'nünkine bir dönüşüm, bir $F(d') \, h \, F(d)$ dönüşümüdür. Burada, teoremin her toplam terimi üzerindeki madde 2'si gereğince, bir $h'$ için $h = F(h')$'dür. Demek ki genişleme tamdır.

$w \in S_n$ olmak üzere $v_{w(1)} \otimes \dots \otimes v_{w(n)}$ vektörleri, $V^{\otimes n}$'nin $S_n$'nin permüte ettiği tabanının bir parçasıdır ve $K[S_n]$'nin bir kopyasını gererler. Demek ki $K[S_n]$, $V^{\otimes n}$'nin bir direkt toplam terimidir. Her $W$ temsili bir $K[S_n]^m$'nin bir bölümüdür ve @thm:rphf-maschke gereğince bir direkt toplam terimidir. Demek ki $W$, $a \in \operatorname{End}(Y)$ ve $Y = (X^{\otimes n})^m$ olmak üzere, bir $F(a)$ idempotentinin görüntüsüdür. $a$'nın yerine bir idempotente ihtiyacımız var. $K[a]$ cebiri sonlu boyutludur, dolayısıyla $A_i$ yerel cebirlerinin sonlu bir çarpımıdır. $K[F(a)]$ cebiri, $A_i$'lerin bölümlerinin çarpımıdır ve her bölüm $0$ ya da yereldir. Yerel cebirlerin bir çarpımının idempotentleri, bileşenleri $0$ ve $1$ olan vektörlerdir, dolayısıyla $F(a)$, $K[a]$'nın böyle bir idempotentinin görüntüsüdür.
:::

## Süper uzaylara giden funktör yoktur

$\operatorname{Rep}(S_t)$ hangi $t$'ler için bir gruptan ya da bir süper gruptan gelebilir? Bir doğal sayıda kategorinin, uzaylara giden ve çekirdeği büyük olan bir funktörü vardır. Başka yerlerde bir olguya daha ihtiyacımız var.

::: theorem thm:dlgn-generic (Deligne)
$K$, karakteristiği 0 olan bir cisim ve $t \in K$, bir doğal sayı olmayan bir eleman olsun. O zaman $\operatorname{Rep}(S_t)$ bir Abel kategorisidir ve yarı basittir.
:::

Bu, burada ispatsız ifade edilmiştir [@deligne2007, Teorem 2.18]; ayrıca bakınız: [@comesostrik2011].

::: proposition prop:dlgn-no-fibre (Deligne kategorisinin süper uzaylara giden funktörü yoktur)
İspatsız ifade ettiğimiz @thm:dlgn-generic gereğince şunlar geçerlidir. $K$, karakteristiği 0 olan bir cisim ve $t \in K$, bir doğal sayı olmayan bir eleman olsun.

1. $\operatorname{Rep}(S_t)$'den sonlu boyutlu süper uzayların $\mathsf{sVect}_K$ kategorisine giden $K$-doğrusal, simetrik, güçlü monoidal hiçbir funktör yoktur.
2. Hiçbir Schur funktörü $X$'i sıfırlamaz ve bütün $n$ için $\operatorname{length}(X^{\otimes n}) \geq \sqrt{n!}$ olur. Demek ki $X$'in büyümesi ılımlı değildir.
:::

::: proof
*Madde 1, $t$ bir tam sayı değilse.* Güçlü monoidal bir $F$ funktörü dualleri korur (@prop:rgpv-functor-dual). Simetrikse izleri korur, çünkü @eq:rgpv-symmetric-trace yalnızca dualleri ve simetriyi içerir. Demek ki $\dim F(X) = t$ olur. Ama bir süper uzayın boyutu bir $p - q$ tam sayısıdır. Bu durum @thm:dlgn-generic sonucunu kullanmaz.

*Madde 1, $t$ negatif bir tam sayı ise.* Yarı basit bir kategoride her kısa tam dizi parçalanır, dolayısıyla her toplamsal funktör iki yandan tamdır. $F$'nin var olduğunu varsayın. Dereceleri unutur ve $\mathsf{Vect}_K$'ye giden iki yandan tam, güçlü monoidal bir funktör elde ederiz; bu funktör @cor:rgpv-faithful gereğince sadıktır. $N$, $F(X)$'in paritesi çift olan ve paritesi tek olan taban vektörlerinin toplam sayısı olsun. O zaman
$$ \dim \operatorname{End}(X^{\otimes n}) \leq \dim \operatorname{End}_K(F(X)^{\otimes n}) = N^{2n} . $$
Sol yan, $2n$ noktanın bölüntülerinin sayısıdır. Permütasyonların diyagramları bunların arasındadır, dolayısıyla bu sayı en az $n!$'dir. Ama @prop:dlgn-growth-schur ispatında gördüğümüz gibi $n! \leq N^{2n}$, büyük $n$'ler için yanlıştır.

*Madde 2.* $n$ noktanın farklı permütasyonları farklı bölüntü diyagramlarıdır ve diyagramlar $\operatorname{End}(X^{\otimes n})$'nin bir tabanıdır. Demek ki $P \colon K[S_n] \to \operatorname{End}(X^{\otimes n})$ homomorfizması birebirdir. Buna göre her $\lambda$ için $P(e_\lambda) \neq 0$ ve $S_\lambda(X) \neq 0$ olur. @thm:dlgn-generic gereğince kategori bir Abel kategorisidir, dolayısıyla @prop:dlgn-growth-schur içindeki madde 1 sınırı, madde 2 de son iddiayı verir.
:::

$t = -1$ için $X$ nesnesinin boyutu, paritesi tek olan doğrununkidir. Ama paritesi tek olan doğrunun simetrik karesi $0$'dır, $X$'i ise hiçbir Schur funktörü sıfırlamaz. Demek ki bir kategorinin bir süper gruptan gelip gelmediğini boyuttan göremeyiz.

::: check chk:dlgn-partitions
1. 2'den 1'e kaç bölüntü diyagramı vardır? $n = 2$ için $F$ bunların arasındaki hangi $x_\pi$'leri $0$'a gönderir?
2. $b$, 2'den 2'ye, iki üst noktası bir blokta, iki alt noktası öbür blokta olan diyagram olsun. $b \circ b$'yi hesaplayın. $b$'nin sıfırdan farklı bir katı hangi $t$'ler için bir idempotenttir?
3. $t = 3$'te $\operatorname{Rep}(S_t)$ kategorisinin uzaylara giden bir funktörü vardır. @prop:dlgn-no-fibre ispatının hangi adımı orada geçersiz olur?
:::
