---
title: Kapanış
source: content/D3-graph-theory/04-hamiltonicity/02-ham-closure.md
source_hash: "cb0460f6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Ore teoreminin ispatı, çizge Hamilton çizgesi olmak üzereyken durana kadar ayrıt ekler. Bondy ve Chvátal bunu tersine çevirdi [@bondy1976]: cevabı değiştiremeyecek ayrıtları eklerler ve ortaya çıkan son çizgeye bakarlar.

## Her seferinde bir ayrıt

Kesişme lemması Ore teoreminden fazlasını verir: derece toplamı büyük olan iki köşe arasındaki bir ayrıtın sonucu etkilemediğini söyler.

::: theorem thm:ham-closure (Bondy ve Chvátal) {lean="none: rests on the crossing lemma"}
$G$ çizgesinin $n \ge 3$ köşesi olsun ve $u$ ile $v$, $\deg(u) + \deg(v) \ge n$ olan ve komşu olmayan iki köşe olsun. O zaman $G$, ancak ve ancak $G + uv$ bir Hamilton çizgesi ise bir Hamilton çizgesidir.
:::

::: proof
$G$ bir Hamilton çizgesiyse $G + uv$ de öyledir. Tersine, $C$, $G + uv$ çizgesinin bir Hamilton döngüsü olsun. $C$, $uv$ ayrıtını kullanmıyorsa $G$'nin bir Hamilton döngüsüdür. Aksi hâlde $C - uv$, $G$'nin $u$'dan $v$'ye giden bir Hamilton yoludur ve @lem:ham-crossing, $G$'nin bir Hamilton döngüsünü verir.
:::

Demek ki böyle ayrıtları ekleyebiliriz ve sonra, böyle bir çift kaldığı sürece, yeni derecelerle başka ayrıtlar da ekleyebiliriz.

::: definition def:ham-closure (Kapanış)
$G$'nin $n$ köşesi olsun. Komşu olmayan ve o anki çizgedeki dereceleri için $\deg(u) + \deg(v) \ge n$ olan iki $u$, $v$ köşesi arasına, böyle bir çift kaldığı sürece bir $uv$ ayrıtı ekleyin. Sonuçta elde edilen çizgeye **çizgenin kapanışı** (closure of a graph) denir; $G$'nin kapanışı $\operatorname{cl}(G)$ ile gösterilir.
:::

::: lean def:ham-closure
:::

Tanım, ayrıtların ekleniş sırasının seçimine bağlıdır. Sonraki önerme, sonucun bu seçime bağlı olmadığını gösterir.

::: proposition prop:ham-closure-unique (Kapanış iyi tanımlıdır) {lean="none: Mathlib has no Hamiltonian closure; the proof that it is unique is long"}
Ayrıtlar hangi sırayla eklenirse eklensin aynı $\operatorname{cl}(G)$ çizgesi elde edilir.
:::

::: proof
İki sıra $e_1, \dots, e_r$ ve $f_1, \dots, f_s$ ayrıtlarını eklesin ve son çizgeler $G_1 = G + \{e_1, \dots, e_r\}$ ve $G_2 = G + \{f_1, \dots, f_s\}$ olsun. Her $e_i$ ayrıtının $G_2$'de olduğunu gösteririz. Böyle değilse, $G_2$'de olmayan ilk ayrıt $e_i = uv$ olsun. O zaman $G + \{e_1, \dots, e_{i-1}\}$, $G_2$'nin bir alt çizgesidir. Birinci sıra $uv$'yi eklediği için bu çizgede $\deg(u) + \deg(v) \ge n$ olur. $G_2$'deki dereceler en az bu kadar büyüktür, bu yüzden $u$ ve $v$, $G_2$'de komşu değildir ve derece toplamları en az $n$'dir. O zaman ikinci sıra $uv$'yi ekleyebilirdi, yani durmamış olurdu. Bu bir çelişkidir. Böylece $G_1 \subseteq G_2$ olur ve aynı biçimde $G_2 \subseteq G_1$ olur.
:::

Her adım, @thm:ham-closure teoremindeki koşulu sağlayan bir ayrıt eklediği için teorem bütün zincir boyunca aktarılır.

::: corollary cor:ham-dirac-again (Kapanış ölçütü) {lean="none: rests on thm:ham-closure"}
$n \ge 3$ köşeli bir $G$ çizgesi, ancak ve ancak $\operatorname{cl}(G)$ bir Hamilton çizgesi ise bir Hamilton çizgesidir. Özel olarak, $\operatorname{cl}(G) = K_n$ ise $G$ bir Hamilton çizgesidir.
:::

Ore koşulu altında komşu olmayan her çift hemen eklenebilir, bu yüzden $\operatorname{cl}(G) = K_n$ olur. Ore teoremi ve Dirac teoremi bunun özel durumlarıdır. @fig:ham-closure içindeki resim, ikisinin de uygulanamadığı ama kapanışı yine de tam olan bir çizgeyi gösteriyor.

::: figure fig:ham-closure {fig=d3-ham-closure width=1.0}
7 köşeli bir $G$ çizgesinin kapanışı. Her nokta derecesiyle etiketlenmiştir. (a) 11 ayrıtlı $G$ çizgesi. (b), (c), (d) Her tur, bir önceki çizimde komşu olmayan ve derece toplamı en az 7 olan her çifti renkli olarak ekler. Turlar 3, 4 ve 3 ayrıt ekler ve kapanış $K_7$'dir. Demek ki $G$ bir Hamilton çizgesidir.
:::

## Algoritma

Kapanışı hesaplamak kolaydır. `examples/D3/hamilton` içindeki `Closure` fonksiyonu tanımı izler.

::: algorithm alg:ham-closure (Kapanış)
1. $G$'yi kopyalayın
2. tekrarlayın: komşu olmayan her $u, v$ çifti için $\deg(u) + \deg(v) \ge n$ ise $uv$ ayrıtını ekleyin
3. hiç ayrıt eklemeyen bir turdan sonra durun ve çizgeyi döndürün
:::

```go file=examples/D3/hamilton/hamilton.go region=closure
n := g.N()
c := graphs.New(n)
for _, e := range g.Edges() {
    _ = c.AddEdge(e[0], e[1])
}
for added := true; added; {
    added = false
    for u := 0; u < n; u++ {
        for v := u + 1; v < n; v++ {
            if !c.HasEdge(u, v) && c.Degree(u)+c.Degree(v) >= n {
                _ = c.AddEdge(u, v)
                added = true
            }
        }
    }
}
return c
```

Bir tur $n^2$ ile orantılı zaman alır ve sonuncusu dışındaki her tur bir ayrıt ekler, bu yüzden toplam süre en çok $n^4$ ile orantılıdır. Test, @cor:ham-dirac-again sonucunu en çok 10 köşeli 2000 rastgele çizgede kontrol eder: @sec:ham-algorithms kısmındaki kesin arama, ancak ve ancak $\operatorname{cl}(G)$'de bir Hamilton döngüsü buluyorsa $G$'de bir Hamilton döngüsü bulur.

## Chvátal koşulu

Ore koşulu köşe çiftlerine bakar. Chvátal, yalnızca derece listesine bakan bir koşul buldu [@chvatal1972b]. $G$'nin derecelerini $d_1 \le d_2 \le \dots \le d_n$ diye sıralayın.

::: theorem thm:ham-chvatal-degree (Chvátal teoremi) {lean="none: rests on the closure theorem and a long count of degrees"}
$G$'nin $n \ge 3$ köşesi ve $d_1 \le \dots \le d_n$ dereceleri olsun. $1 \le i < n/2$ olan her $i$ için şunun sağlandığını varsayın:
$$ d_i \le i \implies d_{n-i} \ge n - i . $$
O zaman $G$ bir Hamilton çizgesidir.
:::

::: proof
$H = \operatorname{cl}(G)$ çizgesinin tam olduğunu gösteririz. İlk olarak, $G$'nin yalıtılmış köşesi yoktur. $d_1 = 0$ ise $i = 1$ için koşul $d_{n-1} \ge n - 1$ verir, yani iki köşe öbür bütün köşelere, yalıtılmış köşeye de komşudur. Bu olanaksızdır.

$H$'nin tam olmadığını varsayalım. $H$'de komşu olmayan köşe çiftleri arasından, $\deg_H(u) + \deg_H(v)$ olabildiğince büyük ve $\deg_H(u) \le \deg_H(v)$ olacak biçimde bir $u, v$ çifti seçin. $H$ kapalı olduğu için $\deg_H(u) + \deg_H(v) \le n - 1$ olur. $i = \deg_H(u)$ olsun. O zaman $1 \le i \le (n - 1)/2 < n/2$ olur.

$v$'ye komşu olmayan her $w \ne v$ köşesi için, çiftin seçimi gereğince $\deg_H(w) \le \deg_H(u) = i$ olur. Böyle $n - 1 - \deg_H(v) \ge i$ köşe vardır. Yani en az $i$ köşenin $H$'deki derecesi en çok $i$'dir; $G \subseteq H$ olduğu için $G$'deki dereceleri de en çok $i$'dir. Bu $d_i \le i$ verir ve koşul $d_{n-i} \ge n - i$ verir.

Aynı biçimde, $u$'ya komşu olmayan her $w \ne u$ köşesi için $\deg_H(w) \le \deg_H(v) \le n - 1 - i$ olur. Böyle $n - 1 - i$ köşe vardır. Derecesi $i \le n - 1 - i$ olan $u$ ile birlikte, en az $n - i$ köşenin $H$'deki, dolayısıyla $G$'deki derecesi en çok $n - 1 - i$'dir. Bu $d_{n-i} \le n - 1 - i$ verir, bu da bir çelişkidir. Demek ki $H = K_n$ olur ve @cor:ham-dirac-again ispatı tamamlar.
:::

@fig:ham-degree-sequence içindeki resim, koşulu derecelerin bir grafiğinden okuyor. $d = i$ basamaklı çizgisinin üzerine çıkmayan bir $i$ sütununun bir eşi olmalıdır: $n - i$ sütunu $n - i$ yüksekliğine ulaşmalıdır.

::: figure fig:ham-degree-sequence {fig=d3-ham-degree-sequence width=0.7}
10 köşeli bir çizgenin $2, 3, 3, 4, 6, 6, 7, 7, 8, 8$ dereceleri. $3$ ve $4$ sütunları kesikli basamaklı çizginin üzerine çıkmaz, bu yüzden $7$ ve $6$ sütunları $7$ ve $6$ yüksekliklerine ulaşmalıdır ve ulaşıyorlar. Bu derecelere sahip her çizge bir Hamilton çizgesidir. Ore koşulu bunların her biri için bozulur: derecesi 2 olan köşe 7 köşeye komşu değildir ve bunlardan en az birinin derecesi en çok 7'dir.
:::

`Chvatal` fonksiyonu koşulu, sıralama nedeniyle $n \log n$ ile orantılı zamanda test eder.

```go file=examples/D3/hamilton/hamilton.go region=chvatal
d := g.Degrees()
slices.Sort(d)
n := len(d)
for i := 1; 2*i < n; i++ {
    if d[i-1] <= i && d[n-i-1] < n-i {
        return false
    }
}
return true
```

Test, `Chvatal` testini geçen her çizgenin kapanışının tam olduğunu doğrular. Karşıtı doğru değildir. @fig:ham-closure içindeki çizgenin dereceleri $2, 3, 3, 3, 3, 4, 4$'tür. $i = 3$ için $d_3 = 3$ ve $d_4 = 3 < 4$ olduğundan Chvátal koşulu bozulur, ama kapanış tamdır.

Chvátal koşulu, türünün en iyisidir. Bir dizi bu koşulu sağlamıyorsa, dereceleri terim terim en az bu dizi kadar büyük olan ve Hamilton çizgesi olmayan bir çizge vardır [@chvatal1972b]. Pósa'nın daha eski bir koşulu [@posa1962] özel bir durumdur.

::: corollary cor:ham-posa (Pósa teoremi) {lean="none: rests on Chvátal's theorem"}
$G$'nin $n \ge 3$ köşesi olsun. $1 \le k < (n - 1)/2$ olan her $k$ için derecesi en çok $k$ olan köşelerin sayısı $k$'den az olsun ve derecesi en çok $(n - 1)/2$ olan köşelerin sayısı en çok $(n - 1)/2$ olsun. O zaman $G$ bir Hamilton çizgesidir.
:::

@exr:ham-posa alıştırması bu sonucu @thm:ham-chvatal-degree teoreminden çıkarır.

::: check chk:ham-closure
1. $P_4$ yolunun ve $C_5$ döngüsünün kapanışını hesaplayın.
2. $G$, bir ayrıtı çıkarılmış $K_{3,3}$ olsun. $\operatorname{cl}(G)$ çizgesini hesaplayın.
3. $2, 2, 4, 4, 4, 4$ dizisi Chvátal koşulunu sağlıyor mu? $3, 3, 3, 3, 3, 3, 3, 3$ dizisi sağlıyor mu?
:::
