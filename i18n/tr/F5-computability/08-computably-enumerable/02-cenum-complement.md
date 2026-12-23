---
title: Bir küme ve tümleyeni
source: content/F5-computability/08-computably-enumerable/02-cenum-complement.md
source_hash: "e2730932"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hesaplanabilir sayılabilir bir $A$ kümesi için yazılmış bir program, $A$'nın elemanlarında sonlu zamanda “evet” der, diğerlerinde ise sessiz kalır. İkinci bir program $\overline{A} = \mathbb{N} \setminus A$ tümleyeninin elemanlarında “evet” diyorsa, bu iki program birlikte $A$'ya karar verir. Post bu gözlemi h.s. kümeler teorisinin başlangıcı yaptı [@post1944].

Tümleyeni h.s. olan bir kümeye **kohesaplanabilir sayılabilir küme** (co-c.e. set) ya da ko-h.s. küme denir.

::: theorem thm:cenum-complement (Tümleyen teoremi)
Bir $A \subseteq \mathbb{N}$ kümesi, ancak ve ancak $A$ ve $\overline{A}$ h.s. ise karar verilebilirdir. Yani karar verilebilir kümeler, hem h.s. hem de ko-h.s. olan kümelerdir.
:::

::: lean thm:cenum-complement
:::

::: algorithm alg:cenum-decide (İki listeleyiciyle karar verme)
1. girdi: $x$ ile $W_a = A$ ve $W_b = \overline{A}$ olan $P_a$ ve $P_b$ programları
2. $s = 0, 1, 2, \dots$ için:
3. $P_a$'nın $x$ üzerindeki çalışması $s$ adım içinde duruyorsa $1$ döndürün
4. $P_b$'nin $x$ üzerindeki çalışması $s$ adım içinde duruyorsa $0$ döndürün
:::

::: proof (@thm:cenum-complement ispatı)
$A$ karar verilebilir ise $\overline{A}$ da karar verilebilirdir ve karar verilebilir kümeler h.s. kümelerdir. Tersine, $W_a = A$ ve $W_b = \overline{A}$ olsun. Her $x$, $A$ ve $\overline{A}$ kümelerinden tek birinde yer alır. Bu yüzden $x$ üzerindeki iki çalışmadan tek biri, belli bir $t$ adım sonra durur. @alg:cenum-decide, $s = t$ aşamasında döner: $x \in A$ ise $1$, değilse $0$ döndürür. Yani $\chi_A$'yı hesaplar.
:::

`Decide` adlı Go fonksiyonu iki listeleyici alır. Her biri, bir aşamada bulunan elemanları veren bir fonksiyondur. Fonksiyon, $x$ iki listeden birinde görünene kadar bekler.

```go file=examples/F5/ce/ce.go region=decide
for s := 0; s <= maxStage; s++ {
    if slices.Contains(in(s), x) {
        return true, s, true
    }
    if slices.Contains(out(s), x) {
        return false, s, true
    }
}
return false, maxStage, false
```

@fig:cenum-two-listers bunu çift sayılar üzerinde çalıştırıyor. Bölüm 1'deki HaltsIfEven listeleyicisi $2i$ sayısını $5i + 1$ aşamasında listeler. Onun aynadaki karşılığı olan HaltsIfOdd, `examples/F5/ce` içinde tanımlıdır ve $2i + 1$ sayısını $5i + 3$ aşamasında listeler. Bu aşamalar, @alg:cenum-decide içindeki $s$ adım bütçeleri değildir. Bir Go listeleyicisi, $x$ üzerindeki çalışma $t$ adım sonra duruyorsa $x$ sayısını $x + t$ aşamasında listeler. Böylece her aşamada denenecek çalışma sayısı sonlu kalır. `TestDecide` testi, her $x < 30$ için cevabı ve aşamayı kontrol eder.

::: figure fig:cenum-two-listers {fig=f5-cenum-two-listers width=1.0}
Çift sayılara iki listeleyiciyle karar vermek. Üstte HaltsIfEven listeleyicisi, altta HaltsIfOdd listeleyicisi var. Her işaret, kendi aşamasında listelenen bir sayıdır, aşamalar $0$'dan $20$'ye kadardır. $7$ sayısı sorulan karar verici, $7$ iki listeden birinde görünene kadar bekler. Alttaki listede $18$. aşamada görünür ve cevap “tek” olur.
:::

Durma kümesi, h.s. olan ve karar verilemeyen ilk kümedir.

::: proposition prop:cenum-k-ce ($K$ h.s.'dir ve ko-h.s. değildir)
$K$ ve $K_0$ h.s.'dir ve karar verilemez. Yani $\overline{K}$ ve $\overline{K_0}$ h.s. değildir.
:::

::: proof
$K$, $e \mapsto \Phi(e, e)$ fonksiyonunun tanım kümesidir. $K_0$ ise $z \mapsto \Phi(\pi_1(z), \pi_2(z))$ fonksiyonunun tanım kümesidir. İki fonksiyon da @thm:halt-universal gereğince hesaplanabilirdir. İki küme de karar verilemez: bunu @thm:halt-halting ve @prop:rice-k-k0 gösterir. $\overline{K}$ h.s. olsaydı @thm:cenum-complement, $K$'yı karar verilebilir yapardı. Aynısı $K_0$ için de geçerlidir.
:::

::: lean prop:cenum-k-ce
:::

$\overline{K}$'nın h.s. olmadığının tek satırlık kendi ispatı da vardır. $\overline{K} = W_a$ ise $a \in W_a \iff a \in K \iff a \notin \overline{K} \iff a \notin W_a$ olur. Mathlib'de `ComputablePred.halting_problem_re` durmanın h.s. olduğunu, `ComputablePred.halting_problem_not_re` ise değillemesinin h.s. olmadığını söyler.

Demek ki h.s. kümeler tümleyen almaya göre kapalı değildir. Bölüm 6'nın duyurduğu gibi, kendi numarası üzerinde hiç durmayan programları listeleyen bir program yoktur. F2, bu olguyu @sec:inc-road kısmında istemişti: bir küme, kendisi ve tümleyeni listelenebilir olduğunda karar verilebilirdir. Duran programlar ise karar verilemeyen bir listelenebilir küme oluşturur.

$K$, h.s. kümelerin tepesinde yer alır. Her h.s. $A$ kümesi için $A \le_1 K$ olur (@exr:rice-k-complete). @prop:cenum-union ile birlikte bu, indirgemelerle bir tanım verir: bir küme ancak ve ancak $K$'ya çok-bir indirgenebilirse h.s.'dir.

::: check chk:cenum-complement
1. Karar verilebilir bir kümenin tümleyeni h.s. midir?
2. $x$ girdisinde @alg:cenum-decide, $x$ üzerindeki iki çalışmaya göre kaç aşama sürer?
3. $\{ e : \varphi_e(e) \text{ tanımsızdır} \}$ kümesi h.s. midir?
:::
