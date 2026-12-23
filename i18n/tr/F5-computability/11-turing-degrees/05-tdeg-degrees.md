---
title: Turing dereceleri
source: content/F5-computability/11-turing-degrees/05-tdeg-degrees.md
source_hash: "1e042cb3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Turing indirgenebilirlik bir ön sıralamadır (@prop:ahier-preorder). Bu yüzden $\le_m$ ilişkisinde olduğu gibi kümeleri derecelere ayırır.

::: definition def:tdeg-turing-degree (Turing derecesi)
Bir $A$ kümesinin **Turing derecesi** (Turing degree) $\deg(A) = \{ B : B \equiv_T A \}$ kümesidir. $A \le_T B$ ise $\deg(A) \le \deg(B)$ yazarız, $A <_T B$ ise $\deg(A) < \deg(B)$ yazarız. $\mathbf{0} = \deg(\emptyset)$ ve $\mathbf{0}' = \deg(\emptyset')$ olsun. Bir derece, h.s. bir küme içeriyorsa *h.s.* derecedir.
:::

::: lean def:tdeg-turing-degree
:::

Kalın harfler $\mathbf{a}, \mathbf{b}, \dots$ dereceleri gösterir. Sıralama iyi tanımlıdır ve m-dereceleri için olduğu gibi bir kısmi sıralamadır. $\mathbf{0}$, karar verilebilir kümelerin kümesidir ve en küçük derecedir, çünkü karar verilebilir bir küme her kümeye $\le_T$ ilişkisindedir. @prop:ahier-empty-jump gereğince $\mathbf{0}' = \deg(K)$ olur. $\deg(A) \vee \deg(B) = \deg(A \oplus B)$ birleşimi en küçük üst sınırdır (@exr:tdeg-join-lub). $\deg(A)' = \deg(A')$ sıçraması @prop:ahier-jump-monotone gereğince iyi tanımlıdır ve @thm:ahier-jump gereğince $\mathbf{a} < \mathbf{a}'$ olur. Aynı teorem gereğince her h.s. küme $\le_1 \emptyset'$ ilişkisindedir. Bu yüzden her h.s. derece $\mathbf{0}$ ile $\mathbf{0}'$ arasındaki aralıkta yer alır. @fig:tdeg-degrees içindeki resim bu olguları gösterir.

::: figure fig:tdeg-degrees {fig=f5-tdeg-degrees width=0.9}
Turing dereceleri; en altta $\mathbf{0}$ var. Sıçrama her dereceyi yukarı taşır: $\mathbf{0} < \mathbf{0}' < \mathbf{0}''$. Boyalı eşkenar dörtgen $\mathbf{0}'$ ile onun altındaki dereceleri içerir, her h.s. derece de bunların arasındadır. Kesikli çizgili eşkenar dörtgen $\mathbf{0}'$ ile $\mathbf{0}''$ arasındaki dereceleri içerir. @thm:tdeg-kleene-post içindeki $\mathbf{a}$ ve $\mathbf{b}$ dereceleri karşılaştırılamaz ve $\mathbf{0}'$ altındadır. Birleşimleri $\mathbf{a} \vee \mathbf{b}$ ikisinin de üstünde yer alır.
:::

::: proposition prop:tdeg-uncountable (Sayılabilir dereceler, sayılamaz çoklukta derece) {lean="none: this library has no numbering of the functions computable in an oracle yet"}
Her derece sayılabilir bir kümedir ve verilen bir derecenin altında yalnızca sayılabilir çoklukta derece vardır. Sayılamaz çoklukta derece vardır.
:::

::: proof
$A$ kümesini sabitleyin. Her $B \le_T A$ için bir $e$ ile $\chi_B = \varphi^A_e$ olur ve her $e$ en çok bir $B$ kümesi verir. Böylece $\le_T A$ olan yalnızca sayılabilir çoklukta küme vardır. Bu, ilk iki iddiayı ispatlar. Yalnızca sayılabilir çoklukta derece olsaydı, $\mathbb{N}$'nin bütün alt kümelerinin kümesi sayılabilir kümelerin sayılabilir bir birleşimi olurdu ve dolayısıyla sayılabilir olurdu (@prop:card-countable-union). Bu, @thm:cantor-power-set ile çelişir.
:::

## Karşılaştırılamaz iki derece

Herhangi iki derece karşılaştırılabilir mi? Kleene ve Post, $\mathbf{0}'$ altında bile bunun doğru olmadığını gösterdi [@kleenepost1954]. $A$ ve $B$ kümelerini, @prop:ahier-use içindeki gibi, $0$ ve $1$'lerden oluşan sonlu dizgilerle inşa ederiz. $\tau$ dizgisi $\tau'$ dizgisinin bir başlangıç parçasıysa $\tau'$, $\tau$'yu *genişletir*. $e$ numaralı kâhinli programın $x$ üzerindeki çalışması $y$ çıktısıyla duruyorsa ve yalnızca $\tau$'nun $|\tau|$ uzunluğunun altındaki $z$ sayılarını soruyorsa, cevap da ancak ve ancak $\tau(z) = 1$ ise evet oluyorsa $\varphi^\tau_e(x) = y$ yazarız.

::: theorem thm:tdeg-kleene-post (Kleene ve Post) {lean="none: the proof is a finite extension construction, and it is long"}
$A \not\le_T B$ ve $B \not\le_T A$ olacak şekilde $A, B \le_T \emptyset'$ kümeleri vardır. Yani $\deg(A)$ ve $\deg(B)$, $\mathbf{0}'$ altında karşılaştırılamaz derecelerdir.
:::

Her $e$ için $R_{2e}$: $\chi_A \ne \varphi^B_e$ ve $R_{2e + 1}$: $\chi_B \ne \varphi^A_e$ koşullarını sağlarız. Bu koşullar birlikte $A \not\le_T B$ ve $B \not\le_T A$ olduğunu söyler.

::: algorithm alg:tdeg-kleene-post (Sonlu genişletmeler)
Girdi: $\emptyset'$ kâhini. Başlangıçta $\sigma$ ve $\tau$ boş dizgilerdir.

1. $2e$ adımında $x = |\sigma|$ olsun. $\tau$'yu genişleten ve $\varphi^{\tau'}_e(x)$ değeri tanımlı olan bir $\tau'$ olup olmadığını $\emptyset'$ kâhinine sorun.
2. Cevap evet ise $(\tau', t)$ ikililerini kodlarının artan sırasıyla arayın. $\tau'$, $\tau$'yu genişleten ve $\varphi^{\tau'}_e(x)$ hesabı $t$ adım içinde duran ilk ikiliyi alın ve çıktısı $y$ olsun. $\tau$ yerine $\tau'$ yazın ve $\sigma$'ya, $y = 0$ ise $1$ bitini, $y \ne 0$ ise $0$ bitini ekleyin. Cevap hayır ise $\sigma$'ya $0$ ekleyin.
3. $2e + 1$ adımında aynısını $\sigma$ ve $\tau$ yer değiştirerek yapın.
4. $A$, bir adımda $\sigma(z) = 1$ olan $z$ sayılarının kümesidir; $B$ de $\tau$ için aynı biçimde tanımlanır.
:::

::: proof (@thm:tdeg-kleene-post ispatı)
Adım 1'deki soru $\exists \tau' \, \exists t \, D(\tau', t, e, x, \tau)$ biçimindedir. Burada $D$, $\tau'$'nun $\tau$'yu genişlettiğini ve $e$ programının $x$ üzerindeki, $\tau'$ cevaplarıyla yapılan çalışmasının $t$ adım içinde durduğunu söyler. @prop:ahier-use gereğince $D$ karar verilebilirdir. İkili bir $\tau$ dizgisi, ikili basamakları $1\tau$ olan sayıyla kodlanır ve $(e, x, \tau)$ üçlüsü eşleme fonksiyonuyla kodlanır (@alg:rgm-pair). Bu yüzden bu soruların kümesi h.s.'dir ve @thm:ahier-jump gereğince $\le_1 \emptyset'$ ilişkisindedir. Cevap evet ise adım 2'deki, $(\tau', t)$ ikililerinin kodları üzerinden yapılan arama sona erer. Her adım kendi dizgisine bir bit ekler, bu yüzden iki dizgi de sonsuza kadar uzar ve $A$ ile $B$ tanımlı olur. $z \in A$ sorusuna $\emptyset'$ kâhiniyle karar vermek için adımları $|\sigma| > z$ olana kadar çalıştırın. Böylece $A \le_T \emptyset'$ olur ve aynı şekilde $B \le_T \emptyset'$ olur.

$2e$ adımını ele alın. Cevap evet ise sonraki adımlar yalnızca $\tau'$'yu genişlettiği için $\tau'$, $\chi_B$'nin bir başlangıç parçasıdır. Böylece @prop:ahier-use gereğince $\varphi^B_e(x) = y$ olur ve bitin seçimi gereğince $\chi_A(x) \ne y$ olur. Cevap hayır ise $\varphi^B_e(x)$ değerinin tanımlı olduğunu varsayalım. Bu hesabın çalışması sonlu sayıda soru sorar. Bu soruların ötesinde ve $|\tau|$'nun ötesinde bir uzunluktaki $B$ başlangıç parçası, $\tau$'yu genişleten ve $\varphi^{\tau'}_e(x)$ tanımlı olan bir $\tau'$ dizgisidir. Bu, cevapla çelişir. Demek ki $\varphi^B_e(x)$ tanımsızdır ve yine $\chi_A \ne \varphi^B_e$ olur. $2e + 1$ adımı da aynıdır.
:::

`KleenePost` adlı Go fonksiyonu, $\emptyset'$ kâhinine sorulan soruyu en çok $200$ adımlık çalışmaların aranmasıyla değiştirir. Her yeni soruda önce hayır cevabını dener ve en kısa çalışmalardan birini bulur.

```go file=examples/F5/priority/priority.go region=extend
out, ext, ok := Extend(opp[i/2], str[other], x, limit)
bit := 0 // no run halts: φ(x) is undefined on every extension
if ok {
    str[other] = ext // keep the run of φ(x) on every later extension
    if out == 0 {
        bit = 1 // so that χ(x) = 1 ≠ 0 = φ(x)
    }
}
str[own] = append(str[own], bit)
```

Örnek çalışmada `Opponents` içindeki dört kâhinli programın $\varphi_0, \dots, \varphi_3$ yerine geçmesini sağlarız. `Wait`, kâhin evet diyene kadar $x, x + 1, \dots$ sayılarını sorar, sonra $0$ çıktısıyla durur. `Zero` hemen $0$ çıktısıyla durur. Bölüm 10'daki `NextIn`, kâhinde bulunan $y \ge x$ koşulunu sağlayan en küçük $y$'yi çıktı olarak verir ve `Loop` hiç durmaz. @fig:tdeg-finite-extension içindeki resim sekiz adımı gösterir. Adım $0$'da `Wait`, $0$ üzerinde $\tau = 1$ olduğunda $0$ çıktısıyla durur, böylece $\sigma = 1$ olur. Adım $4$'te `NextIn`, $3$ üzerinde $\tau = 1111$ olduğunda $3$ çıktısıyla durur ve $\sigma$'ya $0$ biti eklenir. `Loop` programının duran bir çalışması yoktur. Son dizgiler $\sigma = 111010$ ve $\tau = 111100$ olur.

::: figure fig:tdeg-finite-extension {fig=f5-tdeg-finite-extension width=1.0}
`KleenePost` fonksiyonunun `Opponents` karşısında her adımdan sonra $A$ için $\sigma$ ve $B$ için $\tau$ dizgileri. Kendi dizgisine eklenen yeni bit kutu içinde gösterilir. $\varphi(x)$ çalışmasının öbür dizgide sabitlediği bitler boyalıdır. Son sütun çalışmanın çıktısını verir, hiçbir çalışma durmuyorsa tire koyar.
:::

::: check chk:tdeg-degrees
1. $\deg(K) = \deg(\overline{K})$ midir? $\deg_m(K) = \deg_m(\overline{K})$ midir?
2. @alg:tdeg-kleene-post algoritmasının 2. adımında neden her zaman $1 - y$ eklenmez?
3. @thm:tdeg-kleene-post içindeki $A$ ve $B$ kümeleri h.s. midir?
:::
