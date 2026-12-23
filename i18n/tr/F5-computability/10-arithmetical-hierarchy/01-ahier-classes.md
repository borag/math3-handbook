---
title: Sigma-n ve Pi-n bağıntıları
source: content/F5-computability/10-arithmetical-hierarchy/01-ahier-classes.md
source_hash: "e0ccf4d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir h.s. küme, $R$ karar verilebilir olmak üzere $\{ x : \exists y \, R(x, y) \}$ biçimindedir. Tamlık kümesi için Kleene'nin $T$ yükleminin (@def:murec-t-predicate) önüne $\forall x \, \exists s$ gerekir.

::: definition def:ahier-sigma-n ($\Sigma_n$ ve $\Pi_n$ bağıntıları)
$n \ge 1$ olsun. $R \subseteq \mathbb{N}^k$ bağıntısı için, her $x \in \mathbb{N}^k$ olmak üzere
$$ R(x) \iff \exists y_1 \, \forall y_2 \, \exists y_3 \cdots \mathsf{Q} y_n \; D(x, y_1, \dots, y_n) $$
denkliğini sağlayan karar verilebilir bir $D \subseteq \mathbb{N}^{k + n}$ bağıntısı varsa $R$ bağıntısına **$\Sigma_n$ bağıntısı** ($\Sigma_n$ relation) denir. Burada $n$ niceleyici dönüşümlüdür ve $\mathsf{Q}$, tek sayı olan $n$ için $\exists$, çift sayı olan $n$ için $\forall$ olur. Niceleyicileri $\forall$ ile başlayan aynı biçimdeki bağıntıya **$\Pi_n$ bağıntısı** denir. Hem $\Sigma_n$ hem $\Pi_n$ olan bağıntıya **$\Delta_n$ bağıntısı** denir. Bir $n$ için $\Sigma_n$ olan bir $A \subseteq \mathbb{N}$ kümesine **aritmetik küme** (arithmetical set) denir.
:::

::: lean def:ahier-sigma-n
:::

$\Sigma_n$, $\Pi_n$ ve $\Delta_n$ sınıfları **aritmetik hiyerarşi**yi (arithmetical hierarchy) oluşturur (@fig:ahier-opening). $\neg$ işaretini niceleyicilerin içinden geçirmek, $\Sigma_n$ bağıntılarının tümleyenlerinin $\Pi_n$ olduğunu gösterir. Sonda ya da başta yeni bir değişken üzerinde bir niceleyici kullanmak $\Sigma_n \cup \Pi_n \subseteq \Delta_{n + 1}$ olduğunu gösterir.

$\Sigma_1$ kümeleri h.s. kümelerle aynıdır (@thm:cenum-equivalent-forms) ve $\Delta_1$ kümeleri karar verilebilir kümelerle aynıdır (@thm:cenum-complement). Aynısı, eşleme fonksiyonu (@alg:rgm-pair) aracılığıyla $\mathbb{N}^k$ üzerinde de geçerlidir. $\Sigma_0$ ya da $\Pi_0$ bağıntısı, karar verilebilir bir bağıntı demektir.

## Daraltma

::: proposition prop:ahier-contraction (Daraltma)
1. $D$ karar verilebilir ise $\exists y \, \exists z \, D(x, y, z) \iff \exists w \, D(x, \pi_1(w), \pi_2(w))$ ve $\forall y \, \forall z \, D(x, y, z) \iff \forall w \, D(x, \pi_1(w), \pi_2(w))$ olur ve matrisler karar verilebilirdir. Bu yüzden karar verilebilir bir bağıntının önünde yer alan, aynı türden niceleyicilerden oluşan $n$ dönüşümlü blok, ilk blok $\exists$ ise bir $\Sigma_n$ bağıntısı, ilk blok $\forall$ ise bir $\Pi_n$ bağıntısı tanımlar.
2. Bir bağıntı ancak ve ancak $\mathfrak{N}$ içinde, sınırlı bir formülün (@def:pa-delta-zero) önünde ilk bloğu $\exists$ olan $n$ dönüşümlü sınırsız niceleyici bloğu bulunan bir formülle tanımlanıyorsa $\Sigma_n$'dir. Aynısı, ilk blok $\forall$ olmak üzere $\Pi_n$ için de geçerlidir.
:::

::: proof
Madde 1: Ancak ve ancak $w = \pi(y, z)$ sayısı $\mathbb{N}$ üzerinde dolaşırsa $(y, z)$ ikilisi $\mathbb{N}^2$ üzerinde dolaşır. $\pi_1$ ve $\pi_2$ hesaplanabilirdir.

Madde 2, sağdan sola: sınırlı bir formül karar verilebilir bir bağıntı tanımlar (@alg:pa-delta-zero) ve 1. madde her bloğu birleştirir. Soldan sağa: $D$ karar verilebilir olmak üzere $R(x) \iff \exists y_1 \cdots \mathsf{Q} y_n \, D(x, y)$ olsun. O zaman $D$ ve $\neg D$ h.s.'dir. Bu yüzden @thm:ginc-ce-sigma-one gereğince şu denklikleri sağlayan sınırlı $\theta$ ve $\theta'$ formülleri ile $u = (u_1, \dots, u_m)$ ve $v = (v_1, \dots, v_l)$ blokları vardır:
$$ D(x, y) \iff \mathfrak{N} \models \exists u_1 \cdots \exists u_m \, \theta(x, y, u) \iff \mathfrak{N} \models \forall v_1 \cdots \forall v_l \, \neg \theta'(x, y, v). $$
$\mathsf{Q}$, $\exists$ ise $D$ yerine $\theta$ ile birlikte $\exists u$ bloğunu koyun. $\mathsf{Q}$, $\forall$ ise $\neg \theta'$ ile birlikte $\forall v$ bloğunu koyun. Yeni blok son bloğa katılır ve formülün $n$ bloğu olur. $\Pi_n$ için ispat aynıdır.
:::

::: lean prop:ahier-contraction
:::

Bir formülün içinde, sınırlı $z + z = (x + y) \cdot S(x + y) + (y + y)$ formülü $z = \pi(x, y)$ olduğunu söyler ve bir bloğu daraltır (@fig:ahier-prefixes).

::: algorithm alg:ahier-classify (Prenex bir formülün düzeyi)
Girdi: $\mathcal{L}_A$ dilinde bir $\varphi$ formülü. Çıktı: düzeyi ya da “bu biçimde değil”.

1. Geri kalan kısım sınırlı olana kadar baştaki sınırsız niceleyicileri ayırın. İlk önce bir bağlaç geliyorsa “bu biçimde değil” döndürün.
2. Hiçbiri ayrılmadıysa $\Delta_0$ döndürün. Aksi hâlde blokları sayın; sayıları $n$ olsun. İlk blok $\exists$ ise $\Sigma_n$, $\forall$ ise $\Pi_n$ döndürün.
:::

```go file=examples/F5/hier/classify.go region=classify
qs, _, err := Prefix(f)
if err != nil || len(qs) == 0 {
    return Level{}, err
}
l := Level{Sigma: qs[0].Kind == fol.Ex, N: 1}
for i := 1; i < len(qs); i++ {
    if qs[i].Kind != qs[i-1].Kind {
        l.N++ // a new block starts here
    }
}
return l, nil
```

Düzey yalnızca bir üst sınırdır: `Classify`, $\mathbb{N}$ kümesini tanımlayan $\forall y \, \exists z \, (y < z \wedge x = x)$ formülünü $\Pi_2$ düzeyine yerleştirir.

::: figure fig:ahier-prefixes {fig=f5-ahier-prefixes width=1.0}
Aynı türden niceleyicilerin her bloğu bir kutudur. $\exists \exists \forall \forall \exists$ öneki $3$ bloğa sahiptir ve $\Sigma_3$ düzeyindedir.
:::

## Kapanış

::: theorem thm:ahier-closure (Kapanış)
$n \ge 1$ olsun.

1. $R \subseteq \mathbb{N}^j$ bir $\Sigma_n$ bağıntısı ve $f \colon \mathbb{N}^k \to \mathbb{N}^j$ tam hesaplanabilir bir fonksiyon ise $\{ x : R(f(x)) \}$ bir $\Sigma_n$ bağıntısıdır. Yani $A \le_m B \in \Sigma_n$ ise $A \in \Sigma_n$ olur.
2. $\Sigma_n$; $\wedge$, $\vee$, $\exists y$ ve sınırlı niceleyiciler $\forall y < z$ ile $\exists y < z$ altında kapalıdır.
3. $\Pi_n$; $\wedge$, $\vee$, $\forall y$ ve sınırlı niceleyiciler altında kapalıdır. $\Delta_n$ ise $\wedge$, $\vee$, $\neg$ ve sınırlı niceleyiciler altında kapalıdır.
:::

::: proof
Madde 1: $D(f(x), y)$ karar verilebilirdir.

Madde 2, $\wedge$ ve $\vee$ için: bağlı değişkenler birbirinden farklı olduğunda $(\exists y_1 \forall y_2 \cdots D) \wedge (\exists u_1 \forall u_2 \cdots D')$ ifadesi $\exists y_1 \, \exists u_1 \, \forall y_2 \, \forall u_2 \cdots (D \wedge D')$ ifadesine denktir ve @prop:ahier-contraction ikilileri birleştirir. Öne konan bir $\exists y$ ilk bloğa katılır.

Sınırlı niceleyiciler için, $n \ge 0$ üzerinde tümevarımla $\Sigma_n$ ve $\Pi_n$ sınıflarının $\forall y < z$ ve $\exists y < z$ altında kapalı olduğunu ispatlarız. $n = 0$ için bir program $z$ tane durumu kontrol eder. $n \ge 1$ olsun. Bir $\Sigma_n$ bağıntısı, $P$ bir $\Pi_{n - 1}$ bağıntısı olmak üzere $\exists v \, P$ biçimindedir. O zaman
$$ \forall y < z \, \exists v \, P(x, y, v) \iff \exists s \, \forall y < z \, P(x, y, \operatorname{entry}(s, y + 1)). $$
Soldan sağa, $v_0, \dots, v_{z - 1}$ tanıklarını tek bir $s$ dizisi olarak kodlayın (@thm:rgm-sequence-coding). $P(x, y, \operatorname{entry}(s, y + 1))$ bağıntısı, 1. madde ve tümleyenler gereğince $\Pi_{n - 1}$ bağıntısıdır ($n = 1$ iken doğrudan). Tümevarım varsayımı gereğince onun $\forall y < z$ hâli de öyledir. Ayrıca $\exists y < z \, \exists v \, P \iff \exists v \, \exists y < z \, P$ olur ve bu, $\Pi_{n - 1}$ için tümevarım varsayımı gereğince $\Sigma_n$ bağıntısıdır. $\Pi_n$ durumu bunun dualidir ve tümleyenlerle çıkar.

Madde 3, tümleyenler yoluyla 2. maddeden çıkar.
:::

::: lean thm:ahier-closure
:::

::: check chk:ahier-classes
1. @alg:ahier-classify, $\forall x \, \forall y \, \exists z \, \exists w \, (x + y < z \cdot w)$ formülüne hangi düzeyi verir?
2. $\{ e : W_e \ne \emptyset \}$ bir $\Sigma_1$ kümesi midir? Niceleyicileri yazın.
3. @thm:ahier-closure ispatı, $\forall y < z \, \exists v$ için neden $s$ dizisine ihtiyaç duyar?
:::
