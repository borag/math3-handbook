---
title: Kalıtsal sonlu kümeler
source: content/F3-set-theory/01-paradoxes-axioms/07-zfc-hereditarily-finite.md
source_hash: "217aa30c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\emptyset$ kümesinden başlayıp çiftleme, birleşim ve kuvvet kümesi ile sonlu sayıda adımda hangi kümeleri kurabiliriz? Bu kısım hepsini anlatır, her birini bir doğal sayıyla kodlar ve hepsinin birlikte sonsuzluk dışındaki her ZFC aksiyomunu sağladığını gösterir. Demek ki sonsuzluk, öbür aksiyomlardan çıkmaz ve bir bilgisayar bu kümelerin her birini tek bir tam sayı olarak saklayabilir.

## Aşamalar

$H_n$ kümelerini $n$ üzerinde özyinelemeyle tanımlayın:
$$ H_0 = \emptyset, \qquad H_{n+1} = \mathcal{P}(H_n) . $$
Böylece $H_1 = \{\emptyset\}$, $H_2 = \{\emptyset, \{\emptyset\}\}$ ve $H_3 = \{\emptyset, \{\emptyset\}, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$ olur, tıpkı @ex:zfc-power-small içindeki gibi. $H_n$ kümesinin $t(n)$ elemanı vardır; burada $t(0) = 0$ ve $t(n + 1) = 2^{t(n)}$. $t(n)$ sayıları $0, 1, 2, 4, 16, 65\,536$'dır ve $t(6) = 2^{65\,536}$ sayısının onluk sistemde 19 729 basamağı vardır.

::: definition def:zfc-hereditarily-finite (Kalıtsal sonlu küme)
Bir $n$ doğal sayısı için $x \in H_n$ oluyorsa $x$ kümesine **kalıtsal sonlu küme** (hereditarily finite set) denir. Kalıtsal sonlu kümelerin sınıfını $\mathrm{HF}$ ile yazarız.
:::

::: lean def:zfc-hereditarily-finite
:::

Adın nedeni şudur. Her $H_n$ sonludur, bu yüzden her kalıtsal sonlu küme sonludur. Elemanları $H_{n-1}$ içindedir, bu yüzden onlar da sonludur. Bu böyle aşağıya kadar sürer. Tersine, temel aksiyomu altında bir küme ancak ve ancak kendisi sonluysa, elemanları sonluysa, onların elemanları sonluysa ve bu böyle sürüyorsa kalıtsal sonludur (@exr:zfc-hf-finite). Sonsuzluk aksiyomuyla birlikte $\mathrm{HF} = \bigcup \{H_n : n \in \omega\}$, değiştirme ve birleşim aksiyomları gereğince bir kümedir. Bölüm 10 ona $V_\omega$ der.

::: lemma lem:zfc-stages (Aşamalar büyür)
Her $n$ için:

1. $H_n \subseteq H_{n+1}$;
2. $x \in H_n$ ve $y \in x$ ise $y \in H_n$;
3. $x \subseteq H_n$ ise $x \in H_{n+1}$.
:::

::: proof
Madde 3, $H_{n+1}$'in tanımıdır. Madde 1 ve 2'yi birlikte $n$ üzerinde tümevarımla ispatlarız. $n = 0$ için ispatlanacak bir şey yoktur, çünkü $H_0$ boştur. İki maddenin de $n$ için doğru olduğunu varsayın. $x \in H_{n+1}$ olsun, yani $x \subseteq H_n$. $n$ için madde 1'den $x \subseteq H_{n+1}$ olur, dolayısıyla $x \in H_{n+2}$. Bu, $n + 1$ için madde 1'dir. $y \in x$ ise $y \in H_n \subseteq H_{n+1}$ olur. Bu, $n + 1$ için madde 2'dir.
:::

::: lean lem:zfc-stages
:::

Madde 2 gereğince, kalıtsal sonlu bir kümenin her elemanı kalıtsal sonludur. Bu özelliği taşıyan bir sınıfa *geçişken* denir. Bölüm 2, geçişken kümeleri ana araçlardan biri yapar.

## Ackermann kodlaması

Her $n$ doğal sayısının tek bir ikilik açılımı vardır: $n = \sum_{i \in B(n)} 2^i$. Burada $B(n)$, $n$'nin 1 olan bitlerinin konumlarından oluşan sonlu kümedir. Örneğin $11 = 2^0 + 2^1 + 2^3$ olduğundan $B(11) = \{0, 1, 3\}$. Her $i \in B(n)$ için $i < 2^i \le n$ olduğundan $B(n)$'nin her elemanı $n$'den küçüktür. Bu yüzden $d(n)$ kümelerini güçlü özyinelemeyle tanımlayabiliriz:
$$ d(n) = \{d(i) : i \in B(n)\} . $$
O zaman $B(0)$ boş olduğundan $d(0) = \emptyset$ ve $d(1) = \{d(0)\} = \{\emptyset\}$ olur. Sonra $d(2) = \{d(1)\} = \{\{\emptyset\}\}$, $d(3) = \{d(0), d(1)\} = \{\emptyset, \{\emptyset\}\}$ ve $d(11) = \{d(0), d(1), d(3)\} = \{\emptyset, \{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ olur. @fig:zfc-hf-trees içindeki resim, $d(0)$'dan $d(15)$'e kadar olan kümeleri ağaç olarak çizer.

::: figure fig:zfc-hf-trees {fig=f3-zfc-hf-trees width=0.95}
$d(0)$'dan $d(15)$'e kadar olan kümeler ağaç olarak. Bir düğümün çocukları onun elemanlarıdır ve çocuğu olmayan düğüm $\emptyset$'dir. Her ağacın altında kodu $n$, onluk ve ikilik olarak yazılıdır. $n$'nin 1 olan bitleri çocukları belirler: $n$'nin ağacı, ancak ve ancak $n$'nin $i$. biti 1 ise $i$'nin ağacını çocuk olarak taşır.
:::

::: theorem thm:zfc-ackermann (Ackermann kodlaması)
$d$ dönüşümü, $\mathbb{N}$'den $\mathrm{HF}$'nin üzerine birebir örten bir fonksiyondur. Tersi $c$, her $x \in \mathrm{HF}$ için
$$ c(x) = \sum_{y \in x} 2^{c(y)} $$
eşitliğini sağlar. Kalıtsal sonlu $x$ ve $y$ için, $y \in x$ ancak ve ancak $c(x)$'in $c(y)$. biti 1 ise doğrudur ve bu durumda $c(y) < c(x)$ olur. $H_n$ kümesi $\{d(i) : i < t(n)\}$'dir.
:::

::: proof
*$d$ birebirdir.* $k$ üzerinde güçlü tümevarımla gösteririz: $\max(m, n) = k$ ve $d(m) = d(n)$ ise $m = n$. $i \in B(m)$ olsun. O zaman $d(i) \in d(m) = d(n)$, dolayısıyla bir $j \in B(n)$ için $d(i) = d(j)$. $i$ ve $j$ ikisi de $k$'den küçüktür, bu yüzden tümevarım hipotezinden $i = j$. Demek ki $B(m) \subseteq B(n)$. Aynı biçimde $B(n) \subseteq B(m)$. Böylece $m$ ve $n$'nin ikilik açılımı aynıdır ve $m = n$.

*$d$'nin görüntüsü.* $k$ üzerinde tümevarımla $H_k = \{d(i) : i < t(k)\}$ olduğunu gösteririz. $k = 0$ için iki taraf da boştur. İddianın $k$ için doğru olduğunu varsayın. $n < t(k + 1) = 2^{t(k)}$ olsun. O zaman $B(n) \subseteq \{0, \dots, t(k) - 1\}$, dolayısıyla hipotezden $d(n) \subseteq H_k$ ve $d(n) \in H_{k+1}$. Tersine $x \in H_{k+1}$ olsun, yani $x \subseteq H_k$. Her $y \in x$ için $y = d(i_y)$ olan bir $i_y < t(k)$ vardır ve $d$ bir fonksiyon olduğundan farklı $y$'ler için $i_y$ sayıları farklıdır. $n = \sum_{y \in x} 2^{i_y}$ olsun. O zaman $n < 2^{t(k)}$, $B(n) = \{i_y : y \in x\}$ ve $d(n) = x$.

Böylece $t(k) \to \infty$ olduğundan $d$, $\mathbb{N}$'yi $\mathrm{HF}$'nin üzerine gönderir ve $d$ birebir örtendir. Tersi $c$ olsun. $x = d(n)$ için $B(n)$ kümesi $\{c(y) : y \in x\}$'tir. Bu, $c(x)$ formülünü ve elemanlık kuralını verir. $y \in x$ ise $c(y) < 2^{c(y)} \le c(x)$.
:::

Elemanlık kuralı $\mathrm{HF}$'i aritmetiğe dönüştürür. $y \in x$ bağıntısı “$c(x)$'in $c(y)$. biti 1'dir” olur ve bir bilgisayar bunu tek bir kaydırmayla test eder. Ackermann bu kodlamayı 1937'de, küme teorisinin tutarlılığı üzerine bir makalede getirdi [@ackermann1937].

::: example ex:zfc-codes (Küçük kümelerin kodları)
$\{\emptyset, \{\{\emptyset\}\}\}$ kümesinin kodu $2^{c(\emptyset)} + 2^{c(\{\{\emptyset\}\})} = 2^0 + 2^2 = 5$'tir, çünkü $c(\{\{\emptyset\}\}) = 2^{c(\{\emptyset\})} = 2^1$. Ters yönde, $13 = 2^0 + 2^2 + 2^3$ olduğundan $d(13) = \{d(0), d(2), d(3)\} = \{\emptyset, \{\{\emptyset\}\}, \{\emptyset, \{\emptyset\}\}\}$. $H_n$'in kodu $\sum_{i < t(n)} 2^i = 2^{t(n)} - 1 = t(n+1) - 1$'dir, yani $H_0, \dots, H_4$'ün kodları $0, 1, 3, 15, 65\,535$'tir.
:::

## Program olarak kodlama

$c$ ve $d$ dönüşümleri ağaçlar ve bitler üzerinde özyinelemelerdir.

::: algorithm alg:zfc-ackermann (Ackermann kodlaması)
1. encode($x$): $n = 0$ olsun; $x$'in her $y$ elemanı için: $n$'nin encode($y$) bitini 1 yapın; $n$'yi döndürün
2. decode($n$): $x = \emptyset$ olsun; $n$'nin $i$. biti 1 olan her $i$ için: decode($i$) kümesini $x$'e ekleyin; $x$'i döndürün
:::

examples/F3/hfset paketi bir kümeyi, elemanlarının dilimi olan bir `Tree` olarak, bir kodu da kodlar hızla büyüdüğü için bir `*big.Int` olarak saklar. Zaten 1 olan bir biti 1 yapmak hiçbir şey değiştirmez, bu yüzden iki kez yazılan bir eleman, genişleme aksiyomunun istediği gibi bir kez sayılır.

```go file=examples/F3/hfset/hfset.go region=encode
n := new(big.Int)
for _, y := range t {
    c := Encode(y)
    if !c.IsInt64() || c.Int64() > 1<<30 {
        panic("hfset: a member has a code too large for a bit position")
    }
    n.SetBit(n, int(c.Int64()), 1) // add 2^code(y), once for each member
}
return n
```

```go file=examples/F3/hfset/hfset.go region=decode
t := Tree{}
for i := 0; i < n.BitLen(); i++ {
    if n.Bit(i) == 1 {
        t = append(t, Decode(big.NewInt(int64(i)))) // bit i is set: the set with code i is a member
    }
}
return t
```

Kısım 1.3 ve 1.4'teki işlemler, kodlar üzerinde bit işlemlerine dönüşür. $2^{64}$'ten küçük bir kod bir `uint64` içine sığar ve elemanlarının kodları 64'ten küçüktür.

::: algorithm alg:zfc-hf-ops (Kodlar üzerinde işlemler)
1. elemanlık: $x$'in $y$. biti 1 ise $y \in x$
2. ikili: $\{a, b\}$ kümesinin kodu $2^a \mathbin{|} 2^b$'dir; burada $|$ bit düzeyinde “veya”dır
3. birleşim: $\bigcup x$ kümesinin kodu $y_1 \mathbin{|} \dots \mathbin{|} y_k$'dir; burada $y_1, \dots, y_k$, $x$'in elemanlarıdır
4. ayırma: $\{y \in x : p(y)\}$ kümesinin kodu, $x$'in kodunda $p$'yi sağlamayan $y$ bitlerinin 0 yapılmış hâlidir
5. kuvvet kümesi: $\mathcal{P}(x)$ kümesinin kodu, $s \mathbin{\&} x = s$ olan bütün $s$ üzerinden $\sum 2^s$'dir; burada $\&$ bit düzeyinde “ve”dir
:::

3\. adım doğrudur, çünkü $y_i$'nin bitleri $y_i$'nin elemanlarıdır; bu yüzden sonucun bir biti ancak ve ancak $x$'in bir elemanının elemanıysa 1'dir. 5. adım doğrudur, çünkü $x$'in alt kümeleri, bitleri $x$'in bitlerinden bazıları olan kodlardır. Program bu alt maskeleri $s \mapsto (s - 1) \mathbin{\&} x$ kuralıyla dolaşır. Bu kural her alt maskeyi bir kez, $x$'ten 0'a doğru verir.

```go file=examples/F3/hfset/hfset.go region=union
var u uint64
for _, y := range Members(x) {
    u |= y // the bits of y are the members of y
}
return u
```

```go file=examples/F3/hfset/hfset.go region=power
p := new(big.Int)
for s := x; ; s = (s - 1) & x { // the subsets s of x, from x down to 0
    p.SetBit(p, int(s), 1)
    if s == 0 {
        break
    }
}
return p
```

Testler, $2^{12}$'den küçük bütün $x$ kodları için $\lvert \mathcal{P}(x) \rvert = 2^{\lvert x \rvert}$ olduğunu ve bir eleman listesiyle onun tekrarlı karıştırmalarının aynı kodu verdiğini kontrol eder. Ayrıca boş olmayan her kodun bir $\in$-minimal elemanı, yani en düşük biti olduğunu kontrol eder. Son olarak $H_0, \dots, H_4$'ün kodlarını hesaplar: $H_4$'ün kodu $65\,535$'tir ve $H_5$'in kodu $65\,536$ bitliktir.

## Sonsuzluk dışındaki bütün aksiyomların modeli

Bir formül, her $\forall x$ ve $\exists x$ niceleyicisi yalnızca kalıtsal sonlu kümeler üzerinde dolaştığında doğruysa $\mathrm{HF}$ içinde *sağlanır* deriz. Bu, F2'deki birinci mertebeden mantık anlamında $(\mathrm{HF}, \in)$ yapısındaki doğrulukla aynıdır.

::: theorem thm:zfc-hf-model (Kalıtsal sonlu kümeler bir model olarak)
Sonsuzluk dışındaki her ZFC aksiyomu $\mathrm{HF}$ içinde sağlanır. Sonsuzluk aksiyomunun değillemesi $\mathrm{HF}$ içinde sağlanır.
:::

::: proof
@lem:zfc-stages ve @thm:zfc-ackermann sonuçlarını kullanırız. Kalıtsal sonlu kümelerin elemanları kalıtsal sonludur ve $x \subseteq \mathrm{HF}$ olan sonlu bir $x$ kümesi $\mathrm{HF}$ içindedir: her eleman bir $H_{n}$ içindedir, hepsinden büyük bir $n$ alın, o zaman $x \subseteq H_n$ ve $x \in H_{n+1}$.

*Genişleme.* Aynı kalıtsal sonlu elemanlara sahip $x, y \in \mathrm{HF}$ kümelerinin elemanları aynıdır, çünkü bütün elemanları kalıtsal sonludur. Dolayısıyla $x = y$.

*Ayırma.* $x \in \mathrm{HF}$ ve bir $\varphi$ formülü için $\{y \in x : \varphi(y) \text{ şurada sağlanır: } \mathrm{HF}\}$ kümesi $\mathrm{HF}$'nin sonlu bir alt kümesidir, dolayısıyla $\mathrm{HF}$ içindedir.

*Çiftleme, birleşim ve kuvvet kümesi.* $a, b \in \mathrm{HF}$ için $\{a, b\}$ kümesi $\mathrm{HF}$'nin sonlu bir alt kümesidir. $x \in \mathrm{HF}$ için $\bigcup x$ kümesi, kalıtsal sonlu kümelerin sonlu kümelerinin sonlu bir birleşimidir, dolayısıyla $\mathrm{HF}$ içindedir. $x \subseteq H_n$ ise $x$'in her alt kümesi $H_{n+1}$ içindedir, bu yüzden $\mathcal{P}(x) \subseteq H_{n+1}$ ve $\mathcal{P}(x) \in H_{n+2}$. Her durumda aksiyomun istediği küme gerçek kümedir ve $\mathrm{HF}$ içindedir.

*Değiştirme.* $\psi$, niceleyicileri $\mathrm{HF}$ üzerinde dolaşırken $x \in \mathrm{HF}$ üzerinde bir $F$ sınıf fonksiyonu tanımlasın. $y \in x$ için $F(y)$ değerleri kalıtsal sonludur ve sonlu sayıdadır. Bu yüzden $F[x]$, $\mathrm{HF}$'nin sonlu bir alt kümesidir ve $\mathrm{HF}$ içindedir.

*Temel.* $x \in \mathrm{HF}$ boş olmasın ve $y$, kodu en küçük olan elemanı olsun. $z \in y \cap x$ ise @thm:zfc-ackermann gereğince $c(z) < c(y)$ olur ve bu, $y$'nin seçimiyle çelişir. Dolayısıyla $y \cap x = \emptyset$.

*Seçim.* $\mathcal{F} \in \mathrm{HF}$, boş olmayan kümelerin bir kümesi olsun. $f(X)$, $X$'in kodu en küçük olan elemanı olsun. $f$ fonksiyonu, kalıtsal sonlu kümelerden oluşan sıralı ikililerin sonlu bir kümesidir. Bölüm 2'deki ikililerle böyle her ikili $\mathrm{HF}$ içindedir, dolayısıyla $f \in \mathrm{HF}$.

*Sonsuzluk sağlanmaz.* Tümevarımsal bir küme $\emptyset, S(\emptyset), S(S(\emptyset)), \dots$ farklı kümelerini içerir (@exr:zfc-successors-differ), dolayısıyla sonsuzdur. Her kalıtsal sonlu küme sonludur, bu yüzden hiçbiri tümevarımsal değildir.
:::

::: lean thm:zfc-hf-model
:::

Demek ki ZFC tutarlıysa, sonsuzluk dışındaki ZFC aksiyomları sonsuzluk aksiyomunu ispatlamaz. İspatlasaydı, ispat sonsuzluğun yanlış olduğu $\mathrm{HF}$ içinde de işlerdi ve ZFC bir çelişki ispatlardı. Bu anlamda sonsuzluk, küme teorisini sonlunun ötesine geçiren tek aksiyomdur. Öbür aksiyomlar sonlu kümelerden yalnızca sonlu kümeler kurar.

::: check chk:zfc-hereditarily-finite
1. $d(6)$ ve $d(9)$'u hesaplayın ve $\{\{\emptyset\}, \{\emptyset, \{\emptyset\}\}\}$ kümesinin kodunu bulun.
2. Kodu 11 olan kümenin elemanları, kod olarak, hangileridir? Birleşiminin kodu nedir?
3. $\omega$ neden $\mathrm{HF}$ içinde değildir?
:::
