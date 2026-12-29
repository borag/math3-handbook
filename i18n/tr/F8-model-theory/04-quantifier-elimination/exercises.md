---
title: Alıştırmalar
source: content/F8-model-theory/04-quantifier-elimination/exercises.md
source_hash: "91bfc18e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:qelm-between {level=1}
$\operatorname{DLO}$'da niceleyicileri eleyin ve iki yönü de ispatlayın.

1. $\exists x \, (x < a \wedge b < x)$
2. $\exists x \, (x < a \wedge x < b \wedge c < x \wedge \neg x = d)$
:::

::: exercise exr:qelm-two-points {level=1}
1. $T_\infty$ modülünde $\exists x \, (\neg x = a \wedge \neg x = b)$'den niceleyiciyi eleyin.
2. Aynısını tam olarak iki elemanlı kümelerin teorisi modülünde yapın.
:::

::: exercise exr:qelm-binary-space {level=1}
$V$, $\mathbb{F}_2$ üzerinde sonsuz bir vektör uzayı ve $v \in V$ olsun. $V$'nin $\{v\}$ üzerinde tanımlanabilen bütün alt kümelerini listeleyin. Kaç tane vardır?
:::

::: exercise exr:qelm-three-x {level=1}
$\exists x \, (a < 3x \wedge 3x < b)$'yi $\mathbb{Z}$ içinde, $a$'nın $3$ modülünde kalanına göre durumlara ayırarak çözün. Sonucu $\mathcal{L}_{\mathbb{Z}}$'nin niceleyicisiz bir formülü olarak yazın.
:::

::: exercise exr:qelm-integer-order {level=2}
1. $\operatorname{Th}(\mathbb{Z}, <)$'de niceleyici eleme olmadığını gösterin.
2. $S(x) = x + 1$ ve onun tersi $S^{-1}$ için fonksiyon sembolleri ekleyin. $(\mathbb{Z}, <, S, S^{-1})$ teorisinde niceleyici eleme olduğunu gösterin.
:::

::: exercise exr:qelm-first-element {level=2}
$T$, ilk elemanı olan ve son elemanı olmayan yoğun doğrusal sıralamaların $\{<\}$ dilindeki teorisi olsun. $T$'de niceleyici eleme olmadığını gösterin. Bir sembolü daha olan ve içinde niceleyici eleme olan bir dil bulun.
:::

::: exercise exr:qelm-divisible {level=2}
$T$, burulmasız bölünebilir $G \neq 0$ değişmeli gruplarının $\{+, -, 0\}$ dilindeki teorisi olsun. $T$'de niceleyici eleme olduğunu gösterin. $T$'nin, burulmasız değişmeli grupların teorisinin model eşlikçisi olduğunu gösterin.
:::

::: exercise exr:qelm-even {level=2}
$(\mathbb{Z}, +, <, 0, 1)$ içinde çift sayıların kümesini, parametrelerle bile, hiçbir niceleyicisiz formülün tanımlamadığını gösterin.
:::

::: exercise exr:qelm-inductive {level=2}
Model tam bir teorinin tümevarımsal olduğunu gösterin. Model tam olmayan, tümevarımsal bir teori verin.
:::

::: exercise exr:qelm-not-model-complete {level=2}
Model tam olmayan, tam bir teori verin. İpucu: $\mathbb{Z}$'yi çift sayılarla karşılaştırın.
:::

::: exercise exr:qelm-fields {level=2}
Cisimler teorisi için varlıksal kapalı olan bir cismin cebirsel kapalı olduğunu gösterin.
:::

::: exercise exr:qelm-frobenius {level=2}
1. $x, y \geq 0$ tam sayılarıyla $4x + 7y$ olmayan en büyük sayıyı eleme yoluyla bulun.
2. Aynısını, ortak asal çarpanı olmayan $a, b \geq 2$ ile $ax + by$ için yapın.
:::

::: exercise exr:qelm-equivalence {level=2}
1. $T$, hepsi sonsuz olan sonsuz sayıda sınıfı bulunan bir $E$ denklik bağıntısının teorisi olsun. $T$'de niceleyici eleme olduğunu ve $T$'nin tam olduğunu gösterin.
2. Şimdi her sınıfın tam olarak iki elemanı olsun. $\exists x \, (E(x, a) \wedge \neg x = a \wedge \neg x = b)$'den niceleyiciyi eleyin.
:::

::: exercise exr:qelm-no-product {level=3}
$\{+, -, 0, <\}$'nin hiçbir parametreli formülünün $\mathbb{R}$'de çarpmayı tanımlamadığını gösterin. İpucu: böyle bir formül $y = x^2$ parabolünü tanımlardı. Parabolün, sonlu sayıda doğrunun hiçbiri üzerinde olmayan bir noktasına bakın.
:::

::: exercise exr:qelm-dense-codense {level=3}
$T$, uç noktasız ve bir tekli $P$ yüklemi olan, farklı iki nokta arasında her zaman $P$ içinde bir nokta ve $P$ dışında bir nokta bulunan yoğun doğrusal sıralamaların teorisi olsun.

1. Sayılabilir bir model verin. $T$'de niceleyici eleme olduğunu ve $T$'nin tam olduğunu gösterin.
2. $T$'nin, bir tekli yüklemi olan doğrusal sıralamaların teorisinin model eşlikçisi olduğunu gösterin.
:::

::: exercise exr:qelm-steps {level=3}
$\varphi$, @alg:qelm-cooper algoritmasının 1. adımından sonraki, $x$ içeren $n$ atomik formülü olan bir formül olsun. $x$'in katsayılarının mutlak değeri en çok $A$'dır ve $D_m$ formüllerindeki bütün $m$'ler en çok $M$'dir; burada $A, M \geq 1$'dir.

1. $\Delta \leq (AM)^n$ olduğunu gösterin. 5. adım en çok kaç formülü birleştirir?
2. $\varphi$, ilk $n$ asalla $y_1 < p_1 x \wedge \dots \wedge y_n < p_n x$ olsun. $\Delta$'yı bulun. $\exists x \, \varphi$'nin kısa bir niceleyicisiz biçimi nedir?
3. $\Delta$ için $n$'ye bağlı olmayan bir sınır bulun.
:::

::: exercise exr:qelm-groups {level=4}
$G$ varlıksal kapalı bir grup ve $\chi(x, y)$, $\forall z \, (zx = xz \to zy = yz)$ formülü olsun.

1. $\psi(x)$, en az bir $K$ grubundaki en az bir sıralının sağladığı, parametresiz ve niceleyicisiz bir formül olsun. $G$ içindeki bir sıralının onu sağladığını gösterin. İpucu: $G \times K$. $G$'nin her sonlu grubun bir kopyasını içerdiği sonucunu çıkarın.
2. Kompaktlıkla, $G$'nin, $\chi(a, c)$ doğru olan ve $c$'nin $a$'nın bir kuvveti olmadığı $a \neq 1$ ve $c$ elemanlarını içeren bir $G'$ elemanter genişlemesi olduğunu gösterin.
3. $G'$ herhangi bir grup, $a \neq 1$ olsun ve $c$, $a$'nın bir kuvveti olmasın. $H$, $G'$ kümesinin bütün permütasyonlarının grubu olsun ve $g \in G'$'nü $x \mapsto gx$ dönüşümüyle özdeşleştirin. $a$ ile değişmeli olan ve $c$ ile değişmeli olmayan bir $t \in H$ elemanı bulun. İpucu: yalnızca $a$'nın kuvvetlerini yerinden oynatın.
4. $G$'nin teorisinin model tam olmadığını gösterin.
:::

::: exercise exr:qelm-three-coins {level=2 compute=true}
`presburger` paketini kullanın. Hangi $c \geq 0$ tam sayıları için $6x + 10y + 15z = c$'nin $x, y, z \geq 0$ tam sayılarıyla bir çözümü vardır? Program, listesinin tam olduğunu da ispatlasın. Sonra eksik olan en büyük sayıyı elle kontrol edin.
:::

::: exercise exr:qelm-lean {level=2 lean=true}
$X$ sonsuz bir tip olsun. Sonsuz kümelerde bir niceleyicinin elenmesinin iki durumunu Lean'de ispatlayın: `s : Finset X` için `∃ x, x = a ∧ ∀ b ∈ s, x ≠ b` önermesi `a ∉ s`'ye denktir ve `∃ x, ∀ b ∈ s, x ≠ b` doğrudur.
:::

## Konuşalım

- Arkadaşınız şöyle diyor: “Niceleyicilerin elenmesi bir teoriyi karar verilebilir yapar.” Hangi iki şey eksiktir? @prop:qelm-every-theory önermesine bakın.
- *Öğretin.* @fig:qelm-opening içindeki yüzeyi çizin ve bir arkadaşınıza “bir $x$ vardır”ın neden bir gölge olduğunu açıklayın.
- Proje: $\operatorname{DOAG}$ için bir program yazın. $t + 1, \dots, t + \Delta$ sayılarının yerini ne alır?
