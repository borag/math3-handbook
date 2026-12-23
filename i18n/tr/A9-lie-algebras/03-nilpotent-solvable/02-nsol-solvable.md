---
title: "Çözülebilir Lie cebirleri"
source: content/A9-lie-algebras/03-nilpotent-solvable/02-nsol-solvable.md
source_hash: "1ee979e2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $L$ Lie cebirinin $A$ ve $B$ alt uzayları için $[A, B]$, $a \in A$ ve $b \in B$ olan $[a, b]$ parantezlerinin gerdiği uzaydır. Demek ki $[L, L]$, Bölüm 1'deki türetilmiş cebirdir. $I$ ve $J$, $L$'nin idealleri ise $[I, J]$ bir idealdir. Gerçekten, $x \in L$, $a \in I$ ve $b \in J$ için Jacobi özdeşliği $[x, [a, b]] = [[x, a], b] + [a, [x, b]]$ verir ve iki terim de $[I, J]$'nin içindedir.

::: definition def:nsol-derived-series (Bir Lie cebirinin türetilmiş serisi)
$L$ bir Lie cebiri olsun. $L^{(0)} = L$ ve $i \ge 0$ için $L^{(i+1)} = [L^{(i)}, L^{(i)}]$ alın. $L = L^{(0)} \supseteq L^{(1)} \supseteq L^{(2)} \supseteq \dots$ zincirine, $L$ için, **Lie cebirinin türetilmiş serisi** (derived series of a Lie algebra) denir.
:::

::: lean def:nsol-derived-series
:::

Yukarıdaki gözlem ve $i$ üzerinden tümevarım gereğince her $L^{(i)}$, $L$'nin bir idealidir. Zincir aşağı iner, çünkü $L^{(1)} \subseteq L$'dir ve $L^{(i)} \subseteq L^{(i-1)}$ ise $L^{(i+1)} = [L^{(i)}, L^{(i)}] \subseteq [L^{(i-1)}, L^{(i-1)}] = L^{(i)}$ olur. Ayrıca, $j$ üzerinden tümevarımla, bütün $i$ ve $j$ için $(L^{(i)})^{(j)} = L^{(i + j)}$ olur. Bu seri, bir grubun A3'teki türetilmiş serisini kopyalar (@def:solv-derived-series). @fig:nsol-derived-b3 içindeki resim, $\mathfrak{b}_3$'ün @ex:nsol-b3-derived örneğindeki serisini, her terimi oluşturan parantezlerle birlikte gösterir.

::: figure fig:nsol-derived-b3 {fig=a9-nsol-derived-b3 width=0.9}
$\mathfrak{b}_3$'ün boyutları $6$, $3$, $1$ ve $0$ olan türetilmiş serisi. Her satır bir terimin bir tabanını, her vektör için bir kutu olmak üzere listeler. Oklar, sonraki terimin tabanını veren parantezleri söyler: $[E_{11}, E_{12}] = E_{12}$, $[E_{22}, E_{23}] = E_{23}$ ve $[E_{12}, E_{23}] = E_{13}$.
:::

::: definition def:nsol-solvable (Çözülebilir Lie cebiri)
Bir $L$ Lie cebirine, bir $n \ge 0$ için $L^{(n)} = 0$ ise **çözülebilir Lie cebiri** (solvable Lie algebra) denir.
:::

::: lean def:nsol-solvable
:::

A3'te bir grup, çarpanları değişmeli olan bir subnormal serisi varsa çözülebilirdir (@def:solv-solvable) ve @prop:solv-derived-criterion bunu türetilmiş seriye bağlar. Aynısı burada da geçerlidir: $L$ ancak ve ancak, her biri bir öncekinin ideali olan ve $[L_i, L_i] \subseteq L_{i+1}$ koşulunu sağlayan bir $L = L_0 \supseteq \dots \supseteq L_n = 0$ alt cebirler zinciri varsa çözülebilirdir. Gerçekten, tümevarımla $L^{(i)} \subseteq L_i$ olur ve türetilmiş seri böyle bir zincirdir.

::: example ex:nsol-solvable-examples (Çözülebilir olanlar ve olmayanlar)
1. Değişmeli bir Lie cebiri için $L^{(1)} = 0$'dır, dolayısıyla cebir çözülebilirdir.
2. $\mathfrak{b}_n$'de, @sec:nsol-opening kısmının gösterdiği gibi, her parantezde köşegenler birbirini götürür, dolayısıyla $L^{(1)} \subseteq N_1$'dir. Düzey kuralı gereğince $L^{(i)} \subseteq N_a$ ise $L^{(i+1)} \subseteq N_{2a}$ olur. Demek ki $i \ge 1$ için $L^{(i)} \subseteq N_{2^{i-1}}$'dir ve $a \ge n$ olur olmaz $N_a = 0$'dır. Demek ki $\mathfrak{b}_n$ çözülebilirdir, alt cebiri $\mathfrak{n}_n$ de öyledir.
3. Bölüm 1, tabanı $x, y$ olan ve $[x, y] = y$ koşulunu sağlayan $2$ boyutlu Lie cebirini buldu. Burada $L^{(1)} = k y$ ve $L^{(2)} = [ky, ky] = 0$'dır, dolayısıyla $L$ çözülebilirdir.
4. $k$'nin karakteristiği $2$'den farklı olsun. $\mathfrak{sl}_2$'de $[h, e] = 2e$, $[h, f] = -2f$ ve $[e, f] = h$'dir, dolayısıyla $[\mathfrak{sl}_2, \mathfrak{sl}_2]$; $e$, $f$ ve $h$'yi içerir. Böylece her $i$ için $L^{(i)} = \mathfrak{sl}_2$ olur ve $\mathfrak{sl}_2$ çözülebilir değildir.
5. Bölüm 1 gereğince $[\mathfrak{gl}_2, \mathfrak{gl}_2] = \mathfrak{sl}_2$'dir. Demek ki $\mathfrak{gl}_2$'nin türetilmiş serisi $\mathfrak{gl}_2, \mathfrak{sl}_2, \mathfrak{sl}_2, \dots$'dir ve karakteristik $2$ değilken $\mathfrak{gl}_2$ çözülebilir değildir.
:::

Parantez çift doğrusaldır, dolayısıyla $[A, A]$'yı, $A$'nın taban vektörlerinin parantezleri gerer.

::: algorithm alg:nsol-derived-series (Matrislerden oluşan bir Lie cebirinin türetilmiş serisi)
Girdi: gerdikleri $L$ uzayı bir Lie cebiri olan, $\mathfrak{gl}_n(\mathbb{Q})$'daki $x_1, \dots, x_m$ matrisleri. Çıktı: $0$ olan ya da kendinden önceki terime eşit olan ilk terime kadar $L^{(0)}, L^{(1)}, \dots$'in boyutları.

1. Uzunluğu $n^2$ olan vektörler olarak okunan $x_j$'lere satır indirgeme uygulayın ve $L$'nin bir $B$ tabanını saklayın.
2. $B$, $L^{(i)}$'nin bir tabanı olmak üzere, $B$'deki bütün $b, b'$ ikilileri için $[b, b']$ parantezlerini oluşturun ve bunları satır indirgemeyle $[L^{(i)}, L^{(i)}]$'nin bir $B'$ tabanına indirgeyin.
3. $|B'|$ sayısını kaydedin. $B'$ boşsa ya da $|B'| = |B|$ ise durun. Değilse $B$'nin yerine $B'$ koyun ve adım 2'ye gidin.
:::

Adım 3'te boyutların eşit olması terimlerin eşit olması demektir, çünkü $L^{(i+1)} \subseteq L^{(i)}$'dir. O zaman seri sıfırdan farklı bir terimde kalır ve $L$ çözülebilir değildir.

```go file=examples/A9/series/series.go region=derived-series
cur := Basis(ls)
dims := []int{len(cur)}
for len(cur) > 0 {
    next := BracketSpace(cur, cur) // L^(i+1) = [L^(i), L^(i)]
    dims = append(dims, len(next))
    if len(next) == len(cur) {
        break // L^(i+1) = L^(i)
    }
    cur = next
}
```

Testler onu $n = 2, \dots, 6$ için $\mathfrak{b}_n$ üzerinde ve $\mathfrak{sl}_2$ üzerinde çalıştırır.

Sıradaki sonuç A3, @thm:solv-closure teoremini izler.

::: proposition prop:nsol-solvable-closed (Alt cebirler, bölüm cebirleri ve genişlemeler)
$L$ bir Lie cebiri olsun.

1. $L$ çözülebilirse $L$'nin her alt cebiri çözülebilirdir.
2. $L$ çözülebilirse ve $\varphi \colon L \to M$ bir Lie cebiri homomorfizması ise $\varphi(L)$ çözülebilirdir. Özel olarak her $L/I$ bölüm cebiri çözülebilirdir.
3. $I$, $L$'nin bir ideali ise ve hem $I$ hem $L/I$ çözülebilirse $L$ çözülebilirdir.
4. $I$ ve $J$, $L$'nin çözülebilir idealleri ise $I + J$, $L$'nin çözülebilir bir idealidir.
:::

::: proof
1. $K$ bir alt cebir olsun. O zaman $K^{(0)} \subseteq L^{(0)}$'dır ve $K^{(i)} \subseteq L^{(i)}$ ise $K^{(i+1)} \subseteq [L^{(i)}, L^{(i)}] = L^{(i+1)}$ olur. Demek ki $K^{(n)} \subseteq L^{(n)} = 0$ olur.
2. $\varphi[a, b] = [\varphi a, \varphi b]$ ve $\varphi$ doğrusal olduğundan $A$ ve $B$ alt uzayları için $\varphi([A, B]) = [\varphi A, \varphi B]$ olur. Tümevarımla $\varphi(L)^{(i)} = \varphi(L^{(i)})$ olur ve bu, $i = n$ için $0$'dır. $L/I$ bölüm cebiri, $x \mapsto x + I$ dönüşümünün görüntüsüdür.
3. $\pi \colon L \to L/I$ bölüm dönüşümü olsun ve $(L/I)^{(n)} = 0$ ve $I^{(m)} = 0$ olsun. 2\. madde gereğince $\pi(L^{(n)}) = (L/I)^{(n)} = 0$'dır, dolayısıyla $L^{(n)} \subseteq I$ olur. $I$'nın $L^{(n)}$ alt cebiri için 1. madde gereğince $L^{(n + m)} = (L^{(n)})^{(m)} \subseteq I^{(m)} = 0$ olur.
4. $I + J$ toplamı bir idealdir, çünkü $[x, a + b] = [x, a] + [x, b]$'dir. Bölüm 1'deki izomorfizma teoremleri gereğince $(I + J)/J$, $I/(I \cap J)$'ye izomorftur ve bu, 2. madde gereğince çözülebilirdir. Ayrıca $J$, $I + J$'nin çözülebilir bir idealidir. Demek ki 3. madde gereğince $I + J$ çözülebilirdir.
:::

::: lean prop:nsol-solvable-closed
:::

::: pitfall
4\. madde idealler ister. $\mathfrak{sl}_2$'de $k e$ ve $k f$ doğruları değişmeli alt cebirlerdir, dolayısıyla ikisi de çözülebilirdir. Ama $e$ ve $f$'yi içeren bir alt cebir $h = [e, f]$'yi de içerir, dolayısıyla iki doğruyu da içeren en küçük alt cebir $\mathfrak{sl}_2$'dir ve bu, çözülebilir değildir.
:::

::: proposition prop:nsol-radical (Radikal)
$L$ sonlu boyutlu bir Lie cebiri olsun. O zaman $L$'nin, $L$'nin her çözülebilir idealini içeren bir ve yalnız bir çözülebilir ideali vardır.
:::

::: proof
$0$ ideali çözülebilirdir, dolayısıyla çözülebilir idealler vardır. $L$ sonlu boyutlu olduğundan boyutu en büyük olan bir çözülebilir $R$ ideali seçebiliriz. $S$ herhangi bir çözülebilir ideal olsun. @prop:nsol-solvable-closed önermesinin 4. maddesi gereğince $R + S$ çözülebilir bir idealdir. $R$'yi içerir ve boyutu en çok $\dim R$'dir, dolayısıyla $R + S = R$ ve $S \subseteq R$ olur. $R'$ aynı özelliği taşıyorsa $R \subseteq R'$ ve $R' \subseteq R$ olur.
:::

::: lean prop:nsol-radical
:::

::: definition def:nsol-radical (Bir Lie cebirinin radikali)
@prop:nsol-radical önermesindeki ideale, $L$ için, **Lie cebirinin radikali** (radical of a Lie algebra) denir ve bu ideal $\operatorname{Rad} L$ ile gösterilir.
:::

::: lean def:nsol-radical
:::

$L$ çözülebilirse, $\mathfrak{b}_n$'de olduğu gibi, $\operatorname{Rad} L = L$'dir. $k$'nin karakteristiği $2$'den farklı olsun. Bölüm 1, $\mathfrak{sl}_2$'nin ideallerinin yalnızca $0$ ve $\mathfrak{sl}_2$ olduğunu gösterir. İkincisi çözülebilir değildir, dolayısıyla $\operatorname{Rad} \mathfrak{sl}_2 = 0$'dır.

::: check chk:nsol-solvable
1. Tabanı $x, y$ olan ve $[x, y] = y$ koşulunu sağlayan Lie cebirinde $k x$ doğrusu bir ideal midir? $k y$ bir ideal midir?
2. $L$ çözülebilir ve $I$ bir ideal olsun. $I$'nın çözülebilir olduğunu @prop:nsol-solvable-closed önermesinin hangi maddesi gösterir?
3. $\operatorname{Rad} \mathfrak{b}_2$ ve $\operatorname{Rad} \mathfrak{n}_3$'ü bulun.
:::
