---
title: Üç değişkenli bütün fonksiyonlar
source: content/D14-computational-complexity/06-circuits/01-ckts-opening.md
source_hash: "a11fb9e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ değişkenli bir *Boole fonksiyonu*, bir $f \colon \{0, 1\}^n \to \{0, 1\}$ fonksiyonudur. Bunlardan $2^{2^n}$ tane vardır (@prop:plf-truth-function-count). $n = 3$ için bu $2^8 = 256$'dır, dolayısıyla hepsine bakabiliriz.

Bir kapı iki bit okur ve bir bit verir. İki bitin $2^4 = 16$ fonksiyonunun her birine kapı olarak izin veririz ve her kapının maliyeti $1$'dir. Değişkenler ile $0$ ve $1$ sabitleri bedavadır. Bir kez elde edilmiş bir bit birçok kez kullanılabilir. Örneğin şunları alalım:
$$ d = a \oplus b , \qquad e = b \oplus c , \qquad \operatorname{maj}(a, b, c) = (d \wedge e) \oplus b . $$ {#eq:ckts-majority}
$d = e = 1$ ise $a = c \neq b$ olur ve çoğunluk $a = b \oplus 1$'dir. Aksi hâlde $b$, $a$'ya ya da $c$'ye eşittir ve çoğunluk $b$'dir. Demek ki dört kapı yeter.

Üç kapılı bir devre var mıdır? Bir program bütün devreleri deneyebilir. Kapıların o ana kadar hesapladığı fonksiyonların listesini tutar. Her adımda bir kapı ekler ve yeni bir fonksiyon vermeyen bir kapıyı atlar.

```go file=examples/D14/circuits/least.go region=least
// Least returns the least number of gates for each function of three variables. A function that
// needs more than limit gates gets the value -1.
func Least(limit int) [256]int {
    var size [256]int
    for f := range size {
        size[f] = -1
    }
    known := []Table{0, 0xff, X1, X2, X3}
    for _, f := range known {
        size[f] = 0
    }
    var extend func(s int)
    extend = func(s int) { // known contains the results of s-1 gates
        if s > limit {
            return
        }
        var tried [256]bool
        for _, f := range known {
            tried[f] = true
        }
        for i, f := range known {
            for _, g := range known[:i] {
                for o := range Op(16) {
                    if h := combine(o, f, g); !tried[h] {
                        tried[h] = true
                        if size[h] < 0 || size[h] > s {
                            size[h] = s
                        }
                        known = append(known, h)
                        extend(s + 1)
                        known = known[:len(known)-1]
                    }
                }
            }
        }
    }
    extend(1)
    return size
}
```

Kapısız $5$ fonksiyon vardır: $0$, $1$, $a$, $b$ ve $c$. Bir kapı $33$ fonksiyon daha verir: bir değişkenin değillemeleri olan $3$ fonksiyon ve değişkenlerin $3$ ikilisinden her birinin, her iki değişkene de bağlı olan $10$ fonksiyonu. Program bütün sayıları verir:

| En az kapı sayısı | $0$ | $1$ | $2$ | $3$ | $4$ |
| --- | --- | --- | --- | --- | --- |
| Üç değişkenli fonksiyonlar | $5$ | $33$ | $114$ | $80$ | $24$ |

Demek ki üç değişkenli her fonksiyona en çok dört kapı gerekir (@fig:ckts-three-variables). Çoğunluk, dördüne de ihtiyaç duyan $24$ fonksiyondan biridir. Girdilerin ya da çıktının değillemeleri bu türden $8$ fonksiyon verir. Öbür $16$ fonksiyon aynı biçimde “$a$, $b$, $c$'den tam olarak biri $1$'dir” önermesinden gelir. $a \oplus b \oplus c$ paritesi de üç değişkenin hepsine bağlıdır, ama ona yalnızca iki kapı gerekir.

::: figure fig:ckts-three-variables {fig=d14-ckts-three-variables width=0.8}
Üç değişkenli $256$ fonksiyon, en az kapı sayılarına göre sıralanmış.
:::

$n = 6$ için $2^{64}$ fonksiyon vardır; bu, bir program için fazladır. İki soru soruyoruz.

1. $n$ değişkenli bir fonksiyona kaç kapı gerekir? @sec:ckts-counting devreleri sayar: fonksiyonların çoğu için bu sayı $2^n/(2n)$ ile yaklaşık $2^n/n$ arasındadır.
2. Devreler makineler hakkında ne söyler? Bir $A \subseteq \{0, 1\}^*$ kümesi için her $n$ uzunluğuna bir devre alın. $A \in \mathrm{P}$ ise bu devrelere yalnızca polinom sayıda kapı gerekir (@sec:ckts-classes). Demek ki $\mathrm{NP}$ içinde daha çok kapı gerektiren bir küme $\mathrm{P} \neq \mathrm{NP}$ olduğunu gösterirdi.

::: check chk:ckts-opening
1. “$a$, $b$, $c$'den tam olarak biri $1$'dir” önermesini dört kapıyla yazın. İpucu: $a \oplus b \oplus c$ ile başlayın.
2. İki değişkenli kaç fonksiyona $0$ kapı, kaçına $1$ kapı gerekir?
3. $5, 33, 114, 80, 24$ sayılarının toplamı $256$'dır. Üç değişkenli kaç fonksiyon üç değişkenin hepsine bağlıdır? İpucu: en çok iki değişkene bağlı olan fonksiyonları sayın.
:::
