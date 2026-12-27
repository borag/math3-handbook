---
title: "Diyagram takipleri"
source: content/F6-category-theory/09-abelian-categories/06-abc-chase.md
source_hash: "6c2ba419"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım beş lemmasını, yılan lemmasını ve üçe üç lemmasını modüller için ispatlar. İspatlar değişmeli bir diyagramda elemanların izini sürer; bu yönteme diyagram takibi denir. @sec:abc-embedding kısmı, aynı lemmaların her Abel kategorisinde geçerli olduğunu gösterir.

## Elemanları takip etmek

Bir **diyagram takibi** (diagram chase), satırları tam olan değişmeli bir modül diyagramı hakkındaki bir önermeyi elemanların izini sürerek ispatlar. Her adım üç hamleden birini kullanır: bir dönüşüm uygulayıp değişmeli bir kareyi kullanmak, tamlığı kullanıp bir ters görüntü bulmak ya da bir dönüşümün mono veya epi olduğunu kullanmak. İlk örnek beş lemmasıdır.

::: theorem thm:abc-five (Beş lemması)
$R$ bir halka olsun ve $R$-modüllerinden oluşan şu değişmeli diyagramı ele alalım:
$$ \begin{array}{ccccccccc} A_1 & \xrightarrow{f_1} & A_2 & \xrightarrow{f_2} & A_3 & \xrightarrow{f_3} & A_4 & \xrightarrow{f_4} & A_5 \\ \downarrow a_1 & & \downarrow a_2 & & \downarrow a_3 & & \downarrow a_4 & & \downarrow a_5 \\ B_1 & \xrightarrow{g_1} & B_2 & \xrightarrow{g_2} & B_3 & \xrightarrow{g_3} & B_4 & \xrightarrow{g_4} & B_5 \end{array} $$
Burada iki satır da tamdır.

1. $a_2$ ve $a_4$ mono ve $a_1$ epi ise $a_3$ monodur.
2. $a_2$ ve $a_4$ epi ve $a_5$ mono ise $a_3$ epidir.
3. $a_1$ epi, $a_2$ ve $a_4$ izomorfizma ve $a_5$ mono ise $a_3$ bir izomorfizmadır.
:::

::: proof
Madde 1 için $x \in A_3$, $a_3(x) = 0$ eşitliğini sağlasın. O zaman $a_4(f_3(x)) = g_3(a_3(x)) = 0$ olur, dolayısıyla $a_4$ mono olduğundan $f_3(x) = 0$'dır. $A_3$'teki tamlık gereğince bir $y \in A_2$ için $x = f_2(y)$ olur. O zaman $g_2(a_2(y)) = a_3(f_2(y)) = 0$ olur, dolayısıyla $B_2$'deki tamlık gereğince bir $z' \in B_1$ için $a_2(y) = g_1(z')$ olur. $a_1$ epi olduğundan bir $z \in A_1$ için $z' = a_1(z)$ olur. O zaman $a_2(f_1(z)) = g_1(a_1(z)) = a_2(y)$ olur, dolayısıyla $a_2$ mono olduğundan $f_1(z) = y$'dir. Demek ki $x = f_2(f_1(z)) = 0$ olur ve $a_3$ monodur.

Madde 2 dual takiptir ve @exr:abc-prove-five onu yürütür. Madde 3, madde 1 ve 2'den çıkar, çünkü modüllerin birebir örten bir homomorfizması bir izomorfizmadır.
:::

::: lean thm:abc-five
:::

@fig:abc-five içindeki resim, madde 1'deki takibin altı adımını gösterir.

::: figure fig:abc-five {fig=f6-abc-five width=0.95}
Beş lemması ve ortadaki dönüşümün bir monomorfizma olduğunu ispatlayan diyagram takibi. Solda: beşer nesneli iki tam satır ve dört değişmeli kare. $a_1$ bir epimorfizma, $a_2$ ve $a_4$ izomorfizma ve $a_5$ bir monomorfizma ise $a_3$ bir izomorfizmadır. Sağda: $A_3$'te $a_3(x) = 0$ olan bir $x$'ten başlayarak, $a_3$'ün mono olduğunun takibi. Adım 1, $a_3(x) = 0$'dır. Adım 2: $a_4(f_3(x)) = g_3(a_3(x)) = 0$, dolayısıyla $a_4$ mono olduğundan $f_3(x) = 0$. Adım 3: $A_3$'teki tamlık gereğince $x = f_2(y)$. Adım 4: $g_2(a_2(y)) = a_3(x) = 0$, dolayısıyla $B_2$'deki tamlık gereğince $a_2(y) = g_1(z')$. Adım 5: $a_1$ epi olduğundan $z' = a_1(z)$. Adım 6: $a_2(f_1(z)) = g_1(z') = a_2(y)$, dolayısıyla $a_2$ mono olduğundan $y = f_1(z)$ ve $x = f_2(f_1(z)) = 0$. Program lemmayı, her nesne $\mathbb{Z}/12$ ve her dönüşüm $\mathbb{Z}/12$'nin bir elemanıyla çarpma olduğunda varsayımları sağlayan $73\,728$ diyagramın hepsi üzerinde kontrol eder.
:::

Üç örnek verelim.

1. *Kısa beş lemması.* $A_1 = A_5 = B_1 = B_5 = 0$ alın. Uçlardaki dönüşümleri izomorfizma olan, $0 \to A \to B \to C \to 0$ kısa tam dizilerinin bir dönüşümünde ortadaki dönüşüm bir izomorfizmadır.
2. *Parçalanma.* $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ kısa tam olsun ve $r \colon B \to A$, $r f = 1_A$ eşitliğini sağlasın. O zaman $(r, g) \colon B \to A \oplus C$, $A$ ve $C$ üzerinde birim dönüşümlerle, parçalanan diziye bir dönüşümdür. Kısa beş lemması gereğince bir izomorfizmadır ve bu, parçalanma lemmasının bir parçasıdır (@thm:modh-split).
3. *Sonlu gruplar.* Paketin `TestFive` testi, $\mathbb{Z}/12$ üzerindeki dört çarpmadan oluşan $72$ tam satırı bulur. Böyle iki satırdan, uçlardaki dikey dönüşümleri $\mathbb{Z}/12$'nin tersinir elemanları ve ortadaki dönüşümü rastgele olan $40\,000$ diyagram çeker. Değişmeli olan $182$ diyagram madde 3'ün varsayımlarını sağlar ve her birinde $a_3$, $1, 5, 7, 11$ tersinir elemanlarından biridir.

Lemma, bazı dönüşümlerin var olmadığını da gösterir. $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$ ve $0 \to \mathbb{Z}/2 \to \mathbb{Z}/2 \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ dizilerinin uç terimleri aynıdır. Bunlar arasında, iki ucunda birim dönüşüm olan değişmeli bir dönüşüm, kısa beş lemması gereğince bir izomorfizma olurdu. Ortadaki gruplar izomorf değildir, dolayısıyla böyle bir dönüşüm yoktur.

## Yılan lemması

İki kısa tam dizinin bir dönüşümü, üç dikey dönüşümün çekirdekleri arasında ve koçekirdekleri arasında dönüşümler verir. Yılan lemması bu iki kısa diziyi altı terimli tek bir tam dizide birleştirir. $\delta$ bağlantı dönüşümü son çekirdekten ilk koçekirdeğe gider ve diyagramın bir resminde bir yılan gibi kıvrılır.

::: theorem thm:abc-snake (Yılan lemması)
$R$ bir halka olsun ve $R$-modüllerinden oluşan şu değişmeli diyagramı ele alalım:
$$ \begin{array}{cccccccc} & & A & \xrightarrow{i} & B & \xrightarrow{p} & C & \to 0 \\ & & \downarrow a & & \downarrow b & & \downarrow c \\ 0 \to & & A' & \xrightarrow{i'} & B' & \xrightarrow{p'} & C' \end{array} $$
Burada iki satır da tamdır. O zaman bir $\delta \colon \ker c \to \operatorname{coker} a$ homomorfizması vardır, öyle ki
$$ \ker a \to \ker b \to \ker c \xrightarrow{\delta} \operatorname{coker} a \to \operatorname{coker} b \to \operatorname{coker} c $$
tamdır; burada öbür dönüşümler $i$, $p$, $i'$ ve $p'$'den gelir. $i$ mono ise $\ker a \to \ker b$ monodur. $p'$ epi ise $\operatorname{coker} b \to \operatorname{coker} c$ epidir.
:::

::: proof
$b(i(x)) = i'(a(x))$ olduğundan $i$ dönüşümü $\ker a$'yı $\ker b$'nin içine gönderir. Aynı biçimde $p$, $\ker b$'yi $\ker c$'nin içine gönderir. $i'$ dönüşümü $\operatorname{im} a$'yı $\operatorname{im} b$'nin içine gönderir, dolayısıyla $\operatorname{coker} a \to \operatorname{coker} b$'yi doğurur; $p'$ de $\operatorname{coker} b \to \operatorname{coker} c$'yi doğurur.

$\delta$'yı tanımlamak için $z \in \ker c$ olsun. $p$ epi olduğundan bir $y \in B$ için $z = p(y)$ olur. O zaman $p'(b(y)) = c(p(y)) = c(z) = 0$ olur, dolayısıyla $B'$'deki tamlık gereğince bir $x \in A'$ için $b(y) = i'(x)$ olur. $i'$ mono olduğundan bu $x$ tektir. $\delta(z) = x + \operatorname{im} a$ alın. $y_1$, $z$'nin bir başka kaldırması ise $p(y - y_1) = 0$ olur, dolayısıyla bir $w \in A$ için $y - y_1 = i(w)$'dir. O zaman $b(y - y_1) = b(i(w)) = i'(a(w))$ olur, dolayısıyla $x$'in iki değeri arasındaki fark $a(w) \in \operatorname{im} a$'dır. Demek ki $\delta(z)$ kaldırmaya bağlı değildir. $y$, $z$'yi ve $y_1$, $z_1$'i kaldırıyorsa $y + y_1$, $z + z_1$'i ve $r y$, $r z$'yi kaldırır, dolayısıyla $\delta$ bir homomorfizmadır.

$\ker c$'deki tamlık: $y \in \ker b$ için $p(y)$'yi $y$ ile kaldırabiliriz ve o zaman $b(y) = 0$, $x = 0$ verir, dolayısıyla $\delta(p(y)) = 0$ olur. Tersine, $\delta(z) = 0$, yani bir $w \in A$ için $x = a(w)$ olsun. O zaman $b(y - i(w)) = i'(x) - i'(a(w)) = 0$ olur, dolayısıyla $y - i(w) \in \ker b$ ve $p(y - i(w)) = p(y) = z$'dir.

$\operatorname{coker} a$'daki tamlık: $\delta(z)$ sınıfı, $\operatorname{coker} b$'de $i'(x) = b(y)$'nin sınıfına gider ve bu $0$'dır. Tersine, $x \in A'$ bir $y \in B$ için $i'(x) = b(y)$ eşitliğini sağlasın. O zaman $c(p(y)) = p'(b(y)) = p'(i'(x)) = 0$ olur, dolayısıyla $z = p(y) \in \ker c$'dir ve tanım gereğince $\delta(z) = x + \operatorname{im} a$ olur. $\ker b$'deki ve $\operatorname{coker} b$'deki tamlık ile son iki önerme aynı türden takiplerdir ve @exr:abc-prove-snake onları yürütür.
:::

::: lean thm:abc-snake
:::

@fig:abc-snake içindeki resim, $\delta$'nın kuruluşunu ve $\delta$'nın bir izomorfizma olduğu bir örneği gösterir.

::: figure fig:abc-snake {fig=f6-abc-snake width=0.95}
Yılan lemması: tam satırların bir dönüşümü, dikey dönüşümlerin çekirdeklerinden ve koçekirdeklerinden geçen altı terimli bir tam dizi verir. Solda: dikey dönüşümleri $a$, $b$, $c$ olan $A \to B \to C \to 0$ ve $0 \to A' \to B' \to C'$ satırları. $\delta \colon \ker c \to \operatorname{coker} a$ bağlantı dönüşümü $z$'yi $B$'deki bir $y$'ye kaldırır, $y$'yi $b$ ile $A'$'nün görüntüsünün içine gönderir ve ters görüntünün $\operatorname{coker} a$'daki sınıfını alır. Sağda: iki satır da $0 \to \mathbb{Z}/2 \to \mathbb{Z}/4 \to \mathbb{Z}/2 \to 0$'dır ve dikey dönüşümler $0$, $2$ ve $0$'dır. Altı grubun her birinin $2$ elemanı vardır ve $\delta$ bir izomorfizmadır. Program karelerin değişmeli ve satırların tam olduğunu, $\delta$'nın kaldırmaya bağlı olmadığını ve dizinin içteki dört yerindeki tamlığı kontrol eder.
:::

Üç örnek verelim.

1. *Çarpma.* İki satır da $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ olsun ve her dikey dönüşüm bir $n$ tek sayısıyla çarpma olsun. $\mathbb{Z}/2$ üzerinde bu dönüşüm $1$'dir ve altı gruptan $\operatorname{coker} a = \operatorname{coker} b = \mathbb{Z}/n$ dışındakilerin hepsi sıfırdır. Dizi, $\mathbb{Z}/n \to \mathbb{Z}/n$'nin bir izomorfizma olduğunu söyler ve bu, $n$ modülünde tersinir olan $2$ ile çarpmadır.
2. *$6$ modülünde tam sayılar.* `TestSnakeZ6` testinde iki satır da $0 \to \mathbb{Z}/2 \to \mathbb{Z}/6 \to \mathbb{Z}/3 \to 0$'dır ve her dikey dönüşüm $k$ ile çarpmadır. $k = 2$ için altı grubun mertebeleri $2, 2, 1, 2, 2, 1$, $k = 3$ için $1, 3, 3, 1, 3, 3$'tür.
3. *Mertebeler.* $0$ ile başlayıp $0$ ile biten, sonlu gruplardan oluşan bir tam dizide mertebelerin almaşık çarpımı $1$'dir. Sonlu grupların kısa tam satırları için altı terimli dizi $0$ ile başlar ve $0$ ile biter. Demek ki $|\operatorname{coker} b| / |\ker b|$ oranı, $a$ ve $c$ için olan aynı oranların çarpımıdır.

Paket, sonlu gruplar üzerinde $\delta$'yı her kaldırmayı deneyerek hesaplar.

::: algorithm alg:abc-snake (Sonlu gruplar üzerinde bağlantı dönüşümü)
1. $z \in \ker c$ olsun ve $d$'yi yok olarak alın
2. $p(y) = z$ olan her $y \in B$ için:
3. | $i'(x) = b(y)$ olan $x \in A'$'yü bulun; yoksa başarısız olun
4. | $e$, $x$'in $A' / \operatorname{im} a$'daki sınıfı olsun
5. | $d$ yok değilse ve $d \ne e$ ise başarısız olun; değilse $d = e$ alın
6. $d$'yi döndürün
:::

::: lean alg:abc-snake
:::

Adım 3 $A'$'de arama yapar, dolayısıyla maliyet $O(|B| \, |A'|)$ değer hesabıdır, adım 4'teki her sınıf için de $O(|\operatorname{im} a|)$ toplama eklenir. Başarısız olmayan bir çalıştırma, $\delta(z)$'nin kaldırmaya bağlı olmadığını kontrol eder. Döngünün gövdesi şudur.

```go file=examples/F6/abelian/abelian.go region=snake
y := s.B.Src.Element(i)
if s.C.Src.Index(s.P.Apply(y)) != s.C.Src.Index(z) {
    continue // y is not a lift of z
}
by := s.B.Apply(y) // P2(b(y)) = c(P(y)) = c(z) = 0
x := -1            // the unique x in A2 with I2(x) = b(y)
for j := 0; j < s.I2.Src.Order(); j++ {
    if s.I2.Dst.Index(s.I2.Apply(s.I2.Src.Element(j))) == s.B.Dst.Index(by) {
        x = j
    }
}
if x < 0 {
    return 0, fmt.Errorf("abelian: b(y) is not in the image of I2")
}
cls := coset(s.A.Dst, imA, s.A.Dst.Element(x)) // δ(z) = x + im a
```

## Üçe üç lemması

::: lemma lem:abc-three-by-three (Üçe üç lemması) {lean="none: the proof is three diagram chases on modules with nine objects and twelve maps, or the snake lemma moved over from modules, over 150 lines in all"}
Üç satırı $0 \to A_1 \to A_2 \to A_3 \to 0$, $0 \to B_1 \to B_2 \to B_3 \to 0$ ve $0 \to C_1 \to C_2 \to C_3 \to 0$ olan, $j = 1, 2, 3$ için $0 \to A_j \to B_j \to C_j \to 0$ sütunları tam olan, $R$-modüllerinden oluşan değişmeli bir diyagramı ele alalım. İlk iki satır tam ise üçüncü satır tamdır.
:::

::: proof
@thm:abc-snake teoremini, dikey dönüşümleri $\alpha_j \colon A_j \to B_j$ olan, birinci satırdan ikinciye giden dönüşüme uygulayın. Her $\alpha_j$ monodur, dolayısıyla çekirdeği $0$'dır; koçekirdeği de $B_j \to C_j$'dir. Diyagram değişmeli ve $B_j \to C_j$ epi olduğundan, koçekirdekler arasındaki dönüşümler üçüncü satırın $C_1 \to C_2 \to C_3$ dönüşümleridir. Altı terimli dizi $0 \to 0 \to 0 \to C_1 \to C_2 \to C_3$'tür ve $C_2$'de tamdır. $C_1$'deki tamlık $C_1 \to C_2$'nin mono olduğunu söyler, çünkü çekirdeği $\ker \alpha_3 = 0$'ın görüntüsüdür. $B_2 \to B_3$ dönüşümü epidir, dolayısıyla $C_2 \to C_3$ epidir. Demek ki $0 \to C_1 \to C_2 \to C_3 \to 0$ tamdır.
:::

Örneğin ilk iki satırın ikisi de $0 \to \mathbb{Z} \xrightarrow{i_1} \mathbb{Z}^2 \xrightarrow{p_2} \mathbb{Z} \to 0$ olsun ve her $\alpha_j$ dönüşümü $2$ ile çarpma olsun. Sütunlar $n = 1, 2, 1$ için $0 \to \mathbb{Z}^{n} \xrightarrow{2} \mathbb{Z}^{n} \to (\mathbb{Z}/2)^{n} \to 0$'dır ve lemma, $0 \to \mathbb{Z}/2 \to (\mathbb{Z}/2)^2 \to \mathbb{Z}/2 \to 0$'ın tam olduğunu gösterir.

::: check chk:abc-chase
1. Beş lemmasında madde 1 hangi varsayımı kullanmaz?
2. İki satırı da $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ ve dikey dönüşümleri $0$, $0$, $0$ olan yılan diyagramı için $\delta$'yı hesaplayın.
3. $0 \to \mathbb{Z} \xrightarrow{1} \mathbb{Z} \to 0 \to 0$ satırları ve $3$, $3$, $0$ dikey dönüşümleri için altı terimli diziyi yazın.
:::
