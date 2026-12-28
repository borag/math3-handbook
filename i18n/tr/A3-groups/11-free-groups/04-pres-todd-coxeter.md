---
title: Yan küme sayımı
source: content/A3-groups/11-free-groups/04-pres-todd-coxeter.md
source_hash: "42ac375c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\langle a, b \mid a^2, b^3, (ab)^3 \rangle$ grubunun kaç elemanı vardır? Von Dyck teoremi bir alt sınır verir: $A_4$ içindeki $(1\ 2)(3\ 4)$ ve $(1\ 2\ 3)$ elemanları bağıntıları sağlar ve $A_4$'ü üretir, bu yüzden grubun en az 12 elemanı vardır. Bir üst sınır için elemanları ya da bir alt grubun yan kümelerini yalnızca bağıntıları kullanarak listelemeliyiz. Todd ve Coxeter 1936'da bunun için bir yöntem buldu [@toddcoxeter1936]. @fig:pres-coset-table bu grup için yöntemin sonucunu gösterir.

## Yan küme tabloları

$S$ ve $R$ sonlu olmak üzere $G = \langle S \mid R \rangle$ olsun ve $H$, bazı $w_1, \dots, w_m$ kelimeleriyle üretilen alt grup olsun. $Hg$ sağ yan kümeleriyle çalışırız. Grup bunlara sağdan etki eder: $Hg$ yan kümesinin $x$ ile çarpımı $Hgx$ olur. $Hg \mapsto g^{-1} H$ dönüşümü sağ yan kümelerden sol yan kümelere birebir örten bir fonksiyondur, bu yüzden $[G : H]$ tane sağ yan küme vardır.

Bir tablonun $i$ satırı ve $w = x_1 \cdots x_n$ kelimesi için, $w$'yi $i$'den okumak, önce $i \cdot x_1$ hücresini, sonra $(i \cdot x_1) \cdot x_2$ hücresini izlemek ve böyle sürdürmek demektir. Bittiği satıra $i \cdot w$ deriz.

::: definition def:pres-coset-table (Yan küme tablosu)
$G = \langle S \mid R \rangle$ içinde $H$ için bir yan küme tablosu, $1, \dots, N$ satırları ve her $x \in S \cup S^{-1}$ harfi için bir sütunu olan bir tablodur. Hücrelerindeki $i \cdot x$ değerleri satırlardır ve

1. $i \cdot x = j$ ancak ve ancak $j \cdot x^{-1} = i$ ise;
2. her $r \in R$ bağıntı sözcüğü her $i$ satırından okunduğunda $i$'ye döner;
3. her $w_k$ 1. satırdan okunduğunda 1. satıra döner;
4. her satır, bir $u$ kelimesi için $1 \cdot u$ biçimindedir.
:::

Bir yan küme tablosu bulmaya **yan küme sayımı** (coset enumeration) denir. Tablo, $H$ alt grubunun Schreier çizgesinin liste olarak yazılmış hâlidir: her satır için bir köşe çizin ve $i$'den $i \cdot x$'e $x$ etiketli bir ok çizin. $H = \{e\}$ için bu, $G$'nin Cayley çizgesidir.

::: proposition prop:pres-todd-coxeter (Tablo yan kümeleri sayar)
$G$ içinde $H$ için bir yan küme tablosunun satırları $1, \dots, N$ olsun. Her $i$ satırının bir $u_i$ kelimesi taşıdığını ve $u_1 = 1$ olduğunu varsayın. Ayrıca $i \cdot x = j$ olduğunda $G$ içinde her zaman $H u_i x = H u_j$ olsun. O zaman $N = [G : H]$ olur ve $i \mapsto H u_i$, satırlardan $H$'nin sağ yan kümelerine birebir örten bir fonksiyondur.
:::

::: proof
Önce, bir $w$ kelimesini bir satırdan okumak yalnızca $w$'nin adlandırdığı $G$ elemanına bağlıdır. 1. koşula göre, $x x^{-1}$ kelimesini herhangi bir satırdan okumak o satıra döndürür, bu yüzden okuma yalnızca $w$'nin indirgenmiş biçimine bağlıdır. $r \in R$ olmak üzere $g r g^{-1}$ kelimesini bir $i$ satırından okumak $j = i \cdot g$ satırına, 2. koşula göre yine $j$'ye ve sonra $i$'ye götürür. Böylece $\langle\langle R \rangle\rangle$ elemanları her satırı sabit bırakır ve $G$'de aynı elemanı adlandıran iki kelime aynı satıra götürür. Demek ki $G$ satırlara sağdan etki eder ve 3. koşula göre $H$'nin her elemanı 1. satırı sabit bırakır.

$\beta : Hg \mapsto 1 \cdot g$ dönüşümü iyi tanımlıdır: $h \in H$ için $1 \cdot (hg) = (1 \cdot h) \cdot g = 1 \cdot g$. 4. koşula göre örtendir. Dolayısıyla $N \leq [G : H]$.

$\alpha : i \mapsto H u_i$ dönüşümü örtendir. $g = x_1 \cdots x_n$ olsun, $i_0 = 1$ ve $i_k = i_{k-1} \cdot x_k$ alın. Varsayıma göre $H u_{i_k} = H u_{i_{k-1}} x_k$ olur, bu yüzden $H u_{i_n} = H u_1 x_1 \cdots x_n = Hg$. Böylece $[G : H] \leq N$. İki kümenin de $N$ elemanı vardır ve örten $\alpha$ birebir örtendir.
:::

$u_i$ kelimeleri, her satırın neden bir yan kümeyi temsil ettiğini kaydeder. Aşağıdaki yöntem bunları ilerledikçe oluşturur ve bir hücreyi yalnızca $H u_i x = H u_j$ denkleminin $G$ içinde geçerli olduğu bilindiğinde doldurur.

## Elle yapılan ilk sayım

$G = \langle a, b \mid a^2, b^2, (ab)^3 \rangle$ ve $H = \langle a \rangle$ olsun. $a^2 = b^2 = e$ olduğundan $G$ içinde $a^{-1} = a$ ve $b^{-1} = b$ olur. Bu yüzden $a$ için bir sütun ve $b$ için bir sütun tutarız ve $i \cdot a = j$ aynı zamanda $j \cdot a = i$ demektir.

1. 1\. satır $H$'yi temsil eder ve $u_1 = 1$. $a \in H$ olduğundan $Ha = H$ olur, yani $1 \cdot a = 1$.
2. $1 \cdot b$ hücresi boştur. Yeni bir satır tanımlarız: $2 = 1 \cdot b$ ve $u_2 = b$. O zaman $2 \cdot b = 1$.
3. $(ab)^3 = ababab$ bağıntı sözcüğünü 1. satırdan okuyun: $1 \xrightarrow{a} 1 \xrightarrow{b} 2$ ve $2 \cdot a$ boştur. $3 = 2 \cdot a$ tanımlarız, $u_3 = ba$ olur ve $3 \cdot a = 2$.
4. Aynı bağıntı sözcüğünü 1. satırdan geriye doğru okuyun. Son harf $b$'dir ve $2 \cdot b = 1$ olduğundan, son harften önce 2. satırdasınız. $a$ harfinden önce $2 \cdot a = 3$ satırındasınız. İleri doğru, $a b a$ sonrasında 3. satırdasınız. Dördüncü harf $b$ 3. satırdan 3. satıra götürmelidir: $3 \cdot b = 3$ çıkarımını yaparız.

Şimdi her hücre doludur:

| satır | $a$ | $b$ |
|---|---|---|
| 1 | 1 | 2 |
| 2 | 3 | 1 |
| 3 | 2 | 3 |

Her bağıntı sözcüğünün her satırdan okunduğunda o satıra döndüğünü kontrol edebilirsiniz. Örneğin $ababab$ kelimesi 2. satırdan okunduğunda $3, 3, 2, 1, 1, 2$ satırlarını ziyaret eder. Böylece @prop:pres-todd-coxeter gereğince $[G : H] = 3$. $a^2 = e$ olduğundan $H$ alt grubunun en çok 2 elemanı vardır ve $|G| \leq 6$. $(1\ 2)$ ve $(2\ 3)$ transpozisyonları bağıntıları sağlar ve $S_3$'ü üretir, bu yüzden von Dyck teoremi $|G| \geq 6$ verir. Dolayısıyla $G \cong S_3$. Satırlar üzerinde $a$, $(2\ 3)$ gibi ve $b$, $(1\ 2)$ gibi etki eder: yan kümeler üzerindeki etki $S_3$'ün kendisidir.

## Yöntem

Todd ve Coxeter yöntemi üç tür adımı tekrarlar. Bir tanımlama, boş bir $i \cdot x$ hücresini, $u_j = u_i x$ kelimesiyle yeni bir $j$ satırıyla doldurur. Bir çıkarım, yukarıdaki 4. adımdır: bir bağıntı sözcüğünü bir satırdan ileri ve geri okumak bir boşluk bırakır ve bağıntı sözcüğü onu doldurur. Bir çakışma, iki okuma farklı $p \neq q$ satırlarında buluştuğunda olur. O zaman $H u_p = H u_q$ olur ve iki satırı birleştiririz. Birleştirme başka birleştirmeleri zorunlu kılabilir, çünkü o zaman $p \cdot x$ ile $q \cdot x$ de aynı olmalıdır.

::: algorithm alg:pres-todd-coxeter (Yan küme sayımı)
Girdi: sonlu bir $\langle S \mid R \rangle$ sunumu ve $H$'yi üreten $w_1, \dots, w_m$ kelimeleri. Çıktı: $H$ için bir yan küme tablosu.

1. 1\. satırla ve boş bir tabloyla başlayın. Her $w_k$ kelimesini 1. satırdan okuyun ve boşlukları tanımlamalar, çıkarımlar ve çakışmalarla doldurun.
2. $c = 1, 2, \dots$ satırlarını sırayla alın. $c$ satırı daha önceki bir satırla birleştirilmişse atlayın. Aksi hâlde her bağıntı sözcüğünü $c$ satırından okuyun ve boşlukları aynı biçimde doldurun. Sonra $c$ satırının kalan her boş hücresini bir tanımlamayla doldurun.
3. Satır kalmadığında durun. Birleştirilmemiş satırlar, sırayla numaralandırılarak tabloyu oluşturur.
:::

Bu çalışma sırası, Haselgrove, Leech ve Trotter'ın stratejisidir. Her adım @prop:pres-todd-coxeter özelliğini korur: bir $i \cdot x = j$ hücresi yalnızca $G$ içinde $H u_i x = H u_j$ geçerliyse doldurulur. Yöntem durduğunda tablo 1., 2., 3. ve 4. koşulları sağlar ve satır sayısı $[G : H]$ olur. $[G : H]$ sonlu olduğunda yöntem sonlu sayıda adımdan sonra durur. Bunu ispatlamıyoruz ve adım sayısı indeksten çok daha büyük olabilir. `toddcoxeter` paketi bir kelimeyi bir satırdan her iki yönde şöyle okur.

```go file=examples/A3/toddcoxeter/toddcoxeter.go region=scan
f, i := c, 0        // the forward trace has reached f after i letters
b, j := c, len(w)-1 // the backward trace has reached b before letter j
for {
    for i <= j && e.table[f][col(w[i])] >= 0 {
        f = e.table[f][col(w[i])]
        i++
    }
    if i > j { // the trace closes: f and b are the same coset
        if f != b {
            e.coincidence(f, b)
        }
        return nil
    }
    for j >= i && e.table[b][col(-w[j])] >= 0 {
        b = e.table[b][col(-w[j])]
        j--
    }
    if j < i {
        e.coincidence(f, b)
        return nil
    }
    if i == j { // one gap: a deduction
        e.table[f][col(w[i])] = b
        e.table[b][col(-w[i])] = f
        return nil
    }
    if err := e.define(f, col(w[i])); err != nil {
        return err
    }
}
```

`coincidence` fonksiyonu iki satırı ve birleştirmenin zorunlu kıldığı bütün satırları birleştirir ve küçük numarayı korur. Ana döngü 2. adımdır.

```go file=examples/A3/toddcoxeter/toddcoxeter.go region=hlt
for c := 0; c < len(e.table); c++ {
    for _, r := range relators {
        if e.p[c] != c {
            break // row c was identified with an earlier row
        }
        if err := e.scan(c, r); err != nil {
            return nil, err
        }
    }
    if e.p[c] != c {
        continue
    }
    for x := 0; x < 2*k; x++ {
        if e.table[c][x] < 0 {
            if err := e.define(c, x); err != nil {
                return nil, err
            }
        }
    }
}
```

## $A_4$ grubu

$G = \langle a, b \mid a^2, b^3, (ab)^3 \rangle$ ve $H = \langle a \rangle$ için program yedi satır tanımlar. Bunlardan biri daha önceki bir satırla aynı yan kümeyi temsil ettiği için birleşir ve altı satır kalır. @fig:pres-coset-table tabloyu ve Schreier çizgesini gösterir.

::: figure fig:pres-coset-table {fig=a3-pres-coset-table width=0.95}
(a) $\langle a, b \mid a^2, b^3, (ab)^3 \rangle$ içinde $\langle a \rangle$ alt grubunun yan küme tablosu. (b) Aynı tablo bir çizge olarak. Oklar $b$ hücrelerindeki değerlerdir ve $1 \to 2 \to 3$ ile $4 \to 5 \to 6$ üçgenlerini oluşturur. Çizgiler $a$ hücrelerindeki değerlerdir, $a^2 = e$ olduğundan çiftler hâlinde gelirler ve 1. ile 6. satırlarda ilmekler vardır.
:::

Tabloda $(ab)^3$ kelimesini 1. satırdan okuyun: $1 \xrightarrow{a} 1 \xrightarrow{b} 2 \xrightarrow{a} 4 \xrightarrow{b} 5 \xrightarrow{a} 3 \xrightarrow{b} 1$. Böylece $[G : \langle a \rangle] = 6$ ve $|G| \leq 6 \cdot 2 = 12$. $A_4$'ten gelen alt sınırla birlikte $|G| = 12$ ve $G \cong A_4$ elde ederiz. Satırlar üzerinde $a$, $(2\ 4)(3\ 5)$ gibi ve $b$, $(1\ 2\ 3)(4\ 5\ 6)$ gibi etki eder. Bu iki permütasyon mertebesi 12 olan bir grubu üretir: $A_4$'ün, mertebesi 2 olan bir alt grubun altı yan kümesi üzerindeki etkisi.

## Sunumu verilen bir grubun mertebesi

$H = \{e\}$ ve hiç kelime verilmediğinde satırlar $G$'nin elemanlarıdır ve satır sayısı $|G|$'dir. Paketin testleri şu mertebeleri verir.

| Sunum | Mertebe | Grup |
|---|---|---|
| $\langle a, b \mid a^3, b^2, abab \rangle$ | 6 | $S_3$ |
| $\langle a, b \mid a^n, b^2, abab \rangle$, $n = 4, 5, 7$ | $2n$ | $D_n$ |
| $\langle a, b \mid a^2, b^3, (ab)^3 \rangle$ | 12 | $A_4$ |
| $\langle a, b \mid a^2, b^3, (ab)^4 \rangle$ | 24 | $S_4$ |
| $\langle a, b \mid a^2, b^3, (ab)^5 \rangle$ | 60 | $A_5$ |
| $\langle a, b \mid a^4, a^2 b^{-2}, b a b^{-1} a \rangle$ | 8 | $Q_8$ |
| $\langle a, b \mid a^3, b^3, a b a^{-1} b^{-1} \rangle$ | 9 | $\mathbb{Z}/3 \times \mathbb{Z}/3$ |
| $\langle a, b \mid a b a^{-1} b^{-2}, b a b^{-1} a^{-2} \rangle$ | 1 | aşikâr |

Program mertebeleri bulur ve son sütundaki gruplar, $A_4$'te olduğu gibi von Dyck teoreminden gelir. Çakışmalar işin büyük bölümünü yapar. Mertebesi 60 olan grup için program 82 satır tanımlar ve bunlardan 22'si diğerleriyle birleşir. @sec:pres-presentations kısmındaki aşikâr grup için 12 satır tanımlar ve hepsi 1. satırla birleşir. $\langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2$ için sayım hiç durmaz ve program belirli sayıda satırdan sonra vazgeçer.

::: check chk:pres-todd-coxeter
1. Yukarıdaki $S_3$ tablosunda $b a b a$ kelimesini 1. satırdan okuyun. $H b a$ hangi yan kümedir?
2. @fig:pres-coset-table içinde $1 \cdot b a b^{-1}$ satırını bulun ve $b^{-1}$'in her satırda $b$'yi geri aldığını kontrol edin.
3. Sonsuz bir grubun sunumu için $H = \{e\}$ üzerinden yan küme sayımı neden hiç durmaz?
:::
