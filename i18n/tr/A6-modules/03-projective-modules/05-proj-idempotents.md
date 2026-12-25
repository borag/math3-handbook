---
title: İdempotent matrisler
source: content/A6-modules/03-projective-modules/05-proj-idempotents.md
source_hash: "6521bcbb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Projektif modüller matris olarak

Sonlu üreteçli bir projektif modül, bir $R^n$ modülünün direkt toplam terimidir. Bir direkt toplam terimi da idempotent bir endomorfizmanın görüntüsüdür. Herhangi bir halka üzerinde $R^n$ elemanlarını satır olarak yazın. Bölüm 1'e göre (@thm:lmod-end-free ve @sec:lmod-free), $R^n$ üzerindeki endomorfizmalar $a \in M_n(R)$ için $u \mapsto ua$ dönüşümleridir. Önce $u \mapsto ua$, sonra $u \mapsto ub$ uygulanınca bileşke $u \mapsto uab$ olur. Bu yüzden $u \mapsto ue$ endomorfizması, ancak ve ancak $M_n(R)$ içinde $e^2 = e$ ise idempotenttir.

::: theorem thm:proj-idempotent (Projektif modüller ve idempotent matrisler) {lean="none: this library has not stated parts 1 and 3 yet"}
$R$ bir halka olsun.

1. Bir sol $R$-modül $P$, ancak ve ancak bir $n$ ve bir idempotent $e \in M_n(R)$ için $P \cong R^n e = \{ue : u \in R^n\}$ ise sonlu üreteçli ve projektiftir.
2. İdempotent bir $e \in M_n(R)$ için $R^n = R^n e \oplus R^n(1 - e)$.
3. $e \in M_n(R)$ idempotent ise ve tersinir bir $g \in M_n(R)$ için $f = g^{-1}eg$ ise, $f$ idempotenttir ve $R^n f \cong R^n e$.
:::

::: proof
1. $P$, $n$ elemanla üretiliyorsa ve projektifse, @thm:proj-equivalent içindeki biçim 4, $R^n$ üzerinde, görüntüsü $P$'ye izomorf olan idempotent bir endomorfizma verir. Bu endomorfizma, $e^2 = e$ olacak şekilde $u \mapsto ue$ dönüşümüdür. Tersine, $R^n e$ modülü $e$'nin satırlarıyla üretilir ve madde 2 gereğince $R^n$'nin direkt toplam terimidir, dolayısıyla projektiftir.

2. Bu, $u \mapsto ue$ idempotenti için @thm:lmod-summands-idempotents teoremidir.

3. $f^2 = g^{-1}e^2g = f$. $x \mapsto xg$ dönüşümü $R^n e$ modülünü $R^n f$ modülüne gönderir, çünkü $ueg = ugf$. $x \mapsto xg^{-1}$ dönüşümü de $R^n f$ modülünü aynı biçimde $R^n e$ modülüne geri gönderir. İki dönüşüm birbirinin tersidir ve $R$-doğrusaldır.
:::

Değişmeli bir halka üzerinde sütunları da kullanabiliriz. O zaman $eR^n = \{ev : v \in R^n\}$, $v \mapsto ev$ idempotentinin görüntüsüdür ve teorem $R^n e$ yerine $eR^n$ ile geçerlidir. @sec:proj-ideal içindeki $I$ ideali için, @eq:proj-ideal-idempotent içindeki $e$ matrisi $eR^2 = \varphi(I) \cong I$ eşitliğini sağlar.

Madde 3'ün karşıtı geçerli değildir. $f = g^{-1}eg$ ise $x \mapsto xg$ dönüşümü $R^n(1 - e)$ modülünü de $R^n(1 - f)$ üzerine gönderir. Bu yüzden eşlenik idempotentlerin görüntüleri izomorftur ve tümleyenleri de izomorftur. Görüntüleri izomorf olup tümleyenleri izomorf olmayan iki idempotent eşlenik değildir. @sec:proj-stably-free, küre üzerindeki polinom fonksiyonların $R$ halkası için $M_3(R)$ içinde böyle bir çift bulur. Tersine, hem $R^n e \cong R^n f$ hem de $R^n(1 - e) \cong R^n(1 - f)$ ise $e$ ve $f$ eşleniktir (@exr:proj-conjugate).

## Bir cisim üzerinde iz ve rank

::: proposition prop:proj-trace-rank (Bir idempotentin izi)
$k$ bir cisim olsun ve $e \in M_n(k)$, rankı $r$ olan idempotent bir matris olsun. O zaman $e$, köşegeninde $r$ tane $1$ bulunan $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$ matrisine eşleniktir ve $k$ içinde $\operatorname{tr} e = r \cdot 1$ olur. $M_n(k)$ içindeki iki idempotent, ancak ve ancak aynı ranka sahipse eşleniktir.
:::

::: proof
Sütunlar üzerinde işlem yapın. Sütunlar için @thm:proj-idempotent içindeki madde 2 gereğince $k^n = ek^n \oplus (1 - e)k^n$ ve $(1 - e)k^n = \ker e$. $ek^n$ üzerinde $e$ dönüşümü birimdir, çünkü $e(ev) = ev$. $\ker e$ üzerinde ise $0$'dır. $ek^n$ için $r$ vektörden oluşan bir taban alın ve ardından $\ker e$ için bir taban ekleyin. Bu tabanda $e$'nin matrisi $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$ olur. İz eşleme altında değişmez, bu yüzden $\operatorname{tr} e = r \cdot 1$. Rankı $r$ olan iki idempotent aynı köşegen matrise eşleniktir, dolayısıyla birbirlerine de eşleniktir. Eşlenik matrisler aynı ranka sahiptir.
:::

::: lean prop:proj-trace-rank
:::

@fig:proj-idempotent içindeki resim, ispattaki ayrışımı $e = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ için gösterir. $(1, 0)$, $(1, -1)$ tabanında matrisi $\operatorname{diag}(1, 0)$ olur, izi $1$ ve rankı $1$'dir. Karakteristik $p$ olduğunda iz, rankı yalnızca $p$ modülünde verir: $\mathbb{F}_2$ üzerinde $M_2(\mathbb{F}_2)$ içindeki birim matrisin izi $0$, rankı $2$'dir.

::: figure fig:proj-idempotent {fig=a6-proj-idempotent width=0.85}
$e = \begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ idempotenti $k^2$ uzayını, çekirdeği olan $(1, -1)$ doğrusu boyunca, görüntüsü olan $(1, 0)$ doğrusu üzerine izdüşürür. Her $v$, $v = ev + (v - ev)$ biçiminde ayrışır, dolayısıyla $k^2 = \operatorname{im} e \oplus \ker e$.
:::

Kesirler cismi $K$ olan bir $R$ bölgesi üzerinde, $e \in M_n(R)$ idempotenti aynı zamanda $M_n(K)$ içinde de bir idempotenttir ve oradaki rankı hesaplayabileceğimiz bir sayıdır. $K = \mathbb{Q}(\sqrt{-5})$ olmak üzere $R = \mathbb{Z}[\sqrt{-5}]$ üzerindeki @eq:proj-ideal-idempotent matrisi için iz $1$'dir. Bu yüzden $K$ üzerindeki rank $1$'dir: $I$ idealinin rankı, bir idealin olması gerektiği gibi, $1$'dir.

## Bir idempotenti makineyle test etmek

::: algorithm alg:proj-idempotent (İdempotent matris testi)
Girdi: $\mathbb{Z}$, $\mathbb{Q}$ ya da $\mathbb{Z}[\sqrt{-5}]$ üzerinde bir kare matris $e$. Çıktı: $e^2 = e$ olup olmadığı ve öyleyse $e$'nin izi ile kesirler cismi üzerindeki rankı.

1. $e^2$'yi hesaplayın ve $e$ ile eleman eleman karşılaştırın. Farklıysa durun.
2. Köşegen elemanların toplamını iz olarak döndürün.
3. $\mathbb{Z}$ ya da $\mathbb{Q}$ üzerinde, $\mathbb{Q}$ üzerindeki rankı Gauss yok etmesiyle hesaplayın. $\mathbb{Z}[\sqrt{-5}]$ üzerinde her $a + b\sqrt{-5}$ elemanını $2 \times 2$ bloğu $\begin{pmatrix} a & -5b \\ b & a \end{pmatrix}$ ile değiştirin, sonucun $\mathbb{Q}$ üzerindeki rankını hesaplayın ve $2$'ye bölün.
:::

::: lean alg:proj-idempotent
:::

Adım 3'teki blok, $K = \mathbb{Q}(\sqrt{-5})$ üzerinde $1$, $\sqrt{-5}$ tabanında $a + b\sqrt{-5}$ ile çarpmanın matrisidir. Dolayısıyla blok matris, $e$'nin $K^n$ üzerinde $\mathbb{Q}$-doğrusal bir dönüşüm olarak matrisidir. $K$'nın $\mathbb{Q}$ üzerindeki boyutu $2$ olduğundan, $\mathbb{Q}$ üzerindeki rankı $e$'nin $K$ üzerindeki rankının iki katıdır. `examples/A6/projective` içindeki $\mathbb{Z}[\sqrt{-5}]$ durumu:

```go file=examples/A6/projective/projective.go region=idempotent
if !IsIdempotent[Z5](Sqrt5{}, e) {
    return Idempotent[Z5]{}, ErrNotIdempotent
}
tr := Trace[Z5](Sqrt5{}, e)
rank := RankQ(RealForm(e)) / 2
```

Testler $\mathbb{Q}$ üzerinde dört idempotenti denetler. Bunların arasında $\begin{pmatrix} 1 & 1 \\ 0 & 0 \end{pmatrix}$ ve $M_3(\mathbb{Q})$ içinde rankı $2$ olan biri vardır. Testler birlerden oluşan matrisi reddeder. $\mathbb{Z}[\sqrt{-5}]$ üzerinde ise şunları denetler: @eq:proj-ideal-idempotent içindeki $e$ matrisi idempotenttir, izi $1$ ve rankı $1$'dir. $1 - e$ rankı $1$ olan bir idempotenttir. $e$'nin ilk satırı $-(2, 1 + \sqrt{-5})$'tir. Küçük büyüklükteki hiçbir elemanın normu $2$ değildir.

::: check chk:proj-idempotents
1. $e = \begin{pmatrix} 2 & -2 \\ 1 & -1 \end{pmatrix}$ matrisinin $\mathbb{Q}$ üzerinde idempotent olduğunu gösterin ve izini, görüntüsünü ve çekirdeğini bulun.
2. $\begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix}$ matrisi, $M_2(\mathbb{Q})$ içinde izi $1$ olan bir idempotente eşlenik midir?
3. $\mathbb{Z}/6$ üzerinde, $e = \operatorname{diag}(3, 1)$ için $u \mapsto ue$ dönüşümünün görüntüsü nedir ve serbest midir?
:::
