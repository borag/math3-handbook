---
title: Yörüngelerle saymak
source: content/A3-groups/04-group-actions/06-act-counting.md
source_hash: "930ca3bd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

2'ye 2'lik bir ızgaranın bazı hücrelerini boyayın. Bunu yapmanın $2^4 = 16$ yolu vardır. Izgarayı döndürmeye izin varsa kaç farklı desen olur? @fig:act-square-colourings içindeki resim, 16 deseni $\mathbb{Z}/4$ dönme grubunun yörüngelerine ayırır ve 6 yörünge vardır. Yörüngelerin boyutları farklıdır: 1, 4, 4, 2, 4 ve 1. Bu yüzden 16'yı 4'e bölemezsiniz. Bu kısım yörüngeleri tek tek sıralamadan sayar.

::: figure fig:act-square-colourings {fig=a3-act-square-colourings width=0.95}
2'ye 2'lik bir ızgaranın hücrelerini boyamanın 16 yolu, dönme grubunun 6 yörüngesinde. Bir dönüş bir deseni diğerine götürüyorsa iki desen aynı yörüngededir. Yörüngelerin boyutları 1, 4, 4, 2, 4 ve 1'dir.
:::

## Burnside lemması

$g \cdot x = x$ olan $(g, x)$ ikililerini iki yolla sayın. Grup elemanlarına göre sayarsak her $g$ için $|X^g|$ ikili vardır. Noktalara göre sayarsak her $x$ için $|G_x|$ ikili vardır ve @thm:act-orbit-stabilizer gereğince $|G_x| = |G| / |G \cdot x|$ olur. Böylece her $O$ yörüngesi $\sum_{x \in O} |G|/|O| = |G|$ ikili verir ve bu sayı her yörünge için aynıdır. Bu, **Burnside lemması**dır (Burnside's lemma).

::: theorem thm:act-burnside (Burnside lemması)
Sonlu bir $G$ grubu sonlu bir $X$ kümesi üzerinde etki etsin. Yörünge sayısı, sabit nokta sayılarının ortalamasıdır:
$$ |X / G| = \frac{1}{|G|} \sum_{g \in G} |X^g| . $$ {#eq:act-burnside}
:::

::: proof
$F = \{ (g, x) \in G \times X : g \cdot x = x \}$ olsun. Sabit bir $g$ için $|X^g|$ ikili vardır, dolayısıyla $|F| = \sum_g |X^g|$ olur. Sabit bir $x$ için $|G_x|$ ikili vardır, dolayısıyla
$$ |F| = \sum_{x \in X} |G_x| = \sum_{x \in X} \frac{|G|}{|G \cdot x|} . $$
Son toplamı yörüngelere göre ayırın. Bir $O$ yörüngesinde $|O|$ nokta vardır ve her birinde $|G \cdot x| = |O|$ olur, bu yüzden yörünge toplama $|G|$ katar. Böylece $|F| = |G| \cdot |X / G|$ olur. $|G|$'ye bölün.
:::

::: lean thm:act-burnside
:::

Burada $X/G$, yörüngelerin kümesini gösterir. Lemma, zor bir sayımı (yörüngeleri) kolay sayımlarla (her elemanın sabit noktalarıyla) değiştirir. Aynı eşlenik sınıfındaki elemanların sabit nokta sayısı da aynıdır, çünkü $X^{hgh^{-1}} = h \cdot X^g$ olur. Böylece her sınıf için bir kez sayarsınız.

::: example ex:act-burnside-grid (Izgara)
@fig:act-square-colourings içindeki ızgara için birim eleman 16 deseni de sabit tutar. Çeyrek dönüş her hücreyi 4-devirdeki sonrakine götürür, bu yüzden sabit bir desende dört hücre de aynıdır: 2 desen. Yarım dönüş iki çift hâlinde hücrelerin yerini değiştirir, bu yüzden sabit bir desende her çift tek renktir: 4 desen. Böylece
$$ \frac{16 + 2 + 4 + 2}{4} = 6 . $$
:::

Örnekteki düzen genel olarak geçerlidir. $g$ hücreleri permüte ettiğinde bir boyama, ancak ve ancak $g$'nin her devri üzerinde sabitse $g$ tarafından sabit tutulur. Böylece $k$ renkle $|X^g| = k^{c(g)}$ olur. Burada $c(g)$, $g$'nin hücreler üzerindeki devir sayısıdır ve sabit hücreler de sayılır.

## Kolyeler

$k$ renkten $n$ boncuklu bir kolye, halkayı döndürerek elde edilen $\mathbb{Z}/n$ etkisinin $k^n$ boncuk dizisi üzerindeki bir yörüngesidir. $i$ adımlık dönüş, $n$ konumu her biri $n / \gcd(i, n)$ uzunluğunda $\gcd(i, n)$ devire ayırır. Böylece Burnside lemması kolye sayısı için şunu verir:
$$ N(n, k) = \frac{1}{n} \sum_{i = 0}^{n - 1} k^{\gcd(i, n)} $$ {#eq:act-necklaces}
Burada $N(n, k)$, $k$ renkten $n$ boncuklu kolyelerin sayısıdır.

::: example ex:act-necklaces (Altı boncuk)
$n = 6$ ve $k = 2$ için $0, 1, 2, 3, 4, 5$ adımlık dönüşler sırasıyla $2^6, 2^1, 2^2, 2^3, 2^2, 2^1$ diziyi sabit tutar, dolayısıyla
$$ N(6, 2) = \frac{64 + 2 + 4 + 8 + 4 + 2}{6} = \frac{84}{6} = 14 . $$
@fig:act-necklaces içindeki resim 14 kolyeyi gösterir. Yörünge boyutları olan $1, 1, 2, 3, 3$ ve dokuz tane 6'nın toplamı 64 eder.
:::

::: figure fig:act-necklaces {fig=a3-act-necklaces width=0.95}
İki renkten altı boncuklu 14 kolye. Her halkanın altında yörüngesinin boyutu yazılıdır: halkayı döndürünce o halkayı veren dizilerin sayısı.
:::

$n = p$ asal olduğunda $0 < i < p$ için $\gcd(i, p) = 1$ olur ve @eq:act-necklaces, $N(p, k) = (k^p + (p - 1)k) / p$ biçimini alır. Bu bir tam sayıdır, dolayısıyla $p$, $k^p - k$'yi böler. Bu, Fermat'nın küçük teoremidir (@thm:fermat-little). F1'de bu teoremin ardından gelen boncuk ispatı, yani @fig:necklaces içindeki resimde gösterilen ve @exr:pc-necklace-proof alıştırmasında ayrıntılı yazılan ispat, bu yörünge sayımının aynısıdır.

## Küp

::: example ex:act-cube-colourings (Bir küpün yüzlerini boyamak)
Bir küpün 24 dönmesi (@ex:act-solids) onun 6 yüzünü permüte eder. Dönmeleri @fig:act-cube-axes içindeki resimdeki gibi eksenlerine göre ayırın ve yüzler üzerindeki devirleri sayın.

1. Birim eleman: 6 devir.
2. Yüz eksenleri etrafındaki 6 çeyrek dönüş: eksen üzerindeki iki yüz yerinde kalır, diğer dört yüz bir 4-devir oluşturur; 3 devir.
3. Yüz eksenleri etrafındaki 3 yarım dönüş: 2 sabit yüz ve iki tane 2-devir; 4 devir.
4. Köşe eksenleri etrafındaki, üçte bir dönüş yapan 8 dönme: iki tane 3-devir; 2 devir.
5. Ayrıt eksenleri etrafındaki 6 yarım dönüş: üç tane 2-devir; 3 devir.

$k$ renkle Burnside lemması şunu verir:
$$ \frac{k^6 + 6k^3 + 3k^4 + 8k^2 + 6k^3}{24} = \frac{k^6 + 3k^4 + 12k^3 + 8k^2}{24} . $$
$k = 2$ için bu $(64 + 48 + 96 + 32)/24 = 240/24 = 10$, $k = 3$ için $(729 + 243 + 324 + 72)/24 = 1368/24 = 57$ eder.
:::

::: pitfall pit:act-burnside-group (Doğru grubu kullanın)
Sayım gruba bağlıdır. Küpü yansıtmaya da izin verirseniz grubun 48 elemanı olur ve birbirinin ayna görüntüsü olan bazı boyama çiftleri aynı yörüngeye girer. 2 renkle yine 10 bulursunuz, çünkü yüzlerin her 2-boyamasının, bir dönmenin ulaştığı bir ayna görüntüsü vardır. Daha çok renkle sayılar farklı olur. Kolyelerde, ters çevirmeye de izin verilen bir halka bileziktir ve grup $\mathbb{Z}/n$ değil, $D_n$'dir.
:::

## Sayımı hesaplamak

::: algorithm alg:act-burnside (Yörüngeleri sabit noktalarla sayın)
Girdi: $\{0, \dots, n - 1\}$ üzerindeki sonlu bir permütasyon grubu $G$'nin elemanlarının listesi. Çıktı: yörünge sayısı.

1. Her $g$ için $g(i) = i$ olan $i$ noktalarını sayın.
2. Sayıları toplayın ve toplamı $|G|$'ye bölün.
:::

```go file=examples/A3/orbit/orbit.go region=burnside
sum := 0
for _, g := range elems {
    sum += Fixed(g)
}
return sum / len(elems) // the sum is a multiple of |G|
```

Fonksiyon grubun bütün elemanlarını alır, bu yüzden yalnızca küçük gruplar için kullanışlıdır. Boyamaları saymak için program önce hücrelerin her $g$ permütasyonunu, onun $k^n$ boyama üzerinde doğurduğu permütasyona çevirir (`Induced` fonksiyonu), sonra `CountOrbits` fonksiyonunu çağırır. Testler ızgarayı, $n \leq 7$ için kolyeleri (yörüngelerin kaba kuvvetle sayımına karşı) ve küpün iki sayımını kontrol eder.

[George Pólya]{.idx} sayımı 1937'de bir yönteme dönüştürdü [@polya1937]. Her $g$ için her uzunluktaki devirlerin sayısını tek bir polinomda, grubun devir indeksinde toplar. Bu polinomda yerine koymak, boyamaları her rengin kaç kez kullanıldığına göre sayar. @exr:act-polya başlangıcı verir.

::: check chk:act-counting
1. 2 renkten 4 boncuklu kaç kolye vardır? Izgarayla karşılaştırın.
2. 2'ye 2'lik bir ızgaranın hücrelerini 3 renkle, dönmeler farkıyla farklı olacak şekilde boyamanın kaç yolu vardır?
3. Düzgün bir dörtyüzlünün dönmeleri onun 4 yüzünü permüte eder. Yüzleri 2 renkle, dönmeler farkıyla farklı olacak şekilde boyamanın kaç yolu vardır?
:::
