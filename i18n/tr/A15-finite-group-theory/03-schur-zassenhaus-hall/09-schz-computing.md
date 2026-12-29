---
title: Tümleyenleri ve Hall alt gruplarını hesaplamak
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/09-schz-computing.md
source_hash: "76cc51d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:schz-abelian teoreminin ispatı bütün yan kümeler üzerinden bir toplam alır. Mertebesi bir milyon olan bir bölüm grubu için bu uzun bir toplamdır. @thm:schz-hall teoreminin ispatı birçok adımda böyle bir tümleyen gerektirir. Bir program uzun toplamlardan kaçınabilir. Tümleyen arayışını küçük bir doğrusal denklem sistemine dönüştürür.

## Doğrusal denklemlerden tümleyenler

$N \trianglelefteq G$, mertebesi $p^d$ olan elemanter değişmeli bir $p$-grubu ve $Q = G/N$ olsun. $N$'yi, çarpma yerine toplama kullanarak $\mathbb{F}_p^d$ vektör uzayı olarak yazıyoruz. $Q$ grubu $N$ üzerinde eşlemeyle etki eder ve $v \in N$'nin $gvg^{-1}$ görüntüsü için $g \cdot v$ yazıyoruz. $Q$'nun bir $\langle x_1, \dots, x_r \mid w_1, \dots, w_s \rangle$ [[group-presentation|sunumu]] olduğunu varsayın. Her $i$ için $x_i$ yan kümesinde bir $g_i \in G$ elemanı seçin. Bir $H$ tümleyeni, $N$'nin her yan kümesinin tam olarak bir elemanını içerir. $x_i$ yan kümesinde bu eleman, bilinmeyen bir $v_i \in N$ vektörüyle $v_ig_i$'dir. Hangi vektörler bir tümleyene aittir?

::: proposition prop:schz-linear (Tümleyenler için denklemler) {lean="none: checked by the Go tests"}
Bu durumda:

1. $v = (v_1, \dots, v_r) \in N^r$ için $w_j(v_1g_1, \dots, v_rg_r)$ elemanı $N$'dedir. Bu eleman, bir $L_j : N^r \to N$ doğrusal dönüşümü ve $c_j = w_j(g_1, \dots, g_r)$ sabitiyle $L_j(v) + c_j$ vektörüdür.
2. $v \mapsto \langle v_1g_1, \dots, v_rg_r \rangle$ dönüşümü, $L_j(v) = -c_j$, $1 \le j \le s$, sisteminin çözümlerinden $N$'nin $G$'deki tümleyenlerine birebir örten bir dönüşümdür.

Demek ki tümleyenlerin sayısı 0 ya da $p$'nin bir kuvvetidir.
:::

::: proof
*Madde 1.* Bir çarpım ve bir ters için kurallar şunlardır:
$$
(vg)(v'g') = (v + g \cdot v')\,gg', \qquad (vg)^{-1} = (-g^{-1} \cdot v)\,g^{-1} .
$$ {#eq:schz-linear-rules}
Her iki kuralda da sağdaki vektör $v$'ye ve $v'$'ye doğrusal olarak bağlıdır. Bir $w$ kelimesinin uzunluğu üzerinde tümevarımla, bir $L$ doğrusal dönüşümü için $w(v_1g_1, \dots, v_rg_r) = L(v)\,w(g_1, \dots, g_r)$ elde ederiz. Bir $w_j$ bağıntı sözcüğü için $w_j(g_1, \dots, g_r)$ elemanının $Q$'daki görüntüsü 1'dir, dolayısıyla bu eleman $N$'deki bir $c_j$ vektörüdür.

*Madde 2.* $v$ bir çözüm olsun. O zaman $v_ig_i$ elemanları $Q$'nun bağıntılarını sağlar. Von Dyck teoremi, @thm:pres-dyck, gereğince $\sigma(x_i) = v_ig_i$ olan bir $\sigma : Q \to G$ homomorfizması vardır. $\sigma(x_i)$'nin $Q$'ya izdüşümü $x_i$'dir, dolayısıyla her $q \in Q$ için $\sigma(q)$'nun izdüşümü $q$'dur. Böylece $\sigma(Q)$, $N$'nin her yan kümesiyle tek bir elemanda kesişir ve bir tümleyendir. $x_i$ yan kümesiyle $v_ig_i$'de kesişir, dolayısıyla $v$'yi ondan okuyabiliriz. Tersine $H$ bir tümleyen ve $v_ig_i$, onun $x_i$ yan kümesindeki elemanı olsun. $H \to Q$ izdüşümü bir izomorfizmadır, dolayısıyla $v_ig_i$ elemanları $H$'yi üretir ve bağıntıları sağlar. Böylece $v$ bir çözümdür ve $H$ onun görüntüsüdür.
:::

Sistemin $\mathbb{F}_p$ üzerinde $rd$ bilinmeyeni ve $sd$ denklemi vardır. $Q$'nun mertebesi bu sayılarda geçmez. Gerekenden fazla üreteç ve bağıntı sözcüğüyle de ifade doğru kalır.

::: example ex:schz-linear (İki küçük sistem)
$A_4$'te $N = V_4$ olsun. Bölüm grubu $\langle x \mid x^3 \rangle$'tür ve $x$ için $g = (1\ 2\ 3)$ alıyoruz. @eq:schz-linear-rules gereğince
$$
(vg)^3 = v + g \cdot v + g^2 \cdot v .
$$
$g$ elemanı 0'dan farklı üç vektörü bir devirle permüte eder ve bu vektörlerin toplamı 0'dır. Demek ki denklem her $v$ için sağlanır. Dört çözüm vardır ve bunlar @fig:schz-complements içindeki dört tümleyendir.

$N$, $\mathrm{SL}_2(3)$'ün mertebesi 2 olan merkezi olsun. Bölüm grubu $A_4 = \langle a, b \mid a^2, b^3, (ab)^3 \rangle$ grubuna izomorftur. $a$ yan kümesindeki bir $g_1$ elemanının mertebesi 4'tür, dolayısıyla $c_1 = g_1^2$, $1 \in \mathbb{F}_2$ vektörüdür. $N$ grubu merkezîdir, dolayısıyla birinci bağıntı sözcüğü $2v_1 = -1$ denklemini, yani $\mathbb{F}_2$'de $0 = 1$ verir. Ne bir çözüm ne de bir tümleyen vardır. Bunu görmek için bir Sylow alt grubuna ihtiyacımız yoktur.
:::

$p$, $|Q|$'yu bölmüyorsa sistemin her zaman bir çözümü vardır ve herhangi iki çözümden biri, öbüründen $N$'nin bir elemanıyla yapılan eşlemeyle elde edilir. Bu, @thm:schz-abelian teoremidir. $p$, $|Q|$'yu bölüyorsa, örneklerin gösterdiği gibi, iki ifade de geçerliliğini yitirebilir.

## Bir ana seri boyunca aşağı

::: algorithm alg:schz-hall (Çözülebilir bir grubun bir Hall alt grubu) {lean="none: checked by the Go tests"}
Girdi: sonlu bir çözülebilir $G$ grubu ve bir $\pi$ asallar kümesi. Çıktı: $G$'nin bir Hall $\pi$-alt grubu.

1. Bir $1 = G_0 < G_1 < \dots < G_n = G$ ana serisi hesaplayın. $K = G$ ve $i = n$ alın.
2. $i = 0$ ise $K$ cevabıyla durun.
3. $p$, $G_i/G_{i-1}$ bir $p$-grubu olacak biçimdeki asal olsun. $p \in \pi$ ise $K$'yi koruyun. Değilse $G_i/G_{i-1}$'in $K/G_{i-1}$'deki bir $H/G_{i-1}$ tümleyeni için doğrusal sistemi çözün ve $K$'nin yerine $H$'yi koyun.
4. $i$'yi 1 azaltın ve 2. adıma gidin.
:::

Bu neden işe yarar? Her adımdan önce $G_i \le K$ olduğunu ve $K/G_i$'nin $G/G_i$'nin bir Hall $\pi$-alt grubu olduğunu öne sürüyoruz. Başlangıçta iki grup da aşikârdır. İddia $i$ için geçerli olsun. $p \in \pi$ ise $|K/G_{i-1}| = |K/G_i|\,|G_i/G_{i-1}|$ bir $\pi$-sayısıdır ve $|G : K|$ indeksi değişmemiştir. $p \notin \pi$ ise $p$, $|K/G_i|$'yi bölmez. Demek ki @thm:schz-abelian, $H/G_{i-1}$ tümleyenini verir ve bunun $|K/G_i|$ mertebesi bir $\pi$-sayısıdır. $G/G_{i-1}$'deki indeksi $|G : K|\,|G_i/G_{i-1}|$'dir; bu bir $\pi'$-sayısıdır. İki durumda da iddia $i - 1$ için geçerlidir. $i = 0$ için iddia, $K$'nin $G$'nin bir Hall $\pi$-alt grubu olduğunu söyler. Bu aynı zamanda Hall alt gruplarının var olduğunun ikinci bir ispatıdır.

Döngünün Go'daki hâli aşağıdadır. `Complement` fonksiyonu, doğrusal sistemin bir çözümüne ait tümleyeni ve bütün çözümlerin sayısını döndürür. `pi` listesi $\pi$'deki asalları tutar.

```go file=examples/A15/hall/hall.go region=hall
k := series[len(series)-1] // the whole group
for i := len(series) - 1; i > 0; i-- {
    p := Primes(len(series[i]) / len(series[i-1]))[0]
    if !slices.Contains(pi, p) {
        k, _ = Complement(t, k, series[i], series[i-1], p)
    }
}
return k
```

::: example ex:schz-algorithm ($S_4$'te iki çalıştırma)
$1 < V_4 < A_4 < S_4$ ana serisini alın. Tablo her adımdan sonra $K$'nin mertebesini gösterir.

| adım | çarpan | $\pi = \{2\}$ | $K$'nin mertebesi | $\pi = \{3\}$ | $K$'nin mertebesi |
| --- | --- | --- | --- | --- | --- |
| başlangıç | | | 24 | | 24 |
| $i = 3$ | $S_4/A_4$, mertebe 2 | koru | 24 | tümleyen | 12 |
| $i = 2$ | $A_4/V_4$, mertebe 3 | tümleyen | 8 | koru | 12 |
| $i = 1$ | $V_4$, mertebe 4 | koru | 8 | tümleyen | 3 |

$\pi = \{2\}$ için ikinci adım, $S_4/V_4 \cong S_3$'te mertebesi 2 olan bir alt grup bulur. Üç seçenek vardır ve bunlar üç Sylow 2-alt grubunu verir. $\pi = \{3\}$ için son adım, @ex:schz-linear örneğindeki birinci sistemi çözer.
:::

Bu kısmın programı tam bir çarpım tablosuyla çalışır, dolayısıyla yalnızca küçük gruplar içindir. Sunum olarak $Q$'nun bütün elemanlarından geçen yürüyüşü alır. Testler onu, bu bölümün on dört grubu için, bütün alt grupların bir listesiyle karşılaştırır. En büyüğünün mertebesi 168'dir. Bir bilgisayar cebiri sistemi çözülebilir bir grubu, @alg:pgrp-collection algoritmasındaki gibi, çarpanları devirli olan bir seri ve üreteçleri için kurallarla saklar. O zaman her $K/G_i$ bölüm grubunun kısa bir sunumu elde hazırdır. Bu yolla, bir tablo için fazla büyük olan grupların Hall alt grupları, Sylow sistemleri ve Carter alt grupları bulunur [@holt2005, Bölüm 7 ve 8].

Bir program bir eleman listesiyle “evet” diyebilir. Çözülebilir olmayan bir grup için bir “hayır” daha pahalıdır. $A_5$'in mertebesi 15 olan bir alt grubu olmadığını bir aramadan değil bir argümandan biliyoruz. Çözülebilir gruplar için girişteki sorunun tam bir cevabı vardır: her asallar kümesinin kendi Hall alt grubu vardır ve eşleme farkıyla bu alt grup tektir.

::: check chk:schz-computing
1. $\mathbb{Z}/4$'te mertebesi 2 olan alt grubun bir tümleyeni için ve $\mathbb{Z}/2 \times \mathbb{Z}/2$'de mertebesi 2 olan bir alt grubun bir tümleyeni için denklemi yazın. Kaç çözüm vardır?
2. $S_4$'te $N = V_4$ ve $S_4/V_4 \cong \langle a, b \mid a^2, b^3, (ab)^2 \rangle$ olsun. $g_1 = (1\ 2)$ ve $g_2 = (1\ 2\ 3)$ alın. Birinci bağıntı sözcüğünin $v_1$ üzerine koyduğu koşulu bulun.
3. $\pi = \{2, 5\}$ ve $S_3 \times D_5$ için @alg:schz-hall algoritmasının hangi adımlarında $K$ alt grubu değişir?
:::
