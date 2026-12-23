---
title: Kâhinli makineler
source: content/F5-computability/10-arithmetical-hierarchy/03-ahier-oracles.md
source_hash: "b4361b37"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çok-bir indirgeme tek bir soru sorar ve onun cevabını döndürür. Turing, bir makinenin birçok soru sormasına izin verdi [@turing1939].

::: definition def:ahier-oracle (Kâhinli makine)
@def:rgm-program içindeki komutlara ek olarak bir komutu daha, $\mathrm{ask}(r, k)$ komutunu tanıyan yazmaç makinesine **kâhinli makine** (oracle machine) denir. Programlarına kâhinli program denir. Bir çalışmanın bir kâhini vardır; bu, bir $A \subseteq \mathbb{N}$ kümesidir: $R_r \in A$ ise $\mathrm{ask}(r, k)$ sonraki komuta geçer, $R_r \notin A$ ise $k$ komutuna atlar.
:::

::: lean def:ahier-oracle
:::

Kâhinli programlar @prop:rgm-numbering içindeki yöntemle numaralandırılır. Yeni komut numaraları şunlardır: halt için $0$, $\mathrm{inc}(r)$ için $3r + 1$, $\mathrm{dec}(r, k)$ için $3 \pi(r, k) + 2$ ve $\mathrm{ask}(r, k)$ için $3 \pi(r, k) + 3$. $e$ numaralı kâhinli program, $A$ kâhiniyle $\varphi^A_e$ kısmi fonksiyonunu hesaplar; bu fonksiyonun tanım kümesi $W^A_e$'dir. Bir kümenin gösterge fonksiyonu bir $\varphi^A_e$ ise küme $A$ kümesine göre hesaplanabilirdir. Küme bir $W^A_e$ ise $A$ kümesine göre h.s.'dir.

::: definition def:ahier-turing-reducible (Turing indirgenebilirlik)
$B$ kümesi $A$ kümesine göre hesaplanabiliyorsa $B$ kümesinin $A$ kümesine **Turing indirgenebilir** (Turing reducible) olduğu söylenir ve $B \le_T A$ yazılır. $\chi_B$ fonksiyonunu $A$ kâhiniyle hesaplayan bir kâhinli programa **Turing indirgemesi** denir. $A \le_T B$ ve $B \le_T A$ ise $A \equiv_T B$ yazarız. $A \le_T B$ ise ve $B \le_T A$ değilse $A <_T B$ yazarız.
:::

::: lean def:ahier-turing-reducible
:::

`NextIn` programı şudur: $\mathrm{ask}(1, 5), \mathrm{dec}(1, 7), \mathrm{inc}(0), \mathrm{dec}(2, 2), \mathrm{inc}(1), \mathrm{dec}(2, 1)$. $2$ numaralı yazmaç $0$ kalır, bu yüzden $\mathrm{dec}(2, k)$ komutu $k$ komutuna bir atlamadır. $1$, $5$ ve $6$ numaralı komutlar, kâhin evet diyene kadar $x$'i bir bir artırır. $2$, $3$ ve $4$ numaralı komutlar $R_1$'i $R_0$'a taşır. Böylece `NextIn`, kâhin kümesinde bulunan ve $x$'ten küçük olmayan en küçük $y$ sayısını çıktı olarak verir (@fig:ahier-oracle).

::: figure fig:ahier-oracle {fig=f5-ahier-oracle width=1.0}
`NextIn` programı, kâhin olarak asal sayılarla ve girdi $8$ ile çalışıyor. Gölgeli hücreler $16$'dan küçük asal sayılardır. Program $8$, $9$ ve $10$'da “hayır”, $11$'de “evet” cevabını alır ve $44$ adım sonra $11$ çıktısıyla durur.
:::

::: algorithm alg:ahier-oracle (Kâhinle çalışma)
Girdi: bir kâhinli program $P$, “$x \in A$ mı?” sorusu için bir yöntem, bir girdi ve bir adım sınırı.

1. $P$'yi Bölüm 1'deki gibi çalıştırın.
2. $\mathrm{ask}(r, k)$ komutunda, $x = R_r$ sayısının $A$ içinde olup olmadığını sorun ve $x$ ile cevabı kaydedin. Cevap evet ise devam edin, hayır ise $k$ komutuna gidin.
:::

```go file=examples/F5/hier/oracle.go region=ask
if ins := p[c.L-1]; ins.Op == Ask {
    x := c.Reg(ins.R)
    ans := in(x)
    qs = append(qs, Query{Step: t, X: x, In: ans})
    if ans {
        c.L++
    } else {
        c.L = ins.K
    }
    continue
}
p.Step(&c) // inc, dec and halt as in regm
```

Duran bir çalışma sonlu sayıda soru sorar ve aynı cevapları veren her kâhin aynı çalışmayı verir. Buna **kullanım ilkesi** (use principle) denir. $0$ ve $1$'lerden oluşan sonlu bir $\sigma = \sigma(0) \cdots \sigma(m - 1)$ dizgisi, her $i < m$ için $\sigma(i) = 1 \iff i \in A$ ise $A$'nın bir parçasıdır ve $\sigma \subseteq A$ yazılır.

::: proposition prop:ahier-use (Kullanım ilkesi) {lean="none: this library has oracle machines, but not the link between their runs and Mathlib's RecursiveIn"}
$\varphi^A_e(x) = y$ ise, $\sigma \subseteq B$ olan her $B$ için $\varphi^B_e(x) = y$ olacak şekilde bir $\sigma \subseteq A$ vardır. Ayrıca, “$e$'nin $x$ üzerindeki çalışması en çok $t$ adımda $y$ çıktısıyla durur ve yalnızca $\sigma$'nın uzunluğundan küçük sayıları sorar, bunları da $\sigma$ cevaplar” bağıntısı $e, x, y, t, \sigma$ değişkenlerinde karar verilebilirdir.
:::

::: proof
Çalışmada sorulan her sayıdan daha uzun bir $\sigma$ alın. İkinci iddia için $t$ adım çalıştırın ve cevapları $\sigma$'dan okuyun.
:::

::: proposition prop:ahier-preorder (Turing indirgenebilirlik bir ön sıralamadır)
1. $A \le_T A$ olur; ayrıca $A \le_T B$ ve $B \le_T C$ ise $A \le_T C$ olur.
2. $A \le_m B$ ise $A \le_T B$ olur. Karar verilebilir her küme her kümeye $\le_T$'dir ve $A \equiv_T \overline{A}$ olur.
3. $A$ kümesi $B$ kümesine göre h.s. ise ve $B \le_T C$ ise, $A$ kümesi $C$ kümesine göre h.s.'dir.
:::

::: proof
1. $\mathrm{ask}(1, 3)$, $\mathrm{inc}(0)$, halt programı $\chi_A$ fonksiyonunu $A$ kâhiniyle hesaplar. Geçişkenlik için $P$, $\chi_A$'yı $B$ kâhiniyle ve $Q$, $\chi_B$'yi $C$ kâhiniyle hesaplasın. $P$ içinde her $\mathrm{ask}(r, k)$ komutunu, $Q$'nun $R_r$ üzerinde çağrılmasıyla değiştirin: çıktı $1$ ise devam edin, $0$ ise $k$ komutuna atlayın. Makrolar (@prop:rgm-macro) daha önceki gibi açılır.
2. $f(x)$ değerini hesaplayın ve onu sorun. Karar verilebilir bir küme için soru gerekmez. $\overline{A}$ için “evet” ile “hayır” cevaplarının yerini değiştirin.
3. 1\. maddedeki gibi yapın; $P$ tam olarak $A$ üzerinde dursun.
:::

::: lean prop:ahier-preorder
:::

## Göreceleştirme

Bölüm 6'dan 8'e kadar olan ispatlar yalnızca programları çalıştırır ve dönüştürür. Bu yüzden her program sabit bir $A$ kâhinine de soru sorabildiğinde ispatlar yine geçerlidir. Buna göreceleştirme denir. Özellikle:

- evrensel bir kâhinli program vardır (@alg:halt-universal);
- s-m-n teoremi (@thm:halt-smn) ve dolgu lemması (@prop:halt-padding) kâhinli programlar için de geçerlidir;
- ancak ve ancak $B$ ve $\overline{B}$ kümeleri $A$ kümesine göre h.s. ise $B$ kümesi $A$ kümesine göre hesaplanabilirdir (@thm:cenum-complement).

::: check chk:ahier-oracles
1. `NextIn` programı, kâhin olarak asal sayılarla ve girdi $14$ ile ne çıktı verir ve kaç soru sorar?
2. Kâhini $\emptyset$ iken bir kâhinli program neden $\varphi_e(e)$ hesabının durup durmadığını soramaz?
3. Her küme kendi tümleyenine $\le_T$ midir? Kendi tümleyenine $\le_m$ midir?
:::
