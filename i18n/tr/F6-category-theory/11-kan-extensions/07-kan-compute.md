---
title: "Bilgisayarla Kan genişlemeleri"
source: content/F6-category-theory/11-kan-extensions/07-kan-compute.md
source_hash: "7680a87c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu kategorilerde noktasal formül bir algoritmadır. `kan` paketi sonlu bir kategoriyi Bölüm 1'deki `fincat` paketinin tablolarıyla, sonlu kümelere giden bir funktörü de Bölüm 5'teki `finlim.Diagram` olarak saklar. Lan ve Ran'ı `finlim` paketinin kolimitleri ve limitleriyle hesaplar.

## Virgül kategorileri

$K \colon \mathcal{C} \to \mathcal{D}$ sonlu kategoriler arasında bir funktör, $d$ de $\mathcal{D}$'nin bir nesnesi olsun. $(K \downarrow d)$ virgül kategorisinin nesneleri, $c$, $\mathcal{C}$'nin bir nesnesi ve $a \colon K(c) \to d$ olmak üzere $(c, a)$ ikilileridir. Bir $(c_i, a_i) \to (c_j, a_j)$ morfizması, $\mathcal{C}$'nin, $\mathcal{D}$'nin bileşke tablosundaki bir testi geçen bir $h \colon c_i \to c_j$ morfizmasıdır.

::: algorithm alg:kan-comma (Sonlu bir funktörün virgül kategorisi)
1. $\mathcal{C}$'nin her $c$ nesnesi ve her $a \colon K(c) \to d$ için:
2. | $(c, a)$ nesnesini ekleyin
3. her $(c_i, a_i)$, $(c_j, a_j)$ nesne çifti ve her $h \colon c_i \to c_j$ için:
4. | $a_j \circ K(h) = a_i$ ise $(c_i, a_i)$'den $(c_j, a_j)$'ye $h$ morfizmasını ekleyin
5. morfizmaların bileşkesini $\mathcal{C}$'deki gibi alın ve kategoriyi döndürün
:::

::: lean alg:kan-comma
:::

$(d \downarrow K)$ için nesneler $a \colon d \to K(c)$'yi kullanır ve 4. satırdaki test $K(h) \circ a_i = a_j$'dir.

Nesneler $O(|\mathcal{C}_0| \, |\mathcal{D}_1|)$ adım, morfizmalar da virgül kategorisinin $n$ nesnesi için $O(n^2 \, |\mathcal{C}_1|)$ adım alır.

## Sol ve sağ Kan genişlemesi

`Lan` fonksiyonu @eq:kan-pointwise formülünü her $d$ nesnesinde uygular. $F \circ P_d$'nin kolimitini, @alg:lim-coeq algoritmasının yaptığı gibi ikililerin sınıflarını birleştiren, @sec:lim-general kısmındaki `Colimit` fonksiyonuyla hesaplar. Bir $g \colon d \to e$ morfizması sınıflar üzerinde @thm:kan-pointwise ispatındaki gibi etki eder.

::: algorithm alg:kan-lan (Noktasal formülle sol Kan genişlemesi)
1. $\mathcal{D}$'nin her $d$ nesnesi için:
2. | $(K \downarrow d)$'yi @alg:kan-comma ile kurun
3. | $L(d)$, $F \circ P_d$'nin kolimiti, yani @prop:lim-set önermesindeki bağıntı farkıyla $x \in F(c)$ olan $[(c, a), x]$ ikilileri olsun
4. $\mathcal{D}$'nin her $g \colon d \to e$ morfizması için:
5. | $L(g)[(c, a), x] = [(c, g \circ a), x]$ yazın
6. $\eta_c(x) = [(c, 1_{K(c)}), x]$ olsun ve $(L, \eta)$'yı döndürün
:::

::: lean alg:kan-lan
:::

```go file=examples/F6/kan/kan.go region=lan
for d := 0; d < D.Objects; d++ {
    commas[d] = Over(K, d)
    class[d], offset[d], L.Size[d] = restrict(commas[d], F).Colimit()
}
for g := 0; g < D.Morphisms(); g++ { // g: d → e sends [(c, a), x] to [(c, g ∘ a), x]
    d, e := D.Src[g], D.Tgt[g]
    L.Map[g] = make([]int, L.Size[d])
    for i := range commas[d].C {
        c, a := commas[d].C[i], commas[d].A[i]
        j := commas[e].Index(c, D.Comp[g][a])
        for x := 0; x < F.Size[c]; x++ {
            L.Map[g][class[d][offset[d][i]+x]] = class[e][offset[e][j]+x]
        }
    }
}
```

Algoritmanın 5. satırı iyi tanımlıdır: $(K \downarrow d)$'de $(c, a)$'dan $(c', a')$'ye bir $h$ morfizması, $(K \downarrow e)$'de de $(c, g \circ a)$'dan $(c', g \circ a')$'ye bir morfizmadır. `Ran` fonksiyonu bunun dualidir. Uyumlu aileleri @alg:lim-finset ile listeler.

::: algorithm alg:kan-ran (Noktasal formülle sağ Kan genişlemesi)
1. $\mathcal{D}$'nin her $d$ nesnesi için:
2. | $(d \downarrow K)$'yi kurun ve $R(d)$, $F \circ P_d$'nin limitindeki $(x_{(c, a)})$ ailelerinin kümesi olsun
3. $\mathcal{D}$'nin her $g \colon d \to e$ morfizması ve her $t \in R(d)$ ailesi için:
4. | $R(g)(t)$, $(e \downarrow K)$'nin her $(c, a)$ nesnesindeki bileşeni $t_{(c, a \circ g)}$ olan aile olsun
5. $\varepsilon_c(t) = t_{(c, 1_{K(c)})}$ olsun ve $(R, \varepsilon)$'u döndürün
:::

::: lean alg:kan-ran
:::

`Nats` fonksiyonu, sonlu kümelere giden iki funktör arasındaki doğal dönüşümleri, bütün fonksiyon aileleri üzerinde bir aramayla listeler. `IsLan` bununla, verilen bir $S$ funktörü için, @eq:kan-left içindeki gibi, $\beta \mapsto \beta K \circ \eta$'nın birebir örten olduğunu kontrol eder. `IsRan` fonksiyonu dual $\beta \mapsto \varepsilon \circ \beta K$ fonksiyonunu kontrol eder. Arama $|S(d)|^{|L(d)|}$ gibi büyür, dolayısıyla testler en çok $3$ elemanlı kümeler kullanır.

## İndüklenmiş G-kümeleri

Bir $G$ permütasyon grubunun bir $H$ alt grubu için `Induced` fonksiyonu, @eq:kan-induced ile verilen $G \times_H X$'i kurar. $(g, x)$ ikilisini $g |X| + x$ ile numaralandırır ve sınıfları, @alg:lim-coeq algoritmasındaki gibi, bir birleştir-bul yapısıyla birleştirir.

::: algorithm alg:kan-induced (İndüklenmiş G-kümesi) {lean="none: the output is the induced G-set of the theorem on induced G-sets, which has no Lean form yet"}
1. $G \times X$ içindeki her $(g, x)$ ikilisi için bir sınıf oluşturun
2. her $g \in G$, $h \in H$ ve $x \in X$ için:
3. | $(g h, x)$ ve $(g, h \cdot x)$'in sınıflarını birleştirin
4. $g'$, $(g, x)$'in sınıfını $(g' g, x)$'in sınıfına göndersin; sınıfları döndürün
:::

`Coinduced` fonksiyonu her $H g$ sağ yan kümesinden bir $g$ elemanı seçer ve $\varphi$ fonksiyonlarını bu elemanlar üzerindeki değerleriyle listeler, dolayısıyla $|X|^{[G : H]}$ fonksiyon bulur.

## Testler

`kan_test.go` içindeki testler bu bölümün sonuçlarını küçük durumlarda kontrol eder.

1. $0 < 2$ ve $1 < 2$ olan kısmi sıralı küme ve onun $0 < 1 < 2$ zinciri içine içermesi için $(K \downarrow d)$ kategorilerinin, @fig:kan-comma içindeki gibi, $1$, $2$ ve $3$ nesnesi ve $1$, $2$ ve $5$ morfizması vardır.
2. Bir birim funktör boyunca iki genişleme de $F$'yi geri verir; $\eta$ ve $\varepsilon$ birebir örtendir.
3. $S_3$'teki $H = \{e, (1\,2)\}$ için indüklenmiş $G$-kümesinin hem takas hem aşikâr etki için $6$ elemanı, koindüklenmiş olanın $2^3 = 8$ elemanı vardır. $\mathsf{B}H \to \mathsf{B}G$ boyunca Lan ve Ran aynı eleman sayılarını verir.
4. $\mathsf{1}$'e giden funktör boyunca Lan ve Ran, @prop:kan-limits önermesindeki kolimiti ve limiti verir.
5. $\{0, 1\}$ ayrık kategorisinin $\mathsf{2}$ içine içermesi boyunca Lan ve Ran, elle hesaplanan @eq:kan-pointwise ile uyuşur.
6. Küçük kısmi sıralı kümeler üzerindeki rastgele funktörler için `IsLan` ve `IsRan` bütün küçük $S$'ler için geçerlidir.

Bir test daha bir koeşitleyiciyi kontrol eder. $\mathcal{C}$, $u, v \colon 0 \to 1$ paralel çifti olsun ve $\mathcal{D}$ buna, $0$'dan çıkan iki bileşkeyi eşit yapan tek bir $1 \to 2$ morfizmasıyla bir $2$ koni noktası eklesin. O zaman $(K \downarrow 2)$, $\mathcal{C}$'dir ve test, Lan'ın $2$'deki değerini $50$ rastgele fonksiyon çifti üzerinde @alg:lim-coeq ile karşılaştırır.

::: check chk:kan-compute
1. $K$, $0 < 1 < 2$ zincirinin birim funktörü olsun. $(K \downarrow 2)$'nin kaç nesnesi ve kaç morfizması vardır?
2. $F(0) = \{0, 1\}$ ve $F(1) = \{0, 1, 2\}$ olsun; değer listeleri olarak $F(u) = (0, 1)$ ve $F(v) = (1, 2)$ olsun. Lan'ın koni noktasında kaç elemanı vardır?
3. @alg:kan-ran algoritmasının 4. satırı neden $g \circ a$'yı değil de $a \circ g$'yi kullanır?
:::
