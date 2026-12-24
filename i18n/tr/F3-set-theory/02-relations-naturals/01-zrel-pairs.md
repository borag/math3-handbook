---
title: Sıralı ikililer küme olarak
source: content/F3-set-theory/02-relations-naturals/01-zrel-pairs.md
source_hash: "26e276fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

F1'de bir $(a, b)$ sıralı ikilisi, tek bir kuralla verilen yeni bir tür nesneydi (@def:sets-ordered-pair): iki ikili, ancak ve ancak birinci bileşenleri eşit ve ikinci bileşenleri eşit ise eşittir. ZFC'de kümelerden başka nesne yoktur, bu yüzden bir ikili bir küme olmalıdır. Aksiyomlarla $a$ ve $b$'den kurulan, $a$ ile $b$'yi doğru sırayla geri okuyabileceğimiz bir küme gerekir. $\{a, b\}$ kümesi işe yaramaz, çünkü $\{a, b\} = \{b, a\}$. Sırayı unutur.

## Kuratowski ikilisi

Fikir, birinci bileşeni kendi başına bir kümeye koyarak işaretlemektir.

::: definition def:zrel-kuratowski-pair (Kuratowski ikilisi)
$a$ ve $b$ kümeleri için, $a$ ile $b$'nin **Kuratowski ikilisi** (Kuratowski pair) şu kümedir:
$$ (a, b) = \{\{a\}, \{a, b\}\} . $$
$a$'ya ikilinin *birinci koordinatı*, $b$'ye *ikinci koordinatı* deriz.
:::

::: lean def:zrel-kuratowski-pair
:::

İkili, üç kez kullanılan çiftleme aksiyomu gereğince vardır: bir kez $\{a\} = \{a, a\}$ için, bir kez $\{a, b\}$ için, bir kez de bu ikisinin kümesi için. @fig:zrel-kuratowski içindeki resim ikiliyi bir ağaç olarak çizer. Birinci koordinat $a$ ikilinin her iki elemanında da bulunur. İkinci koordinat $b$ ise $b = a$ olmadıkça yalnızca bir elemanda bulunur.

::: figure fig:zrel-kuratowski {fig=f3-zrel-kuratowski width=0.85}
$(a, b)$ ikilisi bir elemanlık ağacı olarak: bir düğümün çocukları onun elemanlarıdır. Solda: $a \ne b$ için ikilinin iki elemanı vardır, $\{a\}$ ve $\{a, b\}$, ve $a$ ikisinin de altındadır. Sağda: $a = b$ için iki eleman aynı $\{a\}$ kümesidir, bu yüzden $(a, a) = \{\{a\}\}$ kümesinin tek bir elemanı vardır.
:::

::: example ex:zrel-small-pairs (Küçük kümelerin ikilileri)
Kısım 2.4'teki gibi $0 = \emptyset$ ve $1 = \{\emptyset\}$ olsun. O zaman
$$ (0, 0) = \{\{0\}\} = \{1\}, \qquad (0, 1) = \{\{0\}, \{0, 1\}\}, \qquad (1, 0) = \{\{1\}, \{0, 1\}\} . $$
$(0, 1)$ ve $(1, 0)$ kümeleri farklıdır: birincinin $\{0\}$ elemanı vardır, ikincinin yoktur, çünkü $\{1\} \ne \{0\}$. Kısım 1.7'deki kodlarda $\{0\}$ kümesinin kodu $2^0 = 1$, $\{0, 1\}$ kümesinin kodu $2^0 + 2^1 = 3$'tür, bu yüzden $(0, 1)$ kümesinin kodu $2^1 + 2^3 = 10$ olur.
:::

## Ana özellik

Tanım, F1'in bir ikiliden istediği özelliğe sahipse doğrudur.

::: theorem thm:zrel-pair (İkilinin özelliği)
Bütün $a, b, c, d$ kümeleri için:
$$ (a, b) = (c, d) \quad \text{ancak ve ancak} \quad a = c \text{ ve } b = d . $$
:::

::: proof
$a = c$ ve $b = d$ ise iki ikili aynı kümelerden kurulmuştur, bu yüzden eşittir. Karşıt yön için $(a, b) = (c, d)$ olsun. İki durum kullanırız.

$a = b$ durumu. O zaman $(a, b) = \{\{a\}\}$ kümesinin tek bir elemanı vardır. Bu yüzden $(c, d)$ kümesinin de tek bir elemanı vardır ve $\{c\} = \{c, d\}$ olur, bu da $c = d$ verir. O zaman $\{\{a\}\} = \{\{c\}\}$ olur, yani $\{a\} = \{c\}$ ve $a = c$. Böylece $a = b = c = d$.

$a \ne b$ durumu. O zaman $(a, b)$ kümesinin iki elemanı vardır, bu yüzden $(c, d)$ kümesinin de iki elemanı vardır ve $c \ne d$. $(a, b)$ kümesinin $\{a\}$ elemanının tek bir elemanı vardır, bu yüzden $(c, d)$ içinde de tek elemanlı olan eleman olmalıdır, o da $\{c\}$'dir. Yani $\{a\} = \{c\}$ ve $a = c$. Öbür elemanlar da eşit olmalıdır: $\{a, b\} = \{c, d\} = \{a, d\}$. $b \ne a$ ve $b \in \{a, d\}$ olduğundan $b = d$ bulunur.
:::

::: lean thm:zrel-pair
:::

Böylece Kuratowski ikilisi, @def:sets-ordered-pair içindeki kuralı sağlar ve bundan sonra “sıralı ikili” bu küme demektir. F1'de yalnızca ikili kuralını kullanan bir ispat hâlâ bir ispattır. Kümenin, kuralın vermediği başka özellikleri vardır, örneğin $\{a\} \in (a, b)$. Matematikte hiçbir şey bunlara dayanmaz ve farklı bir ikili seçimi de aynı işi görürdü. @exr:zrel-other-pair alıştırmasında bir örnek vardır.

## Koordinatları okumak

$p = (a, b)$ kümesinden $a$ ve $b$'yi nasıl buluruz? Birinci koordinat, $p$'nin her elemanında bulunan elemandır:
$$ \bigcap p = \{a\} \cap \{a, b\} = \{a\}, \qquad \bigcup p = \{a\} \cup \{a, b\} = \{a, b\} . $$
Yani $a$, $\bigcap p$ kümesinin tek elemanıdır. İkinci koordinat, $\bigcup p$ kümesinin $a$ olmayan elemanıdır, ya da $\bigcup p$ kümesinin tek elemanı varsa $a$'nın kendisidir. İki tanım da yalnızca $\in$ ve $=$ kullanır, bu yüzden “$x$, $p$'nin birinci koordinatıdır” ifadesi Kısım 1.2'deki bir formül olarak yazılabilir. Bir sonraki kısımda ayırma aksiyomu ikililerden oluşan kümeleri daha büyük kümelerden keserken buna ihtiyaç duyar.

Aynı fikir sıralı üçlüleri ve listeleri verir. $(a, b, c) = ((a, b), c)$ ve genel olarak $(a_1, \dots, a_{n+1}) = ((a_1, \dots, a_n), a_{n+1})$ alırız. @thm:zrel-pair iki kez kullanılınca şu görülür: $(a, b, c) = (a', b', c')$ ancak ve ancak $a = a'$, $b = b'$ ve $c = c'$ ise. Kısım 2.3 liste yapmanın ikinci bir yolunu verir: $n$ uzunluğunda bir liste, $\{0, 1, \dots, n - 1\}$ kümesi üzerinde bir fonksiyondur.

## Kod olarak ikililer

Kalıtsal sonlu kümelerde ikili, kodlar üzerinde bir hesaptır. $a$ ve $b$ kümelerinin kodları $a$ ve $b$ ise, $\{a\}$ kümesinin kodu $2^a$, $a \ne b$ için $\{a, b\}$ kümesinin kodu $2^a + 2^b$ olur.

::: algorithm alg:zrel-pair (İkililer ve koordinatları)
1. pair($a$, $b$): $s = 2^a$ ve $p = s \mathbin{|} 2^b$ olsun; $p = s$ ise $[s]$ eleman listesini döndürün; değilse $[s, p]$ döndürün
2. coordinates($[s]$): $a$ = $s$'nin tek elemanı; $(a, a)$ döndürün
3. coordinates($[s, p]$): $a$ = $s$'nin tek elemanı, $b$ = $p$'nin $s$ içinde olmayan tek elemanı; $(a, b)$ döndürün
:::

İkilinin kodu $2^s + 2^p$'dir ve $b$ 64'e yakınsa bunun $2^{63}$'ten fazla ikili basamağı olur. Bu yüzden examples/F3/hfset paketindeki `KPair`, ikilinin kodunu değil, ikilinin iki elemanının kodlarını döndürür.

```go file=examples/F3/hfset/hfset.go region=pair
s := uint64(1) << a // the code of {a}
p := s | 1<<b       // the code of {a, b}
if p == s {
    return []uint64{s} // a = b, and the pair is {{a}}
}
return []uint64{s, p} // s < p, since p has the bit of s and one more bit
```

`Coords` fonksiyonu koordinatları geri okur. Girdinin bir ikili olduğunu da kontrol eder: tek elemanlı bir eleman ya da biri tek elemanlı, biri iki elemanlı ve birincisi ikincisinin içinde olan iki eleman.

```go file=examples/F3/hfset/hfset.go region=coords
switch len(ms) {
case 1: // {{a}} is the pair (a, a)
    if Size(ms[0]) != 1 {
        return 0, 0, false
    }
    a = Members(ms[0])[0]
    return a, a, true
case 2: // {{a}, {a, b}} with a ≠ b
    s, p := ms[0], ms[1]
    if s > p {
        s, p = p, s
    }
    if Size(s) != 1 || Size(p) != 2 || s&p != s {
        return 0, 0, false
    }
    a = Members(s)[0]      // the first coordinate is in both members
    b = Members(p &^ s)[0] // the second coordinate is in {a, b} only
    return a, b, true
}
return 0, 0, false
```

Paketin testleri @thm:zrel-pair sonucunu, kodları 64'ün altında olan kümelerin bütün $64 \cdot 64 = 4096$ ikilisi üzerinde kontrol eder: 4096 eleman listesinin hepsi farklıdır ve `Coords` her birinin iki koordinatını döndürür.

::: check chk:zrel-pairs
1. $0 = \emptyset$ ve $1 = \{\emptyset\}$ olmak üzere $(1, 1)$ ve $(0, \{1\})$ ikililerini yalnızca süslü parantezlerle yazın.
2. $(a, b) = \{\{b\}, \{a, b\}\}$ eşitliğinin yalnızca $a = b$ olduğunda doğru olduğunu gösterin.
3. $\{\{0\}, \{1\}\}$ bir ikili midir? Koordinatların tanımıyla açıklayın.
:::
