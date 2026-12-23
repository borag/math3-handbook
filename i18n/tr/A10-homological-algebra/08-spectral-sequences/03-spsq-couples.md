---
title: "Tam çiftler"
source: content/A10-homological-algebra/08-spectral-sequences/03-spsq-couples.md
source_hash: "86d20a30"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Birçok dizi yerine tek bir üçgen

$C$, $p \in \mathbb{Z}$ için $F^pC \supseteq F^{p+1}C$ alt komplekslerinden bir zinciri olan bir modüller kompleksi olsun. Her $p$ için $0 \to F^{p+1}C \to F^pC \to F^pC/F^{p+1}C \to 0$'ın uzun tam dizisi vardır. Alt komplekslerin gruplarının her biri bu dizilerin ikisinde geçer. Şunu koyun:
$$ D^{p,q} = H^{p+q}(F^pC) , \qquad E^{p,q} = H^{p+q}(F^pC/F^{p+1}C) . $$ {#eq:spsq-filtered-couple}
O zaman bütün diziler, çift dereceli modüllerin tek bir üçgenine sığar.

::: definition def:spsq-exact-couple (Tam çift) {lean="none: Mathlib has no exact couples"}
Bir **tam çift** (exact couple), $D$ ve $E$ gibi iki modülden ve
$$ D \xrightarrow{\ i\ } D \xrightarrow{\ j\ } E \xrightarrow{\ k\ } D \xrightarrow{\ i\ } D $$ {#eq:spsq-couple}
biçiminde, $\operatorname{im} i = \ker j$, $\operatorname{im} j = \ker k$ ve $\operatorname{im} k = \ker i$ olan üç homomorfizmadan oluşur. *Diferansiyel*i $d = jk\colon E \to E$'dir.
:::

$kj = 0$ olduğundan $dd = j(kj)k = 0$'dır. @eq:spsq-filtered-couple için $i$'yi içermeler, $j$'yi izdüşümler indükler ve $k$ bağlantı morfizmasıdır. Bir homomorfizmanın *çift derece*si, $(p, q)$'yu ne kadar değiştirdiğini gösteren ikilidir. Burada bu, $i$ için $(-1, 1)$, $j$ için $(0, 0)$ ve $k$ için $(1, 0)$'dır. Demek ki $d$'nin çift derecesi, $d_1$'in olması gerektiği gibi, $(1, 0)$'dır.

::: theorem thm:spsq-derived-couple (Türetilmiş çift) {lean="none: the statement uses exact couples, which Mathlib does not have"}
$(D, E, i, j, k)$ bir tam çift olsun. $D' = iD$ koyun ve $E' = \ker d/\operatorname{im} d$ olsun. O zaman
$$ i'(y) = i(y), \qquad j'(ix) = [jx], \qquad k'[e] = ke $$ {#eq:spsq-derived}
iyi tanımlı homomorfizmalardır ve $(D', E', i', j', k')$ yine bir tam çifttir.
:::

::: proof
*$j'$ dönüşümü.* $d(jx) = jkjx = 0$ olduğundan $jx$ elemanının bir sınıfı vardır. $ix = ix'$ ise $x - x' \in \ker i = \operatorname{im} k$'dir. Demek ki $jx - jx' \in jkE = \operatorname{im} d$'dir ve sınıflar eşittir.

*$k'$ dönüşümü.* $de = 0$ ise $ke \in \ker j = iD = D'$'dür. $e = de'$ ise $ke = kjke' = 0$'dır.

*Birinci $D'$'de tamlık.* $\ker i'$'nün bir elemanı, $iD \cap \ker i = \ker j \cap \operatorname{im} k$'nin bir elemanıdır. Demek ki $jke = 0$ olan $ke$'dir ve bunlar $k'[e]$ elemanlarıdır.

*İkinci $D'$'de tamlık.* $j'(ix) = 0$ ancak ve ancak bir $e \in E$ için $jx = jke$ ise sağlanır. Bu, $x \in \operatorname{im} k + \ker j = \ker i + iD$ demektir. Bu da $ix \in i(iD) = i'D'$ ile aynı şeydir.

*$E'$'de tamlık.* $k'j'(ix) = kjx = 0$'dır. $k'[e] = ke = 0$ ise bir $x$ için $e = jx$'tir ve $[e] = j'(ix)$'tir.
:::

*Türetilmiş çift*in $E'$ üzerinde bir $d' = j'k'$ diferansiyeli vardır ve onu yeniden türetebiliriz. Demek ki bir $(D, E)$ tam çifti, $r \geq 1$ için, $D_1 = D$ ve $E_1 = E$ olan bir $(D_r, E_r)$ çiftler dizisi verir ve $(E_r, d_r)$'nin kohomolojisi $E_{r+1}$'dir. Bu, $a = 1$'de başlayan bir spektral dizidir. @fig:spsq-couple bu adımı gösterir.

::: figure fig:spsq-couple {fig=a10-spsq-couple width=0.95}
Bir tam çift ve onun türetilmiş çifti. Yeni $D$, $i$'nin görüntüsüdür ve yeni $E$, $d = jk$'nin kohomolojisidir. $j'$ dönüşümü önce $i$ boyunca geri gider, sonra $j$'yi izler.
:::

Çift derecelerle, $j'$, $ix$'in konumundan geriye $x$'in konumuna gider. Demek ki $j'$'nün çift derecesi, $j$'ninki artı $(1, -1)$'dir; $i'$ ve $k'$'nün çift dereceleri ise $i$ ve $k$'ninkilerdir. $r - 1$ adımdan sonra $j_r$'nin çift derecesi $(r - 1, 1 - r)$'dir ve $d_r = j_rk_r$'nin çift derecesi $(r, 1 - r)$'dir. Bu, @eq:spsq-bidegree kuralıdır. Bu kısımdaki her şey, elemanların yerine Bölüm 1'in örtüleri konarak, bir Abel kategorisinde geçerlidir.

## Sayfalar tek adımda

::: proposition prop:spsq-explicit (Açık sayfalar) {lean="none: the statement uses exact couples, which Mathlib does not have"}
$i^{r-1}$, $i$'nin $(r-1)$ katlı bileşkesi olsun. $r$. çift $D_r = i^{r-1}D$ ve
$$ E_r = k^{-1}(i^{r-1}D) \,/\, j(\ker i^{r-1}) . $$ {#eq:spsq-explicit}
$d_r[e]$ diferansiyeli şöyle bulunur: $ke = i^{r-1}x$ yazın ve $[jx]$'i alın.
:::

@exr:spsq-one-step ispatı ister. Kural, @eq:spsq-corrected içindeki düzeltmeyi açıklar. Filtrelenmiş bir kompleks için $e$, $dc \in F^{p+1}C$ olan bir $c \in F^pC$ elemanının sınıfı olsun. O zaman $ke$, $dc$'nin $H(F^{p+1}C)$'deki sınıfıdır. Bu, ancak ve ancak $d(c - b) \in F^{p+r}C$ olan bir $b \in F^{p+1}C$ varsa $i^{r-1}$'in görüntüsündedir. Bu durumda $d_r[e]$, $d(c - b)$'nin sınıfıdır. Demek ki sonraki katmanlardan bir düzeltme, bir elemanın diferansiyelini $r$ katman düşürdüğünde eleman $r$. sayfaya kadar yaşar.

::: example ex:spsq-bockstein (Mertebesi dört olan bir grubun Bockstein çifti)
$C$ burulmasız değişmeli gruplardan bir kompleks ve $\ell$ bir asal sayı olsun. $n = \ell$ için @eq:lexh-n dizisi, $D = \bigoplus_n H^n(C)$ ve $E = \bigoplus_n H^n(C/\ell C)$ olan bir tam çift verir. Burada $i$, $\ell$ ile çarpma, $j$ indirgeme ve $k$ bağlantı morfizmasıdır. Yalnızca bir derecelendirme vardır ve her $d_r$ onu $1$ artırır. $d_1$ diferansiyeli, @prop:lexh-bockstein içindeki Bockstein homomorfizmasıdır.

$\ell = 2$ alın ve $C$, @ex:lexh-four örneğindeki gibi, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{4} \mathbb{Z}$ olsun. O zaman $D$, $1$ derecesinde $\mathbb{Z}/4$'tür ve $E$'nin $0$ derecesinde bir $e$ üreteci ve $1$ derecesinde bir $f$ üreteci vardır. $j(1) = f$ ve $kf = 0$'dır. $4 = 2 \cdot 2$ olduğundan $ke = 2$'dir.

*1. sayfa.* $d_1e = j(2) = 2f = 0$'dır. Demek ki $E_2 = E$ ve $D_2 = 2D = \{0, 2\}$'dir.

*2. sayfa.* $ke = 2 = i(1)$'dir, dolayısıyla $d_2e = [j(1)] = f$'dir. $d_2$ diferansiyeli bir izomorfizmadır ve $E_3 = 0$'dır.

Demek ki Bockstein homomorfizması $\mathbb{Z}/4$ grubunu görmez, ama ikinci sayfa görür. Bütün $H^n(C)$'ler sonlu üretilmişse sayfalar, mertebesi $\ell$'nin bir kuvveti olan bütün burulmayı bulur (@exr:spsq-bockstein-torsion).
:::

## Bir cisim üzerindeki kompleksler

Bir cisim üzerinde daha fazlası söylenebilir. $C$, toplam boyutu sonlu olan ve $C = F^sC \supseteq F^{s+1}C \supseteq \cdots \supseteq F^tC = 0$ alt kompleksleri bulunan bir vektör uzayları kompleksi olsun. Bir $c \neq 0$ elemanının *katman*ı, $c \in F^pC$ olan en büyük $p$'dir. $C$'nin bir tabanında her $F^pC$'yi, tabanın onda bulunan elemanları geriyorsa ve tabanın her elemanı bir $C^n$'de ise taban *uyarlanmış*tır.

::: proposition prop:spsq-adapted (Bir cisim üzerinde filtrelenmiş bir kompleks) {lean="none: the statement uses the spectral sequence of a filtered complex in an abelian category, which Mathlib does not have"}
$C$ kompleksinin öyle bir uyarlanmış tabanı vardır ki $d$, onun her elemanını $0$'a ya da onun başka bir elemanına, $0$'a gitmeyen farklı elemanları da farklı elemanlara gönderir. $r \geq 1$ için $E_r^{p,q}$'nun boyutu, $p + q$ derecesinde $p$ katmanındaki taban elemanlarından, katmanları arasındaki fark $r$'den küçük olan bir $x \mapsto y$ çiftine ait olmayanların sayısıdır.
:::

::: proof
Katmanların artmadığı bir $v_1, \dots, v_m$ uyarlanmış tabanı seçin. Bir elemanın *son terim*i, onda geçen $v_t$'lerden $t$'si en büyük olanıdır. Tabanı bu sırayla dolaşın. $v_i$ için $x_i = v_i$ ile başlayın. $dx_i \neq 0$'ın son terimi, bir $h < i$ için $dx_h$'ninkiyle aynı olduğu sürece, $x_i$'den $x_h$'nin bu terimi götürecek bir katını çıkarın. $dx_i$'nin son terimi her seferinde daha küçük bir indise geçer, dolayısıyla bu sona erer. Şimdi $x_i$, $v_i$ artı önceki elemanların bir bileşimidir ve o elemanlar aynı katmanda ya da sonraki bir katmandadır. Demek ki $x_1, \dots, x_m$ uyarlanmıştır.

$S$, $dx_i \neq 0$ olan $i$'lerin kümesi olsun ve $v_{\lambda(i)}$, $dx_i$'nin son terimi olsun. $i \in S$ için $\lambda(i)$ sayıları birbirinden farklıdır. Demek ki her $i \in S$ için $x_{\lambda(i)}$'nin yerine $dx_i$ koyabiliriz ve taban uyarlanmış kalır. $i \in S$ olan bütün $dx_i$'ler $d$'nin görüntüsünün bir tabanıdır. Görüntüyü, yerine başka eleman konmamış olan $h \in S$'lerin $dx_h$'leri de gerer, çünkü $d(dx_i) = 0$'dır. Demek ki $S$'deki hiçbir elemanın yerine başkası konmamıştır ve yeni tabanın birinci özelliği vardır.

Buna göre $C$, bir ya da iki taban elemanı olan filtrelenmiş komplekslerin bir direkt toplamıdır; çiftler ve onların türetilmiş çiftleri de direkt toplamları korur. $dx = 0$ olan tek bir $x$ elemanı için $k = 0$'dır, dolayısıyla eleman bütün sayfalarda kalır. Katmanları $p$ ve $p + r$ olan bir $dx = y$ çifti için $H(F^sC)$ grubunu $p < s \leq p + r$ iken $y$'nin sınıfı gerer; öteki bütün $s$'ler için grup $0$'dır. $r = 0$ ise $E_1 = 0$'dır. $r \geq 1$ ise $k[x] = [y] = i^{r-1}[y]$'dir; burada son $[y]$, $H(F^{p+r}C)$'dedir. @prop:spsq-explicit gereğince $d_1, \dots, d_{r-1}$, $0$'dır ve $d_r$, $x$'in sınıfını $y$'nin sınıfına gönderir.
:::

::: algorithm alg:spsq-pages (Sonlu bir cisim üzerinde filtrelenmiş bir kompleksin sayfaları)
Girdi: katmanların artmadığı bir $v_1, \dots, v_m$ uyarlanmış tabanıyla $\mathbb{F}_\ell$ üzerinde bir kompleks ve her $dv_i$'nin katsayıları. Çıktı: ispattaki $(i, t)$ çiftleri, dolayısıyla bütün sayfaların boyutları.

1. $i = 1, \dots, m$ için $w = dv_i$ olsun.
2. $w \neq 0$ olduğu ve son terimi aynı olan saklanmış bir vektör bulunduğu sürece, $w$'dan onun bu terimi götürecek bir katını çıkarın.
3. $w \neq 0$ ise $w$'yu son teriminin $t$ indisi altında saklayın ve $(i, t)$ çiftini yazın. Çifti $d_r$ kaldırır; burada $r$, $v_t$'nin katmanı eksi $v_i$'nin katmanıdır.
:::

```go file=examples/A10/spsq/pages.go region=reduce
for i, w := range c.D {
    w = slices.Clone(w)
    t := last(w)
    for t >= 0 && stored[t] != nil {
        subtract(w, stored[t], w[t], c.P)
        t = last(w)
    }
    if t >= 0 {
        stored[t] = normalize(w, c.P)
        pairs = append(pairs, Pair{i, t})
    }
}
```

Eleme, satırların ve sütunların sırası sabitlenmiş, bilinen elemedir. Demek ki tek bir eleme bütün sayfaları içerir. Bu, cisimlere özgüdür. Sonlu değişmeli gruplar için `couple.go` dosyası bir tam çifti @thm:spsq-derived-couple teoremindeki gibi adım adım türetir. Testler iki programı da $500$ rastgele filtrelenmiş kompleks üzerinde çalıştırır ve bütün sayfaların bütün sütunlarının boyutları uyuşur.

::: check chk:spsq-couples
1. $E = 0$ olan bir çiftin türetilmiş çiftini bulun. Bu durumda $i$ nedir?
2. @ex:spsq-bockstein örneğinde $4$'ün yerine $8$ koyun. Hangi diferansiyel $0$ değildir?
3. @alg:spsq-pages algoritmasını @eq:spsq-opening kompleksi üzerinde elle çalıştırın. Tabanın hangi sırasını kullanırsınız ve hangi çiftleri bulursunuz?
:::
