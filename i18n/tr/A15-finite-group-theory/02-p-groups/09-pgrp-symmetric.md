---
title: Simetrik grubun Sylow alt grupları
source: content/A15-finite-group-theory/02-p-groups/09-pgrp-symmetric.md
source_hash: "1a4c00ed"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Cayley teoremi gereğince mertebesi $p^k$ olan her $p$-grubu $S_{p^k}$'nin bir alt grubudur. Demek ki $S_{p^k}$'nin bir Sylow $p$-alt grubunun içindedir. Bu büyük $p$-grupları neye benzer? Bunlar ağaçların simetri gruplarıdır. $p = 2$ için ikili bir ağacın bütün simetrilerinden oluşurlar. Tek sayı olan $p$ için bir düğümdeki $p$ dal yalnızca bir devir içinde döndürülebilir.

## Mertebe

$\nu_p(m)$, $p$'nin $m$ içindeki üssü olsun. $1, \dots, n$ sayıları arasında $p^j$'nin $\lfloor n/p^j \rfloor$ katı vardır. $p$'nin tam olarak $a$ kez böldüğü bir sayı $j = 1, \dots, a$ için sayılır. Demek ki Legendre formülü [@legendre1808] geçerlidir:
$$
\nu_p(n!) = \sum_{j \ge 1} \left\lfloor \frac{n}{p^j} \right\rfloor .
$$ {#eq:pgrp-legendre}
$n$'yi $p$ tabanında, $0 \le a_i < p$ olmak üzere $n = a_0 + a_1p + \dots + a_kp^k$ olarak yazın. O zaman $\lfloor n/p^j \rfloor = \sum_{i \ge j} a_ip^{i-j}$'dir. Bu sayıları öbür sırayla toplar ve şunu elde ederiz:
$$
\nu_p(n!) = \sum_i a_i (1 + p + \dots + p^{i-1}) = \sum_i a_i\,\frac{p^i - 1}{p - 1} .
$$ {#eq:pgrp-digits}

## Çelenk çarpımlar

Bir $H \le S_m$ grubu için $G \wr H = G^m \rtimes H$ [[wreath-product|çelenk çarpımını]] hatırlayın. Burada $G^m$, $G$'nin $m$ kopyasının direkt çarpımıdır ve $H$ grubu $m$ çarpanı permüte eder. Aynı biçimde aşağıdaki $P_{k-1}^p$, $p$ kopyanın direkt çarpımıdır, $p$. kuvvetlerin bir grubu değildir. $\mathbb{Z}/p \le S_p$, uzunluğu $p$ olan bir devir tarafından üretilsin. $P_0 = 1$ alın ve $P_k$'yi şöyle tanımlayın:
$$
P_k = P_{k-1} \wr \mathbb{Z}/p \quad (k \ge 1) .
$$
Demek ki $P_1 = \mathbb{Z}/p$ ve $P_2 = \mathbb{Z}/p \wr \mathbb{Z}/p$'dir; ikincisinin mertebesi $p^{p+1}$'dir. Genel olarak $|P_k| = |P_{k-1}|^p \cdot p$'dir.

::: theorem thm:pgrp-sylow-symmetric (Simetrik grupların Sylow alt grupları) {lean="none: Mathlib has part 1 as Sylow.mulEquivIteratedWreathProduct, and the tie is not made yet"}
$p$ bir asal olsun.

1. $S_{p^k}$'nin Sylow $p$-alt grupları $P_k$'ye izomorftur. Mertebeleri $p^{(p^k - 1)/(p-1)}$'dir.
2. $p$ tabanında $n = a_0 + a_1p + \dots + a_kp^k$ olsun. $S_n$'nin Sylow $p$-alt grupları $P_1^{a_1} \times P_2^{a_2} \times \dots \times P_k^{a_k}$'ye izomorftur.
:::

::: proof
Plan, bu grupları $S_n$'nin alt grupları olarak bulmak ve mertebeleri karşılaştırmaktır.

*$P_k$ grubu $p^k$ nokta üzerinde sadık olarak etki eder.* $k = 0$ için bu açıktır. $P_{k-1}$, $p^{k-1}$ noktalı bir $X$ kümesi üzerinde sadık olarak etki etsin. $X$'in $p$ kopyasını, $X_0, \dots, X_{p-1}$'i alın. $P_{k-1}^p$'nin $i$ numaralı çarpanı $X_i$ üzerinde etki eder ve öbür bütün noktaları sabit bırakır. $\mathbb{Z}/p$'nin $c$ devri, indisler $p$ modülünde olmak üzere, $X_i$'nin her noktasını $X_{i+1}$'in aynı noktasına gönderir. O zaman $c$ ile eşleme çarpanları permüte eder, dolayısıyla $P_k = P_{k-1} \wr \mathbb{Z}/p$, $p^k$ nokta üzerinde etki eder. Bütün noktaları sabit bırakan bir elemanın $\mathbb{Z}/p$'deki görüntüsü aşikârdır. Demek ki $P_{k-1}^p$'dedir ve orada her bileşeni 1'dir.

*Mertebe.* $|P_k| = p^{e_k}$ olsun. O zaman $e_0 = 0$ ve $e_k = p\,e_{k-1} + 1$'dir. Demek ki $e_k = 1 + p + \dots + p^{k-1} = (p^k - 1)/(p - 1)$'dir.

*İki ifade.* $n$ noktayı, her $i$ için büyüklüğü $p^i$ olan $a_i$ bloğa ayırın. $\prod_i P_i^{a_i}$ grubu, her çarpanı kendi bloğu üzerinde olmak üzere, sadık olarak etki eder. Demek ki $S_n$'nin bir alt grubuna izomorftur. Mertebesi, $e = \sum_i a_ie_i$ olmak üzere $p^e$'dir ve @eq:pgrp-digits gereğince bu $\nu_p(n!)$'dir. Demek ki alt grup bir Sylow $p$-alt grubudur. @thm:syl-second gereğince öbürlerinin hepsi ona eşleniktir. Madde 1, $n = p^k$ durumudur.
:::

::: example ex:pgrp-tree (Sekiz noktanın ağacı)
$S_8$'in $P_3$ Sylow 2-alt grubunun mertebesi $2^{4+2+1} = 2^7$'dir. @fig:pgrp-tree onu, yaprakları $0, \dots, 7$ olan ikili bir ağaç üzerinde gösterir. Her iç düğümde iki dalın yerleri değiştirilebilir. $1 + 2 + 4 = 7$ iç düğüm vardır. Ağacın her simetrisi, dalların yerlerinin değiştirildiği düğümlerin kümesiyle verilir, dolayısıyla $2^7$ simetri vardır. Her düzey için bir tane olmak üzere üç permütasyon grubu üretir:
$$
(0\ 1), \qquad (0\ 2)(1\ 3), \qquad (0\ 4)(1\ 5)(2\ 6)(3\ 7) .
$$
Öbür dört düğümdeki yer değiştirmeler bunların eşlenikleridir. Yüksekliği 2 olan iki alt ağaç, indeksi 2 olan $P_2 \times P_2 = D_4 \times D_4$ alt grubunu verir.
:::

::: figure fig:pgrp-tree {fig=a15-pgrp-tree width=0.9}
İkili bir ağacın simetri grubu olarak $S_8$'in Sylow 2-alt grubu. Yedi iç düğümün her biri, iki dalının yer değiştirmesini gösterir. İçi dolu üç düğüm, grubu üreten yer değiştirmelerdir. Çift ok, çerçeveli iki alt ağacın kökteki yer değiştirmesidir.
:::

$n = 6 = 4 + 2$ için $S_6$'nın Sylow 2-alt grubu, mertebesi 16 olan $P_2 \times P_1 = D_4 \times \mathbb{Z}/2$'dir. Grup $n$'nin basamaklarından okunur. $a_0$ basamağı, grubun sabit bıraktığı noktaları sayar.

## Bir bilgisayar nasıl çarpar?

Bir program bir $p$-grubunu permütasyonlar olarak saklayabilir, ama nokta sayısı çok büyük olabilir. Merkezî seriyi kullanan daha iyi bir yol vardır. @lem:pgrp-basic gereğince mertebesi $p^n$ olan bir $P$ grubunun öyle $g_1, \dots, g_n$ üreteçleri vardır ki $P_i = \langle g_i, \dots, g_n \rangle$ alt grupları normaldir, $|P_i : P_{i+1}| = p$ ve $[P, P_i] \le P_{i+1}$'dir. Her eleman, tam olarak bir biçimde, $0 \le e_i < p$ olan $g_1^{e_1} \cdots g_n^{e_n}$'dir. Demek ki bir eleman $n$ basamaklık bir listedir. Çarpmak için yalnızca iki tür kural gerekir:
$$
g_i^p = w_i, \qquad g_jg_i = g_ig_j\,t_{ji} \quad (i < j) .
$$ {#eq:pgrp-rules}
Burada $w_i$, indisleri $i$'den büyük olan üreteçlerin bir çarpımıdır. $t_{ji}$ *kuyruğu*, indisleri $j$'den büyük olan üreteçlerin bir çarpımıdır.

::: algorithm alg:pgrp-collection (Derleme) {lean="none: checked by the Go tests"}
Girdi: @eq:pgrp-rules kuralları ve üreteçlerin bir çarpımı, yani bir $w$ kelimesi. Çıktı: $w = g_1^{e_1} \cdots g_n^{e_n}$ ve $0 \le e_i < p$ olan $e_1, \dots, e_n$ üsleri.

1. $i = 1$ alın.
2. $w$'nin derlenmiş kısmın dışında hiçbir $g_i$ harfi yoksa Adım 5'e gidin.
3. Derlenmiş kısmın dışındaki ilk $g_i$ harfini alın. $g_jg_i = g_ig_jt_{ji}$ ile, derlenmiş $g_1^{e_1} \cdots g_i^{e_i}$ harflerinin hemen arkasında durana kadar onu sola taşıyın. $e_i$'yi 1 artırın.
4. $e_i = p$ ise $g_i^p$'nin yerine $w_i$ koyun ve $e_i = 0$ alın. Adım 2'ye gidin.
5. $i$'yi 1 artırın. $i \le n$ ise Adım 2'ye gidin. Değilse durun.
:::

Algoritma durur. $i$ sabitken $w_i$ ve $t_{ji}$ içindeki yeni harflerin hepsinin indisleri $i$'den büyüktür. Demek ki yeni bir $g_i$ harfi ortaya çıkmaz ve her biri sonlu sayıda adım atar. Adım 5'ten sonra derlenmiş kısmın dışında yalnızca daha büyük indisli harfler kalır. Her değiştirme $P$'de bir denklemdir, dolayısıyla sonuç doğrudur.

::: example ex:pgrp-collection (Bir dihedral grupta derleme)
$D_8$'de $g_1 = s$, $g_2 = r$, $g_3 = r^2$ ve $g_4 = r^4$ alın. Kurallar $g_1^2 = 1$, $g_2^2 = g_3$, $g_3^2 = g_4$, $g_4^2 = 1$'dir. $rs = sr^{-1} = s \cdot r \cdot r^6$ ve $r^2s = s \cdot r^2 \cdot r^4$ olduğundan, aşikâr olmayan kuyruklar $t_{21} = g_3g_4$ ve $t_{31} = g_4$'tür. $(sr)^2$'yi derleyelim:
$$
g_1g_2g_1g_2 \to g_1g_1g_2g_3g_4g_2 \to g_2g_3g_4g_2 \to g_2g_2g_3g_4 \to g_3g_3g_4 \to g_4g_4 \to 1 .
$$
Demek ki $sr$'nin mertebesi 2'dir.
:::

Algoritmanın Go ile yazılışı şöyledir. Üreteçler 0'dan başlayarak numaralanmıştır. `rest` değişkeni, okunmuş ama derlenmemiş harfleri tutar.

```go file=examples/A15/pgroup/pc.go region=collect
for i := range e {
    var rest []int // the word is g_i^e[i], then rest, then the letters not read yet
    for _, a := range word {
        if a != i {
            rest = append(rest, a)
            continue
        }
        var moved []int // g_i passes each letter b of rest and leaves a tail
        for _, b := range rest {
            moved = append(append(moved, b), g.Tail[b][i]...)
        }
        rest = moved
        if e[i]++; e[i] == g.P {
            e[i] = 0
            rest = append(slices.Clone(g.Power[i]), rest...)
        }
    }
    word = rest // only letters above i are left
}
```

Elimizde bir grup olmadan kurallar yazarsak ne olur? O zaman algoritma, bu üreteçleri ve bağıntıları olan grubun en çok $p^n$ elemanı olduğunu gösterir. Kurallar tutarlıysa, yani bir kelimeyi iki farklı yoldan derlemek her zaman aynı sonucu veriyorsa tam olarak $p^n$ elemanı vardır. $g_kg_jg_i$ ve $g_i^{p+1}$ gibi sonlu sayıda kısa kelimeyi test etmek yeter [@holt2005]. Mertebesi $p^n$ olan grupları listeleyen programlar böyle kurallar kullanır. Daha küçük grupları yeni bir katmanla genişletirler ve orada tutarlılık koşulları $\mathbb{F}_p$ üzerinde doğrusal denklemlerdir.

::: check chk:pgrp-symmetric
1. $S_{15}$'in bir Sylow 3-alt grubunun mertebesini ve yapısını bulun.
2. Hangi $n$'ler için $S_n$'nin bir Sylow $p$-alt grubu değişmelidir?
3. $g_1 = j$, $g_2 = i$ ve $g_3 = -1$ ile $Q_8$'de $g_2g_1$ kelimesini derleyin. Kurallar nelerdir?
:::
