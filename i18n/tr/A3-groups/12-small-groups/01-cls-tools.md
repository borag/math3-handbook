---
title: Araçlar ve plan
source: content/A3-groups/12-small-groups/01-cls-tools.md
source_hash: "76177bad"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$D_4$ ile $Q_8$'i karşılaştırın. İkisinin de 8 elemanı var ve ikisi de değişmeli değil. $D_4$'te $r$ ve $r^3$ dönmeleri 4. mertebedendir. Yarım dönüş $r^2$ ile dört yansıma ise 2. mertebedendir. $Q_8$'de $-1$ elemanı 2. mertebedendir. $\pm i$, $\pm j$, $\pm k$ olan altı eleman ise 4. mertebedendir, çünkü $i^2 = j^2 = k^2 = -1$. Demek ki $D_4$'te 2. mertebeden beş eleman, $Q_8$'de ise bir eleman var. Bir izomorfizma, 2. mertebeden bir elemanı 2. mertebeden bir elemana götürür. Bu yüzden $D_4$ ile $Q_8$ izomorf değildir. Bu sayım, bölümün ana değişmezidir.

## Mertebe profili

::: definition def:cls-order-profile (Mertebe profili)
$G$ sonlu bir grup olsun. $G$'nin **mertebe profili** (order profile), her $d \geq 1$ tam sayısını $G$'deki mertebesi $d$ olan elemanların sayısına götüren fonksiyondur. Bunu, mertebesi $d$ olan $c \neq 0$ eleman bulunan her $d$ için bir tane olmak üzere, $d{:}c$ biçimindeki ikililerin listesi olarak yazarız.
:::

::: lean def:cls-order-profile
:::

Böylece $D_4$'ün profili $1{:}1 \ 2{:}5 \ 4{:}2$, $Q_8$'in profili $1{:}1 \ 2{:}1 \ 4{:}6$ olur. Her profilde sayıların toplamı $|G|$'dir, $d = 1$ için sayı 1'dir ve ortaya çıkan her $d$, Lagrange teoremine (@thm:cos-lagrange) göre $|G|$'yi böler.

@prop:grp-isomorphism-invariants gereğince izomorf gruplarda her mertebeden eşit sayıda eleman vardır. Yani izomorf grupların [mertebe profili]{.idx} aynıdır ve profilleri farklı olan iki grup izomorf değildir. Bunun karşıtı genel olarak yanlıştır: @sec:cls-beyond, aynı profile sahip mertebesi 16 olan iki grup gösterir. 15'e kadar olan mertebelerde karşıt doğrudur ve bunu @prop:cls-profiles-differ ispatlar.

Üç tür grubun profilini hemen yazabilirsiniz.

1. *Devirli gruplar.* $\mathbb{Z}/n$'de mertebesi $d$ olan elemanlar, mertebesi $d$ olan tek alt grubun üreteçleridir. Bu yüzden $n$'nin her $d$ böleni için $\varphi(d)$ tane vardır, nitekim @prop:cos-phi-sum ispatı bunu gösterir. $n = 8$ için profil $1{:}1 \ 2{:}1 \ 4{:}2 \ 8{:}4$'tür.
2. *Çarpımlar.* $A \times B$'de $(a, b)$'nin mertebesi, $a$ ile $b$'nin mertebelerinin en küçük ortak katıdır. $\mathbb{Z}/4 \times \mathbb{Z}/2$'de $(2, 0)$, $(0, 1)$ ve $(2, 1)$ elemanları 2. mertebedendir, birinci bileşeni 1 ya da 3 olan dört eleman ise 4. mertebedendir. Profil $1{:}1 \ 2{:}3 \ 4{:}4$'tür.
3. *Dihedral gruplar.* $D_n$'de $n$ yansıma 2. mertebedendir ve dönmeler $n$. mertebeden bir devirli grup oluşturur. $n$ tek sayıysa $D_n$'nin profili, $\mathbb{Z}/n$'nin profiline $2{:}n$ eklenerek elde edilir.

Bir program, bir grubun profilini tablosundan bulur. Her elemanın mertebesini tekrarlı çarpmayla hesaplar ve sayar.

::: algorithm alg:cls-order-profile (Mertebe profili)
Girdi: birim eleman 0 olacak şekilde, sonlu bir $G$ grubunun çarpım tablosu. Çıktı: $G$'nin mertebe profili.

1. Her $a$ elemanı için, çarpım birim eleman olana kadar $a$'yı kendisiyle çarpın. Çarpan sayısı $a$'nın mertebesidir.
2. Her mertebeden elemanları sayın.
:::

`smallgroups` paketi bunu birkaç satırda yapar.

```go file=examples/A3/smallgroups/smallgroups.go region=profile
prof := map[int]int{}
for a := range t {
    prof[ElementOrder(t, a)]++
}
```

Her mertebe en çok $|G|$ çarpım ister. Bu yüzden iş en çok $|G|^2$ çarpımdır ve bu bölümün grupları için bu birkaç yüz eder.

## Araçlar

Bu bölümün ispatları, önceki bölümlerden şu sonuçları kullanır.

1. *Lagrange.* Her elemanın mertebesi $|G|$'yi böler (@thm:cos-lagrange). Mertebesi asal olan grup devirlidir (@cor:cos-prime-order).
2. *Cauchy.* Bir $p$ asalı $|G|$'yi bölüyorsa $G$'nin mertebesi $p$ olan bir elemanı vardır (@thm:act-cauchy).
3. *Sylow.* $|G| = p^a m$ ve $p \nmid m$ ise Sylow $p$-alt gruplarının sayısı $n_p$, $m$'yi böler ve $p$ modülünde 1'e denktir (@thm:syl-third). Bütün Sylow $p$-alt grupları eşleniktir (@thm:syl-second). Bu yüzden ancak ve ancak Sylow $p$-alt grubu normal ise $n_p = 1$ olur.
4. *İndeksi 2 olan alt grup.* İndeksi 2 olan bir alt grup normaldir (@prop:hom-index-two) ve her elemanın karesini içerir (@lem:cos-index-two-squares).
5. *Yarı direkt çarpımlar.* $N$, $G$'de normal ve $H$, $N$'nin bir tümleyeni ise $G \cong N \rtimes_\varphi H$ olur. Burada $\varphi$ eşlemedir (@thm:sdp-internal-semidirect). Otomorfizmalarla birbirinden ayrılan bükümler izomorf grupları verir (@prop:sdp-isomorphic-twists).
6. *Değişmeli gruplar.* $n = p_1^{e_1} \cdots p_r^{e_r}$ ise mertebesi $n$ olan $p(e_1) \cdots p(e_r)$ değişmeli grup vardır. Burada $p(e)$, $e$'nin bölüntü sayısıdır (@prop:fab-count-p-power).
7. *Sunumlar.* Bir grubun elemanları bir sunumun bağıntı sözcüklerini sağlıyorsa von Dyck teoremi, sunumla verilen gruptan bir homomorfizma verir (@thm:pres-dyck).

Altıncı araç değişmeli grupları çözer. $p(1) = 1$, $p(2) = 2$ ve $p(3) = 3$ olduğundan, 15'e kadar olan mertebelerin her birinde bir değişmeli grup vardır. İstisnalar, ikişer tane olan 4, 9 ve 12 ile üç tane olan 8'dir. Bu toplam 20 değişmeli grup eder. Bölümün işi, değişmeli olmayan grupları bulmak ve başka grup olmadığını göstermektir.

## Plan

15'e kadar olan mertebeleri, asal çarpanlara ayrılışlarının biçimine göre sıralarız:

| biçim | mertebeler | kısım |
| --- | --- | --- |
| $1$ ve $p$ | 1, 2, 3, 5, 7, 11, 13 | @sec:cls-prime-squares |
| $p^2$ | 4, 9 | @sec:cls-prime-squares |
| $pq$ | 6, 10, 14, 15 | @sec:cls-pq |
| $p^3$ | 8 | @sec:cls-order-eight |
| $p^2 q$ | 12 | @sec:cls-order-twelve |

Her mertebe için önce, o mertebedeki her grubun kısa bir listedeki gruplardan birine izomorf olduğunu gösteririz. Sonra listedeki grupların profillerinin farklı olduğunu gösteririz. @sec:cls-table sonuçları tek bir tabloda toplar.

::: check chk:cls-tools
1. $\mathbb{Z}/6$ ile $S_3$'ün mertebe profillerini bulun.
2. $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$'nin mertebe profilini bulun.
3. @prop:fab-count-p-power sonucunu kullanarak mertebesi 8 ve 12 olan değişmeli grupları sayın ve listeleyin.
:::
