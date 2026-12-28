---
title: Transferi hesaplamak
source: content/A15-finite-group-theory/04-transfer/09-tnsf-computing.md
source_hash: "5688e9c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Mertebesi bir milyon olan bir permütasyon grubunun kısa bir üreteç listesi vardır, ama elemanlarını yazmak istemeyiz. Bir program, bir $H$ alt grubuna transferi hesaplamak için grubun ne kadarını görmek zorundadır? Yalnızca $H$'nin her yan kümesi için bir temsilciyi. $H$ bir Sylow alt grubu ise bu, gruptan çok daha küçük olabilir.

## Bir permütasyonun transferi

::: algorithm alg:tnsf-transfer (Bir permütasyon grubunun transferi) {lean="none: checked by the Go tests"}
Girdi: sonlu sayıda nokta üzerindeki bir $G$ permütasyon grubunun üreteçleri, indeksi $n$ olan bir $H$ alt grubunun üreteçleri ve bir $g \in G$ elemanı. Çıktı: $V_{G \to H}(g) \in H/H'$ yan kümesinde $H$'nin bir elemanı.

1. $H$ için bir sabitleyen zinciri hesaplayın. Onunla bir permütasyonun $H$'de olup olmadığına karar verilebilir.
2. *Temsilciler.* $t_1 = 1$ listesiyle başlayın. Listedeki her $t_i$ ve $G$'nin her $x$ üreteci için $xt_i$'yi hesaplayın. Listedeki hiçbir $t_j$, $t_j^{-1}xt_i \in H$ koşulunu sağlamıyorsa $xt_i$'yi listeye ekleyin. Listenin sonunda durun.
3. *Düzeltmeler.* $v = 1$ alın. Her $i$ için $h = t_j^{-1}gt_i \in H$ olan $j$ indeksini bulun ve $v$'nin yerine $vh$'yi koyun.
4. Cevap $v$'dir.
:::

Adım 2 bütün yan kümeleri bulur, çünkü $G$'nin üreteçleri onları birbirine bağlar: liste, üreteçlerle çarpma altında kapalı bir yan kümeler kümesiyle biter ve $G$, yan kümeler üzerinde geçişlidir. Sabitleyen zincirleri A3'tedir (@alg:alt-schreier-sims). Adım 3, transferin tanımıdır. Go'da bu kısa bir döngüdür; orada `tr.Coset(x)`, $x$'in yan kümesinin indeksini döndürür.

```go file=examples/A15/transfer/transfer.go region=transfer
v := perm.Identity(len(g))
for _, t := range tr.T {
    x := perm.Mul(g, t)                   // g t_i
    u := tr.T[tr.Coset(x)]                // t_i'
    v = perm.Mul(v, perm.Mul(u.Inv(), x)) // times h_i
}
return v
```

İki değeri karşılaştırmak için, $H'$ modülünde eşit olup olmadıklarına karar vermek gerekir. Program bunun için $H'$'nin üreteçlerini, yani $H$'nin üreteçlerinin komütatörlerini ve bunların eşleniklerini, yeni hiçbir şey çıkmayana kadar hesaplar.

Program bir yan kümeyi bütün $t_j$'leri deneyerek bulur. Demek ki bir çalıştırma, bir permütasyonun $H$'de olup olmadığını sınayan yaklaşık $n^2$ teste mal olur. Birkaç bin büyüklüğünde bir indeks için bu bir sorun değildir. Daha büyük indeksler için her yan küme için hesaplanması kolay bir etiket saklanır. $H$ bir noktanın sabitleyeni ise etiket, bu noktanın görüntüsüdür.

## En büyük değişmeli p-bölüm grubu

Bir Sylow alt grubuna transfer, grup hakkında ne bilir? Değişmeli bir $p$-grubu olan her bölüm grubunu bilir.

::: proposition prop:tnsf-largest-quotient (En büyük değişmeli p-bölüm grubu) {lean="none: not in Mathlib in this form"}
$P$, sonlu bir $G$ grubunun bir Sylow $p$-alt grubu ve $V : G \to P/P'$ transfer olsun. $M$, $G$'nin, $G/M$ değişmeli bir $p$-grubu olacak biçimde bir normal alt grubu ise $\ker V \le M$ olur. Demek ki $V(G) \cong G/\ker V$, $G$'nin değişmeli bir $p$-grubu olan en büyük bölüm grubudur.
:::

::: proof
$\varphi : G \to G/M$ izdüşüm ve $k = |G : P|$ olsun. $gt_i = t_{i'}h_i$ olan $t_i$ temsilcilerini alın. O zaman $\varphi(h_i) = \varphi(t_{i'})^{-1}\varphi(g)\varphi(t_i)$ olur. $G/M$ değişmeli olduğundan bütün $i$'ler üzerinden çarpımda $\varphi(t_i)$'ler birbirini götürür. Demek ki
$$
\varphi(h_1 \cdots h_k) = \varphi(g)^k .
$$ {#eq:tnsf-quotient-power}
$g \in \ker V$ olsun. O zaman $h_1 \cdots h_k \in P'$ olur. $\varphi$ homomorfizması $P'$ üzerinde aşikârdır, dolayısıyla $\varphi(g)^k = 1$ olur. $k$ ile $p$ aralarında asal olduğundan $\varphi(g) = 1$ ve $g \in M$ elde ederiz. Tersine $G/\ker V$, $P/P'$'nin bir alt grubuna izomorftur, dolayısıyla değişmeli bir $p$-grubudur.
:::

İspat daha fazlasını gösterir. $\varphi(g) \mapsto \varphi(g)^k$ kuvvet dönüşümü farkıyla, $G$'den değişmeli bir $p$-grubuna her homomorfizma transfer üzerinden çarpanlara ayrılır. Bu anlamda $p$ asalında hiçbir şey kaybolmaz.

Program bir Sylow alt grubunu, o ana kadar bulunan alt grubu normalleyen rastgele $p$-elemanları ekleyerek bulur. Sonra $G$'nin her üretecinin transferini ve bu değerlerle $P'$'nin ürettiği grubun mertebesini hesaplar. Testler aşağıdaki grupları içerir.

| $G$ | mertebe | $p$ | $P$'nin indeksi | $V(G)$'nin mertebesi |
| --- | --- | --- | --- | --- |
| $S_4$ | 24 | 2 | 3 | 2 |
| $A_4$ | 12 | 3 | 4 | 3 |
| $\mathrm{GL}_2(5)$ | 480 | 2 | 15 | 4 |
| $\mathrm{GL}_2(5)$ | 480 | 3 | 160 | 1 |
| $S_3 \times S_3 \times S_3$ | 216 | 2 | 27 | 8 |
| $S_6$ | 720 | 2 | 45 | 2 |
| $M_{11}$ | 7920 | 2 | 495 | 1 |

$\mathrm{GL}_2(5)$'te mertebesi 4 olan bölüm grubu, değerleri $\mathbb{F}_5^\times$'te olan determinanttır. Son satırda $M_{11}$, on bir noktanın permütasyonlarının bir grubu ve Mathieu gruplarından biridir. Program yalnızca indeksi 2 olan bir normal alt grubu olmadığını gösterir. Basit olduğunu göstermek öbür asalları ve daha fazlasını gerektirir; bunu Bölüm 11 ispatlar.

::: example ex:tnsf-gl25 (Bir transfer olarak determinant)
$G = \mathrm{GL}_2(5)$ olsun ve $Z$ merkezi, yani dört skaler matris olsun. İndeks 120'dir ve @thm:tnsf-center gereğince transfer $g \mapsto g^{120}$'dir. $G$'nin bütün elemanlarının mertebesi 120'yi böler, dolayısıyla bu transfer aşikârdır. Bir Sylow 2-alt grubuna transfer çok daha iyidir: tam determinantı bulur. Küçük bir alt gruba transfer çok sayıda çarpanın bir çarpımıdır ve burada onlardan geriye hiçbir şey kalmaz. @prop:tnsf-largest-quotient, $p$ ile aralarında asal bir indeks gerektirir ve kuvvet dönüşümü yalnızca o zaman zararsızdır.
:::

Sınıf cismi teorisinde transfer, bir sayı cisminin ideal sınıfları ile bir genişlemesininkiler arasındaki köprüdür [@artin1929]. Bu kitapta Bölüm 5'te geri gelir. Orada soru, $P$ değişmeli olmadığında $P$'nin hangi elemanlarının $P \cap G'$'de olduğudur.

::: check chk:tnsf-computing
1. @alg:tnsf-transfer, $G = S_6$ ve bir Sylow 3-alt grubu için kaç yan küme listeler? Transferin görüntüsü nedir?
2. Tabloda $\mathrm{GL}_2(5)$ ve $p = 3$ için görüntünün mertebesi 1'dir. Bu, $\mathrm{GL}_2(5)$'in normal alt grupları hakkında ne söyler?
3. @alg:tnsf-transfer algoritmasını, $g$'nin yan kümeler üzerindeki devirlerini döndürecek ve @lem:tnsf-evaluation lemmasını kullanacak biçimde değiştirin. Hangi adım hâlâ $n$ aramaya mal olur?
:::
