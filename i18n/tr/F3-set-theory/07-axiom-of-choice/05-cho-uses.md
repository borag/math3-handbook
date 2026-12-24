---
title: Zorn lemmasının uygulamaları
source: content/F3-set-theory/07-axiom-of-choice/05-cho-uses.md
source_hash: "84330300"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda Zorn lemmasını üç kez uygularız. Her ispat aynı biçimdedir. Kısmi nesnelerden oluşan bir aileyi kapsama ile sıralarsınız, bir zincirin birleşiminin yine bir kısmi nesne olduğunu gösterirsiniz ve maksimal bir kısmi nesnenin tamamlanmış olduğunu gösterirsiniz.

## Doğrusal genişlemeler

Bir $A$ kümesi üzerindeki $\le$ kısmi sıralamasının doğrusal genişlemesi, onu kapsayan bir $\preceq$ tam sıralamasıdır: $x \le y$ ise $x \preceq y$ olur. Sonlu kümeler için aşağıdaki algoritma bir tane kurar ve hiç seçim kullanmaz.

::: algorithm alg:cho-linear-extension (Sonlu bir kısmi sıralı kümenin doğrusal genişlemesi)
1. girdi: sonlu bir kısmi sıralı küme $(A, \le)$
2. $L$ boş liste olsun
3. $A$'nın $L$ içinde olmayan bir noktası kaldıkça: $L$ içinde olmayan noktalar arasında minimal olan bir noktayı $L$'nin sonuna ekleyin
4. $L$'yi döndürün
:::

Boş olmayan her sonlu kısmi sıralı kümenin bir minimal elemanı vardır, bu yüzden 3. adım her zaman bir nokta bulur. $x < y$ ise $x$ henüz listelenmemişken $y$ minimal değildir, bu yüzden $x$ önce gelir. `examples/F3/zorn` paketi her adımda en küçük minimal noktayı alır, böylece sonuç her çalıştırmada aynı olur:

```go file=examples/F3/zorn/zorn.go region=linext
left := make([]bool, p.N) // the points not yet listed
for x := range left {
    left[x] = true
}
var out []int
for len(out) < p.N {
    for x := 0; x < p.N; x++ {
        if left[x] && minimalIn(p, left, x) {
            out = append(out, x) // x is minimal among the points left
            left[x] = false
            break
        }
    }
}
return out
```

@fig:cho-szpilrajn içindeki resim, sonucu $12$'nin bölenleri üzerinde gösteriyor. Aynı paket, $n$ noktalı bir kısmi sıralı kümenin doğrusal genişlemelerini aşağı doğru kapalı, sayısı en çok $2^n$ olan kümeler üzerinden sayar. $12$'nin bölenlerinin $5$ doğrusal genişlemesi vardır. Sonsuz kümelerde döngünün yerini Zorn lemması alır.

::: figure fig:cho-szpilrajn {fig=f3-cho-szpilrajn width=0.55}
$12$'nin bölenleri bölünebilme ile sıralanmış ve @alg:cho-linear-extension algoritmasının verdiği $1, 2, 3, 4, 6, 12$ doğrusal genişlemesi. Bölünebilme sıralamasının toplam $5$ doğrusal genişlemesi vardır.
:::

::: theorem thm:cho-szpilrajn (Szpilrajn genişleme teoremi)
Seçim aksiyomunu varsayın. Bir $A$ kümesi üzerindeki her kısmi sıralamanın bir doğrusal genişlemesi vardır.
:::

::: proof
$R$, $A$ üzerinde bir kısmi sıralama olsun. $P$, $A$ üzerinde $R$'yi kapsayan kısmi sıralamaların kümesi olsun ve kapsama ile sıralansın. $P$, $R$'yi içerir. $C$, $P$ içinde boş olmayan bir zincir olsun ve $S = \bigcup C$ olsun. $C$ bir zincir olduğundan $S$'nin herhangi iki ikilisi $C$'nin aynı bir elemanında bulunur. Böylece $S$ yansıyan, ters simetrik ve geçişkendir ve $S \in P$, $C$'nin bir üst sınırıdır. Zorn lemması gereğince $P$'nin bir $M$ maksimal elemanı vardır.

$M$'nin tam olmadığını varsayın. Ne $a \mathrel{M} b$ ne de $b \mathrel{M} a$ olacak şekilde $a$, $b$ alın. Şunu tanımlayın:

$$
M' = M \cup \{(x, y) : x \mathrel{M} a \text{ ve } b \mathrel{M} y\}.
$$

O zaman $M'$, $(a, b)$ ikilisini içerir, yani $M$'den büyüktür. @exr:cho-szpilrajn-step alıştırmasında $M'$'nin bir kısmi sıralama olduğunu kontrol etmeniz isteniyor. Bu, $M$'nin maksimalliğiyle çelişir. Demek ki $M$ tamdır ve $R$'nin bir doğrusal genişlemesidir.
:::

::: lean thm:cho-szpilrajn
:::

Edward Szpilrajn teoremi 1930'da ispatladı [@szpilrajn1930].

## Sonlu karakter

Birçok küme ailesi şu biçimdedir: bir küme ancak ve ancak her sonlu parçası ailenin içindeyse ailenin içindedir.

::: definition def:cho-finite-character (Sonlu karakter)
Bir $\mathcal{F}$ küme ailesi şu koşulu sağlıyorsa **sonlu karakter** (finite character) taşır: her $X$ kümesi için, ancak ve ancak $X$'in her sonlu alt kümesi $\mathcal{F}$ içindeyse $X \in \mathcal{F}$ olur.
:::

::: lean def:cho-finite-character
:::

Bir kısmi sıralı kümenin zincirleri sonlu karakterli bir aile oluşturur, çünkü iki elemanlı her alt küme zincirse küme de zincirdir. Bir çizgenin bağımsız kümeleri ve bir vektör uzayının doğrusal bağımsız kümeleri de öyledir. Sonlu karakterli boş olmayan bir aile $\emptyset$'i içerir, çünkü $\emptyset$ her elemanın sonlu bir alt kümesidir.

::: proposition prop:cho-tukey (Tukey lemması)
Seçim aksiyomunu varsayın. Sonlu karakterli boş olmayan her ailenin kapsamaya göre bir maksimal elemanı vardır.
:::

Bu önermeye **Tukey lemması** (Tukey's lemma) diyoruz.

::: proof
$\mathcal{F}$'yi kapsama ile sıralayın. Boş zincirin üst sınırı $\emptyset \in \mathcal{F}$'dir. $C$, $\mathcal{F}$ içinde boş olmayan bir zincir olsun ve $U = \bigcup C$ olsun. $U$'nun sonlu bir $\{u_1, \dots, u_k\}$ alt kümesinde her $u_j$, $C$'den bir $X_j$ içindedir. $X_1, \dots, X_k$ kümeleri iç içedir, bu yüzden bunların en büyüğü bütün $u_j$'leri içerir. Böylece $U$'nun her sonlu alt kümesi $C$'nin bir elemanının alt kümesidir ve sonlu karakter gereğince $\mathcal{F}$ içindedir. Demek ki $U \in \mathcal{F}$. Zorn lemması gereğince $\mathcal{F}$'nin bir maksimal elemanı vardır.
:::

::: lean prop:cho-tukey
:::

::: proposition prop:cho-hausdorff (Hausdorff maksimallik ilkesi)
Seçim aksiyomunu varsayın. Her kısmi sıralı kümede her zincir, bir maksimal zincirin alt kümesidir.
:::

Bu önermeye **Hausdorff maksimallik ilkesi** (Hausdorff maximal principle) diyoruz.

::: proof
$C$, $P$ içinde bir zincir olsun. $\mathcal{F}$, $C \cup X$ bir zincir olacak şekildeki $X \subseteq P \setminus C$ kümelerinin ailesi olsun. Bu aile $\emptyset$'i içerir ve sonlu karakterlidir, çünkü $X$'in her sonlu $X_0$ alt kümesi için $C \cup X_0$ zincirse $C \cup X$ de zincirdir. Tukey lemması gereğince $\mathcal{F}$'nin bir $X$ maksimal elemanı vardır ve $C \cup X$, $C$'yi içeren bir maksimal zincirdir.
:::

::: lean prop:cho-hausdorff
:::

::: example ex:cho-independent-set (Maksimal bir bağımsız küme)
Bir çizgenin köşelerinden oluşan bir küme, köşelerinden hiçbir ikisini bir ayrıt birleştirmiyorsa bağımsızdır. Bir küme ancak ve ancak iki elemanlı her alt kümesi bağımsızsa bağımsızdır, bu yüzden bağımsız kümeler sonlu karakterlidir. Tukey lemması gereğince her çizgenin maksimal bir bağımsız kümesi vardır. Sonlu bir çizge için @alg:cho-maximal-chain algoritmasının açgözlü döngüsü, “karşılaştırılabilir” yerine “komşu değil” alınarak bir tane bulur ve hiç seçim kullanmaz.
:::

Hausdorff maksimallik ilkesini 1914'te küme teorisi üzerine kitabında ifade etti [@hausdorff1914]. Kuratowski 1922'de küme aileleri için bir maksimum ilkesi verdi [@kuratowski1922] ve Zorn kendi ilkesini 1935'te cebirdeki ispatlar için önerdi [@zorn1935]. Tukey “Zorn lemması” adını 1940 tarihli kitabında kullandı [@tukey1940].

## Vektör uzaylarının tabanları {#sec:cho-hamel link=A2}

A2, Bölüm 1, Zorn lemmasını aksiyom olarak alarak her vektör uzayının bir tabanı olduğunu ispatlar. Tukey lemması aynı ispatı iki satırda verir. $V$, bir $F$ cismi üzerinde bir vektör uzayı olsun. $S \subseteq V$ kümesi ancak ve ancak $S$'nin her sonlu alt kümesi doğrusal bağımsızsa doğrusal bağımsızdır, çünkü bir doğrusal bağıntı sonlu sayıda vektör kullanır. Böylece bağımsız kümeler sonlu karakterlidir ve Tukey lemması maksimal bir $B$ bağımsız kümesi verir. Bir $v$ vektörü $B$'nin germesinin dışında olsaydı $B \cup \{v\}$ bağımsız ve daha büyük olurdu. Demek ki $B$, $V$'yi gerer ve $B$ bir tabandır.

$\mathbb{Q}$ üzerinde vektör uzayı olarak $\mathbb{R}$ için A2 böyle bir tabana Hamel tabanı der. Bölüm 6 onun büyüklüğünü verir. Her gerçek sayı, $B$'nin elemanlarının rasyonel katsayılı sonlu bir kombinasyonudur, bu yüzden @thm:crd-union-bound gereğince $\mathfrak{c} \le |B| \cdot \aleph_0$ olur. $B$ sonsuz olduğundan @prop:crd-max, $|B| = \mathfrak{c}$ verir. Taban vardır ama kimse onu listeleyemez: varlığı seçimden gelir.

::: check chk:cho-uses
1. @alg:cho-linear-extension algoritmasını, $a < c$, $b < c$ ve $b < d$ olan $\{a, b, c, d\}$ kümesi üzerinde çalıştırın. Bu sıralamanın kaç doğrusal genişlemesi var?
2. $\omega$'nın sonlu alt kümelerinin ailesi sonlu karakterli midir? En çok $3$ elemanlı kümelerin ailesi sonlu karakterli midir?
3. @fig:cho-chain içindeki maksimal zincirlerden hangileri $\emptyset \subseteq \{1\}$ zincirini içerir?
:::
