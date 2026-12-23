---
title: lcp dizisi
source: content/D12-algorithms/10-strings/07-str-lcp.md
source_hash: "d1b84d04"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## En uzun ortak önekler

Sonek dizisinde komşu olan sonekler uzun önekleri paylaşır. $u$ ve $v$ kelimeleri için $\operatorname{lcp}(u, v)$, bu iki kelimenin en uzun ortak önekinin uzunluğu olsun.

::: definition def:str-lcp (lcp dizisi)
$\mathrm{sa}$, $n$ uzunluğundaki bir $s$ kelimesinin sonek dizisi olsun. $s$'nin **lcp dizisi** (lcp array) $\mathrm{lcp}[0] = 0$ ve şu eşitlikle verilir:
$$ \mathrm{lcp}[i] = \operatorname{lcp}\bigl(s[\mathrm{sa}[i-1]:], \, s[\mathrm{sa}[i]:]\bigr) \quad \text{şu değerler için: } 1 \le i < n . $$
:::

::: lean def:str-lcp
:::

banana için dizi, @fig:str-suffix-array içinde olduğu gibi $(0, 1, 3, 0, 0, 2)$ olur. En büyük eleman olan 3, ana ve anana soneklerine aittir ve ana, banana kelimesinde iki kez geçen en uzun faktördür. Bu genel olarak doğrudur. $i$ ve $j$ gibi iki konumda geçen bir faktör, $s[i:]$ ve $s[j:]$ sonekleri için ortak bir önektir. Sıralamada bu ikisinin arasında kalan her sonek bu öneki paylaşır, dolayısıyla iki komşu da paylaşır. Böylece $s$'nin tekrarlanan en uzun faktörünün uzunluğu $\max_i \mathrm{lcp}[i]$ olur ve bu faktör, maksimumun elde edildiği bir $i$ için $\mathrm{sa}[i]$ konumunda başlar.

Komşuları harf harf karşılaştırmak, $s = a^n$ örneğinde olduğu gibi, en kötü durumda $O(n^2)$ adım sürer. Sonraki yöntem $O(n)$ adım sürer. Sonekleri dizideki sırayla değil, metindeki sırayla ($s[0:], s[1:], \dots$) ziyaret eder.

## Kasai ve arkadaşlarının yöntemi

$\mathrm{rank}[i] > 0$ olan her $i$ konumu için $h(i) = \mathrm{lcp}[\mathrm{rank}[i]]$ olsun. Bu, $s[i:]$ sonekiyle sıralamada hemen ondan önce gelen sonekin lcp değeridir. $\mathrm{rank}[i] = 0$ olduğunda $h(i) = 0$ olsun.

::: theorem thm:str-kasai (lcp en çok bir azalır) {lean="none: this library has the lcp array, but not the bound that the lcp drops by at most one along the text"}
$0 \le i < n - 1$ için $h(i + 1) \ge h(i) - 1$ olur. Bu yüzden aşağıdaki @alg:str-kasai algoritması lcp dizisini en çok $3n$ harf karşılaştırmasıyla, $O(n)$ adımda hesaplar.
:::

::: proof
$h(i) \le 1$ ise ispatlanacak bir şey yoktur. $h(i) = h \ge 2$ olsun ve $s[j:]$, sıralamada $s[i:]$'den hemen önce gelen sonek olsun. Bu iki sonek ilk $h$ harfi paylaşır ve $s[j:] < s[i:]$ olur. İkisinin de ilk harfini silin. O zaman $s[j+1:] < s[i+1:]$ olur ve bu iki sonek ilk $h - 1$ harfi paylaşır. $s[j+1:] \le v < s[i+1:]$ olan her $v$ soneki de bu $h - 1$ harfle başlar. Bu, özellikle $s[i+1:]$'den hemen önce gelen sonek için geçerlidir, dolayısıyla $h(i + 1) \ge h - 1$ olur.

Maliyet için @alg:str-kasai algoritmasına bakın. 4. satır $i$ için başladığında, ispatın ilk kısmı gereğince $h$ değeri en çok $h(i)$'dir. Yani iki sonekin ilk $h$ harfi eşleşir ve 4. satır $h = h(i)$ ile biter. 5. satır her $i$ için $h$ değerini en çok 1 azaltır. 3. satırdaki sıfırlama hiçbir şeyi azaltmaz: orada $h(i) = 0$ olduğundan $h(i - 1) \le 1$ olur ve $h$ zaten 0'dır. Böylece $h$ toplamda en çok $n$ kez düşer ve hiçbir zaman $n$'yi aşmaz. Eşleşen her karşılaştırma $h$ değerini 1 artırır, bu yüzden bunlardan en çok $2n$ tane vardır ve her $i$ en çok bir başarısız karşılaştırma yapar.
:::

::: algorithm alg:str-kasai (Doğrusal zamanda lcp dizisi)
Girdi: $n$ uzunluğunda bir $s$ kelimesi ve onun $\mathrm{sa}$ sonek dizisi.

1. $\mathrm{sa}$ dizisinden $\mathrm{rank}$ dizisini hesaplayın ve $h = 0$ olsun
2. $i = 0, 1, \dots, n - 1$ için:
3. $\quad$ eğer $\mathrm{rank}[i] = 0$ ise: $h = 0$ olsun ve sonraki $i$'ye geçin
4. $\quad$ $j = \mathrm{sa}[\mathrm{rank}[i] - 1]$ olsun; $s_{i+h} = s_{j+h}$ olduğu sürece, iki konum da $s$ içindeyken: $h = h + 1$ olsun
5. $\quad$ $\mathrm{lcp}[\mathrm{rank}[i]] = h$ olsun ve eğer $h > 0$ ise $h = h - 1$ olsun
:::

```go file=examples/D12/strings/suffix.go region=kasai
h := 0
for i := 0; i < n; i++ { // the suffixes in the order of the text
    if rank[i] == 0 {
        h = 0
        continue
    }
    j := sa[rank[i]-1] // the suffix directly before s[i:] in the array
    for i+h < n && j+h < n && s[i+h] == s[j+h] {
        h++
    }
    lcp[rank[i]] = h
    if h > 0 {
        h-- // the lcp drops by at most one
    }
}
```

Go testi, sonucu rastgele kelimeler üzerinde doğrudan bir hesapla karşılaştırır.

## Farklı alt dizgiler

lcp dizisi, bir kelimenin farklı faktörlerini sayar. Kaba kuvvetle sayım, $n(n + 1)/2$ faktörün hepsini bir kümeye koyar.

::: proposition prop:str-distinct-substrings (Farklı alt dizgiler) {lean="none: the proof needs a bijection between the distinct substrings and the prefixes of the suffixes longer than the lcp, and it is long"}
$n$ uzunluğundaki bir $s$ kelimesinin tam olarak $n(n + 1)/2 - \sum_{i} \mathrm{lcp}[i]$ tane farklı boş olmayan faktörü vardır.
:::

::: proof
Boş olmayan her faktör, bir sonekin boş olmayan bir önekidir. Sonekleri sıralı olarak dolaşın ve her sonekin, daha önceki bir sonekin öneki olarak geçmemiş öneklerini sayın. $s[\mathrm{sa}[i]:]$ sonekinin uzunluğu en çok $\mathrm{lcp}[i]$ olan önekleri, $s[\mathrm{sa}[i - 1]:]$ sonekinin önekleri olarak daha önce geçmiştir. Daha uzun bir $x$ öneki geçmemiştir. $x$, daha önceki bir $v$ sonekinin öneki olsaydı, $v$ ile $s[\mathrm{sa}[i]:]$ arasındaki her sonek, $i - 1$ konumundaki de, $x$ ile başlardı. Böylece $i$ konumundaki sonek $(n - \mathrm{sa}[i]) - \mathrm{lcp}[i]$ yeni faktör ekler. $n - \mathrm{sa}[i]$ uzunluklarının toplamı $n(n + 1)/2$ eder.
:::

banana için bu, $21 - 6 = 15$ farklı faktör verir. Go dilindeki `DistinctSubstrings` fonksiyonu sayıyı $O(n \log n)$ adımda hesaplar ve test onu tüm faktörlerin kümesiyle karşılaştırır.

## Sonek ağaçları

Sıralı sonekleri bir kökten çıkan yollar olarak çizin. Ortak öneki olan sonekler o önekin yolunu paylaşır ve farklılaştıkları yerde ayrılır. Sonra tek çocuklu düğümlerden oluşan her zinciri, bir kelime taşıyan tek bir ayrıtla değiştirin. Hiçbir sonek bir başkasının öneki değilse sonuç, $s$ kelimesinin **sonek ağacı**dır (suffix tree). Bunu sağlamak için sonuna, $s$ içinde hiçbir yerde geçmeyen yeni bir $\#$ harfi eklenir. Ağacın $n + 1$ yaprağı vardır, $s\#$ kelimesinin her soneki için bir tane. Her iç düğümün en az iki çocuğu vardır, dolayısıyla en çok $n$ iç düğüm vardır. Bir ayrıt kelimesini $s$ içindeki iki konum olarak saklar, bu yüzden ağaç $O(n)$ yer kaplar.

İki yapı aynı bilgiyi taşır. Sonek ağacının yaprakları, her düğümün çocukları ilk harflerinin sırasıyla olmak üzere soldan sağa okunursa sonek dizisini verir. İki komşu yaprağın lcp değeri, en küçük ortak atalarına giden yoldaki kelimenin uzunluğudur. Tersine, sonek dizisinin bir yığıtla taranması, $\mathrm{sa}$ ve $\mathrm{lcp}$ dizilerinden sonek ağacını $O(n)$ adımda kurar. Weiner ağacı 1973'te doğrusal zamanda kurdu [@weiner1973]. Sonek dizisi daha az bellek ister ve lcp dizisiyle birlikte ağacın işinin çoğunu yapar.

::: check chk:str-lcp
1. abaab kelimesinin lcp dizisini sonek dizisinden hesaplayın ve tekrarlanan en uzun faktörünü bulun.
2. $a^n$ kelimesinin kaç farklı boş olmayan faktörü vardır? @prop:str-distinct-substrings formülünü kontrol edin.
3. @thm:str-kasai teoreminin ispatındaki argüman için $h(i)$ neden en az 2 olmalıdır? $h(i) = 1$ olduğunda ne olur?
:::
