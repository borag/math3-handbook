---
title: "Paydalı fonksiyonlar"
source: content/G13-schemes/03-schemes-and-gluing/07-schm-qcqs.md
source_hash: "8764fdd1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İki sonluluk koşulu

Bir $\operatorname{Spec} A$ afin şeması üzerinde $D(f)$ üzerindeki fonksiyonlar $a/f^n$ kesirleridir. Genel bir şema üzerinde $X_f$ üzerindeki bir fonksiyonun her afin parçada bir paydası vardır. Bütün parçalar için tek bir payda bulmak için sonlu sayıda parça ve ortak kısımlarda sonlu sayıda parça gerekir.

::: definition def:schm-qcqs (Kuazi kompakt ve kuazi ayrılmış)
Bir $X$ şeması, $X$'in her açık örtüsünün sonlu bir alt örtüsü varsa *kuazi kompakttır*. $X$'in herhangi iki kuazi kompakt açık alt kümesinin kesişimi kuazi kompakt ise bir **kuazi ayrılmış şema**dır (quasi-separated scheme).
:::

::: lean def:schm-qcqs
:::

Bir şema, ancak ve ancak afin açık kümelerin sonlu bir birleşimi ise kuazi kompakttır (@exr:schm-quasi-compact). Bir afin şema kuazi ayrılmıştır: $\operatorname{Spec} A$'nın bir kuazi kompakt açık kümesi, $D(f)$ temel açık kümelerinin sonlu bir birleşimidir ve $D(f) \cap D(g) = D(fg)$'dir. Başka şemalar için, test etmeye sonlu bir örtü yeter.

::: lemma lem:schm-qs-test (Bir örtü üzerinde bir test) {lean="none: the proof is long and is left to a later pass"}
$X = U_1 \cup \dots \cup U_r$, bütün $i, j$ için $U_i \cap U_j$ kuazi kompakt olacak biçimde, afin açık kümelerle sonlu bir örtü olsun. O zaman $X$ kuazi kompakt ve kuazi ayrılmıştır.
:::

::: proof
$X$, kuazi kompakt kümelerin sonlu bir birleşimidir, dolayısıyla kuazi kompakttır. $V$ bir kuazi kompakt açık küme olsun. Her biri bir $U_i$'de temel olan $W$ kümelerinin sonlu bir birleşimidir. $U_i \cap U_j$ kümesi kuazi kompakttır ve $U_i$ afin şemasında açıktır. Demek ki $W \cap U_j = W \cap (U_i \cap U_j)$, $U_i$'nin iki kuazi kompakt açık kümesinin bir kesişimidir ve kuazi kompakttır. Buradan her $j$ için $V \cap U_j$'nin kuazi kompakt olduğu çıkar.

$V'$ ikinci bir kuazi kompakt açık küme olsun. O zaman $V \cap V'$, $r$ tane $(V \cap U_j) \cap (V' \cap U_j)$ kümesinin birleşimidir. Her biri $U_j$ afin şemasının iki kuazi kompakt açık kümesinin bir kesişimidir, dolayısıyla kuazi kompakttır.
:::

Her yerel Noether şema kuazi ayrılmıştır (@exr:schm-noetherian-qs). $\mathbb{P}^n_A$ uzayları bütün $A$ halkaları için kuazi kompakt ve kuazi ayrılmıştır, çünkü parçaları afin açık kümelerde kesişir. Kuazi ayrılmış olmayan bir şemanın, @exr:schm-two-origins-plane alıştırmasındaki gibi, halkası Noether halkası olmayan bir afin parçası olmalıdır.

## Bütün parçalar için tek bir payda

::: lemma lem:schm-qcqs (f'nin tersinir olduğu açık küme üzerindeki fonksiyonlar)
$X$ bir şema ve $f \in \Gamma(X, \mathcal{O}_X)$ olsun.

1. $X$ kuazi kompakt ve $a \in \Gamma(X, \mathcal{O}_X)$, $a|_{X_f} = 0$ olan bir eleman olsun. O zaman bir $n \ge 0$ için $f^na = 0$'dır.
2. $X$ kuazi kompakt ve kuazi ayrılmış ve $b \in \mathcal{O}_X(X_f)$ olsun. O zaman $c|_{X_f} = f^nb$ olan bir $n \ge 0$ ve bir $c \in \Gamma(X, \mathcal{O}_X)$ vardır.

Demek ki kuazi kompakt ve kuazi ayrılmış bir $X$ şeması için
$$ \Gamma(X, \mathcal{O}_X)_f \to \mathcal{O}_X(X_f) , \qquad a/f^n \mapsto a|_{X_f} \, f^{-n} $$ {#eq:schm-qcqs}
homomorfizması bir izomorfizmadır.
:::

::: proof
$X = U_1 \cup \dots \cup U_r$, $U_i$'ler afin açık kümeler olmak üzere verilsin. $U_i \cap X_f$ kümesi $f|_{U_i}$'nin $U_i$'deki temel açık kümesidir, dolayısıyla $\mathcal{O}_X(U_i \cap X_f) = \mathcal{O}_X(U_i)_f$'dir.

1. $a$'nın $U_i$'ye kısıtlaması $\mathcal{O}_X(U_i)_f$'de $0$'dır. Demek ki bir $n_i$ için $U_i$ üzerinde $f^{n_i}a = 0$'dır. $n$'yi $n_i$'lerin en büyüğü olarak alın. O zaman bütün $U_i$'ler üzerinde $f^na = 0$'dır, dolayısıyla $f^na = 0$'dır.
2. $U_i \cap X_f$ üzerinde, $c_i \in \mathcal{O}_X(U_i)$ olmak üzere $b = c_i/f^m$'dir. Bütün $i$'ler için aynı $m$'yi alıyoruz. $U_i \cap U_j \cap X_f$ üzerinde $c_i$ ve $c_j$'nin ikisi de $f^mb$'ye eşittir, dolayısıyla orada $c_i - c_j$, $0$'dır. $X$ kuazi ayrılmış olduğundan $U_i \cap U_j$ şeması kuazi kompakttır. Bu şema için 1. madde gereğince bir $s$ için $U_i \cap U_j$ üzerinde $f^s(c_i - c_j) = 0$'dır ve bütün ikililer için aynı $s$'yi alıyoruz. Demek ki $f^sc_i$ fonksiyonları ortak kısımlarda uyuşur ve bir $c \in \Gamma(X, \mathcal{O}_X)$ fonksiyonuna yapışır. Bu, $X_f$ üzerinde $f^{s+m}b$'dir.

@eq:schm-qcqs içinde birebirlik 1. maddedir: $a|_{X_f}f^{-n} = 0$ ise bir $r$ için $f^ra = 0$'dır ve $a/f^n = 0$'dır. Örtenlik 2. maddedir.
:::

::: lean lem:schm-qcqs
:::

Kuazi kompaktlık bırakılamaz (@exr:schm-no-qc).

## Bir şema ne zaman afindir?

$X$'in afin olup olmadığını $u_X : X \to \operatorname{Spec}\Gamma(X, \mathcal{O}_X)$ kanonik dönüşümü belirler (@cor:aff-canonical-map), ama bu dönüşümü hesaplamak zor olabilir. Sıradaki ölçüt yalnızca birkaç fonksiyon ister.

::: theorem thm:schm-affine-criterion (Afin şemalar için bir ölçüt)
$X$ bir şema ve $A = \Gamma(X, \mathcal{O}_X)$ olsun. $X$, ancak ve ancak $A$ idealini üreten ve bütün $X_{f_i}$ açık kümeleri afin olan sonlu sayıda $f_1, \dots, f_n \in A$ varsa afindir.
:::

::: proof
$X$ afin ise $n = 1$ ve $f_1 = 1$ alın.

Tersine, böyle $f_i$'ler verilsin. *Bir örtü verirler.* $A$'da $1 = \sum_i c_if_i$ yazın. Bir $x$ noktası hiçbir $X_{f_i}$'de değilse $\kappa(x)$ cisminde $1 = \sum_i c_i(x)f_i(x) = 0$'dır. Bu olanaksızdır. Demek ki $X = X_{f_1} \cup \dots \cup X_{f_n}$'dir.

*$X$ şeması kuazi kompakt ve kuazi ayrılmıştır.* $X_{f_i} \cap X_{f_j}$ kümesi, $f_j|_{X_{f_i}}$'nin $X_{f_i}$ afin şemasındaki temel açık kümesidir. Demek ki afindir ve kuazi kompakttır. Şimdi @lem:schm-qs-test lemmasını kullanın.

*Kanonik dönüşüm bir izomorfizmadır.* @eq:aff-preimage gereğince $u_X^{-1}(D(f_i)) = X_{f_i}$'dir. $X_{f_i} \to D(f_i) = \operatorname{Spec} A_{f_i}$ kısıtlaması afin şemaların bir morfizmasıdır ve $A_{f_i} \to \mathcal{O}_X(X_{f_i})$ homomorfizmasına aittir. @lem:schm-qcqs gereğince bu bir halka izomorfizmasıdır, dolayısıyla $X_{f_i} \to D(f_i)$ bir izomorfizmadır (@cor:aff-duality). $f_i$'ler $A$'yı ürettiğinden $D(f_i)$ kümeleri $\operatorname{Spec} A$'yı örter. Demek ki $u_X$ bir izomorfizmadır.
:::

::: lean thm:schm-affine-criterion
:::

$f_i$'lerin $A$'yı üretmesi koşulu gereklidir. $U$ delinmiş düzleminde $x$ ve $y$ fonksiyonlarının, $U$'yu örten $U_x$ ve $U_y$ afin kümeleri vardır. Ama $x$ ve $y$, $k[x, y]$'yi üretmez ve $U$ afin değildir.

::: example ex:schm-product-of-fields (Tek bir halkaya karşı sonsuz sayıda nokta)
$X = \bigsqcup_p \operatorname{Spec}\mathbb{F}_p$, bütün $p$ asal sayıları üzerinden, olsun. Noktaları, ayrık topolojiyle, asal sayılardır. $X$ üzerindeki bir fonksiyon bir değerler ailesidir, dolayısıyla $B = \Gamma(X, \mathcal{O}_X) = \prod_p \mathbb{F}_p$'dir. $X$ uzayı kuazi kompakt değildir, dolayısıyla $X$ afin değildir ve $\operatorname{Spec} B$ başka bir şemadır.

$e_p \in B$, $p$'deki bileşeni $1$ ve bütün öteki yerlerdeki bileşenleri $0$ olan eleman olsun. $p$ noktasının $\operatorname{Spec} B$'deki görüntüsü $B \to \mathbb{F}_p$ izdüşümünün çekirdeğidir ve $e_p$ onun içinde değildir. Yalnızca sonlu sayıda bileşeni sıfırdan farklı olan aileler bir $I \ne B$ ideali oluşturur. $\mathfrak{m}$, $I \subseteq \mathfrak{m}$ olan bir maksimal ideal olsun. Bütün $e_p$'leri içerir, dolayısıyla $X$'in görüntüsünde değildir. Demek ki $\operatorname{Spec} B$'nin $X$'ten daha çok noktası vardır.

$B/\mathfrak{m}$'nin karakteristiği nedir? Bir $p$ asal sayısı için $p + e_p$ elemanının $0$ olan bir bileşeni yoktur: $p$'de $1$'dir, $q \ne p$'de ise $\mathbb{F}_q$'da $p \ne 0$'dır. Demek ki tersinirdir. $e_p \in \mathfrak{m}$ olduğundan $p$ sayısı $\mathfrak{m}$'de değildir. Bu bütün $p$'ler için geçerlidir, dolayısıyla $B/\mathfrak{m}$, sonlu cisimlerden yapılmış, karakteristiği $0$ olan bir cisimdir.
:::

::: check chk:schm-qcqs
1. $X = \mathbb{P}^1_A$ olsun. $f \in \Gamma(X, \mathcal{O}_X)$ için hangi açık kümeler $X_f$'dir?
2. $X$, $k$ üzerinde iki orijinli doğru ve $f = t$ olsun. @eq:schm-qcqs içindeki iki tarafı da hesaplayın.
3. @lem:schm-qcqs lemmasının 2. maddesinin ispatı, $X$'in kuazi ayrılmış olduğunu nerede kullanır?
4. $\operatorname{Spec} k[x, y]$'deki $D(x)$ ve $D(y - 1)$ afin açık kümelerinin birleşimi afin midir?
:::
