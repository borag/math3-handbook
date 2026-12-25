---
title: Zayıf başlangıç kümelerinden başlangıç nesneleri
source: content/F6-category-theory/07-adjoint-functor-theorems/02-aft-initial.md
source_hash: "550805a2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Başlangıç nesnesi, bütün kategorinin bir limitidir. Bu kısım bütün kategoriyi bir nesne kümesiyle değiştirir ve böyle bir kümesi olan tam kategorinin bir başlangıç nesnesi olduğunu ispatlar. Ayrıca neden bir kümenin gerektiğini gösterir: küçük bir tam kategori bir ön sıralamadır.

## Zayıf başlangıç kümeleri

::: definition def:aft-weakly-initial (Zayıf başlangıç kümesi)
$\mathcal{C}$ bir kategori olsun. $\mathcal{C}$ kategorisinin nesnelerinden oluşan bir $W$ kümesinde, $\mathcal{C}$ kategorisinin her $X$ nesnesi için bir $w \in W$ ve en az bir $w \to X$ morfizması varsa, $W$ kümesine **zayıf başlangıç kümesi** (weakly initial set) denir.
:::

::: lean def:aft-weakly-initial
:::

Bir $I$ başlangıç nesnesi, $\{I\}$ zayıf başlangıç kümesini verir. Fark şudur: $W$ kümesinden çıkan morfizmaların tek olması gerekmez. Üç örnek şöyledir.

1. Boş olmayan kümeler kategorisinde $\{\{0\}\}$ zayıf başlangıçtır, çünkü her boş olmayan kümeye $\{0\}$ kümesinden bir fonksiyon vardır. Bu kategorinin başlangıç nesnesi yoktur. Bir $I$ başlangıç nesnesi boş olmazdı ve bu durumda $\{0, 1\}$ kümesine giden iki farklı fonksiyonu olurdu. Kategoride bütün çarpımlar vardır, boş çarpım $\{0\}$ kümesidir. Ancak hiçbir boş olmayan kümeden $\{0\}$ kümesine, $\{0\} \to \{0, 1\}$ biçimindeki iki sabit fonksiyonu eşitleyen bir fonksiyon yoktur, bu yüzden bu eşitleyici yoktur.
2. Bir ön sıralamada, her nesne $W$ kümesinin bir elemanının üstündeyse $W$ zayıf başlangıçtır. @fig:aft-question içindeki $\mathsf{Ord}^{\mathrm{op}}$ kategorisinin $\{0, 1, \dots, n\}$ sonlu kesmesinde bir küme, ancak ve ancak $n$ elemanını içeriyorsa zayıf başlangıçtır.
3. $\mathcal{E}$, bütün elemanları $x^6 = 1$ eşitliğini sağlayan sonlu bir $G$ grubu ve bir $g \in G$ elemanından oluşan $(G, g)$ ikililerinin kategorisi olsun. Bir $(G, g) \to (H, h)$ morfizması, $g$ elemanını $h$ elemanına gönderen bir homomorfizmadır. Her $g$ elemanının mertebesi $6$ sayısını böler, bu yüzden $\langle g \rangle$ devirli grubu, $d \in \{1, 2, 3, 6\}$ olmak üzere $\mathbb{Z}/d$ grubuna izomorftur. $1 \mapsto g$ olan $\mathbb{Z}/d \to G$ homomorfizması bir $(\mathbb{Z}/d, 1) \to (G, g)$ morfizmasıdır. Böylece dört $(\mathbb{Z}/d, 1)$ ikilisi bir zayıf başlangıç kümesi oluşturur.

## Başlangıç nesnesi teoremi

İspat, bir zayıf başlangıç kümesinin çarpımını alır, sonra onu bir eşitleyiciyle küçültür. @fig:aft-weakly-initial içindeki resim iki adımı, genel durumda ve yukarıdaki üçüncü örnekte gösterir.

::: figure fig:aft-weakly-initial {fig=f6-aft-weakly-initial width=0.95}
Bir çarpım ve bir eşitleyici ile zayıf başlangıç kümesinden elde edilen başlangıç nesnesi. Sol: teoremin ispatı. $w_1, \dots, w_k$ zayıf başlangıç kümesi, izdüşümleriyle çarpımı $P$, $P$ nesnesinin $s$ endomorfizmaları ve hepsinin $e \colon E \to P$ eşitleyicisi. Her $X$ nesnesi bir $w_i$ nesnesinden, dolayısıyla $P$ ve $E$ nesnelerinden bir morfizma alır. Sağ: aynı adımlar, üssü $6$'yı bölen sonlu bir $G$ grubu ve $G$ grubunun bir $g$ elemanından oluşan $(G, g)$ ikililerinin kategorisinde. Bir $(G, g) \to (H, h)$ morfizması, $g$ elemanını $h$ elemanına gönderen bir homomorfizmadır. $\mathbb{Z}/1$, $\mathbb{Z}/2$, $\mathbb{Z}/3$ ve $\mathbb{Z}/6$ devirli grupları, her biri $1$ üreteciyle, bir zayıf başlangıç kümesi oluşturur, çünkü her $(G, g)$ ikilisi, $g$ elemanının ürettiği devirli gruptan bir morfizma alır. Çarpımları $p = (1, 1, 1)$ ile $P = \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/6$ grubudur ve $(P, p)$ ikilisinin endomorfizmalarının eşitleyicisi, $p$ elemanının ürettiği alt gruptur, yani $\mathbb{Z}/6$ grubunun bir kopyasıdır. Program $P$ grubunun $1296$ endomorfizmasını listeler, $p$ elemanını sabit bırakan $36$ tanesini tutar ve hepsinin sabit bıraktığı elemanların $p$ elemanının $6$ tane katı olduğunu kontrol eder. Sonra $(\mathbb{Z}/6, 1)$ ikilisinin, $G$ grubu $\mathbb{Z}/2$, $\mathbb{Z}/3$ ve $\mathbb{Z}/6$ gruplarından en çok ikisinin çarpımı olan her $(G, g)$ ikilisine tek bir morfizması olduğunu kontrol eder.
:::

Teorem, bir nesnenin endomorfizmalarının bir küme oluşturmasını gerektirir. Bu, kitaptaki her kategori yerel olarak küçük olduğu için doğrudur (@def:cat-small).

::: theorem thm:aft-initial (Zayıf başlangıç kümelerinden başlangıç nesneleri)
$\mathcal{C}$, bir $W$ zayıf başlangıç kümesi olan bir tam kategori olsun. O zaman $\mathcal{C}$ kategorisinin bir başlangıç nesnesi vardır.
:::

::: proof
$P = \prod_{w \in W} w$ olsun ve izdüşümleri $\pi_w$ olsun. Her $X$ nesnesi için bir $w \in W$ ile bir $f \colon w \to X$ morfizması vardır ve böylece $f \circ \pi_w \colon P \to X$ elde edilir. Demek ki $\{P\}$ zayıf başlangıçtır.

$P$ nesnesinin endomorfizmaları $\mathcal{C}(P, P)$ kümesini oluşturur. $e \colon E \to P$, bunların ortak eşitleyicisi olsun: iki nesnesi $P$, $P$ ve okları $P$ nesnesinin bütün endomorfizmaları olan diyagramın limiti. Yani her $s \colon P \to P$ için $s \circ e = e$ olur ve $e$ bu özellikle evrenseldir. Bir $f \colon P \to X$ morfizması, $f \circ e \colon E \to X$ morfizmasını verir, dolayısıyla $\{E\}$ zayıf başlangıçtır. Ayrıca $e$ bir monomorfizmadır, çünkü $e \circ a = e \circ b$ olan iki $a, b$ morfizması, aynı koninin limit üzerinden iki çarpanlara ayrılışıdır.

$h, k \colon E \to X$ olsun. $m \colon M \to E$, $h$ ve $k$ morfizmalarının eşitleyicisi olsun ve $r \colon P \to M$ bir morfizma olsun. $\{P\}$ zayıf başlangıç olduğu için böyle bir $r$ vardır. O zaman $e \circ m \circ r$, $P$ nesnesinin bir endomorfizmasıdır, dolayısıyla şu olur:
$$ e \circ (m \circ r \circ e) = (e \circ m \circ r) \circ e = e = e \circ 1_E . $$
$e$ bir monomorfizma olduğundan $m \circ r \circ e = 1_E$ olur. O zaman şu bulunur:
$$ h = h \circ m \circ r \circ e = k \circ m \circ r \circ e = k , $$
çünkü $h \circ m = k \circ m$. Demek ki her nesneye $E$ nesnesinden tek bir morfizma vardır ve $E$ başlangıç nesnesidir.
:::

::: lean thm:aft-initial
:::

Üçüncü örnekte, zayıf başlangıç kümesinin çarpımı $P = \mathbb{Z}/1 \times \mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/6$ ve $p = (0, 1, 1, 1)$ ile $(P, p)$ ikilisidir. Bu ikili, izomorfizma farkıyla resimdeki $(\mathbb{Z}/2 \times \mathbb{Z}/3 \times \mathbb{Z}/6, (1, 1, 1))$ ikilisidir. $(P, p)$ ikilisinin bir endomorfizması $p$ elemanını sabit bırakır, dolayısıyla $p$ elemanının her katını da sabit bırakır. @fig:aft-weakly-initial içindeki resmin arkasındaki program, bu $6$ kattan başka ortak sabit nokta olmadığını bulur. Böylece $E = \langle p \rangle$ olur ve $(E, p) \cong (\mathbb{Z}/6, 1)$ ikilisi başlangıç nesnesidir: $g^6 = 1$ olduğundan $1 \mapsto g$ olan bir $\mathbb{Z}/6 \to G$ homomorfizması vardır ve tektir. $\mathcal{E}$ kategorisi tam değildir. $(\mathbb{Z}/2, 0)$ ikilisinin sayılabilir sonsuz kopyasının bir $(Q, q)$ çarpımı, sonlu $\mathcal{E}((\mathbb{Z}/2, 0), (Q, q))$ kümesinden $\prod_n \mathcal{E}((\mathbb{Z}/2, 0), (\mathbb{Z}/2, 0))$ kümesine bir birebir örten fonksiyon verirdi. Her çarpanın $0$ ve birim olmak üzere $2$ elemanı olduğundan, bu kümeler çarpımının $2^{\aleph_0}$ elemanı vardır. Dolayısıyla $\mathcal{E}$ içinde böyle bir çarpım yoktur. İspat yalnızca dört ikilinin çarpımını ve sonlu bir morfizma kümesinin eşitleyicisini kullanır ve bunlar $\mathcal{E}$ içinde vardır.

## Küçük bir tam kategori bir ön sıralamadır

Neden $W$ olarak bütün nesnelerin kümesini almıyoruz? Nesneleri bir küme oluşturan bir tam kategorinin az sayıda morfizması vardır. Freyd'in [@freyd1964] aşağıdaki teoremi, yalnızca ön sıralamaların bu koşulu sağladığını gösterir.

::: theorem thm:aft-freyd-preorder (Freyd)
$\mathcal{C}$ küçük bir tam kategori olsun. O zaman $\mathcal{C}$ kategorisinin herhangi iki nesnesi arasında en çok bir morfizma vardır, yani $\mathcal{C}$ bir ön sıralamadır.
:::

::: proof
$f \ne g$ olan iki $X \to Y$ morfizması olduğunu varsayalım. $I$, $\mathcal{C}$ kategorisinin bütün morfizmalarının kümesi olsun ve $Y^I = \prod_{i \in I} Y$ olsun. Her $T \subseteq I$ alt kümesi için $u_T \colon X \to Y^I$, $i$ noktasındaki bileşeni $i \in T$ iken $f$, $i \notin T$ iken $g$ olan morfizma olsun. Farklı alt kümeler farklı bileşenler verir, bu yüzden @def:lim-product içindeki teklik gereğince $T \mapsto u_T$ birebirdir. Her $u_T$, $\mathcal{C}$ kategorisinin bir morfizmasıdır, dolayısıyla bu, birebir bir $j \colon \mathcal{P}(I) \to I$ fonksiyonu verir. $j(T)$ elemanını $T$ kümesine, diğer her elemanı $\varnothing$ kümesine gönderen $I \to \mathcal{P}(I)$ fonksiyonu örtendir. Bu, @thm:cantor-power-set ile çelişir.
:::

::: lean thm:aft-freyd-preorder
:::

Demek ki @thm:aft-initial içindeki zayıf başlangıç kümesi, bir ön sıralama dışında, bütün nesneler olamaz. Ön sıralama olmayan bir tam kategorinin nesneleri bir öz sınıf oluşturur ve teorem, bunların arasında her nesneye kendisinden bir morfizma bulunan bir küme ister. $\mathsf{Ord}^{\mathrm{op}}$ içinde böyle bir küme yoktur: bir ordinal kümesi $W$ için $\gamma = \bigcup W$ üst sınırı vardır ve $\gamma + 1$ ordinali, $\mathsf{Ord}^{\mathrm{op}}$ içinde $W$ kümesinden hiçbir morfizma almaz.

## Sonlu ön sıralama durumu

Bir ön sıralamada her endomorfizma bir birim morfizmadır, bu yüzden @thm:aft-initial içindeki eşitleyici adımı hiçbir şeyi değiştirmez. Başlangıç nesnesi, varsa, $W$ kümesinin en büyük alt sınırıdır. `aft` paketi bunu sonlu bir kısmi sıralı kümede bulur.

::: algorithm alg:aft-initial (Zayıf başlangıç kümesinden sonlu bir kısmi sıralı kümenin başlangıç nesnesi)
1. her $x \in P$ için:
2. | $w \le x$ olan bir $w \in W$ yoksa durun: $W$ zayıf başlangıç değildir
3. $m$, $W$ kümesinin en büyük alt sınırı olsun; yoksa durun
4. bir $x \in P$ için $m \not\le x$ ise durun
5. $m$ döndürün
:::

::: lean alg:aft-initial
:::

$W$ zayıf başlangıç ise ve $m$ varsa, her $x$ bir $w \in W$ elemanının, dolayısıyla $m$ elemanının üstündedir. Bu yüzden adım 4 hiçbir zaman durdurmaz ama program onu kontrol eder. Adım 2, $O(|P| \, |W|)$ karşılaştırma yapar ve `Meet` fonksiyonu $O(|P| \, |W|)$ karşılaştırma daha yapar. Döngü şöyledir.

```go file=examples/F6/aft/aft.go region=initial
for x := 0; x < P.N; x++ { // W must be weakly initial
    hit := false
    for _, w := range W {
        if P.Leq[w][x] {
            hit = true
            break
        }
    }
    if !hit {
        return -1, false
    }
}
m, ok := Meet(P, W) // the product of W in the preorder
if !ok {
    return -1, false
}
for x := 0; x < P.N; x++ {
    if !P.Leq[m][x] {
        return -1, false
    }
}
```

::: check chk:aft-initial
1. $12$ sayısının bölenlerinin bölünebilirlikle sıralanmış kısmi sıralı kümesinde $\{2, 3\}$ zayıf başlangıç mıdır? $\{1\}$ zayıf başlangıç mıdır?
2. $\mathcal{E}$ kategorisinde $\{(\mathbb{Z}/6, 1)\}$ zayıf başlangıç mıdır? $\{(\mathbb{Z}/2, 1), (\mathbb{Z}/3, 1)\}$ zayıf başlangıç mıdır?
3. @thm:aft-initial ispatında, $P$ nesnesinin bütün endomorfizmalarının ortak eşitleyicisi neden küçük bir diyagramın limitidir?
:::
