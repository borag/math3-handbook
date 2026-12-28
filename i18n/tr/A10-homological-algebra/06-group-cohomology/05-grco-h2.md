---
title: "İkinci grup ve genişlemeler"
source: content/A10-homological-algebra/06-group-cohomology/05-grco-h2.md
source_hash: "24d69fef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Çarpan kümeleri

$A$ bir $G$-modülü olsun. Çekirdeği $A$ ve bölüm grubu $G$ olan bir **çekirdeği değişmeli olan genişleme** (extension with abelian kernel), bir
$$ 1 \to A \to E \xrightarrow{\ \pi\ } G \to 1 $$ {#eq:grco-extension}
tam dizisi olan ve bütün $x \in E$ ve $a \in A$ için $xax^{-1} = \pi(x)a$ olan bir $E$ grubudur. Demek ki $G$'nin $A$ üzerindeki etkisi verilmiştir ve $E$ onu indüklemelidir. @def:sdp-split tanımındaki gibi $E$'ye $A$'nın $G$ ile bir genişlemesi deriz. Bu, gruplar için sözcüklerin alışılmış sırasıdır. @sec:exto-extensions kısmında ve Bölüm 7'de sıra bunun tersidir: orada “ile” sözcüğünden önceki nesne çekirdektir. $E$ ve $E'$ gibi iki genişleme, $A$ üzerinde ve $G$ üzerinde birim olan bir $E \to E'$ izomorfizması olduğunda *denktir*.

Bir *kesit* seçin: her $g \in G$ için $\pi(u(g)) = g$ olan bir $u(g) \in E$ elemanı. O zaman $u(g)u(h)$ ve $u(gh)$'nin $G$'deki görüntüsü aynıdır. Demek ki
$$ u(g)u(h) = f(g, h) \, u(gh) $$ {#eq:grco-factor-set}
eşitliği $f(g, h) \in A$ ile doğrudur. $f\colon G \times G \to A$ fonksiyonu, kesitin **çarpan kümesi**dir (factor set). $u$'nun bir homomorfizmadan ne kadar uzak olduğunu ölçer.

::: theorem thm:grco-extensions (Genişlemeler ve ikinci kohomoloji grubu) {lean="none: Mathlib has the second cohomology group and group extensions separately, but not their bijection for a general module"}
$A$ bir $G$-modülü olsun. Her çarpan kümesi bir koçevrimdir ve $H^2(G, A)$'daki sınıfı yalnızca genişlemeye bağlıdır. Bu, $A$'nın $G$ ile, etkisi verilen etki olan genişlemelerinin denklik sınıflarından $H^2(G, A)$'ya birebir örten bir dönüşüm verir. Sınıf ancak ve ancak genişleme parçalanıyorsa $0$'dır.
:::

::: proof
*Bir çarpan kümesi bir koçevrimdir.* $u(g)u(h)u(k)$'yi iki yolla hesaplarız:
$$ (u(g)u(h))u(k) = f(g, h) \, f(gh, k) \, u(ghk) , \qquad u(g)(u(h)u(k)) = gf(h, k) \cdot f(g, hk) \, u(ghk) , $$
burada $u(g)f(h, k) = gf(h, k) \cdot u(g)$'dir. Demek ki $gf(h, k) - f(gh, k) + f(g, hk) - f(g, h) = 0$'dır; bu, @eq:grco-low içindeki $df = 0$'dır. İki yol, @fig:grco-cocycle içindeki resmin iki yanıdır.

*Başka bir kesit.* Bu, $b\colon G \to A$ ile $u'(g) = b(g)u(g)$ biçimindedir. O zaman $u'(g)u'(h) = b(g) \cdot gb(h) \cdot f(g, h) \, u(gh)$'dir. Demek ki çarpan kümesi şudur:
$$ f'(g, h) = f(g, h) + gb(h) - b(gh) + b(g) , $$
yani $f' = f + db$'dir. $b$ keyfî olduğundan, $E$'nin çarpan kümeleri $H^2(G, A)$'da tam bir sınıf oluşturur.

*Eşit sınıflar.* Bir $E \to E'$ denkliği bir kesiti, çarpan kümesi aynı olan bir kesite götürür. Tersine, $E$ ve $E'$'nin sınıfı aynı olsun. Bir önceki adım gereğince çarpan kümesi aynı $f$ olan $u$ ve $u'$ kesitlerini seçebiliriz. $E$'nin her elemanı bir tek $(a, g)$ çifti için $au(g)$'dir ve
$$ au(g) \cdot bu(h) = (a + gb + f(g, h)) \, u(gh) . $$ {#eq:grco-product}
Demek ki $au(g) \mapsto au'(g)$ bir denkliktir.

*Her sınıf ortaya çıkar.* $f$ bir koçevrim ve $c = f(1, 1)$ olsun. Sabit $b = -c$ kozinciri için $(db)(g, h) = -gc$'dir. Demek ki $f + db$'nin $(1, 1)$'deki değeri $0$'dır ve $f(1, 1) = 0$ olduğunu kabul edebiliriz. O zaman $df(1, 1, k) = 0$, $f(1, k) = f(1, 1) = 0$ verir ve $df(g, 1, 1) = 0$, $f(g, 1) = gf(1, 1) = 0$ verir. Demek ki $f$ normalleştirilmiştir. $E_f$, şu çarpımla $A \times G$ kümesi olsun:
$$ (a, g)(b, h) = (a + gb + f(g, h), \, gh) . $$
$((a, g)(b, h))(c, k)$'nin birinci koordinatı $a + gb + f(g, h) + ghc + f(gh, k)$'dir. Öteki sıra için bu, $a + gb + ghc + gf(h, k) + f(g, hk)$'dir. Bunlar eşittir, çünkü $df = 0$'dır. Birim eleman $(0, 1)$'dir, çünkü $f$ normalleştirilmiştir. $(-g^{-1}a - g^{-1}f(g, g^{-1}), \, g^{-1})$ elemanı $(a, g)$'nin bir sağ tersidir. Demek ki $E_f$ bir gruptur. $a \mapsto (a, 1)$ dönüşümü bir homomorfizmadır, çünkü $f(1, 1) = 0$'dır. $u(g) = (0, g)$ için $u(g)(a, 1) = (ga, g) = (ga, 1)u(g)$ ve $u(g)u(h) = (f(g, h), 1)u(gh)$'dir. Demek ki $E_f$, etkisi verilen etki ve çarpan kümesi $f$ olan bir genişlemedir.

*$0$ sınıfı.* Bu, bir kesitin çarpan kümesinin $0$ olduğu anlamına gelir. Bu kesit bir homomorfizmadır ve görüntüsü $A$'nın bir tümleyenidir. Tersine, bir tümleyen böyle bir kesit verir.
:::

::: figure fig:grco-cocycle {fig=a10-grco-cocycle width=0.95}
Kenarları $g$, $h$, $k$ olan bir dörtyüzlü üzerinde koçevrim koşulu. Her üçgen, $f$'nin, üçgenin iki kısa kenarını uzun kenarıyla karşılaştıran değerini taşır. Solda: önce $gh$, sonra $(gh)k$. Sağda: önce $hk$, sonra $g(hk)$. İki üçgen çiftinin sınırı aynıdır, dolayısıyla iki toplam eşittir.
:::

Bir sınıf, grupları değil, dönüşümleriyle birlikte genişlemeleri sayar. Aşikâr etkiyle $H^2(C_3, \mathbb{Z}/3) = \mathbb{Z}/3$'ün üç sınıfı $C_3 \times C_3$'e ve iki kez $C_9$'a aittir. İki $C_9$ genişlemesi, $\mathbb{Z}/3$'ün içermesinde, işaretle ayrılır.

## Devirli bölüm grupları

$G = C_n$ için, açılış kısmındaki gibi, $A$'nın tek bir elemanı yeter.

::: proposition prop:grco-cyclic-extensions (Bölüm grubu devirli olan genişlemeler) {lean="none: the proof is long and is left to a later pass"}
$G = C_n = \langle s \rangle$ ve $A$ bir $G$-modülü olsun. $a \in A^G$ için şöyle koyun:
$$ c_a(s^i, s^j) = \begin{cases} a & \text{eğer } i + j \geq n , \\ 0 & \text{eğer } i + j < n , \end{cases} \qquad 0 \leq i, j < n . $$ {#eq:grco-carry}
O zaman $c_a$ bir koçevrimdir ve $a \mapsto c_a$, bir $A^G/NA \cong H^2(G, A)$ izomorfizmasını indükler. $c_a$'nın genişlemesi, $s$'nin üzerindeki bir $u$ için $u^n = a$ olan genişlemedir.
:::

::: proof
Bir $i$ tam sayısı için $\bar\imath$, onun $n$ ile bölümünden kalanı olsun. O zaman $\mathbb{Z}$ aşikâr modülü için $nc_1(s^i, s^j) = \bar\imath + \bar\jmath - \overline{i+j}$'dir. $f = nc_1$ ile $df(s^i, s^j, s^k)$ için @eq:grco-low toplamında bu terimlerin her biri sadeleşir. Demek ki $dc_1 = 0$'dır. $s$, $a$'yı sabit bıraktığından $dc_a = 0$ da olur.

$E$, $s$'nin üzerinde seçilmiş bir $u$ ile bir genişleme olsun. O zaman $u^n \in A$'dır ve $u$ ile değişmelidir, dolayısıyla $u^n \in A^G$'dir. $0 \leq i < n$ için $u(s^i) = u^i$ kesitinin çarpan kümesi, $a = u^n$ ile $c_a$'dır. Başka bir seçim, $b \in A$ olmak üzere $bu$'dur ve $(bu)^n = b \cdot sb \cdots s^{n-1}b \cdot u^n = Nb + a$'dır. Demek ki $a$ ve $a'$, ancak ve ancak $a - a' \in NA$ ise denk genişlemeler verir. $H^2(G, A)$'daki her sınıf bir genişlemeden gelir, dolayısıyla bir $c_a$'nın sınıfıdır. Son olarak $c_{a + a'} = c_a + c_{a'}$'dır.
:::

$n = 10$ ve $A = \mathbb{Z}$ aşikâr modülü için $c_1$, iki rakamın toplamasındaki eldedir. Genişlemesi, kesiti rakamlar olan $0 \to \mathbb{Z} \xrightarrow{10} \mathbb{Z} \to \mathbb{Z}/10 \to 0$ dizisidir.

::: example ex:grco-s3 (Üçüncü dereceden simetrik grup)
$C_2$, $A = \mathbb{Z}/3$ üzerinde $-1$ ile etki etsin. O zaman $A^{C_2} = 0$'dır, dolayısıyla $H^2(C_2, A) = 0$'dır, ayrıca $H^1(C_2, A) = A/2A = 0$'dır. Demek ki denklik farkıyla bir tek genişleme vardır. Bu $S_3$'tür, parçalanır ve mertebesi $2$ olan üç alt grup eşleniktir.
:::

::: example ex:grco-q8 (Kuaterniyon grubu için bir çarpan kümesi)
$Q_8$'in merkezi $\{1, -1\}$'dir; onu $\mathbb{F}_2$ olarak yazarız; bölüm grubu ise $V = C_2 \times C_2$'dir. $x, y \in \{0, 1\}$ için $u(x, y) = i^xj^y$ kesiti şunu sağlar:
$$ i^xj^y \cdot i^{x'}j^{y'} = (-1)^{yx'} \, i^{x + x'} j^{y + y'} . $$
$x = x' = 1$ ise $i^{x + x'} = -1$'dir ve aynısı $j$ için de geçerlidir. Demek ki çarpan kümesi şudur:
$$ f\big((x, y), (x', y')\big) = xx' + yy' + yx' \pmod 2 . $$ {#eq:grco-q8}
$v = (x, y)$'nin bir kaldırmasının karesi $f(v, v) = x^2 + xy + y^2$'dir. Her $v \neq 0$ için bu $1$'dir. Demek ki merkezin dışındaki altı elemanın hepsinin mertebesi $4$'tür.
:::

::: algorithm alg:grco-extension (Bir çarpan kümesinin grubu)
Girdi: sonlu bir $G$ grubu üzerinde, değerleri sonlu bir $A$ $G$-modülünde olan normalleştirilmiş bir $f$ koçevrimi. Çıktı: $E_f$'nin çarpım tablosu ve mertebe profili.

1. $(a, g)$ çiftlerini, ilki $(0, 1)$ olmak üzere numaralandırın.
2. Tabloyu $(a, g)(b, h) = (a + gb + f(g, h), gh)$ ile doldurun.
3. Her mertebeden elemanları sayın.
:::

Tablo birkaç satır tutar. $(a, g)$ çiftinin numarası $a + \lvert A \rvert g$'dir; `k`, $A$'nın toplamasını ve etkiyi tutar.

```go file=examples/A10/grco/grco.go region=product
for x := range e {
    for y := range e {
        a, s, b, t := x%n, x/n, y%n, y/n
        c := k.Add[k.Add[a][k.Act[s][b]]][f(s, t)]
        e[x][y] = c + n*g[s][t]
    }
}
```

Mertebe profili, mertebesi en çok $15$ olan bir grubun izomorfizma sınıfını belirler (@prop:cls-profiles-differ). Demek ki bu mertebeler için algoritma grubun adını verir. Mertebe $16$ için, merkezin büyüklüğüyle birlikte bile bunu yapmaz: $C_4 \rtimes C_4$ ve $Q_8 \times C_2$ ikisinde de uyuşur.

## Bütün genişlemeler parçalandığında

::: lemma lem:grco-average (Grup üzerinden ortalama değer) {lean="none: the proof is long and is left to a later pass"}
$G$ sonlu, $n \geq 1$ ve $f$, $n$ dereceli bir koçevrim olsun. $b(g_1, \dots, g_{n-1}) = \sum_{k \in G} f(g_1, \dots, g_{n-1}, k)$ koyun. O zaman $db = (-1)^n \lvert G \rvert f$'dir.
:::

::: proof
$(df)(g_1, \dots, g_n, k) = 0$'ın $k \in G$ üzerinden toplamını alın. @eq:grco-cochain içindeki ilk $n$ terim, $(db)(g_1, \dots, g_n)$'nin ilk $n$ terimini verir. Sıradaki terim $(-1)^n \sum_k f(g_1, \dots, g_{n-1}, g_nk) = (-1)^n b(g_1, \dots, g_{n-1})$'dir ve bu, $db$'nin son terimidir. En sondaki terim $(-1)^{n+1} \lvert G \rvert f(g_1, \dots, g_n)$ verir. Demek ki $db + (-1)^{n+1} \lvert G \rvert f = 0$'dır.
:::

::: corollary cor:grco-annihilate (Mertebe sıfırlar) {lean="none: the proof needs the restriction and corestriction maps in all degrees, which Mathlib does not have"}
$G$ sonlu ve $n \geq 1$ olsun. O zaman $\lvert G \rvert \cdot H^n(G, A) = 0$'dır. $\lvert G \rvert$ ile çarpma $A$ üzerinde birebir örtense $H^n(G, A) = 0$'dır.
:::

::: proof
Birinci iddia lemmadır. İkinci varsayım altında $\lvert G \rvert$ ile çarpma, $A$ modülünün bir izomorfizmasıdır. Demek ki $H^n(G, A)$ üzerinde bir izomorfizmadır ve orada $0$'dır.
:::

::: theorem thm:grco-schur-zassenhaus (Çekirdeği değişmeli olan Schur-Zassenhaus teoremi)
$E$, mertebesi ve indeksi aralarında asal olan değişmeli bir $A$ normal alt grubu bulunan sonlu bir grup olsun. O zaman $A$'nın $E$'de bir tümleyeni vardır ve $A$'nın bütün tümleyenleri eşleniktir.
:::

::: proof
$G = E/A$ olsun. $G$, $A$ üzerinde eşlemeyle etki eder ve $\lvert G \rvert$ ile $\lvert A \rvert$ aralarında asaldır. Demek ki $\lvert G \rvert$ ile çarpma $A$ üzerinde birebir örtendir ve $H^2(G, A) = 0$ ve $H^1(G, A) = 0$'dır. @thm:grco-extensions gereğince genişleme parçalanır, dolayısıyla $E \cong A \rtimes G$'dir. @thm:grco-complements gereğince bütün tümleyenler eşleniktir.
:::

::: lean thm:grco-schur-zassenhaus
:::

A3, değişmeli olsun olmasın her çekirdek için bir tümleyen olduğunu ispatsız ifade eder (@thm:sdp-schur-zassenhaus). Değişmeli bir çekirdek için artık bir ispatımız var; ayrıca tümleyenlerin eşlenik olduğunu da biliyoruz. İki parça da bir tek ortalama değerden gelir. @exr:grco-coprime alıştırması, tümleyen için değişmeli durumdan bütün çekirdeklere, eşleniklik için ise çözülebilir çekirdeklere geçer.

::: check chk:grco-h2
1. $H^2(C_2, \mathbb{Z}/2)$'yi ve genişlemelerini bulun.
2. $H^2(C_n, \mathbb{Z})$'deki hangi sınıfın genişlemesi sonsuz devirli gruptur?
3. $A = \mathbb{Z}/2$ ve $G = C_3$ olsun. Neden yalnız bir $E$ grubu vardır?
:::
