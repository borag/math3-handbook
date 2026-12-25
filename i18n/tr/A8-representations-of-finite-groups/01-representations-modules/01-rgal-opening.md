---
title: "Üçgen"
source: content/A8-representations-of-finite-groups/01-representations-modules/01-rgal-opening.md
source_hash: "2d6b1a11"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eşkenar bir üçgeni düzleme, merkezi orijinde, $1$ köşesi $(0, 1)$'de, $2$ ve $3$ köşeleri de $210^\circ$ ve $330^\circ$ açılarında olacak biçimde yerleştirin. $r$, $1$ köşesini $2$'ye, $2$'yi $3$'e ve $3$'ü $1$'e gönderen $120^\circ$'lik dönme olsun. $s_1$, $1$ köşesini sabit bırakan ve $2$ ile $3$'ün yerlerini değiştiren, düşey eksene göre yansıma olsun. Bunların standart tabandaki matrisleri şunlardır:
$$ r = \begin{pmatrix} -\tfrac{1}{2} & -\tfrac{\sqrt{3}}{2} \\ \tfrac{\sqrt{3}}{2} & -\tfrac{1}{2} \end{pmatrix}, \qquad s_1 = \begin{pmatrix} -1 & 0 \\ 0 & 1 \end{pmatrix}. $$
Öteki simetriler bu ikisinin çarpımlarıdır: $r^2$, $s_2 = s_1 r$ ve $s_3 = r s_1$; burada $s_i$, $i$ köşesini sabit bırakır. Bu altı simetri $S_3$ grubunu oluşturur ve @fig:rgal-opening altı matrisin hepsini gösterir.

Önemli olan, simetrilerin çarpımının matrislerin çarpımıyla uyuşmasıdır. $gh$'yi uygulamak için önce $h$'yi, sonra $g$'yi uygularız ve doğrusal dönüşümlerin bileşkesinin matrisi, matrislerinin çarpımıdır. Demek ki $g \mapsto$ ($g$'nin matrisi), $S_3$'ten $\mathrm{GL}_2(\mathbb{R})$'ye bir homomorfizmadır.

Aynı grup üç köşeyi permüte eder. $P(g)$, $P(g)e_i = e_{g(i)}$ olan $3 \times 3$ matris olsun. O zaman $P(gh)e_i = e_{g(h(i))} = P(g)P(h)e_i$ olur; dolayısıyla $g \mapsto P(g)$, $S_3$'ten $\mathrm{GL}_3(\mathbb{R})$'ye ikinci bir homomorfizmadır. Bunlar, aynı grubun matrislerle etki etmesinin iki yoludur. Bu kitabın açılış sorusu, böyle kaç yol olduğudur.

## Temsiller

::: definition def:rgal-representation (Temsil)
$G$ bir grup, $k$ bir cisim olsun. $k$ üzerinde bir $V$ vektör uzayı ile $V$'nin tersinir doğrusal dönüşümlerinin grubuna giden bir $\rho: G \to \mathrm{GL}(V)$ homomorfizmasına $G$'nin $k$ üzerinde bir **temsil**i (representation) denir. $\dim V$ sayısına **temsilin derecesi** (degree of the representation) denir.
:::

::: lean def:rgal-representation
:::

$\rho$ belli olduğunda $V$ bir temsildir deriz ve $\rho(g)v$ yerine $gv$ yazarız. Bir homomorfizma $\rho(1) = I$ ve $\rho(g^{-1}) = \rho(g)^{-1}$ verir (@exr:rgal-lean-inverse). Başka türlü söylemedikçe bu kitapta $G$ sonlu, $V$ de sonlu boyutludur. $V$'nin bir $e_1, \dots, e_n$ tabanı her $\rho(g)$'yi bir matrise çevirir ve böylece bir $G \to \mathrm{GL}_n(k)$ homomorfizması, yani derecesi $n$ olan bir matris temsili verir. Üçgen, $S_3$'ün derecesi $2$ olan bir temsilini, köşeler ise derecesi $3$ olan bir temsilini verir.

## Taban değişikliği

Başka bir taban, aynı doğrusal dönüşümler için başka matrisler verir. $P$ koordinatları değiştiren matris ise yeni matrisler $P\rho(g)P^{-1}$'dir. Üçgen için düzlemin $v_1, v_2$ tabanını alın; burada $v_i$, merkezden $i$ köşesine giden vektördür. O zaman $v_3 = -v_1 - v_2$ olur ve her simetri $v_1, v_2, v_3$'ü permüte eder. Dolayısıyla matrisler şunlardır:
$$ r = \begin{pmatrix} 0 & -1 \\ 1 & -1 \end{pmatrix}, \quad r^2 = \begin{pmatrix} -1 & 1 \\ -1 & 0 \end{pmatrix}, \quad s_1 = \begin{pmatrix} 1 & -1 \\ 0 & -1 \end{pmatrix}, \quad s_2 = \begin{pmatrix} -1 & 0 \\ -1 & 1 \end{pmatrix}, \quad s_3 = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}. $$
Örneğin $r v_1 = v_2$ ve $r v_2 = v_3 = -v_1 - v_2$ olur; bunlar $r$'nin iki sütunudur. Bu matrislerin elemanları tam sayıdır, bu yüzden bunlar $S_3$'ün $\mathbb{Q}$ üzerinde ve her cisim üzerinde de bir temsilini tanımlar. @fig:rgal-matrices bunları $P(g)$ permütasyon matrislerinin yanında gösterir.

::: figure fig:rgal-matrices {fig=a8-rgal-matrices width=0.95}
$S_3$'ün altı elemanı, iki kez. Üst satır köşelerin $3 \times 3$ permütasyon matrislerini gösterir; her $1$ elemanı için dolu bir kare vardır. Alt satır $v_1, v_2$ tabanındaki $2 \times 2$ matrisleri gösterir. Her matrisin altında izi yazar: üstte $3, 0, 0, 1, 1, 1$, altta $2, -1, -1, 0, 0, 0$.
:::

İz tabanla değişmez, çünkü $\operatorname{tr}(PAP^{-1}) = \operatorname{tr}(A)$. Resim iki temsilin izlerini de verir ve bunlar her elemanda $1$ farklıdır. Bunu @prop:rgal-sign-standard açıklar: derecesi $3$ olan temsil, düzlem ile $S_3$'ün üzerinde hiçbir şey yapmadığı bir doğrunun toplamıdır. Bölüm 3'te $g \mapsto \operatorname{tr}\rho(g)$ fonksiyonu $\rho$'nun karakteri, yani kitabın ana aracı olur.

## Kitabın sorusu

Bir taban değişikliğiyle birbirinden ayrılan iki matris temsili aynı etkiyi betimler; @sec:rgal-intertwiners bunlara denk der. Bu kitabın sorusu, sonlu bir grubun bütün temsillerini denklik farkıyla bulmak ve onlardan grup hakkında bilgi edinmektir. Bölüm 2 soruyu indirgenemez temsillere indirger, Bölüm 3 ise $\mathbb{C}$ üzerinde her şeyi izlerin belirlediğini gösterir.

## Bilgisayarla gruplar ve temsiller

Sonlu bir permütasyon grubu birkaç üreteçle verilir. Bir temsili bilgisayarla test etmek için grubu çarpım tablosuyla birlikte listeleriz.

::: algorithm alg:rgal-perm-group (Üreteçlerin kapanışı)
Girdi: $\{0, \dots, n - 1\}$ kümesinin $g_1, \dots, g_s$ permütasyonları. Çıktı: bunların ürettiği $G$ grubunun elemanlarının listesi ve çarpım tablosu.

1. Listeye birim elemanla başlayın.
2. Listedeki her $x$ elemanı için, sırayla, ve her $g_k$ üreteci için $g_k x$'i hesaplayın. Yeniyse listenin sonuna ekleyin; ebeveyni olarak $x$'i, adımı olarak $k$'yi kaydedin.
3. Listenin sonuna gelindiğinde her $x, y$ ikilisi için $xy$'nin indisini hesaplayın.
:::

Liste $1$'i içerir ve $x \mapsto g_k x$ altında kapalıdır, bu yüzden üreteçlerin her çarpımını içerir. Her $g_k^{-1}$, $g_k$'nin bir kuvvetidir; dolayısıyla bu çarpımlar $G$ grubunun tamamını oluşturur. `Closure` fonksiyonu, her permütasyondan konumuna giden bir `index` eşlemesi tutar:

```go file=examples/A8/fingroup/fingroup.go region=perm-group
e := groups.Identity(len(gens[0]))
G.Elems, G.Parent, G.Via = []groups.Perm{e}, []int{-1}, []int{-1}
index[key(e)] = 0
for i := 0; i < len(G.Elems); i++ {
    for k, g := range gens {
        y := groups.Mul(g, G.Elems[i])
        if _, ok := index[key(y)]; !ok {
            index[key(y)] = len(G.Elems)
            G.Elems = append(G.Elems, y)
            G.Parent, G.Via = append(G.Parent, i), append(G.Via, k)
        }
    }
}
G.Table = make([][]int, len(G.Elems))
for i, x := range G.Elems {
    G.Table[i] = make([]int, len(G.Elems))
    for j, y := range G.Elems {
        G.Table[i][j] = index[key(groups.Mul(x, y))]
    }
}
```

::: algorithm alg:rgal-check-rep (Bir temsili kontrol etme)
Girdi: $G$'nin $g_1, \dots, g_s$ üreteçleri, $\mathbb{F}_p$ üzerinde ya da $p = 0$ ile $\mathbb{Z}$ üzerinde $A_1, \dots, A_s$ matrisleri. Çıktı: bütün $k$ için $\rho(g_k) = A_k$ olan bir $\rho$ temsilinin var olup olmadığı.

1. $G$'yi @alg:rgal-perm-group ile kurun. $M(1) = I$ alın; $x$'in ebeveyni $y$, adımı $k$ ise $M(x) = A_k M(y)$ alın.
2. Her $k$ için $M(g_k) = A_k$ olduğunu kontrol edin.
3. Bütün $x, y$ için $M(xy) = M(x)M(y)$ olduğunu tabloyla kontrol edin.
:::

$\rho(g_k) = A_k$ olan bir $\rho$ temsili varsa $\rho(x) = A_k\rho(y)$ olur, dolayısıyla $\rho = M$ olur ve iki kontrol de geçer. Tersine, iki kontrol de geçerse $M$ bir homomorfizmadır ve $M(x)M(x^{-1}) = M(1) = I$, her $M(x)$'in tersinir olduğunu gösterir. 2. adım önemlidir, çünkü bir üretece başka bir kelimeyle de ulaşılabilir. `CheckRep` fonksiyonu yanıtla birlikte $M(x)$ matrislerini döndürür:

```go file=examples/A8/fingroup/fingroup.go region=check-rep
M := make([]Mat, len(G.Elems))
M[0] = Identity(n)
for i := 1; i < len(G.Elems); i++ {
    M[i] = MulMod(mats[G.Via[i]], M[G.Parent[i]], p)
}
for k, g := range G.Gens {
    if !Equal(M[G.Index(g)], mats[k], p) {
        return M, false
    }
}
for i := range G.Elems {
    for j := range G.Elems {
        if !Equal(M[G.Table[i][j]], MulMod(M[i], M[j], p), p) {
            return M, false
        }
    }
}
```

Paketin testleri $S_4$'ü $(0\ 1)$ ve $(0\ 1\ 2\ 3)$'ten kurup $24$ eleman bulur; $\mathrm{GL}_2(\mathbb{F}_3)$'ü ise üç matristen kurup $48$ eleman bulur.

::: check chk:rgal-opening
1. $s_1 r$'yi standart tabandaki matrislerle hesaplayın ve $2$ köşesini sabit bıraktığını kontrol edin.
2. Her $3 \times 3$ $P(g)$ matrisinin izini bulun ve izin neyi saydığını söyleyin.
3. $g \mapsto \det P(g)$ bir $S_3 \to \mathbb{R}^{\times}$ homomorfizması mıdır? Hangi değerleri alır?
:::
