---
title: x⁴ − 2 polinomunun parçalanma cismi
source: content/A5-galois-theory/06-galois-fundamental-theorem/06-ftgt-x4-minus-2.md
source_hash: "e08005ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^4 - 2$ polinomunun $\mathbb{Q}$ üzerindeki parçalanma cismi, temel teoremin standart testidir. Grubu mertebesi 8 olan dihedral gruptur, bu grubun on alt grubu vardır ve bunlardan dördü normal değildir. Bu kısım on cismin hepsini bulur ve @thm:ftgt-fundamental teoreminin 3. maddesini bu cisimler üzerinde kontrol eder.

## Grup

$\delta = \sqrt[4]{2}$ olsun, yani gerçek pozitif kök. $x^4 - 2$ polinomunun kökleri $\delta, i\delta, -\delta, -i\delta$ sayılarıdır, bu yüzden parçalanma cismi $L = \mathbb{Q}(\delta, i)$ olur. @exr:splf-x4-minus-2 gereğince bu cismin $\mathbb{Q}$ üzerindeki derecesi 8'dir: önce Eisenstein ile $[\mathbb{Q}(\delta) : \mathbb{Q}] = 4$, sonra $i \notin \mathbb{Q}(\delta) \subset \mathbb{R}$. Ayrılabilir bir polinomun parçalanma cismi olduğu için $L$, @thm:ftgt-galois-equiv gereğince $\mathbb{Q}$ üzerinde Galois'dır ve $G = \operatorname{Gal}(L/\mathbb{Q})$ için $\lvert G\rvert = 8$ olur.

Bir otomorfizma $\delta$'yı dört kökten birine, $i$'yi de $\pm i$'ye gönderir. Bu en çok 8 seçim verir, bu yüzden her seçim gerçekleşir. Şunları tanımlayalım:
$$ \sigma : \delta \mapsto i\delta, \ i \mapsto i, \qquad \tau : \delta \mapsto \delta, \ i \mapsto -i . $$
O zaman $\sigma$'nın mertebesi 4'tür. Karmaşık eşlenik alma olan $\tau$'nun mertebesi 2'dir. Üreteçler üzerinde $\tau\sigma\tau(\delta) = \tau\sigma(\delta) = \tau(i\delta) = -i\delta = \sigma^{-1}(\delta)$ olur ve iki taraf da $i$'yi sabit bırakır. Yani $\tau\sigma\tau = \sigma^{-1}$ olur ve $G$, @def:grp-dihedral tanımındaki $D_4$ dihedral grubu olur. Elemanları $0 \le k \le 3$ için $\sigma^k$ ve $\sigma^k\tau$ elemanlarıdır.

Kökler $\mathbb{C}$ içinde bir karenin köşelerinde durur ve $G$ onlara bu karenin simetrileri olarak etki eder (@fig:ftgt-x4-minus-2-square). Çeyrek dönme $\sigma$'dır. Dört yansıma şunlardır: iki eksendeki $\tau$ ve $\sigma^2\tau$, iki köşegendeki $\sigma\tau$ ve $\sigma^3\tau$.

::: figure fig:ftgt-x4-minus-2-square {fig=a5-ftgt-x4-minus-2-square width=0.6}
$x^4 - 2$ polinomunun dört kökü bir karenin köşelerinde. $\sigma$ otomorfizması kareyi çeyrek tur döndürür. Karmaşık eşlenik alma $\tau$ onu gerçek eksene göre, $\sigma^2\tau$ sanal eksene göre, $\sigma\tau$ ve $\sigma^3\tau$ ise köşegenlere göre yansıtır.
:::

Örneğin $\sigma\tau(\delta) = \sigma(\delta) = i\delta$ ve $\sigma\tau(i\delta) = \sigma(-i\delta) = \delta$ olur. Yani $\sigma\tau$, $\delta$ ile $i\delta$'nın yerini değiştirir ve toplamları $(1 + i)\delta$'yı sabit bırakır.

## On cisim

::: proposition prop:ftgt-d4 (Q(∜2, i) cisminin cisimleri) {lean="none: the statement lists the intermediate fields of a concrete extension of Q, a computation Mathlib does not carry out"}
$D_4 = \langle\sigma, \tau\rangle$ grubunun on alt grubu vardır ve $L = \mathbb{Q}(\delta, i)$ cisminin on ara cismi vardır. Bunlar şöyle eşleşir.

| mertebe | alt grup $H$ | cisim $L^H$ | $\mathbb{Q}$ üzerindeki derece | normal |
|---|---|---|---|---|
| 1 | $\{1\}$ | $L$ | 8 | evet |
| 2 | $\langle\sigma^2\rangle$ | $\mathbb{Q}(\sqrt 2, i)$ | 4 | evet |
| 2 | $\langle\tau\rangle$ | $\mathbb{Q}(\delta)$ | 4 | hayır |
| 2 | $\langle\sigma^2\tau\rangle$ | $\mathbb{Q}(i\delta)$ | 4 | hayır |
| 2 | $\langle\sigma\tau\rangle$ | $\mathbb{Q}((1 + i)\delta)$ | 4 | hayır |
| 2 | $\langle\sigma^3\tau\rangle$ | $\mathbb{Q}((1 - i)\delta)$ | 4 | hayır |
| 4 | $\langle\sigma^2, \tau\rangle$ | $\mathbb{Q}(\sqrt 2)$ | 2 | evet |
| 4 | $\langle\sigma\rangle$ | $\mathbb{Q}(i)$ | 2 | evet |
| 4 | $\langle\sigma^2, \sigma\tau\rangle$ | $\mathbb{Q}(i\sqrt 2)$ | 2 | evet |
| 8 | $D_4$ | $\mathbb{Q}$ | 1 | evet |

Son sütun, $H$'nin $D_4$ içinde normal olup olmadığını söyler. @thm:ftgt-fundamental gereğince bu, $L^H$'nin $\mathbb{Q}$ üzerinde Galois olmasıyla aynı şeydir.
:::

::: proof
Önce alt gruplar. Lagrange teoremine göre mertebeleri 1, 2, 4 veya 8'dir. Mertebesi 2 olan her eleman mertebesi 2 olan bir alt grup verir. Bu elemanlar $\sigma^2$ ve dört yansımadır, yani böyle beş alt grup vardır. Mertebesi 4 olan bir alt grup devirli ya da bir Klein dörtlü grubudur. Mertebesi 4 olan tek elemanlar $\sigma$ ve $\sigma^3$'tür, bunlar $\langle\sigma\rangle$ alt grubunu verir. Bir Klein dörtlü grubu, $1$'den ve birbiriyle değişmeli, mertebesi 2 olan üç elemandan oluşur. Bir yansıma, merkezde olan $\sigma^2$ ile ve dik eksendeki yansımayla değişmelidir; mertebesi 2 olan başka hiçbir elemanla değişmeli değildir. Bu yüzden Klein dörtlü grupları $\{1, \sigma^2, \tau, \sigma^2\tau\}$ ve $\{1, \sigma^2, \sigma\tau, \sigma^3\tau\}$ alt gruplarıdır. $\{1\}$ ve $D_4$ ile birlikte on alt grup eder.

Cisimler için, listelenen her cismin $H$ tarafından sabit bırakıldığını ve derecesinin $[G : H]$ olduğunu kontrol etmek yeter. O zaman cisim $L^H$ içinde yer alır ve @thm:ftgt-fundamental gereğince ikisinin de $\mathbb{Q}$ üzerindeki derecesi $[G : H]$'dir. İndeksi 4 olan, mertebesi 2 olan beş alt grubu alalım. $\sigma^2$ üreteci $\delta \mapsto -\delta$ yapar, bu yüzden $\delta^2 = \sqrt 2$'yi ve $i$'yi sabit bırakır. $\mathbb{Q}(\sqrt 2, i)$ cisminin derecesi 4'tür, çünkü $i$ gerçek cisim $\mathbb{Q}(\sqrt 2)$ içinde değildir. $\tau$ yansıması $\delta$'yı, $\sigma^2\tau$ ise $i\delta$'yı sabit bırakır. Yukarıda hesapladığımız gibi $\sigma\tau$, $(1 + i)\delta$'yı sabit bırakır. Aynı biçimde $\sigma^3\tau$, $\delta$ ile $-i\delta$'nın yerini değiştirir ve $(1 - i)\delta$'yı sabit bırakır. $\delta$, $i\delta$, $(1 + i)\delta$, $(1 - i)\delta$ elemanlarının her birinin $G$ altında dört elemanlı bir yörüngesi vardır, bu yüzden @prop:ftgt-orbit-minpoly gereğince derecesi 4'tür. Minimal polinomlar ilk ikisi için $x^4 - 2$, diğerleri için $x^4 + 8$'dir, çünkü $((1 \pm i)\delta)^4 = (\pm 2i)^2 \cdot 2 = -8$.

İndeksi 2 olan, mertebesi 4 olan alt gruplar için: $\sigma$, $i$'yi sabit bırakır; $\sigma^2$ ve $\tau$, $\sqrt 2 = \delta^2$'yi sabit bırakır; $\sigma^2$ ve $\sigma\tau$, $i\sqrt 2 = i\delta^2$'yi sabit bırakır, çünkü $\sigma\tau(\delta^2) = (i\delta)^2 = -\sqrt 2$ ve $\sigma\tau(i) = -i$. $i$, $\sqrt 2$, $i\sqrt 2$ elemanlarının her birinin derecesi 2'dir.

Son olarak normallik. İndeksi 2 olan alt gruplar normaldir, $\{1\}$ ve $D_4$ de öyle. $D_4$'ün merkezi $\langle\sigma^2\rangle$'dir, bu yüzden o da normaldir. $\sigma$ ile eşleme $\sigma\tau\sigma^{-1} = \sigma^2\tau$ ve $\sigma(\sigma\tau)\sigma^{-1} = \sigma^3\tau$ verir, bu yüzden dört yansıma alt grubu normal değildir.
:::

@fig:ftgt-x4-minus-2-lattices içindeki resim iki kafesi gösterir. Alt grup kafesinin on beş ayrıtı, cisim kafesinin on beş ayrıtına dönüşür. Mertebesi 2 olan bir alt grup, mertebesi 4 olan alt gruplardan tam olarak onu içerenlerde yer alır. Örneğin $\langle\tau\rangle$ yalnızca $\langle\sigma^2, \tau\rangle$ içinde yer alır, bu yüzden $\mathbb{Q}(\delta)$ tek bir kuadratik cisim içerir: $\mathbb{Q}(\sqrt 2)$. Buna karşılık $\langle\sigma^2\rangle$, mertebesi 4 olan üç alt grubun hepsinde yer alır, bu yüzden $\mathbb{Q}(\sqrt 2, i)$ üç kuadratik cismin hepsini içerir.

::: figure fig:ftgt-x4-minus-2-lattices {fig=a5-ftgt-x4-minus-2-lattices width=0.98}
$D_4$ grubunun on alt grubu (solda) ve $\mathbb{Q}(\sqrt[4]{2}, i)$ cisminin on cismi (sağda); $\delta = \sqrt[4]{2}$. Her cisim kendi alt grubunun yerinde durur ve ayrıtlar indeksi 2 olan kapsamalardır. Altı normal alt grup ve $\mathbb{Q}$ üzerinde Galois olan altı cisim vurgu renginde çizilmiştir.
:::

## Eşlenik cisimler ve bölüm grupları

Galois olmayan dört cisim, iki eşlenik çift oluşturur. @prop:ftgt-conjugate-fields gereğince $\sigma$, $\langle\tau\rangle$'nun sabit cismini $\sigma\langle\tau\rangle\sigma^{-1} = \langle\sigma^2\tau\rangle$'nun sabit cismine götürür. Gerçekten de $\sigma(\mathbb{Q}(\delta)) = \mathbb{Q}(\sigma(\delta)) = \mathbb{Q}(i\delta)$ olur. Aynı biçimde $\sigma((1 + i)\delta) = (i - 1)\delta = -(1 - i)\delta$ olur, bu yüzden $\sigma$, $\mathbb{Q}((1 + i)\delta)$ cismini $\mathbb{Q}((1 - i)\delta)$ cismine götürür. Bir cisim, ancak ve ancak hiçbir otomorfizma onu oynatmıyorsa Galois'dır ve bu dört cismin her biri oynatılır.

Galois olan alt cisimlerin grupları, @thm:ftgt-fundamental teoreminin 3. maddesi gereğince bölüm gruplarıdır. $E = \mathbb{Q}(\sqrt 2, i)$ için grup şudur:
$$ \operatorname{Gal}(E/\mathbb{Q}) \cong D_4/\langle\sigma^2\rangle \cong V_4 , $$
çünkü $D_4$'ün her elemanının karesi $\langle\sigma^2\rangle$ içindedir. $E$ üzerine kısıtlama, $\sigma$'yı $\sqrt 2 \mapsto -\sqrt 2$, $i \mapsto i$ dönüşümüne, $\tau$'yu ise $\sqrt 2 \mapsto \sqrt 2$, $i \mapsto -i$ dönüşümüne götürür. $\mathbb{Q}(i)$ için $D_4/\langle\sigma\rangle$ bölüm grubunun mertebesi 2'dir ve kısıtlama, $\tau\langle\sigma\rangle$ yan kümesini $\mathbb{Q}(i)$ üzerindeki karmaşık eşlenik almaya götürür.

Derecesi 4 olan cisimlerin kendi alt cisimleri üzerinde de grupları vardır. @prop:ftgt-galois-over-intermediate gereğince, her ara cisim $E$ için $L/E$ Galois'dır ve grubu $\operatorname{Gal}(L/L^H) = H$'dir. Ayrıca $\mathbb{Q}(\delta)$, $\mathbb{Q}(\sqrt 2)$ üzerinde Galois'dır, çünkü $\langle\tau\rangle$, $\langle\sigma^2, \tau\rangle$ içinde indeksi 2 olan bir alt gruptur ve bu yüzden onda normaldir. Demek ki $\mathbb{Q} \subset \mathbb{Q}(\sqrt 2) \subset \mathbb{Q}(\delta)$ gibi Galois genişlemelerden oluşan bir kulenin alttaki cisim üzerinde Galois olması gerekmez: bir alt grubun normal olması geçişken değildir, Galois olmak da değildir.

## Kafes makineyle

@sec:ftgt-worked kısmındaki paket, köklerin permütasyonları olarak verilen bir grup için bütün eşlemeyi hesaplar.

::: algorithm alg:ftgt-lattice-pair (Alt grup ve cisim kafesleri)
1. $S \gets$ $G$'nin bütün alt grupları, @alg:cos-all-subgroups algoritmasıyla
2. $S$ içindeki her $H$ için:
3. | $L^H$ için bir $\beta$ üreteci ve $m_\beta$'yı @alg:ftgt-fixed-generator algoritmasıyla bulun
4. | her $g \in G$ için $gHg^{-1} = H$ ise $H$'yi normal olarak işaretleyin
5. $E \gets$ $S$ içinde aralarında başka alt grup bulunmayan $H \subset H'$ ikilileri
6. cisimlerle birlikte $S$'yi ve $E$'yi döndürün; alt gruplar için yukarı, cisimler için aşağı okunur
:::

```go file=examples/A5/galois/galois.go region=pair
t := Table(G)
subs := subgroups.All(t) // alg:cos-all-subgroups of A3
out := make([]Field, len(subs))
for i, h := range subs {
    H := make([]perm.Perm, len(h))
    for j, k := range h {
        H[j] = G[k]
    }
    gen, m, _, err := FixedGenerator(G, H, roots, Candidates(len(roots)))
    if err != nil {
        return nil, nil, err
    }
    out[i] = Field{H: H, Normal: IsNormal(G, h), Gen: gen, Min: m}
}
return out, subgroups.Hasse(subs), nil
```

$x^4 - 2$ için kökler $\delta, i\delta, -\delta, -i\delta$ diye numaralanırsa üreteçler $\sigma = (0\,1\,2\,3)$ ve $\tau = (1\,3)$ olur. Paketin testleri, aşikâr olmayan dokuz alt grubun minimal polinomlarını kontrol eder. Çoğu tablodakilerdir, ama $\langle\sigma^2\rangle$ için arama $x^4 + 16$ polinomunun kökü olan $\sqrt 2 + i\sqrt 2$'yi, $\langle\sigma\rangle$ için $2i$'yi bulur. Bütün cisim için $(1 + 2i)\delta$'yı bulur. Bunun minimal polinomu şudur:
$$ x^8 + 28x^4 + 2500 . $$
Yani $L = \mathbb{Q}((1 + 2i)\sqrt[4]{2})$ olur. @thm:sepn-primitive-element teoreminin vaat ettiği gibi bu bir ilkel elemandır.

::: check chk:ftgt-x4-minus-2
1. $D_4$'ün hangi elemanı $(1 - i)\delta$'yı sabit bırakır? $(1 - i)\delta$'nın $\mathbb{Q}$ üzerindeki minimal polinomu nedir?
2. $\mathbb{Q}(\sqrt 2)$ üzerinde derecesi 2 olan ara cisimleri listeleyin.
3. $\mathbb{Q}(i\delta)$ neden $\mathbb{Q}$ üzerinde Galois değildir? Onu oynatan bir otomorfizma söyleyin.
:::
