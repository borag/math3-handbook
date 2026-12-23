---
title: Huffman kodları
source: content/D12-algorithms/07-greedy/03-grd-huffman.md
source_hash: "dbe79cc9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Önek kodları ve ağaçlar

Bir bilgisayar metni bit dizgileri olarak saklar. Sabit uzunluklu bir kod, $n$ harfin her birine $\lceil \log_2 n \rceil$ bitlik bir kelime verir. “abracadabra” kelimesinde $a, b, c, d, r$ olmak üzere beş harf var. Bu yüzden sabit bir kod harf başına 3 bit ister ve toplamda 33 bit tutar. Ama $a$ beş kez, $c$ ise bir kez geçer. Sık geçen harflere kısa, seyrek geçen harflere uzun kelimeler veren bir kod daha iyi olabilir. Kelimeler yine de ayraç olmadan geri okunabilmelidir ve önek kodları bunu mümkün kılar.

::: definition def:grd-prefix-code (Önek kodu)
İkili bir kod, bir alfabenin her harfine $\{0, 1\}$ üzerinde boş olmayan bir kelime verir. Bu kelime harfin kod kelimesidir. Hiçbir kod kelimesi başka bir kod kelimesinin öneki değilse bu koda **önek kodu** (prefix code) denir. Harflerin sıklıkları $f_1, \dots, f_n > 0$ ve kod kelimelerinin uzunlukları $\ell_1, \dots, \ell_n$ ise kodun maliyeti $\sum_i f_i \ell_i$ olur.
:::

::: lean def:grd-prefix-code
:::

Bir önek kodu bir ikili ağaçtır. Kökten başlayın, 0 için sol çocuğa, 1 için sağ çocuğa gidin. Her kod kelimesi bir düğüme götürür ve önek koşulu, hiçbir kod kelimesinin başka bir kod kelimesinin atasına götürmediğini söyler. Bu yüzden kod kelimelerini yapraklar olarak alabiliriz ve $\ell_i$ uzunluğu, $i$ yaprağının derinliğidir. Bir dizgiyi okumak için kökten aşağı yürüyün, her yaprakta bir harf yazın ve köke geri atlayın. Maliyet, $i$ harfinin $f_i$ kez geçtiği bir metnin bit sayısıdır.

Optimal bir ağaç doludur: her iç düğümün iki çocuğu vardır. Gerçekten de bir düğümün tek çocuğu varsa, bu çocuk ve alt ağacı bir düzey yukarı çıkabilir. Bu, altındaki her kod kelimesini kısaltır ve kodu bir önek kodu olarak korur.

## Kraft eşitsizliği

Kısa kod kelimeleri azdır. Uzunluğu 1 olan kelimeler $0$ ve $1$'dir ve ikisi de kod kelimesiyse başkasına yer kalmaz. **Kraft eşitsizliği** (Kraft inequality) bunu kesin hâle getirir.

::: proposition prop:grd-kraft (Kraft eşitsizliği)
Uzunlukları $\ell_1, \dots, \ell_n$ olan bir önek kodu $\sum_i 2^{-\ell_i} \le 1$ eşitsizliğini sağlar. Tersine, $\sum_i 2^{-\ell_i} \le 1$ olan her pozitif tam sayı dizisi $\ell_1, \dots, \ell_n$ için bu uzunluklarda bir önek kodu vardır.
:::

::: proof
$\ell = \max_i \ell_i$ olsun. Uzunluğu $\ell_i$ olan bir kod kelimesi, uzunluğu $\ell$ olan tam olarak $2^{\ell - \ell_i}$ kelimenin önekidir. Bir önek kodunda bu kelime kümeleri ayrıktır, çünkü iki kod kelimesini önek olarak taşıyan uzunluğu $\ell$ olan bir kelime, kısa olanı uzun olanın öneki yapardı. Böylece $\sum_i 2^{\ell - \ell_i} \le 2^\ell$ olur ve eşitsizlik çıkar.

Karşıtı için uzunlukları $\ell_1 \le \dots \le \ell_n$ olacak biçimde sıralayın ve $c_i = \sum_{k < i} 2^{-\ell_k}$ olsun. O zaman $c_i < 1$ olur ve $k < i$ için $\ell_k \le \ell_i$ olduğundan $c_i$, $2^{-\ell_i}$'nin bir katıdır. $i$ kod kelimesi, $c_i$'nin noktadan sonraki $\ell_i$ ikili basamağı olsun. Basamakları bu kelimeyle başlayan ikili kesirler $[c_i, c_i + 2^{-\ell_i})$ aralığını oluşturur. $c_{i+1} = c_i + 2^{-\ell_i}$ olduğundan bu aralıklar ayrıktır. $i$ kod kelimesi $j$ kod kelimesinin öneki olsaydı $c_j$, $i$'nin aralığında yer alırdı. Dolayısıyla kod bir önek kodudur.
:::

::: lean prop:grd-kraft
:::

“abracadabra” için $a = 0$, $b = 110$, $c = 100$, $d = 101$, $r = 111$ kodunun Kraft toplamı $\frac12 + 4 \cdot \frac18 = 1$ ve maliyeti $5 \cdot 1 + 6 \cdot 3 = 23$ bittir. Her dolu ağaç için toplam 1'dir, çünkü her iç düğüm ağırlığını iki çocuğuna aktarır.

## Huffman algoritması

Hangi ağacın maliyeti en azdır? Huffman algoritması onu aşağıdan yukarı kurar. En düşük sıklıktaki iki harfi, sıklığı onların toplamı olan yeni bir harfte birleştirir ve bunu yineler. Algoritmanın verdiği bir koda **Huffman kodu** (Huffman code) denir. Ormandaki ağaçları, toplam sıklıkları anahtar olmak üzere bir en küçük yığın tutar.

::: algorithm alg:grd-huffman (Huffman algoritması)
Girdi: $f_1, \dots, f_n > 0$ sıklıklı $1, \dots, n$ harfleri, $n \ge 2$.

1. her harfi tek düğümlü bir ağaç olarak, sıklığı anahtar olmak üzere bir $Q$ en küçük yığınına koyun
2. $Q$ birden fazla ağaç tuttuğu sürece:
3. $\quad$ en küçük anahtarlı $x$ ve $y$ ağaçlarını $Q$'dan çıkarın
4. $\quad$ alt ağaçları $x$ ve $y$ olan yeni bir $z$ ağacı yapın ve onu $f_x + f_y$ anahtarıyla ekleyin
5. $Q$ içindeki ağacı döndürün; sol ayrıtlar 0'ı, sağ ayrıtlar 1'i taşır
:::

```go file=examples/D12/greedy/huffman.go region=huffman
h := &forest{}
for i, fi := range f {
    heap.Push(h, &node{freq: fi, letter: i})
}
for h.Len() > 1 { // merge the two trees of least frequency
    x := heap.Pop(h).(*node)
    y := heap.Pop(h).(*node)
    heap.Push(h, &node{freq: x.freq + y.freq, letter: -1, left: x, right: y})
}
```

Döngü $n - 1$ kez çalışır ve her turda üç yığın işlemi yapılır. Bu yüzden algoritma $O(n \log n)$ adım alır (@prop:dst-heap-ops). @fig:grd-huffman içindeki resim, “abracadabra” için ağacı gösterir. Algoritma önce $c$ ile $d$'yi ağırlığı 2 olan bir ağaçta, sonra $b$ ile $r$'yi ağırlığı 4 olan bir ağaçta birleştirir. Ardından bu ikisini ağırlığı 6 olan bir ağaçta, en son da $a$'yı bu ağaçla birleştirir.

::: figure fig:grd-huffman {fig=d12-grd-huffman width=0.8}
“abracadabra” için Huffman ağacı; sıklıklar $a = 5$, $b = 2$, $r = 2$, $c = 1$ ve $d = 1$. Her düğüm ağırlığını gösterir, iç düğümler birleştirme sırasını, yapraklar kod kelimelerini gösterir. Ağacın maliyeti 23 bittir, sabit uzunluklu bir kodda ise 33 bittir.
:::

Eşitlik durumunda seçim herhangi bir biçimde yapılabilir. Farklı seçimler farklı ağaçlar verir ama hepsinin maliyeti aynıdır ve en azdır. Örnekte ikinci birleştirmede $b$, $c$ ile $d$'nin ağacına katılabilir. Bu, $a = 0$, $r = 10$, $b = 110$, $c = 1110$ ve $d = 1111$ kodunu verir ve maliyet yine $5 + 4 + 6 + 4 + 4 = 23$ olur.

## Huffman kodları optimaldir

İspat, @sec:grd-greedy kısmındaki iki parçadan oluşur. Bir değiştirme argümanı ilk birleştirmenin güvenli olduğunu gösterir. Geri kalanı aynı türden daha küçük bir problemdir.

::: lemma lem:grd-siblings (İki seyrek harf kardeştir) {lean="none: the statement uses optimal prefix codes as binary trees, which this library has not stated yet"}
$x$ ve $y$, sıklığı en düşük olan iki harf olsun. $x$ ve $y$'nin kod kelimelerinin, ağacın en büyük derinliğinde aynı ebeveyne sahip iki yaprak olduğu bir optimal önek kodu vardır.
:::

::: proof
Optimal bir $T$ ağacı alın. Yukarıda gösterdiğimiz gibi bu ağaç doludur. $a$, en büyük derinlikteki bir yaprak olsun. Ebeveyninin ikinci bir çocuğu $b$ vardır ve $b$ bir yapraktır, çünkü $b$'nin bir çocuğu $a$'dan daha derin olurdu. Gerekirse $a$ ve $b$ adlarını birbiriyle değiştirerek $y \ne a$ varsayabiliriz. $x$ ile $a$'nın yerlerini değiştirin. Maliyet $(f_a - f_x)(\ell_x - \ell_a)$ kadar değişir; burada $\ell$, $T$ içindeki derinliktir. $f_x$ en küçük olduğundan ilk çarpan en az 0'dır, $a$ en derin olduğundan ikinci çarpan en çok 0'dır. Yani maliyet artmaz. $y$ ile $b$'nin yerlerini aynı biçimde değiştirin. Yeni ağaç optimaldir ve $x$ ile $y$ en büyük derinlikte kardeştir.
:::

::: theorem thm:grd-huffman (Huffman kodları optimaldir) {lean="none: the proof needs the two rare letters of an optimal code, which this library has not stated yet"}
$n \ge 2$ harf için @alg:grd-huffman algoritması en küçük maliyetli bir önek kodu verir.
:::

::: proof
$n$ üzerinden tümevarım kullanırız. $n = 2$ için algoritma 0 ve 1 kod kelimelerini verir, maliyeti $f_1 + f_2$'dir ve her kod en az bu kadar tutar. $n \ge 3$ olsun ve $x$ ile $y$, algoritmanın ilk birleştirdiği iki harf olsun. Onları $f_z = f_x + f_y$ olan tek bir yeni $z$ harfiyle değiştirin. Algoritmanın geri kalanı, bu $n - 1$ harflik alfabe üzerinde algoritmanın kendisidir; bu yüzden tümevarımla onun için optimal bir $H'$ ağacı verir. Algoritmanın $H$ ağacı, $H'$ içindeki $z$ yaprağının yerine $x$ ve $y$ çocuklu bir iç düğüm konmuş hâlidir.

$x$ ve $y$'nin kardeş olduğu herhangi bir $T$ ağacı için $T'$, ebeveynleri bir $z$ yaprağı yapılmış $T$ olsun. $x$ ve $y$, $z$'nin bir düzey altında olduğundan $\mathrm{cost}(T) = \mathrm{cost}(T') + f_x + f_y$ olur. @lem:grd-siblings gereğince, $x$ ve $y$'nin kardeş olduğu bir optimal $T$ ağacı vardır. Böylece
$$\mathrm{cost}(H) = \mathrm{cost}(H') + f_x + f_y \le \mathrm{cost}(T') + f_x + f_y = \mathrm{cost}(T),$$
ve $H$ optimaldir.
:::

Sıkıştırma ne kadar ileri gidebilir? $N = \sum_i f_i$ olmak üzere $p_i = f_i / N$ olsun ve $L = \sum_i p_i \ell_i$, bir kod kelimesinin ortalama uzunluğu olsun. Shannon entropisi $H = -\sum_i p_i \log_2 p_i$'dir. Her önek kodunda $L \ge H$ olur ve $\ell_i = \lceil -\log_2 p_i \rceil$ uzunlukları Kraft eşitsizliğini sağlar ve $L < H + 1$ verir. Bir Huffman kodu en az bu kod kadar iyidir, bu yüzden $H \le L < H + 1$ olur. Bu sınırları ispatsız veriyoruz [@shannon1948]. “abracadabra” için $H \approx 2.040$ ve $L = 23/11 \approx 2.091$ bittir (harf başına).

::: check chk:grd-huffman
1. $\{0, 10, 110, 111\}$ bir önek kodu mudur? $\{0, 01, 11\}$ bir önek kodu mudur? Her birinin Kraft toplamını verin.
2. $1, 1, 1, 1$ sıklıkları için bir Huffman kodu kurun. Maliyeti nedir?
3. Uzunluklar $1, 2, 2, 3$: bu uzunluklarda bir önek kodu var mı?
:::
