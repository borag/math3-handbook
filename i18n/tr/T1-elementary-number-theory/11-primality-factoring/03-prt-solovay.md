---
title: Solovay-Strassen testi
source: content/T1-elementary-number-theory/11-primality-factoring/03-prt-solovay.md
source_hash: "cebca7fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Euler ölçütü (@thm:qres-euler-criterion), Fermat'nın küçük teoreminden daha ince bir test verir. $n$ tek sayı olan bir asal ve $\gcd(a, n) = 1$ ise şu denklik geçerlidir:
$$
a^{(n-1)/2} \equiv \left(\frac{a}{n}\right) \pmod n .
$$
Bileşik bir $n$ tek sayısı için sağ taraf yine de bir Jacobi sembolü olarak anlamlıdır (@def:rcp-jacobi) ve @alg:rcp-jacobi algoritması onu $n$'nin çarpanlarını kullanmadan, karşılıklılıkla hesaplar. Denklik sağlanıyorsa bir $a$ tersinir elemanına $n$ için Euler yalancısı deyin. 1977 tarihli **Solovay-Strassen testi** (Solovay-Strassen test) rastgele $a$ tabanları seçer ve $\gcd(a, n) > 1$ olur olmaz ya da denklik bozulur bozulmaz “bileşik” cevabını verir [@solovay1977].

```go file=examples/T1/primality/primality.go region=solovay
// Euler reports whether the odd n >= 3 passes the Solovay-Strassen test to
// the base a, that is, whether a^((n-1)/2) ≡ (a/n) (mod n) with the Jacobi
// symbol (a/n), and (a/n) is not 0.
func Euler(n, a uint64) bool {
    j := qres.Jacobi(a, n)
    x := modarith.PowMod(a, (n-1)/2, n)
    return (j == 1 && x == 1) || (j == -1 && x == n-1)
}
```

Denkliğin karesi $a^{n-1} \equiv 1$ olur, bu yüzden her Euler yalancısı bir Fermat yalancısıdır. Kazanç, hiçbir bileşik sayının her taban için yalan söylememesidir.

::: proposition prop:prt-solovay (Euler yalancıları en çok yarısıdır)
$n$ bileşik bir tek sayı olsun. O zaman $n$ modülündeki tersinir elemanların en çok $\varphi(n)/2$ tanesi Euler yalancısıdır.
:::

::: proof
Önce bir $b$ tersinir elemanının Euler yalancısı olmadığını varsayalım. $a$ bir yalancı ise @prop:rcp-jacobi-rules gereğince $(ab)^{(n-1)/2} \equiv \left(\frac{a}{n}\right) b^{(n-1)/2}$ ve $\left(\frac{ab}{n}\right) = \left(\frac{a}{n}\right)\left(\frac{b}{n}\right)$ olur. $\left(\frac{a}{n}\right) = \pm 1$ olduğundan $ab$ çarpımı bir yalancı değildir. Böylece $a \mapsto ab$ yalancıları birebir olarak öbür tersinir elemanların içine gönderir ve yalancılar tersinir elemanların en çok yarısıdır.

Geriye $b$'yi bulmak kalıyor. Önce $p^e$ sayısının $n$'yi bölen en büyük $p$ kuvveti olduğunu ve $e \geq 2$ olduğunu varsayalım. @thm:ord-which-n gereğince $p^e$ modülünde mertebesi $p^{e-1}(p - 1)$ olan bir $g$ ilkel kökü vardır. @thm:zn-crt-map gereğince $b \equiv g \pmod{p^e}$ ve $b \equiv 1 \pmod{n/p^e}$ olan bir $b$ vardır. $b$ bir yalancı olsaydı $b^{n-1} \equiv 1 \pmod n$ olurdu, dolayısıyla $p^{e-1}(p - 1) \mid n - 1$ ve $p \mid n - 1$ çıkardı. Bu yanlıştır.

Aksi hâlde $n$ karesizdir ve $n = pm$ olur. Burada $p$ bir asal, $m \geq 3$ ise $p$ ile aralarında asal bir sayıdır. $c$, $p$ modülünde karesel kalan olmayan bir sayı olsun ve $b$'yi $b \equiv c \pmod p$, $b \equiv 1 \pmod m$ olacak biçimde seçin. O zaman $\left(\frac{b}{n}\right) = \left(\frac{c}{p}\right)\left(\frac{1}{m}\right) = -1$ olur. $b$ bir yalancı olsaydı $b^{(n-1)/2} \equiv -1 \pmod m$ olurdu. Ama $b \equiv 1 \pmod m$ olduğundan $b^{(n-1)/2} \equiv 1 \pmod m$ çıkar ve $m \geq 3$ olduğu için $1 \not\equiv -1$ olur.
:::

Böylece bileşik bir $n$ için her tur en çok $1/2$ olasılıkla “muhtemelen asal” cevabını verir. $t$ bağımsız tur ise en çok $2^{-t}$ olasılıkla bu cevabı verir. 561 için 320 tersinir eleman Fermat yalancısıdır ama yalnızca 80 tersinir eleman Euler yalancısıdır. 2 tabanı bunlardan biridir, çünkü $2^{280} \equiv 1$ ve $561 \equiv 1 \pmod 8$ olduğundan $\left(\frac{2}{561}\right) = 1$ olur. Sonraki kısmın testi bir Jacobi sembolüne ihtiyaç duymaz ve daha az yalan söyler.

::: check chk:prt-solovay
1. $5^{280} \equiv 67 \pmod{561}$ olduğunu bilerek 5'in 561 için bir Euler yalancısı olmadığını gösterin.
2. $1$ ve $n - 1$ sayılarının, $n \equiv 1 \pmod 4$ olan her $n$ tek sayısı için Euler yalancısı olduğunu gösterin.
3. $a^{(n-1)/2} \equiv 0 \pmod n$ olsa bile test neden $\left(\frac{a}{n}\right) = 0$ olan bir tabanı reddetmelidir? $n = 9$ ve $a = 3$ ile deneyin.
:::
