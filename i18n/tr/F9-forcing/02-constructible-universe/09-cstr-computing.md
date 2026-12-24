---
title: Hesaplama
source: content/F9-forcing/02-constructible-universe/09-cstr-computing.md
source_hash: "205913ac"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$, $3 = \{0, 1, 2\}$ ordinali olsun. $A$'nın parametresiz tanımlanabilir bütün alt kümelerini bulmak istiyoruz ve bütün formülleri denemek istemiyoruz, çünkü sonsuz sayıda formül vardır. Bunun yerine, hangi elemanları hiçbir formülün birbirinden ayıramadığını soruyoruz. İki değişkeni $x$ ve $y$ olan bir formül ikililerden söz eder. Bu yüzden $A$'nın elemanlarının dokuz ikilisiyle başlıyoruz ve $01$ yazımını $(0, 1)$ ikilisi için kullanıyoruz.

Atomik formüller $x = y$, $x \in y$ ve $y \in x$ formülleridir. Bunlar dokuz ikiliyi üç hücreye ayırır:
$$ \{00, 11, 22\}, \qquad \{01, 02, 12\}, \qquad \{10, 20, 21\} . $$
Şimdi bir niceleyici alalım. $\exists x\, (x \in y)$ formülü, bir ikilinin birinci bileşenini değiştirerek ikinci hücreye ulaşıp ulaşamayacağımızı sorar. $00$ ikilisinden bu mümkün değildir. $11$ ikilisinden $01$ ikilisine, $22$ ikilisinden $02$ ikilisine ulaşırız. Demek ki bu formül $00$ ikilisini birinci hücreden ayırır. Aynı şekilde $\exists x\, (y \in x)$ formülü $00$ ve $11$ ikililerinde doğru, $22$ ikilisinde yanlıştır. Demek ki $00$, $11$ ve $22$ üç farklı hücrededir. $00$ ikilisi 0 elemanının yerine geçer ve bu böyle devam eder. Demek ki $A$'nın her elemanı tanımlanabilirdir, 8 alt kümenin hepsi de öyledir.

## Algoritma

Aynı şeyi sonlu bir $A$ kümesi ve uzunluğu $k$ olan sıralı çoklular için yapıyoruz.

::: algorithm alg:cstr-def (Sonlu bir kümenin tanımlanabilir alt kümeleri)
Girdi: sonlu bir $A \ne \emptyset$ kümesi ve bir $k \ge 1$ sayısı. Çıktı: $A$'nın, $(A, \in)$ üzerinde, içinde yalnızca $x_0, \dots, x_{k-1}$ değişkenleri geçen bir $\varphi(x_0)$ formülüyle parametresiz tanımlanabilen alt kümeleri.

1. $A$'nın elemanlarından oluşan iki $k$-liyi, her ikisinde de aynı atomik formüller doğruysa aynı hücreye koyun.
2. Her $k$-li $t$ ve her $i < k$ için, $i$ numaralı bileşeni değiştirdiğimizde $t$'den ulaşabildiğimiz hücrelerin $R_i(t)$ kümesini bulun.
3. Hücreleri kesin: $t$ ile $t'$, aynı hücredeydilerse ve her $i < k$ için $R_i(t) = R_i(t')$ ise birlikte kalır.
4. Hücre sayısı arttıysa adım 2'ye gidin.
5. $(a, \dots, a)$ ve $(b, \dots, b)$ çokluları aynı hücredeyse, $a, b \in A$ elemanlarını aynı bloğa koyun. Blokların bütün birleşimleriyle durun.
:::

::: proposition prop:cstr-alg (Algoritma doğrudur)
Adım 4'ün sonunda iki $k$-li, ancak ve ancak değişkenleri $x_0, \dots, x_{k-1}$ olan aynı formüller her ikisinde de doğru ise aynı hücrededir. $A$ geçişkense $k = 2$, $A$'nın bütün alt kümelerini verir. Her $A$ için $k = |A|$ sayısı, parametresiz tanımlanabilir bütün alt kümeleri verir.
:::

::: proof
*Her hücrenin bir formülü vardır.* Bunu turlar üzerinde tümevarımla gösterelim. Adım 1'den sonraki bir hücre, atomik formüllerin ve onların değillemelerinin bir tümel evetlemesiyle verilir. $\gamma_c$, $c$ hücresi için bir formülse, $\exists x_i\, \gamma_c$ formülü $t$'de ancak ve ancak $c \in R_i(t)$ ise doğrudur. Demek ki bu formüllerin ve onların değillemelerinin bir tümel evetlemesi, eski hücrenin formülüyle birlikte yeni hücreyi verir. Demek ki aynı formüllerin doğru olduğu iki çoklu aynı hücrededir.

*Hiçbir formül son turun bir hücresini kesmez.* Bunu formül üzerinde tümevarımla gösterelim. Atomik formüller için bu doğrudur ve $\neg$ ile $\wedge$ altında korunur. $\psi$'nin doğruluk kümesinin hücrelerin bir birleşimi olduğunu varsayalım. O zaman $\exists x_i\, \psi$ formülünün $t$'deki doğruluk değeri yalnızca $R_i(t)$'ye bağlıdır. Son turda bir hücrenin çoklularının $R_i$ kümeleri aynıdır. Bu, birinci iddiayı ispatlar.

*Adım 5.* Bir $\varphi(x_0)$ formülü $a$ için doğru ve $b$ için yanlışsa, $(a, \dots, a)$ ve $(b, \dots, b)$ çokluları farklı hücrelerdedir. Diğer yönde, $\psi(x_0, \dots, x_{k-1})$ formülü $(a, \dots, a)$ çoklusunda doğru, $(b, \dots, b)$ çoklusunda yanlış olsun. O zaman $\exists x_1 \cdots \exists x_{k-1}\ (x_1 = x_0 \wedge \dots \wedge x_{k-1} = x_0 \wedge \psi)$ formülünde yalnızca $x_0$ serbesttir ve bu formül $a$ için doğru, $b$ için yanlıştır.

*Geçişken kümeler.* @prop:cstr-def-finite içindeki $\delta_a$ formülleri yalnızca iki değişken gerektirir. Gerçekten de $\delta_a(v)$, $\delta_b(u)$'dan söz eder ve $\delta_b(u)$'nun içinde $v$ harfini yeniden kullanabiliriz.

*$k = |A|$ sayısı.* $(a, \dots, a)$ ve $(b, \dots, b)$ aynı hücrede olsun. Birinci çoklunun ilk bileşeni $a$'yı koruruz ve diğer bileşenlerini, çoklu $A$'nın tamamını listeleyene kadar birer birer değiştiririz. $R_i$ bir hücre üzerinde aynı olduğu için, her değişikliği ilk bileşeni $b$'yi koruyan ikinci çokluda izleyebilir ve aynı hücrede kalabiliriz. Sonunda iki liste aynı atomik formülleri sağlar. Demek ki bir listeden diğerine giden dönüşüm $(A, \in)$'nin bir otomorfizmasıdır ve $a$'yı $b$'ye gönderir. Bir otomorfizma her tanımlanabilir alt kümeyi korur (@thm:dfn-automorphism). Demek ki hiçbir formül $a$ ile $b$'yi birbirinden ayıramaz.
:::

Programın ana döngüsü adım 1 ile 4 arasıdır. Yapının elemanları $0, \dots, n - 1$'dir ve `ts`, $k$-lilerin listesidir. `number` fonksiyonu eşit etiketlere aynı numarayı verir.

```go file=examples/F9/constructible/constructible.go region=cells
label := make([]string, len(ts))
for t, tuple := range ts {
    label[t] = s.atomic(tuple) // the truth values of all atomic formulas at the tuple
}
cell, count := number(label)
for {
    for t, tuple := range ts {
        b := []byte(key(cell[t]))
        for i := 0; i < k; i++ { // which cells does the quantifier "there is x_i" reach from here?
            reach := make([]bool, count)
            for a := 0; a < n; a++ {
                reach[cell[t+(a-tuple[i])*place[i]]] = true // entry i of the tuple becomes a
            }
            for c, ok := range reach {
                if ok {
                    b = append(b, key(c)...)
                }
            }
            b = append(b, ';')
        }
        label[t] = string(b)
    }
    next, more := number(label)
    if more == count {
        return ts, cell // no quantifier cuts a cell
    }
    cell, count = next, more
}
```

Adım 5 blokları bit kümeleri olarak toplar.

```go file=examples/F9/constructible/constructible.go region=blocks
ts, cell := s.Cells(k)
block := map[int]uint64{} // the elements a, by the cell of the tuple (a, ..., a)
for t, tuple := range ts {
    if constant(tuple) {
        block[cell[t]] |= 1 << tuple[0]
    }
}
```

Sonuncusu dışında her tur bir hücre ekler, bu yüzden en çok $n^k$ tur vardır ve her tur, $n^k$ çoklunun her biri için $k n$ değişikliğe bakar. Bu, $k = 2$ için hızlıdır. 16 elemanlı $V_4$ için 256 ikilimiz vardır. Program $V_4$'ün 16 bloğa ayrıldığını bulur. Demek ki $|L_5| = 2^{16} = 65\,536$ olur ve $0, 1, 2, 4, 16, 65\,536$ büyüklüklerini, $L_0$ ile $L_5$ arasındaki aşamalar için, $\mathbf{L}$'nin tanımından, @prop:cstr-def-finite kullanılmadan elde ederiz.

## İkizleri olan kümeler

$\{0, \{1\}\}$ kümesi geçişken değildir ve iki elemanı her $k$ için aynı bloktadır. Bu ne sıklıkla olur? $V_4$'ün en çok 6 elemanlı bütün $A$ alt kümelerini alıyoruz. Son sütun, her alt kümesi parametresiz tanımlanabilir olan $A$ kümelerini sayar.

| $\lvert A \rvert$ | bütün $A \subseteq V_4$ | geçişken | her alt kümesi tanımlanabilir |
|---|---|---|---|
| 1 | 16 | 1 | 16 |
| 2 | 120 | 1 | 32 |
| 3 | 560 | 2 | 192 |
| 4 | 1820 | 9 | 286 |
| 5 | 4368 | 24 | 678 |
| 6 | 8008 | 74 | 981 |

Kümelerin çoğu geçişken değildir ve çoğunun içeriden aynı görünen iki elemanı vardır. Geçişken kümelerin hiçbir zaman böyle ikizleri olmaz.

## Niceleyicileri sayma

Sonlu bir geçişken kümenin her alt kümesi için bir formülü vardır. Bu formül ne kadar kısa olabilir? Parametresiz bir formüldeki $\forall$ ve $\exists$ işaretlerini sayıyoruz.

Niceleyicisiz bir $\varphi(x)$ formülü yalnızca $x = x$ ya da $x \in x$ ve bunların birleştirimlerini söyleyebilir. Demek ki $\emptyset$ ya da $A$ kümesini tanımlar. Bir niceleyiciyle $\{x : \exists y\ \theta(x, y)\}$ kümelerini ve onların tümleyenlerini elde ederiz; burada $\theta$ niceleyici içermez. Böyle bir $\theta$, adım 1'deki üç hücreden bazılarının bir birleşimidir. $A = 3$ için $\exists y\, (y = x)$ formülü $A$'yı, $\exists y\, (x \in y)$ formülü $\{0, 1\}$ kümesini, $\exists y\, (y \in x)$ formülü de $\{1, 2\}$ kümesini verir. Birleşimler ve tümleyenler $\emptyset$, $A$, $\{0, 1\}$, $\{1, 2\}$, $\{0\}$ ve $\{2\}$ kümeleridir. Demek ki $\{1\}$ ve $\{0, 2\}$ iki niceleyici gerektirir. İki niceleyici yeterlidir: “$x$'in bir elemanı vardır ve $x$ bir elemandır” ifadesi $\{1\}$ kümesini tanımlar.

İki niceleyiciyle, böyle iki formülü bir bağlaçla birleştirebilir ya da $\exists y\, \exists z\, \theta$ ve $\exists y\, \forall z\, \theta$ formüllerindeki gibi bir niceleyiciyi diğerinin içine koyabiliriz. İkinci tür için program bütün $\theta$ formüllerini, yani üçlülerin hücrelerinden oluşan bütün kümeleri dolaşır. Bazı geçişken kümeler için sonuçlar şunlardır.

| geçişken küme $A$ | niceleyicisiz | bir | iki |
|---|---|---|---|
| $1 = \{0\}$ | 2 | 0 | 0 |
| $2 = \{0, 1\}$ | 2 | 2 | 0 |
| $\{0, 1, \{1\}\}$ | 2 | 6 | 0 |
| $3 = \{0, 1, 2\}$ | 2 | 4 | 2 |
| $4 = \{0, 1, 2, 3\}$ | 2 | 4 | 10 |

En çok 4 elemanlı, boş olmayan 13 geçişken küme vardır ve bunların her birinde iki niceleyici bütün alt kümeler için yeterlidir. Bu, programın bu 13 küme için verdiği bir sonuçtur. Genel bir olgu değildir. Denklik farkıyla, en çok iki niceleyicili yalnızca sonlu sayıda $\varphi(x)$ formülü vardır; bunların sayısına $N$ diyelim. $n$ elemanlı bir geçişken kümenin $2^n$ alt kümesi vardır, bu yüzden $2^n > N$ ise bunların bazıları daha fazlasını gerektirir. $V_3$ kümesi @exr:cstr-quantifiers alıştırmasının konusudur.

::: check chk:cstr-computing
1. Algoritmayı $A = \{0, \{1\}\}$ ve $k = 2$ için elle uygulayın. Sonunda kaç hücre vardır?
2. İki ya da daha fazla elemanı olan ve hiçbir elemanı bir başka elemanının elemanı olmayan bir $A$ kümesi için adım 1 kaç ikili hücresi verir?
3. $k = 1$ olsun. Algoritma iki elemanlı bir geçişken küme için ne bulur?
4. İki niceleyicili hangi formül $\{0, 2\}$ kümesini $A = 3$ içinde tanımlar?
:::
