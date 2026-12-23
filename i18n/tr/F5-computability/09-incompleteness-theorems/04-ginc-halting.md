---
title: Eksiklik, durma probleminden
source: content/F5-computability/09-incompleteness-theorems/04-ginc-halting.md
source_hash: "ea3fb40d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her $e \in K$ için doğru bir $\Sigma_1$ cümlesi $\kappa(\bar{e})$ vardır ve $\mathsf{Q}$ bunu ispatlar. Hesaplanabilir sayılabilir aksiyomlara sahip, tutarlı bir $T \supseteq \mathsf{Q}$ teorisi her $e \notin K$ için $\neg \kappa(\bar{e})$ cümlesini de ispatlasaydı, teoremleri üzerinde yapılan bir arama $K$ kümesine karar verirdi. @fig:ginc-halting-to-theory bu argümanı çizer. Argüman eksikliği hemen verir, ama yalnızca teoremleri doğru olan teoriler için. Aşağıdaki Kleene ispatı yalnızca tutarlılığa ihtiyaç duyar ve Bölüm 8'in özyinelemeli ayrılamaz kümelerini kullanır.

::: figure fig:ginc-halting-to-theory {fig=f5-ginc-halting-to-theory width=1.0}
$e \in K$ için $\kappa(\bar{e})$ cümleleri $\mathsf{Q}$'nun teoremleridir. Her $e \notin K$ için $\neg \kappa(\bar{e})$ cümlesini de ispatlayan tutarlı bir $T$ teorisi $K$ kümesine karar verirdi: teoremleri listeleyin ve $\kappa(\bar{e})$ ya da $\neg \kappa(\bar{e})$ gelene kadar bekleyin. Demek ki $T$ bir $\neg \kappa(\bar{e})$ cümlesini ispatsız bırakır.
:::

## Tanıklar arasında bir yarış

$\kappa(\bar{e})$ cümlesi doğru olduğunda ispatlanabilir, ama yanlış olduğunda $\mathsf{Q}$ onu çürütmeyebilir. Rosser'ın yöntemi bunu iki ayrık h.s. küme için düzeltir: birinin tanığını ötekinin tanıklarıyla karşılaştırın ve küçük olan kazansın.

::: proposition prop:ginc-rosser (Rosser karşılaştırması) {lean="none: Mathlib has no proof system for first order logic"}
$A, B \subseteq \mathbb{N}$ iki ayrık h.s. küme olsun. Öyle bir $\alpha(x)$ formülü vardır ki her $e \in A$ için $\mathsf{Q} \vdash \alpha(\bar{e})$ ve her $e \in B$ için $\mathsf{Q} \vdash \neg \alpha(\bar{e})$ olur.
:::

::: proof
@thm:ginc-ce-sigma-one gereğince ve @thm:ginc-representability ispatındaki gibi niceleyici bloğunu sınırlayarak, $A$ ve $B$ kümeleri $\exists w \, \theta_A(x, w)$ ve $\exists w \, \theta_B(x, w)$ ile tanımlanır; burada $\theta_A$ ve $\theta_B$ sınırlıdır. Şunu alalım:
$$ \alpha(x) = \exists w \, \bigl( \theta_A(x, w) \wedge \forall z \, (z \preceq w \to \neg \theta_B(x, z)) \bigr) . $$
$e \in A$ olsun ve tanığı $n$ olsun. $e \notin B$ olduğundan her $\theta_B(\bar{e}, \bar{j})$ yanlıştır ve $\mathsf{Q}$ onu çürütür. @lem:ginc-order ile birlikte bu, $\bar{n}$ tanığı sayesinde $\mathsf{Q} \vdash \alpha(\bar{e})$ verir. $e \in B$ olsun ve tanığı $n$ olsun; $\alpha(\bar{e})$ cümlesinin $\mathsf{Q}$'nun bir modelinde $a$ tanığıyla sağlandığını varsayalım. $\bar{n} \preceq a$ ise $\neg \theta_B(\bar{e}, \bar{n})$ olur, ama $\mathsf{Q}$, $\theta_B(\bar{e}, \bar{n})$ cümlesini ispatlar. $a \preceq \bar{n}$ ise @lem:ginc-order gereğince $a = \bar{j}$ olur ve $e \notin A$ olduğundan $\theta_A(\bar{e}, \bar{j})$ yanlıştır. Böylece $\mathsf{Q} \vdash \neg \alpha(\bar{e})$.
:::

## Kleene teoremi

::: theorem thm:ginc-undecidable (Kleene) {lean="none: Mathlib has no proof system for first order logic"}
$\mathcal{L}_A$ dilinde karar verilebilir hiçbir cümle kümesi, $\mathsf{Q}$'nun her teoremini içerip $\mathsf{Q}$'nun çürüttüğü hiçbir cümleyi içermez. Dolayısıyla:

1. hiçbir program, $\mathcal{L}_A$ dilinde tutarlı bir $T \supseteq \mathsf{Q}$ teorisinin teoremlerine karar veremez;
2. h.s. aksiyom kümesine sahip her tutarlı $T \supseteq \mathsf{Q}$ teorisi eksiktir.
:::

::: proof
$A = \{ e : \varphi_e(e) = 0 \}$ ve $B = \{ e : \varphi_e(e) = 1 \}$ olsun. Bunlar h.s., ayrık ve özyinelemeli ayrılamazdır (@thm:cenum-inseparable). @prop:ginc-rosser içindeki $\alpha$ formülünü alalım. Karar verilebilir bir $C$ cümle kümesinin $\mathsf{Q}$'nun teoremlerini içerdiğini ve $\mathsf{Q}$'nun çürüttüğü hiçbir cümleyi içermediğini varsayalım. O zaman $\{ e : \alpha(\bar{e}) \in C \}$ karar verilebilirdir. Bu küme $A$'yı içerir ve $B$ ile ayrıktır, çünkü $\mathsf{Q}$, $e \in B$ için $\alpha(\bar{e})$ cümlesini çürütür. Bu, ayrılamazlıkla çelişir.

Birinci madde için, $T$'nin teoremleri böyle bir $C$ kümesi oluşturur: $\mathsf{Q} \vdash \neg \sigma$ ve $T \vdash \sigma$ ise $T$ tutarsızdır. İkinci madde için, h.s. aksiyomlara sahip tam bir teori karar verilebilirdir (@prop:cenum-complete-decidable) ve birinci madde bunu yasaklar.
:::

Teoremin 2. maddesi, birinci eksiklik teoreminin Rosser biçimidir (@cor:inc-rosser): tutarlılık yeter, @thm:inc-first içindeki gibi $\omega$-tutarlılığa gerek yoktur. 1. maddesi ise @cor:inc-church sonucunun 1. maddesidir.

İspat, karar verilemeyen cümlelerin var olduğunu gösterir ve bir yarış bunu tek bir cümleye dönüştürür. $T$ teorisi 2. maddedeki gibi olsun ve $\sigma_e$ ile $\alpha(\bar{e})$ cümlesini gösterelim.

::: algorithm alg:ginc-rosser (Rosser yarışı)
Girdi: bir $e$ sayısı. Çıktı: $1$ ya da $0$, ya da çıktı yok.

1. $s = 0, 1, 2, \dots$ için: $T$'nin teoremlerini $s$ aşama boyunca listeleyin (@thm:cenum-theories).
2. $\sigma_e$ listelenmişse $1$ döndürün. $\neg \sigma_e$ listelenmişse $0$ döndürün. İkisi de $s$ aşamasında listelenirse $1$ döndürün.
:::

$g$, @alg:ginc-rosser algoritmasının kısmi fonksiyonu olsun ve $r$ onun bir indisi olsun. $T \vdash \sigma_r$ ise yarış $1$ döndürür, çünkü $T$ hiçbir zaman $\neg \sigma_r$ cümlesini ispatlamaz. O zaman $\varphi_r(r) = 1$ olur, yani $r \in B$ ve $\mathsf{Q} \vdash \neg \sigma_r$ olur; bu imkânsızdır. $T \vdash \neg \sigma_r$ ise $\varphi_r(r) = 0$ olur, yani $r \in A$ ve $\mathsf{Q} \vdash \sigma_r$ olur. Böylece $T$ hiçbirine karar vermez ve $r \notin A$ olduğundan $\sigma_r$, $\mathfrak{N}$ içinde yanlıştır. @fig:ginc-rosser yarışı bir oyuncak teori üzerinde çalıştırır.

::: figure fig:ginc-rosser {fig=f5-ginc-rosser width=1.0}
@alg:ginc-rosser yarışının, “$\varphi_e(e) = 0$” cümlesinin ispatları $0$ çıktısıyla duran çalışmalar, çürütmeleri ise başka bir çıktıyla duran çalışmalar olan bir oyuncak teori üzerindeki hâli. $e = 0$ için ispat $0$. aşamada kazanır; $e = 2$ için çürütme $1$. aşamada kazanır; programı hiç durmayan $e = 22$ için $50$ aşamada hiçbir şey gelmez.
:::

`examples/F5/arith` içindeki `Race` fonksiyonu algoritmanın döngüsüdür. İspat kontrolleri fonksiyon olarak verilir.

```go file=examples/F5/arith/search.go region=race
for s := 0; s < limit; s++ {
    if proof(s) {
        return 1, s
    }
    if refute(s) {
        return 0, s
    }
}
return -1, limit
```

## Aritmetiğin doğruları

::: proposition prop:ginc-th-n-not-ce (Doğruluk h.s. değildir) {lean="none: the proof needs the representability theorem, which this library has not stated yet"}
$\operatorname{Th}(\mathfrak{N})$ teorisi h.s. değildir. Hesaplanabilir sayılabilir aksiyomlara sahip her tutarlı $T \supseteq \mathsf{Q}$ teorisi, bir $\Sigma_1$ cümlesinin değillemesi olan doğru bir $\neg \kappa(\bar{e})$ cümlesini ispatsız bırakır.
:::

::: proof
$\operatorname{Th}(\mathfrak{N})$ tam ve tutarlıdır ve $\mathsf{Q}$'yu içerir. Hesaplanabilir sayılabilir olsaydı @prop:cenum-complete-decidable gereğince karar verilebilir olurdu; bu, @thm:ginc-undecidable teoreminin 1. maddesiyle çelişir. İkinci iddia için, @thm:ginc-sigma-one-complete gereğince $T$, $e \in K$ için $\kappa(\bar{e})$ cümlesini ispatlar, dolayısıyla o zaman $\neg \kappa(\bar{e})$ cümlesini ispatlamaz. Bu yüzden $\{ e : T \vdash \neg \kappa(\bar{e}) \}$ kümesi $\overline{K}$'nın h.s. bir alt kümesidir ve $\overline{K}$ h.s. değildir (@prop:cenum-k-ce).
:::

Demek ki doğruluk h.s. değildir. Tarski teoremi (@thm:inc-tarski) daha fazlasını söyler: doğruluk tanımlanabilir bile değildir. Önerme ayrıca F2'nin @exr:inc-th-not-listable alıştırmasını da cevaplar.

::: check chk:ginc-halting
1. @thm:ginc-undecidable teoreminin 2. maddesi, @thm:inc-first teoreminin hangi varsayımına gerek duymaz?
2. @alg:ginc-rosser algoritmasında $\sigma_e$ ve $\neg \sigma_e$ birlikte görünebilir mi?
3. $e = 22$ iken $\neg \kappa(\bar{e})$ doğru mudur?
:::
