---
title: Tablo
source: content/A3-groups/12-small-groups/06-cls-table.md
source_hash: "8d89cd82"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdiye kadarki kısımlar mertebesi en çok 15 olan her grubu buldu. Bu kısım onları tek bir tabloda toplar ve tabloyu bir yönteme dönüştürür: mertebesi en çok 15 olan bir grup verildiğinde profilini hesaplar ve adını okursunuz. Örneğin $U(20)$ grubunun sekiz elemanı vardır: $1, 3, 7, 9, 11, 13, 17, 19$. 20 modülünde kare alınca $9^2 = 11^2 = 19^2 = 1$ olur, $3^2 = 7^2 = 13^2 = 17^2 = 9$ olur. Yani profil $1{:}1 \ 2{:}3 \ 4{:}4$ ve $U(20) \cong \mathbb{Z}/4 \times \mathbb{Z}/2$ olur.

## 28 grup

::: theorem thm:cls-table (Mertebesi en çok 15 olan gruplar)
İzomorfizma farkıyla mertebesi en çok 15 olan tam 28 grup vardır ve bunlar aşağıdaki tabloda listelenmiştir. Mertebesi $n \leq 15$ olan her grup, tablodaki mertebesi $n$ olan gruplardan tek biriyle izomorftur.
:::

::: proof
$n = 1$ için tek bir grup vardır. $n = 2, 3, 5, 7, 11, 13$ için @prop:cls-prime, $n = 4, 9$ için @prop:cls-p-squared, $n = 6, 10, 14$ için @prop:cls-2p ve $n = 15$ için @thm:cls-pq kullanılır. $n = 8$ için @thm:cls-order-eight, $n = 12$ için @thm:cls-order-twelve kullanılır. Bunlar $1 + 6 + 2 \cdot 2 + 3 \cdot 2 + 1 + 5 + 5 = 28$ grup verir.
:::

| $n$ | grup | mertebe profili | merkez | alt gruplar | diğer adı |
| --- | --- | --- | --- | --- | --- |
| 1 | $\mathbb{Z}/1$ | $1{:}1$ | 1 | 1 | aşikâr grup |
| 2 | $\mathbb{Z}/2$ | $1{:}1 \ 2{:}1$ | 2 | 2 | $S_2$, $\{\pm 1\}$ |
| 3 | $\mathbb{Z}/3$ | $1{:}1 \ 3{:}2$ | 3 | 2 | bir üçgenin dönmeleri |
| 4 | $\mathbb{Z}/4$ | $1{:}1 \ 2{:}1 \ 4{:}2$ | 4 | 3 | bir karenin dönmeleri, $U(5)$ |
| 4 | $\mathbb{Z}/2 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3$ | 4 | 5 | bir dikdörtgenin simetrileri, $U(8)$ |
| 5 | $\mathbb{Z}/5$ | $1{:}1 \ 5{:}4$ | 5 | 2 | bir beşgenin dönmeleri |
| 6 | $\mathbb{Z}/6$ | $1{:}1 \ 2{:}1 \ 3{:}2 \ 6{:}2$ | 6 | 4 | $U(7)$, $U(9)$ |
| 6 | $D_3$ | $1{:}1 \ 2{:}3 \ 3{:}2$ | 1 | 6 | $S_3$, bir üçgenin simetrileri |
| 7 | $\mathbb{Z}/7$ | $1{:}1 \ 7{:}6$ | 7 | 2 | bir yedigenin dönmeleri |
| 8 | $\mathbb{Z}/8$ | $1{:}1 \ 2{:}1 \ 4{:}2 \ 8{:}4$ | 8 | 4 | bir sekizgenin dönmeleri |
| 8 | $\mathbb{Z}/4 \times \mathbb{Z}/2$ | $1{:}1 \ 2{:}3 \ 4{:}4$ | 8 | 8 | $U(20)$ |
| 8 | $(\mathbb{Z}/2)^3$ | $1{:}1 \ 2{:}7$ | 8 | 16 | $U(24)$, $\mathbb{F}_2^3$ vektör uzayı |
| 8 | $D_4$ | $1{:}1 \ 2{:}5 \ 4{:}2$ | 2 | 10 | bir karenin simetrileri |
| 8 | $Q_8$ | $1{:}1 \ 2{:}1 \ 4{:}6$ | 2 | 6 | kuaterniyon birimleri |
| 9 | $\mathbb{Z}/9$ | $1{:}1 \ 3{:}2 \ 9{:}6$ | 9 | 3 | bir dokuzgenin dönmeleri |
| 9 | $\mathbb{Z}/3 \times \mathbb{Z}/3$ | $1{:}1 \ 3{:}8$ | 9 | 6 | $\mathbb{F}_3^2$ vektör uzayı |
| 10 | $\mathbb{Z}/10$ | $1{:}1 \ 2{:}1 \ 5{:}4 \ 10{:}4$ | 10 | 4 | $U(11)$ |
| 10 | $D_5$ | $1{:}1 \ 2{:}5 \ 5{:}4$ | 1 | 8 | bir beşgenin simetrileri |
| 11 | $\mathbb{Z}/11$ | $1{:}1 \ 11{:}10$ | 11 | 2 | bir on bir genin dönmeleri |
| 12 | $\mathbb{Z}/12$ | $1{:}1 \ 2{:}1 \ 3{:}2 \ 4{:}2 \ 6{:}2 \ 12{:}4$ | 12 | 6 | $U(13)$ |
| 12 | $\mathbb{Z}/2 \times \mathbb{Z}/6$ | $1{:}1 \ 2{:}3 \ 3{:}2 \ 6{:}6$ | 12 | 10 | $U(21)$ |
| 12 | $A_4$ | $1{:}1 \ 2{:}3 \ 3{:}8$ | 1 | 10 | bir dörtyüzlünün dönmeleri |
| 12 | $D_6$ | $1{:}1 \ 2{:}7 \ 3{:}2 \ 6{:}2$ | 2 | 16 | bir altıgenin simetrileri, $S_3 \times \mathbb{Z}/2$ |
| 12 | $\mathrm{Dic}_3$ | $1{:}1 \ 2{:}1 \ 3{:}2 \ 4{:}6 \ 6{:}2$ | 2 | 8 | $\mathbb{Z}/3 \rtimes \mathbb{Z}/4$ |
| 13 | $\mathbb{Z}/13$ | $1{:}1 \ 13{:}12$ | 13 | 2 | bir on üç genin dönmeleri |
| 14 | $\mathbb{Z}/14$ | $1{:}1 \ 2{:}1 \ 7{:}6 \ 14{:}6$ | 14 | 4 | bir on dört genin dönmeleri |
| 14 | $D_7$ | $1{:}1 \ 2{:}7 \ 7{:}6$ | 1 | 10 | bir yedigenin simetrileri |
| 15 | $\mathbb{Z}/15$ | $1{:}1 \ 3{:}2 \ 5{:}4 \ 15{:}8$ | 15 | 4 | bir on beş genin dönmeleri |

Sütunlar mertebe profilini, merkezin eleman sayısını ve alt grup sayısını verir. @exr:cls-compute alıştırmasındaki program 28 grubun hepsini kurar ve tablodaki her elemanı kontrol eder. Her sütun bir izomorfizma değişmezidir ve profil sütunu, her mertebedeki grupları diğer sütunların yardımı olmadan birbirinden ayırır.

::: proposition prop:cls-profiles-differ (Profil belirler)
Mertebesi aynı $n \leq 15$ olan iki grup, ancak ve ancak mertebe profilleri aynıysa izomorftur.
:::

::: proof
İzomorf grupların profilleri aynıdır (@prop:grp-isomorphism-invariants). Tersine, $G$ ve $H$ mertebesi $n \leq 15$ olan ve profilleri aynı olan gruplar olsun. @thm:cls-table gereğince $G$, tablodaki mertebesi $n$ olan bir $G'$ grubuyla, $H$ de bir $H'$ grubuyla izomorftur. O zaman $G'$ ve $H'$ aynı profile sahiptir. Tabloda mertebesi aynı olan grupların profilleri farklıdır, bu yüzden $G' = H'$ ve $G \cong H$ olur.
:::

## Bir grubu adlandırmak

Önerme tabloyu bir yönteme dönüştürür. Tek grubu olan mertebelerde yapılacak bir şey yoktur. 4 ve 9 mertebeleri için mertebesi $n$ olan bir eleman arayın. 6, 10 ve 14 mertebeleri için mertebesi 2 olan elemanları sayın: $\mathbb{Z}/2p$ içinde 1 tane, $D_p$ içinde $p$ tane vardır. 8 ve 12 mertebeleri için @fig:cls-decision en çok iki soru sorar.

::: figure fig:cls-decision {fig=a3-cls-decision width=0.95}
Mertebesi 8 veya 12 olan bir grubu profilinden adlandırmak. Mertebesi 2 olan elemanların sayısı $n_2$ ile başlayın. (a) Mertebe 8 için $n_2 = 3, 5, 7$ grubu hemen adlandırır, $n_2 = 1$ için bir soru daha gerekir. (b) Mertebe 12 için $n_2 = 7$, $D_6$ grubunu adlandırır; $n_2 = 1$ ve $n_2 = 3$ için mertebesi 12 olan bir elemanla ya da mertebesi 3 olan elemanların sayısı $n_3$ ile ilgili bir soru daha gerekir.
:::

Örneğin düzgün altıgen bir prizmanın dönmeleri mertebesi 12 olan bir grup oluşturur: eksen etrafında altı dönme ve orta düzlemdeki eksenler etrafında altı yarım dönüş. Yarım dönüşlerin ve eksen etrafındaki $180^\circ$'lik dönmenin mertebesi 2'dir, yani $n_2 = 7$ ve grup $D_6$'dır.

## İzomorfizmayı program ile test etmek

Profil, mertebe 15'e kadar her soruyu çözer, ama izomorfizmayı doğrudan test eden bir program küçük iki grubun herhangi biri için çalışır. $S$'den $T$'ye bir $f$ izomorfizması, $S$'nin $g_1, \dots, g_k$ üreteçlerinin görüntüleriyle belirlenir ve her $f(g_i)$ elemanının mertebesi $g_i$'nin mertebesiyle aynı olmalıdır. Bu yüzden bir program, mertebeleri doğru olan bütün görüntü seçimlerini deneyebilir. Her seçim için tek olası dönüşümü kurar ve onu kontrol eder.

::: algorithm alg:cls-isomorphic (Küçük grupların izomorfizması)
Girdi: iki sonlu $S$ ve $T$ grubunun tabloları. Çıktı: bir $S \to T$ izomorfizması ya da böyle bir izomorfizma olmadığı cevabı.

1. $|S| \neq |T|$ ise izomorfizma yoktur. Değilse $S$'nin $g_1, \dots, g_k$ üreteçlerini seçin.
2. $T$'nin elemanlarından, her $h_i$ elemanı $g_i$'nin mertebesine sahip olacak biçimde oluşturulan her $h_1, \dots, h_k$ listesi için 3. adımı uygulayın. Hiçbir liste başarılı olmazsa izomorfizma yoktur.
3. $f(e) = e$ alın. $S$ içinde $e$'den başlayarak gezin: $f(x)$ bilindiğinde her $i$ için $f(x g_i) = f(x) h_i$ alın. Bir elemana iki farklı görüntü verilirse ya da iki elemana aynı görüntü verilirse liste başarısız olur. Aksi durumda $f$ bir izomorfizmadır.
:::

3\. adımdaki gezinti programın kalbidir. Her elemanı bir kez ziyaret eder ve Cayley çizgesinin her okunu bir kez kontrol eder.

```go file=examples/A3/smallgroups/smallgroups.go region=extend
for len(queue) > 0 {
    x := queue[0]
    queue = queue[1:]
    for i, g := range gens {
        y, fy := s[x][g], t[f[x]][img[i]]
        switch {
        case f[y] == fy:
        case f[y] >= 0 || used[fy]:
            return nil
        default:
            f[y], used[fy] = fy, true
            queue = append(queue, y)
        }
    }
}
```

Gezinti başarısızlık olmadan biterse, her $x$ ve her $i$ için $f(x g_i) = f(x) f(g_i)$ olur. $y$'yi üreteçlerin çarpımı olarak yazmak $f(x y) = f(x) f(y)$ verir, yani $f$ bir homomorfizmadır ve aynı büyüklükteki kümeler arasında birebirdir. Listeler üzerindeki arama geriye dönüşlü bir döngüdür.

```go file=examples/A3/smallgroups/smallgroups.go region=search
var try func(i int) []int
try = func(i int) []int {
    if i == len(gens) {
        return extend(s, t, gens, img)
    }
    for b := range t {
        if ElementOrder(t, b) == ElementOrder(s, gens[i]) {
            img[i] = b
            if f := try(i + 1); f != nil {
                return f
            }
        }
    }
    return nil
}
```

Tablodaki her grubun, programın seçtiği listede en çok üç üreteci vardır. Bu yüzden en çok $15^3$ liste vardır ve test hızlıdır. Paketin testleri 28 grubu kurar, tabloyu kontrol eder ve bu grupların hiçbir ikisinin izomorf olmadığını kontrol eder.

::: check chk:cls-table
1. Mertebesi 2 olan beş elemanı bulunan, mertebesi 10 olan grubu adlandırın.
2. Mertebesi 12 olan bir grubun mertebesi 2 olan tek bir elemanı vardır ve mertebesi 12 olan hiçbir elemanı yoktur. Grubu adlandırın.
3. @sec:cls-table kısmındaki tabloda, mertebesi 1'den büyük olan hangi grupların merkezi tek elemanlıdır?
:::
