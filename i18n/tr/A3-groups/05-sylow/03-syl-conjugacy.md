---
title: Eşleniklik ve Sylow alt gruplarının sayısı
source: content/A3-groups/05-sylow/03-syl-conjugacy.md
source_hash: "d81712d2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$P$, $G$'nin bir Sylow $p$-alt grubu ise her $gPg^{-1}$ eşleniği de bir Sylow $p$-alt grubudur, çünkü $g$ ile eşleme $G$'nin bir otomorfizmasıdır ve mertebeleri korur. İkinci teorem, başka Sylow alt grubu olmadığını söyler: Sylow $p$-alt grupları eşleme altında tek bir sınıf oluşturur. Üçüncü teorem onları sayar. İki ispatta da bir $p$-grubu etki eder ve sabit noktaları @prop:act-fixed-points-mod-p ile $p$ modülünde sayılır.

## İkinci teorem

::: theorem thm:syl-second (İkinci Sylow teoremi)
$G$ sonlu bir grup, $P$ bu grubun bir Sylow $p$-alt grubu ve $Q$ de $G$'nin bir $p$-alt grubu olsun. O zaman bir $g \in G$ için $Q \subseteq gPg^{-1}$ olur. Özel olarak, $G$'nin herhangi iki Sylow $p$-alt grubu eşleniktir.
:::

::: proof
$X = G/P$, $P$'nin sol yan kümelerinin kümesi olsun. Bu kümenin $[G : P] = m$ elemanı vardır ve $p \nmid m$. $Q$, $X$ üzerinde soldan çarpmayla etki etsin: $q \cdot gP = qgP$. $Q$ bir $p$-grubu olduğundan @prop:act-fixed-points-mod-p ile $|X^Q| \equiv m \not\equiv 0 \pmod p$ bulunur. Yani bir $gP$ yan kümesi her $q \in Q$ tarafından sabit tutulur.

Şimdi $qgP = gP$ ifadesi $g^{-1} q g \in P$ demektir, yani $q \in gPg^{-1}$. Böylece $Q \subseteq gPg^{-1}$ olur. $Q$ aynı zamanda bir Sylow $p$-alt grubuysa $Q$ ve $gPg^{-1}$'nin ikisinin de $p^k$ elemanı vardır, dolayısıyla $Q = gPg^{-1}$.
:::

::: lean thm:syl-second
:::

Teoremin ikinci bir okunuşu vardır. Her $p$-alt grubu bir Sylow $p$-alt grubunun içinde yer alır, yani Sylow $p$-alt grupları en büyük $p$-alt gruplarıdır. Örneğin $S_4$'ün mertebesi 2 ya da 4 olan her alt grubu, @fig:syl-s4-two-subgroups içindeki üç $D_4$ kopyasından birinin içindedir.

::: figure fig:syl-s4-two-subgroups {fig=a3-syl-s4-two-subgroups width=0.9}
$S_4$'ün üç Sylow 2-alt grubu. Her biri, köşeleri kare çevresinde bir sırayla 1'den 4'e etiketlenmiş bir karenin simetri grubudur ve karenin köşegen çiftini korur. $\{1, 2, 3, 4\}$ kümesini iki çifte bölmenin üç yolu vardır, bu yüzden üç kare vardır.
:::

Şekildeki üç alt grup eşleniktir. $(3\ 4)$ permütasyonu birinci karenin etiketlerini ikinci kareye çevirir, bu yüzden birinci alt grubu ikinciye eşler. Aynı biçimde $(2\ 3)$, birinci alt grubu üçüncüye eşler.

## Üçüncü teorem

@def:act-centralizer içindeki gibi, $P$'nin normalleyeni için $N_G(P) = \{g \in G : gPg^{-1} = P\}$ yazın. Bu, $P$'yi içeren bir alt gruptur.

::: theorem thm:syl-third (Üçüncü Sylow teoremi)
$G$, $|G| = p^k m$ ve $p \nmid m$ olan sonlu bir grup, $P$ de bir Sylow $p$-alt grubu olsun. O zaman:

1. $n_p = [G : N_G(P)]$;
2. $n_p$, $m$'yi böler;
3. $n_p \equiv 1 \pmod p$.
:::

::: proof
$G$, $\operatorname{Syl}_p(G)$ üzerinde eşlemeyle etki etsin: $g \cdot Q = gQg^{-1}$. @thm:syl-second ile bu etkinin tek bir yörüngesi vardır: $P$'nin eşlenikleri. $P$'nin sabitleyeni $N_G(P)$'dir, bu yüzden @prop:act-class-size ile yörüngenin $[G : N_G(P)]$ elemanı vardır. Bu, 1. maddeyi ispatlar.

2\. madde için $P \subseteq N_G(P) \subseteq G$ olduğundan kule kuralı (@prop:cos-index-tower) $m = [G : P] = [G : N_G(P)] \, [N_G(P) : P] = n_p \, [N_G(P) : P]$ verir. Yani $n_p$, $m$'yi böler.

3\. madde için $P$ alt grubu $\operatorname{Syl}_p(G)$ üzerinde eşlemeyle etki etsin. @prop:act-fixed-points-mod-p ile $n_p$, sabit noktaların sayısına $p$ modülünde denktir. $P$ alt grubu bir sabit noktadır. $Q$ herhangi bir sabit nokta olsun: her $x \in P$ için $xQx^{-1} = Q$, yani $P \subseteq N_G(Q)$. O zaman $P$ ve $Q$, $N_G(Q)$'nun mertebesi $p^k$ olan alt gruplarıdır. $|N_G(Q)|$, $|G|$'yi böldüğünden bunlar $N_G(Q)$'nun Sylow $p$-alt gruplarıdır. @thm:syl-second teoremini $N_G(Q)$ grubunda uygulayınca $P = yQy^{-1}$ olacak biçimde bir $y \in N_G(Q)$ bulunur. Ama $N_G(Q)$ tanımına göre $yQy^{-1} = Q$'dur. Demek ki $P = Q$, tek bir sabit nokta vardır ve $n_p \equiv 1 \pmod p$.
:::

::: lean thm:syl-third
:::

::: corollary cor:syl-normal-iff-unique (Normal bir Sylow alt grubu)
$P$, $G$'nin bir Sylow $p$-alt grubu olsun. O zaman ancak ve ancak $P$, $G$'de normal ise $n_p = 1$ olur.
:::

::: proof
@thm:syl-second ile Sylow $p$-alt grupları $gPg^{-1}$ eşlenikleridir. Dolayısıyla ancak ve ancak her $g$ için $gPg^{-1} = P$ ise $n_p = 1$ olur. Bu da normal alt grubun tanımıdır.
:::

::: lean cor:syl-normal-iff-unique
:::

::: example ex:syl-counts (S4 ve A5 içindeki sayılar)
1. Mertebesi $24 = 8 \cdot 3$ olan $S_4$'te teorem $n_2 \in \{1, 3\}$ ve $n_3 \in \{1, 4\}$ değerlerine izin verir. Bir $D_4$ kopyası normal değildir: $(3\ 4)$ onu başka bir kopyaya eşler. Bu yüzden $n_2 = 3$ ve $N_{S_4}(D_4) = D_4$ olur, indeksi 3'tür. Mertebesi 3 olan dört alt grup $n_3 = 4$ verir ve $\langle (1\ 2\ 3) \rangle$ alt grubunun normalleyeni, 4'ü sabit tutan $S_3$ kopyasıdır, indeksi 4'tür.
2. Mertebesi $60 = 4 \cdot 3 \cdot 5$ olan $A_5$'te teorem $n_5 \in \{1, 6\}$, $n_3 \in \{1, 4, 10\}$ ve $n_2 \in \{1, 3, 5, 15\}$ değerlerine izin verir. Mertebesi 5 olan 24 eleman, her birinde 4 tanesi bulunan mertebesi 5 olan alt gruplarda yer alır ve bu tür iki alt grup yalnızca $e$'de kesişir. Böylece $n_5 = 24/4 = 6$. Aynı biçimde mertebesi 3 olan 20 eleman $n_3 = 20/2 = 10$ verir. Son olarak $V$, 5'i sabit tutan $V_4$ kopyası olsun. $V$'yi normalleyen bir $g$ elemanı, $V$'nin elemanlarını $g(5)$'i sabit tutan elemanlara eşler, bu yüzden $g(5) = 5$ olur. Dolayısıyla $N_{A_5}(V)$, 5'i sabit tutan 12 çift permütasyonun grubudur ve $n_2 = 60/12 = 5$.
:::

## İzin verilen sayılar

Sylow alt gruplarını aramadan önce üçüncü teorem size ne bekleyeceğinizi söyler. $|G| = p^k m$ ve $p \nmid m$ olsun. O zaman $n_p$, $m$'nin $d \equiv 1 \pmod p$ olan bir bölenidir. Kısa bir program bu bölenleri listeler.

::: algorithm alg:syl-admissible (İzin verilen Sylow alt grubu sayıları)
Girdi: bir $n$ mertebesi ve bir $p$ asalı. Çıktı: @thm:syl-third teoreminin mertebesi $n$ olan bir grup için izin verdiği $n_p$ sayıları.

1. Bölüm tam sayı olduğu sürece $n$'yi $p$'ye bölün ve $p \nmid m$ olacak biçimde $n = p^k m$ yazın.
2. $d = 1, 2, \dots, m$ için, $d$ sayısı $m$'yi böler ve $d \equiv 1 \pmod p$ ise $d$'yi tutun.
3. Tutulan $d$ sayılarının listesini döndürün.
:::

```go file=examples/A3/sylow/sylow.go region=admissible
_, m := Split(n, p)
var ds []int
for d := 1; d <= m; d++ {
    if m%d == 0 && d%p == 1%p {
        ds = append(ds, d)
    }
}
return ds
```

$n = 60$ için fonksiyon, @ex:syl-counts içindeki gibi $p = 2$ için $\{1, 3, 5, 15\}$, $p = 3$ için $\{1, 4, 10\}$ ve $p = 5$ için $\{1, 6\}$ döndürür. Paket ayrıca küçük bir grubun Sylow alt gruplarını Cayley tablosundan bulan `Subgroups` fonksiyonunu da içerir. Fonksiyon $\{e\}$ ile başlar ve mertebesi $p$'nin bir kuvveti olan elemanları teker teker ekler, bunu Bölüm 2'deki kapanışla yapar. Testler $S_3$, $S_4$, $A_4$, $A_5$, $D_5$ ve $\mathbb{Z}/12$ için sayıları, $\mathrm{GL}_3(\mathbb{F}_2)$ için de @sec:syl-matrix kısmındaki sayıları kontrol eder.

::: check chk:syl-conjugacy
1. Bir grubun mertebesi 21'dir ve mertebesi 7 olan tek bir alt grubu vardır. Bu alt grup neden normaldir?
2. Mertebesi 48 olan bir grup için @thm:syl-third teoreminin izin verdiği $n_2$ ve $n_3$ değerlerini sıralayın.
3. Mertebesi 24 olan bir grupta $n_3 = 4$'tür. Bir Sylow 3-alt grubunun normalleyeninin mertebesi kaçtır?
4. Bir grubun mertebesi 5 olan iki farklı alt grubu, $e$ dışında neden ayrıktır?
:::
