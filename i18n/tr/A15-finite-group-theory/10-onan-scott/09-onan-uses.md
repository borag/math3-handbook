---
title: Teoremin kullanılışı
source: content/A15-finite-group-theory/10-onan-scott/09-onan-uses.md
source_hash: "71189061"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:onan-scott teoremi nasıl kullanılır? Bütün ilkel gruplar için bir şey ispatlamak üzere onu beş tipin her biri için ispatlayabiliriz. İlk örneğimiz $A_n$ ve $S_n$'nin maksimal alt gruplarının listesidir.

## Simetrik grupların maksimal alt grupları

::: corollary cor:onan-maximal-symmetric ($A_n$ ve $S_n$'nin maksimal alt grupları) {lean="none: not in Mathlib"}
$n \ge 5$ olsun, $A$, $A_n$ ya da $S_n$ olsun ve $G \ne A_n$, $A$'nın maksimal bir alt grubu olsun. O zaman $S_n$'nin şu $M$ alt gruplarından biri için, $S_n$'de eşlenik olma farkıyla, $G = A \cap M$'dir:

(a) $n = a + b$ ve $1 \le a < b$ ile $M = S_a \times S_b$; bu, $a$ noktalı bir kümenin sabitleyenidir;

(b) $n = ab$ ve $a, b \ge 2$ ile $M = S_a \wr S_b$; bu, $a$ noktalı $b$ kümeye bir bölüntünün sabitleyenidir;

(c) $n = p^d$ ile $M = \mathrm{AGL}_d(p)$;

(d) değişmeli olmayan bir $T$ basit grubu ve $k \ge 2$ için, $n = |T|^{k-1}$ ile $M = W(T, k)$;

(e) $n = m^l$, $m \ge 5$ ve $l \ge 2$ ile çarpım etkisindeki $M = S_m \wr S_l$;

(f) $M = G$, hemen hemen basit tipli ilkel bir gruptur.
:::

Sonuç, (a)'dan (f)'ye kadar her grubun maksimal olduğunu söylemez. İspat şu basit düşünceyi kullanır: maksimal bir alt grup, onun üzerindeki uygun her gruba eşittir.

::: proof
$A_n \not\le G$'dir. $A = A_n$ için bu açıktır, çünkü $G \ne A$'dır. $A = S_n$ için $A_n$'yi içeren bir alt grup $A_n$ ya da $S_n$'dir.

*İlke.* $G \le M \le S_n$ ve $A_n \not\le M$ olsun. O zaman $A \cap M \ne A$ ve $G \le A \cap M$'dir. $G$ maksimal olduğundan $G = A \cap M$'dir.

*$A_n \not\le M$ için bir ölçüt.* $R \ne 1$, $M$'nin ne $A_n$ ne $S_n$ olan bir normal alt grubu olsun. O zaman $A_n \not\le M$'dir. Gerçekten, aksi hâlde $M$, $A_n$ ya da $S_n$ olurdu ve $R$ bunların normal alt gruplarından biri olurdu (@thm:alt-an-simple, @cor:alt-normal-sn).

*$G$ geçişli değildir.* O zaman $G$, $1 \le a \le n/2$ olan $a$ noktalı bir kümeyi korur. $M$ bu kümenin $S_n$ içindeki sabitleyeni olsun. Geçişli $A_n$ grubu $M$'nin içinde değildir, bu yüzden $G = A \cap M$'dir. $a = n/2$ olduğunu varsayalım. Kümeye ve tümleyenine bölüntünün $M'$ sabitleyeni $M$'yi 2 indeksiyle içerir. $A_n$ grubu ilkeldir, bu yüzden $A_n \not\le M'$'dür ve ilke gereğince $G = A \cap M'$'dür. $n \ge 5$ olduğundan $a \ge 3$'tür ve $M$ tek permütasyonlar içerir. Demek ki $A \cap M$ ile $A \cap M'$'nün mertebeleri farklıdır ve bu bir çelişkidir. Dolayısıyla $a < n/2$'dir ve bu (a)'dır.

*$G$ geçişlidir ve ilkel değildir.* O zaman $G$, (b)'deki gibi bir bölüntüyü korur. Bölüntünün $M$ sabitleyeni @thm:prim-imprimitive gereğince $S_a \wr S_b$'dir. İlkel $A_n$ grubunu içermez. Demek ki $G = A \cap M$'dir.

*$G$ ilkeldir.* $G$'nin tipini ve @thm:onan-scott teoremini kullanırız.

$G$ afinse @thm:prim-affine gereğince $G \le M = \mathrm{AGL}_d(p)$'dir. Ötelemeler $M$'nin değişmeli bir normal alt grubunu oluşturur. Ölçüt gereğince $A_n \not\le M$ ve $G = A \cap M$'dir. Bu (c)'dir.

$G$ hemen hemen basitse (f) geçerlidir.

$G$ köşegen tipliyse $G \le M = W(T, k)$'dir. Bu grubun, $k \ge 2$ ile $T^k$ normal alt grubu vardır. Bu, ne $A_n$ ne $S_n$'dir: basit değildir ve kendi komütatör alt grubuna eşittir, $S_n$ ise eşit değildir. Demek ki $G = A \cap M$'dir ve bu (d)'dir.

$G$ çarpım tipliyse $m = |Y|$ olmak üzere $G \le H \wr S_l \le M = \operatorname{Sym}(Y) \wr S_l$'dir. $H$'nin kaidesi çözülebilir değildir, bu yüzden $m \ge 5$'tir (@thm:solv-sn). $\operatorname{Alt}(Y)^l$ grubu $M$'de normaldir ve ölçüt önceki gibi uygulanır. Bu (e)'dir.

$G$ burulmuş çelenk tipliyse $N = \operatorname{Soc}(G) \cong T^k$ düzenlidir. $X$'i, $N$ sol ötelemelerle etki edecek biçimde $N$ ile özdeşleştiririz. $M$, $N$'nin $\operatorname{Sym}(X)$ içindeki normalleyeni olsun. O zaman $G \le M$'dir ve $R = N$ ile ölçüt $G = A \cap M$ verir. @thm:prim-holomorph gereğince $M$, sağ ötelemelerin $C$ grubunu içerir. Bu, $N$'ye izomorftur ve $N$'yi merkezler. $C$, değişmeli olmayan bir basit grubun bir kuvveti olduğundan kendi komütatör alt grubuna eşittir, bu yüzden $C \le A_n \le A$'dır. Dolayısıyla $C \le G$'dir. Bu, @prop:onan-embedding önermesindeki $C_G(N) = 1$ ile çelişir. Demek ki bu tip ortaya çıkmaz.
:::

$n = 5$ için $S_5$'in listesi kısadır: $A_5$'in yanında $S_1 \times S_4$, $S_2 \times S_3$ ve $\mathrm{AGL}_1(5)$. $n = 8$ ve $A = A_8$ için (b) durumundaki $A \cap (S_2 \wr S_4)$ grubu maksimal değildir. $A_8$'in içerdiği bir $\mathrm{AGL}_3(2)$ grubunun içindedir [@basile2001]. $\mathrm{AGL}_3(2)$ grubunun kendisi $A_8$'de maksimaldir, bkz. @exr:onan-agl-maximal.

Listedeki gruplar ne zaman maksimaldir? (a) ve (b) için cevap kısadır [@basile2001]. $a \ne b$ olan $A \cap (S_a \times S_b)$ grupları $A$'da maksimaldir. $A \cap (S_a \wr S_b)$ grupları, $a = 2$ ve $b = 4$ ile $A = A_8$ dışında maksimaldir. (c)'den (f)'ye kadar olan ilkel gruplar için hangilerinin maksimal olduğunu Liebeck, Praeger ve Saxl belirledi [@liebeck1987]. *Liebeck, Praeger ve Saxl teoremi* olan bu sonuç istisnaları listeler ve sonlu basit grupların sınıflandırılmasını kullanır. Onu burada ispatlamıyoruz.

## Beş tip ya da sekiz tip

Başka kitaplar ilkel grupları sekiz tipe ayırır. Bu daha ince ayrımı Kovács önerdi, ilk kez Praeger kullandı [@praeger1990; @praegerschneider2015]. Ayrım, iki minimal normal alt grubu olan grupları öbürlerinden ayırır ve çarpım tipini @lem:onan-coordinates lemmasındaki $H$ grubuna göre böler. Tablo adları karşılaştırır.

| Bizim tipimiz | Daha ince tip | Koşul |
| --- | --- | --- |
| afin | HA | yok |
| hemen hemen basit | AS | yok |
| köşegen | HS | $k = 2$ ve üst grup $1$ |
| köşegen | SD | bir minimal normal alt grup |
| çarpım | PA | $H$ hemen hemen basit |
| çarpım | HC | $H$'nin tipi HS |
| çarpım | CD | $H$'nin tipi SD |
| burulmuş çelenk | TW | yok |

Harfler İngilizce adların kısaltmasıdır. Yukarıdan aşağıya bunlar değişmeli bir grubun holomorfu, hemen hemen basit, basit bir grubun holomorfu ve basit köşegendir. Sonra çarpım etkisi, bileşik bir grubun holomorfu, bileşik köşegen ve burulmuş çelenk gelir. İlkel bir grubun ancak ve ancak tipi HS ya da HC ise iki minimal normal alt grubu vardır. Bu iki tipte ve HA tipinde grup, $\lambda(M)\rho(M) \le G \le \operatorname{Hol}(M)$ olan düzenli bir $M$ normal alt grubu içerir.

## Kuazi ilkel gruplar

$1$'den farklı her normal alt grubu geçişli olan geçişli bir gruba **kuazi ilkel grup** (quasiprimitive group) denir. @thm:prim-normal-transitive gereğince her ilkel grup kuazi ilkeldir. Karşıtı yanlıştır: @pit:prim-quasiprimitive, bir yirmiyüzlünün 12 köşesi üzerinde $A_5$'i gösterir. Aynı biçimde, basit bir grubun her geçişli etkisi kuazi ilkeldir.

Bu daha zayıf koşul neden? $G$, bir çizgenin köşeleri üzerinde geçişli olarak etki etsin. Bir normal alt grubun yörüngeleri, üzerinde $G$'nin yine etki ettiği daha küçük bir çizge oluşturur. $G$ kuazi ilkelse $1$'den başka hiçbir normal alt grup, birden çok köşesi olan daha küçük bir çizge vermez. Praeger bu gruplar için O'Nan-Scott türünden bir teorem ispatladı [@praeger1993]. Onu [@fawcett2021] içindeki biçimiyle ifade ediyoruz ve burada ispatlamıyoruz. Sonlu bir kuazi ilkel grubun en çok iki minimal normal alt grubu vardır, bu yüzden kaidesi yine $T^k$'dir. Tipler, daha zayıf koşullarla, aynıdır:

- hemen hemen basit tipte $T$ düzenli olabilir;
- köşegen tipte üst grup $k$ çarpan üzerinde yalnızca geçişlidir ya da $k = 2$'dir ve üst grup $1$'dir;
- çarpım tipinde $H$ yalnızca kuazi ilkeldir ve hemen hemen basit $H$ için etki, çarpım etkisi olmak zorunda değildir;
- burulmuş çelenk tipinde kaide düzenlidir ve $G_x$, $k \ge 2$ çarpan üzerinde yalnızca geçişlidir.

## Tipi bir programla bulmak

Teoremin ispatı aynı zamanda bir yöntemdir. Permütasyonlarla verilen küçük bir grup için her adım hesaplanabilir.

::: algorithm alg:onan-type (İlkel bir grubun tipi) {lean="none: checked by the Go tests"}
Girdi: $\{0, \dots, n - 1\}$ üzerinde ilkel bir $G$ grubu, elemanlarının listesi olarak. Çıktı: tip ve $k$ sayısı.

1. $N = \operatorname{Soc}(G)$'yi hesaplayın. $N$ değişmeliyse *afin* tipini ve $|N| = p^d$ olan $d$ sayısını döndürün.
2. $N$'nin $T_1, \dots, T_k$ basit çarpanlarını hesaplayın. $k = 1$ ise *hemen hemen basit* tipini döndürün.
3. $0$ noktasının $N_0$ sabitleyenini hesaplayın. $|N_0| = 1$ ise *burulmuş çelenk* tipini döndürün.
4. $N_0$'ın $T_1$'e izdüşümünün $q$ mertebesini hesaplayın. $q = |T_1| = |N_0|$ ise *köşegen* tipini döndürün.
5. Aksi hâlde *çarpım* tipini döndürün.
:::

*Algoritma doğrudur.* 1'den 3'e kadar olan adımlar tip 1, 2 ve 5'i @thm:onan-scott teoreminin tablosundan okur. Tip 3'te $N_0 \cong T$'nin $T_1$'e izdüşümü birebir örtendir, bu yüzden 4. adım $q = |T_1| = |N_0|$ bulur. Tip 4'te $N_0$ grubu, aşikâr olmayan $l \ge 2$ grubun bir direkt çarpımıdır. $q = |T_1|$ ise ispatın Durum C2'sindeyizdir ve $|N_0| = |T|^l > q$'dur. Demek ki 4. adım yanlış tipi döndürmez. $N_0$'ın $T_1$'e izdüşümünün çekirdeği $N_0 \cap C(T_1)$'dir ve bu $q$'yu verir.

```go file=examples/A15/onan/type.go region=type
// Find returns the type of the primitive group g and the number k of simple
// factors of its socle (alg:onan-type). It does not test that g is primitive.
func Find(g *fitting.Group) (t Type, k int) {
    n := g.Socle()
    if n.In(g.Centralizer(n)) {
        return Affine, len(factors(n.Len()))
    }
    ts := g.Components() // the simple factors T_1, ..., T_k of the socle
    m := Fixer(g, n, 0)  // the stabilizer of a point in the socle
    // The elements of m with trivial first coordinate commute with T_1.
    kernel := fitting.Meet(m, g.Centralizer(ts[0]))
    switch image := m.Len() / kernel.Len(); {
    case len(ts) == 1:
        return AlmostSimple, 1
    case m.Len() == 1:
        return Twisted, len(ts)
    case image == ts[0].Len() && m.Len() == image:
        return Diagonal, len(ts)
    default:
        return Product, len(ts)
    }
}
```

$N$'nin basit çarpanları, Bölüm 7'deki anlamda $G$'nin bileşenleridir. Bunun nedeni $C_G(N) = 1$ olması, dolayısıyla $G$'nin $1$'den başka çözülebilir normal alt grubunun olmamasıdır. Testler programı @ex:onan-small içindeki bütün gruplar, @ex:onan-a5-sixty içindeki beş grup ve kaidesi $A_5 \times A_5$, derecesi 25 ve 36 olan gruplar üzerinde çalıştırır.

Büyük dereceler için kimse elemanları listelemez. İyi programlar önce, @thm:prim-minimal-block teoremindeki yöntemlerle ve rastgele elemanlarla, kaidenin üreteçlerini bulur. Tip sonra, yukarıdaki gibi, alt grupların mertebelerinden çıkar.

::: check chk:onan-uses
1. $n = 7$ ve $A = S_7$ için (a)'dan (f)'ye kadar olan grupların hangileri vardır? (f)'yi dışarıda bırakın.
2. 60 nokta üzerindeki $A_5 \times A_5$ grubunun tipi, sekiz ince tipten hangisidir?
3. $C = \langle (1\ 2) \rangle$ olsun. $S_5$, $C$'nin 60 yan kümesi üzerinde kuazi ilkel midir? İlkel midir?
:::
