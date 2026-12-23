---
title: "Makineyle görüntüler ve Zariski ana teoremi"
source: content/G13-schemes/05-properties-of-morphisms/09-mph-computing.md
source_hash: "f375d849"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yok etmenin tek bir adımı

Bir $k$ cismi üzerinde sonlu tipli afin şemaların bir morfizması bir izdüşümdür. $X = \operatorname{Spec} k[x_1, \dots, x_n]/I_0$ olsun ve $f : X \to \mathbb{A}^m_k$, $f_1, \dots, f_m$ polinomlarıyla verilsin. $I \subseteq k[x, y] = k[x_1, \dots, x_n, y_1, \dots, y_m]$, $I_0$ ve bütün $y_i - f_i$'ler ile üretilsin. O zaman $k[x, y]/I \cong k[x]/I_0$'dır ve $f$, $\pi : V(I) \to \operatorname{Spec} k[y]$ izdüşümü olur. Demek ki $k[x, y]$'nin bir $I$ ideali için $\pi(V(I))$'yı istiyoruz.

Yok etme, görüntünün kapanışını bulur ve kapanışın hangi noktalarına ulaşıldığını açık bırakır. [[groebner-basis|Gröbner tabanının]] baş katsayıları daha fazlasını söyler. Bir $x_i$ içeren bir $g \in k[x, y]$ polinomu için $c_g \in k[y]$, $x$'teki en büyük tek terimlinin katsayısı olsun.

::: proposition prop:mph-image-step (Baş katsayılar ve görüntü) {lean="none: the proof is long and is left to a later pass"}
$I \ne (1)$, $k[x, y]$'nin bir ideali ve $G$, onun $x_1 > \dots > x_n > y_1 > \dots > y_m$ ile sözlük sıralamasındaki indirgenmiş Gröbner tabanı olsun. $G' = G \cap k[y]$, $J = (G') \subseteq k[y]$ ve $h$, $g \in G \setminus G'$ için $c_g$'lerin çarpımı olsun. O zaman
$$ V(J) \cap D(h) \subseteq \pi(V(I)) \subseteq V(J) . $$ {#eq:mph-image-step}
Hiçbir $c_g$, $I$'da değildir.
:::

::: proof
@thm:grob-elimination gereğince $J = I \cap k[y]$'dir ve $G'$, $J$'nin bir Gröbner tabanıdır. Bu, ikinci kapsamayı verir. $A = k[y]/J$ ve $B = k[x, y]/I$ olsun. $M$, $x$'te, hiçbir $g \in G \setminus G'$'nün en büyük $x$-tek terimlisine bölünmeyen tek terimlilerin kümesi olsun. Bu en büyük $x$-tek terimlilerinin hiçbiri $1$ değildir, dolayısıyla $1 \in M$'dir. $B_h$'nin, tabanı $M$ olan bir serbest $A_h$-modülü olduğunu gösteriyoruz. O zaman her $P \in V(J) \cap D(h)$ noktası için $B \otimes_{k[y]} \kappa(P) \ne 0$'dır ve bu, birinci kapsamadır.

*$M$ üretir.* $B_h$'de her $c_g$ tersinirdir. Demek ki $g = 0$, en büyük $x$-tek terimlisinin bir katını daha küçüklerin bir birleşimi olarak yazar. Sözlük sıralaması bir iyi sıralamadır, dolayısıyla bu süreç sona erer.

*$M$ bağımsızdır.* $A_h$ üzerinde bir bağıntı, $h$'nin bir kuvvetiyle çarpılınca, $c_\alpha \in k[y]$ ve $x^\alpha \in M$ ile $F = \sum_\alpha c_\alpha x^\alpha \in I$ verir. Her $c_\alpha$'nın yerine $G'$'ye bölünmesinden kalanı koyun. Bu, $F$'yi $I$'nın bir elemanı kadar değiştirir. $F \ne 0$ ise baş tek terimlisi $y^\beta x^\alpha$'dır; burada $y^\beta$, $c_\alpha$'nın baş tek terimlisidir. Bu tek terimli bir $g \in G$'nin baş tek terimlisine bölünür. $g \in G'$ için bu, $c_\alpha$'nın bir kalan olmasıyla çelişir. $g \notin G'$ için $x^\alpha \in M$ ile çelişir. Demek ki $F = 0$'dır ve eski $c_\alpha$'ların hepsi $J$'dedir.

*Son iddia.* Taban indirgenmiştir, dolayısıyla $g$'nin hiçbir terimi başka bir elemanın baş tek terimlisine bölünmez. Demek ki $c_g$, $G'$'ye bölünmesinden kalanın kendisidir. $0$ değildir, dolayısıyla $c_g \notin J$'dir.
:::

$D(h)$ üzerinde cevabı biliyoruz. Geri kalanı üzerinde bir $c_g$ sıfır olur ve onu ideale ekleriz. Bu, @thm:mph-chevalley teoreminin tümevarımıdır, bu kez açık seçik kümelerle.

::: algorithm alg:mph-image (Bir afin dönüşümün görüntüsü)
*Girdi:* $k[x, y]$'nin bir $I$ idealinin üreteçleri. *Çıktı:* birleşimi $\pi(V(I))$ olan yerel kapalı kümeler.

1. $I$'nın $G$ indirgenmiş Gröbner tabanını hesaplayın. $G = \{1\}$ ise hiçbir şey döndürmeyin.
2. $G'$'yü ve $c_g$'leri @prop:mph-image-step önermesindeki gibi bulun. $G'$'nün sıfır olduğu ve hiçbir $c_g$'nin sıfır olmadığı noktaların kümesini çıktı olarak verin.
3. Sabit olmayan her $c_g$ için algoritmayı $I + (c_g)$'ye uygulayın ve döndürdüğünü çıktı olarak verin.
:::

*Neden doğrudur.* $P \in \pi(V(I))$ olsun. $P$'de hiçbir $c_g$ sıfır olmuyorsa $P$, 2. adımın kümesindedir. Aksi hâlde bir $g$ için $V(I + (c_g))$'nin görüntüsündedir. Algoritma sona erer: ermezse, sona ermediği idealler arasında maksimal olan bir ideal alın. 3. adımın bütün idealleri daha büyüktür, dolayısıyla onlar için sona erer; bu bir çelişkidir.

```go file=examples/G13/images/images.go region=image
// Image returns pieces with the union f(V(fs)), where f is the projection to the coordinates after the first n.
func Image(n int, fs []groebner.Poly) []Piece {
    g := groebner.Order(groebner.Lex).Reduced(fs)
    var p Piece
    for _, f := range g {
        c := leading(n, f)
        switch {
        case constant(f[0].E): // the ideal is (1)
            return nil
        case constant(f[0].E[:n]): // f has no x
            p.Closed = append(p.Closed, f)
        case !constant(c[0].E):
            p.Open = append(p.Open, c)
        }
    }
    out := []Piece{p}
    for _, c := range p.Open {
        out = append(out, Image(n, append(slices.Clone(g), c))...)
    }
    return out
}
```

$(x, y) \mapsto (x, xy)$ için ideal $(u - x, v - xy)$'dir. Gröbner tabanı, baş katsayıları $1$ ve $u$ olan $\{x - u,\ yu - v\}$'dir. Demek ki birinci küme $D(u)$'dur. İkinci çağrının tabanı $\{x, u, v\}$'dir ve $V(u, v)$'yi verir. Bu, @eq:mph-opening-image kümesidir.

Program $\mathbb{Q}$ üzerinde hesaplar ve $\mathbb{F}_p$ için parçaları $p$ modülünde indirgeriz. Bu, sonlu sayıda $p$ dışında hepsi için doğrudur, çünkü sonlu sayıda Gröbner tabanı hemen hemen bütün $p$'ler modülünde Gröbner tabanlarına indirgenir. @sec:mph-opening kısmındaki ve @exr:mph-count-images alıştırmasındaki asallar için ikililerin sayılması bunu doğrular.

## Makineyle sayma

Kapalı noktaların $N_d$ sayıları, değerleri sonlu cisimlerde olan noktaların sayılarından çıkar.

::: algorithm alg:mph-closed-points (Her dereceden kapalı noktalar)
*Girdi:* $i = 1, \dots, n$ için $|X(\mathbb{F}_{q^i})|$ sayıları. *Çıktı:* $N_1, \dots, N_n$.

1. $i = 1, \dots, n$ için $|X(\mathbb{F}_{q^i})|$'den, $d \mid i$ ve $d < i$ olan bütün $d\,N_d$'leri çıkarın ve $i$'ye bölün. Sonuç $N_i$'dir.
:::

Bu, $N_i$ için çözülmüş @eq:mph-count formülüdür. $\mathbb{F}_2$ üzerindeki doğru için program sonucu bütün indirgenemez polinomların bir listesiyle karşılaştırır ve ikisi de $2, 1, 2, 3, 6$ verir. $\mathbb{F}_7$ üzerindeki çember için $7$, $49$ ve $343$ elemanlı cisimler üzerindeki bütün ikililerden geçer. $8$, $48$ ve $344$ çözüm bulur, dolayısıyla $N_1, N_2, N_3 = 8, 20, 112$'dir.

## Kuazi sonlu morfizmalar sonlu morfizmalarda açıktır

Doğru üzerindeki hiperbol kuazi sonludur ve sonlu değildir. Ama sonlu bir morfizmanın, doğrunun birim morfizmasının, bir açık parçasıdır. Her kuazi sonlu morfizma bu türden midir? Cevap, Zariski'nin bir teoreminin genel bir biçimidir. $f$'nin *ayrılmış* olmasını gerektirir. Bölüm 6 bu sözcüğü tanımlar. İki orijinli doğru gibi şemaları dışlar.

::: theorem thm:mph-zariski (Zariski ana teoremi) {lean="none: Mathlib has Zariski's main theorem in a local form, but not the factorization into an open immersion and a finite morphism"}
$Y$ bir Noether şeması ve $f : X \to Y$ ayrılmış bir kuazi sonlu morfizma olsun. O zaman $f = g \circ j$ olan bir $j : X \to \overline{X}$ açık daldırması ve bir $g : \overline{X} \to Y$ sonlu morfizması vardır.
:::

**Zariski ana teoremi**ni (Zariski's main theorem) bu bölümde ispatlamıyoruz. Bu, [@grothendieck1966, Teorem 8.12.6] sonucudur. Demek ki ayrılmış bir kuazi sonlu morfizma sonlu bir morfizmaya, bir açık kümenin bütün uzaya yakın olduğu ölçüde yakındır. @exr:mph-bijective ve son kısmın normalleştirmeleri sonlu örneklerdir.

::: check chk:mph-computing
1. @alg:mph-image algoritmasını hiperbolün içermesine, $k[x, u]$'daki $I = (xu - 1)$'e, elle uygulayın.
2. $(x, y) \mapsto (x, x^2y)$ için @alg:mph-image önce hangi kümeyi bulur?
3. $k$'de $2 \ne 0$ için $X$, @ex:mph-cusp-node örneğinin düğümlü eğrisine giden morfizmayla, $1$ noktası çıkarılmış doğru olsun. Birebir örten olduğunu gösterin. @thm:mph-zariski teoremindeki $\overline{X}$'i bulun.
4. @alg:mph-closed-points ile $\mathbb{F}_2$ üzerindeki düzlem için $N_4$'ü bulun.
:::
