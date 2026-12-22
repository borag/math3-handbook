---
title: İyi sıralamaları karşılaştırmak
source: content/F3-set-theory/03-well-orders-ordinals/03-wo-comparison.md
source_hash: "a01bf404"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

İki sonlu küme büyüklüklerine göre karşılaştırılabilir: elemanları birer birer eşleştirin ve hangi kümenin önce bittiğine bakın. İki iyi sıralama için de aynı fikir sayma olmadan işe yarar. Birinin en küçük elemanını ötekinin en küçük elemanıyla eşleştirin, sonra bir sonrakini bir sonrakiyle eşleştirin ve böyle sürdürün. $\mathbb{N} \cup \{\infty\}$ içindeki $\infty$ gibi hemen öncesinde bir eleman bulunmayan bir noktada, onu öteki sıralamanın henüz kullanılmamış en küçük elemanıyla eşleştirin. Bu kısmın teoremi, sürecin iyi tanımlı olduğunu ve üç yoldan birinde bittiğini söyler.

## Karşılaştırma teoremi

::: theorem thm:wo-comparison (İyi sıralamaların karşılaştırılması)
$A$ ve $B$ iyi sıralı kümeler olsun. O zaman şunlardan tek biri doğrudur:

1. $A \cong B$;
2. bir $b \in B$ için $A \cong B_b$;
3. bir $a \in A$ için $A_a \cong B$.

Her durumda izomorfizma tektir; madde 2 ya da madde 3'teki durumda $b$ ya da $a$ noktası da tektir.
:::

İspat eşleştirmeyi adım adım kurmaz. Bütün eşleştirmeyi bir kerede, bir ikili kümesi olarak yazar. $A$'nın $a$ noktasının altındaki parça, $B$'nin $b$ noktasının altındaki parçayla aynı biçimdeyse $a$ noktası $b$ noktasına gider. Sonra bu ikili kümesinin başlangıç dilimleri arasında bir izomorfizma olduğunu ve iki dilimden birinin bütün sıralama olduğunu denetler.

::: proof
$f$ şu küme olsun:
$$ f = \{(a, b) \in A \times B : A_a \cong B_b\} . $$ {#eq:wo-matching}
*Adım 1: $f$ birebir bir fonksiyondur.* $(a, b)$ ve $(a, b')$ ikilileri $f$ içindeyse $B_b \cong A_a \cong B_{b'}$ olur, dolayısıyla @prop:wo-segments-distinct gereğince $b = b'$ olur. Aynı biçimde $f$ içindeki $(a, b)$ ve $(a', b)$ ikilileri $a = a'$ verir. $D \subseteq A$, $f$'nin tanım kümesi ve $R \subseteq B$ görüntü kümesi olsun.

*Adım 2: $f$ artandır.* $(a, b) \in f$ ve $a' < a$ olsun. $g : A_a \to B_b$ izomorfizma olsun. $g$, $A_a$'nın $A_{a'}$ dilimini $B_b$'nin $g(a')$ altındaki dilimine örten biçimde götürür, yani $A_{a'} \cong B_{g(a')}$ olur. Demek ki $a' \in D$ ve $f(a') = g(a') < b = f(a)$. Bu iki şeyi gösterir: $D$, $A$'nın bir başlangıç dilimidir ve $f$ artandır. $A$ ile $B$'nin rolleri değiştirilerek yapılan aynı akıl yürütme, $R$'nin $B$'nin bir başlangıç dilimi olduğunu gösterir. Böylece $f$, $D$'yi $R$ üzerine götüren bir izomorfizmadır.

*Adım 3: $D = A$ ya da $R = B$.* Öyle olmasın. O zaman @prop:wo-segments-are-wa gereğince bir $a$ ve bir $b$ için $D = A_a$ ve $R = B_b$ olur. Şimdi $f$, $A_a$'yı $B_b$ üzerine götüren bir izomorfizma olduğundan $(a, b) \in f$ olur ve $a \in D = A_a$ çıkar. Bu yanlıştır.

*Adım 4: üç durum.* $D = A$ ve $R = B$ ise $A \cong B$ olur. $D = A$ ve $R \ne B$ ise bir $b$ için $R = B_b$ olur ve $A \cong B_b$ çıkar. $D \ne A$ ise $R = B$ olur ve $A_a \cong B$ çıkar.

*Adım 5: yalnızca bir durum geçerlidir.* $A \cong B$ ve $A \cong B_b$ ise $B \cong B_b$ olur ve bu @prop:wo-no-segment-iso ile çelişir. $A_a \cong B$ ve $A \cong B_b$ ise $g : A \to B_b$ bir izomorfizma olsun. $g$, $A_a$'yı $B_b$'nin bir dilimi olan $B_{g(a)}$ üzerine götürür, dolayısıyla $B \cong A_a \cong B_{g(a)}$ olur ve bu yine @prop:wo-no-segment-iso ile çelişir. $A \cong B$ ve $A_a \cong B$ durumu, rolleri değiştirilmiş birinci durumdur. İzomorfizmanın tekliği @prop:wo-iso-unique ile, $a$ ya da $b$'nin tekliği @prop:wo-segments-distinct ile gelir.
:::

::: lean thm:wo-comparison
:::

@eq:wo-matching ile verilen $f$ kümesi, $A \times B$'nin bir alt kümesi olarak, ayırma ile bir kümedir (@def:zfc-separation). İspat hiçbir seçim yapmaz: her ikili ya $f$ içindedir ya değildir ve bu, hiçbir seçime bağlı olmayan bir özellikle belirlenir. Bölüm 4 bu türden dönüşümleri sonlu ötesi özyinelemeyle kurar ve yukarıdaki ispat bu yöntemin erken bir örneğidir.

@fig:wo-comparison içindeki resim madde 2'deki durumu gösterir. Eşleştirme her doğal sayıyı kendisine, $A$ içinde $\mathbb{N}$ kopyasından sonraki ilk noktayı $B$ içinde ondan sonraki ilk noktaya, ikinciyi ikinciye götürür. Sonra $A$ biter, $B$ sürer.

::: figure fig:wo-comparison {fig=f3-wo-comparison width=0.85}
Aşağıdan eşleştirilmiş iki iyi sıralama. $A$ sıralaması iki noktası fazla olan bir $\mathbb{N}$ kopyasıdır, $B$ ise beş noktası fazla olan bir $\mathbb{N}$ kopyasıdır. Eşleştirme $A$'nın her noktasını $B$'de altındaki noktaya bağlar. $B$'nin son bağlanan noktadan sonraki noktaları renklidir: $A$, $B$'nin üçüncü fazla noktasının altındaki dilimle izomorftur.
:::

## İyi sıralamalar üzerinde bir ön sıralama

$A$, $B$ ile ya da bir başlangıç dilimi $B_b$ ile izomorfsa $A \preceq B$ yazın. Karşılaştırma teoremi, herhangi iki iyi sıralama için $A \preceq B$ ya da $B \preceq A$ olduğunu söyler. Ayrıca $A \preceq B$ ve $B \preceq A$ birlikte $A \cong B$ verir: yoksa üç durumdan ikisi aynı anda geçerli olurdu. Demek ki iyi sıralamalar, izomorfizma farkıyla, bir doğrusal sıralama oluşturur. Sonraki kısımlar bu sıralamanın sınıflarını kümeler, yani ordinaller yapar.

::: pitfall
$\preceq$ sıralaması bir başlangıç dilimi üzerine izomorfizma ister, herhangi bir alt küme üzerine değil. $\mathbb{N}$ sıralaması, $\{0, 1\} \times \mathbb{N}$ kümesinin bir başlangıç dilimi olan $\{0\} \times \mathbb{N}$ alt kümesiyle izomorftur. Bir başlangıç dilimi olmayan $\{1\} \times \mathbb{N}$ alt kümesiyle de izomorftur. İyi sıralamalar için iki kavram sonunda uyuşur: $A$, $B$'nin herhangi bir alt kümesiyle izomorfsa $A \preceq B$ olur (@exr:wo-order-preserving-type).
:::

## Sonlu iyi sıralamaları karşılaştırmak

Sonlu iyi sıralamalarda @eq:wo-matching eşleştirmesi, @alg:wo-check listelerinin paralel okunmasıdır. $A$'nın $k$-ıncı elemanının altında $k$ eleman vardır, bu yüzden onun dilimi $B$'nin $k$-ıncı elemanının dilimiyle izomorftur.

::: algorithm alg:wo-compare (İki sonlu iyi sıralamayı karşılaştırın)
1. $A$ ve $B$'yi @alg:wo-check ile artan sırada $a_0 < a_1 < \dots < a_{m-1}$ ve $b_0 < b_1 < \dots < b_{n-1}$ olarak listeleyin
2. $i = 0, 1, \dots, \min(m, n) - 1$ için
3. | $f(a_i) = b_i$ yapın
4. $m = n$ ise: $f$ ve “$A \cong B$” döndürün
5. $m < n$ ise: $f$ ve “$A \cong B_{b_m}$” döndürün
6. $f$ ve “$A_{a_n} \cong B$” döndürün; burada $f$, $A_{a_n}$'yi $B$ üzerine götüren izomorfizmadır
:::

`examples/F3/wellorder` paketinin `Compare` Go fonksiyonu aynı işi yapar. Eşleştirmeyi bir `map` olarak, durumu da $0$, $-1$ ya da $+1$ olarak döndürür:

```go file=examples/F3/wellorder/wellorder.go region=compare
f := map[int]int{}
i := 0
for i < len(la) && i < len(lb) {
    f[la[i]] = lb[i] // the least element not yet matched goes to the least element not yet used
    i++
}
switch {
case i == len(la) && i == len(lb):
    return f, 0, true
case i == len(la):
    return f, -1, true // a runs out first: f maps a onto the segment of b below lb[i]
default:
    return f, +1, true // b runs out first
}
```

Paketin testi rastgele sonlu iyi sıralama çiftleri kurar ve durumun büyüklüklerle uyuştuğunu denetler: $m = n$ olduğunda $0$, $m < n$ olduğunda $-1$ ve $m > n$ olduğunda $+1$. Sonlu sıralamalar için karşılaştırma teoremi bundan fazlasını söylemez. Asıl içeriği, büyüklüklerin konuyu çözmediği sonsuz durumdadır; @ex:wo-isomorphisms bunu gösterir.

::: check chk:wo-comparison
1. $A = \mathbb{N} \cup \{\infty\}$ ve $B = \{0, 1\} \times \mathbb{N}$ için @thm:wo-comparison içindeki hangi durum geçerlidir? $b$ ya da $a$ noktasını verin.
2. İspatta, $f$'nin tanım kümesi $D$ neden $A$'nın bir başlangıç dilimidir?
3. @alg:wo-compare algoritmasını $A$: $2 < 0 < 1$ ve $B$: $1 < 3 < 0 < 2$ üzerinde çalıştırın.
:::
