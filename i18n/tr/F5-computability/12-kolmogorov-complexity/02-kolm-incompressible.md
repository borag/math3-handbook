---
title: Sıkıştırılamaz dizgiler
source: content/F5-computability/12-kolmogorov-complexity/02-kolm-incompressible.md
source_hash: "f1b77a01"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kısa programlar azdır. Uzunluğu $k$ olan $2^k$ program vardır, bu yüzden uzunluğu $n$'den küçük programların sayısı
$$ 1 + 2 + 4 + \dots + 2^{n - 1} = 2^n - 1 , $$
yani uzunluğu $n$ olan dizgilerin sayısından bir eksiktir. Her program en çok bir dizgi yazdırır. Bu yüzden uzunluğu $n$ olan en az bir dizginin kendisinden daha kısa bir betimlemesi yoktur.

::: definition def:kolm-incompressible (Sıkıştırılamaz dizgi)
$c \ge 0$ olsun. $C(x) \ge |x| - c$ ise $x$ dizgisine *$c$-sıkıştırılamaz* denir. $C(x) \ge |x|$ ise $x$ dizgisine **sıkıştırılamaz dizgi** (incompressible string) denir.
:::

::: lean def:kolm-incompressible
:::

::: theorem thm:kolm-incompressible (Sıkıştırılamaz dizgiler vardır) {lean="none: the proof is long and is left to a later pass"}
$0 \le c \le n$ olsun. Uzunluğu $n$ olan en az $2^n - 2^{n - c} + 1$ dizgi $c$-sıkıştırılamazdır. Özel olarak, her $n$ için uzunluğu $n$ olan bir sıkıştırılamaz dizgi vardır.
:::

::: proof
$C(x) < n - c$ olan bir $x$ dizgisinin uzunluğu $n - c$'den küçük bir $U$-betimlemesi vardır. Uzunluğu $n - c$'den küçük $2^{n - c} - 1$ dizgi vardır ve her biri en çok bir dizginin betimlemesidir. Bu yüzden uzunluğu $n$ olan en çok $2^{n - c} - 1$ dizgi $c$-sıkıştırılamaz değildir. $c = 0$ için sınır $2^n - 2^n + 1 = 1$ olur.
:::

İspat $U$'nun ne olduğunu hiç kullanmaz: her makine için geçerlidir. Bu yüzden $D$ üzerinde, her programı listeleyip çalıştırarak kontrol edilebilir.

::: algorithm alg:kolm-count (Listeleyerek sayma argümanı)
Girdi: bir $n$ uzunluğu ve $0 \le c \le n$ olacak şekilde bir $c$ eksiği.

1. Uzunluğu $n - c$'den küçük her $p$ dizgisi için, sırayla: $D(p)$ tanımlıysa ve uzunluğu $n$ ise, $D(p)$'yi bir $S$ kümesine koyun.
2. $|S|$ değerini, yani uzunluğu $n$ olan ve $C_D(x) < n - c$ sağlayan dizgilerin sayısını, ve $2^{n - c} - 1$ sınırını döndürün.
:::

```go file=examples/F5/kolm/count.go region=count
seen := map[string]bool{}
for _, p := range Programs(n - c) {
    if x, ok := RunD(p); ok && len(x) == n {
        seen[x] = true
    }
}
return CountRow{N: n, C: c, Short: len(seen), Bound: 1<<(n-c) - 1}
```

`Count`, algoritmayı her $n \le 16$ ve $c \le n$ için çalıştırır ve test her sayıyı sınırla ve `DescribeD` ile karşılaştırır. $n = 16$ ve $c = 0$ için $256$ dizgi bulur. Bunlar $|u| = 8$ olan $uu$ dizgileridir ve sınır $65\,535$'tir. Yani uzunluğu $16$ olan $65\,536$ dizginin $65\,280$ tanesi için $C_D(x) \ge 16$ olur. $c = 4$ için $16$ dizgi bulur. Bunlar $|u| = 4$ olan $u^4$ dizgileridir ve sınır $4095$'tir. @fig:kolm-counting içindeki resim iki tarafı da gösterir.

::: figure fig:kolm-counting {fig=f5-kolm-counting width=1.0}
Solda: uzunluğu $3$'ten küçük $7$ dizgi ve uzunluğu $3$ olan $8$ dizgi. Her kısa program uzunluğu $3$ olan farklı bir dizgi yazdırsa bile $111$ dizgisi arta kalırdı. Sağda: $n = 1, \dots, 16$ için $2^n - 1$ sınırı ve uzunluğu $n$ olan ve $C_D(x) < n$ sağlayan dizgilerin sayısı (`Count` çıktısından, sıfır olmadığı yerlerde), $2$'nin kuvvetleri ölçeğinde.
:::

Yani $n$ hilesiz yazı tura atışıyla seçilen bir dizgi, $1 - 2^{-c}$'den büyük bir olasılıkla $c$-sıkıştırılamazdır. Kolmogorov, sıkıştırılamaz dizgilere rastgele denmesini önerdi [@kolmogorov1965]. Bir programın bulabileceği bir örüntü, örneğin $1$'lerden çok daha fazla $0$ bulunması, kısa bir betimleme verir.

Yani “bu dizgi rastgele mi?” sorusunun bir cevabı vardır, ama @sec:kolm-uncomputable hiçbir programın bunu bulamadığını gösterir. Sonsuz diziler için Martin-Löf, etkin testlere dayanan bir tanım verdi [@martinlof1966] ve @sec:kolm-prefix bu tanımın karmaşıklıkla bağını belirtir.

::: check chk:kolm-incompressible
1. Uzunluğu $20$ olan en çok kaç dizgi için $C(x) < 15$ olur?
2. @thm:kolm-incompressible teoremini kullanarak $C$'nin sınırsız olduğunu gösterin.
3. Sayım, $n \le 9$ için neden uzunluğu $n$ olan ve $C_D(x) < n$ sağlayan hiçbir dizgi vermez?
:::
