---
title: İzomorfizmalar
source: content/A1-linear-algebra/06-linear-maps/06-isomorphisms.md
source_hash: "f531a3b9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$3 - x + 2x^2$ polinomu ile $(3, -1, 2)$ vektörü farklı nesnelerdir. Ama $\mathcal{P}_2$ içindeki toplamlar ve skaler katlarla yapılan her hesabın, katsayılar üzerinde yapılan ve $\mathbb{R}^3$ içinde geçen bir ikizi vardır. Bölüm 5 bunu, polinomların bağımsızlığını yok etme ile test etmek için kullandı. Bu kısım eşleşmeye bir ad verir ve aynı sonlu boyuta sahip herhangi iki uzay arasında böyle bir eşleşmenin bulunduğunu gösterir.

::: definition def:isomorphism (İzomorfizma)
Bir **izomorfizma** (isomorphism), birebir ve örten olan bir $T \colon V \to W$ doğrusal dönüşümüdür. $V$ ile $W$ vektör uzaylarını $V$'den $W$'ye bir izomorfizma varsa izomorf diye adlandırırız ve bu durumda $V \cong W$ yazarız.
:::

::: lean def:isomorphism
:::

Bir izomorfizma, $V$'nin her vektörünü $W$'nin tek bir vektörüyle eşler ve toplamlara ve skaler katlara uyar. Böylece iki uzay aynı yapıya sahiptir: $V$ içindeki toplamlar ve skaler katlar hakkındaki her önerme, eşlenen vektörlerle $W$ içinde doğru bir önermeye dönüşür. Sözcük, Yunancada “eşit biçim” anlamına gelen sözcükten gelir.

Birebir örten bir dönüşümün, onu geri alan bir ters dönüşümü vardır: $T^{-1} \colon W \to V$, öyle ki $T^{-1}(T\mathbf{v}) = \mathbf{v}$ ve $T(T^{-1}\mathbf{w}) = \mathbf{w}$. Bir izomorfizmada ters dönüşüm de doğrusaldır, yani eşleşme iki yönlüdür.

::: proposition prop:inverse-linear (Ters doğrusaldır)
$T \colon V \to W$ bir izomorfizma ise ters dönüşümü $T^{-1} \colon W \to V$ doğrusaldır ve bir izomorfizmadır. Yani $S = T^{-1}$, $V$ üzerinde $S \circ T = I$ ve $W$ üzerinde $T \circ S = I$ olan bir doğrusal dönüşümdür.
:::

::: proof
$\mathbf{w}_1$, $\mathbf{w}_2$, $W$ içinde olsun ve $\mathbf{v}_i = T^{-1}\mathbf{w}_i$ alalım. $T$ doğrusal olduğundan $T(\mathbf{v}_1 + \mathbf{v}_2) = \mathbf{w}_1 + \mathbf{w}_2$ olur. Demek ki $\mathbf{v}_1 + \mathbf{v}_2$, $T$'nin $\mathbf{w}_1 + \mathbf{w}_2$'ye gönderdiği vektördür, yani $T^{-1}(\mathbf{w}_1 + \mathbf{w}_2) = T^{-1}\mathbf{w}_1 + T^{-1}\mathbf{w}_2$. Aynı biçimde $T(c\mathbf{v}_1) = c\mathbf{w}_1$ eşitliği $T^{-1}(c\mathbf{w}_1) = c\,T^{-1}\mathbf{w}_1$ sonucunu verir. Birebir örten bir dönüşümün tersi de birebir örtendir, bu yüzden $T^{-1}$ bir izomorfizmadır.
:::

::: lean prop:inverse-linear
:::

::: example ex:isomorphisms (İzomorfizmalar)
1. $\mathcal{B}$, $V$ için $n$ vektörlü bir taban olsun. $V$'den $\mathbb{R}^n$'ye giden $\mathbf{v} \mapsto [\mathbf{v}]_{\mathcal{B}}$ koordinat dönüşümü, @prop:coordinates-linear gereğince doğrusal ve birebir örtendir, dolayısıyla bir izomorfizmadır. Tersi, $(c_1, \dots, c_n)$'yi $c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$'ye gönderir.
2. $a_0 + a_1x + \dots + a_nx^n \mapsto (a_0, a_1, \dots, a_n)$ katsayı dönüşümü $\mathcal{P}_n \cong \mathbb{R}^{n+1}$ olduğunu gösterir. Bir matrisin elemanlarını satır satır arka arkaya yazmak $\mathbb{R}^{m \times n} \cong \mathbb{R}^{mn}$ olduğunu gösterir.
3. $\mathbb{R}^3$ içindeki $x + y + z = 0$ düzlemi $\mathbb{R}^2$ ile izomorftur: $(s, t) \mapsto (s, t, -s - t)$ dönüşümü doğrusaldır, birebirdir ve düzlemin her noktasına ulaşır.
4. Tersinir her $n \times n$ matrisi $A$, $\mathbb{R}^n$'den kendisine bir izomorfizma verir ve bunun ters dönüşümü $A^{-1}$'in dönüşümüdür.
:::

Bir izomorfizma, toplamların ve skaler katların ifade edebildiği her şeyi korur. Bağımsız bir listeyi bağımsız bir listeye, geren bir listeyi geren bir listeye, bir tabanı bir tabana gönderir. Her alt uzayı aynı boyutlu bir alt uzaya gönderir. İspatlar @exr:isomorphism-basis içinde isteniyor. Koordinat dönüşümünün, $V$ hakkındaki soruları cevapları değiştirmeden $\mathbb{R}^n$ hakkındaki sorulara çevirmesinin nedeni budur.

## Boyuta göre sınıflandırma

İki uzay ne zaman izomorftur? Sonlu boyutlu uzaylar için tek bir sayı karar verir.

::: theorem thm:isomorphic-iff-dimension (İzomorf uzaylar)
Sonlu boyutlu iki vektör uzayı $V$ ve $W$, ancak ve ancak $\dim V = \dim W$ ise izomorftur.
:::

::: proof
$T \colon V \to W$ bir izomorfizma olsun. Çekirdeği $\{\mathbf{0}\}$, görüntüsü $W$'dir, bu yüzden @eq:rank-nullity-maps eşitliği $\dim V = 0 + \dim W$ verir. Tersine, $\dim V = \dim W = n$ olsun; $V$'nin tabanı $\mathbf{v}_1, \dots, \mathbf{v}_n$ ve $W$'nin tabanı $\mathbf{w}_1, \dots, \mathbf{w}_n$ olsun. @prop:map-from-basis gereğince $T\mathbf{v}_i = \mathbf{w}_i$ olan bir $T$ doğrusal dönüşümü vardır. Görüntüsü, bütün $\mathbf{w}_i$'leri içeren bir alt uzaydır, yani $W$'dir. Demek ki $T$ örtendir ve @cor:injective-iff-surjective gereğince birebirdir de.
:::

::: lean thm:isomorphic-iff-dimension
:::

Böylece izomorfizma farkıyla, her $n$ sonlu boyutu için tek bir gerçek vektör uzayı vardır ve $\mathbb{R}^n$ bunun bir modelidir. $\mathcal{P}_5$, $\mathbb{R}^{2 \times 3}$ ve $\mathbb{R}^6$ uzayları tek bir uzayın üç yüzüdür. Bölüm 2 ve 3'teki matris hesaplarının bütün sonlu boyutlu uzaylara uygulanmasının nedeni budur.

İspattaki izomorfizma, iki tabanın seçimine bağlıdır. Genelde en iyi bir seçim yoktur ve farklı seçimler farklı izomorfizmalar verir. $n$ boyutlu bir $V$ uzayı $\mathbb{R}^n$'ye eşit değildir: ancak bir taban seçtikten sonra $\mathbb{R}^n$ olur.

::: pitfall pit:isomorphic-not-equal
İzomorf uzaylar aynı uzay değildir. $\mathbb{R}^3$ içindeki $z = 0$ düzlemi $\mathbb{R}^2$ ile izomorftur, ama vektörlerinin üç elemanı vardır ve $\mathbb{R}^2$ değildir. Ayrıca $\mathbb{R}^2$, $\mathbb{R}^3$'ün alt uzayı değildir; oysa $\mathbb{R}^3$'ün ona izomorf birçok alt uzayı vardır.
:::

::: pitfall pit:bijection-not-isomorphism
Birebir örten bir dönüşüm, yalnızca doğrusalsa izomorfizmadır. $\mathbb{R}$'den kendisine giden $x \mapsto x^3$ dönüşümü birebir örtendir ama doğrusal değildir, bu yüzden izomorfizma değildir. Bu kısmın teoremleri onun hakkında bir şey söylemez.
:::

Sonlu boyut yoksa bir uzay, kendisinin öz bir alt uzayına izomorf olabilir. Bütün dizilerin uzayındaki sağa kaydırma $R$ birebirdir, bu yüzden o uzaydan kendi görüntüsüne, yani 0 ile başlayan dizilere bir izomorfizmadır. @prop:subspace-dimension gereğince hiçbir sonlu boyutlu uzay bu özelliğe sahip değildir.

## Tersinir matris teoremi

$n \times n$ boyutlu bir $A$ matrisi, $\mathbb{R}^n$ üzerinde bir operatör verir. Bu operatör ancak ve ancak dönüşümün tersi varsa bir izomorfizmadır; ters dönüşüm de @prop:inverse-linear gereğince doğrusaldır ve @thm:matrix-of-map gereğince bir matrisi vardır. Yani $A$, ancak ve ancak dönüşümü bir izomorfizma ise tersinirdir. Bu bölümün ve Bölüm 5'in sonuçları bu özelliğin daha birçok biçimini verir. Hepsini, Bölüm 3'teki @thm:invertible-elementary teoremini genişleten tek bir teoremde topluyoruz.

::: theorem thm:invertible-matrix (Tersinir matris teoremi)
$n \times n$ boyutlu bir $A$ matrisi için şu önermeler denktir:

1. $A$ tersinirdir;
2. $A\mathbf{x} = \mathbf{0}$ sisteminin tek çözümü $\mathbf{x} = \mathbf{0}$'dır;
3. $A$'nın sütunları doğrusal bağımsızdır;
4. $A$'nın sütunları $\mathbb{R}^n$'yi gerer;
5. $A$'nın rankı $n$'dir;
6. $A$'nın indirgenmiş basamak biçimi $I$'dır;
7. $A$ elemanter matrislerin çarpımıdır.
:::

::: proof
1, 2, 6 ve 7. önermeler @thm:invertible-elementary gereğince denktir. 2. önerme, sütunların $\mathbf{0}$ veren tek $x_1\mathbf{a}_1 + \dots + x_n\mathbf{a}_n$ doğrusal bileşiminin bütün $x_j = 0$ olan bileşim olduğunu söyler; bu da 3. önermedir. 2. önerme ayrıca $A$'nın dönüşümünün çekirdeğinin $\{\mathbf{0}\}$ olduğunu, yani birebir olduğunu söyler. 4. önerme, sütun uzayının $\mathbb{R}^n$ olduğunu, yani dönüşümün örten olduğunu söyler. @cor:injective-iff-surjective gereğince bu ikisi denktir. Son olarak rank, sütun uzayının boyutudur ve @prop:subspace-dimension gereğince $\mathbb{R}^n$'nin bir alt uzayı ancak ve ancak $\mathbb{R}^n$ ise $n$ boyutludur. Böylece 4 ve 5. önermeler denktir.
:::

Bir matrisin tersinir olduğunu göstermek için yedi önermeden herhangi birini kontrol etmek yeter; o zaman ötekilerin hepsi de geçerlidir. Liste sonraki bölümlerde büyür. Bölüm 7 $\det A \neq 0$ önermesini, Bölüm 8 ise 0'ın $A$'nın bir özdeğeri olmadığı önermesini ekler. $A$'nın satırları da listeye katılabilir, çünkü $A$ ancak ve ancak $A^{\mathsf T}$ tersinir ise tersinirdir: $A$'nın satırları bağımsızdır ve $\mathbb{R}^n$'yi gerer.

::: example ex:invertible-matrix (Teoremi kullanmak)
$(1, 2, 3)$, $(0, 1, 4)$ ve $(5, 6, 0)$ sütunları, ancak ve ancak bağımsızlarsa $\mathbb{R}^3$'ü gerer. Bu sütunlardan oluşan matris üzerinde yok etme üç pivot verir, yani rank 3'tür ve @thm:invertible-matrix gereğince sütunlar $\mathbb{R}^3$'ün bir tabanıdır. $\mathbb{R}^3$'ü gerdiklerini ayrıca göstermemize gerek kalmadı.
:::

Bu kitabın Lean kütüphanesinde tersinir matris teoremi, Mathlib'in `TFAE` biçimindeki tek bir önermesidir: hepsi birbirine denk yedi önermenin listesi. İspatı, kütüphanenin Bölüm 3'ten zaten ispatladığı dört önermeyi ve Mathlib'in bir matrisin rankı ile sütunları hakkındaki sonuçlarını kullanır.

::: lean thm:invertible-matrix
:::

::: check chk:isomorphisms
1. Şu uzaylardan hangileri izomorftur: $\mathbb{R}^6$, $\mathcal{P}_5$, $\mathcal{P}_6$, $\mathbb{R}^{2 \times 3}$, $\mathbb{R}^{3 \times 3}$?
2. $(x, y) \mapsto (x + y,\ x - y)$ dönüşümünün $\mathbb{R}^2$ üzerinde bir izomorfizma olduğunu gösterin ve tersini bulun.
3. $\begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$ matrisinin sütunları $\mathbb{R}^2$'yi gerer mi? @thm:invertible-matrix teoremini kullanın.
:::
