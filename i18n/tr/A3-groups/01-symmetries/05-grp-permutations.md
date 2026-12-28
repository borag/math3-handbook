---
title: Permütasyonlar
source: content/A3-groups/01-symmetries/05-grp-permutations.md
source_hash: "cd302cd0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karenin her simetrisi dört köşeyi dört yer arasında hareket ettirir, yani 1'den 4'e kadar olan sayıların bir yeniden düzenlenmesini verir. Bir kümenin yeniden düzenlemeleri hiçbir şekle ihtiyaç duymadan anlam taşır. Bu yeniden düzenlemeler simetrik grupları oluşturur. Permütasyon grupları, denklemler teorisinde incelenen ilk gruplardı.

## Bir kümenin simetrik grubu

::: definition def:grp-symmetric-group (Simetrik grup)
$X$ bir küme olsun. $X \to X$ biçimindeki bütün [[bijective|birebir örten fonksiyonlar]]ın kümesine, bileşke işlemiyle birlikte, $X$ üzerindeki **simetrik grup** (symmetric group) denir ve bu grup $S_X$ ile gösterilir. Elemanları $X$'in [permütasyon]{.idx}larıdır. $X = \{1, 2, \dots, n\}$ için $S_n$ yazarız.
:::

::: lean def:grp-symmetric-group
:::

Bu bir gruptur. İki birebir örten fonksiyonun bileşkesi birebir örtendir (@cor:fun-comp-bijective) ve bileşke birleşmelidir (@prop:fun-comp-assoc). $X$'in [[identity-function|birim fonksiyon]]u grubun birim elemanıdır. Her birebir örten fonksiyonun bir [[inverse-function|ters fonksiyon]]u vardır ve bu da birebir örtendir (@thm:bijective-iff-inverse). Simetrilerde olduğu gibi, $\sigma\tau$ çarpımı $\sigma \circ \tau$ demektir: önce $\tau$, sonra $\sigma$.

::: proposition prop:grp-symmetric-order ($S_n$'nin mertebesi)
$S_n$ grubunun $n!$ elemanı vardır.
:::

::: proof
$\{1, \dots, n\}$ kümesinin bir $\sigma$ permütasyonu, birbirinden farklı $\sigma(1), \sigma(2), \dots, \sigma(n)$ sayılarının listesiyle belirlenir. $\sigma(1)$ için $n$ seçenek vardır. $\sigma(2)$, $\sigma(1)$'den farklı olmak zorunda olduğu için $n - 1$ seçenek vardır ve böyle devam ederek $\sigma(n)$ için $1$ seçeneğe ineriz. Böylece $n(n - 1) \cdots 1 = n!$ permütasyon vardır.
:::

::: lean prop:grp-symmetric-order
:::

Mertebeler hızla büyür: $|S_3| = 6$, $|S_4| = 24$, $|S_5| = 120$ ve $|S_{10}| = 3\,628\,800$.

## İki satırlı yazım ve çarpımlar

$\{1, \dots, n\}$ kümesinin bir $\sigma$ permütasyonunu, üst satıra $1, \dots, n$ sayılarını ve altlarına görüntülerini yazarak gösteririz:
$$ \sigma = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 3 & 4 & 5 & 2 & 1 \end{pmatrix} $$
permütasyonu $1$'i $3$'e, $2$'yi $4$'e, $3$'ü $5$'e, $4$'ü $2$'ye ve $5$'i $1$'e gönderir. Bu, [iki satırlı yazım]{.idx}dır. @fig:grp-permutation-arrows içindeki sol panel, $\sigma$'yı üst satırdan alt satıra giden oklarla çizer. $\sigma^{-1}$ tersi okları ters çevirir: iki satırın yerini değiştirin ve sütunları yeni üst satıra göre sıralayın.

Çarpmak için her sayıyı çarpanlar boyunca sağdan sola izleyin. Şu permütasyonu alalım:
$$ \tau = \begin{pmatrix} 1 & 2 & 3 & 4 & 5 \\ 2 & 1 & 3 & 5 & 4 \end{pmatrix} . $$
O zaman $\sigma\tau$, $1$'i $\sigma(\tau(1)) = \sigma(2) = 4$'e gönderir ve aynı biçimde $2 \mapsto 3$, $3 \mapsto 5$, $4 \mapsto 1$, $5 \mapsto 2$ olur. Öbür çarpım $\tau\sigma$, $1$'i $\tau(3) = 3$'e gönderir. Demek ki $\sigma\tau \neq \tau\sigma$.

## Devirlere ilk bakış

Bir sayıdan başlayın ve $\sigma$'nın oklarını izleyin: $1 \mapsto 3 \mapsto 5 \mapsto 1$. $X$ sonlu ve $\sigma$ birebir olduğu için yürüyüş başladığı yere döner. $2$ ve $4$ sayıları ikinci bir halka oluşturur: $2 \mapsto 4 \mapsto 2$. Şöyle yazarız:
$$ \sigma = (1\ 3\ 5)(2\ 4) . $$
Birbirinden farklı $a_i$ sayılarıyla $(a_1\ a_2\ \dots\ a_k)$ sembolü, $a_1$'i $a_2$'ye, $a_2$'yi $a_3$'e gönderen ve böyle sürdürerek $a_k$'yi yeniden $a_1$'e gönderen, diğer bütün sayıları sabit bırakan [devir]{.idx}dir. Uzunluğu $k$'dir. Uzunluğu 2 olan devir bir [transpozisyon]{.idx}dur. @fig:grp-permutation-arrows içindeki sağ panel $\sigma$'nın iki devrini çizer.

::: figure fig:grp-permutation-arrows {fig=a3-grp-permutation-arrows width=0.95}
Alt satırı $3\ 4\ 5\ 2\ 1$ olan $\sigma$ permütasyonu. Solda: her sayıdan görüntüsüne giden bir ok. Sağda: aynı oklar halkalar hâlinde sıralanmış, yani $(1\ 3\ 5)$ ve $(2\ 4)$ devirleri.
:::

Aynı yürüyüş sonlu bir kümenin her permütasyonu için işe yarar. En küçük sayıdan başlayın, yürüyüş geri dönene kadar okları izleyin ve devri yazın. Sonra henüz kullanılmamış en küçük sayıdan yeniden başlayın. Bu yolla bulunan devirler [ayrık]{.idx}tır: hiçbir sayı ikisinde birden bulunmaz. Sabit noktalar uzunluğu 1 olan devirlerdir ve onları yazmayız. Böylece sonlu bir kümenin her permütasyonu ayrık devirlerin çarpımıdır. Bölüm 6, bu çarpımın devirlerin sırası farkıyla tek olduğunu ve ayrık devirlerin birbiriyle değişmeli olduğunu ispatlar.

Bir devir, kendi sayılarından herhangi biriyle başlayarak yazılabilir: $(1\ 3\ 5) = (3\ 5\ 1) = (5\ 1\ 3)$. Ayrık olmayan devirler de sağdan sola çarpılabilir. Örneğin $S_3$ içinde
$$ (1\ 2)(2\ 3) = (1\ 2\ 3), \qquad (2\ 3)(1\ 2) = (1\ 3\ 2) . $$
İlk çarpımda $1$, $(2\ 3)$ tarafından sabit tutulur ve sonra $(1\ 2)$ tarafından $2$'ye gönderilir. $2$, $3$'e gider ve orada kalır. $3$, $2$'ye ve sonra $1$'e gider. İki çarpım farklıdır, bu yüzden $S_3$ değişmeli değildir. $n \geq 3$ olan her $S_n$ de değişmeli değildir, çünkü aynı iki transpozisyon onun içindedir.

::: pitfall pit:grp-left-to-right
Bazı kitaplar ve programlar permütasyonları soldan sağa çarpar: onlara göre $\sigma\tau$ önce $\sigma$, sonra $\tau$ demektir. GAP bilgisayar cebir sistemi böyle yapar. Bir $\sigma_1 \sigma_2 \cdots \sigma_k$ çarpımını bu sıradan bizim sıramıza çevirmek için çarpanları ters çevirin: bu, bizim $\sigma_k \cdots \sigma_2 \sigma_1$ çarpımımızdır. Tek bir permütasyonun devir gösterimi iki sırada da aynıdır. Tersler ve bir elemanın mertebesi (@sec:grp-order) de değişmez.
:::

## Bir programda permütasyonlar

`examples/A3/perm` paketi, $0, 1, \dots, n - 1$ noktalarının bir permütasyonunu, `p[i]` değeri `i`'nin görüntüsü olan bir `p` dilimi olarak saklar. Metotları, kitaptaki gibi $1, \dots, n$ noktalarıyla devir gösterimini yazdırır ve okur. Çarpım sağdan sola kuralını izler:

```go file=examples/A3/perm/perm.go region=compose
r := make(Perm, len(p))
for i := range q {
    r[i] = p[q[i]] // i goes to q[i], and then to p[q[i]]
}
```

Örneğin `perm.MustParse("(1 2)(2 3)", 3).String()` ifadesi `(1 2 3)` döndürür. Paket ayrıca tersi, devirleri, mertebeyi (bir sonraki kısımdaki @alg:grp-order) ve A1'in işaretini (@def:permutation-sign) de içerir.

## Permütasyon olarak simetriler

Düzgün bir $n$-genin bir $g$ simetrisi köşelerini permüte eder ve @thm:grp-dihedral-elements gereğince bu permütasyonla belirlenir. Böylece $D_n$'yi $S_n$ içindeki $2n$ permütasyonluk bir küme olarak görebiliriz. @fig:grp-opening içindeki numaralandırmada kare şunları verir:
$$ r = (1\ 2\ 3\ 4), \qquad s = (2\ 4), \qquad rs = (1\ 2)(3\ 4), \qquad r^2 = (1\ 3)(2\ 4) . $$
Üçgen için köşelerin bütün $3! = 6$ permütasyonu simetridir, yani $D_3$ ve $S_3$ elemanları farklı adlandırılmış aynı gruptur. Kare için köşelerin $24$ permütasyonundan yalnızca $8$'i simetridir. $(1\ 2)$ permütasyonu bunlardan biri değildir: iki komşunun yerini değiştirir ve diğer iki köşeyi yerinde bırakır, bu da 1 ve 3 köşelerini komşu yapar.

## Birkaç permütasyondan bir grup

$r = (1\ 2\ 3\ 4)$ ve $s = (2\ 4)$ permütasyonları karenin sekiz simetrisinin hepsini çarpım olarak verir: $e$, $r$, $r^2$, $r^3$, $s$, $rs$, $r^2 s$, $r^3 s$. Bir program, verilen birkaç permütasyonun bütün çarpımlarını cevabı önceden bilmeden bulabilir. $e$ ile başlar ve bulduğu her elemanı verilen her permütasyonla çarpar, yeni çarpım kalmayana kadar sürdürür.

::: algorithm alg:grp-closure (Bazı permütasyonların bütün çarpımları)
1. $e$'yi bir $L$ listesine koyun
2. $L$'nin henüz işlenmemiş bir $x$ elemanı olduğu sürece
3. | verilen her $g$ permütasyonu için $gx$'i hesaplayın ve $L$'de yoksa $L$'nin sonuna ekleyin
4. | $x$'i işlenmiş olarak işaretleyin
5. $L$'yi döndürün
:::

```go file=examples/A3/cayley/cayley.go region=closure
for next := 0; next < len(g.Elems); next++ {
    x := g.Elems[next]
    for _, s := range gens {
        y := mul(s, x) // first x, then s
        if _, ok := g.Index[key(y)]; !ok {
            g.add(y)
        }
    }
}
```

Sonunda $L$ listesi, verilen permütasyonların bütün çarpımlarını içerir. $L$'nin her elemanı yapısı gereğince böyle bir çarpımdır. Tersine, bir $g_1 g_2 \cdots g_k$ çarpımı $k$ üzerinde tümevarımla $L$'dedir, çünkü $g_2 \cdots g_k$, $L$'dedir ve işlenir. Tersler kendiliğinden gelir: bir $g$ permütasyonunun @prop:grp-finite-order gereğince bir $m$ mertebesi vardır, bu yüzden $g^{-1} = g^{m-1}$, $g$'nin kopyalarının çarpımıdır. `cayley` paketi elemanları bir indeksle saklar, bu yüzden Cayley tablosunu da yazabilir ve her mertebeden kaç eleman olduğunu sayabilir. @exr:grp-closure-compute alıştırması bunu kullanır.

## Permütasyon matrisleri

$S_n$ içindeki bir $\sigma$ için, her $\mathbf{e}_j$ standart taban vektörü için $M_\sigma \mathbf{e}_j = \mathbf{e}_{\sigma(j)}$ olan $n \times n$ matrisine $M_\sigma$ diyelim. Sütunları $I_n$'in sütunlarının yeni bir sırasıdır, dolayısıyla satırları da $I_n$'in satırlarının yeni bir sırasıdır: bu, A1'in bir permütasyon matrisidir (@def:permutation-matrix). Örneğin $S_3$ içindeki $\sigma = (1\ 2\ 3)$ için
$$ M_\sigma = \begin{bmatrix} 0 & 0 & 1 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{bmatrix} . $$
Çarpım, permütasyonların çarpımını izler:
$$ M_\sigma M_\tau \mathbf{e}_j = M_\sigma \mathbf{e}_{\tau(j)} = \mathbf{e}_{\sigma(\tau(j))} = M_{\sigma\tau} \mathbf{e}_j , $$
yani $M_\sigma M_\tau = M_{\sigma\tau}$. Farklı permütasyonlar farklı matrisler verir. Böylece $n!$ permütasyon matrisi, her $F$ cismi için $\mathrm{GL}_n(F)$ içinde $S_n$'nin bir kopyasını oluşturur. A1, $\det M_\sigma$ değerinin $\sigma$'nın işareti olduğunu bulmuştu. Bölüm 3 bunu gruplar arasında bir dönüşüm olarak okur.

::: pitfall pit:grp-row-convention
A1 bir permütasyon matrisini satırlarıyla tanımlar: matrisin $i$. satırı, $I_n$'in $\sigma(i)$. satırıdır. Bizim kuralımızla bu matris $M_\sigma$ değil, $M_{\sigma^{-1}}$ olur. İki kural da aynı matrisler kümesini verir. Permütasyonların çarpımını matrislerin çarpımına aynı sırayla çeviren yalnızca sütunlarla verilen kuraldır.
:::

::: check chk:grp-permutations
1. $S_4$ içinde $(1\ 2\ 3)(3\ 4)$ çarpımını hesaplayın ve ayrık devirlerin çarpımı olarak yazın.
2. $(1\ 3\ 5)(2\ 4)$ permütasyonunun tersini devir gösterimiyle yazın.
3. Soldan sağa çarpan bir programda, $(1\ 2)$ ile $(2\ 3)$'ün bu sıradaki çarpımı yazdırılıyor. Bu hangi permütasyondur?
:::
