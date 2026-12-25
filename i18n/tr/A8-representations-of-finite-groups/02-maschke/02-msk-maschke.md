---
title: "Maschke teoremi"
source: content/A8-representations-of-finite-groups/02-maschke/02-msk-maschke.md
source_hash: "f58fa3ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:msk-opening kısmındaki yer değiştirme, $|C_2| = 2$'ye bölebildiğimiz için ayrıldı. Aynı bölme, mertebesi $k$'de tersinir olan her sonlu grup için işler. Bu, kitabın ilk dönüm noktası olan **Maschke teoremi**dir (Maschke's theorem).

::: theorem thm:msk-maschke (Maschke teoremi)
$G$ sonlu bir grup, $k$ da karakteristiği $|G|$'yi bölmeyen bir cisim olsun. $V$, $G$'nin $k$ üzerinde bir temsili, $W$ da $V$'nin bir alt temsili olsun. O zaman $W$'nin değişmez bir tümleyeni vardır. Dolayısıyla $G$'nin $k$ üzerindeki her temsili tam indirgenebilirdir.
:::

::: proof
$\operatorname{char} k$, $|G|$'yi bölmediğinden $k$'nin $|G| = 1 + \dots + 1$ elemanı $0$ değildir ve $k$'de $1/|G|$ vardır. $W$'nin vektör uzayı olarak herhangi bir $U_0$ tümleyenini seçin ve $\pi$, $U_0$ boyunca $W$ üzerine izdüşüm olsun. Şunu alın:
$$ \bar{\pi} = \frac{1}{|G|} \sum_{g \in G} \rho(g)\,\pi\,\rho(g)^{-1} . $$ {#eq:msk-average-projection}
Birincisi, $\bar{\pi}$'nin görüntüsü $W$'nin içindedir, çünkü $\pi$, $W$'nin içine götürür ve her $\rho(g)$, $W$'yi $W$'nin içine götürür. İkincisi, $w \in W$ olsun. O zaman $\rho(g)^{-1}w \in W$, dolayısıyla $\pi\rho(g)^{-1}w = \rho(g)^{-1}w$ olur ve toplamın her terimi $w$'yi $w$'ye gönderir. Demek ki $\bar{\pi}w = \frac{1}{|G|} \cdot |G|w = w$ olur. Böylece $\bar{\pi}$, $W$ üzerine bir izdüşümdür. Üçüncüsü, $h \in G$ için
$$ \rho(h)\,\bar{\pi}\,\rho(h)^{-1} = \frac{1}{|G|} \sum_{g \in G} \rho(hg)\,\pi\,\rho(hg)^{-1} = \bar{\pi} , $$
olur, çünkü $g$, $G$'yi tararken $hg$ de tarar. Demek ki $\bar{\pi}$ bir örgüleyen dönüşümdür ve $U = \ker\bar{\pi}$, @prop:rgal-kernel-image gereğince bir alt temsildir. Her $v \in V$, $\bar{\pi}v + (v - \bar{\pi}v)$'dir; birinci parça $W$'de, ikinci parça $U$'dadır ve $\bar{\pi}$, $W$ üzerinde birim dönüşüm olduğundan $W \cap U = 0$ olur. Demek ki $V = W \oplus U$ olur.

Son iddia için $\dim V$ üzerinde tümevarım kullanın. $V = 0$ ise $V$ boş toplamdır. Değilse $W$, sıfırdan farklı alt temsiller arasında boyutu en küçük olan bir alt temsil olsun; bu alt temsil indirgenemezdir. O zaman $\dim U < \dim V$ olmak üzere $V = W \oplus U$ olur ve tümevarımla $U$, indirgenemez alt temsillerin direkt toplamıdır.
:::

::: lean thm:msk-maschke
:::

Modüller dilinde bu, A6, @exr:ssm-maschke1899 alıştırmasının verdiği adımdır: bir izdüşümün ortalamasını almak onu $k[G]$-doğrusal yapar. Teorem, A6'nın, bu kitabın Maschke teoremini ispatlayacağı sözünü tutar.

::: example ex:msk-s3-line ($k^3$ içinde bir tümleyen)
$\operatorname{char} k \ne 2, 3$ olmak üzere $S_3$, $k^3$'ün koordinatlarını permüte etsin ve $W$, $(1, 1, 1)$'in gerdiği doğru olsun. $e_2$ ile $e_3$'ün gerdiği uzay boyunca $W$ üzerine izdüşüm olan $\pi(x) = x_1(1, 1, 1)$'i alın. $\rho(g)^{-1}x$'in birinci koordinatı $x_{g(1)}$ olduğundan ve $\rho(g)$, $(1, 1, 1)$'i sabit bıraktığından $\rho(g)\pi\rho(g)^{-1}$ eşleniği $x$'i $x_{g(1)}(1, 1, 1)$'e gönderir. $g$, $S_3$'ü tararken $g(1)$ sayısı $1, 2, 3$ değerlerinin her birini iki kez alır. Demek ki
$$ \bar{\pi}(x) = \frac{x_1 + x_2 + x_3}{3}\,(1, 1, 1), $$
olur ve $\ker\bar{\pi}$ tümleyeni $x_1 + x_2 + x_3 = 0$ düzlemi, yani $V_0$ standart temsilidir. $S_n$ için aynı hesap, $\operatorname{char} k$, $n$'yi bölmediği sürece $(1, \dots, 1)$'in gerdiği doğrunun $V_0$ tümleyenini verir.
:::

$W$ alt uzayı değişmez olmalıdır. Değişmez değilse $W$ üzerine bir izdüşümün ortalaması yine bir örgüleyen dönüşümdür, ama bir izdüşüm olmak zorunda değildir.

::: pitfall
$C_4 = \langle R \rangle$, $\mathbb{R}^2$ üzerinde $90^\circ$'lik $R$ dönmesiyle etki etsin ve $\pi = \begin{pmatrix} 1 & -1 \\ 0 & 0 \end{pmatrix}$, $(1, 1)$'in gerdiği doğru boyunca $x$ ekseni üzerine izdüşüm olsun. $x$ ekseni değişmez değildir. Dört $R^j\pi R^{-j}$ eşleniği sırayla $x$ ekseni ve $y$ ekseni üzerine izdüşümlerdir (@fig:msk-average) ve ortalamaları $\tfrac{1}{2}(I + R)$'dir. Bu ortalama $R$ ile değişmelidir, ama düzlemi $45^\circ$ döndürür ve $1/\sqrt{2}$ çarpanıyla küçültür, dolayısıyla bir izdüşüm değildir. Gerçekten, bu düzlemin $\mathbb{R}$ üzerinde hiçbir değişmez doğrusu yoktur.
:::

::: figure fig:msk-average {fig=a8-msk-average width=0.95}
$(1, 1)$'in gerdiği doğru boyunca $x$ ekseni üzerine $\pi$ izdüşümü ve $C_4$'ün $R$, $R^2$, $R^3$ dönmeleriyle elde edilen eşlenikleri. Her panel görüntü doğrusunu, çekirdek doğrusunu (kesikli) ve bir $v$ vektörünü görüntüsüyle birlikte gösterir. Son panel, $v$'yi $45^\circ$ döndüren ve bir izdüşüm olmayan $\bar{\pi} = \tfrac{1}{2}(I + R)$ ortalamasını gösterir.
:::

## Bir tümleyeni hesaplama

::: algorithm alg:msk-complement (Ortalama alarak değişmez tümleyen)
Girdi: $k = \mathbb{Q}$ ya da $p \nmid |G|$ olan $k = \mathbb{F}_p$ olmak üzere, $G$'nin $k^n$ üzerindeki bir temsilinin bütün $g \in G$ için $\rho(g)$ matrisleri ve bir $W$ alt temsilinin $w_1, \dots, w_m$ tabanı. Çıktı: $W$'nin değişmez bir tümleyeninin bir tabanı.

1. $w_1, \dots, w_m$'yi standart taban vektörleriyle $k^n$'nin bir tabanına genişletin ve $B$, sütunları bunlar olan matris olsun.
2. $\pi = B D B^{-1}$ alın; burada $D$, köşegeninde önce $m$ tane bir, sonra sıfırlar olan köşegen matristir.
3. $\bar{\pi} = \frac{1}{|G|}\sum_g \rho(g)\pi\rho(g^{-1})$ alın.
4. $\bar{\pi}$'nin sıfır uzayının, satır indirgemeyle bulunan bir tabanını döndürün.
:::

$\pi$ matrisi, eklenen standart vektörler boyunca $W$ üzerine izdüşümdür; dolayısıyla @thm:msk-maschke teoreminin ispatı, çıktının değişmez bir tümleyeni gerdiğini gösterir. Maliyet, $n \times n$ matrislerin $2|G|$ çarpımıdır. Program kesin kesirlerle çalışır ve $p > 0$ iken her elemanı $p$ modülünde indirger.

```go file=examples/A8/maschke/maschke.go region=complement
cols := [][]int{}
cols = append(cols, W...)
for j := 0; j < n && len(cols) < n; j++ {
    e := make([]int, n)
    e[j] = 1
    try := append(append([][]int{}, cols...), e)
    if Rank(FromInt(fingroup.Mat(try), p), p) == len(try) {
        cols = try
    }
}
B := zeros(n, n) // the columns of B are the new basis
for j, v := range cols {
    for i := range v {
        B[i][j] = norm(big.NewRat(int64(v[i]), 1), p)
    }
}
Binv := inverse(B, p)
D := zeros(n, n) // the projection onto W in the new basis
for i := range W {
    D[i][i].SetInt64(1)
}
pi := Mul(Mul(B, D, p), Binv, p)
bar, err := Conjugate(G, mats, pi, p)
if err != nil {
    return nil, err
}
```

Testler onu üç durumda çalıştırır. $\mathbb{Q}^4$ üzerinde $S_4$ ve $(1, 1, 1, 1)$'in gerdiği $W$ doğrusu için çıktı, koordinatlarının toplamı $0$ olan üç bağımsız vektördür, yani $V_0$'ın bir tabanıdır. Yer değiştirme için çıktı, $(1, -1)$'in gerdiği doğrudur. $\mathbb{F}_2$ üzerindeki kayma için “the characteristic divides $|G|$” (karakteristik $|G|$'yi böler) hatasını döndürür.

## Yarı basit grup cebiri

::: corollary cor:msk-semisimple (Grup cebiri yarı basittir)
$\operatorname{char} k$, $|G|$'yi bölmüyorsa $k[G]$ yarı basit bir halkadır. Dolayısıyla her $k[G]$-modülü yarı basit ve projektiftir.
:::

::: proof
Düzenli temsil, kendi üzerinde bir modül olarak $k[G]$'dir ve boyutu sonludur, $|G|$'dir. @thm:msk-maschke gereğince basit alt modüllerin direkt toplamıdır, dolayısıyla $k[G]$ yarı basit bir halkadır (A6, @def:ssm-semisimple-ring). Gerisi A6, @thm:ssm-ring-modules teoremidir.
:::

::: lean cor:msk-semisimple
:::

Karakteristik üzerindeki koşul hiçbir grup için kaldırılamaz.

::: proposition prop:msk-converse (Maschke teoreminin karşıtı) {lean="none: the proof needs a submodule of the regular module with no complement in characteristic p, which is long and left to a later pass"}
$\operatorname{char} k$, $|G|$'yi bölüyorsa $k[G]$ yarı basit değildir. $N = \sum_{g \in G} g$ elemanı, düzenli temsilin, değişmez tümleyeni olmayan bir $kN$ alt temsilini gerer ve $N^2 = 0$ olur.
:::

::: proof
$h \in G$ için $hN = \sum_g hg = N$ olur; dolayısıyla $kN$ bir sol idealdir ve her $g \in G$ onun üzerinde birim dönüşüm olarak etki eder. Ayrıca $k$'de $|G| = 0$ olduğundan $N^2 = \sum_h hN = |G|N = 0$ olur. Bir $L$ sol ideali için $k[G] = kN \oplus L$ olduğunu varsayın. $c \in k$ ve $l \in L$ olmak üzere $1 = cN + l$ yazın. Soldan $N$ ile çarpın: $N = cN^2 + Nl = Nl$. $L$ bir sol ideal olduğundan $Nl \in L$, dolayısıyla $N \in kN \cap L = 0$ olur. Ama $N \neq 0$'dır, çünkü katsayılarının hepsi $1$'dir. Demek ki $kN$'nin tümleyeni yoktur ve A6, @thm:ssm-equivalent gereğince $k[G]$ yarı basit değildir.
:::

$\mathbb{F}_2$ üzerinde $C_2$ için düzenli temsilin $1 + g, 1$ tabanındaki matrisi kaymanın $A$ matrisidir ve $N = 1 + g$, kaymanın değişmez doğrusunu geren $e_1$ vektörüdür (@fig:msk-converse). Bu, A6, @prop:ssm-f2-c2 önermesidir.

::: figure fig:msk-converse {fig=a8-msk-converse width=0.85}
$\mathbb{F}_2[C_2]$'nin $N = 1 + g$ elemanının $0, 1, g, 1 + g$ dört elemanı üzerinde soldan çarpma ile etkisi. $1$ ve $g$'yi $1 + g$'ye, $1 + g$'yi $0$'a gönderir. Görüntüsü ve çekirdeği aynı doğrudur, dolayısıyla $N^2 = 0$ olur.
:::

::: check chk:msk-maschke
1. @thm:msk-maschke teoreminin ispatı $W$'nin değişmez olduğunu nerede kullanır?
2. $G = C_3$, $\mathbb{F}_2^3$ üzerinde devirli kaydırmayla etki etsin. $(1, 1, 1)$'in gerdiği doğrunun değişmez bir tümleyeni var mıdır?
3. $\mathbb{F}_3[S_3]$'te $N^2$ nedir ve $S_3$'ün $kN$ üzerindeki temsili hangisidir?
:::
